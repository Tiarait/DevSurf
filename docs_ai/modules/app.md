# Module: `:app`

Main Android application module.

## Responsibilities

- Compose UI and ViewModels
- WebView hosting and tab management
- DevTools UI + wiring
- Settings, history, dialogs
- Billing integration on free builds (remove-ads purchase)
- Assets: home page, default adblock subscriptions
- Flavors: `free` / `pro`

## Depends on

- `:ad-filter` (always)
- `:free` (free flavor only)

## Key packages

See [../getting-started/project-layout.md](../getting-started/project-layout.md).

## Build outputs

APKs/AABs for `freeDebug`, `freeRelease`, `proDebug`, `proRelease` (and install tasks).
