## Overview

<div align="center">

<img src="https://raw.githubusercontent.com/Ra1nify/Gravityless/main/src/Gravityless.App/Assets/brand.png" width="120" alt="Gravityless">

</div>

This page shows app information, update check, and core status.

### Card 1: App information

| Item | Source |
|---|---|
| Icon | `Assets/brand.png` |
| Repository | `https://github.com/<owner>/Gravityless` |
| App version | Assembly `AssemblyVersion`, from `<Version>` in `Gravityless.App.csproj` |

Clicking the repository button opens the default browser.

### Card 2: App update

Button: `Check for updates`.

Clicking requests the GitHub Releases API and compares the current version with the latest tag.

| State | UI |
|---|---|
| Newer version exists | Shows version and release notes; button becomes `Download and install` |
| Already current | Toast reports the current version |
| Request failed | Toast reports a network error; `Check for updates` stays |

`Download and install` opens the asset URL on the Releases page. The app does not replace files automatically.

### Card 3: Antigravity core

| Item | Meaning |
|---|---|
| Core path | Active Antigravity install directory, shown in `OverviewCorePath` |
| Core version | File version of `Antigravity.exe` in the core directory |
| Status | Not installed / Installed / Version mismatch |

Buttons:

| Button | Behavior |
|---|---|
| `Check core` | Requests the core distribution source and compares versions |
| `Download and install` | Downloads the core into `<install>\core\` |
| `Uninstall core` | Deletes `<install>\core\`, keeps `data\` |

The launch button on the Instances page is disabled when the core is not installed.

### Version source

The app version has one source: `<Version>` in `Gravityless.App.csproj`. UI and title bar read it from the assembly. No hard-coded value.

```xml
<Version>1.4.0</Version>
```

The title bar format comes from `App_TitleBarFormat`, for example `Gravityless - Antigravity Companion`.

### Related files

| File | Role |
|---|---|
| `src/Gravityless.App/Assets/brand.png` | Overview icon |
| `src/Gravityless.App/Resources/Languages/*.xaml` | Text keys `Overview_*` |
