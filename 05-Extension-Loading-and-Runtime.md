## Installed Extension Discovery

To scan and load all Mihon / Tachiyomi extensions installed on the device:

```kotlin
// Returns loaded extensions AND structured per-package failure diagnostics
val batch: ExtensionBatchLoadResult = MihonKit.loadAllInstalledExtensionsWithDiagnostics(context)
val loaded: List<LoadedExtension> = batch.loaded
val failures: List<ExtensionLoadFailure> = batch.failures

// Or simply get the loaded list:
val extensions: List<LoadedExtension> = MihonKit.loadAllInstalledExtensions(context)
```

> **Manifest Requirement**: On Android 11+ (API 30+), declare `<uses-permission android:name="android.permission.QUERY_ALL_PACKAGES" />` or `<queries><intent><action android:name="tachiyomi.extension" /></intent></queries>` in `AndroidManifest.xml`.

---

## Loading Installed Extensions

```kotlin
val extension = MihonKit.loadInstalledExtension(
    context = context,
    packageName = "eu.kanade.tachiyomi.extension.all.asmhentai",
)
```

---

## Loading Extensions from APK

Load any `.apk` file directly from app storage without installing it onto Android:

```kotlin
val apkFile = File(context.filesDir, "extensions/extension.apk")
val loaded = MihonKit.loadExtensionApk(
    context = context,
    apkFile = apkFile,
    expectedSigningFingerprint = repo.signingKeyFingerprint, // optional
)
```

If `expectedSigningFingerprint` is provided, `MihonKit` verifies the APK signature before loading any code.

---

## Extension Compatibility Detection

`ExtensionCompatibility` checks `tachiyomix.extensionLib` against the supported range **`1.2..1.9`** (`MIN_LIB_VERSION`..`MAX_LIB_VERSION`). Unsupported versions throw `ExtensionLoadException` with `ExtensionFailureReason.UNSUPPORTED_LIB_VERSION`.

---

## Unloading & Reloading Extensions (Lifecycle & Cleanup)

```kotlin
// Unload a single extension (removes sources, closes AutoCloseable sources & ClassLoader)
val removed: Boolean = MihonKit.unloadExtension(packageName)

// Unload all loaded extensions
MihonKit.unloadAllExtensions()

// Reload from APK or installed package
val reloaded = MihonKit.reloadExtensionApk(context, apkFile, expectedSigningFingerprint)
val reloadedInstalled = MihonKit.reloadInstalledExtension(context, packageName)
```

---

## Extension Initialization

Call `MihonKit.initialize(context, customOkHttpClient)` once in `Application.onCreate()`. It configures `Injekt` with `Context`, `Application`, `NetworkHelper` (defaulting DoH to `PREF_DOH_CLOUDFLARE` if unset), `OkHttpClient`, `Json`, and `JavaScriptEngine` (QuickJS).

---

## Source Registration

Retrieve registered sources and extensions at any time:

```kotlin
val source: Source? = MihonKit.getSource(sourceId)
val allSources: List<Source> = MihonKit.getAllSources()
val allExtensions: List<LoadedExtension> = MihonKit.getAllExtensions()
```

---

## Error Handling & Runtime Diagnostics

- **Load failures**: Inspect `ExtensionBatchLoadResult.failures` or `MihonKit.getLoadFailures()` (`clearLoadFailures()`). Each `ExtensionLoadFailure` has `packageName`, `reason: ExtensionFailureReason` (`APK_NOT_FOUND`, `INVALID_ARCHIVE`, `MISSING_METADATA`, `UNSUPPORTED_LIB_VERSION`, `SIGNATURE_MISMATCH`, `SIGNATURE_ERROR`, `MISSING_DEPENDENCY`, `CLASS_INSTANTIATION_FAILED`, `INVALID_SOURCE_CLASS`, `LINKAGE_ERROR`, `UNKNOWN`), `message`, and `cause`.
- **Execution crash isolation**: Source calls (`getPopularManga`, `searchManga`, `getMangaUpdate`, `getPageList`, `getImageUrl`, `getImageResponse`) catch `LinkageError`s and wrap them into `ExtensionRuntimeException(sourceId, message, cause)`.
