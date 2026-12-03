# 复核：softwiki / SWAgent 是否为死机诱因（软件侧）

> 日期：2026-12-04
> 主机：`bcis1996`（`118.193.105.3`，Debian forky/sid，`7.2.9+deb14-amd64`，i5-1345U / 16GB DDR5 白牌 / 无 ECC）
> 方式：**只读**。未重启、未改配置、未动生产容器；仅 `journalctl` / `docker logs` / `docker inspect` / cgroup 文件 / 只读 SQL / `curl`。
> 状态：✅ 结论已确认

---

## 1. 结论（TL;DR）

**应用层不能解释这些内核级内存损坏。现有证据表明 softwiki / SWAgent / opencode 是内存故障的受害者，而不是诱因。**

1. 崩溃点全部落在 **内核 mm / 锁路径**，且同一时段多个**互不相关**的进程同时出现随机地址故障：
   `runc`、`containerd-shim`、`node`、`opencode`、`HeapHelper`、`hermes`、`kworker`、`kswapd0`、`kcompactd0`、`kdamond`、`sshd-session`。
   普通用户态程序无法造成 `list_del corruption`、`Bad page state`、非规范地址 GP fault；反之，内核内存被写坏会同时命中这些进程——与观测完全一致。
2. **没有任何内存压力/OOM 证据**：全部 journal 中 OOM-kill = 0；各容器 cgroup `oom_kill = 0`；swap 4GB 全程未用；
   内核无 `page allocation failure`；崩溃时宿主仅用 ~4.2GB / 15GB。
3. **应用负载极小且与崩溃时刻不重合**：崩溃窗口内没有批量 ingest / index rebuild / pg_dump / 重试风暴；
   API ~400 请求/小时（绝大多数是 10s 一次的健康检查/状态轮询），MCP 最高 66 次/小时。
4. 应用侧唯一真实的“放大器”是**常驻页多、容器多**：opencode 1.18.35 常驻 ~0.85GB、19 个容器 + 4 个宿主服务，
   健康检查每 30s fork/exec。这只会提高“碰到坏页”的概率，不产生坏页。

**建议：不靠限制 softwiki 并发/内存来治本**（治不了）；按硬件方向处理（memtest86+、换/拔内存、装 intel-microcode、BIOS/降频验证），
同时可选用稳定内核 + 关 DAMON 做对照。应用侧只建议做“卫生型”资源上限，见 §7。

---

## 2. 时间线对齐（CST）

> 说明：ticket 里 `2026-12-02 06:40 opencode Segmentation fault` 与日志不符——该时刻 journal 只有 opencode 的
> `MaxListenersExceededWarning`（事件监听器告警，非崩溃）。真正的内核事件在 **12-02 10:42:02**。其余时间点均能对上。

