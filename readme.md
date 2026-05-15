# CCS / CC Switch 转发 DeepSeek 给 Codex 使用：文档内容说明

> 这是对完整实施文档的索引和内容说明。  
> 完整方案文件：[`ccs-deepseek-codex-guide-optimized.md`](./ccs-deepseek-codex-guide-optimized.md)

---

## 1. 这份完整方案文档是做什么的

完整方案文档用于指导你把 **DeepSeek 模型通过 CCS / CC Switch 本地代理转发给 Codex CLI 或 Codex Desktop 使用**。

核心目标是：

```text
Codex CLI / Codex Desktop
    ↓  OpenAI Responses API
CCS / CC Switch 本地代理
    ↓  协议转换、Provider 选择、故障转移
DeepSeek / OpenRouter / SiliconFlow / OpenAI / 本地模型等
```

文档的重点不是只给一段配置，而是从零开始覆盖：

- CCS / CC Switch 的安装
- Codex 的安装
- DeepSeek API Key 的准备和验证
- CCS 里添加 DeepSeek Provider
- CCS Proxy 启动和端口确认
- Codex `config.toml` 配置
- Windows 脚本包的使用方式
- Codex Desktop 和 Codex CLI 的验证
- 在 CCS 里继续添加其他模型
- 在不同模型之间切换
- 常见报错排查

---

## 2. 文档里包含的主要章节

### 2.1 总体结论和架构说明

文档开头说明了推荐架构：**Codex 不直接连接 DeepSeek，而是只连接本地 CCS 代理**。

原因是：

- Codex 自定义 Provider 侧使用 `responses` 协议。
- DeepSeek 官方 OpenAI-compatible API 主要是 Chat Completions 风格。
- 因此需要 CCS 在中间做转发和适配。

---

### 2.2 端口说明：`3000` 和 `15721`

文档专门说明了两个常见端口的区别：

| 端口 | 适用场景 |
|---|---|
| `3000` | 你提供的 Windows 脚本包默认使用的 CCS OpenAI-compatible 地址 |
| `15721` | 官方 CC Switch Proxy 文档里的默认监听端口 |

文档建议以 **CCS Proxy 面板中实际显示的监听地址** 为准。

---

### 2.3 安装 Node.js 和 Codex

文档包含 Windows、macOS、Linux / WSL 三类环境的 Codex 安装步骤。

包括：

- 安装 Node.js
- 验证 `node` 和 `npm`
- 通过 npm 安装 Codex CLI
- 国内网络慢时使用 npm 镜像源
- 验证 `codex --version`

---

### 2.4 安装 CCS / CC Switch

文档新增了 CCS / CC Switch 的安装部分，覆盖：

- Windows MSI 安装方式
- Windows Portable 绿色版方式
- macOS Homebrew 安装方式
- macOS dmg / zip 安装方式
- Linux deb / rpm / AppImage 安装方式
- Arch Linux 安装方式

同时说明了安装后需要检查的内容：

- CC Switch 主窗口是否正常打开
- 系统托盘是否出现图标
- 是否能看到 Codex 应用
- 是否能进入 Provider 管理页和 Proxy 面板

---

### 2.5 DeepSeek API Key 准备和验证

文档说明了如何：

- 创建 DeepSeek API Key
- 在 macOS / Linux / WSL 中用 `curl` 验证 DeepSeek
- 在 Windows PowerShell 中用 `Invoke-RestMethod` 验证 DeepSeek
- 排查 Key、余额、网络、模型名等问题

---

### 2.6 在 CCS 中添加 DeepSeek Provider

文档详细写了如何在 CCS 里添加：

```text
DeepSeek - V4 Pro - Codex
DeepSeek - V4 Flash - Codex
```

并说明：

- `deepseek-v4-pro` 适合复杂代码、多文件重构、架构设计、疑难排错。
- `deepseek-v4-flash` 适合快速问答、小脚本、简单修改、低成本任务。

---

### 2.7 启动 CCS Proxy 并接管 Codex

文档说明了 CCS Proxy 的推荐配置：

```text
Host: 127.0.0.1
Port: 3000 或 15721
Enable Codex takeover: ON
Request timeout: 120s 或 300s
Enable logs: ON
```

还包含 `/v1/models` 的验证命令，用来确认 Codex 之前先确认 CCS 本地代理是否可用。

---

### 2.8 推荐的 Codex 配置方式

文档采用你提供脚本包里的核心方式：

```text
Codex config.toml
    +
用户环境变量 CCS_API_KEY
```

重点配置包括：

```toml
model_provider = "ccs_deepseek"
model = "deepseek-v4-pro"

[model_providers.ccs_deepseek]
base_url = "http://127.0.0.1:3000/v1"
env_key = "CCS_API_KEY"
wire_api = "responses"
```

文档也说明了如果你用官方默认端口，需要把 `3000` 改成 `15721`。

---

### 2.9 Codex Desktop 注意事项

文档专门说明：

- Codex Desktop 通常看顶层默认配置。
- 只写 `[profiles.deepseek]` 不一定影响桌面端。
- 修改 `config.toml` 后，需要完全退出 Codex Desktop，包括托盘，再重新打开。

这部分吸收了你提供的 `Fix-Codex-Desktop-DeepSeek` 脚本思路。

---

### 2.10 两个 Windows 工具包的使用说明

文档说明了你提供的两个压缩包分别适合什么场景。

#### `Fix-Codex-Desktop-DeepSeek`

