# 正常模式规则表（normal-rules-v1）

> 状态：正常模式 v1 的实施基线。适用于单机 NLHE 现金桌，不适用于单桌锦标赛或鱿鱼模式。
> 本文件中的「必须 / 不得」是验收条件；金额一律使用整数筹码最小单位，不用浮点数记账。

## 1. 范围与配置

### 1.1 v1 明确支持

- 2～9 人，人数包含 hero；初始 AI 数量为 `seatCount - 1`。
- 默认 6 人、SB/BB = 1/2；支持 1/2、2/5、5/10、10/20 和合法整数自定义盲注。
- hero 与初始 AI 均以 `100 * bigBlind` 入座。
- 固定按钮、位置、底池、边池、全下、摊牌和确定性回放规则。

### 1.2 v1 明确不支持

- ante、rake、straddle、run it twice、保险、现金兑换、真钱支付。
- 手牌中途加入或离桌后继续参与该手、sit-out、时间银行、超时自动弃牌。
- 多桌、升盲、淘汰名次、鱿鱼支付；这些属于其他模式。

### 1.3 配置校验

`TableConfig` 至少包含：

| 字段 | 规则 |
|---|---|
| `seatCount` | 整数，2～9；生产路径必须校验，不能只依赖 `assert` |
| `smallBlind` / `bigBlind` | 正整数，且 `smallBlind < bigBlind` |
| `startingStack` | 正常模式 v1 必须等于 `100 * bigBlind` |
| `ante` | 固定为 0 |

所有乘法、加法和序列化都必须检查安全整数范围；无法安全表示时拒绝配置，不得溢出或转成 double。

## 2. 座位、身份与筹码

- 逻辑座位编号为 `0 .. seatCount - 1`，顺时针递增。hero 固定在逻辑座位 0，UI 的底部居中展示不改变逻辑顺序。
- 每个座位保存 `playerId`；AI 另外保存 `personaId` 和 `opponentId`。人格相同不等于同一对手，对手笔记、适应和宿敌统计按 `opponentId` 关联。`opponentId` 按 `tableId` 生成：新桌创建新 `opponentId`，适应与宿敌统计从零开始；同一 `tableId` 内跨 session 保留。
- `seatCount` 是正常模式固定桌型，不因补位改变。每手开始时所有座位必须已有可用玩家和筹码，否则不得发牌。
- 每个动作中的 `stack` 指尚未投入本手的可用筹码；`streetContribution` 指本街当前有效投入；`handContribution` 指本手当前有效累计投入，包含盲注、跟注并随撤销补偿恢复；`effectiveCommitted ≡ handContribution`。历史全部投入另以逐座位字段 `grossCommitted_i` 审计，聚合时写 `Σ grossCommitted_i`。

## 3. 手牌间补位、补码与离桌

### 3.1 AI 破产

- 只能在 `handCompleted` 后处理。若 AI 结算后筹码为 0，下一手开始前以新 `playerId` / `opponentId`、由注入随机源从当前可用人格中按记录种子均匀选择的 `personaId`、100BB 入座；选择结果写入 `opponentReplaced.personaId`，同一 `tableId` 内可复现。
- 新 AI 是新的统计对手，不继承旧 `opponentId` 的笔记、适应样本或宿敌战绩；座位号保持不变。
- 补位是显式 `opponentReplaced` 事件，增加 100BB 的外部虚拟筹码来源，不得伪装成底池盈利。

### 3.2 hero 破产与补码

- hero 结算后筹码为 0 时，牌桌进入 `awaitingHeroRebuy`，不得直接把 hero 替换成 AI。
- hero 可选择补码 100BB 或离桌。补码保留 `playerId`、`tableId` 和当前牌桌历史，追加 `buyInApplied(kind = rebuy)`；离桌追加 `tableClosed`。
- hero 有筹码但不足 1BB 时按短筹码继续，不强制补码；v1 不提供非破产 top-up。

### 3.3 离桌与放弃

