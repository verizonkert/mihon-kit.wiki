## Popular Manga Browsing

Use `MihonKit.getPopularMangaResult(sourceId, page)` (or `getPopularManga`) for popular titles, and `getLatestUpdatesResult(sourceId, page)` if `getSourceCapabilities(sourceId)?.supportsLatest == true`:

```kotlin
val popular = MihonKit.getPopularManga(sourceId, page = 1)
val hasMore = popular.hasNextPage
```

---

## Search Implementation

```kotlin
val result = MihonKit.searchMangaResult(
    sourceId = sourceId,
    page = 1,
    query = "Solo Leveling",
    filters = updatedFilterList,
)
```

---

## Filter Architecture

Each `Source` defines its available filters by overriding `getFilterList(): FilterList`. `FilterList` wraps a `List<Filter<*>>`. Every `Filter<T>` holds a `name: String` and mutable `var state: T`.

---

## Filter Types

`eu.kanade.tachiyomi.source.model.Filter` is a sealed class with eight built-in filter types:

| Filter Class | State Type (`T`) | Purpose |
| :--- | :--- | :--- |
| `Filter.Header` | `Any` (`0`) | Section header label |
| `Filter.Separator` | `Any` (`0`) | Visual divider |
| `Filter.Select<V>` | `Int` (selected index) | Single-choice dropdown (`values: Array<V>`) |
| `Filter.Text` | `String` | Text input field |
| `Filter.CheckBox` | `Boolean` | Binary checkbox |
| `Filter.TriState` | `Int` (`0` Ignore, `1` Include, `2` Exclude) | Three-state tag (`STATE_IGNORE`, `STATE_INCLUDE`, `STATE_EXCLUDE`) |
| `Filter.Group<V>` | `List<V>` | Nested filter group |
| `Filter.Sort` | `Sort.Selection?` (`index`, `ascending`) | Sort option and direction |

---

## Saving & Restoring Filter State (`FilterSerializer`)

Because MihonKit is headless (no built-in UI), your app renders `source.getFilterList()` with its own UI and can persist user-selected filter states using `FilterSerializer`:

```kotlin
// Save user's current filter selections to JSON
val savedJson: String = MihonKit.serializeFilters(filterList)

// Later, restore saved selections onto a fresh FilterList from the source
val restoredFilters: FilterList = MihonKit.restoreFilters(
    filters = source.getFilterList(),
    serializedJson = savedJson,
)
```

---

## Sorting and Pagination

- **Sorting**: `Filter.Sort` stores `Filter.Sort.Selection(index: Int, ascending: Boolean)`.
- **Pagination**: `MangasPage(mangas: List<SManga>, hasNextPage: Boolean)` indicates whether another page is available (`page >= 1`).
