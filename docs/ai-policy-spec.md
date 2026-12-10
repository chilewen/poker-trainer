# AI 策略引擎与人格规格（ai-policy-v1）

> 状态：正常模式 v1 的 AI 侧实施基线，覆盖 [PLAN.md](../PLAN.md) §1 支柱 A/B、§2.5 人数影响与 W2/W5/W8 的 AI 工作。
> 本文件与 [决策 EV 估算规格](decision-ev-spec.md)（decision-ev-v1）配套：本文件定义「AI 怎么打」，EV 规格定义「怎么评估英雄的决策」。EV 引擎复用本文件的范围模型与弃牌曲线。
> 本文件中的「必须 / 不得」是验收条件。禁止把基于人格模型的估算宣称为 GTO；`preflop-chart-v1` 等基线表一律标注为「项目内部校准基线」。

## 1. 版本标识

| 版本 | 含义 | 变更策略 |
|---|---|---|
| `ai-policy-v1` | 策略引擎算法、参数 schema、混合与采样规则 | 算法语义变更必须提升版本；仅调参数不提升 |
| `persona-v1` | 6 个 P0 人格的参数值（§5） | 任一人格参数变更只影响该人格的 `personaRevision`，用于统计分组 |
| `preflop-chart-v1` | 项目内置翻前基线范围表（§4.4） | 表数据变更提升版本；不得宣称 GTO |
| `adaptation-v1` | 对手适应的护栏数值与映射（§6） | 数值变更提升版本，适应投影需重建 |
| `personaRevision` | 每个人格的参数修订号（`r<N>`），用于 `modelVersion` 分组 | 参数值变更时递增；不改变 schema |

人格参数进入 `decisionEvaluated` 的 `modelVersion` 分组口径：`modelVersion = "<personaId>@persona-v1.r<N>"`，`r<N>` 为该人格参数修订号（从 1 开始，每次参数值变更递增；schema 语义变更不递增修订号，而是提升 `ai-policy-v1`）。EV 算法版本与候选集合版本分别记录在 `policyVersion` 与 `candidatePolicyVersion`，不得拼进 `modelVersion`。

## 2. 对手范围表示法

### 2.1 数据结构

范围是 **13×13 加权矩阵**，169 格，权重为千分比整数，禁止浮点：

```dart
/// rank 2..14；suit 固定顺序 s,h,d,c（花色无大小，仅编码）。
/// 矩阵键：对子 "TT"、同花 "AKs"（上三角）、杂色 "AKo"（下三角）。
class RangeMatrix {
  final String rangeId;          // 诊断用，不参与采样
  final RangeSource source;      // personaBaseline / actionFiltered / userAssumed
  final Map<String, int> weightPermille; // 0..1000；省略键视为 0
  String get rangeHash;          // sha256(canonical(weightPermille))，采样与 golden 的稳定键
}

enum RangeSource { personaBaseline, actionFiltered, userAssumed }
```

- 每格组合数固定：对子 6、同花 4、杂色 12。有效组合权重 = `weightPermille × combos / 1000`。
- 序列化必须规范：按固定 169 格顺序输出，省略 0 权重格；用于哈希与 golden 比较。
- 与公共牌相交（移除死牌）只减少组合计数，不改权重；必须提供 `normalize()`。`rangeHash` 必须在归一化之后计算；归一化是哈希前的强制步骤，禁止对未归一的矩阵计算哈希（否则 `rangeHash` 会随归一化变化，破坏采样确定性）。

### 2.2 确定性采样

从范围采样一手具体底牌必须使用**注入的种子**：按组合展开（权重 → 累积分布），用确定性可重放的伪随机流（如 splitmix64）抽取。同一 `(rangeHash, seed)` 必须得到同一结果；`rangeId` 只作诊断，不参与采样。测试覆盖所有 169 格均可被抽到。

### 2.3 信息边界

