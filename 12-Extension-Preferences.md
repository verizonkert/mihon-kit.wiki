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

Each `ConfigurableSource` stores its settings in an isolated Android `SharedPreferences` file named `"source_$id"` (`ConfigurableSource.preferenceKey()`). When `setupPreferenceScreen(screen)` is invoked, the extension populates an AndroidX `PreferenceScreen` with standard `Preference`, `ListPreference`, `EditTextPreference`, `CheckBoxPreference`, and `SwitchPreferenceCompat` items bound to that `SharedPreferences` file.

---

## PreferenceScreen

`ExtensionPreferenceFragment` (subclass of `androidx.preference.PreferenceFragmentCompat`) hosts the extension's `PreferenceScreen` inside a `FragmentContainerView`, creates the `PreferenceScreen` on the main thread using `preferenceManager.createPreferenceScreen(context)`, configures `sharedPreferencesName = configurable.preferenceKey()`, and calls `configurable.setupPreferenceScreen(screen)`.

---

## Compose Integration

Render any `ConfigurableSource`'s settings screen directly in Jetpack Compose using `ExtensionPreferencesScreen`:

```kotlin
@Composable
fun ExtensionSettingsRoute(sourceId: Long) {
    ExtensionPreferencesScreen(sourceId = sourceId)
}
```

> **Note**: `ExtensionPreferencesScreen` requires the hosting `LocalContext.current` to be a `FragmentActivity` (e.g. `AppCompatActivity` or `FragmentActivity`) so it can attach `ExtensionPreferenceFragment` via `supportFragmentManager`. If the source does not implement `ConfigurableSource`, it displays a fallback message.

---

## Reading and Updating Preferences

You can also read or modify a source's preferences programmatically without rendering the UI:

```kotlin
val prefs: SharedPreferences? = MihonKit.getSourcePreferences(sourceId)

// Read a value
val mirrorUrl = prefs?.getString("override_base_url", null)

// Update a value
prefs?.edit()
    ?.putString("override_base_url", "https://mirror.example.com")
    ?.apply()
```

---

## Custom Extension Settings

To check whether a loaded source supports preferences before showing a settings icon in your UI:

```kotlin
val isConfigurable = MihonKit.getConfigurableSource(sourceId) != null
```
