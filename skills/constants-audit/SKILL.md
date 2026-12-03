---
name: constants-audit
description: >-
  Use this skill when auditing a codebase or diff for inline magic numbers,
  hardcoded limits, caps, timeouts, or non-obvious defaults; extracting them
  into scoped constants.<ext> files; or creating/updating a CONSTANTS.md index
  linking where project constants are defined.
---

# Constants Audit & Extraction

Audit target code for hidden limits, caps, timeouts, and non-obvious defaults, extract them into properly scoped `constants.<ext>` files, and optionally document them in `CONSTANTS.md`.

## Steps

1. **Check Existing Conventions**
   - Look for an existing `CONSTANTS.md` or established `constants.*` files in the repository.
   - Follow any existing naming/location pattern if already established; otherwise use `constants.<ext>` (e.g., `constants.ts`, `constants.py`).

2. **Scan for Inline Limits & Magic Values**
   - Inspect the target directory or `git diff` for:
     - Result caps and pagination limits (e.g., `LIMIT 100`, `.slice(0, 50)`, `max_results = 25`)
     - Timeouts, intervals, retry counts, and backoff settings
     - Thresholds, buffer sizes, and non-obvious fallback defaults
   - Skip self-evident structural values (e.g., `0`, `1`, `-1`, `100` for percentages, HTTP status codes).

3. **Place Constants at the Narrowest Scope**
   - **Single service / feature / module:** `<module>/constants.<ext>` (or `<module>/constants/`)
   - **Shared across multiple modules:** `<closest-common-ancestor>/constants.<ext>` (or `<closest-common-ancestor>/constants/`)
   - **App-wide:** `<root>/constants.<ext>` (or `<src>/constants.<ext>` / `constants/`)
   - If a scope has many constants or large payloads (e.g., large JSON objects or lookup tables), organize them into a `constants/` folder with well-named files and an index/barrel file (`index.ts`, `__init__.py`, etc.) when idiomatic for the language.

4. **Extract & Annotate**
   - Move each identified value into the appropriate `constants.<ext>` file with a clear name and a concise comment stating:
     - Why the value was chosen / what it bounds.
     - Whether it is a **default** (overridable via config/env/parameter) or a **hard limit**.
   - Update all call sites to import and use the constant.

5. **Update `CONSTANTS.md` (When Present or Requested)**
   - Only create `CONSTANTS.md` if the user asks for it, or update it if it already exists at the project root.
   - Follow [references/constants-template.md](./references/constants-template.md) so every entry links to its exact definition file and line/symbol.

6. **Verify & Report**
   - Run the project's tests, typechecker, or linter to confirm no broken imports or behavior changes.
   - End your final response with a **Constants & Limits Added/Changed** suffix listing each extracted or updated constant, its file link, whether it is a default or hard limit, and its impact.
