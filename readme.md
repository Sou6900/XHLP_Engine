<h2 style="display:flex;align-items:center;"><img src="https://i.postimg.cc/90GBfjqH/Picsart-26-02-09-16-34-46-662.png" alt="XHLP Icon" style="width:40px;margin-right:10px;"> XHLP 2.0 : Android XML-to-HTML Layout Preview Engine</h2>

An engine to parse, measure, and preview Android XML layouts. **XHLP 2.0** comes with a pluggable filesystem layer, resource qualifier matching, a live Blueprint V5.1 overlay. [Package/Module will be available soon]

---

<img src="https://img.shields.io/badge/XHLP-2.0v-blue?style=for-the-badge"> <img src="https://img.shields.io/badge/Project_Age-2Y+-maroon?style=for-the-badge">

## Overview

**XHLP 2.0** is built so you can drop Android XML layout previews into any JS/TS app.



<img width="1080" height="1158" alt="clipboard_img_thumb" src="https://github.com/user-attachments/assets/35cdb6db-f212-47f3-9f98-a73938d8ecd6" />

- **Runs anywhere:** Modern browsers, Android WebView, Electron, editors, and Node.js (`>= 18.0.0`).
- **Multiple builds:** ESM, CJS, browser bundle, TypeScript types (`types/`), WebView bridge (`xhlp/webview`), Node helper (`xhlp/node`), headless editor API (`xhlp/editor`), and engine CSS (`xhlp/styles.css`).
- **No built-in UI:** It only outputs the layout DOM and optional Blueprint overlay. You build your own toolbars, zoom controls, and panels.
- **Pluggable VFS:** Use your own filesystem adapter, or pick one of the built-in ones (`memoryFS`, `nodeFS`, `acodeFS`, `nullFS`).

---

## Preview Sample

<img width="1080" height="1080" alt="clipboard_img_thumb" src="https://github.com/user-attachments/assets/92a20684-bf56-411a-8b31-72179237f9b9" />



<img width="1080" height="740" alt="clipboard_img_thumb" src="https://github.com/user-attachments/assets/f384a480-7c21-487f-862a-dbc80f33f5a1" />


---

## How It Works

XHLP 2.0 operates as a multi-pass layout compilation pipeline. It first builds a project dependency graph from raw Android XML and resource directories, resolves inheritance chains and qualifier precedence into a normalized intermediate representation (IR), and executes recursive Android-style constraint and `MeasureSpec` layout passes with multi-stage measurement convergence. Finally, it lowers complex drawable hierarchies and layout geometry into layered vector/Canvas output, synced with the **Blueprint V5.1** overlay engine and the source-mapped `xhlp/editor` AST pipeline.



<img width="1080" height="713" alt="clipboard_img_thumb" src="https://github.com/user-attachments/assets/b9024206-877a-43fb-9ddf-2b8329ced78c" />

### Core Features

* **XML & Project Parsing:** Parses Android layouts, `AndroidManifest.xml`, styles/themes, strings, colors, dimens, menus, `MotionScene` files, and 15+ additional resource & metadata formats.
* **Resource & Theme Resolution:** Resolves `@string`, `@color`, `@dimen`, `@style`, `@drawable`, theme attributes (`?attr`), inheritance chains, and nested system tokens across project scopes.
* **Qualifier Matching:** Ranks resource directories using locale & BCP-47 tags, layout direction (`ldrtl`/`ldltr`), width/height breakpoints (`sw<N>dp`, `w<N>dp`, `h<N>dp`), screen size, orientation, night mode, density buckets, API levels, and other Android qualifiers.
* **Drawable Pipeline:**
  * `VectorDrawable` (XML to vector/Canvas rendering)
  * `ShapeDrawable` (solids, gradients, corner radii, strokes)
  * `StateListDrawable` (selector states)
  * Extended drawables (`layer-list`, `ripple`, `inset`, `clip`, `adaptive-icon`, `animated-vector`, `nine-patch`, and more)
* **Density & Text Measurement:** Handles `dp`/`sp`/`px` scaling, font metrics, wrapping, and multi-pass size estimation.
* **Host & Bridge Layer:** Built-in helpers for mounting, standalone exports, WebView bridging, and live interaction bindings — plus 30+ internal utilities and pipeline modules.

