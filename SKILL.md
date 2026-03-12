# Meego API Skill

飞书项目开放平台（Meego）API 调用能力集。用于查询工作项、节点、估分、用户信息等。

## 何时使用此 Skill

- 需要查询飞书项目中的工作项数据
- 需要查询节点负责人和排期信息
- 需要获取视图中的工作项列表
- 用户提到"飞书项目"、"Meego"、"工作项估分"、"节点估分"

## 核心概念

### 术语对照

| 业务概念 | API 字段 |
|---------|---------|
| 空间 | `project_key` |
| 工作项类型 | `work_item_type_key`（如 story、issue、task） |
| 工作项实例 | `work_item_id` |
| 节点 | `node_id` / `state_key` |
| 节点负责人 | `node_owners` / `current_nodes.owners` |
| 节点排期/估分 | `workflow_infos.workflow_nodes.schedules` |
| 子任务排期/估分 | `sub_tasks.schedules` |
| 用户标识 | `user_key` |

### 估分统计口径

**⚠️ 重要**：Meego 有两种估分统计口径：

1. **节点级别估分**（推荐）
   - 数据位置：`workflow_infos.workflow_nodes[].schedules[].points`
   - 适用场景：节点负责人直接填写的估分
   - API：`POST /open_api/:project_key/work_item/:work_item_type_key/query` + `expand.need_workflow: true`

2. **子任务级别估分**
   - 数据位置：`workflow/task` API 返回的 `sub_tasks[].schedules[].points`
   - 适用场景：子任务负责人填写的估分
   - API：`GET /open_api/:project_key/work_item/:work_item_type_key/:work_item_id/workflow/task`

---

## 认证方式

### 获取 Plugin Access Token

```bash
curl -X POST "https://meego.larkoffice.com/open_api/authen/plugin_access_token" \
  -H "Content-Type: application/json" \
  -d '{
    "plugin_id": "MII_xxx",
    "plugin_secret": "xxx",
    "type": 0
  }'
```

**参数说明**：
- `plugin_id`: 插件 ID（由管理员提供）
- `plugin_secret`: 插件密钥
- `type`: 0 = 正式 Token，1 = 虚拟 Token

**返回**：
```json
{
  "data": {
    "token": "p-xxx"  // plugin_access_token
  }
}
```

**Header 使用**：
```
X-Plugin-Token: {plugin_access_token}
X-User-Key: {user_key}  // 操作用户的 user_key
```

**Token 过期处理**：
- 错误码 `err_code: 10022` 表示 Token 过期
- 需要重新获取 Token

---

## API 调用

### 1. 查询用户信息

**获取指定用户详情**：
```bash
curl -X POST "https://meego.larkoffice.com/open_api/user/query" \
  -H "X-Plugin-Token: {token}" \
  -H "Content-Type: application/json" \
  -d '{"user_keys": ["user_key_1", "user_key_2"]}'
```

**返回字段**：
- `name.zh_cn`: 中文姓名
- `name.en_us`: 英文姓名
- `email`: 邮箱
- `avatar_url`: 头像

---

### 2. 查询视图中的工作项列表

**获取视图工作项 ID 列表**：
```bash
curl -X GET "https://meego.larkoffice.com/open_api/{project_key}/fix_view/{view_id}?quick_filter_id={filter_id}" \
  -H "X-Plugin-Token: {token}" \
  -H "X-User-Key: {user_key}"
```

**返回**：
```json
{
  "data": {
    "work_item_id_list": [123, 456, 789]
  }
}
```

---

### 3. 查询工作项详情（含节点估分）

**API**：
```bash
curl -X POST "https://meego.larkoffice.com/open_api/{project_key}/work_item/{work_item_type_key}/query" \
  -H "X-Plugin-Token: {token}" \
  -H "X-User-Key: {user_key}" \
  -H "Content-Type: application/json" \
  -d '{
    "work_item_ids": [123, 456],
    "expand": {"need_workflow": true}
  }'
```

**⚠️ 关键参数**：`expand.need_workflow: true` 必须设置，否则不返回节点估分信息。

**返回数据结构**：

