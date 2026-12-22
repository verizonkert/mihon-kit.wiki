## Android PackageInstaller

While `MihonKit.loadExtensionApk` runs APKs in memory without system installation, `ExtensionPackageInstaller` (`MihonKit.getPackageInstaller(context)`) lets your app physically install and uninstall extension APKs on Android using all three Mihon installer modes:

1. **Session API** (`installViaSession` / `uninstallViaSession`)
2. **Legacy Intent** (`installViaLegacyIntent` / `uninstallViaLegacyIntent`)
3. **Shizuku** (`installViaShizuku` / `uninstallViaShizuku`)

```kotlin
val installer = MihonKit.getPackageInstaller(context)
```

---

## Session Installation

`installViaSession(apkFile)` streams the APK into an Android `PackageInstaller.Session` (`MODE_FULL_INSTALL`) and listens for `ACTION_INSTALL_COMPLETE`:

```kotlin
installer.installViaSession(apkFile).collect { status ->
    when (status) {
        is InstallStatus.Installing -> println("Installing...")
        is InstallStatus.Success -> println("Installed!")
        is InstallStatus.Error -> println("Error: ${status.message}")
    }
}
```

On Android 12+ (API 31+), it sets `USER_ACTION_NOT_REQUIRED`. If the OS returns `STATUS_PENDING_USER_ACTION`, `ExtensionPackageInstaller` automatically launches the confirmation `Intent` (`Intent.EXTRA_INTENT`).

---

## Legacy Installation

`installViaLegacyIntent(apkFile, fileProviderAuthority)` launches the standard system APK installer dialog using `Intent.ACTION_VIEW` (`application/vnd.android.package-archive`) and `FileProvider`:

```kotlin
installer.installViaLegacyIntent(
    apkFile = apkFile,
    fileProviderAuthority = "${context.packageName}.fileprovider", // default
)
```

---

## Shizuku Integration

If the user has **Shizuku** running and has granted permission to your app, `ExtensionPackageInstaller` can install and uninstall extensions 100% silently in the background with no UI prompts:

```kotlin
if (installer.isShizukuAvailable()) {
    installer.installViaShizuku(apkFile).collect { status ->
        when (status) {
            is InstallStatus.Installing -> println("Installing via Shizuku...")
            is InstallStatus.Success -> println("Silently installed!")
            is InstallStatus.Error -> println("Failed: ${status.message}")
        }
    }
}
```

`isShizukuAvailable()` checks `Shizuku.pingBinder() && Shizuku.checkSelfPermission() == PackageManager.PERMISSION_GRANTED`.

---

## Uninstallation

All three modes support uninstalling an extension by `packageName`:

```kotlin
val pkg = "eu.kanade.tachiyomi.extension.en.asurascans"

// 1. Shizuku silent uninstall
installer.uninstallViaShizuku(pkg).collect { status -> ... }

// 2. PackageInstaller Session uninstall
installer.uninstallViaSession(pkg).collect { status -> ... }

// 3. Legacy Intent uninstall (Intent.ACTION_UNINSTALL_PACKAGE)
installer.uninstallViaLegacyIntent(pkg)
```

---

## Installation Status and Errors

```kotlin
sealed interface InstallStatus {
    data object Installing : InstallStatus
    data object Success : InstallStatus
    data class Error(val message: String) : InstallStatus
}

sealed interface UninstallStatus {
    data object Uninstalling : UninstallStatus
    data object Success : UninstallStatus
    data class Error(val message: String) : UninstallStatus
}
```

Common `Error` causes include missing `REQUEST_INSTALL_PACKAGES` / `REQUEST_DELETE_PACKAGES` permissions, Shizuku not running or permission denied, or signature conflicts with an already-installed package of the same `packageName`.
