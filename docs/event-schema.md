# 牌局事件 Schema 与恢复协议（event-schema-v1）

> 适用范围：正常模式 v1；后续模式必须扩展独立 `modeConfig` 和模式事件，不得复用错误语义。
> 事实来源是追加事件流，快照只是可丢弃的恢复缓存。本文件同时规定持久化、可见性、事务、回放与迁移。

## 1. 标识与版本

每条事件必须携带以下版本，不得用应用版本代替规则版本：

| 字段 | 含义 |
|---|---|
| `schemaVersion` | 事件 envelope 与 payload 的结构版本，当前为 1 |
| `gameMode` | 当前固定 `normal` |
| `modeVersion` | 模式配置语义版本，正常模式当前为 1 |
| `rulesVersion` | 当前固定 `normal-rules-v1` |
| `producerVersion` | 产生事件的引擎构建版本，只用于诊断，不参与随机或规则选择 |

另有独立版本：

- `snapshotVersion`：快照结构版本；不兼容时可丢弃并重建快照。
- `statVersion`：指标定义版本；变化后重投影，不改写历史玩法事件。
- `shuffleAlgorithmVersion`：洗牌算法版本；与种子共同决定牌堆。

## 2. 事件 Envelope

JSON 字段使用 camelCase，事件类型使用 lowerCamelCase。通用结构：

```json
{
  "schemaVersion": 1,
  "eventId": "01J...ULID",
  "commandId": "01J...COMMAND-OR-NULL",
  "commandEventOrdinal": 0,
  "tableId": "tbl_...",
  "sessionId": "ses_...",
  "handId": "hnd_...-OR-NULL",
  "decisionId": "dec_...-OR-NULL",
  "seq": 42,
  "type": "actionApplied",
  "gameMode": "normal",
  "modeVersion": 1,
  "rulesVersion": "normal-rules-v1",
  "producerVersion": "0.1.0+1",
  "occurredAtUtc": "2026-12-10T02:30:00.000Z",
  "activeElapsedMs": 183000,
  "visibility": "public",
  "ownerPlayerId": null,
  "payload": {}
}
```

### 2.1 字段约束

- `eventId`：全局唯一且持久化后不可复用的 ULID（26 位 Crockford Base32），用于审计和幂等引用；不要与 UUID 术语混用。
- `commandId`：触发事件的命令 ID；无命令的系统事件可为 null。相同命令重试必须返回原结果，不得追加重复事件。一个命令可产生多个事件。
- `commandEventOrdinal`：同一命令内从 0 开始递增的事件序号；`commandId` 为 null 时该字段也为 null。`tableCreated + sessionStarted`、发牌和盲注等多事件共用 `commandId`，以 ordinal 区分。
- `seq`：同一 `tableId` 内从 1 开始、每次加 1、无空洞的 int64 序号；跨 session 不重置。
- `handId`：表级/session 级事件为 null；手牌内事件必填且同一手保持不变。
- `decisionId`：决策点稳定标识，动作和决策评估必填，其他事件可为 null。`decisionId = "dec_" + base32(sha256(tableId | handId | street | actorSeat | decisionOrdinal))`，`decisionOrdinal` 为该手该座位第几次决策；同一手内唯一。AI 命令以 `tableId + handId + decisionId + actorSeat` 生成确定性幂等键。
- `occurredAtUtc`：仅用于展示、筛选和审计的墙钟时间，不得影响发牌、合法动作或回放结果。
- `activeElapsedMs`：该桌累计前台活跃时间，后台停留不增加；用于决策时长，不由系统当前时间倒推。该值随快照持久化，恢复后从快照值继续累加。
- `payload`：必须符合对应事件类型的 schema；未知必填字段或未知事件类型不得静默忽略。

### 2.2 可见性

