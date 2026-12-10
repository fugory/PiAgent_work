# 实践课 5：Pi Agent 工具调用与会话恢复

- 姓名拼音：fgr
- 环境：与实践 4 相同（隔离目录源码副本 1.5.2，编译产物 + [P4] 日志）
- 模型：`ark/doubao-seed-2-0-lite-260428`
- 日期：2026-12-10

## A. 单轮交互与工具调用

在项目根目录创建 `handoff.txt`（两行：待办 + 启动命令，标识沿用示例 `river-731`）：

```
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile river-731
```

启动本地构建的 Pi，在新会话输入：

> 请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。

实际执行：Pi 调用了一次 `read ./handoff.txt` 工具，模型随后原样返回两行内容。
本轮为**一次用户输入、两次模型调用、一次工具执行**（日志顺序：即将请求模型 →
工具结果已加入上下文 → 即将请求模型）。

**A1-handoff.png**：read 工具调用、原样返回的待办与启动命令、[P4] 日志顺序。

### 图 1：单轮工具调用的代码级时序图

以实际读取 `handoff.txt` 的那一轮为例。五条生命线按职责划分；
箭头与注释均标注真实函数/语句（行号以当前源码为准，实践 4 插入日志后 +1）。

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant UI as interactive-mode.ts<br/>(交互与会话层)
    participant AG as agent / agent-loop.ts<br/>(Agent 执行层)
    participant AI as pi-ai / providers<br/>(模型请求层)
    participant RD as read 工具<br/>(coding-agent 宿主)

    U->>UI: 编辑器 onSubmit 提交<br/>"请用 read 工具读取 handoff.txt…"
    UI->>AG: Agent.prompt()（agent.ts:188）
    AG->>AI: runLoop → streamAssistantResponse()<br/>L413 [P4] Agent 即将请求模型<br/>→ streamFunction(config.model, llmContext)
    AI-->>AG: 流式 assistant 消息<br/>（tool_call: read {"path":"./handoff.txt"}）
    AG->>AG: executeToolCalls(currentContext, message, …)<br/>（agent-loop.ts:279）
    AG->>RD: 执行 read 工具<br/>（缓冲区读取文件内容）
    RD-->>AG: 工具结果（handoff.txt 全文）
    AG->>AG: currentContext.messages.push(result)<br/>（agent-loop.ts:284）<br/>L285 [P4] 工具结果已加入上下文
    AG->>AI: 第二轮 streamFunction()<br/>L413 [P4] Agent 即将请求模型<br/>（上下文多带 read 的 tool result）
    AI-->>AG: 最终 assistant 文本<br/>（原样两行内容）
    AG-->>UI: 会话订阅 message_update / message_end<br/>（interactive-mode.ts 渲染回复）
    UI-->>U: 显示"待办：… 启动命令：npm run demo -- --profile river-731"
```

说明：`read` 工具的文件系统调用标在 read 生命线下（按源码为缓冲区读取而非流式）；
同一层内的跨文件调用（UI 层内部、Agent 层内部）用自消息/注释表示。

## B. 恢复上次会话，继续写 README

### B1 恢复原会话（截图 B1、B2）

退出 Pi，在同一项目目录用 `-c` 重新打开：

```powershell
node .\packages\coding-agent\dist\cli.js -c --model ark/doubao-seed-2-0-lite-260428
```

终端里能看到 A 阶段的聊天记录（read handoff.txt 的调用与原样回答）。
然后输入：

> 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。
> 只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

实际回答：模型直接写出 `### 快速启动` 与完整命令
`npm run demo -- --profile river-731`，**没有调用任何工具**
（日志只有 `[P4] Agent 即将请求模型`，无工具结果日志）。
回答包含 A 阶段的完整命令且未重新读文件——有证据支持它使用了已恢复的会话历史。

**B1-resume.png**：`-c` 重启后终端显示 A 阶段聊天记录。
**B2-resume-answer.png**：恢复会话中的回答（含完整 river-731 命令、无工具调用）。

### B2 新建会话（截图 B3）

用 `/new` 开始新会话，同一目录、同一模型，输入**完全相同**的话。

实际回答：模型**没有**说出 river-731 命令，而是基于对仓库的通用理解编了一套
通用启动说明（npm install / npm run check / npm run build / npx pi），并声明
"如果后续补充交接单里的自定义启动参数……可以追加"——证明新会话的聊天历史里
没有 A 阶段读到的启动命令。日志同样只有一轮请求模型（未调用工具）。

**B3-new-session.png**：新会话对相同问题的回答（无 river-731）。

### 图 2：恢复旧会话和新建会话的对照图

两条分支都从“A 阶段已结束，Pi 已读到并回答了启动命令”开始。

```mermaid
flowchart TB
    START(["A 阶段结束：Pi 已 read handoff.txt<br/>并回答了启动命令 river-731"])

    subgraph LEFT["分支一：恢复旧会话"]
        L1["退出 Pi"]
        L2["node dist/cli.js -c 重新启动"]
        L3["Pi 打开 A 阶段保存的会话文件<br/>（session 目录下的 .jsonl）"]
        L4["从文件恢复历史消息<br/>（用户消息 / assistant 回复 / read 工具结果）"]
        L5["用户输入：请起草 README 的启动说明…"]
        L6["Pi 把【恢复出的历史消息 + 本次提问】一起发给模型"]
        L7["模型直接写出 river-731 完整命令<br/>（未调用工具，日志仅 1 次即将请求模型）"]
    end

    subgraph RIGHT["分支二：新建会话"]
        R1["用户输入 /new"]
        R2["Pi 创建聊天历史为空的新会话"]
        R3["用户输入完全相同的提问"]
        R4["Pi 只用【本次提问】请求模型<br/>（历史里没有 A 阶段读到的命令）"]
        R5["模型给出通用启动说明<br/>不知道 river-731<br/>（同样未调用工具）"]
    end

    START --> L1 --> L2 --> L3 --> L4 --> L5 --> L6 --> L7
    START --> R1 --> R2 --> R3 --> R4 --> R5
```

对照结论：两条分支的用户提问完全相同、模型相同、都未调用工具；唯一差别是
**发给模型的上下文里是否包含恢复出的历史消息**。左分支回答含完整 river-731
命令，右分支不知道该命令——证明会话恢复的本质是把历史消息重新放进模型请求上下文。

## 提交

课程作业仓库 Issue 标题：`实践课5：Pi Agent工具调用与会话恢复 [fgr]`。
