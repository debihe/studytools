# studytools 0.1.0

> 把不会的，变成会的。

**studytools** 是面向初高中学生的一站式学习工具：待办清单、学习网课、时间规划、番茄钟、学习通知和「休息一下」内容区，全部放在一个本地优先的 Windows 桌面软件里。

**版本**：0.1.0（从 StudyTodo 1.1.0 重新起版）　·　**许可**：GNU GPL v3.0（GPL-3.0-only）　·　**平台**：Windows 10 / 11 64 位

![studytools 欢迎页：初中、高中、初高衔接](docs/screenshots/01-onboarding.png)

## 下载与安装

发布目录包含：

| 文件 | 说明 |
| --- | --- |
| `studytools-0.1.0-Setup.exe` | Windows 安装程序（四页向导，当前用户安装，无需管理员权限） |
| `studytools-0.1.0-win64.exe` | 免安装单文件启动器（内核是内嵌的 onedir 运行时） |
| `studytools-0.1.0-source.zip` | 源码、测试、资源、内容原文、构建脚本与文档 |
| `SHA256SUMS.txt` | 以上三个发布文件的 SHA-256 |
| `BUILD_INFO.json` | 构建日期、Python 版本与每个产物的字节数 / SHA-256 |

### 安装版

1. 运行 `studytools-0.1.0-Setup.exe`。
2. 依次查看 **总览 → 许可协议（GPLv3）→ 安装位置 → 最后确认**，同意许可后点击「安装」。
3. 默认安装到 `%LOCALAPPDATA%\Programs\studytools`；可改为其他当前用户可写的空文件夹。如果 `%LOCALAPPDATA%` 被系统策略 / 受管沙箱拒绝写入，安装程序会自动改用 Setup 所在目录下可写的 `studytools-installed` 文件夹，并在“安装位置”页显示实际路径；仍不行时可手动选择可写位置。
4. 安装目录中会有 `studytools.exe`、`uninstall.exe`、`README.md`、`LICENSE`、补充声明、第三方许可文本和 `_internal\`。安装程序会尝试创建开始菜单 / 桌面快捷方式与当前用户的「应用和功能」卸载项；如果系统策略阻止这些可选步骤，程序文件仍会完整安装，并在完成页说明。

### 免安装版

`studytools-0.1.0-win64.exe` 双击即可运行，不创建快捷方式或卸载项。它不需要系统 TEMP：启动器把内置的 onedir 运行时解压到 `%LOCALAPPDATA%\studytools\Portable\<构建号>`，不可写时退回到 exe 旁的 `.studytools-runtime`。这与 1.1.0 中修复 “Could not create temporary directory!” 的设计一致。

### 数据位置

- 学习数据：正常桌面为 `%APPDATA%\studytools\data.json`（安装版和免安装版共用）。如果 AppData 被系统策略 / 受管沙箱拒绝写入，会按顺序自动改用可写且持久的回退目录：`%LOCALAPPDATA%\studytools-data` → launcher 旁 `.studytools-data` → 安装 / 程序目录旁的 `.studytools-data` → 当前目录 `.studytools-data`；`设置 → 学习数据` 会显示实际使用的路径。也可以用 `--data-dir <可写目录>` 显式指定。
- 日志：实际数据目录下的 `studytools.log`、`installer.log`，以及内置浏览器子进程的 `browser-profile\browser.log`。数据目录被回退时，这些日志也跟着走回退目录。
- 旧 StudyTodo 1.1.0 的数据位于 `%APPDATA%\StudyTodo`，属于旧名称，不会自动搬到新目录。需要沿用旧数据时，可以将旧 `data.json` 复制到 `%APPDATA%\studytools\data.json`：数据读取器仍能读 schema 1/2，并会把旧版高中的未知年级按 **高一** 保留，之后可在设置里改正。全新安装无需这一步。
- 所有内容都在本机；没有账号、遥测、云端同步或上传。

### 从源码运行

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
$env:PYTHONPATH = "$PWD\src"
.\.venv\Scripts\python.exe -m studytools
```

