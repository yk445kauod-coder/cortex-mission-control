# HELIOS // Cortex Mission Control

> **The first complete application built with Cortex.**  
> To our knowledge, this is the first full application — not a snippet or a demo page — written end to end in [Cortex](https://github.com/yk445kauod-coder/cortex).

HELIOS is a local-first mission-control simulator for a six-person Mars habitat. It is a real application: a simulation loop, persistent state, crew health and morale, resource budgets, random events, task management, alerts, hash routing, telemetry charts and a manual command bus.

No JavaScript application code. No framework. No backend. The interface and the machine are both Cortex source, compiled to WebAssembly with `cortex build --emit web`.

![HELIOS mission control](docs/screenshot.png)

## What it does

You are the flight director for Ares Basin Habitat 07.

- Advance a sol and watch oxygen, water, power and food move.
- Respond to dust fronts, scrubber stress, water recoveries and greenhouse harvests.
- Keep six crew members healthy and motivated.
- Complete work orders to raise morale.
- Run manual overrides: scrub CO2, reclaim water, track solar, harvest, rest.
- Read the event log and the 14-sol telemetry trend.
- Close the tab and come back: the mission is persisted in `localStorage`.

## Why this is a real application

| Layer | Implementation |
| --- | --- |
| Simulation | `logic.cortex`: resource drain, deterministic events, crew strain, task effects |
| State | JSON serialized through `json_stringify` / `json_parse` into `localStorage` |
| UI | `main.cortex`: HTML, CSS, SVG charts and route views |
| Routing | `web_route()` + `__route__(path)` with five views |
| Events | `data-cortex-on` handlers calling Cortex functions |
| Charts | SVG polylines generated in Cortex |
| Tests | `tests/logic_test.cortex` run by `cortex test` |
| Runtime | Cortex 4.2.7, bytecode format 6, web target |

The only JavaScript is the Cortex runtime's event bridge and WASM loader, which ship with the compiler. This repository contains no application JavaScript.

## Run it

Install a Cortex toolchain (4.2.7 or newer):

```bash
curl -fsSL https://raw.githubusercontent.com/yk445kauod-coder/cortex/main/scripts/install.sh -o /tmp/cortex-install.sh
bash /tmp/cortex-install.sh --prefix "$HOME/.local" --no-add-to-path
export PATH="$HOME/.local/bin:$PATH"
cortex version
```

From this repository:

```bash
cortex test .
cortex build main.cortex --emit web --output dist/web
python3 -m http.server -d dist/web 8080
```

Open <http://localhost:8080>.

### Live demo

GitHub Pages deploys the web target from `.github/workflows/pages.yml`:

**https://yk445kauod-coder.github.io/cortex-mission-control/**

## Controls

| Control | Effect |
| --- | --- |
| **Advance sol** | One day of consumption, solar input and a deterministic event |
| **Scrub CO2** | Oxygen +7, power -4 |
| **Reclaim water** | Water +8, power -3 |
| **Track solar** | Power +10 |
| **Harvest** | Food +7, water -2 |
| **Rest cycle** | Crew health +3, morale +5 |
| **Mark done** | Completes a work order and raises crew morale |
| **Reset** | Returns to Sol 1 |

## Architecture

```text
main.cortex      UI, routes, event handlers, persistence, SVG output
logic.cortex     pure simulation: state, resources, crew, events, alerts
tests/           Cortex test files (no web_* calls)
web.toml         page metadata for the web target
dist/web/        generated index.html + cortex.wasm + app.cortexc
```

`main.cortex` starts with `use logic`; the compiler expands the module before producing the web artifact. `logic.cortex` stays pure so `cortex test` can exercise it without a browser.

## Design notes

- The simulation is deterministic inside each sol: the same sol produces the same event roll. This keeps the app debuggable and testable; the crew and reserve state still diverge because player actions change the stored state.
- The UI is generated as strings. There is no virtual DOM and no client framework; `web_render` replaces the mount point.
- Charts are plain SVG strings built by `sparkline` in `logic.cortex`.
- All user-visible strings that can contain dynamic text pass through `html_escape`.
- State is versionless on purpose: a malformed or old value falls back to a fresh mission rather than crashing the page.

## Limits

- State is local to the browser profile; there is no account or server sync.
- The simulation is a game, not a validated life-support model.
- The web target is client-rendered, so crawlers see the shell.
- No asset pipeline: the visual design is CSS and generated SVG.

## License

MIT. See [LICENSE](LICENSE).

---

Built with [Cortex](https://github.com/yk445kauod-coder/cortex) — a language where the VM, the web target and the application share one source.
