# Deployment — trial.example.internal（team trial）

> 2026-11-01
> 目标：只部署 SoftWiki；**不部署 `kb-alpha`**。新知识库后续单独建。
> **2026-11-29**：两个 KB 合并到同一个 `softwiki` 栈（单 PostgreSQL、单 MCP、单 Web、单助手）。
> 旧的 `softwiki-ai` 栈、6109/6102/6202/6112 与 `.env.ai` 已退役。

## 两个知识库（同一栈）

| KB | Web | MCP | API | database | workspace |
|---|---|---|---|---|---|
| `coffee` | 6108 | 6100 | 127.0.0.1:6200 | `softwiki_coffee` | `workspace/stacks/coffee/coffee` |
| `ai-history` | 6108 | 6100 | 127.0.0.1:6200 | `softwiki_ai_history`（同一 PG） | `workspace/stacks/coffee/ai-history` |

`team` 已删除；`kb-alpha` 未部署。

语料目标：每个 KB **100–200 篇**，按 **150 篇/库**推进；先各 20 篇 pilot。

## 入口

```text
Web（两个库，可原地切库）：http://trial.example.internal:6108
MCP（两个库，ask/search 带 kb）：http://trial.example.internal:6100/mcp
SWAgent（一个助手，能看到两个库）：http://trial.example.internal:6111
API：http://127.0.0.1:6200
```

API 已绑定 `127.0.0.1:6200`，不公网暴露。

## 机器 / 路径

```text
用户：operator
代码：/opt/aitools/apps/softwiki
stack root：/opt/aitools/apps/softwiki/workspace/stacks/coffee
  ├── coffee/        （KB + raw + exports/wikiweb）
  └── ai-history/    （2026-11-29 从 stacks/ai/ 迁入）
数据库：softwiki_coffee / softwiki_ai_history（同一 softwiki-postgres-1）
Docker：28.5.2
Compose：/usr/local/bin/docker-compose v5.6.1
```

## 更新代码（手动 / 一键脚本）

> 2026-11-25：新增 `scripts/deploy-trial.sh`（开发机执行），把下面步骤收成一条命令：
> `./scripts/deploy-trial.sh [--check|--skip-build|--skip-backup|--migrate-vectors]`。
> 另外实测 trial 可达公网反代 `https://git.softkitty.me/faye/softwiki.git`（~7s，public，
> HEAD 与内部一致），因此 **trial CI 技术上可行**；当前仍保持手工/脚本部署作为变更控制。

### 手动步骤（脚本内部的流程）

目标机没有 CI timer，且到 Forgejo（`10.3.9.19:2222`）不通，必须从开发机推代码。

```bash
# 开发机：只打包代码，排除 node_modules/.next/workspace
tar -czf /tmp/deploy-src.tgz --exclude=__pycache__ --exclude='*.pyc' \
  --exclude=web/node_modules --exclude=web/.next \
  softwiki web pyproject.toml Dockerfile
cat /tmp/deploy-src.tgz | ssh faye@118.193.105.3 \
  'cd /opt/aitools/apps/softwiki && tar -xzf -'

# trial-host：sudo 不继承 PATH，docker-compose 要写全路径
cd /opt/aitools/apps/softwiki
sudo /usr/local/bin/docker-compose -f docker-compose.yml build api web
sudo /usr/local/bin/docker-compose -f docker-compose.yml -p softwiki up -d --no-build --remove-orphans
sudo systemctl restart swagent-coffee   # swagent 用 softwiki-api:latest，必须重启换镜像
```

（2026-11-29 起不再有 `softwiki-ai` 项目与 `swagent-ai`；`.env.ai` 已改名为
`.env.ai.retired-20261129`，不要再用 `--env-file .env.ai`。）

验证：

```bash
curl -s http://127.0.0.1:6200/api/agent/status
timeout 12 curl -s -N 'http://127.0.0.1:6108/api/agent/events?session_id=probe' | grep -m1 '^data:'
```

- 回滚：`backup-images-<ts>.txt` 里有旧 image id，`docker tag <id> softwiki-api:latest` 后重新 `up -d`；源码在 `backup-src-<ts>.tgz`。
- `curl -i ... | head -8` 只会看到响应头（第 9 行才是 `data:`），别误判成没有事件。
- 2026-11-10：`.env.ai` 的 `AGENT_WEB_URL` 原为 6111（coffee），已改为 6112。

## 2026-11-24 部署：Graph × Claim × Wiki 联合检索（CGW）

- **代码**：开发机 `8bec0a0`（feat(intelligence): Graph × Claim × Wiki 联合检索）。trial-host 无 git，用
  `softwiki/` tar 同步到 `/opt/aitools/apps/softwiki`；源码备份 `softwiki.bak-20261124-181942`。
- **镜像**：用 `Dockerfile.api-fast` 构建（绕开 trial-host `pip install -e .` 的 ResolutionImpossible），
  `softwiki-api:latest` → `456f8d07e45e`；旧镜像保留为 `softwiki-api:pre-cgw-20261124`（`933d79eef3ac`）。
- **重启**：`softwiki` / `softwiki-ai` 两栈 `up -d --no-build`；`swagent-coffee` / `swagent-ai` 已重启。
- **数据补齐（additive，无 schema 变更）**：trial 两库此前 `relationships.canonical_claim_id` 全为 NULL、
  `canonical_claims.subject/object` 为空，图挂 claim 会是 0。执行
  `scripts/knowledge_v2_projections.py`：
  - coffee：relationships linked **6,850 / 8,179**，events **2,004 / 2,297**
  - ai-history：relationships linked **10,042 / 12,067**，events **2,841 / 3,279**
- **验证**：
  - `/api/health` 200；`/api/kb?verify=true` 两库 `available=true`；Web 6108/6109 = 200；agent status available。
  - 容器内 CGW 冒烟（中文/英文问题）：coffee `How is espresso brewed?` → 种子 espresso（度 132）、
    80 边、**16 条图挂 claim**；ai `What is the history of artificial intelligence?` → 80 边、16 claims。
  - `/api/ask` 端到端（coffee）：3,701 字答案、17 sources、`citation_check` 无 unknown/unused。
- **未做**：build-host 未部署（本地 commit 未 push，避免 CI 自动部署）；评测集未建。
- **回滚**：`sudo docker tag softwiki-api:pre-cgw-20261124 softwiki-api:latest`，然后两栈 `up -d --no-build`，
  并重启 swagent；源码回滚用 `softwiki.bak-20261124-181942`。

