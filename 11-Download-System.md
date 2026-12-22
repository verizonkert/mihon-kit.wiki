## ChapterDownloader

`mihon.kit.download.ChapterDownloader` (exposed via `MihonKit.downloadChapter`) downloads a chapter's pages into a target directory and emits reactive `DownloadStatus` updates on `Dispatchers.IO`:

```kotlin
MihonKit.downloadChapter(
    sourceId = sourceId,
    chapter = selectedChapter,
    outputDir = File(context.filesDir, "downloads/${manga.title}/${chapter.name}"),
    pages = null, // optional pre-fetched List<Page>
    saveAsCbz = false,
    manga = selectedManga, // used for ComicInfo.xml when saveAsCbz = true
).collect { status ->
    when (status) {
        is DownloadStatus.Queued -> println("Queued")
        is DownloadStatus.Downloading -> println("${(status.progress * 100).toInt()}% (${status.downloadedPages}/${status.totalPages})")
        is DownloadStatus.Completed -> println("Saved ${status.pageFiles.size} file(s)")
        is DownloadStatus.Error -> println("Failed: ${status.cause.message}")
    }
}
```

---

## Download Lifecycle

1. Emits `DownloadStatus.Queued`.
2. Resolves `Page` list (either from `pages` parameter or `source.getPageList(chapter)`).
3. Iterates pages with zero-padded filenames (`%03d`, or wider if ≥ 1000 pages).
4. Skips any page whose final file already exists and is non-empty.
5. Resolves `page.imageUrl` via `HttpSource.getImageUrl(page)` if blank.
6. Streams image bytes to `<prefix>.tmp` via `HttpSource.getImage(page, existingSize)` (or `OkHttpClient`), detects image extension, and renames to `<prefix>.<ext>`.
7. Optionally packs into `.cbz` via `CbzPacker` if `saveAsCbz = true`.
8. Emits `DownloadStatus.Completed(outputDir, pageFiles)` (or `DownloadStatus.Error(cause)` on failure).

---

## Download Progress & `DownloadStatus`

```kotlin
sealed interface DownloadStatus {
    data object Queued : DownloadStatus
    data class Downloading(val progress: Float, val downloadedPages: Int, val totalPages: Int) : DownloadStatus
    data class Completed(val outputDir: File, val pageFiles: List<File>) : DownloadStatus
    data class Error(val cause: Throwable) : DownloadStatus
}
```

`PageDownloadProgress` is also defined in `DownloadStatus.kt` for per-page byte transfer tracking (`bytesRead`, `totalBytes`, `progress`, `isComplete`, `error`).

---

## Pause / Resume

- **In-Process Resume**: `ChapterDownloader` writes in-flight pages to `.tmp` files and passes `tmpFile.length()` as `existingSize` to `HttpSource.getImage(page, existingSize)` for HTTP 206 partial-content resume, and skips already-completed page files in `outputDir`.
- **Flow Cancellation**: Cancelling the collecting coroutine stops the `Flow` mid-download while preserving already-completed pages on disk for later resumption.

---

## Download Cancellation

For background WorkManager downloads via `DownloadQueueManager`:

```kotlin
val queueManager = MihonKit.getDownloadQueueManager(context)
queueManager.cancel(workId)  // Cancel a single chapter
queueManager.cancelAll()     // Cancel all queued/active downloads (TAG_DOWNLOAD)
```

---

## Background Downloads & WorkManager Integration

`DownloadQueueManager` (`mihon.kit.download.DownloadQueueManager`) enqueues sequential `ChapterDownloadWorker` jobs into WorkManager (`UNIQUE_DOWNLOAD_WORK_NAME = "mihon_kit_chapter_downloads"`, `ExistingWorkPolicy.APPEND_OR_REPLACE`) so downloads survive app kills and reboots:

```kotlin
val queueManager = MihonKit.getDownloadQueueManager(context)

val workId: UUID = queueManager.enqueue(
    sourceId = sourceId,
    manga = selectedManga,
    chapter = selectedChapter,
    requiresWifi = false,
    saveAsCbz = true,
)

queueManager.getDownloadStatusFlow(workId).collect { status ->
    // Observe Queued, Downloading, Completed, or Error
}
```

### Download Automation (`DownloadAutomationManager`)
Obtain via `MihonKit.getDownloadAutomationManager(context)`:
- `autoDownloadNextChapters(...)`: Enqueues the next `count` unread chapters when reading starts.
- `autoDeleteReadChapter(chapterDirOrCbz, mode)`: Deletes read chapters using `AutoDeleteMode` (`Never`, `Immediately`, `After24Hours`, `After7Days`).
- `trimStorageCache(cacheDirs, olderThanMillis, maxSizeBytes)`: Prunes stale disk image caches.

---

## CBZ Export

`CbzPacker` (`mihon.kit.download.CbzPacker`) packages chapter images into `.cbz` archives (`Deflater.BEST_SPEED`) with an embedded `ComicInfo.xml` containing `<Title>`, `<Series>`, `<Number>`, `<Writer>`, `<Penciller>`, `<ScanInformation>`, `<Summary>`, `<Genre>`, and `<PageCount>`:

```kotlin
val cbzFile = MihonKit.packageChapterToCbz(
    chapterDir = outputFolder,
    targetCbzFile = File(outputFolder.parentFile, "${chapter.name}.cbz"),
    manga = selectedManga,
    chapter = selectedChapter,
    deleteSourceAfter = true,
)
```
