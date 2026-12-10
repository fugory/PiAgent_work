# 实践课 2：组织建仓与源码分析

- 姓名拼音：fgr
- 小组组织：WeLikeVibeCoding
- 小组仓库：https://github.com/WeLikeVibeCoding/pi-hunnu-2026
- 基线提交：`4349e62a2f542e0ae7ca565f2878ba86c9ee5a52`
- 分析日期：2026-12-10

## 一、源码获取

### 1. 来源说明

本次作业由组长完成 fork，本人作为组员从小组组织仓库 clone 源码。
实际 clone 地址：

```
https://github.com/WeLikeVibeCoding/pi-hunnu-2026.git
```

### 2. clone 后的仓库信息（截图 S1）

在隔离实验目录 `D:\dsh\scratch\pi-course-lab\pi-hunnu-2026` 中执行：

```powershell
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

结果：
- origin 指向小组组织仓库 `https://github.com/WeLikeVibeCoding/pi-hunnu-2026.git`
- 当前分支：`main`
- 提交号：`4349e62a2f542e0ae7ca565f2878ba86c9ee5a52`
- 工作区干净（无改动）

截图：`screenshots/P2-S1-source-info.png`

## 二、模块分析（任务三）

以下分析基于各模块的 `package.json`、`src/` 源码与 README，用 `dependencies` 中的
`@earendil-works/*` 项判断内部依赖，并用源码 `import` 交叉核对。
「build」列指各模块自己 `npm run build` 的工作，与根构建脚本见问题 1 的回答。

