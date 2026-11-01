# The BSH Desktop App

**BSH (BOS Harness)** is the native desktop application built on the BOS runtime. One binary, no
Electron: the window is drawn by GPUI, the terminal is Ghostty's own renderer, and every action
goes through the same crates the Python and JavaScript bindings use.

---

## Build and run

```bash
git clone https://github.com/open1s/bos && cd bos
cargo build -p bsh                 # debug
./target/debug/bsh

cargo build --release -p bsh       # release
./target/release/bsh

./crates/bsh/make-dev-app.sh       # macOS: target/debug/BSH.app with a Dock icon
```

**Requirements**

- Rust **1.97+**
- Zig **0.16** on `PATH` (or `ZIG=/path/to/zig`) — the terminal pane builds a vendored Ghostty.
  Without it the build stops with *"Your Zig version … does not meet the required build version"*.
- Linux: GTK3, WebKitGTK 4.1, Wayland and X11 headers; see the CI install list in
  [`.github/workflows/rust.yml`](https://github.com/open1s/bos/blob/main/.github/workflows/rust.yml).

---

## Command line

```text
bsh [--settings[=SECTION]] [--browser=URL]
bsh ext <command> [options]
```

| Flag | Meaning |
|---|---|
| `--settings` | Open the settings dialog at launch |
| `--settings=SECTION` | Deep-link a pane: `account`, `vault`, `general`, `models`, `plugins`, `agent-presets`, or a hosted view such as `shell`, `agent-loop`, `tools`, `mcp`, `workspaces`, `context`, `automation` |
| `--browser=URL` | Open the Browser pane on a page |
| `ext …` | The extension developer CLI — see [Extensions](Extensions) |

---

## What is in the window

| Surface | What it does |
|---|---|
| **Workspaces** | A workspace is a directory and a boundary. Sessions are stored, searched, pinned, archived, forked and restored on launch |
| **Conversation** | Streaming turns, a turn rail for jumping back, a to-do panel fed by the agent's plan store, a queue for messages typed mid-turn, subagent runs listed while they stream |
| **Terminal** | Ghostty's Metal surface, with each submitted line checked by the terminal policy before the shell sees it |
| **Browser** | A WebView pane (WKWebView on macOS, WebKitGTK on Linux) |
| **Files** | File tree, tabs, diffs, and tree-sitter grammars for the languages people actually open |
| **Jobs & automation** | Background jobs with their live output; scheduled tasks that fire into a session on a cadence |
| **Settings** | Account, vault, general, models, plugins, agent presets |
| **Extensions** | Installed packages, their capabilities and rendered panels — see [Extensions](Extensions) |

**Two languages:** the whole UI is translated (English and Simplified Chinese), and the language
follows the system locale.

---

## Models and keys

- **Settings → Models** adds a provider: name, base URL, model, API key.
- Values that must not sit in plain text go into the **vault** (`~/.bos/bsh/.vault.bin`), sealed
  with Argon2id + XChaCha20-Poly1305. There is no plaintext fallback.
- Settings live in `~/.bos/bsh/settings.toml`; per-workspace settings in
  `<workspace>/.bsh/settings/settings.toml`.

Configuration reference: [Configuration](Configuration).

---

## Extend it

A package can add a tool, a command, a panel, a prompt, a context, a skill, a theme, an icon, a
language service, an agent role, a workflow, storage, events, or an observation hook — and it can
run as declarative JSON, a child process, a WASM component, an Extism plugin, an MCP server, or
built-in Rust.

Start reading at **[Extensions](Extensions)**, or go straight to a working example:

```bash
./target/release/bsh ext validate examples/extensions/hello
./target/release/bsh ext mock examples/extensions/hello echo '{"text":"hi"}'
./target/release/bsh ext install examples/extensions/hello
```

---

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `Your Zig version … does not meet the required build version` | Put Zig 0.16 on `PATH`, or set `ZIG=/path/to/zig-0.16` |
| The window opens but a model is missing | Add a provider in **Settings → Models**; the composer shows the refusal rather than guessing |
| `bsh ext` says a package is refused | `bsh ext doctor` lists hash drift, dependency and policy gaps; `bsh ext logs <id>` shows each decision |
| A terminal command is refused before it runs | The terminal policy gated it; the refusal names the rule — see [Terminal policy](https://github.com/open1s/bos/blob/main/docs/bsh-terminal-policy.md) |
| Screenshots or automation cannot find the window | GPUI exposes little to the accessibility tree; deep-link a pane with `--settings=SECTION` instead of clicking |

More: [FAQ](FAQ) · [Diagnostics](https://github.com/open1s/bos/blob/main/docs/diagnostics.md).
