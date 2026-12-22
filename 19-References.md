## API Reference

### `MihonKit` (`mihon.kit.MihonKit`)

| Method | Signature | Description |
| :--- | :--- | :--- |
| `initialize` | `(context: Context, customOkHttpClient: OkHttpClient? = null)` | Initializes `Injekt`, `NetworkHelper`, `OkHttpClient`, `Json`, and `JavaScriptEngine`. |
| `verifyApkSignature` | `(context, apkFile, expectedFingerprint?): SignatureVerificationResult` | Extracts and validates SHA-256 certificate fingerprints on an APK file. |
| `loadExtensionApk` | `suspend (context, apkFile, expectedSigningFingerprint?): LoadedExtension` | Loads an uninstalled `.apk` via `DelegateLastClassLoader` / `PathClassLoader` with `libVersion` checks. |
| `loadInstalledExtension` | `suspend (context, packageName): LoadedExtension` | Loads an installed extension package by `packageName`. |
| `loadAllInstalledExtensions` | `suspend (context): List<LoadedExtension>` | Discovers and loads all installed Mihon/Tachiyomi extensions. |
| `loadAllInstalledExtensionsWithDiagnostics` | `suspend (context): ExtensionBatchLoadResult` | Loads installed extensions and returns per-package `ExtensionLoadFailure` diagnostics. |
| `unloadExtension` | `(packageName: String): Boolean` | Unloads an extension, removes its sources, and closes its `ClassLoader`. |
| `unloadAllExtensions` | `()` | Unloads all loaded extensions and releases their `ClassLoader`s. |
| `reloadExtensionApk` / `reloadInstalledExtension` | `suspend (...) : LoadedExtension` | Unloads and reloads an extension. |
| `getLoadFailures` / `clearLoadFailures` | `(): List<ExtensionLoadFailure>` / `()` | Inspects or clears recorded load failures. |
| `getSource` / `getAllSources` / `getAllExtensions` | `(...)` | Looks up registered `Source`s and `LoadedExtension`s. |
| `getSourceCapabilities` | `(sourceId: Long): SourceCapabilities?` | Returns capabilities and normalized language for a source. |
| `getSourceState` | `(sourceId: Long): SourceState` | Returns runtime availability (`UNKNOWN`, `AVAILABLE`, `DEGRADED`, `UNAVAILABLE`) and error state. |
| `getNormalizedSourceLanguage` | `(sourceId: Long): String?` | Returns normalized ISO language code. |
| `getConfigurableSource` / `getSourcePreferences` / `getTypedSourcePreferences` | `(sourceId: Long)` | Accesses `ConfigurableSource` and raw or typed `SharedPreferences`. |
| `serializeFilters` / `restoreFilters` | `(filters, ...) ` | Serializes and restores `FilterList` states to/from JSON. |
| `getPopularManga` / `getPopularMangaResult` | `suspend (sourceId, page): MangasPage / SourceResult<MangasPage>` | Fetches popular manga page. |
| `getLatestUpdates` / `getLatestUpdatesResult` | `suspend (sourceId, page): MangasPage / SourceResult<MangasPage>` | Fetches latest updates page. |
| `searchManga` / `searchMangaResult` | `suspend (sourceId, page, query, filters?): MangasPage / SourceResult<MangasPage>` | Searches manga with query and `FilterList`. |
| `getMangaUpdate` / `getMangaUpdateResult` | `suspend (sourceId, manga, ...)` | Fetches updated manga details and chapter list (with optional normalization/deduplication). |
| `getPageList` / `getPageListResult` | `suspend (sourceId, chapter)` | Fetches chapter page list. |
| `getImageUrl` / `getImageUrlResult` | `suspend (sourceId, page, forceRefresh, maxRetries)` | Resolves image URL with optional refresh and retries. |
| `getSourceHeaders` | `(sourceId: Long): okhttp3.Headers?` | Returns `HttpSource.headers` for anti-leech image loading. |
| `getImageResponse` | `suspend (sourceId, page, existingSize): okhttp3.Response` | Executes `HttpSource.getImage` or fallback `OkHttpClient` request. |
| `downloadChapter` | `(sourceId, chapter, outputDir, pages?, saveAsCbz, manga?): Flow<DownloadStatus>` | Downloads a chapter headlessly with optional CBZ export. |
| `packageChapterToCbz` | `suspend (chapterDir, targetCbzFile, manga?, chapter?, deleteSourceAfter): File` | Packages a folder of images into `.cbz` with `ComicInfo.xml`. |
| `getExtensionRepoService` | `(context: Context): ExtensionRepoService` | Returns repository manager for `repo.json` / `index.min.json`. |
| `getPackageInstaller` | `(context: Context): ExtensionPackageInstaller` | Returns physical APK installer/uninstaller (Session, Legacy, Shizuku). |

