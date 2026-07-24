# Settings reference (user-facing)

Open **Menu → Settings**. This page explains what each control does.

For technical preference key names (maintainers), see [../reference/settings-keys.md](../reference/settings-keys.md).

---

## Support (free version only)

| Setting | Description |
|---------|-------------|
| **Remove ads** | One-time Google Play purchase to disable ads on the settings screens |

Pro builds do not show this category.

---

## Appearance

| Setting | Description |
|---------|-------------|
| **Theme** | Light, Dark, or follow system |
| **Language** | App UI language (many locales) or system default |
| **Blur effects** | Blur the background when overlays (e.g. address / settings) are open. Off by default on many devices |

---

## Search

| Setting | Description |
|---------|-------------|
| **Search engine** | Google, DuckDuckGo, Bing, Yandex, Ecosia (as offered in your build) |

---

## Browser

| Setting | Description |
|---------|-------------|
| **Pull to refresh** | Pull down on a page to reload |
| **Overscroll effect** | Edge bounce when scrolling past the page |
| **Desktop mode** | Request desktop site layouts. **Cannot** be used together with a custom User-Agent |
| **Custom User-Agent** | Override the browser identification string |
| **WebView settings** | Advanced WebView options (see below) |

---

## Privacy & Security

| Setting | Description |
|---------|-------------|
| **JavaScript** | Allow pages to run JavaScript |
| **Ad blocker** | Block ads and trackers using filter lists |
| **AdBlock filters** | Manage subscriptions and custom rules (needs ad blocker on) |
| **Save form data** | Remember form inputs where supported |
| **Do Not Track** | Send a DNT signal to websites |
| **Cookies** | Allow cookies |
| **Third-party cookies** | Allow cookies from other domains (needs cookies on) |
| **Allow copy & selection** | Select text on sites that try to block selection (on by default) |
| **Copy selection only** | Prefer pasting only the selected text without site-added attribution. Off by default — may move the system copy toolbar on some pages |

---

## Data

| Setting | Description |
|---------|-------------|
| **Clear all history** | Remove web and search history |
| **Clear browsing data** | Clear cache, cookies, and WebView storage |
| **Clear all data & restart** | Factory-reset the app and restart |

---

## Developer

| Setting | Description |
|---------|-------------|
| **Eruda** | Inject the Eruda in-page console into pages |
| **JS full screenshot** | Capture the full scrollable page for screenshots |

---

## DevTools

| Setting | Description |
|---------|-------------|
| **DevTools: Console** | Show the Console tab |
| **DevTools: Network** | Show the Network tab |
| **Proxy all resources** | Capture more network detail for images/scripts/styles (slower) |
| **DevTools: Elements** | Show the Elements tab (may be limited on some release builds) |
| **DevTools: Js Injector** | Show the Js Injector tab |

---

## WebView settings (advanced)

**Settings → Browser → WebView settings**

Change these only if you know what you need.

| Area | Options (typical) |
|------|-------------------|
| **Storage** | DOM Storage, file access, content access |
| **Display** | Zoom, built-in zoom controls, wide viewport, load with overview, text auto-sizing, algorithmic darkening (Android 13+) |
| **Behavior** | Media requires gesture, JavaScript can open windows |
| **Security** | Mixed content mode (always allow / never allow / compatibility) |
| **Cache** | Default, cache-first, no cache, cache only |

---

## Related

- [user-guide.md](user-guide.md)  
- [../features/settings.md](../features/settings.md) (implementation notes)
