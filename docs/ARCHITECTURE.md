# AgentDeck 系统架构设计文档

> **版本**：v1.0-draft  
> **目标平台**：Debian 13 (x86_64) 服务端 + iOS Safari / PWA 移动端  
> **技术栈**：Go 服务端单文件静态二进制（内嵌 React + TypeScript + Vite + Tailwind PWA）+ 纯 Go SQLite（WAL 模式）

---

## 1. 设计目标与工程原则

`AgentDeck` 是一个面向移动端的个人服务器 **多 Agent 调度与轻量运维控制中心**，兼顾个人高可用救火能力与开源一键部署体验：

1. **零外部中间件依赖**：编译为单个静态 Go 二进制文件，不依赖 Redis、MySQL、RabbitMQ 或 Docker 容器化部署，开机由 `systemd` 托管。
2. **原生会话零割裂**：直接兼容宿主机已安装的 **Codex CLI**、**Antigravity (`agy`) CLI**、**Claude Code CLI** 的原生会话存储与登录态，手机与电脑（SSH/IDE）共享上下文。
3. **移动端高可用与断线无感续传**：Agent 执行生命周期与网络连接彻底解耦，通过服务端状态机 + SQLite 事件落盘（`seq_id`）+ SSE `Last-Event-ID` 断点续传 + 15 秒心跳，彻底解决 iOS 锁屏切后台和 frp/NAT 断连问题。
4. **控制面独立救火**：所有控制流量直连 `AgentDeck`，完全不依赖 mihomo 代理；即使代理节点全挂或订阅过期，依然可在手机端切节点、换订阅并热重载恢复网络。
5. **最小惊讶与安全边界**：运维能力由 `root` 守护进程执行，Agent 子进程强制降权为开发用户（`sean`）执行，避免污染代码仓库属主或丢失用户登录态。

---

## 2. 宿主机真实环境基线（Step 0 勘测结果）

| 维度 | 勘测实况 | 架构适配结论 |
| :--- | :--- | :--- |
| **操作系统与工具链** | Debian 13 (`6.12.95+deb13-amd64`), `Go 1.22.5`, `Node v24.22.0`, `npm 11.19.1` | 后端用 Go，前端用 Vite + React + Tailwind；构建时前端产物通过 `//go:embed` 内嵌 |
| **Codex CLI (P0)** | `codex-cli 0.180.0` (`/home/sean/.nvm/.../bin/codex`)；数据位于 `~/.codex/`，含 `state_5.sqlite`（`threads` 表）、`thread_history_1.sqlite`（`thread_turns`/`thread_items`）、`sessions/YYYY/MM/DD/rollout-*.jsonl` | 会话列表优先只读查询 `state_5.sqlite`；历史消息优先读 `thread_history_1.sqlite` 并兼容 `rollout-*.jsonl`；执行走 `codex exec [--json]` / `codex exec resume --json` |
| **Antigravity CLI (P0)** | `agy 1.6.4` (`/home/sean/.local/bin/agy`)；共享本地服务已运行（`agy server status` 可见 `PID`、`Active turns`）；`agy conversations list` 输出 ID/状态(`active`/`idle`)/标题；完整记录位于 `~/.gemini/antigravity-cli/brain/<id>/.system_generated/logs/transcript.jsonl` | 会话列表结合 `agy conversations list` 与 `brain/` 目录；运行态可感知 `active`/`idle`；执行走 `agy -p --output-format stream-json` + `-r <id>` |
| **Claude Code CLI (P1)** | `claude 2.1.214` (`/usr/local/bin/claude`)；原生会话位于 `~/.claude/projects/<encoded-cwd>/<sessionId>.jsonl` | 解析 JSONL 中的 `user`/`assistant`/`ai-title`/`cost-state` 等事件；执行走 `claude -p --output-format stream-json --verbose` + `-r <id>` |
| **mihomo 代理** | `/usr/local/bin/mihomo -d /etc/mihomo` 由 `mihomo.service` (systemd) 运行；`/etc/mihomo/config.yaml` 约 10,056 行整份订阅配置，包含 `external-controller: 127.0.0.1:9090`（无 secret）、`port: 7890`、`socks-port: 7891`、`tun` 透明代理段、`dns` 段；代理组均为 `select` 类型 | 日常控制直连 `127.0.0.1:9090` REST API；切换机场 URL 必须执行「**本机 Override 模板合并 + `mihomo -t` 校验 + 备份回滚 + 热重载**」，严禁裸覆盖破坏 `tun` 和 `external-controller` |
| **Docker & Compose** | `/var/run/docker.sock` 正常可用；现存 Compose 项目：`yi-jiaowu`（`/home/sean/stacks/yi-jiaowu`）、`infra-frp`（`/home/sean/stacks/infra-frp`，专用于公网 Web 服务暴露与测试，**非**公网 SSH 通道，SSH 走宿主机独立 `frpc`） | 通过 Docker Engine HTTP over Unix Socket 直接管理容器与按 `com.docker.compose.project` 分组；保护列表可按需配置 |
| **systemd 服务** | `mihomo.service`、`docker.service`、`ssh.service`、`cron.service` 等均为系统级单位 | `agentdeck.service` 以 `root` 运行，直接调用 `systemctl` / `journalctl` 零权限障碍 |

