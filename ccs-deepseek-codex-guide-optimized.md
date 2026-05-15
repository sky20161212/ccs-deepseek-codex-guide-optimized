# CCS / CC Switch 转发 DeepSeek 给 Codex 使用：从安装到多模型切换完整方案

> 适用对象：Windows / macOS / Linux；Codex CLI / Codex Desktop；CCS / CC Switch 本地代理。  
> 目标：让 Codex 只连接本地 CCS 代理，由 CCS 负责把请求转发到 DeepSeek 或其他模型。

---

## 0. 先看结论

推荐架构：

```text
Codex CLI / Codex Desktop
    ↓  OpenAI Responses API
CCS / CC Switch 本地代理
    ↓  协议转换、Provider 选择、故障转移
DeepSeek / OpenRouter / SiliconFlow / OpenAI / 本地模型等
```

关键原则：

1. **Codex 不直接连 DeepSeek**。
2. **Codex 只连 CCS 的本地 `/v1/responses` 入口**。
3. **DeepSeek API Key 放在 CCS Provider 里，不直接写进 Codex 配置**。
4. **切模型优先在 CCS 里切 Provider**；Codex 侧尽量保持一套稳定的本地代理配置。
5. Windows 桌面端可以使用本文附带的思路：`config.toml + CCS_API_KEY 环境变量`，这也是的两个脚本包采用的方式。

---

## 1. 为什么需要 CCS 转发

Codex 当前自定义 Provider 的协议字段 `wire_api` 只支持 `responses`，也就是 Codex 会向 Provider 发 OpenAI Responses API 风格请求。

DeepSeek 官方 OpenAI-compatible API 使用的是 Chat Completions 风格，例如：

```text
https://api.deepseek.com/chat/completions
```

所以不要把 Codex 配成：

```toml
base_url = "https://api.deepseek.com"
wire_api = "responses"
```

否则 Codex 很可能会请求：

```text
https://api.deepseek.com/v1/responses
```

DeepSeek 官方接口不是这个路径，常见结果是 `404` 或响应格式不兼容。

正确做法是：

```text
Codex /v1/responses
    → CCS 本地代理
    → DeepSeek /chat/completions
```

---

## 2. 端口先说明：15721 还是 3000？

官方 CC Switch Proxy 文档里的默认监听端口是：

```text
127.0.0.1:15721
```

两个 Windows 脚本包里，默认 CCS OpenAI 兼容地址是：

```text
http://127.0.0.1:3000/v1
```

因此本文统一采用这个规则：

| 场景 | 推荐填写 |
|---|---|
| 使用官方 CC Switch GUI Proxy 默认配置 | `http://127.0.0.1:15721/v1` |
| 使用的 Windows 脚本默认配置，或 CCS 明确监听 3000 | `http://127.0.0.1:3000/v1` |
| 不确定 | 打开 CCS Proxy 面板，看实际监听地址和端口 |

后面所有配置里的 `CCS_BASE_URL`，请替换成你自己的真实地址。

本文示例里会优先使用：

```text
http://127.0.0.1:3000/v1
```

因为这两个脚本包保持一致。若你用官方默认 Proxy，把它改成：

```text
http://127.0.0.1:15721/v1
```

---

## 3. 安装前准备

你需要准备：

- Node.js 18 LTS 或更高版本。
- Codex CLI 或 Codex Desktop。
- CCS / CC Switch。
- DeepSeek API Key。
- 一个可用的本地代理端口，例如 `3000` 或 `15721`。

---

## 4. 安装 Node.js 和 Codex

### 4.1 Windows

1. 安装 Node.js LTS。
2. 打开 PowerShell，验证：

```powershell
node --version
npm --version
```

3. 安装 Codex CLI：

```powershell
npm install -g @openai/codex
```

国内网络慢时可用：

```powershell
npm install -g @openai/codex --registry=https://registry.npmmirror.com
```

4. 验证：

```powershell
codex --version
```

### 4.2 macOS

方式一：Homebrew：

```bash
brew install node
npm install -g @openai/codex
codex --version
```

