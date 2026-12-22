## API Reference

### `MihonKit` (`mihon.kit.MihonKit`)

| Method | Signature | Description |
| :--- | :--- | :--- |
| `initialize` | `(context: Context, customOkHttpClient: OkHttpClient? = null)` | Initializes `Injekt`, `NetworkHelper`, `OkHttpClient`, `Json`, `JavaScriptEngine`, and `LocalSource`. |
| `verifyApkSignature` | `(context, apkFile, expectedFingerprint?): SignatureVerificationResult` | Extracts and validates SHA-256 certificate fingerprints on an APK file. |
| `loadExtensionApk` | `suspend (context, apkFile, expectedSigningFingerprint?): LoadedExtension` | Dynamically loads an uninstalled extension `.apk` via `DelegateLastClassLoader` / `PathClassLoader`. |
| `loadInstalledExtension` | `suspend (context, packageName): LoadedExtension` | Loads an installed extension package by `packageName`. |
| `loadAllInstalledExtensions` | `suspend (context): List<LoadedExtension>` | Discovers and loads all installed Mihon/Tachiyomi extensions. |
| `getSource` | `(sourceId: Long): Source?` | Returns a registered `Source` by ID. |
| `getAllSources` | `(): List<Source>` | Returns all registered `Source` instances. |
| `getAllExtensions` | `(): List<LoadedExtension>` | Returns all loaded extensions. |
| `getConfigurableSource` | `(sourceId: Long): ConfigurableSource?` | Returns `ConfigurableSource` if supported by the source. |
| `getSourcePreferences` | `(sourceId: Long): SharedPreferences?` | Returns scoped `SharedPreferences` (`"source_$id"`). |
| `getPopularManga` | `suspend (sourceId: Long, page: Int = 1): MangasPage` | Fetches popular manga page. |
| `searchManga` | `suspend (sourceId: Long, page: Int = 1, query: String = "", filters: FilterList? = null): MangasPage` | Searches manga with optional query and `FilterList`. |
| `getOkHttpClient` | `(): OkHttpClient` | Returns the configured `OkHttpClient`. |
| `getMangaUpdate` | `suspend (sourceId, manga, chapters, fetchDetails, fetchChapters): SMangaUpdate` | Fetches updated manga details and/or chapter list. |
| `getPageList` | `suspend (sourceId: Long, chapter: SChapter): List<Page>` | Fetches chapter page list. |
| `getImageUrl` | `suspend (sourceId: Long, page: Page): String` | Resolves final image URL if `page.imageUrl` is blank. |
| `getSourceHeaders` | `(sourceId: Long): okhttp3.Headers?` | Returns `HttpSource.headers` for anti-leech image loading. |
| `getImageResponse` | `suspend (sourceId: Long, page: Page, existingSize: Long = 0L): okhttp3.Response` | Executes `HttpSource.getImage` or fallback `OkHttpClient` request. |
| `downloadChapter` | `(sourceId, chapter, outputDir, pages?, saveAsCbz, manga?): Flow<DownloadStatus>` | Downloads a chapter in-process with optional CBZ export. |
| `packageChapterToCbz` | `suspend (chapterDir, targetCbzFile, manga?, chapter?, deleteSourceAfter): File` | Packages a folder of images into `.cbz` with `ComicInfo.xml`. |
| `getDownloadQueueManager` | `(context: Context): DownloadQueueManager` | Returns WorkManager-backed persistent download queue manager. |
| `getDownloadAutomationManager` | `(context: Context): DownloadAutomationManager` | Returns automation manager for pre-downloading, auto-delete, and cache trimming. |
| `getExtensionRepoService` | `(context: Context): ExtensionRepoService` | Returns repository manager for `repo.json` / `index.min.json`. |
| `getPackageInstaller` | `(context: Context): ExtensionPackageInstaller` | Returns physical APK installer/uninstaller (Session, Legacy, Shizuku). |
| `getLocalSource` | `(): LocalSource` | Returns built-in `LocalSource` (`ID = 0L`). |
| `getBackupManager` | `(context: Context): BackupManager` | Returns `.tachibk` GZIP Protobuf backup manager. |
| `calculateFetchInterval` | `(chapters, currentFetchInterval, lastFetchTimestamp, currentTime): FetchIntervalResult` | Computes smart release interval and update readiness. |
| `matchesUpdateFilters` | `(query, fetchIntervalDays, nextFetchTimestamp): Boolean` | Evaluates `fi>` / `nu<` search operators. |

