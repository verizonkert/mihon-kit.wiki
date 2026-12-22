## Reader Architecture

`MihonReader` (`mihon.kit.ui.reader.MihonReader`) is a Jetpack Compose reader component built on Coil 3 (`AsyncImage`), `LazyColumn` (for Webtoon), and `HorizontalPager` (for Paged modes).

```kotlin
@Composable
fun MihonReader(
    sourceId: Long,
    pages: List<Page>,
    chapterTitle: String,
    modifier: Modifier = Modifier,
    initialPage: Int = 0,
    viewerMode: ViewerMode = ViewerMode.Webtoon,
    dualPageMode: DualPageMode = DualPageMode.AutoLandscapeDual,
    filterMode: ReaderFilterMode = ReaderFilterMode.None,
    contrast: Float = 1.0f,
    volumeKeysNavigation: Boolean = true,
    onClose: () -> Unit = {},
    onPageSelected: (Int) -> Unit = {},
)
```

---

## Page Loading & Image URL Resolution

Before rendering pages, fetch the `List<Page>` via `MihonKit.getPageList(sourceId, chapter)`.
Inside `MihonReader`, each page is loaded via Coil 3 `ImageRequest` with anti-leech headers automatically injected from `MihonKit.getSourceHeaders(sourceId)` (`NetworkHeaders`). If a source requires two-stage image URL resolution (`page.imageUrl == null`), resolve it with `MihonKit.getImageUrl(sourceId, page)`.

---

## Viewer Modes

`mihon.kit.ui.reader.ViewerMode` supports three layout modes:

| Mode | Behavior |
| :--- | :--- |
| `ViewerMode.Webtoon` | Continuous vertical scrolling strip with seamless edge joins |
| `ViewerMode.PagedRtoL` | Horizontal Right-to-Left paging (traditional manga) |
| `ViewerMode.PagedLtoR` | Horizontal Left-to-Right paging (Western comics / manhwa) |

---

## Webtoon Reader

In `ViewerMode.Webtoon`, `MihonReader` uses a `LazyColumn` with zero spacing between panels and includes **hands-free Auto-Scroll**: a floating play/pause toggle that smoothly scrolls vertically (`animateScrollBy`) at a configurable speed (`autoScrollSpeed`).

---

## Paged Reader

In `ViewerMode.PagedRtoL` and `ViewerMode.PagedLtoR`, `MihonReader` uses `HorizontalPager` with 3-zone tap navigation:
- **Left zone**: Turn page left (next in RTL, previous in LTR)
- **Right zone**: Turn page right (previous in RTL, next in LTR)
- **Center zone**: Toggle top/bottom reader overlay

---

## Dual-Page Mode

`mihon.kit.ui.reader.spread.DualPageMode` controls side-by-side spreads via `SpreadTransformer.createSpreads`:

| Mode | Behavior |
| :--- | :--- |
| `DualPageMode.Single` | Always displays one page at a time |
| `DualPageMode.DualPage` | Always pairs consecutive pages into `ReaderSpread.Dual` |
| `DualPageMode.AutoLandscapeDual` | Single page in portrait, dual-page spreads in landscape / tablets |

`SpreadTransformer` preserves page `0` (the cover) as a `ReaderSpread.Single` when `isFirstPageCover = true`, and orders `Dual(first, second)` according to reading direction (`isRightToLeft`).

---

## Zoom and Gestures

`MihonReader` supports pinch-to-zoom (`rememberTransformableState` + `transformable`) and double-tap zoom via `detectTapGestures` and `graphicsLayer`, with smooth scaling and automatic centering.

---

## Color Filters

`mihon.kit.ui.reader.filter.ReaderColorFilter.createFilter(mode, contrast, brightness)` applies real-time `ColorMatrix` shaders:

| `ReaderFilterMode` | Effect |
| :--- | :--- |
| `ReaderFilterMode.None` | Original colors |
| `ReaderFilterMode.Invert` | Inverts colors (night mode for white-background manga) |
| `ReaderFilterMode.Grayscale` | Saturates to `0f` for clean monochrome |
| `ReaderFilterMode.InvertAndGrayscale` | Combines grayscale and inversion |

You can also pass `contrast` (e.g., `1.2f` for faint scans) and `brightness` (`-50f` to `+50f`).

---

## Border Cropping

`mihon.kit.ui.reader.crop.BorderCropProcessor.cropBorders(source: Bitmap, threshold: Int = 15)` detects uniform white (`255 - threshold`) or black (`0..threshold`) margins along all four edges of a scanned page and returns a cropped `Bitmap` when margins exceed 2% of width or height.

---

## Volume Key Navigation

When `volumeKeysNavigation = true`, `MihonReader` intercepts hardware `Key.VolumeUp` and `Key.VolumeDown` key events via `onKeyEvent` to flip pages backward and forward for one-handed reading.