方式二：如果你的 Homebrew 支持 Codex 包：

```bash
brew install codex
codex --version
```

### 4.3 Linux / WSL

Ubuntu / Debian 示例：

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs
npm install -g @openai/codex
codex --version
```

国内网络慢时：

```bash
npm install -g @openai/codex --registry=https://registry.npmmirror.com
```

---

## 5. 安装 CCS / CC Switch

### 5.1 Windows 安装

推荐使用 MSI 安装包：

1. 打开 CC Switch GitHub Releases 页面。
2. 下载类似下面命名的文件：

```text
CC-Switch-v{版本号}-Windows.msi
```

3. 双击安装。
4. 安装完成后，从开始菜单启动 **CC Switch**。

也可以使用绿色版：

1. 下载：

```text
CC-Switch-v{版本号}-Windows-Portable.zip
```

2. 解压。
3. 运行：

```text
CC-Switch.exe
```

### 5.2 macOS 安装

推荐 Homebrew：

```bash
brew tap farion1231/ccswitch
brew install --cask cc-switch
```

升级：

```bash
brew upgrade --cask cc-switch
```

也可以到 Releases 页面下载：

```text
CC-Switch-v{版本号}-macOS.dmg
```

或：

```text
CC-Switch-v{版本号}-macOS.zip
```

然后拖到「应用程序」。

### 5.3 Linux 安装

到 Releases 页面下载适合系统的包：

```text
CC-Switch-v{版本号}-Linux.deb
CC-Switch-v{版本号}-Linux.rpm
CC-Switch-v{版本号}-Linux.AppImage
```

Ubuntu / Debian：

```bash
sudo apt install ./CC-Switch-v*-Linux.deb
```

Fedora / RHEL / openSUSE：

```bash
sudo rpm -i CC-Switch-v*-Linux.rpm
```

AppImage：

```bash
chmod +x CC-Switch-v*-Linux.AppImage
./CC-Switch-v*-Linux.AppImage
```

Arch Linux：

```bash
paru -S cc-switch-bin
```

### 5.4 安装后检查

启动 CC Switch 后确认：

1. 主窗口可以正常打开。
2. 系统托盘出现 CC Switch 图标。
3. 左侧或应用列表里能看到 Codex。
4. 能进入 Provider 管理页和 Proxy 面板。

---

## 6. 获取并验证 DeepSeek API Key

### 6.1 创建 API Key

到 DeepSeek 平台创建 API Key，复制后保存到密码管理器。

不要把真实 Key 写进 Git 仓库，也不要发给别人。

### 6.2 先单独验证 DeepSeek

macOS / Linux / WSL：

```bash
export DEEPSEEK_API_KEY="sk-替换成你的真实key"

curl https://api.deepseek.com/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ${DEEPSEEK_API_KEY}" \
  -d '{
    "model": "deepseek-v4-pro",
    "messages": [
      {"role": "user", "content": "只回复 OK"}
    ],
    "reasoning_effort": "high",
    "stream": false
  }'
```

Windows PowerShell：

```powershell
$env:DEEPSEEK_API_KEY = "sk-替换成你的真实key"

$body = @{
  model = "deepseek-v4-pro"
  messages = @(
    @{ role = "user"; content = "只回复 OK" }
  )
  reasoning_effort = "high"
  stream = $false
} | ConvertTo-Json -Depth 10

Invoke-RestMethod `
  -Uri "https://api.deepseek.com/chat/completions" `
  -Method Post `
  -Headers @{
    "Content-Type" = "application/json"
    "Authorization" = "Bearer $env:DEEPSEEK_API_KEY"
  } `
  -Body $body
```

成功时应看到模型回复 `OK` 或类似内容。

如果这里失败，先排查：

- Key 是否完整。
- DeepSeek 账户是否有余额或配额。
- 网络是否能访问 `https://api.deepseek.com`。
- 模型名是否为 `deepseek-v4-pro` 或 `deepseek-v4-flash`。

---

## 7. 在 CCS 里添加 DeepSeek Provider

