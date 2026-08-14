# Claude Code + DeepSeek 配置（学习总结）

## 我学到了什么

用环境变量把 Claude Code 接到 DeepSeek 上，用更低的成本跑 AI 编程助手。

核心思路就三件事：

- Claude Code 通过 `ANTHROPIC_BASE_URL` 指向 DeepSeek 的兼容接口，地址是 `https://api.deepseek.com/anthropic`
- 用 `ANTHROPIC_AUTH_TOKEN` 填上 DeepSeek 的 API Key
- 再用一堆 `ANTHROPIC_DEFAULT_*_MODEL` 变量，把 Opus / Sonnet / Haiku 不同层级分别映射到对应的 DeepSeek 模型

配置完之后，在项目目录敲 `claude` 就能用了。

三者关系：

| 组成 | 干什么的 |
|------|----------|
| Claude Code | 终端里的 AI 编程助手，能做代码生成、重构、调试、解释 |
| DeepSeek API | 提供和 Anthropic 兼容的接口，能调 DeepSeek 系列模型 |
| 环境变量 | 把两者连起来的桥，不用改 Claude Code 任何源码 |

---

## 任务一：装好 Claude Code（装过就跳过）

### 前置条件

- 装好 [Node.js](https://nodejs.org/zh-cn/download/) 18 及以上
- Windows 还要装 [Git for Windows](https://git-scm.com/download/win)，提供 bash 环境
- 在 [DeepSeek Platform](https://platform.deepseek.com/api_keys) 注册账号并创建 API Key

### 安装命令

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

装完验证，能输出版本号就说明成功了：

```bash
claude --version
```

### 遇到登录校验怎么办

如果弹「登录 claude.ai」的提示，编辑用户目录下的 `.claude.json`：

- macOS / Linux：`~/.claude.json`
- Windows：`C:\Users\你的用户名\.claude.json`

```json
{
  "hasCompletedOnboarding": true
}
```

保存后重启终端，再跑 `claude`，就不会再弹登录窗口了。

> Linux / macOS 如果遇到权限问题，命令前加 `sudo`。

---

## 任务二：拿到 DeepSeek API Key

去 [DeepSeek Platform](https://platform.deepseek.com/api_keys) 登录后创建 API Key，保存好，下一步配置环境变量要用。

> ⚠️ API Key 有账户操作权限，别提交到代码仓库、别分享。建议用系统密钥管理工具或 `.env` 文件管理，并把相关文件加进 `.gitignore`。

---

## 任务三：配置环境变量

### 每个变量是干嘛的

| 环境变量 | 说明 |
|----------|------|
| `ANTHROPIC_BASE_URL` | 指向 DeepSeek 兼容 Anthropic 协议的接口地址 |
| `ANTHROPIC_AUTH_TOKEN` | 你的 DeepSeek API Key |
| `ANTHROPIC_MODEL` | 默认用的模型 |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | 映射 Opus 层级（复杂推理任务）的模型 |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | 映射 Sonnet 层级（日常编程任务）的模型 |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | 映射 Haiku 层级（快速轻量任务）的模型 |
| `CLAUDE_CODE_SUBAGENT_MODEL` | 子任务 Agent 用的模型，建议用快的 |
| `CLAUDE_CODE_EFFORT_LEVEL` | 思考深度，可选 `low` / `medium` / `max` |

### Linux / macOS 写法

把 `<你的 DeepSeek API Key>` 换成真实 Key：

```bash
export ANTHROPIC_BASE_URL=https://api.deepseek.com/anthropic
export ANTHROPIC_AUTH_TOKEN=<你的 DeepSeek API Key>
export ANTHROPIC_MODEL=deepseek-v4-pro[1m]
export ANTHROPIC_DEFAULT_OPUS_MODEL=deepseek-v4-pro[1m]
export ANTHROPIC_DEFAULT_SONNET_MODEL=deepseek-v4-pro[1m]
export ANTHROPIC_DEFAULT_HAIKU_MODEL=deepseek-v4-flash
export CLAUDE_CODE_SUBAGENT_MODEL=deepseek-v4-flash
export CLAUDE_CODE_EFFORT_LEVEL=max
```

> 这些 `export` 只在当前终端会话生效。想永久生效，追加到 `~/.bashrc`（Bash）或 `~/.zshrc`（Zsh）末尾，再 `source ~/.bashrc` 立即生效。

### Windows（PowerShell）写法

```powershell
$env:ANTHROPIC_BASE_URL="https://api.deepseek.com/anthropic"
$env:ANTHROPIC_AUTH_TOKEN="<你的 DeepSeek API Key>"
$env:ANTHROPIC_MODEL="deepseek-v4-pro[1m]"
$env:ANTHROPIC_DEFAULT_OPUS_MODEL="deepseek-v4-pro[1m]"
$env:ANTHROPIC_DEFAULT_SONNET_MODEL="deepseek-v4-pro[1m]"
$env:ANTHROPIC_DEFAULT_HAIKU_MODEL="deepseek-v4-flash"
$env:CLAUDE_CODE_SUBAGENT_MODEL="deepseek-v4-flash"
$env:CLAUDE_CODE_EFFORT_LEVEL="max"
```

> `$env:` 赋值同样只在当前会话生效。想永久生效，去「系统属性 → 环境变量」加用户环境变量，或写进 PowerShell Profile（`$PROFILE`）。

### 怎么验证配好了

```bash
cd 你的项目目录
claude
/status
```

配对了会看到类似输出：

```
Base URL: https://api.deepseek.com/anthropic
Model: deepseek-v4-pro[1m]
Small fast model: deepseek-v4-flash
```

看到这些就说明 Claude Code 已经在用 DeepSeek V4 推理了。

> 如果显示的不对，逐项查：环境变量有没有设对、API Key 是否有效、变量名有没有拼错。

---

## 任务四：开始使用

进项目目录，跑 `claude`：

```bash
cd /path/to/my-project
claude
```

启动后进入交互界面，直接用自然语言描述需求，比如：

```text
# 解释当前项目结构
> 帮我梳理一下这个项目的目录结构和主要模块的作用

# 生成代码
> 给 user.go 新增一个根据邮箱查询用户的方法，并补充单元测试

# 调试问题
> 运行 npm test 后报错，帮我分析原因并修复
```

---

## 参考：速查表

### 环境变量完整清单

| 环境变量 | 值 | 必填 | 说明 |
|----------|-----|------|------|
| `ANTHROPIC_BASE_URL` | `https://api.deepseek.com/anthropic` | 是 | API 端点，指向 DeepSeek 的 Anthropic 兼容接口 |
| `ANTHROPIC_AUTH_TOKEN` | `sk-your-api-key` | 是 | DeepSeek API Key，身份认证用 |
| `ANTHROPIC_MODEL` | `deepseek-v4-pro[1m]` | 是 | 主模型，`[1m]` 表示 1M 上下文窗口 |
| `ANTHROPIC_SMALL_FAST_MODEL` | `deepseek-v4-flash` | 是 | 子 Agent 用的快速模型 |

### 模型速查

| 模型 | 能力 | 上下文 | 适用场景 |
|------|------|--------|----------|
| `deepseek-v4-pro[1m]` | 最强推理 | 1M tokens | 复杂架构设计、深度代码审查、疑难调试 |
| `deepseek-v4-flash` | 快速推理 | 1M tokens | 批量生成、简单 CRUD、写文档 |

### Shell 配置文件路径

| Shell | 配置文件 | 生效命令 |
|-------|----------|----------|
| zsh（macOS 默认） | `~/.zshrc` | `source ~/.zshrc` |
| bash（Linux 默认） | `~/.bashrc` | `source ~/.bashrc` |
| PowerShell（Windows） | 系统环境变量设置 | 重启 PowerShell |

### Claude Code 相关文件

| 文件 | 路径 | 作用 |
|------|------|------|
| `CLAUDE.md` | 项目根目录 | 项目规范，告诉 AI 技术栈、代码风格、约束 |
| `.claudeignore` | 项目根目录 | 忽略规则，防止 AI 读或改指定文件 |
| `settings.json` | `~/.claude/settings.json` | 全局设置，含 MCP 服务器、权限等 |

### 模型怎么选

| 场景 | 推荐 | 说明 |
|------|------|------|
| 复杂架构设计、深度重构 | `deepseek-v4-pro[1m]` | 推理强，适合要全局理解的任务 |
| 日常功能开发、代码补全 | `deepseek-v4-pro[1m]` | 综合性能好，覆盖大多数场景 |
| 快速问答、简单修改、子任务 | `deepseek-v4-flash` | 响应快、成本低，适合高频轻量任务 |
