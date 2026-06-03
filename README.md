# my-skills

A collection of Claude agent skills for personal knowledge management.

---

## Skills

### `/secondbrain`

Ingest any Claude chat into a personal Obsidian wiki — automatically capturing key points, thought process, resources used, and learning progression.

**What it does:**
- Writes a session page summarizing what happened and how you approached it
- Extracts and formats all resources (PDFs, links, datasets) as clickable references
- Updates relevant topic pages with new knowledge and a learning journey timeline
- Updates entity pages (people, projects, places mentioned)
- Keeps `index.md` and `log.md` current so the wiki stays navigable

**What makes it different from regular note-taking:**
- Captures *how* you thought through something, not just the conclusion
- Links resources back to their source URLs so you can return to them
- Splits multi-topic chats across the right pages instead of dumping everything in one place
- Builds a chronological learning journey per topic so you can trace how your understanding developed

---

## Installation

### Cowork (Claude desktop)
Download `secondbrain.skill` and click "Save skill" in Cowork.

### Claude Code / CLI
```bash
# Add this repo to your skills path
npx skills add https://github.com/Mahanam2003/my-skills
```

### Manual
Copy `skills/secondbrain/SKILL.md` into your vault's `.claude/skills/secondbrain/` folder.

---

## Usage

At the end of any meaningful chat, say:
```
/secondbrain
```

The skill reads your vault's `wiki/index.md` to discover existing topics and entities — no hardcoded lists, it adapts as your wiki grows.

---

## Vault structure expected

```
vault/
├── CLAUDE.md or AGENTS.md   ← your schema/domain file
├── wiki/
│   ├── index.md             ← master catalog
│   ├── log.md               ← append-only session log
│   ├── sessions/            ← one page per chat
│   ├── topics/              ← concept/subject pages
│   └── entities/            ← people, places, projects
└── raw/chats/               ← immutable source exports (optional)
```

---

## Based on

The [LLM Wiki pattern](https://github.com/kepano/obsidian-skills) — using an LLM to incrementally build and maintain a persistent, interlinked knowledge base rather than doing RAG over raw files on every query.
