# 更新日志

本皮肤是 DSH Web 界面的样式注入层，**能不能用取决于 DSH 前端的 DOM 结构**：DSH 每改一次界面，某些蒙版就可能失效。所以每个皮肤版本都标注它**验证过**的 DSH 版本。

## 两个版本号要分开看

| 名称 | 是什么 | 在哪看 | 例 |
| --- | --- | --- | --- |
| **DSH Desktop** | 桌面版安装包的版本 | 应用「设置 → 关于」或安装包文件名 | `0.10.0` |
| **Harness 内核** | 真正决定前端 DOM 的那一层，也是**插件兼容性检查的对象** | DSH Desktop `0.12.0` 起内核包收进 `resources/app.asar`（不再有 unpacked 副本）；启动日志里 `dsh 0.1.7` 的提示即此层版本 | `0.1.7` |

皮肤通过 `package.json` 的 `engines.dsh` 声明兼容的内核范围。内核会读取它（见 DSH 的 `inferPluginRuntimeCompatibility`）：**不满足时插件被判为不兼容并被跳过**，而不是加载后悄悄出问题。

## 版本对照表

| 皮肤版本 | 日期 | 兼容 DSH Desktop | 兼容 Harness 内核 | 说明 |
| --- | --- | --- | --- | --- |
| `1.4.6` | 2027-01-02 | `0.17.0` | `0.3.0-rc.4` | 修复窄窗口下全屏右栏“幽灵蒙版”：`[data-sidebar-right-panel='fullscreen']` 仅在 `data-sidebar-right-open` / `data-sidebar-right-opening` 时铺蒙版，不再与中心列叠成 84% 深黑 |
| `1.4.5` | 2027-01-02 | `0.17.0` | `0.3.0-rc.4` | 适配 DSH 0.3.0 把主题色写成 body 内联变量：`--dsw-alias-bg-base` / `--dsw-alias-bg-layer-1` 改用 `!important` 夺回；工作台/插件市场卡片与插件页标签栏透明化 |
| `1.4.4` | 2026-12-03 | `0.14.1` | `0.2.2-rc.5` | 修复预设菜单在亮壁纸上发灰、git-graph 分支 chip 缺蒙版 |
| `1.4.3` | 2026-12-02 | `0.12.1` | `0.2.1-rc.2` | 修复新会话 Word／Excel 入口蒙版在真实界面仍失效（选择器锚点已过期） |
| `1.4.2` | 2026-11-27 | `0.12.1` | `0.2.1-rc.2` | 插件页面／弹窗通用兜底（治本）：新插件窗口与弹窗不再逐个补规则 |
| `1.4.1` | 2026-10-22 | `0.12.1` | `0.2.1-rc.2` | 修复自动化任务页与新会话 Word／Excel 入口蒙版；补充浏览器样式回归检查 |
| `1.4.0` | 2026-10-22 | `0.12.0` | `0.1.7` | 新增「自动配色」（从壁纸取色重染蒙版，可开关）；修复 Windows 标题栏亮条与左上圆角缺口 |
| `1.3.1` | 2026-10-22 | `0.12.0` | `0.1.7` | 补上窗口标签栏（tab strip）蒙版 |
| `1.3.0` | 2026-10-22 | `0.12.0` | `0.1.7` | 适配工作台页蒙版与会话页顶部标签栏蒙版 |
| `1.2.0` | 2026-10-16 | `0.10.0` | `0.1.7-rc.2` | 适配技能中心（Skill Center）页面蒙版 |
| `1.1.1` | 2026-09-30 | `0.10.0` | `0.1.7-rc.2` | 修复任务面板／目标条／队列面板／智能体团队面板的蒙版失效 |
| `1.1.0` | 2026-09-28 | `0.10.0` | `0.1.7-rc.2` | 适配新会话 PPT 模式（chip + 模板面板）与插件管理页面 |
| `1.0.1` | 2026-09-16 | `0.9.0` | 未记录 | 适配 DSH 0.9.0 前端改动，补回丢失的蒙版 |
| `1.0.0` | 2026-08-14 | `0.1.x` | 未记录 | 初版：动漫壁纸 + 主题自适应黑白蒙版 |