打开 CC Switch，进入 Codex 对应的 Provider 管理页。

### 7.1 添加 DeepSeek V4 Pro

新增 Provider，类型选择 OpenAI-compatible / Custom / OpenAI API 兼容项。

建议填写：

```text
Provider Name: DeepSeek - V4 Pro - Codex
API Key: sk-你的DeepSeekKey
Base URL / Endpoint: https://api.deepseek.com
Model: deepseek-v4-pro
Application / Tool: Codex
```

注意：

- Base URL 写 `https://api.deepseek.com`。
- 不要写成 `https://api.deepseek.com/chat/completions`，除非你的 CCS 界面明确要求完整 endpoint。
- Model 写真实模型 ID：`deepseek-v4-pro`。

### 7.2 添加 DeepSeek V4 Flash

再新增一个 Provider：

```text
Provider Name: DeepSeek - V4 Flash - Codex
API Key: sk-你的DeepSeekKey
Base URL / Endpoint: https://api.deepseek.com
Model: deepseek-v4-flash
Application / Tool: Codex
```

建议使用策略：

| 模型 | 适合任务 |
|---|---|
| `deepseek-v4-pro` | 复杂代码、多文件重构、架构设计、疑难排错 |
| `deepseek-v4-flash` | 快速问答、小脚本、简单修改、低成本任务 |

### 7.3 先选中一个 Provider

调通阶段建议先选：

```text
DeepSeek - V4 Pro - Codex
```

等整条链路跑通后，再添加 Flash 或其他备用 Provider。

---

## 8. 启动 CCS Proxy 并接管 Codex

进入 CC Switch 右上角或设置里的 **Proxy** 面板。

推荐配置：

```text
Enable Local Proxy: ON
Host: 127.0.0.1
Port: 3000 或 15721
Enable Codex takeover: ON
Request timeout: 120s 或 300s
Max retry: 3
Enable logs: ON，调通后可关闭
```

官方默认端口一般是 `15721`。如果你按脚本默认走 `3000`，请确保 CCS 界面里也确实监听 `3000`。

### 8.1 验证 CCS `/v1/models`

假设你的 CCS 地址是：

```text
http://127.0.0.1:3000/v1
```

如果 CCS 没有开启 Proxy Access Key：

```powershell
Invoke-RestMethod -Uri "http://127.0.0.1:3000/v1/models" -Method Get
```

如果 CCS 开启了 Proxy Access Key：

```powershell
$env:CCS_API_KEY = "你的CCS代理访问密钥"

Invoke-RestMethod `
  -Uri "http://127.0.0.1:3000/v1/models" `
  -Method Get `
  -Headers @{ Authorization = "Bearer $env:CCS_API_KEY" }
```

macOS / Linux / WSL：

```bash
export CCS_API_KEY="你的CCS代理访问密钥"

curl http://127.0.0.1:3000/v1/models \
  -H "Authorization: Bearer ${CCS_API_KEY}"
```

成功时应返回模型列表或类似 JSON。

如果 `/v1/models` 都不通，先不要配置 Codex。优先排查：

- CCS Proxy 是否启动。
- 端口是否正确。
- Proxy Access Key 是否正确。
- 防火墙或安全软件是否拦截。

---

## 9. 推荐的 Codex 配置方式

这里采用两个脚本包里的核心方式：

```text
Codex config.toml
    +
用户环境变量 CCS_API_KEY
```

这比把假 Key 写进 `auth.json` 更适合 Windows Codex Desktop，也更容易切回 OpenAI 官方登录账户。

### 9.1 Codex 配置文件位置

Windows：

```text
C:\Users\你的用户名\.codex\config.toml
```

macOS / Linux / WSL：

```text
~/.codex/config.toml
```

### 9.2 先备份

Windows PowerShell：

```powershell
$codexDir = Join-Path $HOME ".codex"
$config = Join-Path $codexDir "config.toml"
New-Item -ItemType Directory -Force -Path $codexDir | Out-Null

