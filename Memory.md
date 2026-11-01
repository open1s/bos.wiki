# Memory

An agent forgets everything between runs unless something keeps it. BOS ships a memory store in
three places — Rust, Python and JavaScript — with the same ranking, so a memory written by the app
reads the same in a script.

- **Ranking:** keyword overlap first, then recency.
- **Filters:** scope recall to a metadata key/value pair.
- **Persistence:** JSON lines, readable by the Rust `FileMemory` and both bindings.
- **Prompt insertion:** recalled items are appended to the system prompt (`{{memory}}` places them
  explicitly).

---

## Python

```python
from nbos import BrainOS, Memory

memory = Memory.load("memories.jsonl")            # empty if the file is new
memory.add("The staging cluster lives in eu-west-1.", {"topic": "infra"})
memory.add("Deploys run from main only.", {"topic": "process"})

async with BrainOS() as brain:
    agent = brain.agent("assistant").with_memory(memory, limit=5)
    print(await agent.ask("Where is staging?"))
```

`Memory.save("memories.jsonl")` writes the same file back — the JSON-lines format the Rust
`FileMemory` reads and writes, so a store survives the switch between a script and the app.

The high-level `Memory` class is the same store without the file backing:

```python
from nbos import Memory

memory = Memory().with_max_items(1_000)
item = memory.add("Python 3.12 removed distutils.", {"topic": "python"})

memory.search("distutils")                       # best first, default 5
memory.search("distutils", limit=1)              # top hit only
memory.search("python", metadata={"topic": "python"})
memory.all()                                     # oldest first
memory.remove(item["id"])
memory.save("memories.jsonl")                    # JSON lines
restored = Memory.load("memories.jsonl")
```

---

## JavaScript

```javascript
import { BrainOS, Memory } from '@open1s/jsbos';

const memory = Memory.load('memories.jsonl');
memory.add('The staging cluster lives in eu-west-1.', { topic: 'infra' });
memory.withMaxItems(1000);

const brain = new BrainOS();
await brain.start();
const agent = brain
  .agent('assistant')
  .withMemory(memory, 5)
  .start();

console.log(await agent.ask('Where is staging?'));
memory.save('memories.jsonl');
```

---

## Rust

```rust
use agent::{Agent, AgentConfig, FileMemory, InMemoryMemory};
use std::sync::Arc;

let memory = Arc::new(FileMemory::open("memories.jsonl").await.expect("open memory"));

let agent = Agent::from_config(
    AgentConfig::default()
        .name("assistant")
        .model("openai/gpt-4o")
        .api_key(std::env::var("OPENAI_API_KEY").unwrap_or_default()),
)
.with_memory(memory);

agent.remember("Deploys run from main only.").await;
let hits = agent.recall("deploys").await;
println!("{}", agent.recalled_context("deploys").await.unwrap_or_default());
```

`InMemoryMemory::new()` is the same store without a file.

---

## Choosing a store

| Situation | Use |
|---|---|
| One process, short probes | `Memory` / `InMemoryMemory` |
| Memory that must survive a restart | `FileMemory` / `Memory.save` + `Memory.load` |
| Recall scoped to a topic or tenant | A metadata filter (`metadata={"topic": "infra"}`, `MetadataFilter`) |
| Something else entirely (a database, a vector index) | Implement `MemoryStore`; the trait is object-safe and every store is interchangeable |

Files are portable: a `memories.jsonl` written by Python loads in Rust and in the app.
