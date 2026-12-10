# 决策记录（decisions）

> 记录影响实现的产品/工程决策与待确认项。已定项 = 本仓库的实施事实；待确认项不阻塞 W0–W2，但必须在对应周开工前确认。变更已定项需在此登记新条目并说明理由。

## 已定（D）

### D-001 扑克牌编码

- 牌面字符串：rank ∈ `2-9,T,J,Q,K,A`、suit ∈ `s,h,d,c`（黑桃/红心/方块/梅花），如 `As`、`Td`。
- 内部整数编码：rank 2..14，suit 0..3；`card = (rank - 2) * 4 + suit`（0..51），比较只按 rank（[正常模式规则表](normal-mode-rules.md#73-摊牌与牌型) §7.3 花色无大小）。
- 事件 payload 中牌面用字符串数组；评估器内部用整数编码，转换只发生在边界。

### D-002 ULID 生成

- `eventId`/`commandId` 所需的 26 位 Crockford Base32 ULID 由 `poker_core` 内置实现（48bit UTC 毫秒 + 80bit 随机），**不引入第三方依赖**；同一毫秒内通过递增随机位保证单调，跨毫秒按时间戳递增。单测覆盖同毫秒多次生成、字符集与解码回读（[事件 Schema](event-schema.md#21-字段约束) §2.1）。

### D-003 golden 生成平台策略

- `goldens/ios/` 在 macOS 生成与校验，`goldens/android/` 在 Linux CI 生成与校验；本地默认只跑当前平台目录，避免字体渲染差异造成假失败。
- golden 字体统一使用仓库内捆绑字体（Inter + Noto Sans SC 子集），禁止依赖系统字体路径。

### D-004 主题：v1 仅深色

- [PLAN.md](../PLAN.md) §4.7 现代俱乐部方向即唯一主题；统计页等非牌桌界面也用同一深色令牌。浅色主题列入 v1.1 评估，v1 不预留双主题抽象（设计令牌层自然支持后续扩展）。

### D-005 本地化：v1 仅简体中文

- 文案资源走集中管理（便于 v1.1 扩展英文），但 v1 不做英文翻译与布局适配验收；字体按 [PLAN.md](../PLAN.md) §4.3 已定（Inter / Noto Sans SC）。

### D-006 对手笔记与宿敌战绩存储

- 笔记是用户内容，**不进玩法事件流**：drift 独立表 `opponent_notes(opponent_id PK, content, updated_at_utc)`，按 `opponentId` 关联（[正常模式规则表](normal-mode-rules.md#2-座位身份与筹码) §2：人格相同 ≠ 同一对手）。
- 宿敌战绩与适应统计 = 公共事件投影按 `opponentId` 分组；`opponentId` 按 `tableId` 生成，同一 `tableId` 内跨 session 保留，`opponentReplaced` 或新桌后新对手从零开始（[AI 策略引擎规格](ai-policy-spec.md#6-对手适应剥削-hero护栏) §6）。
- v1 取舍：宿敌战绩与适应只在同一 `tableId` 内累计；新桌新 `opponentId`，跨桌记忆从零开始。跨桌持久化列入 v1.1 评估，不在 v1 承诺。

### D-007 AI 节奏字段进入事件

- `actionApplied`（AI 动作）payload 扩展 `performedPaceMs`（public，玩法信息）；`computeDurationMs` 记录在独立的 `system` 事件 `aiComputationRecorded` 中，不进入 public `actionApplied`。定义见 [AI 策略引擎规格](ai-policy-spec.md#8-下注节奏马脚w8) §8、Schema 落点见 [事件 Schema](event-schema.md#33-盲注与动作) §3.3 补充段。

### D-008 Rive 依赖时点

- P0 马脚只依赖下注节奏（文本/高亮即可表达），**不引入 Rive**；头像用静态资源 + 简单帧动画占位。Rive 随 v1.1 微表情美术引入（[PLAN.md](../PLAN.md) §6）。

### D-009 v1 决策 EV 范围、foldCurve 基准与宿敌作用域

- **W7 决策 EV 只对「单挑、翻后」的决策出估算损失**；翻前、多人（>2 人）与动作过滤未定义的公开动作序列归入 `outOfScope`，不计入 `eligibleDecisionCount`，不使用 `unavailable`（[decision-ev-spec](decision-ev-spec.md#72-outofscope计入-outofscopedecisioncount-并披露不计入分母) §7.2）。
- **foldCurve 采用 ai-policy-spec §5.3 的单调递增表**（老张 450/550/650/750、小王 100/150/200/250、阿飞 150/200/250/300、陈姐 350/450/550/650、李工 300/400/500/600、实习生 250/350/450/550），作为 v1 校准初值；后续调参走 `personaRevision`，不改变 schema 语义。
- **`opponentId` 按 `tableId` 生成**；宿敌战绩与适应只在同一张桌内累计，新桌/补位从零开始；跨桌持久化列入 v1.1，不在 v1 承诺（[正常模式规则表](normal-mode-rules.md#2-座位身份与筹码) §2、[AI 策略引擎规格](ai-policy-spec.md#6-对手适应剥削-hero护栏) §6）。

## 待确认（Q）

> 不阻塞 W0–W2；按「最晚确认时点」排序。

### Q-01 教学 Equity 条的对手范围假设来源（最晚 W6）

推荐方案：默认取当前对手人格基线范围经动作过滤（`actionFiltered`），界面只读展示假设摘要；手动调范围列入 v1.1。影响 [decision-ev-spec](decision-ev-spec.md#3-对手范围模型) §3 的 `userAssumed` 语义是否开放。

### Q-02 Android / 灵动岛真机补测计划（最晚 W8 前给出时间点）

[AGENTS.md](../AGENTS.md) §7 已定 W3 真机验收 = iPhone 11，Android/灵动岛标「未真机验证」。需要明确补测的设备来源与时间，否则 W9 双端走查与 W10 内测存在验证缺口。

### Q-03 AI 思考的「快进」交互（最晚 W4）

[PLAN.md](../PLAN.md) §4.7 规定长动画可跳过，但未定义 AI 思考节奏（1–3s 表演等待）是否允许玩家点按加速。推荐：允许点按把剩余 `performedPaceMs` 压缩到 ≤300ms，节奏事件照常记录（跳过属于展示层，不改事件）。快进只改变展示等待；事件仍记录原始 `performedPaceMs`，如需复盘实际呈现时长，另记 `displayedPaceMs`（owner/诊断），不得改写 `performedPaceMs`。

### Q-04 生涯模式入口与盲注档位限制细则（v1.1，不阻塞 MVP）

[PLAN.md](../PLAN.md) §2.5 已定「v1.1 生涯模式可限制其入口盲注档位」，具体解锁条件（资金阈值/手数）待 v1.1 排期时确认。

### Q-05 上架素材与合规清单（W10 前）

隐私政策 URL、IARC 问卷答案、模拟赌博分级文案、截图规格、app 名称与图标；[PLAN.md](../PLAN.md) §8 只有合规注意，无素材清单。