| 子文件夹 | 代码主要实现什么功能 | 本模块 build 执行什么、生成什么 | 直接依赖哪些内部模块 | 依据文件或代码位置 |
|---|---|---|---|---|
| `telemetry` | 供应商中立的遥测契约层：定义 Span/Metric/Context/Store 类型、`defineTelemetrySchema` 类型绑定，提供内存记录器与 noop 适配器，**不含真实传输后端** | `tsc -p tsconfig.build.json` → `dist/`（index/render/testing 的 .js/.d.ts/.map） | 无 | `packages/telemetry/package.json`（build 脚本、无 dependencies）；`src/index.ts`、`src/memory.ts` |
| `schema` | 无 `eval` 的 JSON Schema 校验器（draft 2020-12/7）：`compile()` 编译为闭包 Validator，提供类型守卫 `check`+`errors`、`CoercingValidator`，以及 builders/resolver/formats 子路径 | `tsc -p tsconfig.build.json` → `dist/`（index + formats 子路径） | 无 | `packages/schema/package.json`，`src/index.ts:1-36`、`src/validator.ts:1-40`（`types.ts:18` 仅注释提及本包名） |
| `chord` | 实验性 v2 跨进程对象运行时：contracts/documents/host/store/delta/link/state/jobs/surfaces 分层 API，含 HTTP/workers/plugins/app/tui 组件与 web/react/tui 客户端、telemetry 模式、sqlite 存储 | `tsc -p tsconfig.build.json` → `dist/`（大量子路径导出） | `pi-schema`、`pi-telemetry` | `packages/chord/package.json:8-140,172-175`；`src/index.ts:5-54`、`src/contracts/schema.ts:21`、`src/telemetry.ts:6-22` |
| `tui` | 终端 UI 库，核心是**差量渲染**：Editor/Markdown/SelectList/ScrollView/Image 等组件、OKLCH 色彩、键位与 Kitty 键盘协议、终端图像协议、原生剪贴板、alt/main 双屏 | `tsc -p tsconfig.build.json` → `dist/`；另有 `build:native:*` 编译剪贴板原生插件（非主 build） | 无 | `packages/tui/src/index.ts:1-197`、`src/tui-main-screen.ts:367-495`（只重绘变化行）、`package.json:9,54-58` |
| `codemode` | 沙箱化 JS 执行，脚本唯一能力是调用注入的 tools；基于 `quickjs-wasi` 的 QuickJS WASM，提供 worker/Inline/Remote 三种 launcher，host 持有工具表/输出/deadline/abort，两端经 `protocol.ts` 通信 | `tsc -p tsconfig.build.json` → `dist/` | 无 | `packages/codemode/src/runtime/execution.ts:1-23,49-61`、`src/wasm.ts:21-27`、`package.json:46,69-71` |
| `mcp` | 独立 MCP（Model Context Protocol）客户端：`McpClient` 连接状态机与 JSON-RPC（超时/abort/progress）、协议类型解析、stdio/pipe/streamable-http 三种 transport、OAuth、配置校验、输出限流、工具命名空间 | `tsc -p tsconfig.build.json` → `dist/` | 无 | `packages/mcp/src/index.ts:1-96`、`src/client.ts:38-45`、`package.json:34,53-55` |
| `ai` | 统一 LLM API 层：无副作用的模型/认证/凭据/OAuth/缓存预热/流式与校验核心，`providers/*` 工厂、`api/*` 实现、compat 旧 API、pi-ai CLI；经 pi-telemetry 定义 typed span、经 pi-schema 做校验 | `npm run generate-models && npm run build:offline`；前者 `node catalog/generate.ts --strict` 重生成模型目录，后者 = `check:model-data` + `tsc` + 复制模型数据到 `dist/providers` | `pi-schema`、`pi-telemetry` | `packages/ai/package.json:76-77,84-85`、`src/index.ts:1-5`、`src/telemetry.ts:10`、`src/utils/validation.ts:1-2` |
| `durable` | 持久化 Agent harness：会话/模型回合/工具调用/业务状态在展示前先落盘，崩溃后重开存储即续跑，失败请求重试；底层用 chord 管文档状态、pi-ai 访问模型，多种存储后端（memory/indexeddb/jsonl/sqlite） | `tsc -p tsconfig.build.json` → `dist/` | `chord`、`pi-ai`、`pi-codemode`、`pi-schema`、`pi-telemetry` | `packages/durable/README.md:5-7`、`src/index.ts:1`、`src/harness/harness.ts:4-18`、`src/codemode/codemode.ts:41-49`、`package.json:166-174` |
| `env` | 为 Durable 提供远程执行环境：部署到远端的 Rust 守护进程（stdin/stdout 分帧协议）执行文件操作与命令，`RemoteExecutionEnv` 作为 Durable `ExecutionEnv` 客户端；SSH 主机密钥处理、`listFiles`、`openProcess`（管道供 MCP）、`openTerminal`（PTY）、`RemoteWatcher` | `tsc -p tsconfig.build.json` → `dist/`；另有 `build:daemon`（cargo，非主 build） | `chord`、`pi-durable` | `packages/env/README.md:3-10,53-64`、`src/remote-env.ts:5,30`、`src/list-files.ts:12-13`、`package.json:26-27,47-50` |
| `agent` | 通用 agent 核心：有状态 `Agent` 包装底层 agent loop，持有 transcript、发生命周期事件、执行工具、提供 steering/follow-up 排队；`runLoop` 流式生成响应、顺序/并行执行 tool calls、before/after 钩子、continue 续跑 | `tsc -p tsconfig.build.json` → `dist/` | `pi-ai`、`pi-schema` | `packages/agent/src/agent.ts:188-193,275-352`、`src/agent-loop.ts:111-159,518-660`、`package.json:21,25-28` |
| `coding-agent` | `pi` CLI 与 SDK：参数解析后转 `createAgentSession`，含 auth 登录、交互式 TUI、print/JSON/RPC 模式、扩展系统（codemode/mcp/tool-search）、文件工具（bash/edit/read/write/grep/find/ls/PowerShell）、会话/压缩/信任/缓存管理 | `npm run build:unbundled`（tsc）→ 生成 `dist/cli.js`、`dist/rpc-entry.js`，再 `node ../../scripts/build-coding-agent-bundle.mjs`（esbuild）→ `dist/bundle/cli.js`（pi 的 bin 入口）、`dist/bundle/rpc-entry.js` | `pi-agent-core`、`pi-ai`、`pi-codemode`、`pi-mcp`、`pi-tui` | `packages/coding-agent/package.json:33-37,43-48`、`src/main.ts:1-6,8-40`、`src/index.ts:3-502`、`src/core/sdk.ts:2-4` |

**说明**：作业列出的 11 个模块在本人版本的 `packages/` 中全部存在；此外还有 `evals`
包，它是评测工具，通过 devDependencies 依赖 `pi-ai` 与 `pi-coding-agent`，不属于
运行时链路，故未列入主分析表（在依赖图说明中另行交代）。本人重点分析的模块是
`ai`、`agent`、`coding-agent`（与后续实践 3–5 的构建和运行直接相关）。

## 三、依赖关系图

