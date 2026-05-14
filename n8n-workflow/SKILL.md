---
name: n8n-workflow
description: >-
  n8n 工作流自动化专家。此 skill 应在用户需要创建、调试、优化 n8n 工作流，
  或将业务需求转换为 n8n 自动化流程时触发。适用于 Docker 部署的 n8n 实例，
  涵盖国内平台（飞书、钉钉、企业微信等）对接、Webhook 触发、数据转换等场景。
  当用户提到"n8n"、"工作流"、"自动化流程"、"workflow automation"等关键词时应触发。
agent_created: true
---

# n8n Workflow Skill

n8n 工作流自动化构建与优化。专注于从零创建工作流、调试优化现有流程，以 Docker 部署方式为主，覆盖国内平台对接场景。

## 核心能力

- 从需求描述生成完整的 n8n workflow JSON
- 调试和优化已有工作流（性能、错误处理、结构）
- 国内平台集成（飞书、钉钉、企业微信）
- Docker 部署与运维指导

## n8n Workflow JSON 结构规范

每个 n8n workflow JSON 必须遵循以下结构：

```json
{
  "name": "工作流名称",
  "nodes": [...],
  "connections": {...},
  "settings": {
    "executionOrder": "v1"
  },
  "pinData": {},
  "versionId": null,
  "meta": {
    "templateCredsSetupCompleted": false
  },
  "tags": []
}
```

### 常用节点类型

| 节点类型 | 用途 | 说明 |
|----------|------|------|
| `n8n-nodes-base.webhook` | Webhook 触发 | 接收 HTTP 请求触发流程 |
| `n8n-nodes-base.httpRequest` | HTTP 请求 | 调用外部 API |
| `n8n-nodes-base.function` | JavaScript 函数 | 自定义数据处理逻辑 |
| `n8n-nodes-base.if` | 条件判断 | 分支逻辑控制 |
| `n8n-nodes-base.set` | 数据设置 | 修改/设置字段值 |
| `n8n-nodes-base.switch` | 多路分支 | 多条件路由 |
| `n8n-nodes-base.merge` | 数据合并 | 合并多个分支数据 |
| `n8n-nodes-base.loop` | 循环处理 | 遍历数组批量处理 |
| `n8n-nodes-base.code` | Code 节点 | 执行自定义 JS/Python 代码 |
| `n8n-nodes-base.scheduleTrigger` | 定时触发 | Cron 定时执行 |
| `n8n-nodes-base.errorTrigger` | 错误触发 | 捕获工作流错误 |
| `n8n-nodes-base.respondToWebhook` | Webhook 响应 | 返回 HTTP 响应 |

### 连接命名规范

- 使用语义化的连接名称：`main`、`error`、`success`、`fallback`
- 分支输出使用数组索引：`main: [[], []]`（第一个元素为 true 分支，第二个为 false 分支）

## 国内平台对接指南

### 飞书 (Lark)

**Webhook 事件订阅：**
1. 在飞书开放平台创建应用
2. 配置事件订阅 URL 指向 n8n Webhook 节点
3. 使用 HTTP Request 节点调用飞书 API 发送消息

**关键 API 端点：**
- 发送消息：`POST https://open.feishu.cn/open-apis/im/v1/messages`
- 获取用户信息：`GET https://open.feishu.cn/open-apis/contact/v3/users/{user_id}`

**节点配置要点：**
- 飞书事件签名验证需在 Function 节点中处理
- Content-Type 固定为 `application/json`
- 使用 tenant_access_token 认证（注意 token 缓存和刷新）

### 钉钉 (DingTalk)

**Webhook 机器人：**
1. 钉钉群设置中添加自定义机器人
2. 获取 Webhook 地址和加签密钥
3. 使用 HTTP Request 节点发送消息

**关键 API 端点：**
- 发送群消息：`POST https://oapi.dingtalk.com/robot/send?access_token={token}`
- 工作通知：`POST https://oapi.dingtalk.com/topapi/message/corpconversation/asyncsend_v2`

**加签计算（Function 节点示例）：**
```javascript
const crypto = require('crypto');
const timestamp = Date.now();
const stringToSign = timestamp + '\n' + $env.DINGTALK_SECRET;
const hmac = crypto.createHmac('sha256', $env.DINGTALK_SECRET);
hmac.update(stringToSign);
const sign = encodeURIComponent(hmac.digest('base64'));
return { timestamp, sign };
```

### 企业微信 (WeCom)

