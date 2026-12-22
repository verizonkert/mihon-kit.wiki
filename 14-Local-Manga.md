## LocalSource

`mihon.kit.local.LocalSource` implements `CatalogueSource` with reserved source ID `LocalSource.ID = 0L`, `NAME = "Local source"`, and `LANG = "other"`. It is automatically registered during `MihonKit.initialize(context)`:

```kotlin
val localSource = MihonKit.getLocalSource()
localSource.baseDir = File(context.getExternalFilesDir(null), "local_manga")
```

By default, `baseDir` points to `File(context.filesDir, "local_manga")`.

---

## Supported File Formats

- **Archive formats**: `.cbz`, `.zip`, `.epub`
- **Image formats**: `.jpg`, `.jpeg`, `.png`, `.webp`, `.avif`, `.gif`, `.bmp`

---

## Local Manga Discovery

`LocalSource` expects each manga series to be a subdirectory inside `baseDir`:

```text
local_manga/
└── Manga Title/
    ├── cover.jpg          # (or cover.png, cover.webp, folder.jpg)
    ├── ComicInfo.xml      # optional metadata
    ├── Chapter 01.cbz     # archive chapter
    └── Chapter 02/        # plain folder chapter containing 01.jpg, 02.png, ...
```

- `getPopularManga(page)` returns all discovered manga directories (`hasNextPage = false`).
- `getLatestUpdates(page)` sorts discovered manga by `lastModified()` descending.
- `getSearchManga(page, query, filters)` filters by `title`, `author`, or `genre`.

---

## Chapter Extraction

`getMangaUpdate(manga, chapters, fetchDetails, fetchChapters)` scans the manga directory for:
- Subdirectories containing supported image files
- Files with `.cbz`, `.zip`, or `.epub` extensions

Chapters are sorted descending by filename and assigned `chapter_number` and `date_upload = file.lastModified()`.

---

## ComicInfo.xml

When `fetchDetails = true`, `LocalSource` inspects `ComicInfo.xml` inside the manga directory (or embedded in an archive) using `Jsoup` to populate `SManga` fields such as `author` (`<Writer>`), `artist` (`<Penciller>`), `description` (`<Summary>`), and `genre` (`<Genre>`).

---

## Local Page Loading

`getPageList(chapter)` handles both folder chapters and archive chapters:
- **Directory chapters**: Lists all supported image files sorted by name and returns `Page` items with `file.toURI().toString()`.
- **Archive chapters (`.cbz`, `.zip`, `.epub`)**: Extracts image entries and returns `Page` items pointing to the extracted local image URIs ready for `MihonReader` or Coil.
