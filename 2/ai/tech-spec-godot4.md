# 《桌宠小屋》技术开发规格书（Godot 4 · AI 编程导向）

> 版本 v1.1 · 作者：程基岩（engineer） · 状态：已含三条用户批准锁定决策（Godot 4.4 钉版 / v1 裁剪 GDExtension / ModeManager 拆分）
> 读者是 **AI 编程工具（Trae + DeepSeek）**：本文是施工图纸，不是架构论文。所有公式/时序/接口均可直译为 GDScript。
> 数值事实来源：`design/gdd/01~03`（C3 参数最终版）；表现口径：`design/art-bible.md`；范围口径：`design/source/concept-v1.0-source.md` 二十六/二十七/二十九/三十二节。
> **冲突裁决**：数值以 GDD 01/02 为准；本文不引入任何新数值。

---

## 0. 给 AI 编程工具的全局规则（先读这节）

1. **数值常数只允许出现在 `res://data/*.json`**（由 D3 任务产出 `economy_config.json` / `achievements.json` / `events_config.json`），代码里禁止魔法数字。加载失败 = 启动报错并退出，不用默认值兜底（防配置缺失静默跑偏）。
2. **一切货币数值用 `float`（GDScript 的 float 即 64 位 double）**。禁止 int32/float32 思路；禁止把格式化字符串（"1.25万"）回写进数据。
3. **价格只有一个函数族（`PriceCalculator`），UI 显示与扣费调用同一个函数**。禁止在 UI 层重写价格公式。
4. **所有全局倍率只挂在 `MultiplierStack` 一个对象上**，任何系统不得私自维护"额外倍率"字段。
5. 收益结算用**真实累计 delta**；离线用 **Unix 时间戳差**；禁止假设固定步长，禁止修改 `Engine.time_scale`。
6. 写档只能走 `SaveManager.save_now()` 的安全时序，任何系统禁止自行 `FileAccess.open("user://save.json")`。
7. Godot 4 API 为准，3.x API 一律视为错误（易混点见 §9）。

---

## 1. 环境与版本基线

> **【已锁定决策 · 用户批准】Godot 4.4.x stable 标准版钉版。** AI 开发时不得提议换引擎、换版本、换 .NET 版；4.5+ 升级须重新走用户审批。

### 1.1 结论

| 项 | 结论 |
|---|---|
| **最低版本** | **Godot 4.2** —— `DisplayServer.WINDOW_FLAG_TRANSPARENT`（透明窗口）与 `StatusIndicator`（系统托盘）均在 4.2 才引入，低于 4.2 无法满足"第一版必做 20 项" |
| **推荐钉定版本** | **Godot 4.4.x stable（标准版，非 .NET 版）【已锁定，用户批准】**。选标准版：全项目 GDScript，无 C# 需求，避免 dotnet SDK 导出链复杂度 |
| 渲染器 | **Compatibility（GLES3）**：纯 2D、要低功耗低占用，Forward+ 无任何必要 |
| 版本升级纪律 | 钉定单一版本写入 `project.godot` 与导出预设；若使用 4.5+ 更新版本，先确认 `WINDOW_FLAG_TRANSPARENT` / `StatusIndicator` / `window_set_mouse_passthrough` 三项无回归再切。**知识缺口声明**：本文 API 口径基于 Godot 4.2–4.4，4.5+ 若有行为变化以官方 changelog 复核 |

### 1.2 关键 project.godot 设置

```ini
# 窗口（运行时还会再动态设置一次，见 §4.1；此处给编辑器默认值）
[display]
window/size/borderless = true
window/size/always_on_top = true        # 默认开，可关（GDD 03）
window/size/transparent = true          # 4.2+；同时需要运行时 WINDOW_FLAG_TRANSPARENT
window/vsync/vsync_mode = 0             # 关垂直同步，桌宠用 max_fps 控帧

[application]
run/low_processor_mode = true           # CPU<2% 的关键开关
run/low_processor_usage_mode_sleep_usec = 30000   # ≈30FPS；安静模式运行时改 60000

[rendering]
renderer/rendering_method = "gl_compatibility"
environment/defaults/default_clear_color = Color(0,0,0,0)   # 透明清屏，必设
textures/vram_compression/import_etc2_astc = false
# 贴图按美术圣经：VRAM 压缩 BPTC；UI/描边敏感元素 Lossless
```

### 1.3 导出预设注意点（Windows Desktop）

- 架构 `x86_64`；**Embed PCK** 打单 exe（桌宠分发形态）；`application/icon` + rcedit 填产品名/版本号。
- 导出后**必须在真机验证三件事**（编辑器内行为不同）：①透明窗口生效；②`StatusIndicator` 托盘出现（**编辑器里不显示托盘，属正常，不是 bug**）；③`OS.execute("reg.exe", …)` 不闪控制台。
- 不开 debug console 窗口（导出预设关闭 console wrapper）。

---

## 2. 项目骨架

### 2.1 目录结构

```
project.godot / export_presets.cfg
data/                      # 全部数值配置（D3 产出），运行期只读
  economy_config.json      #   设施/互动/品质/里程碑/相册/离线/心情常数
  events_config.json       #   随机事件/专注常数
  achievements.json        #   18 项成就定义
src/
  core/                    # 纯逻辑（RefCounted，不依赖场景树，可单测）
    price_calculator.gd    #   §3.1 唯一价格入口
    multiplier_stack.gd    #   §3.2 唯一倍率栈
    number_formatter.gd    #   显示层格式化（万/亿/科学计数）
    rate_limiter.gd        #   滑动窗口 5 次/秒
    offline_settlement.gd  #   §3.4 离线结算纯函数
    save_schema.gd         #   存档字段校验 + 版本迁移表
  autoload/                # 13 个单例（§2.2）
  pet/                     # Pet 场景、18 动画状态机、心情表现层
  ui/                      # 主面板 Window、7 分页、HUD 迷你条、弹窗、飘字池
  desktop/                 # 透明窗/穿透多边形/托盘/自启动的 Godot 侧封装
  fx/                      # 粒子池（常驻≤20、单次≤10、生命周期≤2s）
assets/                    # 按美术圣经 4 张图集（≤2048²）分区
native/
  win_desktop_helper/      # 【已锁定：v1 不建此目录】仅为未来版本 GDExtension 留位（§4.6）
tests/                     # 纯逻辑测试（GUT 或自带 runner 场景，headless 可跑）
```

