## Requirements

- **Android Gradle Plugin**: Compatible with Kotlin `2.x` and Java `17`
- **Java Compatibility**: Java `17` (`sourceCompatibility` & `targetCompatibility`)
- **Android SDK**:
  - `minSdk`: `26` (or `24` with `isCoreLibraryDesugaringEnabled = true` and `desugar_jdk_libs`)
  - `compileSdk`: `35`+ (built with `37.2`)
  - `targetSdk`: `36`

---

## Gradle Configuration

Ensure your app module's `build.gradle.kts` enables Java 17 (and desugaring if targeting `minSdk 24`):

```kotlin
android {
    compileSdk = 35

    defaultConfig {
        minSdk = 24
        targetSdk = 35
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
        isCoreLibraryDesugaringEnabled = true
    }

    kotlinOptions {
        jvmTarget = "17"
    }
}

dependencies {
    coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:2.1.5")
}
```

---

## Maven Repository Setup

`mihon-kit` can be consumed without any GitHub Personal Access Token (PAT). Add the repository in your root `settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()

        // Option A: GitHub Raw Maven Repository (Zero Token)
        maven {
            url = uri("https://raw.githubusercontent.com/verizonkert/mihon-kit/mvn-repo")
        }

        // Option B: JitPack (Zero Token)
        maven(url = "https://www.jitpack.io") {
            content {
                includeGroup("com.github.verizonkert")
                includeGroup("com.github.mihon")
                includeGroup("com.github.gpanther")
                includeGroup("com.github.zhanghai.quickjs-java")
            }
        }
    }
}
```

---

## Dependency Installation

In your app module's `build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.github.verizonkert:mihon-kit:1.1.0")
}
```

If your project already includes a conflicting transitive dependency (for example `jsoup`), you can exclude it:

```kotlin
dependencies {
    implementation("com.github.verizonkert:mihon-kit:1.1.0") {
        exclude(group = "org.jsoup", module = "jsoup")
    }
}
```

---

## AndroidManifest Configuration

In your app's `AndroidManifest.xml`, declare network permissions and the `<queries>` block so your app can discover installed Mihon/Tachiyomi extension packages on Android 11+ (API 30+):

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
    <uses-permission android:name="android.permission.QUERY_ALL_PACKAGES" />

    <queries>
        <intent>
            <action android:name="tachiyomi.extension" />
        </intent>
    </queries>
</manifest>
```

> **Note**: If you use `ExtensionPackageInstaller.installViaLegacyIntent()`, also configure a `FileProvider` in your `AndroidManifest.xml` with authority `${applicationId}.fileprovider` (or pass a custom `fileProviderAuthority`). If you use `installViaSession` / `installViaShizuku`, also include `REQUEST_INSTALL_PACKAGES` / `REQUEST_DELETE_PACKAGES` as needed by Android.

---

## ProGuard / R8 Configuration

`mihon-kit` and `source-api` ship with `consumer-proguard.pro` files that are automatically merged into your app's R8/ProGuard rules. They preserve `mihon.kit.**` and all `eu.kanade.tachiyomi.source.**` classes that extensions implement or construct via reflection:

```proguard
# Keep MihonKit public API
-keep class mihon.kit.** { public protected *; }

# Types extensions implement, extend or construct
-keep class eu.kanade.tachiyomi.source.Source { public protected *; }
-keep class eu.kanade.tachiyomi.source.Source$DefaultImpls { public protected *; }
-keep class eu.kanade.tachiyomi.source.CatalogueSource { public protected *; }
-keep class eu.kanade.tachiyomi.source.CatalogueSource$DefaultImpls { public protected *; }
-keep class eu.kanade.tachiyomi.source.ConfigurableSource { public protected *; }
-keep class eu.kanade.tachiyomi.source.SourceFactory { public protected *; }
-keep class eu.kanade.tachiyomi.source.UnmeteredSource { public protected *; }
-keep class eu.kanade.tachiyomi.source.model.Filter { public protected *; }
-keep class eu.kanade.tachiyomi.source.model.Filter$* { public protected *; }
-keep class eu.kanade.tachiyomi.source.model.FilterList { public protected *; }
-keep class eu.kanade.tachiyomi.source.model.MangasPage { public protected *; }
-keep class eu.kanade.tachiyomi.source.model.Page { public protected *; }
-keep class eu.kanade.tachiyomi.source.model.SChapter { public protected *; }
-keep class eu.kanade.tachiyomi.source.model.SChapter$Companion { public protected *; }
-keep class eu.kanade.tachiyomi.source.model.SManga { public protected *; }
-keep class eu.kanade.tachiyomi.source.model.SManga$Companion { public protected *; }
-keep class eu.kanade.tachiyomi.source.model.SMangaUpdate { public protected *; }
-keep class eu.kanade.tachiyomi.source.model.UpdateStrategy { public protected *; }
-keep class eu.kanade.tachiyomi.source.online.HttpSource { public protected *; }
-keep class eu.kanade.tachiyomi.source.online.ParsedHttpSource { public protected *; }
```

---

## Version Compatibility

| Artifact | Group ID | Artifact ID | Current Version |
| :--- | :--- | :--- | :--- |
| Core SDK | `com.github.verizonkert` | `mihon-kit` | `1.1.0` |
| Source API | `com.github.verizonkert` | `source-api` | `1.1.0` |
| Core Common | `com.github.verizonkert` | `core-common` | `1.1.0` |
