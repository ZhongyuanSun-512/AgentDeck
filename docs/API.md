# AgentDeck 核心接口设计文档（API v1）

> **协议基线**：RESTful JSON（控制与写操作）+ Server-Sent Events（Agent 流式输出与实时日志）  
> **Base Path**：`/api/v1`

---

## 1. 通用规范

### 1.1 鉴权方式
除 `GET /api/v1/health` 与 `POST /api/v1/auth/login` 外，所有接口均需通过以下任一方式鉴权：
- **Cookie（PWA 默认）**：`Cookie: agentdeck_session=<token>`（`HttpOnly`, `SameSite=Lax`, HTTPS 下启用 `Secure`）
- **Header（脚本/调试）**：`Authorization: Bearer <token>`

### 1.2 统一响应格式

**成功响应**：
```json
{
  "ok": true,
  "data": {}
}
```

**错误响应**：
```json
{
  "ok": false,
  "error": {
    "code": "SESSION_BUSY",
    "message": "该会话当前有任务正在执行，请等待完成后再发送",
    "details": {
      "active_run_id": "run_01JXYZ..."
    }
  }
}
```

### 1.3 标准错误码

| HTTP 状态码 | `error.code` | 含义 |
| :--- | :--- | :--- |
| `400` | `INVALID_ARGUMENT` | 请求参数非法或缺失 |
| `401` | `UNAUTHORIZED` | 未登录或会话已过期 |
| `403` | `CONFIRM_REQUIRED` | 触及受保护服务（如 `ssh.service` / `agentdeck.service` 或用户配置的受保护项目），需显式 `confirm: true` |
| `404` | `NOT_FOUND` | 会话、任务、订阅或容器不存在 |
| `409` | `SESSION_BUSY` | 该会话已有运行中任务（单活锁拦截） |
| `429` | `RATE_LIMITED` | 登录尝试过于频繁 |
| `500` | `INTERNAL_ERROR` | 服务端内部错误 |
| `502` | `UPSTREAM_ERROR` | mihomo / Docker / 外部订阅源不可达或校验失败 |

### 1.4 幂等性约定
所有可能触发状态变更或执行的写接口（尤其是发送 Agent 消息），客户端应携带 Header：
```http
X-Request-Id: <client-uuid-v4>
```
弱网重试携带相同 `X-Request-Id` 时，服务端直接返回既有 `run_id`，保证不会重复启动 Agent。

---

## 2. 系统与认证接口

### 2.1 健康检查（免鉴权）
`GET /api/v1/health`

```json
{
  "ok": true,
  "data": {
    "status": "ok",
    "version": "0.1.0",
    "uptime_sec": 3621
  }
}
```

### 2.2 登录与登出
`POST /api/v1/auth/login`

Request:
```json
{
  "password": "your-admin-password",
  "device_name": "Sean's iPhone"
}
```

Response (`200 OK`, 同时写入 `Set-Cookie: agentdeck_session=...`):
```json
{
  "ok": true,
  "data": {
    "token": "adk_live_...",
    "expires_at": 1798500000
  }
}
```

`POST /api/v1/auth/logout` — 吊销当前 Session 并清除 Cookie。  
`GET /api/v1/auth/me` — 校验当前登录态并返回设备信息。

### 2.3 环境探测与初始化信息
`GET /api/v1/bootstrap`

前端启动后调用，按宿主机实际可用模块动态渲染底部导航栏与 Agent Tab。

```json
{
  "ok": true,
  "data": {
    "hostname": "debian-server",
    "agent_user": "sean",
    "modules": {
      "agents": {
        "codex": { "available": true, "version": "0.180.0", "priority": 1 },
        "agy": { "available": true, "version": "1.6.4", "priority": 2 },
        "claude": { "available": true, "version": "2.1.214", "priority": 3 }
      },
      "mihomo": { "available": true, "controller": "127.0.0.1:9090" },
      "docker": { "available": true },
      "systemd": { "available": true }
    },
    "workspaces": [
      { "name": "AgentDeck", "path": "/home/sean/projects/AgentDeck", "pinned": true }
    ]
  }
}
```

---

## 3. Multi-Agent 会话与流式执行接口

> `:provider` 取值：`codex` | `agy` | `claude`

### 3.1 获取某厂商的会话列表
`GET /api/v1/agents/:provider/sessions?limit=30`

```json
{
  "ok": true,
  "data": {
    "provider": "codex",
    "sessions": [
      {
        "id": "01a26a05-1bc6-7063-8e1e-f4f9702da97f",
        "title": "规划分班模块解耦方案",
        "cwd": "/home/sean/projects/yi-jiaowu",
        "model": "gpt-5-codex",
        "updated_at": 1797075049,
        "running": false,
        "active_run_id": null,
        "external_active": false
      }
    ]
  }
}
```

