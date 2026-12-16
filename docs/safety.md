# Safety model

The server is read-only unless you opt in to writes.

| `MCP_READ_ONLY` | `MCP_ALLOW_DESTRUCTIVE` | Tools available |
| --- | --- | --- |
| `true` (default) | either | Read-only tools only. |
| `false` | `false` (default) | Read-only tools and non-destructive writes. |
| `false` | `true` | All tools, including destructive ones. |

- Tools that a setting leaves out are not registered, so a client can neither
  see them nor call them.
- The non-destructive write tools are `bdp_create_dataset`, `bdp_update_dataset`,
  `bdp_update_point` and `bdp_update_measurement_value`. The only destructive
  tool is `bdp_delete_dataset`.
- `bdp_graphql_query` rejects GraphQL mutations and subscriptions whatever the
  flags say. The only mutation the server ever sends is the fixed `updatePoint`
  inside `bdp_update_point`.
- Every tool carries MCP `readOnlyHint` and `destructiveHint` annotations so
  clients can ask you to confirm before a write.

These gates do not replace BDP permissions or confirmation in your client. Give
the server's credential only the BDP access it needs.

## For tool authors

Register every tool through `registerSafeTool` with explicit `readOnlyHint` and
`destructiveHint` annotations. The server trusts them, so classify each handler
accurately. A tool cannot be both read-only and destructive. See
[Adding a tool](adding-a-tool.md) and
[ADR 0004](adr/0004-write-safety.md) for the reasoning.
