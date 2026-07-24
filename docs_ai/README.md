# DevSurf documentation

**Public documentation** for **DevSurf** — an Android browser for web developers (system WebView + built-in DevTools, ad blocker, and debugging tools).

This folder is **self-contained**. You do **not** need the application source code to understand how the product works, how to use it, or how it is designed.

| | |
|--|--|
| **Language** | English |
| **Includes** | User guide, settings, architecture, DevTools, ad blocking, FAQ, QA notes |
| **Excludes** | Secrets, API keys, AdMob unit IDs, keystore material, exploit recipes |

---

## Start here

| You want… | Open |
|-----------|------|
| **How to use the app** | [product/user-guide.md](product/user-guide.md) |
| **What every setting does** | [product/settings-reference.md](product/settings-reference.md) |
| **What the product is** | [overview/product.md](overview/product.md) |
| **How it works (architecture)** | [architecture/overview.md](architecture/overview.md) |
| **DevTools details** | [features/devtools/overview.md](features/devtools/overview.md) |
| **Ad blocker** | [features/ad-blocking.md](features/ad-blocking.md) |
| **Privacy (engineering)** | [product/privacy-notes.md](product/privacy-notes.md) |
| **Roadmap** | [product/roadmap.md](product/roadmap.md) |
| **FAQ for assistants / contributors** | [development/faq.md](development/faq.md) |
| **What we never publish** | [SECURITY_AND_SHARING.md](SECURITY_AND_SHARING.md) |

### For AI assistants (DeepWiki, Cursor, ChatGPT, …)

1. Read [product/user-guide.md](product/user-guide.md) and [product/settings-reference.md](product/settings-reference.md) for end-user answers.  
2. Use [architecture/](architecture/) and [features/](features/) for “how does X work?”  
3. Use [qa/gotchas.md](qa/gotchas.md) for known quirks.  
4. Do not invent product IDs, AdMob IDs, or credentials — they are intentionally omitted.

---

## Folder map

```
docs_ai/
├── README.md                 ← you are here
├── NOTICE.md                 ← docs licensing / scope
├── SECURITY_AND_SHARING.md   ← publishing rules
├── overview/                 ← product summary, glossary
├── product/                  ← user guide, settings, roadmap, privacy
├── features/                 ← browsing, DevTools, adblock, billing
├── architecture/             ← system design (for developers & AI)
├── modules/                  ← logical modules (when source exists)
├── getting-started/          ← build notes (maintainers with source)
├── development/              ← conventions & FAQ
├── reference/                ← locales, assets, setting key names
└── qa/                       ← checklists & gotchas
```

---

## Project identity

| Item | Value |
|------|--------|
| Product | DevSurf |
| Android package (free) | `ua.tiar.devsurf` |
| Android package (pro) | `ua.tiar.devsurfpro` |
| UI | Single Activity, Jetpack Compose |
| Engine | Android System WebView |
| Flavors | Free (optional ads + remove-ads IAP) / Pro (no ads) |

---

## Note on source code

The **application source may remain private**. These docs describe behavior and design so users and AI tools can help without access to the repository. File and class names in architecture pages are **illustrative** of the private codebase layout and may change.
