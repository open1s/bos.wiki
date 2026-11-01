# Why BOS / BSH

Most "agent frameworks" are a prompt loop plus a wrapper around one vendor's SDK. BOS is built
as a runtime: an engine with seams, bindings over one core, and an application that proves the
seams are real.

This page is the honest comparison, axis by axis. It is not a claim that every alternative is bad
— several are excellent at what they do.

---

| Axis | **BOS + BSH** | A typical Python framework | A coding CLI | Rolling your own |
|---|---|---|---|---|
| **Language** | Rust core + Python + JavaScript, one behaviour | Python only (others ported separately) | One language, one front end | Whatever you start with |
| **Agent loop** | ReAct engine with hooks, streaming, compaction, steering | Usually yes | Yes | You write it |
| **Multi-agent** | Built-in bus: pub/sub, query/response, RPC | In-process, or HTTP you write | Subagents inside one process | You write it |
| **Tools** | Closures or traits, one registry, sandboxed | Decorators | Built-in set | You write it |
| **External tools** | MCP client (stdio + HTTP), tools/resources/prompts | MCP adapters vary | Sometimes | You write it |
| **Skills** | `SKILL.md` folders loaded on demand | Prompts in code | Often | You write it |
| **Memory** | In-process + file, metadata filters, cross-language files | Plugin or vector DB | Session-scoped | You write it |
| **Sandbox** | One policy engine under tools and terminal | Rare | Sometimes | You write it |
| **Desktop app** | **BSH**: native, extensible, terminal + browser + editor | No | Terminal only | No |
| **Extensions** | Signed packages, six runtimes, capability grants, audit | Plugins, often unrestricted | Config only | No |
| **Production** | Retry classification, rate limiter, circuit breaker, metrics | Varies | Varies | You write it |
| **License** | MIT OR Apache-2.0 | Varies | Often proprietary | — |

---

## When BOS is the right choice

- You want **one agent implementation** that a Python service, a Node.js service and a Rust
  service can all use, with the same tool behaviour.
- You need **agents to talk to each other** across processes, and you would rather use a bus than
  invent a protocol.
- You need the model's tools to be **gated by a policy**, with an audit trail, not just declared
  in a prompt.
- You want a **desktop application** your team can use today, and the same runtime underneath it
  for the parts you automate.
- You want to **ship an extension** (a tool, a panel, a language service) without forking a UI.

## When something else is the right choice

- You want a single-file script and nothing else: the Python binding alone already covers that,
  but a 200-line script may be simpler.
- You need a framework's specific hosted product (managed retrieval, managed tracing) more than a
  runtime.
- You need the desktop app on Windows today: BSH targets macOS and Linux first; the extension
  runtime is covered on Windows CI, the shell is not the primary target yet.

---

## What is different in kind, not degree

1. **The app is a consumer, not a demo.** BSH uses the same `agent`, `react`, `bus` and sandbox
   crates that a script uses. When the app gains a capability, the crates gain it.
2. **A runtime-independent extension platform.** Extensions do not import GPUI. They declare
   contributions and run in one of six runtimes behind a capability policy — the same contract
   whether the guest is JSON, a child process, a WASM component, an Extism plugin or an MCP server.
3. **Two bindings held to one vocabulary by CI.** `parity.test.js` compares the Python and
   JavaScript class surfaces, `native-bindings.test.js` proves every wrapper call resolves to a
   real native member, and `api-docs.test.js` proves every public member is documented. A drift
   fails the build, so the two languages cannot quietly diverge.

---

See also: [Architecture](Architecture) · [Extensions](Extensions) · [FAQ](FAQ)