### Layout Solvers

* **MeasureSpec Core:** Implements `EXACTLY`, `AT_MOST`, and `UNSPECIFIED` modes (`makeMeasureSpec`, `getChildMeasureSpec`, `resolveSizeAndState`) for parent–child sizing.
* **ConstraintLayout Solver (10 Modules):**
  * Relative anchoring (Start/End, Left/Right, Top/Bottom, Baseline) with RTL/LTR support.
  * `HorizontalSolver`, `VerticalSolver`, and `PositionCalculator`.
  * `ChainSolver` (Spread, Spread Inside, Packed).
  * `GuidelineResolver` (vertical/horizontal, `begin`/`end`/`percent`).
  * `Barrier` referencing and `goneMargin`.
  * `BiasCalculator`, `RatioApplier`, and `CircularSolver`.
  * `FlowSolver` for Flow wrapping and gaps.
  * `DimensionEstimator` for `0dp` match-constraint and `wrap_content`.
* **LinearLayout (`LinearSolver`):** `horizontal` / `vertical`, `layout_weight` and `weightSum`, `gravity` / `layout_gravity`, and dividers.
* **RelativeLayout (`RelativeSolver`):** Resolves parent and sibling rules, centering, and RTL start/end alignment.
* **GridLayout (`GridTrackSolver`) & Tables:** Row/column track sizing, spans, and alignment for `GridLayout`, `TableLayout`, and `TableRow`.
* **Coordinator & Navigation:** `FrameLayout`, `CardView`, `CoordinatorLayout`, `AppBarLayout`, `CollapsingToolbarLayout`, `DrawerLayout`, `NavigationView`, `Toolbar`, `ViewPager`, and `ViewFlipper`.
* **MotionLayout:** Reads `MotionScene` XML (`ConstraintSet` start/end states and duration) and plays basic CSS transitions between them.

### Supported Widgets

Built-in renderers (`ViewFactory`) for standard Android, AppCompat, AndroidX, and Material views:


* **Basic Views & Text:** `View`, `TextView`, `Button`, `EditText`, `Space`, `CheckedTextView`, `TextClock`, `MaterialDivider`.
* **Inputs & Controls:** `CheckBox`, `Switch` / `SwitchCompat` / `SwitchMaterial`, `ToggleButton`, `RadioGroup`, `RadioButton`, `SeekBar`, `Spinner`, `RatingBar`, `SearchView`, `Chip`, `ChipGroup`, `TextInputLayout`.
* **Progress & Media:** `ProgressBar`, `LinearProgressIndicator`, `CircularProgressIndicator`, `ImageView`, `FloatingActionButton`, `MapView` (placeholder).
* **Scroll & Lists:** `ScrollView`, `NestedScrollView`, `HorizontalScrollView`, `RecyclerView` (preview placeholder).
* **Navigation & Chrome:** `Toolbar` / `MaterialToolbar`, `ActionMenuItemView`, `BottomNavigationView`, `TabLayout`, `BottomAppBar`, `NavigationView`, `DrawerLayout`.
* **Constraint Helpers:** `Guideline`, `Barrier`, `Group`, `Flow`, `Layer`, `Placeholder`.
* **Fallback:** Unknown or custom views render as `UnsupportedView` instead of crashing the preview.


<img width="1080" height="2218" alt="clipboard_img_thumb" src="https://github.com/user-attachments/assets/3f0d2b56-546e-4093-bc7d-e712e2221445" />


### Blueprint V5.1 Renderer

* `BlueprintRenderer` draws a live SVG overlay synced with `requestAnimationFrame` so it stays smooth while scrolling, resizing, dragging, or transitioning.
* Split into `LineDrawer`, `GuidelineDrawer`, `BarrierDrawer`, `AnchorDrawer`, and `GeometryHelper`, with automatic lane routing for constraint springs and anchors.

### Headless Editor Core (`xhlp/editor`)

A DOM-free XML editing toolkit exported separately if you want to build a visual designer on top of XHLP 2.0:

