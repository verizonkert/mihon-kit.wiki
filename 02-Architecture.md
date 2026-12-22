## System Architecture

MihonKit acts as a self-contained host runtime between your Android application and compiled Mihon/Tachiyomi extension APKs:

```
┌──────────────────────────────────────────────────────────────────────┐
│                         Your Android App                             │
│  (Compose UI, Library DB, Coil ImageLoader, ViewModels)              │
└─────────────────────────────────┬────────────────────────────────────┘
                                  │
                                  ▼
┌──────────────────────────────────────────────────────────────────────┐
│                       MihonKit (:mihon-kit)                          │
│  • MihonKit (Facade, Injekt wiring, Source & Extension registries)   │
│  • ExtensionRepoService & ExtensionSecurityValidator                 │
│  • ExtensionPackageInstaller (Session / Legacy / Shizuku)            │
│  • ChapterDownloader / DownloadQueueManager / CbzPacker / Automation │
│  • LocalSource (ID = 0L) & BackupManager (.tachibk Protobuf)         │
│  • MihonReader / ExtensionFilterBottomSheet / ExtensionPreferences   │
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

In `settings.gradle.kts`, the repository is organized into the following Gradle modules:

```text
mihon-kit/
├── mihon-kit/                  # Main Android library SDK (public API, UI, downloader, backup, repo, installer)
├── source-api/                 # Extension contract interfaces & models (Source, SManga, SChapter, Page, Filter)
├── core/
│   ├── common/                 # Networking (OkHttp, DoH, Cloudflare), QuickJS, preferences, RxJava bridge
│   ├── archive/                # Archive reading/writing utilities (ZipWriter, ArchiveReader, EpubReader)
│   └── metro/                  # Metro DI support
├── i18n/                       # Moko resources / localization strings
├── icons/                      # Material Symbols, Custom Material Symbols, Simple Icons (not bundled in mihon-kit AAR)
├── tester-app/                 # Reference Jetpack Compose sample application
├── gradle/                     # Version catalogs (libs.versions.toml, mihon.versions.toml) & build-logic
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

1. **Initialization**: `MihonKit.initialize(context)` registers singletons in `Injekt` (`Context`, `Application`, `NetworkHelper`, `OkHttpClient`, `Json`, `JavaScriptEngine`) and registers `LocalSource` (`ID = 0L`).
2. **Discovery / Parsing**: `PackageManager` reads `<meta-data>` from either an uninstalled APK (`getPackageArchiveInfo`) or an installed package (`getPackageInfo`).
3. **Classloading**: `createExtensionClassLoader()` creates a `DelegateLastClassLoader` (API 26+) or `DelegateLastPathClassLoader` (API < 26) so the extension's bundled libraries take precedence over host app classes while sharing boot/framework classes.
4. **Instantiation**: Each semicolon-separated class in `tachiyomi.extension.class` is instantiated via reflection. If it is a `SourceFactory`, `createSources()` expands it into multiple `Source` instances.
5. **Registration**: Every `Source` is stored in `MihonKit.sourceRegistry` (keyed by `source.id`), and the `LoadedExtension` is stored in `MihonKit.extensionRegistry` (keyed by `packageName`).

---

## Internal Dependencies

`mihon-kit/build.gradle.kts` exposes the following key `api` and `implementation` dependencies:

- **Modules**: `projects.sourceApi`, `projects.core.common`
- **Networking & Parsing**: `okhttp-core`, `okhttp-zstd`, `okhttp-brotli`, `jsoup`
- **Serialization & Async**: `kotlinx-serialization-json`, `kotlinx-serialization-protobuf`, `kotlinx-coroutines`, `injekt`
- **AndroidX & UI**: Jetpack Compose BOM (`ui`, `material3`, `material-icons`, `foundation`), `androidx-core`, `androidx-preference`, `androidx-work`, `coil-compose`, `coil-network-okhttp`
- **System Integration**: `shizuku-api`
