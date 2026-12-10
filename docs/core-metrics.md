# 正常模式核心指标定义（core-stats-v1）

> 范围：正常模式、首批五个核心指标——BB/100、VPIP、PFR、All-in EV、决策损失。
> 本文件定义统计口径，不把估算值包装成 GTO，也不以统一手数代替各指标机会分母。其余 L0～L2 指标与 L1 参考区间已按同一格式登记于 [指标目录](metrics-catalog.md)（metrics-catalog-v1），不得自行套用含义相近的公式。

## 1. 通用口径

### 1.1 数据范围

- `gameMode = normal`，`rulesVersion = normal-rules-v1`，`statVersion = core-stats-v1`。
- 辅助训练与正式统计分别投影。正式统计只包含 `eligibleForOfficialStats = true` 的手牌，不能把两者无标识合并。
- 只统计 `handStatus = completed` 的手牌。`abandoned`、恢复中的未完成手牌和事务回滚内容不进入完成手数或机会分母。
- `actionReverted` 目标动作不计入有效行为序列；补偿后的手牌仍属于辅助训练。
- 每条结果保留 `seatCount`、精确位置、归一化角色、stakes、sessionId 和模式版本；跨桌型、跨模型版本默认分组，不做无标识混合。

### 1.2 基础名词

| 名词 | 定义 |
|---|---|
| `N` | 当前指标的有效机会数，不一定等于总手数 |
| `bigBlind` | 该手配置的大盲筹码量，简称 BB；盲注变化只能发生在指定的新桌/新级别，本文件正常模式每桌固定 |
| `grossCommitted` | hero 本手所有盲注、下注、跟注和加注的历史投入总和；逐座位聚合时写 `Σ grossCommitted_i` |
| `revertedChips` | 经补偿撤销的历史投入；`effectiveCommitted = handContribution = grossCommitted - revertedChips` |
| `uncalledReturned` | 本手退还给 hero 的未跟注投注，不包含作废手牌退款 |
| `potWinnings` | hero 从主池和所有边池实际获得的奖励，包含分池和零头；与全桌 `potAwards_total` 区分 |
| `sawFlop` | hero 未在翻前弃牌且系统实际发出翻牌；翻前全下后发出的翻牌也计入。当前五个指标未使用，保留为后续指标定义 |
| `reachedShowdown` | 本手实际发生公开底牌摊牌且 hero 未弃牌。当前五个指标未使用，保留为后续指标定义 |

`stakes` 定义为 `{smallBlind, bigBlind}` 的最小单位整数对。

单 hero 手牌原始盈亏：

```text
handNetChips = potWinnings + uncalledReturned - effectiveCommitted
handNetBB = handNetChips / bigBlind
```

买入、补码和 AI 补位不计入手牌盈亏。零头按实际 winner shares 纳入 `potWinnings`，不得用浮点底池近似。

### 1.3 指标结果状态

所有指标返回统一结构，不能只返回一个数字：

```json
{
  "metricId": "vpip",
  "statVersion": "core-stats-v1",
  "status": "ok | insufficient_sample | not_applicable | unavailable",
  "numerator": 4,
  "opportunities": 6,
  "value": null,
  "unit": "ratio | bb-per-100 | bb | chips",
  "reason": null,
  "ci95": { "low": null, "high": null, "method": "wilson | session-cluster-bootstrap | none", "level": 0.95 },
  "assumptions": []
}
```

- 计数一律使用 JSON 整数；BB/100 的 `unit` 为 `bb-per-100`，决策损失为 `bb`，原始筹码为 `chips`，VPIP/PFR 为 `ratio`。

- `not_applicable`：没有适用机会，例如没有全下节点的 All-in EV；不得写成 0。
- `insufficient_sample`：有机会但未达到该指标展示门槛，保留原始计数。
- `unavailable`：依赖模型、版本或数据缺失，不能计算；必须给原因。
- `ok`：达到衍生值展示门槛，不自动代表统计显著或可进入漏洞榜。
- 任何比例或均值的分母为 0 时都返回 `not_applicable`，不得返回 0、Infinity 或 NaN。

### 1.4 v1 样本护栏

以下是**产品保守展示配置**，不是显著性证明；每个筛选切片独立计算机会数。

