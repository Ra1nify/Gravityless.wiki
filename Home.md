# Gravityless Wiki

**English** | [简体中文](Home-zh)

Gravityless manages multiple Google Antigravity instances. This wiki follows the Gravityless sidebar. Each page maps to one Markdown file.

## Page index

| File | UI name | Contents |
|---|---|---|
| `Home.md` | — | This page. Index, terms, data root |
| `Overview.md` | Overview | App version, core version, update check, repository link |
| `Instances.md` | Instances | Create, bind, launch, stop, delete instances |
| `Projects.md` | Projects | Import, fork, rename, memory store, conversations |
| `Tools.md` | Tools | Shared pool for skills, plugins, MCP |
| `Proxy.md` | Proxy | Direct, system proxy, manual proxy |
| `Accounts.md` | Accounts | Capture, bind, mutex, quota refresh |
| `Appearance.md` | Appearance | Material, opacity, blur, skin, theme, language |
| `Data-Layout.md` | — | Runtime directory structure |
| `Troubleshooting.md` | — | Symptoms and handling |
| `Multi-Instance.md` | — | Death certificate: autopsy, rescue attempts, legacy |

## Languages

English pages use the bare name; Chinese pages take a `-zh` suffix.

| English | 简体中文 |
|---|---|
| [Home](Home) | [首页](Home-zh) |
| [Overview](Overview) | [概览](Overview-zh) |
| [Instances](Instances) | [实例](Instances-zh) |
| [Projects](Projects) | [项目](Projects-zh) |
| [Tools](Tools) | [工具](Tools-zh) |
| [Proxy](Proxy) | [代理](Proxy-zh) |
| [Accounts](Accounts) | [号池](Accounts-zh) |
| [Appearance](Appearance) | [外观](Appearance-zh) |
| [Multi-Instance](Multi-Instance) | [多开](Multi-Instance-zh) |
| [Symbol Summary](Multi-Instance-Symbols) | [符号梗概](Multi-Instance-Symbols-zh) |
| [Data Layout](Data-Layout) | [数据布局](Data-Layout-zh) |
| [Troubleshooting](Troubleshooting) | [故障排查](Troubleshooting-zh) |

## Naming

The file name is the URL in GitHub Wiki. Pages use:

- `PascalCase.md`, for example `Instances.md`
- Hyphens for compound names: `Data-Layout.md`
- A `-zh` suffix for Chinese pages: `Instances-zh.md`
- Links use the file name without path: `[Instances](Instances)`
- Headings use `##` and `###` only. The page title comes from the file name

## Terms

| Term | Meaning |
|---|---|
| Instance | One Antigravity run slot. Owns a separate UserData, `.gemini`, and AppData |
| Project | One memory store. Contains `brain`, `conversations`, `conversation_summaries.db` |
| Account pool | Google accounts stored on this machine |
| Core | Managed Antigravity runtime under `<install>\core\` |
| Shared pool | `<install>\shared\`. Holds skills, plugins, MCP config |
| Material | DWM backdrop type: Mica, Tabbed, Acrylic, None |
| Injection | Writing material and localization code into Antigravity `utils.js` |

## Data root

All data sits next to the executable. The directory can be moved as a whole.

```text
<install>\
  core\                         Managed core
  shared\                       Shared pool (skills / plugins / mcp)
  locales\                      Injection dictionaries zh-CN.json / en-US.json
  data\
    accounts.json               Account pool
    instances.json              Instance definitions and bindings
    projects.json               Project registry
    proxy_config.json           Proxy settings
    theme_config.json           Material, opacity, blur, skin, theme
    language.txt                Current language
    accounts\{id}\              Credential archive
    instances\{id}\             Instance sandbox
    projects\{id}\memory\       Project memory store
```

See [Data Layout](Data-Layout).

## Icons

| File | Size | Role |
|---|---|---|
| `Assets/app.ico` | 9 frames, 16–256 | exe, taskbar |
| `Assets/tray.ico` | 6 frames, 16–64 | system tray |
| `Assets/brand.png` | 512×512 | overview page |

Frames 16 and 20 of `tray.ico` use the plate version. Frames 24 and above use the hollow version. Vector sources are in `Assets/src/`.

## Localization

Two independent key spaces:

| Location | Key | Scope |
|---|---|---|
| `src/Gravityless.App/Resources/Languages/*.xaml` | `x:Key` | Gravityless UI |
| `src/Gravityless.App/locales/*.json` | English source text | Injected Antigravity UI |

Add entries to both when adding UI text. Injection dictionary keys are the English strings shown in the Antigravity UI; values are the target language.
