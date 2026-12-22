## ConfigurableSource

Extensions that expose user-configurable settings (domain/mirror overrides, image quality, account credentials, custom User-Agent) implement `eu.kanade.tachiyomi.source.ConfigurableSource`:

```kotlin
interface ConfigurableSource : Source {
    fun getSourcePreferences(): SharedPreferences =
        Injekt.get<Context>().getSharedPreferences(preferenceKey(), Context.MODE_PRIVATE)

    fun setupPreferenceScreen(screen: PreferenceScreen)
}
```

---

## Preference Architecture

Each `ConfigurableSource` stores its settings in an isolated Android `SharedPreferences` file named `"source_$id"` (`ConfigurableSource.preferenceKey()`). Because MihonKit is a headless SDK, it exposes both raw `SharedPreferences` and a type-safe `TypedSourcePreferences` wrapper so your app can build any settings UI on top.

---

## `TypedSourcePreferences`

```kotlin
val typed: TypedSourcePreferences? = MihonKit.getTypedSourcePreferences(sourceId)

val mirror = typed?.getString("override_base_url", null)
typed?.putString("override_base_url", "https://mirror.example.com")
typed?.putBoolean("high_quality", true)
typed?.putInt("retries", 3)
```

Supported typed methods: `getString`/`putString`, `getBoolean`/`putBoolean`, `getInt`/`putInt`, `getLong`/`putLong`, `getFloat`/`putFloat`, `getStringSet`/`putStringSet`, `remove`, `clear`.

---

## Reading and Updating Preferences

You can also access the underlying `SharedPreferences` directly:

```kotlin
val prefs: SharedPreferences? = MihonKit.getSourcePreferences(sourceId)
val currentMirror = prefs?.getString("override_base_url", null)
```

To check whether a loaded source supports preferences:

```kotlin
val isConfigurable = MihonKit.getSourceCapabilities(sourceId)?.isConfigurable == true
```
