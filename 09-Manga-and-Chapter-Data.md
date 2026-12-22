## Manga Metadata

`eu.kanade.tachiyomi.source.model.SManga` represents a manga or comic series:

| Property | Type | Description |
| :--- | :--- | :--- |
| `url` | `String` | Relative or absolute URL identifier on the source |
| `title` | `String` | Series title |
| `thumbnail_url` | `String?` | Cover art URL |
| `author` | `String?` | Author / writer |
| `artist` | `String?` | Illustrator / artist |
| `status` | `Int` | Publication status constant |
| `description` | `String?` | Synopsis / description |
| `genre` | `String?` | Comma-separated genre/tag string (`getGenres()` splits into `List<String>?`) |
| `update_strategy` | `UpdateStrategy` | `ALWAYS_UPDATE` or `ONLY_FETCH_ONCE` |
| `initialized` | `Boolean` | `true` once full details have been fetched |
| `memo` | `JsonObject` | Extra internal/source-specific metadata (`tachiyomix 1.6`) |

Create an instance with `SManga.create()`.

---

## Chapter Metadata

`eu.kanade.tachiyomi.source.model.SChapter` represents an individual chapter:

| Property | Type | Description |
| :--- | :--- | :--- |
| `url` | `String` | Relative or absolute URL identifier for the chapter |
| `name` | `String` | Display name (e.g. `"Chapter 10: The Battle"`) |
| `chapter_number` | `Float` | Numeric chapter number (e.g. `10.5f`, or `-1f` if unnumbered) |
| `scanlator` | `String?` | Scanlation group or translator name |
| `date_upload` | `Long` | Upload/publish Unix timestamp in milliseconds |
| `memo` | `JsonObject` | Extra internal/source-specific metadata (`tachiyomix 1.6`) |

Create an instance with `SChapter.create()`.

---

## Manga Status

`SManga.Companion` defines the following integer status constants:

| Constant | Value | Meaning |
| :--- | :---: | :--- |
| `SManga.UNKNOWN` | `0` | Unknown status |
| `SManga.ONGOING` | `1` | Ongoing serialization |
| `SManga.COMPLETED` | `2` | Completed |
| `SManga.LICENSED` | `3` | Officially licensed |
| `SManga.PUBLISHING_FINISHED` | `4` | Publishing finished (scanlation may still be ongoing) |
| `SManga.CANCELLED` | `5` | Cancelled / axed |
| `SManga.ON_HIATUS` | `6` | On hiatus |

---

## Chapter Numbering

`SChapter.chapter_number` is a `Float` supporting fractional chapters (e.g., `12.5f` for Chapter 12.5). Extensions typically parse this from the chapter title or URL; if no number is recognized, it is `-1f`.

---

## Scanlator Information

`SChapter.scanlator` holds an optional `String?` identifying the scanlation group or official publisher. When packaging to `.cbz`, `CbzPacker` writes this value into `<ScanInformation>` inside `ComicInfo.xml`.

---

## Updating Manga Details

Call `MihonKit.getMangaUpdateResult` (or `getMangaUpdate`) to refresh metadata, chapter lists, or both:

```kotlin
val result: SourceResult<SMangaUpdate> = MihonKit.getMangaUpdateResult(
    sourceId = sourceId,
    manga = manga,
    chapters = existingChapters,
    fetchDetails = true,
    fetchChapters = true,
    normalizeMetadata = true,   // optional: trims strings & cleans genres
    deduplicateChapters = true, // optional: deduplicates by url & sorts
)
if (result is SourceResult.Success) {
    val updatedManga = result.data.manga
    val updatedChapters = result.data.chapters
}
```

---

## Data Models

- `MangasPage(val mangas: List<SManga>, val hasNextPage: Boolean)`
- `SMangaUpdate(val manga: SManga, val chapters: List<SChapter>)`
- `UpdateStrategy`: `ALWAYS_UPDATE`, `ONLY_FETCH_ONCE`
- `Page(val index: Int, val url: String = "", var imageUrl: String? = null)` with `number = index + 1`, `statusFlow`, and `progressFlow`
