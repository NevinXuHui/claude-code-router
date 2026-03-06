# CCR 快速参考

## 当前配置

### API 信息
- **端点**：http://118.31.36.236:8990/v1/messages
- **格式**：Claude 标准格式
- **Transformer**：Anthropic（透传）

### 可用模型（仅 4.5 版本）
- `claude-sonnet-4-5-20250929` - 默认模型
- `claude-opus-4-5-20250514` - 思考模式
- `claude-haiku-4-5-20251001` - 后台任务

### 路由规则
| 场景 | 使用模型 |
|------|---------|
| 默认任务 | Sonnet 4.5 |
| 后台任务 | Haiku 4.5 |
| 思考模式 | Opus 4.5 |
| 长上下文 | Sonnet 4.5 |

## 常用命令

```bash
# 服务管理
ccr start                    # 启动服务
ccr stop                     # 停止服务
ccr restart                  # 重启服务
ccr status                   # 查看状态

# 使用 Claude Code
ccr code                     # 启动
ccr code "帮我写代码"        # 带提示词启动

# 配置管理
ccr ui                       # 打开 Web UI (http://127.0.0.1:3456/ui/)
ccr model                    # 交互式模型选择

# 环境变量
eval "$(ccr activate)"       # 设置环境变量后可直接用 claude 命令
```

## 在 Claude Code 中切换模型

```
/model custom,claude-opus-4-5-20250514      # 切换到 Opus
/model custom,claude-haiku-4-5-20251001     # 切换到 Haiku
/model custom,claude-sonnet-4-5-20250929    # 切换到 Sonnet
```

## 配置文件位置

- **配置文件**：`~/.claude-code-router/config.json`
- **日志目录**：`~/.claude-code-router/logs/`
- **备份文件**：`~/.claude-code-router/config.json.backup`

## 快速修改配置

### 方法 1：使用 Web UI
```bash
ccr ui
# 在浏览器中编辑配置
```

### 方法 2：直接编辑文件
```bash
vim ~/.claude-code-router/config.json
ccr restart
```

### 方法 3：使用 Python 脚本
```bash
python3 << 'EOF'
import json
with open('/Users/xuhui/.claude-code-router/config.json', 'r') as f:
    config = json.load(f)
# 修改配置
config['Providers'][0]['models'].append('new-model')
with open('/Users/xuhui/.claude-code-router/config.json', 'w') as f:
    json.dump(config, f, indent=2)
EOF
ccr restart
```

## 故障排查

```bash
# 查看服务状态
ccr status

# 查看日志
tail -f ~/.claude-code-router/logs/ccr-*.log

# 验证配置文件
python3 -m json.tool ~/.claude-code-router/config.json

# 恢复备份
cp ~/.claude-code-router/config.json.backup ~/.claude-code-router/config.json
ccr restart

# 完全重装
npm uninstall -g @musistudio/claude-code-router
cd /Users/xuhui/mine/Code/ai-tools/claude-code-router
pnpm build
npm install -g .
ccr restart
```

## 项目开发

```bash
# 构建项目
pnpm build

# 构建特定包
pnpm build:server
pnpm build:cli
pnpm build:core
pnpm build:ui

# 开发模式
pnpm dev:server
pnpm dev:ui

# 全局安装
npm install -g .
```

## 重要提示

1. ✅ 修改配置后必须重启服务
2. ✅ API 端点必须使用正确的格式（/v1/messages 或 /v1/chat/completions）
3. ✅ Transformer 必须与 API 格式匹配
4. ✅ 模型名称必须与提供商支持的完全一致