| 值 | 含义 | 示例 |
|---|---|---|
| `public` | 牌桌公开事实 | 动作、公共牌、底池结算、盲注、撤销补偿 |
| `owner` | 仅所属玩家与受控领域服务可读 | hero 底牌、提示、实时 EV |
| `system` | 仅规则/回放服务可读 | 洗牌种子、完整牌堆状态、未公开牌、AI 内部模型 |

可见性是仓库访问边界，不只是 UI 隐藏。AI 不得读取原始事件表，只能消费按玩家过滤后的 `AiDecisionView`；实时 hero UI 同样只能得到其允许看到的数据。`owner` 事件的所属玩家若是 AI，只能传给该 AI。其他玩家的 `holeCardsDealt` 只能在手牌结束后的授权复盘中由专门 postmortem 读取器提供，不得因 UI 进入复盘页面就修改历史事件的 visibility。

`AiDecisionView` 至少包含：自己的底牌、公共牌、各座位 `stack / streetContribution / handContribution / 弃牌 / 全下` 状态、按钮与位置、`currentBet`、`lastFullRaiseSize`、`raiseReopenThreshold`、允许的历史统计。它不得包含 `seed`、`deckFingerprint`、`rngState`、他人未公开底牌、`allInEvaluated` 或其他玩家的 `owner` 事件。

### 2.3 数值编码

- Dart/数据库中的**实际筹码**使用有符号 int64 最小单位，数据库列使用 INTEGER。
- JSON payload 中的实际筹码字段使用十进制字符串，例如 `"100"`，避免跨语言精度损失；禁止科学计数法、浮点和小数筹码。
- `expectedNet`、候选 `EV`、equity、`decisionLossBB` 等可为分数的计算值不得整数化，也不得先写成 double，统一使用有理数：

```json
{
  "numerator": "160",
  "denominator": "3"
}
```

有理数分子/分母使用 int64 十进制字符串，分母必须为正，写入前约分到最简；计算溢出时返回 `unavailable`，不得静默舍入。模型若采用定点近似，必须在 `policyVersion` 中声明 scale 和舍入方式，不能与精确枚举混称。
- `seq`、人数、次数、毫秒在 Dart 内部使用 int64；v1 的 `seq` / `nextSeq` 使用 JSON 整数，仅当超过 2^53 时才降级为十进制字符串；其余计数使用 JSON 整数。所有实际筹码乘加在写入前检查溢出和筹码守恒；有理数只用于评估和统计，不直接改变 stack。

## 3. 正常模式事件目录

标准手牌事件顺序为：`handStarted → shuffleRecorded → blindPosted(SB/BB) → holeCardsDealt → streetStarted(preflop) → actionApplied*`。进入翻牌/转牌/河牌时依次为 `burnApplied → communityCardsDealt → streetStarted → actionApplied*`。结算按 `uncalledBetReturned? → showdownRevealed? → potSettled* → handCompleted`；只剩一名未弃牌玩家时跳过摊牌，全下时按相同顺序发完剩余公共牌。任何实现不得依赖动画完成顺序代替该领域顺序。

### 3.1 牌桌与会话

| 类型 | 关键 payload | 可见性 |
|---|---|---|
| `tableCreated` | `initialSessionId`、`tableConfig`、hero `playerId`、初始座位；payload 只作冗余展示，必须同事务为每个座位追加 `buyInApplied(kind = initial)` 事件 | public |
| `sessionStarted` | `sessionId`、`reason = newTable / newSession / resume`、起始序号 | public |
| `sessionClosed` | `reason = leftTable / inactivity / abandoned`、结束序号 | public |
| `buyInApplied` | `playerId`、`kind = initial / rebuy`、`amount`、`stackAfter` | public |
| `opponentReplaced` | `seat`、`oldOpponentId`、`newOpponentId`、`personaId`、`startingStack` | public |
| `tablePaused` / `tableResumed` | `reason = appBackground / userPause / recovery`、`lastCommittedSeq`；恢复事件不得产生新手牌 | public |
| `tableClosed` | `reason = leftTable / abandoned / heroBusted`、最终筹码、`finalHandStatus = completed / abandoned / none` | public |

