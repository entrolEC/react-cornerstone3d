# react-cornerstone3d

[English](./README.md) · [![CI](https://github.com/entrolEC/react-cornerstone3d/actions/workflows/ci.yml/badge.svg)](https://github.com/entrolEC/react-cornerstone3d/actions/workflows/ci.yml) · **[라이브 데모 →](https://entrolec.github.io/react-cornerstone3d/)**

Cornerstone3D 뷰어의 슬라이스 번호나 W/L 같은 값을 React 화면에 바로 보여 주는 훅이에요.

Cornerstone3D는 값이 바뀌어도 React 화면을 다시 그려 주지 않아요. 그래서 슬라이더 하나를 만들 때도 이벤트를 듣고 값을 옮겨 담는 코드를 24줄씩 직접 짜요. 이 코드는 이런 데서 자주 틀려요.

| 직접 짜면 | react-cornerstone3d를 쓰면 |
|---|---|
| 슬라이더가 영상보다 먼저 뜨면 끝까지 비어 있어요 | 영상이 열리면 채워져요 |
| 검사를 닫아도 이전 슬라이스 번호가 남아요 | 검사를 닫으면 함께 비워져요 |
| 같은 값을 보여 주는 곳끼리 숫자가 달라요 | 어디서 읽어도 같은 숫자예요 |
| W/L을 드래그하면 초당 수십 번 다시 그려요 | 화면을 그릴 때 한 번만 다시 그려요 |

```tsx
// 이벤트를 듣는 코드도, 값을 옮겨 담는 코드도 없어요
function SliceIndicator() {
  const slice = useViewportState('ct-axial', (s) => s.sliceIndex);
  return slice === undefined ? null : <span>{slice + 1}</span>;
}
```

`npm install react-cornerstone3d` · [라이브 데모](https://entrolec.github.io/react-cornerstone3d/)에서 직접 짠 24줄과 나란히 비교해 볼 수 있어요.

**더 알고 싶다면**

- [바로 써 보고 싶어요](#시작하기)
- [어떤 값을 읽을 수 있나요?](#읽을-수-있는-상태)
- [직접 짜면 왜 틀릴까요?](#직접-짜면-왜-틀릴까요)
- [`useSyncExternalStore`로는 왜 안 되나요?](#구독해서-읽으면-무한-렌더에-빠져요)
- [훅은 안에서 어떻게 동작하나요?](#훅은-어떻게-동작하나요)
- ['로딩 중' 상태는 왜 없을까요?](#무엇이-필드가-되나요)

---

## 시작하기

```bash
npm install react-cornerstone3d

# 툴·어노테이션 훅을 쓸 때만 설치해요. core와 같은 버전으로 맞춰 주세요
npm install @cornerstonejs/tools
```

- React 18 이상, `@cornerstonejs/core` 5.1.1 이상의 5.x에서 동작해요. ESM 전용이에요.
- 런타임 의존성은 0개예요. gzip 기준 3.0 kB이고, `/tools`까지 쓰면 4.2 kB예요.
- 실제 의료영상 뷰어 제품에서 쓰고 있어요.

엔진은 지금처럼 앱이 만들어요. 훅에 `viewportId`만 넘기면 Cornerstone3D에서 그 뷰포트를 찾아 읽어요. Provider로 감쌀 필요가 없어서, 기존 앱을 고치지 않고 붙일 수 있어요.

## 읽을 수 있는 상태

| 훅 | 무엇을 읽나요 | 돌려주는 값 |
|---|---|---|
| `useViewportState(viewportId, selector?)` | 뷰포트의 슬라이스 위치, W/L, 카메라, 현재 이미지 | `ViewportState`. 뷰포트가 없으면 `undefined` |
| `useImageLoadState(imageId)`<br/>`useImageLoadStates(imageIds)` | 이미지가 캐시에 있는지, 로드에 실패했는지 | `'loaded'` · `'failed'` · `'absent'`, 또는 그 배열 |
| `useCacheState()` | 캐시가 쥐고 있는 이미지 바이트 | `{ imageBytes }` |
| `useActiveTool(viewportId)` | 기본 마우스 버튼에 켜진 툴 | 툴 이름. 없으면 `undefined` |
| `useAnnotations(viewportId, toolName?)` | 뷰포트에 그려진 측정·어노테이션 목록 | 어노테이션 배열. 뷰포트가 없으면 `undefined` |

- 마지막 두 훅은 `react-cornerstone3d/tools`에서 가져와요.
- `ViewportState`에는 `sliceIndex` · `numberOfSlices` · `voiRange` · `camera` · `currentImageId` · `kind`가 있고, Stack이면 `imageIds`도 있어요. 셀렉터로 필요한 값만 고르면, 그 값이 바뀔 때만 다시 렌더돼요.
- 뷰포트 `<div>`를 켜고 끄는 `<CornerstoneViewport />` 컴포넌트도 있어요. 쓰지 않아도 돼요.

전체 API는 [`docs/api.md`](./docs/api.md)에 있어요(영문).

## 이렇게 써요

자주 만드는 위젯 4개예요. 모두 `viewportId` 하나로 동작해요.

### 슬라이스 슬라이더

Stack이든 Volume(MPR)이든 같은 코드예요. 슬라이더를 움직일 때는 Cornerstone3D를 그대로 불러요.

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

### 슬라이스별 로드 상태 트랙

실패한 슬라이스만 빨갛게 칠할 수 있어요. 뷰포트의 이미지 목록과 이미지별 로드 상태를 앱에서 합쳐요.

```tsx
import { useImageLoadStates, useViewportState } from 'react-cornerstone3d';

function LoadTrack({ viewportId }: { viewportId: string }) {
  const imageIds = useViewportState(viewportId, (s) => (s.kind === 'stack' ? s.imageIds : undefined));
  const current  = useViewportState(viewportId, (s) => s.currentImageId);
  const states   = useImageLoadStates(imageIds); // 'absent' | 'loaded' | 'failed' 의 배열
  if (!imageIds || !states) return null;
  return (
    <div className="track">
      {imageIds.map((id, i) => <span key={id} data-state={states[i]} data-current={id === current} />)}
    </div>
  );
}
```

### 측정 목록

길이 측정 하나를 끄는 동안 다른 행은 다시 렌더되지 않아요. 바뀐 측정만 새 객체를 받기 때문이에요.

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

저장해 둔 측정을 `restoreAnnotations(saved)`로 불러온 뒤에는 `refreshAnnotations()`를 한 번 불러 주세요. 이유는 [알려진 한계](#알려진-한계)에 있어요.

### 한 화면에 모으면

위젯을 어디에 두든, 뷰포트보다 먼저 마운트되든 상관없어요. `enableElement`를 직접 하고 있다면 `<CornerstoneViewport />` 대신 그대로 두세요.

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

`onEnabled`는 뷰포트가 켜질 때마다 불려요. 다시 켜면 새 뷰포트가 생기니, `toolGroup.addViewport` 같은 뷰포트별 설정은 여기서 해 주세요.

<details>
<summary>예시 더 보기: W/L 표시, 메모리 게이지, 툴바 버튼</summary>

**W/L 표시**: `voiRange`는 카메라만 움직일 땐 같은 객체로 남아요. 그래서 W/L을 끌 때만 다시 렌더돼요.

```tsx
function WindowLevel({ viewportId }: { viewportId: string }) {
  const voi = useViewportState(viewportId, (s) => s.voiRange);
  if (!voi) return null;
  return <span>W {Math.round(voi.upper - voi.lower)} L {Math.round((voi.upper + voi.lower) / 2)}</span>;
}
```

**메모리 게이지**: 최대치는 앱이 `setMaxCacheSize`로 정한 값이라 앱이 이미 알고 있어요.

```tsx
import { useCacheState } from 'react-cornerstone3d';

function MemoryGauge({ maxBytes }: { maxBytes: number }) {
  const { imageBytes } = useCacheState();
  return <meter min={0} max={maxBytes} value={imageBytes}>{Math.round(imageBytes / 2 ** 20)} MB</meter>;
}
```

**툴바 버튼**: `setToolActive`는 이전 툴의 기본 마우스 버튼을 뺏지 않아요. 이전 툴을 먼저 passive로 바꿔 주세요.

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

## 쓸 때 기억할 4가지

1. **쓰기는 Cornerstone3D로 해요.** 이 라이브러리에는 쓰기 API가 없어요. 엔진에 쓰면 엔진이 이벤트를 내고, 훅이 그 이벤트로 값을 갱신해요.
2. **`undefined`는 정상이에요.** 뷰포트가 아직 없거나 닫혔다는 뜻이에요. `!`로 단언하지 말고 빈 상태를 그려 주세요.
3. **셀렉터 안에서 새 객체를 만들지 마세요.** `s => ({ index: s.sliceIndex })`는 값이 그대로여도 매번 다시 렌더돼요. 원시값이나 이미 있는 필드를 고르세요.
4. **로드 상태는 `=== 'loaded'`로 비교하세요.** 세 값 모두 빈 문자열이 아니라서 `if (state)`는 늘 참이에요.

---

> 여기부터는 원리 이야기예요. 쓰는 데 꼭 필요하진 않아요. 왜 이렇게 만들었는지 궁금하다면 계속 읽어 보세요.

## 직접 짜면 왜 틀릴까요?

Cornerstone3D가 잘못 만들어진 건 아니에요. 스토어가 아니라 **엔진**이라서 그래요. 엔진은 상태를 직접 고치고, 바뀌면 이벤트를 내요. 반면 React는 `Object.is`로 비교할 수 있는, 바뀌지 않는 값을 원해요.

### 복사하면 사본이 낡아요

맨 앞 비교표의 문제는 모두 한 곳에서 와요. 엔진 값을 React state로 **복사**했기 때문이에요.

- 위젯이 뷰포트보다 먼저 마운트되면 그때는 뷰포트가 없어요. `useEffect`는 다시 찾지 않아요.
- 검사를 닫아도 사본은 마지막 값을 붙잡고 있어요.
- 위젯마다 사본이 따로 있어서 한 화면에 서로 다른 값이 찍혀요. React 18 동시성 렌더링에서는 이걸 tearing(화면 찢김)이라고 불러요.
- 렌더와 구독 사이의 틈을 메우는 `update()` 한 줄을 빼먹으면 첫 화면이 비어요.

<details>
<summary>직접 짠 코드 보기 (29줄, 그중 24줄이 배선)</summary>

```tsx
function SliceIndicator() {
  const [state, setState] = useState<{ slice: number; total: number }>();

  useEffect(() => {
    const enabled = getEnabledElementByViewportId('ct-axial');
    if (!enabled) return; // 뷰포트가 아직 없으면? 나중에 생겨도 영영 구독하지 않아요
    const viewport = enabled.viewport as Types.IStackViewport;
    const { element } = viewport;

    const update = () =>
      setState({
        slice: viewport.getSliceIndex(),
        total: viewport.getNumberOfSlices(),
      });
    update(); // 첫 렌더와 구독 사이의 틈을 메워요. 빼먹기 쉬운 줄이에요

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

### 구독해서 읽으면 무한 렌더에 빠져요

React 18에는 복사하지 않고 구독해서 읽는 공식 훅 `useSyncExternalStore`가 있어요. 그런데 Cornerstone3D getter는 부를 때마다 새 객체를 줘요. `getCamera()`를 두 번 부르면 서로 다른 객체가 나와요.

React는 매번 "바뀌었다"고 보고 다시 렌더해요. 다시 렌더하면 또 새 객체가 나와서 끝나지 않아요.

누구에게나 어려운 문제예요. OHIF도 뷰포트 훅에서 React Compiler를 끄면서 "메모이제이션이 참조 순수성을 가정해서, 컴파일하면 업데이트가 조용히 사라진다"고 적어 뒀어요([hooks.ts @ 9753879](https://github.com/OHIF/Viewers/blob/9753879/extensions/cornerstone/src/Viewport/Overlays/ViewportSliceProgressScrollbar/hooks.ts#L1-L5)).

결국 **값이 정말 바뀌었을 때만 새 객체를 만드는 중간 층**이 필요해요. 그럼 이 라이브러리는 그 층을 어떻게 만들었을까요? ↓

## 훅은 어떻게 동작하나요?

### 세 단어

- **Engine**: 앱이 띄운 Cornerstone3D 전체예요. 렌더링 엔진, 뷰포트, 캐시, tools 패키지의 ToolGroup과 어노테이션까지 포함해요.
- **Snapshot**: 훅이 돌려주는 얼린(frozen) 사본이에요. 엔진 상태가 정말 바뀌었을 때만 새것으로 바뀌어요.
- **Binding**: 키 하나에 하나만 있는 구독이에요. 엔진 이벤트를 듣고 Snapshot을 최신으로 유지해요.

### 세 가지 원칙

앞에서 본 "쓰기는 Cornerstone3D로", "Provider 없음", "`undefined`는 정상"은 모두 이 원칙에서 나와요.

1. **엔진이 유일한 진실이에요.** 상태를 두 군데 두지 않으니 두 값이 어긋날 일이 없어요. 코드가 바꿨든 마우스 드래그가 바꿨든 읽는 길은 하나예요([ADR 0001](./docs/adr/0001-engine-is-the-single-source-of-truth.md)).
2. **엔진을 소유하지 않아요.** 뷰포트는 Cornerstone3D 전역 레지스트리에서 `viewportId`로 찾아요([ADR 0002](./docs/adr/0002-no-engine-ownership-resolve-viewports-via-cs3d-registry.md)).
3. **'없음'도 정상 상태예요.** 던지지도, 기다리지도 않아요. 뷰포트가 생기면 값이 채워지고, 사라지면 비워져요.

### Binding 지도

엔진의 어떤 이벤트를 어떤 Binding이 듣고, 어떤 훅이 그 Binding을 읽는지 한 장에 담았어요(0.6.0 기준).

```mermaid
flowchart LR
  subgraph ENG["Cornerstone3D (Engine)"]
    E1["viewport.element<br/>CAMERA_MODIFIED · VOI_MODIFIED<br/>PRE_STACK_NEW_IMAGE · STACK_NEW_IMAGE<br/>VOLUME_VIEWPORT_NEW_VOLUME<br/>+ 켜짐·꺼짐"]
    E3["eventTarget · 캐시<br/>IMAGE_CACHE_IMAGE_ADDED<br/>IMAGE_CACHE_IMAGE_REMOVED<br/>IMAGE_LOAD_FAILED"]
    E4["eventTarget · tools<br/>TOOL_MODE_CHANGED · TOOL_ACTIVATED<br/>TOOLGROUP_VIEWPORT_ADDED · _REMOVED<br/>+ 켜짐·꺼짐"]
    E5["eventTarget · 어노테이션<br/>ANNOTATION_ADDED · _MODIFIED<br/>_COMPLETED · _REMOVED<br/>잠금 · 표시 · 선택 변경<br/>+ 새 스택·볼륨, 켜짐·꺼짐"]
  end

  subgraph LIB["react-cornerstone3d"]
    B1["뷰포트 Binding<br/>viewportId마다 하나"]
    B2["이미지 Binding<br/>imageId마다 하나<br/>디스패처 하나를 거쳐요"]
    B3["캐시 Binding<br/>키 없음 · 모듈에 하나"]
    B4["활성 툴 Binding<br/>viewportId마다 하나"]
    B5["어노테이션 Binding<br/>(viewportId, toolName)<br/>조합마다 하나"]
  end

  subgraph RE["React 훅"]
    H1["useViewportState"]
    H2["useImageLoadState<br/>useImageLoadStates"]
    H3["useCacheState"]
    H4["useActiveTool<br/>/tools"]
    H5["useAnnotations<br/>refreshAnnotations()<br/>/tools"]
  end

  E1 --> B1 --> H1
  E3 --> B2 -->|1개 · N개| H2
  E3 --> B3 --> H3
  E4 --> B4 --> H4
  E5 --> B5 --> H5
```

- **이벤트는 "다시 읽어"라는 신호일 뿐이에요.** 값은 늘 getter로 엔진에서 다시 읽어요.
- **키 하나에 Binding 하나예요.** 같은 뷰포트를 읽는 위젯이 열 개여도 구독은 하나예요. 읽는 위젯이 없으면 Binding도 사라져요.
- **라이브러리는 Binding끼리 합치지 않아요.** 뷰포트의 `imageIds`와 로드 상태를 합치는 건 앱이 해요. [로드 상태 트랙](#슬라이스별-로드-상태-트랙) 예시가 그 모습이에요.

*켜짐·꺼짐*은 뷰포트가 켜지고 꺼질 때 오는 `ELEMENT_ENABLED` · `ELEMENT_DISABLED`예요. 이미지 Binding은 이미지가 1,000장이어도 리스너 3개만 쓰도록 디스패처를 거쳐요([ADR 0007](./docs/adr/0007-a-field-needs-a-getter-and-an-event.md)). tools 훅은 별도 진입점에 있어서, core만 쓰는 앱은 tools 패키지를 불러오지 않아요([ADR 0010](./docs/adr/0010-tools-state-is-a-separate-entry.md)).

### 이벤트 하나가 화면에 닿기까지

모든 Binding은 `requestAnimationFrame`(다음 화면을 그리기 직전에 한 번 불리는 콜백) 스케줄러 하나를 함께 써요.

```mermaid
sequenceDiagram
  participant E as Cornerstone3D
  participant B as Binding
  participant S as rAF 스케줄러
  participant R as React

  E->>B: CAMERA_MODIFIED (드래그 중엔 초당 수십 번)
  B->>S: 다음 프레임에 다시 읽어 줘 (여러 번 와도 한 번)
  Note over S: 다음 프레임
  S->>B: 이번 프레임에 표시된 Binding을 한꺼번에 다시 만들어요
  B->>E: getter로 지금 값을 읽어요
  alt 값이 그대로예요
    B-->>B: 이전 Snapshot을 그대로 두고 아무에게도 알리지 않아요
  else 값이 바뀌었어요
    B->>R: 새 Snapshot (안 바뀐 부분은 이전 참조 그대로)
    R->>R: 고른 값이 Object.is로 달라진 컴포넌트만 렌더해요
  end
```

같은 프레임의 Binding을 한 번에 다시 만들어서, 훅 둘이 서로 다른 프레임을 보는 일이 없어요. 그래서 이 동작은 끌 수 없게 했어요([ADR 0006](./docs/adr/0006-the-frame-is-the-unit-of-consistency.md)). 다시 만들 때 안 바뀐 부분은 이전 참조를 그대로 둬요. 줌을 해도 `s => s.voiRange`는 같은 객체를 받아요.

그런데 엔진의 값이라면 무엇이든 이렇게 읽을 수 있을까요? ↓

## 무엇이 필드가 되나요?

엔진에 **값을 읽는 getter**와 **값이 바뀌었다고 알려 주는 이벤트**가 둘 다 있어야 Snapshot 필드가 돼요([ADR 0007](./docs/adr/0007-a-field-needs-a-getter-and-an-event.md)).

- **getter만 있으면** 값이 바뀌어도 아무도 몰라요. Snapshot이 조용히 낡아요.
- **이벤트만 있으면** 라이브러리가 엔진에 없는 상태를 따로 기억해야 해요. 엔진과 어긋날 수 있어요.

|  | **getter 있음** | **getter 없음** |
|---|---|---|
| **이벤트 있음** | ✅ **필드가 돼요**<br/>뷰포트: `kind` `camera` `voiRange` `sliceIndex` `numberOfSlices` `currentImageId` `imageIds`<br/>이미지: `'loaded'` `'absent'`<br/>캐시: `imageBytes`<br/>툴: 활성 툴 이름<br/>어노테이션: `annotationUID` `toolName` `referencedImageId` `isLocked` `isVisible` `isSelected` `data` | **앱이 이벤트를 직접 들어요**<br/>`IMAGE_LOAD_ERROR`<br/>볼륨 로딩 진행률(`IMAGE_VOLUME_MODIFIED`)<br/><br/>↗ **예외**: 이미지 로드 실패는 `'failed'`로 필드가 됐어요 |
| **이벤트 없음** | **앱이 getter를 직접 불러요**<br/>로딩 중 · 이미지 품질 · 캐시 최대치와 여유 공간 · 로드 취소 · `getAllVolumeIds` · 어노테이션의 `highlighted` `invalidated` | **둘 다 없어요**<br/>이미지 · 볼륨 개수 |

**로드 실패는 왜 예외인가요?** 로드에 실패하면 캐시가 항목을 지워요. 그래서 요청한 적 없는 이미지와 구분할 getter가 없어요. 그런데 실패한 뒤 엔진이 그 이미지에 대해 할 수 있는 말은 "재시도 성공"과 "또 실패"뿐이고, 둘 다 Binding이 들어요. 그래서 기억해 둬도 엔진과 어긋나지 않아요. 단, 훅이 마운트되기 전에 난 실패는 아무도 듣지 못했으니 `'absent'`로 읽혀요([ADR 0009](./docs/adr/0009-a-heard-failure-is-a-field.md)).

**'로딩 중'은 왜 없나요?** 로드를 요청하면 캐시 항목이 조용히 생겨요. 요청이 시작됐다고 알려 주는 이벤트가 없어서, 기억해 두면 틀린 채로 남을 수 있어요.

<details>
<summary>필드별 getter와 이벤트 보기</summary>

| 훅 | 필드 | getter | 이벤트 |
|---|---|---|---|
| `useViewportState(viewportId)` | `kind` `camera` `voiRange` `sliceIndex` `numberOfSlices` `currentImageId` `imageIds` | `getCamera()` · `getProperties().voiRange` · `getSliceIndex()` · `getNumberOfSlices()` · `getCurrentImageId()` · `getImageIds()`(Stack만). `kind`는 타입 태그가 아니라 뷰포트가 할 수 있는 일로 정해요([ADR 0008](./docs/adr/0008-kind-is-decided-by-capability-not-type-tag.md)) | `CAMERA_MODIFIED` · `VOI_MODIFIED` · `PRE_STACK_NEW_IMAGE` · `STACK_NEW_IMAGE` · `VOLUME_VIEWPORT_NEW_VOLUME`, 켜짐·꺼짐 |
| `useImageLoadState(imageId)`<br/>`useImageLoadStates(imageIds)` | `'loaded'` · `'failed'` · `'absent'` | `cache.isLoaded(imageId)`. `'failed'`는 getter 없이 들은 실패예요 | `IMAGE_CACHE_IMAGE_ADDED` · `IMAGE_CACHE_IMAGE_REMOVED` · `IMAGE_LOAD_FAILED` |
| `useCacheState()` | `imageBytes` | `cache.getCacheSize()`(이미지만 세요. 볼륨은 들어 있지 않아요) | `IMAGE_CACHE_IMAGE_ADDED` · `IMAGE_CACHE_IMAGE_REMOVED` |
| `useActiveTool(viewportId)` | 활성 툴 이름 | `ToolGroupManager.getToolGroupForViewport(id)?.getActivePrimaryMouseButtonTool()` | `TOOL_MODE_CHANGED` · `TOOL_ACTIVATED` · `TOOLGROUP_VIEWPORT_ADDED` · `TOOLGROUP_VIEWPORT_REMOVED`, 켜짐·꺼짐 |
| `useAnnotations(viewportId, toolName?)` | `annotationUID` `toolName` `referencedImageId` `isLocked` `isVisible` `isSelected` `data` | `getAllAnnotations()`를 뷰포트의 기준 좌표계(Frame of Reference)로 좁혀요. 잠금·표시·선택은 각 모듈에서 읽어요 | `ANNOTATION_ADDED` · `_MODIFIED` · `_COMPLETED` · `_REMOVED` · `_LOCK_CHANGE` · `_VISIBILITY_CHANGE` · `_SELECTION_CHANGE`, 뷰포트의 `PRE_STACK_NEW_IMAGE` · `VOLUME_VIEWPORT_NEW_VOLUME` · `CAMERA_MODIFIED` · `VIEWPORT_NEW_IMAGE_SET`, 켜짐·꺼짐 |

</details>

## 알려진 한계

getter와 이벤트가 다 있어도, 이벤트 없이 값을 바꾸는 길이 몇 개 있어요. 이때 훅은 다음 이벤트가 올 때까지 이전 값을 보여 줘요.

- **Generic Viewport의 W/L**: `setProperties({ voiRange })`는 이벤트를 내지 않아요. Cornerstone3D의 `WindowLevelTool`도 이 길로 써요. 코드에서 직접 쓸 때는 `setDisplaySetPresentation({ voiRange })`를 쓰세요([cornerstone3D #2977](https://github.com/cornerstonejs/cornerstone3D/issues/2977)).
- **어노테이션 매니저 메서드**: `restoreAnnotations`, 매니저의 `addAnnotation` · `removeAnnotation`은 이벤트를 내지 않아요. 쓴 뒤에 `refreshAnnotations()`를 한 번 불러 주세요.
- **ToolGroup 삭제**: `destroyToolGroup`은 이벤트를 내지 않아요. 먼저 `toolGroup.removeViewports(...)`를 불러 주세요.
- **점진적 로딩**: `setPartialImage`가 캐시 크기를 조용히 줄여요. `imageBytes`가 다음 캐시 이벤트까지 조금 크게 보일 수 있어요.
- **숨긴 탭**: 브라우저가 `requestAnimationFrame`을 멈춰서 갱신도 멈춰요. 탭으로 돌아오면 한 프레임 만에 따라잡아요.

전체 목록은 [`docs/api.md`의 Limitations](./docs/api.md#limitations)에 있어요(영문).

## 지금 어디까지 왔나요

v0.6이에요. 이 라이브러리는 상태 동기화 한 가지만 해요.

- **지금 되는 것**: 뷰포트 상태(Stack · Volume · Generic Viewport), 이미지 로드 상태, 캐시 상태, 활성 툴, 어노테이션, `<CornerstoneViewport />`, 서버 렌더링
- **다음에 할 것**: 세그멘테이션 상태(같은 규칙으로 `/tools`에), Volume의 `volumeIds`
- **1.0 조건**: 세그멘테이션 상태 추가, 깨지는 변경 없는 마이너 릴리스 한 번, 작성자 외 두 번째 프로덕션 뷰어
- **하지 않는 것**: 앱 상태 관리(Zustand 등 원하는 걸 쓰세요), 쓰기 헬퍼, 렌더링 성능(엔진의 몫이에요)

### 버전과 호환성

- 0.x 동안에는 깨지는 변경이 마이너 릴리스(0.x → 0.y)에만 들어가요. `~0.6.0`처럼 틸드 범위로 고정하는 걸 추천해요.
- CI에서 core 5.1.1과 최신 5.x로, 실제 엔진을 띄운 브라우저 테스트를 돌려요.
- `@cornerstonejs/tools`는 core와 같은 버전이어야 해요. tools 패키지가 core 버전을 정확히 고정하기 때문이에요.
- Node ESM이나 의존성을 번들하지 않는 Vitest·서버에서는 core와 tools 5.2.0 이상이 필요해요.
- 서버 렌더링에서는 모든 훅이 '없음' 값(`undefined`, `'absent'`, `{ imageBytes: 0 }`)으로 렌더하고, 하이드레이션 뒤 클라이언트 값으로 바뀌어요.

## 더 알아보기

- [라이브 데모](https://entrolec.github.io/react-cornerstone3d/): 진짜 CT 스택에서 직접 짠 슬라이더와 훅 슬라이더를 나란히 돌려 봐요.
- [전체 API 레퍼런스 `docs/api.md`](./docs/api.md) (영문): 훅별 반환값, 요구 사항, 한계 전체 목록이 있어요.
- [설계 결정 기록(ADR)](./docs/adr/): 각 결정의 이유와 버린 대안이 있어요.
- [용어집 `CONTEXT.md`](./CONTEXT.md)
- [변경 기록 `CHANGELOG.md`](./CHANGELOG.md)

## 개발

```bash
npx playwright install chromium   # 처음 한 번. 브라우저 테스트가 실제 Cornerstone3D로 돌아요
npm test                          # 단위 테스트(jsdom + 가짜 CS3D 레지스트리)와 브라우저 테스트(헤드리스 Chromium)
npm run build                     # tsc → dist/
```

단위 테스트는 공개된 훅 API만 봐요. 반환값, 참조 안정성, 리렌더 횟수를 확인해요. 브라우저 테스트는 실제 엔진과 캐시를 띄워서, 가짜 레지스트리가 하는 가정이 맞는지 확인해요.
