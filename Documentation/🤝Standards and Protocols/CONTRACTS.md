# Contracts kept by CAD.Like.audio

Published contracts are in `contract/`. `node contract/validate.mjs` checks each sample against its schema.

## Entry points

| Item | Value | Kept at |
|---|---|---|
| Fragment | `#/drawing`, `#/big-picture`; unknown is the drawing board | `src/shell/entrance.ts:61` |
| Host | `?host=<name>` in the fragment | `src/shell/entrance.ts:75` |
| Resume | `&resume` restores the autosaved session | `src/shell/entrance.ts:85` |
| Launcher | `display.json`: id `Kad_Code`, entry `dist/index.html` | `display.json:13` |

## `cad.like.audio/host@1` (postMessage, same origin)

Schema `contract/host@1/host.schema.json`, samples `contract/host@1/samples.json`. A new optional field or message stays `@1`. A rename or removal is `@2`, and both versions are answered for one release.

| Item | Value | Kept at |
|---|---|---|
| Protocol name | `cad.like.audio/host@1` | `src/shell/hostBridge/hostBridge.ts:155` |
| Inbound handlers | `HOST_HANDLERS` | `src/shell/hostBridge/hostBridge.ts:232` |
| Outbound types | `HOST_OUTBOUND_TYPES` | `src/shell/hostBridge/hostBridge.ts:174` |
| Block editor inbound | `editorReady`, `blockChanged`, `blockSave`, `editorClose` | `src/shell/hostBridge/blockHost.ts:27` |
| Block editor outbound | `load`, `request` | `src/shell/hostBridge/blockHost.ts:31` |

### Messages

