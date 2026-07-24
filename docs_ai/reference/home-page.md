# Home page (`home.html`)

## Role

Local start / new-tab experience loaded as a `file:///android_asset/…` URL (exact URL built via `BrowserConstants.buildHomeUrl` with theme/engine params as implemented).

## Design intent

- Minimal, settings-like dark UI (`#121212` / surface tones aligned with `Theme.kt`)
- App icon from `assets/app_icon.png`
- Search field + search-engine pills
- Small footer promo links (Play / website / GitHub) — keep subdued
- Not a marketing landing with hero clutter

## Address bar

When the current tab is home, chrome may show a **placeholder** (search hint) instead of the raw `file://` URL.

## Editing

File: `app/src/main/assets/home.html`  
Keep JS/CSS self-contained; avoid shipping secrets or unpublished URLs in footer links if this asset is ever shared alone.

## Related

- [assets.md](assets.md)
- [../features/browsing.md](../features/browsing.md)
- [../architecture/url-display.md](../architecture/url-display.md)
