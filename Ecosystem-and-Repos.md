## Mihon Upstream & Ecosystem

**MihonKit** is built on the official **Mihon** extension contract (`source-api` and `core:common`), making it binary-compatible with standard Mihon / Tachiyomi extension APKs and repositories:

- **Official Mihon:** [mihonapp/mihon](https://github.com/mihonapp/mihon)
- **MihonKit SDK:** [verizonkert/mihon-kit](https://github.com/verizonkert/mihon-kit)

---

## Community Extension Repositories

> **Note on JSON vs. Protobuf (`index.pb`):** `ExtensionRepoService` fetches `index.min.json` (with fallback to `index.json`) and repository metadata from `repo.json` (or `meta/repo.json`). If you pass a URL ending in `/index.pb`, `/index.min.json`, `/index.json`, or `/repo.json`, `ExtensionRepoService.normalizeRepoUrl()` automatically strips the suffix to resolve the base repository URL.

### 1. Keiyoushi (`keiyoushi/extensions`)
Primary community-maintained extension repository for Mihon and compatible forks.
- **Repo:** [github.com/keiyoushi/extensions](https://github.com/keiyoushi/extensions)
- **Base URL:** `https://raw.githubusercontent.com/keiyoushi/extensions/repo`
- **Index JSON:** `https://raw.githubusercontent.com/keiyoushi/extensions/repo/index.min.json`
- **Repo Metadata:** `https://raw.githubusercontent.com/keiyoushi/extensions/repo/repo.json`

### 2. Yuzono (`yuzono/manga-repo`)
Alternative community repository that mirrors Keiyoushi updates alongside additional custom extensions and optimizations.
- **Repo:** [github.com/yuzono/manga-repo](https://github.com/yuzono/manga-repo)
- **Base URL:** `https://raw.githubusercontent.com/yuzono/manga-repo/repo`
- **Index JSON:** `https://raw.githubusercontent.com/yuzono/manga-repo/repo/index.min.json`

### 3. Kavita (`Kareadita/tach-extension`)
Official extension repository for connecting self-hosted Kavita servers.
- **Repo:** [github.com/Kareadita/tach-extension](https://github.com/Kareadita/tach-extension)
- **Base URL:** `https://raw.githubusercontent.com/Kareadita/tach-extension/repo`
- **Index JSON:** `https://raw.githubusercontent.com/Kareadita/tach-extension/repo/index.min.json`

---

## Adding a Repository in MihonKit

```kotlin
val repoService = MihonKit.getExtensionRepoService(context)

// Accepts base URL or direct links ending in /repo.json, /index.min.json, or /index.pb
val repo = repoService.addRepo("https://raw.githubusercontent.com/keiyoushi/extensions/repo/index.min.json")
println("Repo: ${repo.name} | Fingerprint: ${repo.signingKeyFingerprint}")

val extensions = repoService.fetchAllAvailableExtensions()
val apkFile = repoService.downloadExtensionApk(extensions.first())

// Verify signature against repo.signingKeyFingerprint before loading
val loaded = MihonKit.loadExtensionApk(
    context = context,
    apkFile = apkFile,
    expectedSigningFingerprint = repo.signingKeyFingerprint,
)
```

---

## Mihon-Supported Apps

Applications in the Android ecosystem that use Mihon / Tachiyomi-compatible extensions and `.tachibk` backups:

- [Mihon](https://github.com/mihonapp/mihon) (`mihonapp/mihon`)
- [Komikku](https://github.com/komikku-app/komikku) (`komikku-app/komikku`)
- [TachiyomiSY](https://github.com/jobobby04/TachiyomiSY) (`jobobby04/TachiyomiSY`)
- [TachiyomiJ2K](https://github.com/Jays2Kings/tachiyomiJ2K) (`Jays2Kings/tachiyomiJ2K`)
- [Yokai](https://github.com/null2264/yokai) (`null2264/yokai`)
- [Aniyomi](https://github.com/aniyomiorg/aniyomi) (`aniyomiorg/aniyomi`)
- [Neko](https://github.com/neko-reader/Neko) (`neko-reader/Neko`)
