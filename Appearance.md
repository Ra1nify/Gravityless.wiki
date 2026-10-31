## Appearance

The Appearance page sets material, opacity, blur, skin, theme, and language. Except for language, changes are written to `data/theme_config.json` and broadcast to running instances.

### Material

DWM backdrop type. One of four. Applies to the Gravityless window and all Antigravity windows.

| Option | DWM value | Backdrop source | Requirement |
|---|---|---|---|
| `Mica` | `DWMSBT_MAINWINDOW` (2) | Wallpaper, tinted | Windows 11 build 22000 |
| `Tabbed` | `DWMSBT_TABBEDWINDOW` (4) | Wallpaper, heavier tint | Windows 11 build 22621 |
| `Acrylic` | `DWMSBT_TRANSIENTWINDOW` (3) | Live desktop composite, includes windows behind | Windows 11 build 22621 |
| `None` | `DWMSBT_NONE` (1) | No material | — |

Options are disabled when the system does not meet the requirement.

`None` also disables injection: no material CSS is written and the window background becomes opaque. The UI returns to native Antigravity rendering.

Switching material changes only the backdrop. Page overlay rules are unaffected.

### Opacity

Two sliders in percent.

| Slider | Field | Range | Applies to |
|---|---|---|---|
| Main window opacity | `Opacity` | 0–100% | Gravityless surface overlay, Antigravity shell |
| Popup opacity | `PopupOpacity` | 0–100% | Popup fill alpha |

Slider values are transparency: 100% is fully transparent, 0% is opaque.

Popup fill alpha is derived from popup transparency with a floor of 0.25:

```text
popupAlpha = max(0.25, 1 - popupTransparency)
```

The closer `popupAlpha` is to 1, the less visible the `backdrop-filter` blur. Set popup transparency between 20% and 40% to observe the blur.

### Backdrop blur

Slider, 0–30 px, default 12 px, step 0.5.

Applies `backdrop-filter` to the popup itself:

```css
[role="menu"], [role="dialog"], [role="alertdialog"],
[role="listbox"]:not([aria-label="Typeahead menu"]),
[aria-modal="true"], [data-select-popup],
[data-testid="bottom-sheet"], .settings-modal-container,
.absolute.bg-sidebar, .absolute.bg-background, .absolute.bg-card {
    backdrop-filter: blur(<value>px) saturate(1.35);
}
```

The sample region is the page content inside the popup rectangle.

| Case | Result |
|---|---|
| Page content behind the popup | Content is blurred |
| Empty material area behind the popup | No visible blur |
| Value 0 | Rule is not emitted |

`backdrop-filter` does not sample the DWM material. The material is composited by the system beneath the render surface.

### Skin

Antigravity built-in skins, from its `body[data-agy-theme][data-newux-theme]` rule set. One of six.

| Option | Effect |
|---|---|
| `Off` | No `data-agy-theme`; Antigravity default look |
| `Alabaster` | Composer nearly opaque, radius 26 px |
| `Tahoe` | Shell gains three radial gradients; composer alpha 0.55 |
| `Atelier` | Composer uses `--card`; radius 18 px |
| `Studio` | Radius and inner highlight only |
| `Planes` | Sidebar selected row becomes solid; radius 16 px |

With a skin enabled, the composer override yields to the skin recipe.

### Theme

One of three: `Auto`, `Light`, `Dark`.

`Auto` reads `HKCU\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize\AppsUseLightTheme`. Changes apply immediately.

### Language

Dropdown for the UI language. Options come from the XAML files in `src/Gravityless.App/Resources/Languages/`.

The setting applies to both sides:

| Side | Source |
|---|---|
| Gravityless UI | `DynamicResource` in `Languages/*.xaml` |
| Antigravity UI | Injection from `locales/*.json` |

The choice is written to `data/language.txt`. The Antigravity side takes full effect after an instance restart.

### Config fields

`data/theme_config.json`:

```json
{
  "Material": "mica",
  "Opacity": 0.72,
  "PopupOpacity": 0.6,
  "AccentColor": "#4285f4",
  "ThemeMode": "auto",
  "NewUxTheme": "",
  "BlurRadius": 12
}
```

| Field | Type | Values |
|---|---|---|
| `Material` | string | `mica` / `tabbed` / `acrylic` / `none` |
| `Opacity` | 0–1 | Main window opacity |
| `PopupOpacity` | 0.05–1 | Popup opacity |
| `AccentColor` | hex | Accent color |
| `ThemeMode` | string | `auto` / `light` / `dark` |
| `NewUxTheme` | string | empty / `alabaster` / `tahoe` / `atelier` / `studio` / `planes` |
| `BlurRadius` | 0–40 | Blur radius in px |

Invalid values are normalized to defaults.

### When changes apply

| Change | Applies |
|---|---|
| Material, opacity, blur, skin | `theme_reload` broadcast; running instances update immediately |
| Theme | Immediately |
| Language | Gravityless immediately; Antigravity after restart |
| Patch version change | At next instance launch |

### Related files

| File | Role |
|---|---|
| `data/theme_config.json` | All appearance settings |
| `data/language.txt` | Current language |
| `src/Gravityless.Core/Services/MicaPatchService.cs` | CSS injection and material apply |
| `src/Gravityless.Core/Services/GravitylessDaemon.cs` | Config read/write and broadcast |
| `src/Gravityless.App/Services/ThemeService.cs` | Main window backdrop |
| `src/Gravityless.App/Resources/Languages/*.xaml` | Text keys `Appearance_*` |