- 正常离桌只在两手之间进行，记录最终筹码并关闭牌桌。
- 手牌中退出应用、返回后台或进程被杀不等于离桌，必须保留活跃牌桌供恢复。
- 玩家明确放弃进行中的牌桌时，必须二次确认，并在同一事务中追加 `handAbandoned` 和 `tableClosed`：按座位退回 `abandonRefund_i = grossCommitted_i - revertedChips_i - uncalledReturned_i`，即历史投入扣除已撤销部分和此前已退回的未跟注投注。当前手牌记为 `abandoned`，不产生赢家、不做摊牌或正常底池结算、不计入正常完成手牌统计。全部原始事件保留，退款不得重复执行。
- 该「作废并退款」是本产品为避免训练筹码悬置而设的 house rule，不宣称是通用赌场离桌规则。归档后另开新桌使用新 `tableId`，不得继承旧桌状态。

## 4. 会话、按钮与发牌

### 4.1 会话

- 一次 `tableCreated` 同时创建 `tableId` 和首个 `sessionId`；同一牌桌可包含多次 hero 补码，补码不自动换 `sessionId`。
- 没有未完成手牌且连续 30 分钟无行动时，下一手开始前必须结束旧 session 并创建新 session；`tableId` 不变。这里的「30 分钟」以 `activeElapsedMs` 计，后台停留不计入；恢复后若前台空闲累计达到 30 分钟，在下一手开始前切分。
- 存在未完成手牌时不得切分 session。后台恢复、快照重建不创建新 session。

### 4.2 按钮与盲注座位

- 新桌首手由注入的随机源从所有座位中公平选择按钮，结果写入事件。
- 后续手牌从上一手按钮座位开始，顺时针移到下一个已入座且有筹码的座位。正常模式补位已在发牌前完成；使用移动按钮，不引入 dead-button 或漏盲规则。
- 3 人及以上：按钮后两个座位依次为 SB、BB。
- 单挑：BTN 兼任 SB，另一座位为 BB。
- SB/BB 按配置投入盲注；筹码不足时投入全部筹码并记为全下。**多路场景中，即使 BB 实际短筹码投入小于配置 BB，本手翻前下注级别仍为完整 BB。** 单挑是例外：若 SB 已投入超过 BB 的实际投入，`currentBet` 取实际最高投入，SB 可 check，不得要求 SB 再跟注到完整 BB；BB 的短全下只影响其可赢取的底池上限。

精确位置按以下翻前行动顺序生成，归一化角色同时固定，不再临时按座位号解释：

| 人数 | 翻前顺序（先 → 后） | 非 BTN/SB/BB 的角色映射 |
|---|---|---|
| 2 | BTN/SB → BB | 无 |
| 3 | BTN → SB → BB | 无 |
| 4 | UTG → BTN → SB → BB | UTG = ep |
| 5 | UTG → CO → BTN → SB → BB | UTG = ep，CO = lp |
| 6 | UTG → HJ → CO → BTN → SB → BB | UTG = ep，HJ = mp，CO = lp |
| 7 | UTG → UTG+1 → HJ → CO → BTN → SB → BB | UTG/UTG+1 = ep，HJ = mp，CO = lp |
| 8 | UTG → UTG+1 → LJ → HJ → CO → BTN → SB → BB | UTG/UTG+1 = ep，LJ/HJ = mp，CO = lp |
| 9 | UTG → UTG+1 → UTG+2 → LJ → HJ → CO → BTN → SB → BB | UTG/UTG+1 = ep，UTG+2/LJ = mp，HJ/CO = lp |

`BTN / SB / BB` 的角色恒为 `btn / sb / bb`。归一化角色只用于对照，原始事件仍保存上表的精确位置和 `seatCount`。

> 9 人桌为保持 2/2/2 分桶，HJ 归入 `lp`；因此 HJ 在 8 人桌是 `mp`、在 9 人桌是 `lp`。跨桌型按角色聚合时必须保留 `seatCount` 并可拆分，不得把 8 人 HJ 与 9 人 HJ 直接视为同一策略条件。

### 4.3 洗牌与发牌

