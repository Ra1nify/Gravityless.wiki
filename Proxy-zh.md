## 代理

代理设置对实例进程生效。配置保存在 `data/proxy_config.json`。

### 模式

三选一。

| 模式 | 行为 |
|---|---|
| `直连` | 不设置代理，实例直接连接 |
| `系统代理` | 读取 Windows 系统代理设置，写入实例环境变量 |
| `手动` | 使用下方填写的地址与端口 |

### 手动模式字段

| 字段 | 类型 | 说明 |
|---|---|---|
| 协议 | 下拉 | `HTTP` / `SOCKS5` |
| 主机 | 文本 | IPv4、IPv6 或主机名 |
| 端口 | 数字 | 1–65535 |
| 用户名 | 文本 | 可空 |
| 密码 | 密码 | 可空 |
| 绕过列表 | 文本 | 分号分隔，默认 `localhost;127.0.0.1;<local>` |

### 按钮

| 按钮 | 行为 |
|---|---|
| `测试` | 以当前参数建立一次连接，返回耗时与结果 |
| `保存` | 写入 `proxy_config.json` 并应用到后续启动的实例 |

保存不影响已在运行的实例。实例启动时读取一次配置。

### 注入方式

启动实例时写入以下环境变量：

```text
HTTP_PROXY=http://<host>:<port>
HTTPS_PROXY=http://<host>:<port>
ALL_PROXY=...
NO_PROXY=<绕过列表>
```

含用户名密码时，地址形式为 `协议://用户名:密码@主机:端口`。

### 相关文件

| 文件 | 作用 |
|---|---|
| `data/proxy_config.json` | 代理配置 |
| `src/Gravityless.Core/Services/InstanceService.cs` | 启动时写入环境变量 |
| `src/Gravityless.App/Resources/Languages/*.xaml` | 本页文案键 `Proxy_*` |
