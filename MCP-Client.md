# MCP Client

[Model Context Protocol](https://modelcontextprotocol.io/) servers give an agent tools,
resources and prompts that live outside your code. BOS ships a client for them in all three
languages, over **stdio** and **HTTP**.

---

## Python

```python
from nbos import McpClient

# A process-based server
client = await McpClient.spawn(
    "npx", ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"]
)
await client.initialize()

tools = await client.list_tools()
result = await client.call_tool("echo", '{"text": "hello"}')

# Or an HTTP server
client = McpClient.connect_http("http://127.0.0.1:8000/mcp")
await client.initialize()
```

### Give the tools to an agent

```python
async with BrainOS() as brain:
    agent = (
        brain.agent("assistant")
        .with_mcp("fs", "npx", ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"])
        .with_mcp_http("docs", "http://127.0.0.1:8000/mcp")
    )
    print(await agent.ask("List the files in /tmp"))
```

Tools are namespaced `namespace_toolname` (an underscore, because that is all OpenAI-compatible
function names allow).

---

## JavaScript

```javascript
import { McpClient } from '@open1s/jsbos';

const client = await McpClient.spawn('npx', ['-y', '@modelcontextprotocol/server-filesystem', '/tmp']);
await client.initialize();

const tools = await client.listTools();
const result = await client.callTool('echo', '{"text": "hello"}');

const httpClient = McpClient.connectHttp('http://127.0.0.1:8000/mcp');
await httpClient.initialize();
```

### Give the tools to an agent

```javascript
const agent = brain
  .agent('assistant')
  .mcp('fs', 'npx', ['-y', '@modelcontextprotocol/server-filesystem', '/tmp'])
  .mcpHttp('docs', 'http://127.0.0.1:8000/mcp')
  .start();
```

---

## Rust

```rust
use agent::mcp::McpClient;

let client = McpClient::spawn(
    "npx",
    &["-y", "@modelcontextprotocol/server-filesystem", "/tmp"],
)
.await?;
client.initialize().await?;

let tools = client.list_tools().await?;
let reply = client.call_tool("echo", serde_json::json!({ "text": "hello" })).await?;
```

`McpToolAdapter` wraps a server tool as a native agent tool (it takes the client, the name to
register locally, and the server-side tool name). The same client backs the app's MCP panes.

---

## What maps to what

| MCP concept | Becomes |
|---|---|
| **Tool** | An agent tool, called through the normal tool path (policy, sandbox, metrics) |
| **Resource** | Readable content the host can pull on demand |
| **Prompt** | A prompt the host can offer to the model |

---

## In the app

- **Settings → MCP** lists the servers the harness knows about.
- An extension can wrap an existing server as a package with the **`mcp` runtime** — copy
  [`examples/extensions/mcp-echo`](https://github.com/open1s/bos/tree/main/examples/extensions/mcp-echo).
  That way the server's tools sit behind the extension capability policy and audit log.

---

## Trying it without a real server

```bash
# A minimal MCP HTTP server used by the examples
python3 crates/examples/mcp_http_server.py
# serves on http://127.0.0.1:8000/mcp
```

More examples:
[`crates/examples/mcp_demo.py`](https://github.com/open1s/bos/blob/main/crates/examples/mcp_demo.py),
[`crates/jsbos/examples/mcp_http_agent_demo.js`](https://github.com/open1s/bos/tree/main/crates/jsbos/examples).
