[English](README.md) | **简体中文**

# PaletteKit for Flutter（命令面板 / ⌘K 套件）

> ### 🎮 [在线交互试玩 →](https://stephencolor.github.io/flutter-ai-starter-kit/)
>
> 这一系列套件的可点击 HTML 演示：流式 Markdown 对话、一次完整语音回合、一块看板，十款套件一页看完。不用安装、不用注册。

**一个把边界情况处理正确的命令面板：排序可预期、结果不会串、键盘导航不会和输入框打架。**

<p align="center">
  <img src="showcase/screens-overview.png" alt="九屏总览：笔记首页、带最近的命令面板、模糊搜索、标签筛选、空结果、深色主题、320dp × 3.0 倍字号、命令执行中与异步加载" width="880">
</p>

本仓库是公开展示页；源码为商业包，在
[Gumroad 出售 — $1.90](https://stephencolor.gumroad.com/l/flutter-palette-kit?utm_source=github&utm_medium=repo&utm_campaign=flutter-palette-kit)，
也可在 [Codester](https://www.codester.com/items/78139/palettekit-flutter-command-palette) 购买。仓库内不含任何 `.dart` 源码。

---

## 它解决的三个问题

**1. 排序没人猜得透。** 短命令排在长笔记后面，只因为查询命中了正文第三行的子串。PaletteKit 对标题、别名、副标题和标签按明确权重打分：完全匹配、前缀、词首、驼峰、缩写都排在零散子序列之上，并高亮命中的字符，排序结果一眼可解释。

**2. 结果会串。** 异步搜索 800 毫秒后才返回，用户已经又敲了三个字母，旧结果盖在新结果上。每个查询都做防抖并带代际标记，用户已经离开的查询结果会被丢弃；provider 报错时可重试，本地结果继续留在屏幕上。

**3. 导航和输入框抢键。** 上下键移动的是光标而不是选中行，选中行滚出视野，Esc 关错东西。面板把键盘处理装在输入框之上，自动跳过禁用项、保持高亮可见，并把焦点限制在浮层内。

<p align="center">
  <img src="showcase/screen-3-query.png" width="270" alt="模糊搜索：命中字符高亮，并合并异步归档结果">
  <img src="showcase/screen-4-tag-filter.png" width="270" alt="标签分面筛选">
  <img src="showcase/screen-6-dark.png" width="270" alt="深色模式下的命令面板">
</p>

## 包含内容

- `showPalette()`：带焦点陷阱的 Ctrl/Cmd+K 浮层；`PalettePanel` 可嵌入页面、底部弹层或 Stack。
- `PaletteItem` 注册表：分组、副标题、别名、标签、快捷键提示、图标、启用/危险态、`keepOpen`、`run`、`payload`。
- 纯 Dart 模糊匹配（前缀 / 词首 / 驼峰 / 缩写 / 子序列）+ 高亮区间 + 跨字段多词匹配。
- 查询语法：自由文本、引号短语、`tag:finance` 与 `#finance`。
- 分组结果与计数、标签分面、按 id 去重、禁用项排最后且键盘跳过。
- 防抖异步 provider：过期结果丢弃、部分失败、可重试。
- `PaletteUsageStore` 最近使用，频次与时间加权有上限。
- `PaletteThemeData` 深浅主题扩展；`PaletteShortcuts` 在硬件键盘层绑定快捷键。
- *Lumen* 笔记演示 App、194 项单元/控制器/Widget 测试、`flutter analyze` 零问题。

## 截图

| | |
| --- | --- |
| ![首页](showcase/screen-1-home.png) | ![最近使用](showcase/screen-2-palette-recent.png) |
| ![空结果](showcase/screen-5-no-results.png) | ![命令执行中](showcase/screen-8-running.png) |
| ![异步加载](showcase/screen-9-loading.png) | ![320dp 3.0 倍字号](showcase/screen-7-narrow-320.png) |

## 包结构

```
lib/
  src/core/        纯 Dart：查询解析、模糊匹配、排序、使用记录
  src/model/       PaletteItem 与执行结果
  src/controller/  PaletteController（ChangeNotifier）
  src/theme/       PaletteThemeData（ThemeExtension）
  src/widgets/     面板、行、高亮、键盘绑定、浮层路由
  src/demo/        Lumen 笔记演示
test/              18 个文件、194 项测试
```

搜索核心只依赖 `dart:core`，可以脱离 widget 树单测；widget 层不会重复实现排序。

## 环境要求

Flutter 3.35 或更新（在 3.50.0 上验证）、Dart 3.9 或更新、零第三方依赖。包内不含 `android/` 或 `ios/` 目录，下载包内 README 有两步安装说明。

## 授权

商业授权：可在无限个应用中使用源码、修改、闭源发布；不得转售或公开源码本身。详见 [`LICENSE-COMMERCIAL.md`](LICENSE-COMMERCIAL.md)。

## 已验证测试与已修 Bug 日志

- **测试套件 —— 194 项测试：通过 194、跳过 0、失败 0。** `flutter analyze`：无问题（Flutter 3.50.0 / Dart 3.14.0 实测）。
- **测试全绿之后才抓出并修掉的真 Bug：1 个** —— 异步竞态 · 搜索。
- **Bug 日志摘录（据审计记录译出）：**

> removeTag / clearTags 改写了查询文本，却从未重新触发异步 provider，于是旧查询拉回的结果继续留在新查询的界面上。

以上数字与公开的 [2026 归档站](https://stephencolor.github.io/ios-flutter-2026-archive/) 一致：十款 Flutter 套件合计 1,731 项测试、20 个真 Bug（2026 年 12 月审计）。

## 已知局限 / 不在范围内

- **本仓库是展示页，不是商品本身。** 这里只有 README、授权与截图；完整源码（`lib/`、18 个测试文件、194 项测试）在付费压缩包里。本仓没有任何 `.dart` 文件。
- **技术栈与要求：** Flutter 3.35+（Flutter 3.50.0 / Dart 3.14.0 实测），Dart 3.9+；零第三方依赖，搜索核心只 import `dart:core`。
- **最近使用记录是接口。** `PaletteUsageStore` 自带内存实现；要持久化就用你自己的存储（`shared_preferences`、文件等）实现它。
- **演示（*Lumen*）是本地运行：** 笔记、归档搜索与同步命令都是模拟 —— 没有网络请求、没有密钥、没有账号。把 `providers` 换成你的 API、`PaletteUsageStore` 换成你的存储、`run` 处理器换成你的导航与命令即可。
- **异步 provider 由你提供。** 套件负责防抖、携带 generation 令牌并丢弃用户已经离开的查询的迟到结果；provider 失败时显示可重试的错误，本地结果仍留在屏幕上。
- **包内不含 `android/` 与 `ios/` 目录**；下载包内的 README 说明了两步安装法。

## 购买前须知（FAQ）

**压缩包里有什么？买之前能先试用吗？**
Gumroad 压缩包里是完整源码（`lib/`）、194 项测试（18 个文件）、截图、中英文 README、`CHANGELOG.md` 与商业授权。买前可以先[点开在线演示](https://stephencolor.github.io/flutter-ai-starter-kit/)：同系列演示页，HTML 版，无需安装。

**拿到的是什么授权？能用在客户项目里吗？**
商业授权，一次买断：可用于不限数量的个人、客户与商业应用；可修改、可闭源发布，不得转售或公开源码。完整条款见 `LICENSE-COMMERCIAL.md`。

**退款、支付方式和全家桶怎么算？**
30 天退款保证 —— 回复 Gumroad 收据即可退款。Gumroad 结账目前仅支持银行卡付款，结账页不提供 PayPal。也可以看 [Flutter Production Suite 全家桶](https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-palette-kit)：十款一起 **$14.90**（单买合计 $19.00）。

---

## Flutter Production Suite 全家桶

十款零依赖 Flutter 套件，合计 1,731 项测试。本仓是其中之一——[10-in-1 全家桶](https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-palette-kit) 一次拿到全部十款，**$14.90**，逐款单买则要 $19.00。

<p align="center">
  <a href="https://stephencolor.gumroad.com/l/flutter-production-suite?utm_source=github&utm_medium=repo&utm_campaign=flutter-palette-kit">
    <img src="showcase/series-cover-1280x720.png" alt="Flutter Production Suite 十款套件" width="880">
  </a>
</p>

| # | 套件 | 它解决什么 |
|---|------|-----------|
| 01 | [AI Starter Kit](https://github.com/StephenColor/flutter-ai-starter-kit) | 流式 AI 对话 + 订阅付费墙 |
| 02 | [VoiceMode Kit](https://github.com/StephenColor/flutter-voice-mode-kit) | 全屏语音助手：波形、聆听与打断 |
| 03 | [StreamKit](https://github.com/StephenColor/flutter-streaming-markdown-kit) | 流式 Markdown 聊天界面：代码块与工具调用卡片 |
| 04 | [PaywallFlow Kit](https://github.com/StephenColor/flutter-paywall-flow-kit) | 六套付费墙与试用漏斗，共用一套购买状态机 |
| 05 | [SyncSpool Kit](https://github.com/StephenColor/flutter-syncspool-kit) | 离线优先同步队列与同步状态 UI |
| 06 | [FirstRun Kit](https://github.com/StephenColor/flutter-firstrun-kit) | 首启引导、权限预热与聚光灯导览 |
| 07 | [FormCraft Kit](https://github.com/StephenColor/flutter-formcraft-kit) | 多步向导表单：异步校验、分支与草稿续填 |
| 08 | **PaletteKit**（本套件） | 命令面板：模糊搜索、排序与标签分面 |
| 09 | [SlotForge Kit](https://github.com/StephenColor/flutter-slotforge-kit) | 预约时段、日程与跨时区墙钟时间 |
| 10 | [BoardForge Kit](https://github.com/StephenColor/flutter-boardforge-kit) | 看板引擎：分数排序键、WIP 上限、批量撤销 |

每个仓库的授权一致：可用于任意数量的 App、可修改、可闭源发布。购买全家桶拿到的是同样的十个包，
外加一份总览 README 和一个列明每款版本与测试数的清单。
