# 编码规范（CODING_STANDARDS）

本规范描述「阅读」项目**当前实际使用的写法**。它不是通用 Kotlin 教程，而是本仓库的约定与红线。
与通用风格冲突时，以本文件为准；与代码现状冲突时，以代码现状为准并顺手修正本文件。

配套文档：[README.md](README.md)（项目全貌）、[CONTRIBUTING.md](CONTRIBUTING.md)（流程与验证）、
[AGENTS.md](AGENTS.md)（Agent 速查）。

---

## 目录

- [1. 通用原则](#1-通用原则)
- [2. Kotlin 风格](#2-kotlin-风格)
- [3. 包结构与分层](#3-包结构与分层)
- [4. Activity、Fragment 与 ViewModel](#4-activityfragment-与-viewmodel)
- [5. 协程与异步](#5-协程与异步)
- [6. 事件与状态](#6-事件与状态)
- [7. 数据访问与 Room](#7-数据访问与-room)
- [8. JS 引擎与书源规则](#8-js-引擎与书源规则)
- [9. 网络与安全](#9-网络与安全)
- [10. 资源与多语言](#10-资源与多语言)
- [11. 弹窗、对话框与自定义 View](#11-弹窗对话框与自定义-view)
- [12. 日志与错误处理](#12-日志与错误处理)
- [13. ProGuard / R8](#13-proguard--r8)
- [14. 测试代码](#14-测试代码)
- [15. Web 前端](#15-web-前端)
- [16. 依赖与版本](#16-依赖与版本)
- [17. 禁止事项清单](#17-禁止事项清单)
- [18. 提交前自查](#18-提交前自查)

---

## 1. 通用原则

- **不引入新的技术栈。** 项目刻意保持轻量：无 DI 框架、无 Compose、无 ktlint / detekt / spotless。
  新增依赖需要在 PR 中说明为什么现有方案不够用。
- **优先复用 `utils/`。** `app/src/main/java/io/legado/app/utils/` 有约 80 个扩展文件，
  是全项目的事实标准库（协程、View、Flow、Dialog、字符串、文件、Canvas…）。
  **写新工具前先在 `utils/` 里搜一遍**，不要造重复轮子。
- **改动范围最小化。** 一个 PR 只做一件事；不要顺手重命名、重排 import、格式化整个文件。
- **注释写「为什么」，不写「是什么」。** 代码能说明的事不写注释；
  只在存在隐藏约束、特殊不变量、绕开某个坑时写注释。
- **注释与 KDoc 使用中文**（与仓库现状一致），标识符、API 名称、协议字段保持英文原样。

---

## 2. Kotlin 风格

### 2.1 文件与缩进

- 4 空格缩进，Kotlin 官方风格（`kotlin.code.style=official`）。
- 文件末尾保留换行；不使用 tab。
- 单个文件过长时按功能拆分；`@file:Suppress(...)` 放在 `package` 之前。

### 2.2 import 顺序

仓库实际使用的顺序（未强制，但请保持）：

```kotlin
package io.legado.app.ui.book.read

import android.app.Application          // 1. android.*
import androidx.documentfile.provider.DocumentFile  // 2. androidx.*
import io.legado.app.R                 // 3. io.legado.*
import io.legado.app.help.coroutine.Coroutine
import kotlinx.coroutines.currentCoroutineContext   // 4. kotlinx.*
import splitties.views.bottomPadding   // 5. splitties.*
import kotlin.coroutines.resume        // 6. kotlin.*
import java.io.File                    // 7. java.* / javax.*
```

第三方库（`com.*`、`org.*`）插在 `androidx.*` 与 `io.legado.*` 之间。
**不要**使用通配符 import。

### 2.3 命名

| 类型 | 规则 | 示例 |
| --- | --- | --- |
| 类 / 接口 / 对象 | PascalCase | `ReadBookViewModel` |
| 函数 / 属性 | camelCase | `refreshBookResources` |
| 私有常量 | SCREAMING_SNAKE_CASE | `EXIT_INTERVAL` |
| 顶层常量对象 | PascalCase | `AppConst`、`PreferKey` |
| 布局文件 | snake_case | `activity_main.xml` |
| ViewBinding 类 | `<布局名>Binding` | `ActivityMainBinding` |
| Room 实体 | PascalCase 单数 | `Book`、`BookChapter` |
| 数据库表 | snake_case | `books`、`book_chapters` |

- 扩展函数用**动词短语**命名：`isLocal`、`update`、`toastOnUi`、`dpToPx`。
- 布尔属性用 `is` / `has` / `can` 前缀：`isLocal`、`isJsSource`、`canUpdate`。
- DAO 方法用动宾结构：`getBook`、`deleteByIds`、`insert`。

### 2.4 空安全与异常

- 公开 API 优先返回非空类型；确实可能缺失时用可空类型并在调用处显式处理。
- **`appDb` 开了 `.allowMainThreadQueries()`，但这不是允许主线程查库的许可。**
  任何可能触发的查询都应放到 `execute {}` / `withContext(Dispatchers.IO)` 里。
- 使用 `?.` / `?:` / `?.let` 而不是 try-catch 吞异常。
- 需要给 JS / 脚本侧「无堆栈」错误时使用 `exception/NoStackTraceException.kt`，
  不要自己造异常类型。

### 2.5 集合与字符串

- 优先使用 Kotlin 集合操作（`map`、`filter`、`firstOrNull`），而不是手写 for 循环拼装。
- 涉及并发安全的批量操作，仓库提供了 `utils` 中的 `mapParallelSafe` 等安全封装，
  **不要**直接对同一个集合并发写。

---

## 3. 包结构与分层

`app/src/main/java/io/legado/app/` 的职责边界（与包内 README 保持一致）：

| 包 | 职责 | 不要放这里 |
| --- | --- | --- |
| `api/` | 对外 HTTP 控制器与 `ContentProvider` | 业务逻辑（应下沉到 `model/`） |
| `base/` | 基类：Activity / Fragment / ViewModel / Service / Adapter | 业务逻辑 |
| `constant/` | 常量：`AppConst`、`PreferKey`、`AppPattern`、`EventBus`、`IntentAction` | 可变状态 |
| `data/` | Room：dao、entities、entities/rule、数据库与迁移 | 网络请求、UI |
| `exception/` | 错误类型 | 业务分支 |
| `help/` | 跨切面帮助类：JS 扩展、HTTP、协程、存储、备份、配置、加密 | UI |
| `lib/` | copy 过来的库 + 自研控件（dialogs / prefs / webdav / cronet / icu4j / mobi） | 业务逻辑 |
| `model/` | 模块类：规则解析、网络取书、本地书解析、朗读、缓存、自动任务 | UI |
| `receiver/` | 广播侦听 | 常规事件流（用 LiveEventBus） |
| `service/` | android 服务与前台服务 | 界面逻辑 |
| `ui/` | Activity / Fragment / Widget | 数据与网络细节 |
| `utils/` | 辅助类（扩展函数） | 有明确业务归属的代码 |
| `web/` | web 服务：HttpServer / WebSocketServer / MCP | 业务数据（走 `api/` 或 `model/`） |

依赖方向：**ui → model → data/help**，**不要反向**。
`data/` 不应依赖 `ui/`；`model/` 不应依赖 `ui/`。

> ⚠️ 各包下的 `README.md` 是**过时索引**，不能作为约定依据（例如 `ui/README.md` 仍写着
> 已不存在的 `book\download`，`service/README.md` 漏掉了 `McpService`）。发现不一致时，
> 以代码为准，并顺手修正该 README。

---

## 4. Activity、Fragment 与 ViewModel

### 4.1 基类

| 基类 | 泛型 | 用途 |
| --- | --- | --- |
| `base/BaseActivity.kt` | `<VB : ViewBinding>` | 需要 ViewBinding 的 Activity |
| `base/VMBaseActivity.kt` | `<VB : ViewBinding, VM : BaseViewModel>` | 需要 ViewModel 的 Activity |
| `base/BaseFragment.kt` / `base/VMBaseFragment.kt` | 同理 | Fragment |
| `base/BaseDialogFragment.kt` | — | 对话框 Fragment |
| `base/BaseService.kt` | — | Service |
| `base/BaseViewModel.kt` | — | ViewModel 基类 |

`BaseActivity` 的 `binding` 是 **`protected abstract val`**，且
`onActivityCreated(savedInstanceState: Bundle?)` 是抽象方法，必须实现。

### 4.2 ViewBinding

统一使用 `utils/viewbindingdelegate/` 的委托，**不要**手写 binding 字段：

```kotlin
class MainActivity : VMBaseActivity<ActivityMainBinding, MainViewModel>() {

    override val binding by viewBinding(ActivityMainBinding::inflate)
    override val viewModel by viewModels<MainViewModel>()

    override fun onActivityCreated(savedInstanceState: Bundle?) {
        // ...
    }
}
```

- 委托会在宿主销毁时自动释放 binding，不要自己缓存。
- 布局文件名 → Binding 类名：`activity_main.xml` → `ActivityMainBinding`。
- 布局中不要写死文案，文案走 `strings.xml`（见第 10 节）。

### 4.3 ViewModel

- ViewModel 继承 `BaseViewModel(application)`，用 `androidx.activity.viewModels()` 获取。
- **协程一律通过 `BaseViewModel.execute {}` / `executeLazy {}` 启动**（默认 `viewModelScope`）：

  ```kotlin
  fun loadBook(bookUrl: String) {
      execute {
          val book = appDb.bookDao.getBook(bookUrl)
          withContext(Dispatchers.Main) {
              bookLiveData.value = book
          }
      }
  }
  ```

- 状态用 `MutableLiveData` 暴露，**私有 setter**：

  ```kotlin
  internal var sourceReimportLoading = false
      private set
  ```

- 需要在配置变更后保留的引用（协程句柄等）用 `private var xxxCoroutine: Coroutine<*>? = null` 保存，
  并在 `onCleared()` 里取消。

---

## 5. 协程与异步

仓库有两套协程设施，**新代码请用前者**：

| 设施 | 位置 | 说明 |
| --- | --- | --- |
| `BaseViewModel.execute {}` | `base/BaseViewModel.kt` | ✅ 首选。默认 `viewModelScope`，生命周期安全 |
| `help/coroutine/Coroutine.kt` | 链式协程封装 | ⚠️ 遗留写法。其默认 scope 是**静态 `MainScope()`**，会泄漏 |

遗留 `Coroutine` API（`Coroutine.async {}` + `.onStart/.onSuccess/.onError/.onFinally/.onCancel`）
仅在维护既有代码时沿用，**不要在新代码里引入**。

其他约定：

- IO 操作放 `Dispatchers.IO`，UI 更新回 `Dispatchers.Main`；`execute {}` 已默认 IO 上下文，
  切主线程请显式 `withContext(Dispatchers.Main)`。
- 长任务需要可取消时，优先用 `kotlinx.coroutines` 原生 API 而不是自造封装。
- 需要串行化同类任务时使用仓库提供的信号量 / 锁工具（`help/ConcurrentRateLimiter.kt`、
  `help/source/SourceLock.kt`），不要自己 `synchronized`。
- 协程里访问 JS / 书源能力时注意超时与取消（见第 8 节的 `allowScriptRun`）。

---

## 6. 事件与状态

跨组件通信使用 **LiveEventBus**（封装在 `utils/EventBusExtensions.kt`）：

```kotlin
// 发送
postEvent(EventBus.SOURCE_CHANGED, source)

// 接收（Activity / Fragment / LifecycleService），观察者只有一个参数
observeEvent<String>(EventBus.SOURCE_CHANGED) { event ->
    // ...
}
```

- 事件 tag 常量集中在 `constant/EventBus.kt`，**不要**在业务代码里散落字符串字面量。
- `observeEvent` / `observeEventSticky` 区分「粘性」与「非粘性」事件，
  选错会导致收不到或重复收到，选用前先确认语义。
- Fragment 里请使用 `observeEvent`（内部已绑定 `viewLifecycleOwner`），
  不要自己 `observe(viewLifecycleOwner, ...)`，避免视图销毁后回调。
- **同一 Activity 内的组件状态**优先用 ViewModel + LiveData，不要用事件总线绕一圈。
- 界面状态（进度、加载中）用 LiveData；一次性事件（导航、Toast）用事件或 `LiveEvent` 语义。

---

## 7. 数据访问与 Room

### 7.1 实体

- 实体放在 `data/entities/`，规则 DTO 放在 `data/entities/rule/`。
- 实体字段名即数据库列名；**改动字段名等同于破坏性变更**，必须走迁移。
- 实体全部被 R8 keep（`-keep class **.data.entities.**{*;}`），
  因为它们同时被 Gson 序列化（备份、书源分享）。

### 7.2 DAO

- DAO 接口放 `data/dao/`，方法名用动宾结构。
- Room 用 **KSP**（不是 kapt），不要改成 kapt。
- 查询返回 `Flow` / `LiveData` 时注意 Room 的失效通知开销。

### 7.3 迁移（红线）

改实体 / 改库结构时，**三件事缺一不可**：

1. `data/AppDatabase.kt` 提升 `@Database(version = ...)`；
2. 补迁移：`AppDatabase.kt` 的 `autoMigrations` 里加 `AutoMigration(from, to)`，
   或在 `data/DatabaseMigrations.kt` 写手写 `Migration` 并注册进 `migrations` 数组；
3. 提交新生成的 `app/schemas/io.legado.app.data.AppDatabase/<version>.json`。

其它硬性要求：

- 迁移必须**从每一个已发布版本**都能走到当前版本，缺一环会直接崩溃。
- `fallbackToDestructiveMigrationFrom(false, 1..9)` 只允许覆盖 v1–v9，**不要扩大**。
- 破坏性变更（删列、改类型）必须写手写 `Migration` 并用 `PRAGMA table_info(...)` 做幂等判断，
  参考 `migration_112_113` 的写法。
- 改完请在设备上跑 `io.legado.app.MigrationTest`（需要 `app/src/androidTest/assets/database-112-metadata.sql` 等固件）。

---

## 8. JS 引擎与书源规则

### 8.1 执行入口（红线）

- 所有脚本执行**必须**经 `modules/rhino/src/main/java/com/script/rhino/RhinoScriptEngine.kt`
  （`eval` / `evalSuspend` / `compile`）。它负责 `RhinoClassShutter` 屏蔽与 `allowScriptRun` 开关。
- **不要直接使用 Rhino 的 `Context`**——会绕过类白名单与脚本开关。
- 新增 JS 能力优先扩展 `help/JsExtensions.kt` 或 `help/RegexJsExtensions.kt`。
- Rhino 无法向 Java 方法传 `null` 或 Kotlin 枚举：新增 API 必须提供重载
  （`ByteArray` / `String`、可空布尔），参考 `help/crypto/README.md` 与 `help/crypto/AsymmetricCrypto.kt`。

### 8.2 R8 联动（红线）

`app/proguard-rules.pro` 中：

```
-keep class * extends io.legado.app.help.JsExtensions{*;}
```

新增的 JS 可调用类若不在 `JsExtensions` 继承体系内，**必须**补 keep 规则，
否则它只会在 release 包里消失（debug 包完全正常）。

### 8.3 JS ↔ Java 边界

- 返回 Java `String` 的值在 JS 侧是**包装对象**：`typeof` 为 `"object"`、`.length` 是函数、
  空串为真值、`===` 为 false、`split("/")` 丢尾部空串。
  需要 JS 语义时在脚本侧显式 `String(...)`，或在 Kotlin 侧返回原始类型。
- 单文件 JS 书源（`model/jsSource/JsSourceEngine.kt`）在导入时会在**不含
  `java` / `source` / `sourceApi` 的安全作用域**中执行以提取 `config`，
  脚本顶层**不得**发起网络或数据库调用。
- 运行时每次调用都会建立新作用域并**重新执行主脚本**，顶层变量不保留；
  脚本不应依赖 `async/await`、Promise、`import`、`export`。

### 8.4 规则语义

改动规则解析（`model/analyzeRule/`）时必须同步更新：

- `app/src/main/assets/web/help/md/ruleHelp.md`
- `app/src/main/assets/web/help/md/jsHelp.md`

帮助文档会原样暴露给用户与 MCP 客户端，**文档与实现不一致比实现本身更严重**。
另外，改动规则语义属于对用户可见的行为变更，PR 描述与 `updateLog.md` 都要写明。

---

## 9. 网络与安全

- 所有 HTTP 走 `help/http/HttpHelper.kt` 的 `okHttpClient`（以及 `okHttpClientManga`），
  **不要**在业务代码里 `OkHttpClient()`。
- 需要自定义请求头、Cookie、代理、超时时，使用 `help/http/` 下的既有封装。
- **Cookie 走 `help/http/CookieStore.kt`**（R8 已 keep），不要另建 Cookie 容器。
- **日志脱敏**：Cookie、token、Authorization、密钥字段必须脱敏后再落日志，
  复用 `help/http/HttpLogSanitizer.kt` 与 `HttpLogInterceptor.kt` 的既有逻辑。
- 本地 HTTP / WebSocket / MCP 服务**只应在可信局域网使用**，
  不要在 UI 中弱化这一提示，也不要放宽 `res/xml/network_security_config.xml`。
- 访问令牌保护默认开启，改动 `web/mcp/McpAccess.kt` 或 WebSocket 握手校验时
  必须保持默认开启时的行为不变。
- `eval_js` 等 MCP 工具拥有书源脚本级别的权限，任何改动都要按「可执行任意代码」评估风险。

---

## 10. 资源与多语言

### 10.1 默认语言是英文（易错！）

| 文件 | 内容 |
| --- | --- |
| `app/src/main/res/values/strings.xml` | **英文**（默认语言） |
| `app/src/main/res/values-zh/strings.xml` | 简体中文 |
| `values-zh-rTW` / `values-zh-rHK` | 繁体中文（TW / HK） |
| `values-en`? | 不存在；英文即默认 `values/` |
| 其它 | `values-es-rES`、`values-ja-rJP`、`values-pt-rBR`、`values-vi` |

**新增文案时先加到 `values/strings.xml`（英文）**，再补 `values-zh/strings.xml`（中文）。
把中文写进默认 `values/` 是常见错误。

`app/build.gradle` 的 `resourceConfigurations` 限定了打包的语言集合
（`en`、`es-rES`、`ja-rJP`、`pt-rBR`、`vi`、`zh`、`zh-rCN`、`zh-rHK`、`zh-rTW`），
新增语种需要同步修改该列表。

### 10.2 其它资源约定

- 字符串带占位符时使用 `%1$s` / `%1$d` 形式并配 `formatted="false"`（按需）。
- 不可翻译的字符串（品牌名、协议名）加 `translatable="false"`。
- 颜色、尺寸、样式统一放在 `res/values/` 下对应文件，不要在布局里写死。
- 布局文件用 `snake_case`；`layout-*` 变体目录用于不同屏幕/方向。
- 偏好项 XML 在 `res/xml/pref_*.xml`；`values*/` 下有若干配置项 XML
  （如 `values*/title_font_weight.xml`、`values*/manga_direction.xml`），新增配置项请同步。

### 10.3 帮助文档

`app/src/main/assets/web/help/md/*.md` 是**用户可见**的文档，并且：

- 通过 `/help/md/<name>.md` 与 MCP `legado://help/<name>` 对外暴露；
- 代码块语言受 `highlight.min.js` 限制，仅支持 `html` / `java` / `js` / `txt` / `xml`
  （`.github/scripts/test-help-highlight.js` 会断言这一点）。

新增带代码块的帮助文档时，**只能用这五种语言标注**。

---

## 11. 弹窗、对话框与自定义 View

### 11.1 弹窗 DSL

项目有自研弹窗 DSL（`lib/dialogs/`），**不要用 Material 的 `MaterialAlertDialogBuilder`**：

```kotlin
// 简单消息
context.alert(message = "提示")

// 自定义
context.alert {
    setTitle(R.string.title)
    positiveButton(R.string.ok) { dialog, _ -> dialog.dismiss() }
    negativeButton(R.string.cancel)
}
```

- `AlertBuilder<D : DialogInterface>` 定义在 `lib/dialogs/AlertBuilder.kt`，
  提供 `setTitle` / `setMessage` / `setIcon` / `setCustomView` /
  `positiveButton` / `negativeButton` / `neutralButton` / `items` / `onDismiss` 等。
- `Context.selector(...)` 提供列表选择器。
- 需要承载复杂内容、生命周期跟随 Fragment 的对话框，用 `base/BaseDialogFragment.kt`。

### 11.2 自定义 View

- 自研控件统一放 `ui/widget/`，命名成组（如 `ui/widget/text/`、`ui/widget/image/`）。
- View 需要在 XML 中使用，属性声明在 `res/values/attrs.xml`。
- 自定义 View 的 `get*` / `set*` 访问器有 R8 keep 规则保护；
  若新增了通过反射调用的属性方法，请同步 `app/proguard-rules.pro`。
- 绘制密集场景复用 `help/PaintPool.kt` 与 `help/LayoutManager.kt`，避免每次 onDraw 新建对象。

---

## 12. 日志与错误处理

- 应用日志走 `utils/LogUtils.kt`（`LogUtils.d(...)` 等），**不要**直接用 `android.util.Log`
  ——release 构建的 R8 规则会移除 `Log` 的各级调用。
- 需要在设置里展示给用户的日志（如书源调试输出）走 `model/Debug.kt` / `AppLog`，
  与 Logcat 日志是两套。
- 异常类型放 `exception/`；给 JS 侧的「无堆栈」错误用 `NoStackTraceException`。
- 捕获异常时：
  - 明确会失败且可降级的 → `runCatching { }` + 记录；
  - 不应发生的 → 抛出，不要静默吞掉。
- 涉及用户数据的异常信息**不得**包含书源正文、Cookie、token 等敏感内容。

---

## 13. ProGuard / R8

release 构建开启 `minifyEnabled` + `shrinkResources`，**debug 正常不代表 release 正常**。

改动以下内容时必须检查 `app/proguard-rules.pro` 与 `app/cronet-proguard-rules.pro`：

| 改动 | 需要确认 |
| --- | --- |
| 新增反射调用的类 | 补 `-keep` / `-keepclassmembers` |
| 新增 JS 可调用类 | 补 `-keep class ... extends io.legado.app.help.JsExtensions` 或对应规则 |
| 新增 / 修改 Room 实体 | `**.data.entities.**` 已被整体 keep；确认规则仍覆盖 |
| 新增 Gson 序列化对象 | 确认被 keep，否则字段名被改导致备份/恢复失败 |
| 新增 View 自定义访问器 | View 子类的 `get*` / `set*` 有 keep 规则；确认覆盖 |
| 新增嵌套枚举 | 参考 `HighlightStyle` 的 keep 规则（枚举名会被 Gson 依赖） |

其它红线：

- `app/cronetlib/*.jar` 是官方 Cronet 152 的逐字节产物，**不得修改**。
- `app/cronet-loader.gradle` 的 ASM 改写硬校验 SHA-256，升级 Cronet 必须重新审视。

---

## 14. 测试代码

- 单元测试放 `app/src/test/`，仪器测试放 `app/src/androidTest/`。
- 框架：**JUnit4 + Mockito**。仓库**没有** Robolectric、MockK、`kotlinx-coroutines-test`。
  不要在 PR 里引入它们（会牵动依赖与 JDK 21 的 `-javaagent` 配置）。
- 测试类名以 `Test` 结尾，方法名建议用反引号描述行为：

  ```kotlin
  @Test
  fun `source lock rejects concurrent refresh`() { ... }
  ```

- **契约测试**（断言仓库文件内容）是有意为之，不要「顺手重构」掉：

  - `app/src/test/java/io/legado/app/ci/*Test.kt` 断言 `.github/workflows/*.yml` 的文本；
  - 部分测试会 grep Kotlin 源码。

  改了那些文件就必须同步改测试。
- 固件放 `app/src/androidTest/assets/`，**保持逐字节不变**（EPUB 固件的 SHA-256 记录在
  `issue1074-fixtures.md`）。
- Room schema 会被复制进 androidTest 资产，迁移测试据此校验。
- 单元测试必须能在**无设备**环境跑通；需要设备的行为放到 `androidTest`。
- 不要在测试里访问真实网络；需要网络行为的用 `app/src/test/.../help/http/` 下的既有 Mock 手法。

---

## 15. Web 前端

技术栈：Vue 3 + Vite + Element Plus + Pinia，`vue-tsc` 做类型检查，ESLint + Prettier 格式化。

- 源码在 `modules/web/`，**不在 Gradle 构建里**。
- 路由用 hash 模式；新增页面请在 `src/router/` 的对应文件里注册。
- 组件自动导入由 `unplugin-vue-components` / `unplugin-auto-import` 提供；
  `components.d.ts` 与 `auto-imports.d.ts` 是**生成物**，不要手写、不要手改。
- API 基址取值顺序：`VITE_API` → `localStorage['remoteUrl']` → `location.origin`
  （`src/api/axios.ts`）。仓库里**没有** `.env*` 文件。
- 令牌：受保护的接口由拦截器自动附加 `X-Legado-Token`（`src/api/axios.ts` 的
  `protectedSourcePaths`）。新增受保护接口时，**必须**把路径加进这个集合。
- 测试：`node --test`，用例放 `modules/web/tests/`。
- 改动 `modules/web` 后如需进 App，记得把 `modules/web/dist/` 复制到
  `app/src/main/assets/web/vue/`（`scripts/sync.js` 只在 GitHub Actions 里执行）。
- 改了 `.github/workflows/web.yml` 或 `.github/scripts/push-web-assets.sh`，
  必须同步 `app/src/test/java/io/legado/app/ci/WebWorkflowTest.kt`。

---

## 16. 依赖与版本

- 依赖统一走版本目录 `gradle/libs.versions.toml`，**不要**在模块 build.gradle 里写版本号。
- `settings.gradle` 使用 `FAIL_ON_PROJECT_REPOS`，仓库声明只能在 `settings.gradle` 里加。
- 新增依赖前确认：
  - 许可证与 GPL-3.0 兼容；
  - 是否与 R8 兼容（需要 `-keep` / `-dontwarn` 就写进 `proguard-rules.pro`）；
  - 是否引入新的传递依赖冲突（`okhttp`、`kotlin-stdlib`、`kotlin-reflect` 已有显式排除规则）。
- 以下版本被**显式锁定**，升级需在 PR 中说明并回归验证：

  | 依赖 | 版本 | 原因 |
  | --- | --- | --- |
  | `org.jsoup:jsoup` | `1.23.2` | issue #3811 破坏性变更（影响 `AnalyzeByJSoup.kt`、JsoupXpath） |
  | `org.apache.commons:commons-text` | `1.13.1` | 新版用了 API 24 以下缺失的 `Arrays.setAll`，阅读界面崩溃 |
  | `cn.hutool:hutool-crypto` | `5.8.22` | 与 JS 侧加密 API 强绑定 |
  | `com.google.protobuf:protobuf-javalite` | `3.25.9` | — |
  | `androidx.media3` | `1.10.1` | — |

- `.github/dependabot.yml` 只监控 `gradle` / `github-actions` / `modules/web` 的 npm，
  **没有 maven ecosystem**；新增 Maven 依赖需人工维护。

---

## 17. 禁止事项清单

以下操作**不允许**，除非 PR 中明确说明并获得维护者确认：

1. 修改 `app/cronetlib/*.jar` 或绕过 `app/cronet-loader.gradle` 的 SHA-256 校验。
2. 手改 `app/src/main/assets/web/help/js/highlight.min.js`（必须走
   `.github/scripts/build-help-highlight.sh`）。
3. 扩大 `fallbackToDestructiveMigrationFrom(false, 1..9)` 的清库范围。
4. 升级第 16 节列出的锁定版本而不说明原因。
5. 在 `modules/book`（vendored Java 移植版）做现代化重写。
6. 引入 DI 框架、Compose、ktlint / detekt / spotless 等新工具链。
7. 在单元测试中引入 Robolectric / MockK / `kotlinx-coroutines-test`。
8. 放宽访问令牌保护、弱化局域网使用提示或修改 `network_security_config.xml` 的信任范围。
9. 在日志中输出 Cookie、token、书源正文等敏感数据。
10. 修改根目录 `CHANGELOG.md`（已停更；用户可见更新日志是
    `app/src/main/assets/updateLog.md`）。
11. 手工修改 `app/build.gradle` 里的 `version` / `versionCode`（构建时自动计算）。
12. 手工编辑 `modules/web/src/components.d.ts` / `auto-imports.d.ts`（插件生成）。

---

## 18. 提交前自查

- [ ] 只改了与本次目的相关的内容，没有夹带格式化或重命名。
- [ ] 新增文案已加到 `values/strings.xml`（英文）与 `values-zh/strings.xml`（中文）。
- [ ] 新增的 JS 可调用类已补 R8 keep 规则。
- [ ] 改过 Room 实体 / 库结构时，已提升版本号、补迁移、提交 schema JSON。
- [ ] 改过规则语义时，已同步 `ruleHelp.md` / `jsHelp.md`。
- [ ] 改过 `modules/web` 时，已跑 `pnpm test` 与 `pnpm type-check`；
      若需进 App，已同步 `app/src/main/assets/web/vue/`。
- [ ] 改过 `.github/workflows/**` 或 `.github/scripts/**` 时，已同步 `ci/*Test.kt`。
- [ ] 已跑过与改动范围相符的验证命令，并填入 PR 描述的「验证」一栏。
- [ ] 用户可见的行为变更已写入 `app/src/main/assets/updateLog.md` 的**最顶部**分节。
- [ ] 涉及 release 行为的改动已用 release 包验证过。