需要 Python 3.10+（发布构建使用 64 位 Python 3.13.14）。依赖见 `requirements.txt`。内置浏览器由随包的 `BrowserHost.exe` 调用 Microsoft Edge WebView2，依赖 Windows 通常已安装的 WebView2 Runtime。

## 三种模式与年级

首次启动在两步引导里先选模式，再填年级或选科；之后可以在「设置」里切换。**`grade` 是档案必填字段**，不再像 1.1.0 那样让高中年级为空。

| 模式 `stage` | 年级 `grade` | 可用年级 | 待办科目 | 网课入口 | 「休息一下」受众池 |
| --- | --- | --- | --- | --- | --- |
| 初中 `junior` | `7` / `8` / `9` | 初一 / 初二 / 初三 | 初一：语数英；初二：+物理；初三：+化学 | 仅初中数学（一数-初中版） | `junior` |
| 高中 `senior` | `1` / `2` / `3` | 高一 / 高二 / 高三 | 语数英 + 自己勾选的选考科目（六选一，可多选） | 按当前科目推荐 B 站公开主页 | 物理类 `senior_science`；历史类 `senior_liberal` |
| 初高衔接 `transition` | `transition` | 初高衔接 | 待办可使用九科（不选科） | **隐藏** | `transition` |

### 初中 / 高中布局

初中和高中的待办、网课页面延续 1.1.0 的信息结构和主色 / 布局，只修复资源和交互 bug。高中第二级引导补上「高一 / 高二 / 高三」选择，设置页同样可改；这是新年级字段所要求的必要改动。初中不自由选科；高中仍是自由勾选选考科目，不强制「3+1+2」组合，也不替代本省高考政策。

### 受众池的归属规则

受众池与待办的文科 / 理科格子是两套概念，不能混用：

- 初中 → `junior`；
- 初高衔接 → `transition`；
- 高中且选了物理但未选历史 → `senior_science`；
- 高中且选了历史但未选物理 → `senior_liberal`；
- 物理和历史都选或都不选时，比较选考中 `物化生` 与 `政史地` 的科目数；多者决定，平手时有物理选理科、否则选文科。

每个模式只展示映射到的「你知道吗」池；非对应池的条目不会出现在轮换里。

## 功能说明

### 1. 待办：文科 3 格 / 理科 6 格

- **文科**（语文、英语、政治、历史）最多 3 格；**理科**（数学、物理、化学、生物、地理，地理按半个理科）最多 6 格，两个科池独立计数、独立校验。
- 每个位置可选「知识点 / 题型」和当前档案允许的具体科目，写 80 字以内内容；空白规整、重复校验。锁定后不可改，点「我掌握了」才进入历史并空出一个该科池位置；撤回时检查对应科池是否已满。
- **学科不再取决于头像或网课数据。** 9 门学科的规范名、短名、颜色、科池与上限全部来自 `resources/config/subjects.json`，运行时通过 `resource_path()` 加载；不再从 `__file__` 猜 `assets` 所在目录。修复了旧版冻结后可能只剩数学 / 语文可用的资源 / 配置打包问题。
- **持久化**：每次添加、掌握、撤回、改档案和切换启用状态都会原子写入 `data.json`；写入采用同目录临时文件、`fsync` 后 `os.replace`。损坏 JSON 会重命名隔离为 `data.corrupt-*.json`，再用空档案启动。
- **预留数据结构**：每条待办（含已掌握）都有以下字段；当前界面不编辑它们，但会完整保存、迁移和清洗：

```json
{
  "id": "…",
  "subject": "数学",
  "kind": "知识点",
  "text": "函数单调性的判断",
  "created_at": "2026-12-25T00:00:00+00:00",
  "estimated_pomodoros": 3,
  "due_date": "2026-12-31",
  "scheduled_slot": "2026-12-26 08:00-09:00"
}
```

