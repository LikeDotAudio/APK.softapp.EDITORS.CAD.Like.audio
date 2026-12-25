# Character of CAD.Like.audio

The quotes are lines from this repository.

## It tells the story of its own bugs

### Two tiles, one page

> (07b · Drawing) both name this application. They were the SAME PAGE: two tiles on the desktop, two windows, one identical document — 229 nodes, 546 characters, `CAD.LIKE.AUDIO — Draw Your Shape` in both — and neither tile said the other opened the same thing.
>
> `src/shell/entrance.ts:7`

### A build that dirtied the tree

> It used to be the wall clock, `YYYYMMDD.HH.MM` at compile time, and `dist/` is TRACKED here (.gitignore says why: APK:OS iframes it, so it has to be in the checkout). So the stamp changed the bundle's bytes on every build, which changed its content hash, which changed its FILENAME -- the old `check.sh kad` lane left three tracked files dirty on every single run, and no two machines ever produced the same output.
>
> `vite.config.ts:13`

### A fragment that opened eight windows

> `OS.webAppEntry` both split the spec at the first `?` or `#` and encode only the path in front of it. Encoding the whole string is what once turned one application into eight windows that all opened on tab one.
>
> `src/shell/entrance.ts:20`

## It protects the drawing

### Refusal is the feature

> can have it open. `digest` is what the client read; the server refuses a save that does not quote the digest currently on disk, with a 409 and the real one. Losing somebody's drawing is not recoverable with a keypress the way a re-saved tape program is, so the refusal is the feature.
>
> `src/io/bigPicture/bigPictureApi.ts:25`

### Soft failure

> WHY EVERY FAILURE IS SOFT. This app is also served from apk.audio, where there is no `server.py` at all — the fetch 404s or never connects. That is a sheet with no file behind it, not a broken editor: the browser session in IndexedDB is still the working copy, and the Big Picture panel says the file is unreachable rather than the window failing to open.
>
> `src/io/bigPicture/bigPictureApi.ts:30`

### It cuts the reply to what it can check

> `maxItems`, `minimum`, `anyOf` and local `$ref`s (`#/$defs/<name>`). A keyword it does not know is an error, so a schema can never quietly ask for more than is being checked.
>
> `contract/validate.mjs:9`

## Odd choices and why

- The build stamp is a hash of the sources, not the time, because `dist/` is tracked.
- The puck moves the sheet, but `orbit` is ignored: the drawing is flat.
- A mirrored pair is written as two placements and a symmetry link, never a negative scale.
- A circle that nobody cut leaves the editor as one `CIRCLE`.
- The hint text teaches the tool: "Big Picture: place a Flow block, then wire port to port".
- The maintainer's words are kept next to the code, for example the Q-LAN badge requests in `src/connectors`.