## 2026-11-29 合并：ai-history 并入 coffee 栈（单栈双库）

**目标**：一个 Web / MCP / API / 助手服务两个库，减少一套容器与一份运维。

**前置事实（实测）**

- 两库 DB 名不冲突：`softwiki_coffee` 103MB / `softwiki_ai_history` 150MB；
- 两个 PG 都是 `pgvector/pgvector:pg16`，DB 模板相同（`softwiki_{workspace}`）；
- `ai-history` 目录 105MB（raw 9.6M / exports 13M）；共享 `workspace/config` 只有
  superuser（`kb_scope: '*'`），无用户迁移；
- 两库均无进行中的抽取 / wiki 任务（160 docs 全 completed，166 wiki 任务全 done）。

**步骤（实际执行）**

1. 停写入方：`swagent-ai`、`softwiki-ai-api-1`、`softwiki-ai-mcp-1`；
2. 备份到 `backup-20261129-merge/`：`ai_history.dump`（44MB）、
   `ai-history-workspace.tgz`（43MB）、`.env.ai`、`docker-compose.yml`、`images.txt`；
3. `CREATE DATABASE softwiki_ai_history` in `softwiki-postgres-1` +
   `pg_restore --no-owner --no-privileges`（计数与源库完全一致：160/5,497/10,055/10,033/12,238/12,145/3,137/5,497）；
4. `mv workspace/stacks/ai/ai-history workspace/stacks/coffee/ai-history`；
5. `config/meta.yaml` 的 `web_url` 6109 → 6108；
6. `docker-compose -p softwiki up -d --no-build --force-recreate api mcp web`；
7. 退役：`docker-compose -p softwiki-ai --env-file .env.ai down`（卷保留）、
   `docker update --restart=no swagent-ai` + `systemctl disable --now swagent-ai.service`、
   `.env.ai` → `.env.ai.retired-20261129`；6109/6202/6102/6112 已关闭；
8. Hermes `config.yaml` 删除 `softwiki_ai` 条目（备份 `backup-20261129-config.yaml`），重启 hermes。

**同时修的两个线上问题**

1. **`/api/ask` 500（真 bug）**：`ask_question` 的 `finally` 引用了未定义的
   `BUILDING` / `kb_name`（复制自 index 端点），任何提问都 500。
   已从 `softwiki/api/server.py` 删除该行，并用 `FROM softwiki-api:latest + COPY server.py`
   打补丁镜像（旧镜像保留 `softwiki-api:pre-merge-20261129`）。
2. **wiki 门户只挂一个库**：trial 的 compose 还是旧写法
   `WIKIWEB_DIR:/app/public/wikiweb`，`/wikiweb/ai-history/...` 404。
   改成新写法 `SOFTWIKI_STACK_ROOT:/data/workspaces:ro` + `WORKSPACES_ROOT=/data/workspaces`，
   镜像里的 per-kb 路由即可服务全部库。

**验收**

```text
GET /api/kb?verify=true   -> coffee + ai-history，均 available
GET /api/kb/stats         -> 345 docs / 8,986 chunks / 17,199 claims
POST /api/ask kb=ai-history -> 200 / 2,995 字 / 20 sources
POST /api/ask kb=coffee     -> 200 / 3,699 字 / 17 sources
MCP 6100 tools/call kb_list -> 两个库
/wikiweb/ai-history/index.html、/wikiweb/coffee/index.html -> 200
6109/6202/6102/6112 -> closed
```

**回滚**

- 数据：`backup-20261129-merge/ai_history.dump` + `ai-history-workspace.tgz`；
- 服务：`.env.ai.retired-20261129` 改回 `.env.ai`，`systemctl enable --now swagent-ai`，
  目录移回 `workspace/stacks/ai/`，`docker-compose -p softwiki-ai up -d`；
- 镜像：`docker tag softwiki-api:pre-merge-20261129 softwiki-api:latest`。

**注意**

- 合并后失去两栈的物理隔离：6108 上能看到两个库，off 模式下任何人都能切库；
  将来若给不同受众，要开 auth（`kb_scope`）或加 CIDR。
- `swagent-ai` 原来的 `WORKSPACE_DIR=/data/workspace/ai-history` 指向空的旧目录，是错的；
  合并后该实例退役，坑随之消失。
- 助手会话历史（`.softwiki_runtime/ai/.../opencode.db`）不迁，仅留档。

## 当前状态（2026-11-29 合并后）

```text
coffee:      documents 185 / chunks 3,489 / claims 7,144 / entities 8,508 / relationships 8,496 / events 2,179
ai-history:  documents 160 / chunks 5,497 / claims 10,055 / entities 12,238 / relationships 12,145 / events 3,137
合计：        documents 345 / chunks 8,986 / claims 17,199
```

- `team` 已删除
- `kb-alpha` 未部署
- 每个 KB 仍有独立 topics / permissions / model_profiles / scope（目录内 `config/`），只是同一实例服务

## SWAgent

一个实例，MCP 指向同栈的 6100，因此能看到两个库：

| systemd | 容器 | 端口 | workspace |
|---|---|---|---|
| `swagent-coffee.service` | `swagent-coffee` | 6111 | `/data/workspace/coffee` |

- engine：`/opt/aitools/apps/softwiki/engine/opencode/1.19.5/opencode`
- 模型：`deepseek-v4.1-flash`（oneroute）
- 角色：`wiki-research`（只读）；Admin 项目用 `wiki-admin`
- MCP：`http://127.0.0.1:6100/mcp`
- `swagent-ai.service` / 6112 已 disable，容器已停（会话历史留在
  `.softwiki_runtime/ai/`，仅作留档）

WebUI 的 KB selector 在 off 模式下原地切库（`POST /api/kb/switch`），不再跨端口跳转。

## Hermes Agent + WebUI

```text
容器：hermes
镜像：nousresearch/hermes-agent:latest
Dashboard：http://trial.example.internal:9119
Gateway：http://127.0.0.1:8642（仅本机）
数据：/opt/aitools/apps/hermes（挂载 /opt/data）
版本：0.22.5
模型：deepseek-v4.1-flash（trial-host oneroute key 已配置；不使用个人 DeepSeek key）
```

Dashboard 使用 basic auth（用户名 `admin`；密码见目标机
`/opt/aitools/apps/hermes/.env`，不要提交到 git）。

> 2026-11-01 更新：已从 trial-host 移除个人 DeepSeek/OpenAI/embedding key；SoftWiki
> `model_profiles.yaml` 的 `api_key` 已置空。需要 trial-host 专用 key 后再启用 LLM。
> SWAgent 已恢复，但拆成 coffee：6111 / ai-history：6112 两个实例。