> 「未记录」是指当时没有留下内核版本记录，不是「不兼容」。DSH Desktop `0.1.x` 是 2026-08-14 当天连发的 `0.1.2`～`0.1.5`。
> DSH Desktop 与内核的对应关系（节选自官方发布说明）：`0.4.0`→内核 `0.1.0-rc.8`，`0.6.0`→`0.1.1-rc.2`，`0.7.0`→`0.1.2-alpha.1`，`0.8.0-rc.1`→`0.1.2-alpha.4`，`0.10.0`→`0.1.7-rc.2`。

## 版本规则

- 皮肤用**自己的**语义化版本（从 `1.0.0` 起），与 DSH 版本解耦；DSH 版本只出现在兼容性字段和本表里。
- 当前兼容范围：`^0.1.7-rc.2 || ^0.2.1-rc.2`。保留旧 `0.1.x` 兼容段，并加入此次验证的 `0.2.1-rc.2` 及后续同段版本；不把尚未验证的 `0.3.x` 列入范围。
- 本次实测安装包中的版本：DSH Desktop `0.12.1`，Harness `0.2.1-rc.2`。兼容声明不代替页面样式验证，DSH 改动 DOM 后仍需回归检查。
- 每次适配新 DSH 版本，需要同步四处：`package.json` 的 `engines.dsh`、`skin.json` 的 `compatibility`、本文件的表格、`README.md` 的兼容性章节。

---

## 1.4.4 — 2026-12-03

**适配**：在当前安装的 DSH Desktop `0.14.1` / Harness `0.2.2-rc.5` 上核对并验证以下两处；`engines.dsh` 兼容声明本次未改。

**修复**

- **预设菜单在亮壁纸上发灰**：DSH 的菜单卡片用 `--dsw-menu-surface-fill`（深色主题 64% 黑）加 40px 背景模糊。原生深色页面上没问题，但叠到明亮壁纸（雪景）上，模糊后的亮底透上来，卡片变成中灰，白色标题和灰色说明的对比度掉得厉害。现在在菜单表面的 `[data-menu-material]` 上把填充改成与弹窗一致的 94% 蒙版，并去掉模糊；只作用于菜单表面，不全局改 token。
- **新会话 `main` 分支 chip 没有底色**：它是 `@linxin666/dsh-client-ui-git-graph` 的 `BranchChip`，通过 portal 插进 `heroWorkspaceRow`、位于 `heroOptions` **之前**，hero 态自带 `.chipHero { background: transparent }`。因此 1.4.3 的 `[class*='heroOptions'] button` 和 Forge 的 `[data-forge-worktree]` 都命中不到它。改为按插件自己的语义钩子 `button[data-gitgraph-chip]` 补 60% 蒙版、hover 72%；Forge 的 worktree 按钮继续由 `heroOptions` 规则兜底。
- 浏览器回归页补上这两种真实结构（菜单表面 + portal 到 hero 行的 git-graph chip），并保留关闭皮肤后的回退检查，避免再用「假的同类节点」把用例骗过。

**验证**

- `pnpm build` 成功；`pnpm test:styles` 通过。
- Chromium 实跑回归页 **304 项通过、0 项失败**，覆盖深浅主题、自动配色、菜单底色/去模糊/作用域、git-graph 与 Forge 两种分支 chip、hover、关闭皮肤回退。
- 用真实 DOM 结构 + 内置壁纸渲染修复前后对照：修复前菜单被洗成中灰、`main` 裸在壁纸上；修复后菜单为 94% 实底、`main` 与其他 chip 一致。

## 1.4.3 — 2026-12-02

**适配**：兼容范围沿用 DSH Desktop `0.12.1` / Harness `0.2.1-rc.2`（本次只修样式选择器，未改桌面程序）。

**修复**

