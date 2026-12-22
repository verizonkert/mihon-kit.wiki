## Integrating MihonKit into an Android App

Follow this guide to wire MihonKit into your `Application`, Compose UI, Coil 3 `ImageLoader`, and `OkHttpClient`.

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

If your app already configures a shared `OkHttpClient` (e.g., with custom logging, proxy, or cache), pass it to `initialize`:

```kotlin
val customClient = OkHttpClient.Builder()
    .connectTimeout(30, TimeUnit.SECONDS)
    .readTimeout(30, TimeUnit.SECONDS)
    .build()

MihonKit.initialize(context = this, customOkHttpClient = customClient)
```

---

## Coil Integration

When displaying manga covers (`SManga.thumbnail_url`) or chapter pages outside `MihonReader`, pass `MihonKit.getSourceHeaders(sourceId)` to Coil 3 so anti-leech `Referer` and `User-Agent` headers are included:

```kotlin
@Composable
fun MangaCover(sourceId: Long, thumbnailUrl: String?, title: String) {
    val context = LocalContext.current
    val sourceHeaders = remember(sourceId) { MihonKit.getSourceHeaders(sourceId) }

    val request = remember(thumbnailUrl, sourceHeaders) {
        ImageRequest.Builder(context)
            .data(thumbnailUrl)
            .apply {
                if (sourceHeaders != null) {
                    val networkHeaders = NetworkHeaders.Builder().apply {
                        sourceHeaders.names().forEach { name ->
                            set(name, sourceHeaders.values(name))
                        }
                    }.build()
                    httpHeaders(networkHeaders)
                }
            }
            .build()
    }

    AsyncImage(model = request, contentDescription = title)
}
```

---

## Compose Integration

MihonKit provides three drop-in Jetpack Compose components:
1. **`ExtensionFilterBottomSheet`**: Renders any `FilterList` for dynamic source filtering.
2. **`MihonReader`**: Full-featured Webtoon / Paged RTL / Paged LTR reader with dual-page spreads, color filters, auto-scroll, and volume key navigation.
3. **`ExtensionPreferencesScreen`**: Renders `ConfigurableSource` settings (host activity must extend `FragmentActivity`).

---

## Extension Management Integration

Combine `ExtensionRepoService`, `MihonKit.verifyApkSignature`, and `MihonKit.loadExtensionApk` (or `ExtensionPackageInstaller`) to build an in-app extension store:

```kotlin
val repoService = MihonKit.getExtensionRepoService(context)
val repo = repoService.addRepo("https://raw.githubusercontent.com/keiyoushi/extensions/repo")
val catalog = repoService.fetchAllAvailableExtensions()
val apk = repoService.downloadExtensionApk(catalog.first())

val loaded = MihonKit.loadExtensionApk(
    context = context,
    apkFile = apk,
    expectedSigningFingerprint = repo.signingKeyFingerprint,
)
```

---

## Complete Sample Implementation

```kotlin
class MainActivity : FragmentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            MaterialTheme {
                var pages by remember { mutableStateOf<List<Page>>(emptyList()) }
                var activeSourceId by remember { mutableLongStateOf(0L) }
                var chapterTitle by remember { mutableStateOf("") }

                LaunchedEffect(Unit) {
                    val extensions = MihonKit.loadAllInstalledExtensions(this@MainActivity)
                    val source = extensions.firstOrNull()?.sources?.firstOrNull() ?: MihonKit.getLocalSource()
                    activeSourceId = source.id

                    val popular = MihonKit.getPopularManga(source.id, page = 1)
                    val firstManga = popular.mangas.firstOrNull() ?: return@LaunchedEffect
                    val update = MihonKit.getMangaUpdate(source.id, firstManga)
                    val firstChapter = update.chapters.firstOrNull() ?: return@LaunchedEffect

                    chapterTitle = firstChapter.name
                    pages = MihonKit.getPageList(source.id, firstChapter)
                }

                if (pages.isNotEmpty()) {
                    MihonReader(
                        sourceId = activeSourceId,
                        pages = pages,
                        chapterTitle = chapterTitle,
                        viewerMode = ViewerMode.Webtoon,
                        onClose = { finish() },
                    )
                }
            }
        }
    }
}
```