---

## Class Reference

| Class / Object | Package | Purpose |
| :--- | :--- | :--- |
| `MihonKit` | `mihon.kit` | Main Extension SDK facade |
| `ExtensionRepoService` | `mihon.kit.repo` | Repository & catalog management |
| `ExtensionSecurityValidator` | `mihon.kit.security` | SHA-256 APK & package signature verification |
| `ExtensionPackageInstaller` | `mihon.kit.installer` | Session, Legacy, and Shizuku install/uninstall |
| `ChapterDownloader` | `mihon.kit.download` | Headless chapter downloader (concurrency, retries, HTTP 206 resume) |
| `DownloadStorageChecker` | `mihon.kit.download` | Pre-download free disk space checks |
| `CbzPacker` | `mihon.kit.download` | `.cbz` archive & `ComicInfo.xml` generator |
| `FilterSerializer` | `mihon.kit.model` | JSON serialization/restoration for `FilterList` |
| `TypedSourcePreferences` | `mihon.kit.model` | Type-safe `SharedPreferences` wrapper |
| `ExtensionCompatibility` | `mihon.kit.model` | `tachiyomix.extensionLib` version validator (`1.2..1.9`) |

---

## Data Models & Enums

- **Extension & Diagnostics**: `LoadedExtension`, `ExtensionLoadFailure`, `ExtensionFailureReason`, `ExtensionBatchLoadResult`, `ExtensionLoadException`, `ExtensionRuntimeException`, `SignatureVerificationResult` (`Trusted`, `Mismatch`, `Error`)
- **Repository**: `ExtensionRepo`, `ExtensionRepoDto`, `ExtensionRepoMetaDto`, `AvailableExtension`, `AvailableExtensionSource`, `RepoHealthStatus` (`HEALTHY`, `UNREACHABLE`, `INVALID_RESPONSE`, `PARSE_ERROR`), `RepoRefreshResult`, `RepoCatalogRefreshResult`, `ExtensionUpdateInfo`
- **Source API**: `SourceResult` (`Success`, `Error`), `SourceCapabilities`, `SourceState`, `SourceAvailability` (`UNKNOWN`, `AVAILABLE`, `DEGRADED`, `UNAVAILABLE`), `SManga`, `SChapter`, `Page`, `MangasPage`, `SMangaUpdate`, `UpdateStrategy`, `Filter`, `FilterList`
- **Downloads**: `DownloadStatus` (`Queued`, `Downloading`, `Completed`, `Error`), `DownloadConfig`, `DownloadRetryPolicy`, `InsufficientStorageException`, `PageDownloadProgress`
- **Installer**: `InstallStatus` (`Installing`, `Success`, `Error`), `UninstallStatus` (`Uninstalling`, `Success`, `Error`)

---

## Dependencies

Key libraries in `mihon-kit/build.gradle.kts`:
- OkHttp (`okhttp-core`, `okhttp-zstd`, `okhttp-brotli`, `okhttp-logging`, `okhttp-dnsOverHttps`)
- Jsoup `1.23.2`
- Kotlinx Coroutines `1.11.0`, Kotlinx Serialization `1.12.0` (JSON & Protobuf)
- Injekt `1.16.1`, RxJava 1.x, QuickJS (`quickjs-java`)
- AndroidX Core `1.19.1`, Shizuku API

---

## License and Notices

- **License**: GNU General Public License v3.0 (`GPL-3.0`) — see `LICENSE`.
- **Notices**: Includes software developed by Javier Tomás (Tachiyomi), the Mihon Open Source Project, and Weblate community translators (`NOTICE`).

---

## FAQ

**Is MihonKit a full manga reader UI?**
No. MihonKit is a **headless (non-UI) Extension SDK** with zero Compose, Coil, or Jetpack WorkManager dependencies. Your app provides the UI, database, and reader, while MihonKit discovers, verifies, loads, and executes Mihon extensions.

**Do I need to install extension APKs onto Android to use them?**
No. `MihonKit.loadExtensionApk(context, apkFile)` loads extension DEX bytecode and resources directly in memory via `DelegateLastClassLoader` / `PathClassLoader`.

**Do I need a GitHub token to add `mihon-kit` in Gradle?**
No. Both the GitHub raw Maven repository (`https://raw.githubusercontent.com/verizonkert/mihon-kit/mvn-repo`) and JitPack are zero-token.
