# react-cornerstone3d

[한국어](./README.ko.md) · [![CI](https://github.com/entrolEC/react-cornerstone3d/actions/workflows/ci.yml/badge.svg)](https://github.com/entrolEC/react-cornerstone3d/actions/workflows/ci.yml) · **[Live demo →](https://entrolec.github.io/react-cornerstone3d/)**

React hooks that show values from a Cornerstone3D viewer, like the slice number or window/level, straight on screen.

Cornerstone3D does not re-render React when a value changes. So even one slice slider means writing 24 lines that listen for events and copy the value into state. That code tends to go wrong in the same places.

| Wired by hand | With react-cornerstone3d |
|---|---|
| A slider that mounts before the image stays empty for good | It fills in when the image opens |
| Close the study and the old slice number stays | Close it and the value clears |
| Two places showing the same value disagree | Every place shows the same number |
| Dragging window/level re-renders dozens of times a second | It re-renders once per frame |

```tsx
// No event listeners, no copying into state
function SliceIndicator() {
  const slice = useViewportState('ct-axial', (s) => s.sliceIndex);
  return slice === undefined ? null : <span>{slice + 1}</span>;
}
```

`npm install react-cornerstone3d` · Compare it with the 24 hand-written lines, side by side, in the [live demo](https://entrolec.github.io/react-cornerstone3d/).

**Want to know more?**

- [Try it now](#getting-started)
- [Which values can I read?](#what-you-can-read)
- [Why does wiring it by hand go wrong?](#why-does-wiring-it-by-hand-go-wrong)
- [Why not just `useSyncExternalStore`?](#subscribing-directly-loops-forever)
- [How do the hooks work inside?](#how-do-the-hooks-work)
- [Why is there no "loading" state?](#what-becomes-a-field)

---

## Getting started

```bash
npm install react-cornerstone3d

# Only for the tool and annotation hooks. Use the same version as core
npm install @cornerstonejs/tools
```

- Works with React 18+ and `@cornerstonejs/core` 5.1.1 or a later 5.x. ESM only.
- Zero runtime dependencies. 3.0 kB gzipped, 4.2 kB with `/tools`.
- Used in a production medical viewer.

Your app keeps creating the Engine as it does today. Give a hook a `viewportId` and it finds that viewport through Cornerstone3D. There is no Provider to wrap, so it drops into an existing app unchanged.

## What you can read

| Hook | What it reads | What it returns |
|---|---|---|
| `useViewportState(viewportId, selector?)` | A viewport's slice position, window/level, camera, current image | `ViewportState`, or `undefined` while there is no viewport |
| `useImageLoadState(imageId)`<br/>`useImageLoadStates(imageIds)` | Whether an image is in the cache, or failed to load | `'loaded'` · `'failed'` · `'absent'`, or an array of them |
| `useCacheState()` | The image bytes the cache holds | `{ imageBytes }` |
| `useActiveTool(viewportId)` | The tool active on the primary mouse button | The tool name, or `undefined` |
| `useAnnotations(viewportId, toolName?)` | The measurements and annotations drawn on a viewport | An array of annotations, or `undefined` while there is no viewport |

- The last two come from `react-cornerstone3d/tools`.
- `ViewportState` has `sliceIndex` · `numberOfSlices` · `voiRange` · `camera` · `currentImageId` · `kind`, and `imageIds` on a Stack. Pick one value with a selector and the component re-renders only when that value changes.
- `<CornerstoneViewport />` enables and disables a viewport `<div>` for you. It is optional.

The full API is in [`docs/api.md`](./docs/api.md).

## Examples

Four widgets you will likely build. Each needs only a `viewportId`.

### Slice slider

The same code for a Stack or a Volume (MPR). Moving the slider calls Cornerstone3D directly.

```tsx
import { getEnabledElementByViewportId, utilities } from '@cornerstonejs/core';
import { useViewportState } from 'react-cornerstone3d';

function SliceSlider({ viewportId }: { viewportId: string }) {
  const slice = useViewportState(viewportId, (s) => s.sliceIndex);
  const total = useViewportState(viewportId, (s) => s.numberOfSlices);
  if (slice === undefined || !total) return null;
  const jump = (imageIndex: number) => {
    const element = getEnabledElementByViewportId(viewportId)?.viewport.element;
    if (element) void utilities.jumpToSlice(element, { imageIndex });
  };
  return <input type="range" min={0} max={total - 1} value={slice} onChange={(e) => jump(Number(e.target.value))} />;
}
```

### Per-slice load track

Paint only the slices that failed to load in red. The app joins the viewport's image list with each image's load state.

```tsx
import { useImageLoadStates, useViewportState } from 'react-cornerstone3d';

function LoadTrack({ viewportId }: { viewportId: string }) {
  const imageIds = useViewportState(viewportId, (s) => (s.kind === 'stack' ? s.imageIds : undefined));
  const current  = useViewportState(viewportId, (s) => s.currentImageId);
  const states   = useImageLoadStates(imageIds); // an array of 'absent' | 'loaded' | 'failed'
  if (!imageIds || !states) return null;
  return (
    <div className="track">
      {imageIds.map((id, i) => <span key={id} data-state={states[i]} data-current={id === current} />)}
    </div>
  );
}
```

### Measurement list

While one length measurement is dragged, the other rows do not re-render. Only the measurement that changed gets a new object.

```tsx
import { LengthTool, annotation } from '@cornerstonejs/tools';
import { useAnnotations } from 'react-cornerstone3d/tools';

function Measurements({ viewportId }: { viewportId: string }) {
  const lengths = useAnnotations(viewportId, LengthTool.toolName);
  if (!lengths) return null;
  return (
    <ul>
      {lengths.map((a) => (
        <li key={a.annotationUID} aria-selected={a.isSelected} onClick={() => annotation.selection.setAnnotationSelected(a.annotationUID, true)}>
          {(a.data.cachedStats as Record<string, { length?: number }> | undefined)?.[`imageId:${a.referencedImageId}`]?.length?.toFixed(1)} mm
        </li>
      ))}
    </ul>
  );
}
```

After loading saved measurements with `restoreAnnotations(saved)`, call `refreshAnnotations()` once. [Known limitations](#known-limitations) says why.

### One screen

Put the widgets anywhere, and mount them before the viewport if you like. If you already call `enableElement` yourself, keep doing that instead of using `<CornerstoneViewport />`.

```tsx
import { Enums } from '@cornerstonejs/core';
import { LengthTool } from '@cornerstonejs/tools';
import { CornerstoneViewport } from 'react-cornerstone3d';

function Viewer() {
  return (
    <>
      <CornerstoneViewport
        viewportId="ct-axial"
        type={Enums.ViewportType.STACK}
        onEnabled={(viewport) => toolGroup.addViewport(viewport.id, viewport.renderingEngineId)}
        style={{ width: 512, height: 512 }}
      />
      <SliceSlider viewportId="ct-axial" />
      <LoadTrack viewportId="ct-axial" />
      <Measurements viewportId="ct-axial" />
    </>
  );
}
```

`onEnabled` runs every time the viewport is enabled. Each enable makes a new viewport, so do per-viewport setup such as `toolGroup.addViewport` there.

<details>
<summary>More examples: window/level readout, memory gauge, toolbar button</summary>

**Window/level readout**: `voiRange` keeps its object while only the camera moves, so this re-renders on a window/level drag and on nothing else.

```tsx
function WindowLevel({ viewportId }: { viewportId: string }) {
  const voi = useViewportState(viewportId, (s) => s.voiRange);
  if (!voi) return null;
  return <span>W {Math.round(voi.upper - voi.lower)} L {Math.round((voi.upper + voi.lower) / 2)}</span>;
}
```

**Memory gauge**: the maximum is whatever your app passed to `setMaxCacheSize`, so your app already knows it.

```tsx
import { useCacheState } from 'react-cornerstone3d';

function MemoryGauge({ maxBytes }: { maxBytes: number }) {
  const { imageBytes } = useCacheState();
  return <meter min={0} max={maxBytes} value={imageBytes}>{Math.round(imageBytes / 2 ** 20)} MB</meter>;
}
```

**Toolbar button**: `setToolActive` does not take the primary mouse button away from the previous tool. Set that one passive first.

```tsx
import { Enums as ToolsEnums, ToolGroupManager } from '@cornerstonejs/tools';
import { useActiveTool } from 'react-cornerstone3d/tools';

function ToolButton({ viewportId, tool }: { viewportId: string; tool: string }) {
  const active = useActiveTool(viewportId);
  const activate = () => {
    const group = ToolGroupManager.getToolGroupForViewport(viewportId);
    const current = group?.getActivePrimaryMouseButtonTool();
    if (current && current !== tool) group!.setToolPassive(current);
    group?.setToolActive(tool, { bindings: [{ mouseButton: ToolsEnums.MouseBindings.Primary }] });
  };
  return <button aria-pressed={active === tool} onClick={activate}>{tool}</button>;
}
```

</details>

## Four things to remember

1. **Write through Cornerstone3D.** This library has no write API. Write to the Engine, the Engine fires an event, and the hooks update from that event.
2. **`undefined` is a normal state.** It means there is no viewport yet, or it was closed. Render an empty state instead of asserting with `!`.
3. **Don't build a new object in a selector.** `s => ({ index: s.sliceIndex })` re-renders every time, even when the value did not change. Pick a primitive or a field the state already has.
4. **Compare load states with `=== 'loaded'`.** All three are non-empty strings, so `if (state)` is always true.

---

> From here on it is about how it works. You don't need it to use the library. Read on if you want to know why it is built this way.

## Why does wiring it by hand go wrong?

Cornerstone3D is not badly built. It is an **engine**, not a store. It changes its own state and fires an event when something changed. React wants values that never change in place and can be compared with `Object.is`.

### A copy goes stale

Every problem in the table at the top comes from one place: the engine's value was **copied** into React state.

- A widget that mounts before the viewport finds no viewport, and its `useEffect` never looks again.
- Close the study and the copy keeps the last value.
- Each widget keeps its own copy, so one screen shows different values. Under React 18 concurrent rendering this is called tearing.
- Forget the one `update()` call that covers the gap between render and subscription, and the first render is empty.

<details>
<summary>See the hand-wired version (29 lines, 24 of them wiring)</summary>

```tsx
function SliceIndicator() {
  const [state, setState] = useState<{ slice: number; total: number }>();

  useEffect(() => {
    const enabled = getEnabledElementByViewportId('ct-axial');
    if (!enabled) return; // no viewport yet? then never, even once it exists
    const viewport = enabled.viewport as Types.IStackViewport;
    const { element } = viewport;

    const update = () =>
      setState({
        slice: viewport.getSliceIndex(),
        total: viewport.getNumberOfSlices(),
      });
    update(); // patch the gap between first render and subscription

    element.addEventListener(Enums.Events.CAMERA_MODIFIED, update);
    element.addEventListener(Enums.Events.VOI_MODIFIED, update);
    element.addEventListener(Enums.Events.STACK_NEW_IMAGE, update);
    return () => {
      element.removeEventListener(Enums.Events.CAMERA_MODIFIED, update);
      element.removeEventListener(Enums.Events.VOI_MODIFIED, update);
      element.removeEventListener(Enums.Events.STACK_NEW_IMAGE, update);
    };
  }, []);

  if (!state) return null;
  return <span>slice {state.slice + 1} / {state.total}</span>;
}
```

</details>

### Subscribing directly loops forever

React 18 has an official hook for reading by subscription instead of copying: `useSyncExternalStore`. But a Cornerstone3D getter builds a new object on every call. Call `getCamera()` twice and you get two different objects.

So React sees "changed" every time and renders again. The new render gets yet another new object, and it never ends.

This is hard for everyone. OHIF's own viewport hooks opt out of the React Compiler because, in their words, its memoization "assumes referential purity, so compiling them silently drops updates" ([hooks.ts @ 9753879](https://github.com/OHIF/Viewers/blob/9753879/extensions/cornerstone/src/Viewport/Overlays/ViewportSliceProgressScrollbar/hooks.ts#L1-L5)).

What is missing is **a layer that makes a new object only when the value really changed**. So how does this library build that layer? ↓

## How do the hooks work?

### Three words

- **Engine**: the whole Cornerstone3D your app runs. The rendering engine, viewports, cache, and the tools package's ToolGroups and annotations.
- **Snapshot**: the frozen copy a hook returns. It is replaced only when the engine's state really changed.
- **Binding**: one subscription per key. It listens to engine events and keeps a Snapshot current.

### Three principles

"Write through Cornerstone3D", "no Provider" and "`undefined` is normal" all come from these.

1. **The Engine is the single source of truth.** State never lives in two places, so two values cannot drift apart. Whether your code or a mouse drag changed it, there is one way to read it ([ADR 0001](./docs/adr/0001-engine-is-the-single-source-of-truth.md)).
2. **The library owns no engine.** It finds a viewport by `viewportId` in Cornerstone3D's global registry ([ADR 0002](./docs/adr/0002-no-engine-ownership-resolve-viewports-via-cs3d-registry.md)).
3. **Absence is a normal state.** A hook neither throws nor waits. The value fills in when the viewport appears and empties when it goes.

### Binding map

Which engine events each Binding listens to, and which hook reads each Binding, on one page (as of 0.6.0).

```mermaid
flowchart LR
  subgraph ENG["Cornerstone3D (Engine)"]
    E1["viewport.element<br/>CAMERA_MODIFIED · VOI_MODIFIED<br/>PRE_STACK_NEW_IMAGE · STACK_NEW_IMAGE<br/>VOLUME_VIEWPORT_NEW_VOLUME<br/>+ enable/disable"]
    E3["eventTarget · cache<br/>IMAGE_CACHE_IMAGE_ADDED<br/>IMAGE_CACHE_IMAGE_REMOVED<br/>IMAGE_LOAD_FAILED"]
    E4["eventTarget · tools<br/>TOOL_MODE_CHANGED · TOOL_ACTIVATED<br/>TOOLGROUP_VIEWPORT_ADDED · _REMOVED<br/>+ enable/disable"]
    E5["eventTarget · annotations<br/>ANNOTATION_ADDED · _MODIFIED<br/>_COMPLETED · _REMOVED<br/>lock · visibility · selection changes<br/>+ new stack or volume, enable/disable"]
  end

  subgraph LIB["react-cornerstone3d"]
    B1["Viewport Binding<br/>one per viewportId"]
    B2["Image Binding<br/>one per imageId<br/>through one dispatcher"]
    B3["Cache Binding<br/>no key · one per module"]
    B4["Active tool Binding<br/>one per viewportId"]
    B5["Annotation Binding<br/>one per<br/>(viewportId, toolName)"]
  end

  subgraph RE["React hooks"]
    H1["useViewportState"]
    H2["useImageLoadState<br/>useImageLoadStates"]
    H3["useCacheState"]
    H4["useActiveTool<br/>/tools"]
    H5["useAnnotations<br/>refreshAnnotations()<br/>/tools"]
  end

  E1 --> B1 --> H1
  E3 --> B2 -->|1 or N| H2
  E3 --> B3 --> H3
  E4 --> B4 --> H4
  E5 --> B5 --> H5
```

- **An event only says "read again".** Values are always read back from the engine through its getters.
- **One Binding per key.** Ten widgets reading one viewport share one subscription. When no widget reads it, the Binding goes away.
- **The library never joins Bindings.** Joining a viewport's `imageIds` with load states is the app's job, as the [per-slice load track](#per-slice-load-track) example shows.

*Enable/disable* is `ELEMENT_ENABLED` · `ELEMENT_DISABLED`, fired when a viewport is enabled or disabled. Image Bindings go through a dispatcher, so a 1,000-image stack still costs three listeners ([ADR 0007](./docs/adr/0007-a-field-needs-a-getter-and-an-event.md)). The tools hooks live in a separate entry, so an app that uses only core never loads the tools package ([ADR 0010](./docs/adr/0010-tools-state-is-a-separate-entry.md)).

### From one event to the screen

Every Binding shares one `requestAnimationFrame` scheduler (a callback the browser runs once right before it draws the next frame).

```mermaid
sequenceDiagram
  participant E as Cornerstone3D
  participant B as Binding
  participant S as rAF scheduler
  participant R as React

  E->>B: CAMERA_MODIFIED (dozens a second during a drag)
  B->>S: read me again next frame (many requests, one run)
  Note over S: next frame
  S->>B: rebuild every Binding marked this frame, together
  B->>E: read the current values through getters
  alt nothing changed
    B-->>B: keep the previous Snapshot, notify no one
  else something changed
    B->>R: new Snapshot (unchanged parts keep their references)
    R->>R: re-render only components whose selected value differs by Object.is
  end
```

Every Binding marked in one frame rebuilds together, so two hooks never read different frames. That is why this cannot be turned off ([ADR 0006](./docs/adr/0006-the-frame-is-the-unit-of-consistency.md)). A rebuild keeps the references of the parts that did not move: a zoom never hands `s => s.voiRange` a new object.

But can any engine value be read this way? ↓

## What becomes a field?

A value becomes a Snapshot field only when the engine has both **a getter that reads it** and **an event that says it changed** ([ADR 0007](./docs/adr/0007-a-field-needs-a-getter-and-an-event.md)).

- **With only a getter**, nobody hears the change. The Snapshot quietly goes stale.
- **With only an event**, the library would have to remember state the engine does not hold. The two could drift apart.

|  | **Has a getter** | **No getter** |
|---|---|---|
| **Has an event** | ✅ **Becomes a field**<br/>Viewport: `kind` `camera` `voiRange` `sliceIndex` `numberOfSlices` `currentImageId` `imageIds`<br/>Image: `'loaded'` `'absent'`<br/>Cache: `imageBytes`<br/>Tools: the active tool's name<br/>Annotations: `annotationUID` `toolName` `referencedImageId` `isLocked` `isVisible` `isSelected` `data` | **The app listens itself**<br/>`IMAGE_LOAD_ERROR`<br/>Volume load progress (`IMAGE_VOLUME_MODIFIED`)<br/><br/>↗ **Exception**: an image load failure became the `'failed'` field |
| **No event** | **The app calls the getter itself**<br/>Loading · image quality · cache maximum and free space · load cancellation · `getAllVolumeIds` · an annotation's `highlighted` `invalidated` | **Neither**<br/>Image and volume counts |

**Why is a load failure the exception?** When a load fails, the cache deletes the entry, so no getter can tell it from an image never requested. But after a failure, the only things the engine can say about that image are "a retry succeeded" and "it failed again", and the Binding hears both. So remembering it cannot drift from the engine. A failure that happened before the hook mounted was heard by no one, so it reads `'absent'` ([ADR 0009](./docs/adr/0009-a-heard-failure-is-a-field.md)).

**Why is there no "loading"?** Requesting a load creates a cache entry silently. No event says a request started, so a remembered "loading" could stay wrong.

<details>
<summary>See the getters and events behind each field</summary>

| Hook | Fields | Getter | Events |
|---|---|---|---|
| `useViewportState(viewportId)` | `kind` `camera` `voiRange` `sliceIndex` `numberOfSlices` `currentImageId` `imageIds` | `getCamera()` · `getProperties().voiRange` · `getSliceIndex()` · `getNumberOfSlices()` · `getCurrentImageId()` · `getImageIds()` (Stack only). `kind` is decided by what the viewport can do, not by its type tag ([ADR 0008](./docs/adr/0008-kind-is-decided-by-capability-not-type-tag.md)) | `CAMERA_MODIFIED` · `VOI_MODIFIED` · `PRE_STACK_NEW_IMAGE` · `STACK_NEW_IMAGE` · `VOLUME_VIEWPORT_NEW_VOLUME`, enable/disable |
| `useImageLoadState(imageId)`<br/>`useImageLoadStates(imageIds)` | `'loaded'` · `'failed'` · `'absent'` | `cache.isLoaded(imageId)`. `'failed'` is a failure heard without a getter | `IMAGE_CACHE_IMAGE_ADDED` · `IMAGE_CACHE_IMAGE_REMOVED` · `IMAGE_LOAD_FAILED` |
| `useCacheState()` | `imageBytes` | `cache.getCacheSize()` (images only; volumes are not in it) | `IMAGE_CACHE_IMAGE_ADDED` · `IMAGE_CACHE_IMAGE_REMOVED` |
| `useActiveTool(viewportId)` | The active tool's name | `ToolGroupManager.getToolGroupForViewport(id)?.getActivePrimaryMouseButtonTool()` | `TOOL_MODE_CHANGED` · `TOOL_ACTIVATED` · `TOOLGROUP_VIEWPORT_ADDED` · `TOOLGROUP_VIEWPORT_REMOVED`, enable/disable |
| `useAnnotations(viewportId, toolName?)` | `annotationUID` `toolName` `referencedImageId` `isLocked` `isVisible` `isSelected` `data` | `getAllAnnotations()`, narrowed to the viewport's frame of reference. Lock, visibility and selection come from their own modules | `ANNOTATION_ADDED` · `_MODIFIED` · `_COMPLETED` · `_REMOVED` · `_LOCK_CHANGE` · `_VISIBILITY_CHANGE` · `_SELECTION_CHANGE`, the viewport's `PRE_STACK_NEW_IMAGE` · `VOLUME_VIEWPORT_NEW_VOLUME` · `CAMERA_MODIFIED` · `VIEWPORT_NEW_IMAGE_SET`, enable/disable |

</details>

## Known limitations

Even with a getter and an event, a few paths change a value without firing the event. Until the next event, the hook shows the previous value.

- **Window/level on a Generic Viewport**: `setProperties({ voiRange })` fires no event, and Cornerstone3D's `WindowLevelTool` writes through it. When you write VOI from your own code, use `setDisplaySetPresentation({ voiRange })` ([cornerstone3D #2977](https://github.com/cornerstonejs/cornerstone3D/issues/2977)).
- **Annotation manager methods**: `restoreAnnotations` and the manager's own `addAnnotation` · `removeAnnotation` fire no event. Call `refreshAnnotations()` once after them.
- **Destroying a ToolGroup**: `destroyToolGroup` fires no event. Call `toolGroup.removeViewports(...)` first.
- **Progressive loading**: `setPartialImage` lowers the cache size silently, so `imageBytes` can read slightly high until the next cache event.
- **Hidden tabs**: the browser pauses `requestAnimationFrame`, so updates pause too. They catch up in one frame when the tab comes back.

The full list is under [Limitations in `docs/api.md`](./docs/api.md#limitations).

## Status

v0.6. The library does one thing: state synchronization.

- **Works today**: viewport state (Stack · Volume · Generic Viewport), image load state, cache state, the active tool, annotations, `<CornerstoneViewport />`, server rendering
- **Next**: segmentation state (in `/tools`, under the same rule), a Volume's `volumeIds`
- **For 1.0**: segmentation state, one minor release with no breaking change, a second production viewer on it besides the author's
- **Out of scope**: app state management (use Zustand or whatever you like), write helpers, rendering performance (the engine's job)

### Versions and compatibility

- While the major version is 0, a breaking change lands only in a minor release (0.x → 0.y). Pin a tilde range such as `~0.6.0`.
- CI runs real-engine browser tests against core 5.1.1 and the latest 5.x.
- `@cornerstonejs/tools` must be the same version as core, because the tools package pins core exactly.
- Node ESM, and a Vitest or server that leaves dependencies external, need core and tools 5.2.0 or later.
- On the server every hook renders its nothing-there value (`undefined`, `'absent'`, `{ imageBytes: 0 }`) and takes the client's value after hydration.

## Learn more

- [Live demo](https://entrolec.github.io/react-cornerstone3d/): the hand-wired slider and the hook slider side by side, on a real CT stack.
- [Full API reference, `docs/api.md`](./docs/api.md): what each hook returns and when, requirements, and every limitation.
- [Architecture decision records](./docs/adr/): the reason for each decision, and the alternatives that lost.
- [Glossary, `CONTEXT.md`](./CONTEXT.md)
- [Changelog, `CHANGELOG.md`](./CHANGELOG.md)

## Development

```bash
npx playwright install chromium   # once — the browser tests run against real Cornerstone3D
npm test                          # unit (jsdom + fake CS3D registry) and browser (headless Chromium) projects
npm run build                     # tsc → dist/
```

Unit tests observe only the public hook API: return values, referential stability, re-render counts. Browser tests start a real engine and a real cache to check the assumptions the fakes make.
