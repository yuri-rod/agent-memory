# Changelog

## Unreleased

- Update bundled SQLite and use Jiff for UTC timestamps. Existing databases retain the same RFC 3339 timestamp format.
- Return MCP tool failures with `isError` inside the tool result for memory saves
  and session summaries.
- Preserve colons in exported Markdown keys during import, keeping distinct keys
  such as `api` and `api:v2` from overwriting one another.

## 0.1.2 - 2026-10-28

- Collect SQLite query results with the standard iterator API, preserving row order
  and error propagation while removing five repeated loops.
- Use the standard I/O error constructor throughout CLI and MCP database calls.
- Cover malformed stored values across pinned, filtered, search and session queries.

## 0.1.1 - 2026-10-27

- Use the explicitly selected or discovered project workspace for MCP storage.
- Import Unicode bullet markers without panicking and report SQLite import/export failures.
- Return the existing entry ID when updating a memory across database connections.
- Report the package version during MCP initialization.
- Add workspace and persistence regressions, plus a runnable temporary-workspace example and precise Markdown import/export and client-configuration limits.