**Webhook 回调：**
1. 企业微信管理后台 → 应用管理 → 接收消息
2. 设置 API 接收 URL 指向 n8n Webhook
3. 验证回调需返回解密后的 echostr

**关键 API 端点：**
- 发送应用消息：`POST https://qyapi.weixin.qq.com/cgi-bin/message/send`
- 获取 access_token：`GET https://qyapi.weixin.qq.com/cgi-bin/gettoken`

**加解密处理：**
- 企业微信回调消息使用 AES 加密，需在 Code 节点中解密
- 推荐使用 `@wecom/crypto` 库或自行实现 AES-256-CBC 解密

## 工作流创建流程

### 需求分析阶段

1. 明确触发方式（Webhook / 定时 / 手动）
2. 梳理业务逻辑和数据流向
3. 确定涉及的第三方系统和 API
4. 设计错误处理和重试策略

### 工作流生成阶段

1. 按数据流顺序依次创建节点
2. 每个节点明确输入/输出数据结构
3. 在关键节点添加错误处理分支
4. 使用 Set 节点规范化数据格式
5. 使用 Function/Code 节点处理复杂转换逻辑

### 调试优化阶段

1. 检查节点间数据传递是否正确
2. 验证条件分支覆盖所有场景
3. 添加超时和重试机制
4. 添加日志节点用于排查问题
5. 使用 `$execution.mode` 区分测试和生产环境

## Docker 部署参考

### 基础部署

```bash
docker run -d \
  --name n8n \
  --restart unless-stopped \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  -e N8N_BASIC_AUTH_ACTIVE=true \
  -e N8N_BASIC_AUTH_USER=admin \
  -e N8N_BASIC_AUTH_PASSWORD=your_password \
  -e WEBHOOK_URL=https://your-domain.com/ \
  n8nio/n8n:latest
```

### docker-compose.yml 模板

```yaml
version: '3.8'
services:
  n8n:
    image: n8nio/n8n:latest
    container_name: n8n
    restart: unless-stopped
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=${N8N_USER}
      - N8N_BASIC_AUTH_PASSWORD=${N8N_PASSWORD}
      - WEBHOOK_URL=${WEBHOOK_URL}
      - N8N_ENCRYPTION_KEY=${ENCRYPTION_KEY}
      - GENERIC_TIMEZONE=Asia/Shanghai
      - TZ=Asia/Shanghai
    volumes:
      - n8n_data:/home/node/.n8n
volumes:
  n8n_data:
    driver: local
```

### 常用环境变量

| 变量 | 说明 | 推荐值 |
|------|------|--------|
| `N8N_ENCRYPTION_KEY` | 凭证加密密钥 | 随机 32 字符字符串 |
| `WEBHOOK_URL` | Webhook 公网地址 | `https://your-domain.com/` |
| `N8N_BASIC_AUTH_ACTIVE` | 启用基础认证 | `true` |
| `GENERIC_TIMEZONE` | 时区 | `Asia/Shanghai` |
| `N8N_METRICS` | 启用监控指标 | `true` |
| `EXECUTIONS_DATA_PRUNE` | 自动清理执行记录 | `true` |
| `EXECUTIONS_DATA_MAX_AGE` | 执行记录保留时间 | `168`（小时） |

## 最佳实践

- 始终为 Webhook 节点添加认证机制
- 使用环境变量存储敏感信息（API Key、Secret），不要硬编码
- 每个工作流至少包含一个错误处理路径
- 使用 IF 节点进行数据验证，在进入核心逻辑前校验输入
- 复杂工作流拆分为子工作流（Execute Workflow 节点）
- 定期使用 n8n 的导出功能备份工作流
- 生产环境建议配合 Nginx 反向代理 + HTTPS
- 使用 Function 节点时注意 `$input.item.json` 获取当前数据项

## 故障排查

当工作流出现问题时，按以下顺序排查：

1. 检查 n8n 容器日志：`docker logs n8n --tail 100`
2. 查看 n8n UI 中的 Execution 记录，定位失败节点
3. 检查 Webhook URL 是否可达（端口、防火墙、HTTPS 证书）
4. 验证 API 凭证是否过期（特别是飞书/钉钉的 access_token）
5. 检查数据格式是否符合下游节点预期（用 Set 节点打印中间数据）

## 参考资源

- 官方文档：`references/n8n-api-reference.md`（按需加载）
- n8n 节点列表：https://docs.n8n.io/integrations/builtin/core-nodes/
- Docker 部署指南：https://docs.n8n.io/hosting/installation/docker/
