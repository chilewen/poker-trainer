# 德州扑克 App —— 方案与规划（Flutter 双端版）

> 定位：**一个有性格、会针对你的对手 + 让你学会读人的扑克训练器。**
> 不是"又一个德州扑克"，而是"你会记住那个叫老张的对手"。
> 技术：**Flutter + Dart 3，iOS + Android 双端，各自符合系统规范。**
> 规模：MVP 11 周（W0 准备 + W1～W10 开发）。

---

## 0. 普通 vs 特色：差在哪

| 普通扑克 App | 本产品 |
|---|---|
| 3 档难度滑块 | **12 个有性格、有名字、会记仇的固定对手** |
| AI 面无表情 | **马脚系统**：下注节奏、微表情携带可读信息 |
| 赢了就赢了 | **决策盈亏**：每一步立刻告诉你赚/亏多少 BB |
| 无限对局，无目标 | **生涯模式**：资金曲线、升级牌桌、宿敌战绩 |
| AI 永远不变 | **对手会适应你**：你太弃牌，它就疯狂诈唬你 |
| 一手好牌没法留 | **单手牌分享卡片**（可截图传播） |

---

## 1. 三大支柱特色

### 支柱 A：有性格、会针对你的对手

固定人格，**一个策略引擎 + 不同参数 = N 个对手**，不是写 N 个 AI。

| 对手 | 风格 | VPIP/加注 | 记忆点 |
|---|---|---|---|
| 老张 · 岩石 | 只打强牌，零诈唬 | 10% / 极低 | 加注=真有大牌 |
| 小王 · 跟注站 | 永不弃牌，从不加注 | 55% / 极低 | 打他必须价值下注 |
| 阿飞 · 疯子 | 高频加注，超池诈唬 | 70% / 极高 | 和他拼运气 |
| 陈姐 · 演员 | 慢打强牌，弱牌装强 | 25% / 高 | 马脚全部反向 |
| 李工 · 职业 | 接近 GTO，范围平衡 | 22% / 中 | 最难打，教科书 |
| 实习生 · 鱼 | 不看位置，算错赔率 | 40% / 低 | 新手提款机 |
| ……共 12 人，分 4 档牌桌解锁 | | | |

**三个让它活起来的机制**

1. **跨 session 学习与剥削**：每个对手统计你的 VPIP / PFR / 各位置弃牌率。
   - 你对 3-bet 弃牌率 > 70% → 对手提高 3-bet 诈唬频率
   - 你爱跟注 → 对手减少诈唬、全价值下注
   - 调整发生时给一条半透明提示：*"老王注意到你很少弃牌"* —— 让玩家**感觉到**自己被读
2. **对手笔记**：玩家可给每个对手写笔记，跨 session 保留。
3. **宿敌战绩**：`vs 老张：37 手，-14.5BB`。打不过就专门研究他。

### 支柱 B：马脚系统（Tells）—— 真正的差异化

真实扑克里，**下注速度就是信息**。几乎没有 app 把它做成机制。

- 每个对手有"下注节奏指纹"：岩石型强牌**秒下注**、弱牌长考后弃；演员型**故意在诈唬前停顿 3 秒**
- 头像微表情：短暂的眼神/手指动作（Rive 动画，按人格设定，有的准、有的骗人）
- 教学开关：可开启"马脚提示"，高亮显示可疑节奏
- **关键设计**：马脚必须**有真有假**，可信度是人格参数之一

### 支柱 C：看得见的进步

1. **Equity 直播条**：像体育转播的胜率曲线，翻牌前后实时跳动。
2. **决策盈亏**（核心）：每一步立刻给出 EV 差 —— *"这步 call 亏了 0.8BB，弃牌更好"*。
3. **牌局诊所**：session 结束给漏洞诊断，并生成针对性训练场景。

---

## 1.5 个人数据统计体系（六层）

**设计原则**：统计的敌人不是"少"，而是"多而无用"。每条指标必须满足三条之一 ——
① 能推出一个具体动作；② 有对照基准；③ 能切片。