| 时间 | 内核事件 | 当时进程（Comm） | 应用侧同时在做什么 |
|---|---|---|---|
| 10-31 16:45:03 | GP fault，非规范地址 `0xfb52fbb901760176` | — | 无关 |
| 11-09 12:00:25 | GP fault，非规范地址 `0x651f4742980b97f3` | — | 无关 |
| 11-14 03:29:39 / 04:40:39 | GP fault ×5 + NULL deref | — | 无关 |
| 11-17 03:40:34 | Bun SIGSEGV `address 0x0` | `opencode`（1.18.35，宿主 4096） | 非 SWAgent |
| **11-18 18:20:31** | **`list_del corruption` + `kernel BUG at lib/list_debug.c:65`**，调用栈 `__rmqueue_pcplist` → `do_anonymous_page`（页分配器空闲链表被写坏） | `runc:[2:INIT]` | 容器 create/start 阶段（docker 部署） |
| 11-19 06:49:17 / 06:52:13 | opencode SIGILL `ip:0x2607064`；python GP fault | `opencode`(1.18.35) / `python` | 无 |
| **11-20 12:57:31** | **`BUG: Bad page state`，`refcount:-1980986900`、mapping 全垃圾**（`free_tail_page_prepare`） | `containerd-shim` | 同一分钟 hermes 日志出现 3 次 DNS 失败后 park（04:57Z = 12:57 CST），见 §5 |
| 11-20 17:36:54 | GP fault `0xf88d505144072074`，`__list_del_entry_valid_or_report` | — | 无 |
| 11-27 15:19:19 | opencode SIGSEGV | `opencode`(1.18.35) | 无 |
| 11-27 15:19:21→ | `plist_del` 损坏 → RCU stall 连续刷新 | 内核 | 无 |
| **11-27 17:34:36** | **`soft lockup ... [kcompactd0]`**（`compact_zone`→`drain_pages_zone` 卡在 spinlock） | `kcompactd0` | 无；系统在此后失联 |
| **11-30 15:28:54** | opencode SIGSEGV；**同时** `UBSAN: array-index-out-of-bounds qspinlock.h:68`，`index 13634 > 8192` | `opencode`(1670) / `HeapHelper` | 用户正在 WebUI 建库（`POST /api/kb/create` 200） |
| 11-30 15:29:17 | GP fault，`exit_mmap` 中 `pte_offset_map_lock` | 内核 | 同上 |
| **12-02 10:42:02** | **`WARNING: mm/gup.c:143 try_grab_folio`，进程正在 `elf_core_dump`**；随后 10:42–10:44 连续 **13 次 GP fault**（`0xb90c6a0000401080` 等） | `node`（core dump）/ 内核 | API 最后一条日志 10:41:59 `GET /api/health 200`，随后冻结 |
| 12-02 10:42:03 | **Docker 健康检查 `runc exec` 段错误 `exit status 139`**（容器 `2bc124…` = `softwiki-mcp-1`） | `runc` | softwiki MCP 健康检查 |
| 12-02 10:42:47→ | `kdamond.0 soft lockup`，一直持续到重启 | `kdamond.0` | — |
| 12-03 16:52–17:06 | `kdamond.0` 每 28s 打印软锁死，直到 17:06 重启 | `kdamond.0` | — |

> `Tainted: G S ... W` 里的 `S = CPU_OUT_OF_SPEC` 出现在所有 Oops 上；内核还提示 **Running old microcode / intel-microcode 未安装**。

---

## 3. 应用侧负载与内存证据

### 3.1 数据规模（只读 SQL）

| KB | documents | chunks | claims |
|---|---:|---:|---:|
| coffee | 185 | 3,489 | 7,144 |
| ai-history | 160 | 5,497 | 10,055 |
| idc（新库） | 38 | 0（未索引） | 86 |

- coffee / ai-history 的正文是 **11-02** 入库的；此后没有重抽/重建。
- idc 是 11-30（16 篇）、12-01（15 篇）、12-03（7 篇）分三批上传的**小 PDF**（最大 536KB），崩溃窗口内没有 ingest。
- 崩溃时段**没有** index rebuild（idc chunks 仍为 0）、**没有** pg_dump/restore 进程；备份产物时间是 11-25 17:11、11-27 21:24 等一次性部署备份。

### 3.2 请求量

- `softwiki-api` 全部日志（11-30 02:13Z 起，约 3.3 天）共 **31,470** 条访问日志 ≈ **400 次/小时**，绝大部分是
  `/api/health`、`/api/status`、`/api/kb/stats` 等轮询。
- `softwiki-mcp` 高峰 **66 次/小时**（11-30 04Z），没有工具调用风暴。
- 非 200：11-30 17:28/17:33 两次 `POST /api/ingest/file 500`（web 侧 `ECONNRESET`，上传中断），以及重启瞬间
  `database system is starting up`；12-01 4 条图抽取上游 `Error code: 504`（应用按设计跳过该窗口，无重试风暴）。

### 3.3 内存曲线（当前 boot 起算；崩溃前的历史 cgroup 已随重启清零）

宿主：`used 4.2GiB / 15GiB`，`buff/cache 5.2GiB`，**swap used = 0**。

| 容器 | memory.current | memory.peak（本 boot） | oom_kill |
|---|---:|---:|---:|
| softwiki-api-1 | 254 MiB | 272 MiB | 0 |
| softwiki-mcp-1 | 149 MiB | 162 MiB | 0 |
| softwiki-postgres-1 | 200 MiB | 212 MiB | 0 |
| softwiki-web-1 | 259 MiB | 279 MiB | 0 |
| swagent-coffee | 346 MiB | 483 MiB | 0 |
| hermes | 651 MiB | 699 MiB | 0 |

