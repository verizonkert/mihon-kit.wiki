## Repository Architecture

`ExtensionRepoService` (`mihon.kit.repo.ExtensionRepoService`) implements Mihon's online extension repository specification with URL validation, priority-ordered persistence, health diagnostics, update detection, and trusted SHA-256 fingerprint management:

```kotlin
val repoService = MihonKit.getExtensionRepoService(context)
```

---

## Repository Configuration

`ExtensionRepo` (`mihon.kit.model.ExtensionRepo`):

```kotlin
@Serializable
data class ExtensionRepo(
    val baseUrl: String,
    val name: String,
    val shortName: String? = null,
    val website: String? = null,
    val signingKeyFingerprint: String? = null,
    val priority: Int = 0,
    val enabled: Boolean = true,
    val lastRefreshedAt: Long? = null,
)
```

`validateRepoUrl(rawUrl)` ensures a valid `http`/`https` URL and strips `/index.pb`, `/index.min.json`, `/index.json`, `/repo.json`, and `/meta/repo.json`.

---

## Adding, Prioritizing & Removing Repositories

```kotlin
// Add repository (optionally set priority and requireReachable = true)
val repo = repoService.addRepo(
    rawUrl = "https://raw.githubusercontent.com/keiyoushi/extensions/repo",
    priority = 0,
    requireReachable = true,
)

// List saved repositories sorted by priority ascending (0, 1, 2...)
val savedRepos: List<ExtensionRepo> = repoService.getSavedRepos()

// Update priority or enable/disable
repoService.setRepoPriority(repo.baseUrl, priority = 1)
repoService.setRepoEnabled(repo.baseUrl, enabled = true)

// Remove a repository
val removed: Boolean = repoService.removeRepo(repo.baseUrl)
```

---

## Repository Index Formats

Extension repositories typically publish:
- **`repo.json`** (or `meta/repo.json`): Repository metadata and `signingKeyFingerprint`.
- **`index.min.json`** (or `index.json`): Minified JSON catalog parsed by `ExtensionRepoService.fetchRepoCatalog`.
- **`index.pb`**: Binary Protocol Buffers catalog used by Mihon v0.20.1+. `validateRepoUrl` / `normalizeRepoUrl` accepts URLs ending in `/index.pb` and resolves the base URL.

### `repo.json` Example
```json
{
  "meta": {
    "name": "Keiyoushi Extensions",
    "shortName": "Keiyoushi",
    "website": "https://keiyoushi.github.io",
    "signingKeyFingerprint": "6961d46e8e..."
  }
}
```

### `index.min.json` Entry Example
```json
[
  {
    "name": "Tachiyomi: MangaDex",
    "pkg": "eu.kanade.tachiyomi.extension.all.mangadex",
    "apk": "tachiyomi-all.mangadex-v1.4.12.apk",
    "lang": "all",
    "code": 1412,
    "version": "1.4.12",
    "nsfw": 0,
    "sources": [
      {
        "id": "2499283573021220255",
        "name": "MangaDex",
        "lang": "en",
        "baseUrl": "https://mangadex.org"
      }
    ]
  }
]
```

Each `AvailableExtension` provides `isNsfw`, `apkUrl`, `iconUrl`, and `repoSigningKeyFingerprint`.

---

## Fetching, Health Checks & Update Detection

```kotlin
// Refresh all enabled repos with per-repo health/error reports
val refresh: RepoCatalogRefreshResult = repoService.refreshAllRepos()
refresh.repoResults.forEach { r ->
    println("${r.repo.name}: ${r.status} (${r.extensionCount} extensions)")
}

// Duplicate resolution: highest AvailableExtension.code wins; ties break by repo priority
val allAvailable: List<AvailableExtension> = refresh.extensions

// Check single repo health (HEALTHY, UNREACHABLE, INVALID_RESPONSE, PARSE_ERROR)
val health = repoService.checkRepoHealth(repo)

// Detect updates for currently loaded extensions
val updates: List<ExtensionUpdateInfo> = repoService.findAvailableUpdates()
```

---

## Downloading Extension APKs

```kotlin
val apkFile: File = repoService.downloadExtensionApk(
    extension = allAvailable.first(),
    destinationDir = File(context.cacheDir, "extension_apks"),
)
```

---

## Repository Signing Keys & Trust Management

Manage trusted SHA-256 fingerprints with `ExtensionRepoService`:

```kotlin
repoService.trustFingerprint(fingerprint)
repoService.revokeFingerprint(fingerprint)
val isTrusted = repoService.isFingerprintTrusted(fingerprint)
repoService.updateRepoSigningFingerprint(repo.baseUrl, newFingerprint)
```

---

## APK Signature Verification

Use `MihonKit.verifyApkSignature` before loading or installing an APK:

```kotlin
val result = MihonKit.verifyApkSignature(
    context = context,
    apkFile = apkFile,
    expectedFingerprint = availableExt.repoSigningKeyFingerprint,
)

when (result) {
    is SignatureVerificationResult.Trusted -> {
        val ext = MihonKit.loadExtensionApk(context, apkFile, result.fingerprint)
    }
    is SignatureVerificationResult.Mismatch -> {
        // Certificate does not match expected fingerprint
    }
    is SignatureVerificationResult.Error -> {
        // Corrupted APK or missing certificates
    }
}
```
