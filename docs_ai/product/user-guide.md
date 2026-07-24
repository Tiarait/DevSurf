# DevSurf — User Guide

DevSurf is a mobile browser built for web developers. It uses the Android System WebView and adds built-in DevTools, an ad blocker, and debugging helpers.

This guide explains how to browse, use DevTools, manage the ad blocker, and change settings.

---

## Quick start

1. Open DevSurf and accept the welcome screen.
2. Tap the **address bar** at the top to enter a URL or search query.
3. Browse like any other browser: swipe between tabs, use back/forward, pull down to refresh.
4. Tap the **terminal icon** in the top bar to open **DevTools**.
5. Tap the **menu (⋮)** for more actions: history, screenshots, ad blocking, settings.

---

## Main screen

### Address bar

- Tap it to open full-screen search/URL input.
- Suggestions come from your web history, search history, and the selected search engine.
- Press **Search** or **Open** to go to the page.

### Top bar buttons

| Button | What it does |
|--------|----------------|
| **Terminal** | Open or close DevTools (bottom panel) |
| **Tab count** | Open the tab switcher |
| **Menu (⋮)** | Browser menu (navigation, tools, settings) |

### Tabs

- Tap the tab count to see all open tabs in a grid.
- Tap **New tab** to open another tab.
- Swipe left/right on the page area to switch between tabs.
- Close a tab from the tab switcher.
- Tabs are saved when you leave the app. Under low memory, inactive tabs may be unloaded from RAM (you will see a notice).

### Pull to refresh

If enabled in Settings, pull down on a page to reload it.

### System Back

Back dismisses UI first (pick mode, find-in-page, address input, menus, DevTools), then goes back in page history, then returns to the home page, then asks you to press Back again to leave the app.

---

## Browser menu

Open the menu with the **⋮** button in the top bar.

### Navigation row

- **Back** / **Forward** — page history inside the current tab
- **Info** — page details (URL, security, JavaScript, cookies, User-Agent, certificate)
- **Refresh** / **Stop** — reload or stop loading

### Tools and actions

| Item | Description |
|------|-------------|
| **Eruda ON/OFF** | Show or hide the Eruda in-page console (only if Eruda is enabled in Settings) |
| **Blocked..** | Per-site ad blocker controls and list of blocked requests (only if ad blocker is on) |
| **Block element on site** | Tap an element on the page to block it with a custom filter rule |
| **Save as screenshot** | Capture the visible page or full page (see Settings → JS full screenshot) |
| **Reload & clear** | Reload the page and clear site data (cookies, storage) for this site |
| **History** | Web and search history |
| **Settings** | App settings |
| **Exit** | Close the app |

---

## Long-press menu (links and images)

Long-press a link or image on a page:

- **Copy link** / **Copy image link**
- **Open in new tab**
- **Share**
- **Open in external browser**
- **Inspect element** — opens DevTools on the Elements tab and starts element picking
- **Download** — saves the file to Downloads (storage permission may be required on older Android versions)

---

## Page Info

**Menu → Info**

- **Page** tab: title, URL, host, protocol, security summary, JavaScript/cookies/desktop mode, User-Agent (expandable)
- **Certificate** tab: issuer, validity dates, fingerprint when available (HTTPS)

---

## DevTools

DevTools is a bottom panel with developer tools similar to desktop browser inspectors.

### How to open DevTools

1. Tap the **terminal icon** in the top bar, or
2. Long-press a link/image → **Inspect element**

### Panel controls

- **Drag the handle** at the top to resize the panel height.
- Use the **opacity** control to make the panel more transparent.
- Switch between tabs: **Console**, **Network**, **Elements**, **Js Injector** (tabs can be turned on/off in Settings → DevTools).

### Console tab

Shows messages from the page (`console.log`, errors, warnings).

- Filter by **Errors**, **Warnings**, **Info**, **Logs**
- Type JavaScript and **Run** to evaluate on the page
- **Console history** to re-run previous commands
- **Attach file** to run a JavaScript file on the page

### Network tab

Shows network requests made by the page.

- See method, status, type, size, and time
- Tap a request for headers and body details
- **Tip:** For images, scripts, and styles, enable **Proxy all resources** in Settings → DevTools (more data, slower browsing)

### Elements tab

DOM inspector: pick elements, view styles, edit inline CSS, block elements for the ad filter.

- Refresh / export DOM, pick element, browse tree, View/Styles details
- **Block element** — add a cosmetic ad-block rule
- DOM search in the panel may be temporarily disabled in some builds

### Find in page

Use the find bar from the browser chrome to search text on the page (works better on complex sites than the stock WebView finder).

### Js Injector tab

- Create, edit, import, and delete JavaScript scripts
- **Auto-inject** runs a script when pages load
- Scripts are stored on your device

---

## Eruda (in-page console)

Eruda is a separate mobile debug console **inside the web page** (not the DevTools panel).

- **Settings → Developer → Eruda**, or **Menu → Eruda ON/OFF**

---

## Ad blocker

### Global toggle

**Settings → Privacy & Security → Ad blocker**

### Filter lists

**Settings → Privacy & Security → AdBlock filters**

- **EasyList** downloads on first run
- Add subscriptions by URL, import from file, custom rules, view/edit rules

### Per-site control

**Menu → Blocked..** — disable blocker for this site; see blocked URLs

### Block an element manually

1. Ad blocker and JavaScript enabled  
2. **Menu → Block element on site**  
3. Tap the element → confirm  

---

## History

**Menu → History** — **Web** and **Search** tabs. Clear from History or **Settings → Data → Clear all history**.

---

## Downloads

Long-press → **Download**, or follow the page’s download flow. Files go to system **Downloads**. Older Android may ask for storage permission.

---

## Screenshots

**Menu → Save as screenshot**

- **JS full screenshot** off: visible area only  
- On (default): full scrollable page  
- Preview opens after capture; saving as a file/gallery may not be implemented yet  

---

## Settings

See the full table in [settings-reference.md](settings-reference.md).

Open **Menu → Settings** for Appearance, Search, Browser, Privacy, Data, Developer, and DevTools categories. Free builds may show a **Remove ads** option.

---

## Opening links from other apps

DevSurf can open `http://` and `https://` links via Android “Open with”.

---

## Troubleshooting

### WebView not working

1. Install/update **Android System WebView** or **Chrome**  
2. In Developer options, pick a WebView implementation  
3. Clear DevSurf cache in system settings  
4. Restart the device  

### Page looks wrong

- Toggle **Desktop mode**, ensure **JavaScript** is on, try **Reload & clear**

### Ad blocker too aggressive

- **Menu → Blocked..** → disable for this site, or edit **Custom filter**

### Copy toolbar in the wrong place

Turn off **Settings → Privacy & Security → Copy selection only**.

### DevTools Elements tab missing

Enable **Settings → DevTools → DevTools: Elements**.

### Certificate “unavailable” in Page Info

Usually temporary or still loading; open Info again after the page finishes. HTTPS details appear on the **Certificate** tab when available.

---

## What DevSurf does not have (yet)

- Bookmarks  
- Reliable “save screenshot as file” in all builds (preview exists)  
- Cloud sync across devices  

---

## Privacy note

DevSurf loads content from the sites you visit. History and settings are stored **locally** on your device. See [privacy-notes.md](privacy-notes.md) and the official Privacy Policy for the store listing.