未设置时三个预留字段写为 `null`。`estimated_pomodoros` 是非负整数或 `null`，`due_date` 是 `YYYY-MM-DD` 或 `null`，`scheduled_slot` 是 64 字符以内字符串或 `null`。

### 2. 学习网课

- 仅在 **初中 / 高中** 模式显示；**初高衔接整个入口隐藏**（侧栏和页面路由都不会出现，直接调用 `online_subjects()` 也返回空）。
- 初中只显示数学入口「一数-初中版」；高中按当前档案的语数英 + 选考科目列出老师卡片。13 个 B 站主页、头像、UID 与核验说明见 [docs/TEACHERS.md](docs/TEACHERS.md)。
- 软件不内置付费课程、不下载 / 缓存 / 转售视频。按钮打开的是 B 站公开主页；课程是否免费、更新到什么时候，以老师主页说明为准。老师卡片是信息推荐，不代表 B 站或老师对 studytools 的背书。
- **内置浏览器**：点击按钮会在 studytools 内置的 WebView2 窗口里打开链接（C# WinForms `BrowserHost.exe` 子进程，无标签栏 / 地址栏）；链接走白名单，只允许 `space.bilibili.com`、`sps.yy-gp.com` 与 `ign.com` 及子域。启动失败时回退系统默认浏览器，仍失败则复制链接到剪贴板。

### 3. 番茄钟

- 最简 25 分钟版：**开始 / 暂停 / 结束** 三个动作；离开页面时计时继续，结束时通过共用通知通道弹系统通知和应用内 Toast。没有复杂的时长设置、统计或自动开始休息。
- 圆环是 Tk `Canvas` 在 CPU 上逐次改一小段弧线绘制；不启用任何全局 GPU 强制选项。只有这个圆环是局部动画，其他 Tk 控件仍使用普通 CPU 绘制。
- 计时器在后台线程里等截止时间，暂停保存剩余量，继续从剩余量恢复，结束重置。和「时间规划」的调度器互不控制、互不暂停。

### 4. 学习通知与系统托盘

- Windows 上启动一个隐藏消息窗口并调用 `Shell_NotifyIconW` 创建托盘图标：托盘名为 studytools，右键菜单有「打开 studytools / 退出」，双击恢复主窗口。
- 同一个 `NotificationChannel` 负责 **时间规划提醒、番茄钟结束、托盘操作**，并在应用内显示 Toast。时间规划提醒会播放随软件附带的 `resources/audio/alarm.mp3`。
- 如果受管桌面 / 系统策略拒绝托盘 API（本次自动验证的受管桌面里 `Shell_NotifyIcon` 的 `NIM_ADD` 就返回了拒绝访问）、Explorer 不可用或 Windows 关闭了通知，托盘和系统通知不可用：程序捕获失败并继续运行，应用内 Toast 仍显示。这是明确降级，不是启动失败。
- 通知可用性、托盘和开始菜单等受 Windows 通知设置、专注助手和系统策略影响。

### 5. 时间规划

入口「时间规划」三档模式都显示，数据独立于当前学段 / 年级，切换模式不会清空。