### L0 总览仪表盘
手数 / 总盈亏(BB) / **BB/100** / 标准差 / 资金曲线 / 最大回撤 / 平均底池。
> ⚠️ 小样本护栏：< 300 手只显示"数据不足"；同时给 ±95% 置信区间。

### L1 打法画像（五维雷达 + 文案标签）
紧凶度 · 侵略性 · 诈唬倾向 · 弃牌纪律 · 位置纪律，每维给**基准分位** + 标签（"紧弱型"）。最容易截图分享的视图。

### L2 核心指标表（可按 街 / 位置 切片）

| 阶段 | 指标 |
|---|---|
| 翻前 | VPIP · PFR · 3-Bet% · Fold to 3-Bet% · **Cold Call%** · Limp% · Steal% · Fold to Steal |
| 翻牌 | C-Bet% · Fold to C-Bet% · Check-Raise% · 探牌频率 |
| 转/河 | 双 barrel% · 三 barrel% · 河牌诈唬率 · 价值下注密度 |
| 摊牌 | WTSD · **W$SD** · WWSF · 平均摊牌底池 |
| 结果 | All-in EV 差（剔除运气）· 分街 EV 损失 · 单步平均 EV 损失 |

切片维度：**6 位置** × **4 街** × **3 种牌面类型**（湿润/干燥/对子面）。

### L3 169 起手牌矩阵热力图
13×13 网格，颜色 = 该手牌盈亏。一眼看出"哪 20 手在漏钱"，可点开看回放。（用 `CustomPainter` 自绘，两端一致）

### L4 漏洞排行榜（Top 5，按 EV 损失排序）
不给 50 个数字，给 5 条结论：**症状 → 证据 → 相关牌局复盘**。
> *"BB 位面对小盲加注，你跟注率 62%（基准 30%），累计损失 41BB"* → [查看相关牌局]

### L5 对手与心理维度
- **vs 每个对手**：手数、盈亏、你面对他时的 VPIP 差异、他对你的剥削程度
- **Tilt 检测**：连输 3 手后 VPIP 是否上升 → 提示"你正在上头"
- **时段分析**：哪个时段赢钱、连打 2 小时后准确率是否下滑
- **决策节奏**：思考时长分布、秒跟频率

### 筛选与对比（StatQuery）

| 轴 | 选项 | 说明 |
|---|---|---|
| 时间 | 今天 / 近 7 天 / 近 30 天 / 本月 / 全部 / 自定义 | 直觉入口 |
| **样本手数** | 最近 100 / 500 / 2000 手 | **更专业**：显著性取决于手数而非日历 |

**分面筛选**：对局（一场 = 一次买入到离桌；连续 30 分钟无行动切场）、对手（多选）、牌桌档位、位置、街、牌面类型。同维取并集，跨维取交集。

**三条必须做的细节**
1. **动态显著性护栏**：筛到 80 手时，胜率类指标直接灰掉标"样本不足"，不给假精确数字。
2. **A/B 对比模式**：*"最近 500 手 vs 之前 500 手，BB/100 从 -8.2 → +3.4"*。
3. **趋势图**：BB/100 按天/周聚合 + 平滑区间，随筛选联动。

**工程**：`StatQuery { dateRange?, lastNHands?, sessionIDs, opponentIDs, stakes, positions, streets }` 作为 reducer 的输入，不是事后过滤结果集。索引 + `query.hashValue` 缓存。

### 工程实现
**统计 = 事件流上的投影**。`StatReducer` 纯函数，从事件流增量聚合。加指标 = 加一个 reducer，不碰引擎、不碰 UI。

---

## 2. 玩法容器：生涯模式

- 从 1/2 小桌子打起的**资金管理**：买入、输光下桌、止盈
- 4 档牌桌递进解锁：1/2 → 2/5 → 5/10 → 高额桌
- 资金曲线、对手战绩、成就
- 意义：给"无限对局"一个**目标和紧张感**