### 2.2 Autoload 单例清单（13 个）

> **【已锁定决策 · 用户批准】`ModeManager` 作为第 13 个 autoload 独立拆分的方案已通过。** AI 开发时不得把模式优先级逻辑塞回 UIManager/PetController，也不得再新增其他 autoload（除非走审批）。

源稿二十六节列 13 个模块；其中 **Main 是根场景而非单例**，故 12 个模块 + 工程新增 `ModeManager`（五模式矩阵优先级裁决，GDD 03 §5.5 要求，不把该逻辑散进各系统）= **13 个 autoload**。

| # | 单例 | 一句话职责 | 公开接口（GDScript 签名） |
|---|---|---|---|
| 1 | `EconomyManager` | 经济结算核心：0.1s tick 入账、购买扣费、倍率栈持有、三种爱心计数 | `settle(elapsed: float) -> void`<br>`get_pps() -> float`（每秒总产量，缓存）<br>`try_buy_facility(id: int, count: int) -> bool`<br>`try_buy_max(id: int) -> int`（返回购买级数）<br>`try_buy_quality(id: int) -> bool`<br>`try_buy_interaction() -> bool`<br>`calc_interaction_income() -> float`（F3 含地板段）<br>`add_coins(amount: float, source: StringName) -> void`（唯一入账口，同步 coins/runCoins/totalCoins）<br>`mult: MultiplierStack`<br>信号：`coins_changed` `pps_changed` |
| 2 | `FacilityManager` | 5 设施状态（等级/品质/解锁）、里程碑倍率、品质外观档位查询 | `get_facility(id: int) -> Dictionary`<br>`is_unlocked(id: int) -> bool`（只看 runCoins 阈值）<br>`get_base_production(id: int) -> float`（F6 中"等级×基础×品质×里程碑"段）<br>`milestone_mult(level: int) -> float`（1/2/4/8/16）<br>`quality_tier(q: int) -> int`（0=Q0-2, 3=Q3+, 5=Q5+, 10=Q10+，供美术换皮）<br>信号：`facility_changed(id)` `milestone_reached(id, level)` `facility_unlocked(id)` |
| 3 | `PrestigeManager` | 回忆相册：星数计算、双确认流程状态、转生时序（§3.2 末尾） | `preview_stars() -> int`（P1）<br>`can_prestige() -> bool`（runCoins ≥ 1e8）<br>`execute_prestige() -> void`（内部保证时序）<br>信号：`prestige_completed(new_stars: int)` |
| 4 | `OfflineManager` | 启动时离线收益结算、防重复领取、时间倒退处理（§3.4） | `settle_on_boot() -> Dictionary`（`{gain, seconds, suppressed: bool}`）<br>信号：`offline_reward_ready(gain: float, seconds: float)` |
| 5 | `SaveManager` | 存档唯一读写口：5s 周期 + 事件即时存档、安全写时序、备份链、版本迁移（§3.5） | `save_now() -> bool`<br>`load_game() -> int`（0=正式档 1=备份档 2=新档）<br>`export_save(path: String) -> bool`<br>`import_save(path: String) -> bool`<br>`restore_backup() -> bool`<br>`data: Dictionary`（全系统经此读写持久字段）<br>信号：`save_completed` `save_corrupted(kind: int)` |
| 6 | `WindowManager` | 透明/无边框/置顶、穿透多边形维护、全局穿透、全屏自动隐藏、分辨率/多屏兜底、开机自启（§4） | `apply_desktop_window() -> void`（启动一次性三件套）<br>`set_click_through(on: bool) -> void`<br>`set_always_on_top(on: bool) -> void`<br>`update_passthrough_polygon(polys: Array[PackedVector2Array]) -> void`<br>`clamp_pet_to_screen() -> void`<br>`set_auto_start(on: bool) -> bool`<br>信号：`screen_layout_changed` `fullscreen_app_detected(active: bool)` |
| 7 | `UIManager` | 主面板原生窗口开关、7 分页、弹窗层、迷你状态条、飘字对象池 | `open_panel(page: int = 0) -> void`<br>`close_panel() -> void`<br>`show_popup(kind: StringName, payload: Dictionary) -> void`（offline / album_confirm_1 / album_confirm_2 / unlock_toast）<br>`spawn_float_text(world_pos: Vector2, text: String) -> void`（池化，上限 8）<br>`set_mini_bar_visible(on: bool) -> void` |
| 8 | `AudioManager` | 音效池、连点限频、安静/专注/隐藏模式总线静音 | `play_sfx(id: StringName) -> void`（内置 200ms 同音限频）<br>`apply_mode(mode: int) -> void`<br>`set_master_volume(v: float) -> void` |
| 9 | `EventManager` | 随机事件调度：爱心泡泡（45–90s/8s）、宠物送礼（30–60min）、活力时刻（20–30min/30s），按模式降级（GDD 03 §2.3） | `force_event(id: StringName) -> void`（调试用）<br>`is_active(id: StringName) -> bool`<br>信号：`event_started(id)` `event_ended(id, auto_claimed: bool)` |
| 10 | `FocusManager` | 专注计时 25/45/60/自定义、奖励与中断结算（U3/U4）、专注统计 | `start_focus(seconds: float) -> void`<br>`interrupt_focus() -> void`（含退出游戏路径）<br>`is_focusing() -> bool`<br>`get_progress() -> float`<br>信号：`focus_finished(reward: float, completed: bool)` |
| 11 | `AchievementManager` | 18 项成就计数（互动/历史爱心/设施/相册/专注五类）、外观奖励发放 | `notify(stat: StringName, value: float) -> void`（唯一统计入口）<br>`is_unlocked(id: StringName) -> bool`<br>信号：`achievement_unlocked(id)` |
| 12 | `PetController` | 宠物状态机（18 动画触发逻辑 GDD 03 §2.1）、游走/闲置计时、**心情数值宿主**（GDD 02 §2.4） | `play(anim: StringName) -> void`<br>`on_interaction(kind: StringName) -> void`（click/pet/drag/drop）<br>`add_mood(delta: float) -> void`（内部 clamp [20,100]）<br>`get_mood() -> float`<br>信号：`mood_changed(value)` `animation_changed(name)` |
| 13 | `ModeManager`（工程新增，**已锁定·用户批准**） | 五模式矩阵 + 优先级裁决（隐藏>穿透>专注>安静>普通），向各系统回答"当前允不允许 X" | `set_mode_flag(flag: int, on: bool) -> void`<br>`get_active_mode() -> int`（NORMAL/QUIET/FOCUS/CLICK_THROUGH/HIDDEN）<br>`allows(feature: StringName) -> bool`（如 `"float_text"` `"popup"` `"random_event"` `"pet_move"`）<br>信号：`mode_changed(mode: int)` |

