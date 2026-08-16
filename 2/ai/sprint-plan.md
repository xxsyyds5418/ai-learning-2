# 《桌宠小屋》冲刺计划：Epic → Story 拆分（AI 驱动版）

> 版本 v1.0 · 作者：程基岩（engineer） · 依据：`docs/tech-spec-godot4.md` v1.1（七阶段）+ `tests/acceptance-checklist.md` v1.0（74 条）
> 规模：**7 Epic / 31 Story（P0×21，P1×10）**。P0 = 覆盖 MVP 17 条；P1 = 其余 v1 内容。

---

## 0. 使用说明（AI 编程工具与操作者共读）

1. **先读 `AGENTS.md`**（项目引导 + 五条铁律 + 高危漏项），再读本文件；施工细节查 `docs/tech-spec-godot4.md`，数值常数只取自 `data/balance-config.json`。
2. **严格按 Epic 1→7、Story 编号顺序执行**。每个 Story 粒度 = 单个 AI 会话可完成；不要把多个 Story 合并进一个会话。
3. **每 Story 完成后**：跑"验收引用"列出的编号（在 `tests/acceptance-checklist.md` 中查步骤与预期），逐条留证据（截图/日志/录屏）再勾 Pass；**任一 Fail 修复并回归同组后才允许进入下一 Story**。Epic 末尾"完成判定"编号段全 Pass 才允许进入下一 Epic。
4. Story 的"任务指令"段为**可直接粘贴给 AI 的任务 Prompt**；粘贴时附上对应 GDD/tech-spec 章节路径。
5. **美术资产未就位时一律用纯色矩形/占位帧先跑通逻辑**（AGENTS.md 美术管线口径），不得因等图阻塞 Story。
6. **v1 已锁定裁剪**（用户批准）：不写 GDExtension/原生代码——全屏程序检测（WIN-07）不做、设置项置灰"即将推出"，全局快捷键仅窗口聚焦生效；PERF-08 的"全屏检测开销"部分随裁剪不执行。任何 AI 会话不得提议恢复原生扩展。
7. 五条铁律（价格单点取整 / 倍率栈单栈 / 真实 delta / 离线防重复 / 存档安全写）违反即返工，见 tech-spec §3。

**Story 卡片格式**：编号｜标题（优先级）→ 目标 / 涉及 autoload / 验收引用 / 前置 / 任务指令。

---

## Epic 1｜桌宠原型（tech-spec §7-P1）

**完成判定：MVP-01~04、WIN-01~03 全 Pass（WIN-03 的"落地后立即存档"半句在 Epic 3 回归）。**

---

**S1-01｜项目初始化与配置加载（P0）**
- 目标：建 Godot 4.4 工程骨架，project.godot 基线设置就位，balance-config.json 可加载。
- 涉及 autoload：无（新建 `ConfigLoader` 工具类，`res://src/core/`）。
- 验收引用：无直接编号（本 Story 是全部 Story 的地基）；判据 = 工程在编辑器内可运行空场景、配置读取无报错。
- 前置：无。
- 任务指令：创建 Godot 4.4.x 标准版工程，渲染器 Compatibility；按 `docs/tech-spec-godot4.md` §1.2 写入 project.godot 设置（borderless/always_on_top/transparent、low_processor_mode、clear_color alpha=0、关 vsync）；建立 tech-spec §2.1 目录骨架（data/ 已存在，勿动 `balance-config.json`）；实现 `src/core/config_loader.gd`：启动时读取并解析 `res://data/balance-config.json`，解析失败立即 push_error 并退出，禁止用默认值兜底；建 Main 空场景设为启动场景。语言 GDScript，禁止 C#。

**S1-02｜透明无边框置顶窗口（P0）**
- 目标：导出后呈现全透明无边框置顶窗口，背景完全透明。
- 涉及 autoload：WindowManager。
- 验收引用：MVP-01（窗口部分）、WIN-01。
- 前置：S1-01。
- 任务指令：实现 autoload `WindowManager`，按 tech-spec §4.1 的 `apply_desktop_window()` 伪代码在 Main._ready() 调用：borderless + 按存档默认值 always_on_top + `get_tree().root.transparent_bg = true` + `DisplayServer.window_set_flag(WINDOW_FLAG_TRANSPARENT, true)`。窗口初始尺寸贴合 256×256 内容区，定位主屏底边（用 `DisplayServer.screen_get_usable_rect` 排除任务栏）。**注意三件套缺一不可**；透明窗口 API 为 Godot 4.2+ 写法，禁止生成 3.x 的 `OS.set_window_per_pixel_transparency_enabled`。