MCP（2026-11-29 起只留一个入口，`kb` 参数选库；`softwiki_ai` 条目已删除）：

```yaml
mcp_servers:
  softwiki_coffee:          # 名字保留，实际服务 coffee + ai-history
    url: http://host.docker.internal:6100/mcp
    headers:
      X-SoftWiki-Role: wiki-work
    timeout: 600
```

验证：

```bash
sudo docker exec -i hermes hermes mcp test softwiki_coffee
# Connected, 16 tools
sudo docker exec -i hermes hermes chat -q "Use SoftWiki to list documents." --oneshot -Q
# 0
```

> **2026-11-29 实测**：hermes 日志里 MCP 连接报
> `[Errno -2] Name or service not known`（`host.docker.internal` 在容器内解析不了，
> coffee 与已删除的 ai 条目都报，属既有问题，与本次合并无关）。
> 需要给 hermes 容器加 `--add-host=host.docker.internal:host-gateway`，或把地址改成 docker 网桥网关 IP。

## 2026-11-19 部署：身份 / 审计 / 建库向导 / 图谱重写

### 本次新增的内容

| 类别 | 内容 |
|---|---|
| 权限 | 角色 fail-closed（拼错回退 `wiki-study`）、降级工作模式、审计日志 |
| 身份 | `softwiki/identity/`（OIDC + 微信 adapter、本地用户表、超级用户窗口、三态） |
| 接口 | `/api/auth/*`、`/api/admin/*`、`/api/kb/templates|create|registry`、`/api/graph/overview|subgraph` |
| 知识库 | `config/kbs.yaml` 注册表；仓库 `kb-templates/` |
| WebUI | 「新建库」面板、图谱页 Canvas 重写 |
| 依赖 | **无新增**，`pyproject.toml` 与旧版一致 |

`off` 模式（当前 trial-host 的状态）行为不变：仍是单机管理员，不需要登录。
所有 `SOFTWIKI_AUTH_MODE` 相关能力默认不启用。

### 构建遇到的坑

`docker-compose build api` 卡在 `pip install -e .`，约 8 分钟后报
`ResolutionImpossible`，而 `pyproject.toml` 与 9 天前成功构建时**完全一致**
（说明不是依赖变更导致，是解析/镜像源问题）。本次改用
`deploy/Dockerfile.api-fast`：以已验证的旧镜像为依赖层，只覆盖源码。
`pip install -e .` 留下的 editable 安装指向 `/app`，覆盖源码即可生效，无需重装。

```bash
# 保留可回滚的依赖层
sudo docker tag softwiki-api:latest softwiki-api:base-20261119
# 只换源码
sudo docker build -f deploy/Dockerfile.api-fast -t softwiki-api:latest .
```

依赖解析问题**未定位**，下次需要真正重建依赖时再查。

### 卡死的容器（已解决 2026-11-20）

重建过程中 `softwiki-ai-api-1` 停在 `zap_pid_ns_processes`（PID 1 无法被回收），
`docker rm -f`、`ctr tasks kill` 均无效，重命名为 `softwiki-ai-api-1-stuck` 后
仍占用 `127.0.0.1:6202`；ai-history 的 API 曾临时改绑 `6212`。

**清理办法（需要在无业务时段做）**：

1. `sudo systemctl restart docker` —— 释放网络命名空间（端口随之空闲），
   `unless-stopped` 的容器自动回来；swagent 由 systemd 拉起。
2. **仅重启 docker 不够**：卡死 task 由独立的 `containerd-shim` 持有，
   daemon 重启不会回收它。定位后单独杀掉：
   ```bash
   ps -eo pid,cmd | grep containerd-shim | grep <container-id>
   sudo kill -9 <shim-pid>
   ```
3. `docker rm -f softwiki-ai-api-1-stuck` 即可删除记录。

**经验**：容器卡在 `zap_pid_ns_processes` 时，`docker rm -f` 和 `ctr tasks kill`
都会失败；真正的持有者是 shim 进程。**不要**为此重启整个 containerd
（会影响该机上所有容器），杀掉单个 shim 就够。

清理后 ai 栈已交还 compose 管理（`-p softwiki-ai`），API 回到 `6202`。

### 验收结果（2026-11-19 部署 + 2026-11-20 重启复核）

```text
coffee api 6200 200 | ai api 6202 200
coffee web 6108 200 | ai web 6109 200
coffee mcp 6100 200 | ai mcp 6102 200
coffee swa 6111 200 | ai swa 6112 200
graph overview 200  | /api/kb 200
hermes 9119 302->login 200 | agent-portal running
```

数据完整性（重启前后一致）：

```text
coffee:      documents 185 / chunks 3,489 / claims 6,691 / entities 6,005 / relationships 8,179 / events 2,297
ai-history:  documents 160 / chunks 5,497 / claims 9,526 / entities 9,232 / relationships 12,067 / events 3,279
```

- `/api/ask` 两个库均返回带页码引用与 `citation_check` 的答案。
- 审计日志落在 `/opt/aitools/apps/softwiki/workspace/.softwiki-audit/audit.log`，
  已确认记录的是**实际生效角色**（`wiki-admin`），不是环境变量里的 `wiki-study`。
- 建库向导 dry-run 返回完整文件计划，未落盘。

### 2026-11-20 部署：多 KB 可用性 + LLM-Wiki 一实体一页 + 导航重构

**本次上线内容**

| 类别 | 内容 |
|---|---|
| 多 KB | `/api/kb?verify=true` 探测本实例能否服务该库（缓存 15s / 超时 3s）；`meta.yaml: web_url`；库选择器改为数据驱动 |
| LLM-Wiki | `softwiki/wiki/subject_pages.py`：一实体一页、固定 25 条上限、超限拆页不静默截断；`/api/wiki/pages*`；WebUI **LLM Wiki** 面板 |
| 导航 | 侧栏分五组（Home / Knowledge / Assist / Contributor / Admin），角色驱动可见性；`wiki` 面板下线，`wikipages` 更名 **LLM Wiki** |
| 列表 | documents / claims / LLM Wiki 全部服务端分页（50/页）；徽章显示完整数字；表格列宽与行距收紧 |
| 管理面 | `AdminPanel`：用户列表（角色覆盖 / pending 放行 / `kb_scope` 可见数）+ 审计日志 |

**验收（2026-11-20）**

