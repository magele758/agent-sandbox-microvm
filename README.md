# Agent-Sandbox-MicroVM — 在自己的机器上跑不可信代码，没有硬件隔离就拒绝启动

60 秒内用仓库自带的 smoke 脚本看到拒绝结果：没有硬件虚拟化时创建沙箱会失败并停住，不会改成在宿主机里直接跑命令。私有代码留在你自己的机器上，不必按秒交给公有云。

## 90 秒快速体验

本机需要 Docker、Go、Rust、curl 和 python3。第一次要编译四个程序，冷编译通常会超过 90 秒。依赖已经编过、数据库也起来之后，同一条脚本会在大约 60 秒内跑完并打印 `smoke ok`。

```bash
git clone --depth 1 https://github.com/magele758/agent-sandbox-microvm
cd agent-sandbox-microvm
sh deploy/smoke.sh
```

只想先把控制面拉起来、暂不跑完整自检时，用仓库里已经写好的环境变量：

```bash
docker compose -f deploy/docker-compose.yml up -d postgres
export DATABASE_URL=postgres://sandbox:sandbox@127.0.0.1:5433/sandbox?sslmode=disable
export INTERNAL_TOKEN=dev-internal
export BOOTSTRAP_API_KEY=e2b_devkey
export NODE_URLS=http://127.0.0.1:5008
export API_URL=http://127.0.0.1:8080
( cd api && go run ./cmd/api )
```

唯一出口。桥接尖刀：`agent-sandbox-microvm`

## 诚实对比（/vs）

| 维度 | 本项目 | 常见替代方案 / 旧工作流 |
| --- | --- | --- |
| 没有硬件虚拟化时 | 创建请求返回 503，拒绝启动，不降级成宿主机子进程 | Docker 仍会在共享内核里把进程跑起来 |
| 代码放在哪、怎么计费 | 留在你自己的机器上，不按秒把项目交给公有云 | 公有云沙箱开箱就能调，但代码离开本机并按秒计费 |
| 从零到第一次调用 | 要自己装 Docker、Go、Rust，并编译四个程序 | 公有云沙箱注册后即可调用，这一项仍然更合适 |
| 暂停恢复、官方 SDK、计费导出 | 当前切片没有 | 成熟云沙箱已经提供，主任务需要这些就继续用云 |

## 不适用边界（When Not to Use）

- 不适合没有 Linux 和 `/dev/kvm`、却指望这条命令立刻拉起真正微虚机的人。没有硬件虚拟化时接口会拒绝，这是故意的。节点只有在 Linux、`/dev/kvm` 和 `SANDBOX_ENABLE_KVM=1` 同时满足时才走 Firecracker。
- 不适合需要暂停/恢复、官方 SDK 调用轨迹、jailer、用户态缺页或计费导出的人。这些不在当前切片里。
- 不适合想开箱即用、不想自己管数据库和控制面进程的团队。公有云沙箱仍然更省事。
- Limitations: `deploy/smoke.sh` 证明的是拒绝路径，以及边缘代理把一次 `echo` 转到本机访客代理。它没有设置 `SANDBOX_ENABLE_KVM=1`，不能当成已经启动了一台硬件虚机。
- When not to use: 主任务只是在共享内核容器里跑可信脚本时，继续用现在的容器方案。

## 实机演示与验证

仓库里没有截图或 GIF。可复现的 60 秒体验是上面的 `sh deploy/smoke.sh`。脚本会：

1. 用 `deploy/docker-compose.yml` 拉起 Postgres，并编译 `api`、`edge`、`node-agent`、`guest-agent`。
2. 向 `POST /v2/sandboxes` 发创建请求，断言 HTTP 503，正文含 `sandbox_no_compatible_node`。
3. 向节点 `POST /v1/sandboxes` 发创建请求，断言 HTTP 503，正文含 `sandbox_create_refused`。
4. 经边缘代理让访客代理执行 `/bin/echo hi`，断言 HTTP 200，标准输出为 `hi`。
5. 打印 `smoke ok`。

## 技术说明（原文保留）

# sandbox

Self-built microVM sandbox control plane. Public HTTP is the E2B subset in `spec/public-api.md`. Nothing calls E2B, CubeSandbox, or another sandbox vendor.

| Directory | Process | Port |
| --- | --- | --- |
| `api/` | control plane, Postgres | 8080 |
| `node/` | node-agent, Firecracker only with Linux + `/dev/kvm` + `SANDBOX_ENABLE_KVM=1` | 5008 |
| `guest/` | envd subset | 49983 |
| `edge/` | sandbox traffic proxy | 3002 |

On a machine without KVM, `POST /v2/sandboxes` returns 503 `sandbox_no_compatible_node`. The node itself returns 503 `sandbox_create_refused`. That is fail-closed, not a process substitute.

```sh
docker compose -f deploy/docker-compose.yml up -d postgres
export DATABASE_URL=postgres://sandbox:sandbox@127.0.0.1:5433/sandbox?sslmode=disable
export INTERNAL_TOKEN=dev-internal
export BOOTSTRAP_API_KEY=e2b_devkey
export NODE_URLS=http://127.0.0.1:5008
export API_URL=http://127.0.0.1:8080
( cd api && go run ./cmd/api )
```

`deploy/smoke.sh` builds the four binaries, checks the KVM refusal, and proxies one `echo` through the edge to the guest agent.

Not in this slice: pause/resume, official SDK trace, jailer execution, UFFD, billing export. Those stay in `docs/from-scratch-build-plan.md`.