**S1-03｜宠物占位显示与待机/眨眼动画（P0）**
- 目标：桌面出现宠物占位形象，待机循环 + 3-6 秒随机眨眼。
- 涉及 autoload：PetController。
- 验收引用：MVP-01（宠物出现）、MVP-02。
- 前置：S1-02。
- 任务指令：按 tech-spec §2.3 场景树建 PetLayer→Pet（AnimatedSprite2D，占位帧可用纯色圆角矩形序列，8-12FPS）；实现 autoload `PetController` 动画状态机骨架，先支持 待机/眨眼 两状态：待机循环播放，每 3-6 秒随机叠加一次眨眼（间隔用随机数，禁止固定 3 秒）；循环动画首尾无缝。宠物锚定窗口底部居中。美术规范参考 `design/art-bible.md`（本 Story 只用占位帧，不调用即梦）。

**S1-04｜鼠标穿透多边形：空白区域不拦截点击（P0）**
- 目标：点击宠物周边透明区域穿透到下层窗口，点宠物本体可接收。
- 涉及 autoload：WindowManager。
- 验收引用：WIN-02。
- 前置：S1-03。
- 任务指令：在 WindowManager 实现 `update_passthrough_polygon()`（tech-spec §4.1）：多边形 = 宠物包围盒外扩 4px，**窗口本地像素坐标**；宠物移动/换动画/换尺寸后重算并调 `DisplayServer.window_set_mouse_passthrough`。禁止放全屏隐形 Control 接输入（会让透明区重新拦截点击）。验证：点击宠物外空白区，下层桌面/窗口收到点击。

**S1-05｜点击/抚摸/拖动输入判定（P0）**
- 目标：单击=被点击反应、按住 0.5s=抚摸、拖动 ≥8px 移动窗口、松手落地回底边。
- 涉及 autoload：PetController、WindowManager。
- 验收引用：MVP-04、WIN-03（拖动/落地部分）。
- 前置：S1-04。
- 任务指令：在 Main 监听窗口输入事件（点击区域已被 S1-04 多边形收缩到宠物）：实现三态判定——左键按下开始计时与位移记录；按住不动 ≥0.5 秒触发"被抚摸"；按住移动 ≥8px 进入拖动（用 `DisplayServer.window_set_position` 跟随鼠标）；松手播"落地"动画并移回主屏底边（保持水平位置）。点击/抚摸/拖动通过 `PetController.on_interaction(kind)` 通知状态机（tech-spec §2.2 接口）。点击收益本 Epic 不接（S2-03 接），本 Story 只发信号。落地后调 `SaveManager` 存档的钩子先留 `save_requested` 信号，S3-01 接线。

**S1-06｜Windows 导出预设与真机冒烟（P0）**
- 目标：导出单 exe 在真机跑通透明窗口 + 宠物 + 点击拖动。
- 涉及 autoload：无（export_presets.cfg）。
- 验收引用：MVP-01、MVP-02、MVP-04 在**导出版**复核一遍。
- 前置：S1-05。
- 任务指令：按 tech-spec §1.3 建 Windows Desktop 导出预设：x86_64、Embed PCK、rcedit 填产品名《桌宠小屋》与图标占位、关 debug console wrapper；导出 exe 在 Windows 真机运行，验证：透明生效、置顶生效、穿透多边形生效、拖动落地正常。编辑器内行为不代表导出行为，本条必须真机验证。

---

## Epic 2｜挂机经济（tech-spec §7-P2）

**完成判定：ECO-01~15、MVP-03、MVP-05~08 全 Pass（ECO-16~18 分别在 S2-05/S6-03 落地后随 Epic 5/6 回归）。**

---

**S2-01｜经济纯逻辑四件套（P0）**
- 目标：PriceCalculator / MultiplierStack / NumberFormatter / RateLimiter 四个 RefCounted 纯逻辑类 + 自测。
- 涉及 autoload：无（`src/core/`，不依赖场景树）。
- 验收引用：ECO-02、ECO-03、ECO-05、ECO-12、ECO-14（价格数值断言在自测中断言）。
- 前置：S1-01。
- 任务指令：按 tech-spec §3.1/§3.2 伪代码逐字实现四个类：①`price_calculator.gd`——F1/F4/F5 三个价格函数 + `facility_bulk_price`（**逐级 ceil 求和，禁止等比闭式用于扣费**）+ `max_affordable`；②`multiplier_stack.gd`——key→float 相乘栈，set/remove/changed 信号；③`number_formatter.gd`——<1万直显千分位 / <1亿"x.xx万" / ≥1亿"x.xx亿" / ≥1e16 科学计数，仅显示层；④`rate_limiter.gd`——滑动 1 秒窗口 ≤5 次。常数全部从 ConfigLoader 取（balance-config.json）。写一个 headless 自测场景断言清单数值：80/92/161/324/8000（设施价）、25/75/225（互动价）、1,600/7,200（品质价）、Q9→Q10=1,210,689,029 与 Q10→Q11=6,053,445,141（品质分段）。