```text
容器 8 个全部 healthy（api/web ×2、mcp ×2、postgres ×2）
coffee api 6200 200 | ai api 6202 200
coffee web 6108 200 | ai web 6109 200
coffee mcp 6100 initialize 200 | ai mcp 6102 initialize 200
```

**库隔离（同日二次修正）**：此前两栈挂载同一个 workspace 根，导致
「数据库隔离、文件不隔离」。已改为每栈私有根，详见
[`docs/02-design/multi-kb.md`](../02-design/multi-kb.md) §7。

```text
6200 /api/kb?verify=true -> active=coffee      kbs=[('coffee', True)]
6202 /api/kb?verify=true -> active=ai-history  kbs=[('ai-history', True)]
6200 ask(kb="ai-history") -> HTTP 404 "Knowledge base 'ai-history' not found"
softwiki-api-1: ls /data/workspaces/ai-history -> No such file or directory
6108 /wikiweb/ai-history/index.html -> 404
```

挂载现状：

```text
softwiki-api-1     workspace/stacks/coffee -> /data/workspaces
                   workspace/config        -> /data/workspaces/config
                   workspace/.softwiki-audit -> /data/workspaces/.softwiki-audit
softwiki-ai-api-1  workspace/stacks/ai     -> /data/workspaces
                   （config / audit 同样共享）
```

数据完整：coffee 185 docs / 6,686 claims；ai-history 160 docs / 9,514 claims。

LLM-Wiki 页面：

```text
6200: 45 subjects（28 个超限已拆页）
6202: 40 subjects（27 个超限已拆页）
抽检 Arabica 266/266 claims / 11 页，Australia 34/34 / 2 页，无静默丢弃
```

UI（headless Chrome）：库选择器只列本栈的库（各 1 项），无「不可用」提示，
`pageErrors=[]`。

数据库清理：删除空残留库 `softwiki_ai`（`public` schema 0 张表、无对应目录）。

**扩容实测**：ai 栈在库根下新建目录 + `CREATE DATABASE softwiki_<kb>` →
`/api/kb?verify=true` 立刻可见并 `available=true`（验证后已删除）。

> 结论：**每个栈独立服务自己的库集**，加库不需要改代码；跨栈不可达（文件与
> 数据库都不可达），这是刻意的隔离边界。

### 线上已知故障（2026-11-20，非本次改动）

`oneroute` 的 `/v1/embeddings` 返回 `Error code: 504`，**单次耗时 185 秒**才失败：

```text
[rag] embedding unavailable, using BM25 only: Error code: 504
```

后果：`/api/ask` 先等 embedding 超时再降级 BM25，实测 200s 未返回；
新文档入库无法向量化。同一时刻 chat completions 正常（8.6s）。

用 `git stash` 对照确认与本次改动无关。临时办法是换 embedding 供应商，
或用本机 Ollama 的 `nomic-embed-text`。

### 2026-11-20 修复：Wiki Portal 404 / 移除 SWAgent 入口

**`/wikiweb` 404 的原因**：这个路由只在 trial-host 上被临时加过，从未进入本仓库。
本次从仓库源码重建镜像后，路由和静态内容一起消失。

**修法（2026-11-20 第二轮：按库分离）**：

- 新增 `web/app/wikiweb/route.ts`：把 `/wikiweb` 307 到 `WIKIWEB_ENTRY` 指定的页面。
- 门户是**生成产物**，不进仓库，改为**放进各自的 workspace**：

  ```text
  workspace/coffee/exports/wikiweb/
  ├── assets/          # wiki.css / wiki.js
  └── coffee/          # 站点本体（index / all / about / category / timeline）
  workspace/ai-history/exports/wikiweb/
  ├── assets/
  └── ai-history/
  ```

- compose 每个 web 容器只挂自己库的目录：
  `${WIKIWEB_DIR}:/app/public/wikiweb:ro`，`WIKIWEB_ENTRY` 指向本站入口。
  `.env` → `coffee/index.html`，`.env.ai` → `ai-history/index.html`。
- 站点内部使用**层级相对路径**（`../assets/`、`../../assets/`），所以库目录必须保持在挂载根下一层，
  不能把 `coffee/*` 直接摊到根上。

**为什么必须按库拆**：原来是一个共用站点，落地页同时列出两个库 —— 打开 6108 的人能点进
ai-history，绕过了 `kb_scope`。拆开后 `6108/wikiweb/ai-history/...` 直接 404。

验证：

```text
6108 /wikiweb                       307 -> /wikiweb/coffee/index.html
6108 /wikiweb/coffee/index.html     200
6108 /wikiweb/assets/wiki.css       200
6108 /wikiweb/coffee/category/concept.html 200  84,298B
6108 /wikiweb/ai-history/index.html 404   ← 隔离生效
6109 /wikiweb                       307 -> /wikiweb/ai-history/index.html
6109 /wikiweb/coffee/index.html     404   ← 隔离生效
```

浏览器实测：落地页 `data-kb` 分别为 Coffee / AI History，无对方链接，CSS 生效，
页内搜索各返回 8 条，无 pageerror。

旧的共用副本（20MB）已改名为 `wikiweb.old-20261120/`，可删。

**未来**：门户目前是静态快照，Wiki 改了不会自动更新 —— 缺一个生成器（`softwiki wiki site`），
见 NEXT。

**移除 SWAgent 入口**：侧栏底部的 `SWAgent ↗` 与聊天页头部的 `Agent ↗` 都已删除；
聊天里 `Quick / SWAgent` 的模式切换保留（那是功能本身，不是入口）。
`/swagent` 路由与 `swagent-*` systemd 服务仍在，是否退役另行决定。

### 上线后待测（未在本轮验证）

- 浏览器里图谱页的交互（缩放/拖拽/双击展开）与不卡顿
- WebUI「新建库」面板的真实点击流程（只会跑过 API 层）
- SWAgent 真机对话（只验证了 `/api/agent/status`）
- 两库的 Wiki / Conflicts / Report 页面回归

### 2026-11-20 修复：图谱拖拽导致页面报错

**现象**：拖拽图谱即整页报错。

**根因**：`GraphPanel` 在 `setNodes`/`setView` 的更新函数里读
`dragRef.current!.dx` / `panRef.current!.tx`。React 可能在你松手之后才执行该更新函数，
此时 ref 已被 `onPointerUp` 置空 —— `null.dx` 直接抛异常。
构建和类型检查都通过，这是纯运行时错误。

**顺带修掉的三个问题**：