- 自己填写 `开始`、`结束`（24 小时制 `HH:MM`，例如 `8:00` 会规范成 `08:00`）和 `目的`；支持添加、编辑、删除、启用 / 停用，**不限条数**。
- 当前校验：`start` 在所有记录中不能重复（停用的也算占用），且 `start < end`；目的非空、最多 200 字。**交叉重叠校验按要求后置**：目前两条开始时间不同的重叠区间都可以保存，界面会如实提示。
- **到开始时间**：后台线程每 0.5 秒检查一次；只有从上一分钟正常走到下一分钟时，才匹配 `start`。到点后先写入当天的 `last_triggered_date`（持久化防重复），再经共用通知通道弹系统通知、显示 Toast，并在线程里播放 `resources/audio/alarm.mp3`。MCI 打开 / 播放 / 等待 / 关闭都在音频 worker 线程，Tk 主循环不做磁盘或音频等待。
- **当天不重复**：同一记录按本地日期只触发一次；重启软件后，即使再次观察同一个开始时间，也受 `last_triggered_date` 阻止。
- **错过不补播**：启动时只把当前分钟设为基线，不会在本分钟触发；如果系统休眠、长时间卡顿或时钟跳过不止一分钟，也只更新基线，不补播跳过的开始时间。只有软件开着且时钟正常连续走过的那一分钟才触发。
- **与番茄钟独立**：两者各有线程 / 状态，共用一个通知通道；番茄钟进行中时间规划照常只弹通知和提示音，不暂停、不重置、不切走番茄钟页面。
- 只在软件运行时提醒；退出后没有后台守护进程。尚未实现跨午夜的时间段；`start < end` 且都在同一天内。

![时间规划：添加时段、启用或停用、编辑或删除](docs/screenshots/08-planner.png)

### 6. 休息一下

「休息一下」在三档模式都显示，包含「你知道吗」、内置小游戏、按模式出现的内容文章，以及初高衔接专属的推荐清单。

#### 你知道吗

- **完全本地离线**：`resources/knowledge.json`（核心池）与 `resources/knowledge/sex_ed.json`（独立可选的初中包）。没有网络请求。
- 按当前受众池过滤后用 `date.toordinal() % len(pool)` 选条：**同一天固定一条**，点「换一条 ↻」才手动加一偏移循环；页面会显示 `index / total`。日期变了重新选。
- 池大小：初中核心 10 条（心理成长 / 三观），高中理科生看文科知识 12 条，高中文科生看理科知识 12 条，初高衔接 10 条学习节奏短卡。
- **性教育包默认关闭**：在「设置 → 内容设置」里打开「显示青春期与关系内容（初中，12–15 岁学段）」才会并入初中池（并成 18 条）。它参考 UNESCO《国际性教育技术指导纲要》（2018 修订版）12–15 岁学段关键概念，内容简短、不展开细节，非 UNESCO 官方教材；不替代学校、家庭和正规医疗机构的指导。其它模式打开该偏好也不会看到这组内容。

#### 小游戏（自研网页版）

- **概率学闯关**（20 关：古典概型、条件概率、独立事件、伯努利等）与 **物理知识 · 帮小船过河**（运动合成与分解），原始发布地址：
  - https://sps.yy-gp.com/hcd1p/i.html
  - https://sps.yy-gp.com/hcj5o/i.html
- `resources/games/probability.html` 与 `river.html` 是这两份自研页面的**离线快照**，不引用外部脚本、字体或图片，不执行收费 / 跟踪内容。点击「打开小游戏」在真实 WebView2 内置浏览器窗口打开本地快照；即使没网也能玩，网络恢复也不影响本地快照。若某个页面缺失，才会回退到在线原址（走系统浏览器）。

#### 心理疏导（按年级精确挂载）

| 模式 / 年级 | 挂载的文章 |
| --- | --- |
| 初中 · 初一 / 初二 | **不显示**心理疏导栏目 |
| 初中 · 初三 | `psych/junior_exam_guide.md`：《中考心理疏导：考砸一门以后》（含数学大题几乎全空、物理和化学拿满分补回的真实经历） |
| 高中 · 高一 / 高二 | **不显示**心理疏导栏目 |
| 高中 · 高三 | `psych/senior_gaokao_1.md`《考不上重点大学 人生就废了吗？》；`senior_gaokao_2.md`《喜欢不是三分钟热度 而是蓄谋已久的深思熟虑》；`senior_gaokao_3.md`《人生的岔路口 我们怎么走》 |
| 初高衔接 | **不挂这三篇 / 这篇**；心理疏导在衔接文章《高中心理疏导》《中考考砸了怎么办》中，不受“仅初三 / 高三”限制 |

