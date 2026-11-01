# Getting Started

Three ways in: the Python package, the Node.js package, or the Rust crates — and the desktop app
that sits on top of them.

---

## 1. Pick your runtime

### Python

```bash
pip install nbos
```

```python
import asyncio
from nbos import BrainOS, tool

@tool("Add two numbers")
def add(a: int, b: int) -> int:
    return a + b

async def main():
    async with BrainOS() as brain:
        agent = brain.agent("assistant").with_tools(add)
        print(await agent.ask("What is 42 + 58?"))

asyncio.run(main())
```

Building from source instead:

```bash
cd crates/nbos
maturin develop        # needs Rust + maturin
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
await brain.stop();
```

Prebuilt binaries ship for macOS (arm64), Linux (x86_64, aarch64) and Windows (x86_64).

### Rust

The crates are not on crates.io yet, so depend on them through the repository:

```toml
[dependencies]
agent   = { git = "https://github.com/open1s/bos", package = "agent" }
tokio   = { version = "1", features = ["full"] }
```

or, inside a checkout of this repository:

```toml
[dependencies]
agent = { path = "../crates/agent" }
```

```rust
use agent::{Agent, AgentConfig};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let agent = Agent::from_config(
        AgentConfig::default()
            .name("assistant")
            .model("openai/gpt-4o-mini")
            .api_key(std::env::var("OPENAI_API_KEY")?),
    );

    println!("{}", agent.run_simple("Hello, BOS!").await?);
    Ok(())
}
```

More runnable examples: [`crates/agent/examples/`](https://github.com/open1s/bos/tree/main/crates/agent/examples)
(`quickstart`, `demo_hooks_and_plugins`, `with_resilience`).

---

## 2. Point it at a model

The runtime reads `~/.bos/conf/config.toml`:

```toml
[global_model]
api_key = "your-api-key"
base_url = "https://api.openai.com/v1"
model = "gpt-4"

# …or name the vendors you use, and let the model prefix pick one
[llm.nvidia]
api_key = "nv-..."
base_url = "https://integrate.api.nvidia.com/v1"
model = "nvidia/llama-3.1-nemotron-70b-instruct"
```

If neither the call nor the config file supplies a key, both bindings read `OPENAI_API_KEY`.
There is no `LLM_BASE_URL` / `LLM_MODEL` override — the base URL and model come from the call or
the sections above.

Details and every section: [Configuration](Configuration).

---

## 3. Or open the app

BSH is a native window over the same runtime — sessions, terminal, browser, editor, extensions.

```bash
git clone https://github.com/open1s/bos && cd bos
cargo build -p bsh          # debug build; use --release for a fast one
./target/debug/bsh
./crates/bsh/make-dev-app.sh   # macOS: wrap it in target/debug/BSH.app
```

Requirements: **Rust 1.97+** and **Zig 0.16** (the terminal pane compiles Ghostty). On Linux you
also need GTK3, WebKitGTK 4.1, Wayland/X11 headers — the CI install list in
[`.github/workflows/rust.yml`](https://github.com/open1s/bos/blob/main/.github/workflows/rust.yml)
is the exact set.

In the app: **Settings → Models** to add a provider, **Settings → General** for appearance and
font size, and the composer to start a session. Everything else is on
[The BSH Desktop App](BSH-Desktop-App).

---

## 4. Where next

| | |
|---|---|
| [Python Guide](Python-Guide) · [JavaScript Guide](JavaScript-Guide) · [Rust Guide](Rust-Guide) | The full surface of each binding |
| [MCP Client](MCP-Client) | Use a Model Context Protocol server |
| [Skills System](Skills-System) | Give the model domain knowledge |
| [Memory](Memory) | Persist what the agent learned |
| [Extensions](Extensions) | Add a tool, panel or runtime to the app |
| [Architecture](Architecture) | How the layers fit |

If something refuses to run, start with [FAQ](FAQ) — the first entry is the one people hit most.
