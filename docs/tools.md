# Tools

Every tool name starts with `bdp_` so it doesn't clash with tools from other
servers.

## Read tools (always available)

| Area | Tools |
| --- | --- |
| Spatial hierarchy | `bdp_list_organizations`, `bdp_list_sites`, `bdp_list_buildings`, `bdp_list_floors`, `bdp_list_spaces`, `bdp_get_entity` (any one item by ID) |
| Equipment and sources | `bdp_list_devices`, `bdp_list_device_groups`, `bdp_list_sources`, `bdp_list_event_hubs` |
| Values | `bdp_get_measurement_values` (current values for a building, floor, space, device, device group or dataset), `bdp_get_historical_values` (time series for a measurement value, device, device group, space, floor or building) |
| Datasets | `bdp_list_datasets`, `bdp_get_dataset` |
| GraphQL | `bdp_graphql_schema`, `bdp_graphql_query` (read-only) |
| Curated GraphQL | `bdp_building_overview` (levels with room counts, optionally zones), `bdp_find_equipment_points` (points in a building by Brick class, writeability or name; returns the point IDs that `bdp_update_point` needs) |

### Filters and pagination

- List tools take the filters BDP's REST API supports: `nameContains` (sent as
  BDP's `name` filter), `referenceId`, `metadata`, `ontologyType`,
  `commissionedStatus` and `orderBy`.
- BDP returns only commissioned records unless you pass `commissionedStatus`.
- Most list tools need exactly one parent ID, such as `floorId` or `buildingId`.
- Pagination is offset-based: `take` (default 20, max 100) and `skip`
  (default 0). Results come back as an `items` plus `pagination` JSON envelope.
- Oversized responses are cut at an item boundary and include a hint for
  fetching the rest.

## Write tools (need `MCP_READ_ONLY=false`)

| Tool | What it does |
| --- | --- |
| `bdp_update_point` | Writes one value (`pointId` GUID, `newValue` text, number or boolean) through the GraphQL `updatePoint` mutation. Returns BDP's `statusCode`, `identity` and `metadata`. |
| `bdp_update_measurement_value` | Writes one number (`measurementValueId` GUID, `value`) with a REST JSON Patch replace. BDP answers 204 No Content. |
| `bdp_create_dataset` | Creates a dataset from a `name`, a future UTC `expiresOn`, and `members` (optional GUID arrays for `buildings`, `floors`, `spaces`, `devices`, `measurementValues`). |
| `bdp_update_dataset` | Changes a dataset's `name`, `expiresOn` or `members`. Members are replaced as a whole, not merged. |
| `bdp_delete_dataset` | **Destructive**, also needs `MCP_ALLOW_DESTRUCTIVE=true`. Deletes one dataset; the buildings, devices and values it referenced are not deleted. |

See [Safety model](safety.md) for how write access is gated.

## How requests are made

- REST routes and filters follow the BDP REST API (OpenAPI) v3 specification,
  and every request sends `X-Api-Version: 3.0`.
- GraphQL requests go to `<BDP_BASE_URL>/graphql` with bounded responses.
- A 401 triggers one token renewal and retry.
- Errors are reported without exposing HTTP response bodies.
