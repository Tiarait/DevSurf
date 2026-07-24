# FAQ

## For end users

**Where is the full how-to?** → [../product/user-guide.md](../product/user-guide.md)  
**What does this setting do?** → [../product/settings-reference.md](../product/settings-reference.md)  
**Privacy?** → [../product/privacy-notes.md](../product/privacy-notes.md) and the store Privacy Policy  

### Common issues

| Question | Answer |
|----------|--------|
| WebView error on start | Install/update Android System WebView or Chrome |
| Address bar showed a Google `/goto` URL | Fixed in current builds via display-URL resolution; reload if you still see it |
| Certificate tab empty | Wait for load; HTTPS details fill when available |
| DevTools covers the keyboard oddly | Current builds use pan + sheet layout fixes; update the app |
| Elements tab missing | Enable it under Settings → DevTools |
| Ads on Settings | Free build; use Remove ads purchase or Pro flavor |

---

## For AI assistants

1. Prefer **user-guide** + **settings-reference** for “how do I…”  
2. Prefer **architecture/** + **features/** for “how does it work…”  
3. Prefer **qa/gotchas.md** for quirks  
4. Never invent AdMob IDs, IAP SKUs, or API keys — omitted on purpose ([../SECURITY_AND_SHARING.md](../SECURITY_AND_SHARING.md))  
5. Class/file names in architecture docs describe the private codebase layout; they may change  

---

## For people with source access

| Task | Doc |
|------|-----|
| Add a setting | [adding-settings.md](adding-settings.md) |
| Extend DevTools | [adding-devtools.md](adding-devtools.md) |
| Conventions | [conventions.md](conventions.md) |
| Build | [../getting-started/build-and-run.md](../getting-started/build-and-run.md) |

---

## Is the app open source?

Not necessarily. **This documentation** is published so users and assistants can understand the product. Publication of docs does **not** by itself open the application source. See [../NOTICE.md](../NOTICE.md).
