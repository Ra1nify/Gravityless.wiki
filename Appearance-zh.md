## 外观

外观页设置材质、透明度、模糊、皮肤、主题与语言。除语言外，改动实时写入 `data/theme_config.json` 并广播给运行中的实例。

### 材质

DWM 背板类型。四选一，作用于 Gravityless 主窗口与 Antigravity 全部窗口。

| 选项 | DWM 值 | 背景来源 | 系统要求 |
|---|---|---|---|
| `Mica` | `DWMSBT_MAINWINDOW` (2) | 壁纸，着色 | Windows 11 build 22000 |
| `Tabbed` | `DWMSBT_TABBEDWINDOW` (4) | 壁纸，着色更重 | Windows 11 build 22621 |
| `Acrylic` | `DWMSBT_TRANSIENTWINDOW` (3) | 桌面实时合成，含背后窗口 | Windows 11 build 22621 |
| `关闭` | `DWMSBT_NONE` (1) | 无材质 | — |

系统不满足要求时对应选项禁用。

`关闭` 同时停用材质注入：不写入 Mica CSS，还原窗口底色为不透明。界面回到 Antigravity 原生渲染。

切换材质只改背板。页面叠色规则不变。

### 透明度

两个滑条，单位百分比。

| 滑条 | 对应字段 | 范围 | 作用对象 |
|---|---|---|---|
| 主窗口透明度 | `Opacity` | 0–100% | Gravityless 窗口表面叠层、Antigravity 壳层 |
| 弹窗透明度 | `PopupOpacity` | 0–100% | 浮层底色 alpha |

滑条值为透明度。100% 为全透，0% 为不透明。

浮层底色 alpha 由弹窗透明度反向推导，下限 0.25：

```text
popupAlpha = max(0.25, 1 - 弹窗透明度)
```

`popupAlpha` 越接近 1，`backdrop-filter` 的模糊越不可见。查看模糊效果时将弹窗透明度设在 20%–40%。

### 背景模糊

滑条，0–30 px，默认 12 px，步长 0.5。

作用于浮层本体的 `backdrop-filter`：

```css
[role="menu"], [role="dialog"], [role="alertdialog"],
[role="listbox"]:not([aria-label="Typeahead menu"]),
[aria-modal="true"], [data-select-popup],
[data-testid="bottom-sheet"], .settings-modal-container,
.absolute.bg-sidebar, .absolute.bg-background, .absolute.bg-card {
    backdrop-filter: blur(<值>px) saturate(1.35);
}
```

采样范围为浮层矩形内的页面内容。

| 情况 | 表现 |
|---|---|
| 浮层下方有页面内容 | 内容被模糊 |
| 浮层下方为空白材质区 | 无可见模糊 |
| 值为 0 | 不生成该规则 |

`backdrop-filter` 不采样 DWM 材质。材质由系统合成，位于渲染表面之下。

### 皮肤

Antigravity 内置皮肤，来自其 `body[data-agy-theme][data-newux-theme]` 规则集。六选一。

| 选项 | 影响 |
|---|---|
| `关闭` | 不写入 `data-agy-theme`，使用 Antigravity 默认外观 |
| `Alabaster` | 输入区接近不透明，圆角 26 px |
| `Tahoe` | 壳层叠加三向径向渐变，输入区 alpha 0.55 |
| `Atelier` | 输入区使用 `--card` 底色，圆角 18 px |
| `Studio` | 仅调整圆角与内高光 |
| `Planes` | 侧栏选中行实底白/深，圆角 16 px |

启用任一皮肤后，输入区的自绘覆盖让位给皮肤配方。

### 主题

三选一：`自动`、`浅色`、`深色`。

`自动` 读取注册表 `HKCU\Software\Microsoft\Windows\CurrentVersion\Themes\Personalize\AppsUseLightTheme`。切换后即时生效。

### 语言

下拉选择界面语言。选项来自 `src/Gravityless.App/Resources/Languages/` 下的 XAML 文件。

语言设置同时作用于两侧：

| 侧 | 来源 |
|---|---|
| Gravityless 界面 | `Languages/*.xaml` 的 `DynamicResource` |
| Antigravity 界面 | `locales/*.json` 注入 |

切换后写入 `data/language.txt`，重启实例后 Antigravity 侧完全生效。

### 配置字段

`data/theme_config.json`：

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

| 字段 | 类型 | 取值 |
|---|---|---|
| `Material` | 字符串 | `mica` / `tabbed` / `acrylic` / `none` |
| `Opacity` | 0–1 | 主窗口不透明度 |
| `PopupOpacity` | 0.05–1 | 弹窗不透明度 |
| `AccentColor` | 十六进制 | 强调色 |
| `ThemeMode` | 字符串 | `auto` / `light` / `dark` |
| `NewUxTheme` | 字符串 | 空 / `alabaster` / `tahoe` / `atelier` / `studio` / `planes` |
| `BlurRadius` | 0–40 | 模糊半径，px |

同名值非法时归一为默认值。

### 生效时机

| 改动 | 生效方式 |
|---|---|
| 材质、透明度、模糊、皮肤 | 广播 `theme_reload`，已运行实例即时更新 |
| 主题 | 即时 |
| 语言 | Gravityless 即时；Antigravity 重启后完全生效 |
| 补丁版本变化 | 下次启动实例时重新注入 |

### 相关文件

| 文件 | 作用 |
|---|---|
| `data/theme_config.json` | 全部外观配置 |
| `data/language.txt` | 当前语言 |
| `src/Gravityless.Core/Services/MicaPatchService.cs` | CSS 注入与材质应用 |
| `src/Gravityless.Core/Services/GravitylessDaemon.cs` | 配置存取与广播 |
| `src/Gravityless.App/Services/ThemeService.cs` | 主窗口背板 |
| `src/Gravityless.App/Resources/Languages/*.xaml` | 本页文案键 `Appearance_*` |
