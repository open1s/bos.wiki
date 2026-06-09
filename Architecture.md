# Architecture

BrainOS is a modular Rust workspace organized into independent crates that communicate through a shared event bus.

---

## Workspace Structure

```
bos/
├── crates/
│   ├── agent/      # Core agent with tools, skills, LLM providers
│   ├── bus/        # Pub/sub, queryable, caller/callable
│   ├── config/     # TOML/YAML config loading
│   ├── logging/     # Tracing, instrumentation
│   ├── nbos/        # Python bindings (cdylib, maturin)
│   ├── jsbos/       # Node.js bindings (NAPI-RS)
│   ├── react/       # ReAct engine, LLM integration
│   ├── qserde/      # Serialization/deserialization utilities
│   └── qserde_derive/ # Derive macros for qserde
├── docs/           # User guides
│   ├── python-user-guide.md
│   ├── javascript-user-guide.md
│   └── rust-user-guide.md
└── Cargo.toml      # Workspace
```

---

## Crate Dependencies

```
agent  ──→ bus
agent  ──→ config
agent  ──→ logging
agent  ──→ react
agent  ──→ qserde

nbos   ──→ agent
nbos   ──→ bus
nbos   ──→ config

jsbos  ──→ agent
jsbos  ──→ bus
jsbos  ──→ config

qserde ──→ qserde_derive
```

**Key principle**: All cross-crate communication flows through `bus`.

---

## Crate Overview

### `agent` — Core Agent Framework

The central crate providing AI agent functionality with:
- **LLM Integration** — Providers for OpenAI, Anthropic, and compatible APIs
- **Tool System** — Register and execute custom tools via `Tool` trait
- **Skill Management** — Load agent capabilities from directory-based skill definitions
- **MCP Client** — Connect to Model Context Protocol servers
- **Memory Persistence** — Cross-session memory support

### `bus` — Event Bus

High-performance messaging layer supporting multiple patterns:
- **Pub/Sub** — Publish events to topics, subscribe to receive them
- **Query/Queryable** — Request-response pattern with typed queries
- **Caller/Callable** — RPC-style function calls across components
- **Peer-to-peer** — Decentralized bus communication

### `react` — ReAct Engine

The Reasoning + Acting loop scaffold:
- Orchestrates LLM reasoning cycles
- Integrates tool execution between reasoning steps
- Supports streaming responses
- Manages conversation context and state

### `config` — Configuration

Flexible configuration system:
- Load from TOML, YAML, or environment variables
- `ConfigLoader.discover()` for auto-loading `~/.bos/conf/config.toml`
- Provider-agnostic model configuration

### `logging` — Observability

Tracing and instrumentation:
- Built on the `tracing` crate
- Structured logging with span-based instrumentation
- Configurable log levels via `RUST_LOG`

---

## Bindings Architecture

### Python (`nbos`)

- Built with PyO3 and maturin (`cdylib`)
- Exposes high-level `BrainOS` class with fluent API
- `@tool` decorator for Python function registration
- Async-first: `async with BrainOS() as brain:`

### JavaScript (`jsbos`)

- Built with NAPI-RS for native Node.js performance
- Mirrors Python API for cross-language consistency
- `ToolDef` class for tool definitions
- `BrainOS`, `Agent`, `Bus`, `McpClient` classes

---

## Communication Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Agent      │────▶│  Bus        │◀────│  Agent      │
│  (Rust)     │     │  (Pub/Sub)  │     │  (Python)   │
└─────────────┘     │  Query/RPC  │     └─────────────┘
                    └─────────────┘
                           │
                    ┌─────────────┐
                    │  Agent      │
                    │  (Node.js)  │
                    └─────────────┘
```

All agents — whether in Rust, Python, or JavaScript — communicate through the shared bus, enabling polyglot agent coordination.

---

## Related Pages

- [Configuration](Configuration) — Configuring the bus and agents
- [MCP Client](MCP-Client) — MCP protocol integration
- [Skills System](Skills-System) — Agent skill loading