---

## 3. 总体系统架构

```mermaid
flowchart TB
    subgraph Client["移动端客户端 (iOS Safari / PWA)"]
        UI["React + TS + Tailwind UI"]
        SSEClient["SSE Client (Last-Event-ID + visibilitychange 续传)"]
    end

    subgraph Ingress["接入层 (独立于 mihomo 代理)"]
        LAN["Phase 1: 局域网直连 192.168.1.48:port"]
        FRP["Phase 3: frpc 自动 HTTPS (127.0.0.1:port)"]
    end

    subgraph Daemon["AgentDeck Go Daemon (systemd, UID=0 root)"]
        Router["HTTP Router + Auth Middleware + RateLimiter"]
        Embed["//go:embed 静态前端资源"]
        Broker["内存 SSE Broker (15s Keep-Alive + 扇出)"]
        Runner["SessionRunner 状态机 (单活互斥锁)"]
        Store["Repository 层 (SQLite WAL: agentdeck.db)"]

        subgraph Adapters["核心领域模块"]
            AgentMgr["AgentProvider 管理器"]
            MihomoMgr["mihomo 控制器 + Override 合并引擎"]
            OpsMgr["系统指标 + Docker Socket + systemd"]
        end
    end

    subgraph Subproc["降权子进程域 (UID=sean, HOME=/home/sean)"]
        Codex["codex exec --json"]
        Agy["agy -p --output-format stream-json"]
        Claude["claude -p --output-format stream-json"]
    end

    subgraph Host["宿主机基础设施"]
        MihomoSvc["mihomo (127.0.0.1:9090 + /etc/mihomo)"]
        DockerSock["/var/run/docker.sock"]
        Systemd["systemd / journalctl"]
    end

    UI -->|HTTP POST / GET| Ingress
    SSEClient -->|SSE Stream| Ingress
    Ingress --> Router
    Router --> Embed
    Router --> Runner
    Router --> Broker
    Router --> MihomoMgr
    Router --> OpsMgr

    Runner --> Store
    Runner --> Broker
    Runner --> AgentMgr
    AgentMgr -->|Credential UID=sean| Codex
    AgentMgr -->|Credential UID=sean| Agy
    AgentMgr -->|Credential UID=sean| Claude

    MihomoMgr --> MihomoSvc
    MihomoMgr --> Store
    OpsMgr --> DockerSock
    OpsMgr --> Systemd
    OpsMgr --> Store
```

---

## 4. 权限隔离与安全模型

