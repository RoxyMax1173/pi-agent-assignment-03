# 实践课 3：Pi Agent 源码安装与编译

- 姓名：马轩
- 班级：软件一班
- 学号：202430224041
- 小组组织：RoxyOS-i
- 小组仓库：https://github.com/RoxyOS-i/pi-hunnu-2026
- 实验日期：2026-11-26

## 一、实验环境

在仓库根目录执行：

```powershell
node --version
npm --version
git --version
```

实际结果：

```text
Node.js  v24.18.0
npm      11.16.0
Git      2.45.1.windows.1
```

根项目 `package.json` 的 `engines.node` 要求：

```json
"node": ">=22.19.0"
```

当前 Node.js 24.18.0 满足要求。

![S1 环境版本](images/S1-env.png)

## 二、源码位置与版本

源码目录：

```text
E:\Pi-Agent\pi-hunnu-2026
```

使用小组组织 fork 克隆：

```powershell
git clone --depth 1 --branch main https://github.com/RoxyOS-i/pi-hunnu-2026.git
```

检查源码来源和版本：

```powershell
Get-Location
git remote -v
git branch --show-current
git rev-parse HEAD
git status --short
```

实际结果：

```text
Path:   E:\Pi-Agent\pi-hunnu-2026
origin: https://github.com/RoxyOS-i/pi-hunnu-2026.git
branch: main
commit: c3cc91632d0a1950fb122605b190233f2aa0006e
status: 工作区干净
```

![S2 源码目录、远端、分支、提交号](images/S2-clone.png)


## 三、阅读配置：安装和编译的依据

### 1. `engines`

根 `package.json`：

```json
"engines": {
  "node": ">=22.19.0"
}
```

### 2. `workspaces`

```json
"workspaces": [
  "packages/*",
  "apps/*",
  "packages/chord/test/examples/61-tutorial",
  "packages/coding-agent/examples/extensions/with-deps",
  "packages/coding-agent/examples/extensions/custom-provider-anthropic",
  "packages/coding-agent/examples/extensions/gondolin"
]
```

说明这是 npm workspaces 管理的 monorepo，依赖应从根目录统一安装。

### 3. `scripts.build`

根 `package.json` 的 `build` 不是一条 `tsc`，而是按顺序进入各子包：

```text
telemetry → schema → chord → tui → codemode → mcp
→ ai → durable → env → agent → coding-agent
```

每个子包再读取自己的 `package.json` 和 `tsconfig.build.json`，把 `src/` 编译到 `dist/`。`&&` 表示前一步成功后才执行下一步。

![S3 engines、workspaces 和 scripts.build](images/S3-config.png)

因此：

- Node.js 版本要求来自根 `package.json` 的 `engines`；
- `npm run build` 的命令来自根 `package.json` 的 `scripts.build`；
- 具体编译工作由各子包的 build 脚本和 `tsconfig.build.json` 决定。

## 四、安装依赖

在仓库根目录执行：

```powershell
npm install --ignore-scripts
```

实际结果：

```text
added 333 packages, and audited 356 packages in 47s
57 packages are looking for funding
found 0 vulnerabilities
EXIT=0
```

命令作用说明：

- 从根目录安装，读取根 `package.json` 和 `package-lock.json`，按锁文件解析版本；
- 依赖安装到仓库根目录的 `node_modules`，并为 `packages/*`、`apps/*` 等 workspace 建立本地链接；
- `--ignore-scripts` 跳过安装阶段自动执行的 `postinstall`、`prepare` 等生命周期脚本，不影响后续手动执行 `npm run build`；
- 没有使用 `-g`，所以不会把当前源码安装成全局 `pi` 命令；
- `deprecated`、`EBADENGINE`、`vulnerabilities` 是警告或审计信息，不等于安装命令失败；本次最终 `EXIT=0`。

截图中复跑时额外使用了 `--no-audit --no-fund`，用于跳过 npm 审计和 funding 输出，避免等待网络；首次安装结果仍为上面的 333 个包、0 个漏洞。

![S4 依赖安装结束输出](images/S4-install.png)

## 五、本地编译与产物验证

### 1. 第一次 `npm run build` 遇到的问题

首次在根目录执行：

```powershell
npm run build
```

构建进入 `packages/ai` 后停在：

```text
Fetching models.dev catalog...
```

随后出现：

```text
TypeError: terminated
BodyTimeoutError: Body Timeout Error
npm error code 1
```

失败点是 `packages/ai` 的 `generate-models`，不是 TypeScript 编译。

