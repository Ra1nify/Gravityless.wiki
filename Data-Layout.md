## Data Layout

All data lives under `<install>\`, beside the executable. The directory can be moved as a whole. No registry dependency.

```text
<install>\
  Antigravity.exe or Gravityless.App.exe
  core\                        Managed core
    Antigravity.exe
    resources\app\             Unpacked app directory (patch target)
    resources\app.asar.stock   Original package backup
  shared\                      Shared pool
    skills\                    Skills
    plugins\                   Plugins
    mcp\mcp_config.json        MCP config
  locales\                     Injection dictionaries
    zh-CN.json
    en-US.json
  data\
    accounts.json
    instances.json
    projects.json
    proxy_config.json
    theme_config.json
    language.txt
    accounts\{id}\
    instances\{id}\
    projects\{id}\
```

### data\accounts.json

Account definitions and mutex state.

| Field | Meaning |
|---|---|
| `Id` | Account ID |
| `Email` | Google email |
| `DisplayName` | Optional display name |
| `BoundInstanceId` | Owning instance ID; empty when free |
| `ProcessId` | Owning process PID |
| `Gemini5hFraction` / `Gemini7dFraction` | Remaining ratio, 0–1, nullable |
| `Gemini5hReset` / `Gemini7dReset` | Reset time, UTC, nullable |
| `Claude5hFraction` / `Claude7dFraction` | Same, for Claude models |

### data\instances.json

Instance definitions and bindings.

| Field | Meaning |
|---|---|
| `Id` | Instance ID |
| `Name` | Instance name |
| `BoundAccountId` | Bound account ID |
| `BoundProjectIds` | Bound project IDs |
| `ShareSkills` / `SharePlugins` / `ShareMcp` | Share toggles |
| `UseCustomProxy` / `CustomProxy` | Proxy settings |
| `IsRunning` / `ProcessId` | Run state |
| `StartedAt` | Launch time, UTC |

### data\projects.json

Project registry and mutex state.

| Field | Meaning |
|---|---|
| `Id` | Project ID |
| `Name` | Project name |
| `Path` | Local code workspace |
| `RunningInstanceId` | Owning instance ID, nullable |
| `ProcessId` | Owning process PID, nullable |
| `IsRunning` | Running flag |
| `LastActiveAt` | Last activity, UTC |

### data\proxy_config.json

| Field | Meaning |
|---|---|
| `Mode` | `0` direct / `1` system / `2` manual |
| `Protocol` | `0` HTTP / `1` SOCKS5 |
| `Host` / `Port` | Proxy address |
| `Username` / `Password` | Credentials, optional |
| `BypassList` | Semicolon-separated bypass list |

### data\theme_config.json

See the field table on the [Appearance](Appearance) page.

### data\accounts\{id}\

```text
google_accounts.json     Account details
oauth_creds.json         OAuth credentials
installation_id          Device identifier
```

Plain JSON. Treat the whole directory as sensitive.

### data\instances\{id}\

```text
UserData\                Chromium user data
.gemini\                 Antigravity config
  antigravity\
    brain\{conversationId}\              Conversation context
    conversations\{conversationId}.db    Conversation database
    conversation_summaries.db            Summary index
    skills\ plugins\ mcp\                Shared pool junctions
  config\skills\                         Shared pool junction
AppData\                 Local app data
```

### data\projects\{id}\memory\

```text
brain\{conversationId}\              Conversation context
conversations\{conversationId}.db    Conversation database
conversation_summaries.db            Summary index
```

### core\resources\app\

Unpacked Antigravity app directory. The patch writes these files:

| File | Change |
|---|---|
| `dist\utils.js` | Injects material, opacity, blur, skin, localization |
| `dist\utils.js.stock` | Original backup, baseline for every re-patch |
| `app.asar` | Repacked from the directory |

The patch version stamp is the first line of `utils.js`:

```js
/* GRAVITYLESS_MICA_PATCH_VERSION: <n> */
```

Instance launch compares the stamp. On mismatch the file is rebuilt from `utils.js.stock`.

### Migration and backup

| Case | Handling |
|---|---|
| Moving the install | Copy `<install>\` as a whole; path independent |
| Shared pool migration | `data\shared` moves to `shared\`; old path renamed `data\shared.merged-<timestamp>` |
| Core reinstall | Delete `core\` and reinstall; `data\` and `shared\` are kept |