**S2-02｜FacilityManager + EconomyManager 结算核心（P0）**
- 目标：设施状态/解锁/里程碑/品质、0.1s 真实 delta tick、三计数同步入账。
- 涉及 autoload：FacilityManager、EconomyManager。
- 验收引用：ECO-08、ECO-11、ECO-13、MVP-06、MVP-07、MVP-08。
- 前置：S2-01。
- 任务指令：按 tech-spec §2.2 接口与 §3.3 伪代码实现两个 autoload：①FacilityManager——5 设施 {level, quality, unlocked}，解锁只看 runCoins 阈值（花费不扣 runCoins），`milestone_mult`（10/25/50/100 → ×2/×4/×8/×16，只生效一次），`quality_tier` 供换皮；②EconomyManager——`_process` 累加真实 delta，≥0.1s 调 `settle(真实累计值)`（**禁止固定 0.1**）；`add_coins` 为唯一入账口（coins/runCoins/totalCoins 同步加）；`_recalc_pps` 按 F6/F7（倍率栈 product 作全局乘区）并随手刷新 `lastProductionPerSecond`；`try_buy_facility/try_buy_max/try_buy_quality/try_buy_interaction` 扣费只走 PriceCalculator（显示与扣费同函数）。购买后调 SaveManager 存档的钩子先发 `save_requested` 信号（S3-01 接线）。设施贴图用占位矩形摆在宠物旁，占地 ≤ 屏幕底边 1/4。

**S2-03｜互动系统：点击收益、限频、互动升级（P0）**
- 目标：点击得爱心（F3 含地板段）、5 次/秒滑动限频、互动等级升级。
- 涉及 autoload：EconomyManager、PetController。
- 验收引用：ECO-01、ECO-05、ECO-06、ECO-07、MVP-03。
- 前置：S2-02。
- 任务指令：把 S1-05 的点击信号接到 EconomyManager：有效互动先过 RateLimiter（超频仍播动画与爱心粒子但不入账，GDD 01 §5.1）；收益 = `max(2^互动等级 × 回忆星倍率, 每秒总产量 × 0.02)`（F3，回忆星倍率先从倍率栈读，栈内暂无该 key 时按 1.0）；入账走 `add_coins`；飘字用占位 Label 即收即还。`try_buy_interaction` 按 F1 扣费升级。被点击/被抚摸动画反应由 PetController 播放。

**S2-04｜主面板窗口与设施页 UI（P0）**
- 目标：独立不透明原生面板窗口 + 顶部条 + 设施页五卡片（买1/买10/买MAX/品质/解锁进度条）。
- 涉及 autoload：UIManager、EconomyManager、FacilityManager。
- 验收引用：ECO-04、ECO-09、ECO-10、ECO-12、MVP-05。
- 前置：S2-03。
- 任务指令：按 tech-spec §2.3 建 `MainPanelWindow`（**独立不透明 Window 节点，不走透明叠加**），双击宠物/后续菜单打开，UIManager 管开关；顶部条七字段（宠物名/当前爱心/每秒产量/本轮累计/回忆星/永久倍率/心情）用 NumberFormatter 显示、每 0.25s Timer 刷新（禁止每帧 format）；设施页五张卡片按 GDD 01 §6 字段：图标占位/等级/品质/当前产量/下一级价格/里程碑进度文案/【买1级】【买10级】【买MAX】【提升品质】，未解锁显示"累计/阈值"进度条；**所有显示价直接调 PriceCalculator 同一函数**（ECO-09 红线：买10级显示总价=实扣=逐级 ceil 求和，跨里程碑不涨价）；按钮置灰规则：余额不足、MAX 买不到 1 级。面板关闭时 hide + 分页 set_process(false)。

**S2-05｜互动页 UI + 心情数值宿主（P1）**
- 目标：互动页（等级/当前收益/生效段标注/升级按钮）+ PetController 心情数值（clamp/衰减/×1.1 挂栈）。
- 涉及 autoload：PetController、EconomyManager、UIManager。
- 验收引用：ECO-06（生效段标注）、ECO-16。
- 前置：S2-04。
- 任务指令：①互动页按 GDD 01 §6：显示当前互动等级、每次收益、**当前生效段标注**（"基础"或"地板"=总产量×2%）、下一级价格与收益增量。②PetController 增加心情宿主（tech-spec §2.2 接口 `add_mood/get_mood`）：初始 80，每次变化 clamp [20,100]；在线每 30 分钟 -1；互动/购买/换装等提升点先接"互动+购买设施"两个；跨 80 阈值时写倍率栈 key `mood`（≥80→1.1，否则 1.0，P5），只在跨阈值时写栈（别每次心情变化都写）。离线衰减（OFF-09）在 S3-02 接线。

---

## Epic 3｜存档系统（tech-spec §7-P3）

