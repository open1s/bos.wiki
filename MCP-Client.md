# MCP Client

BrainOS includes a built-in Model Context Protocol (MCP) client for connecting to MCP servers via stdio or HTTP transport.

---

## Overview

MCP (Model Context Protocol) is an open standard for connecting AI agents to external tools and data sources. BrainOS's MCP client supports:

- **Process-based servers** — Spawn local MCP server processes
- **HTTP servers** — Connect to remote MCP servers over HTTP

---

## Python

### Process-based Server

```python
from nbos import McpClient

# Spawn a process-based MCP server
client = await McpClient.spawn(
    "npx",
    ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"]
)
await client.initialize()

# List available tools
tools = await client.list_tools()

# Call a tool
result = await client.call_tool("echo", '{"text": "hello"}')

# Cleanup
await client.shutdown()
```

### HTTP Server

```python
from nbos import McpClient

# Connect to an HTTP MCP server
client = McpClient.connect_http("http://127.0.0.1:8000/mcp")
await client.initialize()

# Use tools
result = await client.call_tool("echo", '{"text": "hello"}')
```

### Register MCP Tools with an Agent

```python
from nbos import BrainOS, McpClient

async with BrainOS() as brain:
    # Connect to MCP server
    client = await McpClient.spawn("npx", ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"])
    await client.initialize()

    # Register MCP tools with agent
    agent = brain.agent("assistant").add_mcp_server(client)
    result = await agent.ask("List files in /tmp")
```

---

## JavaScript

### Process-based Server

```javascript
const { McpClient } = require('brainos');

// Spawn a process-based MCP server
const client = await McpClient.spawn(
    "npx",
    ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"]
);
await client.initialize();

// List tools
const tools = await client.listTools();

// Call a tool
const result = await client.callTool("echo", '{"text": "hello"}');
```

### HTTP Server

```javascript
const { McpClient } = require('brainos');

// Connect to an HTTP MCP server
const client = McpClient.connectHttp("http://127.0.0.1:8000/mcp");
await client.initialize();

// Use tools
const result = await client.callTool("echo", '{"text": "hello"}');
```

---

## HTTP Server Example

Create a simple MCP HTTP server:

```python
# mcp_http_server.py
# Start with: python3 crates/examples/mcp_http_server.py
# Runs on http://127.0.0.1:8000/mcp
```

Run the demo:

```bash
# Start the server
python3 crates/examples/mcp_http_server.py

# JavaScript client demo
node crates/jsbos/examples/mcp_http_agent_demo.js
```

---

## API Reference

### Python

| Method | Description |
|--------|-------------|
| `McpClient.spawn(cmd, args)` | Spawn a process-based MCP server |
| `McpClient.connect_http(url)` | Connect to an HTTP MCP server |
| `client.initialize()` | Initialize MCP connection |
| `client.list_tools()` | List available tools |
| `client.call_tool(name, args)` | Call a tool by name |
| `client.shutdown()` | Shutdown the MCP connection |

### JavaScript

| Method | Description |
|--------|-------------|
| `McpClient.spawn(cmd, args)` | Spawn a process-based MCP server |
| `McpClient.connectHttp(url)` | Connect to an HTTP MCP server |
| `client.initialize()` | Initialize MCP connection |
| `client.listTools()` | List available tools |
| `client.callTool(name, args)` | Call a tool by name |

---

## Related Pages

- [Getting Started](Getting-Started) — Installation guide
- [Configuration](Configuration) — LLM provider configuration
- [Skills System](Skills-System) — Agent skills and capabilities
