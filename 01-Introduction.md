## What is MihonKit?

**MihonKit** (`com.github.verizonkert:mihon-kit`) is a standalone, **headless (non-UI) Android Extension SDK** that lets developers build custom manga and comic applications on top of the **Mihon / Tachiyomi** extension ecosystem.

It provides the complete runtime environment that Mihon extensions expect—`Injekt` dependency wiring, `OkHttp` networking with Cloudflare/DoH/Brotli/Zstd support, `QuickJS` JavaScript execution, `RxJava` coroutine bridging, isolated APK classloading, repository management, and headless chapter downloading—without forcing any UI framework (Compose, XML Views, or cross-platform wrappers) onto your app.

---

## Why MihonKit?

- **Pure Extension SDK**: Your app owns its UI, database, library, reader, and trackers; MihonKit handles extension discovery, verification, loading, and execution.
- **No Host App Dependency**: Run extensions directly from `.apk` files in app storage without requiring the user to install Mihon or even install extension APKs onto Android.
- **Zero UI / Jetpack Bloat**: No Compose, Coil, or Jetpack WorkManager transitive dependencies in `:mihon-kit`.
- **Zero-Token Distribution**: Published to a public GitHub raw Maven repository (`mvn-repo` branch) and JitPack with no personal access tokens required.

---

## Use Cases

- **Custom Manga / Comic Reader Apps**: Build your own Android reader UI (Compose, Views, Flutter/RN native bridge) backed by Mihon extensions.
- **Extension Store & Manager**: Add Mihon repositories, check repo health, verify SHA-256 APK signatures, and install/update extensions.
- **Headless Chapter Archiving**: Fetch metadata, resolve page URLs, and download chapters to disk or `.cbz` with `ComicInfo.xml`.

---

## Supported Extensions

MihonKit supports standard **Mihon / Tachiyomi Android extension APKs** that:

- Declare `tachiyomi.extension.class` in their `AndroidManifest.xml` `<meta-data>`.
- Target `tachiyomix.extensionLib` versions in the supported range `1.2..1.9` (`ExtensionCompatibility`).
- Implement `eu.kanade.tachiyomi.source.Source`, `CatalogueSource`, `HttpSource`, `ParsedHttpSource`, `ResolvableSource`, `ConfigurableSource`, or `SourceFactory`.
- Use either modern Kotlin `suspend` APIs (`tachiyomix 1.6+`) or legacy `rx.Observable` APIs (bridged automatically via `CatalogueSource` and `awaitSingle()`).

---

## Requirements and Compatibility

| Requirement | Value |
| :--- | :--- |
| **Platform** | Android (library modules `:mihon-kit`, `:source-api`, `:core:common`) |
| **Min SDK** | `26` (Android 8.0) configured in `gradle/mihon.versions.toml` (client apps using `minSdk 24` require core library desugaring) |
| **Compile SDK** | `37.2` / `35`+ recommended in client apps |
| **Target SDK** | `36` |
| **Java / JVM Target** | Java `17` |
| **Kotlin** | `2.4.21` (with Kotlinx Serialization plugin) |
