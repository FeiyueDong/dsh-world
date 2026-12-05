# 开发环境与调试指南

基线为 2026-12-05 本机 Windows x64、dsh-world `0.8.8`、源码提交 `8fa1ecc`。长期开发建议用 **独立的 DSH_HOME、独立的 DSH_AGENTS_HOME、独立 Web 进程、回环端口和本地编译包**。可以调用已安装桌面版随附的 CLI 和 pnpm。开发会话、插件和世界数据均放在仓库忽略的 `.host/` 下。

## 基础开发环境

| 用途 | 环境和依据 | 本机检查结果 |
| --- | --- | --- |
| 编译主包、Node 测试与打包 | 插件最低 Node `22.16.0`。用 npm 按 v3 的 `package-lock.json` 安装，项目未额外锁定 npm 或 pnpm 版本。TypeScript `^5.9.3`、NodeNext/ES2023，使用 Node 的 SQLite 和原生类型擦除测试。推荐和 CI 使用相同的 Node `24.22.1` 作发布对照。 | PATH 的 `C:\Programing\node\node.exe` 为 `26.14.0`，npm `11.21.3`，锁文件 TypeScript `5.9.3`。本机主流程通过，可直接开发。 |
| 宿主完整运行 | 需装有 Web/桌面组合，提供会话控制、工作区、权限、Web 路由及客户端设置页。`0.2.2` 线需 Node ≥24.9。仅 npm 依赖可以跑测试桩和编译。 | DSH 桌面版和内置 CLI `0.2.2-rc.5`，Electron `44.7.0` 的 Node 和随附独立 Node 均为 `24.21.0`，自带 pnpm `11.28.5`。独立 Web HTTP 冒烟通过。 |
| 安装进 DSH profile | 该 profile 由宿主 pnpm 管理，复用选择宿主的包管理器和独立开发 store。 | PATH 上的 pnpm `12.14.0`，正式 profile 的模块布局由 `11.28.5` 写入。使用内置 CLI；混用主版本可能报 `ERR_PNPM_UNEXPECTED_STORE`。 |
| Git、打包与维护 | 分支操作用 Git；生成包用 npm，部署已有包可用宿主工具。更新脚本还需要 `tar`。 | Git `2.56.1.windows.1` 与系统 `tar.exe` 可用。`dsh` 未加入 PATH，随附命令可由绝对路径调用。 |

兼容性有三个层次。[package.json](../../package.json) 的 `engines.dsh` 接受 `>=0.2.1-rc.2 <0.3.0-0 || >=0.2.2-rc.1 <0.3.0-0`，按发行线处理预发布版本。清单显式列出 `0.2.1-rc.2/rc.3/rc.5` 与 `0.2.2-rc.1`，其中 `rc.2` 是 npm 锁定的测试依赖版本，插件管理和原子写依赖可选且需要较新版本。[CI](../../.github/workflows/ci.yml) 另跑 `0.2.2-rc.1`、`0.2.2-rc.3` 的 Windows/Linux 组合，以及 Node 22.16 核心入口检查。本机 `0.2.2-rc.5` 的实测范围是已编译包安装、HTTP 读取和配置热重载。真实回合等能力仍需按版本验证。

## 可选功能环境

| 功能 | 额外要求 |
| --- | --- |
| 小屋 | `packages/dsh-world-room` 可直接 `npm pack`；Three.js 和素材随包，无独立编译步骤。控制台按 profile 安装，渲染需支持 WebGL 的浏览器。住进去还需启动测试世界并开启小屋开关。 |
| QQ、桌宠 | QQ 使用 `ws` 和兼容 OneBot v11 的独立服务，真实账号和白名单必须单独配置，核心不需要外置 QQ SDK。桌宠可用宿主 HTTP 桥、QQ 阳台或现有出口，按各自方式独立配置。 |
| 微信 | Windows x64、适配器支持的客户端构建、独立 Python 环境，按 [适配器说明](../../src/ecosystem/wechat/windows/README.md) 安装固定提交的依赖。Windows CI 用 Python `3.11`，本机 PATH 默认 `3.14.6`，DSH 随附 `3.12.14`；后两者的适配器兼容性未验证。需要修改原生桥时另看 [构建脚本](../../src/ecosystem/wechat/windows/engine/build.ps1)。 |
| 浏览器与桌面 | 内置浏览器入口目前按 Windows 的 Edge/Chrome 位置查找。桌面操作与信箱依赖 Windows API 和 PowerShell，前台方式使用真正的桌面输入。Linux 适合主包、Web、QQ 和无平台特性的功能验证。 |
| 岸桥手机端 | `npm pack ./src/ecosystem/an` 生成独立包；要在有 dsh-world 的测试 profile 中单独登记、配置口令和监听端口。常规源码开发可跳过。 |

