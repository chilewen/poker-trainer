# AI 决策 EV 策略评审问题清单

> 行号锚（`#L...`）为评审时行号，修复后已漂移；请按 § 章节阅读。
> 评审日期：2026-12-10
> 评审基线：`73b9ce7`（此前策略内容位于 `05a1922`，最新提交仅调整 `opponentId` 说明，不影响本报告）
> 文档性质：**独立评审记录，不是实施规范，也不替代被评审文件**。问题关闭前应更新对应实施文档并补充测试。
> 评审范围：[decision-ev-spec.md](decision-ev-spec.md)、[ai-policy-spec.md](ai-policy-spec.md)、[core-metrics.md](core-metrics.md)、[event-schema.md](event-schema.md)、[normal-mode-rules.md](normal-mode-rules.md)。

## 1. 总体结论

当前版本**不建议直接施工，也不建议把 `decision-ev-spec` §10.1/§10.2 作为 golden**。主要风险不是文案，而是会产生非法行动状态、错误 EV、牌张冲突、不可重现结果和统计口径冲突。

正确且应保留的方向：

- 复用 `poker_core` 解析行动、边池、摊牌和零头，避免双实现；
- 显式声明响应模型与 check-to-showdown 简化；
- 实时路径禁止真实对手底牌、完整牌堆和未来随机信息；
- 保留 `N/A / unavailable`、覆盖率和版本化设计；
- 通过事件记录评估依据，并追求确定性重放。

## 2. 阻断问题（P0）

### P0-01 check/call 后，当前街可能无法合法结束

