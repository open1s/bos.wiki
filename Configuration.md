# Configuration

BrainOS supports flexible configuration through TOML/YAML files, environment variables, and programmatic options.

---

## Config File

Create `~/.bos/conf/config.toml`:

### LLM Provider

```toml
[global_model]
api_key = "your-api-key"
base_url = "https://api.openai.com/v1"
model = "gpt-4"

# Or use NVIDIA NIM
[global_model]
api_key = "nv-..."
base_url = "https://api.nvidia.com/v"
model = "nvidia/llama-3.1-nemotron-70b-instruct"
```

### Bus Configuration

```toml
[bus]
mode = "peer"
listen = ["127.0.0.1:7890"]
```

---

## Environment Variables

Override config via environment variables:

```bash
export OPENAI_API_KEY="sk-..."
export LLM_BASE_URL="https://api.openai.com/v1"
export LLM_MODEL="gpt-4"
```

| Variable | Description |
|----------|-------------|
| `OPENAI_API_KEY` | API key for OpenAI-compatible providers |
| `LLM_BASE_URL` | Base URL for the LLM API |
| `LLM_MODEL` | Model identifier |
| `BOS_CONFIG_PATH` | Path to custom config file |

---

## Programmatic Configuration

### Python

```python
from nbos import BrainOS

# Via constructor
brain = BrainOS(
    api_key="sk-...",
    base_url="https://api.openai.com/v1",
    model="gpt-4"
)

# Or auto-discover from config file
brain = BrainOS()  # Uses ~/.bos/conf/config.toml
```

### JavaScript

```javascript
const { BrainOS } = require('brainos');

const brain = new BrainOS({
    apiKey: "sk-...",
    baseUrl: "https://api.openai.com/v1",
    model: "gpt-4"
});
```

### Rust

```rust
use agent::AgentBuilder;

// From TOML string
let toml = r#"
    name = "assistant"
    model = "gpt-4"
    base_url = "https://api.openai.com/v1"
    api_key = "sk-..."
"#;
let builder = AgentBuilder::from_toml(toml)?;

// From file
let builder = AgentBuilder::from_file("~/.bos/conf/config.toml")?;

// Programmatic
use agent::{Agent, AgentConfig};
let config = AgentConfig::default()
    .name("assistant")
    .model("gpt-4")
    .api_key("your-api-key");
let agent = Agent::builder().config(config).build()?;
```

---

## Auto-Discovery

`ConfigLoader.discover()` automatically searches for configuration in:

1. `~/.bos/conf/config.toml` (user-wide)
2. `./.bos/config.toml` (project-local)
3. Environment variables (overrides all file config)

---

## Related Pages

- [Getting Started](Getting-Started) — Installation and quick start
- [MCP Client](MCP-Client) — MCP server configuration
- [Architecture](Architecture) — System architecture overview
