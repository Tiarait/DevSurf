# Module: `:adblock-client`

Native **C++** rule matcher exposed via **JNI**, used only through `:ad-filter`.

## Role

Fast `matches(url, document context, resource type)` plus getters for element-hiding selectors, extended CSS, CSS rules, and scriptlet strings used by the Kotlin layer.

## Kotlin surface (high level)

`AdBlockClient`-style wrapper:

- Load library `adblock-client`
- Create / release native peer
- Load basic or processed binary data; export processed blob
- `matches` → block / exception outcome
- Getters for cosmetic / scriptlet data for a document URL

## Native (high level)

C++ `AdBlockClient` processes list text into binary; matching uses URL + first-party context + filter options. No app UI talks to JNI directly.

## Build notes

- NDK as configured in module Gradle
- Prefer fixing issues in `:ad-filter` unless the bug is clearly in native matching
- Do not document ABI exploit details here

## Related

[../architecture/ad-blocking-pipeline.md](../architecture/ad-blocking-pipeline.md)
