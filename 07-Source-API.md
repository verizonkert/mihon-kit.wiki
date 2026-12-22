## Source Architecture

Every scraper in MihonKit implements `eu.kanade.tachiyomi.source.Source` (or its sub-interfaces `CatalogueSource`, `ConfigurableSource`, `UnmeteredSource`, and base classes `HttpSource` / `ParsedHttpSource` / `ResolvableSource`).

`Source` exposes modern Kotlin `suspend` functions (`getPopularManga`, `getLatestUpdates`, `getSearchManga`, `getMangaUpdate`, `getPageList`). `CatalogueSource` bridges legacy RxJava 1.x `Observable` methods (`fetchPopularManga`, `fetchSearchManga`, `fetchLatestUpdates`, `fetchMangaDetails`, `fetchChapterList`, `fetchPageList`) to `suspend` via `awaitSingle()`.

---

## Source Identification

Every `Source` has:
- `id: Long`: Unique source identifier (e.g., `0L` is reserved for `LocalSource`).
- `name: String`: Display name of the source.
- `lang: String`: ISO 639-1 two-letter language code (e.g. `"en"`, `"ja"`) or `"all"` / `"other"`.
- `supportsLatest: Boolean`: Whether `getLatestUpdates` is supported.

Look up any loaded source via `MihonKit.getSource(sourceId)`.

---

## Popular Manga

```kotlin
val page: MangasPage = MihonKit.getPopularManga(sourceId = sourceId, page = 1)
// page.mangas: List<SManga>
// page.hasNextPage: Boolean
```

---

## Manga Search

```kotlin
val results: MangasPage = MihonKit.searchManga(
    sourceId = sourceId,
    page = 1,
    query = "One Piece",
    filters = null, // defaults to source.getFilterList()
)
```

---

## Manga Details & Chapter Listing

`getMangaUpdate` fetches updated `SManga` metadata, the `List<SChapter>`, or both in a single call:

```kotlin
val update: SMangaUpdate = MihonKit.getMangaUpdate(
    sourceId = sourceId,
    manga = selectedManga,
    chapters = emptyList(),
    fetchDetails = true,
    fetchChapters = true,
)

val detailedManga: SManga = update.manga
val chapters: List<SChapter> = update.chapters
```

---

## Page Listing

```kotlin
val pages: List<Page> = MihonKit.getPageList(sourceId = sourceId, chapter = selectedChapter)
```

---

## Image URL Resolution

Some sources return `Page` objects where `page.imageUrl` is initially `null` and only `page.url` (the reader webpage URL) is populated. `MihonKit.getImageUrl` performs second-stage resolution via `HttpSource.getImageUrl(page)` when needed and caches the resolved URL on `page.imageUrl`:

```kotlin
val imageUrl: String = MihonKit.getImageUrl(sourceId = sourceId, page = page)
```

To execute the source's custom `HttpSource.getImage(page, existingSize)` (which respects custom cookies, headers, progress listeners, and HTTP 206 Range requests):

```kotlin
val response: okhttp3.Response = MihonKit.getImageResponse(sourceId, page, existingSize = 0L)
```

---

## Source Headers

Many sources require anti-leech headers (`Referer`, custom `User-Agent`, etc.) when loading covers or chapter pages in Coil or Glide:

```kotlin
val headers: okhttp3.Headers? = MihonKit.getSourceHeaders(sourceId)
```

---

## Source Preferences

If a source implements `ConfigurableSource`, retrieve its scoped `SharedPreferences`:

```kotlin
val configurable: ConfigurableSource? = MihonKit.getConfigurableSource(sourceId)
val prefs: SharedPreferences? = MihonKit.getSourcePreferences(sourceId)
```

Preferences are stored under the key `"source_$id"` (`ConfigurableSource.preferenceKey()`).
