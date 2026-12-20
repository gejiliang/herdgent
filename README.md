# Herdgent

**跨 harness 的多 agent 编排器**，worker 跑在 [herdr](https://herdr.dev) 的真终端里——你随时能看、能直接打字接管。

形态是 **herdr plugin + 外部进程**：不 fork herdr、不改 herdr 核心，可经 `herdr plugin install` 分发。

## 它在解决什么

现有的多 agent 编排各差一块：

| | 跨 harness | worker 是真终端 | 控制流 |
|---|---|---|---|
| omnigent polly | ✅ 6 家 | ❌ SDK/桥接重建的视图 | prompt |
| Claude Code dynamic workflow | ❌ 只有 Claude subagent | ❌ | 确定性脚本 |
| Codex multi-agent v2 | ❌ 只有 Codex | ❌ | 对话；且 v2 不再暴露父子间指令 |
| **herdgent** | ✅ herdr 支持 21 家 | ✅ 一个 worker 一个 pane | 编排者自己定 |

herdgent 不选控制流范式——它只提供动词，编排逻辑是使用者的 skill / prompt / workflow 脚本。

这张表的证据在 [`docs/orchestrators-compared.md`](docs/orchestrators-compared.md)——
polly 与 Claude Code dynamic workflow 的实测画像（读源码 / 读工具契约得来，不是文档转述）。

## 与 omnigent 的对照

omnigent 是参照物（Apache-2.0，Databricks + Neon）。只借设计，不搬代码。

| omnigent 的东西 | herdgent |
|---|---|
| tmux 终端底座 | **herdr**（socket API） |
| 自有 web / iOS / Slack 客户端 | **herdr TUI + SSH** |
| 12 家 harness 启动器 | **herdr**（`agent start --kind`，21 家） |
| agent 状态观测 | **herdr**——含 `blocked` 检测与 pane→tab→workspace 的状态 rollup |
| claude native 桥接 18,090 行 | **不需要**（见下） |
| polly：跨 harness 编排 | **herdgent 要建**——本项目的心脏 |
| chat.db 会话树 + FTS | 轻量 registry，只留编排树 |
| contextual policies（25 条） | **不做**——每会话可选 YOLO，其余用 harness 自己的权限机制 |
| omnibox 沙箱 / 凭证注入 | **不做**——跟着 YOLO 的决定走 |
| 成本统计与预算 | **不做**——native 走订阅，statusline 已在每个会话里显示 |
| 多用户 / SSO / 多租户 | **不做**——单人工具 |
| 定时任务 | 延后 |

## 两个决定性的取舍

**一、走 native，不走 SDK。** omnigent 两套都有：`claude-sdk` 3,324 行，`claude-native` 18,090 行。native 贵 5.4 倍，但它跑的是你平时用的那个 Claude Code——skills、hooks、settings、CLAUDE.md、权限模式、订阅额度全部照旧，上游升级零成本，而且人能接管。herdr 的本体就是真终端，走 SDK 等于把 herdr 换掉。

而 omnigent 那 18k 行 herdgent 几乎不用付：其中 `claude_native_forwarder.py` 5,382 行是把终端重建成 web UI 的消息流，`claude_native_bridge.py` 5,301 行大半是把 web 输入变回终端按键——**herdgent 两样都不需要，因为用户看的和打字的就是真 TUI**。剩下的状态检测 herdr 用 101 行 sh 解决了。

**二、代价是拿不到请求级控制。** 走 native 就意味着不在 LLM 请求路径上：模型路由、出站 PII 扫描、花费硬拦截都做不了。要那些能力只能走 SDK，而走 SDK 就是重做一个 omnigent。这个边界是干净的，没有中间态。

## 编排的物理布局

herdr 的模型跟编排结构天然对齐——worktree 就是带 git provenance 的 workspace，且自动与父 repo workspace 分组。**一个 run 一个容器**：每次 `run_plan` / `run_preset` 开一个新的 worktree workspace，环节是里面的 tab，环节内并行的 worker 是 tab 里的 pane：

```
Space 侧栏
└─ myrepo                       orchestrator 待在这里（不写代码，不需要 worktree）
   └─ rex · auth-refactor       一个 run = 一个 worktree workspace + 独立分支
      ├─ 1 impl ✓               tab：实现（两个并行 writer 是里面的两个 pane）
      └─ 2 review ⋯             tab：评审（几家厂商各一个 pane）
```

run 之间绝不共享容器——「这个 run 拥有什么」是结构性的，`finalize_run` 收尾才收得安全。

状态 rollup 是 herdr 自带的：一个 worker `blocked`，它的 pane、tab、workspace 全部显示 blocked。**跨会话总览因此不用建**——Space 侧栏看整体，Agent 侧栏看每个 worker，会话内部看 statusline。

## 怎么用

**装一次，之后每个会话都能派活**：

```sh
npm run install-local           # 同步到 ~/.herdgent 并注册 MCP + herdr 插件
node bin/install.mjs --dry-run  # 先看它要做什么
node bin/install.mjs --print    # 只打印命令，自己去跑
```

**所有东西都在 `~/.herdgent`**：

```
~/.herdgent/
├── bin/ lib/ skills/       代码 + 两份 playbook       ← install 会覆盖
├── herdr-plugin.toml
├── INSTALLED.json          装的是哪个 commit、当时工作区脏不脏
├── config/                 ← install 绝不动
│   ├── profiles.json       自定义 worker profile（键名与内置同名即覆盖）
│   ├── presets.json        自定义编排预设
│   ├── modes.json          自定义编排模式（内置 rex / fox）
│   └── workflows/*.md      自定义编排工作流（prompt 形式）
└── state/                  registry.json、各会话的 settings、日志
```

与开发工作副本分开：MCP 配置里存的是绝对路径，指向工作副本的话改一行代码就立刻
影响所有正在用的会话——隔一个显式的 install 步骤，改动什么时候生效由人决定。

> ⚠️ **install 会当场切断正在运行会话的 MCP 通道**，不是「继续用旧版」。
> MCP server 是会话的 stdio 子进程，跑的是 `~/.herdgent` 下的绝对路径，文件被整体
> 换掉进程就没了——编排工具当场从工具列表消失（实测）。
> **编排跑到一半绝不 install**：worker 还在跑时装新版，你会失去 `wait_for_worker` /
> `read_worker` / `cancel_worker`，只能靠 herdr CLI 手工收场，而且没有断点续跑可救。
> 详见 [findings 第十九节](docs/findings-2026-07-31.md)。

> herdr 会另外建两个**空目录**并在 `plugin list` 里显示：
> `~/.local/state/herdr/plugins/herdgent` 与 `~/.config/herdr/plugins/config/herdgent`。
> 那是它启动插件命令前的固定动作（要注入 `HERDR_PLUGIN_STATE_DIR`），删了下次调用还会回来。
> **herdgent 不读也不写那里**——所有落盘都在 `~/.herdgent`。

装完就是这个流程：**在你已经聊清楚需求的那个会话里**，直接打 `/rex` 或 `/fox`：

```
/rex 把认证模块的 token 刷新逻辑重构了，验收标准是现有测试全绿
/fox 调研一下我们有几种缓存实现，各自用在哪
```

`/rex` 走开发编排（worktree + 分支 + 换厂商评审），`/fox` 走只读研究（当前 space 加 tab）。
也可以不用命令，直接说「用 herdgent 并行做这几件事」。

两条命令在 **claude / codex / pi 三家都能用**：三家的 skill 格式是一样的
（frontmatter + markdown），只是目录不同。install 用**唯一真源 + 软链**——
真源是 `~/.herdgent/skills`，往各 harness 的 skills 目录建软链而不是拷贝，
拷贝会变成几份各自漂移的副本。只装到**已经存在**的 harness 目录，也不碰
用户自己放在那里的同名 skill。

**需求的上下文就在当前会话里**，不用另起一个空白的编排者会话重讲一遍。

编排者**在不在 herdr 里都行**。CLI 直连一个 agent、只要结果不看过程，同样能派活：
herdgent 只需要能连上 herdr socket，而 **worker 永远跑在 herdr 的真终端里**，
随时能点进去看、能直接打字接管。

> **曾经有过一个 `orchestrate` plugin action**，会另起一个独立 workspace 专门跑编排者。
> 它存在的唯一理由是「MCP 只能在会话启动时注入，已经跑着的会话加不了工具」——
> 而 herdgent 装成**全局 MCP** 之后这个理由就没了：任何会话开起来就带着编排工具。
> 留着它只会在侧栏凭空多出一个跟 worktree 平级、谁也说不清算什么的 workspace。
> 0.7.0 已删除。编排者就是你正在说话的这个会话。

### 两种编排：rex 与 fox

| | 容器 | 用在哪 |
|---|---|---|
| **rex** | 自己的 git worktree workspace + 独立分支 | **任何会写代码的活**。侧栏显示 `rex · <任务名>` |
| **fox** | 不新建 space，在当前 workspace 加 tab | **只读研究**。tab 显示 `fox · <题目> · <环节>` |

一个 run 就是一个容器：**环节是 tab，环节内并行的 worker 是 pane**。
tab 名带状态后缀（`☐` 还没开始 / `⋯` 跑着 / `✓` 完成 / `⚠` 有人卡住 / `✗` 失败），
扫一眼侧栏就知道进度。**整个计划的 tab 一开跑就建齐**，所以第一秒就看得出一共几步、
后面还有什么。状态是**可回退的**：`send_to_worker` 派了返工，那个环节的 `✓` 会自动退回 `⋯`。

**追加 / 重试**用 `spawn_worker` 带 `run_id` + `step_id`：新 worker 落回那个环节的 tab，
不开新容器。不带 `run_id` 的裸 spawn 会被拒——每个 worker 都必须挂在某个 run 名下。

**收尾**用 `finalize_run`：显式 `verdict: "accept"` + 外部传入的 evidence（不解析
worker 输出找 PASS），rex 用 `git merge-base --is-ancestor` 核验已并入 base、
脏 / 未合并一律拒绝；只清这个 run 登记过的对象（fox 的宿主 workspace 永不动），
外来 pane/tab 混入时拒删；分支只用 `git branch -d`；先落盘结果日志再动手，幂等可重试。
默认 `cleanup_after_accept: "auto"`（验收后自动收），`keep` 是显式例外——照样标
accepted，现场留给人。失败 / 未验收的 run 永不自动清。

两种模式各有一份 playbook（`skills/rex/`、`skills/fox/`），编排者用
`orchestration_guide(mode: "rex")` 读。用户可在 `config/modes.json` 覆盖或新增自己的模式。

### 编排预设

**预设是一整套编排写成的数据**：谁实现、谁评审、谁的产物喂给谁。
`run_preset` 按它派活、等完成、把 diff 或上一步的回复传给下一步。

```
list_presets                        看有哪些
run_preset(preset, inputs)          跑
```

内置 `impl-and-review`（rex：实现 → 换厂商评审）和 `fanout-review`（fox：三家同时评审同一份 diff）。
预设声明自己属于哪个 mode，容器形态就跟着定了——**开不开 worktree 是模板的一部分，不是每次现想的**。
用户可在 `config/presets.json` 覆盖或新增。

**执行引擎刻意是哑的**：它只认识「派活、等完成、取产物、塞进下一步」四个动作，
不知道「评审」是什么意思、也不知道为什么 reviewer 要换厂商——那些语义全在预设数据里。
换个预设它就干完全不同的事。这是 [`AGENTS.md`](AGENTS.md) 那条编排层边界的落法：
语义从 prompt 挪进了结构化配置，但仍然没进代码。

取产物只有两个动作，都是机械的：`diff_of:<step>`（那步分支相对 base 的 diff）
和 `result_of:<step>`（那步 worker 的最后回复）。

### 自定义工作流

`config/workflows/<name>.md` 每个文件就是一份工作流，编排者用
`orchestration_guide(workflow: "<name>")` 读它；不带参数调用则返回内置 playbook
并列出有哪些自定义工作流可选。

工作流是 **prompt 不是代码**——写「谁评审谁、什么算验收、失败了怎么办」，
而不是写怎么调工具（那些在工具描述里）。这正是 [`AGENTS.md`](AGENTS.md)
那条「编排语义不进代码」的落点：语义可以由用户随时改写，不需要动 herdgent 一行。

### worker 不会递归

全局注册之后 worker 也会加载这些工具。herdgent 的 MCP server 启动时会**认出自己是不是 worker**
（查 registry 比对 `HERDR_PANE_ID`），是的话就不暴露 `spawn_worker` 那一组。
比整个屏蔽掉全局 MCP 温和——worker 仍能用你其它的 MCP 服务。

## 现状（0.7.0）

**跨厂商互审端到端跑通并实测**：编排者派出 worker 在自己的 git worktree 里实现并提交 → 取出 diff → 派**另一家厂商**的 worker 独立评审 → 判定 PASS（逐条核对了验收标准）→ 主仓库零污染。头一次真跑就抓到了实现方漏掉的缺陷（`import.meta.dirname` 需要 Node 20.11，却在版本检查之前求值，于是那句提示永远打不出来）。

这是 herdgent 存在的理由：单家编排 Claude Code 自己的 dynamic workflow 就够了。

**#6（commit `1e35a0d`）带来三处编排者可见的行为变化**——当时动词表没变，变的是行为契约（2026-09-16 起动词表加了 `finalize_run` / `list_runs`，见下）：

- `run_plan` 不再把「没等到」标成完成：`still_running` / `unreachable` 现在与 `blocked` 一样中断计划，各自给不同的 reason（此前是等满 30 分钟兜底上限后把这一步标 ✓ 继续跑）
- 拿不到可读产出的步骤直接失败，不再往下游喂空文本
- spawn 后会确认首轮真的开始，没开始补发一次，仍不行则抛 `opening_prompt_unconfirmed`

| | |
|---|---|
| `bin/mcp-server.mjs` | 编排工具通道，orchestrator 的 stdio 子进程 |
| `bin/session-start.mjs` | 起一个独立的受管会话（plugin action）；也走 profile，用哪个由插件配置 `config.json` 的 `session_start_profile` 决定，默认 `impl-glm` |
| `bin/reconcile.mjs` | `[[startup]]` 对账 |
| `bin/hook-claude.mjs` | Claude Code SessionStart 钩子 |
| `lib/worker.mjs` | worker 生命周期：起、命名、隔离、回收 |
| `lib/finalize.mjs` | `finalize_run` 的执行体：显式验收、git 核验、归属扫描、幂等清理 |
| `lib/events.mjs` | herdr 事件订阅（长连接推送） |
| `lib/mcp.mjs` | 零依赖 stdio JSON-RPC |
| `lib/harness/` | claude / codex / pi 三家的适配：启动参数、提交语义、transcript 定位与解析 |
| `lib/profiles.mjs` | worker profile：把 harness + 模型 + 权限标志打包成一个名字 |
| `lib/presets.mjs` | 编排预设：把一整套多 worker 序列写成数据 |
| `lib/paths.mjs` | 所有落盘位置的唯一解析处——三条启动路径必须落到同一处 |
| `bin/install.mjs` | 同步到 `~/.herdgent` 并注册 MCP + herdr 插件 |
| `lib/modes.mjs` | 编排模式：rex（开发／worktree）与 fox（研究／tab） |
| `skills/rex/`、`skills/fox/` | 两种编排各自的 playbook——**全部语义在这里**，prompt 不是代码 |

### 十六个动词

`run_plan` · `run_preset` · `list_presets` —— 开新 run（一 run 一容器）
`spawn_worker`（带 `run_id`+`step_id` 追加 / 重试）· `wait_for_worker` · `read_worker` ·
`send_to_worker` · `cancel_worker` · `list_workers` · `list_runs`
`finalize_run` —— 唯一的删除动词：显式验收 + git 核验 + 归属扫描后才清 run 的容器
`set_worker_limit` · `list_profiles` · `orchestration_guide` · `herdr_status` · `ping`

派活只能用 **profile**（`impl-glm` / `impl-deepseek` / `impl-deepseek-official` / `review-astra` /
`review-kimi` / `review-glm` / `explore-astra`），harness、模型、思考等级都不能按次覆盖。
**评审换一家厂商**是编排 skill 的硬规则，profile 让它变成选一个名字的事。

**2026-09-22 起 harness 只用 pi**（GG 定）：Claude 订阅被组织禁用（`impl-sonnet` / `review-opus`
移出表，lib/harness/claude.mjs 与 codex.mjs 保留——订阅回来加回数据即可，代码不用改），
全部厂商走 quota-proxy 网关，模型名以网关 `/v1/models` 清单为准（kimicode-* 与 glm-5.2
已摘目录，统一到 ark-kimi-k3 / ark-glm-5.3）。

两条硬约束定住了这张表：

1. **Claude 模型做 agent 只能走原生通道**（历史约束，Claude 回来前无对象）。网关代理的
   Claude 只适合简单调用，不能拿来跑 agent——有测试守着「经 pi 的 profile 不许出现 claude 模型」。
2. **实现主力是 `impl-glm`（GLM-5.3-flash）和 `impl-deepseek`（DeepSeek-v4.1-flash，ark 通道）**，
   `impl-deepseek-official`（同一模型走 DeepSeek 官方 API）是 **fallback**：前两个都不可用时才派。
   这是调度语义，写在 skill 里，引擎不认识它。评审侧：**`review-astra`（GPT-6 Astra）是唯一 S+，
   思考强度 mid**——难判断的活优先配它；`review-kimi` / `review-glm` 是 S 档（max）。
   档位是 GG 2026-09-23 定的（Astra 专评、DeepSeek v4 退役）；探索用 `explore-astra`（mid）。

herdgent **不维护模型清单**——本地任何一份都会骗人（实测同一时刻 pi 的静态目录、
网关活目录、`--list-models` 输出、网关白名单四者互不一致）。profile 里的模型名原样透传，
由网关裁决，失败时如实报因。

它们**没有一个认识「评审」「实现」「互审」是什么意思**——`purpose` 对代码只是个字符串。
谁评审谁、评审不过怎么办，全在 skill 里。这是 [`AGENTS.md`](AGENTS.md) 那条边界的实际检验。

### 三家 harness

| | 能指定模型 | 提交语义 | session 引用 | 特别之处 |
|---|---|---|---|---|
| `claude` | ❌ 只跑自家 | 自动提交 | 自装钩子 | |
| `codex` | ❌ 只跑自家 | 自动提交 | herdr 报 id | 目录信任必须注入；**现无凭据，没有 profile 指向它** |
| `pi` | ✅ 网关上有什么就能跑什么 | 自动提交 | herdr 报 **path** | 只读用工具白名单，比 YOLO 精确 |

提交语义自 herdr 0.9.0 起三家一致：`agent prompt` 自带 Enter（claude 曾须补回车，2026-09-08 实测已不需要，
多补反而会替人按下审批框默认项）。worker `blocked` 时 herdr 拒收 prompt（`agent_blocked`），
`send_to_worker` 改走 `send-keys` / `pane send-text`——不经守卫，所以编排者答之前必须先看屏幕。

pi 的模型经 quota-proxy 覆盖 Anthropic / Moonshot / 智谱 / DeepSeek / MiniMax / 豆包等——
真正的跨厂商评审靠它。**具体有哪些只能问网关 `/v1/models`**，本地任何一份清单都会骗人
（实测同一时刻 pi 静态目录里有 6 个网关已下线的名字，而网关认的 `kimicode-k3-256k`、
`ark-glm-5.2` 又不在静态目录里）。

## 为什么需要对账（一个具体例子）

server 重启后的 headless 恢复行为随 herdr 版本不同，两版都实测过：

- **0.7.5**：只恢复布局、不恢复运行时——agent 进程全被杀，但 `agent list` 仍报它们 `idle` + `interactive_ready: true`（pane 侧报 `pane_not_found`）。**只看 agent 接口的编排器会对着尸体发指令。**
- **0.8.0**：反过来了——agent 接口诚实了（`agent_not_found`），但 pane 被恢复（shell 重新起来），`pane process-info` 对死 agent **成功返回**。

所以 0.7.5 时代定的判据「`process-info` 探得活就算活」在 0.8.0 下失效：实测 `bin/reconcile.mjs` 把一个确认已死的 agent 判成活的，幽灵记录永久占住并发额度。**判据要问「这个 pane 上还有我们的 agent 吗」，不是「这个 pane 还在吗」**——对账已改为以 agent 是否还在为判据，**herdgent 要求 herdr ≥ 0.9.1**（只跟最新版，见 AGENTS.md）。上面两版对比留着不是兼容性承诺，是教训的证据：**上游行为会整个反转，所以判据必须标明版本**。

0.9.0（2026-09-07）没再动恢复行为，动的是 agent 契约的三处：`agent prompt` 自带 Enter、blocked 时拒收（`agent_blocked`）、
启动期 blocked 报 `agent_not_ready`。三处都已跟进，实测见 [docs/findings-2026-09-08.md](docs/findings-2026-09-08.md)。

细节见 [docs/findings-2026-07-31.md](docs/findings-2026-07-31.md)（0.7.5 实测）、[docs/findings-2026-08-05.md](docs/findings-2026-08-05.md) 第五节（0.8.0 实测）与 [docs/findings-2026-09-08.md](docs/findings-2026-09-08.md)（0.9.0 实测）。

## 许可

[MITNC-1.0](LICENSE)（`LicenseRef-MITNC-1.0`，MIT + NO CLAUDE License）。与 herdr 的交互只经 CLI/socket，不链接其代码。