1. `settle` 是 effect 内局部变量，而 effect 依赖 `hovered`/`selected`：鼠标每划过一次
   就把力导向布局重启一遍，节点会跳。改为 ref，循环只启动一次。
2. 拖拽时每次 `pointermove` 都 `setNodes`，会重渲染整个侧栏（最多 300 项）。
   改为拖拽期间直接改坐标、松手时提交一次。
3. 滚轮 `preventDefault` 在 React 的被动监听器里无效（控制台报错且页面照旧滚动）。
   改为原生 `addEventListener('wheel', ..., { passive: false })`。

另外「隐藏未展开」改为按存活节点过滤边，指针离开画布时清理拖拽状态。

**验证**：新增 `scripts/ui-smoke.mjs`，用真实浏览器（headless Chrome）跑
拖拽 / 缩放 / 侧栏聚焦 / 展开 / 双击 / 隐藏 / 重置 / 搜索 + 建库 dry-run：

```bash
npm i puppeteer-core                    # 不必装进项目依赖
PUPPETEER_DIR=$(pwd) node scripts/ui-smoke.mjs http://127.0.0.1:16108/
```

2026-11-20 两库实测结果：`nodeDrag=true`、`canvasStillThere=true`、
`pageErrors=[]`、`consoleErrors=[]`、`hasErrorOverlay=false`、
建库预览与校验均正常。

## 网络限制

该机器无法访问：

- `api.openai.com`
- `generativelanguage.googleapis.com`

可访问：

- `api.deepseek.com`

因此：

- LLM：使用 DeepSeek
- embedding：OpenAI 不可达；RAG 已启用 BM25 fallback
- 当前可查询；没有向量 embedding，检索质量会低一些
- 若需要向量检索/ingest embedding，需要代理或可达的 embedding 服务

## 安全边界

- Web / SWA / MCP 目前监听 `0.0.0.0`
- 没有登录/API key
- 角色 header/cookie 可伪造
- API 已只绑本机
- **必须用云安全组/防火墙限制 6108/6109/6100/6102/6111/6112/9119**
- 对外前需要登录/反代/TLS/API key

## 常用命令

```bash
cd /opt/aitools/apps/softwiki

# 状态
sudo /usr/local/bin/docker-compose --project-name softwiki ps
curl -s http://127.0.0.1:6200/api/status
curl -s http://127.0.0.1:6200/api/swa/status

# 日志
sudo /usr/local/bin/docker-compose --project-name softwiki logs -f api
sudo journalctl -u swagent-coffee -f
sudo journalctl -u swagent-ai -f
```

## 注意

- 目标机没有 CI timer；更新代码需要手动同步 + rebuild。
- `kb-alpha` 仍在 build-host；本机不再有 `kb-alpha`。
- `team` 已删除；不要再把 `swagent` 指回 `team`。
- 2026-11-02 pilot 因 trial-host 出口封锁只入库 12 篇（4 + 8），已由「本地抓取 + 远侧入库」弥补，见下节。
- 目标机不要直接抓外网 URL 入库（见「出口封锁实测」）。

## 语料构建管线（2026-11-03）

trial-host 的出口限制无法绕过 DNS 修好，改为**在开发机抓正文、以 markdown 推送入库**。

```bash
# 1. 本地抓取（front matter 带 title/author/date/url）
python scripts/trial_fetch.py --kb coffee --out /tmp/trial/coffee \
    --sources wiki,rss,urls,europepmc --target 190
python scripts/trial_fetch.py --kb ai-history --out /tmp/trial/ai-history \
    --sources wiki,urls,rss --target 185

# 2. 打包推到目标机
tar -czf - -C /tmp/trial coffee | ssh operator@trial.example.internal 'tar -xzf - -C /tmp/trial-ingest'

# 3. 节流入库（按 pending/extracting 文档数限流，卡死 8 分钟自动置 failed）
bash /tmp/trial_ingest.sh /tmp/trial-ingest/coffee http://127.0.0.1:6200 \
    softwiki-postgres-1 softwiki_coffee 3

# 4. 建 chunk + 向量 + BM25
curl -s -X POST -H "X-SoftWiki-Role: wiki-manage" http://127.0.0.1:6200/api/index
```

来源目录：`scripts/trial_sources.py`。当前构成：

| KB | Wikipedia | arXiv(ar5iv) | SEP | 行业/媒体 RSS | Europe PMC |
|---|---|---|---|---|---|
| coffee | 115 | — | — | 41 | 34 |
| ai-history | 121 | 17 | 10 | 15 | — |

### 出口封锁实测（2026-11-03）

DNS 与 TCP 是两层独立封锁，**改 DNS 解决不了后者**：

| 目标 | 当前 resolver | 用真实 IP + 正确 SNI 强制访问 |
|---|---|---|
| en.wikipedia.org | `2001::1`（伪造） | 3 个真实 IP 全部黑洞超时 |
| theguardian.com | `face:b00c`（Facebook 段） | `000` / 0.11s（TCP RST） |
| www.newyorker.com | `2001::9f8a:1414`（伪造） | `000` / 0.22s |
| www.theatlantic.com | `face:b00c` | `000` / 0.17s |

- trial-host 无全局 IPv6，无 `*_PROXY`；AliDNS DoH 返回的也是污染结果，Cloudflare DoH 不可达。
- 可达且已在使用：`en.wikipedia.org`（仅开发机）、ar5iv、SEP、Europe PMC、dailycoffeenews、baristamagazine、coffeegeek、IEEE Spectrum、MIT Tech Review、computerhistory.org。
- 排除：Guardian / NewYorker / Atlantic / BBC / ai.stanford.edu（TCP 封锁）、perfectdailygrind（feed 403）、science.org / smithsonianmag（403，UA 可解但未采用）。

### 已知缺口

- markdown 文档没有页码，`/api/ask` 的 `page_start` 为 `None`；页码引用只在 PDF 上有意义。
- ai-history 的 RSS 稿件里约 20 篇被 `scope_guard` 判为越界（企业治理、预测类新闻），因此 184 篇只入库 160。

---

## 前端汉化（i18n）实测（2026-11-17）

> 中国侧（trial-host）直接在目标机源码上加了前端 i18n。**未入库**：目标机目录不是 git 仓库，唯一备份是 `backup-20261116/web-src-bak-20261116-1030.tgz`（约 246MB，只含 `web/`）。

### 实现方式