- 每手只洗一次 52 张牌，记录 `shuffleAlgorithmVersion`、种子、牌堆指纹和抽取游标；生产随机源不得为制造戏剧性操纵结果。
- 从 SB 起顺时针，每人一张，共两轮发底牌；单挑从 BTN/SB 起，每人一张，共两轮。翻牌前 burn 1 张、发 3 张，转牌和河牌各 burn 1 张、发 1 张。
- 回放必须由相同算法版本、种子和游标重建相同牌堆。完整牌堆、未发公共牌和他人未公开底牌不得进入 AI 或实时 UI 输入。

## 5. 行动顺序与回合结束

- 翻前，3 人及以上由 BB 左侧第一个仍可行动玩家开始；单挑由 BTN/SB 先行动。
- 翻后由按钮左侧第一个未弃牌且仍可行动玩家开始；单挑由 BB 先行动。
- 已弃牌或已全下玩家不再行动；行动顺时针跳过这些座位。
- 出现以下任一情况时不再产生下注动作：
  1. 只剩 1 个未弃牌玩家，立即进入未跟注退回和结算；
  2. 所有未弃牌玩家均已全下，按顺序发完剩余公共牌后摊牌；
  3. 本街所有未弃牌、未全下玩家都已行动，且其 `streetContribution` 等于当前下注级别。

## 6. 合法动作与最小加注

### 6.1 基础量

- `currentBet`：本街当前下注级别，不是某个玩家实际短筹码投入。
- `toCall = max(0, currentBet - ownStreetContribution)`。
- `lastFullRaiseSize`：最近一次完整下注/加注的增量；翻前初始为 BB，翻后每街初始为 BB。
- `minRaiseTo = currentBet + max(lastFullRaiseSize, BB)`。
- 翻后无人下注时，最小下注为 BB；任何下注或加注都不得超过玩家可用筹码，除非规则明确允许短全下。

### 6.2 动作集合

| 动作 | 条件与结果 |
|---|---|
| `fold` | 任何轮到自己行动时可用（含 `toCall == 0` 的 check 局面）；弃牌后不能赢得任何底池，已投入筹码留在池中。UI 可在 `toCall == 0` 时弱化该按钮以避免误触 |
| `check` | `toCall == 0` 时可用，不增加投入 |
| `call` | `toCall > 0` 时可用；投入 `min(toCall, stack)`，不足时为短全下跟注 |
| `bet` | `currentBet == 0` 且 `stack > 0` 时可用；非全下下注至少 BB |
| `raise` | `currentBet > 0` 且玩家有加注权时可用；非全下必须至少到 `minRaiseTo` |
| 全下 | 投入全部剩余筹码；以 `bet / raise / call + isAllIn` 表示。短全下可以低于最小下注或最小加注，但不能绕过加注权 |

只剩一个未弃牌玩家时不得再要求动作。不得通过 `raise` 事件把实际投入写成超过 stack 的值。

### 6.3 完整加注与加注权重开

- 当 `newBetLevel - previousBetLevel >= max(lastFullRaiseSize, BB)` 时，该动作是完整加注；更新 `lastFullRaiseSize` 为上述差值。
- 小于该增量的全下是短全下：可以提高 `currentBet`，但不更新 `lastFullRaiseSize`。
- 尚未在本街行动的玩家始终拥有完整动作集合。
- 玩家每次 `check / call / bet / raise` 后，记录自己的重开阈值：
  `raiseReopenThreshold = ownStreetContributionAfterAction + max(lastFullRaiseSizeAfterAction, BB)`。
- 玩家行动后，只有当其他玩家的完整加注，或多个短全下的累计增量使 `currentBet >= raiseReopenThreshold` 时，该玩家才重新获得加注权。未达到阈值时仍可跟注或弃牌，但不得再加注，包括不得用全下变相加注。

### 6.4 必过示例

以下 BB = 100：

1. 翻前 `currentBet = 100`，UTG 最小加注到 200（增量 100，`lastFullRaiseSize = 100`）；A 再加注到 300（增量 100，`lastFullRaiseSize` 仍为 100），下一名玩家最小加注到 400。
2. 翻后 A 下注 100，B 全下到 150：若 A 已行动，A 只能跟注 50 或弃牌，不能加注；尚未行动的 C 最小加注到 250。
3. 接上例，C 又全下到 200：A 自上次行动后累计面对增量 100，达到重开阈值，可加注；此时最小加注到 300。
4. A 下注 100，B 加注到 250：完整加注为 150，下一名有行动权的玩家最小加注到 400。

