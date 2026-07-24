# Getting started (maintainers)

These notes are for people who **have the source repository**. End users should ignore this page and read [../product/user-guide.md](../product/user-guide.md).

## Prerequisites

- Android Studio / JDK suitable for the project  
- Android SDK matching the app’s compile SDK  
- Device or emulator with **Android System WebView** enabled  

## Flavors

| Flavor | Application ID (typical) | Notes |
|--------|--------------------------|--------|
| free | `ua.tiar.devsurf` | Ads + remove-ads IAP |
| pro | `ua.tiar.devsurfpro` | No ads UI |

## Commands (examples)

```bash
./gradlew :app:assembleFreeDebug
./gradlew :app:assembleProDebug
./gradlew :app:installFreeDebug
```

## Signing

Release signing uses local properties or environment variables. **Never commit** keystore passwords or keystore files. Do not document real secret values in this folder.

## Soft input

The main activity may use `adjustPan`. DevTools layout accounts for that (see [../architecture/ime-and-keyboard.md](../architecture/ime-and-keyboard.md)).

## Troubleshooting

| Symptom | Likely cause |
|---------|----------------|
| Cannot create WebView | System WebView missing/disabled |
| Empty certificate in Page Info | Document loaded via inspection proxy — cert filled from handshake / fallback |
| Settings feels heavy | Prefer lazy Settings collectors (see [../architecture/compose-flows.md](../architecture/compose-flows.md)) |