- 新增 `web/lib/i18n/index.tsx`：
  - `zh` / `en` / `ja` 三份字典；`en` 定义 key 模板（`Dict = typeof en`，类型层面强制另外两份结构一致）；
  - 默认 `zh`；`localStorage['softwiki_locale']` 持久化；`t('a.b.c', { n })` 点路径 + `{placeholder}` 插值；缺 key 回退英文再回退 key；挂载后同步 `<html lang>`。
- 新增 `web/components/LanguageSwitcher.tsx` + `.module.css`：侧边栏头部地球按钮，按 `zh → en → ja` 轮换。
- `app/page.tsx` 外层包 `I18nProvider`；`New Chat` 改为哨兵常量 `NEW_CHAT_NAME`，渲染时按语言翻译（旧会话数据仍兼容）。
- 19 个既有组件 / 聊天 hook 全部改为 `useT()`（Sidebar、ChatPanel、ChatMessage、Claims、Conflicts、Dashboard、Documents、Graph、Ingest、Timeline、Wiki、SourceDrawer、GlobalSearch、RoleSelector、KnowledgeBaseSelector、AgentMessageView、ToolCard、useAgentChat），合计约 730 行改动。
- 字典共 **311 个 key**；实测 zh / ja 与 en **key 完全对齐、`{n}` 占位符完全对齐**；组件里 254 个静态 `t()` key 全部存在；只有 `SWAgent` 保留英文。
- 译文是手写、术语统一（claim=论断、conflict=冲突、timeline=时间线、wiki 面板=知识库），不是机翻。
- 部署：web 镜像 `softwiki-web:latest`（image id `41150a94b441`，2026-11-16 11:08）已重建，coffee / ai-history 两个 Web 容器都在跑；`curl :6108` 的 SSR 直接输出中文导航，说明构建已包含该改动。

### 覆盖范围与缺口

已覆盖：静态 UI 文案、按钮 / 占位符 / aria / title（除 1 处遗漏）、验证与错误占位文案、引用来源标签、会话日期（昨天 / N 天前）、SWAgent 工具卡片状态。

未覆盖 / 待修：

- `web/app/layout.tsx` 的 `<html lang="en">` 和 `metadata`（title / description / keywords / OG）仍是英文；只在客户端挂载后改 `lang`，首屏 / SEO / 分享卡片仍是英文。
- `web/lib/api.ts` 与后端返回的错误串仍是英文，会原样显示在 UI 错误条。
- 数据本身的英文值不做映射：claim status（`disputed`）、subject / predicate、workflow 名、`Unknown` 哨兵等。
- KB 内容 / 答案 / Wiki 正文语言取决于语料与模型；UI 汉化 ≠ 内容汉化。Wiki 页面要中文需在 Prompt Studio 里明确要求中文输出。
- 新增的 `wikiweb` 静态门户（1,087 个 HTML / 20MB）**全英文**，与 i18n 无关。
- 侧边栏收起时语言切换按钮不可见（收起态仍保留 `title="Expand sidebar"`，且字典里已有 `sidebar.expand` 未使用）。
- 日期用 `toLocaleDateString([])` 跟随浏览器 locale，不跟随所选 UI 语言。
- SSR 默认中文；英文用户首次会先看到中文，localStorage 生效后切回。

### 与 i18n 无关的同批改动

- `docker-compose.yml`：Postgres 默认库名 `softwiki_kb_alpha` → `softwiki_armkb`（疑似旧部署残留）。
- `docker-compose.yml`：web 服务挂载 `./wikiweb:/app/public/wikiweb:ro`。
- 新增 `web/app/wikiweb/route.ts`：`/wikiweb` 307 → `/wikiweb/index.html`。
- 新增 `wikiweb/`：两个 KB 的静态百科门户（1,087 页，英文）。

### 拉取 / 收编

```bash
# 开发机：只拉 web 源码（不含 node_modules / .next）
ssh faye@118.193.105.3 'cd /opt/aitools/apps/softwiki && \
  tar -czf - --exclude=node_modules --exclude=.next \
  web/app web/components web/lib web/package.json web/package-lock.json web/next.config.ts' \
  | tar -xzf - -C /tmp/trial-web
```

建议正式收编时拆两个 commit（「i18n 框架 + 字典」/「组件接线」），先补 `layout` metadata 与 `lang`、`lib/api.ts` 错误串、`Expand sidebar`，再决定是否默认 `zh`。

### 品质独立核查（2026-11-19）

对 trial-host 上的 i18n 实现做了独立评审（不看既有结论，重新验证）：

| 检查项 | 方法 | 结果 |
|---|---|---|
| 字典 key 完整性 | 解析三份字典叶子 key 并与 en 比对 | **311 key，zh/ja 与 en 完全对齐，0 缺失** |
| 调用点覆盖 | 源码中所有 `t('...')` 字面量 vs 字典 | **274 处调用，0 处指向不存在的 key** |
| 未翻译残留 | zh 中与 en 取值相同的条目 | **仅 `SWAgent`（产品名）** |
| 占位符一致性 | `{n}` 等占位符在三种语言间比对 | **0 处不一致** |
| 硬编码中文残留 | 扫描组件源码 | **仅 `LanguageSwitcher` 的「中/日」标签**（合理） |
| 硬编码英文残留 | JSX 文本 / placeholder / title | `Enter`（键盘键名，合理）、`Expand sidebar`（未走 `sidebar.expand`）、`https://example.com/article`（示例 URL） |
| TypeScript 类型 | `tsc --noEmit --strict` 引用 `Dict` 约束 | **零错误** |
| 组件接入率 | 使用 `useT()` 的文件数 | **18 / 21**（未接入的：`layout.tsx`、`LanguageSwitcher.tsx`、`i18n/index.tsx` 本身） |
| 与上游同源度 | 组件名逐一比对 | **15 个组件完全同名，trial 只多 `LanguageSwitcher`** |

**质量结论：实现是合格的，不是机翻拼凑。** 结构（`en` 定义 key 模板 + `Dict` 类型强制另两份对齐）、回退链（当前语言 → en → key 原文）、插值、`localStorage` 持久化、SSR 安全都已经到位。

发现的问题（均为**可修的小缺口**，不是设计错误）：

1. **`t(key: string)` 没有 key 联合类型约束。** 写错 key 不会编译报错，只会在运行时静默显示 key 名。这是可维护性缺陷——将来新增文案写错字无人发现。
2. **`I18nProvider` 挂在 `app/page.tsx`（`'use client'`）**，而不是 `layout.tsx`。后果是：`<html lang>` 与 `metadata` 无法随语言变化，首屏 / SEO / 分享卡片恒为英文。
3. **首屏闪烁**：SSR 用 `DEFAULT_LOCALE='zh'`，但用户若选过 `en`/`ja`，`useEffect` 挂载后才纠正 → **英文用户每次刷新先看到一闪中文**。
4. `lib/api.ts` 与后端错误串未国际化，会原样显示英文。
5. 侧边栏收起时 `Expand sidebar` 未走 `sidebar.expand`（字典里有这个 key）。
6. 日期用浏览器 locale，不跟随所选 UI 语言。

