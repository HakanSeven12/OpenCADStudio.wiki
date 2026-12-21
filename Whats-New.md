# What's New

Each release in short, newest first. The full notes, with every change and its contributors, are in the linked release notes; `CHANGELOG` opens the releases page.

## 2026.52 (2026-12-21)

Added **`CLIPBOUNDARY`** (including the `clip` automation op and cutting lines, polylines, arcs, circles, splines, polyline arc segments, surfaces, meshes and 3D solids in any convex or concave boundary), **`SURVEYSYMBOLS`**, **`SURVEYLABEL`**, **`TOPOGRID`**, **`ADDLEGEND`**, and the **Civil Feature Line** creation suite (`DRAWFEATURELINE`, `OFFSETFEATURE`, `CREATEFEATURELINEFROMALIGN`); added **25+ `BACTION` stretch fixes** and associative dimensions on 3D solid B-rep features; converted **Design Center** (`ADCENTER`) to a dockable pallet with source-drawing **Block palette** library previews; shipped native **IFCCAD** IFC XREF save/reload, `ifc_elements`, **Plugin API v67** (`plot_media_names`), `wire_schema` plugin compatibility checks, and `LISP` `VIEWPORT` entity parity; offloaded remaining interactive file reads and slimmed `WireModel`/`WireGeom`, `PointResiduals`, and slab pools (`#4837`, `#4849`); and updated `serde_json` past security advisories (`#4858`) while moving weekly releases to Monday `00:05 UTC`.