适合一次性修复 Codex Desktop，让它默认走 CCS DeepSeek。

#### `Codex-Provider-Switcher-Login-CN`

适合在下面两种模式之间切换：

```text
CCS DeepSeek
OpenAI 官方登录账户
```

文档还说明了脚本实际会做什么：

- 创建或修改 `.codex/config.toml`
- 自动备份原配置
- 写入 `ccs_deepseek` Provider
- 写入 `CCS_API_KEY` 用户环境变量
- 切回 OpenAI 官方时依赖 Codex Desktop 登录账户

---

### 2.11 验证 Codex 是否已经走 CCS

文档提供了 CLI 和 Desktop 两种验证方式。

CLI 示例：

```bash
codex exec -m deepseek-v4-pro "只回复：ccs deepseek ok"
```

成功标准包括：

- Codex 正常返回
- CCS Proxy 日志出现 `/v1/responses` 请求
- CCS 上游命中 DeepSeek Provider
- DeepSeek 用量有变化

---

### 2.12 在 CCS 里继续添加其他模型

文档说明了添加其他模型的推荐原则：

```text
一个模型一个 Provider
```

并给了命名规则：

```text
供应商 - 模型 - 用途
```

示例包括：

```text
DeepSeek - V4 Pro - Codex
DeepSeek - V4 Flash - Codex
OpenRouter - Qwen Coder - Codex
SiliconFlow - Qwen Coder - Codex
OpenAI - Official Login - Codex
Local - Ollama Qwen Coder - Codex
```

---

### 2.13 如何切换到其他模型

文档介绍了多种切换方式：

1. 在 CCS UI 里切换 Provider。
2. 使用系统托盘快速切换。
3. Codex CLI 使用 `--profile` 切换。
4. Codex CLI 使用 `-m` 临时指定模型。
5. 使用你提供的 Windows 菜单脚本在 DeepSeek / OpenAI 官方之间切换。

文档同时强调：长期稳定使用时，**优先在 CCS 里切 Provider**。

---

### 2.14 推荐日常使用策略

文档把日常使用分为三类：

| 使用策略 | 推荐模型 |
|---|---|
| 成本优先 | `deepseek-v4-flash` |
| 质量优先 | `deepseek-v4-pro` |
| 稳定性优先 | 在 CCS 中配置多个 Provider 做备用 |

---

### 2.15 常见问题排查

文档包含常见错误的排查路径，包括：

- Codex 仍然访问 OpenAI 官方接口
- `404 Not Found`
- `401 Invalid proxy access key`
- DeepSeek 401 或余额错误
- `3000` 和 `15721` 端口混用
- 流式输出卡住
- PowerShell 中文乱码
- OpenAI 官方登录模式被环境变量干扰

---

### 2.16 最小可用清单和推荐执行顺序

文档最后提供了两块非常实用的内容：

#### 最小可用清单

包含：

- CCS DeepSeek Provider 配置
- CCS Proxy 配置
- Codex `config.toml` 最小配置
- 验证命令

#### 推荐执行顺序

从零部署时按 15 个步骤执行：

1. 安装 Node.js
2. 安装 Codex
3. 安装 CC Switch
4. 创建 DeepSeek API Key
5. 单独测试 DeepSeek
6. 在 CCS 里添加 DeepSeek Provider
7. 启动 CCS Proxy
8. 确认端口
9. 测试 `/v1/models`
10. 写入 Codex `config.toml`
11. 设置 `CCS_API_KEY`
12. 重启 Codex
13. 验证 Codex
14. 添加 Flash 和其他备用模型
15. 通过 CCS UI 或托盘切换 Provider

---

## 3. 文档相比上一版优化了什么

这版完整文档主要优化了以下内容：

1. 新增了 CCS / CC Switch 安装步骤。
2. 吸收了你提供的两个 Windows 脚本包里的做法。
3. 把 Windows Codex Desktop 场景作为重点处理。
4. 增加了 `CCS_API_KEY` 环境变量方案。
5. 明确区分了 `3000` 和 `15721` 两种端口。
6. 增加了 DeepSeek API 单独验证步骤。
7. 增加了 CCS `/v1/models` 验证步骤。
8. 增加了如何在 CCS 中添加其他模型。
9. 增加了多种模型切换方式。
10. 增加了更完整的故障排查清单。

---

## 4. 推荐你怎么使用这份完整方案

如果你是第一次部署，建议直接从完整文档的第 3 章开始按顺序执行。

推荐路线：

```text
安装 Node.js
→ 安装 Codex
→ 安装 CCS / CC Switch
→ 验证 DeepSeek Key
→ CCS 添加 DeepSeek Provider
→ 启动 CCS Proxy
→ 测试 /v1/models
→ 配置 Codex config.toml
→ 设置 CCS_API_KEY
→ 重启 Codex
→ 验证 Codex 是否走 CCS
```

如果你已经装好了 CCS 和 Codex，只需要重点看：

- 第 7 章：在 CCS 里添加 DeepSeek Provider
- 第 8 章：启动 CCS Proxy 并接管 Codex
- 第 9 章：推荐的 Codex 配置方式
- 第 11 章：验证 Codex 是否已经走 CCS
- 第 12、13 章：添加和切换其他模型

---

## 5. 文件链接

完整方案文档：[`ccs-deepseek-codex-guide-optimized.md`](./ccs-deepseek-codex-guide-optimized.md)

如果在 ChatGPT 沙盒中查看或下载，请使用对话中提供的附件链接。
