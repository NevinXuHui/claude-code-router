# CCR (Claude Code Router) 配置指南

## 项目概述

CCR 是一个 Claude Code 路由器，可以将 Claude Code 的请求路由到不同的 LLM 提供商和模型。

## 项目架构

```
packages/
├── cli/        # 命令行工具 (ccr 命令)
├── server/     # HTTP 服务器 (配置管理、UI)
├── core/       # LLM 核心服务 (API 转换)
├── shared/     # 共享工具和类型
└── ui/         # Web 管理界面
```

## 安装与构建

### 1. 安装依赖
```bash
pnpm install
```

### 2. 构建项目
```bash
pnpm build
```

### 3. 全局安装
```bash
npm install -g .
```

## 配置文件

配置文件位置：`~/.claude-code-router/config.json`

### 基本配置结构

```json
{
  "LOG": true,
  "LOG_LEVEL": "debug",
  "HOST": "127.0.0.1",
  "PORT": 3456,
  "APIKEY": "your-api-key",
  "API_TIMEOUT_MS": "600000",
  "PROXY_URL": "",
  "transformers": [],
  "Providers": [...],
  "Router": {...}
}
```

## 配置 Claude 标准 API

### 提供商配置

```json
{
  "Providers": [
    {
      "name": "custom",
      "api_base_url": "http://your-api-endpoint/v1/messages",
      "api_key": "your-api-key",
      "models": [
        "claude-sonnet-4-5-20250929",
        "claude-opus-4-5-20250514",
        "claude-haiku-4-5-20251001"
      ],
      "transformer": {
        "use": ["Anthropic"]
      }
    }
  ]
}
```

**关键点**：
- `api_base_url`：使用 `/v1/messages` 端点（Claude 标准格式）
- `transformer`：使用 `Anthropic` 进行透传
- `models`：只添加可用的模型

### 路由配置

```json
{
  "Router": {
    "default": "custom,claude-sonnet-4-5-20250929",
    "background": "custom,claude-haiku-4-5-20251001",
    "think": "custom,claude-opus-4-5-20250514",
    "longContext": "custom,claude-sonnet-4-5-20250929",
    "longContextThreshold": 60000,
    "webSearch": "custom,claude-sonnet-4-5-20250929",
    "image": "custom,claude-sonnet-4-5-20250929"
  }
}
```

**路由类型说明**：
- `default` - 默认任务
- `background` - 后台任务（文件操作等）
- `think` - 推理任务（复杂思考）
- `longContext` - 长上下文任务（超过阈值）
- `webSearch` - 网络搜索任务
- `image` - 图像处理任务

## 配置 OpenAI 格式 API

如果 API 使用 OpenAI 格式（`/v1/chat/completions`）：

```json
{
  "Providers": [
    {
      "name": "openai-compatible",
      "api_base_url": "http://your-api-endpoint/v1/chat/completions",
      "api_key": "your-api-key",
      "models": ["model-name"],
      "transformer": {
        "use": ["OpenAI"]
      }
    }
  ]
}
```

## 常用命令

### 服务管理
```bash
ccr start      # 启动服务
ccr stop       # 停止服务
ccr restart    # 重启服务
ccr status     # 查看状态
```

### 使用 Claude Code
```bash
ccr code                    # 启动 Claude Code
ccr code "写一个函数"       # 带提示词启动
```

### 配置管理
```bash
ccr ui         # 打开 Web UI
ccr model      # 交互式模型选择
```

### 环境变量设置
```bash
eval "$(ccr activate)"     # 设置环境变量
claude                     # 直接使用 claude 命令
```

## Web UI 使用

1. 启动服务：`ccr start`
2. 打开 UI：`http://127.0.0.1:3456/ui/`
3. 在 UI 中可以：
   - 编辑配置
   - 查看日志
   - 管理模型
   - 查看服务状态

## 故障排查

### UI 无法访问

1. 检查服务状态：`ccr status`
2. 查看日志：`tail -f ~/.claude-code-router/logs/ccr-*.log`
3. 重启服务：`ccr restart`

### 配置文件错误

1. 验证 JSON 格式：`python3 -m json.tool ~/.claude-code-router/config.json`
2. 恢复备份：`cp ~/.claude-code-router/config.json.backup ~/.claude-code-router/config.json`

### 重新安装

```bash
npm uninstall -g @musistudio/claude-code-router
cd /path/to/project
pnpm build
npm install -g .
ccr restart
```

## 开发相关

### 构建脚本修改

如果需要修改构建配置，主要文件：
- `scripts/build-server.js` - 服务器构建
- `scripts/build-cli.js` - CLI 构建
- `scripts/build-core.js` - 核心构建

### UI 开发

```bash
cd packages/ui
pnpm dev        # 开发模式
pnpm build      # 构建
```

## 注意事项

1. **API 端点格式**：
   - Claude 格式：`/v1/messages`
   - OpenAI 格式：`/v1/chat/completions`

2. **Transformer 选择**：
   - `Anthropic`：Claude 格式透传
   - `OpenAI`：OpenAI 格式转换
   - 其他：`deepseek`, `gemini`, `openrouter` 等

3. **模型名称**：必须与 API 提供商支持的模型名称完全一致

4. **配置更新**：修改配置后需要重启服务 `ccr restart`

## 示例配置

完整的配置示例见项目根目录的 `config-update.json` 文件。