[Release notes](https://github.com/HakanSeven12/OpenCADStudio/blob/main/changelogs/v2026.52.md)

## 2026.51 (2026-12-14)

Typed values take **units and arithmetic** everywhere (`2m`, `5'6"`, QuickCalc variables) with `UNITMODE`, `MEASUREMENT` and imperial-aware hatches, linetypes and command defaults; Civil gained the **parcel** suite (layout tools, styles, labels, tables), **survey reduction** with JobXML and least-squares `ADJUSTNETWORK`, `PROCESSLINEWORK`, `QUICKPROFILE`, the `CONFORM*` reports and `MCEXPORT`; **Plugin API v47–v66** (host-operated entity reads/writes, declared commands, host-paged tables, tabs, tooltips, pickers and region decoders); a reworked **selection halo** and command line (inline completion, `DYNPROMPT`, LISP `λ` badges); JPEG 2000 and tiled large-TIFF images; `MOCORO`, `BSCALE`, `TRANSFORM`, `HATCHGENERATEBOUNDARY`, `SVGOUT`; SpaceMouse on macOS, a mouse that works as a mouse on Android and in-app updates; headless MCP with SSE notifications; `cargo-deny` and `calamine 0.40`; byte-bounded caches, slimmed `WireModel`/`WireGeom`, chunked wire culling, zero-alloc lookups/fingerprints, and lighter open, save, xref and DGN import paths.

[Release notes](https://github.com/HakanSeven12/OpenCADStudio/blob/main/changelogs/v2026.51.md)

## 2026.49 (2026-12-06)

Shipped the first **Android** app (arm64 APK, touch gestures, phone layout); bundled **OpenCAD LISP & IDE** as a first-party plugin with ~100 compatibility PRs and a 67.5% faster evaluator; added **Traverse Editor & Adjustment**, surfaces from DEM/GeoTIFF/point clouds, grid & volume surfaces, the dockable **Create Points** pallet and `IMPORTPOINTS`; pallets tear out into their own windows with docking and Windows snapping; added the **Selection Sets** palette, **User commands**, `ARCTEXT`, `TCIRCLE`, right-drag Move/Copy Here and whole-command undo; Model Space **MultiPlot** PDF publishing, Word/DOCX import and Office tables from OLE; hover/selection glow and one shared GPU arena; MCP over streamable HTTP plus takeoff, clearance, script and command ops; **Plugin API v34–v46**; split `ocs_ui`/`ocs_render`/`ocs_session`/`ocs_commands`/`ocs_prefs`/`ocs_mcp`/`ocs_expr` crates; a 10-PR security and CI hardening wave.

[Release notes](https://github.com/HakanSeven12/OpenCADStudio/blob/main/changelogs/v2026.49.md)

## 2026.48 (2026-11-29)

Added the **Mesh** ribbon tab, completed the **Surface** tab, upgraded Solidcore (`8d1db50`), added glTF/GLB mesh import (`#3779`), and enabled `EXPLODE` for proxy/application objects; added `IFC2PLAN` editable floor-plan extraction and native nested/IFCCAD/DXF/IFC XREFs (`#3338`, `#3379`, `#3511`, `#3651`, `#3662`, `#3774`); shipped **Geometry Cleanup** (`GEOMETRYCLEANUPOPEN`/`GEOMETRYCLEANUPCLOSE`, `#3603`–`#3821`) with review mode and background scanning; expanded precision drafting with deferred `TAN`/`PER` first points, `TT`, seven OTRACK points, `TRACKING` (`TK`), `.X`/`.XY` point filters, `NAMEDSEL`, `CUTBASE`, AutoSnap Magnet, `Tab`/`Shift+Tab` snap cycling, `Object Snap` & dockable side toolbars, `MODEMACRO`/`$M=` DIESEL, `LAYOUT Template`, `DWGUNITS` scale prompt, `UCS Object`, and BricsCAD parametric visibility states; delivered the Civil 3D **Create Points** suite (`#3592`–`#3767`) and grammar-backed pipe/parcel/surface properties (`#3713`, `#3724`, `#3766`); added multi-drawing `.dsd` `PUBLISH` with PDF hyperlinks/gradients/compact streams, in-memory `Plot Preview`, `DWF6 ePlot.pc3`, and print-resolution `"Save to image file"` (`PublishToWeb`); introduced the integrated title bar (`#3670`), `INTERFACESETTINGS` popover & `kit::form` (`#3783`), **Files** palette, Start page pinned recents, and **Uzbek (`uz-UZ`)** plus complete `zh-CN`/`hu-HU`/`fr-FR`/`zh-TW` translations; shipped dual-backend headless off-screen capture (`wgpu` + CPU `resvg`) with layout-scoped DeepZoom pyramids & `vision.rs` grounding, automation `key` op, and **Plugin API v29–v33** (`PanelSurface` S02–S08 + MCP parity, folder/date pickers, multi/contextual ribbon tabs, `OCS_LANGUAGE`, and off-UI-thread command execution); landed a 10-PR security & parser hardening wave (`#3789`–`#3800`) alongside `ocs_base`/`ocs_model`/`ocs_io` crate extraction; and delivered major performance gains across `parry2d`/`parry3d` BVH & frustum culling, polygon/XCLIP overlay speedups, shared viewport wire sets, single-pass `PURGE`, batched `DGNIMPORT`, and large-drawing Properties/opening paths.

[Release notes](https://github.com/HakanSeven12/OpenCADStudio/blob/main/changelogs/v2026.48.md)

## 2026.47 (2026-11-22)

Migrated 3D modeling onto Solidcore (`solidcore_record` / `solidcore-ops`) with the new **Surface** ribbon tab, `SOLIDEDIT`/`IMPRINT`/`XEDGES`, exact `STEPOUT` B-rep export, display LODs (½ and ¼), `VISUALSTYLES` Manager and shaded/hidden-line 3D plotting; added `EXPORTDWF` and DWF raster image/draw-order support, `ADCENTER` Design Center, `INSERTOBJ` document OLE packaging, `PNGOUT`/`JPGOUT`/`BMPOUT`/`TIFOUT`, `POPMENU`, `ADDVERTEX`/`DELVERTEX`, `GAPCHECK`, `ALIGNSPACE`, and clicked-box `Fence`/`WPolygon`/`CPolygon` selection; expanded Civil 3D authoring (`CREATEPOINTS`, `CREATEALIGNMENT`, `CREATESURFACE`, `CREATEPROFILE`, `CREATECORRIDOR`, `CREATEPARCEL`, `CREATEPIPENETWORK`, `CREATEASSEMBLY`, `CREATEINTERSECTION`, `CREATECURBRETURN`) and read ops; added the contextual **Text Editor** ribbon tab, `FIND` & `EATTEDIT` overhauls, formula operand chips, and `Table Style`/`Text Style` card layouts; shipped Plugin API v24–v27 (`on_undo_step`, plugin AI tools via MCP `plugin_call`, `CustomPropertiesSet`, `DocumentChangedDelta`, `InteractiveInputKind::TextInput`, `PanelScene` S01, `PanelStyle::Form`, Python `request_drag`); offloaded 15+ blocking/panic-prone file-read paths to background workers with a `update_root` panic guard; and delivered major performance and memory gains across `--low-memory`, `mimalloc` on Linux/macOS, 2D rollover highlight caching, instanced solid outlines, resident wire reaper/sharing/orbit culling, incremental block/undo-budget invalidation, and layout viewport LRU caps.

[Release notes](https://github.com/HakanSeven12/OpenCADStudio/blob/main/changelogs/v2026.47.md)

## 2026.46 (2026-11-15)

Redesigned the UI kit, icons, menus, dropdowns, document tabs, Start page and added the Studio Dark theme; delivered `GEOGRAPHICLOCATION`, automatic `PDFATTACH` GeoPDF placement, Geospatial PDF export and complete `ETRANSMIT` ZIP packaging; overhauled annotation scaling (`OBJECTSCALE`) and the Dimension, Multileader and Text Style managers alongside Big5 SHX decoding and `EATTEDIT`/`ATTSYNC`; deepened Civil 3D object decoding, dynamic block parameter grip workflows and table formulas/`PASTESPEC` data links; added the `LINETYPE` manager, `ASSISTANT` AI chat pallet, `?embed=1` web bridge, Linux SpaceMouse, built-in `HELP` command wiki and Plugin API v19–v23 with batched Python `ocs` primitives; and shipped broad performance, LRU cache-budget, selection and `mimalloc` improvements across the engine.

[Release notes](https://github.com/HakanSeven12/OpenCADStudio/blob/main/changelogs/v2026.46.md)

## 2026.45 (2026-11-08)

Rebuilt the Layer Manager with in-drawing layer filters and a shared selection-filter engine; overhauled tables with cell styles, in-place editing and fill grips; added the Quad cursor menu with a plugin quad surface; expanded dynamic block authoring with Flip parameters, ordered action follow-ups and a Parameters Manager; advanced HATCH island/boundary handling, annotative scale and complex linetypes; added `BLOCKREPLACE`, `XPLODE`, `COMPARE`, `BURST`, `XBIND`, `PREVIEW`/`PUBLISH` and SVG import; and delivered broad performance work on TRIM, OSNAP/OTRACK, viewports and large drawings.

[Release notes](https://github.com/HakanSeven12/OpenCADStudio/blob/main/changelogs/v2026.45.md)

## 2026.44 (2026-11-01)

Moved the drawing database onto the shared OpenCADDocument model with IFCX open/save and converter-based interchange; overhauled dimensions, multileaders, text editing, tables and layer workflows; redesigned the ribbon and command search; expanded the plugin host, automation and MCP surfaces; and delivered broad plotting, import, snapping, localization and performance improvements.

[Release notes](https://github.com/HakanSeven12/OpenCADStudio/blob/main/changelogs/v2026.44.md)

## 2026.43 (2026-10-25)

Extended native dynamic block authoring and evaluation; introduced QuickCalc; expanded HATCH, MLINE, REGION, drafting, automation and plugin-grip workflows; substantially improved DGN, PDF, STEP, IGES, WMF and 3D Studio exchange; and fixed drawing, annotation, plotting, rendering and large-drawing performance issues.

[Release notes](https://github.com/HakanSeven12/OpenCADStudio/blob/main/changelogs/v2026.43.md)

## 2026.42 (2026-10-18)

Major release introducing native dynamic block authoring and evaluation; new DGN, PDF, and 3D model import workflows; a redesigned docking and Graphic Attributes workspace; broad web/PWA improvements; and extensive drafting, layout, automation, plugin, rendering, and file-compatibility work.

[Release notes](https://github.com/HakanSeven12/OpenCADStudio/blob/main/changelogs/v2026.42.md)

## 2026.41 (2026-10-11)

Major feature milestone introducing the Sheet Set Manager (`SHEETSET`) with `.dst` project support; the automated entity `COUNT` command and palette with dynamic table generation; network-integrated associative swept surfaces (`SWEEP`); complete right-to-left (RTL) text layout in `MTEXT`; independent dimension style per-end arrowheads (`DIMBLK1`/`DIMBLK2`); table cell style overrides; GPU hardware selection options (Metal/OpenGL); MCP differential capture payload optimizations; and extensive drafting, plotting, spatial indexing, and memory fixes.

[Release notes](https://github.com/HakanSeven12/OpenCADStudio/blob/main/changelogs/v2026.41.md)

## 2026.40 (2026-10-05)

Unified release notes for release week 2026.40. Release `v2026.40` was pulled shortly after release and replaced by `v2026.40.1`. This document merges the complete feature wave—introducing the interactive `FIELD` evaluation command and dialog, `ATTDEF` attribute definition workflow parity, a redesigned tabbed Blocks palette with drag-and-drop insertion, DWF/DGN and point cloud underlays, dynamic input control (`DYNMODE`), script engine upgrades (`.scr`), TrueType embedded font PDF export, and smooth exponential zoom navigation—along with the hotfixes that triggered the `v2026.40.1` replacement (instant GPU layer visibility toggling without CPU re-tessellation, 3D cylinder height input validation, load-time `BLOCK`/`ENDBLK` sentinel recovery, and MCP server request lifecycle & cancellation hardening).

[Release notes](https://github.com/HakanSeven12/OpenCADStudio/blob/main/changelogs/v2026.40.md)

## 2026.39 (2026-09-27)

Milestone release featuring the initial Python Host Model plugin architecture, full dimensional and geometric parametric constraint parity (Linear, Aligned, Angular, Radial, Diameter), interactive Block Definition (`BLOCK`/`BMAKE`) and Write Block (`WBLOCK`) dialogs, command-line autocomplete execution on Enter, individual block attribute grips, the `XCLIP` boundary clipping tool, redesigned PDF/XREF underlay integration panels, interactive plugin command previews, trackpad gesture navigation (pan and pinch-to-zoom), major rendering & tessellation performance optimizations, and robust metric drawing template defaults.

[Release notes](https://github.com/HakanSeven12/OpenCADStudio/blob/main/changelogs/v2026.39.md)

## 2026.38 (2026-09-20)

Massive foundational release bringing the geometric 2D constraint engine (Horizontal, Vertical, Concentric, Smooth, Symmetric, Equal, Fixed, Autoconstrain), complete External References (XREF) Manager overhaul, independent 3D object-snap engine with 22.7x tracking speedup, modernized `DSETTINGS` dialog, `ALIASEDIT` command alias manager, polyline radius & parallel offset grip editing, Fusion Black & White UI themes, UCS Face/Object alignment, associative paper space viewport dimensions, 3Dconnexion SpaceMouse navigation on Windows, comprehensive Windows printing & CTB routing, context right-click menus, and 3D format fixes (STEP/OBJ).

[Release notes](https://github.com/HakanSeven12/OpenCADStudio/blob/main/changelogs/v2026.38.md)