---

## 2.5 桌型：2 ~ 9 人全部支持

**2~9 人都是正式玩法**，选桌时自由选择人数：单挑、3 人、6 人、9 人，以及任意中间人数。

```dart
class TableConfig {
  final int seatCount;       // 2 ~ 9
  final BigBlind blinds;
  final int? ante;
}
```

| 人数 | 位置序列 | 特点 |
|---|---|---|
| 2 | BTN/SB · BB | 翻后几乎必打，读人最纯粹 |
| 3 | BTN · SB · BB | 高频对抗，练节奏 |
| 4~5 | BTN · SB · BB · UTG … · CO | 过渡形态 |
| 6 | UTG · HJ · CO · BTN · SB · BB | 线上主流基准 |
| 7~9 | UTG · UTG+1 … HJ · CO · BTN · SB · BB | 现场感、信息密度最高 |

位置名不写死，按人数生成：固定 `BTN / SB / BB` 三个，其余从 `UTG` 递增到 `CO`。

### 位置角色归一化（跨桌型统计的前提）

统计不能按绝对座位号分组，否则 2 人桌和 9 人桌的数据永远不可比。用具名角色：

```dart
enum PositionRole { btn, sb, bb, ep, mp, lp }
PositionRole roleFor({required int seat, required int button, required int seatCount});
```

- `BTN / SB / BB` 恒定
- 其余座位按「距 BB 的步数」三等分为 `ep / mp / lp`
- 纯函数，单测覆盖 2~9 全部人数组合

这样统计永远只有 6 个桶，换桌型不影响历史数据可比性。

### 补位策略：人数固定，不漂移

玩家或 AI 破产 → 补入等额筹码的新对手，**桌型不变**。否则人数漂移会让统计口径、AI 难度、UI 布局同时失控。

### 单挑（2 人）的规则特例

单挑是唯一**翻前与翻后行动顺序相反**的形态：

- 按钮位同时下**小盲**
- 翻前：按钮位（小盲）**先**行动
- 翻后：大盲先行动，按钮位**最后**行动

写错则单挑逻辑全盘皆错，而 6 人桌测试永远测不出来 —— 必须单独覆盖。3 人及以上无此特例。

### 人数对 AI 的三条影响

1. **策略必须随人数调整**：多人底池里诈唬价值急剧下降、价值下注变强。人格参数需要 `multiwayFactor`，否则 9 人桌上 AI 会疯狂诈唬（真实理论上这是大错）。
2. **蒙特卡洛成本线性上升**：模拟时要发 N-1 副对手手牌。9 人桌把模拟次数从 10k 降到 4k，靠更少但更精确的抽样 + 预计算表补回来。
3. **范围建模要简化**：多对手联合范围会爆炸。做法是对每个对手独立建模，决策时只看"最强威胁者"，不为 8 个人同时做联合推理。

---

## 3. 技术架构（Flutter 双端）

### 3.1 仓库结构：melos monorepo

```
poker/
├── packages/
│   ├── poker_core/      纯 Dart，零 flutter 依赖 —— 规则引擎
│   ├── poker_ai/        纯 Dart，可跑 Isolate —— AI 与人格
│   ├── poker_data/      drift 持久化 + StatQuery 聚合
│   └── poker_ui_kit/    平台无关自绘：牌桌、牌、筹码、动画
└── apps/app/            Flutter 应用（自适应外壳 + 页面）
    └── lib/
        ├── platform/    PlatformSpec 与自适应原语
        ├── features/    牌桌 / 统计 / 生涯 / 设置
        └── app.dart
```

**硬规则**
- `poker_core` / `poker_ai` / `poker_data` **不许出现 `import 'package:flutter/...'`**，CI 用脚本拦住
- 引擎用 `dart test` 跑，不需模拟器，秒级反馈
- golden 语料（固定种子 + 动作序列 → 期望结果 JSON）作为跨端、跨版本的验收标准

### 3.2 技术选型

