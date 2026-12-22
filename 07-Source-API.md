## Source Architecture

Every scraper in MihonKit implements `eu.kanade.tachiyomi.source.Source` (or `CatalogueSource`, `ConfigurableSource`, `UnmeteredSource`, `HttpSource`, `ParsedHttpSource`, `ResolvableSource`).

`MihonKit` exposes both throwing `suspend` methods and safe `SourceResult<T>` (`Success` / `Error`) variants, tracks per-source availability (`SourceState`), and inspects capabilities (`SourceCapabilities`).

---

## Source Identification & Capabilities

```kotlin
val caps: SourceCapabilities? = MihonKit.getSourceCapabilities(sourceId)
// caps.supportsLatest, caps.supportsSearch, caps.supportsFilters,
// caps.isConfigurable, caps.isHttpSource, caps.isUnmetered, caps.normalizedLang

val state: SourceState = MihonKit.getSourceState(sourceId)
// state.availability: UNKNOWN, AVAILABLE, DEGRADED, UNAVAILABLE
// state.consecutiveFailures, state.lastSuccessAt, state.lastErrorMessage

val lang: String? = MihonKit.getNormalizedSourceLanguage(sourceId)
```

---

## Popular Manga

```kotlin
// Safe SourceResult variant
when (val result = MihonKit.getPopularMangaResult(sourceId = sourceId, page = 1)) {
    is SourceResult.Success -> println(result.data.mangas.size)
    is SourceResult.Error -> println(result.message)
}

// Or throwing variant:
val page: MangasPage = MihonKit.getPopularManga(sourceId = sourceId, page = 1)
```

---

## Manga Search

```kotlin
val result: SourceResult<MangasPage> = MihonKit.searchMangaResult(
    sourceId = sourceId,
    page = 1,
    query = "One Piece",
    filters = null, // defaults to source.getFilterList()
)
```

---

## Manga Details & Chapter Listing

```kotlin
val result: SourceResult<SMangaUpdate> = MihonKit.getMangaUpdateResult(
    sourceId = sourceId,
    manga = selectedManga,
    chapters = emptyList(),
    fetchDetails = true,
    fetchChapters = true,
    normalizeMetadata = true,   // optional: trims strings, cleans genres
    deduplicateChapters = true, // optional: deduplicates by url & sorts
)
```

---

## Page Listing

```kotlin
val pagesResult: SourceResult<List<Page>> = MihonKit.getPageListResult(sourceId, selectedChapter)
```

---

## Image URL Resolution

`MihonKit.getImageUrl` supports `forceRefresh` (re-resolving expired cached URLs) and `maxRetries`:

```kotlin
val imageUrl: String = MihonKit.getImageUrl(
    sourceId = sourceId,
    page = page,
    forceRefresh = false,
    maxRetries = 2,
)
// Or safe variant: MihonKit.getImageUrlResult(sourceId, page, forceRefresh, maxRetries)

// Execute source's custom HttpSource.getImage(page, existingSize):
val response: okhttp3.Response = MihonKit.getImageResponse(sourceId, page, existingSize = 0L)
```

---

## Source Headers

Pass `MihonKit.getSourceHeaders(sourceId)` to your image loader (Coil, Glide, etc.) to avoid HTTP 403 anti-leech errors:

```kotlin
val headers: okhttp3.Headers? = MihonKit.getSourceHeaders(sourceId)
```

---

## Source Preferences

```kotlin
val prefs: SharedPreferences? = MihonKit.getSourcePreferences(sourceId)
val typed: TypedSourcePreferences? = MihonKit.getTypedSourcePreferences(sourceId)
val mirror = typed?.getString("override_base_url")
```