if (Test-Path $config) {
  Copy-Item $config "$config.bak_$(Get-Date -Format 'yyyyMMdd-HHmmss')"
}
```

macOS / Linux / WSL：

```bash
mkdir -p ~/.codex
cp ~/.codex/config.toml ~/.codex/config.toml.bak.$(date +%Y%m%d-%H%M%S) 2>/dev/null || true
```

### 9.3 设置 `CCS_API_KEY`

如果 CCS 开启了 Proxy Access Key，请设置为真实代理访问密钥。

Windows PowerShell：

```powershell
[Environment]::SetEnvironmentVariable("CCS_API_KEY", "你的CCS代理访问密钥", "User")
$env:CCS_API_KEY = "你的CCS代理访问密钥"
```

macOS / Linux / WSL：

```bash
export CCS_API_KEY="你的CCS代理访问密钥"
```

并写入 shell 配置，例如 `~/.zshrc` 或 `~/.bashrc`：

```bash
export CCS_API_KEY="你的CCS代理访问密钥"
```

如果 CCS 没有开启代理密钥校验，有两种做法：

方式 A：从 `config.toml` 的 Provider 里删除 `env_key = "CCS_API_KEY"`。

方式 B：保留 `env_key`，设置一个本地占位值：

```powershell
[Environment]::SetEnvironmentVariable("CCS_API_KEY", "ccs-local-no-auth", "User")
```

调通阶段推荐方式 B，因为某些 Codex 版本看到 `env_key` 但环境变量为空时会直接报错。

### 9.4 写入 `config.toml`

把下面内容写入：

```toml
# Codex default provider: CCS DeepSeek
# Generated / maintained manually

model_provider = "ccs_deepseek"
model = "deepseek-v4-pro"

approval_policy = "on-request"
sandbox_mode = "workspace-write"

[model_providers.ccs_deepseek]
name = "CCS DeepSeek V4 Pro"
base_url = "http://127.0.0.1:3000/v1"
env_key = "CCS_API_KEY"
wire_api = "responses"
stream_idle_timeout_ms = 300000
request_max_retries = 2
stream_max_retries = 2

[profiles.openai]
model_provider = "openai"
model = "gpt-5.5"

[profiles.deepseek]
model_provider = "ccs_deepseek"
model = "deepseek-v4-pro"
```

如果你使用官方默认代理端口，把这一行：

```toml
base_url = "http://127.0.0.1:3000/v1"
```

改成：

```toml
base_url = "http://127.0.0.1:15721/v1"
```

### 9.5 桌面端注意事项

Codex Desktop 通常看顶层默认配置，也就是：

```toml
model_provider = "ccs_deepseek"
model = "deepseek-v4-pro"
```

因此仅仅写 `[profiles.deepseek]` 不一定能影响桌面端。

你给的 `Fix-Codex-Desktop-DeepSeek` 脚本做得对：它直接把顶层默认 Provider 改为 `ccs_deepseek`，并保留 `[profiles.openai]` 方便 CLI 切回官方。

修改配置后一定要：

1. 完全退出 Codex Desktop。
2. 确认托盘里也退出。
3. 重新打开 Codex Desktop。

---

## 10. 使用两个 Windows 工具包

两个包可以作为 Windows 快速落地工具。

### 10.1 `Fix-Codex-Desktop-DeepSeek`

适合场景：

- Codex Desktop 仍然走 `https://api.openai.com/v1/responses`。
- 你希望强制 Codex Desktop 默认走 CCS DeepSeek。
- 只需要一次性修复。

使用步骤：

1. 解压 `Fix-Codex-Desktop-DeepSeek`。
2. 双击：

```text
run-fix-codex-desktop.bat
```

3. 按提示输入：

```text
CCS OpenAI 兼容地址: http://127.0.0.1:3000/v1
DeepSeek 模型名: deepseek-v4-pro
OpenAI 模型名: gpt-5.5
CCS Proxy Access Key: 如果 CCS 开了代理密钥就填；没开可以回车
```

4. 脚本会写入：

```text
C:\Users\你的用户名\.codex\config.toml
```

