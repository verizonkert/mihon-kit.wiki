## What is MihonKit?

**MihonKit** (`com.github.verizonkert:mihon-kit`) is a standalone Android SDK that brings the **Mihon / Tachiyomi** extension ecosystem into any custom Android application. It provides the complete runtime environment that Mihon extensions expect—including `Injekt` dependency wiring, `OkHttp` networking with Cloudflare/DoH/Brotli/Zstd support, `QuickJS` JavaScript execution, `RxJava` coroutine bridging, dynamic APK classloading, and ready-to-use Jetpack Compose UI components.

---

## Why MihonKit?

Building a manga or comic reader from scratch typically requires either writing and maintaining dozens of fragile site scrapers or forking the entire Mihon application. MihonKit solves this by decoupling the extension runtime, repository system, downloader, reader, and backup engine into a clean, embeddable library:

- **No Host App Dependency**: Run extensions directly from `.apk` files in app storage without requiring the user to install Mihon or even install extension APKs onto Android.
- **Full Ecosystem Compatibility**: Supports standard Mihon/Tachiyomi extension APKs, `repo.json` / `index.min.json` repositories, `ComicInfo.xml`, and `.tachibk` backups.
- **Zero-Token Distribution**: Published to a public GitHub raw Maven repository (`mvn-repo` branch) and JitPack with no personal access tokens required.
- **Production-Ready Subsystems**: Includes WorkManager background downloads, CBZ packaging, `LocalSource`, SHA-256 APK signature verification, Shizuku silent installs, and `MihonReader`.

---

## Use Cases

- **Custom Manga / Comic Readers**: Embed Mihon extension support into a bespoke Android reader UI.
- **Reader Prototyping & Testing**: Quickly test or debug Mihon extension APKs in isolation (see the included `tester-app` module).
- **Offline Archivers & Organizers**: Fetch metadata, download chapters directly to `.cbz` with `ComicInfo.xml`, and manage local manga libraries.
- **Migration & Backup Tools**: Export and import `.tachibk` GZIP Protobuf archives compatible with Mihon and Tachiyomi.

---

## Supported Extensions

MihonKit supports standard **Mihon / Tachiyomi Android extension APKs** that:

- Declare `tachiyomi.extension.class` in their `AndroidManifest.xml` `<meta-data>`.
- Implement `eu.kanade.tachiyomi.source.Source`, `CatalogueSource`, `HttpSource`, `ParsedHttpSource`, `ResolvableSource`, `ConfigurableSource`, or `SourceFactory`.
- Use either modern Kotlin `suspend` APIs (`tachiyomix 1.6+`) or legacy `rx.Observable` APIs (bridged automatically via `CatalogueSource` and `awaitSingle()`).
- Target any language (`en`, `ja`, `es`, `all`, etc.), including single-source and multi-source APKs.

---

## Requirements and Compatibility

| Requirement | Value |
| :--- | :--- |
| **Platform** | Android (library modules `:mihon-kit`, `:source-api`, `:core:common`) |
| **Min SDK** | `26` (Android 8.0) configured in `gradle/mihon.versions.toml` (client apps using `minSdk 24` require core library desugaring) |
| **Compile SDK** | `37.2` (preview/latest) / `35`+ recommended in client apps |
| **Target SDK** | `36` |
| **Java / JVM Target** | Java `17` |
| **Kotlin** | `2.4.21` (with Compose Compiler & Kotlinx Serialization plugins) |
| **UI Toolkit** | Jetpack Compose (Material 3) for `MihonReader`, `ExtensionFilterBottomSheet`, and `ExtensionPreferencesScreen` |