![S5c 第一次构建停在模型目录请求](images/S5c-catalog-stall-v2.png)

### 2. 解决与重试

先检查模型数据，并执行离线构建，确认本地编译链本身可用：

```powershell
cd packages\ai
npm run check:model-data
```

输出：

```text
Generated model data is valid.
```

再回到根目录：

```powershell
npm run build:offline
```

该命令复用已有模型数据，构建成功。

网络恢复后，再次在根目录执行完整的 `npm run build`，这次模型目录和构建都成功：

```text
Fetching models.dev catalog...
Fetching models.dev decision models...
Fetching NVIDIA NIM models...
Fetching OpenRouter models...
Fetching Vercel AI Gateway models...
Fetching Radius models...
Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)
EXIT=0
```

### 3. 构建结果

最终完整构建结束：

```text
Built packages\coding-agent\dist\bundle (84 files, 9.4 MiB)
EXIT=0
```

检查入口：

```powershell
Test-Path .\packages\coding-agent\dist\bundle\cli.js
```

输出：

```text
True
```

运行编译产物：

```powershell
node .\packages\coding-agent\dist\bundle\cli.js --version
```

输出：

```text
1.5.2
```

![S5 构建结束和 bundle 产物](images/S5-build.png)

![S5b 入口存在、版本号和退出码](images/S5b-version.png)

### 4. `src` 和 `dist` 的区别

- `src/`：TypeScript 源码，开发时修改这里；
- `dist/`：`tsc`/打包脚本生成的 JavaScript、类型声明和 bundle；
- 直接修改 `dist/` 可能在下次构建时被覆盖；
- 运行 `cli.js` 验证的是构建产物，运行 `pi-test.bat` 验证的是本地源码入口。

## 六、启动本地源码版本

### 1. 本地源码入口版本

```powershell
.\pi-test.bat --version
```

输出：

```text
1.5.2
```

说明 `pi-test.bat` 能启动本地源码对应的 CLI。

### 2. 真实模型会话

在终端中配置 DeepSeek provider 的 API Key（Key 不写入报告），然后运行：

```powershell
.\pi-test.bat --provider deepseek --model deepseek-flash --print --no-tools "请用中文简要介绍湖南师范大学，200字以内。只回答问题，不修改文件。"
```

实际输出：

```text
湖南师范大学位于长沙，前身为1938年创立的国立师范学院，是国家“211工程”和“双一流”建设高校。学校以教师教育为特色，文理基础学科实力较强，现有多个校区，涵盖哲、经、法、教、文、史、理、工、医、管、艺等学科门类，是湖南省属重点综合性师范大学。

EXIT=0
```

![S6 本地源码入口和真实模型回复](images/S6-local-source-cn.png)

因此：

- `pi-test.bat` 启动的是本地源码对应的 CLI；
- 本次使用 DeepSeek 的 `deepseek-flash` 模型完成了一次中文问答（湖南师范大学介绍）；
- 模型回复内容和 `EXIT=0` 说明源码入口、provider 配置和模型调用都能正常工作。

### 3. 如何确保运行的是本地源码

- `.\pi-test.bat --version` 和 `.\pi-test.bat` 调用仓库里的 `.ps1`，由 Node.js 加载 `packages/coding-agent/src/cli.ts`；
- 直接输入 `pi` 可能启动第一次实践课安装的全局版本；
- `node .\packages\coding-agent\dist\bundle\cli.js` 运行的是本次构建产物；
- 日常开发用 `pi-test.bat`，验证发布 bundle 用 `dist/bundle/cli.js`。


## 七、当前完成情况

已完成：

- Node.js、npm、Git 版本检查；
- 小组 fork 源码下载；
- 根配置阅读；
- `npm install --ignore-scripts`；
- 模型数据校验；
- `npm run build:offline` 构建成功；
- 网络恢复后，完整的 `npm run build` 构建成功；
- `dist/bundle/cli.js` 存在且版本为 1.5.2；
- `pi-test.bat --version` 本地源码入口验证；
- 使用 DeepSeek `deepseek-flash` 完成一次真实模型问答，退出码 0；
- 已提交课程 Issue。

## 八、提交信息

- 小组仓库：https://github.com/RoxyOS-i/pi-hunnu-2026
- 个人报告仓库：https://github.com/RoxyMax1173/pi-agent-assignment-03
- 课程 Issue：https://github.com/hunnuOpenSourceSoftware2026/assignments/issues/520