5. 如果填了 Proxy Access Key，脚本会写入用户环境变量：

```text
CCS_API_KEY
```

6. 完全退出 Codex Desktop，然后重开。

### 10.2 `Codex-Provider-Switcher-Login-CN`

适合场景：

- 你想在 **CCS DeepSeek** 和 **OpenAI 官方登录账户** 之间来回切换。
- 你不想每次手动编辑 `config.toml`。

使用步骤：

1. 解压 `Codex-Provider-Switcher-Login-CN`。
2. 双击：

```text
run-switch-codex-provider.bat
```

3. 菜单选项：

```text
1 = 切换到 CCS DeepSeek
2 = 切换到 OpenAI 官方登录账户
3 = 查看当前配置
```

4. 切换后完全退出 Codex Desktop，再重新打开。

### 10.3 这两个脚本做了什么

它们主要做这些事：

1. 自动创建：

```text
C:\Users\你的用户名\.codex\config.toml
```

2. 自动备份原配置：

```text
config.toml.bak_yyyyMMdd-HHmmss
```

3. 写入本地 CCS Provider：

```toml
[model_providers.ccs_deepseek]
base_url = "http://127.0.0.1:3000/v1"
env_key = "CCS_API_KEY"
wire_api = "responses"
```

4. 保存 `CCS_API_KEY` 到用户环境变量。
5. 只删除明显错误的：

```text
OPENAI_API_KEY=123456
```

6. 切回 OpenAI 官方时，不要求你输入 OpenAI API Key，而是依赖 Codex Desktop 已登录的 OpenAI 账号。

---

## 11. 验证 Codex 是否已经走 CCS

### 11.1 CLI 验证

在项目目录里执行：

```bash
codex exec -m deepseek-v4-pro "只回复：ccs deepseek ok"
```

成功标准：

1. Codex 返回类似 `ccs deepseek ok`。
2. CCS Proxy 日志能看到 `/v1/responses` 请求。
3. CCS 上游 Provider 日志显示命中 DeepSeek。
4. DeepSeek 用量有变化。

### 11.2 Desktop 验证

打开 Codex Desktop，输入：

```text
只回复：desktop ccs deepseek ok
```

同时看 CCS Proxy 日志。

如果报错里仍然出现：

```text
https://api.openai.com/v1/responses
```

说明 Desktop 没有读取你改的配置，或内部仍选择了官方 Provider。

处理：

1. 完全退出 Codex Desktop，包括托盘。
2. 打开 Codex 设置，确认它读取的 config 路径是不是：

```text
C:\Users\你的用户名\.codex\config.toml
```

3. 重新运行 `run-fix-codex-desktop.bat`。
4. 再次重启 Desktop。

---

## 12. 在 CCS 里再加其他模型

推荐原则：**一个模型一个 Provider**。

这样最直观，也最适合故障转移。

### 12.1 Provider 命名规则

建议命名：

```text
供应商 - 模型 - 用途
```

示例：

```text
DeepSeek - V4 Pro - Codex
DeepSeek - V4 Flash - Codex
OpenRouter - Qwen Coder - Codex
SiliconFlow - Qwen Coder - Codex
OpenAI - Official Login - Codex
Local - Ollama Qwen Coder - Codex
```

### 12.2 添加其他 OpenAI-compatible 供应商

在 CCS 里新增 Provider：

```text
Provider Name: 供应商 - 模型 - Codex
API Key: 该供应商的 API Key
Base URL / Endpoint: 该供应商官方 OpenAI-compatible base_url
Model: 该供应商真实模型 ID
Application / Tool: Codex
```

注意：

- Base URL 通常填 API 根路径，不要随意拼 `/chat/completions`。
- Model 必须填真实模型 ID，不要填展示名。
- 如果供应商只支持 Chat Completions，也仍然让 Codex 连 CCS，由 CCS 负责适配。

### 12.3 示例：再加一个 DeepSeek Flash

复制 `DeepSeek - V4 Pro - Codex` Provider，改三处：

```text
Provider Name: DeepSeek - V4 Flash - Codex
Model: deepseek-v4-flash
```