### 4.1 双权限域设计（Root 控制面 + 降权 Agent 执行域）
为了同时满足「无缝控制 `systemd` / `/etc/mihomo`」与「100% 复用 `sean` 开发环境」，Daemon 严格划分两套执行权限：

- **守护进程主进程（`root`）**：
  - 负责监听网络端口、读写 `/var/lib/agentdeck/agentdeck.db`、操作 `systemctl` / `journalctl`、读写 `/etc/mihomo/` 与 `/var/run/docker.sock`。
- **Agent 子进程与原生会话读取（`agent_user: sean`）**：
  - 启动时通过 `os/user.Lookup("sean")` 解析 `UID`、`GID` 与附加组（含 `docker` 组），配置 `exec.Cmd.SysProcAttr.Credential`。
  - 完整构造 `sean` 的环境变量：`HOME=/home/sean`、`USER=sean`、`LOGNAME=sean`、`PATH`（包含 `/home/sean/.nvm/versions/node/<ver>/bin`、`/home/sean/.local/bin`、`/usr/local/go/bin`、`/usr/local/bin`、`/usr/bin`）。
  - **收益**：Agent 创建的代码文件与 Git Commit 属主始终为 `sean:sean`，直接复用 `/home/sean/.codex`、`/home/sean/.gemini`、`/home/sean/.claude` 的登录态与历史会话，且规避 CLI 在 `root` 下禁止 `--dangerously-skip-permissions` 的限制。

### 4.2 认证与访问控制演进
- **Phase 1（局域网真机验证）**：
  - 支持配置监听 `0.0.0.0:8765`（默认安全配置仍推荐 `127.0.0.1:8765`）。
  - 首次启动生成高强度随机管理员密码（或读取 `config.yaml` 中 bcrypt/argon2 哈希），登录后签发加密 `HttpOnly + SameSite=Lax` Session Cookie（同时支持 `Authorization: Bearer <token>` 便于接口调试）。
  - 登录接口接入令牌桶限流（单 IP 每分钟最多 5 次失败，超限触发冷却锁定）。
- **Phase 3（frpc 自动 HTTPS 公网暴露）**：
  - 切换为仅监听 `127.0.0.1:8765`，启用 Cookie `Secure` 标志。
  - 增加 **WebAuthn / Passkey（iOS Face ID 一键解锁）** 与 **Web Push（VAPID）**。

### 4.3 高危运维操作防误触护栏
- 对标记为**受保护目标**的核心宿主机服务（如 `ssh.service`、宿主机 SSH 隧道服务、`docker.service`、`agentdeck.service`，以及用户在配置中主动加入保护列表的 Compose 项目），执行 `stop` / `down` 时要求前端强二次确认并在请求中携带 `confirm: true`，防止手机端误操作导致失联。（注：`infra-frp` Compose 专用于公网 Web 测试暴露，不承担 SSH 连接，默认作为普通 Compose 项目正常管理。）
- 所有写操作（切换订阅、启停容器、重启 systemd、中止 Agent）统一写入 `audit_logs` 审计表。

---

## 5. 存储架构与数据库设计（无 Redis/MQ 方案）

### 5.1 架构选型结论
- **无需 Redis / 消息队列**：单机单进程架构下，`SQLite WAL（可靠持久化 + seq_id 排序）` + `Go 内存 SSE Broker（低延迟实时扇出）` + `Go sync.Mutex（单活锁）` 即可完整替代 Redis Pub/Sub、Redis Streams 与分布式锁，消除外部中间件故障面。
- **纯 Go SQLite（`modernc.org/sqlite`）+ Repository 隔离**：
  - 零 CGO，保持静态单二进制编译体验；
  - 启用 `PRAGMA journal_mode=WAL; PRAGMA synchronous=NORMAL; PRAGMA busy_timeout=5000; PRAGMA foreign_keys=ON;`；
  - 读写连接分离（写连接 `MaxOpenConns(1)` 彻底消除写锁冲突，读连接多并发无阻塞）；
  - 所有数据库访问封装在 `internal/store` 接口层之后，若未来演进为多机集群监控需要迁往 PostgreSQL/MySQL，业务代码零改动。

