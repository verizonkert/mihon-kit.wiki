## Building from Source

Clone the repository and build/test locally using the Gradle wrapper (requires Java 21+ to run Gradle):

```bash
git clone https://github.com/verizonkert/mihon-kit.git
cd mihon-kit
./gradlew :mihon-kit:assembleRelease
```

To run the unit test suite (`26` tests across `ExtensionRuntimeTest`, `ExtensionRepoServiceTest`, `SourceApiEnhancementsTest`, and `ChapterDownloaderTest`):

```bash
./gradlew :mihon-kit:testDebugUnitTest
```

To publish `:mihon-kit`, `:source-api`, and `:core:common` to Maven Local:

```bash
./gradlew publishToMavenLocal
```

---

## Debugging Extensions

- Call `MihonKit.loadAllInstalledExtensionsWithDiagnostics(context)` to inspect both `loaded` extensions and `failures: List<ExtensionLoadFailure>`.
- Inspect `MihonKit.getSourceCapabilities(sourceId)` and `MihonKit.getSourceState(sourceId)` to check availability and failure counts.
- Inspect `MihonKit.getSourceHeaders(sourceId)` if image requests fail with HTTP 403.

---

## Testing Source APIs

```kotlin
when (val popular = MihonKit.getPopularMangaResult(sourceId, page = 1)) {
    is SourceResult.Success -> assert(popular.data.mangas.isNotEmpty())
    is SourceResult.Error -> error(popular.message)
}
```

---

## Testing APK Loading

```kotlin
val sig = MihonKit.verifyApkSignature(context, apkFile, expectedFingerprint = null)
require(sig is SignatureVerificationResult.Trusted)

val ext = MihonKit.loadExtensionApk(context, apkFile, expectedSigningFingerprint = sig.fingerprint)
println("Loaded ${ext.name} v${ext.versionName} (${ext.sources.size} sources)")

// Cleanly unload when done
MihonKit.unloadExtension(ext.packageName)
```

---

## Testing Downloads

```kotlin
val outDir = File(context.cacheDir, "test_dl")
ChapterDownloader.downloadChapter(
    sourceId = sourceId,
    chapter = chapter,
    outputDir = outDir,
    saveAsCbz = true,
    manga = manga,
    config = DownloadConfig(concurrency = 2),
).collect { status ->
    if (status is DownloadStatus.Error) throw status.cause
}
```

---

## Troubleshooting Development Issues

| Issue | Cause | Solution |
| :--- | :--- | :--- |
| `IllegalStateException: MihonKit is not initialized` | `getOkHttpClient()` called before `initialize()` | Call `MihonKit.initialize(applicationContext)` in `Application.onCreate()`. |
| `loadAllInstalledExtensions` returns empty list on Android 11+ | Missing `<queries>` or `QUERY_ALL_PACKAGES` in manifest | Add `<queries><intent><action android:name="tachiyomi.extension" /></intent></queries>` and `QUERY_ALL_PACKAGES` to `AndroidManifest.xml`. |
| HTTP 403 Forbidden when loading images | Missing source `Referer` or `User-Agent` headers | Pass `MihonKit.getSourceHeaders(sourceId)` to Coil/Glide (or use `MihonKit.getImageResponse`). |
| `ExtensionLoadException` (`UNSUPPORTED_LIB_VERSION`) | Extension targets `tachiyomix.extensionLib` outside `1.2..1.9` | Update or replace the extension with a compatible build. |
| `SecurityException: Extension APK signature mismatch` | Downloaded APK certificate does not match `signingKeyFingerprint` | Reject the APK or verify the repository's `signingKeyFingerprint` in `repo.json`. |
| `ClassNotFoundException` or `NoSuchMethodError` in release builds | R8 stripped `Source` or `SManga` methods | Ensure `consumer-proguard.pro` rules are active (bundled automatically in `mihon-kit` AAR). |
