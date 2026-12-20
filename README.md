# dsh-sidebar-density

[![declauded](https://raw.githubusercontent.com/delip/declauded/main/declauded.svg)](https://github.com/delip/declauded)

**A lightweight sidebar UI for [DSH (DeepSeek Harness)](https://github.com/LUgABeEEE/dsh-main-workspace).** Five fold switches, three density presets and three width presets — one footer row plus a settings section, with no dependencies and no background service. **v0.1.1**

**轻量级侧栏 UI**：把 DSH 左侧栏被"外壳"吃掉的高度还给「工作区」，顺手给整套密度/宽度控制。没有依赖、没有常驻服务、没有构建步骤——一个 `lib/client.js` 加一张注入的样式表；装上是几行 CSS，卸载即完全还原。


> **兼容性（v0.1.7）**：`engines.dsh` 放宽到 `>=0.2.0-rc.1 <0.4.0-0`，并实际适配 DSH 0.3.0-rc.2 的侧栏结构：0.3 把 `nav.panelList` 收进 `scrollRegion > scrollArea`，新会话按钮包进 `newSessionRow`。`COLUMN` 锚点因此改为「`_root` 且含 `nav.panelList`（任意深度）」，新会话/品牌行/预设/宽度的选择器也同时覆盖 0.2.2 与 0.3 两种结构。已在 3081 灰度用真实 DSH 0.3.0-rc.2 页面验证：五个折叠开关、compact/comfortable 预设和 narrow/wide 宽度均生效。v0.1.5 修复宽度预设的右边缘溢出：DSH 0.3 给 `_root` 写了内联 `width: 280px`，只改 frame 的 `grid-template-columns` 不够；narrow 时 root 仍 280 会溢出到主区，wide 时又填不满。现在同时把 root 宽度设为 264/320（`!important`）。「导航」图标模式改用等宽网格（`display:grid; repeat(auto-fit, minmax(36px,1fr))`）：面板多时可折成两三行，并且每行铺满侧栏内容宽度，左右边缘与按钮对齐。底栏入口文案是「密度」/Density。v0.1.7 另外修正 HMR 场景：客户端模块热替换时旧 `<style>` 标签可能残留，若继续复用会让新 JS 配旧 CSS；现在每次 apply 都会重写样式表内容。

## 为什么叫轻量

| 轻量在哪 | 事实 |
| --- | --- |
| **零依赖** | `package.json` 没有 `dependencies`；运行时只用宿主已经提供的 `react` |
| **一个文件** | 全部视觉与控制都在 `lib/client.js`，无构建、无打包、无生成产物 |
| **无后台** | host 半是空实现：没有服务、没有路由、没有工具、没有配置 schema |
| **平时不动 DOM** | 只往 `<html>` 写几个 `data-dsd-*` 属性，宿主 React 树一概不碰 |
| **卸载即还原** | 删掉注入的 `<style>` 就是出厂样子；localStorage 记录可随时清 |

装一个功能齐全的侧栏面板通常意味着几百 KB 的运行时；这里全部加起来是一个文件，加载开销就是一张样式表。

## 问题

侧栏的高度是固定的几块拼出来的，只有 `sidebar.workspaces` 是 `flex:1`——它拿到的永远是**剩余**高度：

| 侧栏里的固定块 | 高度 | 来源 |
| --- | --- | --- |
| 品牌行 | 60 + 4px | ui-sidebar `.logoRow` |
| 新会话按钮 | 38 + 8 + 12px | ui-sidebar `.newSession` |
| 全局导航面板（每个已装插件一行） | 36px / 行，5 行 ≈ **204px** | ui-sidebar `nav.panelList` |
| 「工作区」标题行 | 36 + 4px | ui-workspace `.sectionHeader` |
| 底部：费用卡 + 导入会话 + 设置 | ≈ **190px** | dsh-cost-meter + 各插件 |

在 ~840px 的视口里，会话列表只剩 ≈200px ≈ **4.5 行**。装上越多面板型插件，列表越小。

## 这个插件做什么（v0.1.7）

### 入口（收纳，不占常驻高度）

| 入口 | 位置 | 内容 |
| --- | --- | --- |
| 侧栏底部「密度」按钮 | `sidebar.footer.action`，order -10（费用卡之前） | 点开弹出面板，全部控件都在里面 |
| 设置 →「侧栏密度」 | `settings.section`（order 40，General 之后） | 同一套控件的正式页面 |
| 入口条快捷按钮 | 侧栏底部同一行 | 导入 / 移动（与「密度」并排一行，见下） |

折叠成 56px 图标栏时，底部入口缩成图标仍然可点（面板不在此时展开）。
**默认全部关闭/标准**，状态按浏览器持久化（`localStorage`，v2；会自动迁移 v1 的两开关记录）。

### 五个折叠开关

| 开关 | 关 | 开 | 拿回 |
| --- | --- | --- | --- |
| **导航** | 竖排 N 行 | 横排一行图标，面板照样点得到 | 204 → ≈44px，省 **160px** |
| **账单** | 完整费用卡 | 只留首行（今日） | 96 → 34px，省 **62px** |
| **品牌行** | 60px | 32px（只留标志与折叠按钮） | 省 **28px** |
| **新会话** | 38px | 26px（只留图标） | 省 **12px** |
| **区标题** | 36px | 26px | 省 **10px** |

全部打开约还给会话列表 **270px ≈ 7 行**。

> **0.2.2 的置顶按钮**：DSH 0.2.2 给每个面板行加了「取消置顶」按钮。图标模式下它正好压在图标上，
> 点图标会变成取消置顶。v0.1.1 起图标模式隐藏这枚按钮（改为 36px 图标单元），取消置顶走该行的
> 「更多」菜单。

### 底部一行的三个入口

`dsh-chat-import` 的「导入会话」与 `dsh-mobile` 的「移动访问」原本各占 footer 一行。插件把这两枚原生
按钮隐藏，改在**自己的入口条里**排成一行：`密度 | 导入 | 移动`——高度只有一行（24px），顺序与文案都由
插件控制，不依赖其他插件怎么抢宽度。

| 入口 | 怎么打开 |
| --- | --- |
| 密度 | 打开 / 收起密度面板 |
| 导入 | 优先调原生右栏服务 `sidebarRight.openTab('chat-import')`（与它自己按钮同一条调用）；取不到服务时点回原按钮 |
| 移动 | 点 `dsh-mobile-control__trigger`，由它自己打开移动访问面板 |

两个原生按钮仍在 DOM 里、仍归各自插件所有：上游改名/换文案时隐藏规则**静默失效**（按钮回到 footer、
快捷入口自动消失），不会留下"点了没反应"的死按钮。设置页的「侧栏密度」分区里也保留这两个工具入口。

折叠成 56px 图标栏时只保留「密度」图标（三个文字按钮放不下）。

### 三档密度预设

| 预设 | 字号 | 行高 | 侧栏内边距 | 面板行 | 品牌行 | 新会话 |
| --- | --- | --- | --- | --- | --- | --- |
| 标准 | 14px | 沿用宿主 | 12px | 36px | 60px | 38px |
| **紧凑** | 13px | 18px | 10px | 30px | 48px | 32px |
| **舒适** | 15px | 沿用宿主 | 14px | 38px | 64px | 42px |

预设作用于侧栏整列（`root` + `sectionHeader`），折叠成 rail 时自动不施加，避免打乱 56px 图标栏；
右栏展开时预设只调右栏内容字号，不动它的布局。

### 三档侧栏宽度

| 宽度 | 值 | 说明 |
| --- | --- | --- |
| 自动 | 不动 | 宿主的拖拽宽度继续生效（默认） |
| 窄 | 264px | 宿主拖拽下限 |
| 宽 | 320px | 介于默认 280 与上限 420 之间 |

**取舍（必须知道）**：宿主把列宽写成 frame 的 inline `grid-template-columns`，官方 `ctx.layout`
只暴露 `toggleSidebar` / `selectPanel`，**没有设宽度的 API**。所以宽度预设只能覆盖那个 inline 值，且只在
三列都可预测时覆盖：**右栏无轨道**（`:has([data-sidebar-right-open])` 不成立）、**非折叠**、**非右栏全屏**。
一旦你拖动侧栏分隔条，插件会立即把宽度设回「自动」，把控制权交还宿主布局——不会抢你的拖拽。

## 怎么实现（以及为什么这样做）

- **不改宿主 DOM**：所有选项只是 `<html>` 上的 `data-dsd-*` 属性，视觉全部由一张注入的样式表承担。
  宿主 React 树不被编辑，重渲染撤销不了它，卸载也不会留残渣。
- **不用私有接口**：控件注册进官方、有文档的 `sidebar.footer.action` 与 `settings.section` 座位；
  样式靠属性 + 结构钩子限定作用域。
- **选择器能跨版本**：DSH 的类名是 CSS module 产物（`hHd-Xa_panelRow` = 构建哈希 + **本地名**），
  所以按本地名匹配（`[class*="panelRow"]`）。上游若改名，规则静默失效→侧栏回到原样，而不是坏掉。
  侧栏列锚点用 `:is([class*="_root"]:has(> nav[class*="panelList"]))`，同样不依赖哈希。
- **易撤**：删掉 `<style>` 即完全恢复；`dsh plugin remove` 撤得干干净净。

## 安装 / 卸载

```bash
# 1) 克隆到任意目录
git clone git@github.com:LUgABeEEE/dsh-sidebar-density.git

# 2) 装进 web profile（路径必须是绝对路径）
dsh plugin --profile web add "$(pwd)/dsh-sidebar-density"

# 重启 dsh-web 让组合生效。
# ⚠ 本机 SER8 实测：`systemctl restart dsh-web` 被 polkit 拦死
#   （Interactive authentication required；CanStart/CanStop=yes 只是单元属性）。
#   现行做法是 kill 主进程，由 Restart=always 接管：
kill "$(systemctl show -p MainPID --value dsh-web)"

# 只停用，不卸载：在 profile 的 cordis.patch.yml 里加
#   - id: sidebar-density
#     disabled: true
# 然后同样重启

# 卸载
dsh plugin --profile web remove dsh-sidebar-density
```

> 客户端半改动（`lib/client.js`）没有 HMR 时**必须重启**才到浏览器；页面刷新不足以换掉服务端缓存的 bundle。

## 自测

```bash
npm run verify     # node --check + node --test
```

测试用最小化的 `window` / `document` / `react` 假件挂起控件，验证：模块自注册、两个座位各注册一次、
样式只装一次、默认不动任何属性、五个开关独立翻转并持久化、预设与宽度写属性、v1 迁移、非法存档回落、
设置页渲染同一套控件、拖拽 handle 让位、dispose 后样式与全部属性清空。
**真实 CSS 层叠、`:has()` 匹配与布局不在单测范围内**——那部分以运行中的 GUI 截图与实测高度为准。

## 上手验收（刷新页面后逐条看）

1. 侧栏底部出现「密度」按钮，点开有预设/宽度/五个开关。
2. 点「紧凑」→ 字号、面板行、品牌行一起收紧；会话列表多出几行。
3. 打开「导航」→ 面板导航变一行图标；**点任意图标能进对应面板**（不会变成取消置顶）。
4. 点「窄」→ 侧栏变 264px；**拖一下分隔条** → 恢复自动宽度，设置里的宽度回到「自动」。
5. 把侧栏收成图标栏 → 「密度」按钮变成可点图标。
6. 打开右栏 → 侧栏宽度预设不与你抢布局；右栏字号跟随预设。
7. 设置页里出现「侧栏密度」分区，控件与弹出面板一致。
8. 点「恢复默认」→ 界面回到出厂样子（记录仍留在 localStorage，刷新不丢）。
9. 底部只剩「费用卡 + 一排按钮」；按钮行从左到右是「密度 / 导入 / 移动」，导入会话与移动访问不再各占一行。
10. 点「导入」→ 右栏导入 tab 打开；点「移动」→ 移动访问面板打开。