**依赖方向**（防循环引用，AI 必须遵守）：`core/ 纯逻辑` ← `EconomyManager/FacilityManager/PrestigeManager/OfflineManager/SaveManager` ← `EventManager/FocusManager/AchievementManager/PetController/ModeManager` ← `UIManager/AudioManager/WindowManager`。只允许下层被上层调用，跨层通信一律走信号。

### 2.3 场景树（对齐源稿二十六节）

```
Main (Node)                                  # 入口：_ready() 调 WindowManager.apply_desktop_window()
├── PetLayer (Node2D)
│   ├── Facilities (Node2D)                  # 5 设施贴图节点，品质外观按 quality_tier 切换
│   │   └── Facility0..4 (Sprite2D + 品质粒子层 CPUParticles2D, 默认关)
│   ├── Pet (AnimatedSprite2D)               # 18 动画，8–12 FPS，睡觉降至 2–4 FPS
│   ├── ParticleAnchor (Node2D)
│   │   └── ParticlePool (Node2D)            # CPUParticles2D 池：常驻≤20、单次≤10、≤2s 自动回收
│   └── FloatTextPool (Node2D)               # 飘字 Label 池 ×8，即收即还
├── DesktopHUD (CanvasLayer)                 # 迷你状态条（可关）
│   └── MiniBar (Control: CoinText / ProductionText / MoodBar)
├── MainPanelWindow (Window)                 # ★独立不透明原生窗口，不走透明叠加（美术圣经硬规范）
│   └── PanelRoot (PanelContainer)
│       ├── TopBar (宠物名/爱心/每秒产量/本轮累计/回忆星/倍率/心情)
│       └── Pages (TabContainer)             # 首页/设施/互动/装扮/相册/统计/设置
├── PopupLayer (CanvasLayer)                 # 透明窗上的轻弹窗（回归/双确认/解锁提示）
└── Tray (Node)                              # StatusIndicator + 其 PopupMenu
```

输入说明：点击/抚摸/拖动不建物理碰撞体——**靠鼠标穿透多边形把可点区域收缩到宠物包围盒**（§4.2），窗口输入事件到达后由 Main 判定（0.5s 按住=抚摸、8px 位移=拖动），无物理引擎参与（物理进程整体关闭，见 §7）。

---

## 3. 关键算法（AI 可直译的伪代码）

### 3.1 价格计算单点入口（挂机游戏最高发 bug 点）

```gdscript
# res://src/core/price_calculator.gd —— RefCounted 纯函数，全项目唯一价格来源
class_name PriceCalculator
extends RefCounted

# 设施定义从 data/economy_config.json 读入：{base_price, growth, base_prod, unlock_at}
# [F1] 互动升级价格
static func interaction_price(level: int) -> float:
	return ceil(25.0 * pow(3.0, level))

# [F4] 设施"下一级"价格：cur_level = 购买前当前等级
static func facility_level_price(def: Dictionary, cur_level: int) -> float:
	return ceil(def.base_price * pow(def.growth, cur_level))

# [F5] 品质升级价格：q = 升级前当前品质（分段，Q≥10 系数改 5.0）
static func quality_price(def: Dictionary, q: int) -> float:
	if q <= 9:
		return ceil(def.base_price * 20.0 * pow(4.5, q))
	return ceil(def.base_price * 20.0 * pow(4.5, 9) * pow(5.0, q - 9))

# 多级购买总价（×10/×100/MAX 共用）：单点函数逐级求和——唯一取整路径
static func facility_bulk_price(def: Dictionary, cur_level: int, count: int) -> float:
	var total := 0.0
	for i in count:                       # count ≤ 100，100 次 pow 可忽略，禁止"优化"
		total += facility_level_price(def, cur_level + i)
	return total                          # 已是逐级 ceil 之和，外层禁止再取整

# MAX 购买：返回 {count, total}；count=0 时 UI 置灰
static func max_affordable(def: Dictionary, cur_level: int, coins: float) -> Dictionary:
	var count := 0
	var total := 0.0
	while true:
		var p := facility_level_price(def, cur_level + count)
		if total + p > coins:
			break
		total += p
		count += 1
	return {"count": count, "total": total}
```

