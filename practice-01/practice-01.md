# 实践课 1：Pi Agent 安装与使用（完整报告）

- 姓名拼音：fgr
- 日期：2026-12-03
- 操作系统：Windows 11 / PowerShell 5.1（在 Windows Terminal 中运行）
- Node.js：v24.23.0（隔离目录便携版，非全局安装）
- npm：11.21.3
- Pi：1.7.0（本地安装，非官方 install.ps1 全局安装）
- 模型提供方：火山方舟 Ark（OpenAI 兼容自定义 provider，见文末说明）
- 本次使用模型：`doubao-seed-2-0-lite-260428`（Doubao-Seed-2.0-Lite）与
  `glm-5-4-261123`（GLM-5.4），分属 `ark` / `ark2` 两个 provider

## 关于实验环境（隔离说明）

本次实验安装在可整体删除的隔离目录 `D:\dsh\scratch\pi-course-lab\`。Node.js、Pi、
Pi 配置、插件、截图、本报告均在该目录内；未修改全局 npm prefix，未运行官方
`install.ps1`，未生成 `C:\Users\<用户>\.pi`。实验结束后删除该文件夹即可彻底清除。
API Key 仅作为环境变量在隔离目录内使用，未写入本报告、截图或任何仓库。

## 模型配置说明

课程任务二要求配置一个模型。由于本机无单独 API Key，采用火山方舟免费额度提供的
OpenAI 兼容端点，在 Pi 的 `models.json` 中自定义 `ark` provider（baseUrl =
`https://ark.cn-beijing.volces.com/api/v3`，`api: openai-completions`），
Key 通过 `$ARK_API_KEY` / `$ARK2_API_KEY` 环境变量引用。账号实际开通并验证可用
的是 `doubao-seed-2-0-lite-260428`（支持文字与图片输入）和 `glm-5-4-261123`
（GLM-5.4，支持文字与图片输入），分别配置为 `ark` 和 `ark2` 两个 provider。

## 任务一：本地安装并启动 Pi（截图 S1）

在专用练习目录 `pi-test` 启动 Pi：

```powershell
. D:\dsh\scratch\pi-course-lab\env.ps1
cd D:\dsh\scratch\pi-course-lab\pi-test
pi --model ark/doubao-seed-2-0-lite-260428
```

**[S1-pi-start.png](../screenshots/S1-pi-start.png)**：显示 Pi v1.7.0、工作目录 `D:\dsh\scratch\pi-course-lab\pi-test`、
当前模型与版本信息，客户端启动成功。

## 任务二：配置模型并完成一次会话（截图 S2）

配置方式见上（自定义 ark provider，非 /login 交互登录，但达到同样的"配置成功后
能收到模型回复"验收目标）。发送 `你好`。

**[S2-hello.png](../screenshots/S2-hello.png)**：包含提示词"你好"和模型实际回复"你好！我是你的 coding 助手，
随时可以帮你检查文件、运行命令、修改代码。有什么任务需要处理吗？"，
底部显示当前模型 `doubao-seed-2-0-lite-260428`。截图中不含密钥或回调地址。

## 任务三：切换模型与模型思考级别（截图 S3）

### 思考级别切换（已完成）

该模型声明支持思考级别（`supported_levels: low/medium/high/minimal`）。
打开 `/thinking` 选择器可见 5 个级别（off / minimal / low / medium / high），
默认是 medium。用方向键选中 low 并确认，界面提示 `Thinking level: low`，
底部状态从 `medium` 变为 `low`。切换后发送"请用一句话解释什么是持续集成"，
模型正常回复，确认切换后仍可会话。

- **[S3a-thinking-before-medium.png](../screenshots/S3a-thinking-before-medium.png)**：切换前，底部状态 `medium`
- **[S3b-thinking-selector.png](../screenshots/S3b-thinking-selector.png)**：`/thinking` 选择器，列出 5 个级别，当前 `✓ medium`
- **[S3c-thinking-after-low.png](../screenshots/S3c-thinking-after-low.png)**：切换后，`Thinking level: low`，底部状态 `low`
- **[S3d-chat-after-switch.png](../screenshots/S3d-chat-after-switch.png)**：切换后正常会话（持续集成的解释）

### 模型切换（已完成）

一开始火山方舟账号只开通了一个模型，随后在控制台开通了第二个模型 **GLM-5.4
（`glm-5-4-261123`）**。由于两个模型分属不同 API Key，在 `models.json` 中配置了
两个 OpenAI 兼容 provider：`ark`（豆包模型）和 `ark2`（GLM 模型），两个 Key 均以
环境变量引用。重启 Pi 后 `/model` 选择器列出两个模型：

