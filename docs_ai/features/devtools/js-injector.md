# DevTools — JS Injector

## Storage

**Entity:** `JsUserScriptEntity` (`js_user_scripts`)

| Field | Role |
|-------|------|
| `id` | PK |
| `name` | Display name |
| `fileName` | Content file key |
| `injectOnStart` | Auto-run on page start |
| `createdAt` / `updatedAt` | Timestamps |

Content read via `JsUserScriptRepository.readScriptContent` (files on disk).

UI: `JsInjectorTab` — list, edit, run, toggle auto-inject.

---

## Manual run

User triggers `evaluateJavascript` on the current `WV` from the tab (editor / run actions).

---

## Auto-inject timing

In `WebBrowser`’s `onPageStarted` override, after `super.onPageStarted`:

1. Require `javaScriptEnabled` and `settings.isDevToolsJsInjectorEnabled`
2. Coroutine `delay(50)`
3. `jsUserScriptRepository.getAutoInjectOnce()` (`injectOnStart = 1`)
4. `evaluateJavascript(content)` for each non-blank script

Runs **per navigation start**, not only once per app session (name “Once” refers to the query helper, not “install once”).

---

## vs Local overrides (roadmap)

| | JS Injector | Local overrides (planned) |
|--|-------------|---------------------------|
| Mechanism | `evaluateJavascript` after start | Replace response in `shouldInterceptRequest` |
| Binding | Global scripts | Per-domain + URL pattern |
| Analog | Userscript managers | Chrome DevTools Overrides |

---

## Settings

- `isDevToolsJsInjectorEnabled`