### 3.2 获取单个会话详情与历史消息
`GET /api/v1/agents/:provider/sessions/:sessionId`

```json
{
  "ok": true,
  "data": {
    "id": "b6e855d9-c809-477d-8781-6a6ebf41fbe9",
    "provider": "agy",
    "title": "阅读交接文档并讨论任务需求",
    "cwd": "/home/sean/projects/AgentDeck",
    "updated_at": 1798180320,
    "active_run": {
      "run_id": "run_01JXYZ...",
      "status": "running",
      "permission_mode": "full",
      "started_at": 1798180300,
      "last_seq_id": 42
    },
    "external_active": false,
    "messages": [
      {
        "id": "step_0",
        "role": "user",
        "content": "请你先阅读一下交接文档...",
        "created_at": 1798177731
      },
      {
        "id": "step_1",
        "role": "assistant",
        "content": "已完整阅读 HANDOFF.md...",
        "tool_calls": [
          { "name": "read_file", "summary": "HANDOFF.md", "status": "completed" }
        ],
        "created_at": 1798177755
      }
    ]
  }
}
```
> **前端锁定规则**：当 `active_run != null` 时，自动挂载 `GET /api/v1/runs/{active_run.run_id}/events` 订阅实时流，锁定输入框直到收到 `done` / `error` / `cancelled` 事件。

### 3.3 创建新会话并发送首条消息
`POST /api/v1/agents/:provider/sessions`

Headers: `X-Request-Id: <uuid>`

Request:
```json
{
  "cwd": "/home/sean/projects/AgentDeck",
  "prompt": "帮我检查一下当前仓库结构",
  "permission_mode": "readonly",
  "model": ""
}
```
> `permission_mode` 枚举：`full`（默认最高权限）| `readonly`（只读问答，省 token）

Response (`202 Accepted`):
```json
{
  "ok": true,
  "data": {
    "run_id": "run_01JXYZ999",
    "provider": "codex",
    "session_id": "",
    "status": "running",
    "permission_mode": "readonly",
    "stream_url": "/api/v1/runs/run_01JXYZ999/events"
  }
}
```
> 新建会话的原生 `session_id` 在 CLI 输出首个会话元数据事件后，会通过 SSE `session_bound` 事件推送给前端并回填到 `agent_runs`。

### 3.4 向已有会话发送消息
`POST /api/v1/agents/:provider/sessions/:sessionId/messages`

Headers: `X-Request-Id: <uuid>`

Request:
```json
{
  "prompt": "按这个架构开始写 Milestone 1 的 store 层",
  "permission_mode": "full"
}
```

Response (`202 Accepted` / 若会话忙碌返回 `409 SESSION_BUSY`):
```json
{
  "ok": true,
  "data": {
    "run_id": "run_01JXYZ888",
    "provider": "codex",
    "session_id": "01a26a05-1bc6-7063-8e1e-f4f9702da97f",
    "status": "running",
    "permission_mode": "full",
    "stream_url": "/api/v1/runs/run_01JXYZ888/events"
  }
}
```

### 3.5 中止正在执行的任务
`POST /api/v1/runs/:runId/cancel`

向子进程组发送 `SIGTERM`（超时 5s 升级 `SIGKILL`），释放会话单活锁并写入 `cancelled` 终态事件。

### 3.6 订阅任务流式事件（SSE 断点续传核心）
`GET /api/v1/runs/:runId/events?after_seq=42`  
Headers（可选，优先级高于 query）：`Last-Event-ID: 42`

Response Headers:
```http
Content-Type: text/event-stream
Cache-Control: no-cache, no-transform
Connection: keep-alive
X-Accel-Buffering: no
```

SSE 事件帧格式（每 15 秒无事件自动发 `: ping\n\n` 保活）：
```text
id: 43
event: session_bound
data: {"session_id":"01a26a05-1bc6-7063-8e1e-f4f9702da97f"}

id: 44
event: tool_use
data: {"call_id":"tc_1","name":"run_command","summary":"go test ./..."}

id: 45
event: tool_result
data: {"call_id":"tc_1","status":"ok","output_preview":"PASS ok ..."}

id: 46
event: text_delta
data: {"text":"测试全部通过，接下来我们..."}

: ping

id: 47
event: done
data: {"status":"completed","exit_code":0,"duration_ms":12450,"usage":{"input_tokens":1800,"output_tokens":420}}
```

