Welcome to the **MihonKit** Wiki!

**MihonKit** (`mihon-kit`) is a lightweight, **headless (non-UI) Android Extension SDK** to discover, verify, install, load, and execute **Mihon / Tachiyomi extension APKs** inside any Android application — with zero Compose, Coil, or Jetpack WorkManager dependencies.

---

## Key Features

- **Dynamic APK & Device Loading**: Load extensions from uninstalled `.apk` files via `DelegateLastClassLoader` / `PathClassLoader`, or scan installed extension packages on the device.
- **Extension Lifecycle & Diagnostics**: `unloadExtension`, `unloadAllExtensions`, `reloadExtensionApk`, `reloadInstalledExtension`, `libVersion` compatibility validation (`1.2..1.9`), `ExtensionRuntimeException` crash isolation, and `loadAllInstalledExtensionsWithDiagnostics`.
- **Extension Repositories & Trust**: `ExtensionRepoService` (`repo.json`, `index.min.json`) with URL validation, priority ordering, health checks (`RepoHealthStatus`), update detection (`findAvailableUpdates`), and trusted SHA-256 fingerprint management.
- **Cryptographic APK Verification**: SHA-256 certificate fingerprint extraction and validation (`ExtensionSecurityValidator`).
- **Physical Package Installer**: `ExtensionPackageInstaller` supporting `PackageInstaller.Session`, Legacy Intent, and silent **Shizuku** install/uninstall.
- **Unified Source API**: `SourceResult<T>` (`Success` / `Error`), `SourceCapabilities`, `SourceState`, `FilterSerializer`, `TypedSourcePreferences`, `getImageUrl(..., forceRefresh, maxRetries)`, anti-leech `Headers`, and `getImageResponse`.
- **Headless Chapter Downloader**: Pure-Kotlin `ChapterDownloader` with `DownloadConfig`, configurable concurrency, exponential-backoff retries, HTTP 206 partial resume, `DownloadStorageChecker`, cancellation `.tmp` cleanup, and `CbzPacker` (`ComicInfo.xml`).

---

## Quick Navigation

| Section | Topic |
| :--- | :--- |
| [01. Introduction](01-Introduction) | What MihonKit is, why use a headless extension SDK, supported extensions, compatibility |
| [02. Architecture](02-Architecture) | System architecture, project structure, `:mihon-kit`, `:source-api`, `:core:common`, lifecycle |
| [03. Installation & Setup](03-Installation-and-Setup) | Requirements, Gradle & Maven setup, dependencies, `AndroidManifest.xml`, ProGuard/R8 |
| [04. Extension System](04-Extension-System) | Extension APK structure, manifest metadata, single-source vs. `SourceFactory` |
| [05. Extension Loading & Runtime](05-Extension-Loading-and-Runtime) | Loading, `unload`/`reload`, `libVersion` checks, crash isolation, and diagnostics |
| [06. Extension Repository System](06-Extension-Repository-System) | `ExtensionRepoService`, `repo.json`, `index.min.json`, priority, health, updates, trust |
| [07. Source API](07-Source-API) | `SourceResult`, `SourceCapabilities`, `SourceState`, image URLs, headers & typed prefs |
| [08. Browsing & Filtering](08-Browsing-and-Filtering) | Popular/latest/search, `FilterList`, `Filter` types, `FilterSerializer` |
| [09. Manga & Chapter Data](09-Manga-and-Chapter-Data) | `SManga`, `SChapter`, `SMangaUpdate`, metadata normalization & chapter deduplication |
| [11. Download System](11-Download-System) | `ChapterDownloader`, `DownloadConfig`, concurrency, retries, resume, storage check, CBZ |
| [12. Extension Preferences](12-Extension-Preferences) | `ConfigurableSource`, `TypedSourcePreferences`, reading/updating source settings |
| [13. Package Installation](13-Package-Installation) | `ExtensionPackageInstaller`: Session API, Legacy Intent, Shizuku silent install/uninstall |
| [16. Development & Testing](16-Development-and-Testing) | Building from source, unit tests (`testDebugUnitTest`), debugging & troubleshooting |
| [17. Security & Limitations](17-Security-and-Limitations) | Trust model, SHA-256 verification, permissions, network security, known limits |
| [18. Integration Guide](18-Integration-Guide) | End-to-end Android integration: `Application`, `SourceResult`, Coil/Glide headers, `OkHttpClient` |
| [19. References](19-References) | Public API reference, classes, methods, data models, enums, dependencies & license |
| [Ecosystem & Repos](Ecosystem-and-Repos) | Community Mihon repositories (`index.pb` / `index.min.json`) & compatible apps |
