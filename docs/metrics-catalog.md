# 指标目录（metrics-catalog-v1）

> 状态：[核心指标定义](core-metrics.md)（core-stats-v1）所要求的「版本化指标目录」完整化。首批五个指标（BB/100、VPIP、PFR、All-in EV、决策损失）的公式、护栏与夹具**仍以 core-metrics.md 为准**，本文件不重复定义，只登记其余 L0/L1/L2 指标。
> 版本策略：本目录与 core-metrics 同属 `statVersion = core-stats-v1`；新增指标不单独提升版本，只有已登记指标的定义（含参考带）变更才提升为 `core-stats-v2` 并全量重投影，原始玩法事件不变。
> 所有指标遵循 [core-metrics.md](core-metrics.md#11-数据范围) §1 的通用口径：只统计 `handStatus = completed`；被撤销目标动作从有效序列移除；辅助/正式由 `StatQuery.statsMode` 切分，不混算；不适用返回 `not_applicable`，有效机会未发生记 0；数值内部不提前舍入。

## 1. 登记格式与通用规则

每个指标至少声明：`id`、`numerator`、`opportunityDenominator`、`applicableWhen`、`minOpportunities`（展示门槛 / 强结论门槛）、`confidenceIntervalMethod`、`eligibleForLeakRanking`。

**机会计数口径（本目录统一声明）**：

- 比率指标按「手」计数：**每指标每手最多 1 次机会与 1 次分子**（取该手首个符合定义的机会），与 VPIP 的分母口径一致；不得按决策点重复计数。**街道类指标（如 `checkRaisePct`）例外：按街计数，每街最多 1 次机会与 1 次分子，每手最多 3 次（翻牌/转牌/河牌）。动作级比率（如 L1 侵略性 AF）例外：按动作事件计次，不按手；其机会分母是 call 次数。**
- 「面对 X」类机会要求：轮到 hero 行动、hero 未弃牌、未全下。
- 「翻前面对开放加注」指本手恰好一次加注、此前无 3-Bet。hero 对它的响应三分互斥：3-Bet / 冷跟注 / 弃牌，**分子之和必须等于分母**（一致性校验式）。
- 牌力分类只允许使用 hero 可见信息与摊牌事实；意图类标签（诈唬/价值）必须标注「代理分类」并置 `eligibleForLeakRanking = false`。
- 除特别声明外，比率指标 CI 一律 Wilson 95%（z = 1.96，同 [core-metrics.md](core-metrics.md#33-区间与分片) §3.3），展示门槛达标才给区间。
- **v1 全部目录指标 `eligibleForLeakRanking = false`**：漏洞排行 v1 只由决策损失驱动（[core-metrics.md](core-metrics.md#62-聚合) §6.2），L2 指标只作症状与证据并列展示。此资格变更属指标目录变更，须提升 `statVersion`。

## 2. L0 补充指标

BB/100、`rawProfitBB`、`hands` 已在 [core-metrics.md](core-metrics.md#2-bb100) §2 登记。补充：

| id | 定义 | 门槛 | CI | 排行 | 边界 |
|---|---|---|---|---|---|
| `stdDevBB` | 完成手 `handNetBB` 的样本标准差（n−1） | 展示 ≥ 30 手 | none | false | n < 2 → `not_applicable`；30 手内只展示原始盈亏 |
| `maxDrawdownBB` | 按 `(tableId, handStarted.seq)` 排序的累计 `handNetBB` 曲线最大峰谷差 | 随曲线展示 | none | false | 手数 < 2 → `not_applicable` |
| `avgPotChips` | 完成手 `Σ potSettled.amount` 的均值 | 展示 ≥ 30 手 | none | false | 分母 0 → `not_applicable` |
| `bankrollCurve` | 视图：累计 `handNetBB` 逐手序列 | 随手数 | — | — | 只按手绘点，不插值、不补 0（[PLAN.md](../PLAN.md) §1.5） |

## 3. L1 五维画像与参考区间（`profile-reference-v1`）

> 参考带是**项目设计目标值，不是真实玩家分位**；界面只能称「参考区间」，不得称基准分位或 GTO（[PLAN.md](../PLAN.md) §1.5）。参考带以 6 人桌为默认基线；其他桌型并列展示各自实测值，不与参考带混算结论。变更任一带值 → 提升 `statVersion`。

| 维度 | 计算式 | 参考带（6max） | 展示门槛 | 标签规则 |
|---|---|---|---|---|
| 紧凶度 | 复用 VPIP | ≤ 20% 紧 / 20–28% 均衡 / > 28% 松 | VPIP ≥ 200 | 依 VPIP 带映射（对齐 [core-metrics.md](core-metrics.md#14-v1-样本护栏) §1.4） |
| 侵略性 | `AF = (翻后 bet + raise 次数) / 翻后 call 次数`（动作级比率，不适用 §1 每手 1 次机会规则） | < 1.5 被动 / 1.5–3 均衡 / > 3 激进 | call ≥ 30 次 | call = 0 且 bet+raise = 0 → `not_applicable`；call = 0 且有进攻 → 「激进」 |
| 诈唬倾向 | 复合代理：`threeBetPct` 与 `doubleBarrelPct` 各自分带 | 3-Bet ≤ 5% 低 / 5–10% 中 / > 10% 高；双 barrel ≤ 25% 低 / 25–40% 中 / > 40% 高 | 两成分各自达标 | 两成分均高 → 「诈唬倾向高」；均低 → 「直线打法」；否则「混合」 |
| 弃牌纪律 | `foldToCBetPct` 与 `foldToThreeBetPct` 对照参考带 | fold-to-c-Bet 35–55%、fold-to-3-Bet 45–60% 为「中」 | 两成分 ≥ 30 | 均低于带下限 → 「弃牌纪律弱」；均高于带上限 → 「过度弃牌」；否则「适中」 |
| 位置纪律 | `VPIP(BTN) − VPIP(UTG)`（精确位置切片） | ≥ 25pp 有 / 10–25pp 中 / < 10pp 弱 | 两个位置各 ≥ 30 | 门槛不足 → `insufficient_sample`，不显示标签 |

## 4. L2 翻前指标

VPIP / PFR 已登记（[core-metrics.md](core-metrics.md#3-vpip)）。补充：

| id | 分子（每手 ≤1） | 机会分母 | 展示 / 强结论 | 边界 |
|---|---|---|---|---|
| `threeBetPct` | hero **面对开放加注时再 3-Bet**（含短全下 3-Bet；open raise 不计入） | 翻前面对开放加注且轮到 hero | 30 / 200 | 无此局面 → `not_applicable` |
| `coldCallPct` | hero 跟注且未加注（含 SB 补齐面对加注、短全下跟注） | 同 `threeBetPct` 分母 | 30 / 200 | SB 未面对加注的补齐**不算**冷跟注（属 VPIP 口径） |
| `limpPct` | hero 以 call 补齐 BB 入池（open-limp） | hero 成为翻前第一个自愿入池者 | 30 / 200 | overlimp v1 不单独登记（扩展位 `overlimpPct`） |
| `stealPct` | hero 加注 | hero 在 CO/BTN/SB 且此前全部玩家已弃牌 | 30 / 200 | 必须支持按精确位置切片 |
| `foldToStealPct` | hero 弃牌 | hero 在 SB/BB 面对来自 CO/BTN/SB 的开放加注且其余已弃牌 | 30 / 200 | 无机会 → `not_applicable`，不得记 0 |
| `foldToThreeBetPct` | hero 弃牌 | hero 翻前主动加注后、再行动前被 3-Bet | 30 / 200 | 分母要求 hero 的加注未被撤销（撤销动作移除） |

## 5. L2 翻牌指标

| id | 分子 | 机会分母 | 展示 / 强结论 | 边界 |
|---|---|---|---|---|
| `cbetPct` | hero 翻牌下注 | hero 是翻前最后加注者，且翻牌行动到达 hero 时无人下注 | 30 / 200 | 多人底池计入（切片可筛单挑）；全下剩余玩家不构成机会 |
| `foldToCBetPct` | hero 弃牌 | hero 翻前跟注（非 3-Bet 池）、翻牌单挑、面对唯一一次翻牌下注 | 30 / 200 | v1 限单挑 c-Bet 面；多人面对 c-Bet 单独计数 `foldToCBetMultiwayPct`（只保留原始计数，不展示比率） |
| `checkRaisePct` | hero check 后加注 | hero 在翻牌/转牌/河牌 check 后面对下注（每街独立机会） | 30 / 200 | 按街切片时每街独立机会（每手最多 3 次）；check 后面对全下也构成机会 |
| `turnProbePct` | hero 转牌下注 | hero 翻前跟注、翻前加注者翻牌 check-through、转牌轮到 hero 先行动 | 30 / 200 | 翻牌有人下注则不构成机会 |

## 6. L2 转 / 河指标

| id | 分子 | 机会分母 | 展示 / 强结论 | 边界 |
|---|---|---|---|---|
| `doubleBarrelPct` | hero 转牌下注 | hero 翻牌 c-Bet 且至少一人跟注、转牌轮到 hero 先行动 | 30 / 200 | 全部对手弃牌赢池则不构成机会 |
| `tripleBarrelPct` | hero 河牌下注 | hero 双 barrel 且至少一人仍在、河牌轮到 hero 先行动 | 30 / 100 | 样本天然稀疏，强结论门槛降为 100 |
| `riverBluffPct` ⚠️代理 | hero 下注且摊牌牌力 < 一对（高牌） | hero 河牌先行动机会（至少一名对手未弃） | 30 / 200 | **代理分类**：以摊牌牌力近似下注意图；未摊牌（对手全弃）计入分母、不计入分子；排行 false |
| `valueBetDensityPct` ⚠️代理 | hero 下注且摊牌牌力 ≥ 两对 | 同 `riverBluffPct` 分母 | 30 / 200 | 同上；与 `riverBluffPct` 分子之和 ≤ 分母（校验式，中间牌力不计入任一） |

## 7. L2 摊牌指标

`sawFlop` / `reachedShowdown` 沿用 [core-metrics.md](core-metrics.md#12-基础名词) §1.2 定义（翻前全下后的翻牌计入 sawFlop）。

| id | 分子 | 机会分母 | 展示 / 强结论 | 边界 |
|---|---|---|---|---|
| `wtsdPct` | `reachedShowdown` | `sawFlop` | 30 / 200 | — |
| `wsdPct` | 该手 `potWinnings > 0`（平局拿到份额计入；按任意底池 winner share 之和判断，主池输、边池赢也计 1） | `reachedShowdown` | 50 / 200 | 高方差，展示门槛提高到 50 |
| `wwsfPct` | 该手 `handNetChips > 0` | `sawFlop` | 30 / 200 | — |
| `avgShowdownPotChips` | 均值型：`mean(Σ potSettled.amount)`（已结算底池金额，**不含** `uncalledBetReturned`） | `reachedShowdown` 手数 | 30 | 非比率，CI `none`；排行 false |

## 8. 汇总登记表

| id | 类型 | 展示门槛 | 强结论 | CI | 排行 |
|---|---|---|---|---|---|
| `stdDevBB` | L0 | 30 | — | none | false |
| `maxDrawdownBB` | L0 | 随曲线 | — | none | false |
| `avgPotChips` | L0 | 30 | — | none | false |
| `bankrollCurve` | L0 视图 | — | — | — | false |
| `threeBetPct` | L2 翻前 | 30 | 200 | wilson | false |
| `coldCallPct` | L2 翻前 | 30 | 200 | wilson | false |
| `limpPct` | L2 翻前 | 30 | 200 | wilson | false |
| `stealPct` | L2 翻前 | 30 | 200 | wilson | false |
| `foldToStealPct` | L2 翻前 | 30 | 200 | wilson | false |
| `foldToThreeBetPct` | L2 翻前 | 30 | 200 | wilson | false |
| `cbetPct` | L2 翻牌 | 30 | 200 | wilson | false |
| `foldToCBetPct` | L2 翻牌 | 30 | 200 | wilson | false |
| `checkRaisePct` | L2 街道 | 30 | 200 | wilson | false |
| `turnProbePct` | L2 转牌 | 30 | 200 | wilson | false |
| `doubleBarrelPct` | L2 转牌 | 30 | 200 | wilson | false |
| `tripleBarrelPct` | L2 河牌 | 30 | 100 | wilson | false |
| `riverBluffPct` | L2 河牌 ⚠️代理 | 30 | 200 | wilson | false |
| `valueBetDensityPct` | L2 河牌 ⚠️代理 | 30 | 200 | wilson | false |
| `wtsdPct` | L2 摊牌 | 30 | 200 | wilson | false |
| `wsdPct` | L2 摊牌 | 50 | 200 | wilson | false |
| `wwsfPct` | L2 摊牌 | 30 | 200 | wilson | false |
| `avgShowdownPotChips` | L2 摊牌 | 30 | — | none | false |

外加 L1 五维引用上述原始指标；五维不单独进入缓存聚合层，按需由原始指标实时映射（映射纯函数，版本随 `profile-reference-v1`）。

`overlimpPct` 与 `foldToCBetMultiwayPct` 为扩展位：只保留原始计数，不进入本汇总表，也不参与排行。

## 9. 最低夹具与一致性测试（补充 core-metrics §8）

### 9.1 翻前响应夹具（BB = 100，6 人桌）

| 手 | hero 位置与局面 | 期望 |
|---|---|---|
| A | BTN，此前全弃，open raise 到 3BB（300） | steal 1/1；limp 0/1 |
| B | SB，此前全弃，limp 补齐到 1BB（100） | steal 0/1；limp 1/1 |
| C | CO，面对 BTN open 3BB（300），冷跟注 | threeBet 0/1；coldCall 1/1 |
| D | BB，面对 SB（steal）open 3BB（300），3-Bet 到 9BB（900） | threeBet 1/1；foldToSteal 0/1 |
| E | BB，面对 CO open 3BB（300，中途有人跟注），弃牌 | threeBet 0/1；coldCall 0/1；foldToSteal 无机会 → 该手不计 |

断言：`threeBet + coldCall + fold(面对开放加注) = threeBetPct 分母`（A–E 中为 C/D/E 三手）；`foldToThreeBetPct` 全夹具无机会 → 返回 `not_applicable` 而非 0。

### 9.2 摊牌组夹具

3 手 sawFlop：①翻前全下 runout 到摊牌并获胜（sawFlop ✓、showdown ✓、W$SD ✓、WWSF ✓）；②翻牌跟注、转牌弃牌（sawFlop ✓、showdown ✗、WWSF ✗）；③平分底池（W$SD 计 1，`potWinnings > 0` 口径）。断言 `wtsd = 2/3`、`wsd = 2/2`、`wwsf = 2/3`。

### 9.3 代理分类夹具

hero 河牌下注 3 手：高牌摊牌落败（bluff ✓）、两对摊牌获胜（value ✓）、对手全弃未摊牌（分母 +1、两分子均 +0）。断言分子和 < 分母且中间牌力未计入任一分子。

### 9.4 一致性校验（全部目录指标）

1. 分子 ≤ 分母；`PFR ≤ VPIP` 与新指标联动（同一夹具同时成立）。
2. `not_applicable` 与 0 的区分（foldToThreeBet 无机会 ≠ 0）。
3. 辅助/正式隔离、`statsMode` 切分对新指标同样生效；重投影前后完成手数、机会数、分子一致。
4. 代理指标不可进入漏洞排行（`eligibleForLeakRanking = false` 生效于排行查询层）。
5. 参考带映射纯函数：同输入同标签；`statVersion` 变更后重投影结果与直接计算一致。