API Key 和 Base URL 不变：

```text
API Key: sk-你的DeepSeekKey
Base URL: https://api.deepseek.com
```

### 12.4 示例：添加 OpenRouter 模型

示例字段：

```text
Provider Name: OpenRouter - Qwen Coder - Codex
API Key: sk-or-xxxx
Base URL: https://openrouter.ai/api/v1
Model: 以 OpenRouter 官方模型 ID 为准
Application / Tool: Codex
```

### 12.5 示例：添加 SiliconFlow 模型

示例字段：

```text
Provider Name: SiliconFlow - Qwen Coder - Codex
API Key: sk-xxxx
Base URL: 以 SiliconFlow 官方 OpenAI-compatible 地址为准
Model: 以 SiliconFlow 官方模型 ID 为准
Application / Tool: Codex
```

### 12.6 示例：添加本地 Ollama 模型

如果 CCS 支持接入本地 Ollama，可以用类似：

```text
Provider Name: Local - Ollama Qwen Coder - Codex
API Key: 任意占位或留空，按 CCS 要求
Base URL: http://127.0.0.1:11434/v1
Model: qwen2.5-coder:latest 或你的本地模型名
Application / Tool: Codex
```

---

## 13. 如何切换到其他模型

### 13.1 推荐方式：在 CCS UI 里切 Provider

这是最稳定的方式。

步骤：

1. 打开 CC Switch。
2. 进入 Codex 应用的 Provider 列表。
3. 选中你要使用的 Provider，例如：

```text
DeepSeek - V4 Flash - Codex
```

4. 确认 Proxy 仍在运行。
5. 重新开启一个 Codex 会话。

建议重启 Codex 会话，因为某些会话会缓存模型和上下文。

### 13.2 使用系统托盘快速切换

如果你的 CC Switch 版本支持托盘子菜单：

1. 右键系统托盘里的 CC Switch 图标。
2. 找到 Codex 子菜单。
3. 选择对应 Provider。
4. 重启 Codex 会话。

### 13.3 CLI 用 Profile 切换

如果你的 Codex CLI 支持 `--profile`，可以使用脚本里预留的 profiles。

切到 DeepSeek：

```bash
codex --profile deepseek
```

切到 OpenAI 官方：

```bash
codex --profile openai
```

非交互执行：

```bash
codex exec --profile deepseek "只回复 deepseek profile ok"
```

注意：Desktop 通常不靠 `--profile`，所以 Desktop 要改顶层默认配置。

### 13.4 CLI 用 `-m` 临时指定模型

可以尝试：

```bash
codex exec -m deepseek-v4-flash "只回复 flash ok"
```

但是否生效取决于 CCS：

- 如果 CCS 以当前 Provider 的 model 为准，`-m` 可能不会改变上游模型。
- 如果 CCS 透传或映射 `model` 字段，`-m` 才会生效。

所以长期使用仍建议在 CCS 里切 Provider。

### 13.5 使用的菜单脚本切换 DeepSeek / OpenAI

运行：

```text
run-switch-codex-provider.bat
```

选择：

```text
1 = CCS DeepSeek
2 = OpenAI 官方登录账户
```

这个方式适合在 DeepSeek 和 OpenAI 官方之间切换。

如果你要扩展成多个第三方模型，可以改 `switch-codex-provider.ps1`：

1. 增加新的 Action，例如 `qwen`、`openrouter`。
2. 复制 `Write-DeepSeekConfig` 函数。
3. 修改 Provider 名、Base URL、Model。
4. 在菜单里新增选项。

不过更推荐直接在 CCS UI 里新增和切换 Provider，不要把脚本做得太复杂。

---

## 14. 推荐日常使用方案

### 14.1 成本优先

默认 Provider：

```text
DeepSeek - V4 Flash - Codex
```

适合：

- 小范围代码修改。
- 写脚本。
- README / 文档。
- 简单 bug 排查。
- 解释代码。

### 14.2 质量优先

切到：

```text
DeepSeek - V4 Pro - Codex
```

