# Deployment — s42（办公室服务器，10.45.50.150）

> 2026-12-11 首次部署。单栈双库：`armkb` + `tsmckb`。
> 与 javis 同源（HEAD `7410181`），数据从 javis 导出后导入。
> 访问方式：`ssh philip@10.45.50.150`（office 网段；无回内网路由）。

## 入口

```text
Web（两个库，可原地切库）：http://10.45.50.150:6108
MCP（ask/search 带 kb）   ：http://10.45.50.150:6100/mcp
SWAgent（opencode 1.19.5）：http://10.45.50.150:6111
API（本机/内网）          ：http://10.45.50.150:6200
静态门户                  ：http://10.45.50.150:6108/wikiweb/<kb>/index.html
```

## 机器 / 路径

```text
用户：philip（sudo 免密）
系统：Debian 13.5 / x86_64 / 995GB RAM
代码：/opt/aitools/apps/softwiki          （git archive，无 .git）
Compose：/opt/aitools/apps/softwiki/docker-compose.yml
         /opt/aitools/apps/softwiki/docker-compose.override.yml（agent 服务）
Env：/opt/aitools/apps/softwiki/.env      （600）
Stack root：/opt/aitools/apps/softwiki/workspace/stacks/s42
  ├── armkb/      （raw + config + exports；BM25 索引）
  ├── tsmckb/
  ├── config/kb-model-profiles.yaml
  └── .softwiki-audit/
Agent home：/opt/aitools/apps/softwiki/agent-home
opencode：/opt/aitools/apps/softwiki/engine/opencode/1.19.5/opencode
导入备份：/opt/aitools/apps/softwiki/backup-import-20261211/*.dump
```

镜像：`softwiki-api:7410181` / `softwiki-web:7410181`；Postgres `pgvector/pgvector:pg16`。
Docker 26.1.5 + Compose 2.26.1（Debian 包）。

## 数据（2026-12-11 导入后）

| KB | 文档 | chunks | claims | entities | relationships | events |
|---|---:|---:|---:|---:|---:|---:|
| `armkb` | 73 | 39,870 | 15,465 | 9,256 | 9,491 | 743 |
| `tsmckb` | 16 | 1,793 | 5,650 | 195 | 267 | 146 |

迁移方式：

- 数据库：javis `pg_dump -Fc` → s42 `pg_restore`（含 `chunk_embeddings` / pgvector 向量与 HNSW 索引）。
- 文件：javis `workspace/stacks/javis/{armkb,tsmckb,config}` 直接 tar 流到 s42；
  **排除** `armkb/.softwiki/index/vector_index.npz`（936MB，pg 向量后端下已不使用）；
  保留 `bm25_index.pkl` 与 `processed.db`。
- `tsmckb` 原本没有静态门户，导入后用
  `scripts/wikiweb_build.py` 生成（79 页 / 10 分类）。

## 运维

```bash
cd /opt/aitools/apps/softwiki

# 状态 / 健康
sudo docker compose -p softwiki ps
curl -s http://127.0.0.1:6200/api/health
curl -s "http://127.0.0.1:6200/api/kb?verify=true"

# 重启
sudo docker compose -p softwiki up -d --no-build

# 日志
sudo docker logs -f softwiki-api-1
sudo docker logs -f softwiki-agent-1

# 备份
docker exec softwiki-postgres-1 pg_dump -U softwiki -Fc softwiki_armkb  > armkb-$(date +%F).dump
docker exec softwiki-postgres-1 pg_dump -U softwiki -Fc softwiki_tsmckb > tsmckb-$(date +%F).dump
tar -C workspace/stacks/s42 -czf s42-workspace-$(date +%F).tgz armkb tsmckb config
```

- 默认库：`SOFTWIKI_ACTIVE_WORKSPACE=armkb`。
- 新库：在 `workspace/stacks/s42/` 下建目录 + 在 Postgres 建 `softwiki_<kb>` 并建表，即可被 `/api/kb` 发现（见 `new-kb-workflow.md`）。
- Agent 在 `docker-compose.override.yml` 中，用同一 `softwiki-api` 镜像运行
  `softwiki.cli.main agent-web`，挂载 `engine/` 与 `agent-home/`；
  API 通过 `AGENT_WEB_URL=http://agent:6111` 访问，Agent 通过
  `SOFTWIKI_AGENT_MCP_URL=http://mcp:6100/mcp` 连 MCP（默认角色 `wiki-manage`）。
- Agent 首次提问会下载 opencode provider npm 包，可能 60s+；之后正常（实测 72s，2 sources）。
- `philip` 已加入 `docker` 组，但当前登录会话需重新登录才生效；脚本里统一用 `sudo docker`。

## 与 javis 的差异 / 注意事项

- s42 **无 CI**：更新代码需手工从开发机同步源码、`docker compose build`、`up -d`。
- s42 没有回 `10.3.0.0/16` 的路由；只能从 homelab/开发机主动推文件，s42 不能主动拉内网。
- 未配置 TLS / 反代；6100/6108/6111/6200 直接监听 LAN。
- `armkb` 的 workspace 只搬了运行必需文件；若以后切回文件向量后端，需要重新生成 `vector_index.npz`。