补码、补位和离桌只能位于两手之间。`tableCreated` 必须同时写入首个 `sessionStarted`，两者与首个活跃快照在同一事务提交。`opponentId` 按 `tableId` 生成；新桌创建新 `opponentId`，不得复用旧桌 ID。

### 3.2 手牌与随机信息

| 类型 | 关键 payload | 可见性 |
|---|---|---|
| `handStarted` | `handNumber`、按钮/SB/BB 座位、玩家起始筹码、`bigBlind`、`assistanceMode = assistedTraining / unassisted`、`hintCount = 0`、`undoCount = 0`、`eligibleForOfficialStats` 初值（`assistanceMode = unassisted` 时为 `true`，否则 `false`） | public |
| `shuffleRecorded` | `shuffleAlgorithmVersion`、`seed`、`deckFingerprint`、`drawIndex = 0` | system |
| `holeCardsDealt` | `playerId`、`seat`、`cards`、`drawIndexAfter` | owner |
| `burnApplied` | `street`、`count = 1`、`drawIndexAfter`；牌面由随机状态重建 | system |
| `communityCardsDealt` | `street`、`cards`、`drawIndexAfter` | public |
| `streetStarted` | `street`、公共牌、`firstActorSeat`、初始下注级别 | public |
| `handAbandoned` | `reason`、逐座位作废退款、`endStacks`、`handStatus = abandoned`、最终状态哈希；与 `tableClosed` 同事务，不做正常结算 | public |
| `handCompleted` | `endStacks`、`netChipsByPlayer`、`reachedShowdown`、最终状态哈希、`handStatus = completed` | public |

`handStarted` 前必须完成所有补码/补位。`shuffleRecorded` 必须紧跟该手开始事务中的随机初始化，不得等首次需要公共牌时重新洗牌。

`handAbandoned` 的逐座位退款必须满足 `abandonRefund = grossCommitted - revertedChips - uncalledReturned`；此前 `uncalledBetReturned` 已退金额不得再次退还。作废退款、`handAbandoned`、`tableClosed` 和活跃指针关闭必须同事务且幂等。

### 3.3 盲注与动作

`blindPosted`：

```json
{
  "seat": 2,
  "playerId": "ai_...",
  "blind": "big",
  "amountAdded": "100",
  "stackAfter": "9900",
  "betLevelAfter": "100",
  "isAllIn": false
}
```

`actionApplied`（动作前 `stack = 10000`、`currentBet = 100`、本街此前投入为 0）：

```json
{
  "street": "preflop",
  "seat": 0,
  "playerId": "hero",
  "action": "raise",
  "isAllIn": false,
  "toCallBefore": "100",
  "amountAdded": "400",
  "streetContributionAfter": "400",
  "handContributionBefore": "0",
  "handContributionAfter": "400",
  "stackAfter": "9600",
  "betLevelAfter": "400",
  "lastFullRaiseSizeAfter": "300",
  "isFullRaise": true,
  "decisionDurationActiveMs": 4200
}
```

约束：

- `action` 为 `fold / check / call / bet / raise`，全下用 `isAllIn = true` 补充，不能另造会丢失跟注/加注语义的 action。
- `amountAdded` 是本次实际从 stack 移出的筹码；短全下也必须准确记录。
- `betLevelAfter`、`lastFullRaiseSizeAfter` 和 `isFullRaise` 用于审计，回放时仍须按 `normal-rules-v1` 重新计算并校验。
- `decisionDurationActiveMs` 只统计该玩家前台可行动时间；AI 计算时间与人格刻意节奏分开记录，不能混成玩家思考时间。**AI 事件不携带 `decisionDurationActiveMs`**（AI 没有前台可行动时间）；AI 的节奏由 `performedPaceMs` 表达，计算耗时由 `aiComputationRecorded.computeDurationMs` 表达。

