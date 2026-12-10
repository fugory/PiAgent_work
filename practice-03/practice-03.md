# 实践课 3：Pi Agent 源码安装与编译

- 姓名拼音：fgr
- 小组仓库：https://github.com/WeLikeVibeCoding/pi-hunnu-2026
- 基线提交：`4349e62a2f542e0ae7ca565f2878ba86c9ee5a52`（main）
- 日期：2026-12-10

## 说明：隔离实验环境

本次所有源码、依赖、构建产物都在可整体删除的隔离目录
`D:\dsh\scratch\pi-course-lab\pi-hunnu-2026` 中。Node.js 使用隔离目录的便携版
24.23.0（通过 `env.ps1` 加入当前会话 PATH），未修改全局 Node/npm，
未使用官方 pi 安装器。截图不含任何 API Key 或凭据。

## 任务一：检查并准备开发工具（截图 S1）

在终端执行：

```powershell
node --version
npm --version
git --version
node -e "console.log('Hello, Node.js!')"
```

实际版本：
- Node.js：`v22.23.4`（系统原有）；构建时切换到隔离目录的 **v24.23.0 LTS**
- npm：`10.9.9`（系统原有）；隔离环境为 `11.21.3`
- Git：`git version 2.54.0.windows.1`

**S1-tool-versions.png**：显示上述三个版本。课程建议 Node 24 LTS，根项目
`engines.node` 要求 `>=22.19.0`，两个版本都满足；为避免旧分支依赖的
`EBADENGINE` 警告，实际安装与构建均使用隔离目录的 Node 24.23.0
（见 **S5-build-verify.png** 中的 `Node=v24.23.0`）。

## 任务二：下载课程仓库源码（上次已完成，本节复用）

源码来自小组组织 fork 的仓库，已在实践 2 中 clone 并记录来源信息：

- clone 地址：`https://github.com/WeLikeVibeCoding/pi-hunnu-2026.git`
- origin：指向小组组织仓库
- 分支：`main`
- HEAD：`4349e62a2f542e0ae7ca565f2878ba86c9ee5a52`
- `git status --short` 无输出（工作区干净）

截图见实践 2 的 `P2-S1-source-info.png`。

## 任务三：阅读配置，确认安装与编译依据（截图 S3）

查看根 `README.md` 的 Development 段得知：

```
npm install --ignore-scripts  # 安装依赖，不运行生命周期脚本
npm run build                 # 刷新模型数据，再构建所有包
npm run build:offline         # 复用已有模型数据重新构建
```

根 `package.json`：
- `engines.node = ">=22.19.0"` —— Node 版本要求写在 `engines.node` 字段。
- `workspaces = packages/*, apps/*, ...` —— 使用 npm workspaces 管理多个包。
- `scripts.build` = 一串 `cd packages/<包> && npm run build && cd ../...` 用 `&&` 串联，
  顺序为 telemetry → schema → chord → tui → codemode → mcp → ai → durable →
  env → agent → coding-agent。

`packages/coding-agent/package.json`：`bin.pi = "dist/bundle/cli.js"`，
其 build = `npm run build:unbundled && node ../../scripts/build-coding-agent-bundle.mjs`。

**S3-config.png**：显示 `engines.node`、根 `scripts.build` 与 CLI 包的 `bin.pi`。

用自己的话回答报告要求的两问：
- Node.js 版本要求在哪里？——根 `package.json` 的 `engines.node`。
- `npm run build` 实际从哪里读取命令？——根 `package.json` 的 `scripts.build`，
  它再逐个进入子包读取各子包 `package.json` 的 `scripts.build`；不是 npm 内置的
  统一编译流程。

## 任务四：安装项目依赖（截图 S4）

在仓库根目录（含根 `package.json`）执行：

```powershell
npm install --ignore-scripts
```

作用：按 `package.json` + `package-lock.json` 解析并锁定版本，创建 `node_modules`，
关联 workspace 本地包；`--ignore-scripts` 跳过 postinstall/prepare 等生命周期脚本，
不影响后续主动 `npm run build`。没有 `-g`，安装的是本项目依赖，不会把本地 Pi
安装成全局 `pi` 命令。

实际输出：`added 333 packages, and audited 356 packages in 41s`，
`6 vulnerabilities (5 high, 1 critical)`。另有两条 `deprecated` 警告
（`prebuild-install@7.1.3`、`node-domexception@1.0.0`）。按课程提示，
这些是审计结果与弃用提示，**不等于安装失败**，也没有执行 `npm audit fix --force`
（它会改变课程使用的依赖版本）。

**S4-install.png**：显示安装结束的审计结果与提示信息。

## 任务五：本地编译与构建产物验证（截图 S5a、S5）