**等比数列闭式公式（只做交叉校验/推演工具，禁止用于扣费）**：
`sum = base × r^L × (r^n − 1) / (r − 1)`。原因：真实总价是**逐级 ceil 后求和**，闭式再单次 ceil 的结果与逐级 ceil 之和在大多数 n 下都不相等（每级最多差 1，n=100 时最多差 100）。GDD 01 §4 红线："显示价与扣费必须共用同一取整路径"——所以 `facility_bulk_price` 的循环就是规范本身。里程碑跨档不影响价格（GDD 01 §5.2），无需在价格函数里感知里程碑。

扣费骨架（EconomyManager 内）：

```gdscript
func try_buy_facility(id: int, count: int) -> bool:
	var f := FacilityManager.get_facility(id)
	if not f.unlocked: return false
	var total := PriceCalculator.facility_bulk_price(f.def, f.level, count)  # 与 UI 显示同一调用
	if data.coins < total: return false
	data.coins -= total                    # 只扣 coins；runCoins/totalCoins 不动（P2 只增不减）
	FacilityManager.add_levels(id, count)  # 内部发 milestone_reached；随后 _recalc_pps()
	SaveManager.save_now()                 # 购买后立即存档（GDD 02 §2.5）
	return true
```

### 3.2 倍率栈统一入口 + 转生时序

```gdscript
# res://src/core/multiplier_stack.gd
class_name MultiplierStack
extends RefCounted
signal changed(product: float)

var _m := {}   # {StringName: float}，key 全集：&"memory_star" &"mood" &"vitality" &"gift_buff"

func set_multiplier(key: StringName, value: float) -> void:
	_m[key] = value
	changed.emit(product())

func remove(key: StringName) -> void:
	_m.erase(key)
	changed.emit(product())

func product() -> float:                   # 多倍率相乘（GDD 01 §4）
	var p := 1.0
	for v in _m.values():
		p *= v
	return p
```

挂载点（谁负责写哪个 key，唯一责任人）：

| key | 值 | 责任人 | 时机 |
|---|---|---|---|
| `memory_star` | `1 + stars × 0.5`（P2） | PrestigeManager | 转生时写新值；启动读档后写一次 |
| `mood` | 心情≥80 → 1.1 否则 1.0（P5） | PetController（监听自身 mood_changed，跨 80 阈值才写栈） | 心情变化 |
| `vitality` | 1.5，30 秒后 `remove` | EventManager | 活力时刻起止 |
| `gift_buff` | 送礼临时加成（若有） | EventManager | 送礼事件起止 |

F6/F7 结算（EconomyManager）：

```gdscript
func _recalc_pps() -> void:
	var g: float = mult.product()
	var sum := 0.0
	for id in FacilityManager.ids():
		sum += FacilityManager.get_base_production(id) * g   # F6：后三个乘区合并为 g
	_pps = sum
	SaveManager.data.lastProductionPerSecond = _pps          # 每次都顺手刷新，转生安全
	pps_changed.emit(_pps)
```

**转生时序（GDD 02 §5.1，顺序即正确性，禁止重排）**：

```gdscript
func execute_prestige() -> void:
	var gained := preview_stars()                                   # P1: floor(sqrt(runCoins/1e8))
	data.memoryStars += gained
	# ① 先写新倍率
	EconomyManager.mult.set_multiplier(&"memory_star", 1.0 + 0.5 * data.memoryStars)
	# ② 再清零本轮（coins/runCoins/设施等级/品质/互动等级/解锁/临时增益）
	_reset_run()
	# ③ 立即重算产量 → lastProductionPerSecond 此刻≈0
	EconomyManager._recalc_pps()
	# ④ 立即存档（防"转生后关游戏仍按旧产量领离线收益"）
	SaveManager.save_now()
	prestige_completed.emit(gained)
```

### 3.3 收益真实 delta 结算（0.1s tick）

```gdscript
# EconomyManager（autoload，_process 常驻）
const TICK := 0.1
var _acc := 0.0

func _process(delta: float) -> void:
	_acc += delta
	if _acc >= TICK:
		settle(_acc)        # ★ 传入真实累计时长，不是 TICK 常量
		_acc = 0.0

func settle(elapsed: float) -> void:
	if _pps <= 0.0: return
	add_coins(_pps * elapsed, &"auto")   # 单点入账：coins/runCoins/totalCoins 同步加

func add_coins(amount: float, source: StringName) -> void:   # 点击/泡泡/离线/专注也走这里
	data.coins       += amount
	data.runCoins    += amount           # 只增不减；购买不扣
	data.totalCoins  += amount
	coins_changed.emit()
```

互动收益与限频（GDD 01 §5.1，滑动 1 秒窗口）：

```gdscript
# rate_limiter.gd
var _times: Array[float] = []
func allow(now: float) -> bool:
	while _times.size() > 0 and now - _times[0] >= 1.0:
		_times.pop_front()
	if _times.size() >= 5:
		return false                     # 超频：表现层照播动画粒子，不加爱心
	_times.append(now)
	return true

# F3：地板段判定，UI 需显示当前生效段
func calc_interaction_income() -> float:
	var base: float = pow(2.0, data.interactionLevel) * mult.get(&"memory_star")  # F2×P2
	return max(base, _pps * 0.02)
```

### 3.4 离线收益结算时序（启动时）

