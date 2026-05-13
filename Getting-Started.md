# Getting Started with BrainOS

This guide walks you through setting up BrainOS in Python, JavaScript, and Rust.

---

## Python

### Installation

```bash
pip install nbos
```

Or build from source:

```bash
cd crates/nbos
pip install -e .
```

### Quick Start

```python
import asyncio
from nbos import BrainOS, tool

@tool("Add two numbers together")
def add(a: int, b: int) -> int:
    return a + b

async def main():
    async with BrainOS() as brain:
        agent = brain.agent("assistant")
        agent.register(add)
        result = await agent.ask("What is 42 + 58?")
        print(result)

asyncio.run(main())
```

---

## JavaScript

### Installation

```bash
npm install @open1s/jsbos
# Or use the alias:
npm install brainos
```

### Quick Start

```javascript
const { BrainOS, ToolDef } = require('brainos');

const addTool = new ToolDef(
  'add',
  'Add two numbers',
  (args) => (args.a || 0) + (args.b || 0),
  { type: 'object', properties: { result: { type: 'number' } }, required: ['result'] },
  { type: 'object', properties: { a: { type: 'number' }, b: { type: 'number' } }, required: ['a', 'b'] }
);

async function main() {
  const brain = new BrainOS();
  await brain.start();
  const agent = await brain.agent('assistant')
    .register(addTool)
    .start();
  const result = await agent.runSimple('What is 2+2?');
  console.log(result);
  await brain.stop();
}

main();
```

---

## Rust

### Installation

Add to your `Cargo.toml`:

```toml
[dependencies]
agent = { path = "../crates/agent" }
bus = { path = "../crates/bus" }
config = { path = "../crates/config" }
tokio = { workspace = true, features = ["full"] }
```

### Quick Start

```rust
use agent::{Agent, AgentConfig};

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let config = AgentConfig::default()
        .name("assistant")
        .model("gpt-4")
        .api_key("your-api-key");

    let agent = Agent::builder()
        .config(config)
        .build()?;

    let response = agent.run_simple("Hello, BrainOS!").await?;
    println!("{}", response);
    Ok(())
}
```

---

## Next Steps

- [Python Guide](Python-Guide) — Full Python API documentation
- [JavaScript Guide](JavaScript-Guide) — Complete JavaScript API documentation
- [Rust Guide](Rust-Guide) — Complete Rust API documentation
- [Configuration](Configuration) — Configuring LLM providers and BrainOS settings
- [Architecture](Architecture) — Understanding how BrainOS works under the hood
