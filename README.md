# AI Agent with Skills - n8n 工作流

一个功能完整的 n8n AI Agent 工作流，支持多模型切换、多轮对话、Skill 动态加载和国内平台对接。

## 功能特性

- **多模型支持**：OpenAI GPT-4o / Anthropic Claude / Ollama 本地模型
- **多轮对话**：会话历史管理，支持上下文连续对话
- **Skill 系统**：6 个内置 Skill + 自动匹配 + 自定义扩展
- **多平台对接**：Webhook API / 飞书 / 钉钉 / 企业微信
- **会话管理**：自动清理过期会话（24小时）

## 文件结构

```
tongjingchengskill/
├── README.md                              # 本文件
├── agent-workflow.json                    # n8n Agent 工作流（导入用）
├── n8n-workflow/                          # WorkBuddy n8n Skill
│   ├── SKILL.md
│   ├── references/n8n-api-reference.md
│   └── assets/docker-compose.yml
└── skills/                                # Agent 可用的 Skill 文件
    ├── _template/SKILL.md                 # Skill 模板
    ├── code-assistant/SKILL.md            # 代码助手
    ├── data-analyst/SKILL.md              # 数据分析
    └── workflow-builder/SKILL.md          # 工作流构建
```

## 快速开始

### 1. 导入工作流

1. 打开 n8n 界面（默认 `http://localhost:5678`）
2. 点击左上角菜单 → **Import from File**
3. 选择 `agent-workflow.json`
4. 配置凭证（见下方环境变量）

### 2. 配置环境变量

在 n8n 的环境变量或 `.env` 文件中设置：

```bash
# LLM 凭证（按需配置）
OPENAI_API_KEY=sk-xxx                    # OpenAI
ANTHROPIC_API_KEY=sk-ant-xxx             # Anthropic
OLLAMA_BASE_URL=http://localhost:11434    # Ollama 地址
OLLAMA_MODEL=llama3                      # Ollama 模型

# 国内平台（按需配置）
FEISHU_APP_ID=cli_xxx                    # 飞书 App ID
FEISHU_APP_SECRET=xxx                    # 飞书 App Secret
DINGTALK_TOKEN=xxx                       # 钉钉机器人 Token
DINGTALK_SECRET=xxx                      # 钉钉加签密钥
WECOM_CORP_ID=xxx                        # 企业微信 Corp ID
WECOM_CORP_SECRET=xxx                    # 企业微信 Corp Secret
WECOM_AGENT_ID=xxx                       # 企业微信应用 Agent ID
```

### 3. 在 n8n 中配置凭证

导入后需要配置以下凭证节点：

- **OpenAI GPT-4o**：创建 OpenAI API 凭证，填入 API Key
- **Anthropic Claude**：创建 Anthropic API 凭证，填入 API Key
- **Ollama Local**：无需凭证，确保 Ollama 服务运行中即可

### 4. 激活工作流

点击右上角开关，将工作流状态从 Inactive 切换为 Active。

## 使用方式

### Webhook 调用

```bash
# 基础对话（默认 OpenAI）
curl -X POST http://localhost:5678/webhook/agent \
  -H "Content-Type: application/json" \
  -d '{"message": "你好", "user_id": "user001"}'

# 指定模型
curl -X POST http://localhost:5678/webhook/agent \
  -H "Content-Type: application/json" \
  -d '{"message": "帮我写一个Python函数", "model": "anthropic", "user_id": "user001"}'

# 指定 Skill
curl -X POST http://localhost:5678/webhook/agent \
  -H "Content-Type: application/json" \
  -d '{"message": "分析这组数据", "skills": ["data-analyst"], "user_id": "user001"}'

# 多 Skill 组合
curl -X POST http://localhost:5678/webhook/agent \
  -H "Content-Type: application/json" \
  -d '{"message": "帮我写一个数据处理的自动化工作流", "skills": ["code-assistant", "workflow-builder"], "user_id": "user001"}'
```

### 响应格式

```json
{
  "response": "Agent 回复内容",
  "conversation_id": "user001-2026-05-14",
  "model": "openai",
  "usage": {
    "prompt_tokens": 150,
    "completion_tokens": 89,
    "total_tokens": 239
  }
}
```

## 内置 Skills

| Skill | 名称 | 触发关键词 | 功能 |
|-------|------|-----------|------|
| `code-assistant` | 代码助手 | 代码、编程、bug、API | 代码编写、审查、调试 |
| `data-analyst` | 数据分析 | 数据、分析、统计、报表 | 数据清洗、统计分析、可视化 |
| `translator` | 翻译助手 | 翻译、translate | 多语言翻译 |
| `summarizer` | 内容摘要 | 总结、摘要、summarize | 文章文档摘要 |
| `notification-helper` | 通知助手 | 通知、消息、飞书 | 消息格式化和发送 |
| `workflow-builder` | 工作流构建 | 工作流、自动化、n8n | n8n 工作流设计 |

## 自定义 Skill

### 方式一：修改工作流中的 Skill 注册表

在 `agent-workflow.json` 中找到 `Skill Loader` 节点，在 `skillRegistry` 对象中添加新 skill。

### 方式二：使用外部 Skill 文件

1. 复制 `skills/_template/SKILL.md` 创建新 skill
2. 在 Skill Loader 节点中添加文件读取逻辑
3. 参考 `skills/` 目录中的示例

### Skill 编写规范

每个 SKILL.md 必须包含：

```yaml
---
name: skill-id              # 唯一标识符
version: "1.0.0"            # 版本号
description: 一句话描述      # 功能说明
triggers:
  keywords:                 # 触发关键词列表
    - 关键词1
    - 关键词2
---
```

## 工作流架构

```
┌─────────────────────────────────────────────────────┐
│                  触发层 (Trigger)                     │
│  Webhook / n8n Chat / API 调用                       │
└────────────────────┬────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────┐
│                  输入解析 (Parse)                     │
│  提取消息、用户ID、模型选择、Skill 列表                 │
└────────────────────┬────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────┐
│                  会话管理 (Session)                   │
│  加载历史 / 上下文拼接 / 24h 自动清理                  │
└────────────────────┬────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────┐
│                Skill 加载器 (Skill Loader)            │
│  指定加载 / 关键词自动匹配 / Prompt 组装               │
└────────────────────┬────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────┐
│                 模型路由 (Model Router)               │
│  OpenAI / Anthropic / Ollama                         │
└────────────────────┬────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────┐
│                 响应格式化 (Format)                    │
│  统一输出格式 / 保存到会话历史                         │
└────────────────────┬────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────┐
│                 平台路由 (Platform Router)             │
│  Webhook / 飞书 / 钉钉 / 企业微信                     │
└─────────────────────────────────────────────────────┘
```

## Docker 部署

参考 `n8n-workflow/assets/docker-compose.yml`，使用以下命令启动：

```bash
# 生成加密密钥
ENCRYPTION_KEY=$(openssl rand -hex 16)

# 启动
docker compose up -d

# 查看日志
docker logs n8n -f
```

## 许可

MIT