### 5.2 核心数据表设计（SQLite DDL 规划）

```sql
-- 1. 认证会话表（支持多设备登录与独立吊销）
CREATE TABLE auth_sessions (
    id            TEXT PRIMARY KEY,
    token_hash    TEXT NOT NULL UNIQUE,
    device_name   TEXT NOT NULL DEFAULT '',
    ip_address    TEXT NOT NULL DEFAULT '',
    created_at    INTEGER NOT NULL,
    expires_at    INTEGER NOT NULL,
    last_seen_at  INTEGER NOT NULL
);

-- 2. Agent 执行任务表（单活锁持久化状态 + 幂等去重）
CREATE TABLE agent_runs (
    id              TEXT PRIMARY KEY,          -- UUID
    provider        TEXT NOT NULL,             -- codex | agy | claude
    session_id      TEXT NOT NULL,             -- 原生会话 ID（新建会话首次返回后回填）
    cwd             TEXT NOT NULL,             -- 工作目录
    permission_mode TEXT NOT NULL,             -- full | readonly
    prompt          TEXT NOT NULL,             -- 本轮用户输入
    request_id      TEXT NOT NULL UNIQUE,      -- 客户端幂等键，防止弱网重发重复执行
    status          TEXT NOT NULL,             -- running | completed | failed | cancelled
    pid             INTEGER NOT NULL DEFAULT 0,
    exit_code       INTEGER,
    error_message   TEXT NOT NULL DEFAULT '',
    started_at      INTEGER NOT NULL,
    finished_at     INTEGER
);
CREATE INDEX idx_agent_runs_provider_session ON agent_runs(provider, session_id, started_at DESC);
CREATE INDEX idx_agent_runs_status ON agent_runs(status);

-- 3. Agent 流式事件日志表（支撑 SSE 断点续传）
CREATE TABLE run_events (
    seq_id      INTEGER PRIMARY KEY AUTOINCREMENT,
    run_id      TEXT NOT NULL REFERENCES agent_runs(id) ON DELETE CASCADE,
    event_type  TEXT NOT NULL,                 -- session_bound | text_delta | thinking | tool_use | tool_result | usage | status | error | done
    payload     TEXT NOT NULL,                 -- 标准化 JSON 字符串
    created_at  INTEGER NOT NULL
);
CREATE INDEX idx_run_events_run_seq ON run_events(run_id, seq_id ASC);

-- 4. 常用工作目录书签（便于手机端新建会话）
CREATE TABLE workspace_bookmarks (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    name        TEXT NOT NULL,
    path        TEXT NOT NULL UNIQUE,
    pinned      INTEGER NOT NULL DEFAULT 0,
    last_used_at INTEGER NOT NULL DEFAULT 0
);

-- 5. mihomo 机场订阅源管理表
CREATE TABLE mihomo_subscriptions (
    id              TEXT PRIMARY KEY,
    name            TEXT NOT NULL,
    url             TEXT NOT NULL,             -- 仅后端保存，列表接口默认脱敏返回
    fetch_via_proxy INTEGER NOT NULL DEFAULT 0,-- 0: 直连拉取, 1: 走本机 127.0.0.1:7890 拉取
    is_active       INTEGER NOT NULL DEFAULT 0,
    cache_path      TEXT NOT NULL DEFAULT '',  -- /etc/mihomo/subscriptions/<id>.yaml
    node_count      INTEGER NOT NULL DEFAULT 0,
    last_synced_at  INTEGER NOT NULL DEFAULT 0,
    last_error      TEXT NOT NULL DEFAULT '',
    created_at      INTEGER NOT NULL,
    updated_at      INTEGER NOT NULL
);

-- 6. 轻量运维监控采样表（为后续历史趋势图预留，按 TTL 自动清理）
CREATE TABLE ops_metrics_samples (
    ts              INTEGER PRIMARY KEY,       -- Unix 秒级时间戳
    cpu_percent     REAL NOT NULL,
    mem_used_bytes  INTEGER NOT NULL,
    mem_total_bytes INTEGER NOT NULL,
    disk_used_bytes INTEGER NOT NULL,
    disk_total_bytes INTEGER NOT NULL,
    load1           REAL NOT NULL,
    net_rx_bps      INTEGER NOT NULL DEFAULT 0,
    net_tx_bps      INTEGER NOT NULL DEFAULT 0
);

-- 7. 运维操作审计日志表
CREATE TABLE audit_logs (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    category    TEXT NOT NULL,                 -- auth | agent | mihomo | docker | systemd
    action      TEXT NOT NULL,
    target      TEXT NOT NULL,
    detail      TEXT NOT NULL DEFAULT '',
    success     INTEGER NOT NULL,
    created_at  INTEGER NOT NULL
);
CREATE INDEX idx_audit_logs_created_at ON audit_logs(created_at DESC);
```