- **新会话 Word／Excel 入口蒙版在真实界面仍然失效**：1.4.1 把选择器锚在 `[class*='_heroModeCluster'] button`，但当前 Harness 的 hero 行已换成 `heroOptions` 容器——PPT 在子层 `modeRow` 里带 `modeChip`，Word／Excel 是核心 Office 扩展直接渲染的 `button.dso-mode-action[data-office-mode]`，二者都是其子按钮。结果 PPT 一直有蒙版，Word／Excel 却直接压在壁纸上（截图中框出的两枚按钮）。
- 选择器改为同时匹配 `button[class*='modeChip']`、`.dso-mode-action`、`[class*='heroOptions'] button` 与旧 `_heroModeCluster`，不依赖构建哈希或按钮文字，也覆盖后续新增的模式按钮。
- 选中态同时排除 `[data-selected='true']`（PPT）与 `[aria-pressed='true']`（Word／Excel），保留宿主自己的深色选中底与文字色；可用按钮 hover 仍是 72%，禁用不加深。
- 样式回归页的 fixture 同步成真实结构（`heroWorkspaceRow > heroOptions > modeRow` + 兄弟 `dso-mode-action`），并补上 Office 按下态与「工作区／预设按钮不受影响」用例，避免再出现「用例通过、真实界面失效」。

**验证**

- `pnpm build` 成功；`pnpm test:styles` 确认 bundle 与源 CSS 一致、版本与兼容性元数据一致。
- Chromium 实跑回归页 **236 项通过、0 项失败**，覆盖源／编译样式、注入顺序、深浅主题、自动配色、选中／按下／禁用／hover、关闭皮肤与作用域边界。
- 另用真实 hero DOM + 内置壁纸渲染修复前后对照页：修复前只有 PPT 有底色，Word／Excel 透明；修复后三枚 chip 在深色主题下均为 60% 蒙版，位置与 PPT 一致。

## 1.4.2 — 2026-11-27

**适配**：兼容范围沿用 DSH Desktop `0.12.1` / Harness `0.2.1-rc.2`（未改桌面程序；本次为覆盖兜底修复，不涉及新的 DSH 版本适配）。

**修复**

- **插件页面／弹窗通用兜底（治本）**：不再每出现一个新插件窗口就补一条规则。DSH 通过 `main` slot 把插件页渲染在中心列里（`dsh-client-ui-layout` 的 `centerCol`），本皮肤又把全局 `--dsw-alias-bg-base` 清成 `transparent`，于是任何没有专属规则的插件页都会把正文直接铺在壁纸上——`dsh-roost`（QQ 机器人接入）的整页首次接入向导即此形态，与早前 `personal-dialog`、PPT 模板弹窗是同一类坑。现在：
  - 无会话标记（无 `data-phase`）的中心列统一铺 60% 蒙版；已自带蒙版的页面（插件管理、自动化任务、技能中心、工作台、better-sidebar 面板宿主）排除，避免叠成更深的 84%。
  - 所有 `[role=dialog]`、`[aria-modal]`、`[class*=modal]`、`[class*=dialog]` 浮层把 `--dsw-alias-bg-base` 重设为 94% 可读底（层一 90%），插件弹窗不再透明穿帮；真实菜单／popover 不受影响。

## 1.4.1 — 2026-10-22

**适配**：DSH Desktop `0.12.1` / Harness `0.2.1-rc.2`（从当前安装包读取版本，未修改桌面程序）。

**修复**

- **自动化任务页**：该页面根是 `section[data-testid="task-manager-page"]`，没有会话的 `data-phase` 标记，背景取被皮肤清成透明的 `--dsw-alias-bg-base`。因此原 `active`／`settling` 规则不匹配，标题、筛选项、搜索栏和空状态直接压在壁纸上。现在只给页面根补一层 60% 蒙版，不修改子面板或菜单变量，避免整页叠多层。
- **新会话 Word／Excel 入口**：新版按钮是 `button.dso-mode-action[data-office-mode]`，没有 PPT 的 `modeChip` 类名。改为同时覆盖 hero 页的模式按钮组（`[class*='_heroModeCluster'] button`）与旧 `modeChip`，不硬编码构建哈希或按钮文字。未选中态蒙版 60%，可用按钮 hover 72%；保留宿主选中态、焦点提示与禁用行为，不影响非 hero 按钮。
- 元数据同步为 `1.4.1`，兼容范围保留 `^0.1.7-rc.2`，加入已验证的 `^0.2.1-rc.2`；修正此前未更新的皮肤验证版本字段。