- 范围只能由 **AiDecisionView 允许的信息**构建：自己的底牌、公共牌、公开动作、允许的历史统计（见 [事件 Schema](event-schema.md#22-可见性)）。
- 动作过滤（§4.3）不得读取对手真实底牌、牌堆或未来随机信息；类型签名上不得传入。
- hero 的教学范围假设（EV 规格 §3）默认取自本文件模型，属于 `userAssumed` 语义下的只读假设，界面必须展示假设摘要。

## 3. 策略引擎形态

**一个引擎 + 参数表**，不为人格复制决策代码：

```dart
/// 输入全部来自 AiDecisionView 与人格/适应配置；输出动作与表演节奏。
class StrategyEngine {
  AiDecision decide({
    required AiDecisionView view,      // event-schema §2.2
    required PersonaConfig persona,     // §5.1
    required AdaptationState? adaptation, // §6.2；可空：无足够样本时为基线
    required int decisionSeed,           // §7.2 派生
  });
}

enum CharsAction { fold, check, call, bet, raise }

class AiDecision {
  final CharsAction action;   // 与规则表 §6.2 的 fold/check/call/bet/raise 一致
  final bool isAllIn;         // 全下语义由规则表 §6.2 补充
  final int amountTo;         // bet/raise 的 to 值；call 为跟注额；fold/check 为 0（筹码最小单位）
  final int performedPaceMs;  // 表演节奏（§8），与计算耗时分离
}
```

- 混合策略：每个决策点由「基线范围/频率 + 确定性混合」决定。凡需要随机选择（跟注/加注混合、范围内抽样），一律使用 `decisionSeed` 派生的独立随机流；**同一种子 + 同一输入必须得到同一动作**（回归测试覆盖）。
- 引擎必须落盘为纯 Dart，运行在 isolate 中；消息类型可 JSON 序列化，不得含 Flutter 类型。
- 引擎产出动作后仍必须经过 `poker_core` 的合法动作校验；非法输出视为引擎缺陷（测试断言，不得静默纠正）。

## 4. 翻前策略

### 4.1 位置桶

复用 [正常模式规则表](normal-mode-rules.md#42-按钮与盲注座位) §4.2 的归一化角色映射，AI 只消费 `ep / mp / lp / btn / sb / bb` 六桶（单挑为 `sb(=btn) / bb`）。精确位置到桶的映射是纯函数并已有单测，引擎不得自行按座位数临时分桶。

### 4.2 人格翻前参数

```dart
class PreflopPolicy {
  final Map<PositionRole, RangeMatrix> openRange;      // 未加注底池的开放加注范围
  final Map<PositionRole, RangeMatrix> callOpenRange;  // 面对开放加注的跟注范围
  final Map<PositionRole, RangeMatrix> threeBetRange;  // 3-Bet 范围
  final int openRaiseSizePermille;   // 1000 = 1BB；2500 = 2.5BB
  final int threeBetSizePermille;    // 1000 = 1BB；通常为 open 的 3 倍
  final int limpRatePermille;        // 开放位以 limp 入池的概率（实习生）
  final int blindCompleteRatePermille; // SB 主动补齐概率
  final bool positionAgnostic;       // true 时全部位置使用同一组范围（实习生）
}

class PostflopPolicy {
  final int blindCheckRaisePermille;    // BB 无加注底池的 check-raise 混合
  final int cBetFreqPermille;
  final int cBetSizePermille;           // ×pot
  final int doubleBarrelPermille;
  final int tripleBarrelPermille;
  final int riverBluffPermille;
  final int riverBluffSizePermille;     // ×pot
  final int valueBetThresholdPermille;  // equity vs 范围
  final int trapRatePermille;           // 强牌先 check 慢打
  final int checkRaisePermille;
  final int multiwayBluffDecayPermille; // 每多 1 个未弃对手，诈唬频率 ×
  final int potOddsErrorPermille;       // 赔率误读偏置
}
```

- `positionAgnostic = true` 时，所有位置的 `openRange/callOpenRange` 取 `mp` 桶数值；这是「实习生不看位置」的实现方式，不得另写分支逻辑。
- BB 面对无加注底池：check 为主，`callOpenRange[bb]` 中权重最高的部分按 `blindCheckRaisePermille`（PostflopPolicy，默认 0）混合 check-raise。
- 单挑：使用 `sb(=btn)/bb` 两桶；BTN/SB 先行动语义由规则引擎保证，引擎只按桶查表。

### 4.3 动作过滤（构建对手当前范围）

对手已发生动作会收窄其范围。v1 采用**确定性拒绝过滤**，不做贝叶斯软更新：

1. 从该对手 `personaBaseline` 的对应阶段范围出发；
2. 依序应用其已发生的公开动作：若某组合在人格参数下**不可能**产生该动作序列（如老张翻前 limp——`limpRatePermille = 0`），该组合权重置 0；
3. 「可能」的判定只允许使用人格公开参数（范围表 + 频率参数）。频率型动作按**组合级确定性选择**处理：按该动作的 `propensityOrder` 对组合排序（limp / blind complete / call 用 weakestFirst，3-bet / raise 用 strongestFirst），保留累计权重达到 `frequencyPermille` 的组合，最后一档按比例截断，其余置 0。不得对全部组合乘同一比例（归一化后是恒等变换，`rangeHash` 不变）。

过滤后的范围记 `actionFiltered`，作为翻后决策与 EV 估算（[decision-ev-spec](decision-ev-spec.md) §3）的对手范围输入。

- **v1 范围**：动作过滤只覆盖 open / 面对 open 跟注 / 3-bet / limp / blind complete；其他公开动作序列（4-bet、3-bet call、limp-call、翻后 check-raise 等）归入 decision-ev-spec §7.2 的 `outOfScope`，不进入 EV 计算。
- 夹具：实习生 limp 后的 `rangeHash` 必须与 `personaBaseline` 不同；老张 limp（`limpRatePermille = 0`）过滤后为空，EV 返回 `unavailable(rangeMissing)`。

### 4.4 `preflop-chart-v1` 基线表

- 6 桶 × 169 格的权重表，作为「平衡基线」，供李工人格与无历史样本时的默认范围使用。
- 来源标注为**项目内部校准基线**（以常见 6max 开牌结构手工整理）；文档与界面均不得称之为 GTO 或 solver 结果。
- 表数据以 JSON 资产进 `poker_ai`，带 `preflop-chart-v1` 版本号与内容哈希；读取时校验哈希。

## 5. P0 六人格参数表

数值为**校准初值**，以 §9 模拟验证落带为准；校准流程允许微调数值（提升 `personaRevision`），不得改动 schema 语义。

```dart
class PersonaConfig {
  final String personaId;
  final PreflopPolicy preflop;
  final PostflopPolicy postflop;
  final TellsProfile tells;            // 见 §8.2
  final int exploitStrengthPermille;   // 见 §6
}
```

### 5.1 主表

| 参数 | 老张·岩石 | 小王·跟注站 | 阿飞·疯子 | 陈姐·演员 | 李工·职业 | 实习生·鱼 |
|---|---|---|---|---|---|---|
| `personaId` | `laozhang_rock` | `xiaowang_calling` | `afei_manic` | `chenjie_actor` | `ligong_pro` | `shixisheng_fish` |
| 目标 VPIP（±3pp） | 10 | 55 | 70 | 25 | 22 | 40（±5pp） |
| 目标 PFR（±3pp） | 8 | 6 | 45 | 20 | 18 | 8 |
| `openRaiseSizePermille` | 3000 | 2500 | 3000 | 2500 | 2500 | 2000 |
| `threeBetSizePermille` | 9000 | 7500 | 9000 | 7500 | 7500 | 6000 |
| 三档 open 范围宽（ep/btn） | 8% / 12% | 15% / 25% | 35% / 55% | 14% / 24% | 16% / 42% | 10% / 10%（agnostic） |
| callOpenRange 相对宽 | 窄（0.5×） | 极宽（2.5×） | 宽（1.2×） | 中（0.9×） | 平衡（1.0×） | 极宽（3×） |
| 3-Bet 范围宽 | 2% | 0.5% | 14% | 7% | 9% | 1% |
| `limpRatePermille` | 0 | 600 | 50 | 0 | 0 | 450 |
| `blindCompleteRatePermille` | 700 | 950 | 800 | 750 | 800 | 950 |
| `positionAgnostic` | false | false | false | false | false | **true** |
| `cBetFreqPermille` | 700 | 400 | 850 | 550 | 600 | 300 |
| `cBetSizePermille`（×pot） | 500 | 330 | 750 | 500 | 500 | 400 |
| `doubleBarrelPermille` | 400 | 200 | 700 | 450 | 500 | 150 |
| `tripleBarrelPermille` | 100 | 50 | 400 | 250 | 250 | 50 |
| `riverBluffPermille` | 0 | 0 | 600 | 350 | 250 | 100 |
| `riverBluffSizePermille`（×pot） | — | — | 1300 | 800 | 700 | 600 |
| `valueBetThresholdPermille`（equity vs 范围） | 700 | 650 | 550 | 650 | 580 | 700 |
| `trapRatePermille`（强牌先 check 慢打） | 100 | 0 | 0 | 400 | 50 | 0 |
| `checkRaisePermille` | 30 | 0 | 150 | 80 | 70 | 0 |
| `blindCheckRaisePermille` | 0 | 0 | 0 | 0 | 0 | 0 |
| `multiwayBluffDecayPermille`（每多 1 个未弃对手，诈唬频率 ×） | 800 | 1000 | 800 | 850 | 750 | 1000 |
| `potOddsErrorPermille`（赔率误读偏置） | 0 | 400 | 300 | 0 | 0 | 500 |
| 适应利用强度 `exploitStrengthPermille` | 400 | 100 | 900 | 600 | 700 | 100 |

> 表中百分比为可读摘要，实际权重以 permille 存储（8% = 80‰）；`callOpenRange 相对宽` 以 `preflop-chart-v1` 对应桶为基准。

### 5.2 关键语义

- **诈唬类频率**（cBet 中的诈唬部分、double barrel、river bluff）在多人底池按 `multiwayBluffDecayPermille` 逐对手连乘衰减；价值类频率不衰减。这是 [PLAN.md](../PLAN.md) §2.5「人数对 AI 的影响」第 1 条的实现，9 人桌验证以阿飞不失控为准。
- `potOddsErrorPermille`：跟注决策把底池赔率向有利方向误读的偏置（实习生「算错赔率」、小王过度跟注的实现点），只影响自己的 call/fold，不得污染范围过滤对他人行为的推断。
- `exploitStrengthPermille` 缩放 §6 全部调整幅度上限。
- 陈姐「马脚全部反向」由 `reliabilityPermille = 800 + inverted = true` 表达（§8），不改变其策略参数。
- 其余 6 个 v1.1 人格按同一 schema 增配，不得新增机制。

### 5.3 供 EV 使用的弃牌曲线（`foldCurve`）

每个人格声明面对下注（单挑、翻后）按注额档位的弃牌频率（千分比），档位 `≤1/3、≤2/3、≤1×、>1×`，按 `betSize = targetTo − currentBet`、`bucket = betSize / potNow` 计算（与 [decision-ev-spec](decision-ev-spec.md#2-候选集合candidate-policy-v1) §2.1 一致）；`potNow` 为下注前底池。弃牌率必须随注额档位递增。

| 人格 | ≤1/3 | ≤2/3 | ≤1× | >1× |
|---|---|---|---|---|
| 老张 | 450 | 550 | 650 | 750 |
| 小王 | 100 | 150 | 200 | 250 |
| 阿飞 | 150 | 200 | 250 | 300 |
| 陈姐 | 350 | 450 | 550 | 650 |
| 李工 | 300 | 400 | 500 | 600 |
| 实习生 | 250 | 350 | 450 | 550 |

- 该曲线是 **EV 专用的近似响应曲线**；AI 自己的防守由底池赔率 + `potOddsErrorPermille` + equity 决定（§5.2），两者不同源，不得宣称「共用同一张表」。
- **v1 范围**：曲线只覆盖「单挑、翻后」；翻前、多人（>2 人）归入 [decision-ev-spec](decision-ev-spec.md#72-outofscope计入-outofscopedecisioncount-并披露不计入分母) §7.2 的 `outOfScope`，不计算 EV，不使用 `unavailable`。
- EV 引擎消费此曲线时的精确语义见 [decision-ev-spec](decision-ev-spec.md#4-对手响应模型) §4。

## 6. 对手适应（剥削 hero）护栏

### 6.1 跟踪统计与触发映射

只统计 **hero 的公开动作**（v1 跟踪 5 项）：`vpip`、`pfr`、`foldTo3bet`、`foldToSteal`、`cbetFold`（又称 `foldToCBetPct`，hero 面对翻牌 c-Bet 的弃牌率）。触发调整只用 4 项；`pfr` 仅用于画像，不单独触发调整。

| hero 统计触发（达到最少机会后） | 调整目标参数 | 方向 |
|---|---|---|
| `foldTo3bet` > 700‰ | `threeBetRange` 权重向诈唬组合扩 | 提高 3-Bet 频率 |
| `foldToSteal` > 800‰ | steal 位 `openRange` 扩宽 | 提高偷盲频率 |
| `vpip` > 450‰ | `riverBluffPermille`、诈唬 c-Bet 下调，价值阈值下调 | 减诈唬、拉满价值 |
| `vpip` < 180‰ 且 `foldTo3bet` 达标 | `threeBetRange` 扩宽 | 加压 |
| `cbetFold` > 650‰ | 诈唬类 c-Bet 频率上调 | 提高进攻 |

### 6.2 数值护栏（`adaptation-v1`）

```dart
class StatState {
  final int weightedNumerator;       // 衰减后的加权分子
  final int opportunityDenominator;  // 衰减后的机会分母
  final int decayRemainder;          // 定点衰减余数
  final int lastTriggerHand;         // 上次触发调整的手号
}

class AdaptationState {
  final String opponentId;
  final Map<String, StatState> stats; // vpip / pfr / foldTo3bet / foldToSteal / cbetFold
  final Map<String, int> adjustmentPermille; // 参数名 → 当前调整量
  String get stateHash; // sha256(canonical(...))
}
```

| 护栏 | v1 值 |
|---|---|
| 最少机会数（每统计独立） | 30 |
| 样本衰减 | 指数半衰期 150 手：每手权重乘以 `2^(-1/150) ≈ 0.995389`，以定点实现（`995389 / 1_000_000`，保留余数）；不得用 `995‰` 近似 |
| 单次调整步长 | ≤ 该参数基线的 10% |
| 单参数累计上限 | ±25% × `exploitStrength` |
| 该人格全部调整总上限 | ±40% × `exploitStrength`（按参数基线百分比加总封顶） |
| 同一统计再触发冷却 | 50 手 |
| 调整生效范围 | 该 `opponentId` 的后续手牌；同一 `tableId` 内跨 session 保留；`opponentReplaced` 或新桌（新 `opponentId`）后从基线开始 |

- **调整量裁剪**：`effect = min(step, remainingCap)`；`step ≤ 10% × baseline`；`remainingCap = 25% × exploitStrength − 已用调整`。先按统计触发，再按总上限封顶；不得先加满单参数上限再套总上限。
- **`adjustmentPermille` 单位**：相对基线的千分比偏移，+100 表示该参数权重增加 10% 基线。范围型参数（`threeBetRange` / `openRange`）按组合权重降序（加压）或升序（放松）取前 `ceil(|range| × |adjustmentPermille| / 1000)` 个组合，每个组合权重乘以 `(1000 + adjustmentPermille) / 1000`，截断到 0..1000；不得对整张矩阵乘同一比例后宣称已调整。
- 调整跨过一次步长阈值时，生成一条**剥削提示**（公开信息，来自公开动作统计，合法）：模板按人格命名，如「{ displayName }注意到你很少弃牌」。文案表固定为 `adaptation-v1` 的一部分；同一调整只提示一次。
- **适应状态是公共动作事件的确定性投影**：`AdaptationState = Reduce(公共动作事件 × persona × adaptation-v1)`。缓存存 `poker_data` 独立表（可随时丢弃重建），**不进玩法快照、不进事件流**；`opponentReplaced` 后旧对手投影归档、新对手从零开始。
- 不得依据极少数样本调整（护栏即验收条件）；不得把 hero 未公开信息纳入输入。

## 7. 确定性与隔离

### 7.1 信息边界复核

- 引擎输入类型上禁止出现：他人底牌、完整牌堆、`rngState`、`shuffleRecorded`、他人 `owner` 事件。CI 以类型与源码检查双重拦截（W0 脚手架落地检查脚本）。
- AI 自己的蒙特卡洛采样使用 `decisionSeed`，与真实牌堆的洗牌种子无关；**不得**读取或反推真实剩余牌序。

### 7.2 决策种子派生

```text
decisionSeed = sha256(tableId | handId | decisionId | personaId | personaRevision | ai-policy-v1 | adaptationStateHash)
```

- 同一决策点重放必得同一动作与同一表演节奏；适应状态变化则种子变化，属预期。
- golden 必须固定 `personaRevision` 与 `ai-policy-v1`；版本变化导致种子变化，属预期。
- 测试：同种子重放 1000 个决策点逐位一致；`adaptationStateHash` 变化必须导致流不同。
- `adaptationStateHash` 与 `adaptation-v1` 版本必须记录在 `aiComputationRecorded`（system）；否则事件流无法证明重放时使用的是哪个适应状态。确定性保证限定为「相同事件前缀 + 相同投影版本 + 相同 `adaptationStateHash`」。

## 8. 下注节奏马脚（W8）

### 8.1 两段时间的分离

| 量 | 含义 | 记录位置与可见性 |
|---|---|---|
| `computeDurationMs` | isolate 内真实计算耗时（诚实测量，不表演） | 独立 `system` 事件 `aiComputationRecorded`；不作为玩法信息，不进入 public `actionApplied` |
| `performedPaceMs` | 按人格节奏分布抽样得到的**表演等待时长**，即玩家看到的下注速度 | `actionApplied`（AI 动作）payload 扩展字段，`public` —— 下注速度本身就是玩法信息 |

事件 Schema 的扩展字段定义见 [事件 Schema](event-schema.md#33-盲注与动作) §3.3 补充段。玩家自己的 `decisionDurationActiveMs` 语义不变（前台可行动时间，不含表演）。

### 8.2 节奏参数

```dart
class TellsProfile {
  final int reliabilityPermille; // P(节奏与真实行动类别相关)
  final bool inverted;           // 陈姐：反向关联
  final Map<Street, PaceBand> bandByStreet; // 各街基础节奏带
  final int bluffPauseMs;        // 诈唬/慢打前刻意停顿均值
}

/// actionClass 是 AI 内部量，不得写入任何 public 事件：
/// strongValue / marginal / bluff / fold
class PaceBand { final int minMs; final int modeMs; final int spreadMs; }
```

- `performedPaceMs` 由 `decisionSeed` 派生流从分布抽样：以 `reliabilityPermille` 概率按真实 `actionClass` 的节奏带抽样，否则按全带混合抽样；`inverted` 时按**相反**类别带抽样。
- 参考节奏带（mode）：strongValue 900ms / marginal 1800ms / bluff 2600ms（含 `bluffPauseMs` 侧重）/ fold 1200ms；`spreadMs` ±40%。各街在此基础上 ±20% 调整。数值随模拟校准可调，机制不得变。
- **可信度是人格参数**（§5.1 未列全，v1 取值）：老张 900、小王 300、阿飞 500、陈姐 800（inverted）、李工 100（刻意无信息，带内方差压缩到 ±15%）、实习生 600。
- 教学开关「马脚提示」高亮规则：本次 `performedPaceMs` 偏离该人格该街**历史中位数** ≥ 800ms 时标记「可疑节奏」；中位数窗口固定为该 `opponentId` 最近 200 手同街 `performedPaceMs`，不足 30 手不启用高亮。`bluffPauseMs` 默认 600ms。**只报偏差，不得报类别或牌力**；玩家读对读错取决于该人格可信度——这是「马脚有真有假」的实现。
- `bandByStreet` 与「各街 ±20%」是**基础带调整**，叠加顺序固定为：先按 `bandByStreet` 取基础带，再乘 0.8/1.2 的街调整系数；不得二选一。
- 回放确定性：节奏由决策种子决定，同一事件流回放得到同一节奏表现；后台恢复不补跑、不重抽样（恢复后直接呈现稳定状态，见 [事件 Schema](event-schema.md#8-冷启动恢复协议) §8）。

## 9. 验证方法（对应 AGENTS.md §8「AI」项）

### 9.1 人格可区分性

- 全 AI 桌（6 人，固定种子集 ≥ 5 个，每种子 ≥ 2000 手，hero 座位由脚本化回合驱动避免死锁）。
- 断言每个人格实测 VPIP/PFR 落在 §5.1 目标带内（实习生 ±5pp，其余 ±3pp）。
- 断言指定人格间差异：|VPIP(老张) − VPIP(小王)| ≥ 30pp、|PFR(阿飞) − PFR(小王)| ≥ 30pp、|VPIP(李工) − VPIP(实习生)| ≥ 12pp。
- 陈姐 trap 生效断言：翻牌 check-then-showdown 强牌率显著高于其他人格（≥ 1.5×李工）。

### 9.2 不可透视

- 类型边界测试：构造含他人底牌的输入对象，编译期即不可表达（工厂不提供该构造）；运行期 monkey 测试确认引擎从不查询禁用字段。
- 种子隔离测试：改变真实洗牌种子、保持决策种子不变 → 全部 AI 动作不变。

### 9.3 适应护栏

- 夹具：脚本化 hero 动作序列喂入投影，断言 30 机会前零调整、步长 ≤ 10%、单参数 ≤ 25%×strength、冷却生效、衰减使旧样本权重半衰。
- 剥削提示：每次调整至多一条提示，文案与 `adaptation-v1` 模板一致。

### 9.4 性能（isolate 内计时）

- 9 人桌、4k 次采样（equity 口径见 [PLAN.md](../PLAN.md) §2.5）：单决策计算 p95 ≤ 150ms。
- 6 人桌 p95 ≤ 100ms。超预算按 `river → turn → flop` 逐档把 T 乘以 0.5，最低到基准 25%；仍超则返回 `unavailable(computationBudgetExceeded)`，不得阻塞 UI isolate。
- 相同硬件两次运行决策耗时差异不作为正确性断言（真实计时），但 `performedPaceMs` 必须逐位可重放。

### 9.5 最低夹具

1. 169 格范围采样全覆盖 + 权重归一正确性。
2. 动作过滤：老张不可能 limp → 过滤后权重 0；小王 limp 历史保留宽范围。
3. 单挑两桶映射与翻前先行动语义（与规则表 §4.2 夹具联动）。
4. 6 人格各 1 个「决策 golden」：固定 view + 人格 + 种子 → 期望动作与 `performedPaceMs`。
5. 适应投影：事件序列 → 期望状态哈希，重放一致。
6. 马脚：`reliability/inverted` 抽象分布的统计正确性（大样本频率断言）与单点确定性断言并行。