### 5.3 数据保留策略（TTL 后台清理）
Daemon 内置每日定时清理任务，防止 SQLite 文件无限膨胀：
- `run_events`：保留最近 **30 天**（原始对话仍完整保存在各 Agent 原生存储中，删除事件流缓存不影响历史查看）；
- `ops_metrics_samples`：按每 15 秒采样保留 **7 天**（约 4 万行，体积 < 5MB）；
- `audit_logs`：保留最近 **90 天**；
- 容器实时日志与 `journalctl` 日志：**绝不落库**，全部按需流式透传。

---

## 6. 核心子系统详细设计

### 6.1 Multi-Agent 抽象层（`internal/agent`）

#### 统一接口定义
```go
type PermissionMode string

const (
    PermissionFull     PermissionMode = "full"     // 默认最高权限（无单次工具审批弹窗）
    PermissionReadOnly PermissionMode = "readonly" // 只读问答模式（省 token、禁止改文件）
)

type AgentProvider interface {
    Name() string // "codex" | "agy" | "claude"
    Detect(ctx context.Context) DetectInfo
    ListSessions(ctx context.Context, limit int) ([]SessionSummary, error)
    GetSessionHistory(ctx context.Context, sessionID string) (*SessionDetail, error)
    CheckExternalActive(ctx context.Context, sessionID string) (bool, string)
    BuildExecCmd(req ExecRequest) (*exec.Cmd, error)
    ParseStreamLine(line []byte) ([]NormalizedEvent, error)
}
```

#### 三大适配器落地映射

| 能力 | **Codex (`codex`) [P0]** | **Antigravity (`agy`) [P0]** | **Claude Code (`claude`) [P1]** |
| :--- | :--- | :--- | :--- |
| **会话列表来源** | 只读查询 `~/.codex/state_5.sqlite` `threads` 表（过滤 `archived=0`，按 `recency_at_ms DESC`） | 解析 `agy conversations list` + `brain/<id>` 元数据 | 扫描 `~/.claude/projects/*/*.jsonl` 提取首尾时间戳、`cwd`、`ai-title` |
| **历史消息读取** | 优先读 `thread_history_1.sqlite`（`thread_turns` + `thread_items`），`legacy` 模式回退解析 `rollout_path` JSONL | 解析 `brain/<id>/.system_generated/logs/transcript.jsonl`（`USER_INPUT` / `PLANNER_RESPONSE` / `GENERIC`） | 解析 `<sessionId>.jsonl` 中的 `user` / `assistant` 消息块 |
| **新建会话命令 (Full)** | `codex exec --json --dangerously-bypass-approvals-and-sandbox -C <cwd> <prompt>` | `agy -p --output-format stream-json --dangerously-skip-permissions <prompt>`（cwd 设为工作目录） | `claude -p --output-format stream-json --verbose --dangerously-skip-permissions <prompt>` |
| **恢复会话命令 (Full)** | `codex exec resume --json --dangerously-bypass-approvals-and-sandbox <id> <prompt>` | `agy -p --output-format stream-json --dangerously-skip-permissions -r <id> <prompt>` | `claude -p --output-format stream-json --verbose --dangerously-skip-permissions -r <id> <prompt>` |
| **只读问答模式 (`readonly`)** | 新建加 `-s read-only`；恢复加 `-c sandbox_mode="read-only"` | 传 `--mode plan`（构建前实测确认只读约束） | 传 `--permission-mode plan`（或限制只读 `--tools`） |
| **外部运行态检测** | 检查 `thread-writer-locks/` 与 rollout 文件近 5 秒写入活跃度 | 直接解析 `agy conversations list` 的 `active` 状态与 `agy server status` 的 `Active turns` | 检查对应 JSONL 文件近 5 秒写入活跃度 |

