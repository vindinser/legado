# 贡献指南（CONTRIBUTING）

感谢你愿意为「阅读」贡献代码、规则、文档或问题反馈。

这份文档说明**怎么把改动安全地合进项目**。它不是教程，而是约束与检查清单；
概念性介绍请看 [README.md](README.md)，代码风格细节请看
[CODING_STANDARDS.md](CODING_STANDARDS.md)，自动化 Agent 请看 [AGENTS.md](AGENTS.md)。

---

## 目录

- [1. 项目定位与受理范围](#1-项目定位与受理范围)
- [2. 开发环境准备](#2-开发环境准备)
- [3. 分支策略](#3-分支策略)
- [4. 提交规范](#4-提交规范)
- [5. Issue 规范](#5-issue-规范)
- [6. Pull Request 流程](#6-pull-request-流程)
- [7. 验证要求（按改动范围选命令）](#7-验证要求按改动范围选命令)
- [8. 专项改动流程](#8-专项改动流程)
- [9. 术语表（与自动打标一一对应）](#9-术语表与自动打标一一对应)
- [10. 安全与隐私](#10-安全与隐私)
- [11. 常见退回原因](#11-常见退回原因)
- [12. 许可证](#12-许可证)

---

## 1. 项目定位与受理范围

「阅读」是一个**规则驱动**的本地小说阅读器：能力来自用户导入的书源规则，而不是内置内容。
因此贡献的优先级大致如下：

1. **优先受理**：阅读体验与稳定性、规则解析与 JS 运行时的正确性、数据安全（备份 / 迁移 /
   同步）、Web 与 MCP 接口、构建与发布链路、无障碍与兼容性。
2. **谨慎受理**：影响范围大、无法自测、或需要维护者额外长期维护的功能。
3. **通常不受理**：
   - 仅服务于个人偏好、私人工作流或特殊环境的定制需求；
   - 把 AI 作为个人定制需求入口的功能；
   - 内置特定站点的后端服务（项目坚持不设自有服务端）。

> 这段措辞与仓库的 [功能请求 Issue 模板](.github/ISSUE_TEMPLATE/02-featureRequest.yml) 一致，
> 提交前请确认你的需求落在「具有普遍价值」的范围内。

---

## 2. 开发环境准备

### 2.1 必需工具

| 工具 | 版本 | 用途 |
| --- | --- | --- |
| JDK | **21** | 构建与测试（`jvmToolchain` 与 `compileOptions` 均锁定 21） |
| Android SDK | compileSdk **36** | 构建 |
| Node.js | **≥ 20** | 仅开发 `modules/web` 时需要 |
| pnpm | **≥ 9** | 同上 |

Gradle **不需要**单独安装，仓库自带 wrapper（8.14.4）。

### 2.2 配置 SDK 路径

在仓库根目录创建 `local.properties`（该文件已被 `.gitignore` 忽略，**绝不能提交**）：

```properties
sdk.dir=D:\\Utils\\Android\\SDK
```

或设置环境变量 `ANDROID_HOME`。

### 2.3 首次拉取

```bash
git clone <your-fork-url>
cd legado

# Android 端
gradlew :app:assembleAppDebug

# Web 端（可选）
cd modules/web && pnpm install
```

### 2.4 签名（仅在需要出包时）

签名是**可选**的，由 `gradle.properties` 属性驱动；属性不存在时 release 包不带签名：

```properties
RELEASE_STORE_FILE=./key.jks
RELEASE_STORE_PASSWORD=***
RELEASE_KEY_ALIAS=***
RELEASE_KEY_PASSWORD=***
```

`gradle.properties` 已在 `.gitignore` 中，但仍请勿把真实密钥写进仓库。

### 2.5 本地运行 Web 端联调

前端 API 基址取值顺序（`modules/web/src/api/axios.ts`）：

1. `VITE_API`（构建期注入）；
2. `localStorage['remoteUrl']`（运行期）；
3. `location.origin`。

仓库里**没有** `.env.development` 之类的文件（早期文档提到过，已不存在）。联调时在浏览器控制台执行：

```js
localStorage.setItem('remoteUrl', 'http://<手机IP>:1122')
```

前提：手机与电脑同局域网，且手机端「设置 → 其他设置」中已开启 **Web 服务**（默认端口 1122）。

---

## 3. 分支策略

- 基线分支为 **`master`**。
- 从 `master` 切出特性分支，命名参考现有惯例：`type/描述`，可用短横线或斜杠分隔，必要时带日期后缀。

  仓库中存在的实例：`fix/webview-fullscreen-orientation-20261020`、
  `feat/xxx`、`dependabot/gradle/kotlin-2.3.21`、`cronet`。

- 一个 PR 只做**一件事**。若同时包含功能与格式化，请拆开提交，格式化单独成一个 PR。
- 合并前请把 `master` 合并进你的分支（rebase 亦可），避免冲突留给维护者。

---

## 4. 提交规范

### 4.1 格式

使用 **Conventional Commits**，并带**作用域**与 **PR 编号**：

```
<type>(<scope>): <简短描述> (#<PR号>)
```

真实示例（取自仓库历史）：

```
fix: 修复段落阅读模式背景未同步的问题 (#1445)
feat: 新增段落阅读模式并适配朗读与下一章预取 (#1440)
feat(webdav): 备份上传后自动清理旧备份，支持设置保留多少备份 (#1420)
fix(database): migrate both released version 112 schemas safely
test(database): check in Room-generated version 113 schema
fix(rhino): initialize JSON before sharing scopes
```

### 4.2 type

| type | 含义 |
| --- | --- |
| `feat` | 新功能 |
| `fix` | 缺陷修复 |
| `test` | 测试相关 |
| `docs` | 文档 |
| `build` | 构建、依赖、工具链 |
| `refactor` | 重构（不改变外部行为） |
| `perf` | 性能优化 |
| `chore` | 杂项维护 |

### 4.3 scope

scope 用模块名，**优先取自第 9 节的术语表**（`reader` / `manga` / `audio` / `bookshelf` /
`book source` / `web` / `data` / `build` / `automation`），也可使用更具体的目录名
（`database` / `rhino` / `backup` / `webdav` / `source` / `rss` / `explore` / `import` / `export` …）。

### 4.4 语言

仓库历史中**中英文混用**，两种都可以。请与相邻提交保持一致；面向用户的措辞建议中文，
面向开发者的措辞建议英文。

### 4.5 提交正文

- 一行标题写不清时，正文按「**现象 → 根因 → 修法**」组织。
- 涉及数据库迁移、JS 规则语义、R8 保留规则的改动，**必须在正文写明兼容性影响**。
- 引用 Issue 时用 `(#1234)`（PR 号）或 `Fixes #1234`（Issue 号）。

> 提交数量会直接影响 `versionCode`（`37540 + 自 9639f027 起的非合并提交数`），
> 所以「顺手拆成 20 个 commit」是有成本的，请保持提交粒度有意义。

---

## 5. Issue 规范

### 5.1 使用仓库自带模板

`blank_issues_enabled: false`，**必须**选择模板：

- **Bug 报告 / Bug Report** —— 要求先确认：已搜过现有 Issue、已在**最新测试版**复现、
  与 Xposed / LSPosed / Magisk / 手机主题 / 浏览器插件 / 无障碍服务等外部修改无关。
- **功能请求 / Feature Request** —— 要求先确认：已搜过现有 Issue、最新测试版尚未提供、
  该需求具有普遍价值。

### 5.2 必填信息

| 字段 | 要求 |
| --- | --- |
| 运行平台 / 目标平台 | `Android` / `Web` / `Android 与 Web` |
| 影响模块 | 见第 9 节术语表 |
| 影响类型 | 见第 9 节术语表 |
| 阅读版本 | 如 `3.26.080404` |
| 运行环境 | Android 填系统版本与机型；Web 填操作系统与浏览器版本 |
| 复现步骤 | 可操作的步骤序列 |

### 5.3 日志

阅读日志可在「**我的 → 关于 → 崩溃日志/保存日志**」或书架右上角日志入口获取。
**提交前请移除隐私信息**（账号、token、Cookie、书源内容）。

### 5.4 反馈到别处的 issue

- 简繁转化相关问题 → [quick-chinese-transfer](https://github.com/liuyueyi/quick-chinese-transfer/issues/new)
- 常见问题 → [Wiki](https://github.com/LegadoTeam/legado/wiki)

---

## 6. Pull Request 流程

### 6.1 PR 描述

使用仓库自带模板 [`.github/pull_request_template.md`](.github/pull_request_template.md)，
需要填写：

- **变更说明** —— 简要说明问题、根因和解决方式；
- **关联 Issue**；
- **变更类型** —— Bug 修复 / 新功能 / 文档 / 构建或依赖 / 重构或维护；
- **涉及平台** —— Android / Web / Android 与 Web；
- **涉及模块**；
- **影响类型**；
- **验证** —— 列出**已执行的检查、测试命令及结果**；
- 勾选「已完成与改动范围相符的验证」与「未引入无关改动」。

> 这些复选框同时被 `.github/issue-labeler.yml` / `.github/pr-labeler.yml` 用来自动打标，
> **请逐字沿用模板中的措辞**，否则打标会失效。

### 6.2 CI 会做什么

`test.yml` 在每个 PR 上依次执行：

1. `bash .github/scripts/test-extract-latest-update.sh` —— 校验更新日志最新分节格式；
2. `node .github/scripts/test-help-highlight.js` —— 校验帮助高亮包与 md 代码块语言；
3. `bash .github/scripts/verify-cronet.sh` —— 校验 Cronet 产物未被篡改；
4. `bash .github/scripts/test-collect-apks.sh`、`bash .github/scripts/test-push-web-assets.sh`；
5. `./gradlew :app:testAppReleaseUnitTest` —— **单元测试必须全绿**；
6. 构建 arm 与 universal 两个 release APK，并校验：
   - APK 数量恰好 2 个；
   - arm 包只含 `arm64-v8a` / `armeabi-v7a`，universal 包含四个 ABI；
   - 每个 APK 都包含 `assets/licenses/htmlunit-core-js/5.3.0-legado.4/` 下的
     `LICENSE.txt`、`LICENSE-core-js.txt`、`LICENSE-APACHE-2.0.txt`、`NOTICE.txt`、
     `NOTICE-tools.txt`、`SOURCE.md`、`rhinoDiff.txt`。
7. 检查 Gradle 日志中**不得出现**以下告警：

   ```
   Properties should be assigned using
   Unable to strip (the following )?librar
   error occurred when parsing kotlin metadata
   running out of JVM Metaspace
   ```

此外，按改动路径触发的还有：

- `source-browser-test.yml` —— 在 API 36 模拟器上跑 UI 回归（`connectedAppDebugAndroidTest`）；
- `cronet-runtime-test.yml` —— 在 API 23/29/31/36 上验证 Cronet；
- `pdf-runtime-test.yml` —— PDF 运行时回归；
- `pr-review.yml` —— Codex 自动代码审查，会在 PR 下自动留言。

### 6.3 自动化打标

`.github/pr-labeler.yml` 会根据改动路径自动打标：

- `platform: android` → `app/**`、`modules/book/**`、`modules/rhino/**`
- `platform: web` → `modules/web/**`
- `area: reader / manga / audio / bookshelf / book source / web / data / build / automation`
- `documentation` → `README*.md`、`docs/**`
- `tests` / `kotlin` / `java` / `javascript`

> 注意：该文件里仍有**失效的 glob**（`service/ReadAloudService.kt`、`app/src/main/assets/help/**`、
> `docs/**`）。如果你新增了 `docs/` 目录或重命名了朗读服务，请顺手修正打标规则。

---

## 7. 验证要求（按改动范围选命令）

**最低要求**：改动涉及的路径对应的命令至少跑一次，并在 PR 的「验证」里写明命令与结果。

| 改动范围 | 必跑命令 |
| --- | --- |
| 任意 Kotlin / Java 源码 | `gradlew :app:testAppReleaseUnitTest` |
| 只改 `modules/web/**` | `cd modules/web && pnpm test && pnpm type-check && pnpm build` |
| 改了 `modules/web` 且要进 App | 同上，**并**把 `modules/web/dist/` 复制到 `app/src/main/assets/web/vue/` |
| 改了 `app/src/main/assets/web/help/md/**` | `node .github/scripts/test-help-highlight.js` |
| 改了 `app/src/main/assets/updateLog.md` | `bash .github/scripts/test-extract-latest-update.sh` |
| 改了 Room 实体 / DAO / `AppDatabase.kt` | `gradlew :app:testAppReleaseUnitTest`，并确认 `app/schemas/` 下新增了对应 JSON |
| 改了数据库迁移 | 同上，**并**在设备上跑 `io.legado.app.MigrationTest` |
| 改了 `app/cronetlib/**` 或 Cronet 相关 | `bash .github/scripts/verify-cronet.sh` 与 `python3 .github/scripts/verify-cronet-dynamic.py` |
| 改了 UI / 阅读 / 漫画 / 浏览器 | `gradlew :app:connectedAppDebugAndroidTest`（需模拟器） |
| 改了 `.github/workflows/**` 或 `.github/scripts/**` | `gradlew :app:testAppReleaseUnitTest`（`ci/*Test.kt` 会断言这些文件的文本） |
| 改了依赖版本 | `gradlew :app:assembleAppRelease`，并跑通单元测试 |

只跑一个测试类：

```bash
gradlew :app:testAppReleaseUnitTest --tests "io.legado.app.help.SourceLockTest"
```

只跑一个仪器测试类：

```bash
gradlew :app:connectedAppDebugAndroidTest \
  -Pandroid.testInstrumentationRunnerArguments.class=io.legado.app.ui.book.read.ContentEditSearchTest
```

---

## 8. 专项改动流程

### 8.1 改动 Room 实体 / 数据库

三件事**缺一不可**：

1. 提升 `data/AppDatabase.kt` 中的 `@Database(version = ...)`；
2. 补迁移：在 `AppDatabase.kt` 的 `autoMigrations` 里加 `AutoMigration(from, to)`，
   或在 `data/DatabaseMigrations.kt` 写手写 `Migration` 并注册进该文件的 `migrations` 数组；
3. 提交新生成的 `app/schemas/io.legado.app.data.AppDatabase/<version>.json`。

约束：

- `fallbackToDestructiveMigrationFrom(false, 1..9)` 意味着 **v9 及更早会被清库**，
  不要扩大这个范围。
- `appDb` 开了 `.allowMainThreadQueries()`，但**仍不要**在主线程做大查询。
- 迁移必须能从**每一个已发布版本**走到当前版本，缺一环会直接崩溃。
  参考历史提交：`fix(database): migrate both released version 112 schemas safely`。

### 8.2 改动书源规则 / JS 运行时

- 所有脚本执行**必须**经 `modules/rhino/.../RhinoScriptEngine.kt`
  （`eval` / `evalSuspend` / `compile`），不要直接用 Rhino 的 `Context`。
- 新增/修改 JS 可调用能力时，优先扩展 `app/src/main/java/io/legado/app/help/JsExtensions.kt`
  （或 `RegexJsExtensions.kt`）。
- **同步更新 R8 保留规则**：`app/proguard-rules.pro` 里
  `-keep class * extends io.legado.app.help.JsExtensions{*;}` 只覆盖 `JsExtensions` 的子类。
  新增的 JS 可调用类若不在该继承体系内，**必须**补 keep 规则，否则只在 release 包里消失。
- 同步更新内置帮助：`app/src/main/assets/web/help/md/jsHelp.md` 与 `ruleHelp.md`
  （帮助文档会原样暴露给用户与 MCP 客户端）。
- 注意 JS 与 Java 的边界：Rhino 无法传 `null` 与 Kotlin 枚举，
  新 API 需要提供 `ByteArray` / `String` 与可空布尔值的重载（参考 `help/crypto/README.md`）。
- 注意 Java String 包装：返回值若是 Java `String`，JS 侧 `typeof` 为 `"object"`，
  需要 JS 语义时在脚本里显式 `String(...)`。

### 8.3 改动 Web 前端

- 技术栈：Vue 3 + Vite + Element Plus + Pinia，`vue-tsc` 做类型检查。
- `components.d.ts` 与 `auto-imports.d.ts` 由插件生成，**不要手写**。
- 改动 `modules/web` 后，如需在 App 内生效：
  - 本地把 `modules/web/dist/` 复制到 `app/src/main/assets/web/vue/`；
  - 正式流程由 `.github/workflows/web.yml` 在 master 上自动完成并提交入库。
- 改动了 `.github/workflows/web.yml` 或 `push-web-assets.sh` 时，
  `app/src/test/java/io/legado/app/ci/WebWorkflowTest.kt` 会做**文本断言**，
  必须同步更新该测试。

### 8.4 升级依赖

先读 `gradle/libs.versions.toml` 里的注释。以下版本**有明确原因**被锁定：

| 依赖 | 版本 | 原因 |
| --- | --- | --- |
| `org.jsoup:jsoup` | `1.23.2` | issue #3811，新版有破坏性变更（影响 `AnalyzeByJSoup.kt` 与 JsoupXpath） |
| `org.apache.commons:commons-text` | `1.13.1` | 新版用了 Android 6 以下缺失的 `Arrays.setAll`，进入阅读界面崩溃 |
| `cn.hutool:hutool-crypto` | `5.8.22` | 与 JS 侧加密 API 强绑定 |
| `com.google.protobuf:protobuf-javalite` | `3.25.9` | — |
| `androidx.media3` | `1.10.1` | — |

> `.github/dependabot.yml` 只监控 `gradle` 与 `github-actions`（以及 `modules/web` 的 npm），
> **没有 maven ecosystem**。新增 Maven 依赖需要人工维护版本目录。

升级后必须至少跑通：`:app:testAppReleaseUnitTest` 与 `:app:assembleAppRelease`，
并手工验证受影响功能（例如升级 jsoup 后务必回归规则解析）。

### 8.5 升级 Cronet

1. 修改 `gradle.properties` 的 `CronetVersion`；
2. `gradlew app:downloadCronet`（会下载 jar 与各 ABI 的 `.so`，并生成
   `app/src/main/assets/cronet.json`）；
3. `bash .github/scripts/verify-cronet.sh` 校验产物；
4. **重新审视 `app/cronet-loader.gradle`**。

第 4 步不可跳过：该脚本用 ASM 改写 `cronet_impl_native_java.jar` 的动态加载逻辑，
并且**硬校验 jar 的 SHA-256**——版本一变就会构建失败并要求你重新确认改写是否仍然成立。
当前策略还要求 Cronet 保持 152，因为更新的官方原生库需要 API 24（应用支持 23）。

### 8.6 涉及 R8 / ProGuard 的改动

release 构建开启 `minifyEnabled` + `shrinkResources`，**release 独有的问题在 debug 包里看不到**。
以下改动必须同步检查 `app/proguard-rules.pro` 与 `app/cronet-proguard-rules.pro`：

- 新增通过反射、JS、Room、Gson 访问的类；
- 新增数据实体（`entities/**` 已被整体 keep）；
- 新增 View 的自定义 getter / setter（`proguard-rules.pro` 中对 `android.view.View` 子类有 keep 规则）；
- 修改 `HelpStyle` / `HighlightStyle` 之类的枚举（需保持嵌套枚举名）。

改完后**务必用 release 包验证**，不要只跑 debug。

### 8.7 更新用户可见的更新日志

- 文件是 `app/src/main/assets/updateLog.md`（**不是**根目录的 `CHANGELOG.md`，后者停更于 2022 年）。
- 格式：最新分节在最前，`**YYYY/MM/DD**` 一行，随后若干 `- ` 条目。
- CI 会用 `.github/scripts/extract-latest-update.sh` 抽取**最新分节**并要求其非空，
  所以新分节必须放在文件顶部，且要有实际内容。
- 同时在 PR 描述中写清用户可见影响。

---

## 9. 术语表（与自动打标一一对应）

### 涉及模块

| 文案 | 打标 label |
| --- | --- |
| 阅读文本与翻页 | `area: reader` |
| 漫画阅读 | `area: manga` |
| 朗读与音频 | `area: audio` |
| 书架与书籍管理 | `area: bookshelf` |
| 书源与规则解析 | `area: book source` |
| Web 服务与前端 | `area: web` |
| 备份、同步与数据 | `area: data` |
| 构建、安装与更新 | `area: build` |
| 其他或不确定 | — |

### 影响类型

| 文案 | 打标 label |
| --- | --- |
| 崩溃或无响应 | `impact: crash` |
| 数据丢失或损坏 | `impact: data loss` |
| 性能或耗电 | `impact: performance` |
| 兼容性 | `impact: compatibility` |
| 界面或交互 | `impact: ui` |
| 功能结果错误 | `impact: functional` |
| 无用户可见影响 | — |

### 变更类型 / 平台

`变更类型`：Bug 修复 / 新功能 / 文档 / 构建或依赖 / 重构或维护。
`涉及平台`：Android / Web / Android 与 Web。

---

## 10. 安全与隐私

本项目处理大量用户数据（书源、Cookie、阅读记录、书籍文件）。请遵守：

- **不要在日志里输出敏感数据。** Cookie、token、Authorization 头、书源正文都要脱敏。
  HTTP 日志实现已做脱敏，新增日志点请沿用同一套工具。
- **不要把用户数据上传到第三方服务。** 除已声明的 Firebase 统计与性能数据外，
  任何新的网络上报都需要单独的评审。
- **不要弱化访问令牌保护。** Web / MCP 的 `X-Legado-Token` 校验、WebSocket 的
  `Sec-WebSocket-Protocol` 握手校验都在安全边界上，改动必须保持默认开启时的行为不变。
- **本地服务只应在可信局域网使用。** 应用会在启动服务时提示这一点，请勿在 UI 中弱化该提示。
- **不要放宽 `network_security_config.xml`。** 如确需新增明文域名，改动范围要最小化并说明理由。
- 提交 Issue / PR 前请自查：日志、截图、固件里是否含有 token、Cookie、真实书源或个人信息。

---

## 11. 常见退回原因

- 未按模板填写 PR 描述，或「验证」一栏为空。
- 单元测试未跑或失败。
- 引入了与本次改动无关的格式化 / 重命名（请拆成独立 PR）。
- 修改了 `.github/workflows/*.yml` 却没同步更新 `app/src/test/java/io/legado/app/ci/` 下的合约测试。
- 改了 Room 实体却没提交新的 schema JSON，或没写迁移。
- 新增了 JS 可调用类却没补 R8 keep 规则。
- 只在 debug 包验证，却声称修好了 release 问题。
- 升级了被锁定的依赖（jsoup / commons-text / hutool / protobuf / media3）却未说明原因。
- 手改了 `app/src/main/assets/web/help/js/highlight.min.js`（必须走
  `.github/scripts/build-help-highlight.sh`，该脚本校验上游 commit 与 SHA-256）。
- 手改了 `app/cronetlib/*.jar`（必须逐字节保持官方产物）。

---

## 12. 许可证

提交即表示你同意你的贡献以 **GPL-3.0** 许可发布。详见 [LICENSE](LICENSE)。

- 引用第三方代码请注明来源与许可证；
- 新增依赖前确认其许可证与本项目兼容；
- 提交到 `third_party/` 的第三方产物请保留原始许可证与 NOTICE。
