# BrainOS (BOS)

A modular Rust-based operating system and runtime framework for building intelligent AI-powered applications with support for multi-agent coordination, event streaming, and extensible tool systems.

## Key Features

- **🤖 Agent Framework** — Multi-agent coordination with LLM integration and skill management
- **🚌 Event Bus** — High-performance pub/sub messaging with query/response and RPC patterns
- **⚙️ Configuration** — Flexible config loading from TOML, YAML, and environment variables
- **🧠 ReAct Engine** — Reasoning + Acting loop scaffold for AI agent workflows
- **🐍 Python Bindings** — `pip install nbos` for unified high-level Python API
- **📦 Node.js Bindings** — `npm install @open1s/jsbos` for JavaScript/TypeScript
- **🔄 Memory Persistence** — Cross-session memory support for agents
- **🔌 MCP Client** — Connect to Model Context Protocol servers (stdio & HTTP)
- **📚 Skills System** — Load agent capabilities from directory-based skill definitions

---

## Quick Links

| Guide | Description |
|-------|-------------|
| [Getting Started](Getting-Started) | Quick start guides for Python, JavaScript, and Rust |
| [Python Guide](Python-Guide) | Complete Python API user guide |
| [JavaScript Guide](JavaScript-Guide) | Complete JavaScript/Node.js API user guide |
| [Rust Guide](Rust-Guide) | Complete Rust API user guide |
| [Architecture](Architecture) | System architecture and design |
| [Configuration](Configuration) | Configuration setup and options |
| [MCP Client](MCP-Client) | Model Context Protocol client guide |
| [Skills System](Skills-System) | Agent skills and capabilities |
| [API Reference](API-Reference) | API reference documentation |

---

## Quick Overview

### Python

```python
from nbos import BrainOS, tool
from nbos.content import Content, ContentPart

@tool("Add two numbers")
def add(a: int, b: int) -> int:
    return a + b

async with BrainOS() as brain:
    agent = brain.agent("assistant").with_tools(add)
    result = await agent.ask("What is 2+2?")

    # Multimodal: text + image
    content = Content.parts([
        ContentPart.text("What is in this image?"),
        ContentPart.image("https://example.com/photo.jpg"),
    ])
    result = await agent.ask(content)
```
### JavaScript

```javascript
import { BrainOS, ToolDef, Content, ContentPart } from '@open1s/jsbos';

const addTool = new ToolDef(
  'add',
  'Add two numbers',
  (args) => (args.a || 0) + (args.b || 0),
  { type: 'object', properties: { result: { type: 'number' } }, required: ['result'] },
  { type: 'object', properties: { a: { type: 'number' }, b: { type: 'number' } }, required: ['a', 'b'] }
);

const brain = new BrainOS();
await brain.start();
const agent = await brain.agent('assistant')
  .register(addTool)
  .start();
const result = await agent.runSimple('What is 2+2?');

// Multimodal: text + image
const content = Content.parts([
    ContentPart.text('What is in this image?'),
    ContentPart.image('https://example.com/photo.jpg'),
]);
const result2 = await agent.ask(content);
```

### Rust

```rust
use agent::{Agent, AgentConfig};

let config = AgentConfig::default().name("assistant");
let agent = Agent::builder().config(config).build()?;
let result = agent.run_simple("Hello").await?;
```

---

## Project Repositories

| Resource | Link |
|----------|------|
| Source Code | [github.com/open1s/bos](https://github.com/open1s/bos) |
| Issue Tracker | [github.com/open1s/bos/issues](https://github.com/open1s/bos/issues) |
| Python Package | [pypi.org/project/nbos](https://pypi.org/project/nbos/) |
| npm Package | [npmjs.com/package/@open1s/jsbos](https://www.npmjs.com/package/@open1s/jsbos) |
| License | MIT OR Apache-2.0 |

---

**Version**: 2.3.0
