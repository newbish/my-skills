# Enums & Types Organization

## Rule

- **Enums (`enums/`):** Place enums in a dedicated `enums/` directory with well-named files (e.g., `enums/order-status.ts`, `enums/user_role.py`), and re-export them through an index file (`index.ts`, `__init__.py`) where idiomatic for the language.
- **Types (`types/`):** Place standalone or shared types, interfaces, and type aliases in a dedicated `types/` directory with well-named files and an index file (`index.ts`, `__init__.py`) where idiomatic for the language.
- **Scope Placement:** Place each `enums/` or `types/` directory at the narrowest appropriate scope—inside a single feature/service folder when local, at the closest common ancestor directory when shared across modules, or at the project (`src/`) root when app-wide.

## Practical Boundaries

- **Existing Conventions:** If a repository already uses an established structure for types or enums, follow that local convention unless refactoring.
- **Private/Inline Helpers:** Tiny, unexported types used only inside a single file may stay local unless they grow or are shared elsewhere.
