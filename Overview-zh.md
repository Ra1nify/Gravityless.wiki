## 概览

<div align="center">

<img src="https://raw.githubusercontent.com/Ra1nify/Gravityless/main/src/Gravityless.App/Assets/brand.png" width="120" alt="Gravityless">

</div>

本页显示应用信息、更新检查、核心状态。

### 卡片一：应用信息

| 项 | 来源 |
|---|---|
| 图标 | `Assets/brand.png` |
| 项目地址 | `https://github.com/<owner>/Gravityless` |
| 应用版本 | 程序集 `AssemblyVersion`，取自 `Gravityless.App.csproj` 的 `<Version>` |

点击项目地址按钮打开系统默认浏览器。

### 卡片二：应用更新

按钮：`检查更新`。

点击后请求 GitHub Releases 接口，比对当前版本与最新 tag。

| 状态 | 界面表现 |
|---|---|
| 有新版本 | 显示版本号与发布说明，按钮变为 `下载并安装` |
| 已是最新 | Toast 提示当前为最新版本 |
| 请求失败 | Toast 提示网络错误，保留 `检查更新` 按钮 |

`下载并安装` 指向 Releases 页面的资产地址。应用不执行自动替换。

### 卡片三：Antigravity 核心

| 项 | 说明 |
|---|---|
| 核心路径 | 当前使用的 Antigravity 安装目录，显示在 `OverviewCorePath` |
| 核心版本 | 读取核心目录下 `Antigravity.exe` 的文件版本 |
| 状态 | 未安装 / 已安装 / 版本不符 |

按钮：

| 按钮 | 行为 |
|---|---|
| `检查核心` | 请求核心分发源，比对版本 |
| `下载并安装` | 下载核心到 `<安装目录>\core\` |
| `卸载核心` | 删除 `<安装目录>\core\`，保留 `data\` |

核心未安装时，实例页的启动按钮不可用。

### 版本来源

应用版本只有一个来源：`Gravityless.App.csproj` 中的 `<Version>`。界面与标题栏均从程序集读取，不硬编码。

```xml
<Version>1.4.0</Version>
```

标题栏格式取自 `App_TitleBarFormat`，形如 `Gravityless - Antigravity 增强伴侣`。

### 相关文件

| 文件 | 作用 |
|---|---|
| `src/Gravityless.App/Assets/brand.png` | 概览页图标 |
| `src/Gravityless.App/Resources/Languages/*.xaml` | 本页文案键 `Overview_*` |
