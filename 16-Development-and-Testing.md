## Building from Source

Clone the repository and build/publish locally using the Gradle wrapper:

```bash
git clone https://github.com/verizonkert/mihon-kit.git
cd mihon-kit
./gradlew :mihon-kit:assembleRelease
```

To publish `:mihon-kit`, `:source-api`, and `:core:common` to the local `repo/` directory (configured in root `build.gradle.kts` as `LocalRepo`) or Maven Local:

```bash
./gradlew publishToMavenLocal
```

---

## Sample Application

The repository includes a **`tester-app`** module (`tester-app/src/main/kotlin/mihon/kit/tester/TestActivity.kt`) demonstrating:
- `MihonKit.initialize(this)`
- Loading installed or local APK extensions
- Browsing popular manga and interactive `ExtensionFilterBottomSheet`
- Viewing manga details, chapters, and `MihonReader`
- Downloading chapters and opening `ExtensionPreferencesScreen`

---

## Debugging Extensions

- Check `LoadedExtension.sources` after calling `loadExtensionApk` or `loadInstalledExtension` to verify all expected `Source` instances were instantiated.
- Inspect `MihonKit.getSourceHeaders(sourceId)` if image requests fail with HTTP 403.
- Check `MihonKit.getOkHttpClient()` interceptors if a source hits Cloudflare or rate-limiting.

---

## Testing Source APIs

You can exercise any loaded `Source` directly inside a coroutine or instrumentation test:

```kotlin
val popular = MihonKit.getPopularManga(sourceId, page = 1)
assert(popular.mangas.isNotEmpty())

val update = MihonKit.getMangaUpdate(sourceId, popular.mangas.first())
assert(update.chapters.isNotEmpty())

val pages = MihonKit.getPageList(sourceId, update.chapters.first())
assert(pages.isNotEmpty())
```

---

## Testing APK Loading

Verify signature extraction and dynamic APK loading against a local `.apk` file:

```kotlin
val sig = MihonKit.verifyApkSignature(context, apkFile, expectedFingerprint = null)
require(sig is SignatureVerificationResult.Trusted)

val ext = MihonKit.loadExtensionApk(context, apkFile, expectedSigningFingerprint = sig.fingerprint)
println("Loaded ${ext.name} v${ext.versionName} (${ext.sources.size} sources)")
```

---

## Testing Downloads

Test `ChapterDownloader` in-process and `CbzPacker` output:

```kotlin
val outDir = File(context.cacheDir, "test_dl")
MihonKit.downloadChapter(sourceId, chapter, outDir, saveAsCbz = true, manga = manga).collect { status ->
    if (status is DownloadStatus.Error) throw status.cause
}
```

---

## Troubleshooting Development Issues

| Issue | Cause | Solution |
| :--- | :--- | :--- |
| `IllegalStateException: MihonKit is not initialized` | `getOkHttpClient()` or `getLocalSource()` called before `initialize()` | Call `MihonKit.initialize(applicationContext)` in `Application.onCreate()`. |
| `loadAllInstalledExtensions` returns empty list on Android 11+ | Missing `<queries>` or `QUERY_ALL_PACKAGES` in manifest | Add `<queries><intent><action android:name="tachiyomi.extension" /></intent></queries>` and `QUERY_ALL_PACKAGES` to `AndroidManifest.xml`. |
| HTTP 403 Forbidden when loading images in Coil | Missing source `Referer` or `User-Agent` headers | Pass `MihonKit.getSourceHeaders(sourceId)` to Coil `NetworkHeaders` (or use `MihonReader`). |
| `ExtensionPreferencesScreen` shows FragmentActivity error | Hosted inside a `ComponentActivity` instead of `FragmentActivity` | Extend `FragmentActivity` or `AppCompatActivity` for the host activity. |
| `SecurityException: Extension APK signature mismatch` | Downloaded APK certificate does not match `repo.signingKeyFingerprint` | Reject the APK or verify the repository's `signingKeyFingerprint` in `repo.json`. |
| `ClassNotFoundException` or `NoSuchMethodError` in release builds | R8 stripped `Source` or `SManga` methods | Ensure `consumer-proguard.pro` rules are active (bundled automatically in `mihon-kit` AAR). |