**完成判定：SAVE-01~09、OFF-01~05、OFF-07、OFF-09、MVP-09~11 全 Pass（OFF-08 随 Epic 5 安静模式回归）。**

---

**S3-01｜SaveManager：安全写、备份链、版本迁移、周期与事件存档（P0）**
- 目标：存档唯一读写口全量落地，含 tmp→校验→轮换安全时序。
- 涉及 autoload：SaveManager（接线 EconomyManager/FacilityManager/UIManager 的 `save_requested`）。
- 验收引用：SAVE-01~05、SAVE-07、SAVE-08、MVP-09、MVP-10（并回归 WIN-03 的落地存档半句）。
- 前置：S2-04。
- 任务指令：按 tech-spec §3.5 伪代码逐字实现 SaveManager：存档结构按 §3.5 字段表（version/player/facilities/appearance/desktop/statistics/settings/lastSaveAt/lastProductionPerSecond），落盘 user://（禁止写安装目录）；**安全写时序：写 save_tmp.json → flush+close → 重读+JSON 解析+schema 校验 → 删旧备份 → save.json 轮换为 save_backup.json → tmp 改名正式档**（Windows rename 不能覆盖已存在目标，顺序即正确性）；加载链：正式档→备份档→提示"存档损坏，是否开始新游戏"（双损坏保留文件不删除）；version 高于当前拒绝读取并提示，旧版按迁移表升级；5 秒周期存档 + 事件即时存档（购买/升品质/升互动/换装/转生/领离线/拖动落地/改设置——把前几 Story 留的 `save_requested` 全部接上）+ 退出前与进后台各存一次；每次存档写 `lastSaveAt=Time.get_unix_time_from_system()` 与 `lastProductionPerSecond=EconomyManager.get_pps()`。

**S3-02｜OfflineManager：离线收益结算与防重复领取（P0）**
- 目标：启动时按 P3/P4 结算离线收益，时序防重复，时间倒退安全。
- 涉及 autoload：OfflineManager、SaveManager、EconomyManager、PetController、UIManager。
- 验收引用：OFF-01~05、OFF-07、OFF-09、MVP-11。
- 前置：S3-01、S2-05。
- 任务指令：按 tech-spec §3.4 伪代码实现：读档后立即 `settle_on_boot()`——`dt = now − lastSaveAt`；**dt≤0（系统时间倒退）不发收益不报错不污染时间戳**；有效秒数 = min(dt, 28800)，收益 = lastProductionPerSecond × 有效秒数 × 0.75，走 `add_coins`（三项累计同步，OFF-07）；**先更新 lastSaveAt=now 再立即 save_now()，然后才弹回归窗**（顺序错 = OFF-04 重复领取）；离线心情一次性衰减最多 -20 且 clamp ≥20（OFF-09，接 S2-05 的心情宿主），领离线收益时心情回升；回归弹窗显示"你离开了 X 小时 Y 分"+收益数字（安静模式降级在 S5-03 接，本 Story 普通模式弹窗即可）；<60 秒不弹窗。

**S3-03｜设置页存档管理功能（P1）**
- 目标：立即保存/导出/导入/恢复备份/删除存档（输入确认文字）。
- 涉及 autoload：SaveManager、UIManager。
- 验收引用：SAVE-06、SAVE-09。
- 前置：S3-02。
- 任务指令：设置页加"存档管理"区（GDD 02 §6）：立即保存、导出存档（文件对话框存副本）、导入存档（解析失败给错误提示不崩溃）、恢复备份、删除存档——删除需输入确认文字，取消零副作用（SAVE-06）。全部走 SaveManager 公开接口，禁止 UI 直接操作文件。

---

## Epic 4｜长期成长：回忆相册（tech-spec §7-P4）

**完成判定：MVP-12、MVP-13、ECO-15、OFF-06 全 Pass + 双确认任一环取消零副作用。**

---

**S4-01｜PrestigeManager：转生核心时序（P0）**
- 目标：星数计算（P1）、转生时序（先写倍率→清零→重算→立即存档）、永久项保留。
- 涉及 autoload：PrestigeManager、EconomyManager、FacilityManager、SaveManager。
- 验收引用：MVP-12（逻辑部分）、MVP-13、ECO-15、OFF-06（**最高危漏项**）。
- 前置：S3-02。
- 任务指令：按 tech-spec §3.2 的 `execute_prestige()` 伪代码**逐字按时序**实现：①星数 = floor(sqrt(runCoins ÷ 100,000,000))，先写入 memoryStars 并立刻把新倍率 `1+0.5×星数` 写进倍率栈 key `memory_star`（**不得残留旧值**）；②再清零本轮：coins/runCoins/设施等级/品质/互动等级/解锁/临时增益（活力时刻等栈内临时 key 一并 remove）；永久保留：回忆星/历史总爱心/外观/宠物名/成就/设置/统计（GDD 02 §2.2 三栏清单）；③立即 `_recalc_pps()` 把 lastProductionPerSecond 刷为转生后值（近 0）——**OFF-06：转生后退出再离线，收益必须按近 0 产量结算**；④立即 `save_now()`。门槛：runCoins ≥ 1 亿才可转生。