- 文章是独立 Markdown，在「休息一下 → 心理疏导」里点开，使用应用内非模态阅读窗口；不会强制弹窗。
- **考前首页卡片**：在典型大考前 30 天内，待办首页显示一张可关闭的浅色提示卡（不是弹窗），按钮可打开对应文章；「先不用」只是关闭当前卡片。考试锚点、提前天数和文章在 `resources/config/exam_notices.json` 里配置：默认中考 6 月 20 日、高考 6 月 7 日。各地考试日期不同，请按当地安排修改或忽略该卡片。
- 写作定位是**疏导而不是鸡汤**：承认考试会影响人，不给“必成功”的承诺；不出现具体数字分数、学校名。初三故事里的“满分”按需求保留，是真实经历，不是分数承诺。

#### 初高衔接文章（6 篇）

仅在 `transition` 模式的「休息一下」显示，文件在 `resources/transition/`，每篇都是独立 Markdown：

1. `how_to_choose_materials.md` — 如何挑选教辅
2. `summer_how_to_play.md` — 暑假应该怎么玩（认真谈玩，不偷偷改成“玩中学”）
3. `how_to_memorize_chinese.md` — 如何背语文
4. `how_to_preview_math_physics_chemistry.md` — 如何预习数理化
5. `high_school_psychology.md` — 高中心理疏导（针对高一新生，区别于高三）
6. `after_zhongkao.md` — 中考考砸了怎么办（承认影响，讲高一上学期如何稳节奏，不写“逆袭”）

#### 推荐清单（仅初高衔接显示，放在休息区下方）

- **文字小说**（19 条，每本一句推荐语）：《杀死一只知更鸟》《你当像鸟飞往你的山》、高中推荐篇目（《红楼梦》《乡土中国》《平凡的世界》《呐喊》《边城》《大卫·科波菲尔》《复活》等）、余华小说（《活着》《许三观卖血记》《在细雨中呼喊》）、戏剧《哈姆莱特》、诗歌（泰戈尔《飞鸟集》、艾青、普希金、冰心《繁星·春水》）、史铁生散文（《我与地坛》《病隙碎笔》）等。
- **漫画 / 图像小说** 11 条、**好游戏** 16 条：覆盖 IGN 2022–2025 年度最佳各 1 条，并少量提名；每条只存标题、作者 / 工作室、年份、奖项类别、一句推荐语、适龄提示与 IGN 链接，不存封面、截图或评测正文。带恐怖 / 暴力等提示的条目会写“含……建议 16+ / 18+”等。
- 数据在 `resources/recommendations.json`，链接均为 `ign.com` 的 HTTPS 地址；「IGN 页面 ↗」也在内置浏览器中打开。奖项归属与提名受 IGN 年度评选口径约束，链接可能更新或失效；适龄提示是本软件编者意见，不是官方分级。
- 这份模块只在初高衔接模式的页面显示；其它模式看不到推荐清单，但小游戏与「你知道吗」仍可用于休息。

### 7. 设置与内容偏好

- 改模式、年级、选考科目后保存；从较高年级改低 / 改科时，会先列出因此不再属于所选科目的**未完成**待办，确认后再移除，已掌握记录保留。各页面缓存同步失效，侧栏会即时隐藏 / 显示网课入口。
- 数据卡片显示 `data.json` 位置并可打开文件夹；「内容设置」的性教育开关即时写入偏好，只重建休息页，不重置学习数据或时间规划。
- 初次引导与设置共用同一个 `validate_profile()`：不允许把旧版 `grade: null` 的高中档案直接保存进来（读取旧 schema 时会在归一化阶段迁移成“高一”）。

## 1.1.0 发布阻塞项的处理