适合：

- 多文件重构。
- 架构设计。
- 复杂 bug 定位。
- Agentic coding。
- 复杂测试修复。

### 14.3 稳定性优先

在 CCS 里配置多个 Provider，顺序建议：

```text
1. DeepSeek - V4 Pro - Codex
2. DeepSeek - V4 Flash - Codex
3. 其他备用 OpenAI-compatible Provider
```

如果偏成本：

```text
1. DeepSeek - V4 Flash - Codex
2. DeepSeek - V4 Pro - Codex
3. 其他备用 Provider
```

---

## 15. 常见问题排查

### 15.1 Codex 仍然访问 OpenAI 官方接口

现象：报错或日志里出现：

```text
https://api.openai.com/v1/responses
```

排查：

1. 打开：

```text
C:\Users\你的用户名\.codex\config.toml
```

2. 确认顶层是：

```toml
model_provider = "ccs_deepseek"
model = "deepseek-v4-pro"
```

3. 确认 Provider 是：

```toml
[model_providers.ccs_deepseek]
base_url = "http://127.0.0.1:3000/v1"
wire_api = "responses"
```

4. 完全退出 Codex Desktop，再重开。
5. 如果仍不生效，运行：

```text
run-fix-codex-desktop.bat
```

### 15.2 404 Not Found

高概率原因：

- Codex 直连了 DeepSeek。
- `base_url` 写成了 `https://api.deepseek.com`。
- CCS 没有启动。
- CCS 端口写错。
- CCS 当前版本没有正确处理 Codex Responses 请求。

正确方向：

```text
Codex base_url = http://127.0.0.1:3000/v1 或 http://127.0.0.1:15721/v1
DeepSeek base_url = https://api.deepseek.com
```

### 15.3 401 Invalid proxy access key

说明 Codex 到 CCS 的代理密钥不对。

处理：

1. 在 CCS Proxy 面板查看 Proxy Access Key。
2. 设置用户环境变量：

```powershell
[Environment]::SetEnvironmentVariable("CCS_API_KEY", "正确的ProxyAccessKey", "User")
$env:CCS_API_KEY = "正确的ProxyAccessKey"
```

3. 关闭所有 Codex 窗口和终端。
4. 重新打开。
5. 再测：

```powershell
Invoke-RestMethod `
  -Uri "http://127.0.0.1:3000/v1/models" `
  -Headers @{ Authorization = "Bearer $env:CCS_API_KEY" }
```

### 15.4 DeepSeek 401 / 余额错误

这是 CCS 到 DeepSeek 的问题，不是 Codex 到 CCS 的问题。

检查：

- CCS Provider 里的 DeepSeek API Key 是否正确。
- Key 是否过期或被删。
- 账户是否有余额。
- Base URL 是否为 `https://api.deepseek.com`。
- Model 是否为 `deepseek-v4-pro` 或 `deepseek-v4-flash`。

### 15.5 3000 和 15721 混了

用这个命令分别测：

```powershell
Invoke-RestMethod -Uri "http://127.0.0.1:3000/v1/models" -Method Get
Invoke-RestMethod -Uri "http://127.0.0.1:15721/v1/models" -Method Get
```

哪个通，就把 `config.toml` 里的 `base_url` 改成哪个。

### 15.6 流式输出卡住

处理：

1. CCS 里把 Request Timeout 调到 300 秒。
2. 保留：

```toml
stream_idle_timeout_ms = 300000
```

3. 先用短 prompt 测试。
4. 用 `deepseek-v4-flash` 验证是否是模型响应慢。
5. 看 CCS 日志里是上游超时还是 Codex 断流。

### 15.7 PowerShell 中文乱码

两个项目中给的脚本里已经包含 UTF-8 输出处理。

如果自己运行命令，先执行：

```powershell
chcp 65001
```

或使用 Windows Terminal。

### 15.8 OpenAI 官方登录模式被环境变量干扰

给的切换脚本只删除明显错误的：

```text
OPENAI_API_KEY=123456
```

