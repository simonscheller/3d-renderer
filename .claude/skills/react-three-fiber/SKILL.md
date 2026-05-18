---
name: react-three-fiber
description: Build and modify 3D scenes with @react-three/fiber (R3F), a React renderer for Three.js. Use when authoring, debugging, or reviewing JSX-based Three.js code in this monorepo — Canvas, mesh/light/material/geometry JSX elements, useFrame/useThree/useLoader hooks, the `extend` catalogue, attach semantics, event system, or performance pitfalls. Covers both web (@react-three/fiber) and native (@react-three/fiber/native) entrypoints.
---

# react-three-fiber

R3F is a React reconciler that renders into a Three.js scene graph instead of the DOM. `<mesh />` dynamically becomes `new THREE.Mesh()`, with the same constructor args, properties, and lifecycle. There is no runtime overhead over plain Three.js — components render outside of React's tree.

## Repository layout

This is a Yarn workspaces monorepo managed by `preconstruct`.

- `packages/fiber/` — `@react-three/fiber` (v9.x, pairs with React 19). Entrypoints `src/index.tsx` (web) and `src/native.tsx` (React Native). Core reconciler in `src/core/`, web/native bindings in `src/web/` and `src/native/`. Three.js JSX types live in `src/three-types.ts`.
- `packages/test-renderer/` — `@react-three/test-renderer` for node-based unit tests.
- `packages/shared/` — internal shared utilities.
- `packages/eslint-plugin/` — lint rules specific to R3F (run `yarn codegen:eslint` after touching rules).
- `example/` — Vite playground (`yarn examples`).
- `docs/` — authoritative reference (`docs/API/*.mdx`, `docs/advanced/*.mdx`, `docs/tutorials/*.mdx`, `docs/getting-started/*.mdx`).

### Scripts

```bash
yarn dev            # preconstruct dev (live-link packages)
yarn build          # preconstruct build
yarn test           # jest --coverage
yarn typecheck      # tsc --noEmit --strict
yarn eslint[:fix]   # lint packages/**/src
yarn format[:fix]   # prettier
yarn examples       # run example app
yarn changeset:add  # add a changeset before opening a PR that affects a package
```

Husky runs `lint-staged` (eslint --fix) on commit. Use changesets for any package-affecting change.

## Core mental model

### The Canvas

`<Canvas>` from `@react-three/fiber` is the entry point. It sets up a `WebGLRenderer`, a `PerspectiveCamera` (or `OrthographicCamera` with `orthographic`), a `Scene`, a `Raycaster`, and a responsive resize observer. Defaults: `antialias`, `alpha`, `powerPreference: 'high-performance'`, `outputColorSpace = SRGBColorSpace`, `toneMapping = ACESFilmicToneMapping`, `dpr: [1, 2]`.

Notable props: `gl`, `camera`, `scene`, `shadows`, `frameloop` (`'always' | 'demand' | 'never'`), `raycaster`, `events`, `eventSource`, `eventPrefix`, `flat`, `linear`, `legacy`, `dpr`, `fallback`, `onCreated`, `onPointerMissed`.

WebGPU is supported via an async `gl` callback returning an initialized renderer.

For custom roots use `createRoot(canvasEl)` + `root.configure({...})` + `root.render(<App />)`. With a custom root you must handle resizing manually and call `extend(THREE)` (or extend a subset for tree-shaking) since the reconciler no longer auto-pulls the THREE namespace.

### JSX → Three.js

Lower-case JSX names map to Three.js classes via the catalogue. Examples: `<mesh>`, `<group>`, `<ambientLight>`, `<spotLight>`, `<perspectiveCamera>`, `<boxGeometry>`, `<meshStandardMaterial>`, `<shaderMaterial>`, `<bufferGeometry>`, `<bufferAttribute>`.

Two prop kinds:

- **Constructor args** — `args={[...]}` is always an array matching the class constructor. Changing `args` reconstructs the object.
- **Properties** — anything settable on the instance. Properties whose underlying value has a `.set()` method accept the same arguments inline (`color="hotpink"`, `position={[1,2,3]}`, `scale={1}` via `setScalar`). Nested properties use dash-case: `rotation-x={1}`, `material-uniforms-resolution-value={[512,512]}`.

Prefer the declarative form — `position={[1,2,3]}` over `position={new Vector3(1,2,3)}` — to avoid re-creating objects every render. Passing an existing `Vector`/`Euler`/`Matrix` will `.copy()` it onto the target; passing a `Material`/`Geometry` (no `.set`) overwrites the reference.

### Attach

Non-`Object3D` children (materials, geometries, attributes, etc.) bind to a parent slot via `attach`. Materials default to `attach="material"` and geometries to `attach="geometry"` — you don't need to write them. Use dashes to pierce into nested paths: `attach="attributes-position"`, `attach="shadow-camera"`, `attach={`material-${i}`}` for arrays. `attach` may also be a function `(parent, self) => cleanup` for custom add/remove logic.

### Primitive

`<primitive object={existingThreeObject} />` inserts a pre-built instance. Three.js disallows the same object in two places (it will silently remove the first). Primitives **do not auto-dispose** — you own the lifecycle. Clone if you need to reuse.

### Extend

`extend({ OrbitControls })` registers a class so `<orbitControls />` becomes valid JSX. For TypeScript, extend `ThreeElements` (see `docs/tutorials/v9-migration-guide.mdx`). The official `@react-three/babel` plugin can auto-extend used Three classes for tree-shaking.

### Disposal

R3F calls `object.dispose()` on unmount when present. Opt out per-subtree with `dispose={null}` on the highest container that owns shared resources.

### ShaderMaterial uniforms

The `uniforms` object on `ShaderMaterial`/`RawShaderMaterial` is **merged in place**, not replaced — Three.js caches uniform locations on it. To mutate per-frame, write through the ref: `ref.current.uniforms.time.value = clock.elapsedTime`. Don't mutate the JSX-side `uniforms` object expecting it to flow back.

## Hooks (only valid inside `<Canvas>`)

- **`useThree(selector?)`** — root state: `gl`, `scene`, `camera`, `raycaster`, `pointer` (use this, `mouse` is deprecated), `clock`, `size`, `viewport`, `xr`, `set`, `get`, `invalidate`, `advance`, `setSize`, `setDpr`, `setFrameloop`, `events`, `performance`, `onPointerMissed`. Reactivity is shallow — `state.camera.zoom` won't trigger renders, only swapping the camera itself will. Use `state.get()` for non-reactive reads.
- **`useFrame((state, delta, xrFrame) => ...)`** — runs every frame. **Never `setState` here**; mutate refs. Multiply by `delta` for frame-rate independence. Pass a positive `renderPriority` to take over rendering (you must call `gl.render(scene, camera)` yourself); negative priorities only order callbacks.
- **`useLoader(Loader, url|url[], extensions?, onProgress?)`** — Suspense-based asset loader. Wrap caller in `<Suspense>`. Results are cached by URL (uses `suspend-react`). For `GLTFLoader` (or any loader exposing `.scene`), the hook auto-builds `{ nodes, materials }`. Pre-warm with `useLoader.preload(Loader, url, extensions?)`.
- **`useGraph(object3D)`** — memoized `{ nodes, materials }` for any `Object3D`.

## Events

Any object with a `raycast` method (mesh, line, etc.) supports: `onClick`, `onContextMenu`, `onDoubleClick`, `onWheel`, `onPointerDown`/`Up`/`Over`/`Out`/`Enter`/`Leave`/`Move`, `onPointerMissed`, `onUpdate` (fires on prop updates).