| 议题 | 选择 | 理由 |
|---|---|---|
| 状态管理 | **Riverpod** | 编译期安全、易测；纯 Dart 状态机当好搭档 |
| 路由 | **go_router** | 可按平台切转场，深度链接方便 |
| 持久化 | **drift** (SQLite) | 类型安全、可在纯 Dart 测试中跑、复杂聚合强 |
| 动画 | **Rive** + `CustomPainter` | 角色表情用 Rive；牌桌/筹码自绘 |
| 图表 | `fl_chart` + 自绘 | 趋势线用库；169 矩阵、雷达图自绘 |
| 音效 | `audioplayers` | 短音效足够 |
| 分享 | `RepaintBoundary.toImage` + `share_plus` | 分享卡片 |
| 测试 | `dart test` + `flutter_test` + golden | 引擎秒级；UI 像素回归 |
| CI | melos + GitHub Actions | iOS 走 macOS runner，Android 走 Linux |

---

## 4. 双端适配规范（核心章节）

### 4.1 总原则：一套内核，两层外壳

**明确划界，否则工作量翻倍**：

| 层 | 两端处理 |
|---|---|
| 规则引擎、AI、数据、统计 | **100% 共享**，与平台无关 |
| 牌桌本体（桌面、牌、筹码、发牌动画） | **100% 共享**（自绘）—— 这是产品核心，不做两套 |
| 外壳（导航、列表、设置、弹窗、控件、字体、触感、手势） | **按系统各做一套**，走原语层 |

> 一句话：**牌桌只有一个，界面语法有两套。**
> 平台差异只允许出现在"外壳"，一旦渗进牌桌，维护成本立刻爆炸。

### 4.2 PlatformSpec：自适应原语层

不要在每个页面写 `if (iOS)`，那是不可维护的。建一层抽象：

```dart
abstract interface class PlatformSpec {
  Widget navBar({required String title, List<Widget> actions});
  Widget primaryButton({required String label, VoidCallback? onTap});
  Widget sheet({required Widget child, bool draggable});
  Widget switchTile({required String title, required bool value, ValueChanged<bool>? onChanged});
  Widget slider({required double value, required ValueChanged<double> onChanged, double? max});
  Widget groupedList({required List<Widget> children, String? header});
  Widget alert({required String title, required String message});
  TextStyle get titleStyle;
  TextStyle get bodyStyle;
  TextStyle get numericStyle;   // 必须带 tabularFigures
  Curve get emphasized;
  EdgeInsets get pagePadding;
  SquircleRadius get cardRadius;
}

class CupertinoSpec implements PlatformSpec { ... }
class MaterialSpec  implements PlatformSpec { ... }
```

**取用**：`AppPlatformScope.of(context)`，由 `defaultTargetPlatform` 决定，**Debug 下可在设置里强制切换**。

> ⚠️ 关键陷阱：`ThemeData(platform: TargetPlatform.android)` **只影响 Material 库的组件**，`Cupertino*` 组件根本不读它。所以必须自建这套 scope，否则你在 iOS 上永远看不到安卓皮肤。

### 4.3 差异清单（必须逐条对齐）

