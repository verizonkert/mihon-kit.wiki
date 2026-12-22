## Mihon Extension Architecture

A Mihon / Tachiyomi extension is a standard Android `.apk` package containing:
1. An `AndroidManifest.xml` declaring extension metadata (`<meta-data>`) and an optional `<uses-feature android:name="tachiyomi.extension" />` tag.
2. Compiled DEX bytecode (`classes.dex`) implementing `Source` or `SourceFactory` from `eu.kanade.tachiyomi.source`.
3. Optional native `.so` libraries and Android resources (such as launcher icons).

Extensions do not need to be launched as standalone apps; they are plugins whose entry-point classes are discovered via `PackageManager` and instantiated by `MihonKit`.

---

## Extension APK Structure

```text
extension.apk
├── AndroidManifest.xml       # Declares packageName, versionCode/Name, <meta-data>
├── classes.dex               # Compiled Source / SourceFactory classes
├── lib/                      # Optional native libraries (appInfo.nativeLibraryDir)
└── res/                      # Optional icons and resources
```

---

## Extension Metadata

`MihonKit` reads the following `<meta-data>` keys from `ApplicationInfo.metaData`:

| Metadata Key | Constant in `MihonKit` | Type | Description |
| :--- | :--- | :--- | :--- |
| `tachiyomi.extension.class` | `METADATA_SOURCE_CLASS` | `String` | Required. Semicolon-separated (`;`) list of fully-qualified (or `.Relative`) class names implementing `Source` or `SourceFactory`. |
| `tachiyomix.name` | `METADATA_NAME` | `String` | Optional. Human-readable extension display name (falls back to `appInfo.loadLabel` or `packageName`). |
| `tachiyomix.extensionLib` | `METADATA_EXTENSION_LIB` | `Float` | Extension library API compatibility version (stored as `libVersion: Double`). |
| `tachiyomi.extension.nsfw` | `METADATA_NSFW` | `Int` | `1` if the extension contains 18+ / NSFW content, `0` otherwise. |

If a class name in `tachiyomi.extension.class` starts with `.`, `MihonKit` automatically prefixes it with `pkgInfo.packageName`.

---

## Package Identification

Each loaded extension is represented by `mihon.kit.model.LoadedExtension`:

```kotlin
data class LoadedExtension(
    val name: String,
    val packageName: String,
    val versionName: String,
    val versionCode: Long,
    val libVersion: Double,
    val lang: String,
    val isNsfw: Boolean,
    val sources: List<Source>,
)
```

- `packageName` uniquely identifies the extension APK (e.g., `eu.kanade.tachiyomi.extension.all.mangadex`).
- `versionCode` uses `pkgInfo.longVersionCode` on Android 9+ (API 28+) and `pkgInfo.versionCode.toLong()` on older versions.
- `lang` is derived from `sources.firstOrNull()?.lang ?: "all"`.

---

## Single-Source Extensions

A single-source extension declares a single class in `tachiyomi.extension.class` that directly implements `Source` (usually extending `HttpSource` or `ParsedHttpSource`). `MihonKit` instantiates it via its no-arg constructor (`clazz.getDeclaredConstructor().newInstance()`) and wraps it in a single-element `List<Source>`.

---

## Multi-Source Extensions

A multi-source extension (such as multi-language or multi-mirror bundles) declares a class implementing `eu.kanade.tachiyomi.source.SourceFactory`:

```kotlin
interface SourceFactory {
    fun createSources(): List<Source>
}
```

When `MihonKit` encounters a `SourceFactory` instance, it invokes `instance.createSources()` and registers every returned `Source` into `sourceRegistry` by its `source.id`.

---

## Supported Extension Formats

- **Installed Android Packages**: Discovered via `PackageManager.getInstalledPackages` (matching `reqFeatures` containing `tachiyomi.extension` or `metaData` containing `tachiyomi.extension.class`) or loaded directly by `packageName`.
- **Uninstalled `.apk` Files**: Parsed directly from disk via `PackageManager.getPackageArchiveInfo` and loaded in memory without system installation.
