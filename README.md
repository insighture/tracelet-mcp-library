# tracelet-mcp-library

Curated catalogue of predefined MCP servers for Tracelet's Governance → Inventory →
MCP Servers → **Predefined Library** section. This repo is content-only — the
Tracelet API fetches `index.json` at runtime (cached in-memory for 5 minutes) via
`MCP_LIBRARY_REPO_URL`, mirroring how the `tracelet-marketplace` catalog is served.

Nothing here is auto-approved. A security engineer reviews each entry in the
dashboard and clicks **Approve & whitelist** to create it as an approved
`mcp_servers` row (`origin=predefined`) — only then do agents enforce it.

## Schema — `index.json`

```json
{
  "servers": [
    {
      "id": "filesystem",
      "name": "filesystem",
      "description": "Local filesystem access (read-oriented tools whitelisted).",
      "risk_tier": "medium",
      "tools": [
        { "name": "read_file", "description": "Read the contents of a file" }
      ],
      "allowed_tools": ["read_file"]
    }
  ]
}
```

- `id` — stable identifier (also used as the "already installed?" name match).
- `name` — the MCP server name as it appears in developers' IDE configs.
- `description` — shown on the review card.
- `risk_tier` — `low` | `medium` | `high` | `unknown`.
- `tools` — full known tool list (display).
- `allowed_tools` — the subset enforced once approved (subset of `tools[].name`).

## Serving

Point `MCP_LIBRARY_REPO_URL` (in `api/.env`) at wherever this repo's raw content is
reachable from the API container — e.g. a pushed GitHub repo's
`https://raw.githubusercontent.com/<org>/tracelet-mcp-library/main` or a local
static file server. The API does a plain `GET {MCP_LIBRARY_REPO_URL}/index.json`.
