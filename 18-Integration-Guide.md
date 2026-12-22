## Integrating MihonKit into an Android App

MihonKit is a **headless Extension SDK**—you bring your own UI (Jetpack Compose, XML Views, or custom renderers) and wire MihonKit underneath.

---

## Application Initialization

Call `MihonKit.initialize(this)` once in `Application.onCreate()`:

```kotlin
class MyMangaApp : Application() {
    override fun onCreate() {
        super.onCreate()
        MihonKit.initialize(this)
    }
}
```

---

## Custom OkHttpClient

If your app already configures a shared `OkHttpClient`, pass it to `initialize`:

```kotlin
val customClient = OkHttpClient.Builder()
    .connectTimeout(30, TimeUnit.SECONDS)
    .readTimeout(30, TimeUnit.SECONDS)
    .build()

MihonKit.initialize(context = this, customOkHttpClient = customClient)
```

---

## Image Loading (Coil / Glide)

When displaying manga covers (`SManga.thumbnail_url`) or chapter pages (`Page.imageUrl`) in your own UI, pass `MihonKit.getSourceHeaders(sourceId)` to your image loader so anti-leech `Referer` and `User-Agent` headers are included:

```kotlin
val headers = MihonKit.getSourceHeaders(sourceId)
// Attach headers to your Coil ImageRequest or GlideUrl, or call:
val response = MihonKit.getImageResponse(sourceId, page)
```

---

## Extension Management Integration

Combine `ExtensionRepoService`, `MihonKit.verifyApkSignature`, and `MihonKit.loadExtensionApk` (or `ExtensionPackageInstaller`) to build an in-app extension manager:

```kotlin
val repoService = MihonKit.getExtensionRepoService(context)
val repo = repoService.addRepo("https://raw.githubusercontent.com/keiyoushi/extensions/repo")
val refresh = repoService.refreshAllRepos()
val firstExt = refresh.extensions.first()
val apk = repoService.downloadExtensionApk(firstExt)

val loaded = MihonKit.loadExtensionApk(
    context = context,
    apkFile = apk,
    expectedSigningFingerprint = firstExt.repoSigningKeyFingerprint,
)
```

---

## Complete Sample Implementation

```kotlin
suspend fun loadFirstChapterPages(context: Context): List<Page> {
    val batch = MihonKit.loadAllInstalledExtensionsWithDiagnostics(context)
    val source = batch.loaded.firstOrNull()?.sources?.firstOrNull() ?: return emptyList()

    val popular = MihonKit.getPopularMangaResult(source.id, page = 1).getOrNull() ?: return emptyList()
    val firstManga = popular.mangas.firstOrNull() ?: return emptyList()

    val update = MihonKit.getMangaUpdateResult(
        sourceId = source.id,
        manga = firstManga,
        normalizeMetadata = true,
        deduplicateChapters = true,
    ).getOrNull() ?: return emptyList()

    val firstChapter = update.chapters.firstOrNull() ?: return emptyList()
    return MihonKit.getPageListResult(source.id, firstChapter).getOrNull().orEmpty()
}
```
