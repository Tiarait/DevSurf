# Development conventions

## Language & UI

- Kotlin, Jetpack Compose, Material3
- Strings in `res/values/strings.xml` (+ translations); no hard-coded user-facing English in UI when a string resource exists
- Prefer existing `AppIcons` wrappers over raw Material icons when already mapped

## Scope discipline

- Change only what the task needs
- Match local style (naming, imports, Compose patterns)
- Do not add drive-by refactors or unsolicited markdown outside `docs_ai` / requested docs

## Architecture habits

- New screens: Compose under `ui/compose/screen/` or dialogs under `dialogs/`
- New settings: `AppSettings` Flow + SettingsController item + strings
- WebView behavior: `WV` / `WVClient` / `WVCClient`, not Activity
- DevTools state: `DevToolsViewModel` keyed by tab id

## Performance

- Cap unbounded lists (console, network, blocked URLs)
- Avoid always-on collectors in `ComposeApp` for Settings-only state
- Prefer `derivedStateOf` for expensive derived UI lists (DOM)

## Git

- Commit only when the user asks
- No force push to main; no secrets in commits

## Testing mindset

Manual checks matter more currently than large automated UI suites. After WebView/DevTools/adblock changes, verify freeDebug on a real device when possible.
