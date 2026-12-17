# 实践课6：Pi Agent 已有功能分析与需求设计

- 小组：第 21 组
- 小组仓库：https://github.com/nai-lon-g/pi-hunnu-2026
- 基线提交：`c3cc91632d0a1950fb122605b190233f2aa0006e`
- 小组需求 Issue：https://github.com/nai-lon-g/pi-hunnu-2026/issues/1
- 小组需求文档：https://github.com/nai-lon-g/pi-hunnu-2026/blob/main/docs/practice-06-requirements.md
- 本人：代嘉恒（b1-ank），第 21 组成员；本文件为个人仓库同步记录，原始文档与 Issue 以小组仓库为准

## 1. 我们想解决的真实场景

小组一起用 Pi 调试项目时，经常让 Pi 连续读文件、跑命令、改代码，终端滚过很多工具卡片。过一会儿想确认"刚才最后一次工具到底做了什么、参数是什么、结果是什么"，只能往上翻很久，或者重新让模型执行一次。

核对原版已有的等价能力后确认：`/session` 只显示统计信息（`Tools: N calls, M results`），能看到"有多少次"，但看不到"最后一次具体做什么"；`/export` 导出整段会话，太重；`read` 只能读文件，不能读会话历史里的工具结果。因此提出一个小命令 `/last-tool`：回看当前会话最近一次工具调用的名称、参数、状态和结果摘要。

## 2. 现状分析表

| 用户想完成什么 | 原版如何操作，实际结果是什么 | 哪些需求还无法完成 |
|---|---|---|
| 回看最近一次工具调用做了什么 | 在聊天区向上滚动找最近的工具卡片，能看到工具名、参数和结果 | 会话长时难找；终端重绘或清屏后可能看不到；没有命令能直接取"最后一次" |
| 快速判断最后一次工具是否失败 | 看工具卡片颜色/状态，或往上翻错误信息 | 没有命令式摘要；成功与失败混在滚动记录里 |
| 只看结果，不重新执行工具 | 重新让模型调用一次工具，或手动执行同样命令 | 会重复执行、可能产生副作用，也多消耗一次模型调用 |
| 查看当前会话统计 | `/session` 显示 Total/User/Assistant/Tools 计数、token 和费用 | 有计数，但没有最近一次工具的名称、参数和结果文本 |

已核对的等价能力：`/session`（`handleSessionCommand()`，`interactive-mode.ts:6884` 附近）、工具卡片、`read` 工具、`/export`。结论：`/last-tool` 与它们不重复——`/session` 回答"有多少"，`/last-tool` 回答"最后一次具体是什么"。

## 3. 需求定义

- **谁 / 什么场景 / 要什么结果**：用 Pi 做项目开发、需要回看工具执行记录的小组成员，输入一条命令就能看到最近一次工具调用。
- **触发方式**：Pi 交互界面输入 `/last-tool`，无参数。
- **用户看到什么**：
  ```text
  Last tool: read
  Status: ok
  Arguments:
  {
    "path": "handoff.txt"
  }
  Result: 待办：补充 README 的启动说明
  启动命令：npm run demo -- --profile cedar-582
  ```
  无工具调用时显示 `No tool call found in this session.`；结果超过 1200 字符时截断并标注 `...(truncated)`；图片等非文本内容显示 `[image]` 占位。
- **交付范围**：只读当前分支最后一条 `toolResult`；只显示工具名、参数、成功/失败状态、结果摘要；不重新执行工具、不改会话、不调用模型；作为 Pi 扩展实现，不改 `packages/coding-agent` 核心代码。

## 4. 初步实现思路

选择 **Pi 扩展接口**，不直接改核心：

1. 在 `.pi/extensions/last-tool.ts` 注册命令 `pi.registerCommand("last-tool", {...})`；
2. 用 `ctx.sessionManager.getBranch()` 取当前分支 entries，从后往前找 `type === "message" && message.role === "toolResult"`；
3. 用 `toolResult.toolCallId` 反查 assistant 消息里的 `toolCall`，拿到工具名和参数；
4. 用 `ctx.ui.notify(...)` 显示格式化文本，无结果时给友好提示；
5. 结果文本截断到 1200 字符，参数截断到 800 字符。

理由：扩展随小组仓库提交，无需重建 monorepo；不改核心工具执行路径，回归风险小；若日后证明常用，迁移成内置命令成本也不高。

## 5. 三条验收条件

1. **正常使用**：新会话中让 Pi 用 `read` 读取 `handoff.txt`，再输入 `/last-tool`。预期显示 `Last tool: read`、`Status: ok`、参数含文件路径、结果含文件内容，且不产生新的模型请求。
2. **边界情况**：无任何工具调用的新会话中输入 `/last-tool`，预期显示 `No tool call found in this session.`，不报错、不调用模型；另测工具输出超过 1200 字符，预期结果末尾出现 `...(truncated)`。
3. **已有功能回归**：同一会话先执行 `/session` 再执行 `/last-tool`。预期 `/session` 原有统计与 token 信息不变，`/last-tool` 不修改会话文件、不改变消息数量，普通提问和工具调用仍正常。

## 6. 本人贡献

作为第 21 组成员，参与使用场景讨论与现状分析（工具卡片难以回看、`/session` 只有计数），确认需求与已有能力不重复；协助核对需求文档中"触发方式、用户可见输出、交付范围、三条验收条件"的可测性，并在实践 07 中以交叉评审人身份实际复跑全部用例（见 `practice-07.md`、`practice-08.md`）。

## 提交信息

小组需求 Issue 标题：`实践课6：Pi Agent已有功能分析与需求设计 [21组]`（已由组长 L-Y-LEARN 在小组仓库提交，见上方链接）。
