# Skills System

A **skill** is a folder with a `SKILL.md`: a name, a description, and instructions the model can
pull in on demand. Instead of stuffing every rule into one system prompt, the agent sees a
catalogue and calls `load_skill` for the one it needs — so the context stays small until the
moment it matters.

```text
skills/
├── python-coding/
│   └── SKILL.md
├── api-design/
│   └── SKILL.md
└── database-ops/
    ├── SKILL.md
    └── runbooks/          # any files the skill wants to ship
        └── failover.md
```

---

## `SKILL.md`

```markdown
---
name: python-coding
description: Python conventions for this repository
category: coding
version: 1.0.0
---

# Python conventions

- Use `ruff` for lint, `pytest` for tests.
- Public functions carry type hints and a docstring.
- Never commit a `.env`.

When a task touches deployment, read `runbooks/failover.md` first.
```

The frontmatter is metadata (name, description, category, version); the body is the instruction
text the model receives when it loads the skill.

---

## Using skills

### Python

```python
agent = brain.agent("assistant").with_skills_dir("/path/to/skills")

# Or hand it one skill directly
agent = brain.agent("assistant").skill("release-notes", "Write the changelog from git log…")
```

### JavaScript

```javascript
const agent = brain.agent('assistant').skillsDir('/path/to/skills');
// or
const agent2 = brain.agent('writer').skill('release-notes', 'Write the changelog from git log…');
```

### Rust

```rust
use std::path::PathBuf;

let mut agent = Agent::from_config(config);
agent.register_skills_from_dir_denying(PathBuf::from("/path/to/skills"), &[])?;
```

The `deny` list is what the caller does *not* want, so a skill added to that directory later is
picked up without anyone opting in.

---

## What the model sees

1. The system prompt lists the available skills — name and description only.
2. The model calls `load_skill` with a name.
3. The tool returns the skill body **and `skill_dir`**, the folder the `SKILL.md` lives in, so the
   model can read bundled files (runbooks, templates, fixtures) that the skill references.

Skill content is cached with a TTL, so a long run does not re-read the disk on every step.

---

## Where the app uses them

BSH shows skills on the **Skills tab** of its extensions pane. Separate from that, an extension
can contribute skills through the `agent.skills.provide` capability: the skills ship inside the
package, and the capability policy decides whether it may contribute them.

Related: [Extensions](Extensions) · [Memory](Memory) · [Architecture](Architecture)
