# Novel Editorial Agent

A multi-agent AI system that performs structured, publisher-grade editorial review of a book-length manuscript. Built using the Claude API and the Claude Agent SDK, it demonstrates model routing, structured output contracts, tool permissioning, and slash-command interfaces.

---

## How It Works

Three specialised subagents each have defined roles, models, and tool permissions. They work through a manuscript chapter by chapter against a structured story bible, producing consistent, file-based editorial artifacts ready for author review.

### Agents

| Agent | Model | Role |
|---|---|---|
| Chapter Reviewer | Claude Sonnet | Per-chapter critique with line-level citations |
| Trope Scanner | Claude Sonnet | Detects AI writing patterns and clichés |
| Manuscript Reporter | Claude Opus | Cross-chapter synthesis and submission verdict |

### Pipeline

```
Phase 1 (per chapter, parallel)
  ├── Chapter Reviewer  →  critique.md
  └── Trope Scanner     →  trope-flags.md

Phase 2 (once, after all chapters)
  └── Manuscript Reporter  →  publisher-report.md
                               (submission-readiness verdict)
```

---

## Features

- **Model routing** — cheaper Sonnet for per-chapter work, Opus only for final synthesis
- **Tool permissioning** — agents can read manuscript and bible; writes to manuscript are denied
- **Slash commands** — `/edit`, `/manuscript-report`, `/trope-check`, `/edit-status`, `/ask`
- **Structured story bible** — world, magic system, timeline, and character canon files
- **Persistent editorial state** — continuity flags, author questions, and revision log across sessions
- **AI-trope taxonomy** — custom taxonomy of patterns common in AI-assisted writing

---

## Tech Stack

| Component | Technology |
|---|---|
| Orchestration | Claude Code Agent SDK |
| Models | Claude Sonnet 4 + Claude Opus 4 |
| Interface | Slash commands via CLAUDE.md |
| Output format | Markdown (editorial artifacts) |
| State management | File-based (notes/, reviews/) |

---

## Example Output Structure

```
reviews/
  chapter-01-critique.md
  chapter-01-tropes.md
  chapter-02-critique.md
  ...
notes/
  continuity-flags.md
  author-questions.md
  suggested-rewrites.md
  revision-log.md
publisher-report.md        <-- final submission-readiness verdict
```

---

## Screenshots

*Contact me for a walkthrough or to discuss the architecture.*

---

## Source Code

This is a portfolio showcase. The full source code is private as this project has commercial potential.

**Interested in the codebase or a walkthrough?** Reach out via [GitHub](https://github.com/James-Gooch-Git) or [email](mailto:jamesworkgooch@gmail.com).
