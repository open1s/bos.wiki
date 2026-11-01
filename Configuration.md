# Configuration

Two files matter:

| File | For |
|---|---|
| `~/.bos/conf/config.toml` | The runtime: providers, models, the bus |
| `~/.bos/bsh/settings.toml` | The desktop app: preferences, providers, presets, workspaces |

Environment variables override where noted, and no file is required if you pass a model and key
in code.

---

## `~/.bos/conf/config.toml`

### The default model

```toml
[global_model]
api_key = "your-api-key"
base_url = "https://api.openai.com/v1"
model = "gpt-4"
```

### Vendors

A model is `vendor/model`; the prefix selects the vendor block, so a request for
`nvidia/…` uses `[llm.nvidia]`. The prefix is stripped before the vendor API sees it.

```toml
[llm.openai]
api_key = "sk-..."
base_url = "https://api.openai.com/v1"
model = "gpt-4o"

[llm.anthropic]
api_key = "sk-ant-..."
base_url = "https://api.anthropic.com/v1"
model = "claude-3-5-sonnet-latest"
api_mode = "anthropic"          # selects the Anthropic message protocol

[llm.nvidia]
api_key = "nv-..."
base_url = "https://integrate.api.nvidia.com/v1"
model = "nvidia/llama-3.1-nemotron-70b-instruct"

[llm.google]
api_key = "google-api-key"
base_url = "https://generativelanguage.googleapis.com/v1"
model = "gemini-pro"

[llm.openrouter]
api_key = "or-..."
base_url = "https://openrouter.ai/api/v1"
model = "anthropic/claude-3-haiku"
```

A section may also set `api_mode` (`chat` is the default, `responses` for the OpenAI Responses
protocol, `anthropic` for the Anthropic Messages protocol) and `reasoning_effort` for models
that take one. The section name is matched against the model prefix, so `local/my-model` reads
`[llm.local]`.

### Anything OpenAI-compatible

```toml
[llm.local]
api_key = "not-needed"
base_url = "http://127.0.0.1:1234/v1"   # LM Studio, vLLM, llama.cpp server, a gateway
model = "local/my-model"
```

### The bus

```toml
[bus]
mode = "peer"
listen = ["127.0.0.1:7890"]
```

---

## Environment variables

| Variable | Meaning |
|---|---|
| `OPENAI_API_KEY` | The API key, when neither the call nor the config file supplies one. Both bindings read it |
| `RUST_LOG` | Tracing filter (`debug`, `agent=trace`, …) |

There is no `LLM_BASE_URL` / `LLM_MODEL` override: the base URL and model come from the call,
the `config.toml` sections above, or the defaults in the binding.

---

## In code

### Python

```python
brain = BrainOS(api_key="sk-...", base_url="https://api.openai.com/v1", model="gpt-4")
agent = brain.agent("assistant").with_model("gpt-4o").with_temperature(0.2)
```

### JavaScript

```javascript
const brain = new BrainOS({ apiKey: 'sk-...', baseUrl: 'https://api.openai.com/v1', model: 'gpt-4' });
const agent = brain.agent('assistant').model('gpt-4o').temperature(0.2);
```

### Rust

```rust
use agent::{Agent, AgentConfig};

let agent = Agent::from_config(
    AgentConfig::default()
        .name("assistant")
        .model("openai/gpt-4o")
        .api_key(std::env::var("OPENAI_API_KEY")?),
);
```

Or load the file:

```rust
use config::ConfigLoader;

let mut loader = ConfigLoader::new().discover();
let config = loader.load_sync()?;   // serde_json::Value
```

---

## The app

`~/.bos/bsh/settings.toml` holds machine preferences, the provider tree, preset definitions, the
extension inventory and the workspace registry. Per-workspace settings live in
`<workspace>/.bsh/settings/settings.toml`.

- Edit providers in **Settings → Models**; the file is read once per launch.
- Secrets go into the vault (`~/.bos/bsh/.vault.bin`, Argon2id + XChaCha20-Poly1305).
- The app's window can be deep-linked for a specific pane: `bsh --settings=models`.

Spec: [settings](https://github.com/open1s/bos/blob/main/docs/bsh-settings-spec.md).
