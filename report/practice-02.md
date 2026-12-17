# 实践课2：组织建仓与源码分析

- 本人：代嘉恒（b1-ank）
- 小组：第 21 组，小组组织仓库 `nai-lon-g`
- 小组仓库：https://github.com/nai-lon-g/pi-hunnu-2026
- 基线提交：`c3cc91632d0a1950fb122605b190233f2aa0006e`
- 说明：本次源码以下载 zip 包方式获取（网络原因 `git clone` 失败），解压于 `E:\git\space\pi-hunnu-2026\pi-hunnu-2026-main`，目录结构与小组仓库 main 分支一致。原始 clone 地址（Issue 中以文本贴出）：`https://github.com/nai-lon-g/pi-hunnu-2026.git`

## 1. 源码获取与版本确认

```powershell
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

小组仓库 origin 指向 `nai-lon-g/pi-hunnu-2026`（非教师组织），默认分支 `main`，基线提交 `c3cc91632d0a1950fb122605b190233f2aa0006e`。

**S1 截图**：当前目录、远端地址、分支与提交编号（本地解压目录无 `.git`，以小组仓库远端页面与 zip 来源截图替代说明）。

## 2. 模块分析表

依据各包 `package.json` 的 `scripts.build` 与 `dependencies`（内部 `@earendil-works/*` 依赖），逐个核对如下：

| 子文件夹 | 代码主要实现什么功能 | 本模块 build 执行什么、生成什么 | 直接依赖哪些内部模块 | 依据文件或代码位置 |
|---|---|---|---|---|
| `telemetry` | 厂商中立的遥测契约、参考适配器、一致性测试与类型化 schema | `tsc -p tsconfig.build.json` → 编译出 `dist/` 的 JS + `.d.ts` | 无 | `packages/telemetry/package.json` |
| `schema` | 共享的数据结构与类型定义 | `tsc` 编译 → `dist/` | 无 | `packages/schema/package.json` |
| `chord` | 跨进程对象运行时（contract/document/store/link + 插件热重载 + HTTP/worker/web/终端客户端） | `tsc` 编译 → `dist/` | `pi-schema`, `pi-telemetry` | `packages/chord/package.json` |
| `tui` | 终端 UI 库，差分渲染 | `tsc` 编译 → `dist/` | 无 | `packages/tui/package.json` |
| `codemode` | 代码模式相关运行时/工具 | `tsc` 编译 → `dist/` | 无 | `packages/codemode/package.json` |
| `mcp` | MCP（Model Context Protocol）服务端/客户端支持 | `tsc` 编译 → `dist/` | 无 | `packages/mcp/package.json` |
| `ai` | 统一多Provider LLM API（OpenAI/Anthropic/Google 等） | `npm run generate-models && npm run build:offline` → 先生成模型目录数据，再 `tsc` 编译 + 拷贝 `dist/providers` 数据 | `pi-schema`, `pi-telemetry` | `packages/ai/package.json` |
| `durable` | 持久化会话、任务、文档运行时 | `tsc` 编译 → `dist/` | `chord`, `pi-ai`, `pi-codemode`, `pi-schema`, `pi-telemetry` | `packages/durable/package.json` |
| `env` | 环境/运行时配置管理 | `tsc` 编译 → `dist/` | `chord`, `pi-durable` | `packages/env/package.json` |
| `agent` | Agent 运行时：工具调用与状态管理、agent-loop | `tsc` 编译 → `dist/` | `pi-ai`, `pi-schema` | `packages/agent/package.json` |
| `coding-agent` | 交互式编码代理 CLI（TUI/斜杠命令/扩展） | `npm run build:unbundled && node scripts/build-coding-agent-bundle.mjs` → 先编译 unbundled，再打包成 `dist/bundle`（84 文件，9.4 MiB） | `pi-agent-core`, `pi-ai`, `pi-codemode`, `pi-mcp`, `pi-tui` | `packages/coding-agent/package.json` |

## 3. 模块层级与依赖关系图

箭头方向统一为"使用方 → 被依赖方"（实线=直接运行时依赖）：

```mermaid
flowchart TB
    CA["coding-agent<br/>(CLI/TUI/扩展)"] --> AG["agent<br/>(Agent 循环)"]
    CA --> AI["ai<br/>(多 Provider LLM)"]
    CA --> CM["codemode"]
    CA --> MCP["mcp"]
    CA --> TUI["tui"]
    AG --> AI
    AG --> SCHEMA["schema"]
    AI --> SCHEMA
    AI --> TELE["telemetry"]
    DU["durable"] --> CHORD["chord"]
    DU --> AI
    DU --> CM
    DU --> SCHEMA
    DU --> TELE
    ENV["env"] --> CHORD
    ENV --> DU
    CHORD --> SCHEMA
    CHORD --> TELE
```

层级划分依据（由依赖的单向性推出，无环）：

- **基础层**：`telemetry`、`schema`（无内部依赖，被上层引用）
- **能力层**：`chord`（对象运行时）、`ai`（模型接入）、`tui`、`codemode`、`mcp`
- **状态层**：`durable`（会话/任务持久化，依赖 chord+ai+...）、`env`（依赖 chord+durable）
- **编排层**：`agent`（依赖 ai+schema，实现工具调用循环）
- **应用层**：`coding-agent`（CLI，聚合 agent/ai/codemode/mcp/tui）

## 4. 问题回答

1. **根目录与子模块中的 `npm run build` 分别读取什么配置、执行什么工作？**
   - 根目录：读取根 `package.json` 的 `scripts.build`，其内容是 `cd packages/telemetry && npm run build && cd ../schema && ...` 的串联命令，`&&` 表示前一步成功后才继续下一步，依次进入 11 个子包各自执行 `npm run build`。
   - 子模块：读取各自 `package.json` 的 `scripts.build`。多数包是 `tsc -p tsconfig.build.json`（TypeScript 编译到 `dist/`）；`ai` 额外先 `generate-models` 生成模型目录数据；`coding-agent` 先编译 unbundled 再用脚本打包成 `dist/bundle`。`npm run build` 具体做什么由项目配置决定，不是 npm 对所有项目都一样。

2. **构建顺序和模块依赖有什么关系？相邻构建的模块是否一定互相依赖？**
   - 根脚本顺序大致按依赖层级由底到高排列，保证被依赖方先构建（如 `schema`/`telemetry` 在 `ai`/`chord` 之前，`agent` 在 `coding-agent` 之前）。但相邻的两个包不一定直接依赖：例如 `tui`、`codemode`、`mcp` 彼此之间没有内部依赖，只是同属"能力层"被依次构建；顺序是"层级顺序"而非严格拓扑排序。真正决定依赖关系的是各包 `dependencies` 中的 `@earendil-works/*` 声明。

3. **选择一条涉及至少三个模块的依赖路径，说明分工。**
   - 路径：`coding-agent → agent → ai → schema`。
   - `coding-agent` 提供交互界面与斜杠命令，把用户输入交给 `agent`；`agent` 实现 Agent 循环（上下文装配、工具调用、`streamFunction` 请求模型），它依赖 `ai` 提供的统一多 Provider 流式 API；`ai` 把 `AgentMessage[]` 转为 LLM 消息并发起请求，同时依赖 `schema` 中的共享类型定义。三者分工清晰：应用层负责交互、编排层负责循环与工具、能力层负责模型接入，基础层提供共享契约。

## 5. 本人贡献

作为第 21 组成员，负责核对 `telemetry`、`schema`、`chord`、`tui`、`codemode`、`mcp` 等基础/能力层包的 `package.json` build 脚本与内部依赖，整理为模块分析表；参与绘制依赖关系图，并核对层级划分依据。实践 06 起由本人继续参与需求评审（见 practice-06/07/08）。

## 提交

课程作业仓库 Issue：`实践课2：组织建仓与源码分析 [DaiJiaheng]`，正文附本报告链接与小组代码仓库链接。