| 旧问题 | 根因与 0.1.0 处理 |
| --- | --- |
| 无法安装 | 安装程序保留四步向导和无需管理员权限的设计；载荷解析现在同时检查 `sys._MEIPASS/payload`、`_internal/payload` 与 exe 旁路径；复制后目录替换带重试；安装失败写实际数据目录下的 `installer.log`；可选快捷方式 / 注册表写入失败会明确提示而不破坏已复制文件。另修复两处实机阻塞：① 长工作区路径下 staging 名过长（GUID 改为 8 位）；② 受管桌面的 `%LOCALAPPDATA%` / `%APPDATA%` 写入被拒导致安装或启动失败——现在安装位置与数据目录都会自动选择稳定可写位置，并在界面显示实际路径。 |
| 单文件版除网课外全部失效 | 所有静态资源（配置、图标、老师头像、MP3、Markdown、知识 / 推荐 JSON、网页游戏、BrowserHost 与 WebView2 DLLs）都在 `src/studytools/resources/`，一律经 `resources.py` 的冻结感知路径解析；PyInstaller 以 `--add-data <resources>;studytools/resources` 打入。`selftest` 在最终 C# 单文件启动过的进程里检查 31 个关键资源与全部页面数据；不再依赖 `__file__` 或开发目录。 |
| 动画迟钝 | 页面实例缓存，切换只做 170 ms 位移，不再每次重建整页；导航按钮只重绘真正改变选中态的那个；待办首次交错展开仅首次进入时执行，掌握动画只对一张卡收合；页面切换与主线程中的后台任务解耦。 |
| 按钮点击闪烁 | 取消点击回调中立即把「我掌握了」按钮改成 disabled / 新文字再重建整页的做法；导航样式逐个按变化更新；`ChoicePills` 只重绘选中的选项；圆环由 CPU Canvas 增量更新，不全局刷新主题。 |
| 只有数学 / 语文可用 | 同上，学科清单 / 池 / 年级规则从随包 JSON 加载；各具体学科不再依赖对应头像或网课配置是否存在。新增 9 个学科全部可添加 / 掌握 / 持久化的回归测试，并检查冻结包内的 JSON。 |
| 缺少内置浏览器 | 新增 WebView2 子窗口：`browser.py` 启动随包的 `resources/browser-host/BrowserHost.exe`（C# WinForms，源码 `packaging/browser_host/BrowserHost.cs`）承载 Edge WebView2；小游戏用本地快照，网课 / IGN 用白名单链接。父进程退出时关闭自己启动的子浏览器进程。 |

## 测试

开发 / 构建环境（2026-12-25 实际使用）：

- Python 3.13.14 x64、Windows 10/11、.NET Framework 4.8 自带 `csc.exe`、Microsoft Edge WebView2 Runtime、CustomTkinter 5.2.2、Pillow 12.3.0、PyInstaller 6.19.0、pywin32 311、pytest 9.0.2。
- `pytest`：**110 项通过、1 项条件跳过**（跳过的是 `test_installer_core.py` 的 HKCU 注册表写入测试：当前自动验证进程的沙箱阻止写 HKCU，原有用例明确标记 skip；Windows 托盘替身的生命周期测试在本机通过）。覆盖学科配置全 9 科、三模式 / 年级 / 受众池、情绪文章年级门槛、性教育默认关闭、日期轮换、IGN 元数据、时间规划校验 / 重叠允许 / 不补播 / 不重复、番茄钟状态与结束通知、通知通道、托盘生命周期（stub Shell_NotifyIcon）、内置浏览器目标白名单 / 子进程命令、资源根 `_MEIPASS`、AppData / LocalAppData 被拒时安装位置与数据目录自动回退、持久化、旧 schema 读取、安装路径 / 升级 / 回滚 / 卸载等。
- 源码 `python -m studytools --self-test <json>`：通过；最终单文件启动器内的 `--self-test`：通过。
- 真实 WebView2：启动本地概率游戏子窗口，确认窗口标题、渲染内容与进程生命周期；父进程关闭后子浏览器进程退出。
- 实际发布包端到端：除隔离目录测试外，另在不覆盖 `APPDATA` / `LOCALAPPDATA` 的受限实时环境中验证——Setup 自动安装到 `dist\studytools-installed`，安装版启动自动把数据放在 `dist\.studytools-data`，单文件版启动也成功，卸载保留 / 删除回退数据均通过；详见随源码 / 安装目录附带的 [TESTING.md](TESTING.md)。

