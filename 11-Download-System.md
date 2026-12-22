## ChapterDownloader

`mihon.kit.download.ChapterDownloader` (exposed via `MihonKit.downloadChapter`) is a headless, pure-Kotlin Coroutines + OkHttp downloader (zero UI or WorkManager dependency):

```kotlin
val config = DownloadConfig(
    concurrency = 3, // parallel page downloads
    retryPolicy = DownloadRetryPolicy(maxRetries = 2, initialDelayMs = 500L, backoffMultiplier = 2.0),
    minFreeSpaceBytes = 20L * 1024 * 1024,
    cleanupTmpOnCancel = true,
    checkStorageBeforeDownload = true,
)

ChapterDownloader.downloadChapter(
    sourceId = sourceId,
    chapter = selectedChapter,
    outputDir = File(context.filesDir, "downloads/${manga.title}/${chapter.name}"),
    pages = null,
    saveAsCbz = false,
    manga = selectedManga,
    config = config,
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
2. Checks available disk space via `DownloadStorageChecker.requireEnoughSpace` (if `checkStorageBeforeDownload = true`), emitting `DownloadStatus.Error(InsufficientStorageException)` if space is insufficient.
3. Resolves `Page` list (from `pages` or `source.getPageList(chapter)`).
4. Downloads pages sequentially (`concurrency == 1`) or in parallel (`Semaphore(concurrency)`), retrying transient failures per `DownloadRetryPolicy`.
5. Writes each page to `<prefix>.tmp` (supporting HTTP 206 partial resume), detects image MIME extension, and renames to `<prefix>.<ext>`.
6. Optionally packs into `.cbz` via `CbzPacker` if `saveAsCbz = true`.
7. Emits `DownloadStatus.Completed(outputDir, pageFiles)`.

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

---

## Pause / Resume & Cancellation

- **Partial Resume**: `ChapterDownloader` writes in-flight pages to `.tmp` files and passes `tmpFile.length()` as `existingSize` to `HttpSource.getImage(page, existingSize)` (or sends `Range: bytes=$existingSize-` on the fallback `OkHttpClient` path) for HTTP 206 resume. Already-completed page files in `outputDir` are skipped.
- **Cancellation**: Cancelling the collecting coroutine propagates `CancellationException` cleanly (never emitting a fake `DownloadStatus.Error`) and deletes `*.tmp` files when `cleanupTmpOnCancel = true`.

---

## CBZ Export

`CbzPacker` (`mihon.kit.download.CbzPacker`) packages chapter images into `.cbz` archives (`Deflater.BEST_SPEED`) with an embedded `ComicInfo.xml`:

```kotlin
val cbzFile = MihonKit.packageChapterToCbz(
    chapterDir = outputFolder,
    targetCbzFile = File(outputFolder.parentFile, "${chapter.name}.cbz"),
    manga = selectedManga,
    chapter = selectedChapter,
    deleteSourceAfter = true,
)
```
