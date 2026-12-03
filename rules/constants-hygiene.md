# Constants & Limits Hygiene

## Placement & Organization

- Define behavioral constants—such as result caps, pagination limits, timeouts, retry counts, thresholds, and non-obvious defaults—in a dedicated `constants.<ext>` file (matching the language, e.g., `constants.ts`, `constants.py`) rather than inline in business logic.
- When a scope has many constants or large constant values (such as large JSON objects or lookup tables), split them into a `constants/` directory with well-named files (e.g., `constants/limits.ts`, `constants/defaults.py`) and re-export via an index file (`index.ts`, `__init__.py`) where idiomatic for the language.
- If the repository already uses a different established constants convention, follow it.
- Place each `constants.<ext>` file or `constants/` directory at the narrowest appropriate scope:
  - **Single service / feature / module:** inside that directory.
  - **Shared across multiple modules:** in the **closest common ancestor directory**.
  - **App-wide:** at the project root (or `src/` root).
- Add a brief comment on each constant explaining **why** that value exists and whether it is a **default** (overridable via parameter, config, or env) or a **hard limit**.

## `CONSTANTS.md` Index

- If the project already has a `CONSTANTS.md` file (or the user asks for one), keep it updated with links to where each constant is defined whenever constants are added, moved, or changed.
- Do **not** create `CONSTANTS.md` unasked in projects that do not already have one.

## Completion Suffix (Required When Constants Change)

Whenever your changes add or modify any constant, limit, cap, timeout, threshold, or non-obvious default (whether in a `constants.<ext>` file or inline), append the following section at the end of your final response. Omit this section if no constants or limits were added or changed.

```markdown
### Constants & Limits Added/Changed
- `MAX_RESULTS = 100` ([constants.ts:12](file:///abs/path/constants.ts#L12)) — **Default** (overridable via `limit` param). Caps query results per page to bound memory usage.
```
