## Backup Architecture

`BackupManager` (`mihon.kit.backup.BackupManager`) exports and imports `.tachibk` backup archives compatible with official **Mihon** and **Tachiyomi**:

```kotlin
val backupManager = MihonKit.getBackupManager(context)
```

---

## `.tachibk` Format

A `.tachibk` file is a **GZIP-compressed Protocol Buffers** stream encoded using `kotlinx.serialization.protobuf.ProtoBuf` with exact `@ProtoNumber` field tags matching Mihon's schema.

When importing, `BackupManager.importFromStream` checks for GZIP magic bytes (`0x1F`, `0x8B`) and automatically decompresses GZIP streams while also supporting uncompressed raw Protobuf streams.

---

## Exporting Backups

You can export to a `File`, an `OutputStream`, or an Android Storage Access Framework `Uri`:

```kotlin
val backupFile = File(context.getExternalFilesDir(null), "backup.tachibk")
backupManager.exportToFile(backup, backupFile)

// Or via SAF Uri:
// backupManager.exportToUri(backup, safUri)
```

---

## Importing Backups

Validate and restore from a `File`, `InputStream`, or SAF `Uri`:

```kotlin
if (backupManager.validate(backupFile)) {
    val restored: Backup = backupManager.importFromFile(backupFile)
    println("Manga: ${restored.backupManga.size}")
    println("Categories: ${restored.backupCategories.size}")
    println("Repos: ${restored.backupExtensionRepos.size}")
}
```

---

## Manga and Chapter Backup Models

Root model `mihon.kit.backup.model.Backup`:

| Field | `@ProtoNumber` | Type |
| :--- | :---: | :--- |
| `backupManga` | `1` | `List<BackupManga>` |
| `backupCategories` | `2` | `List<BackupCategory>` |
| `backupSources` | `100` | `List<BackupSource>` |
| `backupPreferences` | `101` | `List<BackupPreference>` |
| `backupExtensionRepos` | `102` | `List<BackupExtensionRepo>` |

- **`BackupManga`**: Stores `source`, `url`, `title`, `author`, `artist`, `description`, `genre`, `status`, `thumbnailUrl`, custom metadata overrides (`customTitle`, etc.), `chapters: List<BackupChapter>`, `categories: List<Long>`, `tracking: List<BackupTracking>`, `favorite`, `viewer`, `history: List<BackupHistory>`, `updateStrategy`, `excludedScanlators`, and `version`.
- **`BackupChapter`**: Stores `url`, `name`, `scanlator`, `read`, `bookmark`, `lastPageRead`, `dateFetch`, `dateUpload`, `chapterNumber`, and `sourceOrder`.

---

## Category Backup

`BackupCategory` stores `name` (`1`), `order` (`2`), `id` (`3`), and `flags` (`100`).

---

## Extension Repository Backup

`BackupExtensionRepo` stores `baseUrl` (`1`), `name` (`2`), `shortName` (`3`), `website` (`4`), and `signingKeyFingerprint` (`5`), allowing users to restore their configured extension repositories alongside their library.
