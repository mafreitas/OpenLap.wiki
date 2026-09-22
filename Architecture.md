# Architecture

OpenLap is a **PyWebView desktop app**: Python backend, vanilla JS + HTML
Canvas frontend. There is no web server and no build step — pywebview loads
`frontend/index.html` directly.

## Frontend ↔ backend

Three channels:

1. **JS → Python (RPC).** `await window.pywebview.api.method_name(args)`.
   Every public method on `WebviewAPI` is callable; return values must be
   JSON-serialisable.
2. **Python → JS (push).** `WebviewAPI._push(event_type, **payload)` fires a
   `CustomEvent('openlap')` that JS listens for.
3. **Video playback.** A local HTTP server on a random port serves local files
   with range support; JS builds URLs from `get_video_server_port()`.

## Dual rendering stacks

Every gauge exists twice — `frontend/js/gauges/*.js` for the live preview and
`styles/*.py` for export. Both must change together. See
[Domain Notes](Domain-Notes).

## Python style plugins

Each `.py` in `styles/` exports `STYLE_NAME`, `ELEMENT_TYPE` (`"gauge"` or
`"map"`), and `render(data, w, h) -> np.ndarray` returning RGBA `(h, w, 4)`.
`style_registry.py` discovers them at runtime.

## Data model

All loaders — racebox, aim, gpx, motec, unipro, vbox — return the same
`Session` / `Lap` / `DataPoint` types. **Never add source-specific fields to
`DataPoint`.**

`session_scanner.py` drives scanning across configured folders and maintains
the scan cache.

## Auto-sync

`auto_sync.py` cross-correlates a video motion signal against telemetry G-force
magnitude to find the offset. Runs as a background thread after each scan,
opt-in. Auto results never overwrite a user-confirmed offset.

## Export

`export_runner.py` → `video_renderer.render_lap()` → a multiprocessing pool of
`overlay_worker.py` workers, one frame each. Workers call
`style_registry.render_style()`.

## Config

`AppConfig` persisted to the user config directory. Sync offsets are stored in
three parallel fields: the offset itself, its source (`user` or `auto`), and a
list of paths where auto-sync was attempted but not confident enough to write.