**S4-02｜相册页 UI 与双确认弹窗（P0）**
- 目标：相册页（进度/星数预览/插图墙占位）+ 两级确认弹窗（三栏清单 + 不可撤销警示）。
- 涉及 autoload：UIManager、PrestigeManager。
- 验收引用：MVP-12（UI 部分）+ 取消零副作用验证。
- 前置：S4-01。
- 任务指令：主面板加相册页（GDD 02 §6）：本轮累计/1 亿进度条、`preview_stars()` 实时预览"现在整理可获得 N 颗回忆星"、插图墙占位（空框即可）、【整理回忆相册】按钮（未达门槛置灰）。确认流程严格按 GDD 02 §2.2：弹窗一三栏列明 获得/将重置/永久保留 →【确认整理】→ 弹窗二"此操作不可撤销"→【我确定】才调 `execute_prestige()`；任一环取消数据零变化；两弹窗间无倒计时。完成后播相册庆祝占位效果。

---

## Epic 5｜桌面体验（tech-spec §7-P5）

**完成判定：WIN-01~06、WIN-08~12、OFF-08、ECO-19、MVP-14~16 全 Pass。WIN-07（全屏检测）按已锁定决策裁剪：设置项置灰"即将推出"，不实现、不测试。**

---

**S5-01｜ModeManager：五模式矩阵与优先级裁决（P0）**
- 目标：普通/安静/专注/穿透/隐藏五模式状态机 + 优先级（隐藏>穿透>专注>安静>普通）+ `allows()` 统一查询。
- 涉及 autoload：ModeManager（新增），改造 PetController/UIManager/EventManager 预留查询点。
- 验收引用：WIN-11。
- 前置：S4-02。
- 任务指令：实现第 13 个 autoload `ModeManager`（已锁定方案，tech-spec §2.2）：五个布尔 flag 输入、`get_active_mode()` 按优先级裁决、`allows(feature)` 回答各系统查询（feature 至少含：`pet_move`/`sfx`/`float_text`/`popup`/`random_event`/`pet_clickable`）；行为矩阵按 GDD 03 §2.2 表逐格实现（安静：移动大减/关非必要音效/飘字少量/不弹窗/事件自动领；专注：只读书写字睡觉/关音效/隐藏飘字/暂停随机事件；穿透：宠物不可点；隐藏：不渲染但收益继续——**所有模式挂机收益都正常**）；`mode_changed` 信号广播。把已有系统的判断点（PetController 游走、UIManager 弹窗与飘字、AudioManager）改为一律问 `ModeManager.allows()`。

**S5-02｜右键菜单 + 系统托盘 + 退出路径（P0）**
- 目标：右键快捷菜单、StatusIndicator 托盘菜单、首次关闭提示、仅托盘可完全退出。
- 涉及 autoload：UIManager、WindowManager、SaveManager。
- 验收引用：MVP-16、WIN-10。
- 前置：S5-01。
- 任务指令：①宠物右键弹快捷菜单（GDD 03 §6 十项：打开主面板/喂零食/陪它玩/更换服装/隐藏宠物/锁定位置/鼠标穿透/安静模式/专注计时/退出游戏，未实现的功能项先置灰）。②`StatusIndicator` 托盘（4.2+ API，**编辑器内不显示属正常，导出后验证**）：图标+tooltip+八项菜单（显示/隐藏宠物/打开主面板/领离线收益/安静模式/鼠标穿透/锁定位置/专注计时/退出游戏）。③关主面板只隐藏窗口、进程驻留；首次点关闭按钮弹"桌宠仍继续运行，完全退出请用托盘"+ "不再提示"勾选项（存设置）；④【退出游戏】唯一完全退出入口：先 `save_now()` 再 `get_tree().quit()`。

**S5-03｜安静/隐藏模式行为落地（P0）**
- 目标：安静模式全矩阵生效 + 隐藏模式收益继续 + 安静模式离线回归降级。
- 涉及 autoload：ModeManager、PetController、AudioManager（壳）、UIManager、OfflineManager。
- 验收引用：MVP-14、WIN-09、OFF-08。
- 前置：S5-02。
- 任务指令：把安静/隐藏模式的行为矩阵接到具体系统：安静——宠物游走频率大减、非必要音效静音（AudioManager 先建总线壳，S6-04 填音效）、飘字减为少量、不主动弹窗、随机事件奖励自动领；隐藏——窗口 hide、收益 tick 照常（WIN-09：隐藏 5 分钟再显示爱心已增长）、降更新频率。OfflineManager 接模式查询：安静模式重开时**不弹回归窗**，迷你条提示+收益自动入账（OFF-08）。

