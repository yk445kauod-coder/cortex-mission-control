# Nile on Alpine

Nile is currently a Cortex web surface. The shell is portable; Alpine packaging is split into two stages.

## Phase 1 — shell package

- Build the web surface with `cortex build main.cortex --emit web`.
- Install `index.html`, `cortex.wasm` and `app.cortexc` under `/usr/share/nile/`.
- Serve that directory on loopback and open it in a WebKitGTK/kiosk browser.
- Add a `.desktop` entry and an OpenRC user service.

## Phase 2 — native session

- `labwc` or `sway` provides the compositor and layer-shell.
- A native Nile panel is hosted in a small layer-shell process and talks to the same Cortex state/daemon.
- A session daemon owns settings, app launch and login.
- Package as `nile-desktop` with `APKBUILD`, then build a minimal Alpine ISO.

## musl note

Cortex release binaries are currently glibc builds. On Alpine, either compile Cortex for `x86_64-unknown-linux-musl` or install `gcompat` for the runtime. The Cortex WASM surface does not depend on glibc.
