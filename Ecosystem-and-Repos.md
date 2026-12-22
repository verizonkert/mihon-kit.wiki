## Mihon Upstream & Ecosystem

**MihonKit** is built on the official **Mihon** extension contract (`source-api` and `core:common`), making it binary-compatible with standard Mihon / Tachiyomi extension APKs and repositories:

- **Official Mihon:** [mihonapp/mihon](https://github.com/mihonapp/mihon)
- **MihonKit SDK:** [verizonkert/mihon-kit](https://github.com/verizonkert/mihon-kit)

---

## Index Formats: `index.pb` (Protobuf) vs. `index.min.json` (JSON)

Modern Mihon (v0.20.1+) and compatible forks distribute extension catalogs in **Protocol Buffers (`index.pb`)** alongside **JSON (`index.min.json` / `index.json`)**:

- **`index.pb`**: Compact binary Protobuf catalog used as the default in newer Mihon versions (`https://.../repo/index.pb`).
- **`index.min.json` / `index.json`**: Minified JSON catalog parsed directly by `ExtensionRepoService.fetchRepoCatalog(repo)` in MihonKit.
- **URL Normalization in `MihonKit`**: `ExtensionRepoService.normalizeRepoUrl(rawUrl)` automatically strips `/index.pb`, `/index.min.json`, `/index.json`, `/repo.json`, and `/meta/repo.json` to resolve the repository's base URL, so you can pass either an `index.pb` or `index.min.json` URL to `addRepo(...)`.

---

## Community Extension Repositories

### 1. Keiyoushi (`keiyoushi/extensions`)
Primary community-maintained extension repository for Mihon and compatible forks.
- **Repo:** [github.com/keiyoushi/extensions](https://github.com/keiyoushi/extensions)
- **Protobuf (`index.pb`):** `https://github.com/keiyoushi/extensions/raw/repo/index.pb`
- **JSON (`index.min.json`):** `https://raw.githubusercontent.com/keiyoushi/extensions/repo/index.min.json`
- **Repo Metadata:** `https://raw.githubusercontent.com/keiyoushi/extensions/repo/repo.json`

### 2. Yuzono (`yuzono/manga-repo`)
Alternative community repository that mirrors Keiyoushi updates alongside additional custom extensions and optimizations.
- **Repo:** [github.com/yuzono/manga-repo](https://github.com/yuzono/manga-repo)
- **Protobuf (`index.pb`):** `https://github.com/yuzono/manga-repo/raw/repo/index.pb`
- **JSON (`index.min.json`):** `https://raw.githubusercontent.com/yuzono/manga-repo/repo/index.min.json`

### 3. Yuzono Cursed (`yuzono/cursed-manga-repo`)
Cursed (18+) extension store for Mihon and its variants.
- **Repo:** [github.com/yuzono/cursed-manga-repo](https://github.com/yuzono/cursed-manga-repo)
- **Protobuf (`index.pb`):** `https://raw.githubusercontent.com/yuzono/cursed-manga-repo/repo/index.pb`
- **JSON (`index.min.json`):** `https://raw.githubusercontent.com/yuzono/cursed-manga-repo/repo/index.min.json`

### 4. Suwayomi Extension (`Suwayomi/tachiyomi-extension`)
Suwayomi extension repository for Mihon and variants.
- **Repo:** [github.com/Suwayomi/tachiyomi-extension](https://github.com/Suwayomi/tachiyomi-extension)
- **Protobuf (`index.pb`):** `https://github.com/suwayomi/tachiyomi-extension/raw/repo/index.pb`
- **JSON (`index.min.json`):** `https://raw.githubusercontent.com/Suwayomi/tachiyomi-extension/repo/index.min.json`

### 5. Kavita (`Kareadita/tach-extension`)
Official extension repository for connecting self-hosted Kavita servers.
- **Repo:** [github.com/Kareadita/tach-extension](https://github.com/Kareadita/tach-extension)
- **JSON (`index.min.json`):** `https://raw.githubusercontent.com/Kareadita/tach-extension/repo/index.min.json`

### 6. TheNano (`LittleSurvival/copymanga-copy20`)
Mihon extension store focused on Chinese manga/comic sources (e.g., Copymanga).
- **Repo:** [github.com/LittleSurvival/copymanga-copy20](https://github.com/LittleSurvival/copymanga-copy20)

### 7. MHRepo (`marbou92/MHRepo`)
Community-maintained extension repository for Mihon and compatible Tachiyomi-based readers.
- **Repo:** [github.com/marbou92/MHRepo](https://github.com/marbou92/MHRepo)

### 8. Nyora Mihon Extension Store (`Nyora-Manga/nyora-mihon`)
A single fully-local Mihon/Tachiyomi extension bundling the `kotatsu-parsers` engine (~900 on-device sources).
- **Repo:** [github.com/Nyora-Manga/nyora-mihon](https://github.com/Nyora-Manga/nyora-mihon)
- **JSON (`index.min.json`):** `https://raw.githubusercontent.com/Nyora-Manga/nyora-mihon/main/index.min.json`

### 9. Project Nox (`Awerkori/manga-extensoes`)
Project Nox extensions for Mihon and compatible forks — fixes, custom sources, and Keiyoushi sync.
- **Repo:** [github.com/Awerkori/manga-extensoes](https://github.com/Awerkori/manga-extensoes)
- **Protobuf (`index.pb`):** `https://raw.githubusercontent.com/Awerkori/manga-extensoes/repo/index.pb`
- **JSON (`index.min.json`):** `https://raw.githubusercontent.com/Awerkori/manga-extensoes/repo/index.min.json`

---

## Adding a Repository in MihonKit

```kotlin
val repoService = MihonKit.getExtensionRepoService(context)

// Accepts base URL or direct links ending in /repo.json, /index.min.json, or /index.pb
val repo = repoService.addRepo("https://raw.githubusercontent.com/keiyoushi/extensions/repo/index.pb")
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
