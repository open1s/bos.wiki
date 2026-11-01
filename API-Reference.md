# API Reference

A map of the three surfaces. The language guides hold the detail; this page is what you check when
you cannot remember which name belongs to which language.

---

## The unified surface

| Feature | Python | JavaScript |
|---|---|---|
| Import | `from nbos import BrainOS, tool` | `import { BrainOS, ToolDef } from '@open1s/jsbos'` |
| Create the runtime | `async with BrainOS() as brain:` | `const brain = new BrainOS(); await brain.start()` |
| Create an agent | `brain.agent("name")` | `brain.agent("name")` |
| Import name | `BrainOS` | `BrainOS` |
| Choose a model | `.with_model("gpt-4")` | `.model("gpt-4")` |
| System prompt | `.with_system("...")` | `.system("...")` |
| Temperature | `.with_temperature(0.2)` | `.temperature(0.2)` |
| Register tools | `.with_tools(t)` / `.register(t)` | `.tools(t)` / `.register(t)` |
| Memory | `.with_memory(mem, limit=5)` | `.withMemory(mem, 5)` |
| Skills directory | `.with_skills_dir(path)` | `.skillsDir(path)` |
| Inline skill | `.skill(name, content)` | `.skill(name, content)` |
| MCP (process) | `.with_mcp(ns, cmd, args)` | `.mcp(ns, cmd, args)` |
| MCP (HTTP) | `.with_mcp_http(ns, url)` | `.mcpHttp(ns, url)` |
| Bash tool | `.with_bash()` | `.bash()` |
| Resilience | `.with_circuit_breaker(...)`, `.with_rate_limit(...)` | `.circuitBreaker(...)`, `.rateLimit(...)` |
| Run | `await agent.ask("...")` | `await agent.runSimple("...")` |
| Stream | `async for tok in agent.stream("...")` | `for await (const tok of agent.stream("..."))` |

---

## Core classes

### BrainOS

| | Python | JavaScript |
|---|---|---|
| Constructor | `BrainOS(api_key=, base_url=, model=)` | `new BrainOS({ apiKey, baseUrl, model })` |
| Lifecycle | `async with` | `await start()` / `await stop()` |
| Agent | `brain.agent(name)` | `brain.agent(name)` |
| Global tool | `brain.register_global(tool)` | `brain.registerGlobal(tool)` |

### Agent

| | Python | JavaScript |
|---|---|---|
| Configure | fluent `with_*` methods | fluent camelCase methods |
| Chat | `ask(content)` | `ask(content)` / `runSimple(text)` |
| Stream | `stream(text)` → async iterator | `stream(text)` → async iterator |
| Memory | `with_memory` | `withMemory` |

### Bus

| Pattern | Python | JavaScript |
|---|---|---|
| Publish | `bus.publish(topic, msg)` | `bus.publish(topic, msg)` |
| Subscribe | `bus.subscribe(topic, cb)` | `bus.subscribe(topic, cb)` |
| Query / queryable | `bus.register_queryable(t, h)` | `bus.registerQueryable(t, h)` |
| Call / callable | `bus.register_callable(t, h)` | `bus.registerCallable(t, h)` |
| Factory | `BusManager()` | `BusManager.create()` |

### McpClient

| | Python | JavaScript |
|---|---|---|
| Spawn | `McpClient.spawn(cmd, args)` | `McpClient.spawn(cmd, args)` |
| HTTP | `McpClient.connect_http(url)` | `McpClient.connectHttp(url)` |
| Init | `initialize()` | `initialize()` |
| Tools | `list_tools()`, `call_tool(name, json)` | `listTools()`, `callTool(name, json)` |

The Rust client additionally exposes `list_resources`/`read_resource` and
`list_prompts`/`get_prompt`.

### Memory

| | Python | JavaScript |
|---|---|---|
| Create | `Memory()`, `.with_max_items(n)` | `new Memory()`, `.withMaxItems(n)` |
| Add / all | `add(content, metadata)`, `all()` | `add(content, metadata)`, `all()` |
| Search | `search(q, limit=5, metadata=None)` | `search(q, limit, metadata)` |
| Remove / clear | `remove(id)`, `clear()` | `remove(id)`, `clear()` |
| Persist | `save(path)`, `Memory.load(path)` | `save(path)`, `Memory.load(path)` |
| Size | `len()` | `len()` |

---

## Low-level bindings

Both packages also expose the Rust types directly, without the fluent wrapper:

| Language | Import |
|---|---|
| Python | `from nbos import Agent, Bus, McpClient, ToolDef, ToolRegistry, Config` |
| JavaScript | `import { Agent, Bus, McpClient, ToolDef } from '@open1s/jsbos'` |

---

## Crates

The crates are not published to crates.io yet; depend on the repository:

```toml
[dependencies]
agent   = { git = "https://github.com/open1s/bos", package = "agent" }
bus     = { git = "https://github.com/open1s/bos", package = "bus" }
config  = { git = "https://github.com/open1s/bos", package = "config" }
react   = { git = "https://github.com/open1s/bos", package = "react" }
logging = { git = "https://github.com/open1s/bos", package = "logging" }
```

| Crate | Description |
|---|---|
| `agent` | Tools, skills, memory, MCP, sessions, hooks, policies, sandbox |
| `react` | ReAct engine and LLM client seam |
| `bus` | Pub/sub, query/response, RPC |
| `config` | TOML/YAML/env loading and discovery |
| `logging` | Tracing and instrumentation |
| `qserde` | rkyv wire format for bus payloads |
| `resource` | Standalone resource subsystem with the `rex` CLI |
| `bsh` | The desktop harness |

---

## Language guides

| Guide | Contents |
|---|---|
| [Python Guide](Python-Guide) | Agent, tools, bus, hooks, configuration, resilience |
| [JavaScript Guide](JavaScript-Guide) | The same surface in TypeScript/Node |
| [Rust Guide](Rust-Guide) | AgentConfig, tools, bus, hooks, memory, streaming |

## Related pages

[Getting Started](Getting-Started) · [Configuration](Configuration) · [MCP Client](MCP-Client) ·
[Skills System](Skills-System) · [Memory](Memory) · [Architecture](Architecture)
