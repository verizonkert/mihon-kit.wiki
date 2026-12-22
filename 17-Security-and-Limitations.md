## Extension Trust Model

Mihon / Tachiyomi extensions are compiled Android DEX bytecode running inside your application's process. Because `DelegateLastClassLoader` / `PathClassLoader` executes native JVM/ART bytecode, extensions have the same OS permissions as the host app. Only load extensions from trusted repositories and verify their cryptographic signatures before loading or installing.

---

## APK Signature Verification

`ExtensionSecurityValidator` (`MihonKit.verifyApkSignature`) extracts X.509 signing certificates using `PackageManager.GET_SIGNING_CERTIFICATES` (Android 9+ `SigningInfo`, supporting both `apkContentsSigners` and `signingCertificateHistory`) and `GET_SIGNATURES` on older Android versions, then computes lowercase hex-encoded **SHA-256** fingerprints.

Passing `expectedSigningFingerprint` to `MihonKit.loadExtensionApk(context, apkFile, expectedSigningFingerprint)` enforces verification before any DEX class is loaded and throws `SecurityException` on `Mismatch` or `Error`.

---

## Repository Signing

Repositories declare their expected SHA-256 key in `repo.json` under `meta.signingKeyFingerprint`. Always compare downloaded APKs against `repo.signingKeyFingerprint` before calling `loadExtensionApk` or `ExtensionPackageInstaller`.

---

## Permissions

| Permission | Purpose |
| :--- | :--- |
| `INTERNET` | Required for all `HttpSource` requests, repository syncs, and downloads |
| `ACCESS_NETWORK_STATE` | Required by `NetworkHelper` and WorkManager network constraints |
| `QUERY_ALL_PACKAGES` | Allows `loadAllInstalledExtensions` to discover installed extension APKs on Android 11+ |
| `REQUEST_INSTALL_PACKAGES` | Required if using `ExtensionPackageInstaller` to install APKs onto Android |
| `REQUEST_DELETE_PACKAGES` | Required if using `ExtensionPackageInstaller` to uninstall APKs |

---

## Network Security

- `NetworkHelper` configures `AndroidCookieJar`, `UserAgentInterceptor`, `CloudflareInterceptor`, `RateLimitInterceptor`, and DNS-over-HTTPS (`DohProviders`).
- `MihonKit.initialize` defaults `dohProvider` to `PREF_DOH_CLOUDFLARE` when unset (`-1`), ensuring reliable DNS resolution across networks and emulators.
- Some extensions may target HTTP endpoints or custom mirrors; configure Android `networkSecurityConfig` in your app if cleartext traffic is required for specific local/LAN sources.

---

## Runtime Limitations

- **Android Only**: `:mihon-kit` is an Android library (`.aar`) and depends on Android `Context`, `PackageManager`, `PathClassLoader`/`DelegateLastClassLoader`, `WorkManager`, and `WebView`. It is not a pure JVM desktop library.
- **Process-Level Isolation**: Dynamic APK loading isolates classpaths via `DelegateLastClassLoader`, not OS process sandboxes.
- **`ExtensionPreferencesScreen` Host**: Requires a `FragmentActivity` (such as `AppCompatActivity`) to host `PreferenceFragmentCompat`.

---

## Known Compatibility Issues

- **Old Extensions (`rx.Observable`)**: Legacy extensions implementing `fetchPopularManga` / `fetchChapterList` / `fetchPageList` are bridged via `CatalogueSource` (`awaitSingle()`), which works out of the box.
- **Cloudflare / JS Challenges**: Handled via `CloudflareInterceptor` and `JavaScriptEngine` (QuickJS). Sites requiring interactive WebView verification may require cookies stored in `AndroidCookieJar`.
