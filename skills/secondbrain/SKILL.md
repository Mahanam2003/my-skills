---
name: secondbrain
version: 1.0.0
description: Ingest the current chat into a personal Obsidian wiki. Captures key points, thought process, resources used, and learning progression — then updates session pages, topic pages, entities, index, and log.
author: mahan
tags: [wiki, obsidian, knowledge-management, second-brain]
---

Ingest the current chat session into a personal Obsidian wiki. Captures not just *what* was discussed, but *how* you thought through it, what resources you used, and how it connects to what you already know.

---

## Setup (first-time, per vault)

This skill expects a vault with this structure:

```
vault/
├── wiki/
│   ├── index.md       ← master catalog (required)
│   ├── log.md         ← append-only session log (required)
│   ├── sessions/      ← one page per chat
│   ├── topics/        ← concept/subject pages
│   └── entities/      ← people, places, projects
└── raw/chats/         ← immutable source exports (optional)
```

The vault root should contain a schema file (e.g. `CLAUDE.md` or `AGENTS.md`) that defines your domain, topic areas, and conventions. Read it before doing anything.

---

## When to use

Invoke with `/wiki-ingest` or "log this to the wiki" at the end of any conversation that contains:

- Things you learned or figured out
- Decisions you made
- Projects you worked on
- Resources you used (papers, PDFs, articles, videos)
- Skills you practiced
- Personal life events worth remembering
- Open questions you want to come back to

**Skip** if the chat was purely a one-off with no lasting value (fixing a typo, a single translation, etc.).

---

## Step 1 — Read the vault state

Before writing anything:

```
Read: wiki/index.md
```

This tells you what topics and entities already exist. Do NOT rely on a hardcoded list — always discover the current state from the index. Topics and entities grow over time; the index is the source of truth.

Also read the vault schema file if one exists (CLAUDE.md, AGENTS.md, etc.).

---

## Step 2 — Extract from the conversation

Go through the chat and extract:

### A. Key points
The most important facts, conclusions, or decisions. Not a transcript — synthesis. A 150-message chat might yield 5-8 key points.

### B. Resources used
Any external input the person brought in. **Capture the actual URL or file path — not just a description.** This is what makes resources clickable later.

| Type | How to capture | Result in Obsidian |
|------|---------------|-------------------|
| Web link / URL | `[Page title](https://full-url)` | Clickable link |
| PDF inside the vault | `[[filename.pdf]]` | Opens in Obsidian |
| PDF outside the vault | filename + source URL if available | Filename reference only |
| Course slides (URL) | `[Slides title](https://slides-url)` | Clickable link |
| Dataset (Kaggle etc.) | `[Dataset name](https://kaggle.com/...)` | Clickable link |
| Book or paper | Title + DOI or URL if available | Clickable if URL given |
| Uploaded image/screenshot | Describe what it showed | No link (file not stored) |

**Extracting URLs from the chat:** Scan the conversation for any raw URLs the person pasted. Always capture the full `https://...` — never just "a Kaggle dataset" or "the course slides".

For each resource, also note: *what it was*, *why it was used*, and *what came out of using it*.

**Finding the original Claude chat:** Claude conversations don't have public URLs. Use the `chat_ref` frontmatter field (date + title) to locate the conversation in your raw chat exports (`raw/chats/`). The raw file is the closest thing to a permalink.

### C. Thought process
How did the person approach this? Capture the arc:
- What did they start with / what was the initial question or confusion?
- What did they try or consider?
- What shifted their understanding?
- What did they land on?

This is the most valuable thing to capture. "You started with X, realized Y wasn't working, then tried Z, and ended up with W" is worth 10x more than a list of facts.

### D. Learning progression (for skill/education chats)
If this chat was about learning a skill or working through coursework:
- What did you already know coming in?
- What specific concept or technique was new?
- What did you get wrong before getting it right?
- What's the next thing to learn?

### E. Action items
Things left to do, follow up on, or verify. Use `⬜` checkboxes.

### F. Open questions
Things unresolved. Explicitly mark these — they're valuable for future sessions.

### G. Topics and entities touched
Which existing topics does this chat relate to? Which people, projects, or places were mentioned? Check the index.

---

## Step 3 — Write the session page

Create: `wiki/sessions/YYYY-MM-DD-slug.md`

Use 