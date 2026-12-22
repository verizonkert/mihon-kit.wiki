## Popular Manga Browsing

Use `MihonKit.getPopularManga(sourceId, page)` for popular/trending titles, or call `source.getLatestUpdates(page)` directly if `source.supportsLatest` is `true`:

```kotlin
val popular = MihonKit.getPopularManga(sourceId, page = 1)
val hasMore = popular.hasNextPage
```

---

## Search Implementation

Use `MihonKit.searchManga(sourceId, page, query, filters)` to search by keyword, by filters, or both:

```kotlin
val results = MihonKit.searchManga(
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

| Filter Class | State Type (`T`) | UI Representation |
| :--- | :--- | :--- |
| `Filter.Header` | `Any` (`0`) | Section header label |
| `Filter.Separator` | `Any` (`0`) | Horizontal divider |
| `Filter.Select<V>` | `Int` (selected index) | Dropdown menu (`values: Array<V>`) |
| `Filter.Text` | `String` | Outlined text input field |
| `Filter.CheckBox` | `Boolean` | Binary checkbox |
| `Filter.TriState` | `Int` (`0` Ignore, `1` Include, `2` Exclude) | Three-state checkbox (`STATE_IGNORE`, `STATE_INCLUDE`, `STATE_EXCLUDE`) |
| `Filter.Group<V>` | `List<V>` | Expandable accordion card containing nested filters |
| `Filter.Sort` | `Sort.Selection?` (`index`, `ascending`) | Sort option list with ascending/descending toggle |

---

## Dynamic Filter UI

`MihonKit` provides `ExtensionFilterBottomSheet` (`mihon.kit.ui.ExtensionFilterBottomSheet`), a Material 3 `ModalBottomSheet` that automatically renders any `FilterList`:

```kotlin
@Composable
fun BrowseScreen(sourceId: Long) {
    val scope = rememberCoroutineScope()
    val source = MihonKit.getSource(sourceId)
    var filterList by remember(sourceId) {
        mutableStateOf(source?.getFilterList() ?: FilterList())
    }
    var showFilters by remember { mutableStateOf(false) }

    if (showFilters) {
        ExtensionFilterBottomSheet(
            filters = filterList,
            onDismissRequest = { showFilters = false },
            onReset = {
                filterList = source?.getFilterList() ?: FilterList()
            },
            onApply = { updatedFilters ->
                filterList = updatedFilters
                showFilters = false
                scope.launch {
                    val page = MihonKit.searchManga(
                        sourceId = sourceId,
                        page = 1,
                        query = "",
                        filters = updatedFilters,
                    )
                }
            },
        )
    }
}
```

---

## Applying Filters

Because `Filter.state` is mutated in-place by `ExtensionFilterBottomSheet`, pass the `updatedFilters` received in `onApply` directly to `MihonKit.searchManga(sourceId, page = 1, query = currentQuery, filters = updatedFilters)`. To reset filters, call `source?.getFilterList()` to obtain a fresh instance with default states.

---

## Sorting and Pagination

- **Sorting**: `Filter.Sort` stores `Filter.Sort.Selection(index: Int, ascending: Boolean)`. Clicking a sort option in `ExtensionFilterBottomSheet` toggles `ascending` or switches `index`.
- **Pagination**: `MangasPage(mangas: List<SManga>, hasNextPage: Boolean)` indicates whether another page is available. Increment `page` (`1`, `2`, `3`, ...) while `hasNextPage` is `true`.
