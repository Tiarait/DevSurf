# Reference: Settings keys (maintainers)

Internal preference / Flow **names** used in the codebase. End users should read [../product/settings-reference.md](../product/settings-reference.md) instead.

Preferences are stored in an app SharedPreferences file (legacy name from early project branding). Treat the filename as an implementation detail.

## Onboarding / monetization

| Key / property | Notes |
|----------------|-------|
| `isWelcomeAccepted` | Welcome dialog |
| `isSettingsNoticeAcknowledged` | Settings notice before ads |
| `isAdsRemoved` | Remove-ads entitlement flag |
| `adsPurchaseToken` | Preference key name for stored Play purchase token (value never documented) |

## Appearance / locale

| Property | Notes |
|----------|-------|
| `themeMode` | ThemeMode enum |
| `appLanguage` | AppLanguage enum |
| `isUseBlurUI` | Blur overlays; default off |

## Search / browser chrome

| Property | Notes |
|----------|-------|
| `searchEngine` | SearchEngine enum |
| `isPullToRefresh` | |
| `isOverScrollMode` | |
| `isDesktopMode` | Conflicts with custom UA |
| `customUserAgent` | |

## Privacy

| Property | Notes |
|----------|-------|
| `isJavaScriptEnabled` | |
| `isAdBlockEnabled` | |
| `adBlockDisabledHosts` | Set of hosts |
| `isSaveFormData` | |
| `isDoNotTrack` | |
| `isCookiesEnabled` | |
| `isThirdPartyCookiesEnabled` | |
| `isBypassCopyRestrictions` | |
| `isCopySelectionOnly` | |

## WebView advanced

| Property | Notes |
|----------|-------|
| `isDomStorageEnabled` | |
| `isFileAccessEnabled` | |
| `isContentAccessEnabled` | |
| `mixedContentMode` | int |
| `isZoomEnabled` | |
| `isBuiltInZoomControls` | |
| `cacheMode` | int |
| `isWideViewPortEnabled` | |
| `isLoadWithOverviewMode` | |
| `isAlgorithmicDarkeningEnabled` | |
| `isMediaPlaybackRequiresGesture` | |
| `isJsCanOpenWindows` | |
| `isTextAutoSizingEnabled` | |

## Developer / DevTools

| Property | Notes |
|----------|-------|
| `isErudaInject` | |
| `isJsFullScreenshot` | |
| `isDevToolsConsoleEnabled` | |
| `isDevToolsNetworkEnabled` | |
| `isDevToolsNetworkProxyAllResources` | |
| `isDevToolsElementsEnabled` | |
| `isDevToolsJsInjectorEnabled` | |
| `isDevToolsResetOnNavigation` | |
| `devToolsHeightFraction` | float |
| `devToolsOpacity` | float |

## Other

| Property | Notes |
|----------|-------|
| `customHeaders` | Map serialized in prefs |
| `isDebugBuild` | Derived from ApplicationInfo |

Combined observation: `webViewRuntimeConfigChanges`.
