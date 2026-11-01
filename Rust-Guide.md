# Rust Guide

The `agent` crate is the engine the Python and JavaScript bindings call. This page is the
shortest path to using it directly: build an agent, give it tools, run it, and attach memory.

- **MSRV:** Rust 1.97
- **Async runtime:** Tokio
- **Crates:** `agent`, `react`, `bus`, `config`, `logging`, `qserde`

---

## Installation

The crates are not published to crates.io yet, so depend on the repository:

```toml
[dependencies]
agent = { git = "https://github.com/open1s/bos", package = "agent" }
tokio = { version = "1", features = ["full"] }
serde_json = "1"
```

Inside a checkout of this repository:

```toml
[dependencies]
agent = { path = "crates/agent" }
bus   = { path = "crates/bus" }
```

---

## Quickstart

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

    println!("{}", agent.run_simple("What is 2 + 2?").await?);
    Ok(())
}
```

Run it: `OPENAI_API_KEY=sk-... cargo run`.

---

## Configuration

`AgentConfig` is a fluent struct:

```rust
let config = AgentConfig::default()
    .name("coder")
    .model("openai/gpt-4o")            // vendor is the prefix before the first '/'
    .base_url("https://api.openai.com/v1")
    .api_key("sk-...")
    .system_prompt("You are a careful Rust reviewer.")
    .temperature(0.2)
    .max_tokens(4096)
    .timeout_secs(180)
    .max_steps(24)
    .parallel_tool_calls(true);
```

Resilience and fallbacks are config too:

```rust
use react::{CircuitBreakerConfig, RateLimiterConfig};

let config = AgentConfig::default()
    .circuit_breaker(CircuitBreakerConfig::default())
    .rate_limit(RateLimiterConfig::default());
```

Or read the same file the bindings read:

```rust
use config::ConfigLoader;

let mut loader = ConfigLoader::new().discover();   // ~/.bos/conf/config.toml
let config = loader.load_sync()?;                  // serde_json::Value
```

See [Configuration](Configuration) for the file's sections.

---

## Tools

```rust
use agent::tools::FunctionTool;
use serde_json::json;
use std::sync::Arc;

let add = FunctionTool::new(
    "add",
    "Add two numbers",
    json!({
        "type": "object",
        "properties": { "a": { "type": "number" }, "b": { "type": "number" } },
        "required": ["a", "b"]
    }),
    |args| {
        let a = args.get("a").and_then(|v| v.as_f64()).unwrap_or(0.0);
        let b = args.get("b").and_then(|v| v.as_f64()).unwrap_or(0.0);
        Ok(json!({ "result": a + b }))
    },
);

let mut agent = Agent::from_config(config);
agent.add_tool(Arc::new(add));

let answer = agent.react("What is 5 + 3?").await?;
```

For tools that await I/O, use `AsyncFunctionTool::from_fn`, or implement `Tool` / `AsyncTool`
yourself and register through a `ToolRegistry` (`register` / `register_async`).

---

## Running

```rust
// One-shot answer, no tools
let reply = agent.run_simple("Explain ownership.").await?;

// ReAct loop: the model may call tools and continue
let reply = agent.react("Add 5 and 3, then double it.").await?;

// Streaming
use futures::StreamExt;
let mut stream = agent.stream("Write a haiku about borrow checkers.");
while let Some(chunk) = stream.next().await {
    match chunk? {
        react::StreamToken::Text(text) => print!("{text}"),
        react::StreamToken::ToolCall { name, .. } => eprintln!("\n[tool] {name}"),
        _ => {}
    }
}
```

---

## Memory

```rust
use agent::{Agent, AgentConfig, FileMemory};
use std::sync::Arc;

let memory = Arc::new(FileMemory::open("memories.jsonl").await?);

let agent = Agent::from_config(config).with_memory(memory);

agent.remember("Deploys run from main only.").await;
let hits = agent.recall("deploys").await;
println!("{}", agent.recalled_context("deploys").await.unwrap_or_default());
```

`InMemoryMemory::new()` is the same store without a file; `MetadataFilter` scopes recall.
Full details: [Memory](Memory).

---

## Skills

```rust
use std::path::PathBuf;

let mut agent = Agent::from_config(config);
agent.register_skills_from_dir_denying(PathBuf::from("./skills"), &[])?;
```

The list you pass is what to **deny**, so later additions to the directory are picked up
automatically. Details: [Skills System](Skills-System).

---

## Hooks

A hook implements the `AgentHook` trait; the registry takes an `Arc` of it.

```rust
use agent::hooks::{AgentHook, HookContext, HookDecision, HookEvent};
use async_trait::async_trait;
use std::sync::Arc;

struct LogToolCalls;

#[async_trait]
impl AgentHook for LogToolCalls {
    async fn on_event(&self, _event: HookEvent, ctx: &HookContext) -> HookDecision {
        if let Some(name) = ctx.get("tool_name") {
            println!("about to call {name}");
        }
        HookDecision::Continue
    }
}

agent
    .hooks()
    .register(HookEvent::BeforeToolCall, Arc::new(LogToolCalls));
```

Events: `BeforeToolCall`, `AfterToolCall`, `BeforeLlmCall`, `AfterLlmCall`, `OnMessage`,
`OnComplete`, `OnError`. A hook returns `HookDecision::Continue` to proceed, or a refusal to
stop the step.

---

## MCP

```rust
use agent::mcp::McpClient;

let client = McpClient::spawn("npx", &["-y", "@modelcontextprotocol/server-filesystem", "/tmp"]).await?;
client.initialize().await?;

for tool in client.list_tools().await? {
    println!("{}", tool.name);
}
```

`McpToolAdapter` turns a server tool into an agent tool. Details: [MCP Client](MCP-Client).

---

## The bus

```rust
use bus::{Publisher, Subscriber};

// Publish
Publisher::new("agents.events").with_session(session)?.publish(&payload)?;

// Subscribe
let subscriber = Subscriber::new("agents.events").with_session(session);
while let Ok(message) = subscriber.recv() {
    println!("{message:?}");
}
```

| Pattern | Types |
|---|---|
| Pub/sub | `Publisher`, `Subscriber` |
| Request/response | `Query`, `Queryable` |
| RPC | `Caller`, `Callable` |

Full shapes: [Architecture](Architecture).

---

## Sessions and metrics

```rust
agent.save_session("session.json")?;
agent.restore_session("session.json")?;

let metrics = agent.metrics();
println!("tools: {}", agent.tool_invocation_count());
println!("last usage: {:?}", agent.last_token_usage());
```

---

## Examples

| File | Shows |
|---|---|
| `crates/agent/examples/quickstart.rs` | The smallest agent |
| `crates/agent/examples/basic_usage.rs` | Vendors, a tool registry, tool calls |
| `crates/agent/examples/demo_hooks_and_plugins.rs` | Hooks and plugins |
| `crates/agent/examples/with_resilience.rs` | Circuit breaker and rate limiter |
| `crates/react/examples/call_llm.rs` | A bare LLM call, no agent |

```bash
OPENAI_API_KEY=sk-... cargo run -p agent --example quickstart
```

---

## Related

[Getting Started](Getting-Started) · [Configuration](Configuration) · [Memory](Memory) ·
[MCP Client](MCP-Client) · [Skills System](Skills-System) · [Architecture](Architecture)