```json
{
  "data": [{
    "id": 123,
    "name": "工作项标题",
    "current_nodes": [{
      "id": "state_10",
      "name": "技术设计",
      "owners": ["user_key_1"]
    }],
    "workflow_infos": {
      "workflow_nodes": [{
        "name": "技术设计",
        "state_key": "state_10",
        "owners": ["user_key_1"],
        "schedules": [{
          "points": 2.5,
          "estimate_start_date": 1772985600000,
          "estimate_end_date": 1773417599999,
          "owners": ["user_key_1"]
        }]
      }]
    }
  }]
}
```

**节点估分提取代码**：
```python
for item in data:
    wf_infos = item.get('workflow_infos', {})
    nodes = wf_infos.get('workflow_nodes', [])
    for node in nodes:
        for schedule in node.get('schedules', []):
            points = schedule.get('points', 0)
            owners = schedule.get('owners', [])
            # 按负责人统计估分
```

---

### 4. 查询工作项子任务

**API**：
```bash
curl -X GET "https://meego.larkoffice.com/open_api/{project_key}/work_item/{work_item_type_key}/{work_item_id}/workflow/task" \
  -H "X-Plugin-Token: {token}" \
  -H "X-User-Key: {user_key}"
```

**返回数据结构**：
```json
{
  "data": [{
    "node_name": "技术设计",
    "sub_tasks": [{
      "name": "子任务名称",
      "schedules": [{
        "owners": ["user_key_1"],
        "points": 3.0,
        "actual_work_time": 2.5
      }]
    }]
  }]
}
```

---

### 5. 跨空间搜索子任务

**API**：
```bash
curl -X POST "https://meego.larkoffice.com/open_api/work_item/subtask/search" \
  -H "X-Plugin-Token: {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "user_keys": ["user_key_1"],
    "page_size": 50
  }'
```

---

### 6. 按业务线筛选工作项

**获取业务线列表**：
```bash
curl -X GET "https://meego.larkoffice.com/open_api/{project_key}/businesses" \
  -H "X-Plugin-Token: {token}"
```

**返回**：
```json
{
  "data": [{
    "id": "6397ee3ea51cbf07cc552ae8",
    "name": "网络"
  }]
}
```

**在工作项筛选中使用**：
```bash
# 工作项详情中的 fields 字段
{
  "field_key": "business",
  "field_value": "6397ee3ea51cbf07cc552ae8"
}
```

---

## 常用场景

### 场景 1：查询某人负责的所有工作项

**步骤**：
1. 查询所有工作项
2. 检查 `current_nodes[].owners` 是否包含目标用户
3. 提取工作项名称、节点名称

---

### 场景 2：获取节点负责人估分明细

**需求**：展示某人负责的每个节点的估分明细

**步骤**：
1. 查询工作项详情（`need_workflow: true`）
2. 遍历 `workflow_infos.workflow_nodes`
3. 筛选 `schedules.owners` 包含目标用户的节点
4. 提取节点名称、估分、工作项标题

---

## 错误处理

### 常见错误码

| err_code | 含义 | 处理方式 |
|----------|------|---------|
| 10022 | Token 过期 | 重新获取 plugin_access_token |
| 30006 | 用户不存在 | 检查 user_key 是否正确 |
| 10302 | 用户已离职 | 跳过该用户 |

### API 限制

- 批量查询工作项：建议每批 ≤ 20 个
- Token 有效期：需要定期刷新
- 分页限制：不同 API 有不同限制

---

## MCP 文档搜索

Meego 提供 MCP（Model Context Protocol）服务，可搜索 API 文档：

```bash
curl -X POST "https://meego.larkoffice.com/mcp_server/knowledge?userKey={user_key}" \
  -H "Content-Type: application/json" \
  -d '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "id": 1,
    "params": {
      "name": "search_meegle_plugin_docs",
      "arguments": {"query": "搜索关键词"}
    }
  }'
```

---

## 配置示例

在 `TOOLS.md` 中添加：

```markdown
### Meego 配置
- Plugin ID: MII_xxx
- Plugin Secret: xxx（敏感信息，不要直接写入）
- API base URL: https://meego.larkoffice.com/open_api/
```

---

## 参考链接

- [飞书项目开放平台文档](https://project.feishu.cn/b/helpcenter/1p8d7djs)
- [Open API 错误码](https://project.feishu.cn/b/helpcenter/1p8d7djs/5aueo3jr)
- [术语对照表](https://project.feishu.cn/b/helpcenter/1p8d7djs/gcy4c27m)