* **Source Map & Patcher:** `tokenizeXml`, `parseAttrOffsets`, `buildSourceMap`, `findNodeByPath`, `findNodeById`, `listSiblingTargets`, and offset-based edits (`setAttr`, `insertChildAt`, `removeNode`, `moveNodeTo`, `ensureNamespaceEdit`, `applyEdits`).
* **Constraint & Alignment Helpers:** `setConstraintAnchor`, `clearConstraintSide`, `setConstraintMargin`, `setConstraintBias`, `clearAllConstraints`, `clearRelativeRules`, `applyCenter`, `applyMatchSize`, `addGuidelineHelper`.
* **Schemas & Catalog:** `WIDGET_CATALOG`, `searchWidgetCatalog`, `validateInsertTarget`, `buildCatalogSnippet`, plus `ATTR_SCHEMAS`, `CONTAINER_SCHEMAS`, `LAYOUT_PARENT_SCHEMAS`, `WIDGET_SCHEMAS`, and `DESIGN_TOOLS_ATTRS`.
* **Lint & Drawable Helpers:** `lintLayoutXml`, `buildShapeDrawableXml`, `parseShapeDrawableXml`, `SYSTEM_DRAWABLE_PRESETS`, `suggestAttributes`, and `suggestAttrValues`.

---


### Package Exports

| Export | Purpose |
| :--- | :--- |
| `xhlp` | Core `PreviewEngine`, parsers, resolvers, solvers, drawables, `mount()`, and VFS helpers |
| `xhlp/editor` | DOM-free source map, XML patcher, constraint/align ops, catalog, schemas, and lint |
| `xhlp/webview` | WebView helper & bridge |
| `xhlp/node` | Node.js server/CLI entry point |
| `xhlp/adapters/memory` | In-memory VFS adapter for tests and playgrounds |
| `xhlp/adapters/acode` | Acode filesystem adapter |
| `xhlp/styles.css` | Minimal engine stylesheet |

*Upgrading XHLP 3.0v, Package will available soon, We're preaparing this. May take some Months or Year.
---

## Component Support Status

Rough estimates of where each part stands right now in **XHLP 2.0** & compared with Real Android Studio's Output Preview:

<table>
<tr>
<td width="240px"><strong>LinearLayout</strong></td>
<td width="100%">
<div style="background-color: #3c3c3c; width: 100%; height: 10px; border-radius: 5px;">
<div style="background-color: #4caf50; width: 96%; height: 100%; border-radius: 5px;"></div>
</div>
</td>
<td width="50px">96%</td>
</tr>
<tr>
<td width="240px"><strong>ConstraintLayout</strong></td>
<td>
<div style="background-color: #3c3c3c; width: 100%; height: 10px; border-radius: 5px;">
<div style="background-color: #4caf50; width: 93%; height: 100%; border-radius: 5px;"></div>
</div>
</td>
<td>93%</td>
</tr>
<tr>
<td width="240px"><strong>Blueprint V5.1 Renderer</strong></td>
<td>
<div style="background-color: #3c3c3c; width: 100%; height: 10px; border-radius: 5px;">
<div style="background-color: #4caf50; width: 90%; height: 100%; border-radius: 5px;"></div>
</div>
</td>
<td>90%</td>
</tr>
<tr>
<td width="240px"><strong>Headless Editor Core (<code>xhlp/editor</code>)</strong></td>
<td>
<div style="background-color: #3c3c3c; width: 100%; height: 10px; border-radius: 5px;">
<div style="background-color: #4caf50; width: 90%; height: 100%; border-radius: 5px;"></div>
</div>
</td>
<td>90%</td>
</tr>
<tr>
<td width="240px"><strong>RelativeLayout</strong></td>
<td>
<div style="background-color: #3c3c3c; width: 100%; height: 10px; border-radius: 5px;">
<div style="background-color: #4caf50; width: 89%; height: 100%; border-radius: 5px;"></div>
</div>
</td>
<td>89%</td>
</tr>
<tr>
<td width="240px"><strong>Frame / Card / Coordinator</strong></td>
<td>
<div style="background-color: #3c3c3c; width: 100%; height: 10px; border-radius: 5px;">
<div style="background-color: #4caf50; width: 88%; height: 100%; border-radius: 5px;"></div>
</div>
</td>
<td>88%</td>
</tr>
<tr>
<td width="240px"><strong>Standard &amp; Material Widgets</strong></td>
<td>
<div style="background-color: #3c3c3c; width: 100%; height: 10px; border-radius: 5px;">
<div style="background-color: #4caf50; width: 88%; height: 100%; border-radius: 5px;"></div>
</div>
</td>
<td>88%</td>
</tr>
<tr>
<td width="240px"><strong>Vector &amp; Extended Drawables</strong></td>
<td>
<div style="background-color: #3c3c3c; width: 100%; height: 10px; border-radius: 5px;">
<div style="background-color: #2196f3; width: 86%; height: 100%; border-radius: 5px;"></div>
</div>
</td>
<td>86%</td>
</tr>
<tr>
<td width="240px"><strong>Resource &amp; Qualifier Resolution</strong></td>
<td>
<div style="background-color: #3c3c3c; width: 100%; height: 10px; border-radius: 5px;">
<div style="background-color: #2196f3; width: 85%; height: 100%; border-radius: 5px;"></div>
</div>
</td>
<td>85%</td>
</tr>
<tr>
<td width="240px"><strong>GridLayout &amp; TableLayout</strong></td>
<td>
<div style="background-color: #3c3c3c; width: 100%; height: 10px; border-radius: 5px;">
<div style="background-color: #2196f3; width: 85%; height: 100%; border-radius: 5px;"></div>
</div>
</td>
<td>85%</td>
</tr>
<tr>
<td width="240px"><strong>MotionLayout</strong></td>
<td>
<div style="background-color: #3c3c3c; width: 100%; height: 10px; border-radius: 5px;">
<div style="background-color: #ff9800; width: 70%; height: 100%; border-radius: 5px;"></div>
</div>
</td>
<td>70%</td>
</tr>
</table>