在仓库根目录执行 `npm run build`。日志显示 11 个子包依次构建：

```
telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent
```

其中 `ai` 包执行 `npm run generate-models`，联网拉取 models.dev、NVIDIA NIM、
OpenRouter、Vercel AI Gateway、Radius 等目录数据（`node catalog/generate.ts --strict`），
生成 `src/models.generated.ts` 和 `src/providers/data/`，统计到 1697 个可用工具模型。
这里的"模型数据"是模型目录/能力配置，**不是下载大模型权重**。最后
`coding-agent` 包用 esbuild 打包：

```
Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)
```

构建产物验证：

```powershell
Test-Path .\packages\coding-agent\dist\bundle\cli.js   # True
node .\packages\coding-agent\dist\bundle\cli.js --version   # 1.5.2
```

**S5a-build-log.png**：构建结束最后一段（agent-core → coding-agent → `Built ... 84 files, 9.4 MiB`）。
**S5-build-verify.png**：`Test-Path` 为 `True`、版本 `1.5.2`、退出码 `0`，且显示隔离 `Node=v24.23.0`。

注意：某一个子包成功不代表根构建全部成功；本例中根脚本顺序执行全部 11 个包，
最后返回命令提示符、退出码 0，且产物可运行，才判定整体成功。

## 任务六：启动本地源码版本并完成一次会话（截图 S6）

先验证源码入口：

```powershell
.\pi-test.bat --version    # 1.5.2
node .\packages\coding-agent\dist\cli.js --version   # 1.5.2
```

两者都返回 `1.5.2`。注意 `pi-test.bat` 名字含 `test`，但它是**运行本地源码的入口**
（调用 `pi-test.ps1`，由 Node.js 加载源码解析器运行 `packages/coding-agent/src/cli.ts`），
不是执行测试套件。直接输入 `pi` 可能启动第一次实践课的全局版本，无法单独证明
运行的是刚下载的源码，因此本练习用 `.\pi-test.bat`。

启动时弹出项目信任确认，选择 "Trust (this session only)"（临时信任，不写入项目配置）。
启动后界面显示 `v1.5.2`、工作目录 `D:\dsh\scratch\pi-course-lab\pi-hunnu-2026 (main)`、
项目内的 Skills（add-llm-provider 等）、Prompts、Extensions，底部模型
`(ark) doubao-seed-2-0-lite-260428`——这些项目级资源证明运行的是本地源码版本。

本地源码版与第一次实践课的全局 Pi 共用当前用户的配置目录
（本例通过 `PI_CODING_AGENT_DIR` 指向隔离目录），因此之前配置的模型可直接使用，
无需再次 `/login`；这表示复用用户配置，不表示运行的是全局安装版本。

在新会话发送作业推荐的问题：

> 请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。

模型正常回复，说明了源码是开发者可编辑的原始程序文本、编译产物是编译器转换后
可被运行环境直接加载的机器码或中间格式文件、不再保有源码的易读性。

**S6-source-pi-start.png**：`pi-test.bat` 启动命令上下文与源码版 Pi 界面（v1.5.2、
工作目录、项目资源、模型信息）。
**S6-trust.png**：临时信任项目文件夹的确认。
**S6-source-chat.png**：提示词、模型实际回复与运行统计（TPS 38.6 tok/s）。

## 困难与解决过程

1. **Node 版本与建议不符**：系统原有 Node 22.23.4，虽然满足 `>=22.19.0`，
   但课程建议 24 LTS 以规避旧分支依赖的 `EBADENGINE` 警告。解决：在隔离目录
   放置 Node 24.23.0 便携版，用 `env.ps1` 临时加入 PATH，不对全局环境做任何改动。
2. **首次构建需要联网刷新模型目录**：`ai` 包的 `generate-models` 会访问多个目录
   服务。确认这里下载的是模型元数据而非权重；成功后再构建可用 `build:offline`
   复用数据。
3. **依赖审计警告**：安装报 6 个 vulnerabilities 与 2 个 deprecated。按课程要求
   记录并分析，不执行 `npm audit fix --force`，避免改变课程依赖版本。
4. **GUI 自动化焦点问题**：截图时终端窗口多次失去前台焦点，导致命令曾误贴到
   VSCode。解决：每次粘贴前用 `focus-window --headed` 聚焦终端并读回
   `is_focused=true` 再操作，确保截图来自真实终端画面。

## 提交

课程作业仓库 Issue 标题：`实践课3：Pi Agent源码安装与编译 [fgr]`。

## 附：构建日志（文本证据）

安装日志 `reports/_p3-install.log`、构建日志 `reports/_p3-build.log` 保存在隔离目录，
报告中已摘录关键行；截图中的构建产物与版本验证与之对应。