| 指标 | 衍生值展示条件 | 更强结论条件 | 置信区间 |
|---|---|---|---|
| BB/100 | `N >= 100` 完成手牌 | 趋势描述需 `N >= 500` 且至少 10 个 sessions；不作为独立漏洞证据 | 满足趋势条件时做 session cluster bootstrap |
| VPIP / PFR | `N >= 30` 有效翻前手牌 | 画像标签需 `N >= 200`；每个位置切片分别满足 | 展示衍生值时给 Wilson 95% 区间 |
| All-in EV | `availableAllInHands >= 20` 且 `allInCoverage >= 80%` | 趋势描述需 `availableAllInHands >= 100` 且覆盖率 >= 80%；不进入漏洞排行 | v1 不给总体置信区间，显示样本量与覆盖限制 |
| 决策损失 | 至少 30 个成功估算决策 | 漏洞排行需至少 200 个且估算覆盖率 >= 80%，并满足对应切片条件 | v1 不给 CI；必须展示模型假设，统计 CI 不能覆盖模型误差 |

原始手数、原始盈亏和分子/分母在任何样本量下都可展示。数值展示保留 1 位小数，内部计算不得先四舍五入。实际筹码始终为整数；equity、期望净值、候选 EV 和决策损失按 [事件 Schema](event-schema.md#23-数值编码) 使用最简有理数或带版本的定点表示，不得在持久化前整数化或二进制浮点化。

## 2. BB/100

### 2.1 定义

```text
bb100 = 100 * sum(handNetBB_i) / N
```

`N` 为筛选后的正常完成手牌数。固定盲注时等价于：

```text
bb100 = 100 * sum(handNetChips_i) / (bigBlind * N)
```

跨不同盲注桌合并时使用逐手归一化后的 `handNetBB` 求和，并保留 stakes 拆分；不得先把不同盲注筹码直接相加再除以任意一个 BB。

配套原始指标：

- `rawProfitBB = sum(handNetBB_i)`，样本量 >= 1 即可展示；
- `hands = N`，只包含正常完成手牌。

### 2.2 置信区间

达到 `N >= 500` 且至少 10 个 sessions 后：

1. 以 `sessionId` 为 cluster，有放回抽取相同数量的 sessions，抽中的 session 带上其全部手牌；重复抽中就重复计入。
2. 每次重采样按 `100 * sum(handNetBB) / sum(hands)` 重算 BB/100。
3. 进行 2000 次，取结果的 2.5% 和 97.5% 分位；分位数使用线性插值（`quantile(p, sorted) = sorted[floor((n-1)p)] + ((n-1)p - floor((n-1)p)) * (sorted[ceil((n-1)p)] - sorted[floor((n-1)p)])`）。
4. 随机种子由 `canonical(StatQuery) + statVersion + "bb100-bootstrap"` 确定，保证重投影一致。

该方法只处理部分 session 内相关性，不能证明盈利必然持续，也不能消除对手、桌型和策略变化造成的偏差。

### 2.3 手工夹具

BB = 100，三手 `handNetChips` 分别为 200、-50、100：

```text
handNetBB = 2.0, -0.5, 1.0
rawProfitBB = 2.5BB
bb100 = 100 * 2.5 / 3 = 83.333...
```

测试可断言未舍入计算值；UI 因 `N = 3 < 100` 返回 `insufficient_sample`，只展示 3 手和 +2.5BB，不展示 83.3 的正式衍生值。

## 3. VPIP

### 3.1 定义

```text
vpip = voluntarilyInvestedPreflopHands / preflopOpportunityHands
```

- 分母：所有有效发牌且正常完成、hero 被发到底牌的手牌，包含 BB 无人加注直接收池、其他玩家先弃牌导致 hero 无需动作，以及强制盲注全下。v1 采用这一常见 HUD 口径；若未来改用「必须有实际决策」分母，必须另建指标，不能共用参考区间。
- 分子：hero 在翻前自愿投入至少 1 个额外筹码的手牌，包括主动跟注、下注、加注、SB 主动补齐和短全下。
- 仅 post SB/BB、BB 无人加注时 check、被强制盲注全下都不算 VPIP；一旦有自愿跟注或加注即算，同一手只计一次。

### 3.2 边界

- SB 在未加注底池补齐差额：VPIP = 1，PFR = 0。
- BB 面对加注选择跟注：VPIP = 1；SB 弃牌、BB 无需动作直接收池时分母计 1、分子计 0。
- hero 先加注后弃牌：VPIP = 1。
- 教学撤销的目标动作从有效序列移除；该手仍只进入辅助训练统计。

### 3.3 区间与分片

使用 `N = preflopOpportunityHands`，以 Wilson score interval、`z = 1.96` 计算比例 95% 区间。区间只是二项近似，多 session 强相关样本应同时展示 session 数和限制。

## 4. PFR

### 4.1 定义

```text
pfr = preflopRaiseHands / preflopOpportunityHands
```

- 分母与 VPIP 完全相同，确保两者可比较。
- 分子：hero 在翻前执行至少一次 `raise` 的手牌；完整加注和短全下加注均算，同一手只计一次。
- 盲注 post、check 和 call 不算 PFR。PFR 是 VPIP 的子集，任何有效夹具都必须满足 `PFR <= VPIP`。

### 4.2 VPIP / PFR 联合夹具

| 手牌 | hero 翻前行为 | VPIP | PFR |
|---|---|---:|---:|
| 1 | BB，无人加注，check | 0 | 0 |
| 2 | SB，未加注，主动补齐 | 1 | 0 |
| 3 | 直接弃牌 | 0 | 0 |
| 4 | 面对单次加注，跟注 | 1 | 0 |
| 5 | 未加注，主动 open raise | 1 | 1 |
| 6 | 面对单次加注，首次自愿动作即 3-bet | 1 | 1 |

结果：`VPIP = 4/6`，`PFR = 2/6`。原始计数全部保留；因 `N = 6 < 30`，UI 返回 `insufficient_sample`，不显示画像标签。

## 5. All-in EV

### 5.1 含义与限制

All-in EV 只校正**指定全下节点之后尚未发出的公共牌**，不校正全下前行动、发到底牌、对手选择或其他运气。原始盈亏、条件期望盈亏和实际减期望的差值必须分开命名。

v1 为可解释和可精确回放，只计算以下 eligible hand：

1. hero 已全下且至少一名对手跟注；
2. 全下处理后不再有任何下注动作（其他未弃牌玩家可以保留未投入筹码）；
3. 最终发生摊牌，所有未弃牌玩家底牌可见，且底池和未跟注退回可完整重建；
4. 全下节点在翻牌、转牌或河牌。v1 翻前全下返回 `unavailable(reason = preflopEnumerationNotEnabled)`，不得偷偷用少量抽样冒充精确值。河牌全下没有剩余公共牌，`allInLuckDelta` 恒为 0，仍可纳入 eligible 但应在展示中标注「无剩余发牌」。

### 5.2 计算

在全下节点、剩余公共牌尚未发出时：

- `C`：hero 的 `effectiveCommitted`；
- `R`：hero 的 `uncalledReturned`；
- **信息集**：All-in EV 是事后 system/postmortem 计算，使用**最终已摊牌玩家的真实底牌** + 全下时点已公开公共牌；不得使用未来公共牌顺序，不得进入实时 AI/UI。实时路径只展示 `unavailable` 或估算，不展示精确枚举结果。
- 对每个主池/边池 `p`，先完成未跟注退回并确定 `potAmount_p`，再以已摊牌底牌和公共牌排除已知牌，**精确枚举**剩余公共牌组合；对 hero 不满足 `contribution ≥ level` 的池，`equityHero(p) = 0`，其 `potAmount_p` 不进入求和；
- `equityHero(p)` 为 hero 在该池的平均获胜份额，平局按获胜人数和规则零头的期望份额计算。零头若依赖按钮，枚举时必须按同一规则计算，不能简单把零头平均到所有玩家。

```text
expectedNetChips = R + sum_p(equityHero(p) * potAmount_p) - C
actualNetChips = R + actualPotWinnings - C
allInLuckDeltaChips = actualNetChips - expectedNetChips
```

展示指标：

- 单手 `allInExpectedNetBB = expectedNetChips / bigBlind`，单手 `allInLuckDeltaBB = allInLuckDeltaChips / bigBlind`；
- 切片 `allInExpectedNetTotalBB = sum(expectedNetChips_i / bigBlind_i)` 与 `allInLuckDeltaTotalBB = sum(allInLuckDeltaChips_i / bigBlind_i)`，只覆盖 available hands；
- `eligibleAllInHands`：满足 §5.1 条件 1–4 的手牌（结构上符合）；`availableAllInHands`：`allInEvaluated(status = available)` 的手牌（成功评估）；`calledAllInHands`：hero 全下且至少一名对手跟注的全部已识别手牌，不含无人跟注直接收池。
- `allInCoverage = availableAllInHands / calledAllInHands`；`structuralEligibilityRatio = eligibleAllInHands / calledAllInHands`。结构不符的手也必须写 `allInEvaluated(status = structurallyIneligible, reason)`，否则 `structuralEligibilityRatio` 无数据源。
- `allInCoverage` 是展示与趋势门槛的主口径；`structuralEligibilityRatio` 只用于披露「有多少手结构上符合」，不得替代 `allInCoverage` 作为展示条件。

不得把非 eligible 手牌的实际盈亏静默混入 `allInExpectedNetTotalBB`，也不得把该子集称为全样本调整盈亏或宣称 All-in EV 已剔除全部运气。若未来提供全样本 `AdjustedNetBB`，必须单独定义非 eligible 手牌和 missing 的处理规则。

All-in EV 投影只消费 `allInEvaluated(status = available)` 事件；事件由 `evaluatorVersion` 固定的枚举器生成。重算必须提升 `statVersion` 或 `evaluatorVersion` 并全量重投影。

### 5.3 手工夹具

BB = 100。hero 与一名对手在转牌全下，hero 本手总投入 `C = 1000`，无退回，底池为 2000；精确枚举剩余一张河牌后 hero equity = 75%。

```text
expectedNetChips = 0.75 * 2000 - 1000 = 500 = +5.0BB
```

- 若实际获胜：`actualNet = +10.0BB`，`allInLuckDelta = +5.0BB`。
- 若实际落败：`actualNet = -10.0BB`，`allInLuckDelta = -15.0BB`。
- 两种情况的条件期望都为 +5.0BB，但实际原始盈亏完全不同，必须分开存储和展示。

## 6. 决策损失

### 6.1 单决策定义

在同一决策信息集下，固定对手范围、后续策略、合法候选动作集合和评估策略版本：

```text
estimatedDecisionLossBB_i =
  (max EV(候选动作) - EV(玩家实际所选动作)) / bigBlindAmount
```

- 候选集合由 `candidatePolicyVersion` 固定，至少包含：`fold`、`call`、`0.5 × pot`、`0.75 × pot`、`1 × pot`、`all-in`；若实际加注不在上述档位，额外加入实际加注额。候选集合先按当前决策点的合法动作过滤，不存在的动作不参与比较；集合必须包含实际动作，且只对该集合比较结论。
- `EV` 为**净筹码**（fold = 0，从决策点起算）；`evChips` 与 `lossBB` 分开字段，`lossBB` 由未舍入 EV 计算。EV 与 `bigBlindAmount` 使用相同筹码单位；计算保留内部精度，展示才保留 1 位小数。
- 写入事件时使用**最简有理数**（如 `{numerator: "39", denominator: "10"}`），不得用固定分母 100 的未约分形式；定点展示另设 `displayScale` 与舍入声明，不能与精确有理数混称。
- 最优候选损失为 0，不使用含义不明的「次优备选」。
- 候选 EV、范围、策略和动作集合由 `poker_ai` 的显式 `modelVersion / rangeVersion / rangePolicyVersion / policyVersion / candidatePolicyVersion` 提供。没有可靠评估时记 `unavailable`，不能默认为 0。

本文件只定义指标和聚合，**不把上述公式冒充反事实 solver**。EV 引擎必须另行提供可测试的范围与后续策略实现，并满足逐街独立、无未来底牌/牌堆泄露的约束。

### 6.2 聚合

```text
decisionLossTotalBB = sum(estimatedDecisionLossBB_i)
decisionLossMeanBB = decisionLossTotalBB / estimatedDecisionCount
estimateCoverage = estimatedDecisionCount / eligibleDecisionCount
```

- `eligibleDecisionCount`：在评估策略**事先声明的适用范围**内、至少有两个不同合法选择的全部 hero 决策点数。**范围内**的模型不支持、范围缺失、数据缺失或计算失败仍计入分母，不能失败后改标为不适用；**范围外**（翻前、多人、未定义动作序列）计入 `outOfScopeDecisionCount`，不计入分母。未生成评估事件的范围内决策也要从动作日志补齐分母。
- 评估范围由 `policyVersion` 固定，范围外决策单独记录 `outOfScopeDecisionCount` 并披露，不能与不可用决策混为一类。
- `decisionLossTotalBB` 在覆盖率不足 100% 时只是**已估算部分合计**，界面必须标为 `observedEstimatedDecisionLossBB` 并同时展示覆盖率，不得称为全样本总损失。
- 分街聚合只对该街决策求和，不声称跨街联合最优。
- 不同 `modelVersion / rangeVersion / rangePolicyVersion / policyVersion / candidatePolicyVersion` 默认分组；跨版本汇总必须重算旧决策或明确标为混合版本，不得静默平均。
- 漏洞排行按 `decisionLossMeanBB` 排序；**v1 不给 CI**。若未来提供区间，必须定义按 hand/session 聚簇的区间算法与确定性种子，并明确其不覆盖模型误差。`decisionLossTotalBB` 只作描述；排序前必须满足 §1.4 的决策数、覆盖率和对应切片机会条件。**全局至少 200 个成功估算决策，且每个切片至少 30 个**，才参与排行；否则显示 `insufficient_sample`。VPIP/PFR 只能作为证据，不因偏离某个参考值就直接折算成 EV 损失。

### 6.3 手工夹具

> 本夹具为**公式夹具**：直接注入候选净 EV，不经过 `candidate-policy-v1` 生成器；生产路径的六元候选集与生成规则见 [决策 EV 估算规格](decision-ev-spec.md) §2 / §10.3。

BB = 100，某决策的候选净 EV 为：fold = 0、call = 80、minRaise = 60：

- hero 选择 fold：最佳为 call，损失 `(80 - 0) / 100 = 0.8BB`。
- hero 选择 call：损失 `0.0BB`。
- 若另一决策损失为 0.4BB，则两次合计 1.2BB、平均 0.6BB；若第二次评估不可用，则只能聚合第一次，并把覆盖率记为 1/2。

## 7. 查询、版本与重投影

- 先应用时间、模式、桌型、位置、stakes、辅助资格等筛选，再在结果内按 `(tableId, handStarted.seq)` 升序应用 `lastNHands`（取最后 N 手），最后计算各指标自己的机会分母。
- 同一指标在不同筛选切片独立判断样本状态，不能用全库手数替代切片机会数。
- `statVersion` 或参考配置变化必须重投影；原始玩法事件不变。
- 缓存键包含规范化 `StatQuery`、`statVersion` 和 `dataVersion`；百分比或 BB 的展示舍入不得参与缓存事实值。
- 重投影后必须同时核对：完成手数、机会数、原始分子、衍生值、覆盖率、不可用原因和 CI 方法。

## 8. 最低一致性测试

1. 本文件所有手工夹具，以及 `PFR <= VPIP`、手数与机会分母非负。
2. 盲注不同桌型的归一化、位置切片、辅助/正式隔离、撤销动作排除。
3. 不足样本、无机会、模型不可用、翻前 All-in EV 未启用分别返回正确状态，不能全部变成 0。
4. 多人和边池 All-in EV 的精确枚举、平局与按钮零头、原始/期望/差值守恒。
5. 决策候选包含实际动作、不可用覆盖率、模型版本分组和离散加注边界。
6. 全量投影与增量投影一致，重复事件/重复恢复不会重复计数，固定 bootstrap 种子结果一致。
7. 单挑 SB 50 / 短 BB 40 全下、最高投入者弃牌、走牌与短 BB、撤销边界（`streetAlreadyAdvanced`）分别返回正确状态与金额。
8. `eligibleForOfficialStats` 初值、辅助事件置 false、快照恢复后保持 false。
9. `stateHash` 自引用排除、`active_tables.snapshot_hash = snapshots.state_hash`、golden 归一化字段。