如果你设置过真实 `OPENAI_API_KEY`，Codex 可能优先走 API Key，而不是桌面端登录账户。

如果想强制使用官方登录账户，可检查并按需删除用户环境变量里的 `OPENAI_API_KEY`。

Windows PowerShell：

```powershell
[Environment]::SetEnvironmentVariable("OPENAI_API_KEY", $null, "User")
Remove-Item Env:\OPENAI_API_KEY -ErrorAction SilentlyContinue
```

---

## 16. 最小可用清单

### 16.1 CCS DeepSeek Provider

```text
Provider Name: DeepSeek - V4 Pro - Codex
API Key: sk-你的DeepSeekKey
Base URL: https://api.deepseek.com
Model: deepseek-v4-pro
```

### 16.2 CCS Proxy

```text
Host: 127.0.0.1
Port: 3000 或 15721
Codex takeover: ON
Logs: ON
```

### 16.3 Codex `config.toml`

```toml
model_provider = "ccs_deepseek"
model = "deepseek-v4-pro"

approval_policy = "on-request"
sandbox_mode = "workspace-write"

[model_providers.ccs_deepseek]
name = "CCS DeepSeek V4 Pro"
base_url = "http://127.0.0.1:3000/v1"
env_key = "CCS_API_KEY"
wire_api = "responses"
stream_idle_timeout_ms = 300000
request_max_retries = 2
stream_max_retries = 2

[profiles.openai]
model_provider = "openai"
model = "gpt-5.5"

[profiles.deepseek]
model_provider = "ccs_deepseek"
model = "deepseek-v4-pro"
```

### 16.4 验证命令

```bash
codex exec -m deepseek-v4-pro "只回复：ccs deepseek ok"
```

---

## 17. 推荐执行顺序

第一次从零部署，按这个顺序做：

1. 安装 Node.js。
2. 安装 Codex。
3. 安装 CC Switch。
4. 创建 DeepSeek API Key。
5. 用 curl / PowerShell 单独测试 DeepSeek。
6. 在 CCS 里添加 `DeepSeek - V4 Pro - Codex` Provider。
7. 启动 CCS Proxy。
8. 确认实际端口是 `3000` 还是 `15721`。
9. 测试 CCS `/v1/models`。
10. 写入 Codex `config.toml`。
11. 设置 `CCS_API_KEY`。
12. 完全退出并重启 Codex。
13. 用 `codex exec` 验证。
14. 再添加 `deepseek-v4-flash` 和其他备用模型。
15. 日常通过 CCS UI / 托盘切换 Provider。

---

## 18. 参考资料

- Codex 配置参考：<https://developers.openai.com/codex/config-reference>
- Codex 高级配置：<https://developers.openai.com/codex/config-advanced>
- DeepSeek API Docs：<https://api-docs.deepseek.com/>
- DeepSeek API 更新日志：<https://api-docs.deepseek.com/updates>
- CC Switch GitHub：<https://github.com/farion1231/cc-switch>
- CC Switch 安装指南：<https://github.com/farion1231/cc-switch/blob/main/docs/user-manual/zh/1-getting-started/1.2-installation.md>
- CC Switch Proxy 中文指南：<https://github.com/farion1231/cc-switch/blob/main/docs/proxy-guide-zh.md>

---

## 19. 本文参考了两个脚本包

本文已吸收以下两个包里的做法：

```text
Codex-Provider-Switcher-Login-CN
Fix-Codex-Desktop-DeepSeek
```

主要吸收点：

1. Windows 桌面端优先改顶层 `model_provider`，而不是只写 profile。
2. 使用 `env_key = "CCS_API_KEY"` 给 Codex 本地代理鉴权。
3. 如果 CCS 开了 Proxy Access Key，就把它保存到用户环境变量 `CCS_API_KEY`。
4. 切回 OpenAI 官方通道时，依赖 Codex Desktop 登录账户，而不是强制用户输入 `OPENAI_API_KEY`。
5. 切换配置前自动备份 `config.toml`。
6. 修改后必须完全退出 Codex Desktop 再重新打开。
