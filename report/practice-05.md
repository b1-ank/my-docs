# 实践 05｜Pi Agent 源码泛读与功能定位

> 任务：从真实的 Pi 操作回到源码，弄清楚功能入口、调用路径和适合修改的位置。
>
> **环境说明**：源码以 zip 包方式下载解压在本地 `E:\git\space\pi-hunnu-2026\pi-hunnu-2026-main`（网络原因 `git clone` 失败）；依赖安装与本地编译成功，图 1、图 2 已对照本地源码核对，箭头与注释均标注真实函数/语句名；运行验证结果见文末。

## A. 单轮交互与工具调用

在项目根目录创建 `handoff.txt`（两行：待办 + 完整启动命令，命令中的随机代号按本组生成），启动本地构建的 Pi，在新会话输入：

> 请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。

一次用户输入是一轮交互，其中可能发生多次模型调用。

## 图 1：单轮工具调用的代码级时序图

以实际读取 `handoff.txt` 的那一轮为例，五条生命线按职责划分：用户、交互与会话层、Agent 执行层、模型请求层、`read` 工具。

```mermaid
sequenceDiagram
    autonumber
    actor User as 用户
    participant IM as 交互与会话层<br/>modes/interactive/interactive-mode.ts<br/>core/agent-session.ts
    participant AG as Agent 执行层<br/>agent/src/agent.ts + agent-loop.ts
    participant AI as 模型请求层<br/>agent/src/stream-fn.ts + pi-ai 适配器
    participant RD as read 工具<br/>coding-agent/src/core/tools/read.ts
    participant FS as 本地文件系统

    User->>IM: 编辑器输入提问（onSubmit / setupEditorSubmitHandler）
    IM->>AG: session.prompt(userInput) → Agent.prompt() → runPromptMessages()
    AG->>AG: runAgentLoop() → runLoop() 循环开始
    rect rgb(235, 244, 255)
        note over AG,AI: 第 1 轮模型调用
        AG->>AI: streamAssistantResponse() → streamFunction(model, llmContext)<br/>llmContext = convertToLlm(context.messages)
        AI-->>AG: 流式返回 assistant 消息（含 toolCall: read）
        AG->>IM: message_start / message_update / message_end 事件
    end
    AG->>AG: executeToolCalls() → prepareToolCall()（参数校验/钩子）
    AG->>RD: executePreparedToolCall() → tool.execute()
    RD->>FS: resolveReadPathAsync() + access() 校验<br/>selectLinesFromStream(createReadStream)<br/>（文本文件默认流式读取，仅保留展示行；<br/>无 createReadStream 或特殊范围时回退<br/>selectLinesFromBuffer(readFile)）
    FS-->>RD: handoff.txt 行内容
    RD-->>AG: ToolResultMessage（文件内容文本 + 截断提示）
    AG->>AG: runLoop()：currentContext.messages.push(result)<br/>（工具结果写入上下文，newMessages.push(result)）
    rect rgb(235, 255, 240)
        note over AG,AI: 第 2 轮模型调用
        AG->>AI: streamAssistantResponse()：再次 streamFunction(model, llmContext)<br/>本次 llmContext 多带了上一轮的 toolResult 消息
        AI-->>AG: 流式返回 assistant 消息（纯文本回答，无 toolCall）
    end
    AG->>IM: message_end 事件（最终回复）
    IM->>IM: subscribeToAgent 事件处理：message_update 交给<br/>streamingComponent（AssistantMessageComponent），<br/>message_end 固化到 chatContainer 显示
    IM-->>User: 渲染最终回复（待办 + 启动命令）
```

要点说明（均已在源码核对）：

