# Novel Writing Skill

> **[中文版本](README.zh.md)** | Chinese version available

An end-to-end AI-assisted skill for writing Chinese novels. Covers six major genres — historical, time-travel, urban, romance, horror, and sci-fi.

## Features

- **Full writing pipeline** — world-building → character design → outline → chapter writing → revision → consistency check
- **Genre-specific templates** — tailored workflows for 6 novel types with genre-aware structure templates
- **Progress tracking** — `novel.md` tracks status (planning/writing/revision/complete) for seamless continuation
- **Style system** — predefined style tags (concise, ornate, classical, web-novel) with per-novel style guides
- **AI-native workflow** — each stage pauses for user confirmation before proceeding; no auto-pilot surprises

## Supported Genres

| Genre | Description |
|-------|-------------|
| **Historical** | Set in real historical periods with factual research and period atmosphere |
| **Time-travel** | Modern protagonist transported to another time/ world |
| **Urban** | Modern city settings — workplace, life, relationships |
| **Romance** | Love-driven narrative with emotional tension and character dynamics |
| **Horror** | Fear-driven storytelling through atmosphere and suspense |
| **Sci-fi** | Futuristic or alternate worlds grounded in speculative science |

## Quick Start

Trigger the skill by telling your AI assistant:

> "我想写本小说" / "帮我写一本小说" / "写本穿越小说"

The skill will detect whether you want to start a new novel or continue an existing one, and guide you through the phases step by step.

## Workflow Overview

```
① World-building → ② Character Design → ③ Outline → ④ Chapter Writing → ⑤ Revision → ⑥ Consistency Check
   (confirm)        (confirm)           (confirm)     (confirm)            (confirm)      (done)
```

Each phase produces structured files and pauses for your approval before moving forward.

## Project Structure

Each novel lives in its own directory under `novels/`:

```
novels/
├── [novel-name]/
│   ├── novel.md                  ← Metadata (required)
│   ├── world-building.md         ← World settings (phase ①)
│   ├── characters.md             ← Character cards (phase ②)
│   ├── outline.md                ← Plot outline (phase ③)
│   ├── style-guide.md            ← Writing style reference (optional)
│   ├── consistency-log.md        ← Issues found & fixed (phase ⑥)
│   └── chapters/
│       ├── 001-[chapter-title].md
│       ├── 002-[chapter-title].md
│       └── ...
└── [another-novel]/
    └── ...
```

## Installation

Place the skill directory at:

```
~/.agents/skills/novel-writing/
```

No additional configuration required. Your AI assistant will detect and load the skill automatically when it matches your request.

## Writing Principles

1. **Setting first** — all writing must respect established world-building and character documents
2. **Character-driven** — character behavior follows their personality and background, not plot convenience
3. **Genre-aware** — each genre has different reader expectations; honor them
4. **Consistency over cleverness** — safe writing that respects established logic is better than creative violations
5. **No exposition dumps** — let setting be revealed through plot and dialogue, not author intrusion

## License

Apache 2.0 — see [LICENSE](LICENSE).
