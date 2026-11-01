> **Current for v3.0.2.** This page documents the JavaScript binding of BOS. The desktop app built
> on the same runtime is [BSH](BSH-Desktop-App); extensions are [here](Extensions).

# JavaScript API User Guide

This guide provides the complete API for using BrainOS in JavaScript/Node.js. The API mirrors the Python API for a seamless cross-language experience.

---

## Table of Contents

1. [Installation](#installation)
2. [Quick Start](#quick-start)
3. [Core Concepts](#core-concepts)
4. [Agent API](#agent-api)
5. [Tool Registration](#tool-registration)
6. [Hooks](#hooks)
7. [Bus Communication](#bus-communication)
8. [Query/Queryable](#queryqueryable)
9. [Caller/Callable](#callercallable)
10. [Configuration](#configuration)
11. [MCP Client](#mcp-client-model-context-protocol)
12. [Performance and Tracing](#performance-and-tracing)
13. [Resilience Configuration](#resilience-configuration)
14. [TypeScript Support](#typescript-support)
15. [API Reference](#api-reference)
16. [Examples](#examples)

---

## Installation

```bash
npm install @open1s/jsbos
# Or use the alias:
npm install brainos
```

Or build from source:

```bash
cd crates/jsbos
npm install
npm run build
```

---

## Quick Start

```javascript
import { BrainOS, ToolDef } from '@open1s/jsbos';

// Create a tool definition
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

main().catch(console.error);
```

---

## Core Concepts

### BrainOS (Main Entry Point)

The `BrainOS` class manages the lifecycle:

```javascript
const brain = new BrainOS();
await brain.start();
// brain is ready to use
const agent = brain.agent('my-agent');
await brain.stop();
```

### Agent

An `Agent` represents an LLM-powered agent that can use tools:

```javascript
const agent = brain.agent('assistant');
const agent = brain.agent('coder', { systemPrompt: 'You are a coding assistant.' });
```

### Tool

Tools are functions that the LLM can call. Use the `ToolDef` class:

```javascript
// See Tool Registration section for details
```

### Multimodal Content

BrainOS supports multimodal content (images, audio) through the `Content`, `ContentPart`, and `Binary` classes.

#### Creating Content

```javascript
import { Content, ContentPart } from '@open1s/jsbos';

// Simple text content
const textContent = Content.text('What is Python?');

// Single image content
const imageContent = Content.image('https://example.com/photo.jpg');

// Audio from base64 data
const audioContent = Content.audio(base64Data, 'mp3');

// Audio from URL
const audioUrlContent = Content.audioUrl('https://example.com/audio.mp3', 'mp3');

// Multi-part content (text + image + audio)
const multiContent = Content.parts([
    ContentPart.text('Describe this image and audio'),
    ContentPart.image('https://example.com/photo.jpg'),
    ContentPart.audio(base64Data, 'mp3'),
]);
```

#### Using Content with Agent

```javascript
// Send text
const result = await agent.ask('What is Python?');

// Send text with image
const imageContent = Content.parts([
    ContentPart.text('What is in this image?'),
    ContentPart.image('https://example.com/photo.jpg'),
]);
const result = await agent.ask(imageContent);

// Send text with audio
const audioContent = Content.parts([
    ContentPart.text('Transcribe this audio'),
    ContentPart.audio(base64Data, 'wav'),
]);
const result = await agent.ask(audioContent);
```

#### Streaming Response

Stream responses with a callback that receives structured tokens:

```javascript
const result = await agent.stream('Tell me a story', (err, token) => {
    if (err) { console.log('Error:', err.error || err); return; }
    if (!token) return;
    
    // token can be a string or structured object
    if (typeof token === 'string') {
        process.stdout.write(token);
    } else if (token.type === 'Text' && token.text) {
        process.stdout.write(token.text);
    } else if (token.type === 'ReasoningContent' && token.text) {
        process.stderr.write('[thinking] ' + token.text);
    } else if (token.type === 'ToolCall') {
        console.log('Tool:', token.name, token.args);
    } else if (token.type === 'Done') {
        console.log('\n[Stream complete]');
    }
});
```

---

## Agent API

### Creating an Agent

```javascript
// Basic agent
const agent = brain.agent('assistant');

// Agent with custom config
const agent = brain.agent('coder', {
  systemPrompt: 'You are a helpful coding assistant.',
  model: 'nvidia/meta/llama-3.1-8b-instruct',
  baseUrl: 'https://integrate.api.nvidia.com/v1',
  temperature: 0.5,
  timeoutSecs: 180,
});
```

### Fluent Configuration

Use chainable methods to configure the agent:

```javascript
const agent = brain.agent('assistant')
  .model('nvidia/meta/llama-3.1-8b-instruct')
  .temperature(0.3)
  .prompt('You are a math tutor.')
  .timeout(300);

// Add a Bash tool for shell execution
const agentWithBash = brain.agent('assistant')
  .bash('bash', '/path/to/workspace');
```

### Running the Agent

```javascript
// Simple Q&A (no tool use)
const result = await agent.ask('What is Python?');

// Run with tool use enabled
const result = await agent.react('Calculate 2 + 2');

// Streaming response
const result = await agent.stream('Tell me a story', (token) => {
  process.stdout.write(token);
});

// Collect all streaming tokens into a string
const fullResponse = await agent.streamCollect('Tell me a story');
```

### Registering Tools

```javascript
// First create a ToolDef, then register
const toolDef = new ToolDef(
  'add',
  'Add two numbers',
  (args) => args.a + args.b,
  { a: { type: 'integer' }, b: { type: 'integer' } },
  { type: 'object', properties: { a: { type: 'integer' }, b: { type: 'integer' } }}
);

agent.register(toolDef);
agent.register(tool1);
agent.register(tool2);
```

---

## Hooks

Hooks allow you to intercept and react to events during agent execution.

### Using Hooks with BrainOS Agent

```javascript
import { BrainOS, HookEvent } from '@open1s/jsbos';

async function main() {
  const brain = new BrainOS();
  await brain.start();

  const agent = await brain.agent('assistant')
    .hook(HookEvent.BeforeToolCall, (err, ctx) => {
      console.log('[BeforeToolCall]', ctx?.data?.tool_name || 'unknown');
      return 'continue';
    })
    .hook(HookEvent.AfterToolCall, (err, ctx) => {
      console.log('[AfterToolCall]', ctx?.data?.tool_name || 'unknown');
      return 'continue';
    })
    .hook(HookEvent.BeforeLlmCall, (err, ctx) => {
      console.log('[BeforeLlmCall] Starting LLM call');
      return 'continue';
    })
    .hook(HookEvent.AfterLlmCall, (err, ctx) => {
      console.log('[AfterLlmCall] LLM call completed');
      return 'continue';
    })
    .hook(HookEvent.OnError, (err, ctx) => {
      console.log('[OnError]', ctx?.data?.error || 'unknown error');
      return 'continue';
    })
    .start();

  const result = await agent.runSimple('What is 2+2?');
  console.log(result);

  await brain.stop();
}

main().catch(console.error);
```

### Hook Events

| Event | Description |
|-------|-------------|
| `BeforeToolCall` | Fired before a tool is called |
| `AfterToolCall` | Fired after a tool completes |
| `BeforeLlmCall` | Fired before LLM API call |
| `AfterLlmCall` | Fired after LLM API call |
| `OnMessage` | Fired for each message |
| `OnComplete` | Fired when agent completes |
| `OnError` | Fired when an error occurs |

### Hook Decisions

Return a string to control execution:

| Decision | Description |
|----------|-------------|
| `'continue'` | Proceed normally (default) |
| `'abort'` | Abort current operation |
| `'error:message'` | Return an error |

---

## Tool Registration

### Using `ToolDef` Directly

```javascript
import { ToolDef } from '@open1s/jsbos';

function add(args) {
  return args.a + args.b;
}

const addTool = new ToolDef(
  'add',                           // name
  'Add two numbers together',       // description
  add,                             // callback function
  { a: { type: 'integer' }, b: { type: 'integer' } },  // parameters
  {                                 // schema
    type: 'object',
    properties: {
      a: { type: 'integer', description: 'First number' },
      b: { type: 'integer', description: 'Second number' }
    },
    required: ['a', 'b']
  }
);

agent.register(addTool);
```

### Tool with JSON Schema

```javascript
const weatherTool = new ToolDef(
  'get_weather',
  'Get weather information for a city',
  (args) => {
    return JSON.stringify({
      city: args.city,
      temperature: 22,
      unit: 'celsius',
      condition: 'sunny'
    });
  },
  { city: { type: 'string' } },
  {
    type: 'object',
    properties: {
      city: { type: 'string', description: 'City name' }
    },
    required: ['city']
  }
);

agent.register(weatherTool);
```

---

## Bus Communication

The Bus provides pub/sub messaging between components.

### Using BusManager

```javascript
import { BusManager } from '@open1s/jsbos';

const bus = await BusManager.create();
await bus.start();

// Publish
await bus.publishText('my/topic', 'hello');
await bus.publishJson('my/topic', { data: 123 });

// Create publisher
const pub = await bus.createPublisher('output/topic');
await pub.publishText('message');

// Create subscriber
const sub = await bus.createSubscriber('input/topic');
const msg = await sub.recv();

await bus.stop();
```

### Subscriber Patterns

```javascript
const sub = await bus.createSubscriber('my/topic');

// One-shot receive
let msg = await sub.recv();
msg = await sub.recvWithTimeoutMs(5000);

// Get JSON
const data = await sub.recvJsonWithTimeoutMs(5000);

// Callback loop
await sub.run((err, msg) => console.log(`Received: ${msg}`));

// Async iteration
for await (const msg of sub) {
  console.log(msg);
}
```

---

## Query/Queryable

Request-response pattern with timeout support.

### Server Side (Queryable)

```javascript
import { BusManager } from '@open1s/jsbos';

const bus = await BusManager.create();
await bus.start();

const q = await bus.createQueryable('svc/upper', (text) => text.toUpperCase());
await q.start();
```

### Client Side (Query)

```javascript
const query = await bus.createQuery('svc/upper');
const result = await query.ask('hello');  // "HELLO"
const result = await query.ask('hello', 5000);  // with timeout
```

---

## Caller/Callable

RPC-style request-response pattern.

### Server Side (Callable)

```javascript
import { BusManager } from '@open1s/jsbos';

const bus = await BusManager.create();
await bus.start();

const srv = await bus.createCallable('svc/echo', (text) => `echo: ${text}`);
await srv.start();
```

### Client Side (Caller)

```javascript
const caller = await bus.createCaller('svc/echo');
const result = await caller.call('ping');  // "echo: ping"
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

### Using ConfigLoader Class

```javascript
import { ConfigLoader } from '@open1s/jsbos';

const loader = new ConfigLoader();
loader.discover();
loader.addFile('/path/to/config.toml');
loader.addDirectory('/path/to/conf');
loader.addInline({ key: 'value' });

const config = JSON.parse(loader.loadSync());
```

### Environment Variables

- `OPENAI_API_KEY` - API key for OpenAI (or `BOS_API_KEY`)
- `LLM_BASE_URL` - Base URL for LLM API (or `BOS_BASE_URL`)
- `LLM_MODEL` - Model name (or `BOS_MODEL`)

---

## MCP Client (Model Context Protocol)

BrainOS supports MCP for connecting to external tools and services.

### Using MCP Client

```javascript
import { McpClient } from '@open1s/jsbos';

async function main() {
  const client = await McpClient.spawn('npx', ['-y', '@modelcontextprotocol/server-filesystem', '/tmp']);
  await client.initialize();

  const tools = await client.listTools();
  console.log('Available tools:', tools);

  const result = await client.callTool('tool_name', JSON.stringify({ arg: 'value' }));
  console.log(result);

  const prompts = await client.listPrompts();
  const resources = await client.listResources();
}

main().catch(console.error);
```

### Connect via HTTP

```javascript
import { McpClient } from '@open1s/jsbos';

const client = McpClient.connectHttp('http://localhost:3000');
await client.initialize();
const tools = await client.listTools();
```

---

## Performance and Tracing

```javascript
import { BrainOS } from '@open1s/jsbos';

async function main() {
  const brain = new BrainOS({ apiKey: 'sk-...' });
  await brain.start();

  const agent = brain.agent('assistant');
  const metrics = agent.getPerfMetrics();
  console.log('Metrics:', metrics);
  agent.resetPerfMetrics();

  await brain.stop();
}

main().catch(console.error);
```

---

## Resilience Configuration

```javascript
import { Agent } from '@open1s/jsbos';

const agent = await Agent.create({
  name: "assistant",
  model: "gpt-4",
  apiKey: "sk-...",
  // Circuit Breaker
  circuitBreakerMaxFailures: 5,
  circuitBreakerCooldownSecs: 30,
  // Rate Limiter
  rateLimitCapacity: 40,
  rateLimitWindowSecs: 60,
  rateLimitMaxRetries: 3,
  rateLimitRetryBackoffSecs: 1,
  rateLimitAutoWait: true,
});
```

**Circuit Breaker Options:**
| Option | Default | Description |
|--------|---------|-------------|
| `circuitBreakerMaxFailures` | 5 | Failures before opening circuit |
| `circuitBreakerCooldownSecs` | 30 | Seconds before half-open state |

**Rate Limiter Options:**
| Option | Default | Description |
|--------|---------|-------------|
| `rateLimitCapacity` | 40 | Max requests per window |
| `rateLimitWindowSecs` | 60 | Window duration in seconds |
| `rateLimitMaxRetries` | 3 | Retry attempts on 429 errors |
| `rateLimitRetryBackoffSecs` | 1 | Initial backoff duration |
| `rateLimitAutoWait` | true | Auto-wait when rate limited |

---

## TypeScript Support

```typescript
import { BrainOS, Agent, ToolDef } from 'brainos';

const brain = new BrainOS();
await brain.start();

const agent: Agent = brain.agent('assistant');
```

Type definitions are available in `index.d.ts`.

---

## API Reference

### `BrainOS`

| Method | Description |
|--------|-------------|
| `start()` | Initialize BrainOS |
| `stop()` | Shutdown BrainOS |
| `agent(name, options)` | Create a new agent |

### `Agent`

| Method | Description | Returns |
|--------|-------------|---------|
| `model(model)` | Set model | `AgentBuilder` |
| `prompt(prompt)` | Set system prompt | `AgentBuilder` |
| `temperature(temp)` | Set temperature | `AgentBuilder` |
| `timeout(secs)` | Set timeout | `AgentBuilder` |
| `register(toolDef)` | Register a tool | `AgentBuilder` |
| `start()` | Initialize agent | `Promise<Agent>` |
| `ask(question)` | Run agent | `Promise<string>` |
| `react(task)` | Run with ReAct | `Promise<string>` |
| `stream(task, callback)` | Stream response | `Promise<void>` |
| `streamCollect(task)` | Collect stream tokens | `Promise<any[]>` |

### `BusManager`

| Method | Description |
|--------|-------------|
| `BusManager.create(options)` | Create and start BusManager |
| `start()` | Initialize bus |
| `stop()` | Shutdown bus |
| `publishText(topic, payload)` | Publish text message |
| `publishJson(topic, data)` | Publish JSON message |
| `createPublisher(topic)` | Create a publisher |
| `createSubscriber(topic)` | Create a subscriber |
| `createQuery(topic)` | Create a query client |
| `createQueryable(topic, handler)` | Create a queryable server |
| `createCaller(name)` | Create a caller client |
| `createCallable(uri, handler)` | Create a callable server |

### `ToolDef`

```javascript
new ToolDef(name, description, callback, parameters, schema)
```

### `McpClient`

| Method | Description |
|--------|-------------|
| `McpClient.spawn(command, args)` | Spawn an MCP server process |
| `McpClient.connectHttp(url)` | Connect via HTTP URL |
| `initialize()` | Initialize MCP connection |
| `listTools()` | List available tools |
| `callTool(name, argsJson)` | Call a tool |
| `listPrompts()` | List available prompts |
| `listResources()` | List available resources |
| `readResource(uri)` | Read a resource by URI |

---

## Examples

### Complete Example with Tools

```javascript
import { BrainOS, ToolDef } from '@open1s/jsbos';

function add(args) { return args.a + args.b; }
function multiply(args) { return args.a * args.b; }
function getTime(args) { return JSON.stringify({ utc: new Date().toISOString() }); }

async function main() {
  const brain = new BrainOS();
  await brain.start();

  const agent = brain.agent('assistant')
    .register(new ToolDef('add', 'Add two numbers', add,
      { a: { type: 'integer' }, b: { type: 'integer' } },
      { type: 'object', properties: { a: { type: 'integer' }, b: { type: 'integer' } }, required: ['a', 'b'] }
    ))
    .register(new ToolDef('multiply', 'Multiply two numbers', multiply,
      { a: { type: 'integer' }, b: { type: 'integer' } },
      { type: 'object', properties: { a: { type: 'integer' }, b: { type: 'integer' } }, required: ['a', 'b'] }
    ))
    .register(new ToolDef('get_time', 'Get current time', getTime,
      {}, { type: 'object', properties: {} }
    ));

  const result = await agent.react('What is 5 + 3? What is 4 * 7?');
  console.log(result);

  await brain.stop();
}

main().catch(console.error);
```

### Pub/Sub Example

```javascript
import { BusManager } from '@open1s/jsbos';

async function main() {
  const bus = await BusManager.create();
  await bus.start();

  await bus.publishText('events/start', 'Hello subscribers!');

  const sub = await bus.createSubscriber('events/start');
  const msg = await sub.recvWithTimeoutMs(5000);
  console.log(`Received: ${msg}`);

  await bus.stop();
}

main().catch(console.error);
```

---

## Differences from Python API

| Feature | Python | JavaScript |
|---------|--------|------------|
| Tool decorator | `@tool("desc")` | `ToolDef` class |
| Type hints | Native | JSDoc/TypeScript |
| Context manager | `async with` | `await brain.start()/stop()` |
| Async iteration | `async for` | `for await` |
| Class naming | `Subscriber` | `SubscriberWrapper` |

---

## Memory

`Memory` is a keyword-ranked store over the same ranking the Rust `FileMemory` uses, so a
file written here loads there and in the app.

```javascript
import { Memory } from '@open1s/jsbos';

const memory = new Memory().withMaxItems(1000);
memory.add('Deploys run from main only.', { topic: 'process' });

memory.search('deploys');                       // best first, default 5
memory.search('deploys', 5, { topic: 'process' });
memory.save('memories.jsonl');
const restored = Memory.load('memories.jsonl');
```

Attach it to an agent and matching items are recalled into the system prompt on each run:

```javascript
const agent = brain.agent('assistant').withMemory(memory, 5).start();
```

Full model: [Memory](Memory).

---

## Related Pages

- [Getting Started](Getting-Started) — Installation and quick start
- [Python Guide](Python-Guide) — Python API documentation
- [Rust Guide](Rust-Guide) — Rust API documentation
- [Configuration](Configuration) — Configuration guide
- [MCP Client](MCP-Client) — MCP client guide
- [Memory](Memory) — Cross-run memory store
- [Extensions](Extensions) — The app's extension platform
- [BSH Desktop App](BSH-Desktop-App) — The application built on this runtime