运行：

```powershell
$env:PYTHONPATH = "$PWD\src"
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt -r requirements-build.txt
.\.venv\Scripts\python.exe -m pytest tests -q
.\.venv\Scripts\python.exe -m studytools --self-test .\selftest.json
```

## 从源码构建

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt -r requirements-build.txt
powershell -ExecutionPolicy Bypass -File .\packaging\build.ps1 -Python .\.venv\Scripts\python.exe -SkipInstall
```

`packaging/build_release.py` 会：

1. 用 PyInstaller `--onedir` 构建 `studytools.exe` + `_internal`，并通过 `--add-data` 打入整个 `resources/`（含 `browser-host/` 的 C# 宿主、WebView2 SDK DLLs、游戏、文章与音频）；
2. 构建 `Uninstaller` onedir，再由系统自带 `csc.exe`（.NET Framework 4.x）编译 GPLv3 的 C# 单文件启动器；
3. 把主程序 onedir、卸载启动器、README、LICENSE、第三方声明放进 `build/payload`；
4. 构建 `Installer` onedir（内嵌 payload），生成 `studytools-0.1.0-Setup.exe`；
5. 把主程序 onedir 压缩为 ZIP 资源嵌入 C# 单文件启动器，生成 `studytools-0.1.0-win64.exe`；
6. 分别用 onedir 和最终单文件 exe 跑 `--self-test`；
7. 生成 `studytools-0.1.0-source.zip`、`SHA256SUMS.txt` 与 `BUILD_INFO.json`。

启动器不使用 TEMP 解压；构建时要求能找到 `csc.exe`。`build.ps1` 默认安装 requirements，`-SkipInstall` 可用于已就绪的离线环境。构建用包的路径可参考发布记录；源码包不包含 `build/` 与 `dist/`。

## 目录结构

```text
src/studytools/
  __init__.py             版本 0.1.0、APP_NAME
  app.py                  主窗口、页面缓存、通知轮询、打开文章 / 游戏 / 链接
  resources.py            sys._MEIPASS 感知的统一资源定位
  curriculum.py           三模式、年级、科池、受众池、预留待办字段校验
  store.py                原子 JSON、schema 3、旧版清洗迁移
  service.py              待办 / 档案 / 偏好 / 时间规划业务规则
  planner.py              时间的规范化与校验
  timers.py               PomodoroTimer / TimePlanScheduler / MCI AlarmPlayer
  notifications.py        NotificationChannel + Win32 托盘与通知
  browser.py              内置 WebView2 子进程启动器 / 白名单
  content.py              受众过滤、每日轮换、文章挂载、推荐 / 考前卡片
  teachers.py             B 站主页数据
  selftest.py             冻结包无 GUI 自检
  installer_core.py       安装 / 升级 / 回滚 / 卸载核心
  installer_app.py        四页安装向导
  uninstaller_app.py      卸载确认与清理界面
  ui/                     主题、引导、待办、网课、设置、时间规划、番茄钟、休息一下、文章阅读
  resources/
    config/subjects.json  唯一学科配置
    config/exam_notices.json
    assets/               图标、老师头像（192×192 PNG）
    audio/alarm.mp3       自合成原创提示音
    psych/                4 篇心理疏导
    transition/           6 篇衔接文章
    knowledge.json        各受众核心「你知道吗」池
    knowledge/sex_ed.json 初中可选独立数据包
    recommendations.json  小说、IGN 漫画 / 游戏元数据
    games/                概率闯关与小船渡河离线快照
    browser-host/         预编译 C# WebView2 BrowserHost.exe 与 Microsoft SDK DLLs
