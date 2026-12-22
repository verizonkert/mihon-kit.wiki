## System Architecture

MihonKit acts as a headless extension engine between your Android application and compiled Mihon/Tachiyomi extension APKs:

```
┌──────────────────────────────────────────────────────────────────────┐
│                         Your Android App                             │
│  (Your UI: Compose / Views, Library DB, Reader, Trackers, Coil)      │
└─────────────────────────────────┬────────────────────────────────────┘
                                  │
                                  ▼
┌──────────────────────────────────────────────────────────────────────┐
│                       MihonKit (:mihon-kit)                          │
│  • MihonKit (Facade, Injekt wiring, Lifecycle, SourceResult/State)   │
│  • ExtensionRepoService & ExtensionSecurityValidator                 │
│  • ExtensionPackageInstaller (Session / Legacy / Shizuku)            │
│  • ChapterDownloader & CbzPacker (Headless Coroutines + OkHttp)      │
└──────────────┬───────────────────────────────────┬───────────────────┘
               │                                   │
               ▼                                   ▼
┌──────────────────────────────┐     ┌─────────────────────────────────┐
│     :source-api              │     │         :core:common            │
│  • Source / CatalogueSource  │     │  • NetworkHelper & OkHttp 5     │
│  • HttpSource / Resolvable   │     │  • CloudflareInterceptor        │
│  • ConfigurableSource        │     │  • JavaScriptEngine (QuickJS)   │
│  • SManga / SChapter / Page  │     │  • AndroidPreferenceStore       │
│  • Filter / FilterList       │     │  • DohProviders / CookieJar     │
└──────────────────────────────┘     └─────────────────────────────────┘
               ▲
               │ loaded via DelegateLastClassLoader / PathClassLoader
┌──────────────┴───────────────────────────────────────────────────────┐
│                  Mihon / Tachiyomi Extension APK                     │
│  AndroidManifest <meta-data> + DEX classes (Source / SourceFactory)  │
└──────────────────────────────────────────────────────────────────────┘
```

---

## Project Structure

```text
mihon-kit/
├── mihon-kit/                  # Headless Android Extension SDK (runtime, repos, installer, downloader)
├── source-api/                 # Extension contract interfaces & models (Source, SManga, SChapter, Page, Filter)
├── core/
│   ├── common/                 # Networking (OkHttp, DoH, Cloudflare), QuickJS, preferences, RxJava bridge
│   ├── archive/                # Archive reading/writing utilities
│   └── metro/                  # Metro DI support
├── i18n/                       # Moko resources / localization strings
├── gradle/                     # Version catalogs & build-logic
├── build.gradle.kts            # Root Gradle configuration & LocalRepo maven-publish setup
└── settings.gradle.kts         # Module includes & JitPack/Maven repositories
```

---

## Core Module

The `:core:common` module (published as `com.github.verizonkert:core-common`) provides the foundational runtime services required by Mihon extensions:

- **`NetworkHelper` & `NetworkPreferences`**: Configures `OkHttpClient` with `AndroidCookieJar`, `UserAgentInterceptor`, `CloudflareInterceptor`, `RateLimitInterceptor`, `SpecificHostRateLimitInterceptor`, Brotli, and DNS-over-HTTPS (`DohProviders`, defaulting to `PREF_DOH_CLOUDFLARE` in `MihonKit.initialize`).
- **`JavaScriptEngine`**: Embeds `quickjs-java` so extensions can evaluate obfuscated JavaScript challenges and DOM scripts headlessly.
- **`AndroidPreferenceStore`**: Bridges `SharedPreferences` to extension preferences.
- **Coroutines & RxJava**: Bridges legacy RxJava 1.x `Observable` calls to Kotlin `suspend` functions (`awaitSingle()`).

---

## Source API Module

The `:source-api` module (published as `com.github.verizonkert:source-api`) defines the binary-compatible contracts that all Mihon extensions implement:

- **Interfaces**: `Source`, `CatalogueSource`, `ConfigurableSource`, `SourceFactory`, `UnmeteredSource`
- **Online Base Classes**: `HttpSource`, `ParsedHttpSource`, `ResolvableSource`
- **Data Models**: `SManga`, `SMangaImpl`, `SMangaUpdate`, `SChapter`, `SChapterImpl`, `Page`, `MangasPage`, `UpdateStrategy`
- **Filters**: `Filter<T>` (`Header`, `Separator`, `Select`, `Text`, `CheckBox`, `TriState`, `Group`, `Sort`) and `FilterList`

---

## Extension Loading Lifecycle

1. **Initialization**: `MihonKit.initialize(context)` registers singletons in `Injekt` (`Context`, `Application`, `NetworkHelper`, `OkHttpClient`, `Json`, `JavaScriptEngine`).
2. **Discovery & Compatibility**: `PackageManager` reads `<meta-data>` and `ExtensionCompatibility` validates `tachiyomix.extensionLib` (`1.2..1.9`).
3. **Classloading**: `createExtensionClassLoader()` creates a `DelegateLastClassLoader` (API 26+) or `DelegateLastPathClassLoader` (API < 26).
4. **Instantiation**: `instantiateSources()` instantiates each `Source` or `SourceFactory` class and classifies any missing dependency or linkage error into `ExtensionLoadFailure`.
5. **Registration & Unload**: Sources and `ClassLoader` references are tracked in `sourceRegistry`, `extensionRegistry`, and `runtimeRegistry`, and can be cleanly released via `unloadExtension(packageName)` or `unloadAllExtensions()`.

---

## Internal Dependencies

`mihon-kit/build.gradle.kts` exposes a lean, UI-free dependency set:

- **Modules**: `projects.sourceApi`, `projects.core.common`
- **Networking & Parsing**: `okhttp-core`, `okhttp-zstd`, `okhttp-brotli`, `jsoup`
- **Serialization & Async**: `kotlinx-serialization-json`, `kotlinx-serialization-protobuf`, `kotlinx-coroutines`, `injekt`
- **Android & System Integration**: `androidx-core`, `shizuku-api`
