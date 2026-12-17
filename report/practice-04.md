# 实践课4：Pi Agent 模型调用与运行流程

> 作业任务：在实践课 3 已构建的 Pi 项目中，给 Agent 循环加两行日志并重新编译，通过对比直接问答和读取文件，观察 Pi 什么时候请求模型，以及工具结果如何进入下一轮对话。
>
> **环境说明**：源码以 zip 包方式下载解压到本地 `E:\git\space\pi-hunnu-2026\pi-hunnu-2026-main`（网络原因 `git clone` 失败）；Node.js v22.23.1、npm 10.9.8。依赖安装（`npm install --ignore-scripts`）与本地编译均成功，编译产物版本 `1.5.2`。

## 1. 源码修改

两处修改都在 `packages/agent/src/agent-loop.ts`。本次本地源码与作业文档给出的行号完全一致（第 412 行、第 284 行），按语句搜索定位后插入。

### 1.1 插入点一：模型调用前（第 412 行）

该语句位于 `streamAssistantResponse()` 函数内。此函数是 Agent 循环中"把上下文交给模型"的边界：它先执行 `convertToLlm`（`AgentMessage[]` → `Message[]`），再调用 `streamFunction` 发起流式请求：

```ts
console.error("[P4] Agent 即将请求模型"); // 新增
const response = await streamFunction(config.model, llmContext, {
  ...config,
  apiKey: resolvedApiKey,
  identity: mergeClientIdentity(DEFAULT_AGENT_IDENTITY, config.identity),
  signal,
});
```

每次执行到这里，Agent 都准备把当前上下文交给模型调用函数，即**一轮模型请求开始的位置**。

### 1.2 插入点二：工具结果加入上下文后（第 284 行）

该语句位于 `runLoop()` 主循环内、工具执行之后的回填段：

```ts
for (const result of toolResults) {
  currentContext.messages.push(result);
  console.error("[P4] 工具结果已加入上下文"); // 新增
  newMessages.push(result);
}
```

日志写在 `for` 循环内，每写入一条工具结果就打印一次。执行到这里说明模型刚才发出了工具调用、工具已执行完毕、结果即将作为下一轮请求的上下文一部分。

### 1.3 差异（diff）汇总

```diff
--- a/packages/agent/src/agent-loop.ts
+++ b/packages/agent/src/agent-loop.ts
@@ streamAssistantResponse() 内，streamFunction 调用前（本地第 413 行）
+    console.error("[P4] Agent 即将请求模型");
     const response = await streamFunction(config.model, llmContext, {

@@ runLoop() 内，工具结果回填 for 循环（本地第 285 行）
     for (const result of toolResults) {
       currentContext.messages.push(result);
+      console.error("[P4] 工具结果已加入上下文");
       newMessages.push(result);
     }
```

重新编译确认日志已进入 `packages/agent/dist/agent-loop.js`（第 175、277 行）：

```text
175  console.error("[P4] 工具结果已加入上下文");
277  console.error("[P4] Agent 即将请求模型");
```

## 2. 运行证据

| 项 | 截图编号 | 内容 | 状态 |
|---|---|---|---|
| 源码修改 | S1/S2 | `agent-loop.ts` 中两处插入位置（第 412 行前、第 284 行后） | 已在编辑器核对；截图待提交 |
| 重新编译 | S3a/S3b | `npm run build` 首次成功（EXITCODE=0）；第二次因模型目录联网生成失败，改用 `npm run build:offline` 成功（EXITCODE=0） | 已执行；截图待提交 |
| 启动 | S4 | `node .\packages\coding-agent\dist\cli.js --help` 与 `--version`（输出 `1.5.2`）正常 | 已执行；截图待提交 |
| 会话 A | S5 | 直接问答的指令、回复与 `[P4]` 日志 | 已执行（见第 3 节）；截图待提交 |
| 会话 B | S6a/S6b | `read` 工具读取 `practice4.txt` 的记录、实验代号回复与两类 `[P4]` 日志 | 已执行（见第 3 节）；截图待提交 |

