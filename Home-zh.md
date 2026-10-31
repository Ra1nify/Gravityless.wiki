# Gravityless Wiki

[English](Home) | **简体中文**

Gravityless 是 Google Antigravity 的多实例管理工具。本 Wiki 按 Gravityless 侧边栏分页组织，每页对应一个 Markdown 文件。

## 页面索引

| 文件 | 界面名称 | 内容 |
|---|---|---|
| `Home.md` | — | 本页。索引、术语、数据目录 |
| `Overview.md` | 概览 | 应用版本、核心版本、更新检查、仓库入口 |
| `Instances.md` | 实例 | 创建、绑定、启动、停止、删除实例 |
| `Projects.md` | 项目 | 导入、分支克隆、重命名、记忆库、会话 |
| `Tools.md` | 工具 | 技能、插件、MCP 的共享池管理 |
| `Proxy.md` | 代理 | 直连、系统代理、手动代理 |
| `Accounts.md` | 号池 | 账号捕获、绑定、互斥锁、额度刷新 |
| `Appearance.md` | 外观 | 材质、透明度、模糊、皮肤、主题、语言 |
| `Data-Layout.md` | — | 运行时目录结构与文件含义 |
| `Troubleshooting.md` | — | 常见故障与处理 |
| `Multi-Instance.md` | — | 多开的死亡证明：解剖、抢救与遗产 |

## 语言

英文页使用裸名，中文页加 `-zh` 后缀。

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

## 命名规范

GitHub Wiki 的文件名即 URL。本仓库统一使用：

- 一级页面：`PascalCase.md`，如 `Instances.md`
- 复合词用连字符：`Data-Layout.md`、`Troubleshooting.md`
- 文件内不写语言后缀。中文与英文分别位于 `wiki/zh-CN/` 与 `wiki/en-US/`，文件名相同
- 页面间链接使用文件名，不加路径：`[实例](Instances-zh)`
- 标题层级只用 `##` 与 `###`，页面标题由文件名决定

## 术语

| 术语 | 含义 |
|---|---|
| 实例 | 一个独立的 Antigravity 运行槽位。拥有独立的 UserData、`.gemini` 与 `AppData` |
| 项目 | 一份记忆库。包含 `brain`、`conversations`、`conversation_summaries.db` |
| 号池 | 本机保存的 Google 账号集合 |
| 核心 | Managed Antigravity 运行时，位于 `<安装目录>\core\` |
| 共享池 | `<安装目录>\shared\`，存放技能、插件、MCP 配置 |
| 材质 | DWM 背板类型：Mica、Tabbed、Acrylic、关闭 |
| 注入 | 对 Antigravity 的 `utils.js` 写入材质与本地化代码 |

## 数据目录

全部位于可执行文件旁，可整目录迁移。

```text
<安装目录>\
  core\                         Managed 核心
  shared\                       共享池（skills / plugins / mcp）
  locales\                      注入词典 zh-CN.json / en-US.json
  data\
    accounts.json               号池
    instances.json              实例定义与绑定关系
    projects.json               项目名录
    proxy_config.json           代理设置
    theme_config.json           材质、透明度、模糊、皮肤、主题
    language.txt                当前语言
    accounts\{id}\              账号凭据归档
    instances\{id}\             实例沙盒
    projects\{id}\memory\       项目记忆库
```

详见 [数据目录](Data-Layout-zh)。

## 图标

| 文件 | 尺寸 | 用途 |
|---|---|---|
| `Assets/app.ico` | 9 帧，16–256 | exe、任务栏 |
| `Assets/tray.ico` | 6 帧，16–64 | 系统托盘 |
| `Assets/brand.png` | 512×512 | 概览页 |

`tray.ico` 第 16、20 帧为白底板版本，第 24 帧及以上为镂空版本。矢量源位于 `Assets/src/`。

## 本地化

两套键空间独立：

| 位置 | 键 | 作用范围 |
|---|---|---|
| `src/Gravityless.App/Resources/Languages/*.xaml` | `x:Key` | Gravityless 自身界面 |
| `src/Gravityless.App/locales/*.json` | 英文原文 | 注入 Antigravity 界面 |

新增界面文案时两侧同步添加。注入词典的键为 Antigravity 界面上的英文原文，值为目标语言。
