# Guide: Extending DevTools

## Add a new tab (outline)

1. Add enum value in `DevToolsViewModel.DevToolsTab`
2. Gate with a Settings toggle if needed (`AppSettings` + SettingsController)
3. Include in `enabledTabs` logic
4. Add Compose tab under `ui/compose/devtools/<name>/`
5. Wire data: either JS via `DevToolsJsProvider` or Kotlin callbacks from `WV` / `WVClient`
6. Register wiring in `ComposeAppDevToolsWiring` / related coordinators
7. Cap list sizes; clear on navigation if appropriate
8. Document under `docs_ai/features/devtools/`

## Prefer existing patterns

- Console: JS interceptor + ViewModel messages
- Network: mix of OkHttp events + JS
- Elements: JSON DOM + pick bridge
- Injector: Room scripts + `evaluateJavascript`

## Do not

- Load unbounded logs into memory
- Block the main thread on large body parsing
- Assume `WebView.certificate` is non-null when Network proxy is active