### Notes & Limitations

* **What works best:** Fast client-side preview with no native runtime, solid `ConstraintLayout` / `LinearLayout` / `RelativeLayout` geometry, Material/AndroidX widget coverage, qualifier matching, Blueprint routing, and the headless editor API.
* **Limitations:** `MotionLayout` only handles start/end `ConstraintSet` transitions (no `KeyFrame` or gesture scrubbing yet). `RecyclerView` and `MapView` render as preview placeholders. Custom third-party views fall back to `UnsupportedView`.

---

## Testing

There are **19 test suites** (~115 tests and Over 700 complex xml layout side by side comparing to Android Studio) covering:

* Core rendering, caching, and VFS adapter paths
* `ConstraintLayout` edge cases (`constraint-lab`, chains, barriers, ratios, flows, circular positioning)
* Recursive `MeasureSpec` sizing, autosize, and grid tracks
* `RelativeLayout` centering and sibling rules
* Border radius, extended drawables, and `RatingBar`
* Blueprint V5.1 constraint lane routing
* `xhlp/editor` source mapping, patching, alignment ops, catalog parity, and attribute/drawable completion

**Practical accuracy:** **~90% – 94%** on normal Android XML layouts (higher for standard `LinearLayout` / `ConstraintLayout` screens, lower for complex `MotionScene` timelines or custom canvas views).

---

## What Changed From XHLP 1.0 → 2.0

* Added Android `MeasureSpec` sizing and `GridTrackSolver`, and improved `ConstraintLayout` / `RelativeLayout` accuracy.
* Added `ResourceQualifierResolver` for locales, BCP-47, RTL/LTR, screen widths, night mode, density buckets, and API levels.
* Added `ExtendedDrawables` (`layer-list`, `ripple`, `inset`, `clip`, `rotate`, `scale`, `level-list`, `adaptive-icon`, `animated-vector`, `transition`, `bitmap`, `nine-patch`).
* Added more widgets: Material inputs, navigation bars, chips, `TextInputLayout`, `RatingBar`, `SearchView`, `RadioGroup`, `TableLayout`, `ToggleButton`, `NestedScrollView`, and `MapView`.
* Updated to **Blueprint V5.1** with live redraws and cleaner lane routing.
* Added the DOM-free **`xhlp/editor`** package for building visual layout editors on top of XHLP.

---

## Repository

We're upgrading XHLP 3.0, Package/module will be available soon.

## License

Unlicensed
