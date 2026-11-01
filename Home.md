<p align="center">
  <img src="https://raw.githubusercontent.com/open1s/bos/main/docs/assets/bos-logo.png" alt="BOS — BrainOS" width="420">
</p>

# BOS + BSH — the agent runtime, and the desktop app built on it

**BOS (BrainOS)** is an open-source runtime for AI agents written in Rust, with first-class
**Python** and **JavaScript** bindings. It gives you the agent loop, tools, skills, memory, an
MCP client, and a publish/subscribe bus for multi-agent work — without gluing five libraries
together.

**BSH (BOS Harness)** is the native desktop application built on that same runtime. Workspaces,
chat, terminal, browser, editor, subagent runs, scheduled tasks, and an extension platform that
a package can plug into at every seam.

They are one project: BSH is the first consumer of BOS, so a capability the app gains is a
capability the crates and both bindings gain.

[![PyPI](https://img.shields.io/pypi/v/nbos?label=python&logo=pypi&color=3776AB)](https://pypi.org/project/nbos)
[![npm](https://img.shields.io/npm/v/@open1s/jsbos?label=javascript&logo=npm&color=CB3837)](https://www.npmjs.com/package/@open1s/jsbos)
[![Rust CI](https://github.com/open1s/bos/actions/workflows/rust.yml/badge.svg)](https://github.com/open1s/bos/actions/workflows/rust.yml)
[![License](https://img.shields.io/github/license/open1s/bos?color=blue)](https://github.com/open1s/bos/blob/main/LICENSE)

---

## Start here

| If you want to… | Go to |
|---|---|
| **Use the app** — sessions, terminal, browser, editor, extensions | [The BSH Desktop App](BSH-Desktop-App) |
| **Put an agent in a Python program** | [Getting Started](Getting-Started) · [Python Guide](Python-Guide) |
| **Put an agent in a Node.js program** | [Getting Started](Getting-Started) · [JavaScript Guide](JavaScript-Guide) |
| **Embed the engine in Rust** | [Getting Started](Getting-Started) · [Rust Guide](Rust-Guide) |
| **Connect tools you already have** (MCP servers) | [MCP Client](MCP-Client) |
| **Give the model domain knowledge** | [Skills System](Skills-System) |
| **Remember things across runs** | [Memory](Memory) |
| **Write an extension** for the app | [Extensions](Extensions) |
| **Point it at a model** | [Configuration](Configuration) |
| **Understand the internals** | [Architecture](Architecture) |
| **Compare it with other frameworks** | [Why BOS / BSH](Comparison) |

---

## A 60-second taste

### Python

```bash
pip install nbos
```

```python
from nbos import BrainOS, tool

@tool("Add two numbers")
def add(a: int, b: int) -> int:
    return a + b

async with BrainOS() as brain:
    agent = brain.agent("assistant").with_tools(add)
    print(await agent.ask("What is 2+2?"))
```

### JavaScript / Node.js

```bash
npm install @open1s/jsbos
```

```javascript
import { BrainOS, ToolDef } from '@open1s/jsbos';

const add = new ToolDef(
  'add', 'Add two numbers',
  (args) => (args.a || 0) + (args.b || 0),
  { type: 'object', properties: { result: { type: 'number' } }, required: ['result'] },
  { type: 'object', properties: { a: { type: 'number' }, b: { type: 'number' } }, required: ['a', 'b'] },
);

const brain = new BrainOS();
await brain.start();
const agent = await brain.agent('assistant').register(add).start();
console.log(await agent.runSimple('What is 2+2?'));
```

### Rust

```rust
use agent::{Agent, AgentConfig};

#[tokio::main]
async fn main() {
    let agent = Agent::from_config(
        AgentConfig::default()
            .name("assistant")
            .model("openai/gpt-4o")
            .api_key(std::env::var("OPENAI_API_KEY").unwrap_or_default()),
    );
    println!("{}", agent.run_simple("Hello").await.expect("run"));
}
```

### The desktop app

```bash
git clone https://github.com/open1s/bos && cd bos
cargo build --release -p bsh
./target/release/bsh
```

---

## What is inside

| Layer | What it does |
|---|---|
| **Agent** (`crates/agent`) | ReAct integration, tools, skills, memory, MCP, sessions, hooks, policies, sandbox |
| **Engine** (`crates/react`) | The reasoning/acting cycle, streaming, LLM client seam |
| **Bus** (`crates/bus`) | Publish/subscribe, query/response, caller/callable RPC |
| **Bindings** | `nbos` (PyPI) and `@open1s/jsbos` (npm), one vocabulary across both |
| **App** (`crates/bsh`) | The native desktop harness and its extension platform |

- **Tools** — wrap a closure, or implement the trait; the agent calls them through the engine seam.
- **Skills** — `SKILL.md` folders the model loads on demand: [Skills System](Skills-System).
- **Memory** — in-process or file-backed, with metadata filters: [Memory](Memory).
- **MCP** — stdio and HTTP servers, mapped to native tools/resources/prompts: [MCP Client](MCP-Client).
- **Sandbox** — one policy engine (SBPL / Landlock + Seccomp / AppContainer) under the tool and
  terminal seams.
- **Extensions** — a package can add tools, commands, panels, prompts, contexts, skills, themes,
  language services, agent roles, workflows, storage, events, or observation hooks.

---

## Extensions in one minute

```bash
export BSH=./target/release/bsh
$BSH ext new com.acme.hello --dir hello
$BSH ext validate hello
$BSH ext mock hello echo '{"text":"hi"}'
$BSH ext install hello
$BSH ext list
```

Six runtimes — declarative, process, WASM component, Extism, MCP, and built-in Rust — behind one
manifest, one capability policy, one audit log. Full walkthrough: **[Extensions](Extensions)**.

---

## Documentation

| | |
|---|---|
| **[BSH by Example](https://github.com/open1s/bos/blob/main/docs/BOS-BSH-Textbook.md)** | 34-chapter book on the app and its extension framework |
| **[Extension Standard](https://github.com/open1s/bos/blob/main/docs/bsh-extension-standard.md)** | The normative contract |
| **[User guides](https://github.com/open1s/bos/tree/main/docs)** | Python, JavaScript, Rust, `rex` CLI |
| **[README](https://github.com/open1s/bos)** | The project front page |
| **[Changelog](https://github.com/open1s/bos/blob/main/CHANGELOG.md)** · **[Releases](https://github.com/open1s/bos/releases)** | What changed, and when |

---

## Community

- **Bugs and feature requests:** [issues](https://github.com/open1s/bos/issues)
- **Questions and ideas:** [discussions](https://github.com/open1s/bos/discussions)
- **Contributing:** [CONTRIBUTING.md](https://github.com/open1s/bos/blob/main/CONTRIBUTING.md)
- **License:** MIT OR Apache-2.0

If BOS or BSH saves you a day, **star the repository** —
[github.com/open1s/bos](https://github.com/open1s/bos) — it is how the next person finds it.

<p align="center"><sub>Version 3.0.2 · English · <a href="https://github.com/open1s/bos/blob/main/README-ZH.md">中文 README</a></sub></p>