实际执行的命令序列：

```powershell
cd E:\git\space\pi-hunnu-2026\pi-hunnu-2026-main
npm install --ignore-scripts
npm run build
npm run build:offline          # 后续重编译（复用首次生成的模型目录数据）
Set-Content -Path .\practice4.txt -Value "P4-EXP-20261215-a7c3"
node .\packages\coding-agent\dist\cli.js -p "请直接用一句话解释什么是 Git 分支。"
node .\packages\coding-agent\dist\cli.js -p "请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。"
```

> 本次使用 `-p`（`--print`）非交互模式运行会话，便于在终端中完整捕获 `[P4]` 日志；交互式 TUI 中两行日志同样会写到终端（可能与界面混在一起）。

## 3. 运行流程：两次会话对比（实测结果）

在仓库根目录创建 `practice4.txt`，内容为一行实验代号 `P4-EXP-20261215-a7c3`，使用同一模型在两个新会话中分别输入：

| 会话 | 输入给 Pi 的指令 | 是否调用工具 | 实际 `[P4]` 日志顺序 | 模型调用轮数 |
|---|---|---|---|---|
| A：直接问答 | 请直接用一句话解释什么是 Git 分支。 | 否 | `[P4] Agent 即将请求模型` | 1 |
| B：读取文件 | 请用 read 工具读取当前目录的 practice4.txt，并告诉我文件中的实验代号。 | 是（`read`） | `[P4] Agent 即将请求模型` → `[P4] 工具结果已加入上下文` → `[P4] Agent 即将请求模型` | 2 |

实测终端记录（会话 B）：

```text
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
文件中的实验代号是：`P4-EXP-20261215-a7c3`
```

会话 A 回复：

> Git 分支是一条独立的开发线，让你在同一个仓库里并行修改代码而不影响其他分支，最后可以再合并回去。

**解读**：

- **谁实际读了文件？** 是 Pi 进程内的 `read` 工具（`packages/coding-agent/src/core/tools/read.ts`）在本地文件系统上读取的，模型本身无法访问本地文件——模型只是发起"调用 read 工具"的请求。会话 B 中 `read` 读取 `practice4.txt` 后，`currentContext.messages.push(result)` 把文件内容写入上下文，触发第二条日志。
- **下一轮模型请求多带了什么？** 多带了这条 `toolResult` 消息（`read` 工具返回的文件内容文本）。第二轮请求时，`streamAssistantResponse` 中的 `convertToLlm` 会把上下文里的 `toolResult` 消息一并转换并提交给模型，模型据此回答实验代号。
- **实测与源码推演一致**：会话 A 无工具调用，只有 1 次模型请求；会话 B 有一次工具调用，日志呈现"请求 → 工具结果回填 → 再请求"的完整循环，共 2 轮模型调用。

## 4. 组件简图

```mermaid
flowchart LR
    UI["coding-agent<br/>(interactive-mode / TUI)"] --> AG["agent<br/>(Agent.prompt + agent-loop)"]
    AG -- "streamFunction(model, llmContext)" --> AI["ai<br/>(pi-ai 适配器)"]
    AI -- "HTTP 流式请求" --> REMOTE["远程模型服务"]
    AG -- "executeToolCalls → tool.execute" --> TOOL["read 工具 (core/tools/read.ts)"]
    TOOL -- "createReadStream / readFile" --> FS["本地文件系统"]
```

方向为"使用方 → 被依赖方"：交互层 `coding-agent` 依赖 `agent` 包的循环与工具执行框架，`agent` 通过 `ai` 包的适配器访问远程模型服务；`read` 等工具由 `coding-agent` 注册、经 `agent-loop` 调度后操作本地文件系统。

## 参考

- 作业文档：`assignments/practice/04-Pi-Agent-run.md`
- 在线源码：https://github.com/hunnuOpenSourceSoftware2026/pi-hunnu-2026/blob/main/packages/agent/src/agent-loop.ts
- 课程作业仓库 Issue 标题：`实践课4：Pi Agent模型调用与运行流程 [姓名拼音]`