#### Session 单活并发锁机制
1. **锁粒度**：`(provider, session_id)` 为锁键（新建会话先以临时 `run_id` 占位，解析到首个原生 `session_id` 事件后原子升级绑定）。
2. **启动恢复**：Daemon 启动时将数据库里遗留的 `status='running'` 任务统一标记为 `failed`（原因：`daemon restarted`），防止僵尸锁。
3. **运行中前端交互**：
   - 前端打开会话时调用 `GET /api/v1/agents/:provider/sessions/:id`，响应明确返回 `active_run`（含 `run_id`、`started_at`、`last_seq_id`）及 `external_active` 标识；
   - 若存在 `active_run`，前端自动订阅该 `run_id` 的 SSE 流实时展示输出，锁定底部输入框（提示“执行中，完成后可继续输入”）并提供「中止任务」按钮；收到 `done` / `error` 事件后自动解锁输入框。
   - 若服务端收到针对运行中会话的 `POST /messages`，原子检查返回 `409 Conflict`。

---

### 6.2 高可用流式传输与断线无感续传

```mermaid
sequenceDiagram
    participant Phone as iOS PWA
    participant API as Go HTTP/SSE API
    participant Runner as SessionRunner
    participant DB as SQLite (WAL)
    participant CLI as Agent 子进程 (UID=sean)

    Phone->>API: POST /sessions/:id/messages (X-Request-Id)
    API->>Runner: 校验单活锁 + request_id 幂等
    Runner->>DB: INSERT agent_runs (status=running)
    Runner->>CLI: spawn 降权子进程
    API-->>Phone: 202 Accepted { run_id, status: "running" }

    Phone->>API: GET /runs/:run_id/events (SSE)
    loop 实时流式输出
        CLI-->>Runner: stdout JSONL 帧
        Runner->>DB: INSERT run_events -> 获得 seq_id
        Runner-->>API: Broker 广播 (id: seq_id, data: JSON)
        API-->>Phone: SSE 推送 (每 15s 发送 ": ping\n\n")
    end

    Note over Phone: iPhone 锁屏 / 切 5G / 网络断开<br/>CLI 与 Runner 不受影响继续运行并持续落盘 seq_id

    Note over Phone: 重新亮屏 (visibilitychange / online)
    Phone->>API: GET /runs/:run_id/events (Last-Event-ID: 42)
    API->>DB: SELECT * FROM run_events WHERE run_id=? AND seq_id > 42
    API-->>Phone: 瞬间回放 seq_id 43..68
    API-->>Phone: 无缝衔接实时 Broker 流直至 event: done
```

**反代与 NAT 抗断关键配置**：
- SSE 响应头强制设置：`Content-Type: text/event-stream`、`Cache-Control: no-cache, no-transform`、`Connection: keep-alive`、`X-Accel-Buffering: no`。
- 每 **15 秒**向活跃 SSE 流输出注释保活帧 `: ping\n\n`。
- 回放与实时订阅衔接去重：先订阅 Broker 缓冲队列 → 再查 SQLite `seq_id > lastSeq` 回放 → 丢弃 Broker 中 `seq_id <= maxReplayedSeq` 的重叠帧，确保**严格有序、不丢不重**。

