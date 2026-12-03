<img src="assets/icon.svg" width="64" height="64" alt="">

# my-skills

Personal collection of Antigravity rules and skills for software development.

## Contents

### Rules
- [constants-hygiene.md](./rules/constants-hygiene.md) — Always-on rule enforcing scoped `constants.<ext>` files, opt-in `CONSTANTS.md` updates, and a **Constants & Limits Added/Changed** completion suffix whenever behavioral constants or limits are touched.
- [one-class-per-file.md](./rules/one-class-per-file.md) — Always-on rule enforcing one class per file for JS/TS, Python, C#, and Java.
- [database-naming.md](./rules/database-naming.md) — Always-on rule enforcing lowercase `snake_case` for database tables/columns while keeping application code language-idiomatic.
- [function-nesting.md](./rules/function-nesting.md) — Always-on guideline discouraging nested functions (outside small <15-line single-use helpers) and deep/lengthy control-flow nesting.
- [docker-base-images.md](./rules/docker-base-images.md) — Always-on rule preferring Debian-based Docker images for new containers while preserving existing repo base images.
- [enums-and-types.md](./rules/enums-and-types.md) — Always-on rule organizing enums into `enums/` and types into `types/` directories with well-named files and idiomatic index files.

### Skills
- [constants-audit](./skills/constants-audit/SKILL.md) — On-demand workflow to scan a codebase or diff for inline magic numbers/limits, extract them into scoped `constants.<ext>` files, and create or update `CONSTANTS.md`.

## Installation

### Global (Cross-LLM: Gemini, Claude Code, Codex, Grok Build, VS Code / `.agents`)
Run the sync script whenever you add or edit rules in `rules/` or skills in `skills/`:
```bash
./scripts/sync-global.sh
```
This generates a combined [AGENTS.md](./AGENTS.md) from `rules/*.md` and links rules + skills globally to:
- `~/.agents/` (`AGENTS.md` + `skills/`) — cross-agent standard (Grok Build, VS Code, `skills` CLI)
- `~/.claude/` (`CLAUDE.md` + `skills/`) — Claude Code
- `~/.codex/` (`AGENTS.md` + `skills/`) — OpenAI Codex
- `~/.gemini/config/` (`GEMINI.md` + `skills.json`) — Gemini / Antigravity

### Per-Project
- Copy or symlink `rules/*.md` into `.agents/rules/` (or reference [AGENTS.md](./AGENTS.md)).
- Copy or symlink `skills/<name>` into `.agents/skills/<name>`.