**验证**

- `pnpm build` 成功；`pnpm test:styles` 检查实际 bundle 与源 CSS 一致，生成无需服务器的浏览器回归页面；Chromium 实跑 **200 项通过、0 项失败**，覆盖源／编译样式、注入顺序、深浅主题、自动配色、选中／禁用／hover、关闭皮肤与作用域边界。
- 认证访问现有 GUI 的隔离 Chromium 页面（不启动替代 Web 服务、不操作用户窗口）：任务页深色计算背景 `rgba(0, 0, 0, 0.6)`、浅色 `rgba(255, 255, 255, 0.6)`，列表根仍透明；PPT／Word／Excel 三入口在两种主题下计算背景一致，自动配色测试值也正确传递；页面无 JavaScript 异常，并截图核对。
- 桌面版当前没有开发构建监听：源码修改后需重新构建并刷新已有页面，不能保证免刷新热更新。没有修改壁纸选择或用户配置。

## 1.4.0 — 2026-10-22

**适配**：DSH Desktop `0.12.0`

**新增：自动配色（可选）**

- 壁纸选择面板新增「自动配色（从壁纸取色）」开关。开启后把当前壁纸缩到 32×32 求平均色，**按当前主题的文字色决定蒙版明暗**：深色主题（近白文字）给同色相的深蒙版，浅色主题（近黑文字）给同色相的浅蒙版（向对侧推 88%，保留 12% 原色调，保证仍与壁纸有关联而不撞色）。
- 方向必须由**文字色**决定，不能由壁纸亮度决定——第一版正是按壁纸亮度选向，深色主题遇上浅色壁纸时同时得到"浅蒙版 + 白字"，正文几乎读不出来。现在切换主题会重新推导（监听 `<body>` 上的 `data-ds-dark-theme`）。
- **与原有黑白蒙版互斥、完全可逆**：开关关闭时移除 `<body>` 上的内联 `--aw-veil-rgb`，样式表自带的白色（浅色主题）/ 黑色（深色主题）立刻接管；卸载插件时该属性一并清除。
- 为此把样式里 71 处硬编码蒙版色统一成 `rgb(var(--aw-veil-rgb) / a)`，默认值与历史版本逐一对应，**关闭时观感与 1.3.1 完全一致**。
- 实测（CDP）：开启后 `--aw-veil-rgb` 为 `27 24 25`、侧边栏计算背景 `rgba(27, 24, 25, 0.5)`；关闭后属性被移除、恢复 `rgba(0, 0, 0, 0.5)`。

**修复：Windows 标题栏亮条**

- DSH 0.12.0 在 Windows 上用 CSS 自绘 34px 标题栏：`[data-windows-titlebar] .frame:before`，填充色取 `--dsw-specific-sidebar-fill`。本皮肤为让侧边栏只叠一层蒙版把该 token 设成 `transparent`，于是那条也透明，露出 Electron 窗口底色 `#f8f8f6` —— 看起来像"没上色的原生标题栏"。
- 修法：单独给伪元素铺 `rgb(var(--aw-veil-rgb) / 0.75)`（hero 页 0.5，跟随侧边栏），并加 `z-index: 1`。原先 `::before` 层叠在子元素之下，左端会被 `sidebarCol` 的 0.75 盖住，形成与右端不同的接缝。
- 同时压平中心列 `border-radius: 16px 0 0 0`：该圆角把中心列自身背景切掉一角，而背景是透明的，缺口直通壁纸 —— 就是左上角那块粉色楔形亮斑。老版本 DSH 没有这个圆角。

**说明**

- 以上两处标题栏改动都限定在 `[data-windows-titlebar]`（DSH 只在 Windows 设置），macOS / Linux 布局不受影响。
- 排查过程中曾误判为"Electron 原生边框不可改"并短暂改过 `app.asar` 与 `harness/settings.yaml`，均已**完整回退**：asar 已按 SHA256 还原、快捷方式参数已清空。真正生效的只有本插件自身的 CSS。

## 1.3.1 — 2026-10-22

**适配**：DSH Desktop `0.12.0`