---

### 6.3 mihomo 代理管理与安全订阅切换流水线

1. **控制面直连 (`http://127.0.0.1:9090`)**：
   - 自动解析 `/etc/mihomo/config.yaml` 中的 `external-controller` 与 `secret`（如有）；
   - 封装 Clash/mihomo 标准 API：获取代理组与节点状态、切换节点、并发/单点延迟测速（`GET /proxies/{name}/delay` / `GET /group/{group}/delay`）、切换代理模式（`Rule` / `Global` / `Direct`）、查询实时网速。
2. **本机配置保留模板（Override）**：
   - 首次初始化自动从现有 `/etc/mihomo/config.yaml` 提取本机基础设施段并持久化保存，确保无论切哪家机场都不会破坏宿主机网络：
     - 必保字段：`external-controller`、`secret`（如配置）、`port`、`socks-port`、`allow-lan`、`unified-delay`、`tun`（整段透明代理配置）；
     - 可选保留字段：`dns`、`hosts`（默认保留本机现行配置，允许用户在 UI 勾选是否跟随订阅）。
3. **订阅切换 6 步原子流水线**：
   1. 按订阅设置（直连或走 `http://127.0.0.1:7890`）携带 Clash/mihomo `User-Agent` 拉取远程 YAML，超时 20s；
   2. 写入缓存 `/etc/mihomo/subscriptions/<id>.yaml`，校验解析结果包含有效 `proxies` 或 `proxy-providers`；
   3. 使用 `gopkg.in/yaml.v3` 将订阅 YAML 与本机 Override 模板合并生成临时文件 `/etc/mihomo/config.yaml.candidate`；
   4. 执行 `/usr/local/bin/mihomo -t -d /etc/mihomo -f /etc/mihomo/config.yaml.candidate` 语法与内核级合法性预检；
   5. 备份当前 `/etc/mihomo/config.yaml` 为 `/etc/mihomo/config.yaml.bak.<ts>`，通过 `os.Rename` 原子替换主配置；
   6. 调用 `PUT http://127.0.0.1:9090/configs?force=true` 热重载配置；若返回错误，自动还原备份文件并再次触发重载，向前端返回明确错误原因。

---

### 6.4 轻量运维与容器监测（`internal/ops`）

1. **系统资源概览**：基于 `gopsutil` 采集 CPU、内存、磁盘、Load、Uptime 及网卡速率；后台每 15 秒写一条轻量记录到 `ops_metrics_samples`，支撑移动端展示实时状态与近 24h 曲线。
2. **Docker Compose 自动分组可视化**：
   - 通过 Unix Socket 直连 `/var/run/docker.sock` 获取容器列表，按标准标签 `com.docker.compose.project` 和 `com.docker.compose.project.working_dir` 自动聚合（如自动识别 `yi-jiaowu`、`infra-frp`）；
   - 项目级操作（`start` / `stop` / `restart`）与单容器操作（`restart` / 实时日志流 SSE）；
   - 支持通过配置项 `protected_compose_projects`（默认空，若未来承载 AgentDeck 公网 HTTPS 入口可按需加入）对指定项目开启防误停二次确认。
3. **systemd 服务监测**：
   - 支持配置关注白名单（默认自动发现 `mihomo.service`、`docker.service`、`agentdeck.service` 等并允许增删），展示运行态、PID、内存占用、启动时长；
   - 支持 `restart` / `start` / `stop`（同样受保护列表约束）以及通过 `journalctl -u <unit> -f -n 100 --no-pager` 输出 SSE 实时日志流。

---

## 7. 项目目录结构规划

