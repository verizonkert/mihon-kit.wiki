## Installed Extension Discovery

To scan and load all Mihon / Tachiyomi extensions already installed on the user's device, call `MihonKit.loadAllInstalledExtensions(context)`:

```kotlin
val extensions: List<LoadedExtension> = MihonKit.loadAllInstalledExtensions(context)
```

Under the hood, `MihonKit` queries `PackageManager.getInstalledPackages` (with `GET_META_DATA or GET_CONFIGURATIONS`) and filters packages where either:
- `pkg.reqFeatures` contains `"tachiyomi.extension"`, or
- `pkg.applicationInfo?.metaData` contains `"tachiyomi.extension.class"`.

Each matching package is loaded with `runCatching`, so a single broken extension does not abort discovery of other extensions.

> **Manifest Requirement**: On Android 11+ (API 30+), your app must declare `<uses-permission android:name="android.permission.QUERY_ALL_PACKAGES" />` or `<queries><intent><action android:name="tachiyomi.extension" /></intent></queries>` in `AndroidManifest.xml`.

---

## Loading Installed Extensions

To load a single installed extension by its Android package name:

```kotlin
val extension = MihonKit.loadInstalledExtension(
    context = context,
    packageName = "eu.kanade.tachiyomi.extension.all.asmhentai",
)
```

This resolves `appInfo.sourceDir` and `appInfo.nativeLibraryDir`, creates an isolated classloader, instantiates all declared sources, and registers them.

---

## Loading Extensions from APK

You can load any `.apk` file directly from app storage without installing it onto Android:

```kotlin
val apkFile = File(context.filesDir, "extensions/extension.apk")
val loaded = MihonKit.loadExtensionApk(
    context = context,
    apkFile = apkFile,
    expectedSigningFingerprint = repo.signingKeyFingerprint, // optional
)
```

If `expectedSigningFingerprint` is provided, `MihonKit` calls `verifyApkSignature(context, apkFile, expectedSigningFingerprint)` before parsing or loading any code from the APK.

`loadExtensionApk` sets `appInfo.sourceDir` and `appInfo.publicSourceDir` to `apkFile.absolutePath` so `PackageManager` and Android resource lookups work seamlessly on uninstalled archives.

---

## Extension Initialization

Before loading any extension, `MihonKit.initialize(context, customOkHttpClient)` must be called once (typically in `Application.onCreate()`). It configures the `Injekt` singleton container with:

- `Context` and `Application`
- `NetworkHelper` (with `AndroidPreferenceStore`, `NetworkPreferences`, and Cloudflare DoH `PREF_DOH_CLOUDFLARE` by default if unset)
- `OkHttpClient` (either `customOkHttpClient` or `networkHelper.client`)
- `kotlinx.serialization.json.Json` (`ignoreUnknownKeys = true`, `explicitNulls = false`)
- `JavaScriptEngine` (QuickJS headless runtime)
- `LocalSource` (`ID = 0L`)

---

## Source Registration

Every instantiated `Source` is registered in `MihonKit.sourceRegistry` (`ConcurrentHashMap<Long, Source>`), and every `LoadedExtension` is stored in `MihonKit.extensionRegistry` (`ConcurrentHashMap<String, LoadedExtension>`).

Retrieve registered sources and extensions at any time:

```kotlin
val source: Source? = MihonKit.getSource(sourceId)
val allSources: List<Source> = MihonKit.getAllSources()
val allExtensions: List<LoadedExtension> = MihonKit.getAllExtensions()
```

---

## Runtime Lifecycle

`createExtensionClassLoader(dexPath, librarySearchPath, parent)` isolates extension dependencies using delegate-last semantics:

- **Android 8.0+ (API 26+)**: Uses `dalvik.system.DelegateLastClassLoader`.
- **Android 7.1 and below (API < 26)**: Uses `DelegateLastPathClassLoader` (custom `PathClassLoader` subclass).

Lookup order:
1. Already-loaded classes (`findLoadedClass`)
2. Boot/System class loader
3. The extension APK's own DEX (`findClass`)
4. Host application `parent` class loader

This prevents class conflicts if an extension bundles a different version of OkHttp, Jsoup, or Kotlin stdlib than the host app.

---

## Error Handling

| Exception | Cause |
| :--- | :--- |
| `IllegalArgumentException` | `apkFile` does not exist, archive cannot be parsed, `packageName` is not installed, or declared class does not implement `Source` / `SourceFactory`. |
| `IllegalStateException` | Missing `<meta-data>` in `AndroidManifest.xml`, missing `tachiyomi.extension.class`, or `MihonKit` not initialized. |
| `SecurityException` | `expectedSigningFingerprint` was provided to `loadExtensionApk` and signature verification returned `Mismatch` or `Error`. |