web/                      本版不再交付 HTML/PWA 版（旧 1.1.0 目录保留在原项目）
packaging/                PyInstaller 入口、Bootstrap.cs、构建脚本
  browser_host/           BrowserHost.cs 与 build_host.ps1（重建原生 WebView2 宿主）
tests/                    单元与集成回归
docs/                     老师数据、截图、参考图
scripts/generate_alarm.py 可选：重新合成 alarm.mp3（需 lameenc）
third_party_licenses/     各组件的许可原文 / 声明
```

## 设计边界与已知限制

- 只提供 Windows 10 / 11 64 位构建；未做 macOS / Linux。0.1.0 不再随包提供 1.1.0 的 iOS/PWA HTML 版；若仍需要旧版请保留原 1.1.0 文件。
- 安装包 / 单文件 exe 没有购买商业代码签名证书，SmartScreen 可能显示“未知发布者”；请从可信来源获取并核对 SHA-256。受系统策略限制时快捷方式或注册表卸载项可能无法创建，但程序文件仍可运行 / 手动卸载。
- 初高衔接的待办允许九科，这是为了使无选科的衔接期也能记任意薄弱点；不代表高考报考要求。高中/初中的选科 / 年级仍须以学校与本省政策为准。
- 网课视频、B 站主页、IGN 页面都是第三方内容；网络、账号、登录、地区、老师更新和免费政策由其控制。本软件不内置任何付费课程，不破解、不下载视频。
- 「时间规划」只在软件开着时提醒，没有 Windows 计划任务 / 服务端兜底；关闭期间错过的不补播是产品规则。它只校验 `start` 唯一和 `start < end`，区间交叉重叠校验后置；不支持跨午夜区间、重复星期或按日期例外。
- 番茄钟固定 25 分钟一轮，无自动循环 / 自定义时长 / 统计；专注提醒不持久化到磁盘。
- 系统托盘 / 通知依赖 Explorer 和 Windows 通知设置；在无 Explorer 的受管桌面、关闭通知或缺少 WebView2 Runtime 的机器上分别降级为应用内 Toast / 系统浏览器，而不是阻塞使用。
- 内置浏览器是内嵌的 WebView2 子窗口，不是独立全功能浏览器：没有地址栏、书签、扩展或下载管理器；只打开白名单链接与随包小游戏。WebView2 Runtime 本体来自系统；缺失时无法显示内置窗口。
- 知识 / 文章 / 推荐仅为通俗教育信息，不构成医疗、心理诊断、法律或升学承诺；如遇持续情绪困扰或危机，请联系可信任的大人、学校心理老师、专业机构或当地急救。
- 没有账号、云同步、多设备同步、遥测或广告；学习数据是明文 JSON，请勿在共享电脑上存放敏感内容，可自行备份 `data.json`。
- 时间、年级关系与“年级决定哪些文章显示”等以本地日期 / 本地时钟为准；系统时间错误会影响时间规划和每日内容轮换。

## 许可与致谢

- studytools 原创源代码、原创文档、原创文章、图标、提示音和自研游戏：**GNU GPL v3.0**，全文见 [LICENSE](LICENSE)。本软件不提供任何担保，详见 GPLv3 第 15、16 条。
- 第三方 Python 包、Microsoft WebView2 SDK、B 站名称与老师头像、IGN 元数据、参考截图等声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)；许可原文在 `third_party_licenses/`。
- 感谢各位老师公开分享的学习资源，以及所有让自由软件得以继续的开源作者。studytools 与 B 站、IGN、Microsoft 及各老师没有隶属或合作关系。