AI 产生的 `actionApplied` 额外携带 `performedPaceMs`（人格表演节奏，即玩家看到的下注速度，`public`，玩法信息）；`computeDurationMs`（isolate 真实计算耗时）记录在独立的 `system` 事件 `aiComputationRecorded` 中，不进入 public `actionApplied`。hero 动作不携带 `performedPaceMs`；下注节奏回放以 `performedPaceMs` 为准，不以事件间 `occurredAtUtc` 差值推导。

### 3.4 结算

| 类型 | 关键 payload | 可见性 |
|---|---|---|
| `uncalledBetReturned` | `seat`、`amount`、`reason` | public |
| `showdownRevealed` | 每个未弃牌 `seat/playerId/cards`；仅摊牌时成为公开信息 | public |
| `potSettled` | `potId = handId + ":" + level`、`level`（该池每名玩家投入上限，整数筹码字符串；主池为最低档）、`amount`（含零头）、`eligibleSeats`、`winnerShares[{seat, amount, oddChip}]`（`oddChip` 为该 share 获得的零头筹码数，0 或 1） | public |
| `handCompleted` | 见 §3.2；其 `endStacks` 必须与全部结算事件守恒 | public |

`winnerShares` 之和必须等于 `amount`，`oddChip` 之和等于该池零头。原始 `grossCommitted` 不从动作事件中删除，退回和奖励是独立事件。

### 3.5 教学与决策评估

| 类型 | 关键 payload | 可见性 |
|---|---|---|
| `assistanceChanged` | `assistanceMode`、启用项、变更原因 | owner |
| `realtimeEquityShown` | `decisionId`、equity 有理数、范围/模型版本、`method`、`iterationCount`、`rngConfigHash`、展示位置；事件自身序号即实际展示时点 | owner |
| `realtimeDecisionEvShown` | `decisionId`、候选 EV 有理数、范围/模型/策略版本、`method`、`iterationCount`、`rngConfigHash`、展示位置；事件自身序号即实际展示时点 | owner |
| `hintShown` | `hintType`、假设摘要；不得含真实对手底牌 | owner |
| `actionReverted` | `targetActionEventId`、恢复后状态哈希、补偿金额和随机游标 | public |
| `aiComputationRecorded` | `decisionId`、`computeDurationMs`、`adaptationStateHash`、`adaptationVersion`、`decisionSeed`、`producerVersion`；仅诊断，不参与玩法 | system |
| `decisionEvaluated` | `decisionId`、`decisionSeq`、`status`、`modelVersion`、`rangePolicyVersion`、`rangeVersion`、`policyVersion`、`candidatePolicyVersion`、`method`、`iterationCount`、`opponentModels[{seat, opponentId, personaId, personaRevision, rangeHash}]`、`rngConfigHash`、`candidateEvs[{candidateId, evChips}]`、`evChips`、`bestEvChips`、`lossBB`、`chosenActionEventId`、`assumptionsHash`、不可用原因 | owner |
| `allInEvaluated` | `asOfEventSeq`、`method = exactEnumeration`、`evaluatorVersion`、逐池权益、期望/实际/差值、`status = available / unavailable / structurallyIneligible`、`reason`（不可用或结构不符时必填） | system |

`realtimeEquityShown` 与 `realtimeDecisionEvShown` 记录**实际展示**，不是只计算未显示；两者可携带或引用对应评估，但必须发生在玩家动作之前。同一决策、同一评估版本只记录首次展示，动画帧和重复重建不得重复写事件；这里「实质变化」指 equity 变化超过 0.1 个百分点、候选动作集合变化、模型/范围版本变化或展示位置变化之一。`decisionEvaluated` 仍在动作确定后记录 `chosenActionEventId`，并可引用此前的展示事件。reducer 一旦读到任一实时展示、`hintShown` 或 `actionReverted`，就必须把该手永久标记为辅助训练并失去正式资格；不得由 UI 在结算时补写资格掩盖此前展示。

