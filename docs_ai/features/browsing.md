# Feature: Browsing

## Address bar

- Tap opens full-screen `InputAddress`.
- Accepts URL or search query (engine from Settings).
- Suggestions: history + search history + engine suggestions service.
- Home page shows placeholder instead of raw `file://` asset URL when configured.

## Display URL vs WebView URL

Some sites (notably Google mobile redirect `/goto`) keep an opaque `WebView.url` while rendering another document. DevSurf resolves a **display URL** for the chrome and history when possible.

Deep dive: [../architecture/url-display.md](../architecture/url-display.md). Favicon/SSL: [../architecture/favicon-and-page-info.md](../architecture/favicon-and-page-info.md).

## Navigation

- In-page back/forward via WebView history
- System back: UI chrome → WebView history → home → double-back to exit (`BrowserBackHandler`)
- External `VIEW` intents open URLs in a tab (`MainActivity`)

## Page Info

Menu → Info: title, URL, host, protocol, security summary, JS/cookies/desktop flags, collapsible User-Agent, Certificate tab (issuer, dates, fingerprint when available).

## Context menu

Long-press links/images: copy, open external / new tab, share, download, inspect (if Elements enabled).

## Downloads

Coordinated in Compose layer; permission messaging for storage where required.

## Home page

`assets/home.html` — minimal dark UI aligned with app theme; search + engine pills; small footer links.
