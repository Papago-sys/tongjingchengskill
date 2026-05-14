# n8n-workflow

n8n 工作流自动化 Skill，用于 WorkBuddy。

## 功能

- 从需求描述生成完整的 n8n workflow JSON
- 调试和优化已有工作流
- 国内平台集成（飞书、钉钉、企业微信）
- Docker 部署与运维指导

## 文件结构

```
n8n-workflow/
├── SKILL.md                          # Skill 主文件
├── references/
│   └── n8n-api-reference.md          # n8n API 速查参考
└── assets/
    └── docker-compose.yml            # Docker 部署模板
```

## 安装

将 `n8n-workflow/` 目录复制到 WorkBuddy 的 skills 目录：

```bash
cp -r n8n-workflow ~/.workbuddy/skills/
```

## 使用

在 WorkBuddy 中提到 n8n 相关需求时，此 skill 会自动激活。

示例触发语：
- "帮我创建一个 n8n 工作流"
- "把飞书消息转发到钉钉群"
- "优化这个 n8n workflow"