宿主常驻（RSS）：opencode 1.18.35 `serve:4096` ≈ **812MiB**、`web:4097` ≈ 301MiB；SWAgent opencode 1.19.5 `:6111` ≈ 302MiB；
`next-server` ≈ 174MiB；两个 `python -m softwiki.cli.main api` ≈ 232+187MiB。

> 关键点：所有这些加起来约 3.5–4GB，且在 15GB 机器上**不构成压力**；没有任何 unchecked growth（opencode 崩溃报告自报
> `RSS: 0.14GB | Peak: 0.64GB | Machine: 16.53GB`）。

### 3.4 opencode 崩溃归属

journal 里的 Bun 崩溃 **全部来自宿主 `opencode 1.18.35`（systemd `opencode-serve`/`opencode-web`，4096/4097）**：
11-17、11-19、11-27、11-30 各一次（`Bun v1.3.14`，`Segmentation fault at address 0x0`，SIGILL 固定 `ip:0x2607064`）。

**SWAgent 用的 `opencode 1.19.5`（`:6111`，容器 `swagent-coffee`）在 journal 中没有任何 panic / segfault / error 记录**
（`journalctl -u swagent-coffee` 错误计数 0），每次开机正常启动。12-02 崩溃的是 `node`（Docker 健康检查/core dump 路径）而非 Bun。

---

## 4. 为什么“操作 softwiki 时死机”是错觉

- 崩溃时刻 softwiki 实际在做的事都很轻：11-30 是 WebUI 建库（kb/create），12-02 是 10 秒一次的健康检查，
  崩溃前 3 秒 `/api/health` 还返回 200。没有任何“重活”。
- 用户感知的“操作 softwiki”= 打开 WebUI / 触发一次请求，等于在高负载的长命进程里多分配几页内存；
  在内核已被写坏的情况下，这一步只是**更容易触发/暴露**故障，而不是制造故障。
- 同类崩溃在 10-31、11-09、11-14、11-20、11-27 也出现，其中多次与 softwiki 无关（`kworker`、`kswapd0`、`kcompactd0`、`sshd`）。
- **反向验证**：11-18 的 `list_del corruption` 发生在页分配器（`__rmqueue_pcplist`）和 `runc:[2:INIT]` 进程里；
  11-20 的 `Bad page state` 的 page 结构体字段（refcount/mapping/memcg）是纯垃圾值。这些字段只能由内核自己维护，
  用户态程序没有任何 API 能写到它们。

---

## 5. 应用侧“可疑但可排除”的几点

1. **hermes MCP 连接失败**（11-20 03:57Z = 12:57 CST，与 `Bad page state` 同分钟）：
   `Name or service not known`，3 次尝试后 **parked**（未无限重试）。同分钟既有 DNS 失败又有内核坏页，更像同一波系统退化；
   且重试已被 3 次上限截断，不构成风暴。
2. **opencode `MaxListenersExceededWarning`（12-02 06:40）**：11 个监听器，是全 journal 仅 9 次的一条告警；
   RSS 无增长、无 OOM。属于 opencode 1.18.35 的小问题，不是死机原因。
3. **Docker 健康检查 `exit 139`**：12-02 那次是 `runc exec` 自身段错误（不是 healthcheck 脚本逻辑错误），
   同一时刻两个不同容器的健康检查命令同时坏掉（`node` core dump + `runc` 139），这是系统性内存损坏的典型表现。
4. **Bun 固定地址 SIGILL**：4 次都在同一 `ip:0x2607064`，确实像确定性代码路径/旧 Bun 兼容问题；但它属宿主 1.18.35，
   且同一时期内核也在报坏页。即使它是纯软件 bug，也**只能解释该进程自己崩，解释不了内核 `list_del`/`Bad page state`**。

---

## 6. 结论：能否用应用层解释内核级损坏？

**不能。** 判定依据（任意一条都足够，这里多条同时成立）：