---

## Class Reference

| Class / Object | Package | Purpose |
| :--- | :--- | :--- |
| `MihonKit` | `mihon.kit` | Main SDK facade |
| `ExtensionRepoService` | `mihon.kit.repo` | Repository & catalog management |
| `ExtensionSecurityValidator` | `mihon.kit.security` | SHA-256 APK & package signature verification |
| `ExtensionPackageInstaller` | `mihon.kit.installer` | Session, Legacy, and Shizuku install/uninstall |
| `ChapterDownloader` | `mihon.kit.download` | In-process chapter downloader |
| `DownloadQueueManager` | `mihon.kit.download` | WorkManager persistent download queue |
| `DownloadAutomationManager` | `mihon.kit.download` | Auto-download, auto-delete, and cache trimmer |
| `CbzPacker` | `mihon.kit.download` | `.cbz` archive & `ComicInfo.xml` generator |
| `LocalSource` | `mihon.kit.local` | Built-in local storage `CatalogueSource` (`ID = 0L`) |
| `BackupManager` | `mihon.kit.backup` | `.tachibk` GZIP Protobuf export/import |
| `MihonReader` | `mihon.kit.ui.reader` | Compose manga & webtoon reader |
| `ReaderColorFilter` | `mihon.kit.ui.reader.filter` | Invert, Grayscale, Contrast & Brightness matrices |
| `SpreadTransformer` | `mihon.kit.ui.reader.spread` | Dual-page spread grouping |
| `BorderCropProcessor` | `mihon.kit.ui.reader.crop` | Dynamic white/black margin cropper |
| `ExtensionFilterBottomSheet` | `mihon.kit.ui` | Dynamic Compose filter sheet |
| `ExtensionPreferencesScreen` | `mihon.kit.ui` | Compose wrapper for `ConfigurableSource` |
| `FetchInterval` | `mihon.kit.updates` | Release interval prediction |
| `LibraryUpdateFilterParser` | `mihon.kit.updates` | `fi>` / `nu<` filter parser |

---

## Data Models & Enums

- **Extension & Repo**: `LoadedExtension`, `ExtensionRepo`, `ExtensionRepoDto`, `ExtensionRepoMetaDto`, `AvailableExtension`, `AvailableExtensionSource`, `SignatureVerificationResult` (`Trusted`, `Mismatch`, `Error`)
- **Source API**: `SManga`, `SChapter`, `Page` (`Page.State`: `Queue`, `LoadPage`, `DownloadImage`, `Ready`, `Error`), `MangasPage`, `SMangaUpdate`, `UpdateStrategy` (`ALWAYS_UPDATE`, `ONLY_FETCH_ONCE`), `Filter` (`Header`, `Separator`, `Select`, `Text`, `CheckBox`, `TriState`, `Group`, `Sort`), `FilterList`
- **Downloads & Automation**: `DownloadStatus` (`Queued`, `Downloading`, `Completed`, `Error`), `PageDownloadProgress`, `AutoDeleteMode` (`Never`, `Immediately`, `After24Hours`, `After7Days`)
- **Installer**: `InstallStatus` (`Installing`, `Success`, `Error`), `UninstallStatus` (`Uninstalling`, `Success`, `Error`)
- **Reader**: `ViewerMode` (`Webtoon`, `PagedRtoL`, `PagedLtoR`), `DualPageMode` (`Single`, `DualPage`, `AutoLandscapeDual`), `ReaderFilterMode` (`None`, `Invert`, `Grayscale`, `InvertAndGrayscale`), `ReaderSpread` (`Single`, `Dual`)
- **Backup**: `Backup`, `BackupManga`, `BackupChapter`, `BackupCategory`, `BackupSource`, `BackupHistory`, `BackupTracking`, `BackupExtensionRepo`, `BackupPreference`

