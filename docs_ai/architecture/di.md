# Dependency injection (Koin)

## Entry

`App.kt` starts Koin and loads modules from `di/` (e.g. `AppModule.kt`).

## Typical registrations

- `AppSettings`
- Room database + DAOs
- Repositories
- `DevToolsJsProvider`
- ViewModels (`AppViewModel`, `DevToolsViewModel`)
- Billing (as needed)
- AdFilter access (often via `AdFilter.get()` singleton pattern in ad-filter)

Compose: `koinViewModel()`, `koinInject()`.

## Pro detection

`UtilsPro` / flavor-specific helpers expose whether the build is Pro so UI can hide ads and purchase flows.

## Guidance

- Prefer constructor injection for new types.
- Keep Activity free of business logic beyond lifecycle, ads session, and external intents.
- Do not create second competing DI frameworks.