```gdscript
# offline_settlement.gd —— 纯函数，可单测
const OFFLINE_CAP := 28800.0      # 8h，P4
const OFFLINE_EFF := 0.75         # P3
const MIN_POPUP_SECONDS := 60.0   # 低于 1 分钟不弹窗（静默不结算也行，口径：结算但不打扰）

static func settle(last_save_at: float, last_pps: float, now: float) -> Dictionary:
	var dt := now - last_save_at
	if dt <= 0.0:
		# 系统时间倒退（GDD 02 §5.2）：无收益、不报错、不污染时间戳（lastSaveAt 由后续周期存档自然刷新）
		return {"gain": 0.0, "seconds": 0.0, "time_rolled_back": dt < 0.0}
	var eff: float = min(dt, OFFLINE_CAP)
	return {"gain": last_pps * eff * OFFLINE_EFF, "seconds": eff, "time_rolled_back": false}

# OfflineManager（启动序列，顺序即正确性：GDD 02 §5.3）
func settle_on_boot() -> Dictionary:
	var now := Time.get_unix_time_from_system()
	var r := OfflineSettlement.settle(data.lastSaveAt, data.lastProductionPerSecond, now)
	if r.gain > 0.0:
		EconomyManager.add_coins(r.gain, &"offline")         # 计入三项累计
		PetController.add_mood(-min(20.0, <离线衰减>) + <回归回升>)  # GDD 02 §2.4，离线衰减一次性≤-20
	# ★ 先更新 lastSaveAt 再立即存档 —— 防反复启动重复领取
	SaveManager.data.lastSaveAt = now
	SaveManager.save_now()
	if r.seconds >= MIN_POPUP_SECONDS and ModeManager.allows("popup"):
		offline_reward_ready.emit(r.gain, r.seconds)         # 安静模式：自动入账 + 迷你条提示
	return r
```

### 3.5 存档安全写时序 + 坏档恢复链

```gdscript
# SaveManager —— user://save.json / user://save_backup.json / user://save_tmp.json
func save_now() -> bool:
	var payload := _collect_save_data()          # 结构见下；含 version 与 lastSaveAt=now
	payload.lastSaveAt = Time.get_unix_time_from_system()
	payload.lastProductionPerSecond = EconomyManager.get_pps()
	var text := JSON.stringify(payload, "\t")
	# ① 写临时文件并落盘
	var f := FileAccess.open(TMP, FileAccess.WRITE)
	if f == null: return false
	f.store_string(text)
	f.flush()
	f.close()                                    # ★ 必须 close 后再 rename
	# ② 校验：重读 + JSON 解析 + schema 必填字段检查
	var back := FileAccess.get_file_as_string(TMP)
	var parsed = JSON.parse_string(back)
	if parsed == null or not SaveSchema.validate(parsed):
		push_error("save verify failed")
		return false                             # 正式档未被动，安全
	# ③ 轮换：Windows 下 rename 不允许覆盖已存在目标，必须先删
	if FileAccess.file_exists(SAVE):
		if FileAccess.file_exists(BAK):
			DirAccess.remove_absolute(BAK)
		DirAccess.rename_absolute(SAVE, BAK)     # 上一版成为备份
	DirAccess.rename_absolute(TMP, SAVE)
	return true

func load_game() -> int:                       # 恢复链（GDD 02 §5.4/§5.5）
	var parsed = _try_read(SAVE)
	if parsed != null: return _apply(parsed)     # 0: 正式档
	parsed = _try_read(BAK)
	if parsed != null:
		save_corrupted.emit(1)
		return _apply(parsed)                    # 1: 备份档（正式档损坏自动读备份）
	save_corrupted.emit(2)                       # 2: 双损坏 → 提示"是否开始新游戏"
	return 2                                     #   旧文件保留在磁盘，禁止删除
```

- `version` 迁移：`_apply()` 先查 `version`，旧版按迁移表逐版升级；**高于当前版本 → 拒绝读取并提示**（防新档被旧版覆盖）。
- 存档时机：5s 周期 Timer + 事件即时（购买/升品质/升互动/换装/转生/领离线/拖动宠物/改设置）+ `NOTIFICATION_WM_CLOSE_REQUEST` 与 `NOTIFICATION_APPLICATION_FOCUS_OUT`（进后台）各存一次。
- 字段结构（落 GDD 02 §7 口径，字段名即此，勿再改名）：

```
version:int / player:{petName, coins, runCoins, totalCoins, memoryStars,
  interactionLevel, mood} / facilities:[{level, quality} ×5] / appearance:{...} /
desktop:{position:[x,y], locked, clickThrough, alwaysOnTop} /
statistics:{interactions, focusSeconds, offlineTotal, ...} / settings:{...} /
lastSaveAt:float(Unix秒) / lastProductionPerSecond:float
```

---

## 4. Windows 桌面特性实现路径

> **【已锁定决策 · 用户批准】v1 裁剪 GDExtension：不开发原生扩展。** 全屏程序检测在设置页置灰标注"即将推出"；快捷键仅在窗口聚焦时生效（设置页保留改键 UI 并写明聚焦限制）。AI 开发时不得提议引入 GDExtension/C++/C# 原生代码。

总览：**全部桌面特性里，只有"全屏程序检测"与"全局快捷键"需要 GDExtension；两者均不在 MVP 17 条内，按已锁定决策 v1 整体裁剪（降级方案即 §4.5/§4.6 的"绕开"列）。**

### 4.1 透明无边框窗口 + 空白区域不拦截鼠标

```gdscript
# WindowManager.apply_desktop_window() —— Main._ready() 中调用一次（编辑器与导出行为一致）
func apply_desktop_window() -> void:
	var win := get_window()
	win.borderless = true
	win.always_on_top = SaveManager.data.desktop.alwaysOnTop
	get_tree().root.transparent_bg = true                                    # 视口透明
	DisplayServer.window_set_flag(DisplayServer.WINDOW_FLAG_TRANSPARENT, true)  # 4.2+ 关键标志
	# 清屏色 alpha=0 已在 project.godot 设置（§1.2）
```

