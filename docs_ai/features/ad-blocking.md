# Feature: Ad blocking

## User-facing controls

| Control | Where |
|---------|--------|
| Global on/off | Settings → Privacy |
| Filter lists | Settings → AdBlock filters |
| Custom filter / rules editor | AdBlock screens |
| Per-site disable + blocked list | Menu → Blocked… |
| Block element | Menu or Elements → pick → confirm |

## Stack (one glance)

```text
Settings gate → WVClient → AdFilter → Detector → AdBlockClient (JNI)
                         ↘ performScript → hiding + scriptlets
```

Deep dive: [../architecture/ad-blocking-pipeline.md](../architecture/ad-blocking-pipeline.md).

## Default list

Seeded from `assets/adblock_default_subscriptions.json` (EasyList-class subscription) on first AdFilter install.

## Custom rules

Edited in `AdBlockCustomFilterScreen`. Invalid syntax can break the matcher — validation is a known backlog item. Do not ship sample “breakage” rules in public docs ([../SECURITY_AND_SHARING.md](../SECURITY_AND_SHARING.md)).

## Block element

Picking produces a cosmetic hide rule (`##` + CSS selector) stored in the custom filter path — see Elements / picking docs.

## Modules

- [../modules/ad-filter.md](../modules/ad-filter.md)
- [../modules/adblock-client.md](../modules/adblock-client.md)
