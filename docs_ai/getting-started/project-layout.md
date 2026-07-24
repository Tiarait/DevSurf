# Project layout (when source is available)

Illustrative layout of the private DevSurf repository. Names may change.

```text
├── app/                 Main Android application
├── free/                Free-flavor ads/consent
├── ad-filter/           Ad filter engine (Kotlin)
├── adblock-client/      Native rule matcher
├── docs_ai/             This public documentation
└── gradle/              Version catalog / wrapper
```

## App packages (typical)

```text
…/ua/tiar/devsurf/
  MainActivity, App
  billing/
  core/           constants, icons, utils
  data/           settings, Room, DevTools JS
  di/
  presentation/   ViewModels
  ui/compose/     UI
  webview/        WV, clients, tab manager
```

End users do not need this page. See [../product/user-guide.md](../product/user-guide.md).