| Definition | Required fields | Line | Description |
|---|---|---:|---|
| `xy` |  | 9 | A point [x, y] in drawing units: mm, always (2.11.0, cad-1 — the CAD keeps its drawing in mm and its units choice is display only). |
| `units` |  | 18 |  |
| `paletteItem` | id | 27 |  |
| `mark` | kind, layer | 85 | One thing the host draws under a marks key (hostMarks.ts). |
| `session` | docSnapshot | 218 | The CAD's whole drawing session (SavedSession) — what the browser autosaves, without the sign-in. |
| `toCad.hello` |  | 259 | Resend view, geometry and mirror now. |
| `toCad.fit` |  | 281 | Zoom to the drawing, or to box (drawing units) when given. |
| `toCad.mirror` | x | 347 | Put the primary Virtual Mirror axis at x (enabled defaults to true). |
| `toCad.sheet` | layer | 370 | Jump to the drawing on that layer, making it current; draw seed there first if the layer is empty. |
| `toCad.palette` | items | 399 | The host's materials and products. |
| `toCad.arm` | paletteId | 425 | Pick a palette item for the user to place next (null disarms). |
| `toCad.place` | layer, items | 448 | Palette products onto the sheet as the user's own blocks, one undo step. |
| `toCad.layer` | name | 490 | Make sure a layer exists (not made current), re-colour it, set its finish, its lineweight and its IFC classification. |
| `toCad.move` | items | 575 | Set where placed products sit, off the undo stack. |
| `toCad.remove` | ids | 614 | Take placed products out, one undo step. |
| `toCad.repaint` | ids, paletteId | 638 | Make painted regions another palette item, one undo step. |
| `toCad.spaces` | items | 666 | The drawings kept on the sheet as named windows onto it: bounds [x1, y1, x2, y2]. |
| `toCad.walls` | op | 720 | Reshape the room from the host's plan (hostWalls.ts). |
| `toCad.layers` | visible | 772 | Layers on or off by name. |
| `toCad.select` | edges, blocks | 795 | Select here what the host picked; host [{ key, ref }] shows those of its own schematic blocks picked. |
| `toCad.marks` | key, hash, items | 844 | Replace everything drawn under key with items; ignored when hash is already on the sheet. |
| `toCad.schematic` | key, hash, parts, placements, connections | 875 | The host's devices as BIM blocks with ports, not line work (hostSchematic.ts). |
| `toCad.schematicMove` | key, items | 1135 | Set where some of the host's schematic placements stand, without rebuilding them (hostSchematic.ts moveHostSchematic) — a host moving its blocks with  |
| `toCad.session` |  | 1174 | Ask for the whole drawing session; answered with toHost.session. |
| `toCad.handover` | token | 1196 | The host is opening this editor in a window of its own at #/drawing?host=…&resume&handover=<token>: offer the drawing to that window CAD to CAD (Broad |
| `toCad.open` |  | 1217 | Put a session on the sheet, replacing what is there (one undo step): the native session, or an IFC4X3 file (ifc), which wins when both come. |
| `toCad.floorplan` | file | 1252 | Open a floor plan the user picked in the host as a new drawing. |
| `toCad.dxf` |  | 1272 | Ask for the sheet as Download DXF writes it; answered with toHost.dxf (hostPick.ts). |
| `toCad.kicad` |  | 1288 | Ask for the sheet as File › Export KiCad writes it: a KiCad 9/10 project (the symbols by the KiCad Library Conventions, the BIM part in APK_ fields);  |
| `toCad.tool` | id | 1373 | Put a tool in the user's hand, as its toolbar button would (hostPick.ts); an id this editor does not have is ignored. |
| `toCad.editorReady` | editor, blockType | 1393 | A block editor in the CAD's iframe is up and listening; the CAD answers with toEditor.load. |
| `toCad.blockChanged` | block | 1417 | The user changed the block in the editor (not saved yet): the CAD may show it is dirty. |
| `toCad.blockSave` | block | 1440 | Store this block in the CAD drawing under meta.blockName (one undo step). |
| `toCad.editorClose` |  | 1469 | The editor asks the CAD to close it. |
| `toHost.ready` |  | 1488 | The CAD is up and listening. |
| `toHost.view` | zoom, panX, panY, rect, units | 1504 | The world→screen transform and where the canvas sits in this window. |
| `toHost.geometry` | fileName, units, walls, rooms, layers, patches, marks | 1560 | The visible sheet as walls, closed rooms and palette patches (sceneForHost), plus the marks hash on the sheet per key. |
| `toHost.mirror` | enabled, x, axes | 1770 | The Virtual Mirror: whether Symmetrical Mode is on and every axis x. |
| `toHost.selection` | edges, blocks | 1801 | Every change of selection here (selectionForHost); host [{ key, ref }] names the host's own schematic blocks picked (a Select press on one picks it). |
| `toHost.session` | session | 1868 | The answer to toCad.session. |
| `toHost.pick` | at, count, tool | 1899 | A click (count 1) or double-click (count 2) on the sheet, where it landed — so a host can hit-test the pins inside its own marks (hostPick.ts). |
| `toHost.dxf` | fileName, text | 1968 | The answer to toCad.dxf: the sheet as a DXF file's text. |
| `toHost.kicad` | name, files | 1992 | The answer to toCad.kicad: the project's files by name (<name>.kicad_sch, <name>.kicad_pro, sym-lib-table, one <Library>.kicad_sym per symbol library) |
| `toHost.bimDrop` | bim, ref, at | 2034 | A part dragged from the BIM library (application/x-apk-bim, apk.bim.library@1) and dropped on the sheet, handed to a host that said hello { bimDrops:  |
| `blockMeta` |  | 2084 | What travels with a block between the CAD and its editor. |
| `blockDoc` |  | 2109 | The block itself: the editor's own document, opaque to the transport. |
| `toEditor.load` | block, meta | 2113 | The CAD hands the editor the block to edit (the CAD block of that name, or a fresh stub). |
| `toEditor.request` |  | 2137 | The CAD's "Save into CAD": answer with toCad.blockSave of what is on screen now. |
| `toHost.library` | lens | 2153 | The user pressed 📚 Library or 📖 Catalog in a CAD whose host said hello { library: true } (ROAD-3603): the host opens, switches or closes ITS library — |
| `toHost.drawing` | name | 2176 | A fly capsule whose far end is on another drawing (a portal with to.drawing) was clicked (ROAD-3666): a host with pages opens that drawing — the Simul |

## `cad.like.audio/big-picture@2` (HTTP)

| Item | Value | Kept at |
|---|---|---|
| Route | GET and POST `/api/v2/big-picture` | `src/io/bigPicture/bigPictureApi.ts:67` |
| Schema word | `cad.like.audio/big-picture@2` | `src/io/bigPicture/bigPictureApi.ts:66` |
| Legacy read | GET `/api/v1/big-picture`, removed 2027-01-01 | `src/io/bigPicture/bigPictureApi.ts:69` |
| Lost update | stale `base` digest gives 409 | `src/io/bigPicture/bigPictureApi.ts:26` |
| Document key | `big-picture`, so GlobalIds stay stable | `src/io/bigPicture/bigPictureIfc.ts:26` |

| Definition | Required fields | Line | Description |
|---|---|---:|---|
| `step` |  | 8 | An ISO 10303-21 file, FILE_SCHEMA(('IFC4X3_ADD2')), at most 4 MB. |
| `read` | schema, ifc, digest, exists, saved_at | 12 |  |
| `write` | schema, ifc, base | 24 |  |
| `saved` | saved, digest, saved_at, placements, connectors, groups, bytes | 34 |  |
| `refused` | error | 47 |  |

`contract/big-picture@1/` (JSON) is read-only until its removal.

## BIM server routes used

| Route | Use | Kept at |
|---|---|---|
| GET `/api/bim/projects[/<id>?drawing=]` and socket | project devices | `src/shell/bimProjects.ts:9` |
| PUT, DELETE `/api/bim/projects/<id>/assignments/<instance>` | mark a device placed | `src/shell/bimProjects.ts:11` |
| PUT `/api/bim/projects/<id>/instances/<instance>/ports` | an occurrence's own ports | `src/shell/bimProjects.ts:14` |
| GET `/api/bim/parts/<id>` | refresh a placed block | `src/state/actions/refreshBimDefinitions.ts:45` |
| GET `/api/bim/parts/<maker>/<model>.ifc` | embed the part type | `src/io/ifc/partTypes.ts:177` |

## Browser storage

| Item | Value | Kept at |
|---|---|---|
| IndexedDB | `CadLikeAudioBrowserDB` version 1 | `src/io/browserStorage/SavedSession.ts:61` |
| Session key | `cad_like_audio_active_session` | `src/io/browserStorage/SavedSession.ts:64` |
| Recent files | `cad_like_audio_recent_files` | `src/io/recentFiles/RecentFileEntry.ts:12` |
| Blocks project | `cad.blocksProject` | `src/components/sidebar/blocks/BlocksPaletteSection.tsx:37` |
| Dock layout | `cad.dockLayout.v1` | `src/components/dock/dockLayout.ts:38` |
| Library sash | `cad.librarySash` | `src/components/conceptLibrary/BimLibraryTab.tsx:56` |
| Override: library URL | `cad.bimLibraryUrl` | `src/components/conceptLibrary/BimLibraryTab.tsx:61` |
| Override: BIM API | `cad.bimApi` | `src/shell/bimProjects.ts:52` |

## Other messages

| Item | Value | Kept at |
|---|---|---|
| SpaceMouse puck | `{apkos:'puck', action:'move', pan, zoom, consumers}` from the OS shell | `src/viewport/puck/puckFrame.ts:28` |
| Pop-out hand-over | BroadcastChannel `cad.like.audio/handover` | `src/shell/hostBridge/hostHandover.ts:31` |

## Files and standards

| File | Standard | Code |
|---|---|---|
| DXF out | AutoCAD R2000 (`AC1015`), handles and owners on every entity, `$INSUNITS` 4 (mm) | `src/io/exportDxf/` |
| DXF in | HEADER, LTYPE, LAYER, BLOCKS, ENTITIES | `src/io/importDxf/` |
| IFC in and out | ISO 16739-1:2024, IFC4X3_ADD2, ISO 10303-21 text; foreign files open through web-ifc | `src/io/ifc/` |
| IFC inside DXF | hidden `APK_IFC` layer, `apk-ifc-dxf/1` | `src/vendor/ifc/` |
| KiCad out | KiCad 9/10 schematic, symbol library and tables | `src/io/kicad/` |
| Session JSON | version 2 is millimetres | `src/io/browserStorage/SavedSession.ts` |

Vocabulary comes from the monorepo `contracts/ifc/connectors.json` and `signal-formats.json`, vendored in `src/vendor/ifc/`. Brand tokens are in `src/tokens/brand.json`.

## Build, gates and deploy

| Command or key | Meaning | Kept at |
|---|---|---|
| `npm run build` | `tsc`, `verify`, `gates`, Vite | `package.json:14` |
| `npm test` | vitest | `package.json:20` |
| `npm run example` | writes `Drawings/` | `package.json:19` |
| `.apk.deploy.ini` | site `cad.like.audio`, `local_dir = dist` | `.apk.deploy.ini:9` |
| Deploy env names | `FTP_SERVER`, `FTP_USERNAME`, `FTP_PASSWORD`, `FTP_SERVER_DIR`, mapped to `CAD_FTP_*` slots | `.apk.deploy.ini:17` |

## Additions: fragment overrides, library messages, script variables

| Contract | Detail | Kept at |
|---|---|---|
| `#…?bim=<url>` | BIM API base for writes; `localStorage cad.bimApi` wins; default `<origin>/api/bim` | `src/shell/bimProjects.ts:50-56` |
| `#…?bimLibrary=<url>` | library app address; `cad.bimLibraryUrl` wins; default `<origin>/library/` on https, else port 8160 | `src/components/conceptLibrary/BimLibraryTab.tsx:59-68` |
| GET `/api/bim/health` | asked (2.5 s limit) to see that the library is live; an `.html` address is a published copy and is not asked | `src/components/conceptLibrary/BimLibraryTab.tsx:71-81` |
| `apk.bim.library@1` | sends `{type: "lens", lens}`; receives `{type: "part", bim \| part, ref}` and `{type: "wide", on}` | `src/components/conceptLibrary/BimLibraryTab.tsx:145-160` |

### Script and test variables

| Variable | Use | Kept at |
|---|---|---|
| `PUPPETEER` | path of the puppeteer package for the headless scripts | `scripts/webifc-headless.mjs:29` |
| `CHROME` | browser for the headless scripts; default `/usr/bin/google-chrome` | `scripts/webifc-headless.mjs:48` |
| `PART` | part that the wire-gesture script places; default `meyer-sound/09-087-001-11` | `scripts/wire-gestures-headless.mjs:34` |
| `DEBUG_SHOTS` | keep screenshots and hint text of that script | `scripts/wire-gestures-headless.mjs:164-184` |
| `BIM_SRC` | `DATABASE.server.BIM/SRC` for the blocks-palette script | `scripts/blocks-palette-headless.mjs:34` |
| `CAD_IFC_OUT`, `KICAD_OUT` | tests write their IFC, DXF or KiCad output into this folder | `src/io/exportDxf/dxfIfc.test.ts:65`, `src/io/kicad/kicadSheet.test.ts:67` |
| `BIG_PICTURE_SAMPLES=write` | the contract test rewrites the samples | `src/io/bigPicture/bigPictureContract.test.ts:79` |

## Additions: audit

| Contract | Detail | Kept at |
|---|---|---|
| Who is the host | the parent window; else the opener when the fragment has `host=`. Messages need that source and the same origin | `src/shell/hostBridge/hostBridge.ts:207`, `src/shell/hostBridge/hostBridge.ts:317` |
| `hello` flags | `bimDrops: true` sends library drops to the host; `library: true` sends the 📚 and 📖 presses to the host | `src/shell/hostBridge/hostBridge.ts:233` |
| `toHost.kicad` fields | `name, files, zip` (base64), `placed, nets, skipped` | `src/shell/hostBridge/hostBridge.ts:304` |
| `floorplan` | a `File`: `.dxf`, `.ifc`, or an image to trace | `src/shell/hostBridge/hostBridge.ts:358` |
| `handover` | token `[A-Za-z0-9_-]{1,64}`; messages `{kind: 'want' \| 'session' \| 'taken', token, session?}`; receiver waits 4 s, sender offers 15 s; `userAuth` is removed | `src/shell/hostBridge/hostHandover.ts:31-40` |
| Big Picture write | POST `{schema, ifc, base}`; answer `{saved_at, digest, groups, placements}`; the page sends no more than 4 MB | `src/io/bigPicture/bigPictureApi.ts:142-163` |
| IndexedDB | object store `store`; keys `current_active_session`, `current_active_session_ifc`, prefix `recent_file_data_`; 8 recent files | `src/io/browserStorage/openDB.ts:16`, `src/io/browserStorage/SavedSession.ts:59-64`, `src/io/recentFiles/RecentFileEntry.ts:13-14` |
| Library frame URL | `mode=pick`, `lens` (when not `part`), `theme=dark`, `tokens=<JSON colours>`; pop-out window name `apk-bim-library` | `src/components/conceptLibrary/BimLibraryTab.tsx:84-92` |
| Project socket | `<library address>/ws`; a message `{type: 'projects'}` causes a new read | `src/shell/bimProjects.ts:59`, `src/components/sidebar/blocks/BlocksPaletteSection.tsx:81` |
| Library search | GET `<bim api>/search?per=40&physical=1&q=` | `src/components/sidebar/blocks/BlocksPaletteSection.tsx:121` |
| Project import | PUT `<bim api>/projects/<id>` `{name, source, csv}` or `{name, source, devices}`; files `.csv`, `.json` | `src/shell/bimProjects.ts:115-124` |
| Picker script | `/APK%3AOS/system/bim/library/picker.js`, then the `apk.audio` copy; sets `window.APKLibrary` | `src/shell/apkLibrary.ts:15` |
| Puck consumers | `consumers.cad` or `consumers.schematic` set to `false` ignores the move | `src/viewport/puck/puckFrame.ts:28` |
| Build | dev port 5173; `base: './'`; defines `__BUILD_STAMP__`, `__REPO_URL__` | `vite.config.ts` |

## Audit coverage

This repository has about 780 first-party source files. They were NOT all read. This audit is partial for this repository.

Read (comment lines left out, long lines cut): `src/shell/entrance.ts`, `src/shell/bimProjects.ts`, `src/shell/softapp.ts`, `src/shell/apkLibrary.ts`, `src/shell/hostBridge/hostBridge.ts`, `blockHost.ts`, `hostHandover.ts`, `hostDrag.ts`, `src/viewport/puck/puckFrame.ts`, `src/io/bigPicture/bigPictureApi.ts`, `src/io/browserStorage/SavedSession.ts`, `openDB.ts`, `src/io/recentFiles/RecentFileEntry.ts`, `vite.config.ts`, `package.json`, `display.json`, `.apk.deploy.ini`, `index.html`.
Read in part: `src/io/ifc/partTypes.ts`, `src/components/conceptLibrary/BimLibraryTab.tsx` (lines 50-200), `src/components/sidebar/blocks/BlocksPaletteSection.tsx` (lines 70-135), `contract/host@1/host.schema.json` (message names and property names).
Searched only, not read: all other files under `src/` (for storage, fetch, message, drag type, file type and `APK_` names). The IFC, DXF and KiCad file content is not checked field by field.
Not read: the other files of `src/components/`, `src/connectors/`, `src/core/`, `src/flow/`, `src/geometry/`, `src/image/`, `src/io/`, `src/model/`, `src/render/`, `src/shell/hostBridge/`, `src/state/`, `src/tools/`, `src/tokens/`, `src/vendor/`, `src/viewport/`; `scripts/`; `test/`; `contract/big-picture@*` and `contract/validate.mjs`; `tsconfig.json`; `README.md`; `public/`, `dist/`, `reference/`, `Drawings/`.