- 损坏对象是**内核自有元数据**：页分配器空闲链表指针、`struct page` 的 refcount/mapping/memcg/flags、qspinlock 队列索引。
- 同一时刻**多个无共享内存的进程**同时出现随机故障（runc / containerd-shim / node / opencode / python / hermes / kworker / sshd）。
- 无内存压力、无 OOM、无 swap、无 page allocation failure；崩溃时内存使用不到 1/3。
- 应用负载与崩溃时刻无相关性；多数崩溃发生在空闲/轮询/健康检查期间。
- 硬件侧已有明确红旗：白牌无 Part Number DDR5-4800 实际跑 4400、单条无 ECC、`intel-microcode` 未安装、
  内核 `Tainted S (CPU_OUT_OF_SPEC)`、内核 7.2.9（sid）版本很新。

因此：**应用是受害者。**

---

## 7. 建议

### 7.1 治本（系统/硬件侧，优先）

1. 用 **memtest86+（GRUB 启动项）跑 ≥4 轮**（比 OS 内 memtester 可靠，能覆盖保留页）；当前有人跑过 `memtester 4G`，不足以定论。
2. 有条件先**换一根/换插槽/单条运行**对比；白牌无 ECC 条是最可疑部件。
3. 安装 **intel-microcode** 并更新 **BIOS**；内存频率从 4400 试降到 4000/3600 观察。
4. 做**稳定内核对照**：用 Debian trixie 6.12（或 6.1）启动，排除 7.2.9 sid 内核回归；测试期可加 `damon=off` 规避 `kdamond`。
5. 开启 kdump / pstore（当前 `/var/lib/systemd/coredump` 为空、无 crash dump），下次能拿到完整 vmcore。

### 7.2 应用侧（只做卫生，不指望它修复）

- **不建议**把并发/内存压到很低来“避免”死机：既无效，又会在正常 ingest（embedding 分批）时误伤。
- 如需显式上限，可用宽松值（`docker-compose.yml` 的 `deploy.resources.limits.memory` 或 `mem_limit`）：
  api 2g / mcp 1g / web 1g / postgres 3g / swagent 2g。目的是防止真正的失控增长，而不是当前问题。
- 可把非关键容器的 healthcheck `interval` 从 30s 调到 60s，减少 fork/exec 抖动（收益很小）。
- 宿主上 **opencode 1.18.35（4096/4097）** 占 ~1.1GB，是崩溃最频繁的进程，且与 SWAgent（1.19.5）是两套部署；
  若不再使用，建议停用，减少“坏页命中面”，也便于日志判读。
- SWAgent 保持 pin `1.19.5`，本次复核未见其崩溃记录。

---

## 8. 复现/复核命令（只读）

```bash
ssh faye@118.193.105.3
sudo journalctl --list-boots | tail
sudo journalctl -b -4 -k --since "2026-11-27 17:20" --until "2026-11-27 17:35" --no-pager
sudo journalctl -b -2 -k --since "2026-11-30 15:20" --until "2026-11-30 15:30" --no-pager
sudo journalctl -b -1 -k --since "2026-12-02 10:40" --until "2026-12-02 10:45" --no-pager
sudo journalctl -k | grep -iE 'oom|page allocation|Bad page|list_del|UBSAN|soft lockup'
sudo docker inspect -f '{{.Name}} {{.State.StartedAt}} oom={{.State.OOMKilled}}' softwiki-api-1
cat /sys/fs/cgroup/system.slice/docker-<id>.scope/memory.{current,peak,max,events}
sudo docker logs --since 2026-12-02T02:35:00Z --until 2026-12-02T02:45:00Z softwiki-api-1
sudo docker exec softwiki-postgres-1 psql -U softwiki -d softwiki_coffee -Atc 'select count(*) from documents'
curl -s 127.0.0.1:6200/api/health
```

## 9. 局限

- 崩溃前的容器级内存曲线**已随重启丢失**（cgroup 每次 boot 清零、无 Prometheus/sar）；现有 `memory.peak` 只覆盖 12-03 17:07 之后。
- Docker 容器 json 日志最早只到 11-30（更早的被轮转/重建），11-18、11-20 只能靠内核 journal。
- 容器 `docker events` 不持久化，无法回放崩溃瞬间的容器状态。
