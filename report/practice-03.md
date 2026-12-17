# 实践课3：Pi Agent 源码获取、依赖安装与本地编译

- 本人：代嘉恒（b1-ank）
- 源码目录：`E:\git\space\pi-hunnu-2026\pi-hunnu-2026-main`（zip 解压；网络原因 `git clone` 失败）
- 小组仓库：https://github.com/nai-lon-g/pi-hunnu-2026 ，基线提交 `c3cc91632d0a1950fb122605b190233f2aa0006e`
- 本机环境：Windows，Node.js **v22.23.1**、npm 10.9.8、Git 2.55.0

## 1. 实验准备：检查开发工具

```powershell
node --version   # v22.23.1
npm --version    # 10.9.8
git --version    # 2.55.0.windows.2
```

根 `package.json` 的 `engines.node` 为 `>=22.19.0`，本机 v22.23.1 满足。文档建议 Node 24 LTS 以规避个别依赖的 `EBADENGINE` 警告，本机沿用 22.23.1（满足根项目声明）。

**S1 截图**：三个版本命令的输出。

## 2. 源码获取

源码以 zip 包下载解压（见实践2），目录含根 `package.json`、`packages/` 12 个子包、`pi-test.bat`/`pi-test.ps1` 等。

```powershell
Get-Location
git remote -v          # origin = nai-lon-g/pi-hunnu-2026.git（小组仓库）
git branch --show-current
git rev-parse HEAD     # c3cc91632d0a1950fb122605b190233f2aa0006e
git status --short
```

**S2 截图**：当前目录、远端地址、分支与提交编号。

## 3. 阅读配置，确认安装与编译依据

| 文件 | 观察内容 |
|---|---|
| `README.md` | Development 中的开发命令：`npm install --ignore-scripts`、`npm run build`、`npm run build:offline`、`./pi-test.sh` 等 |
| `package.json` | `engines.node >=22.19.0`；`workspaces` 含 `packages/*`、`apps/*`；`scripts.build` 串联 11 个子包；`devDependencies` 含 typescript 7.0.2、esbuild 0.28.2 等 |
| `package-lock.json` | 锁定依赖版本与依赖关系 |
| `packages/` | 同一仓库中的 12 个子包 |
| `packages/coding-agent/package.json` | CLI 包 build 脚本 `build:unbundled` + bundle；`bin` 指向 `pi` 入口 |

根 `scripts.build`：

```json
"build": "cd packages/telemetry && npm run build && cd ../schema && npm run build && ... && cd ../coding-agent && npm run build"
```

**S3 截图**：`engines.node` 与 `scripts.build` 定义（可分两张）。

## 4. 安装项目依赖

```powershell
npm install --ignore-scripts
```

实际输出：安装 335 个包，退出码 0。出现的提示：

- `EBADENGINE`：`@p3/app@0.0.1` 要求 `node >=24.4.0`，当前 v22.23.1 —— 警告，不导致失败；
- `deprecated`：`prebuild-install@7.1.3`、`node-domexception@1.0.0` 弃用提示；
- `--ignore-scripts` 跳过 `postinstall`/`prepare` 等生命周期脚本，不影响后续主动 `npm run build`。

命令无 `-g`，安装的是当前项目依赖（本地 `node_modules` 与 workspace 链接），不会把修改版装成全局 `pi`。

**S4 截图**：安装结束输出，区分警告与错误（本次有警告但无错误）。

## 5. 本地编译与构建产物验证

首次构建（需联网获取模型目录数据，非大模型权重）：

```powershell
npm run build
# 退出码 0；日志显示依次进入各子包，ai 包执行 generate-models，
# 最后 "Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)"
```

验证产物：

```powershell
Test-Path .\packages\coding-agent\dist\bundle\cli.js   # True
Test-Path .\packages\coding-agent\dist\cli.js          # True
node .\packages\coding-agent\dist\bundle\cli.js --version   # 1.5.2
node .\packages\coding-agent\dist\cli.js --version          # 1.5.2
.\pi-test.bat --version                                     # 1.5.2
```

后续重新构建（模型目录数据已生成时，复用本地数据，不联网）：

```powershell
npm run build:offline
```

> 本次第二次全量 `npm run build` 因联网生成模型目录失败，改用 `npm run build:offline` 成功（退出码 0）——这正是 `build:offline` 的用途：首次构建并生成数据之后，复用已有数据重新编译；它不替代首次数据初始化。

**S5 截图**：构建结束输出、退出码 0、入口文件存在（`True`）、上述本地路径运行得到的版本号 `1.5.2`。

## 6. 启动本地源码版本并完成一次会话

```powershell
.\pi-test.bat --version   # 1.5.2（脚本含 test 字样，但它是运行本地源码的入口，不是测试套件）
.\pi-test.bat             # 启动交互界面
```

本地源码版与已安装的 Pi 共用 `~/.pi/agent` 配置；第一次实践课已登录且凭据有效时通常无需再次 `/login`（复用用户配置≠运行了全局版本）。发送简单问题确认收到模型回复：

> 请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。

非交互验证（本次实际执行，便于留痕）：

```powershell
node .\packages\coding-agent\dist\cli.js -p "请直接用一句话解释什么是 Git 分支。"
# 输出：Git 分支是一条独立的开发线，让你在同一个仓库里并行修改代码而不影响其他分支，最后可以再合并回去。
```

**S6 截图**：`.\pi-test.bat` 启动命令或终端上下文、Pi 界面、提示词与模型回复（隐去 API Key、`auth.json`、回调地址）。

## 7. 问题与解决

| 现象 | 原因 | 解决 |
|---|---|---|
| `git clone` 连接 github.com 失败（`Failed to connect to port 443`） | 网络波动 | 改用下载 zip 包解压获取源码 |
| 安装出现 `@p3/app` 的 `EBADENGINE` | 依赖要求 Node ≥24.4.0，本机 22.23.1 | 属警告，不影响安装与构建；按文档建议可切 Node 24 LTS，本次沿用 22 并在报告中记录 |
| 第二次 `npm run build` 在 `packages/ai generate-models` 失败 | 需联网刷新模型目录，网络不通 | 首次已生成模型数据，改用 `npm run build:offline` 成功 |

## 说明

如何确保运行的是本地源码：用 `.\pi-test.bat`/`node .\packages\coding-agent\dist\cli.js` 显式指向本地路径，而不是全局 `pi`。源码入口（`pi-test` → `pi-test.ps1` → Node 加载 `src/cli.ts`）适合开发调试、改代码即时验证；`dist/bundle/cli.js` 是打包后的单入口，适合分发与脱离源码运行。

## 提交

课程作业仓库 Issue：`实践课3：Pi Agent源码安装与编译 [DaiJiaheng]`，正文附本报告链接。