## 7. 未跟注退回、边池与摊牌

### 7.1 未跟注投注退回

构造底池前，若最高投入档位只有一名**仍未弃牌**的玩家，其超过第二高档位的部分必须先退回。退回不是盈利，不得进入底池或改变该玩家的总投入审计记录。若最高投入者已经弃牌，其超过第二高档位的部分作为死钱留在底池，不退回；该死钱按边池构造规则归入对应底池。

例：A 投入 1000，B、C 分别全下 500，且无人再行动，则 A 先退回 500，实际底池为 1500。

走牌（walk）例：SB 50、BB 100，所有人弃牌到 BB。最高档 BB 100 唯一，第二档 SB 50，BB 先退回 50，底池为 100；BB 净赢 50。事件序列为 `uncalledBetReturned(seat = BB, amount = 50)` 后 `potSettled(amount = 100)`。短 BB 全下分两种：BB 40、SB 50 且 SB 仍在手中时，SB 先退回 10，底池 80；若 SB 弃牌，SB 的 10 作为死钱留在底池，底池 90，BB 净赢 50。

### 7.2 边池构造

1. 先完成未跟注退回，再按各玩家本手用于底池的投入排序。
2. 从低到高按每个投入档位分层；每层金额 = 相邻档位差 × 达到该档位的玩家数。
3. 弃牌玩家的投入仍计入底池，但不在其获胜集合内；全下玩家只能参与其投入覆盖的层。
4. 主池先结算，边池按投入档位从低到高结算。无 rake，每层金额与 winner shares 必须满足整数守恒。

例：三人投入 `[150, 100, 60]`，最高档唯一，先退回 50；退回后为 `[100, 100, 60]`，形成 `60 × 3 = 180` 主池和 `40 × 2 = 80` 边池。若其中一人已弃牌，其投入仍留在对应底池，但不进入该池获胜集合。

### 7.3 摊牌与牌型

- 仍有至少两名未弃牌玩家时，v1 自动公开所有未弃牌玩家底牌并评估，不提供主动 muck。
- 从 7 张牌中选最佳 5 张；牌型相同时比较规则踢脚，花色无大小。完全相等则平分其可赢底池。
- 只剩一名未弃牌玩家时无需摊牌，该玩家赢得其可参与的全部底池。
- 实时 AI 和教学提示不得使用未公开底牌；完整信息只能在允许的事后复盘中展示。

### 7.4 平局与零头筹码

- 每个底池独立计算 `floor(potAmount / winnerCount)`。
- 剩余零头按每次 1 筹码，从按钮左侧开始顺时针分配给该底池的首批获胜玩家；只有该底池的 winner 有资格获得零头。
- 主池和各边池分别应用此规则，不用花色、座位 0 优先或 hero 优先打破平局。

例：BTN 在座位 8，100 池由座位 0/3/6 平分，则座位 0 得 34，其余各 33；101 池则座位 0/3 各 34，座位 6 得 33。按钮或中间座位已弃牌不影响顺时针查找获胜者。

## 8. 筹码守恒与结果口径

### 8.1 手内守恒

无 rake 且手内没有买入事件。设：

- `initialTotal`：本手开始前所有座位筹码总和；
- `availableSum`：当前所有座位未投入筹码总和；
- `grossCommitted_i`：第 i 个座位本手所有盲注、下注、跟注和加注的历史投入总和；聚合时写 `Σ grossCommitted_i`；
- `revertedChips_i`：第 i 个座位经教学补偿撤销的历史投入，仅用于训练账目恢复；
- `uncalledReturned_i`：第 i 个座位已退回的未跟注投注，不包含作废手牌退款；
- `abandonRefund_i`：第 i 个座位在作废手牌时退回的金额；
- `refunded`：`refunded = Σ uncalledReturned_i + Σ abandonRefund_i`，即未跟注退回与作废退款的并集；
- `potAwards_total`：已结算回所有座位的底池奖励总和，`potAwards_total = Σ potSettled.amount = Σ winnerShares.amount`。