---

## 4. mihomo 代理控制与订阅切换接口

### 4.1 获取代理总览（模式 + 代理组 + 当前节点）
`GET /api/v1/mihomo/overview`

```json
{
  "ok": true,
  "data": {
    "running": true,
    "mode": "Rule",
    "tun_enabled": true,
    "active_subscription_id": "sub_01",
    "groups": [
      {
        "name": "🔰 选择节点",
        "type": "Selector",
        "now": "🇭🇰 香港 01",
        "nodes": [
          { "name": "🇭🇰 香港 01", "type": "Trojan", "delay_ms": 48 },
          { "name": "🇯🇵 日本 02", "type": "Trojan", "delay_ms": 82 }
        ]
      }
    ]
  }
}
```

### 4.2 切换代理组节点 / 切换代理模式
- `PUT /api/v1/mihomo/proxies/:group`
  ```json
  { "node": "🇯🇵 日本 02" }
  ```
- `PATCH /api/v1/mihomo/mode`
  ```json
  { "mode": "Rule" }
  ```

### 4.3 连通性延迟测速（单节点或整组）
`POST /api/v1/mihomo/delay`

Request:
```json
{
  "target_type": "group",
  "target_name": "🔰 选择节点",
  "test_url": "http://www.gstatic.com/generate_204",
  "timeout_ms": 5000
}
```

Response:
```json
{
  "ok": true,
  "data": {
    "results": {
      "🇭🇰 香港 01": 45,
      "🇯🇵 日本 02": 79,
      "🇺🇸 美国 03": -1
    }
  }
}
```
> `-1` 表示超时或不可达。

### 4.4 机场订阅 URL 管理与一键安全切换
- `GET /api/v1/mihomo/subscriptions` — 列出已保存订阅（URL 中敏感 token 脱敏展示）
- `POST /api/v1/mihomo/subscriptions` — 新增订阅源
  ```json
  {
    "name": "主力机场",
    "url": "https://example.com/subscribe?token=xxx",
    "fetch_via_proxy": false
  }
  ```
- `DELETE /api/v1/mihomo/subscriptions/:id` — 删除订阅源
- `POST /api/v1/mihomo/subscriptions/:id/apply` — **执行 6 步安全切换流水线**（拉取 → 缓存 → 合并本机 `tun`/`external-controller` Override → `mihomo -t` 预检 → 原子备份替换 → 热重载，失败自动回滚）
  ```json
  {
    "ok": true,
    "data": {
      "subscription_id": "sub_01",
      "node_count": 46,
      "reloaded": true,
      "backup_file": "/etc/mihomo/config.yaml.bak.1798181000"
    }
  }
  ```

---

## 5. 运维与容器监测接口

### 5.1 系统资源概览与趋势
`GET /api/v1/ops/system?range=6h`

返回当前 CPU、内存、磁盘、Load、Uptime 及来自 `ops_metrics_samples` 的轻量历史采样数组。

### 5.2 Docker Compose 项目分组列表与控制
- `GET /api/v1/ops/compose`
  ```json
  {
    "ok": true,
    "data": {
      "projects": [
        {
          "name": "yi-jiaowu",
          "working_dir": "/home/sean/stacks/yi-jiaowu",
          "protected": false,
          "containers": [
            { "id": "a1b2c3d4", "name": "yi-jiaowu-backend", "state": "running", "status": "Up 11 days (healthy)" },
            { "id": "e5f6g7h8", "name": "yi-jiaowu-mysql", "state": "running", "status": "Up 11 days (healthy)" }
          ]
        },
        {
          "name": "infra-frp",
          "working_dir": "/home/sean/stacks/infra-frp",
          "protected": false,
          "containers": [
            { "id": "99887766", "name": "infra-frpc", "state": "running", "status": "Up 11 days" }
          ]
        }
      ]
    }
  }
  ```
- `POST /api/v1/ops/compose/:project/:action`（`:action` 为 `start` | `stop` | `restart`；若 `protected=true` 且为 `stop` 需传 `{"confirm": true}`）
- `GET /api/v1/ops/containers/:containerId/logs?tail=100`（SSE 实时日志流，每 15s 心跳，不落盘）

### 5.3 systemd 服务监测与日志
- `GET /api/v1/ops/systemd` — 返回受监控服务的状态、主 PID、内存占用、启动时间与 `protected` 标记
- `POST /api/v1/ops/systemd/:unit/:action`（`:action` 为 `start` | `stop` | `restart`）
- `GET /api/v1/ops/systemd/:unit/logs?tail=100`（SSE 透传 `journalctl -u <unit> -f`）