`decisionEvaluated` 候选 EV、期望净值和损失使用 §2.3 的有理数对象，展示用的 BB 小数不得写回事件。`status = unavailable` 时也必须记录原因，以便计算估算覆盖率。

`allInEvaluated` 只能在 `handCompleted` 提交后由带 `commandId` 的系统命令生成，唯一键为 `(handId, evaluatorVersion)`，重复评估必须幂等；它必须冻结到 `asOfEventSeq` 的全下时点计算：枚举所有合法剩余公共牌，不得读取实际未来牌序作为枚举输入。逐池保存投入、获胜份额、平局零头和 `evaluatorVersion`，不可用样本也记录原因。该事件为 `system` 可见，只能在手牌完成后通过专门 postmortem 读取器向 hero 发布，不能进入实时 owner 流或任何 AI 输入。统计投影按 `seq` 增量消费，允许后补评估更新该手的 All-in EV 聚合。

撤销只允许目标为 hero 最新玩法动作，且目标之后没有新的玩法事件。教学/生命周期事件可以存在；回放应用补偿事件时必须校验恢复后状态哈希，不得删除目标事件或重开随机序列。统计与对手适应投影必须使用补偿后的有效动作序列，排除被撤销目标动作；若适应模型已提前消费该动作，必须通过逆更新或重建移除其影响。

## 4. 命令与事件分离

UI、AI 和恢复服务提交命令，不直接写事件：

- `CreateTable`、`StartNextHand`、`ApplyPlayerAction`；
- `ApplyHeroRebuy`、`ReplaceBustedOpponent`；
- `RequestUndo`、`CloseTable`、`PauseTable`、`ResumeTable`；
- `RecordDecisionEvaluation`、`RecordAssistanceEvent`。

每个改变领域状态的命令携带 `commandId`、`tableId` 和 `expectedSeq`。规则服务只有在当前 `seq == expectedSeq` 时才能执行；AI 异步结果还必须匹配 `handId`，过期结果直接丢弃。

命令不是事实来源，不要求永久保存全部输入；`commands` 表至少保留幂等结果和最近审计信息。

## 5. drift 持久化模型

建议最小表结构（字段名可按 drift 风格映射，但约束不得减少）：

### `events`

- 主键：`(table_id, seq)`。
- 唯一：`event_id`；非空 `command_id` 以 `(table_id, command_id, command_event_ordinal)` 唯一，允许同一命令追加多个有序事件。命令级幂等由 `commands.command_id` 保证，不是每个事件独占一个 commandId。
- 索引：`(table_id, hand_id, seq)`、`(session_id, seq)`、`(type, table_id, seq)`。
- 保存完整 envelope 与 `payload_json`，原始事件只追加，不做 UPDATE/DELETE。

### `commands`

- `command_id` 主键；保存 `table_id`、`expected_seq`、`first_result_seq`、`last_result_seq`、`event_count`、`status = pending / committed / failed`、`created_at_utc`。
- 重试相同命令时直接返回原事件序号范围和结果，不再次执行规则。

### `active_tables`

- `table_id` 主键；v1 最多一条 `status = active / paused / awaiting_hero_rebuy / recovering` 的记录（数据库列统一 snake_case，JSON 枚举统一 camelCase）。`paused` 仍是可恢复活跃牌桌，`closed / abandoned` 不得保留活跃指针。
- 冗余保存可查询的 `game_mode`、`mode_config_json`、`mode_version`、`rules_version`、`session_id`、`snapshot_seq`、`snapshot_json`、`snapshot_hash`、`updated_at_utc`。
- 关闭后移除活跃指针，但不得删除事件历史。

### `snapshots`

- 主键：`(table_id, snapshot_seq)`；保存 `snapshot_version`、`state_json`、`state_hash`、`created_at_utc`。
- 活跃表保留最新快照即可；历史快照是否清理由存储策略决定，不影响事件事实。

### `projection_checkpoints`