**与上游的关系**：trial-host 的 web 与本仓库同源，组件集合一致，差异约 730 行且几乎全部是 i18n 接线；唯一非 i18n 的功能性改动是新增 `app/wikiweb/route.ts`（静态门户路由，与 i18n 无关，应单独评估是否收编）。

### 收编结果（2026-11-19）

i18n 已收入本仓库，并按「跟随浏览器 + 用户可自选」重做了语言协商：

| commit | 内容 |
|---|---|
| `e5250ce` | `feat(web)` i18n 框架 + 三份字典 + `LanguageSwitcher` + async layout |
| `a70eb9c` | `refactor(web)` 15 个组件 + `app/page.tsx` 接线到 `useT()` |

**相对 trial-host 版本的改动**（修掉品质核查中列出的缺口）：

1. **`lib/i18n/locale.ts` 独立出来**（不带 `'use client'`）。原实现把
   `isLocale` / `negotiateLocale` 放在 `'use client'` 的 `index.tsx` 里，
   Server Component 调用会被 Next 拒绝：
   `Attempted to call isLocale() from the server but isLocale is on the client`。
2. **`app/layout.tsx` 改为 async Server Component**，先读 cookie 再按
   `Accept-Language` 协商，渲染正确的 `<html lang>` 与 `metadata`。
   原实现把 Provider 挂在 `page.tsx`，`<html lang>` 与 metadata 恒为英文。
3. **首屏不再闪烁**：locale 由服务端决定并作为 `initialLocale` 传入。
   原实现 SSR 恒为 `zh`，挂载后才切。
4. **`t()` 加 key 类型约束**（`MessageKey = Leaves<Dict>`），写错 key 会编译报错，
   而不是运行时静默显示 key 名。
5. **语言选择写入 cookie**（`softwiki_locale`，1 年，`samesite=lax`），
   服务端下次直接按 cookie 渲染；cookie 优先于 `Accept-Language`。
6. `page.tsx` 不再重复挂 `I18nProvider`（会遮蔽 layout 的 locale）。
7. `Expand sidebar` 改走 `sidebar.expand`；收起态也显示语言按钮；
   会话日期改用所选语言的 locale。

**验证**（`npm run build` + `next start` 实测）：

```
Accept-Language: zh-CN -> <html lang="zh-CN"> <title>Softwiki — 研究智能中枢
Accept-Language: en-US -> <html lang="en">    <title>Softwiki — Research Intelligence Hub
Accept-Language: ja-JP -> <html lang="ja">    <title>Softwiki — リサーチ・インテリジェンス・ハブ
Accept-Language: fr-FR -> <html lang="zh-CN"> （无匹配，回退默认）
cookie=zh + Accept-Language: ja -> <html lang="zh-CN">  （cookie 优先）
```

页面正文同步正确：zh「主页/对话/导入/论断/时间线/知识库」，
en「Claims/Timeline」，ja「ホーム/チャット/取り込み/論点/競合/タイムライン」。

`tsc --noEmit` 零错误；`npm run build` 通过；`pytest tests -q` 111 passed。

**仍未做**：`lib/api.ts` 与后端返回的错误串未国际化（会原样显示英文）。


---

## 前端同步与离线构建（2026-11-24）

**问题**：trial-host 上的 `web/` 是 **手工拷贝的非 git 分支**（带 i18n），最后同步停在 11-20。
后端一直是 git 部署的，所以出现「API 有 `/api/agent/projects` 和 4 个 agent，界面却没有助手」的错位。
排查时先分清两侧：

```bash
curl -s -m 10 http://127.0.0.1:6200/api/agent/projects   # 200 说明后端已就绪
ls /opt/aitools/apps/softwiki/web/components/AgentSidePane.tsx  # 不存在说明前端没同步
```

**出口带宽实测（决定构建策略）**：到 trial-host RTT ≈176ms、丢包 ≈13%、有效带宽 ≈130kbps；
`registry.npmjs.org` 超时不可达（`registry.npmmirror.com` 可用）；trial 上 `docker build`
拉 `node:22-bookworm-slim` 会卡在 12.58/28.25MB 数分钟。因此**不要**在 trial 上常规构建，
也**不要**想着从外网传 1GB 镜像（1 小时传不完）。

**可用做法：用现成镜像离线就地构建**（不需要外网，2 分钟内完成）

```bash
cd /opt/aitools/apps/softwiki
# 1) 在容器内构建：node_modules 用镜像里的，源码用宿主 web/
sudo docker run --rm -v "$PWD/web:/out" \
  -e NEXT_TELEMETRY_DISABLED=1 -e npm_config_registry=https://registry.npmmirror.com \
  softwiki-web:latest sh -lc '
    rm -rf /work && mkdir -p /work && cp -a /out/. /work/ &&
    rm -rf /work/node_modules /work/.next &&
    cp -a /app/node_modules /work/node_modules &&
    cd /work && API_INTERNAL_URL=http://api:6200 npx next build &&
    rm -rf /out/.next && cp -a /work/.next /out/.next'
# 2) 打补丁镜像（FROM 旧镜像，只覆盖 .next/public/next.config.ts，零网络）
rm -rf /tmp/webpatch && mkdir -p /tmp/webpatch/web
cp -a web/.next /tmp/webpatch/web/.next && cp -a web/public /tmp/webpatch/web/public
cp web/next.config.ts /tmp/webpatch/web/
printf 'FROM softwiki-web:latest\nCOPY web/.next /app/.next\nCOPY web/public /app/public\nCOPY web/next.config.ts /app/next.config.ts\n' > /tmp/webpatch/Dockerfile
sudo docker build -t softwiki-web:latest /tmp/webpatch
# 3) 两栈重建 web（只重建 web，不碰 api/mcp）
sudo /usr/local/bin/docker-compose -p softwiki up -d --no-build --force-recreate web
sudo /usr/local/bin/docker-compose -p softwiki-ai --env-file .env.ai up -d --no-build --force-recreate web
```

**坑**：

- `web/node_modules` 不能用符号链接指向 `/app/node_modules`，turbopack 会报
  `Symlink ... points out of the filesystem root`，必须**复制**进容器工作目录；
