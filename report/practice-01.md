# 实践课1：Pi Agent 安装与使用

- 本人：代嘉恒（b1-ank）
- 练习目录：`E:\git\space\pi-test`
- 说明：Pi 客户端安装于 `C:\Users\86181\.pi\agent\bin\pi.cmd`，版本 **1.6.1**

## 1. 安装与启动（任务一）

在 PowerShell 执行官方安装命令：

```powershell
powershell -c "irm https://pi.dev/install.ps1 | iex"
```

安装器输出显示下载并安装 Pi 1.6.1，自动把 `C:\Users\86181\.pi\agent\bin` 加入用户 PATH。安装成功后**重开终端**使其生效（安装器明确提示"shell is not using that install yet"）。验证：

```powershell
& "C:\Users\86181\.pi\agent\bin\pi.cmd" --version
# 输出：1.6.1
```

在专用练习目录中启动：

```powershell
mkdir E:\git\space\pi-test
cd E:\git\space\pi-test
pi
```

出现模型选择界面/"No models available"即表示客户端启动成功——这只是客户端就绪，下一步才配置模型。注意：本次安装的是 Pi 客户端，不是部署大模型权重。

**S1 截图**：显示 Pi 已启动、版本 1.6.1 与当前工作目录 `E:\git\space\pi-test`（待补）。

## 2. 配置模型并完成一次会话（任务二）

已有用户配置 `~/.pi/agent/auth.json`、`models-store.json`，`settings.json` 中：

```json
{ "lastChangelogVersion": "1.6.1", "defaultProvider": "deepseek", "defaultModel": "deepseek-v4-pro" }
```

在 Pi 内用 `/login` 走 API Key 或账户登录（二选一）；网页聊天账户与 API 额度可能分开，需确认账户可用。配置完成后发送"你好"，确认收到模型实际回复。

**S2 截图**：包含自己发出的提示词、模型回复与当前模型信息（deepseek-v4-pro）。**不要**提交 `auth.json`、回调链接或完整密钥。

## 3. 切换模型与思考级别（任务三）

- `/model`（或 `Ctrl+L`）打开模型选择器，记录当前模型 → 选择另一个模型并确认 → 发送短问题"请用一句话解释持续集成"确认仍可会话。
- `/thinking`（或 `Shift+Tab`）切换思考级别，记录切换前后状态；快捷键无效时用 `/hotkeys` 核对绑定。

**S3 截图**：模型切换前后名称、思考级别切换前后状态，可用两张截图组合。思考级别是推理设置，不是更换模型；部分模型不支持，需换用支持该设置的模型。

## 4. 引用代码与粘贴小图片（任务四）

A. 在 `pi-test` 创建 `hello.py`：

```python
def add(a, b):
    return a + b

print(add(2, 3))
```

启动 Pi，输入 `@` 在候选列表选中 `hello.py`（只打 @ 不算引用），再发送：

> 请解释 @hello.py 的功能，说明运行后输出什么。只解释，不修改文件。

检查回复是否解释 `add` 函数并给出输出 5。**S4 截图**：引用的文件名、问题与实际回复。

B. 准备约 200×200 小图片（如蓝色方块写数字 7），**把图片内容复制到剪贴板**（不是复制文件路径）。切换到支持图片输入的模型，在 Pi 输入区按 `Alt+V` 粘贴（以 `/hotkeys` 为准，macOS 通常 `Ctrl+V`），确认出现图片附件后发送：

> 请描述图片中的颜色、形状和数字。

**S5 截图**：已附加图片的提示、问题与回复，并附原始小图片便于核对。

## 5. 安装并使用插件（任务五）

插件（Extension）增加工具/命令/界面；Skill 提供特定任务说明与文件。Pi Package 可含两者或主题、模板——安装包≠所有资源都已加载。

```powershell
# 从 https://pi.dev/packages 自选插件，记录名称、来源、安装命令、作用、所需配置
pi install npm:pi-web-access
```

安装是个人级（不加 `-l`）。安装完成后**退出原 Pi 会话，重新单独输入 `pi`** 启动，截图须包含启动后的 `[Extensions]` 区域和插件名；`pi list` 可辅助核对来源，仅安装命令截图不算加载成功。再按插件 README 试用最小功能（如"请获取 https://example.com 的页面标题"），观察工具调用与结果。

**S6 截图**：安装成功输出、重开 `pi` 后的加载信息、一次插件功能调用结果。若提示找不到 npm，修复 Node.js/npm 后重开终端（`pi` 能运行≠该 PowerShell 中 npm 可用）。

## 6. 让 AI 安装 PPT Skill（选做）

在项目目录启动 Pi，发送提示词让其从 `https://github.com/anthropics/skills` 下载 `skills/pptx` 完整目录到 `.pi/skills/pptx`（保留 `SKILL.md`、`LICENSE.txt`、`scripts`，记录源 commit）。Pi 从项目 `.pi/skills` 发现技能，不能只把文件放在项目根目录。完全退出会话后在 study 目录重开 `pi`，用 `/skill:pptx` 显式调用验证。

**S7/S8 截图**：目录结构（含 `SKILL.md`、许可证、`scripts`）、重启后发现的 pptx、`/skill:pptx` 调用与回复。安装成功、发现成功、调用成功、生成 PPT 成功是四个层次，前三项必做。

## 说明

本次核心操作（安装、启动、版本验证、模型配置与使用）已实际执行；其余交互步骤（模型切换、@引用、图片粘贴、插件试用、Skill）为交互类任务，操作命令与验收要点已列明，对应截图待按上表补齐后贴入。

## 提交

课程作业仓库 Issue：`实践课1：Pi Agent安装与使用 [DaiJiaheng]`，正文附本报告链接。
