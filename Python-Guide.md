> **Current for v3.0.2.** This page documents the Python binding of BOS. The desktop app built on
> the same runtime is [BSH](BSH-Desktop-App); extensions are [here](Extensions).

# Python API User Guide

This guide provides the complete API for using BrainOS in Python. The API follows a fluent/decorator style for intuitive usage.

---

## Table of Contents

1. [Installation](#installation)
2. [Quick Start](#quick-start)
3. [Core Concepts](#core-concepts)
4. [Agent API](#agent-api)
5. [Tool Registration](#tool-registration)
6. [Bus Communication](#bus-communication)
7. [Query/Queryable](#queryqueryable)
8. [Caller/Callable](#callercallable)
9. [Hooks, Plugins, and Sessions](#hooks-plugins-and-sessions)
10. [Configuration](#configuration)
11. [Resilience Configuration](#resilience-configuration)
12. [Error Handling](#error-handling)
13. [API Reference](#api-reference)
14. [Examples](#examples)

---

## Installation

```bash
pip install nbos
```

Or install from source:

```bash
cd crates/nbos
pip install -e .
```

---

## Quick Start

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

## Core Concepts

### BrainOS (Main Entry Point)

The `BrainOS` class is the main entry point that manages the lifecycle:

```python
async with BrainOS() as brain:
    # brain is ready to use
    agent = brain.agent("my-agent")
```

### Agent

An `Agent` represents an LLM-powered agent that can use tools:

```python
agent = brain.agent("assistant")
agent = brain.agent("coder", system_prompt="You are a coding assistant.")
```

### Tool

Tools are functions that the LLM can call. Use the `@tool()` decorator:

```python
@tool("Description of what the tool does")
def function_name(param1: type, param2: type) -> return_type:
    return result
```

### Multimodal Content

BrainOS supports multimodal content (images, audio) through the `Content`, `ContentPart`, and `Binary` classes.

#### Creating Content

```python
from nbos.content import Content, ContentPart

# Simple text content
text_content = Content.text("What is Python?")

# Single image content
image_content = Content.image("https://example.com/photo.jpg")

# Audio from base64 data or bytes
audio_content = Content.audio(base64_data, "mp3")
audio_content = Content.audio(b"raw_bytes", "wav")

# Audio from URL
audio_url_content = Content.audio_url("https://example.com/audio.mp3", "mp3")

# Multi-part content (text + image + audio)
multi_content = Content.parts([
    ContentPart.text("Describe this image and audio"),
    ContentPart.image("https://example.com/photo.jpg"),
    ContentPart.audio(base64_data, "mp3"),
])
```

#### Using Content with Agent

```python
# Send text
result = await agent.ask("What is Python?")

# Send text with image
image_content = Content.parts([
    ContentPart.text("What is in this image?"),
    ContentPart.image("https://example.com/photo.jpg"),
])
result = await agent.ask(image_content)

# Send text with audio
audio_content = Content.parts([
    ContentPart.text("Transcribe this audio"),
    ContentPart.audio(base64_data, "wav"),
])
result = await agent.ask(audio_content)
```

#### Streaming Response

Stream responses return structured tokens:

```python
async for token in await agent.stream("Tell me a story"):
    if token is None:
        continue
    # token is a dict with type field
    if token.get("type") == "Text":
        print(token.get("text", ""), end="", flush=True)
    elif token.get("type") == "ReasoningContent":
        print(f"[thinking] {token.get('text')}", end="", flush=True)
    elif token.get("type") == "ToolCall":
        print(f"Tool: {token.get('name')} - {token.get('args')}")
    elif token.get("type") == "Done":
        print("\n[Stream complete]")
```

---

## Agent API

### Creating an Agent

```python
# Basic agent
agent = brain.agent("assistant")

# Agent with custom config
agent = brain.agent(
    "coder",
    system_prompt="You are a helpful coding assistant.",
    model="gpt-4",
    temperature=0.5,
    timeout_secs=180,
)
```

### Fluent Configuration

Use chainable methods to configure the agent:

```python
agent = brain.agent("assistant") \
    .with_model("gpt-4") \
    .with_temperature(0.3) \
    .with_prompt("You are a math tutor.") \
    .with_timeout(300)
```

### Running the Agent

```python
# Simple Q&A (no tool use)
result = await agent.ask("What is Python?")

# Run with tool use enabled
result = await agent.react("Calculate 2 + 2")

# Simple conversation
result = await agent.chat("Hello!")
result = await agent.run_simple("Hello!")

# Streaming response
async for chunk in await agent.stream("Tell me a story"):
    print(chunk, end="", flush=True)
```

### Registering Tools

```python
# Single tool
agent.register(add)

# Multiple tools
agent.with_tools(tool1, tool2, tool3)

# Or chain them
agent.with_tools(tool1).with_tools(tool2)

# Register skills from a directory
agent.with_skills_dir("/path/to/skills_directory")
```

### Loading Skills from Directory

Skills are loaded from `SKILL.md` files in skill directories:

```python
# Directory structure:
# /path/to/skills/
#   ├── my-skill/
#   │   └── SKILL.md
#   └── another-skill/
#       └── SKILL.md

agent.with_skills_dir("/path/to/skills")
```

When `start()` is called, all skills in the directory are automatically registered.

---

## Tool Registration

### Using the `@tool()` Decorator

```python
from nbos import tool

@tool("Calculate a math expression")
def calc(expression: str) -> str:
    result = eval(expression)
    return str(result)

@tool("Get weather information")
def get_weather(city: str) -> dict:
    return {"city": city, "temperature": 22, "unit": "celsius"}
```

### Custom Schema

```python
@tool("Calculate", schema={
    "type": "object",
    "properties": {
        "expression": {
            "type": "string",
            "description": "Math expression to evaluate"
        }
    },
    "required": ["expression"]
})
def calc(expression: str) -> str:
    return str(eval(expression))
```

### Manual ToolDef

```python
from nbos.tool import ToolDef

def my_handler(args: dict) -> str:
    return f"Processed: {args}"

tool_def = ToolDef(
    name="my_tool",
    description="A custom tool",
    callback=my_handler,
    parameters={"arg1": {"type": "string"}},
    schema={"type": "object", "properties": {"arg1": {"type": "string"}}}
)

agent.register(tool_def)
```

---

## Bus Communication

The Bus provides pub/sub messaging between components.

### Using BusManager

```python
from nbos import BusManager

async with BusManager() as bus:
    # Publish
    await bus.publish_text("my/topic", "hello")
    await bus.publish_json("my/topic", {"data": 123})

    # Create publisher
    pub = await bus.create_publisher("output/topic")
    await pub.publish_text("message")

    # Create subscriber
    sub = await bus.create_subscriber("input/topic")
    msg = await sub.recv()
```

### Subscriber Patterns

```python
sub = await bus.create_subscriber("my/topic")

# One-shot receive
msg = await sub.recv()
msg = await sub.recv_with_timeout_ms(5000)

# Get JSON
data = await sub.recv_json_with_timeout_ms(5000)

# Callback loop
await sub.run(lambda msg: print(f"Received: {msg}"))

# Async iteration
async for msg in sub:
    print(msg)
```

---

## Query/Queryable

Request-response pattern with timeout support.

### Server Side (Queryable)

```python
def upper_handler(text: str) -> str:
    return text.upper()

async with BusManager() as bus:
    q = await bus.create_queryable("svc/upper", upper_handler)
    await q.start()
```

### Client Side (Query)

```python
async with BusManager() as bus:
    query = await bus.create_query("svc/upper")
    result = await query.query_text("hello")  # "HELLO"
    result = await query.query_text_timeout_ms("hello", 5000)  # with timeout
```

---

## Caller/Callable

RPC-style request-response pattern.

### Server Side (Callable)

```python
def echo_handler(text: str) -> str:
    return f"echo: {text}"

async with BusManager() as bus:
    srv = await bus.create_callable("svc/echo", echo_handler)
    await srv.start()
```

### Client Side (Caller)

```python
async with BusManager() as bus:
    caller = await bus.create_caller("svc/echo")
    result = await caller.call_text("ping")  # "echo: ping"
```

---

## Hooks, Plugins, and Sessions

### Hooks

Hooks allow you to intercept and react to events during agent execution.

```python
from nbos import BrainOS, HookEvent, HookDecision, HookContext
import asyncio

def before_tool_hook(event: HookEvent, ctx: HookContext) -> HookDecision:
    tool_name = ctx.data.get("tool_name", "unknown")
    print(f"[HOOK] About to call tool: {tool_name}")
    return HookDecision("Continue", None)

def after_llm_hook(event: HookEvent, ctx: HookContext) -> HookDecision:
    print(f"[HOOK] LLM call completed")
    return HookDecision("Continue", None)

async def main():
    async with BrainOS() as brain:
        agent = await (
            brain.agent("assistant")
            .with_hooks({
                "BeforeToolCall": before_tool_hook,
                "AfterLlmCall": after_llm_hook,
            })
            .start()
        )
        result = await agent.ask("What is 5 + 3?")
        print(result)

asyncio.run(main())
```

#### Hook Events

| Event | Description |
|-------|-------------|
| `BeforeToolCall` | Fired before a tool is called |
| `AfterToolCall` | Fired after a tool completes |
| `BeforeLlmCall` | Fired before LLM API call |
| `AfterLlmCall` | Fired after LLM API call |
| `OnMessage` | Fired for each message |
| `OnComplete` | Fired when agent completes |
| `OnError` | Fired when an error occurs |

### Session Management

```python
from nbos import BrainOS
import asyncio

async def main():
    async with BrainOS() as brain:
        agent = await brain.agent("assistant").start()

        # Save session
        agent.session.save("/tmp/session.json")

        # Get messages
        messages = agent.session.get_messages()

        # Compact long conversations
        agent.session.compact()

        result = await agent.ask("Say hello!")
        print(result)

asyncio.run(main())
```

---

## Configuration

### Using Config Files

BrainOS looks for config in:
- `~/.bos/conf/config.toml`
- `./conf/config.toml`
- Environment variables

Example config:
```toml
[global_model]
api_key = "your-api-key"
base_url = "https://api.openai.com/v1"
model = "gpt-4"
```

### Using Config Class

```python
from nbos import Config

config = Config() \
    .discover() \
    .add_file("/path/to/config.toml") \
    .add_inline({"key": "value"})

data = config.load_sync()
```

### Environment Variables

- `BOS_API_KEY` - API key for LLM
- `BOS_BASE_URL` - Base URL for LLM API
- `BOS_MODEL` - Model name

---

## Resilience Configuration

The Agent supports configuring circuit breaker and rate limiter for resilience via three methods:

### Method 1: Fluent API

```python
from nbos import BrainOS, tool

@tool("Add two numbers")
def add(a: int, b: int) -> int:
    return a + b

async with BrainOS(api_key="sk-...") as brain:
    agent = brain.agent("assistant").register(add)
    agent.with_resilience(
        rate_limit_capacity=40,
        rate_limit_window_secs=60,
        rate_limit_max_retries=3,
        circuit_breaker_max_failures=5,
        circuit_breaker_cooldown_secs=30,
    )
    result = await agent.ask("What is 42 + 58?")
```

### Method 2: Constructor kwargs

```python
async with BrainOS(api_key="sk-...") as brain:
    agent = brain.agent(
        "assistant",
        rate_limit_capacity=40,
        rate_limit_window_secs=60,
        rate_limit_max_retries=3,
        circuit_breaker_max_failures=5,
        circuit_breaker_cooldown_secs=30,
    )
    result = await agent.ask("What is 42 + 58?")
```

#### Circuit Breaker Options

| Option | Default | Description |
|--------|---------|-------------|
| `circuit_breaker_max_failures` | 5 | Failures before opening circuit |
| `circuit_breaker_cooldown_secs` | 30 | Seconds before half-open state |

#### Rate Limiter Options

| Option | Default | Description |
|--------|---------|-------------|
| `rate_limit_capacity` | 40 | Max requests per window |
| `rate_limit_window_secs` | 60 | Window duration in seconds |
| `rate_limit_max_retries` | 3 | Retry attempts on 429 errors |

---

## Error Handling

```python
import asyncio
from nbos import BrainOS

async def main():
    try:
        async with BrainOS() as brain:
            agent = brain.agent("assistant")
            result = await agent.ask("Hello")
    except RuntimeError as e:
        print(f"Runtime error: {e}")
    except Exception as e:
        print(f"Error: {e}")

asyncio.run(main())
```

---

## API Reference

### `BrainOS`

Main entry point for BrainOS.

**Constructor:**
```python
BrainOS(api_key=None, base_url=None, model=None)
```

**Methods:**
| Method | Description |
|--------|-------------|
| `agent(name, **options)` | Create a new agent |
| `bus` | Get the underlying Bus |

### `Agent`

LLM-powered agent with tool support. Created via `AgentBuilder` (`.with_X()` chain + `.start()`).

**AgentBuilder Methods (chainable until `.start()`):**
| Method | Description | Returns |
|--------|-------------|---------|
| `with_model(model)` | Set model | `AgentBuilder` |
| `with_prompt(prompt)` | Set system prompt | `AgentBuilder` |
| `with_temperature(temp)` | Set temperature | `AgentBuilder` |
| `with_timeout(secs)` | Set timeout | `AgentBuilder` |
| `with_resilience(**opts)` | Set resilience config | `AgentBuilder` |
| `with_tools(*tools)` | Register one or more tools | `AgentBuilder` |
| `register(*tools)` | Alias for with_tools | `AgentBuilder` |
| `with_hooks(hooks)` | Register lifecycle hooks | `AgentBuilder` |
| `with_plugins(*plugins)` | Register plugins | `AgentBuilder` |
| `with_mcp(namespace, cmd, args)` | Add MCP server | `AgentBuilder` |
| `with_mcp_http(namespace, url)` | Add MCP HTTP server | `AgentBuilder` |
| `with_skills_dir(path)` | Load skills from directory | `AgentBuilder` |
| `start()` | Initialize agent | `Agent` |

**Agent Methods (after `.start()`):**
| Method | Description | Returns |
|--------|-------------|---------|
| `ask(question)` | Run agent | `str` |
| `chat(message)` | Simple chat | `str` |
| `run_simple(message)` | Simple run | `str` |
| `react(task)` | Run with ReAct | `str` |
| `stream(task)` | Stream response | `AsyncIterator` |
| `session` | Session manager | `SessionManager` |
| `tools` | Registered tool names | `list[str]` |
| `config` | Agent configuration | `dict` |

### `BusManager`

Async context manager for Bus lifecycle.

**Constructor:**
```python
BusManager(mode="peer", connect=None, listen=None, peer=None)
```

**Methods:**
| Method | Description |
|--------|-------------|
| `publish_text(topic, payload)` | Publish text message |
| `publish_json(topic, data)` | Publish JSON message |
| `create_publisher(topic)` | Create a publisher |
| `create_subscriber(topic)` | Create a subscriber |
| `create_query(topic)` | Create a query client |
| `create_queryable(topic, handler)` | Create a queryable server |
| `create_caller(name)` | Create a caller client |
| `create_callable(uri, handler)` | Create a callable server |

### `Config`

| Method | Description |
|--------|-------------|
| `discover()` | Auto-discover config files |
| `add_file(path)` | Add config file |
| `add_inline(data)` | Add inline config |
| `load_sync()` | Load configuration |
| `reload_sync()` | Reload configuration |

---

## Examples

### Complete Example with Tools

```python
import asyncio
from nbos import BrainOS, tool

@tool("Add two numbers")
def add(a: int, b: int) -> int:
    return a + b

@tool("Multiply two numbers")
def multiply(a: int, b: int) -> int:
    return a * b

@tool("Get current time")
def get_time() -> dict:
    from datetime import datetime, timezone
    return {"utc": datetime.now(timezone.utc).isoformat()}

async def main():
    async with BrainOS() as brain:
        agent = await (
            brain.agent("assistant")
            .with_tools(add, multiply, get_time)
            .start()
        )
        result = await agent.react("What is 5 + 3? What is 4 * 7?")
        print(result)

asyncio.run(main())
```

### Pub/Sub Example

```python
import asyncio
from nbos import BusManager

async def publisher():
    async with BusManager() as bus:
        await bus.publish_text("events/start", "Hello subscribers!")

async def subscriber():
    async with BusManager() as bus:
        sub = await bus.create_subscriber("events/start")
        msg = await sub.recv_with_timeout_ms(5000)
        print(f"Received: {msg}")
```

### Query/Response Example

```python
import asyncio
from nbos import BusManager

def uppercase(text: str) -> str:
    return text.upper()

async def main():
    async with BusManager() as bus:
        q = await bus.create_queryable("svc/uppercase", uppercase)
        await q.start()

        query = await bus.create_query("svc/uppercase")
        result = await query.query_text("hello world")
        print(result)  # "HELLO WORLD"

asyncio.run(main())
```

---

## Memory

`Memory` is a keyword-ranked store over the same ranking the Rust `FileMemory` uses, so a
file written here loads there and in the app.

```python
from nbos import Memory

memory = Memory().with_max_items(1000)
memory.add("Deploys run from main only.", {"topic": "process"})

memory.search("deploys")                                  # best first, default 5
memory.search("deploys", metadata={"topic": "process"})
memory.save("memories.jsonl")
restored = Memory.load("memories.jsonl")
```

Attach it to an agent and matching items are recalled into the system prompt on each run:

```python
agent = brain.agent("assistant").with_memory(memory, limit=5)
```

Full model: [Memory](Memory).

---

## Related Pages

- [Getting Started](Getting-Started) — Installation and quick start
- [JavaScript Guide](JavaScript-Guide) — JavaScript API documentation
- [Rust Guide](Rust-Guide) — Rust API documentation
- [Configuration](Configuration) — Configuration guide
- [MCP Client](MCP-Client) — MCP client guide
- [Memory](Memory) — Cross-run memory store
- [Extensions](Extensions) — The app's extension platform
- [BSH Desktop App](BSH-Desktop-App) — The application built on this runtime
