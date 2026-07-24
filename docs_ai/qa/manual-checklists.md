# Manual test checklists

Use on a device or emulator with **Android System WebView** installed.

Do **not** record real purchase tokens or advertising IDs in public bug reports. See [../SECURITY_AND_SHARING.md](../SECURITY_AND_SHARING.md).

---

## A. Browsing smoke

- [ ] Welcome accept / decline
- [ ] Open HTTPS site; address bar shows host
- [ ] Search query uses selected engine
- [ ] New tab / close tab / swipe tabs; restore after leaving the app
- [ ] Pull-to-refresh (if enabled)
- [ ] Back: close menu/sheet → history → home → double-back leaves the app
- [ ] Long-press link: copy / new tab / share
- [ ] Page Info: Page tab + Certificate tab on HTTPS
- [ ] Open a Google search result: bar shows the real site (not stuck on a redirect URL)
- [ ] Favicon appears after load; spinner while loading

---

## B. DevTools

- [ ] Open/close sheet from terminal icon
- [ ] Console: page logs, eval, filters, clear
- [ ] Console with keyboard: sheet stays usable
- [ ] Network: document row; open details
- [ ] Elements: tree, pick, details
- [ ] Block element (adblock on)
- [ ] JS Injector: save, run, auto-inject
- [ ] Disable DevTools tabs in Settings → tabs disappear

---

## C. Ad block

- [ ] Global off / on
- [ ] Filters screen shows list status after first download
- [ ] Per-site disable in Blocked…
- [ ] Custom filter editor opens/saves

---

## D. Settings / data

- [ ] Theme / language
- [ ] Desktop mode vs custom UA conflict message
- [ ] WebView settings apply
- [ ] Clear browsing data / history
- [ ] Blur on/off

---

## E. Free / Pro

- [ ] Free: Remove ads entry visible when applicable
- [ ] Pro: no remove-ads / no settings ads

---

## F. Hotspots

- [ ] Pages load with Network DevTools off
- [ ] Proxy-all left off by default
- [ ] External https link opens in a tab
