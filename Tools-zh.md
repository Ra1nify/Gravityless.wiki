## 工具

工具页管理共享池。共享池目录为 `<安装目录>\shared\`，所有实例以 Junction 挂载到该目录。对共享池的修改立即对所有实例生效。

三个分页：`技能`、`插件`、`MCP`。

### 技能

目录：`<安装目录>\shared\skills\<name>\`

每个技能是一个目录，内含 `SKILL.md`。列表读取 `SKILL.md` 的 `name` 与 `description` 字段。

| 列 | 含义 |
|---|---|
| 名称 | 目录名，或 `SKILL.md` 中的 `name` |
| 描述 | `SKILL.md` 中的 `description` |
| 规范 | 是否存在 `SKILL.md` |
| 修改时间 | 目录最后修改时间 |

按钮：

| 按钮 | 行为 |
|---|---|
| `新建技能` | 创建 `<name>\SKILL.md` 骨架 |
| `详情` | 显示目录路径与文件清单 |
| `删除` | 移除该技能目录 |

### 插件

目录：`<安装目录>\shared\plugins\<name>\`

每个插件是一个目录，可含 `plugin.json`、`mcp`、`rules`、`hooks`。

| 标记 | 含义 |
|---|---|
| `plugin.json` | 存在插件清单 |
| `MCP` | 含 MCP 配置 |
| `Rules` | 含规则文件 |
| `Hooks` | 含钩子文件 |

按钮：`新建插件`（创建目录结构）、`详情`、`删除`。

### MCP

配置文件：`<安装目录>\shared\mcp\mcp_config.json`

列表字段：

| 列 | 含义 |
|---|---|
| 名称 | 服务名 |
| 传输 | `Stdio` / `SSE` / `HTTP` |
| 命令或地址 | Stdio 为命令行，远程为 URL |

按钮：

| 按钮 | 行为 |
|---|---|
| `新建 MCP` | 向 `mcp_config.json` 写入一条本地服务 |
| `编辑配置` | 以文本方式打开 `mcp_config.json` |
| `详情` | 显示该服务的 JSON 片段 |
| `删除` | 从 `mcp_config.json` 移除 |

写入前校验 JSON 结构。文件不存在时自动创建，内容为 `{ "mcpServers": {} }`。

### 公共按钮

| 按钮 | 行为 |
|---|---|
| `刷新` | 重新扫描共享池 |
| `打开共享目录` | 以资源管理器打开 `<安装目录>\shared\` |
| `导入存量` | 从当前核心目录扫描已有技能与插件，复制进共享池 |

### 新实例的挂载

创建或启动实例时，以下路径以 Junction 指向共享池：

```text
<实例>\.gemini\antigravity\skills      -> shared\skills
<实例>\.gemini\config\skills           -> shared\skills
<实例>\.gemini\antigravity\plugins     -> shared\plugins
<实例>\.gemini\antigravity\mcp         -> shared\mcp
```

关闭实例的共享开关时，对应 Junction 被移除，实例使用自有目录。

### 迁移

旧版本的共享池位于 `<安装目录>\data\shared`。启动时若检测到该目录且新位置不存在，自动迁移到 `<安装目录>\shared\`，原目录改名为 `data\shared.merged-<时间戳>`。

### 相关文件

| 文件 | 作用 |
|---|---|
| `shared/skills/` | 技能池 |
| `shared/plugins/` | 插件池 |
| `shared/mcp/mcp_config.json` | MCP 配置 |
| `src/Gravityless.Core/Services/ToolService.cs` | 扫描、创建、删除 |
| `src/Gravityless.App/Resources/Languages/*.xaml` | 本页文案键 `Tools_*` |