下图箭头方向统一为「使用方 → 被依赖方」。依据各模块 `package.json` 的
`dependencies` 字段中 `@earendil-works/*` 项，并用源码 import 交叉核对。
图中只画有依据的**直接运行时依赖**；`agent`→`coding-agent` 的调用关系属于
上层装配，也在图中标出。`evals` 仅为开发/评测包，通过 devDependencies 依赖，
不属于运行时依赖，另作说明。

```mermaid
graph BT
    subgraph L5["第 5 层 · 应用入口"]
        CA["coding-agent<br/>(pi-coding-agent)"]
    end
    subgraph L4["第 4 层 · Agent 编排"]
        AG["agent<br/>(pi-agent-core)"]
        ENV["env<br/>(pi-env)"]
    end
    subgraph L3["第 3 层 · 执行与运行时"]
        DUR["durable<br/>(pi-durable)"]
        AI["ai<br/>(pi-ai)"]
        CM["codemode<br/>(pi-codemode)"]
        MCP["mcp<br/>(pi-mcp)"]
        TUI["tui<br/>(pi-tui)"]
    end
    subgraph L2["第 2 层 · 跨进程运行时"]
        CHORD["chord"]
    end
    subgraph L1["第 1 层 · 基础设施"]
        SCHEMA["schema<br/>(pi-schema)"]
        TELE["telemetry<br/>(pi-telemetry)"]
    end

    CA --> AG
    CA --> AI
    CA --> CM
    CA --> MCP
    CA --> TUI
    AG --> AI
    AG --> SCHEMA
    ENV --> CHORD
    ENV --> DUR
    DUR --> CHORD
    DUR --> AI
    DUR --> CM
    DUR --> SCHEMA
    DUR --> TELE
    AI --> SCHEMA
    AI --> TELE
    CHORD --> SCHEMA
    CHORD --> TELE
```

### 层级划分依据

- **第 1 层（基础设施）**：`telemetry`、`schema` 没有任何内部依赖，被上层广泛引用。
- **第 2 层（跨进程运行时）**：`chord` 只依赖第 1 层。
- **第 3 层（执行与运行时）**：`ai`/`codemode`/`mcp`/`tui`/`durable`。其中 `ai`、
  `codemode`、`mcp`、`tui` 不依赖或只依赖第 1、2 层；`durable` 位于该层较高位置，
  因为它在 `chord` 之上又组合了 ai/codemode/schema/telemetry。
- **第 4 层（Agent 编排）**：`agent`（pi-agent-core）调用 ai + schema；`env` 在
  chord + durable 之上提供环境能力。
- **第 5 层（应用入口）**：`coding-agent` 装配 agent、ai、codemode、mcp、tui，
  是最终 CLI 产品。

> 开发依赖/可选依赖说明：`evals` 包仅通过 devDependencies 依赖 `pi-ai` 与
> `pi-coding-agent`，属于评测工具而非运行时链路，故不画入主图。`tui` 的
> `build:native:*`（原生剪贴板）、各包的测试依赖也未计入。

## 四、三个问题的回答

### 问题 1：根目录与子模块中的 `npm run build` 分别读取什么配置、执行什么工作？

**子模块的 `npm run build`**：读取各自 `packages/<模块>/package.json` 的
`scripts.build` 字段，绝大多数是 `tsc -p tsconfig.build.json`——由该模块自己的
`tsconfig.build.json`（继承根 `tsconfig.base.json`）决定编译选项，把 `src/**/*.ts`
编译成 `dist/` 下的 `.js` + `.d.ts` + `.map`。两个例外：

- `ai`：`npm run generate-models && npm run build:offline`。先执行
  `node catalog/generate.ts --strict` **联网刷新模型目录数据**，再
  `check:model-data` + `tsc` + 把 `src/providers/data` 复制到 `dist/providers`。
  这里的"模型数据"是模型目录/能力配置，**不是大模型权重**。
- `coding-agent`：`npm run build:unbundled && node ../../scripts/build-coding-agent-bundle.mjs`。
  先 tsc 编译，再由仓库根的 esbuild 脚本打包成 `dist/bundle/cli.js` 等最终产物。

所以 `npm run build` 具体做什么**完全由项目配置决定**，不是 npm 对所有项目都执行
同一套编译。

**根目录的 `npm run build`**：读取根 `package.json` 的 `scripts.build`，其内容是一串
用 `&&` 连接的 `cd` + 子包 build 命令：

```
telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent
```

