# Rust API User Guide

This guide provides the complete API for using BrainOS in Rust. The API is designed to match the Python and JavaScript APIs for a seamless cross-language experience.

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
9. [Configuration](#configuration)
10. [Hooks, Plugins, and Sessions](#hooks-plugins-and-sessions)
11. [Resilience Configuration](#resilience-configuration)
12. [API Reference](#api-reference)
13. [Examples](#examples)

---

## Installation

Add to your `Cargo.toml`:

```toml
[dependencies]
agent = { path = "../crates/agent" }
bus = { path = "../crates/bus" }
config = { path = "../crates/config" }
tokio = { workspace = true, features = ["full"] }
serde = { workspace = true }
serde_json = { workspace = true }
```

---

## Quick Start

### Using AgentBuilder (TOML-based, Recommended)

```rust
use agent::AgentBuilder;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let toml = r#"
        name = "assistant"
        model = "nvidia/meta/llama-3.1-8b-instruct"
        base_url = "https://integrate.api.nvidia.com/v1"
        api_key = "your-api-key"
    "#;

    let builder = AgentBuilder::from_toml(toml)?;
    let agent = builder.build(None).await?;

    let result = agent.run_simple("What is 42 + 58?").await?;
    println!("{}", result);

    Ok(())
}
```

### Using AgentConfig Directly

```rust
use agent::{Agent, AgentConfig};
use agent::llm::LlmProvider;
use agent::llm::openai::OpenAiClient;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let config = AgentConfig::default()
        .name("assistant")
        .model("nvidia/meta/llama-3.1-8b-instruct");

    let provider = LlmProvider::new();
    provider.register_vendor("openai", Box::new(OpenAiClient::new(
        "https://api.openai.com/v1",
        "sk-...".to_string(),
    )));

    let agent = Agent::new(config, Arc::new(provider));

    let result = agent.run_simple("What is 42 + 58?").await?;
    println!("{}", result);

    Ok(())
}
```

---

## Core Concepts

### AgentBuilder (TOML-based)

The recommended way to create an Agent:

```rust
use agent::AgentBuilder;

let builder = AgentBuilder::from_toml(toml_str)?;
// Or from a file:
let builder = AgentBuilder::from_file("/path/to/config.toml")?;

// Add tools
builder = builder.with_tool(Arc::new(MyTool));

// Build the agent
let agent = builder.build(None).await?;
```

### Agent

The main component that powers AI interactions:

```rust
use agent::{Agent, AgentConfig};

let config = AgentConfig::default()
    .name("assistant")
    .system_prompt("You are a helpful assistant.");

let agent = Agent::new(config, llm_provider);
```

### Tool

Implement the `Tool` trait:

```rust
use agent::{Tool, ToolDescription};
use async_trait::async_trait;
use serde_json::Value;

struct Calculator;

#[async_trait]
impl Tool for Calculator {
    fn name(&self) -> &str { "calculator" }

    fn description(&self) -> ToolDescription {
        ToolDescription {
            short: "Evaluate a mathematical expression".to_string(),
            parameters: "expression: string".to_string(),
        }
    }

    fn json_schema(&self) -> Value {
        serde_json::json!({
            "type": "object",
            "properties": {
                "expression": {
                    "type": "string",
                    "description": "Math expression to evaluate"
                }
            },
            "required": ["expression"]
        })
    }

    async fn execute(&self, args: &Value) -> Result<Value, agent::ToolError> {
        let expr = args.get("expression")
            .and_then(|v| v.as_str())
            .unwrap_or("");
        let result = eval::eval(expr).map_err(|e| agent::ToolError::ExecutionFailed(e.to_string()))?;
        Ok(serde_json::json!({ "result": result }))
    }
}
```

---

## Agent API

### Creating an Agent

```rust
use agent::{Agent, AgentConfig};

// Basic agent
let config = AgentConfig::default();
let agent = Agent::builder()
    .config(config)
    .build()?;

// With custom settings
let config = AgentConfig::default()
    .name("coder")
    .model("gpt-4")
    .system_prompt("You are a helpful coding assistant.")
    .temperature(0.5)
    .timeout(std::time::Duration::from_secs(180));

let agent = Agent::builder()
    .config(config)
    .build()?;
```

### Running the Agent

```rust
// Simple Q&A (no tool use)
let result = agent.run_simple("What is Python?").await?;

// Run with tool use (ReAct)
let result = agent.react("Calculate 2 + 2").await?;

// Streaming response
let mut stream = agent.stream("Tell me a story").await?;
while let Some(token) = stream.next().await {
    print!("{}", token);
}
```

---

## Tool Registration

### Registering Tools

```rust
use agent::tools::ToolRegistry;
use std::sync::Arc;

let mut registry = ToolRegistry::new();
registry.add(Arc::new(MyTool)).await?;
```

### MCP Tools (Model Context Protocol)

```rust
use agent::McpClient;

let mcp_client = Arc::new(McpClient::new());
agent.register_mcp_tools(mcp_client.clone()).await?;

// With namespace
agent.register_mcp_tools_with_namespace(mcp_client, "mcp").await?;
```

### Remote Agent Tools

```rust
use bus::Session;

agent.add_remote_agent_tool(
    "remote_assistant",
    "tcp://localhost:5555".to_string(),
    Arc::new(session),
).await?;
```

### Skills Loading

```rust
use std::path::PathBuf;

agent.register_skills_from_dir(PathBuf::from("/path/to/skills"))?;

// Get skill schemas for LLM
let schemas = agent.get_skills_schemas();
let content = agent.get_skills_content();
```

---

## Bus Communication

### Creating a Bus

```rust
use bus::{Bus, BusConfig};

let config = BusConfig::default()
    .mode("peer");
let bus = Bus::create(config).await?;
```

### Publisher & Subscriber

```rust
// Publish
let publisher = bus.create_publisher("my/topic").await?;
publisher.publish_text("hello").await?;
publisher.publish_json(serde_json::json!({"key": "value"})).await?;

// Subscribe
let subscriber = bus.create_subscriber("my/topic").await?;
let msg = subscriber.recv().await?;
let msg = subscriber.recv_with_timeout(Duration::from_millis(5000)).await?;

// Callback loop
subscriber.run(|msg| async move {
    println!("Received: {}", msg);
}).await?;
```

---

## Query/Queryable

### Server Side (Queryable)

```rust
use bus::{Bus, BusConfig, Queryable};

fn upper_handler(text: &str) -> String {
    text.to_uppercase()
}

let bus = Bus::create(BusConfig::default()).await?;
let queryable = bus.create_queryable("svc/upper").await?;
queryable.set_handler(upper_handler);
queryable.start().await?;
```

### Client Side (Query)

```rust
use bus::{Bus, BusConfig, Query};

let bus = Bus::create(BusConfig::default()).await?;
let query = bus.create_query("svc/upper").await?;

let result = query.query_text("hello").await?;  // "HELLO"
let result = query.query_text_timeout_ms("hello", 5000).await?;
```

---

## Caller/Callable

### Server Side (Callable)

```rust
use bus::{Bus, BusConfig, Callable};

fn echo_handler(text: &str) -> String {
    format!("echo: {}", text)
}

let bus = Bus::create(BusConfig::default()).await?;
let callable = bus.create_callable("svc/echo").await?;
callable.set_handler(echo_handler);
callable.start().await?;
```

### Client Side (Caller)

```rust
use bus::{Bus, BusConfig, Caller};

let bus = Bus::create(BusConfig::default()).await?;
let caller = bus.create_caller("svc/echo").await?;
let result = caller.call_text("ping").await?;  // "echo: ping"
```

---

## Configuration

### Using Config Files

BrainOS looks for config in:
- `~/.bos/conf/config.toml`
- `./conf/config.toml`

Example config:
```toml
[global_model]
api_key = "your-api-key"
base_url = "https://integrate.api.nvidia.com/v1"
model = "nvidia/meta/llama-3.1-8b-instruct"
```

### Using ConfigLoader

```rust
use config::ConfigLoader;

let loader = ConfigLoader::new();
loader.discover();
let config = loader.load_sync()?;
```

### Environment Variables

- `BOS_API_KEY` - API key for LLM
- `BOS_BASE_URL` - Base URL for LLM API
- `BOS_MODEL` - Model name

---

## Hooks, Plugins, and Sessions

### Hooks

```rust
use agent::{Agent, AgentConfig, HookEvent};
use agent::hooks::{HookContext, HookDecision};
use std::sync::Arc;

let mut agent = Agent::builder()
    .config(config)
    .registry(registry)
    .build()?;

agent.hooks().register(HookEvent::BeforeToolCall, |ctx| {
    let tool_name = ctx.get::<String>("tool_name").unwrap_or_default();
    println!("Before tool call: {}", tool_name);
    HookDecision::Continue
});

agent.hooks().register(HookEvent::AfterToolCall, |ctx| {
    let tool_name = ctx.get::<String>("tool_name").unwrap_or_default();
    println!("After tool call: {}", tool_name);
    HookDecision::Continue
});

let result = agent.run_simple("Hello").await?;
```

### Session Management

```rust
use agent::{Agent, AgentConfig};

// Save session
agent.save_message_log("/tmp/session.json")?;

// Later, restore session
// agent.restore_message_log("/tmp/session.json")?;

let result = agent.run_simple("Hello").await?;
```

---

## Resilience Configuration

```rust
use agent::{Agent, AgentConfig};
use react::{CircuitBreakerConfig, RateLimiterConfig};
use std::time::Duration;

let config = AgentConfig::default()
    .name("assistant")
    .model("gpt-4")
    .circuit_breaker(CircuitBreakerConfig {
        max_failures: 5,
        cooldown: Duration::from_secs(30),
    })
    .rate_limit(RateLimiterConfig {
        capacity: 40,
        window: Duration::from_secs(60),
        max_retries: 3,
        retry_backoff: Duration::from_secs(1),
        auto_wait: true,
    });
```

**Circuit Breaker Options:**
| Field | Default | Description |
|-------|---------|-------------|
| `max_failures` | 5 | Failures before opening circuit |
| `cooldown` | 30s | Seconds before half-open state |

**Rate Limiter Options:**
| Field | Default | Description |
|-------|---------|-------------|
| `capacity` | 40 | Max requests per window |
| `window` | 60s | Window duration |
| `max_retries` | 3 | Retry attempts on 429 errors |
| `retry_backoff` | 1s | Initial backoff duration |
| `auto_wait` | true | Auto-wait when rate limited |

---

## API Reference

### `Agent`

| Method | Description |
|--------|-------------|
| `run_simple(task)` | Simple conversation |
| `react(task)` | Run with ReAct reasoning |
| `stream(task)` | Stream response |
| `add_remote_agent_tool(...)` | Add a remote agent as a tool |
| `register_mcp_tools(...)` | Register MCP tools |
| `register_skills_from_dir(path)` | Load skills from directory |
| `get_skills_schemas()` | Get skill schemas for LLM |
| `save_session(path)` | Save agent session to file |
| `restore_session(path)` | Restore session from file |

### `AgentConfig`

| Field | Default | Description |
|-------|---------|-------------|
| `name` | `"agent"` | Agent name |
| `model` | `"gpt-4"` | Model name |
| `base_url` | `"https://api.openai.com/v1"` | API base URL |
| `api_key` | `""` | API key |
| `system_prompt` | `"You are a helpful assistant."` | System prompt |
| `temperature` | `0.7` | Sampling temperature |
| `timeout_secs` | `60` | Request timeout |
| `max_steps` | `10` | Maximum ReAct steps |

### `Bus`

| Method | Description |
|--------|-------------|
| `create(config)` | Create a new bus |
| `publish_text(topic, payload)` | Publish text |
| `publish_json(topic, data)` | Publish JSON |
| `create_publisher(topic)` | Create publisher |
| `create_subscriber(topic)` | Create subscriber |
| `create_query(topic)` | Create query client |
| `create_queryable(topic)` | Create queryable server |
| `create_caller(name)` | Create caller client |
| `create_callable(uri)` | Create callable server |

### `Tool` Trait

| Method | Description |
|--------|-------------|
| `name()` | Tool name |
| `description()` | Tool description |
| `json_schema()` | JSON schema |
| `execute(args)` | Execute tool |

---

## Examples

### Complete Example with Tools

```rust
use agent::{Agent, AgentConfig, Tool, ToolDescription, ToolError, tools::ToolRegistry};
use async_trait::async_trait;
use serde_json::Value;
use std::sync::Arc;

struct AddTool;

#[async_trait]
impl Tool for AddTool {
    fn name(&self) -> &str { "add" }
    fn description(&self) -> ToolDescription {
        ToolDescription {
            short: "Add two numbers".to_string(),
            parameters: "a: integer, b: integer".to_string(),
        }
    }
    fn json_schema(&self) -> Value {
        serde_json::json!({
            "type": "object",
            "properties": {
                "a": { "type": "integer" },
                "b": { "type": "integer" }
            },
            "required": ["a", "b"]
        })
    }
    async fn execute(&self, args: &Value) -> Result<Value, ToolError> {
        let a = args.get("a").and_then(|v| v.as_i64()).unwrap_or(0);
        let b = args.get("b").and_then(|v| v.as_i64()).unwrap_or(0);
        Ok(serde_json::json!({ "result": a + b }))
    }
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let config = AgentConfig::default()
        .name("assistant")
        .model("nvidia/meta/llama-3.1-8b-instruct");

    let mut registry = ToolRegistry::new();
    registry.add(Arc::new(AddTool)).await?;

    let agent = Agent::builder()
        .config(config)
        .registry(registry)
        .build()?;

    let result = agent.react("What is 5 + 3?").await?;
    println!("{}", result);

    Ok(())
}
```

### Pub/Sub Example

```rust
use bus::{Bus, BusConfig};
use std::time::Duration;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let bus = Bus::create(BusConfig::default()).await?;

    let publisher = bus.create_publisher("events/start").await?;
    publisher.publish_text("Hello subscribers!").await?;

    let subscriber = bus.create_subscriber("events/start").await?;
    let msg = subscriber.recv_with_timeout(Duration::from_secs(5)).await?;
    println!("Received: {}", msg);

    Ok(())
}
```

### Query/Response Example

```rust
use bus::{Bus, BusConfig, Query, Queryable};

fn uppercase(text: &str) -> String {
    text.to_uppercase()
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let bus = Bus::create(BusConfig::default()).await?;

    let queryable = bus.create_queryable("svc/uppercase").await?;
    queryable.set_handler(uppercase);
    queryable.start().await?;

    let query = bus.create_query("svc/uppercase").await?;
    let result = query.query_text("hello world").await?;
    println!("{}", result);  // "HELLO WORLD"

    Ok(())
}
```

---

## Differences from Python/JavaScript

| Feature | Python | JavaScript | Rust |
|---------|--------|------------|------|
| Tool decorator | `@tool()` | `ToolDef` class | `Tool` trait |
| Agent builder | `.with_model()` | `.withModel()` | `Agent::builder()` |
| Context manager | `async with` | `await start()/stop()` | `await` |
| Tool callback | `callback(args)` | `callback(args)` | `async fn execute(args)` |
| Error handling | `Exception` | `Error` | `Result<T, E>` |

---

## Async Runtime

BrainOS uses Tokio as its async runtime:

```rust
#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Your code here
    Ok(())
}
```

---

## Related Pages

- [Getting Started](Getting-Started) — Installation and quick start
- [Python Guide](Python-Guide) — Python API documentation
- [JavaScript Guide](JavaScript-Guide) — JavaScript API documentation
- [Configuration](Configuration) — Configuration guide
- [MCP Client](MCP-Client) — MCP client guide
