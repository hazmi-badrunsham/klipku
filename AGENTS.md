# Agent Guide

## Project overview

Klipku is an Electron desktop app. `electron/` contains the main process and narrow IPC preload bridge, `ui/` is vanilla HTML/CSS/JavaScript, and `backend/` is a local FastAPI service with the video-processing pipeline. The backend and tools are bundled under `engine/` for releases.

## Run and build

Windows PowerShell:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\scripts\fetch-engine.ps1
npm.cmd ci
npm.cmd start
npm.cmd run dist
```

`fetch-engine.ps1` downloads a large bundle and removes/recreates `engine/`; run it only when you intend to regenerate that folder. macOS setup and build commands are documented in the developer section of `README.md`. There is no root `npm test` script.

## Tests and validation

- Backend unit tests: from `backend/`, run `python -m pytest test_audit_stability.py -v` (requires `pytest`).
- For integration and packaging checks, follow `.github/workflows/build.yml`; it is the source of truth for CI commands.
- For UI or pipeline changes, run the app with `npm.cmd start` after preparing `engine/`, then verify the affected flow.

## Code style

- Make focused changes and follow nearby conventions. Python uses four-space indentation and snake_case; renderer code is plain JavaScript with no framework.
- Keep existing UI language and localization patterns unless the task asks to change them.
- Add or update focused tests for behavior changes. Do not add dependencies without need.

## Security

- Preserve Electron's `contextIsolation: true` and `nodeIntegration: false`; expose only required operations through `electron/preload.js`.
- Keep the backend bound to `127.0.0.1` with its per-run random port and token. Do not expose it on external interfaces or log tokens/API keys.
- Store provider keys through the existing keyring helper; never hardcode secrets.
