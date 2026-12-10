# 实践课 4：Pi Agent 的模型调用与运行流程

- 姓名拼音：fgr
- 小组仓库基线提交：`4349e62a2f542e0ae7ca565f2878ba86c9ee5a52`
- 源码版本：1.5.2（隔离目录副本，构建产物 `packages/coding-agent/dist/cli.js`）
- 模型：火山方舟 `ark/doubao-seed-2-0-lite-260428`
- 日期：2026-12-10

## 说明：修改位置的合规处理

按课程小组仓库的 `AGENTS.md`（生产代码需通过 `npm run check`、不提交调试日志），
两行教学日志只加在本人的**隔离目录源码副本**上（`D:\dsh\scratch\pi-course-lab\pi-hunnu-2026`），
用于实验观察并截图；小组仓库保持干净，不做提交。删除隔离目录即完全清除本次修改。

## 任务一：给 Agent 循环加两行日志（截图 S1、S2）

打开 `packages/agent/src/agent-loop.ts`（修改前行号与课程原文一致）。

**插入 1**：原第 412 行 `const response = await streamFunction(...)` **上方**：

```ts
console.error("[P4] Agent 即将请求模型"); // 新增
const response = await streamFunction(config.model, llmContext, {
```

**插入 2**：原第 284 行 `currentContext.messages.push(result);` **下方**（`for` 循环内）：

```ts
for (const result of toolResults) {
    currentContext.messages.push(result);
    console.error("[P4] 工具结果已加入上下文"); // 新增
    newMessages.push(result);
}
```

插入后行号为 L413 与 L285。

**S1-logs.png**：VSCode 中 L284–287 的 for 循环与新增的
`[P4] 工具结果已加入上下文`（下方紧跟 `newMessages.push(result)`）。
**S2-logs.png**：VSCode 中 L413 的新增日志及其下方 `await streamFunction(...)`。
两张图均显示文件路径、行号与状态栏（UTF-8 / TypeScript）。

## 任务二：重新编译并启动（截图 S3、S4）

保存源码后在仓库根目录重新编译。说明：本次直接 `npm run build` 在 `ai` 包的
联网模型目录刷新一步失败（网络原因），按课程原文改用
`npm run build:offline` 复用实践 3 已生成的模型数据，编译成功：

```
Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)
LASTEXITCODE=0
```

**S3-rebuild.png**：构建结束最后一段输出与退出码 0。

随后直接启动编译产物（带 `--model` 指定会话模型）：

```powershell
node .\packages\coding-agent\dist\cli.js --model ark/doubao-seed-2-0-lite-260428
```

**S4a-session-start.png**：启动命令上下文与信任确认。

## 任务三：对比两次运行

在项目根目录创建 `practice4.txt`，内容一行：实验代号 `P4-FGR-20261210`。

### 会话 A：直接问答（截图 S5a）

输入指令：`请直接用一句话解释什么是 Git 分支。`

观察：模型直接回答了 Git 分支的定义（轻量可变指针、并行开发线、按需合并）。
日志只出现 `[P4] Agent 即将请求模型`，**没有** `工具结果已加入上下文`——
证明直接问答**没有调用任何工具**，模型一步生成答案。

### 会话 B：读取文件（截图 S6a）

`/new` 新建会话后输入指令：
`请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。`

观察：Pi 执行了 `read practice4.txt` 工具，正确返回实验代号 `P4-FGR-20261210`。
日志按顺序出现（截图底部两行）：

```
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
```

与课程预期的典型序列一致：第一轮请求模型 → 模型发起工具调用 → 工具结果写入
上下文 → 第二轮请求模型（带上工具结果）→ 模型给出最终回答。

## 运行流程小结

| 会话 | 输入 | 是否调用工具 | [P4] 日志（按出现顺序） | 模型调用轮数 |
|---|---|---|---|---|
| A 直接问答 | 解释 Git 分支 | 否 | 即将请求模型（≥2 次，未见工具结果日志） | 2 轮（生成回答 + 结束判断） |
| B 读取文件 | 读 practice4.txt | 是（read） | 即将请求模型 → 工具结果已加入上下文 → 即将请求模型 | 2 轮 |

**谁实际读了文件？** 是 Pi 的 `read` 工具（宿主进程执行文件读取），不是模型本身；
模型只发起了工具调用。**下一轮模型请求多带了什么？** 多带了 `read` 工具返回的
文件内容（作为 tool result 消息加入 `currentContext.messages`），因此第二轮模型
能说出文件里的实验代号。

组件关系简图：`coding-agent`（CLI）→ `agent`（agent-loop 循环）→ `ai`（模型适配）
→ 远程模型服务；`read` 工具在 coding-agent 宿主内执行文件系统调用。

## 提交

课程作业仓库 Issue 标题：`实践课4：Pi Agent模型调用与运行流程 [fgr]`。
