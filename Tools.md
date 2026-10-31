## Tools

The Tools page manages the shared pool at `<install>\shared\`. Every instance mounts this directory as a junction, so changes apply to all instances immediately.

Three tabs: `Skills`, `Plugins`, `MCP`.

### Skills

Directory: `<install>\shared\skills\<name>\`

Each skill is a directory containing `SKILL.md`. The list reads `name` and `description` from that file.

| Column | Meaning |
|---|---|
| Name | Directory name, or `name` from `SKILL.md` |
| Description | `description` from `SKILL.md` |
| Valid | Whether `SKILL.md` exists |
| Modified | Directory last-write time |

Buttons:

| Button | Behavior |
|---|---|
| `New skill` | Creates a `<name>\SKILL.md` skeleton |
| `Details` | Shows the directory path and file list |
| `Delete` | Removes the skill directory |

### Plugins

Directory: `<install>\shared\plugins\<name>\`

A plugin directory may contain `plugin.json`, `mcp`, `rules`, and `hooks`.

| Marker | Meaning |
|---|---|
| `plugin.json` | Manifest present |
| `MCP` | Contains MCP config |
| `Rules` | Contains rule files |
| `Hooks` | Contains hook files |

Buttons: `New plugin`, `Details`, `Delete`.

### MCP

Config file: `<install>\shared\mcp\mcp_config.json`

| Column | Meaning |
|---|---|
| Name | Server name |
| Transport | `Stdio` / `SSE` / `HTTP` |
| Command or URL | Command line for stdio, URL for remote |

Buttons:

| Button | Behavior |
|---|---|
| `New MCP` | Appends a local server entry to `mcp_config.json` |
| `Edit config` | Opens `mcp_config.json` as text |
| `Details` | Shows the JSON fragment for the server |
| `Delete` | Removes the entry |

JSON structure is validated before writing. A missing file is created with `{ "mcpServers": {} }`.

### Shared buttons

| Button | Behavior |
|---|---|
| `Refresh` | Rescans the shared pool |
| `Open shared folder` | Opens `<install>\shared\` in File Explorer |
| `Import existing` | Scans the current core directory for skills and plugins and copies them into the pool |

### Mount points

On instance creation or launch, these paths become junctions to the shared pool:

```text
<instance>\.gemini\antigravity\skills      -> shared\skills
<instance>\.gemini\config\skills           -> shared\skills
<instance>\.gemini\antigravity\plugins     -> shared\plugins
<instance>\.gemini\antigravity\mcp         -> shared\mcp
```

Disabling the matching share toggle removes the junction and the instance uses its own directory.

### Migration

Older versions kept the pool at `<install>\data\shared`. At startup, if that directory exists and the new location does not, it is moved to `<install>\shared\` and the old path is renamed to `data\shared.merged-<timestamp>`.

### Related files

| File | Role |
|---|---|
| `shared/skills/` | Skill pool |
| `shared/plugins/` | Plugin pool |
| `shared/mcp/mcp_config.json` | MCP config |
| `src/Gravityless.Core/Services/ToolService.cs` | Scan, create, delete |
| `src/Gravityless.App/Resources/Languages/*.xaml` | Text keys `Tools_*` |
