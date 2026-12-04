# AGENTS.md

Legado — Android novel reader (Kotlin). The per-package READMEs under
`app/src/main/java/io/legado/app/**` are stale directory indexes, not conventions. Trust code,
Gradle scripts, and `.github/workflows/` instead.

## Layout

| Path | What it is |
| --- | --- |
| `app/` | The only real app module. `applicationId com.legado.app`, namespace `io.legado.app`. |
| `modules/rhino/` | JS engine bindings (namespace `com.script`) over the vendored `org.htmlunit:htmlunit-core-js` fork. |
| `modules/book/` | Vendored **Java** fork of epublib/umdlib (namespace `me.ag2s`). Do not modernize or rewrite it. |
| `modules/web/` | Vue 3 + Vite web UI. **Not in `settings.gradle`** — it is a standalone pnpm project. |

One flavor (`app`) × `debug`/`release` → variants `appDebug`, `appRelease`. Release appends
`'.release'` to the applicationId, debug `'.debug'`.

## Toolchain

JDK 21 (`jvmToolchain` + `compileOptions`), Gradle 8.14.4 wrapper, AGP 8.13.2, Kotlin 2.4.20,
compileSdk/targetSdk 36, minSdk 23 (app) / 21 (libraries). `local.properties` must contain a valid
`sdk.dir`. `settings.gradle` sets `FAIL_ON_PROJECT_REPOS` — declare repositories only there.

## Commands

Use `gradlew.bat` on Windows; CI uses `./gradlew`.

```bash
# unit tests (same task CI runs)
gradlew :app:testAppReleaseUnitTest
# one test class / one test method
gradlew :app:testAppReleaseUnitTest --tests "io.legado.app.help.SourceLockTest"

# build
gradlew :app:assembleAppDebug
gradlew :app:assembleAppRelease
gradlew :app:assembleAppRelease -ParmOnly=true   # arm-only ABIs (arm64-v8a, armeabi-v7a)

# instrumented tests (needs a running emulator/device)
gradlew :app:assembleAppDebugAndroidTest
gradlew :app:connectedAppDebugAndroidTest
gradlew :app:connectedAppDebugAndroidTest -Pandroid.testInstrumentationRunnerArguments.class=io.legado.app.ui.book.read.ContentEditSearchTest
```

No ktlint/detekt/spotless exists. Android Lint is configured (`checkDependencies = true`,
`MissingTranslation` disabled) but is **not** run in CI.

## Testing quirks

- Unit tests are JUnit4 + Mockito only — **no Robolectric, no MockK, no `kotlinx-coroutines-test`**.
  Mockito's inline mock maker is attached as an explicit `-javaagent` for Java 21 (`app/build.gradle`).
- Many "unit tests" are **contract tests that read repository files as text**: `app/src/test/java/io/legado/app/ci/*Test.kt`
  assert on the contents of `.github/workflows/*.yml`, and some `.../ui/book/read/page/*SourceTest.kt`
  grep Kotlin sources. Editing those workflow files or scripts can break `:app:testAppReleaseUnitTest`.
- Instrumented fixtures live in `app/src/androidTest/assets/` (EPUB/PDF/SVG/JSON). The EPUB fixtures'
  provenance and SHA-256 are documented in `app/src/androidTest/assets/issue1074-fixtures.md` — keep
  those files byte-identical.
- Room schemas are copied into the androidTest assets, so `MigrationTest` validates against the
  exported schema JSON.

## Room / database

`app/src/main/java/io/legado/app/data/AppDatabase.kt` — `version = 113`, `exportSchema = true`.
Changing an entity requires **all three**:

