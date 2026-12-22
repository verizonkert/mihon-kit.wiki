Welcome to the **MihonKit** Wiki!

**MihonKit** (`mihon-kit`) is a lightweight, high-performance **Android SDK** to dynamically discover, verify, load, and execute **Mihon / Tachiyomi extension APKs** directly inside any Android application — without requiring the Mihon app or system-wide extension installation.

---

## Key Features

- **Dynamic APK & Device Loading**: Load extensions directly from uninstalled `.apk` files in memory via `DelegateLastClassLoader` / `PathClassLoader`, or scan already-installed extension packages on the device.
- **Extension Repositories & Catalogs**: Built-in `ExtensionRepoService` supporting standard Mihon `repo.json` and `index.min.json` catalogs (e.g., Keiyoushi) with direct APK downloads.
- **Cryptographic APK Verification**: SHA-256 certificate fingerprint extraction and validation (`ExtensionSecurityValidator`) against repository signing keys.
- **Physical Package Installer**: Supports all three Mihon installer modes — `PackageInstaller.Session`, Legacy Intent, and silent background **Shizuku** install/uninstall.
- **Unified Source API**: Browse popular/latest manga, search with dynamic filters, fetch metadata/chapters, resolve two-stage page URLs, and inject anti-leech `Headers`.
- **Jetpack Compose UI Components**:
  - `MihonReader` with Webtoon, Paged RTL/LTR, Dual-Page spreads, Color Filters, Border Cropping, Auto-Scroll, and Volume Key navigation.
  - `ExtensionFilterBottomSheet` for dynamic extension filter trees.
  - `ExtensionPreferencesScreen` for `ConfigurableSource` settings.
- **Offline Downloads & CBZ Export**: In-process `Flow<DownloadStatus>` (`ChapterDownloader`), persistent WorkManager queue (`DownloadQueueManager`), `CbzPacker` with `ComicInfo.xml`, and `DownloadAutomationManager`.
- **Local Manga & `.tachibk` Backups**: Built-in `LocalSource` (`ID = 0L`) for `.cbz`, `.zip`, `.epub`, and folders, plus GZIP Protobuf `BackupManager` compatible with Mihon/Tachiyomi.

---

## Quick Navigation

| Section | Topic |
| :--- | :--- |
| [01. Introduction](01-Introduction) | What MihonKit is, why use it, use cases, supported extensions, and compatibility |
| [02. Architecture](02-Architecture) | System architecture, project structure, `:mihon-kit`, `:source-api`, `:core:common`, lifecycle |
| [03. Installation & Setup](03-Installation-and-Setup) | Requirements, Gradle & Maven setup, dependencies, `AndroidManifest.xml`, ProGuard/R8 |
| [04. Extension System](04-Extension-System) | Extension APK structure, manifest metadata, single-source vs. `SourceFactory` |
| [05. Extension Loading & Runtime](05-Extension-Loading-and-Runtime) | Discovering installed extensions, loading APKs, `Injekt` wiring, error handling |
| [06. Extension Repository System](06-Extension-Repository-System) | `ExtensionRepoService`, `repo.json`, `index.min.json`, APK downloads & verification |
| [07. Source API](07-Source-API) | `Source`, `CatalogueSource`, `HttpSource`, `ResolvableSource`, headers & preferences |
| [08. Browsing & Filtering](08-Browsing-and-Filtering) | Popular/latest/search, `FilterList`, `Filter` types, `ExtensionFilterBottomSheet` |
| [09. Manga & Chapter Data](09-Manga-and-Chapter-Data) | `SManga`, `SChapter`, `SMangaUpdate`, status codes, numbering & scanlators |
| [10. Reader System](10-Reader-System) | `MihonReader`, viewer modes, dual-page spreads, color filters, border crop, gestures |
| [11. Download System](11-Download-System) | `ChapterDownloader`, `DownloadStatus`, WorkManager queue, `CbzPacker`, automation |
| [12. Extension Preferences](12-Extension-Preferences) | `ConfigurableSource`, `PreferenceScreen`, `ExtensionPreferencesScreen`, `SharedPreferences` |
| [13. Package Installation](13-Package-Installation) | `ExtensionPackageInstaller`: Session API, Legacy Intent, Shizuku silent install/uninstall |
| [14. Local Manga](14-Local-Manga) | `LocalSource` (`ID = 0L`), `.cbz`/`.zip`/`.epub`/folders, `ComicInfo.xml` |
| [15. Backup & Restore](15-Backup-and-Restore) | `BackupManager`, `.tachibk` GZIP Protobuf format, export/import & models |
| [16. Development & Testing](16-Development-and-Testing) | Building from source, `tester-app`, debugging extensions, testing APIs & downloads |
| [17. Security & Limitations](17-Security-and-Limitations) | Trust model, SHA-256 verification, permissions, network security, known limits |
| [18. Integration Guide](18-Integration-Guide) | End-to-end Android integration: `Application`, Compose, Coil, custom `OkHttpClient` |
| [19. References](19-References) | Public API reference, classes, methods, data models, enums, dependencies & license |

---

## Supported Capabilities

| Capability | Module / Entry Point | Status |
| :--- | :--- | :---: |
| Dynamic In-Memory APK Loading | `MihonKit.loadExtensionApk` | Ready |
| Installed Extension Discovery | `MihonKit.loadAllInstalledExtensions` | Ready |
| Online Extension Repositories | `MihonKit.getExtensionRepoService` | Ready |
| SHA-256 Signature Verification | `MihonKit.verifyApkSignature` | Ready |
| Physical Install / Uninstall | `MihonKit.getPackageInstaller` | Ready |
| Browse, Search & Dynamic Filters | `MihonKit.getPopularManga` / `ExtensionFilterBottomSheet` | Ready |
| Compose Manga & Webtoon Reader | `MihonReader` | Ready |
| Offline Downloads & CBZ Export | `ChapterDownloader` / `DownloadQueueManager` / `CbzPacker` | Ready |
| Local Manga Source (`ID = 0L`) | `MihonKit.getLocalSource` | Ready |
| `.tachibk` Backup & Restore | `MihonKit.getBackupManager` | Ready |
| Smart Update Intervals (`FetchInterval`) | `MihonKit.calculateFetchInterval` | Ready |