- 主键：`(projection_name, stat_version, table_id)`；保存 `last_event_seq`、`data_version`、`updated_at_utc`。`data_version` 标识影响投影的数据修复批次，与 `stat_version` 独立；同一 `data_version` 内重复投影必须幂等。事件序号只在单桌内单调，跨桌投影必须逐表保存检查点，不能使用一个全局 `last_event_seq`。
- 每个统计聚合更新与对应检查点推进必须在同一事务完成；重复投影到已处理序号必须是幂等操作。跨桌查询读取各表投影后按指标规则合并，不能直接相加百分比。
- `statVersion` 变化时从 0 或明确兼容检查点重投影，不得沿用旧定义的检查点。

## 6. 快照内容

```json
{
  "snapshotVersion": 1,
  "tableId": "tbl_...",
  "sessionId": "ses_...",
  "handId": "hnd_...-OR-NULL",
  "nextSeq": 43,
  "nextHandNumber": 8,
  "tableStatus": "active",
  "gameMode": "normal",
  "modeVersion": 1,
  "rulesVersion": "normal-rules-v1",
  "modeConfig": {
    "seatCount": 6,
    "smallBlind": "1",
    "bigBlind": "2",
    "startingStack": "200",
    "ante": "0"
  },
  "tableState": {},
  "rngState": {},
  "assistanceState": {},
  "stateHash": "sha256:..."
}
```

`tableState` 必须完整覆盖：

- 座位、玩家/对手身份、可用筹码、按钮、当前手牌、街和 `currentDecisionId`；
- 底牌、公共牌、burn/牌堆游标、各街与全手有效投入、历史投入及撤销补偿；
- `currentBet`、`lastFullRaiseSize`、每名玩家的 `raiseReopenThreshold`、已行动/弃牌/全下状态；
- 待跟注额、边池构造输入、未跟注退回、待结算状态；
- `handId/sessionId`、当前决策点；辅助相关字段统一放在 `assistanceState`，不在 `tableState` 重复。

`tableStatus` 取值为 `active / paused / awaitingHeroRebuy / recovering / closed`。`tableState` 保存领域状态；`assistanceState` 只保存 `{assistanceMode, hintCount, undoCount, eligibleForOfficialStats}`，不得与领域状态混写。

`rngState` 至少包含 `shuffleAlgorithmVersion`、`seed`、`deckFingerprint`、`drawIndex`。`seed` 为 64 位无符号整数的十进制字符串；`shuffleAlgorithmVersion` 当前为 `fisher-yates-v1`。`fisher-yates-v1` 的定义固定为：

- **初始牌堆**：按 `(rank - 2) * 4 + suit` 升序排列，`rank` 2..14、`suit` 顺序 `s,h,d,c`，得到 `2s,2h,2d,2c,3s,...,Ac` 的 52 张数组。
- **PRNG**：`splitmix64`；`u = (next64() >> 11) × 2^-53`；`seed` 按大端解释。
- **无偏抽样**：`j = i − floor(u × (i + 1))`；若 `next64() ≥ 2^64 − (2^64 mod (i + 1))` 则重抽，直到落在可接受区间。
- **洗牌循环**：`for i = 51 down to 1 { j = ...; swap(deck[i], deck[j]); }`。
- **抽牌**：从 `deck[0]` 开始按 `drawIndex` 升序取牌，取出的牌不再放回。
- **指纹**：`deckFingerprint = sha256(按 drawIndex 顺序、每张牌两位十六进制编码、逗号分隔)`；只用于校验，不能替代上述算法定义。

它只能出现在 system 快照边界，不得序列化进 `AiDecisionView` 或实时 hero 状态。

`stateHash` 的输入是**排除 `stateHash` 与 `snapshot_hash` 字段后**的规范化快照 JSON，即 `sha256(JCS({snapshotVersion, tableId, sessionId, handId, nextSeq, nextHandNumber, tableStatus, gameMode, modeVersion, rulesVersion, modeConfig, tableState, rngState, assistanceState}))`（`JCS` 指 RFC 8785 JSON Canonicalization Scheme）；`active_tables.snapshot_hash` 必须等于 `snapshots.state_hash`。规范化要求对象键排序、集合语义明确、金额字符串统一、无浮点。哈希用于校验，不替代完整状态。