- **输入入口**：`interactive-mode.ts` 的编辑器 `onSubmit`（由 `setupEditorSubmitHandler()` 设置；启动期临时指向 `handleStartupSubmit`，扩展绑定完成后接管）。交互层不直接调用 `Agent.prompt`，而是经 `AgentSession`（`this.session.prompt(...)`）委托，再进入 `agent.ts` 的 `Agent.prompt()` → `runPromptMessages()` → `runAgentLoop()`。
- **模型与文件边界**：模型请求层为 `streamFunction`（默认来自 `stream-fn.ts` 的 `getDefaultStreamFn()`），由 `pi-ai` 适配器向远程模型服务发起流式请求；文件系统调用全部在 `read` 工具之下——本地文本文件**默认走流式读取**（`fs.open` + `handle.createReadStream`，按打开时 size 确定终点、增量解码、只保留展示行），仅当无自定义 `createReadStream`（如 SSH 远端）或范围语义特殊（如负数 limit）时回退 `selectLinesFromBuffer`（`readFile` 一次读入）。
- **工具结果回填**：`runLoop()` 中工具结果通过 `currentContext.messages.push(result)` 进入上下文，随后进入下一轮 `streamAssistantResponse`——这正是实践课 4 两行 `[P4]` 日志覆盖的两个位置。
- **显示回复**：`interactive-mode.ts` 订阅 Agent 事件（`subscribeToAgent()`，在 `rebindCurrentSession()` 中绑定），`message_update` 分支更新 `streamingComponent`，`message_end` 分支把最终 `AssistantMessageComponent` 固化进 `chatContainer` 呈现给用户。

## B. 恢复上次会话，继续写 README

A 阶段 Pi 已读到启动命令。退出 Pi 后分别用两种方式重新启动并输入相同指令："接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。"

1. **恢复原会话**：加 `-c`（`--continue`）重新启动，确认终端能看到 A 阶段聊天记录。
2. **新建会话**：`/new` 开始新会话，输入完全相同的话。
3. 记录两次答案与是否调用工具：恢复后的回答若包含 A 的完整命令且未重新读文件，即为使用了已恢复的会话历史的证据。

## 图 2：恢复旧会话和新建会话的对照图

两条分支都从"A 阶段已经结束，Pi 已经读到并回答了启动命令"开始。

```mermaid
flowchart TB
    START(["A 阶段结束：Pi 已读取并回答 handoff.txt 中的启动命令<br/>（会话条目已写入 JSONL 会话文件）"])

    START --> EXIT["用户退出 Pi"]

    EXIT --> LEFT
    EXIT --> RIGHT

    subgraph LEFT ["左分支：恢复旧会话（-c）"]
        L1["pi -c 重新启动<br/>→ SessionManager.continueRecent(cwd)"]
        L2["findMostRecentSession()：按 mtime 在会话目录<br/>找到最近的 .jsonl 文件（并校验 cwd 匹配）"]
        L3["_setSessionFile() → loadEntriesFromFile()<br/>流式逐行解析 JSONL 条目，_loadEntries() 载入<br/>_buildIndex() 重建 byId 索引，leafId 指向最后条目"]
        L4["renderCurrentSessionState()：恢复出的历史消息<br/>渲染到 TUI（终端可见 A 阶段聊天记录）"]
        L5["用户输入：请起草 README 的启动说明……"]
        L6["Agent.prompt() → runAgentLoop()<br/>convertToLlm(context.messages)：上下文包含<br/>恢复出的全部历史消息（含 A 阶段的 toolResult）"]
        L7["模型基于历史上下文直接起草启动说明<br/>（不再调用 read 工具）"]
        L1 --> L2 --> L3 --> L4 --> L5 --> L6 --> L7
    end

    subgraph RIGHT ["右分支：新建会话（/new）"]
        R1["用户输入 /new → newSession()<br/>sessionId = createSessionId()（uuidv7）<br/>fileEntries = [header]，leafId = null"]
        R2["新会话初始不落盘：<br/>_hasConversation() 为假则不创建文件<br/>（惰性落盘，首条 user 消息才写入）"]
        R3["用户输入完全相同的提问"]
        R4["Agent.prompt() → runAgentLoop()<br/>convertToLlm(context.messages)：上下文只有<br/>system 消息 + 本次提问，聊天历史为空"]
        R5["模型缺少 A 阶段信息：<br/>要么回答无法得知命令，要么调用 read 工具<br/>重新读取 handoff.txt"]
        R1 --> R2 --> R3 --> R4 --> R5
    end

    L7 --> OUT(["结论：-c 恢复的会话把 A 阶段历史消息<br/>与本次提问一起发给模型；<br/>/new 新会话只发送本次提问"])
    R5 --> OUT
```

