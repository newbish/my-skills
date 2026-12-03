# One Class Per File

## Scope

Apply this standard to **JavaScript / TypeScript, Python, C#, and Java**.

## Rule

- Define **at most one public/exported class per file**.
- Name the file after the class, following the repository's existing naming convention (e.g., `UserService.ts`, `user_service.py`, `UserService.cs`, `UserService.java`).
- When adding a new class, place it in its own dedicated file rather than appending it to an existing file that already defines a class.

## Practical Boundaries

- **Closely coupled types:** Interfaces, type aliases, small DTOs/records, or a private/nested helper class that only serves that file's primary class may live alongside it unless they become independently reused elsewhere.
- **Existing codebases:** If the repository intentionally groups multiple classes in one file, follow that local convention when making small edits rather than doing unrequested file splits—unless you are creating new classes or refactoring.
- **Other languages:** Do not force this rule on languages where multi-type files are idiomatic (e.g., Go structs, Rust modules) unless the project already follows it.
