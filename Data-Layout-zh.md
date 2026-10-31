## 数据目录

全部数据位于可执行文件同级的 `<安装目录>\`。整目录可迁移，无注册表依赖。

```text
<安装目录>\
  Antigravity.exe 或 Gravityless.App.exe
  core\                         Managed 核心
    Antigravity.exe
    resources\app\              解包后的应用目录（补丁写入此处）
    resources\app.asar.stock    原始包备份
  shared\                       共享池
    skills\                     技能
    plugins\                    插件
    mcp\mcp_config.json         MCP 配置
  locales\                      注入词典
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

账号定义与互斥锁。

| 字段 | 含义 |
|---|---|
| `Id` | 账号 ID |
| `Email` | Google 邮箱 |
| `DisplayName` | 显示名，可空 |
| `BoundInstanceId` | 占用实例 ID，空表示空闲 |
| `ProcessId` | 占用进程 PID |
| `Gemini5hFraction` / `Gemini7dFraction` | 额度剩余比例，0–1，可空 |
| `Gemini5hReset` / `Gemini7dReset` | 重置时间，UTC，可空 |
| `Claude5hFraction` / `Claude7dFraction` | 同上，Claude 模型 |

### data\instances.json

实例定义与绑定关系。

| 字段 | 含义 |
|---|---|
| `Id` | 实例 ID |
| `Name` | 实例名 |
| `BoundAccountId` | 绑定账号 ID |
| `BoundProjectIds` | 绑定项目 ID 列表 |
| `ShareSkills` / `SharePlugins` / `ShareMcp` | 共享开关 |
| `UseCustomProxy` / `CustomProxy` | 代理设置 |
| `IsRunning` / `ProcessId` | 运行状态 |
| `StartedAt` | 启动时间，UTC |

### data\projects.json

项目名录与互斥状态。

| 字段 | 含义 |
|---|---|
| `Id` | 项目 ID |
| `Name` | 项目名 |
| `Path` | 本地代码工作区 |
| `RunningInstanceId` | 占用实例 ID，可空 |
| `ProcessId` | 占用进程 PID，可空 |
| `IsRunning` | 运行标记 |
| `LastActiveAt` | 最后活动时间，UTC |

### data\proxy_config.json

| 字段 | 含义 |
|---|---|
| `Mode` | `0` 直连 / `1` 系统 / `2` 手动 |
| `Protocol` | `0` HTTP / `1` SOCKS5 |
| `Host` / `Port` | 代理地址 |
| `Username` / `Password` | 认证信息，可空 |
| `BypassList` | 分号分隔的绕过列表 |

### data\theme_config.json

见 [外观](Appearance-zh) 页的字段表。

### data\accounts\{id}\

```text
google_accounts.json     账号基本信息
oauth_creds.json         OAuth 凭据
installation_id          设备标识
```

明文 JSON。目录整体应按敏感数据处理。

### data\instances\{id}\

```text
UserData\                Chromium 用户数据
.gemini\                 Antigravity 配置
  antigravity\
    brain\{conversationId}\              会话上下文
    conversations\{conversationId}.db    会话数据库
    conversation_summaries.db            摘要索引
    skills\ plugins\ mcp\                共享池 Junction
  config\skills\                        共享池 Junction
AppData\                 本地应用数据
```

### data\projects\{id}\memory\

```text
brain\{conversationId}\              会话上下文
conversations\{conversationId}.db    会话数据库
conversation_summaries.db            摘要索引
```

### core\resources\app\

解包后的 Antigravity 应用目录。补丁写入以下文件：

| 文件 | 改动 |
|---|---|
| `dist\utils.js` | 注入材质、透明度、模糊、皮肤、本地化代码 |
| `dist\utils.js.stock` | 原始备份，作为每次重打的基线 |
| `app.asar` | 由目录重新打包 |

补丁版本戳写在 `utils.js` 首行：

```js
/* GRAVITYLESS_MICA_PATCH_VERSION: <n> */
```

启动实例时比对版本戳。不一致则从 `utils.js.stock` 重新注入。

### 迁移与备份

| 场景 | 处理 |
|---|---|
| 整目录搬迁 | 直接复制 `<安装目录>\`，路径无关 |
| 共享池旧位置迁移 | `data\shared` 自动迁移至 `shared\`，原目录改名 `data\shared.merged-<时间戳>` |
| 核心重装 | 删除 `core\` 后重新安装，`data\` 与 `shared\` 保留 |