- 最终 `web` 阶段是 `NODE_ENV=production` 下 `npm ci`，镜像里**没有 typescript / @types/node**，
  `next build` 会自动去装；必须显式给 `npm_config_registry=https://registry.npmmirror.com`，否则卡住；
- 仓库 `.dockerignore` 排除 `web/.next`，所以补丁镜像要在 `/tmp/webpatch` 单独建上下文；
- 两栈共用同一个 `softwiki-web:latest` 镜像，重建完必须**两个 project 都 force-recreate**。

**本轮同步的 6 个前端文件**（其余 `lib/`、`chat/`、i18n 两侧完全一致）：
`app/page.tsx`、`components/{Sidebar,RoleSelector,TimelinePanel,WikiPagesPanel}.tsx`、
新增 `AgentSidePane.tsx` + `.module.css`。备份：`backup-20261124/web-src-1833.tgz`。

**验收（2026-11-24）**：6108 / 6109 两栈 `/api/agent/projects` 200；
浏览器点 Assistant 出现 `Work|Manage|Admin` + `About|Sessions|Chat`；About 正确显示
agent `wiki-work`；降级到 wiki-work 后助手只剩 Work；真实对话（cookie=coffee）返回中文答案。
镜像 `f45b23bf01ef`。

**仍欠**：新组件文案是英文（trial 分支的中文 i18n 未覆盖），与 zh 界面混排；
`web/` 仍不是 git 仓库，下次改前端还要再走一遍手工同步。
---

## Graph v2 + 助手 i18n 全量部署（2026-11-25）

**范围**：trial 两栈的代码与数据同时升级 —— Graph v2（schema v3 / 新抽取 prompt / 实体归一 /
边权重 / CGW 检索 / `/graph-studio`）、助手侧栏中文化、三个 agent 的工具级权限、两库全量重抽。

### 部署方式（不走外网，20 分钟内完成）

```bash
# 1) 源码：整棵 web/ + softwiki/ + scripts/ + kb-templates/ 从开发机同步
#    （trial 不是 git 仓库，这是既定事实，见上一节）
tar czf - --exclude=node_modules --exclude=.next softwiki scripts kb-templates web pyproject.toml \
  | ssh 118.193.105.3 'cd /opt/aitools/apps/softwiki && tar xzf -'

# 2) api 镜像：FROM 现有镜像，只覆盖源码（依赖没变，不需要 pip）
cd /tmp/apictx && printf 'FROM softwiki-api:latest\nCOPY softwiki /app/softwiki\nCOPY scripts /app/scripts\nCOPY kb-templates /app/kb-templates\nCOPY pyproject.toml /app/pyproject.toml\n' > Dockerfile
sudo docker build -t softwiki-api:latest .

# 3) web 镜像：容器内离线 next build + FROM 旧镜像打补丁（见上一节命令）

# 4) 重建容器（两栈都要）
sudo docker-compose -p softwiki    up -d --no-build --force-recreate api mcp web
sudo docker-compose -p softwiki-ai --env-file .env.ai up -d --no-build --force-recreate api mcp web

# 5) swagent（不在 compose 里，是手工 docker run 的 host 网络容器）：
#    只需把新代码拷进去再 restart，先确认它的挂载/环境不要动
sudo docker cp softwiki/. swagent-coffee:/app/softwiki/
sudo docker restart swagent-coffee swagent-ai
```

**坑**：swagent 容器没有任何 compose 服务，`docker-compose up` 不会重建它；不 `docker cp` + restart
的话，agent 的 permission 配置仍是旧的（`/agent` 接口里能看到 permission 列表，可用来核对）。

### 数据全量重抽

```bash
# 备份（必须先做）
docker exec <pg> pg_dump -U softwiki <db> | gzip > backup-20261125/<db>-<ts>.sql.gz
sudo tar czf backup-20261125/workspace-<ts>.tgz workspace

# 在 api 容器里跑（每栈各自一个库）
docker exec -d softwiki-api-1    sh -c "cd /app && nohup python scripts/graph_reextract.py --workers 6 --windows 8 --normalize > /tmp/reextract_coffee.log 2>&1"
docker exec -d softwiki-ai-api-1 sh -c "cd /app && nohup python scripts/graph_reextract.py --workers 6 --windows 8 --normalize > /tmp/reextract_ai.log 2>&1"
```

耗时（12 核 / 15GB）：coffee 185 篇抽取 ~15 分钟 + canonicalize ~13 分钟；
ai-history 160 篇抽取 ~40 分钟 + canonicalize ~15 分钟。canonicalize 是串行的（canonical id 全局唯一），
别以为卡住了 —— 日志里 `[n/185] canonicalized` 每篇 2–4 秒。

**wiki 不用手工重建**：claim 变化会自动进 `wiki_rebuild_tasks`，api 进程里的 worker 串行重建
（coffee 119 个任务、ai 146 个，约 1 分钟 1 页）。

### 结果（2026-11-25）

| | coffee | ai-history |
|---|---|---|
| 文档 | 185 | 160 |
| claims / canonical | 7,144 / 7,086 | 10,055 / 10,033 |
| entities（含别名） | 8,508（1,167 别名） | 12,238（1,029 别名） |
| relationships | 8,496 | 12,145 |
| events | 2,179 | 3,137 |
| wiki 重建任务 | 119 done | 166 done（含补跑 doc 142） |

**踩到的真 bug**：ai-history doc 142 抽取时模型返回了缺 `text` 的 claim，`claims.text` NOT NULL
→ 整篇事务回滚，该文档一条 claim 都没留下。已修（跳过缺 text 的 claim 并打印条数）并用
`--doc-id 142` 补跑：14 claims / 35 entities / 38 rel / 8 events。

**镜像**：api `471e4af3f03c`（含 claim 兜底）、web `1f629f897dba`（助手 i18n + Graph Studio）；
回滚点 `softwiki-api:pre-codev2-20261125`（`456f8d07e45e`）、`softwiki-web:pre-codev2-20261125`（`f45b23bf01ef`）。

**验收**：两栈 `/api/agent/projects` 200；`/graph-studio` 200；助手中文界面（工作/管理/管理员、
说明/会话/对话、`给「工作」助手发消息…`）；`/agent` 接口确认 wiki-work 已 deny
ingest/index/rebuild、wiki-manage 已 deny workspace_set/modules_set；
`/api/ask` coffee 2 sources、ai-history 9 sources（scope guard 正常拒绝越界问题）。
