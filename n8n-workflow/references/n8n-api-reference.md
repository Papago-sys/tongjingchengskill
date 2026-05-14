# n8n API 速查参考

本文档按需加载，用于快速查找 n8n API 和节点配置细节。

## n8n REST API

### 认证

所有 API 请求需携带 API Key：

```
Header: X-N8N-API-KEY <your-api-key>
```

### 核心端点

| 方法 | 端点 | 说明 |
|------|------|------|
| GET | `/api/v1/workflows` | 列出所有工作流 |
| GET | `/api/v1/workflows/:id` | 获取指定工作流 |
| POST | `/api/v1/workflows` | 创建工作流 |
| PUT | `/api/v1/workflows/:id` | 更新工作流 |
| DELETE | `/api/v1/workflows/:id` | 删除工作流 |
| POST | `/api/v1/workflows/:id/activate` | 激活工作流 |
| POST | `/api/v1/workflows/:id/deactivate` | 停用工作流 |
| POST | `/api/v1/executions` | 手动触发执行 |
| GET | `/api/v1/executions/:id` | 获取执行详情 |
| GET | `/api/v1/credentials` | 列出凭证 |

## 国内平台 API 速查

### 飞书 (Lark)

| 操作 | 方法 | 端点 |
|------|------|------|
| 获取 tenant_access_token | POST | `/open-apis/auth/v3/tenant_access_token/internal` |
| 发送文本消息 | POST | `/open-apis/im/v1/messages?receive_id_type=user_id` |
| 发送卡片消息 | POST | `/open-apis/im/v1/messages?receive_id_type=user_id` |
| 获取用户信息 | GET | `/open-apis/contact/v3/users/:user_id` |
| 读取消息 | GET | `/open-apis/im/v1/messages/:message_id` |

**发送消息请求体模板：**

```json
{
  "receive_id": "ou_xxx",
  "msg_type": "interactive",
  "content": "{\"config\":{\"wide_screen_mode\":true},\"header\":{\"title\":{\"tag\":\"plain_text\",\"content\":\"标题\"}},\"elements\":[{\"tag\":\"div\",\"text\":{\"tag\":\"plain_text\",\"content\":\"内容\"}}]}"
}
```

### 钉钉 (DingTalk)

| 操作 | 方法 | 端点 |
|------|------|------|
| 获取 access_token | GET | `/gettoken?appkey={key}&appsecret={secret}` |
| 发送工作通知 | POST | `/topapi/message/corpconversation/asyncsend_v2` |
| 发送群消息 | POST | `/robot/send?access_token={token}` |
| 读取回调事件 | - | 通过 Webhook 接收 |

**群机器人消息模板：**

```json
{
  "msgtype": "markdown",
  "markdown": {
    "title": "通知标题",
    "text": "### 标题\n> 内容\n> [链接](https://example.com)"
  },
  "at": {
    "isAtAll": false
  }
}
```

### 企业微信 (WeCom)

| 操作 | 方法 | 端点 |
|------|------|------|
| 获取 access_token | GET | `/cgi-bin/gettoken?corpid={id}&corpsecret={secret}` |
| 发送应用消息 | POST | `/cgi-bin/message/send?access_token={token}` |
| 获取部门列表 | GET | `/cgi-bin/department/list?access_token={token}` |
| 读取回调事件 | - | 通过 Webhook 接收 |

**应用消息模板：**

```json
{
  "touser": "UserID1|UserID2",
  "msgtype": "text",
  "agentid": 1000002,
  "text": {
    "content": "消息内容"
  }
}
```

## Expression 语法速查

| 表达式 | 说明 |
|--------|------|
| `{{ $json.field }}` | 当前节点输入数据 |
| `{{ $json.nested.field }}` | 嵌套字段访问 |
| `{{ $('Node Name').item.json.field }}` | 引用其他节点的输出 |
| `{{ $env.VARIABLE }}` | 读取环境变量 |
| `{{ $now }}` | 当前时间 |
| `{{ $today }}` | 今天日期 |
| `{{ $workflow.name }}` | 当前工作流名称 |
| `{{ $execution.id }}` | 当前执行 ID |
| `{{ $execution.mode }}` | 执行模式（trigger/test） |

## 错误处理模式

### 节点级错误处理

在节点设置中启用 "Continue On Fail"，然后用 IF 节点检查 `{{ $json.error }}`。

### 工作流级错误处理

使用 Error Trigger 节点创建独立错误处理工作流，捕获所有工作流的执行错误。

```json
{
  "name": "Error Handler",
  "nodes": [
    {
      "type": "n8n-nodes-base.errorTrigger",
      "name": "Error Trigger",
      "position": [250, 300]
    },
    {
      "type": "n8n-nodes-base.httpRequest",
      "name": "Send Alert",
      "position": [450, 300],
      "parameters": {
        "method": "POST",
        "url": "https://oapi.dingtalk.com/robot/send?access_token={{ $env.DINGTALK_TOKEN }}",
        "sendBody": true,
        "bodyParameters": {
          "parameters": [
            { "name": "msgtype", "value": "text" },
            { "name": "text", "value": "{{ JSON.stringify($json) }}" }
          ]
        }
      }
    }
  ]
}
```
