# 阅读 (Legado)

[![icon_android](https://github.com/gedoor/gedoor.github.io/blob/master/static/img/legado/icon_android.png)](https://play.google.com/store/apps/details?id=io.legado.play.release)

<div align="center">
**一款免费的 Android 平台开源小说阅读器。**

[应用下载](#获取应用) · [从源码构建](#从源码构建) · [项目结构](#项目结构) · [核心机制](#核心机制) · [内置帮助](#内置帮助文档) · [贡献指南](CONTRIBUTING.md) · [编码规范](CODING_STANDARDS.md)

</div>

---

## 目录

- [项目简介](#项目简介)
- [获取应用](#获取应用)
- [主要功能](#主要功能)
- [从源码构建](#从源码构建)
- [项目结构](#项目结构)
- [核心机制](#核心机制)
- [内置帮助文档](#内置帮助文档)
- [Web 端与前端开发](#web-端与前端开发)
- [对外接口](#对外接口)
- [测试](#测试)
- [构建变体与发布](#构建变体与发布)
- [CI 工作流](#ci-工作流)
- [开发者须知](#开发者须知)
- [参与贡献](#参与贡献)
- [许可证与法律声明](#许可证与法律声明)
- [赞助](#赞助)
- [鸣谢](#鸣谢)

---

## 项目简介

「阅读」是一个**纯本地**的 Android 小说阅读器。它的核心能力不是内置书库，而是提供一套
**书源规则引擎**：用户导入书源后，应用按规则解析网络站点，完成搜索、发现、目录与正文抓取，
并提供一套完整的阅读、朗读、漫画、备份同步体验。

因此本项目有两个显著特点：

1. **能力来自规则，不来自内置内容。** 规则可以用 JavaScript 编写，也可以用 XPath、JSONPath、
   正则等声明式语法；脚本运行在应用内置的 Rhino 兼容 JS 引擎中。
2. **数据留在用户手里。** 应用没有云端后端，备份与同步走用户自己的 WebDAV；对外只暴露可选的
   局域网 HTTP / WebSocket / MCP 服务。

技术栈概览：

| 项 | 说明 |
| --- | --- |
| 语言 | Kotlin（`modules/book` 为 vendored Java） |
| 构建 | Gradle 8.14.4 / AGP 8.13.2 / Kotlin 2.4.20 / JDK 21 |
| 目标平台 | Android，`minSdk 23` / `targetSdk 36` / `compileSdk 36` |
| UI | ViewBinding + Preference 框架 + 自研 Widget 库（无 Compose） |
| 数据 | Room（KSP），当前 schema 版本 **113** |
| 网络 | OkHttp + Cronet 152（可选启用） |
| JS 引擎 | `org.htmlunit:htmlunit-core-js:5.3.0-legado.4`（Rhino 兼容层，本地 Maven 仓） |
| Web 前端 | Vue 3 + Vite + Element Plus + Pinia，**不是** Gradle 子模块 |
| 服务端 | 内置 NanoHTTPD（Web/WS）+ Ktor CIO（MCP） |

> ⚠️ 本仓库中 `app/src/main/java/io/legado/app/**/README.md` 等各包说明文件是**过时的目录索引**，
> 不是约定文档。遇到冲突时以代码、Gradle 脚本和 `.github/workflows/` 为准。

---

## 获取应用

| 渠道 | 链接 |
| --- | --- |
| Google Play | [io.legado.play.release](https://play.google.com/store/apps/details?id=io.legado.play.release) |
| GitHub 正式版 | [Releases](https://github.com/LegadoTeam/legado/releases) |
| GitHub 测试版 | [Beta Releases](https://github.com/LegadoTeam/legado/releases/beta) |
| 常见问题 | [Wiki](https://github.com/LegadoTeam/legado/wiki) |

应用支持安装多个包名以共存（`release` / `releaseA` / `debug`），见
[构建变体与发布](#构建变体与发布)。

---

## 主要功能

功能分组的命名与项目 Issue / PR 模板中的「涉及模块」保持一致。

### 阅读文本与翻页

- 多格式本地书导入：TXT、EPUB、PDF（纯图片形式）、UMD、MOBI。
- 排版：字体、字号、行距、段距、上下左右边距、页面背景、护眼色、墨水屏优化。
- **段落阅读模式**：按完整段落排版，支持独立图片焦点、阅读位置恢复，并与系统朗读 /
  HTTP 朗读对齐（跟随朗读高亮、跨章预取、回到朗读位置）。
- 沉浸式 / 护眼 / 夜间模式、翻页动画、手势与按键翻页、滚动模式。
- 全文搜索（**仅搜索本地缓存与本地文件**，不支持在线内容）。
- 选中菜单：复制、朗读、分享、查字典、加入书签、高亮。
- 高亮：多套高亮样式、规则匹配器、按规则自动高亮。
- 界面定制：底部栏皮肤、底栏按钮分配、界面主题（浅色/深色/跟随系统）。

### 漫画阅读

- 条漫（Webtoon）连续滚动；横排漫画支持**从右往左**阅读（`manga_right_to_left`）。
- 色彩滤镜：灰度、报纸（Epaper）、自定义色彩过滤。
- 页脚设置：页码、进度等。

### 朗读与音频

- 两种朗读引擎：**TTS 朗读**（系统/引擎）与 **HTTP 在线朗读**（自定义 URL 规则）。
- 语速 `speakSpeed` 可调（5–50），HTTP 朗读支持预取下一章开头最多 10 个可朗读条目。
- 音频缓存服务，下载取消与失败清理，避免复用空文件。
- 支持章节内、跨章节朗读，朗读高亮跟随阅读位置。

### 书架与书籍管理

- 分组管理、拖拽排序、批量操作、封面自定义（字体、配色、样式）。
- 阅读进度、书签、章评/段评。
- 缓存管理：正文缓存、章节下载状态、批量正文下载。
- 换源：同一本书在不同书源之间切换，保留进度与记录。

### 书源与规则解析

- 书源 / 订阅源管理：新建、本地导入、网络导入、二维码导入、分享、导出、分组、置顶置底。
- **书源校验**：搜索、发现、目录、正文逐项校验，可识别「搜索为空 / 发现为空 / 目录为空 /
  正文为空 / 校验超时 / JS 执行错误」等失效原因；校验搜索优先使用书源自带的校验关键词。
- 规则支持四种执行方式：无标志（JS）、`@XPath:`、`@Json:`、`:`（正则）。
- **登录 UI**：v1（`login` 函数）与 v2（`loginUi(state)` / `loginAction(action, state, form)`）。
- **JavaScript 单文件书源**：一个 `.js` 文件即可描述完整书源，支持 `config` / `search` /
  `getChapters` / `getContent` / `getContentBatch` / `getReviewSummary` / `getReviewDetail`。
- 替换规则（净化）、字典规则、TXT 目录规则、RSS 订阅源规则。
- 自动任务：五段 Cron 定时执行脚本，支持刷新目录、缓存、通知等动作。

### Web 服务与前端

- 手机端开启「Web 服务」后，同一局域网内的电脑/手机可访问：
  - 书架、阅读、章节窗口；
  - 书源编辑、订阅源编辑；
  - 段评（Review）查看。
- WebSocket 提供搜索、书源调试、订阅源调试的实时通道。
- 内置 **MCP 服务**（Streamable HTTP），供 MCP 客户端管理书源、调试、查看日志与 Cookie。

### 备份、同步与数据

- 本地备份 / 恢复（含书源、规则、书架、设置、阅读记录、书签等）。
- WebDAV 备份：**同一天覆盖，不同日期不覆盖**，退出应用自动备份，可配置保留份数。
- WebDAV 书籍同步：本地书籍自动上传到 `legado/books`，配合「恢复缺失的本地书」实现多设备阅读。
- 跨设备阅读记录与书签同步。
- 导入 / 导出书源、规则、书籍，支持口令分享与口令导入策略。

### 构建、安装与更新

- 正式版与测试版自动更新（`app/src/main/assets/updateLog.md` 驱动）。
- 多包名共存安装。

---

## 从源码构建

### 环境要求

| 依赖 | 版本 |
| --- | --- |
| JDK | **21**（`jvmToolchain` 与 `compileOptions` 均锁定 21） |
| Android SDK | compileSdk **36**、build-tools 36 |
| Gradle | 随 wrapper **8.14.4**，无需本地安装 |
| Node.js / pnpm | **仅在开发 Web 前端时需要**：Node ≥ 20、pnpm ≥ 9 |

配置 SDK 路径（二选一）：

```properties
# local.properties
sdk.dir=D:\\Utils\\Android\\SDK
```

或设置环境变量 `ANDROID_HOME`。

> `local.properties` 已被 `.gitignore` 忽略，不要提交。

### 常用命令

Windows 使用 `gradlew.bat`，Linux / macOS 使用 `./gradlew`。

```bash
# 单元测试（CI 跑的就是这个任务）
gradlew :app:testAppReleaseUnitTest
# 只跑一个测试类 / 一个测试方法
gradlew :app:testAppReleaseUnitTest --tests "io.legado.app.help.SourceLockTest"

# 构建
gradlew :app:assembleAppDebug            # 调试包 applicationId com.legado.app.debug
gradlew :app:assembleAppRelease          # 正式包 applicationId com.legado.app.release
gradlew :app:assembleAppRelease -ParmOnly=true   # 仅 arm64-v8a + armeabi-v7a

# 仪器测试（需要已连接的设备或模拟器）
gradlew :app:assembleAppDebugAndroidTest
gradlew :app:connectedAppDebugAndroidTest
gradlew :app:connectedAppDebugAndroidTest \
  -Pandroid.testInstrumentationRunnerArguments.class=io.legado.app.ui.book.read.ContentEditSearchTest
```

> 仓库**没有** ktlint / detekt / spotless。Android Lint 已配置
> （`checkDependencies = true`，并禁用 `MissingTranslation`），但 CI **不运行** Lint。
> 详见 [编码规范](CODING_STANDARDS.md)。

### 签名

签名配置是**可选的**，由 `gradle.properties` 中的属性驱动；属性不存在时 release 包不带签名。

```properties
RELEASE_STORE_FILE=./key.jks
RELEASE_STORE_PASSWORD=***
RELEASE_KEY_ALIAS=***
RELEASE_KEY_PASSWORD=***
```

### 版本号是自动计算的

`app/build.gradle` 在构建时推导版本，**不要手工改**：

- `versionName` = `3.<yyMMddHH>`（GMT+8 时区）；
- `versionCode` = `37540 + <自 9639f027 起的非合并提交数>`。

因此**提交 commit 本身就会改变版本号**，这也是仓库要求提交信息遵循规范的原因之一。

---

## 项目结构

```
legado/
├── app/                          # 唯一的应用模块（namespace io.legado.app）
│   ├── build.gradle              # 变体、Room、签名、依赖、Cronet 接入
│   ├── download.gradle           # 下载 Cronet jar / so，生成 cronet.json
│   ├── cronet-loader.gradle      # 用 ASM 改写 Cronet 加载逻辑（版本锁定）
│   ├── proguard-rules.pro        # R8 保留规则
│   ├── cronet-proguard-rules.pro
│   ├── schemas/                  # Room 导出的 schema JSON（1..113，已入库）
│   ├── cronetlib/                # 官方 Cronet jar（已入库，逐字节锁定）
│   └── src/
│       ├── main/
│       │   ├── java/io/legado/app/
│       │   │   ├── api/          # 提供给外部的接口：HTTP 控制器 + ContentProvider
│       │   │   ├── base/         # 基类：BaseActivity / BaseFragment / BaseViewModel / BaseService
│       │   │   ├── constant/     # 常量：AppConst / PreferKey / AppPattern / EventBus
│       │   │   ├── data/         # 存储数据用：dao 数据操作 + entities 数据模型
│       │   │   ├── exception/    # 错误类型
│       │   │   ├── help/         # 放置一些帮助类：JS 扩展、HTTP、协程、存储、备份、配置…
│       │   │   ├── lib/          # 放置一些 copy 过来的库 + 自研控件（dialogs / prefs / webdav / cronet…）
│       │   │   ├── model/        # 放置一些模块类：规则解析、网络取书、本地书解析、朗读、缓存…
│       │   │   ├── receiver/     # 广播侦听
│       │   │   ├── service/      # android 服务：朗读、缓存、Web、MCP、视频播放、自动任务…
│       │   │   ├── ui/           # 界面：activities / fragments / widget
│       │   │   ├── utils/        # 辅助类：约 80 个扩展文件，等同本项目的标准库
│       │   │   └── web/          # web 服务：HttpServer / WebSocketServer / MCP
│       │   ├── assets/
│       │   │   ├── web/          # 部署到设备上的静态站点（help/ + vue/ 构建产物）
│       │   │   └── updateLog.md  # 用户可见的更新日志
│       │   └── ...
│       ├── test/                 # JVM 单元测试（JUnit4 + Mockito）
│       ├── androidTest/          # 仪器测试 + 固件（EPUB/PDF/SVG/JSON）
│       └── cronetRuntime/        # Cronet 运行时回归专用 source set
├── modules/
│   ├── book/                     # vendored Java 移植版 epublib / umdlib（namespace me.ag2s）
│   ├── rhino/                    # Rhino / htmlunit-core-js 绑定（namespace com.script）
│   └── web/                      # Vue 3 Web 端（独立 pnpm 项目，不在 settings.gradle 中）
├── third_party/maven/            # 本地 Maven 仓（htmlunit-core-js fork）
├── gradle/libs.versions.toml     # 版本目录（含多条「不要更新版本」的约束）
├── api.md                        # 对外 HTTP / ContentProvider / MCP 接口文档
└── .github/workflows/            # CI
```

### 各层职责

- **`base/`（基类）** — `BaseActivity<VB : ViewBinding>` 负责主题、状态栏、返回手势与背景图；
  `BaseViewModel` 提供 `execute {}` / `executeLazy {}`；`base/adapter/` 是自研 RecyclerView 适配器。
- **`data/`（存储数据用）** — `dao/` 为 DAO 接口，`entities/` 为 Room 实体，
  `entities/rule/` 为规则 DTO（`BookInfoRule` / `ContentRule` / `ExploreRule` / `SearchRule`…）。
  数据库类在 `data/AppDatabase.kt`，迁移在 `data/DatabaseMigrations.kt`。
- **`help/`（放置一些帮助类）** — 跨切面实现：`JsExtensions.kt` 是暴露给书源脚本的 JS API；
  `http/` 是 OkHttp / Cookie / Cronet / 后台 WebView；`coroutine/` 是链式协程封装；
  `storage/` 是备份与恢复；`crypto/` 是加密辅助。
- **`lib/`（放置一些 copy 过来的库）** — `dialogs/`（自研弹窗 DSL）、`prefs/`（自研 Preference 控件）、
  `webdav/`、`cronet/`、`icu4j/`、`mobi/`、`aliyun/`。
- **`model/`（放置一些模块类）** — `analyzeRule/` 规则解析、`webBook/` 网络取书、
  `localBook/` 本地书解析、`jsSource/` 单文件 JS 书源、`rss/`、`login/`、`remote/`。
- **`ui/`** — Activity / Fragment / 自研 Widget 库；`ui/widget/` 是可直接复用的控件集合。
- **`utils/`（辅助类）** — 约 80 个扩展文件（协程、View、Flow、Dialog、字符串、文件…），
  是全项目的事实标准库。

### 依赖注入

**没有 DI 框架**（无 Hilt / Koin / Dagger）。全部是手动装配的全局单例：

| 单例 | 位置 |
| --- | --- |
| `appCtx`（Application Context） | Splitties `splitties.init.appCtx` |
| `appDb`（Room） | `data/AppDatabase.kt` 顶层 `val appDb by lazy` |
| `okHttpClient` / `okHttpClientManga` | `help/http/HttpHelper.kt` |
| `defaultSharedPreferences` | `utils/ContextExtensions.kt` |
| 事件总线 | LiveEventBus（`App.kt` 中配置） |

---

## 核心机制

### 书源规则引擎

入口是 `model/analyzeRule/AnalyzeRule.kt`，由 `RuleAnalyzer.kt` 拆分规则串，再分派给各执行器：

| 规则标志 | 执行器 | 说明 |
| --- | --- | --- |
| 无标志 | JS | 默认按 JavaScript 执行 |
| `@XPath:` | `AnalyzeByXPath` | 以 `//` 开头时可省略标志 |
| `@Json:` | `AnalyzeByJSonPath` | 以 `$.` 开头时可省略标志 |
| `:` | `AnalyzeByRegex` | 正则，**标志不可省略**，仅用于书籍列表与目录列表 |

规则分隔符：`@@`（可省略）、`##`、`&&` 等。完整语法见内置帮助
[`ruleHelp.md`](app/src/main/assets/web/help/md/ruleHelp.md)。

### JS 运行时

- 引擎：`modules/rhino`（namespace `com.script`），底层是
  `org.htmlunit:htmlunit-core-js:5.3.0-legado.4`（Rhino 兼容层，从 `third_party/maven` 本地仓解析）。
- **所有脚本必须经由 `RhinoScriptEngine`**（`eval` / `evalSuspend` / `compile`），
  它负责 `RhinoClassShutter` 屏蔽与 `allowScriptRun` 开关；不要直接使用 Rhino 的 `Context`。
- 注入语法：`@js`、`<js>`、`{{}}`。
- 脚本可见变量：`java`、`baseUrl`、`result`、`book`、`chapter`、`source`、`cookie`、`cache`、
  `title`、`src`、`nextChapterUrl`、`isFromBookInfo`、`rssArticle`。
- **Java String 包装边界（重要坑）**：`book.bookUrl`、`chapter.title`、Jsoup `.text()`、
  `java.ajax()` 返回的是 Java `String` 包装对象 —— `typeof` 为 `"object"`、`.length` 是函数、
  空 Java 串为真值、`===` 为 false、`split("/")` 会丢掉尾部空串。需要 JS 语义时先 `String(...)` 归一化。
- Rhino 无法向 Java 方法传 `null` 或 Kotlin 枚举，因此加密类 API 提供了
  `ByteArray` / `String` 与 `usePublicKey: Boolean?` 的重载（见 `help/crypto/README.md`）。
- 完整变量与函数表见 [`jsHelp.md`](app/src/main/assets/web/help/md/jsHelp.md)。

### 内置 Web / MCP 服务

| 服务 | 实现 | 端口 | 启动 |
| --- | --- | --- | --- |
| HTTP API | `web/HttpServer.kt`（NanoHTTPD） | `PreferKey.webPort`，默认 **1122** | `service/WebService.kt` |
| WebSocket | `web/WebSocketServer.kt` | HTTP 端口 **+1** | 同上 |
| MCP | `web/mcp/McpApplication.kt`（Ktor CIO），路径 `/mcp` | `AppConfig.mcpPort`，默认 **1236** | `service/McpService.kt` |

- **访问令牌保护默认开启**：书源写入、搜索、调试、HTTP 日志与 MCP 接口需要
  `X-Legado-Token` 请求头；WebSocket 在 Upgrade 握手中使用
  `Sec-WebSocket-Protocol: legado, legado.token.<令牌 base64url>`。
- 静态页面从 Android assets 的 `web/` 读取（`web/utils/AssetsWeb.kt`），
  因此**设备上跑的是 `app/src/main/assets/web/`，不是 `modules/web/`**。
- HTTP 接口的完整清单见 [`api.md`](api.md)。

### 数据与迁移

Room 数据库当前版本 **113**，`exportSchema = true`，schema JSON 保存在 `app/schemas/` 并入库。
改动实体必须同时完成三件事：

1. 提升 `@Database(version = ...)`；
2. 在 `AppDatabase.kt` 补 `AutoMigration(from, to)`，或在 `DatabaseMigrations.kt` 写手写
   `Migration`（并注册进该文件的 `migrations` 数组）；
3. 提交新的 `app/schemas/io.legado.app.data.AppDatabase/<version>.json`。

`fallbackToDestructiveMigrationFrom(false, 1..9)` 意味着 **v9 及更早的数据库会被清空**。

---

## 内置帮助文档

应用的帮助系统是一组**按文件名路由**的 Markdown，存放于
`app/src/main/assets/web/help/md/`（共 18 篇），通过三条路径暴露：

1. **原生 App**：`utils/ActivityExtensions.kt` 的 `showHelp(fileName)` 读取对应资产并以
   Markdown 模式弹窗展示，目录由标题自动生成；
2. **网页查看器**：`app/src/main/assets/web/help/index.html`，通过
   `/help/md/<文件名>.md` 拉取并渲染；
3. **MCP 客户端**：以只读 resource 暴露，URI 形如 `legado://help/jsHelp`。

| 文件 | 内容 |
| --- | --- |
| `appHelp.md` | 新手与普通用户 FAQ：书源导入、备份恢复、本地/WebDav 书籍、替换净化、阅读界面 |
| `ruleHelp.md` | 书源规则总纲（规则标志、登录 UI、请求头、代理、URL 参数、回调事件、图片链接 JSON） |
| `jsHelp.md` | JS 变量与函数总表（1072 行），单文件 JS 书源规范也在这里 |
| `rssRuleHelp.md` | 订阅源规则、`nextContentUrl`、预注入 JS 与 `*Await` 系列 |
| `regexHelp.md` | 正则入门与常用样例 |
| `xpathHelp.md` | XPath 详解（13 种轴、函数列表） |
| `debugHelp.md` | 书源调试输入格式（`++` 目录页前缀、`--` 正文页前缀等） |
| `readMenuHelp.md` | 阅读界面菜单、排版与其它设置清单 |
| `SourceMBookHelp.md` | 书源管理界面与校验结果解读 |
| `SourceMRssHelp.md` | 订阅源管理界面 |
| `replaceRuleHelp.md` | 替换（净化）管理界面 |
| `dictRuleHelp.md` | 字典规则（`urlRule` / `showRule`） |
| `txtTocRuleHelp.md` | TXT 目录正则、导入默认规则、拆分超长章节 |
| `httpTTSHelp.md` | HTTP 在线朗读规则（`speakText` / `speakSpeed`） |
| `autoTaskHelp.md` | 自动任务：五段 Cron、脚本动作、通知与缓存策略 |
| `webDavHelp.md` | WebDAV 备份（覆盖规则、自动备份） |
| `webDavBookHelp.md` | WebDAV 书籍同步与跨设备阅读进度 |
| `ExtensionContentType.md` | 扩展名与 MIME 类型对照表（`MimeTypeEnum` 的抄本，改动需同步 Kotlin 源码） |

> `xpathHelp.md` 与 `ExtensionContentType.md` 目前**没有**接入原生 UI 入口，
> 只能通过网页查看器或 MCP 访问。

---

## Web 端与前端开发

Web 端位于 `modules/web/`，**不在 `settings.gradle` 中**，是独立的 pnpm 项目。

```bash
cd modules/web
pnpm install
pnpm dev        # Vite 开发服务器，端口 8080
pnpm test       # node --test，测试在 modules/web/tests/
pnpm type-check # vue-tsc
pnpm build      # = pnpm test && pnpm build-only && pnpm type-check && node ./scripts/sync.js
```

### 后端地址

前端 API 基址的取值顺序（`src/api/axios.ts`）：

1. `import.meta.env.VITE_API`（构建期注入）；
2. `localStorage['remoteUrl']`（运行期，浏览器里手动填）；
3. `location.origin`。

> 早期文档提到的 `.env.development` **并不存在**，仓库里没有任何 `.env*` 文件。
> 联调时请在浏览器控制台写 `localStorage.setItem('remoteUrl', 'http://<手机IP>:1122')`，
> 或构建时传入 `VITE_API`。手机与电脑需在同一局域网，且手机端已开启「Web 服务」。

### 路由

| 路由 | 页面 |
| --- | --- |
| `/` | 书架（`BookShelf.vue`） |
| `/chapter` | 章节窗口（`BookChapter.vue`） |
| `/bookSource` | 书源编辑（`SourceEditor.vue`） |
| `/rssSource` | 订阅源编辑（`SourceEditor.vue`） |

使用 hash 路由（`createWebHashHistory`）。

### 资产同步（容易踩坑）

Vite 产物在 `modules/web/dist/`。把它拷到 `app/src/main/assets/web/vue/` 的动作由
`modules/web/scripts/sync.js` 完成，而该脚本**在没有 `GITHUB_ENV` 时会直接退出**
（只有 GitHub Actions 里才会执行）。因此：

- **本地 `pnpm build` 不会更新 App 内的资产**，需要自己复制 `dist/` 到
  `app/src/main/assets/web/vue/`；
- `app/src/main/assets/web/vue/` 与 `modules/web/src/components.d.ts` 是**入库**的构建产物，
  由 `.github/workflows/web.yml` 在 master 上自动提交。

`components.d.ts` / `auto-imports.d.ts` 由 `unplugin-vue-components` 与
`unplugin-auto-import` 生成，不要手写。

---

## 对外接口

详见 [`api.md`](api.md)。三种形态：

### 1. HTTP JSON API

在「设置 → 其他设置」中开启「Web 服务」后可用，默认端口 **1122**。

```text
POST http://<手机IP>:1122/saveBookSource      # 单个书源（JSON）
POST http://<手机IP>:1122/saveBookSources     # 批量书源（JSON 数组）
GET  http://<手机IP>:1122/getBookSources
GET  http://<手机IP>:1122/getBookSource?url=xxx
GET  http://<手机IP>:1122/getBookshelf
GET  http://<手机IP>:1122/getChapterList?url=xxx
GET  http://<手机IP>:1122/getBookContent?url=xxx&index=1
GET  http://<手机IP>:1122/getHttpLogs?limit=50
```

令牌保护开启时，上述写操作、搜索、调试与日志接口需带 `X-Legado-Token`。

> [`api.md`](api.md) 里的示例端口是 `1234` / `1235`（便于记忆的假设值），
> **应用实际默认端口是 `1122` / `1123`**，可在「设置 → 其他设置 → Web 服务」中修改。

### 2. WebSocket

端口为 HTTP 端口 +1（默认 **1123**）。

```text
ws://<手机IP>:1123/searchBook        # Message: { key: [String] }
ws://<手机IP>:1123/bookSourceDebug   # Message: { key: [String], tag: [String] }
ws://<手机IP>:1123/rssSourceDebug    # Message: { key: [String], tag: [String] }
```

握手时需发送 `Sec-WebSocket-Protocol: legado, legado.token.<base64url>`。

### 3. ContentProvider

需声明 `io.legado.READ_WRITE` 权限，`providerHost` 形如
`io.legado.app.release.readerProvider`（**不同包名地址不同**，以免共存安装冲突）。

```text
content://<providerHost>/bookSource/insert
content://<providerHost>/bookSources/query
content://<providerHost>/book/chapter/query?url=xxx
```

### 4. MCP 服务（Streamable HTTP）

默认端口 **1236**，端点 `/mcp`。

```json
{
  "url": "http://<设备IP>:1236/mcp",
  "headers": { "X-Legado-Token": "<令牌>" }
}
```

提供 13 个工具：`save_source`、`debug_source`、`list_sources`、`get_source`、`delete_sources`、
`get_http_logs`、`get_http_log`、`set_http_log_recording`、`get_cookies`、`set_cookie`、
`clear_cookies`、`eval_js`、`check_source`；并把内置帮助文档以 `legado://help/<名称>` 只读暴露。

> ⚠️ `eval_js` 可在书源环境执行任意 JavaScript，其权限等同于书源脚本；
> `debug_source` 的输出**不做脱敏**。仅在可信局域网内使用。

---

## 测试

| 类型 | 位置 | 框架 | 备注 |
| --- | --- | --- | --- |
| 单元测试 | `app/src/test/` | **JUnit4 + Mockito** | 无 Robolectric / MockK / `kotlinx-coroutines-test` |
| 仪器测试 | `app/src/androidTest/` | AndroidJUnitRunner + Room Testing | 需要设备或模拟器 |
| Web 测试 | `modules/web/tests/` | `node --test` | `pnpm test` |
| CI 合约测试 | `app/src/test/java/io/legado/app/ci/` | JUnit4 | **断言 `.github/workflows/*.yml` 的文本内容** |

几个容易踩的点：

- Mockito 的 inline mock maker 通过**显式 `-javaagent`** 注入（Java 21 需要），
  配置在 `app/build.gradle`。
- `ci/*Test.kt` 会**读取仓库文件并做字符串断言**，修改工作流 YAML 或 `.github/scripts/`
  有可能让单元测试失败。
- 部分单测会 **grep Kotlin 源码**做契约断言，改名/挪动文件时留意。
- 仪器测试固件在 `app/src/androidTest/assets/`（EPUB / PDF / SVG / JSON）。
  EPUB 固件的来源与 SHA-256 记录在 `issue1074-fixtures.md`，**请保持逐字节不变**。
- Room 的 schema JSON 会被复制进 androidTest 资产，`MigrationTest` 据此校验迁移。

---

## 构建变体与发布

| 变体 | applicationId | 版本后缀 | 混淆 |
| --- | --- | --- | --- |
| `appRelease` | `com.legado.app.release` | — | R8 + 资源压缩 |
| `appReleaseA` | `com.legado.app.releaseA` | — | R8 + 资源压缩（CI 中由 sed 改写得到） |
| `appDebug` | `com.legado.app.debug` | `debug` | 关闭 |

- 只有**一个 flavor**（`app`，维度名 `mode`），因此变体名形如 `appDebug` / `appRelease`。
- `-ParmOnly=true` 会把 ABI 限制为 `arm64-v8a` 与 `armeabi-v7a`；不加则包含 x86 / x86_64。
- release 构建会跑 R8（`minifyEnabled true` + `shrinkResources`），
  **release 独有的问题在 debug 包里看不到**。

---

## CI 工作流

| 工作流 | 触发 | 作用 |
| --- | --- | --- |
| `test.yml` | PR | 校验更新日志与帮助高亮包 → 跑单元测试 → 构建 arm / universal APK → 校验 APK 内容 |
| `source-browser-test.yml` | PR（路径限定） | 启动 API 36 模拟器跑 UI 回归（`connectedAppDebugAndroidTest`） |
| `cronet-runtime-test.yml` | PR（路径限定） | 在 API 23/29/31/36 上验证 Cronet 原生库与动态加载 |
| `pdf-runtime-test.yml` | PR（路径限定） | PDF 运行时回归 |
| `web.yml` | `modules/web/**` 变更 | 构建 Vue 前端 → 提交 `app/src/main/assets/web/vue/` → 触发测试版发布 |
| `pr-review.yml` | PR | 用 Codex 自动审查并在 PR 下发布评论 |
| `release.yml` / `TestRelease.yml` / `BetaRelease.yml` | 手动 | 签名、打包、发布正式版 / 测试版 |
| `cronet.yml` | 手动 | 更新 Cronet 并提 PR |

`test.yml` 还会检查 Gradle 日志中**不得出现**以下告警：

```
Properties should be assigned using
Unable to strip (the following )?librar
error occurred when parsing kotlin metadata
running out of JVM Metaspace
```

---

## 开发者须知

以下都是「不看代码就会踩」的点，完整清单见 [AGENTS.md](AGENTS.md)。

### 依赖版本不要随手升级

`gradle/libs.versions.toml` 中有多条被显式锁定的版本，文件内注释说明了原因：

| 依赖 | 锁定版本 | 原因 |
| --- | --- | --- |
| `org.jsoup:jsoup` | `1.23.2` | issue #3811，新版引入破坏性变更（影响 `AnalyzeByJSoup.kt`、JsoupXpath） |
| `org.apache.commons:commons-text` | `1.13.1` | 新版使用 Android 6 以下缺失的 `Arrays.setAll`，进入阅读界面会崩溃 |
| `cn.hutool:hutool-crypto` | `5.8.22` | JS 侧加密 API 与之强绑定 |
| `com.google.protobuf:protobuf-javalite` | `3.25.9` | — |
| `androidx.media3` | `1.10.1` | — |

### Cronet 152 是逐字节锁定的

`app/cronetlib/*.jar` 是官方 Cronet 152 的 jar，已入库且**不允许修改**。
`app/cronet-loader.gradle` 在构建时用 ASM 改写 `cronet_impl_native_java.jar` 的动态加载逻辑，
并且**硬校验该 jar 的 SHA-256**——不匹配即构建失败。升级 Cronet 必须先重新审视这段改写。

更新流程：修改 `gradle.properties` 的 `CronetVersion` → `gradlew app:downloadCronet` →
运行 `.github/scripts/verify-cronet.sh` 校验。

### R8 保留规则

- `-keep class * extends io.legado.app.help.JsExtensions{*;}` — 暴露给 JS 的类必须保留，
  **新增 JS 可调用类要同步补 keep 规则**，否则只在 release 包里消失。
- `-keep class **.data.entities.**{*;}` — Room 实体（Gson 序列化）。
- 其余见 `app/proguard-rules.pro` 与 `app/cronet-proguard-rules.pro`。

### `app/src/main/assets/web/help/js/highlight.min.js`

该文件由 `.github/scripts/build-help-highlight.sh` 从上游 highlight.js 重建，
脚本会校验**上游 commit 与 SHA-256**，并把版权年份归一化以保证可复现。
不要手工编辑这个文件。

### 其它

- `app/src/main/assets/updateLog.md` 是**用户可见**的更新日志（最新在最前，格式 `**YYYY/MM/DD**` +
  `- ` 条目）；根目录 `CHANGELOG.md` 已停更于 2022 年，不要改它。
- `modules/book` 是 vendored 的 Java 移植版，**不要做现代化重写**。
- `modules/web` 的构建产物已入库，改前端后需同步 `app/src/main/assets/web/vue/`。

---

## 参与贡献

请先阅读：

- **[CONTRIBUTING.md](CONTRIBUTING.md)** — 环境准备、分支与提交规范、PR 与 Issue 流程、测试要求。
- **[CODING_STANDARDS.md](CODING_STANDARDS.md)** — Kotlin 风格、项目特有约定、资源与数据库规范、
  Web 前端规范。
- **[AGENTS.md](AGENTS.md)** — 面向自动化 Agent 的精简速查（命令、坑点清单）。

提 Issue 请使用仓库自带模板（Bug 报告 / 功能请求），模板里的「涉及模块」「影响类型」等
选项与自动打标规则一一对应，**请逐字沿用**。

---

## 许可证与法律声明

- 本项目采用 **GPL-3.0** 许可证，详见 [LICENSE](LICENSE)。
- 应用内附有 [免责声明](app/src/main/assets/disclaimer.md) 与
  [隐私政策](app/src/main/assets/privacyPolicy.md)。
- 应用**没有自建服务端**，不收集用户信息；仅使用 Google Firebase 收集**统计与性能**数据，
  网络同步与备份走用户自备的 WebDAV。
- 应用内置 JS 引擎，**因书源脚本调用 JS 引发的问题由用户自行承担**。

---

## 赞助

> 感谢 [PiPio 中转站](https://pipio.io/offer/miaogongzi) 对项目的赞助支持。

<a href="https://jb.gg/OpenSourceSupport" target="_blank">
<img width="24" height="24" src="https://resources.jetbrains.com/storage/products/company/brand/logos/jb_beam.svg?_gl=1*135yekd*_ga*OTY4Mjg4NDYzLjE2Mzk0NTE3MzQ.*_ga_9J976DJZ68*MTY2OTE2MzM5Ny4xMy4wLjE2NjkxNjMzOTcuNjAuMC*_ga=2.257292110.451256242.1669085120-968288463.1639451734" alt="idea"/>
</a>

---

## 鸣谢 - 感谢 [![](https://img.shields.io/badge/-Grateful-F5F5F5.svg)](#鸣谢-感谢-)

> * org.jsoup:jsoup
> * cn.wanghaomiao:JsoupXpath
> * com.jayway.jsonpath:json-path
> * com.github.gedoor:rhino-android
> * com.squareup.okhttp3:okhttp
> * com.github.bumptech.glide:glide
> * org.nanohttpd:nanohttpd
> * org.nanohttpd:nanohttpd-websocket
> * cn.bingoogolapple:bga-qrcode-zxing
> * com.jaredrummler:colorpicker
> * org.apache.commons:commons-text
> * io.noties.markwon:core
> * io.noties.markwon:image-glide
> * com.hankcs:hanlp
> * com.positiondev.epublib:epublib-core
> * com.github.Moriafly:LyricViewX
> * io.github.rosemoe:editor