- `doubao-seed-2-0-lite-260428 (Doubao-Seed-2.0-Lite (Ark)) [ark]` — 切换前
- `glm-5-4-261123 (GLM-5.4 (Ark)) [ark2]` — 切换目标

打开 `/model`，方向键选中 GLM 并回车确认，界面提示 `Model: glm-5-4-261123`，
底部状态从 `(ark) doubao-seed-2-0-lite-260428` 变为 `(ark2) glm-5-4-261123`。
切换后发送"请用一句话解释什么是持续集成"，模型正常回复（且展示了思考过程），
确认切换后仍可正常会话。

- **[S3e-model-before-doubao.png](../screenshots/S3e-model-before-doubao.png)**：切换前，底部状态 `(ark) doubao-seed-2-0-lite-260428`
- **[S3f-model-selector-two.png](../screenshots/S3f-model-selector-two.png)**：`/model` 选择器，列出两个模型
- **[S3g-model-after-glm.png](../screenshots/S3g-model-after-glm.png)**：切换后，`Model: glm-5-4-261123`，底部状态 `(ark2) glm-5-4-261123`
- **[S3h-chat-after-model-switch.png](../screenshots/S3h-chat-after-model-switch.png)**：切换后正常会话（持续集成的解释）

### 模型与思考级别说明

模型切换是更换实际调用的大模型（不同厂商/能力）；思考级别是同一模型内的推理
强度设置，不是更换模型，部分模型不支持调整。本例中豆包模型支持 5 个级别
（off/minimal/low/medium/high），GLM 模型默认 medium。较低级别响应更快、用量
更少，较高级别适合复杂推理但等待更久；高等级不保证每次答案更好。本次任务较
简单，切到 low 已足够。

### 思考级别说明

思考级别是模型推理强度设置，不是更换模型，部分模型不支持调整。本模型中等级
（medium）适合一般问答；低等级（low）响应更快、用量更少；高等级（high）适合
复杂推理但等待更久。本次任务较简单，切到 low 已足够。

## 任务四：引用代码并粘贴小图片

### A 使用 @ 引用代码文件（截图 S4）

`pi-test\hello.py` 内容：

```python
def add(a, b):
    return a + b

print(add(2, 3))
```

在 Pi 输入 `@`，输入 `hello.py` 后按 Tab 确认文件引用，再发送提示词
"请解释 @hello.py 的功能，说明运行后输出什么。只解释，不修改文件。"

**[S4-at-file-reference.png](../screenshots/S4-at-file-reference.png)**：显示灰色附件块 `@hello.py`、提示词、Pi 调用
`read hello.py` 工具，以及模型回复——正确解释 add 函数并给出运行输出 **5**。

### B 粘贴小图片并测试（截图 S5）

练习图片 `pi-test\blue7.png`（200×200，蓝色方块 + 白色数字 7）。用画图打开并
复制图像内容到剪贴板，在 Pi 输入区按 **Alt+V** 粘贴，确认出现图片附件提示后发送
"请描述图片中的颜色、形状和数字。"

**[S5a-image-pasted.png](../screenshots/S5a-image-pasted.png)**：显示 Alt+V 后出现 `pi-clipboard-....png` 附件路径。
**[S5b-image-recognized.png](../screenshots/S5b-image-recognized.png)**：显示 `read` 工具读取图片，模型回复正确描述——
颜色（深蓝背景、白色数字）、形状（正方形画布、数字7为无衬线粗体）、数字（**7**）。
原始图片 `blue7.png` 随报告一并提交供核对。

## 任务五：安装并使用一个插件（截图 S6）

从 https://pi.dev/packages 选择 `pi-web-access`（联网访问插件）。
安装命令（个人级，安装进隔离配置）：

```powershell
pi install npm:pi-web-access
```

输出 `added 211 packages in 39s`、`Installed npm:pi-web-access`。退出 Pi 后
重新运行 `pi`，启动界面 [Extensions] 区域出现 `pi-web-access:dist`。
试用最小功能："请使用 web 工具获取 https://example.com 的页面标题"——
插件调用了 `fetch_content` / `search` 工具，最终回答页面标题为 **Example Domain**。

- **[S6a-plugin-install.png](../screenshots/S6a-plugin-install.png)**：安装成功输出
- **[S6b-extension-loaded.png](../screenshots/S6b-extension-loaded.png)**：重启 pi 后 [Extensions] 显示 `pi-web-access:dist`
- **[S6c-plugin-test.png](../screenshots/S6c-plugin-test.png)**：插件功能调用与结果（Example Domain）

## 任务六（选做）：安装 PPT Skill

本次未做（选做项）。

## 提交

个人 Git 仓库 Issue 标题：`实践课1： Pi Agent安装与使用 [fgr]`
Issue 正文模板见 `issue-practice-01.md`。
截图位于 `screenshots\`，按 S1–S6 编号。
