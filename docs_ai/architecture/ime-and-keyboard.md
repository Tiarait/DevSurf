# Soft input (keyboard) and DevTools

## Manifest

`MainActivity` uses:

```xml
android:windowSoftInputMode="adjustPan"
```

(`app/src/main/AndroidManifest.xml`, free manifest as applicable.)

With **adjustPan**, the system **pans the window** so the focused field stays visible. The window height does **not** shrink the way it does under **adjustResize**.

---

## Problem (historical)

DevTools sheet also applied Compose `WindowInsets.ime` bottom padding / height shrink. Combined with pan:

- Sheet floated mid-screen
- Page content visible above and below the sheet
- Cookie banners / content appeared “under” the floating panel

---

## Fix helpers — `DevToolsIme.kt`

| API | Behavior |
|-----|----------|
| `rememberIsSoftInputAdjustPan()` | Reads activity `softInputMode` mask == `SOFT_INPUT_ADJUST_PAN` |
| `rememberDevToolsImeBottomPadding()` | **0.dp** if pan; else IME bottom inset |

### Consumers

- **`DevToolsBottomSheet`** — bottom padding + height reduction only when inset &gt; 0
- **`ConsoleTab`** — `windowInsetsPadding(WindowInsets.ime)` on the input wrapper **only if not adjustPan**; always `navigationBarsPadding()`

Fullscreen editors / CSS edit dialogs may still use `imePadding()` for their own dialogs (acceptable; they are not the bottom sheet).

---

## If switching soft input mode later

| Mode | DevTools expectation |
|------|----------------------|
| `adjustPan` (current) | Skip sheet/console IME inset (helpers already do) |
| `adjustResize` | Helpers re-enable IME inset so sheet sits above keyboard |
| `adjustNothing` | Expect overlap unless custom inset handling |

Do not remove the pan check without verifying Console focus + sheet layout on a physical device.
