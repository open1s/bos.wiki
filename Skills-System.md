# Skills System

BrainOS agents can load capabilities from directory-based skill definitions, enabling modular, composable agent behavior.

---

## Overview

Skills are directories containing a `SKILL.md` file with YAML frontmatter and markdown instructions. Skills allow agents to:

- Load domain-specific knowledge on demand
- Follow project-specific conventions
- Access specialized instructions for particular tasks
- Organize capabilities in a discoverable directory structure

---

## Skill Format

```
skills/
├── python-coding/
│   └── SKILL.md
├── api-design/
│   └── SKILL.md
└── database-ops/
    └── SKILL.md
```

Each skill directory contains a `SKILL.md` file:

```markdown
---
name: python-coding
description: Python coding conventions for this project
category: coding
version: 1.0.0
---

# Python Coding Conventions

Your skill instructions here...
```

### Frontmatter Fields

| Field | Required | Description |
|-------|----------|-------------|
| `name` | Yes | Unique skill identifier |
| `description` | Yes | Short description of the skill's purpose |
| `category` | No | Organizational category |
| `version` | No | Semantic version for the skill |

---

## Loading Skills

### Python

```python
from nbos import BrainOS

async with BrainOS() as brain:
    agent = brain.agent("assistant")
    
    # Load skills from a directory
    agent.register_skills_from_dir("/path/to/skills")
    
    # The agent's LLM can now access skill instructions
    result = await agent.ask("Write Python code following our conventions")
```

### Rust

```rust
use agent::{Agent, AgentConfig};

let mut agent = Agent::builder()
    .config(AgentConfig::default().name("assistant"))
    .build()?;

// Load skills from a directory
agent.register_skills_from_dir("/path/to/skills")?;
```

---

## How It Works

1. **Registration** — Skills are loaded from the directory and stored in the agent's skill registry
2. **Discovery** — The agent's LLM receives available skills in its system prompt
3. **On-demand Loading** — The LLM can call `load_skill` to retrieve full skill instructions when needed
4. **Execution** — Skill instructions guide the agent's behavior for specific tasks

This means the agent always knows what skills are available but only loads the full instructions when relevant, keeping context efficient.

---

## Use Cases

- **Project Conventions** — Enforce coding standards per project
- **Domain Knowledge** — Provide specialized knowledge (databases, APIs, frameworks)
- **Workflow Instructions** — Guide agents through multi-step processes
- **Tool Documentation** — Document how to use specific tools effectively

---

## Related Pages

- [Getting Started](Getting-Started) — Installation guide
- [Architecture](Architecture) — System architecture overview
- [API Reference](API-Reference) — Complete API documentation