Bubbling in 3D differs from the DOM: the event walks every intersected object from nearest to farthest, bubbling through each ancestor chain in turn. `event.stopPropagation()` blocks both upward bubbling **and** delivery to farther objects — previously-over objects immediately get `pointerout`. To make an object opaque to pointer events, add a handler that calls `stopPropagation()` even if you don't otherwise react.

Pointer capture is **additive**, not replacing: `e.target.setPointerCapture(e.pointerId)` (only `e.target`, not `Object3D` instances). Combine with `stopPropagation()` for DOM-like exclusivity.

`onPointerMissed` on `<Canvas>` fires for clicks that hit nothing. Customize event handling globally via the `events` prop (priority, filter, compute). Use `eventSource` (DOM only) to bind handlers to a shared parent. `state.events.update()` re-runs raycasting without user input — useful when the camera moves over a hoverable object.

## Performance pitfalls (most common mistakes)

- **Don't `setState` in `useFrame`, intervals, or fast event handlers.** Mutate refs. Use `delta` for time-based motion.
- **Don't allocate in the loop.** Hoist `Vector3`/`Matrix4`/etc. out of `useFrame` and mutate via `.set()`/`.copy()`.
- **Share geometries and materials** between many meshes (`useMemo` or module scope). For many similar objects, use instancing (`<instancedMesh>`).
- **Don't bind reactive state to fast updates.** Read from Zustand/Redux with `api.getState()` inside `useFrame` instead of `useSelector`.
- **Avoid mount/unmount toggles for stages.** Prefer `visible={...}` so buffers/shaders aren't re-compiled. Use `startTransition`/`useTransition` to defer expensive setup (R3F runs in concurrent mode since v8).
- **Always load assets via `useLoader`**, not raw loaders in effects — caching, dedupe, Suspense fallbacks.

## Frameloop modes

- `'always'` (default) — RAF every frame.
- `'demand'` — render only when the scene changes or `invalidate()` is called.
- `'never'` — manual; drive frames with `advance(timestamp)`.

## TypeScript notes

- Type refs explicitly: `useRef<THREE.Mesh>(null!)`. The non-null assertion is idiomatic — the element is guaranteed by the time effects/`useFrame` run.
- Spread/typed props: `type FooProps = ThreeElements['mesh'] & {...}`.
- After `extend({ CustomThing })`, augment `ThreeElements` to expose `<customThing />` to TS (see `docs/tutorials/v9-migration-guide.mdx#threeelements`).

## React Native

Import from `@react-three/fiber/native` (resolved via `react-native` field in `packages/fiber/package.json`). Expo apps need `metro.config.js` extending `assetExts` (`glb`, `png`, `jpg`) and `sourceExts` (`cjs`). API surface is otherwise identical.

## Versioning

- v8 ↔ React 18.
- v9 ↔ React 19 (current). The v8→v9 migration is documented in `docs/tutorials/v9-migration-guide.mdx`; check it before changing public types or default behaviour.

## Where to look

- API reference: `docs/API/{canvas,hooks,objects,events,testing,typescript,additional-exports}.mdx`
- Performance: `docs/advanced/{pitfalls,scaling-performance}.mdx`
- Tutorials: `docs/tutorials/*.mdx` (animations, events, loading models/textures, how-it-works, v9 migration)
- Reconciler internals: `packages/fiber/src/core/`
- Web bindings/events: `packages/fiber/src/web/`
- Native bindings: `packages/fiber/src/native/`
- Three element typing: `packages/fiber/src/three-types.ts`
- Tests as usage examples: `packages/fiber/tests/`, `packages/test-renderer/`

## Contribution checklist

1. Branch off the appropriate base; keep changes scoped.
2. Run `yarn typecheck`, `yarn eslint`, `yarn test`, `yarn format`.
3. `yarn changeset:add` for any change touching a published package (`packages/*`). Pick the right semver bump.
4. Update relevant `docs/**.mdx` when changing public behaviour.
5. The example app (`yarn examples`) is the fastest way to smoke-test rendering changes.
