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

## Apps Supporting Mihon / Tachiyomi Extensions

> **Note:** The applications below support **Mihon / Tachiyomi-compatible extensions** in the wider ecosystem. They are listed for ecosystem compatibility reference and do **not** necessarily use `mihon-kit`. Ecosystem directory & compatibility data credited to [Miyomi](https://miyomi.app/) ([miyomi.app/software/mihon](https://miyomi.app/software/mihon)).

| App | Content | Platforms | Notes |
| :--- | :--- | :--- | :--- |
| **Mihon** | Manga | Android | Official successor to Tachiyomi ([mihonapp/mihon](https://github.com/mihonapp/mihon)) |
| **Animetail** | Anime, Manga | Android | Anime & manga player/reader based on Mihon / Aniyomi |
| **Aniyomi** | Manga, Anime | Android | Free and open-source Android manga reader and anime player |
| **AnymeX** | Anime, Manga, Light Novel | Android, Apple, Windows+ | Open-source multi-service tracker & reader (AL, MAL, SIMKL) |
| **Ascent Browser** | Manga | Android | Android browser with dedicated manga reader, library, and in-page translation |
| **Atahon** | Manga | Android | Modern offline-first Android manga reader with Tachiyomi-compatible extensions |
| **DeepSync** | Anime, Manga, Light Novel | Android, Windows, Linux | Multi-platform manga, light-novel reader and anime player |
| **DropSauce** | Manga, Light Novel | Android | Jetpack Compose & M3 Expressive manga and novel reader |
| **Editotsu** | Anime, Manga | Android | Dantotsu-based app with AniList and MyAnimeList tracking |
| **Foxlations** | Manga, Light Novel | iOS, Android, Windows | Manga, manhwa, light-novel, and video reader |
| **Futon** | Manga | Android | Kotatsu fork continuing development with Mihon extension compatibility |
| **Kaisoku** | Manga | Android | Kotatsu fork with built-in sources and Mihon/Tachiyomi-compatible extensions |
| **Kiroku** | Anime, Manga | Android | Fork of ReDantotsu for anime and manga |
| **Kitsu-X** | Anime, Manga | Android | Open-source anime and manga platform based on Aniyomi |
| **Komikku** | Manga | Android | Free and open-source manga reader for Android ([komikku-app/komikku](https://github.com/komikku-app/komikku)) |
| **Kototoro** | Manga, Anime, Light Novel | Android, Windows, Apple | Brings manga, novels, and video into one reader |
| **Kumo** | Manga | Android | Fork of Mihon with custom changes and patches from other forks |
| **Kybio** | Manga | Windows, Android | Open-source manga reader for Android and Windows, built on Mihon |
| **Moku** | Manga, Light Novel, Anime | Windows, Linux, macOS | Cross-platform desktop app for manga, light novels, and anime |
| **Neiro** | Manga | Android | Mihon fork with music and other tweaks |
| **Neko** | Manga | Android | Specialized MangaDex / Tachiyomi-based reader ([neko-reader/Neko](https://github.com/neko-reader/Neko)) |
| **Nekoyomi** | Anime, Manga, Light Novel | Android | Anime, novel, and manga reader for Android |
| **Nyora** | Manga | Android, Apple, Windows+ | Multiplatform manga reader with AI page translation and offline downloads |
| **OtakuWorld** | Anime, Manga | Android | Anime Watcher, Manga Reader, and Novel Reader |
| **Reikai** | Manga, Light Novel | Android | Open-source Android reader built on Mihon for manga and light novels |
| **Rokku** | Manga | Android | Open-source Android app for browsing, organizing, and tracking manga |
| **ShinKu** | Manga | Android | Enhanced fork of TachiyomiSY / Mihon |
| **StreamLah** | Multi, Anime, Manga, Light Novel | macOS, Windows, Linux+ | Open-source media player and reader |
| **Suwayomi** | Manga | Windows, macOS, Linux | Rewrite of Tachiyomi for Desktop |
| **Tachiyomi AT** | Manga | Android | Mihon/Tachiyomi fork with automatic manga translation features |
| **Tachiyomi AZ** | Manga | Android | Open-source manga and doujinshi reader for Android |
| **Tachiyomi J2K** | Manga | Android | Feature-rich Tachiyomi fork ([Jays2Kings/tachiyomiJ2K](https://github.com/Jays2Kings/tachiyomiJ2K)) |
| **Tachiyomi SY** | Manga | Android | Feature-packed Mihon fork ([jobobby04/TachiyomiSY](https://github.com/jobobby04/TachiyomiSY)) |
| **Tadami** | Manga, Anime, Light Novel | Android | Modern fork of Aniyomi featuring the Aurora theme |
| **Taison** | Manga | Android | Legacy open-source Android manga reader forked from Mihon |
| **Tsuki** | Manga, Light Novel | Android | Android Manga and Light Novel reader with auto parser detection |
| **Tsumiru** | Manga | Android, macOS, Linux+ | Manga and webtoon reader for Suwayomi server |
| **Tsundoku** | Light Novel, Manga | Android | Free and open-source novel and manga reader for Android |
| **Yokai** | Manga | Android | Maintained Tachiyomi J2K / Mihon-compatible fork ([null2264/yokai](https://github.com/null2264/yokai)) |
| **Yomihon** | Manga | Android | Mihon fork with built-in OCR (text recognition) |
| **Zangetsu** | Anime, Manga, Light Novel, Multi | Android | Modern, open-source streaming and reading app for Android |
| **chimahon** | Manga, Light Novel, Anime | Android | Mihon-focused immersion fork with Manga, Novel, and Anime support |
| **hayai** | Manga, Light Novel | Android | Fork of Yōkai with features from the Tachiyomi ecosystem and novel support |
| **hyoukan** | Manga | Android | Free and open-source manga reader for Android |
| **taihon** | Manga | Android | Fork of Mihon focused on speed and customizability |
