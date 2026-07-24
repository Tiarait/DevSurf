# Reference: Localization

## Resource folders

Under `app/src/main/res/`:

| Folder | Locale |
|--------|--------|
| `values` | Default (English) |
| `values-de` | German |
| `values-es` | Spanish |
| `values-fr` | French |
| `values-hi` | Hindi |
| `values-it` | Italian |
| `values-ja` | Japanese |
| `values-ko` | Korean |
| `values-pl` | Polish |
| `values-pt-rBR` | Portuguese (Brazil) |
| `values-ru` | Russian |
| `values-uk` | Ukrainian |
| `values-zh` | Chinese (Simplified, as configured) |
| `values-night` | Night-qualified resources (not a language) |

Language folders may be added or removed between releases; missing translations fall back to the default English `values` pack.

## App language setting

`AppLanguage` in `AppSettings` can override system locale via configuration in `App` / `MainActivity.getResources()`.

Enum entries should stay aligned with the `values-*` folders and Settings language dialog.

## Practice

1. Add new UI strings to `values/strings.xml` first (English source of truth for keys).
2. Sync translations you actively maintain (at least `values-ru` if that is the co-primary locale for the project).
3. Prefer `stringResource` in Compose; avoid hard-coded user-facing text.
4. Search by prefix: `page_info_`, `devtools_`, `settings_`, `adblock_`, `dialog_`.

Primary file is large (hundreds of keys). Missing translations fall back to default `values`.

## Home page

`assets/home.html` has its own copy (not `strings.xml`). Keep tone/colors aligned with app theme; see [assets.md](assets.md).