**修复**

- 补上**窗口标签栏**（`div._tabStrip_6nhg2_*`，约 38px 高）的蒙版。1.3.0 只修了它下面的会话 header 与工作台页，这一条仍是 `rgba(0, 0, 0, 0)`，于是会话标签和右上角 `— □ ×` 窗口按钮直接浮在壁纸上。
- 它为什么在 1.3.0 里漏掉：这条标签栏**不在网页常规布局内**，headless 截图根本不渲染它，只靠截图核对会形成盲区。这次改用 DOM 探测定位（`elementFromPoint` 落到 `div._tabStrip_…`），再用构造元素验证规则——`dark` 得 `rgba(0, 0, 0, 0.6)`、`light` 得 `rgba(255, 255, 255, 0.6)`、去掉皮肤标识后保持 `rgba(0, 0, 0, 0)`，确认作用域没有外溢。
- 该条没有语义属性，只能按哈希类名前缀 `[class*='_tabStrip_']` 选择；DSH 若改哈希前缀需同步更新。

## 1.3.0 — 2026-10-22

**适配**：DSH Desktop `0.12.0`（2026-10-16 升级；日志显示 Harness `dsh 0.1.7`）

**新增适配**

- **工作台页**（侧栏「工作台」，由 `dsh-desktop-workbenches` 提供）。这是 `0.12.0` 才有的新界面，不在会话外壳内，此前所有规则都覆盖不到。CDP 实测它同时存在两种毛病：页面根 `section.dshWb.dshWbMarket` 是 `rgba(0, 0, 0, 0)`（没蒙版），而顶部标题栏 `header.dshWbMarketHeader` 与卡片缩略图 `div.dshWbMedia` 却是实心 `rgb(53, 54, 56)`——这就是「有的没蒙版，有的不透明」的来源。修法是在页面根加一层与全站一致的蒙版，再把那两处实心灰改成透出根蒙版（缩略图保留极淡底色，未加载时仍是可辨的槽位）。
- **会话页顶部标签栏**。会话页中心列顶部有一个 40px 的 `header.wSkVaW_header`，承载「对话／轨迹／上下文／编排」标签；它自身不画背景，而按 phase 生效的蒙版都从正文才开始，于是标签直接压在壁纸上。用 `:has([data-phase='active'|'settling'])` 做门控后加蒙版——hero 页渲染的是同一个 `header`（`wSkVaW_headerBlank`，空白），必须保持通透，所以不能无条件覆盖。

**验收方式**（CDP 实机，非静态检查）

- 工作台：`pageRoot` 由 `rgba(0, 0, 0, 0)` → `rgba(0, 0, 0, 0.6)`；`titleStrip` 由 `rgb(53, 54, 56)` → `rgba(0, 0, 0, 0)`；`thumb` 由 `rgb(53, 54, 56)` → `rgba(255, 255, 255, 0.06)`；并截图肉眼核对。
- 会话页顶栏：构造六种情形逐一取值——`active`／`settling` 得 `rgba(0, 0, 0, 0.6)`，`hero`／`plain`／`hero_headerBlank` 保持 `rgba(0, 0, 0, 0)`，浅色主题 `active` 得 `rgba(255, 255, 255, 0.6)`。

**文档更正**

- 「Harness 内核」的查看路径已变：DSH Desktop `0.12.0` 把内核包收进了 `resources/app.asar`，`app.asar.unpacked/node_modules/@deepseek-ai/...` 这条旧路径不再存在；`engines.dsh`（`^0.1.7-rc.2`）经验证仍然匹配，皮肤正常加载。

## 1.2.0 — 2026-10-16

**适配**：DSH Desktop `0.10.0` / Harness `0.1.7-rc.2`

**新增适配**