1. bump `@Database(version = ...)`;
2. add the matching `AutoMigration(from, to)` in `AppDatabase.kt`, or a manual `Migration` in
   `DatabaseMigrations.kt` (and register it in that file's `migrations` array);
3. commit the new `app/schemas/io.legado.app.data.AppDatabase/<version>.json`.

`fallbackToDestructiveMigrationFrom(false, 1..9)` wipes the DB for users on v9 or older.
`appDb` is built with `.allowMainThreadQueries()` — do not assume main-thread safety.

## Book-source rules and the JS engine

- Rule parsing: `model/analyzeRule/AnalyzeRule.kt` is the entry point; `RuleAnalyzer.kt` splits the
  `@@` / `##` / `&&` rule syntax; `AnalyzeByJSoup` / `AnalyzeByXPath` / `AnalyzeByJSonPath` /
  `AnalyzeByRegex` are the dispatchers.
- JS execution **must** go through `modules/rhino/.../RhinoScriptEngine.kt` (`eval` / `evalSuspend` /
  `compile`; `doTopCall` gates on `allowScriptRun`). Never drive Rhino's raw `Context` directly.
- The JS-facing app API is `help/JsExtensions.kt`. R8 keeps exactly `* extends io.legado.app.help.JsExtensions`
  (`app/proguard-rules.pro`), so **new JS-callable classes need an explicit keep rule** or they vanish
  in release builds.
- Rhino cannot pass `null` or Kotlin enums into Java methods, which is why the crypto helpers expose
  overloads (`ByteArray`/`String`, `usePublicKey: Boolean?`) — see `help/crypto/README.md`.
- Single-file JS sources use a separate engine: `model/jsSource/JsSourceEngine.kt`
  (`BookSource.mainJs`, `BookSource.isJsSource()`).

## Web server, MCP, and the Vue UI

- HTTP server: `web/HttpServer.kt` (NanoHTTPD), started by `service/WebService.kt`, port
  `PreferKey.webPort` (default **1122**); the WebSocket server listens on `port + 1`. JSON controllers
  live in `api/controller/*` — `HttpServer.kt` only routes.
- MCP server: `service/McpService.kt` (Ktor CIO), path `/mcp`, port `AppConfig.mcpPort`
  (default **1236**), tools in `web/mcp/McpToolServer.kt`.
- Access-token protection is **on by default**: source-write, search, debug, HTTP-log and MCP
  endpoints require the `X-Legado-Token` header; WebSocket clients send
  `Sec-WebSocket-Protocol: legado, legado.token.<base64url>` during the upgrade handshake.
  See `api.md`.
- The deployed UI is the Android asset copy at `app/src/main/assets/web/` (served by
  `web/utils/AssetsWeb.kt`) — not `modules/web/`.

### Web asset pipeline (easy to get wrong)

`modules/web` builds with Vite into `modules/web/dist`. The copy into
`app/src/main/assets/web/vue/` happens in `modules/web/scripts/sync.js`, which **aborts unless
`GITHUB_ENV` is set** (i.e. GitHub Actions only). Locally, `pnpm build` therefore leaves the app
assets stale — copy `dist/` into `app/src/main/assets/web/vue/` yourself if the change must reach
the app. The built assets and `modules/web/src/components.d.ts` are committed by CI
(`.github/workflows/web.yml`).

`modules/web` uses pnpm 9 / Node ≥ 20: `pnpm dev` (Vite on :8080, and it needs the app's web service
running as backend), `pnpm test` (`node --test`, tests in `modules/web/tests/`), `pnpm type-check`
(`vue-tsc`), `pnpm build` = `test && build-only && type-check && sync`.

## Pinned / vendored artifacts — do not regenerate casually

- `app/cronetlib/*.jar` — official Cronet **152** jars committed byte-for-byte. `app/cronet-loader.gradle`
  patches `cronet_impl_native_java.jar` with ASM at build time and **hard-fails** unless the jar's
  SHA-256 matches a pinned value, so upgrading Cronet requires re-reviewing that patch. Update via
  `gradlew app:downloadCronet` after changing `CronetVersion` in `gradle.properties`
  (see `.github/workflows/cronet.yml`).
- `app/src/main/assets/web/help/js/highlight.min.js` — rebuilt only by
  `.github/scripts/build-help-highlight.sh`, which verifies an exact upstream commit and SHA-256.
- `third_party/maven/org.htmlunit/htmlunit-core-js/5.3.0-legado.4/` — the Rhino fork, resolved from a
  local Maven repo declared in `settings.gradle`.
- `gradle/libs.versions.toml` pins several versions that must **not** be bumped casually: jsoup
  `1.23.2` (issue #3811 breaking change), `commons-text` `1.13.1` (crashes below API 24), hutool,
  protobuf, media3. Read the comments in that file before changing any version.

## R8 / ProGuard

Release builds use `minifyEnabled true` + `shrinkResources`. Release-only breakage is invisible in
debug builds — check `app/proguard-rules.pro` and `app/cronet-proguard-rules.pro` whenever you add a
class reached reflectively, from JS, from Room, or from Gson.

## Conventions

- Commits are Conventional Commits with a scope and PR number: `fix(reader): ...`,
  `feat(webdav): ...`, `test(database): ...`, usually ending `(#1445)`. Message language is mixed
  Chinese/English; match the surrounding history.
- The user-facing changelog is `app/src/main/assets/updateLog.md` — newest section first, formatted as
  `**YYYY/MM/DD**` followed by `- ` bullets. Root `CHANGELOG.md` is stale (2022); do not edit it.
  CI extracts the newest section via `.github/scripts/extract-latest-update.sh`.
- `app/build.gradle` derives the version at build time: `versionName` = `3.<yyMMddHH>` in GMT+8 and
  `versionCode` = `37540 + <commits since 9639f02>`. Never hand-edit either; just commit.
- There is **no DI framework**. Wiring is manual globals: `appCtx` (Splitties), `appDb`,
  `okHttpClient` (`help/http/HttpHelper.kt`), `defaultSharedPreferences`, and LiveEventBus for events.
- Launch coroutines from `BaseViewModel.execute {}` (`base/BaseViewModel.kt`), which defaults to
  `viewModelScope`. The legacy `help/coroutine/Coroutine.kt` wrapper defaults to a static `MainScope()`
  and leaks.
- `base/BaseActivity.kt` is generic over `VB : ViewBinding` with an abstract `binding` val; use the
  `viewBinding(...)` delegate in `utils/viewbindingdelegate/` instead of manual binding fields.
- Dialogs use the in-house DSL `lib/dialogs/AlertBuilder.kt` (`alert { }`), not Material's.
- `utils/` is the app's standard library (~80 extension files) — check it before adding a helper.
