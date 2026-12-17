# 实践课7：Pi Agent 小组协作开发

- 小组：第 21 组，小组仓库 https://github.com/nai-lon-g/pi-hunnu-2026
- 需求 Issue：https://github.com/nai-lon-g/pi-hunnu-2026/issues/1 （`/last-tool`）
- 本人：代嘉恒（b1-ank）
- 本人认领任务：Issue #6「交叉评审与验收记录」 https://github.com/nai-lon-g/pi-hunnu-2026/issues/6
- 本文件为个人仓库同步记录；小组看板、任务 Issue 与 PR 以小组仓库为准

## 1. 小组协作结构

组长在小组 Organization 下创建 Project 看板，并把实践 06 的需求 Issue #1 加入看板；随后按功能拆出 5 条任务 Issue，逐条写明交付物与验收办法、链接需求 Issue、指派负责人并加入看板：

| Issue | 任务 | 负责人 | 状态（本次记录时） |
|---|---|---|---|
| #2 | 维护 `/last-tool` 实现并准备评审 | L-Y-LEARN | closed |
| #3 | 正常路径测试 `/last-tool` | panchangshou | open |
| #4 | 边界与回归测试 `/last-tool` | sakoto505 | open |
| #5 | 编写 `/last-tool` 使用说明与演示 | kioren1 | open |
| #6 | 交叉评审与验收记录 | 待认领 → 本人（b1-ank） | open |

看板列：Todo / In progress / In review / Done。每人至少负责一项可追溯工作；作者提交 PR 到小组默认分支，由另一位组员复跑用例并在 PR 留下评审意见后合并。本人认领 #6，理由是该任务明确留给第五位组员，且我已完整复跑正常、边界、截断与回归四类用例。

## 2. 功能来源与实现位置

- 需求文档：`docs/practice-06-requirements.md`（基线提交 `c3cc91632d0a1950fb122605b190233f2aa0006e`）
- 实现：`.pi/extensions/last-tool.ts`（已合入小组 `main`）
- 注册命令：`pi.registerCommand("last-tool", ...)`；handler 里 `ctx.sessionManager.getBranch()` 取分支，倒序找最后一条 `toolResult`，用 `toolCallId` 反查 assistant 的 `toolCall` 取工具名与参数，`ctx.ui.notify()` 输出；结果截断 1200 字符、参数 800 字符。

## 3. 本人交付：交叉评审与验收记录

### 3.1 本地准备

源码以 zip 包解压在 `E:\git\space\pi-hunnu-2026\pi-hunnu-2026-main`，Node.js v22.23.1，`npm install --ignore-scripts` + `npm run build:offline` 成功；在练习用的 `agent-loop.ts` 中加了两行日志（实践 04 的产物），用于客观判断 `/last-tool` 是否触发新的模型请求：

```ts
console.error("[P4] Agent 即将请求模型");            // streamAssistantResponse 内
console.error("[P4] 工具结果已加入上下文");          // runLoop 回填工具结果处
```

把小组的 `last-tool.ts` 放到 `.pi/extensions/`，用 `--approve` 启动本地 Pi（项目本地扩展需信任）。`get_commands` 确认扩展已加载：

```text
{ "name": "last-tool", "description": "Show the most recent tool call and its result",
  "source": "extension", "scope": "project", "origin": "top-level" }
```

类型检查：`npx tsc --noEmit --skipLibCheck --ignoreConfig --target es2022 --module nodenext --moduleResolution nodenext .pi/extensions/last-tool.ts` 通过（exit 0）。

### 3.2 评审用例与实际结果

用 RPC 模式（`--mode rpc --approve`）驱动，便于拿到结构化事件与日志。

**用例 A：正常路径**（对应 #3 验收办法）

输入：
1. `请用 read 工具读取当前目录的 handoff.txt，并告诉我待办和启动命令。`
2. `/last-tool`

实际输出（`extension_ui_request.notify`）：

```text
Last tool: read
Status: ok
Arguments:
{
  "path": "handoff.txt",
  "offset": null,
  "limit": null
}
Result:
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile river-731
```

`/last-tool` 的 prompt 响应 `disposition: "handled"`；阶段②执行期间 stderr 未出现新的 `[P4] Agent 即将请求模型`——证明**不重新执行工具、不额外请求模型**。

**结论**：通过。显示 `Last tool: read`、`Status: ok`、文件路径与结果文本，满足 #3 全部验收点。

**用例 B：空会话边界**（对应 #4 验收点 1）

新会话（`new_session`）中直接 `/last-tool`：

```text
No tool call found in this session.
```

`disposition: "handled"`，无报错、无模型请求。**结论**：通过。

**用例 C：超长结果截断**（对应 #4 验收点 2）

生成 2000 字符文件，让 Pi `read` 后执行 `/last-tool`，结果末尾出现 `...(truncated)`（约 1200 字符处截断），界面未被刷屏。**结论**：通过。

**用例 D：已有功能回归**（对应 #4 验收点 3、#2 评审点）

同一会话中，执行 `/last-tool` 前后用 `get_session_stats`（`/session` 的数据来源）对比：

```text
BEFORE: userMessages=1, assistantMessages=3, toolCalls=2, toolResults=2, totalMessages=7, tokens.total=16810
AFTER : userMessages=1, assistantMessages=3, toolCalls=2, toolResults=2, totalMessages=7, tokens.total=16810
```

前后完全一致：`/last-tool` 不修改会话统计、不改变消息数量、不新增 token。普通提问与 `read` 工具调用在该会话中仍正常。**结论**：通过。

### 3.3 对三个验收条件的核对结论

| 验收条件 | 来源 | 核对结果 |
|---|---|---|
| 正常使用 | #1 / #3 | 通过：`Last tool: read`、参数、结果、`Status: ok`，无新模型请求 |
| 边界情况 | #1 / #4 | 通过：空会话友好提示；1200 字符截断标注 `...(truncated)` |
| 已有功能回归 | #1 / #4 | 通过：`/session` 统计数据前后不变，工具调用与提问正常 |

**总体验收结论：通过。** 建议需求 Issue #1 在小组完成 PR 合并与文档补齐后关闭。

## 4. 贡献证据与后续

- 本人贡献证据：本文件第 3 节的实测记录（输入、原始输出、结论），以及Issue #6 中的评审评论（线上提交受当前 token 权限限制，见文末说明）。
- 功能实现与需求文档：小组仓库 `main` 分支（`#1`、`.pi/extensions/last-tool.ts`、`docs/practice-06-requirements.md`）。
- 最后接线：`/last-tool` 的 prompt 响应必须是 `disposition: "handled"`；若某次运行返回 `started`，说明扩展未被项目信任加载，需用 `--approve` 或在交互界面信任项目后重试——这是评审时复现实验的关键前置条件。

> 说明：本次提供的 GitHub PAT 未授权 Issues 写权限，向小组仓库 #6 添加 assignee/评论、向课程仓库创建 Issue 均返回 403。上述线上操作已准备好内容，待补充 `issues:write` 权限后执行，或由本人手动提交。