- 技能中心（侧栏「技能中心」，由 `@linxin666/dsh-client-ui-skill-explorer` 提供）页面蒙版。它与插件管理页同因：打开时文档里**没有任何** `[data-phase]` 标记（CDP 实测 `phase: null`），于是全部 phase 作用域规则失效，页面根回落为 `rgba(0, 0, 0, 0)`，技能名称、描述、分组标题与 `SKILL.md` 路径直接压在壁纸上。
- 修复方式是在页面根加一层蒙版，选择器用插件**专为皮肤预留**的语义锚点 `[data-dsh-skill-explorer-view]`（与 `data-dsh-plugin="skill-explorer"` 并列，见其 `contracts/semantic-attrs-v1.md`），而不是哈希类名——重建后类名会变，锚点不会。页面根横跨整个中心列（实测 1320×1000），一层蒙版即可覆盖标签页、搜索行与所有技能卡片。
- 验收方式（CDP 实机，非仅静态检查）：修复前 `getComputedStyle(页面根).backgroundColor` 为 `rgba(0, 0, 0, 0)`，修复后为 `rgba(0, 0, 0, 0.6)`；浅/暗两分支分别取值 `rgba(255, 255, 255, 0.6)` 与 `rgba(0, 0, 0, 0.6)`；并截图肉眼核对通过。

## 1.1.1 — 2026-09-30

**适配**：DSH Desktop `0.10.0` / Harness `0.1.7-rc.2`

**修复**

- 任务面板（TodoPanel）、目标条（goal bar）、队列面板、智能体团队面板的蒙版恢复。这四个组件已从 `--dsw-specific-tip` 迁移到 `--dsw-specific-menu`（实测值 `#43454a73`，即 45% 灰加 40px 磨砂），而皮肤只覆盖了前者，导致它们不再受皮肤控制。
- 修复方式是在这四个面板上**局部**重指变量（`[data-testid='todo-panel']`、`[class*='lXshSW_root']`、`[class*='nLMEza_bar']`、`[class*='_7yHdaG_panel']`、`[class*='VoX2oq_panel']`），并把 `--dsw-menu-backdrop-filter` 设为 `none`。**不能全局改** `--dsw-specific-menu`：它另有 13 处消费者是真菜单／弹窗（模型选择、后台任务菜单、日程面板、HoverCard 等），必须保持不透明。

**新增**

- 引入版本管理：`package.json` 增加 `engines.dsh` 兼容性声明（DSH 内核的 `inferPluginRuntimeCompatibility` 会校验它，不匹配则跳过本插件）、`skin.json` 增加 `version` 与 `compatibility` 元数据、新增本更新日志、`README.md` 增加「兼容性与版本历史」章节。
- 皮肤版本号从占位的 `0.0.1` 规范为 `1.1.1`，并回溯标注历史版本（见上表）。

## 1.1.0 — 2026-09-28

**适配**：DSH Desktop `0.10.0` / Harness `0.1.7-rc.2`

**新增适配**

- 新会话（hero）页的 PPT 模式 chip 与模板面板蒙版。DSH 用 `.…_heroModeCluster button{background:transparent!important}` 清掉了整簇按钮底色，皮肤侧只能对**未选中态**用 `!important` 补蒙版（选中态保留 DSH 自己的 `#262626` 实心）。
- 侧栏「插件」入口打开的插件管理页面蒙版。该页面打开时文档里**没有任何** `[data-phase]` 标记，导致全部 phase 相关规则失效、中心列回落为透明。
- PPT「我的模板」对话框：它写的是 `background:var(--dsw-alias-bg-base,#fff)`，而该 token 被皮肤清成 `transparent`、回退值不生效；改用未被改动的 `--dsw-alias-bg-layer-2` 恢复不透明。

## 1.0.1 — 2026-09-16

**适配**：DSH Desktop `0.9.0`（内核版本当时未记录）

**修复**

- 适配 DSH 0.9.0 的前端改动，补回丢失的蒙版。

## 1.0.0 — 2026-08-14

**适配**：DSH Desktop `0.1.x`（当天连发 `0.1.2`～`0.1.5`；内核版本当时未记录）

**初始版本**

- 动漫壁纸全屏背景 + 主题自适应（亮/暗）黑白蒙版。
- 同期完成：侧栏与对话区蒙版、用户消息气泡、markdown 代码块与标题栏、目标卡片／todo 面板／队列、弹窗保持不透明、输入框蒙版、浮动壁纸选择器（内置壁纸 + 自定义图导入 + 持久化）。