**S5-04｜鼠标穿透全局模式（P0）**
- 目标：整窗穿透开关 + 托盘/菜单恢复 + 穿透下泡泡 50% 自动结算。
- 涉及 autoload：WindowManager、ModeManager、EventManager（壳）。
- 验收引用：MVP-15、WIN-05、WIN-06。
- 前置：S5-02。
- 任务指令：WindowManager `set_click_through(on)`：开=`window_set_mouse_passthrough(PackedVector2Array())` 空多边形整窗穿透，关=重算 S1-04 的包围盒多边形；穿透时 PetController 忽略输入、ModeManager 置穿透 flag；恢复入口：托盘菜单 + 右键菜单不可用所以靠托盘 + 后续聚焦快捷键。事件壳先实现"泡泡到点未点击自动结算 50%"逻辑（U2，穿透专属，不补发另 50%）——EventManager 本 Story 只建壳与这个分支，完整随机事件在 S6-03。

**S5-05｜专注计时（P1）**
- 目标：FocusManager 25/45/60/自定义计时、奖励 U3/中断 U4、期间行为矩阵、统计。
- 涉及 autoload：FocusManager、ModeManager、PetController、EconomyManager。
- 验收引用：ECO-19、GDD 03 §8.5。
- 前置：S5-01。
- 任务指令：实现 `FocusManager`：选项 25/45/60 分钟/自定义分钟数；开启后 ModeManager 置专注 flag（宠物只播读书/写字/睡觉轮换——动画占位即可，正式帧 S6-01）；奖励 = `min(每秒总产量 × 专注秒数 × 20%, 每秒总产量 × 3600)`（U3）；中断规则（U4）：完成 <50% 无奖励、≥50% 中断给全额×50%、完成给全额；切出专注模式与退出游戏都算中断（退出路径进度已周期存档，重开按存档完成度处理）；奖励走 `add_coins`、结束后心情提升+完成动画占位；专注时长计入 statistics 供成就。

**S5-06｜设置页 + 快捷键（聚焦版）+ 开机自启 + 锁定位置 + 分辨率/多屏兜底（P1）**
- 目标：设置页全量（模式/音量/快捷键/自启/全屏项置灰）+ 窗口聚焦快捷键 + reg.exe 自启 + 出界兜底。
- 涉及 autoload：UIManager、WindowManager、SaveManager。
- 验收引用：WIN-04、WIN-08、WIN-12（WIN-05 的快捷键半句按聚焦版执行）。
- 前置：S5-03、S3-03。
- 任务指令：①设置页（GDD 03 §6）：五模式开关、音量滑条、快捷键改键 UI（显隐宠物/主面板/安静/穿透/专注——**已锁定裁剪：仅窗口聚焦时生效**，设置页注明"全局快捷键将在后续版本提供"）、开机自启开关（默认关）、全屏自动隐藏项**置灰标注"即将推出"（已锁定决策，不得实现）**。②开机自启：tech-spec §4.5 伪代码，`OS.execute("reg.exe", …)` 写/删 HKCU Run 键（第 5 参 open_console=false 防黑窗），HKCU 无需管理员。③锁定位置：desktop.locked 时拖动判定直接拒绝（WIN-12）。④分辨率/多屏兜底：监听 `get_tree().root.size_changed` + 每 2s 低频核对 `screen_get_usable_rect`，宠物出界自动移回主屏底边并保持与底边相对锚点；拔插副屏不崩溃（WIN-04/WIN-08）。⑤首次点窗口关闭按钮的提示逻辑若与 S5-02 重叠以 S5-02 为准。

---

## Epic 6｜内容与美化（tech-spec §7-P6）

**完成判定：ECO-16~18 回归 Pass；18 个动画逐一按 GDD 03 §2.1 触发表验证；18 项成就逐一触发验证（可用调试开关强触发并标注）。**

---

**S6-01｜18 动画状态机全量（P1）**
- 目标：PetController 支持 GDD 03 §2.1 全 18 动画与触发逻辑。
- 涉及 autoload：PetController、ModeManager。
- 验收引用：GDD 03 §8.1（18 项逐一触发）。
- 前置：S5-05。
- 任务指令：把动画状态机扩到 18 项（待机/眨眼/看向鼠标/行走/坐下/趴下/睡觉/被点击/被抚摸/被拖动/落地/吃零食/玩毛线球/开心庆祝/获得大量爱心/离线欢迎/读书/写字），触发逻辑逐条按 GDD 03 §2.1 表实现（坐下=无互动 2-5 分钟、趴下=再 3-8 分钟或心情<50 高概率、睡觉=再 5 分钟或专注全程、悬停 3 秒可能靠近、开心庆祝=快速连点或里程碑/解锁、获得大量爱心=单笔大额入账、离线欢迎=回归弹窗期间循环、读书/写字=专注轮换）；模式约束接 `ModeManager.allows("pet_move")`。正式帧未就位一律占位帧，帧率 8-12FPS、睡觉降至 2-4FPS（art-bible §8）。

