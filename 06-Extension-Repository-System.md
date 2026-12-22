## Repository Architecture

`ExtensionRepoService` (`mihon.kit.repo.ExtensionRepoService`) implements Mihon's online extension repository specification. It manages repository URLs in `SharedPreferences` (`"mihon_extension_repos"`), fetches repository metadata (`repo.json`), parses extension catalogs (`index.min.json` / `index.json`), and downloads extension APKs.

Obtain the singleton service via:

```kotlin
val repoService = MihonKit.getExtensionRepoService(context)
```

---

## Repository Configuration

A saved repository is represented by `mihon.kit.model.ExtensionRepo`:

```kotlin
@Serializable
data class ExtensionRepo(
    val baseUrl: String,
    val name: String,
    val shortName: String? = null,
    val website: String? = null,
    val signingKeyFingerprint: String? = null,
)
```

`ExtensionRepoService.normalizeRepoUrl(rawUrl)` strips trailing slashes and known index/metadata suffixes (`/index.min.json`, `/index.json`, `/index.pb`, `/repo.json`, `/meta/repo.json`) so users can paste any repo URL variant.

---

## Adding Repositories

```kotlin
// Accepts base URL or direct links to repo.json / index.min.json
val repo = repoService.addRepo("https://raw.githubusercontent.com/keiyoushi/extensions/repo")
println("Added: ${repo.name} | Key: ${repo.signingKeyFingerprint}")

// List saved repositories
val savedRepos: List<ExtensionRepo> = repoService.getSavedRepos()

// Remove a repository
repoService.removeRepo(repo.baseUrl)
```

When `addRepo` runs, `fetchRepoDetails` tries `$baseUrl/repo.json` and then `$baseUrl/meta/repo.json`. If neither exists, it falls back to using the last URL path segment as `name`.

---

## Repository Index Formats

Extension repositories typically publish:
- **`repo.json`** (or `meta/repo.json`): Repository metadata and `signingKeyFingerprint`.
- **`index.min.json`** (or `index.json`): Minified JSON catalog parsed by `ExtensionRepoService.fetchRepoCatalog`.
- **`index.pb`**: Binary Protocol Buffers catalog used by Mihon v0.20.1+. `ExtensionRepoService.normalizeRepoUrl` accepts URLs ending in `/index.pb` and resolves the base URL so `fetchRepoCatalog` can query `index.min.json` / `index.json`.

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

Each entry deserializes into `AvailableExtension`, which provides computed properties:
- `isNsfw`: `nsfw == 1`
- `apkUrl`: returns `apk` if it starts with `http://` or `https://`, otherwise `"$repoBaseUrl/apk/$apk"`
- `iconUrl`: `"$repoBaseUrl/icon/$pkg.png"`

---

## Fetching Available Extensions

```kotlin
// Query a single repository
val repoItems: List<AvailableExtension> = repoService.fetchRepoCatalog(repo)

// Query ALL saved repositories (deduplicated by pkg, keeping highest version code)
val allAvailable: List<AvailableExtension> = repoService.fetchAllAvailableExtensions()
```

`fetchRepoCatalog` tries `$baseUrl/index.min.json` first and falls back to `$baseUrl/index.json`.

---

## Downloading Extension APKs

```kotlin
val apkFile: File = repoService.downloadExtensionApk(
    extension = allAvailable.first(),
    destinationDir = File(context.cacheDir, "extension_apks"), // default
)
```

---

## Repository Signing Keys

Each `ExtensionRepo` can declare a `signingKeyFingerprint` (lowercase hex-encoded SHA-256 certificate fingerprint) in `repo.json`. This allows your app to verify that downloaded APKs were signed by the repository maintainer and have not been tampered with.

---

## APK Signature Verification

Use `MihonKit.verifyApkSignature` (backed by `ExtensionSecurityValidator`) before loading or installing an APK:

```kotlin
val result = MihonKit.verifyApkSignature(
    context = context,
    apkFile = apkFile,
    expectedFingerprint = repo.signingKeyFingerprint,
)

when (result) {
    is SignatureVerificationResult.Trusted -> {
        // Safe to load or install; result.fingerprint is the matched SHA-256 hex string
        val ext = MihonKit.loadExtensionApk(context, apkFile, repo.signingKeyFingerprint)
    }
    is SignatureVerificationResult.Mismatch -> {
        // WARNING: Actual certificate does not match repo.signingKeyFingerprint
    }
    is SignatureVerificationResult.Error -> {
        // Corrupted APK or no signing certificates found
    }
}
```

You can also inspect an already-installed package's fingerprint with `ExtensionSecurityValidator.getInstalledPackageFingerprint(context, packageName)`.
