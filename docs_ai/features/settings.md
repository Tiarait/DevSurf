# Feature: Settings

User-facing explanations: [../product/settings-reference.md](../product/settings-reference.md).

## Presentation (implementation)

- Main Settings overlay with categories
- Nested WebView settings and AdBlock filter screens
- Dialogs for selection / confirmation / custom UA

## Categories (summary)

Support (free), Appearance, Search, Browser, Privacy, Data, Developer, DevTools — details in the settings reference.

## Notes for maintainers

- Collect Settings Flows inside the Settings UI, not always at the app root ([../architecture/compose-flows.md](../architecture/compose-flows.md))
- Desktop mode and custom User-Agent are mutually exclusive
