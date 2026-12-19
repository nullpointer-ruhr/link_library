# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

Link Library is a single, dependency-free HTML file (`bookmarks.html`) for managing bookmarks. No build, no server, no tests, no linter. Open `bookmarks.html` directly in a browser (it's often in a synced cloud folder next to `bookmarks.json`; no cloud APIs are used). It must work in Chrome, Edge and Firefox, and must stay a single file with no libraries.

The app has two save modes, chosen by `FSA = 'showOpenFilePicker' in window`:
- **FSA (Chrome/Edge):** writes straight to the connected `bookmarks.json` through the File System Access API.
- **Non-FSA (Firefox):** `#file` loads a JSON file through the hidden `#dfile` input. Data lives in localStorage, and `persist()` only marks it `dirty`. `#dl` downloads `bookmarks.json` (name from `localStorage['linklib-name']`) and clears the flag. The IndexedDB file handle is never used in this mode.

The page is hosted on GitHub Pages (https://nullpointer-ruhr.github.io/link_library/bookmarks.html), served from the `main` branch root. A push to `main` deploys it.

The UI and README are in German. The app is bilingual (DE/EN).

## Code style

The whole app (CSS, markup, JS) lives in about 19 very long, minified-style lines. Keep that compact style when editing: short identifiers, `$()` as the `querySelector` helper, template-string rendering via `innerHTML`, no frameworks or external files. Edit with precise string replacements. Line-based diffs are not useful here.

## Architecture (all in `bookmarks.html`)

- **i18n**: dictionary `D = {de:{...}, en:{...}}` with lookup `T(key, ...args)`. Values can be functions (e.g. `count`, `saved`). Element text is not in the markup: `text()` sets it from an `[elementId, key]` table. So a new labeled element needs an entry in that table plus keys in **both** languages.
- **State**: globals `data` (array of live bookmarks), `gone` (tombstones `{id: deletedAt}`), `fh` (file handle), `stamp` (file `lastModified` at last read/write), `dirty` (local changes not yet in the file), `reconnect`, `fc`/`ft` (active category/tag filter), `closed` (collapsed groups), `editId`.
- **Bookmark shape**: `{id, title, url, cat, tags[], note, added, mod, used}`. `id` comes from `uid()`. `added`, `mod` (last edit) and `used` are epoch ms timestamps. Tags are lowercased and deduped. Every edit must set `mod`, and every delete must write `gone[id]`, or other machines will undo the change.
- **File format**: `{version:2, links:[...], deleted:{id:ts}}`, read through `unpack()` (which also accepts the legacy plain array) and written by `dump()`.
- **Multi-machine sync** (the same `bookmarks.json` in a synced cloud folder, opened by several browsers): `merge()` combines a file with local state. Per id, the higher `mod||added` wins, `used` takes the max, and a tombstone removes a link unless the link was edited after the deletion. `persist()` queues `write()` on the `busy` promise chain. Before writing, `write()` re-reads the file and merges if `lastModified !== stamp`. `read()` replaces local data when clean and merges when `dirty` (e.g. edits made while `reconnect` was pending). `sync()` re-reads on focus, `visibilitychange` and every 30 s.
- **Persistence (three layers)**:
  1. The user's `bookmarks.json` on disk, written via the file handle in `persist()`.
  2. The file handle itself, stored in IndexedDB (`linklib` DB, `kv` store, key `file`) through `idb`/`loadH`/`saveH`, so the app can reconnect on reload. If permission has lapsed, `reconnect=true` and the file button turns into "reconnect".
  3. `localStorage['linklib-cache']` (`data`) and `['linklib-gone']` (`gone`), written by `cache()` on every `persist()` and loaded first at startup. `['linklib-dirty']` holds the dirty flag.
  In non-FSA mode, only layer 3 applies (see above). UI preferences are in `localStorage`: `llLang`, `llTheme`, `llSort`, `llGroup`.
- **Mutation flow**: change `data`, then call `persist()`, then `render()`. `render()` rebuilds the item list from `results()` (filter + weighted search scoring + sort modes `rel/used/added/az/za/cat/domain`) and rebuilds the sidebar chips.
- **Quick capture**: a bookmarklet (`#bml`) copies `LINKLIB\n<title>\n<url>` to the clipboard. `parse()` recognises that format both on the paste button and on a global `paste` event, then opens the add dialog.
- **Import**: accepts `.json` (an array of bookmarks) or a Netscape/Edge favorites HTML export. The HTML is walked recursively through `DL/DT/H3`. The first folder becomes `cat` and deeper folders become tags, with root folders such as "Favoritenleiste"/"Favorites bar" dropped. Duplicates are skipped by normalized URL (trailing slash ignored).
- **Reset**: always downloads a JSON backup first, and the user must type `RESET` to confirm.
- **Themes**: CSS variables on `[data-theme=...]`. The swatch colors in the JS `themes` map must stay in sync with the CSS.

## Data privacy

Personal data must never be committed (see `.gitignore`): `bookmarks.json`, `favorites_*.html`, `bookmarks-v*.zip`. Don't add real bookmark data to the repo.