---

## Dependencies

Key libraries configured in `gradle/libs.versions.toml` and `mihon-kit/build.gradle.kts`:
- OkHttp (`okhttp-core`, `okhttp-zstd`, `okhttp-brotli`, `okhttp-logging`, `okhttp-dnsOverHttps`)
- Jsoup `1.23.2`
- Kotlinx Coroutines `1.11.0`, Kotlinx Serialization `1.12.0` (JSON & Protobuf)
- Injekt `1.16.1`, RxJava 1.x, QuickJS (`quickjs-java`)
- Jetpack Compose BOM `2026.10.01` (UI, Material 3, Material Icons, Foundation)
- Coil `3.6.3` (`coil-compose`, `coil-network-okhttp`)
- AndroidX Core `1.19.1`, Preference `1.2.1`, WorkManager `2.12.0`
- Shizuku API

---

## Version History & Changelog

### `1.1.0`
- Dynamic in-memory APK loading (`DelegateLastClassLoader` / `PathClassLoader`) & `Injekt` wiring
- `ExtensionRepoService` (`repo.json` & `index.min.json`) & `ExtensionSecurityValidator` (SHA-256)
- `ExtensionPackageInstaller` (Session, Legacy Intent, Shizuku silent install & uninstall)
- `ChapterDownloader`, `DownloadQueueManager` (WorkManager), `CbzPacker` (`ComicInfo.xml`), `DownloadAutomationManager`
- Built-in `LocalSource` (`ID = 0L`) & `.tachibk` Protobuf `BackupManager`
- `MihonReader` (Webtoon, Paged RTL/LTR, Dual-Page spreads, `ReaderColorFilter`, `BorderCropProcessor`, Auto-Scroll, Volume keys)
- `FetchInterval` & `LibraryUpdateFilterParser` (`fi>` / `nu<`)
- Tokenless Maven publishing (`com.github.verizonkert:mihon-kit:1.1.0`)

---

## License and Notices

- **License**: GNU General Public License v3.0 (`GPL-3.0`) — see `LICENSE`.
- **Notices**: Includes software developed by Javier Tomás (Tachiyomi), the Mihon Open Source Project, and Weblate community translators (`NOTICE`).

---

## Mihon Ecosystem & Repositories

MihonKit is compatible with standard Mihon / Tachiyomi extension repositories that publish `repo.json` (or `meta/repo.json`) and `index.min.json` (or `index.json`), such as:

```text
https://raw.githubusercontent.com/keiyoushi/extensions/repo
```

Add repositories with `MihonKit.getExtensionRepoService(context).addRepo(url)` and always verify downloaded APKs against `repo.signingKeyFingerprint`.

---

## FAQ

**Do I need to install extension APKs onto Android to use them?**
No. `MihonKit.loadExtensionApk(context, apkFile)` loads extension DEX bytecode and resources directly in memory via `DelegateLastClassLoader` / `PathClassLoader` without system installation.

**Do I need a GitHub token to add `mihon-kit` in Gradle?**
No. Both the GitHub raw Maven repository (`https://raw.githubusercontent.com/verizonkert/mihon-kit/mvn-repo`) and JitPack are zero-token.

**Why do cover or chapter images fail with HTTP 403 in Coil?**
Many sources require `Referer` or custom `User-Agent` headers. Use `MihonReader` (which injects `MihonKit.getSourceHeaders(sourceId)` automatically) or attach them to Coil's `NetworkHeaders`.

**Why does `ExtensionPreferencesScreen` require a `FragmentActivity`?**
It hosts AndroidX `PreferenceFragmentCompat` inside a `FragmentContainerView` using `FragmentActivity.supportFragmentManager`.

