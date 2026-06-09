# API Reference

This page provides an overview of the BrainOS API across all language bindings. See the language-specific guides for complete documentation.

---

## Unified API

Python and JavaScript APIs are designed to be consistent:

| Feature | Python | JavaScript |
|---------|--------|------------|
| Import | `from nbos import BrainOS, tool` | `import { BrainOS, ToolDef } from '@open1s/jsbos'` |
| Create brain | `async with BrainOS() as brain:` | `const brain = new BrainOS(); await brain.start()` |
| Create agent | `brain.agent("name")` | `brain.agent("name")` |
| Fluent config | `.with_model("gpt-4")` | `.model("gpt-4")` |
| Register tools | `.with_tools(tool)` | `.register(toolDef)` |
| Run prompt | `await agent.ask("...")` | `await agent.runSimple("...")` |
| Bus factory | `BusManager()` | `BusManager.create()` |

---

## Low-level Bindings

For direct access to Rust bindings:

| Language | Package | Import |
|----------|---------|---------|
| Python | `nbos` | `from nbos import Agent, Bus, McpClient, ...` |
| JavaScript | `@open1s/jsbos` | `import { Agent, Bus, McpClient } from '@open1s/jsbos'` |

---

## Core Classes

### BrainOS

Main entry point for BrainOS functionality.

| Method | Python | JavaScript |
|--------|--------|------------|
| Constructor | `BrainOS(api_key, base_url, model)` | `new BrainOS({apiKey, baseUrl, model})` |
| Create agent | `brain.agent(name)` | `brain.agent(name)` |
| Start | (context manager) | `brain.start()` |
| Stop | (context manager) | `brain.stop()` |

### Agent

AI agent with LLM integration.

| Method | Python | JavaScript |
|--------|--------|------------|
| Configure | `.with_model(m)`, `.with_tools(t)` | `.model(m)`, `.register(t)` |
| Run prompt | `agent.ask("...")` | `agent.runSimple("...")` |
| Streaming | `agent.stream("...")` | (via configuration) |
| ReAct loop | `agent.react("...")` | (via configuration) |

### Bus

Event bus for inter-agent communication.

| Pattern | Python | JavaScript |
|---------|--------|------------|
| Publish | `bus.publish(topic, msg)` | `bus.publish(topic, msg)` |
| Subscribe | `bus.subscribe(topic, cb)` | `bus.subscribe(topic, cb)` |
| Query | `bus.query(topic, params)` | `bus.query(topic, params)` |
| Queryable | `bus.register_queryable(t, h)` | `bus.registerQueryable(t, h)` |
| Call | `bus.call(topic, params)` | `bus.call(topic, params)` |
| Callable | `bus.register_callable(t, h)` | `bus.registerCallable(t, h)` |

### McpClient

MCP server connectivity.

| Method | Python | JavaScript |
|--------|--------|------------|
| Spawn process | `McpClient.spawn(cmd, args)` | `McpClient.spawn(cmd, args)` |
| HTTP connect | `McpClient.connect_http(url)` | `McpClient.connectHttp(url)` |
| Initialize | `client.initialize()` | `client.initialize()` |
| List tools | `client.list_tools()` | `client.listTools()` |
| Call tool | `client.call_tool(name, args)` | `client.callTool(name, args)` |

---

## Crate Reference

| Crate | Description | Install |
|-------|-------------|---------|
| `agent` | Core agent with LLM integration, tools, skills, MCP | `cargo add agent` |
| `bus` | Pub/sub, query/response, RPC messaging | `cargo add bus` |
| `config` | Config loading from TOML, YAML, env vars | `cargo add config` |
| `logging` | Tracing and observability | `cargo add logging` |
| `react` | ReAct reasoning + acting engine | `cargo add react` |
| `qserde` | Serialization/deserialization utilities | `cargo add qserde` |
| `nbos` | Python bindings | `pip install nbos` |
| `jsbos` | Node.js bindings | `npm install @open1s/jsbos` |

---

## Language Guides

| Guide | Contents |
|-------|----------|
| [Python Guide](Python-Guide) | Complete Python API with Agent, Tool, Bus, Configuration |
| [JavaScript Guide](JavaScript-Guide) | Complete JavaScript/Node.js API |
| [Rust Guide](Rust-Guide) | Complete Rust API with AgentBuilder, AgentConfig |

---

## Related Pages

- [Architecture](Architecture) — System architecture and design
- [Configuration](Configuration) — Configuration guide
- [MCP Client](MCP-Client) — MCP client guide
- [Skills System](Skills-System) — Skills documentation