**S6-02｜品质外观四档 + 设施正式外观（P1）**
- 目标：设施按 Q0-2/Q3/Q5/Q10 四档切换外观（贴图/粒子/色板/动画层）。
- 涉及 autoload：FacilityManager、PetLayer 场景。
- 验收引用：GDD 01 §8.5（Q3 换高品质贴图+微粒子；Q10 后价格 5.0 已由 S2-01 覆盖）。
- 前置：S6-01。
- 任务指令：按 GDD 01 §2.3 与 art-bible §5 实现品质外观映射：Q3 换高品质贴图+常驻微粒子（遵守克制原则：常驻 ≤20、安静减半、可关）、Q5 色板替换不换贴图、Q10 特殊动画层（外观终点）；每档"一眼可辨"；读取 `FacilityManager.quality_tier()` 切换；0 级设施品质按钮带锁定提示但允许升级（GDD 01 §5.4）。资产未就位用色块区分档位。

**S6-03｜EventManager：随机事件三件套（P1）**
- 目标：爱心泡泡（45-90s/8s）、宠物送礼（30-60min）、活力时刻（20-30min/30s×1.5）+ 模式降级。
- 涉及 autoload：EventManager、EconomyManager、PetController、ModeManager。
- 验收引用：ECO-17、ECO-18（并回归 WIN-06）。
- 前置：S5-04、S6-01。
- 任务指令：填实 S5-04 留的 EventManager 壳：三个事件按 GDD 03 §2.3 表实现——泡泡奖励 `max(20, 总产量×30)`（U1）、点击领取、持续 8 秒；送礼 `max(500, 总产量×60)` 或临时加成或装饰碎片；活力时刻把 1.5 写进倍率栈 key `vitality`、30 秒整 `remove`（**结束精确恢复**，ECO-17）+ 开心庆祝动画。模式降级：安静=不弹提示自动领；穿透=泡泡不强制点击、结束自动 50%（S5-04 已接）；专注=随机事件暂停。事件触发允许调试开关强制触发（供 QA 标注"已用调试触发"）。

**S6-04｜AudioManager 音效全量（P1）**
- 目标：九类音效 + 同音限频 + 模式静音总线。
- 涉及 autoload：AudioManager、ModeManager。
- 验收引用：GDD 03 §8.2（音效随模式矩阵）；安静模式关非必要音效（MVP-14 回归）。
- 前置：S5-03。
- 任务指令：填实 AudioManager：音效清单按源稿二十一节（点击/开心/购买成功/爱心增加/设施解锁/品质升级/回忆星/按钮/专注结束），`play_sfx` 内置 200ms 同音限频（连点不炸音）；总线分层，安静/专注/隐藏模式按矩阵静音非必要总线（接 `ModeManager.allows("sfx")`）；宠物语音可单独关；轻音量、限制高频音。音频文件未就位用占位短音。

**S6-05｜AchievementManager + 装扮系统（P1）**
- 目标：18 项成就计数/解锁/外观奖励永久保留 + 装扮页（外观/服装/装饰）。
- 涉及 autoload：AchievementManager、UIManager、PetController。
- 验收引用：GDD 03 §8.6（15 项口径实为 18 条目全量）。
- 前置：S6-03。
- 任务指令：实现 `AchievementManager`：18 条目按 GDD 03 §2.5 表（互动 4/历史爱心 4/设施 4/相册 3/专注 3），`notify(stat, value)` 唯一统计入口，各系统在对应动作处打点（互动次数、totalCoins 档位、设施等级、相册次数与星数、专注时长）；解锁发 `achievement_unlocked` + 弹 toast。成就奖励外观（蝴蝶结/眼镜/星星发卡/领带/豪华坐垫）进装扮页可装备；**外观永久保留、转生不清**（S4-01 清零清单不得包含 appearance）；装扮页按 GDD 03 §6 展示外观/服装/装饰并标注成就解锁来源；换装后立即存档 + 心情提升。

**S6-06｜粒子/飘字对象池与克制原则落地（P1）**
- 目标：ParticlePool/FloatTextPool 池化 + 粒子硬上限 + 模式降级。
- 涉及 autoload：UIManager、ModeManager、PetLayer 场景。
- 验收引用：PERF-04。
- 前置：S6-03。
- 任务指令：按 art-bible §6 硬规范实现两个池：常驻粒子实例 ≤20、单次特效 ≤10、生命周期 ≤2s 自动回收；飘字 Label 池 ×8 即收即还（连点 5 分钟节点数回落，PERF-04）；安静模式粒子减半、专注隐藏飘字（接 ModeManager）；七项特效占位（点击爱心/飘字/升级光效/解锁光效/回忆星光效/爱心泡泡/相册庆祝）先程序色块粒子，正式资产后替换。