任意已提交状态必须满足：

```text
initialTotal = availableSum + Σ grossCommitted_i - Σ revertedChips_i - refunded - potAwards_total
```

手牌正常完成时必须满足 `Σ grossCommitted_i - Σ revertedChips_i - refunded = potAwards_total`，且所有底池清零；手牌作废时必须满足 `Σ revertedChips_i + refunded = Σ grossCommitted_i`、`potAwards_total = 0`。任何事务提交前都要验证该不变量。

### 8.2 外部筹码事件

初始买入、hero 补码、AI 补位和离桌取出只能发生在两手之间，必须显式记录外部筹码增减。它们不属于底池盈利，也不得被改写成发牌或结算结果。

### 8.3 原始手牌盈亏

```text
effectiveCommitted = handContribution = grossCommitted - revertedChips
handNetChips = potWinnings + uncalledReturned - effectiveCommitted
handNetBB = handNetChips / bigBlind
```

本节公式中的 `grossCommitted`、`revertedChips`、`uncalledReturned` 均指 hero 单座位；全桌守恒式中的 `Σ grossCommitted_i` 等为逐座位聚合。

买入、补码和 AI 补位不计入 `handNetChips`。`uncalledReturned` 只用于还原本金，不能单独当作盈利。

## 9. 教学撤销、后台与恢复

- 教学撤销只允许撤销 hero 最新一个已提交动作，且目标动作是当前手最后一个事件，其后没有 `burnApplied / communityCardsDealt / streetStarted / potSettled / handCompleted`；否则 `RequestUndo` 返回 `unavailable(reason = streetAlreadyAdvanced)`。追加 `actionReverted` 补偿事件并完整恢复动作前领域状态，不删除原事件。
- 撤销后不得重新洗牌或改变后续随机序列。撤销使本手保持辅助训练资格，不能进入正式统计。
- 后台、杀进程和设备重启不改变按钮、下注级别、加注权、牌堆游标或随机结果；恢复以最后完整事务为准。
- 未完成手牌不计入完成手数、原始盈亏或机会分母；动作和撤销事件仍保留用于审计。

## 10. 最低规则夹具

实现前先把以下夹具写成固定输入/期望 JSON；任何规则改动都先更新失败测试，再修改引擎：

1. 2～9 人按钮、SB/BB、翻前/翻后顺序，覆盖单挑和 BB 短筹码。
2. §6.4 的四个加注示例，以及已 check 后面对短全下和完整下注的区别。
3. 单个短全下不重开、多个短全下累计重开、完整加注立即重开。
4. 三人不同投入的最高档退回、主池/多级边池、弃牌投入、平局零头。
5. 只剩一人、全员全下、翻后无人下注、短筹码跟注等回合结束路径。
6. 每手任意动作序列的筹码守恒、确定性回放和快照前后一致性。
7. AI 破产补位、hero 补码/离桌、手牌中放弃归档，确保外部筹码与底池盈亏分离。
8. 先撤销、再发生未跟注退回，随后在全下运行公共牌期间放弃：作废退款只退 `grossCommitted - revertedChips - uncalledReturned`，不得重复退回已撤销或已退金额，最终各座位恢复本手开始前筹码。
9. 单挑 SB 50 / 短 BB 40 全下：SB 可 check，不得被要求跟注到完整 BB；底池与退回金额正确。
10. 最高投入者弃牌：A 投入 1000 后弃牌，B、C 全下 500；A 的超额 500 作为死钱留在底池，不退回。
11. 走牌与短 BB：SB 50、BB 100 全部弃牌；BB 先退回 50，底池 100。短 BB 40、SB 50 且 SB 仍在手中时，SB 退回 10，底池 80；若 SB 弃牌，SB 的 10 作为死钱留在底池，底池 90，BB 净赢 50。
12. 撤销边界：check 结束该街后尝试撤销，必须返回 `unavailable(streetAlreadyAdvanced)`，不得重发公共牌。
