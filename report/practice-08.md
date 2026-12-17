# 实践课8：Pi Agent 小组功能验收与演示

- 小组：第 21 组，小组仓库 https://github.com/nai-lon-g/pi-hunnu-2026
- 需求 Issue：https://github.com/nai-lon-g/pi-hunnu-2026/issues/1
- 看板：小组 Organization 下的 Project Board（含 #1–#6 任务）
- 本人：代嘉恒（b1-ank），交叉评审人（任务 #6）
- 本文件为个人仓库同步记录；小组统一验收材料以课程作业仓库 Issue 为准

## 1. 固定版本

| 项 | 值 |
|---|---|
| 课程版基线提交 | `c3cc91632d0a1950fb122605b190233f2aa0006e` |
| 小组交付分支 | `main`（`.pi/extensions/last-tool.ts` 与 `docs/practice-06-requirements.md` 已合入） |
| 本人本地复验源码 | 小组 main 分支源码 zip 包，解压于 `E:\git\space\pi-hunnu-2026\pi-hunnu-2026-main` |
| 本机环境 | Windows；Node.js v22.23.1、npm 10.9.8；`npm install --ignore-scripts` + `npm run build:offline` 成功；本地 Pi 版本 `1.5.2` |
| 扩展加载方式 | 项目本地扩展 `.pi/extensions/last-tool.ts`；启动时用 `--approve` 信任项目本地文件（`--mode rpc --approve`） |

运行说明（供复验人按新检出目录操作）：

```powershell
cd <小组仓库检出目录>
npm install --ignore-scripts
npm run build            # 首次；有模型数据后可用 npm run build:offline
node .\packages\coding-agent\dist\cli.js --approve   # 交互模式；或加 --mode rpc 脚本驱动
# 在 Pi 中：先让工具产生一次调用（如 read handoff.txt），再输入 /last-tool
```

## 2. 三类用例验收记录（非主要实现者复跑）

复验人：代嘉恒（b1-ank)，非 `/last-tool` 主要实现者。用 RPC 模式记录结构化事件与终端日志，日志中已隐去凭据与私人会话信息。

### 用例 1：正常使用——原版 vs 小组版对比

| | 原版（基线行为） | 小组版（/last-tool） |
|---|---|---|
| 操作 | 让 Pi `read` 读取 `handoff.txt` 后，想回看这次工具调用 | 同样 read 之后输入 `/last-tool` |
| 实际结果 | 只能在聊天区向上滚动找工具卡片；`/session` 只显示 `Tools: N calls, M results`，拿不到最后一次的名称、参数与结果文本 | 直接显示：`Last tool: read`、`Status: ok`、`Arguments: {"path":"handoff.txt","offset":null,"limit":null}`、`Result: 待办：补充 README 的启动说明 / 启动命令：npm run demo -- --profile river-731` |
| 模型请求 | 若用"再读一次"的方式，会多一轮模型调用 | `/last-tool` 的 prompt 响应 `disposition: handled`，执行期间无新的 `[P4] Agent 即将请求模型`，即不请求模型 |

结论：需求 Issue #1 条件 1 通过。

### 用例 2：边界情况

| 场景 | 输入 | 小组版实际输出 | 与预期是否一致 |
|---|---|---|---|
| 空会话无工具调用 | 新会话直接输入 `/last-tool` | `No tool call found in this session.`（`disposition: handled`，不报错、不调用模型） | 一致 |
| 超长结果（>1200 字符） | 生成 2000 字符文件并用 `read` 读取，再 `/last-tool` | 结果正文在第 1200 字符处截断，末尾出现 `...(truncated)` | 一致 |

结论：需求 Issue #1 条件 2 通过。

### 用例 3：回归验证

| 操作 | 证据 | 结论 |
|---|---|---|
| 执行 `/last-tool` 前后对比 `get_session_stats`（`/session` 的数据来源） | 前：`userMessages=1, assistantMessages=3, toolCalls=2, toolResults=2, totalMessages=7, tokens.total=16810`；后：**完全相同** | `/last-tool` 不修改会话文件、不改变消息数与 token |
| 普通提问与 `read` 工具调用 | 用例 1 中提问正常收到模型回复、`read` 正常返回文件内容 | 扩展不拦截、不改变工具执行结果 |

结论：需求 Issue #1 条件 3 通过。

## 3. 验收结论

三条验收条件（正常使用、边界情况、相关已有功能回归）全部通过。`/last-tool` 达成需求 Issue #1 定义的目标：只读取当前分支最后一条 `toolResult`，显示工具名/参数/状态/结果摘要，不重新执行工具、不修改会话、不额外请求模型。

交付版本：小组 `main` 分支（基于基线 `c3cc91632d0a1950fb122605b190233f2aa0006e`）。建议将需求 Issue #1 标记 Done 并关闭，看板对应任务卡移入 Done。

## 4. 组员与贡献

| 组员 GitHub | 任务 | 贡献 |
|---|---|---|
| L-Y-LEARN | 需求设计（#1）、实现维护（#2） | 提出 `/last-tool` 需求、完成需求分析文档与初始实现 |
| panchangshou | 正常路径测试（#3） | 按需求文档复跑正常使用用例 |
| sakoto505 | 边界与回归测试（#4） | 空结果、超长截断、`/session` 回归 |
| kioren1 | 使用说明与演示（#5） | 编写文档、演示流程 |
| b1-ank（代嘉恒） | 交叉评审与验收记录（#6） | 独立复跑四类用例、核对三条验收条件、给出验收结论（本报告） |

## 5. 小组汇报要点（可选加分项）

1. 先展示原版痛点：`read` 之后想回看最后一次工具调用，只能上翻；`/session` 只有计数。
2. 用相同输入展示小组版：输入 `/last-tool`，显示 `Last tool: read`、参数、结果与 `Status: ok`。
3. 展示一条边界（空会话提示）与一条回归（`/session` 统计不变）。
4. 展示 Issue、PR、评审记录与看板状态。

> 说明：本次 GitHub PAT 未授权 Issues 写权限，小组 #6 的线上认领/评论与课程仓库实践 7/8 Issue 创建返回 403。相关内容已备好，待补充 `issues:write` 权限后执行或手动提交；小组仓库与课程仓库以线上最终状态为准。
