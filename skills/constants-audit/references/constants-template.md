# Project Constants

Index of behavioral constants, limits, and defaults across this project.

## App-Wide

| Constant | Value | Kind | Defined In | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `EXAMPLE_TIMEOUT_MS` | `5000` | Default | [constants.ts](./src/constants.ts) | Default HTTP request timeout; overridable via `REQUEST_TIMEOUT_MS`. |

## `<Module / Service Name>`

| Constant | Value | Kind | Defined In | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| `MAX_RESULTS` | `100` | Default | [constants.ts](./src/services/search/constants.ts) | Caps results returned per query; overridable via `limit` param. |