- **可行性：原生支持（≥4.2），结论：可行，无插件。** 三件套（borderless / transparent_bg / WINDOW_FLAG_TRANSPARENT）缺一不可。
- **鼠标穿透多边形**（空白区域不拦截点击）：

```gdscript
# 每次宠物移动/换动画/换尺寸、HUD 显隐变化后调用（8–12FPS 动画下每帧级更新可接受，
# 实际按"位置或包围盒变化"事件驱动即可）
func update_passthrough_polygon(polys: Array[PackedVector2Array]) -> void:
	# 窗口本地像素坐标；内容为：宠物包围盒(外扩4px) + 设施包围盒 + 迷你条矩形
	var merged := Geometry2D.merge_polygons(polys[0], polys[1])  # 多岛逐个 merge
	for i in range(2, polys.size()):
		merged = Geometry2D.merge_polygons(merged, polys[i])
	DisplayServer.window_set_mouse_passthrough(merged)   # 多边形外区域点击直达下层窗口
```

### 4.2 全局鼠标穿透模式开关

- 同一 API：`DisplayServer.window_set_mouse_passthrough(PackedVector2Array())`（**空多边形 = 整窗穿透**）；恢复时重算 §4.1 多边形。Godot 4.3+ 亦可 `WINDOW_FLAG_MOUSE_PASSTHROUGH` 布尔标志，等效。
- 穿透时宠物不可点 → PetController 忽略输入；泡泡事件到点自动结算 50%（U2，EventManager 查 `ModeManager.get_active_mode()`）。
- 关闭入口：托盘菜单 + 全局快捷键（快捷键见 §4.6）。**可行性：原生，可行。**

### 4.3 系统托盘

- API：`StatusIndicator`（**4.2 新增**）：`icon`、`tooltip`、`menu = PopupMenu`（原生菜单，`id_pressed` 路由）、`pressed` 信号区分左/右键。
- 完全退出唯一入口：托盘"退出游戏"→ `get_tree().quit()`（退出前 SaveManager.save_now()）。
- 关主面板/点窗口关闭按钮 → 仅隐藏窗口，进程驻留；首次提示"桌宠仍继续运行…"（设置可关）。
- **坑：`StatusIndicator` 在编辑器运行时不显示，必须导出后验证**——不是 bug，别去修。
- **可行性：原生（≥4.2），可行。**

### 4.4 置顶 / 分辨率变化 / 多显示器兜底

- 置顶：`get_window().always_on_top = on`（或 `WINDOW_FLAG_ALWAYS_ON_TOP`）。原生。
- 分辨率/多屏：v1 只完整支持主屏（源稿二十五节）。监听 `get_tree().root.size_changed` + 每 2s 低频核对一次 `DisplayServer.screen_get_usable_rect(DisplayServer.window_get_current_screen())`（usable rect 自动排除任务栏）：宠物出界 → 移回主屏底边、保持"与底边的相对锚点"；热插拔不崩溃（不做跨屏移动）。原生。
- 不做高频全屏检测（源稿二十七节"不持续检测全屏"）。

### 4.5 开机自启（注册表 Run 键）

- Godot 无注册表 API。**第一版绕开方案（无插件，可行）**：调系统 `reg.exe` 写 HKCU（无需管理员）：

```gdscript
func set_auto_start(on: bool) -> bool:
	var exe := OS.get_executable_path()
	var args := on ? ["add", r"HKCU\Software\Microsoft\Windows\CurrentVersion\Run",
	                  "/v", "DeskPetHome", "/t", "REG_SZ", "/d", "\"%s\"" % exe, "/f"] \
	               : ["delete", r"HKCU\Software\Microsoft\Windows\CurrentVersion\Run",
	                  "/v", "DeskPetHome", "/f"]
	var out := []
	var code := OS.execute("reg.exe", args, out, false, false)  # 第5参 open_console=false 防闪黑窗
	return code == 0
```

- **注意**：`OS.execute` 的第 5 个 `open_console` 形参为 4.2+ 可用（钉定 4.4 无问题；若降级版本须复核——知识缺口标记）。验证：设置页开关后读回 `reg query` 或重启验证。

### 4.6 全屏程序检测自动隐藏 + 全局快捷键 → **v1 已裁剪（已锁定·用户批准），本节仅为后续版本留档**

> **v1 执行口径**：不写任何原生代码。全屏检测选项在设置页置灰 + "即将推出"；快捷键保留设置 UI 与改键逻辑，仅在窗口聚焦时生效，并在设置页注明限制。以下为未来版本的预留方案，v1 AI 开发**跳过本节实现**。

| 能力 | 为什么 Godot 原生做不到 | GDExtension 方案 | 第一版可否绕开 |
|---|---|---|---|
| 全屏程序检测 → 自动隐藏/安静 | 无前台窗口/通知状态 API | `win_desktop_helper`：每 2s 低频轮询 `GetForegroundWindow` + 比对显示器边界 + 排除 shell 窗口（或 `SHQueryUserNotificationState`），信号回抛 Godot | **可绕开**：MVP 17 条不含此项；阶段 5 前设置页该选项置灰标注"即将推出"。不阻塞发布 |
| 全局快捷键（显隐/面板/安静/穿透/专注） | `InputEvent` 只在窗口有焦点时到达 | 同一扩展内 `RegisterHotKey`/`UnregisterHotKey`，消息线程回调 | **可绕开**：v1 快捷键仅在窗口聚焦时生效（保留设置 UI 与改键逻辑，聚焦限制写进设置页提示） |
| （可选）窗口不出现在 Alt+Tab | 无 `WS_EX_TOOLWINDOW` 暴露 | 同扩展 `SetWindowLong` | 可接受现状，非阻塞 |

