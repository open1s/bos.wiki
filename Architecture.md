# Architecture

BOS is layered so each layer depends only on the layers to its right:

```text
nbos (Python) ─┐
jsbos (Node)  ─┼─► agent ─► react ─► bus ─► logging ─► config
bsh (the app) ─┘
                  │
                  └── qserde (wire format)   resource (standalone, rex CLI)
```

---

## Crates

| Crate | Responsibility |
|---|---|
| `config` | Load TOML/YAML/env, discover config files (`~/.bos/conf/config.toml`) |
| `logging` | Tracing and instrumentation |
| `bus` | Publish/subscribe, query/response, caller/callable — rkyv payloads |
| `react` | The ReAct engine, streaming, the LLM client seam |
| `agent` | Tools, skills, memory, MCP, sessions, hooks, policies, sandbox, plans, goals |
| `nbos` / `jsbos` | Python and Node.js bindings over the same core |
| `bsh` | The desktop harness and its extension platform |
| `qserde` | rkyv archive support behind the bus wire format |
| `resource` | Standalone resource subsystem and the `rex` CLI |

**Direct calls go through traits, not the bus.** Tool execution and LLM calls cross `react`'s
`Tool`/`LlmClient` seams. The bus is for agent-to-agent messaging and pub/sub, where the two sides
genuinely need not share a process.

---

## The agent loop

```text
prompt ─► [react engine]
            │  build request (system prompt + memory + skills + tool schemas)
            │  call LLM ────────────────► LlmClient
            │  stream tokens
            ▼
      tool calls? ── yes ─► tool registry ─► policy ─► sandbox ─► result
            │  no                                            │
            ▼                                                 │
        final answer  ◄───────────────────────────────────────┘
```

Seams that make it a runtime rather than a loop:

- **Hooks** fire at `before_llm_call`, `after_llm_call`, `before_tool_call`, `after_tool_call`,
  `on_message`, `on_complete` and `on_error`, and can observe or refuse a step.
- **Memories** are recalled per run and injected into the system prompt (`{{memory}}`).
- **Skills** are listed in the system prompt; the model calls `load_skill` for the full text.
- **Plans and goals** are stores the agent writes through tools; the app renders them.
- **Steering** lets a host inject a message into a run that is already streaming.
- **Compaction** bounds the context by summarising when the input budget is exceeded.

---

## The bus

| Primitive | Shape |
|---|---|
| `Publisher` / `Subscriber` | Events on a topic; one-to-many |
| `Queryable` / `Query` | Request/response on a topic |
| `Callable` / `Caller` | RPC against a named URI |

All four attach to a `Session`, which owns the transport (peer mode, listen addresses). Payloads
travel in an rkyv-backed wire format (`qserde`), so the same message works in-process or across
the network.

---

## Sandbox and policy

- **One sandbox implementation** (`heel`): macOS SBPL profiles, Linux Landlock + Seccomp, Windows
  AppContainer. The working directory is the only writable place, executable bytes are written
  nowhere, reads are opt-in above a baseline, and network goes through a policy.
- **One policy engine** (`regorus`, Rego) gates tool calls, terminal lines and extension
  capabilities, and every decision can be audited.

---

## The extension platform

```text
package (extension.toml) ─► validate ─► hash ─► install ─► resolve deps
       ─► lifecycle ─► capability policy (per call, scoped, audited)
       ─► runtime dispatcher ─┬─ declarative (JSON)
                              ├─ process (JSON-RPC over stdio)
                              ├─ wasm-component (WIT)
                              ├─ extism (plugin + bsh_host)
                              ├─ mcp (stdio server)
                              └─ built-in (Rust)
       ─► contributions: tools · commands · panels · prompts · contexts
                        skills · themes · icons · language services
                        agent roles · workflows · events · storage · hooks
```

The extension API does not depend on the application crate or GPUI, which is why the same contract
can be implemented by a JSON file and by a WASM component. See [Extensions](Extensions).

---

## The application

`crates/bsh` is the shell: GPUI window, sessions and workspaces, the transcript and composer, the
Ghostty terminal, the WebView browser, the file editor, settings and the vault, and the extension
host. It calls the same `Agent` a script would.

---

## Versions

| | |
|---|---|
| Workspace version | 3.0.2 |
| MSRV | Rust 1.97 |
| Extension API | 1.0 (standard 1.0) |
| License | MIT OR Apache-2.0 |

Deeper detail:
[`ARCHITECTURE.md`](https://github.com/open1s/bos/blob/main/ARCHITECTURE.md) ·
[`ONBOARDING.md`](https://github.com/open1s/bos/blob/main/ONBOARDING.md).
