# Product overview

## What DevSurf is

**DevSurf** is an Android browser for web developers and power users. It uses the **system WebView** and adds:

- Built-in **DevTools** (Console, Network, Elements, JS Injector)
- Optional **Eruda** in-page console
- **Ad blocking** (EasyList-class lists + custom rules)
- Multi-tab browsing with local persistence
- History, downloads, screenshots, long-press context menus
- Rich **settings** (privacy, WebView, DevTools)

It is **not** a Chromium fork: rendering and the platform TLS trust store come from Android System WebView / Chrome WebView on the device.

---

## Who it is for

| Audience | Why |
|----------|-----|
| Mobile web developers | Inspect and debug on a real phone |
| QA / power users | Ad block, UA, desktop mode, DevTools Network |
| Privacy-conscious users | DevTools logs stay on device; no DevSurf cloud sync for tabs/console |

---

## Editions

| Edition | Package (typical) | Notes |
|---------|-------------------|--------|
| Free | `ua.tiar.devsurf` | May show ads on Settings; optional one-time remove-ads purchase |
| Pro | `ua.tiar.devsurfpro` | No ads / no billing UI in the pro flavor |

---

## Feature map

| Area | Docs |
|------|------|
| How to use | [user-guide.md](../product/user-guide.md) |
| Settings | [settings-reference.md](../product/settings-reference.md) |
| Browsing | [../features/browsing.md](../features/browsing.md) |
| Tabs | [../features/tabs.md](../features/tabs.md) |
| DevTools | [../features/devtools/overview.md](../features/devtools/overview.md) |
| Ad block | [../features/ad-blocking.md](../features/ad-blocking.md) |
| Architecture | [../architecture/overview.md](../architecture/overview.md) |

---

## High-level design (one paragraph)

A single Android Activity hosts a Jetpack Compose UI. Tabs keep WebView instances (and can unload them under memory pressure). Overlays (Settings, History, AdBlock) are state-driven. DevTools is a bottom sheet fed by page JS hooks and, for many main-document requests, an HTTP proxy path used for inspection. Ad blocking runs on request intercept plus cosmetic/scriptlet injection.

More: [../architecture/overview.md](../architecture/overview.md).
