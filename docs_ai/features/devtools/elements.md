# DevTools — Elements

## DOM capture

| API | Role |
|-----|------|
| `DevToolsJsProviderImpl.getDomTreeSerializer()` | Serialize `document.documentElement` path `"0"`; limits e.g. maxDepth **16**, maxChildren **250** → `receiveDOMTree` |
| `getDomTreeSubtree(nodePath)` | Deeper subtree (e.g. maxDepth **40**, maxChildren **1000**) for expand / pick |

Wiring refreshes tree when Elements is open (delay ~800ms after URL change). Navigation / URL change clears DOM in ViewModel.

---

## Tree UI

- Rows: open tag / text / close tag via `flattenRows` in `ElementsTab`
- Expansion map + **`derivedStateOf`** flatten for recomposition cost control
- Node ids are path strings: `0`, `0.1`, `0.1.2`, …
- `mergeDOMSubtree` / `ensurePathInTree` merge by path

Search bar: `ElementsDomSearchBar`.

---

## Pick mode

1. Elements pick (or context Inspect) → coordinator / tab sets picking
2. DevTools sheet may `isTemporarilyHidden`
3. `WV.elementPickingActive`; touch → `getPickNodeAt` → `receivePickedNode` → `onPickedNodeCallback`
4. Load subtree for path; select node in tree
5. Disable via `getDisableElementPicker()` (enable helper may exist unused — prefer current coordinator path)

---

## Node details / edit

Overlays for general info, styles, HTML view; CSS declaration edit dialogs; highlight helpers via JS provider.

---

## Block element

When ad block is on:

- From Elements: `onBlockElementForNodePath`
- Or menu “Block element” pick flow

Flow: pick → `getCssSelector(id)` → rule `##selector` → confirm dialog → write into custom filter / hide.

Coordinator: `ComposeAppPickingCoordinator` (`startBlockElementPick`, `requestBlockElementDialogForNodePath`).

---

## Settings / build policy

- `isDevToolsElementsEnabled`
- Settings toggle may be disabled on release UI (`isDebugBuild`) — confirm current `AppSettings` / `SettingsController` behavior before documenting product policy externally