| 元素 | iOS（HIG） | Android（M3） |
|---|---|---|
| 页面转场 | 横向推入 + 边缘滑动返回 | 淡入上浮 / 共享轴转场 + predictive back |
| 顶部栏 | 大标题下滚收缩 | TopAppBar（居中标题、surface 着色） |
| 底部导航 | `CupertinoTabScaffold` + 半透明毛玻璃 | `NavigationBar` + 圆角胶囊指示器 |
| 主按钮 | 填充圆角矩形、蓝色系 | `FilledButton` 药丸形、主色调 |
| 弹窗 | 居中 `CupertinoAlertDialog` | M3 dialog 圆角 28dp；轻提示用 SnackBar |
| 底部面板 | 拖拽手柄 + 毛玻璃背景 | M3 BottomSheet，顶部 handle + tonal 表面 |
| 滑块（下注） | 细轨道、圆钮、拖动带弹性 | M3 Slider：大轨道、值标签气泡 |
| 开关 | `CupertinoSwitch` | M3 `Switch` |
| 列表 | InsetGrouped 圆角卡片分组 | 全宽 `ListTile` + 分区标题 |
| 字体 | SF Pro / 苹方 | Roboto / Noto Sans SC |
| 正文尺寸 | 17pt | 16sp |
| 圆角 | **连续圆角（squircle）** | 12 / 16 / 28dp 标准圆角 |
| 层次表达 | 阴影 + 毛玻璃 | tonal surface 色阶（少用阴影） |
| 图标 | SF Symbols | Material Symbols |
| 动效曲线 | 临界阻尼弹簧 | M3 emphasized `cubic-bezier(0.2,0,0,1)` |
| 触感 | Core Haptics 细粒度波形 | `VibrationEffect` / 预定义 haptic |
| 返回行为 | 边缘右滑返回 | 系统返回键/手势 |

### 4.4 六个两端必踩的坑（提前规避）

1. **Android 返回手势会退出牌局** —— 必须 `PopScope` 拦截，弹"确认离桌"。这是最容易出的事故。
2. **安全区**：iOS 底部 Home Indicator 约 34pt，下注条必须避开；灵动岛/挖孔影响顶部结算弹层定位。用 `SafeArea` + `MediaQuery.viewPadding`。
3. **圆角**：iOS 的连续圆角 Flutter 没有内置，需用 `smooth` 包或自绘 `Path`，否则卡片看起来"不是 iOS 的"。
4. **毛玻璃**：`BackdropFilter` 在低端 Android 上掉帧，只在 iOS 用，Android 用 tonal 表面替代。
5. **数字排版**：筹码/BB/胜率全部数字，必须 `fontFeatures: [FontFeature.tabularFigures()]`，否则数值跳动时左右抖。建议同时启用 tabular + 对齐小数点。
6. **启动白屏**：两端都配原生 launch screen（iOS LaunchScreen.storyboard，Android 12+ splash API）。

### 4.5 质量保障

- **双 golden 集**：`goldens/ios/` 与 `goldens/android/` 各一套，像素级回归。改一个组件，两端截图都要对得上。
- **真机矩阵**：iPhone（带灵动岛）+ 老 iPhone（小屏）、Android 旗舰 + 中端机（渲染性能差异大）。
- **两轮走查**：W9 专门做 iOS HIG 走查 + Android M3 走查，各一天。

---

### 4.6 座位布局引擎（2~9 人）

支持任意人数，难点全在**排布**。做法：布局是**纯函数**，不是一堆手写坐标。

```dart
class SeatLayout {
  final Offset center;    // 归一化坐标 0~1
  final double avatarSize;
  final double scale;     // 动态聚焦用
}

List<SeatLayout> layoutSeats({
  required int seatCount,
  required Size size,
  required int heroSeat,
  int? activeSeat,
});
```

**规则**

1. **hero 固定底部居中**（角度 90°），其余座位沿椭圆按 `360/seats` 均分，永远绕一圈 —— 这一条让 2~9 人全部自动成立，不用为每种人数写分支。
2. **椭圆参数**：`rx = 0.42w`、`ry = 0.34h`，圆心略偏上 `(0.5w, 0.46h)`，给底部下注条留空间。
3. **头像尺寸随人数收缩**：2~5 人 56pt → 6 人 52 → 7 人 46 → 8~9 人 40pt。
4. **9 人时的贴边座位**：靠近底部的两个座位沿椭圆下沿外扩，并把底池面板上移，避免与下注条重叠。
5. **动态聚焦**：非活跃座位 `scale 0.86 / opacity 0.55`，当前行动者 `scale 1.08`。竖屏 9 人时这是可读性的关键。

**验收**：golden 测试对 **2、3、4、5、6、7、8、9** 人各出一张截图，任何改动导致任一布局位移即失败。横屏/iPad 只换椭圆参数，不换逻辑。