要点说明（已核对 `session-manager.ts` 与 `agent.ts` 源码）：

- **恢复路径**：`SessionManager.continueRecent()` 按 mtime 找最近会话文件 → `_setSessionFile()` → `loadEntriesFromFile()` 流式解析 JSONL → `_loadEntries()` + `_buildIndex()` 重建索引。恢复出的消息进入 Agent 的 `messages`，下一轮请求时由 `convertToLlm` 一并提交给模型——所以模型"知道"完整启动命令。
- **新建路径**：`/new` 走 `newSession()`，聊天历史为空（且初始不落盘）；同样的提问发给模型时缺少 A 阶段上下文，模型只能重新调 `read` 工具或如实回答不知道。
- **两种分支发给模型的消息差异**：左分支 = 恢复的历史消息（user/assistant/toolResult…）+ 本次提问；右分支 = system 消息 + 本次提问。

## 作业提交

- 本报告对应文件：`report/practice-05.md`（含图 1、图 2 的 Mermaid 可编辑图源）。
- 课程作业仓库 Issue 标题：`实践课5：Pi Agent工具调用与会话恢复 [姓名拼音]`，正文附本报告链接。

## 运行验证结果（实测）

在仓库根目录创建 `handoff.txt`：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile river-731
```

本次用 `-p`（`--print`）非交互模式执行，便于完整捕获终端日志。

### A 阶段：单轮工具调用

命令与输出（日志顺序）：

```text
$ node .\packages\coding-agent\dist\cli.js -p "请用 read 工具读取当前目录的 handoff.txt，原样告诉我待办和启动命令。"
[P4] Agent 即将请求模型
[P4] 工具结果已加入上下文
[P4] Agent 即将请求模型
待办：补充 README 的启动说明

启动命令：`npm run demo -- --profile river-731`
```

与图 1 一致：第 1 轮请求后模型发起 `read` 工具调用，工具结果回填上下文后进入第 2 轮请求，模型据此返回交接单原文。

### B1：恢复旧会话（-c）

```text
$ node .\packages\coding-agent\dist\cli.js -p -c "接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。"
[P4] Agent 即将请求模型
README 启动说明草稿：

## 启动

npm run demo -- --profile river-731
```

**观察**：仅 1 次模型调用、0 次工具调用，回答包含 A 阶段的完整命令 `river-731`，并明确说明"以上仅依据本次会话已有的交接单信息起草"。证据支持：Pi 从保存的会话文件中恢复了 A 阶段历史消息，并把它与本次提问一起发给模型。

### B2：新建会话（--session-id 指定全新 ID，等价于 /new）

```text
$ node .\packages\coding-agent\dist\cli.js -p --session-id new-session-P5-20261215 "<完全相同的提问>"
Warning: No project session found with id 'new-session-P5-20261215'; creating a new session with that id.
[P4] Agent 即将请求模型
这次会话里没有交接单的内容，也没有任何启动命令的信息。我无法起草这条 README 说明。
```

**观察**：仅 1 次模型调用、0 次工具调用，回答明确缺少 A 阶段信息。与图 2 右分支一致：新会话的聊天历史为空，模型只收到本次提问。

### 对照结论

| 情况 | 模型调用轮数 | 是否调用工具 | 是否包含 A 阶段命令 |
|---|---|---|---|
| `-c` 恢复旧会话 | 1 | 否 | 是（`river-731`） |
| 新建会话 | 1 | 否 | 否（明确回答无法得知） |

两次实验与图 2 的两条分支、图 1 的模型请求路径均一致；`-c` 分支把恢复的历史消息与本次提问一起发给模型，新会话分支只发送本次提问。
