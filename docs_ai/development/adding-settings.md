# Guide: Adding a setting

## Checklist

1. **AppSettings** — property + `MutableStateFlow` / public `StateFlow`; persist via `setPref` / `getPref`
2. **If WebView-affecting** — include the Flow in `webViewRuntimeConfigChanges` (or apply in `WV.applySettings` and ensure the combined Flow covers it)
3. **Strings** — title/subtitle in `values/strings.xml` (+ `values-ru` at minimum if project keeps RU in sync)
4. **SettingsController** — `SettingsItem` in the right category (`Toggle`, `Navigation`, `Selection`, `Action`)
5. **Consumers** — WebView, DevTools wiring, menu visibility, etc.
6. **Docs** — add key to [../reference/settings-keys.md](../reference/settings-keys.md)

## Types

See `SettingsItemType` in `data/model/`.

## Dialogs

For selection lists, reuse `SelectionDialog`. For destructive actions, `ConfirmationDialog`.

## Lazy collection

Ensure new Settings UI Flows are collected inside Settings overlay builders, not always at ComposeApp root.