---

## Epic 7｜测试与优化（tech-spec §7-P7）

**完成判定：PERF-01~07、MVP-17 全 Pass + 全量 74 条 Win10/Win11 各一轮回归（WIN-07/PERF-08 全屏部分按锁定裁剪豁免）。**

---

**S7-01｜性能预算落地核查（P0）**
- 目标：CPU<2%/内存<250MB/30FPS/安静 15FPS 全部实测达标。
- 涉及 autoload：WindowManager、UIManager、PetController。
- 验收引用：PERF-01、PERF-02、PERF-05、PERF-06。
- 前置：S6-06。
- 任务指令：按 tech-spec §6 逐条核查并调参：`low_processor_mode` 生效、普通 30FPS（sleep_usec≈30000）/安静 15FPS（≈60000）模式切换随 ModeManager；主面板关闭后 CPU 明显下降（hide+set_process(false) 已在前置 Story 落地，本条实测验证）；tick 路径零分配、UI 文字 0.25s 节流；任务管理器采样 5 分钟出 CPU/内存证据。不达标项按 tech-spec §6 手段清单逐项排查，禁止靠砍功能达标。

**S7-02｜1 小时稳定性与休眠恢复（P0）**
- 目标：连续 1 小时无卡顿无泄漏；系统休眠 30 分钟唤醒结算正确。
- 涉及 autoload：全部（集成验证）。
- 验收引用：PERF-03、PERF-07、MVP-17。
- 前置：S7-01。
- 任务指令：中后期存档（多设施+粒子全开）连续运行 1 小时，每 10 分钟记录内存（首尾差 ≤10% 达标），观察无卡顿；系统休眠 30 分钟唤醒：不崩溃、收益按真实时间差正确结算（不暴冲不清零——休眠时长走的是在线 delta 累计还是离线结算需确认行为合理并记录证据）；发现泄漏用场景节点计数+对象池审计定位。

**S7-03｜全量回归与数值节奏复核（P0）**
- 目标：74 条 Win10+Win11 双系统回归 + 第一轮节奏对照经济评审窗口。
- 涉及 autoload：无（测试 Story）。
- 验收引用：全量 74 条（豁免 WIN-07、PERF-08 全屏部分）。
- 前置：S7-02。
- 任务指令：按 `tests/acceptance-checklist.md` 全量执行，Win10 一轮 + Win11 一轮，每条留证据；另做第一轮节奏实测：坐垫 10 级 ≈2 分、毛线球 ≈2-4 分、零食机 ≈6-9 分、机器人 ≈14-19 分、梦幻小屋 ≈33-40 分、首相册 ≈60-68 分（`design/reviews/economy-review.md` §5 窗口），偏离即记录实际值报用户裁决（调数值只许改 `data/balance-config.json`，走 data/README.md 流程）；回归通过后整理交付物清单供用户最终验收。

---

## 附 1：优先级汇总

| 优先级 | Story | 数量 |
|---|---|---|
| **P0**（覆盖 MVP 17 条） | S1-01~06、S2-01~04、S3-01、S3-02、S4-01、S4-02、S5-01~04、S7-01~03 | **21** |
| **P1**（其余 v1 内容） | S2-05、S3-03、S5-05、S5-06、S6-01~06 | **10** |

## 附 2：验收编号 → Story 索引（防漏检）

| 编号段 | 落在 Story |
|---|---|
| MVP-01~04 | S1-02/03/04/05/06 |
| MVP-05~08 | S2-02、S2-04 |
| MVP-09~11 | S3-01、S3-02 |
| MVP-12~13 | S4-01、S4-02 |
| MVP-14~16 | S5-02、S5-03、S5-04 |
| MVP-17 | S7-02 |
| ECO-01~15 | S2-01~04（15 在 S4-01 回归） |
| ECO-16 | S2-05 |
| ECO-17/18 | S6-03 |
| ECO-19 | S5-05 |
| SAVE-01~09 | S3-01（06/09 在 S3-03） |
| OFF-01~05/07/09 | S3-02 |
| OFF-06 | S4-01（**最高危**） |
| OFF-08 | S5-03 |
| WIN-01/02/03 | S1-02/04/05 |
| WIN-04/08/12 | S5-06 |
| WIN-05/06 | S5-04（+S5-06 快捷键） |
| WIN-07 | **已锁定裁剪，不实现** |
| WIN-09 | S5-03 |
| WIN-10 | S5-02 |
| WIN-11 | S5-01 |
| PERF-01/02/05/06 | S7-01 |
| PERF-03/07 | S7-02 |
| PERF-04 | S6-06 |
| PERF-08 | 特效暂停随模式实现；全屏检测开销部分随裁剪豁免 |