- 扩展规模预估：单类 `WinDesktopHelper`（C++，~150 行），`godot-cpp` 钉与引擎同版本；构建产物 `native/win_desktop_helper/bin/`。**这是本项目唯一原生代码。**

---

## 5. 数值类型与精度（C3 参数推演）

**推演模型**：每轮约 4000s 活跃 + 每日离线收益全领，转生后倍率按 P1/P2 复利增长；每日 1h 活跃、连续 5 年的极端重度玩家。

| 场景 | 回忆星 | 峰值每秒产量 | runCoins 单轮峰值 | **totalCoins 累计** |
|---|---|---|---|---|
| 首轮（60–68min，GDD 实测口径） | 1 | ~5×10⁴ | 1×10⁸ | 1×10⁸ |
| 第 20 轮（≈22h 活跃） | ~29 | ~1.3×10⁶ | ~3×10⁹ | ~2.4×10¹⁰ |
| 1 年重度（≈365 轮） | ~10⁴ | ~10⁹ | ~2×10¹² | **~10¹⁴–10¹⁵** |
| 5 年极端（含离线全领 ×3 估算） | ~2.5×10⁵ | ~10¹¹ | ~6×10¹³ | **~10¹⁶–10¹⁷（上限包络）** |

精度核对（double = float64，尾数 52 位）：

- 整数精确表达上限 2⁵³ ≈ **9.0×10¹⁵**。5 年极端上限 ~10¹⁷ 处，相邻可表示数间隔 ≈16——对显示（最大粒度"万"）与成就（最高阈值 10⁹）**完全无感知**。
- 每次 0.1s tick 的加法舍入：极端产量 10¹¹/s → 单 tick 入账 10¹⁰，ulp 误差 ≤2/10¹⁰，一轮 4 万 tick 累计绝对误差 ≪ 1 爱心。
- 中间量最大值：设施价格 4×10⁷×1.2^L（L≈70 时 ~1.4×10¹³）、品质价格 4.5⁹/5^(Q−9)（Q≈15 时 ~10¹³）、pow 中间值全部 ≤10¹⁵，远离 double 上限 1.8×10³⁰⁸。

**结论：64 位浮点（GDScript `float`）对整个生命周期足够，v1 不上大数系统**（源稿二十六节口径成立）。三条护栏：
1. 货币一律 `float`；**禁止** int32/float32（10⁸ 门槛首轮即爆 float32 精度，第二轮即爆 int32）。
2. 时间戳用 `Time.get_unix_time_from_system()`（float 秒），勿用 `Time.get_ticks_msec()` 做离线结算（后者是相对启动的 tick，重启归零）。
3. 护栏日志：`totalCoins > 1e15` 时写一条本地日志，真到 10¹⁷ 量级再评估大数库（正常游玩不可达）。

数字格式化（显示层，`number_formatter.gd`，绝不回写）：`<10,000` 直显（千分位）；`<10⁸` → `x.xx万`；`≥10⁸` → `x.xx亿`；`≥10¹⁶` → 科学计数 `x.xe16`。

---

## 6. 性能预算落地（对齐源稿二十七节）

| 预算 | 技术手段（全部可执行，无研究项） |
|---|---|
| **CPU < 2%** | ① `application/run/low_processor_mode=true`（§1.2），sleep_usec 按模式调：普通 30000（≈30FPS）/ 安静 60000（≈15FPS）/ 隐藏降至 5FPS 级<br>② **物理引擎整体不参与**（无碰撞体，命中靠穿透多边形），`physics_ticks_per_second` 默认 60 无开销来源<br>③ 经济 tick 0.1s 累加器（§3.3）；UI 文字 0.25s Timer 刷新（0.2–0.5 区间），**禁止每帧 format**<br>④ 主面板关闭时 `MainPanelWindow.hide()` + 分页 `set_process(false)`<br>⑤ 睡觉状态动画降 2–4 FPS；安静模式移动/粒子减半；全屏程序时粒子全停（§4.6 扩展就位后）<br>⑥ 存档 5s 周期写 user://，禁止逐帧写档 |
| **内存 < 250MB** | 贴图预算 ≤64MB（美术圣经分摊：宠物帧压缩后 ≤10MB、设施 ≤8MB、特效+UI ≤8MB，BPTC + 4 张 ≤2048² 图集）；Godot 运行时基线 ~70–90MB → 常态 ~150MB，余量充足<br>飘字/粒子全对象池（飘字 ×8、常驻粒子 ≤20、单次 ≤10、生命周期 ≤2s 自动回收），**禁建新实例**<br>tick 路径零分配：不拼字符串、不建 Dictionary，只加 float；`coins_changed` 信号由 UI 节流消费 |
| **30FPS（安静 15FPS）** | `Engine.max_fps = 30` / 安静 `15`；vsync 关（桌宠不需要，省电）；动画帧率由 AnimatedSprite2D 自身 8–12FPS 驱动，与渲染帧率解耦（美术圣经 §8） |
| 透明窗口成本 | 窗口尺寸贴合内容包围盒（默认 128 显示尺寸 + 设施，总占地 ≤ 底边 1/4），不建全屏透明窗；主面板独立**不透明**原生窗口，不走透明叠加（DWM 合成成本最低） |
| 验证口径 | 阶段 7：任务管理器挂 1h 采样 CPU/内存（MVP-17）；关面板对比 CPU 下降；安静模式帧率复核 |

---

## 7. 分阶段实现顺序（对齐源稿二十九节，完成判定引用 MVP 17 条 / 源稿三十二节）