```text
AgentDeck/
├── docs/
│   ├── ARCHITECTURE.md            # 本文档：系统架构设计
│   └── API.md                     # REST + SSE 接口规范
├── cmd/
│   └── agentdeck/
│       └── main.go                # 程序入口、命令行参数、优雅退出
├── internal/
│   ├── config/                    # YAML 配置加载、默认值、自动发现持久化
│   ├── store/                     # Repository 接口 + SQLite(WAL) 实现 + Migration + TTL 清理
│   ├── auth/                      # 密码校验、Session Cookie/Bearer、登录限流、(Phase 3) Passkey
│   ├── discovery/                 # 启动环境探测（codex/agy/claude/mihomo/docker/systemd）
│   ├── agent/
│   │   ├── provider.go            # AgentProvider 接口与标准化事件结构
│   │   ├── runner.go              # SessionRunner 状态机、单活锁、降权启动、SSE 写入
│   │   ├── codex/                 # Codex CLI + SQLite/JSONL 适配器
│   │   ├── agy/                   # Antigravity CLI + transcript 适配器
│   │   └── claude/                # Claude Code CLI + JSONL 适配器
│   ├── sse/                       # 内存 SSE Broker（15s 心跳 + 断线补齐衔接）
│   ├── mihomo/                    # External Controller 客户端 + Override 安全合并流水线
│   ├── ops/                       # gopsutil 指标 + Docker Socket + systemd/journalctl
│   └── api/                       # HTTP Router、中间件、Handler、//go:embed 前端挂载
├── web/                           # React + TypeScript + Vite + Tailwind 移动优先 PWA
│   ├── src/
│   │   ├── api/                   # 类型化 API 客户端与 SSE 断线重连封装
│   │   ├── pages/                 # Agents / Mihomo / Ops / Login 四大核心视图
│   │   └── components/            # 聊天流、Markdown/代码块渲染、节点测速卡片等
│   └── package.json
├── scripts/
│   ├── install.sh                 # 一键安装与 systemd 服务注册脚本
│   └── agentdeck.service.tmpl     # systemd Unit 模板
└── Makefile                       # dev / build-web / build / test / release
```

---

## 8. 分阶段构建与逐步测试路线

遵循“小步快跑、每步可独立验证”的节奏推进：

- **Milestone 1：工程骨架 + 存储 + 鉴权 + 探测（基础设施）**
  - 初始化 Go Module、配置体系、SQLite WAL + Migration、基础 Auth（登录/限流）与 `/api/v1/bootstrap` 环境探测；
  - 单元测试覆盖存储层与鉴权中间件。
- **Milestone 2：SSE 引擎 + Agent Runner + Codex & `agy` 适配（核心闭环）**
  - 完成降权 `sean` 子进程执行器、单活锁、事件落盘与 SSE 15s 心跳/`Last-Event-ID` 补齐；
  - 接入 **Codex** 与 **`agy`**（列表、历史读取、新建/续聊、Full/Read-Only 切换、中止）；
  - 集成测试验证“断网重连无感补齐”与“运行中互斥锁定”。
- **Milestone 3：移动端 PWA 前端（Agent 核心视图）+ 局域网 iPhone 真机联调**
  - 搭建 React + Vite + Tailwind 移动优先界面，通过 `//go:embed` 打包进 Go 单二进制；
  - 在 `192.168.1.48` 局域网用 iPhone Safari 真机实测 Codex 与 `agy` 对话及锁屏重连体验。
- **Milestone 4：mihomo 代理面板 + Claude Code 接入**
  - 落地 Clash 风格节点切换/延迟测速/模式切换 + 安全订阅 URL 合并热重载流水线；
  - 接入 **Claude Code** 适配器。
- **Milestone 5：Docker Compose + systemd + 系统监控面板**
  - 落地系统指标采样曲线、Compose 自动分组与日志流、systemd 监测与护栏保护。
- **Milestone 6：frpc HTTPS + PWA 完整体验 + 开源发布收尾**
  - 接入 HTTPS 域名、Passkey (Face ID)、Web Push 锁屏提醒、PTY 兜底终端与 `install.sh`。
