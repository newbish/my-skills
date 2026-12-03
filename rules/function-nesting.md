# Function & Nesting Guidelines

## Nested Functions

- **Prefer separate functions:** Avoid defining functions inside other functions; place helpers at module scope or as class/private methods instead.
- **Small single-use exception:** A nested helper or closure is fine when it is small (under ~15 lines), not reused elsewhere, and genuinely clearer inline (e.g., a short callback or one-off closure).

## Control-Flow Nesting

- **Keep nesting shallow:** Use early returns, guard clauses, and flat control flow rather than deeply nested `if`/`for`/`try` blocks.
- **Extract when deep or lengthy:** There is no rigid nesting-depth cap, but if logic is nested many levels deep or a nested block grows past ~15 lines, extract it into a well-named helper function.