| 阶段 | 内容 | 完成判定 |
|---|---|---|
| **P1 桌宠原型** | 透明无边框窗、置顶、宠物显示/待机/眨眼、点击响应、拖动+落地、穿透多边形、Windows 导出冒烟 | **MVP-1** 透明宠物出现、**MVP-2** 待机动画、**MVP-4** 可拖动；导出 exe 真机可跑 |
| **P2 挂机经济** | EconomyManager/FacilityManager/PriceCalculator/MultiplierStack、点击收益+限频、设施购买/升级/里程碑/品质、×10/×100/MAX、数字格式化、HUD | **MVP-3** 点击得爱心、**MVP-5** 买坐垫、**MVP-6** 坐垫自动产爱心、**MVP-7** 解锁全部 5 设施、**MVP-8** 里程碑翻倍；§3.1 价格用例（80/92/1600/7200/8000）全过 |
| **P3 存档系统** | SaveManager 安全时序+备份链+版本迁移、OfflineManager、5s 周期与事件存档、时间倒退处理 | **MVP-9** 关闭正确保存、**MVP-10** 重开读取进度、**MVP-11** 重开有离线收益；强杀进程读近期档、删正式档读备份 |
| **P4 长期成长** | PrestigeManager 双确认、回忆星倍率栈挂载、转生时序（§3.2）、历史统计 | **MVP-12** 可整理相册、**MVP-13** 回忆星永久提产；转生后立即关游戏，离线收益按≈0 产量结算 |
| **P5 桌面体验** | 右键菜单、StatusIndicator 托盘、安静/隐藏/穿透模式矩阵（ModeManager）、开机自启（reg.exe）、分辨率兜底；**GDExtension 已按锁定决策裁剪，本阶段不写原生代码**（§4.6） | **MVP-14** 安静模式、**MVP-15** 鼠标穿透开关、**MVP-16** 托盘完全退出；改分辨率宠物不卡屏外 |
| **P6 内容与美化** | 18 动画全量、品质外观四档、音效、粒子、服装/成就 18 项、随机事件三件套、专注计时 | GDD 03 §8 各条（详细用例由 QA 清单覆盖）；成就奖励外观转生不清 |
| **P7 测试与优化** | 数值平衡复核（对齐经济评审 §5 节奏）、存档安全回归、性能预算验证、Win10/Win11 双系统 | **MVP-17** 连续运行 1 小时不卡顿不泄漏；§6 预算全部达标 |

---

## 8. 给 AI 编程工具（DeepSeek 类）的易错点预警

1. **Godot 4 与 3.x API 混淆**（最高发）。本项目正确 API：`get_window().borderless`（非 `OS.window_borderless`）、`DisplayServer.window_set_flag(WINDOW_FLAG_TRANSPARENT,…)`（非 `OS.set_window_per_pixel_transparency_enabled`）、`PackedVector2Array`（非 `PoolVector2Array`）、`AnimatedSprite2D`（非 `AnimatedSprite`）、`instantiate()`（非 `instance()`）、`@onready`（非 `onready`）、`await`（非 `yield`）、`Time.get_unix_time_from_system()`（非 `OS.get_unix_time()` 也可但前者是当前写法）。生成代码前先自问"这是 4.x 写法吗"。
2. **透明窗口点击区域**：①三件套缺一（§4.1）会得到黑底或全不透明的窗；②`window_set_mouse_passthrough` 的坐标是**窗口本地像素**，宠物移动后不重算多边形 = 点空气/点不到宠物；③禁止放一个全屏隐形 Control 接输入——那会让整个透明区重新拦截点击，穿透多边形白做。
3. **delta 与时间的坑**：禁止 `coins += pps * 0.1` 固定步长（掉帧就亏收益）；禁止用累计 tick 数推离线时长（重启归零）；`Timer` 受 `Engine.time_scale` 影响——本项目任何地方禁改 `time_scale`。离线一律 Unix 时间戳差。
4. **价格双路径 bug**：×10/×100/MAX 的总价必须循环调用单级价格函数（逐级 ceil 求和，§3.1），**禁止**用等比闭式公式算完再单次 ceil——显示与扣费必然漂移；`ceil` 与 `int()` 截断不可混用；`pow` 返回 float，比较前勿忘 ceil。
5. **存档与文件 API 时序**：`FileAccess` 必须 `close()` 后才能 `rename`（Windows 文件占用会失败）；`DirAccess.rename_absolute` **不能覆盖已存在目标**（先删备份再轮换，顺序见 §3.5）；禁止直接写 `save.json`（断电即坏档）；`StatusIndicator` 编辑器里不显示、穿透模式下自己也点不到宠物——这两条是特性不是 bug，别"修复"它们。

---

## 附：需求可追溯索引（本文 ↔ GDD）

| 本文节 | 覆盖需求 |
|---|---|
| §3.1 | GDD 01 F1/F4/F5、§5.2/§5.3 边缘、验收 1/3 |
| §3.2 | GDD 01 F6/F7、GDD 02 P1/P2、§5.1 转生时序、验收 2 |
| §3.3 | GDD 01 F2/F3、§5.1 限频、GDD 03 §3 tick/刷新率、验收 4/6 |
| §3.4 | GDD 02 P3/P4、§5.2/§5.3、验收 4/5/6 |
| §3.5 | GDD 02 §2.5/§5.4/§5.5、验收 7 |
| §4 | GDD 03 §2.1 窗口基线/§2.2 模式/§5.1、源稿二十四/二十五节、验收 3/7/8 |
| §5 | GDD 01 §3、GDD 02 §3、源稿二十六节数值类型口径 |
| §6 | 源稿二十七节、美术圣经 §6/§8 硬规范 |
| §7 | 源稿二十九节七阶段、三十二节 MVP 17 条 |