它不重新定义编译逻辑，只是**按固定顺序依次进入每个子包、触发各包自己的 build**。
`&&` 表示前一步成功才继续下一步，任一子包失败则整个构建中止。根脚本对应的依赖
配置是根 `package.json` 的 `workspaces`（`packages/*`、`apps/*` 及若干示例扩展），
依赖版本由根 `package-lock.json` 锁定，因此必须从根目录 `npm install`，不要给子包
单独建锁文件。

补充：`build:offline` 与 `build` 的差别仅在 `ai` 那一步跳过联网刷新模型目录、复用
已有数据；它是**已成功构建过一次之后**的重建命令，不能替代首次数据初始化。

### 问题 2：构建顺序和模块依赖有什么关系？相邻构建的模块是否一定互相依赖？

构建顺序与依赖关系**大致一致但并非等同**：根脚本的顺序
`telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent`
基本遵循"被依赖方先构建"的自底向上原则——最底层的 `telemetry`、`schema` 最先，
依赖它们的 `chord`、`ai` 随后，更上层的 `durable`、`env`、`agent` 再后，最终产品
`coding-agent` 最后。这符合依赖关系图的分层（见第三节）。

但**相邻构建的模块不一定互相依赖**，反例很明显：

- `tui → codemode → mcp` 三者相邻，但三者都没有内部运行时依赖，彼此独立；
  `tui` 只依赖外部库（marked/get-east-asian-width 等），`codemode` 只依赖
  `quickjs-wasi`，`mcp` 只依赖 `cross-spawn`。排序更多是"同层按稳定顺序排列"，
  不是因为后者依赖前者。
- `coding-agent` 依赖 `pi-agent-core`、`ai`、`codemode`、`mcp`、`tui`，但它在构建
  序列中只紧邻 `agent`；它与 `tui`/`mcp` 的依赖跨越了多个构建位置。

因此：构建顺序保证"依赖它的底层包已先构建完成"（必要条件），但**相邻 ≠ 直接依赖**；
顺序是拓扑序的一种具体排法，同一层内可以互相调换。判断真实依赖必须看
`package.json` 的 dependencies 与源码 import，不能凭构建顺序推断。

### 问题 3：选择一条涉及至少三个模块的依赖路径，说明这些模块如何分工。

选取路径：**`schema → ai → agent → coding-agent`**（箭头为被依赖方→使用方，
按"使用方→被依赖方"写即 `coding-agent → agent → ai → schema`）。

- **schema（基础层）**：提供无 `eval` 的 JSON Schema 校验器。它把 schema 编译成
  闭包 Validator，提供类型守卫 `check` 与错误解释 `errors`、`CoercingValidator`。
  它不关心谁在调用，只提供"数据是否符合约定结构"这一通用能力。
- **ai（模型访问层）**：统一 LLM API。它用 `schema` 来校验模型配置、provider 配置、
  工具参数与输出（如 `src/utils/validation.ts`、`providers/model-schema.ts`），
  并在此之上提供模型目录、认证/OAuth、凭据存储、流式响应、重试与校验等能力。
  分工：schema 管"结构对不对"，ai 管"怎么和模型服务对话"。
- **agent（编排层）**：通用 agent 核心。它调用 `ai` 发起模型请求（`agent-loop.ts`
  里把上下文交给模型流式生成响应），按模型返回的 tool call 执行工具、发生命周期
  事件、维护 transcript 与 steering/follow-up 队列，并可 continue 续跑。它不关心
  用哪个 provider 或哪种终端界面——这些由下层 ai 和上层 coding-agent 负责。
- **coding-agent（应用层）**：最终 `pi` CLI 与 SDK。它调用 `agent` 创建会话并驱动
  循环，同时装配 TUI、文件工具、扩展系统、auth 登录、print/JSON/RPC 模式等面向
  用户的功能。分工：agent 提供"能跑的 agent 内核"，coding-agent 提供"用户实际
  使用的产品外壳"。

这条路径体现了清晰的分层：schema（数据校验）→ ai（模型通信）→ agent（推理与工具
循环）→ coding-agent（CLI 产品）。每层只依赖下层接口，替换某一层实现（例如给 ai
增加一个 provider，或给 coding-agent 换一种 UI）不影响其他层。

## 提交

在课程作业仓库提交 Issue：`实践课2：组织建仓与源码分析 [fgr]`，正文附本报告链接
与小组代码仓库链接。