## 正式安装和隔离边界

本机正式安装位于 `C:\Programing\DeepSeek Harness`，内置命令为 `resources\runtime\cli\bin\dsh.cmd`。该命令用 Electron 的 Node 模式进入已安装的 DSH CLI；另有供工具或包管理使用的独立 Node。正式 home 是 `%USERPROFILE%\.dsh`，可见 `desktop` 和 `web` 两个 profile，现用世界插件位于 `desktop`，版本 `0.8.8`，小屋包 `0.1.0`。正式 `package.json` 已登记世界 bundle。这里只检查了入口、版本、依赖布局和目录结构。

| 方案 | 隔离结论 |
| --- | --- |
| 同一 DSH_HOME 换 profile 或 worldId | profile 划分 bundle、补丁与依赖。worldId 划分世界目录，但 `<DSH_HOME>/worlds/<worldId>` 并不含 profile 名；同 home 下同 ID 共用路径。会话、工作区存储、附件还在同一个 home，适合配置组合测试，无法承担正式数据隔离。 |
| 独立 home 与独立进程 | 已装宿主的 `dsh-home-paths` 用 `DSH_HOME` 覆盖默认根，并单独解析 `DSH_AGENTS_HOME`（默认 `~/.agents`）。独立 home 划开默认世界、凭据、会话、附件、profile 和存储。独立 Web 进程用 `127.0.0.1` 和独立端口，`--port 0` 避免固定端口碰撞。 |
| 复用已安装的 Desktop CLI | `dsh.cmd` 以命令行方式运行；`--profile web` 使用独立 home 的 Web 组合。本机已通过。仅用不同 DSH_HOME 双开 Desktop GUI 仍涉及 Electron `userData` 单实例锁及客户端状态，桌面专属联调需另隔离 `userData` 或使用独立账号/虚拟机，待验证。 |
| 本地包、目录链接与热重载 | 用本地 `.tgz` 安装经本机验证。上游 [README](../../README.md#快速开始) 明确要求避免 `link:` 指向源码 checkout，自带的开发 Cordis 可能抢过宿主版本。独立 staging 包目录或直接改安装目录的方案未验证。Web 的 profile 补丁 HMR 已验证；重新编译 checkout 只改 `lib/`，重新打包后先退出测试进程、安装新包并重启。 |

绝对配置路径、目录链接、继承的环境凭据、浏览器账号、已登录微信/QQ、系统桌面与公开端口有各自边界。测试使用新配置和虚构人设，工作目录和 pnpm store 指向测试目录。尤其要核对工具权限，[worldSwitch.ts](../../src/worldSwitch.ts) 中房间的默认权限是 `danger-full-access`，[workspacePermissions.ts](../../src/workspacePermissions.ts) 将它应用到符合条件的新会话。在创建家或测试会话前，通过开发控制台改用适合测试的受限预设，例如宿主提供的 `workspace-write`。需要系统级文件和网络隔离或真实桌面联调时，使用独立账号或虚拟机。宿主参考见 [CLI 行为](https://github.com/deepseek-ai/deepseek-harness/blob/master/apps/cli/reference/README.md)、[Web 选项](https://github.com/deepseek-ai/deepseek-harness/blob/master/packages/bundle/web-app/README.md) 和 [Desktop 运行时](https://github.com/deepseek-ai/deepseek-harness/blob/master/apps/desktop/README.md)。

## 构建、测试和包检查

从仓库根运行。`.host/`、`node_modules/`、`lib/` 和 `artifacts/` 已忽略。测试显式使用独立 DSH_HOME，两个需要可见窗口的开关留空。

```powershell
$env:npm_config_cache = Join-Path $PWD '.host\dev-audit\npm-cache'
$env:npm_config_registry = 'https://registry.npmjs.org/'
npm.cmd ci --ignore-scripts --no-audit --no-fund
npm.cmd run typecheck
$env:DSH_HOME = Join-Path $PWD '.host\dev-audit\test-home'
$env:DSH_WORLD_EDGE_TEST = $null
$env:DSH_WORLD_DESKTOP_TEST = $null
npm.cmd test -- --test-concurrency=2
npm.cmd run build
New-Item -ItemType Directory -Force artifacts | Out-Null
npm.cmd pack --ignore-scripts --pack-destination artifacts
npm.cmd run test:package
npm.cmd pack ./packages/dsh-world-room --ignore-scripts --pack-destination artifacts
```

`npm pack` 默认会执行 `prepack`，即类型检查与编译；以上将两步显式执行一次。打包范围由各 `package.json` 的 `files` 决定。`test:package` 在 `.host/package-check-*` 安装包和生产依赖，借用 checkout 中的 DSH peers，确认未安装小屋及旧 QQ SDK，再建立临时回环 WebSocket 验证原生 QQ 驱动。上游发布流程见 [CONTRIBUTING.md](../../CONTRIBUTING.md#npm-发布维护者)，正式用户的更新说明见 [INSTALL.md](../../INSTALL.md#已有-world用编译包更新)。

[贡献协议的包验证段落](../../CONTRIBUTING.md#ci-与安装包验证) 仍提到另装 QQ SDK。当前 [check-package.mjs](../../scripts/check-package.mjs) 明确断言旧 SDK 缺席，再用 [package-smoke.mjs](../../scripts/package-smoke.mjs) 检查内置驱动。

| 检查 | 实际结果 |
| --- | --- |
| 锁文件安装 | 成功，安装 65 个包。首轮受网络沙箱限制，允许访问 npm 官方源后完成，锁文件一致。 |
| TypeScript、编译 | `npm run typecheck` 和 `npm run build` 均成功，生成 `lib/` 的 JS 和声明。 |
| Node 回归测试 | 1,030 项，1,027 通过、0 失败、3 跳过。跳过的是 Edge 实机、微信窗口截图及需要 DSH 0.2.2 的工具可见性测试。Windows 沙箱内首轮有 15 项链接或 ACL 相关失败；取消本次命令的沙箱限制并将临时目录设在 `.host/dev-audit/test-tmp` 后重跑通过。 |
| 主包与独立小屋包 | 生成 `artifacts/dsh-world-0.8.8.tgz` 和 `artifacts/dsh-world-room-0.1.0.tgz`，检查了主入口、编译后的压缩模块、客户端、Cordis 补丁及小屋前端入口。 |
| 包冒烟 | 通过。离线首次缺 npm 元数据，联网重跑通过。只有本地 OneBot 回环桩。 |
| Windows Python、Linux、其他 DSH 版本 | 本轮未跑 Python 适配器离线测试、Linux CI 或整套新版 DSH 测试矩阵。 |

## 建立和使用开发 Web profile

本轮实测目录为 `.host/dev-audit/host-probe/`，包含 `dsh-home/`、`agents-home/`、`pnpm-store/`、`workspace/` 和测试日志。长期使用下面独立的 `.host/dsh-dev/`，可以还有并行的临时副本。启动或安装前检查两个 home 的绝对路径均在选定根下，目录内没有指向正式环境的链接。以下以本机安装为例。

### 1. 用开发专用 PowerShell 设置进程环境

在新开的 `pwsh -NoProfile` 进入仓库。开发 shell 不继承模型密钥、外部通信凭据或正式 profile 的覆盖路径。若启动器会继承这些变量，为子进程构建只含系统运行所需变量和开发配置的环境。本次无 GUI 冒烟采用了这种方式，并将子进程的 `USERPROFILE`、`APPDATA`、`LOCALAPPDATA`、`TEMP` 和 `TMP` 指向探针目录，隔离宿主之外的用户文件回退路径。常规纯 Web 开发至少设置以下变量。

```powershell
$repo = (Resolve-Path .).Path
$lab = Join-Path $repo '.host\dsh-dev'
$env:DSH_HOME = Join-Path $lab 'dsh-home'
$env:DSH_AGENTS_HOME = Join-Path $lab 'agents-home'
$env:DSH_TELEMETRY_DISABLED = '1'
$env:NPM_CONFIG_USERCONFIG = Join-Path $lab 'dev.npmrc'
$workspace = Join-Path $lab 'workspace'
$store = Join-Path $lab 'pnpm-store'
$pnpmCache = Join-Path $lab 'pnpm-cache'
$cli = 'C:\Programing\DeepSeek Harness\resources\runtime\cli\bin\dsh.cmd'
New-Item -ItemType Directory -Force $env:DSH_HOME,$env:DSH_AGENTS_HOME,$workspace | Out-Null
if (-not (Test-Path -LiteralPath $env:NPM_CONFIG_USERCONFIG)) {
    New-Item -ItemType File -Path $env:NPM_CONFIG_USERCONFIG | Out-Null
}
& $cli --version
```

### 2. 安装编译包并设置世界

```powershell
$package = (Resolve-Path (Join-Path $repo 'artifacts\dsh-world-0.8.8.tgz')).Path
& $cli plugin --profile web add $package --ignore-scripts --registry=https://registry.npmjs.org/ --store-dir $store --cache-dir $pnpmCache
```

本机 CLI 会初始化 `web` 模板并将 `dsh-world` 加入 `dsh.profile.bundles`；核对安装结束代码、`profiles/web/package.json` 和 `node_modules/dsh-world/package.json`。将以下 ID 覆盖放进开发 profile 的 `cordis.patch.yml`。初始模板末尾若是 `[]`，将该空数组替换为下面的条目。现有测试补丁里若已含相同 ID，只更新那一行的整份 `config`。

```yaml
- id: dsh-world
  name: dsh-world
  config:
    worldId: dev-lab
    companionName: DevLab
    agentPreset: standard
    timeZone: Asia/Shanghai
    life: false
    replaceCompaction: false
    updateCheck: false
    bridge: false
    wechat: false
    qqNative:
      enabled: false
    outlets: []
    allowedHosts: []
```

保持测试世界的浏览器、桌面和小屋接入关闭，岸桥包也先保持未安装。基础接口通过后，如需验证生活线，使用专门的测试模型配置，将 `life` 改为 `true`，在开发控制台选择受限的房间默认权限并填入虚构测试人设，再点「开始」。新世界可能直接开第一轮并产生费用。生活线首轮、闹钟、附件及模型回合是后续验收项。

### 3. 前台启动和诊断

```powershell
Push-Location $workspace
try {
    & $cli --profile web --host 127.0.0.1 --port 0 --no-open
} finally {
    Pop-Location
}
```

测试客户端用终端输出的登录 URL，内部含进程凭据。验证世界列表 `GET /dsh-world/worlds` 和 `GET /dsh-world/worlds/dev-lab/console/snapshot`，核对 ID、`running`、`health` 和模块开关。前台 stdout/stderr 与控制台健康状态是首要诊断入口；宿主若写启动报告，在开发 `DSH_HOME/logs/` 中看。用 `--dump-config` 排查 bundle、条目顺序和覆盖。输出只在本机查看，分享前移除 URL 登录参数、令牌、正文和绝对个人路径。微信测试适配器另写 `<world>/wechat-adapter.log`。源码调试先写可离线重现的输入，再按 [架构索引](architecture.md) 找入口；如需 Node Inspector，只在回环独立端口和测试进程中接调试器，该步骤待验证。

本轮实际在回环临时端口启动，世界列表、快照均返回 HTTP 200，开发目录生成 `dev-lab/archive.sqlite`，快照中世界停止、生活线未启用、QQ 与微信关闭。小屋未安装时路由返回 404。改测试 profile 的 `companionName` 后，同一进程的快照反映新值。没有用浏览器做视觉验收，也没有模型调用、账号收发、小屋安装后的页面绘制或附件写入。探针结束后进程已退出。

### 4. 重建、更新和重置

- 只改 profile 补丁时可走已实测的 HMR。修改监听端口或替换插件包时按进程重启处理。正常开发从前台按 Ctrl+C 退出测试 Web，重新编译和打包，将包副本保存在 `$lab\packages` 下，文件名带提交或包哈希，再以该路径执行步骤 2，重启后核对快照和本次改动。本轮验证了从原路径替换为同一构建的哈希文件名、`file:` 引用更新和重启；同版本不同内容尚无样本。若 `--offline` 报 `ERR_PNPM_NO_OFFLINE_META`，说明包管理器校验所需的元数据尚未填入开发缓存，可在同一隔离路径联网重跑。
- [update-world.mjs](../../scripts/update-world.mjs) 是正式安装升级入口。它通过进程名识别活着的桌面宿主，Windows 下会匹配同机的正式进程，即使另有开发 home 也可能拒绝。开发时用开发目录内的安装流程，正式窗口可以继续使用。
- 要重置时先退出测试进程，确认解析后的目标位于 `.host/`。可把整个测试根移到同级备份名称，再用原步骤建立空白根。这样会话、附件、日志、配置、世界和依赖一起重建；只清世界目录会遗留宿主会话及附件。若只想保留测试聊天，复用原开发 home，使用不同测试 worldId 区分场景。
- 若包入口报重复 Cordis 或服务不存在，先检查包是否为编译后的 `.tgz`、profile 注册及实际 `node_modules`。若离线测试报 `EPERM`，先检查 Windows 文件链接权限及受限运行环境。若 npm 下载超时，优先确认官方 registry 和本次命令网络权限，保留系统代理及全局 npm 设置。
