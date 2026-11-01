# Extensions

BSH's extension platform lets a package add behaviour to the app — a tool the agent can call, a
command, a panel, a prompt, a context, a skill, a theme, a language service, an agent role, a
workflow, storage, events, or an observation hook — without forking the app and without depending
on GPUI.

One manifest, one package store, one capability policy, one audit log; **six ways to run the code**.

**Normative contract:** [Extension Standard 1.0](https://github.com/open1s/bos/blob/main/docs/bsh-extension-standard.md) ·
**walkthrough:** [dev guide](https://github.com/open1s/bos/blob/main/docs/bsh-extension-dev-guide.md) ·
**book:** [BSH by Example](https://github.com/open1s/bos/blob/main/docs/BOS-BSH-Textbook.md) ·
**WIT:** [`crates/bsh/wit/extension.wit`](https://github.com/open1s/bos/blob/main/crates/bsh/wit/extension.wit)

---

## The shape of a package

```text
hello/
├── extension.toml        # id, version, runtime, capabilities, contributions
├── tools/echo.json       # a declarative tool
├── panels/…              # optional declarative UI
└── assets/…              # optional
```

- **Hashed:** the package is content-addressed, so a byte change is a new identity and the hash
  covers the package rather than the checkout.
- **Installed into a store:** stage → hash → install → resolve dependencies (with a lockfile) →
  run the lifecycle state machine.
- **Authorized per call:** declared capabilities are a *request*; the policy decides, with a
  scope, at activation and on every call — and writes the decision to `audit.jsonl`.
- **Isolated:** each runtime has its own boundary (a process group with rlimits, a WASM sandbox,
  a plugin host, an MCP child, or the host itself for built-in packages).

---

## The six runtimes

| Runtime | Use it when | The guest is |
|---|---|---|
| **declarative** | The work is JSON: tools, panels, prompts, themes | No code at all |
| **process** | The work is an existing program or CLI | A child process speaking line-delimited JSON-RPC |
| **wasm-component** | It is new third-party code that needs a hard sandbox | A WASM component against the WIT contract |
| **extism** | You already have an Extism plugin | A plugin, with a `bsh_host` import surface |
| **mcp** | You already have an MCP server | That server, over stdio |
| **built-in** | You are first-party and linked into the app | Rust in this repository |

A runnable package per runtime lives in
[`examples/extensions/`](https://github.com/open1s/bos/tree/main/examples/extensions):
`hello` (declarative), `process-echo`, `wasm-echo`, `extism-echo`, `mcp-echo`, `hook-demo`,
`extism-hook`, `language-python`, `builtin-template`, `computer-use`, `allinone`.
CI verifies every one of them on each push.

---

## Capabilities

Twenty capabilities, each with a risk level and a default per trust level; a package read from
disk starts at **local**, where the high-risk ones require an explicit grant.

| Capability | Risk | Community / local default |
|---|---|---|
| `workspace.read` | low | allow, scoped to the workspace |
| `extension.storage` | low | allow |
| `agent.tools.register` | low | allow |
| `agent.context.provide` | low | allow |
| `agent.prompts.provide` | low | allow |
| `agent.skills.provide` | medium | allow |
| `events.publish` · `events.subscribe` | low | allow |
| `hooks.observe` | high | explicit grant |
| `ui.panels` · `ui.commands` · `ui.theme` | low | allow |
| `agent.models.provide` | medium | explicit grant |
| `agent.agents.provide` | medium | explicit grant |
| `agent.workflows.provide` | medium | explicit grant |
| `workspace.write` | high | explicit grant |
| `network.http` | high | explicit grant |
| `process.execute` | critical | explicit grant |
| `computer.use` | critical | explicit grant |
| `secrets.read` | critical | explicit grant |

```bash
bsh ext grant com.acme.git workspace.write --scope workspace
bsh ext grant com.acme.git network.http --scope domain:api.example.com
bsh ext grant com.acme.git secrets.read --scope secret:GITHUB_TOKEN
bsh ext revoke com.acme.git workspace.write
```

---

## Hooks are not events

- **An event** is after the fact, and many subscribers may receive it.
- **A hook** is a declared seam call with one receiver class: the host asks the package before or
  after a specific step, and the package answers.

Five points dispatch today: `model.request`, `model.response`, `http.exchange`, `tool.call`,
`tool.result`. A package that observes them must declare `hooks.observe`, and a request
correlation id ties a `model.request` to its `model.response` and `http.exchange`.

Details: [The BSH/BOS Hook Layer](https://github.com/open1s/bos/blob/main/docs/bsh-hook-system.md) ·
[LLM and traffic capture](https://github.com/open1s/bos/blob/main/docs/bsh-observability-capture.md).

---

## The CLI

```bash
export BSH=./target/release/bsh

$BSH ext new com.acme.hello --dir hello   # scaffold
$BSH ext validate hello                   # schema, ids, files, compatibility (every error at once)
$BSH ext hash hello                       # canonical hash
$BSH ext mock hello echo '{"text":"hi"}'  # run a tool against a permissive mock host
$BSH ext test hello                       # parse and check contributions
$BSH ext install hello                    # first command that writes managed state
$BSH ext list                             # what the host believes is installed
$BSH ext info com.acme.hello --json       # the full status row, for scripts
$BSH ext doctor                           # hash drift, dependency failures, policy gaps
$BSH ext logs com.acme.hello              # audit decisions and logs
$BSH ext disable com.acme.hello
$BSH ext capabilities                     # the capability catalogue
```

**Signing and trust:**

```bash
$BSH ext keygen           # a signing key
$BSH ext sign hello       # sign a package
$BSH ext trust <pubkey>   # trust a publisher
$BSH ext verify hello     # verify a signed package
```

**A market from any Git repository:**

```bash
BSH_EXTENSION_MARKET=https://github.com/acme/bsh_extensions $BSH ext market
```

---

## Where things live

| Path | What |
|---|---|
| `~/.bos/bsh/extensions/` | Default extension root (`BSH_EXTENSION_ROOT` overrides) |
| `extensions/<id>/` | Installed packages, content-addressed |
| `extension-state/grants.toml` | Capability grants |
| `extension-state/audit.jsonl` | Every capability decision, with timestamp, extension, capability, allowed, scope, trust and reason |
| `extension-state/state.toml` | Lifecycle state and per-extension storage |

---

## Writing one

Start from the shortest path that can work:

1. **Declarative** — copy `examples/extensions/hello`, edit `tools/`. No code.
2. **Process** — copy `process-echo` if your work is a program already; speak JSON-RPC on stdio.
3. **WASM / Extism** — copy `wasm-echo` or `extism-echo` when the code is third-party.
4. **MCP** — copy `mcp-echo` if a server already exists; do not reimplement it as a tool.

Then: `validate` → `mock` → `install` → `logs`. The full field-by-field reference is in
[BSH by Example, chapters 4–9](https://github.com/open1s/bos/blob/main/docs/BOS-BSH-Textbook.md).
