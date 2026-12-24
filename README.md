# Nile Desktop

**A desktop shell for Alpine Linux, written in Cortex.**

![Nile Desktop](docs/screenshot.png)

Nile is a complete desktop surface: panel, dock, application launcher, four workspaces, a window manager, settings and eight small apps. The shell, the state machine and every window are Cortex source.

There is no application JavaScript, no framework and no backend. The UI is rendered from Cortex strings; state is serialized with `json_stringify` and stored in `localStorage`.

> **Scope:** this is the Cortex **desktop shell** (phase 1). It runs as a full-surface web target and is designed to sit on top of `labwc` or `sway` on Alpine. The native Wayland layer-shell panel, session daemon and ISO are phase 2. Nile is not a compositor.

## What is inside

- Top panel: app menu, Files, Terminal, four workspaces, network/volume/battery indicators, notification center, user avatar
- Bottom dock with running-app indicators
- Application launcher with app grid
- Window manager: focus, minimize, maximize, close, snap left/right/center, workspace assignment
- Persistent state: theme, wallpaper, accent, open windows, buffer, terminal history and display name
- Eight apps:
  - Welcome
  - Files
  - Terminal (`help`, `ls`, `cat`, `open`, `theme`, `neofetch`, `whoami`, `clear`)
  - Text Editor
  - Settings
  - System Monitor
  - Notes
  - About Nile
- Four wallpapers, light/dark themes, four accents
- Login surface and reset flow

## Run it

```bash
cortex test .
cortex build main.cortex --emit web --output dist/web
python3 -m http.server -d dist/web 8080
```

Open <http://localhost:8080>.

## State

The whole desktop is one JSON state record under `nile_state_v2`:

```text
session, user, theme, accent, wallpaper, workspace, z,
launcher, notices, settings_tab, file, editor, monitor_tick,
apps { home, files, terminal, editor, settings, monitor, notes, about },
terminal [ { cmd, out } ], notifications [ { title, body, kind } ]
```

Every click is a Cortex handler that loads the record, mutates it, saves it and re-renders the surface.

## Test

```bash
cortex test .
```

The test suite covers initial state, open/focus/minimize/maximize/snap, workspace filtering, terminal commands, theme/wallpaper/accent changes, notifications and state version migration.

## Layout

```text
main.cortex       shell, panel, dock, windows, apps, handlers
logic.cortex      pure state model and terminal
tests/            pure Cortex tests
web.toml          browser metadata
packaging/        Alpine packaging notes
docs/             screenshot
```

## Alpine packaging notes

Alpine uses musl. A native Cortex binary needs either a musl build of Cortex or the `gcompat` compatibility package. The web surface itself is portable and can be hosted locally.

The phase-2 session is planned as:

1. `labwc` or `sway` for window management and layer-shell.
2. A native Nile panel built with Cortex and a layer-shell host.
3. A small session daemon for apps, settings and login.
4. `APKBUILD`, OpenRC session and a minimal Alpine ISO.

See [`packaging/README.md`](packaging/README.md).

## License

MIT. See [LICENSE](LICENSE).

---

Built with [Cortex](https://github.com/yk445kauod-coder/cortex) 4.2.7. No JavaScript application code.