- **位置**：[decision-ev-spec.md:47–77](decision-ev-spec.md#L47-L77)
- **问题**：响应模型只处理 hero 的下注/加注，随后直接进入 check-to-showdown。hero call 后，后位玩家可能仍有 `toCall > 0`；hero 在非收官位置 check 时也可能仍有玩家需要行动。此时直接发下一街会绕过当前街，强制 check 又违反规则。
- **影响**：当前街投注、底池、边池和后续 EV 都可能错误。
- **修正建议**：为每种候选明确“当前街剩余行动模型”，包括后续玩家如何 check/call/fold、各自投入、多人依次响应和收官条件；关闭本街后才能进入剩余公共牌解析。

### P0-02 §10.1 手算例与响应模型矛盾，EV 和损失错误

- **位置**：[decision-ev-spec.md:57](decision-ev-spec.md#L57)、[decision-ev-spec.md:175–186](decision-ev-spec.md#L175-L186)
- **问题**：正文规定弃牌只取决于人格曲线和注额，不依赖底牌强度；夹具却指定“最强 3 个组合跟注”，把响应变成完全由牌力决定。
- **影响**：golden 会迫使实现违背正文模型，§10.2 也无法与同一基准收敛。
- **修正建议**：保留当前独立响应模型时，应把基准改为下文数值；若确实需要最强组合跟注，必须整体定义按牌力响应的算法、采样方式和版本。

```text
EV(check) = 500 + 0.4 × 1000 = 900
EV(bet)   = 0.7 × 1500 + 0.3 × (0.4 × 2000)
          = 1290
loss      = (1290 - 900) / 100 = 3.9BB
```

不是文档当前的 `1050 / 1.5BB`。

### P0-03 已全下玩家仍被纳入 fold/call 响应

- **位置**：[decision-ev-spec.md:42–60](decision-ev-spec.md#L42-L60)
- **问题**：所有“未弃牌”对手都被抽 fold/call，但已全下玩家同样未弃牌且不能再次行动。
- **影响**：可能产生非法 fold、`min(toCall, 0) = 0` 的伪 call，以及大于 0 的错误“全部弃牌”概率。
- **修正建议**：只对未弃牌、未全下且确有行动权的玩家抽响应；已全下玩家固定进入后续发牌和边池结算。补充“决策前已有全下玩家”的夹具。

### P0-04 候选 raise-to、all-in 和取整规则不完整或错误

- **位置**：[decision-ev-spec.md:21–33](decision-ev-spec.md#L21-L33)
- **问题**：面对下注时仍直接令 `to = f × potNow`，会产生非法候选或名义注额与实际加注幅度不符；all-in 的 `to = 当前筹码上限` 未包含本街已有投入；奇数底池的 0.5/0.75 倍还可能产生小数筹码。
- **影响**：候选集合、响应分桶、合法性过滤和 EV 均可能错误。
- **修正建议**：统一 `to = streetContributionAfter`，使用完整目标值公式，并在取整后再过滤与去重：

```text
raiseTo(f) = currentBet + f × (potNow + toCall)
maxTo      = ownStreetContribution + stack
amountAdded = targetTo - ownStreetContribution
```

同时补充 `minBet/minRaise`、奇数底池、本街已有投入和短筹码夹具；响应分桶必须采用同一有效注额口径。

### P0-05 联合采样未定义跨对手撞牌处理

- **位置**：[decision-ev-spec.md:74–76](decision-ev-spec.md#L74-L76)
- **问题**：只排除 hero 底牌和公共牌，没有排除不同对手抽到同一张牌。逐个顺序拒绝与整组拒绝还会得到不同的条件联合分布。
- **影响**：可能生成物理上不可能的牌局，MC 与精确枚举也不在同分布。
- **修正建议**：按规范化座位顺序生成整组底牌，采用**整组加权拒绝重抽**，或使用等价的联合合法枚举；固定子流派生、座位顺序、重抽上限和失败原因。

### P0-06 精确枚举阈值没有计算实际工作量，并与 MC 夹具冲突

- **位置**：[decision-ev-spec.md:89–100](decision-ev-spec.md#L89-L100)、[decision-ev-spec.md:188–190](decision-ev-spec.md#L188-L190)
- **问题**：阈值只看各范围组合数乘积，未计入跨对手冲突、剩余公共牌 runout 和响应分支。即使底牌组合不超过 5000，翻牌也可能扩展到数百万终局。与此同时，规则要求该局面必须精确枚举，§10.2 又要求同局面强制 MC。
- **影响**：可能突破时间预算，或者名为精确枚举、实际仍是混合抽样；测试方法互相冲突。
- **修正建议**：按“无冲突联合底牌 × 每个赋值的合法 runout × 响应分支”计算完整叶节点数并提前超限退出；若响应采用解析加权，明确公式。测试需要 MC 时增加仅供测试的 `methodOverride = monteCarlo`，生产路径禁止覆盖，或改用阈值以上的夹具。

### P0-07 foldCurve 的适用范围不足以支撑翻前和多人 EV

- **位置**：[ai-policy-spec.md:190–193](ai-policy-spec.md#L190-L193)、[decision-ev-spec.md:49–60](decision-ev-spec.md#L49-L60)、[decision-ev-spec.md:96](decision-ev-spec.md#L96)
- **问题**：曲线只声明适用于“单挑、翻后”，EV 却把它用于翻前、所有街和多人独立响应。
- **影响**：这些场景没有定义完整的响应输入，可能得到任意或不可复现的结果。
- **修正建议**：补充翻前、多人及相应行动序列的防守模型；否则将相关场景标为 `outOfScope` 或带明确原因的 `unavailable`。

### P0-08 EV 基准与数值编码存在多套冲突契约

- **位置**：[decision-ev-spec.md:80–83](decision-ev-spec.md#L80-L83)、[core-metrics.md:255–260](core-metrics.md#L255-L260)、[decision-ev-spec.md:112–116](decision-ev-spec.md#L112-L116)、[event-schema.md:76–90](event-schema.md#L76-L90)
- **问题**：一处使用“结束 stack”，所以 fold EV = 当前 stack；另一处使用“决策点净 EV”，所以 fold = 0。另有一处以 BB 写入候选 EV，而核心公式要求 EV 与 BB amount 使用相同筹码单位。固定 `denominator = 100` 和示例 `150/100` 也违反事件的最简有理数要求。
- **影响**：候选 EV 无法跨实现解释，可能重复除以 BB 或产生无法通过 schema 校验的事件。
- **修正建议**：统一为一种基准，或强制记录 `evBasis = endingStack / netFromDecisionPoint`；明确 `evChips` 与 `lossBB` 字段，损失由未舍入 EV 计算。事件优先存最简有理数，例如 `150/100 → 3/2`；定点近似需要独立编码类型和版本化 scale/舍入声明。

### P0-09 确定性和版本记录不足

- **位置**：[decision-ev-spec.md:99–109](decision-ev-spec.md#L99-L109)、[decision-ev-spec.md:149–151](decision-ev-spec.md#L149-L151)、[ai-policy-spec.md:11–17](ai-policy-spec.md#L11-L17)
- **问题**：运行时负载会改变 T，却没有记录实际 T 和方法；单一 `modelVersion` 无法表示多对手模型集合；EV 使用的 `ai-policy` 范围算法版本没有进入事件或种子；PRNG、哈希截取、端序、子流派生和遍历顺序也未固定。
- **影响**：同种子在不同负载、模型集合或算法实现下可能得到不同结果，无法审计或逐位重放。
- **修正建议**：至少记录 `method / iterationCount`、按座位排序的 `opponentModels[{seat, opponentId, personaId, personaRevision, rangeHash}]`、`rangePolicyVersion = ai-policy-v1` 和完整随机配置。确定性保证必须限定为相同状态、种子、方法、T、模型集合和随机配置。

### P0-10 All-in EV 的信息集和覆盖率口径不闭合

- **位置**：[core-metrics.md:187–208](core-metrics.md#L187-L208)
- **问题**：计算段只写“排除已公开底牌和公共牌”，但全下时对手底牌通常尚未公开。正确的事后计算需要明确使用“最终已摊牌玩家的真实底牌＋全下时点公共牌”，同时禁止未来公共牌顺序。另一点是投影只消费 `status = available` 事件，覆盖率却用结构 eligible 手牌作分子。
- **影响**：精确 equity 的输入含义不清；评估失败的手牌也可能被算入覆盖率，导致展示条件失真。
- **修正建议**：明确 All-in EV 是事后 system/postmortem 计算，允许使用已摊牌真实底牌，但不得使用未来公共牌顺序，且不得进入实时 AI/UI。覆盖率分子改为 `availableAllInHands`，结构适用范围另设 `structuralEligibilityRatio`。

## 3. 重要一致性问题（P1）

### P1-01 fold 合法性互相矛盾

- **位置**：[decision-ev-spec.md:25–32](decision-ev-spec.md#L25-L32)、[decision-ev-spec.md:196](decision-ev-spec.md#L196)、[normal-mode-rules.md:121–130](normal-mode-rules.md#L121-L130)
- **问题**：一处说任何局面生成 fold，规则表只允许 `toCall > 0` 时 fold，夹具又要求 `toCall = 0` 时保留 fold。
- **修正建议**：统一正常模式 fold 规则与候选生成规则；若维持当前 house rule，`toCall = 0` 时不得生成 fold。

### P1-02 直播 Equity 把获胜概率与底池份额混为一谈

- **位置**：[decision-ev-spec.md:162–167](decision-ev-spec.md#L162-L167)
- **问题**：`P(hero 最终赢得任意底池)` 是事件概率，“含平分份额”是期望权益，多人和边池下不相等。
- **修正建议**：若产品要展示 equity，使用明确的期望底池份额，例如：

```text
heroEquity = Σp E[heroShare_p] × potAmount_p / Σp potAmount_p
```

并说明无资格边池、平分和零头处理；若只想展示获胜概率，应另设指标名。

### P1-03 §10.2 的 MC 容差没有统计保证

- **位置**：[decision-ev-spec.md:188–190](decision-ev-spec.md#L188-L190)
- **问题**：按符合正文的 10.1 模型，bet 候选终局标准差约 625.22 筹码，`T = 10000` 时均值标准误约为 `6.2522 筹码 = 0.062522BB`，已经大于允许的 `0.05BB`。
- **修正建议**：固定种子用于逐位回归 golden；MC 收敛使用解析值、更大 T 或基于方差/置信区间的容差，并提供完整 PRNG 测试向量。

### P1-04 现有参数不足以构造任意公开动作序列的 actionFiltered

- **位置**：[ai-policy-spec.md:90–129](ai-policy-spec.md#L90-L129)
- **问题**：只有 open、面对 open 跟注、3-bet 等部分范围，却要求过滤所有公开动作。open 后被 3-bet 再 call、4-bet、limp-call、翻后 check-raise 等均没有完整条件范围或频率；统一缩放权重在归一化后还可能完全不改变范围。
- **修正建议**：定义完整的 `P(action | combo, position, history, board, persona)` 转移函数，并规定整数缩放、舍入和空范围处理；至少覆盖上述序列及各街公开动作。

### P1-05 候选策略版本字段名不统一

- **位置**：[core-metrics.md:233](core-metrics.md#L233)、[decision-ev-spec.md:147–151](decision-ev-spec.md#L147-L151)、[event-schema.md:189–196](event-schema.md#L189-L196)
- **问题**：分别使用 `candidateActionPolicyVersion` 与 `candidatePolicyVersion`。
- **影响**：统计投影可能找不到字段，版本分组失效。
- **修正建议**：统一为一个字段；若已有数据，提供版本化 upcast 和旧字段兼容测试。

### P1-06 漏洞排行同时被要求提供 CI 和禁止 CI

- **位置**：[core-metrics.md:76](core-metrics.md#L76)、[core-metrics.md:253](core-metrics.md#L253)
- **问题**：一处规定 v1 不给 CI，另一处要求漏洞排行必须附 95% CI 或 bootstrap。
- **修正建议**：定义按 hand/session 聚簇的区间算法与确定性种子，并明确其不覆盖模型误差；否则 v1 禁用该排行。

### P1-07 适应状态字段不足以执行独立护栏，衰减值也不匹配

- **位置**：[ai-policy-spec.md:223–245](ai-policy-spec.md#L223-L245)
- **问题**：五项统计要求各自满足机会数、衰减和 50 手冷却，但状态只有总 `handsObserved`、总比率和单一 `lastAdjustmentHand`。此外，每手乘 `995‰` 的实际半衰期约为 138 手，不是声明的 150 手。
- **修正建议**：逐项保存加权分子、机会分母、衰减余数和 `lastTriggerHand` 并纳入 `stateHash`；使用足够精度的整数乘数，例如 `995389 / 1_000_000`，或修改半衰期声明并提升版本。

### P1-08 `fisher-yates-v1` 信息不足以跨实现重建牌堆

- **位置**：[event-schema.md:290](event-schema.md#L290)
- **问题**：只有算法名称、64 位种子和牌堆哈希，没有初始牌序、PRNG、无偏整数抽样和洗牌循环方向。
- **修正建议**：在该算法版本中固定初始 52 牌顺序、PRNG、随机下标映射和循环方向，或在 system 快照中持久化完整牌序；哈希只用于校验，不能替代算法定义。

### P1-09 对 check-to-showdown 偏差方向的绝对表述不成立

- **位置**：[decision-ev-spec.md:62–66](decision-ev-spec.md#L62-L66)
- **问题**：“系统性高估激进线 EV”不是所有局面都成立。对手不再加注可能高估诈唬，也可能低估强牌从后续加注中获得的额外价值；对 fold 损失的影响也取决于候选和范围。
- **修正建议**：改成“偏差方向与幅度取决于候选、牌力和范围，必须逐决策展示该简化假设”，不要声称固定方向。

## 4. 关键数值复核

### 4.1 raise-to 反例

设 `potNow = 1000`、`currentBet = 200`、hero 本街投入为 0、`toCall = 200`、`f = 0.5`：

```text
正确 half-pot raise-to = 200 + 0.5 × (1000 + 200) = 800
当前文档 to = 0.5 × 1000 = 500
```

500 对应的额外加注幅度与 0.5×pot 含义不一致。

若 hero 本街已投入 100、剩余 stack 300：

```text
正确 all-in target = 100 + 300 = 400
```

而不是 300。

### 4.2 §10.1 修正后的 bet EV

```text
对手弃牌：终局 stack = 1500，概率 0.70
对手跟注：期望终局 stack = 0.4 × 2000 = 800，概率 0.30
EV = 0.7 × 1500 + 0.3 × 800 = 1290
```

若坚持“最强 3 组合跟注”，才会得到当前文档的另一套数值，但那已是不同响应模型。

### 4.3 §10.2 标准误

符合正文的 bet 候选终局分布：

```text
1500：0.70
2000：0.12（跟注且 hero 赢）
   0：0.18（跟注且 hero 输）
```

其标准差约为 625.22 筹码：

```text
SE = 625.22 / sqrt(10000) = 6.2522 筹码 = 0.062522BB
```

因此 `|EV − 精确值| ≤ 0.05BB` 不能作为稳定的通用断言。

## 5. 建议修复顺序

1. **先修领域状态推进**：P0-01、P0-03、P0-04。
2. **修正基准测试**：P0-02、P1-03，先让手算值与模型一致。
3. **修采样和完整枚举预算**：P0-05、P0-06。
4. **统一 EV 基准、事件字段和确定性版本**：P0-08、P0-09、P1-05、P1-08。
5. **修统计与展示口径**：P0-10、P1-01、P1-02、P1-06、P1-09。
6. **最后完善范围过滤与适应投影**：P0-07、P1-04、P1-07。

## 6. 修复后最低验收清单

- [ ] 非收官位置的 check/call 能合法关闭当前街。
- [ ] 已全下玩家不会再被抽响应。
- [ ] raise-to、all-in、奇数底池和短筹码候选通过规则引擎校验。
- [ ] 任意 MC 迭代都不会出现重复牌。
- [ ] 精确枚举工作量包含联合底牌、runout 和响应分支，并有超限退出。
- [ ] §10.1 的 EV、损失、事件有理数和假设摘要一致。
- [ ] MC 测试区分逐位回归与统计收敛，不使用无依据固定容差。
- [ ] 多对手模型集合、实际方法/T、范围算法版本和随机配置可完整重放。
- [ ] fold 合法性、Equity 定义、候选策略字段名和排行 CI 口径一致。
- [ ] All-in EV 使用正确的事后信息集，覆盖率只统计成功评估样本。
- [ ] 动作过滤覆盖完整公开动作序列，适应状态支持逐项机会、衰减和冷却。
- [ ] 所有修复均有对应失败回归测试，而不是只修改文案。

## 7. 修复状态（2026-12-10，第二轮复核后）

> 本节记录评审后的处理结果；实施以各文档当前版本为准。第二轮复核已把下列项再次修复，状态如下。

| 编号 | 状态 | 修复位置 |
|---|---|---|
| P0-01 | 已修复 | decision-ev-spec §4.1 当前街收官模型 |
| P0-02 | 已修复 | decision-ev-spec §10.1 改用老张 550‰：400 / 685 / 0，损失 2.85BB |
| P0-03 | 已修复 | decision-ev-spec §4 只对有行动权对手抽响应 |
| P0-04 | 已修复 | decision-ev-spec §2.1 raise-to / maxTo / 取整；§10.3 补 1250 与短筹码夹具 |
| P0-05 | 已修复 | decision-ev-spec §6.1 整组联合采样（含已全下）+ 重抽上限 |
| P0-06 | 已修复 | decision-ev-spec §6.2 leafCount + methodOverride + 精确枚举预算 |
| P0-07 | 已修复 | ai-policy-spec §5.3 / decision-ev-spec §7.2 归入 outOfScope |
| P0-08 | 已修复 | decision-ev-spec §6.1/§6.4 净基准 + evChips/bestEvChips/candidateEvs |
| P0-09 | 已修复 | decision-ev-spec §6.3/§8.2；event-schema §3.5；ai-policy-spec §7.2 |
| P0-10 | 已修复 | core-metrics §5.2 信息集 + eligible/available/structural |
| P1-01 | 不成立 | normal-mode-rules §6.2 自 `31dcaca` 起已允许 `toCall == 0` 时 fold，非本轮修复 |
| P1-02 | 已修复 | decision-ev-spec §9 期望底池份额 |
| P1-03 | 已修复 | decision-ev-spec §10.2 使用理论 `3 × SE`；§6.3 补 PRNG 测试向量 |
| P1-04 | 已修复 | ai-policy-spec §4.3 组合级选择规则 |
| P1-05 | 已修复 | 统一为 `candidatePolicyVersion` |
| P1-06 | 已修复 | core-metrics §6.2 v1 不给 CI |
| P1-07 | 已修复 | ai-policy-spec §6.2 `StatState` + 调整量裁剪 + 范围型调整规则 |
| P1-08 | 已修复 | event-schema §6 `fisher-yates-v1` 定义表 |
| P1-09 | 已修复 | decision-ev-spec §5 偏差方向不绝对化 |

---

本报告由规格评审与独立数值验算形成。评审期间未修改被评审策略，未运行 Dart/Flutter 实现测试。