---

## 5. 技术红利（为什么这些不贵）

| 特色 | 实现代价 | 说明 |
|---|---|---|
| 12 个人格对手 | 低 | 引擎 + JSON 参数表，加人只改配置 |
| 对手适应你 | 低 | 频率统计 + 阈值调参，无需 ML |
| 马脚 | 中 | 时序 + Rive 动画 |
| Equity 条 | 低 | 蒙特卡洛本来就算，多画一条曲线 |
| 决策盈亏 | 低 | 事件溯源已存全量，复盘时同一引擎重算 |
| 分享卡片 | 低 | `RepaintBoundary.toImage` |
| 双端适配 | 中 | 原语层一次建好，页面复用 |

**公平底线**：AI 拿不到对手底牌（类型层面禁止透视）；"适应"只能基于**公开行动**统计。

---

## 6. 优先级

**MVP 必须有**
- **2~9 人全部桌型**（单挑 / 3 人 / 6 人 / 9 人及中间人数），座位布局引擎覆盖全部人数
- 6 个固定人格对手 + 对手笔记 + 剥削提示
- Equity 直播条 + 决策盈亏
- 下注节奏马脚
- 统计：L0 仪表盘 + L1 画像 + L2 指标表 + L3 169 矩阵 + L4 漏洞榜
- **双端外壳自适应（PlatformSpec + 差异清单全覆盖）**

**v1.1**
- 补到 12 人格、生涯模式、牌局诊所（含针对性训练场景）
- 统计 L5 心理维度、CSV 导出、单手牌与画像分享卡片
- 微表情美术、语音台词

**v2**
- 好友房联机、每日一手谜题、订阅

---

## 7. 十一周路线图

| 周 | 目标 | 验收 |
|---|---|---|
| W0 | melos monorepo + 四个包 + 双端 CI | 两个模拟器都能起空壳 |
| W1 | 评估器 / 状态机 / 边池 / **座位数参数化（2~9）+ 位置角色归一化** | 200+ `dart test` 全绿，含单挑特例与 2~9 人边池 |
| W2 | 参数化 AI 引擎 + **multiway 调整** | 6 个 MVP 配置打出可区分风格，9 人桌不失控 |
| W3 | 牌桌自绘 + **座位布局引擎（2~9 人）** + 发牌动画 | 2~9 人布局 golden 全过，两端 60fps |
| W4 | **PlatformSpec 原语层** + 下注条 + 结算 | iOS/Android 各一套控件，牌桌共用 |
| W5 | 人格系统 + 笔记 + 剥削提示 | 能"感觉"到被针对 |
| W6 | 统计引擎 + L0/L1/L2 | 可按时间/场次/对手筛选 |
| W7 | L3 矩阵 + L4 漏洞榜 + Equity + 决策盈亏 | 每步有 EV 反馈 |
| W8 | 下注节奏马脚 + 三大支柱联调 | 有性格，马脚有真有假 |
| W9 | **双端 HIG/M3 走查 + 2~9 人布局终检** | 两轮走查通过 |
| W10 | 双端内测（TestFlight + Play 内测）+ 修 bug | 提审 |

没达标就砍范围：先砍 L3/L4 高级统计，再砍非核心动画，**不砍三大支柱的最小可用版本、L0～L2 核心统计、双端适配、全员数支持**。

---

## 8. 上架注意

- **两端都要标"模拟赌博"**：iOS 分级 17+，Android 走 IARC 问卷需声明模拟赌博
- 无真钱、无筹码兑现金、不用 IAP 卖可兑换筹码（卖皮肤/订阅安全）
- Google Play 的 Gambling 政策同样适用，注意地区限制
- 文案避免"赢钱""提现"

---

## 9. 一句话总结

普通 App 卖"能打德州"；这个 App 卖**"我读懂了那个对手"**。
德州扑克的真正爽点从来不是发到好牌，而是 —— **在一张烂牌上，把对手诈走。**