## 7. 原子提交流程

每个命令必须按以下顺序执行：

1. 检查 `commandId` 是否已有结果；有则直接返回。
2. 校验 `tableId / expectedSeq / handId` 和命令发送者权限。
3. 从最新已提交状态执行纯规则转换，生成事件和新快照。
4. 校验事件 schema、序号、合法动作、随机游标、可见性和筹码守恒。
5. 在一个 drift 事务中写入命令结果、全部事件、最新快照和活跃表指针；任一步失败则全部回滚。
6. **提交成功后才向 UI isolate、AI 调度和统计投影发布新状态。** 未提交的动画或点击不得视为已发生动作。

统计投影可以异步，但不得反向修改玩法事件。活跃快照与玩法事件必须同事务，统计缓存可使用自己的 `dataVersion`；统计聚合与 `projection_checkpoints` 必须原子推进，不能出现已更新聚合却未推进检查点而重复计数。

## 8. 冷启动恢复协议

1. 打开数据库并完成必要迁移；查询未关闭活跃牌桌。
2. 校验 `gameMode / modeConfig / modeVersion / rulesVersion`，加载对应规则适配器。
3. 校验最新快照版本、序号和 `stateHash`；不可信快照直接丢弃，不进入 UI。
4. 从最近可信快照重放其后的全部事件；无快照则从该桌首个事件重放。
5. 检查 `(tableId, seq)` 连续、hand/session 归属、随机游标、状态哈希和筹码守恒。
6. 重建完整领域状态，并异步生成新快照；恢复期间不得接受新动作。
7. 首页显示「继续对局」，由玩家确认后进入同一决策点。未完成手牌不重复创建 `handId` 或统计机会。
8. 任一不可修复校验失败时保留原始数据并显示恢复错误；不得自动删档、重发牌或创建新桌。

恢复后所有未提交 AI/动画任务以旧 `expectedSeq` 失效。只恢复稳定领域状态，不按墙钟时间补跑动作或动画。

## 9. 迁移与重投影

- 数据库 schema、事件 schema、快照 schema、规则和统计版本分别演进，不得共用一个含义模糊的版本号。
- 事件优先使用逐版本 `upcast` 读取，原始 payload 保留。需要物理迁移时必须事务执行、保留备份并验证事件数和哈希。
- 活跃手牌始终使用其 `rulesVersion`；若新版本不再支持旧规则，必须阻止破坏性升级并保留恢复路径，不得在手牌中换规则。
- 不兼容快照可删除后从事件重建；事件本身不得因快照升级而改写。
- 指标定义变更提升 `statVersion` 并重投影；影响投影的数据修复提升 `dataVersion`，同时保留补偿事件。

## 10. 保留、导出与测试

- v1 只保留一个活跃表指针，已完成牌局事件继续用于统计和复盘。
- CSV、分享卡片和普通日志不得包含种子、完整牌堆、他人未公开底牌或 AI 私有模型；事后全信息导出必须单独授权和命名。
- 至少覆盖：schema 校验、金额字符串、事件序号、幂等命令、可见性矩阵、事务前后故障、快照损坏重建、重复恢复、撤销补偿、迁移和全量回放。`payload_json` 与 `state_json` 的 schema 必须由版本化 registry 校验，未知必填字段或未知事件类型不得静默忽略。
- 固定 golden：`TableConfig + seed + command list -> event JSON + final state hash`。比较前必须归一化：`eventId / commandId` 替换为按 `seq` 递增的占位符，删除 `occurredAtUtc / activeElapsedMs / producerVersion` 或替换为固定值；只比较 `type / seq / payload / stateHash`。跨版本若规则未变，事件语义和最终领域状态必须一致。
