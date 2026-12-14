<p align="center">
  <img src="assets/images/button-logo-a-long.png" alt="Button" width="300" />
</p>

<p align="center">
A cross-platform (Linux, macOS, and Windows) quick-reference GUI for personal keyboard shortcuts.
</p>

<p align="center">
  <img src="assets/images/button-ui.png" alt="Button UI" width="900" />
</p>

--- 

## Installation

### Linux

Download the latest `linux-amd64.tar.gz` from the [Releases](https://github.com/stankovictab/button/releases) page.\
Extract the binary and run the executable.

> **Note:** AUR support is planned for the future.

#### Linux background mode

Button keeps a single app process alive per user session. Enable **Close to tray** in Settings to hide the window instead of exiting, so it can be shown again from the status bar icon or from the command line. This preference is off by default. If the tray cannot start, closing the window exits Button.

The Linux binary accepts a small control surface:

```bash
button
button --app Tempest
button --toggle
button --quit
```

- `button` starts Button, or focuses the existing window if Button is already running.
- `button --app Tempest` opens the installed Tempest shortcut sheet. Use any installed app name, quoting names that contain spaces. An open editor keeps its changes until you finish or cancel.
- `button --toggle` shows or hides the existing window. If Button is not running, it starts Button and shows the window.
- `button --quit` asks the running Button process to exit cleanly. If Button is not running, it exits successfully. If communication with the running instance fails, it reports an error and exits with a nonzero status.

On KDE Plasma, the status bar icon can show or hide Button and can quit the background process. Settings are visible on all platforms; unsupported options are disabled and labeled. **Close to tray** and **Run Button on login** currently support Linux only. The Settings button in Button includes **Run Button on login**, which creates or removes the current user's `~/.config/autostart/button.desktop` file.

To bind a KDE global shortcut such as `Meta+B`:

1. Open KDE **System Settings**.
2. Go to **Keyboard > Shortcuts**. 
3. Add a command shortcut.
4. Set the command to `button --toggle` if Button is installed on your `PATH`, or `/absolute/path/to/button --toggle`.
5. Bind it to `Meta+B`.

Native global hotkey registration is intentionally not implemented yet because Wayland shortcuts are mediated by the compositor or portals.

### macOS

Download the latest `macos-arm64.zip` from the [Releases](https://github.com/stankovictab/button/releases) page.\
After extracting `Button.app`, run `xattr -cr ~/Downloads/Button.app`,\
or allow it in **System Settings** so macOS removes the quarantine flag.

> **Note:** Button is still not signed, so macOS will not allow it to run unless you disable Gatekeeper.

### Windows

Download the latest `windows-amd64.zip` from the [Releases](https://github.com/stankovictab/button/releases) page.\
Extract the archive and run `button.exe`.

## Config

App shortcuts are defined as YAML files in the config directory:
- **Linux / macOS:** `~/.config/button/apps/`
- **Windows:** `%LOCALAPPDATA%\button\apps\`

See [this example](examples/template.yaml) for an app configuration.

### YAML fields

| Field | Description |
| --- | --- |
| `app` | Display name shown in the app list. **Required.** |
| `icon` | Lowercase icon key used to look up the app icon in `frontend/src/lib/icons/iconMap.ts`. |
| `tags` | Optional list of category tags (e.g. `[Communication, Productivity]`). Shown as pills in the detail view. |
| `default` | Set to `true` for apps imported from the built-in registry. Automatically removed when the app is edited. |
| `groups` | Array of shortcut groups. Each group contains a `category` and `shortcuts`. |
| `category` | Group name shown in the app detail panel. |
| `shortcuts` | Array of shortcut entries inside a group. |
| `desc` | Shortcut description shown next to the key binds. |
| `keys` | Default binds for the shortcut. A single bind: `[Ctrl, K]`. <br>Multiple alternatives (array of arrays): `[[Ctrl, K], [Ctrl, Shift, K]]` <br>or in block style (each alternative on its own `- [...]` line). |
| `linux` | Linux/Windows-specific binds that override `keys` on Linux and Windows. <br>Accepts the same single or multi-alternative format as `keys`. |
| `macos` | macOS-specific binds that override `keys` on macOS. <br>Accepts the same single or multi-alternative format as `keys`. |

> **Note:** The config directory `~/.config/button/apps/` is created automatically on first launch. Drop `.yaml` or `.yml` files there to populate the app. Changes are picked up live without needing a restart.

### Adding built-in registry apps

To add a new app to the built-in registry that ships with Button:

1. Add a new YAML file in `registry/` and use `registry/slack.yaml` as the reference shape.
2. Set `app`, `icon`, `tags`, and `default: true`.
3. Add shortcut groups under `groups`, using `keys` for the Linux/Windows default bind and `macos` when macOS differs.
4. For macOS-only apps, for example, it's fine to define only `macos`. 
5. Only add real keyboard shortcuts. Do not include shell commands, aliases, menu paths, or other non-shortcut actions.
6. If the app has a logo, add its `icon` key to `frontend/src/lib/icons/iconMap.ts`. If you skip this for now, Button falls back to the app's initial automatically.

You can use either:
- a Simple Icons import in `frontend/src/lib/icons/iconMap.ts`, or
- a custom SVG under `frontend/src/lib/icons/custom/` imported as `?raw`.

---

## CI/CD

- PRs targeting `main` run validation only: <br>bindings generation, frontend checks/build, `go build ./...`, and a Linux `wails build` smoke test.
- Releases are created manually from `main` with the GitHub Actions `Release` workflow.
- The release version comes from `wails.json` `info.productVersion`.
- Re-running the release workflow for the same version replaces the existing GitHub Release/tag <br>and publishes fresh artifacts from the current `main` commit.

### Release Flow

1. Open a PR and iterate until the branch works locally.
2. Merge to `main`.
3. Update `wails.json` `info.productVersion` on `main` whenever you want the next shipped version to change.
4. Run the `Release` workflow from `main`.
5. Download the generated Linux/macOS/Windows artifacts from the resulting GitHub Release.

---

## Development

### Prerequisites

- [Go](https://go.dev/) 1.25+
- [Wails v2](https://wails.io/docs/gettingstarted/installation) (`go install github.com/wailsapp/wails/v2/cmd/wails@latest`)
- [Node.js](https://nodejs.org/) (for the frontend)

### Build Types

There are three distinct build targets in this project, each serving a different purpose:

#### 1. Go only — `go build ./...`

Compiles the Go source code only. Does **not** produce a runnable application — the frontend is not included. Useful for quickly checking that Go code compiles without errors (e.g. after editing backend logic).

```bash
go build ./...
```

#### 2. Frontend only — `npm run build`

Compiles the Svelte/TypeScript frontend via Vite into `frontend/dist/`. Does **not** produce a runnable application — the Go binary is not included. Useful for checking frontend compilation errors in isolation.

```bash
wails generate module
cd frontend
npm install
npm run build
```

> **Note:** On a fresh clone, run `wails generate module` first so `frontend/wailsjs/` exists before frontend-only checks/builds.

#### 3. Full app — `wails build`

Compiles everything into a single self-contained binary: builds the frontend, embeds it into the Go binary, and outputs the result to `build/bin/`. This is the distributable artifact.

```bash
wails build
# Or, if you have webkit2gtk-4.1 installed instead :
wails build -tags webkit2_41
# Output: build/bin/button (Linux), build/bin/button.app (macOS), or build/bin/button.exe (Windows)
```

### Running

Run the app in dev mode with hot-reload:

```bash
wails dev
# Or, if you have webkit2gtk-4.1 installed instead :
wails dev -tags webkit2_41
```

This starts:
- A Vite watcher for the frontend (changes to `.svelte`/`.ts`/`.css` files reflect immediately via HMR)
- A Go recompiler (changes to `.go` files trigger an automatic rebuild and restart)
