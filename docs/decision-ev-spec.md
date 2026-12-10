# 决策 EV 估算规格（decision-ev-v1）

> 状态：正常模式 v1 决策盈亏（W7）与实时教学估算的实施基线，落实 [核心指标定义](core-metrics.md#6-决策损失) §6 的公式与 [AGENTS.md](../AGENTS.md) §5「v1 决策盈亏口径」。
> 定位：**估算，不是 solver**。同一决策信息集下固定对手范围、响应模型、后续策略和候选集合，估算各候选动作 EV；所有简化必须显式声明并进入假设摘要。
> 范围模型与弃牌曲线复用 [AI 策略引擎规格](ai-policy-spec.md)（ai-policy-v1）。本文件回答 [core-metrics.md](core-metrics.md) §6 遗留的问题：「EV 引擎必须另行提供可测试的范围与后续策略实现」具体是什么。
> **v1 范围收窄**：响应模型只覆盖「单挑、翻后」；翻前、多人（>2 人）以及动作过滤未定义的公开动作序列返回 `unavailable`，不得用单挑曲线外推。

## 1. 版本标识

| 版本 | 含义 |
|---|---|
| `decision-ev-v1` | EV 估算算法（响应模型、后续策略假设、数值化） |
| `candidate-policy-v1` | 离散候选动作集合规则（§2） |
| `rangePolicyVersion = ai-policy-v1` | 对手范围与动作过滤算法版本 |
| 范围输入版本 | `preflop-chart-v1` / `persona-v1.r<N>`（经动作过滤），随 `rangeVersion` 记录 |

算法语义变更提升 `decision-ev-v1` → `decision-ev-v2` 并重投影；候选集合变更提升 `candidate-policy-v1`。两者独立记录于 `decisionEvaluated`。

## 2. 候选集合（`candidate-policy-v1`）

### 2.1 定义

在 hero 决策点构造候选集合，每个候选是「to 值」目标：

| 候选 | 语义 | 备注 |
|---|---|---|
| `fold` | 弃牌 | 任何局面都生成；EV 恒为 0（净基准，见 §6.1） |
| `checkOrCall` | `toCall = 0` 时为 check，否则 call（短筹码含全下跟注） | 与规则表 §6.2 语义一致 |
| `bet50` / `bet75` / `bet100` | `raiseTo(f) = currentBet + f × (potNow + toCall)`，`f = 0.5 / 0.75 / 1.0` | 面对下注时即 raise-to 语义 |
| `allIn` | `to = maxTo = ownStreetContribution + stack` | 必须包含本街已有投入 |

- `potNow = Σ 所有玩家 handContribution`（决策时点，未做未跟注退回；退回在结算时由引擎处理）。
- **取整规则**：`targetTo = floor(currentBet + f × (potNow + toCall))`；所有 `to` 值必须是整数筹码。`targetTo > maxTo` 时并入 `allIn`；`targetTo` 不满足最小加注且不是全下时剔除；`allIn` 与某个 bet 档 `to` 相同则去重。
- **弃牌率档位**以 `targetTo / potNow` 的比值分桶：`≤1/3、≤2/3、≤1×、>1×`；`allIn` 按其 `targetTo / potNow` 实际比值归档。响应分桶必须使用同一有效注额口径。
- 候选必须**先经过规则合法性过滤**（[正常模式规则表](normal-mode-rules.md#6-合法动作与最小加注) §6）：非法的剔除；`bet75/bet100` 超过玩家筹码上限时并入 `allIn`；`allIn` 与某个 bet 档 `to` 相同则去重。
- hero 实际所选动作若不在集合中（如加注到非档位值），**必须**追加为独立候选；结论只对该集合有效。
- 有效候选 ≥ 2 才构成可评估决策点（`eligibleDecisionCount` 口径与 [core-metrics.md](core-metrics.md#62-聚合) §6.2 一致）。

### 2.2 依据

与 [AGENTS.md](../AGENTS.md) §5「至少包含 fold、call、0.5×pot、0.75×pot、1×pot、all-in」一致；本文件补充了 pot 定义、raise-to 公式、取整、档位分桶与去重规则，实现不得另行发挥。

## 3. 对手范围模型

- 每个未弃牌对手独立建模，范围为 [ai-policy-spec](ai-policy-spec.md#43-动作过滤构建对手当前范围) §4.3 的 `actionFiltered`（人格基线 ∩ 公开动作过滤）。
- 不得使用 hero 不可见信息：对手真实底牌、真实剩余牌堆、`rngState`、他人 `owner` 事件一律禁止进入输入。
- 多人底池：各对手范围独立维护；采样时**整组联合抽样**全部对手底牌（见 §6.1），同一迭代内在同一块剩余公共牌上评估，摊牌与边池由 §6 的引擎解析保证正确。
- v1 动作过滤只覆盖 open / 面对 open 跟注 / 3-bet / limp / blind complete；其他公开动作序列（4-bet、3-bet call、limp-call、翻后 check-raise 等）返回 `unavailable(actionFilterNotDefined)`，不得用统一缩放近似。
- v1 不提供玩家手动编辑范围；`userAssumed` 语义保留，界面的范围假设为只读摘要（待确认项见 [decisions.md](decisions.md) Q-01）。

## 4. 对手响应模型

对 hero 的每个下注/加注候选 `b`（`targetTo` 值），只对**未弃牌、未全下且仍有行动权**的对手 i 抽响应：

```text
p_fold(i) = foldCurve(persona_i)[bucket(b.targetTo / potNow)]   // 千分比 → 概率
响应 ∈ { fold, call }；v1 假设对手不会再加注
```

- `foldCurve` 取该对手人格的 [弃牌曲线](ai-policy-spec.md#53-供-ev-使用的弃牌曲线foldcurve)（`persona-v1`）。
- **v1 范围**：`foldCurve` 只定义「单挑、翻后」；翻前、多人（>2 人）场景返回 `unavailable(foldCurveNotDefined)`，不得用单挑曲线外推。
- **弃牌概率只按人格弃牌曲线与注额档位，不按对手具体底牌强度调整**；这是 v1 的已声明简化，必须写入假设摘要。
- **已全下玩家不参与响应抽样**：他们固定进入后续发牌与边池结算，不生成 fold/call，也不产生「全部弃牌」概率。
- **对手适应状态不参与响应模型**：hero 被剥削改变的是对手对自己的下注策略，v1 估算不反演「对手此刻对我适应后的曲线」；这是已声明的简化，必须写入假设摘要。
- 多人响应：各对手独立响应；`P(全部弃牌) = Π p_fold(i)`（独立近似，声明项）。
- 跟注金额 = `min(需补足额, 对手剩余筹码)`；对手短筹码全下跟注、边池构造与未跟注退回**不手工计算**，交给 §6 的引擎解析。

### 4.1 当前街收官模型

hero 行动后，当前街必须按以下确定性模型关闭，关闭后才能发剩余公共牌：

| hero 动作 | 剩余玩家行为 | 收官条件 |
|---|---|---|
| `check` | 所有未弃牌、未全下玩家依次 check | 所有有行动权玩家都已 check |
| `call` | 所有未弃牌、未全下玩家依次补齐到 `currentBet`；筹码不足者全下跟注 | 所有有行动权玩家都已 match 或全下 |
| `bet` / `raise` | 按 §4 对每个有行动权的对手抽 fold/call；call 金额为 `min(需补足额, 剩余筹码)` | 所有对手已 fold 或 call |
| `fold` | 不产生后续行动 | 立即结束本手 |

- 已全下玩家不进入上表；他们固定进入边池与摊牌解析。
- 本模型**不允许**当前街再出现加注；这是 v1 的已声明简化，必须写入假设摘要。
- 当前街关闭后，才进入「剩余公共牌 → 未跟注退回 → 边池 → 摊牌与零头」的引擎解析。

## 5. 后续策略假设（check-to-showdown）

- 本街之后，**所有未弃牌玩家 check 到摊牌**：不再有下注、加注、弃牌与诈唬。
- 偏差方向与幅度取决于候选、牌力和范围：对手不再加注可能高估诈唬，也可能低估强牌从后续加注中获得的额外价值；对 fold 损失的影响同样取决于候选和范围。**必须逐决策展示该简化假设，不得声称固定方向。**
- 允许逐街独立估算（每次只解决当前街），**不支持跨街联合最优**；跨街结论不得展示。

## 6. EV 计算

### 6.1 蒙特卡洛主循环

对每个候选 c，迭代 t = 1..T：

1. 按**规范化座位顺序**（座位号升序）为所有未弃牌、未全下对手**整组联合采样**底牌；若出现重复牌则整组重抽，最多 100 次，超过返回 `unavailable(samplingRejectionExceeded)`。固定子流派生与座位顺序，保证同一 `evSeed` 可重放。
2. 若 c 是下注/加注：按 §4 对每个有行动权的对手抽响应，构造响应后的投注状态；已全下玩家不抽响应。
3. **剩余公共牌从「不可见牌集合」均匀重采样**（52 − hero 底牌 − 已发公共牌 − 本迭代对手采样底牌），与真实牌堆无关。
4. 用 `poker_core` 的真实引擎解析：check-to-showdown 打完剩余街 → 未跟注退回 → 边池 → 摊牌与零头分配。
5. 记录 hero 结束筹码 `S_t`。

```text
EV(c)    = mean(S_t) − heroCurrentStack   // 净基准：从决策点起算，筹码最小单位
EV(fold) = 0                               // 精确值，不参与模拟
estimatedDecisionLossBB = (max_c EV(c) − EV(所选动作)) / bigBlindAmount
```

- **必须复用 `poker_core` 引擎解析每个迭代**，不得在 EV 模块重写一套摊牌/边池/零头数学——这是防止双实现漂移的硬边界，也是平局、奇数筹码、短全下自动正确的原因。
- 每次迭代结束校验筹码守恒（引擎不变量）；守恒失败该迭代作废并计数，失败率 > 0.1% 时整次估算返回 `unavailable(engineInvariantViolation)`。

### 6.2 迭代数与预算

| 街 | 基准 T | 说明 |
|---|---|---|
| 翻牌 | 1500 | 需采样底牌 + 2 张公共牌 |
| 转牌 | 3000 | 需采样底牌 + 1 张公共牌 |
| 河牌 | 10000 | 只采样底牌 |
| 翻前 | — | v1 不覆盖，返回 `unavailable(foldCurveNotDefined)` |

- 未弃牌对手 ≥ 6 时 T × 0.5（9 人桌预算）。
- 总预算：单决策全部候选 p95 ≤ 250ms（isolate 内，6 人桌基准）。超预算按 `river/turn/flop/preflop 顺序 × 0.5` 降 T 至基准的 25%，仍超则返回 `unavailable(computationBudgetExceeded)`，不得阻塞 UI、不得静默降低候选集合。
- **精确枚举工作量**：`leafCount = 无冲突联合底牌数 × 每个赋值的合法 runout 数 × 响应分支数`。当 `leafCount ≤ 5000` 时，v1 **必须用精确枚举**替代蒙特卡洛（确定性）；若原始底牌乘积 ≤ 5000 但 `leafCount` 因 runout/响应分支超限，仍走 MC。夹具用它校验 MC 收敛（§10）。
- **测试覆盖**：需要 MC 的夹具必须显式传 `methodOverride = monteCarlo`（仅测试路径可用）；生产路径禁止覆盖，`leafCount ≤ 5000` 时必须精确枚举。

### 6.3 种子与确定性

```text
evSeed = sha256(decisionId | modelVersion | rangeVersion | rangePolicyVersion
                 | candidatePolicyVersion | decision-ev-v1 | rngConfigHash)
```

- **随机配置**：PRNG 固定为 `splitmix64`；种子取 SHA-256 前 64 bit，按大端解释；每候选的采样流以候选名作域分隔派生；对手按座位号升序、公共牌按 drawIndex 升序遍历。上述配置进入 `rngConfigHash`，并记录在 `decisionEvaluated`。
- 每候选的采样流从 `evSeed` 派生；同一决策重放逐位一致。
- golden 必须固定 `modelVersion` / `rangeVersion` / `rangePolicyVersion` / `candidatePolicyVersion` / `rngConfigHash`；版本变化导致种子变化，属预期。
- 蒙特卡洛结果因此**可重现但非解析精确**：界面必须标「估算」，与精确枚举结果的允许偏差见 §10 夹具。
- **确定性保证限定为**：相同状态、种子、方法、T、模型集合和随机配置；任一变化都必须记录新版本，不得声称逐位一致。

### 6.4 数值化

- 内部计算使用筹码整数与有理数均值（`Σ S_t / T`），**不得中途取整**。
- 写入事件的 `EV` 与损失使用**最简有理数**（如 `{numerator: "39", denominator: "10"}`），不得用固定分母 100 的未约分形式；`evChips` 与 `lossBB` 分开字段，`lossBB` 由未舍入 EV 计算。
- 若 UI 需要定点展示，另设 `displayScale = 100` 与舍入方式（半边幅值四舍五入、符号保持），仅用于展示，不改变存储值；定点近似必须声明为独立编码类型，不能与精确有理数混称。
- 展示保留 1 位小数，界面注明「估算」；禁止展示 2 位以上小数或宣称精确。

## 7. 适用范围与不可用

### 7.1 eligible（计入 `eligibleDecisionCount`）

hero 的行动决策点、未全下、有效候选 ≥ 2、手牌状态正常（未作废、非恢复中），且响应模型/动作过滤在 v1 范围内。

### 7.2 outOfScope（计入 `outOfScopeDecisionCount` 并披露）

1. 非 hero 决策点（AI 行动、系统事件）；
2. hero 已全下后的任何决策点；
3. 有效候选 < 2（只有一种合法选择）；
4. `assistanceMode` 无关——正式与辅助统计都计算损失，资格口径只影响归属（[core-metrics.md](core-metrics.md#11-数据范围) §1.1）。

### 7.3 unavailable（必须带原因）

| 原因 | 触发 |
|---|---|
| `rangeMissing` | 某对手人格缺失或范围过滤后为空 |
| `foldCurveNotDefined` | 翻前、多人（>2 人）等 v1 未定义响应模型的场景 |
| `actionFilterNotDefined` | 公开动作序列超出 v1 动作过滤覆盖范围 |
| `samplingRejectionExceeded` | 整组联合采样 100 次仍撞牌 |
| `computationBudgetExceeded` | §6.2 降级后仍超预算 |
| `engineInvariantViolation` | 迭代守恒失败率 > 0.1% |
| `dataMissing` | 决策点状态无法重建 |

任何 unavailable 都不得回退为 0 或近似值；覆盖率口径见 [core-metrics.md](core-metrics.md#62-聚合) §6.2。

## 8. 记录、展示与隔离

### 8.1 事件衔接

- 实时展示 → `realtimeDecisionEvShown`（[事件 Schema](event-schema.md#35-教学与决策评估) §3.5，owner，动作前，同评估版本只记首次）。
- 动作确定后 → `decisionEvaluated`（owner，含 `decisionId / status / modelVersion / rangeVersion / rangePolicyVersion / policyVersion / candidatePolicyVersion / method / iterationCount / opponentModels / rngConfigHash / evChips / lossBB / 损失或 unavailable 原因`）。

### 8.2 `modelVersion` 与分组

`modelVersion = "<personaId>@persona-v1.r<N>"`（对手人格参数版本）、`rangePolicyVersion = ai-policy-v1`、`policyVersion = decision-ev-v1`、`candidatePolicyVersion = candidate-policy-v1` 四个独立字段进入统计分组，不得拼成单一字符串；`opponentModels` 按座位号升序记录每个对手的 `{seat, opponentId, personaId, personaRevision, rangeHash}`。跨版本汇总必须重算或明确标注混合（[core-metrics.md](core-metrics.md#62-聚合) §6.2）。

### 8.3 假设摘要（界面必展示）

固定模板，内容随估算生成：`对手范围 = {人格名}×动作过滤 | 响应 = 弃牌曲线×{档位}（与底牌无关） | 对手不再加注 | 本街后 check 到摊牌 | method={精确枚举/蒙特卡洛} | T={值} | rngConfigHash={值}`。

### 8.4 实时与全信息隔离

- 实时路径只使用 hero 可见信息；含对手真实底牌的**全信息复盘对照**走专门 postmortem 读取器，命名必须区分（如 `fullInfoReviewLossBB`），不得与 `estimatedDecisionLossBB` 混用同一指标名或图表（[AGENTS.md](../AGENTS.md) §5、[事件 Schema](event-schema.md#22-可见性) §2.2）。
- 全信息对照 v1 只做「所选动作 vs 最优候选」的 equity 差对照展示，不回写统计。

## 9. Equity 直播条（支柱 C）

- 复用 §3 范围模型与 §6 采样/枚举设施，定义**期望底池份额**（不是「赢得任意底池」的事件概率）：

```text
heroEquity = Σ_p E[heroShare_p] × potAmount_p / Σ_p potAmount_p
```

- `E[heroShare_p]` 是 hero 在池 p 的期望获胜份额，含平分与零头；hero 无资格参与的边池 `E[heroShare_p] = 0`，其 `potAmount_p` 仍进入分母（展示的是「全桌底池中 hero 的期望份额」）。若产品只想展示获胜概率，必须另设指标名（如 `heroWinProbability`），不得与 equity 混用。
- 假设摘要同 §8.3（无响应模型项）；展示 1 位小数百分比 + 「估算」标识。
- 每次实际展示写 `realtimeEquityShown`（owner）；「实质变化」阈值与去重规则按 [事件 Schema](event-schema.md#35-教学与决策评估) §3.5 执行。
- 性能：独立预算 p95 ≤ 120ms（9 人桌 T=4000，[PLAN.md](../PLAN.md) §2.5），isolate 内运行。

## 10. 最低夹具

### 10.1 河牌手算例（精确枚举基准）

BB = 100。河牌，hero 先行动，`toCall = 0`；`potNow = 1000`；hero 当前 stack = 500。

- 对手范围：10 个等权组合；hero 对全范围胜率 40%。
- 响应模型（独立于底牌）：对手弃牌 7/10，跟注 3/10；hero 对跟注范围的胜率仍为 40%（与全范围一致）。
- 候选：`check`；`bet500`（0.5×pot，同时即 all-in，档位 ≤2/3）；`bet75/bet100` 超筹码并入 all-in 去重。

```text
EV(check)          = 0.4 × 1000 = 400
EV(bet500 = allIn) = 0.7 × 1000 + 0.3 × (0.4 × 2000 − 500) = 700 + 90 = 790
EV(fold)           = 0
最优 = bet500；hero 选 check → 损失 = (790 − 400) / 100 = 3.9BB
```

断言：精确枚举得到上述值；`decisionEvaluated` 记录 `evChips = 790`、`lossBB = {numerator: "39", denominator: "10"}`；假设摘要含「对手不再加注 / check 到摊牌 / 弃牌与底牌无关」。

### 10.2 MC 收敛

同 10.1 局面用 `decision-ev-v1` 蒙特卡洛（T = 100000，固定 `evSeed`，`methodOverride = monteCarlo`）：对全部候选，`|EV_MC − EV_exact| ≤ 3 × SE`，其中 `SE` 由样本方差估计；同种子两次运行逐位一致。固定种子用于逐位回归，统计收敛不使用无依据的固定 0.05BB。

### 10.3 候选集合边界

- 短筹码：stack 300、pot 1000、本街已投入 100 时，`maxTo = 100 + 300 = 400`；`bet50 = 500 > 400` → 并入 allIn；`allIn to = 400`，档位按 400/1000 = 0.4 → ≤2/3 桶。
- 面对下注：`potNow = 1000`、`currentBet = 200`、`toCall = 200`、`f = 0.5` → `raiseTo = 200 + 0.5 × (1000 + 200) = 800`，不是 500。
- 奇数底池：`potNow = 1001`、`f = 0.5` → `floor(500.5) = 500`；取整后必须重新做最小加注与去重校验。
- hero 实际加注到 620（非档位）→ 候选集追加 `bet620`，且比较结论只对该 7 元集合有效。
- `toCall = 0` 时无 `call` 候选（check 即 call 语义），`fold` 仍生成且 EV 精确等于 0（净基准）。

### 10.4 单挑短筹码与全下

- 单挑、一名对手短全下跟注：迭代解析必须由引擎产生退回与边池，hero EV 与手工枚举基准差 ≤ 3 × SE。
- 决策前已有全下玩家：该玩家不参与 fold/call 抽样，固定进入边池与摊牌。
- 多人（>2 人）响应模型 v1 不覆盖，返回 `unavailable(foldCurveNotDefined)`；多人夹具留到 v2 定义响应模型后再启用。

### 10.5 不可用

- 对手人格缺失 → `unavailable(rangeMissing)` 且该决策计入 `eligibleDecisionCount`（覆盖率分母），损失不产出数值。
- 翻前或多人（>2 人）→ `unavailable(foldCurveNotDefined)`，不得用单挑曲线外推。
- 公开动作序列超出 v1 动作过滤 → `unavailable(actionFilterNotDefined)`。
- 整组联合采样 100 次仍撞牌 → `unavailable(samplingRejectionExceeded)`。
- 人为压低预算 → `computationBudgetExceeded`，且不得出现部分候选有值部分缺失的混合状态。
