# Module: `:ad-filter`

Kotlin ad-blocking engine used by the app’s `WVClient`.

## Role

- Download and install filter lists (WorkManager)
- Match network requests via `:adblock-client`
- Element hiding + scriptlets through WebView JS bridges
- Custom filter text storage / merge into detector

## Public API (conceptual)

`AdFilter.create` / `get` / `setupWebView` / `shouldIntercept` / `performScript`, plus ViewModel for filter list UI and download state.

Impl keeps processed data under app private storage (`filesDir` filter data dir). Owns Detector, ElementHiding, Scriptlet helpers.

## App call sites

| Call | Where |
|------|--------|
| `create` | `MainActivity` startup |
| `setupWebView` | `WV` constructor |
| `shouldIntercept` / `performScript` | `WVClient` (gated by app settings) |
| `get` | AdBlock Compose screens, `ComposeApp` |

## Download lifecycle

`download(id)` → unique work chain DownloadWorker → InstallationWorker. First run seeds from app asset default subscriptions JSON.

## Detector

Aggregates subscription clients + optional custom client. Custom checked first; exceptions win. **Validation of custom rule text before merge is incomplete** — invalid rules can break matching (backlog). See [../architecture/ad-blocking-pipeline.md](../architecture/ad-blocking-pipeline.md).

## Cosmetic / scriptlets

`setupWebView` adds JS interfaces; `performScript` injects bundles; page calls back for selectors/scriptlets per document URL.

## Deeper

Full pipeline: [../architecture/ad-blocking-pipeline.md](../architecture/ad-blocking-pipeline.md).  
JNI matcher: [adblock-client.md](adblock-client.md).
