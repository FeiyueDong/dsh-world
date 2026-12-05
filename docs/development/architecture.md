# dsh-world 项目架构

本文以本地 `dev` 的 `8fa1ecc` 为基线，包版本为 `0.8.8`。文中的作用范围、调用流程和开关语义来自源码。实机验证记录见[开发环境与调试](development-environment.md)。

## 项目与宿主的分工

dsh-world 是运行在 DeepSeek Harness（DSH）进程内的 Cordis 插件。它在宿主会话之上实现世界范围、伙伴人设与记忆、生活线、世界控制台和可选的外部接入。主包使用 Node.js ESM、TypeScript、Schemastery、Node 内置 SQLite、`date-holidays`、`js-yaml` 和 `ws`。前端由 DSH 提供 React 和设置页插槽，小屋是另装的原生 JavaScript 和 Three.js 静态包。见 [package.json](../../package.json)、[tsconfig.build.json](../../tsconfig.build.json) 和 [小屋清单](../../packages/dsh-world-room/package.json)。

| 目录或入口 | 职责 |
| --- | --- |
| [src/index.ts](../../src/index.ts)、[src/types.ts](../../src/types.ts) | Cordis 入口、配置、运行时装配、模块启停和控制台接线 |
| [src/runtime.ts](../../src/runtime.ts) 与同层归档、记忆、提示词文件 | 世界运行时、会话边界、上下文注入、归档及检索 |
| [src/life/](../../src/life/) | 家会话、自己的闹钟、每日回顾、花费、相册和生活线工具 |
| [src/cottage/](../../src/cottage/)、[packages/dsh-world-room/](../../packages/dsh-world-room/) | 小屋规则与状态、地图、静态页面及渲染素材 |
| [src/ecosystem/](../../src/ecosystem/) | QQ、微信、浏览器与桌面、阳台与推送、独立手机插件 |
| [src/console/](../../src/console/)、[client/index.js](../../client/index.js) | HTTP 数据及操作接口、世界控制台页面 |
| [templates/](../../templates/)、[tests/](../../tests/)、[scripts/](../../scripts/)、[docs/test/](../test/) | 默认提示词、回归测试、安装与维护脚本、公开实验记录 |

DSH 负责模型与适配器、Agent 循环、会话与事件持久化、工作区注册、附件、系统提示组装、工具执行和权限预设、Web 服务与客户端加载。插件提供世界策略和数据，通过宿主服务注册事件、工具和路由。[life/host.ts](../../src/life/host.ts) 把会话创建、重开和工作区包装成 `LifeHost`。[hostContract.ts](../../src/hostContract.ts) 补充会话和消息来源的类型，描述注入内容的语义。

## 加载、实例与会话

1. profile 的 `package.json` 将 `dsh-world` 列入 `dsh.profile.bundles`。DSH 读取主包声明的 [cordis.patch.yml](../../cordis.patch.yml)，插入默认条目后叠加 profile 补丁。构建输出 `lib/index.js` 导出 `name`、`Config`、`inject`、`apply`。新增世界是同一模块的另一个条目，使用独立 `worldId`。控制台「新增世界」通过 [worldAdd.ts](../../src/worldAdd.ts) 写入 profile 补丁，随后按界面提示重启。
2. [`apply`](../../src/index.ts) 通过宿主 `resolveDshHome()` 得到世界根目录，校验 ID 并检查当前 Cordis 根中的重复世界和实际路径，创建归档存储、开关及服务。根级 `profileWorlds` 集中记录房间授权、控制台与组装上下文，根级请求守卫可跨单个世界模块重载存活。核心注入为 `agents`、`sessions`、`sessionPersistence`、`llm`。控制台及生活线额外依赖 `sessionController`、`permissionPresets` 和 `webServer`，房间与归档还需要 `workspaceRegistry`。
3. [`createWorldSwitch`](../../src/worldSwitch.ts) 持久化启停状态。新世界先处于停止状态，控制台可在此时配置；开始后挂载世界运行时并按配置启动生活线及模块。再次载入已运行的世界会恢复。入口串行化开始、停止及卸载，通过 Cordis effect 和各模块的 stop 释放监听、定时器、连接及存储。启动记忆线失败时记入健康状态，控制台仍可打开。
4. 房间是 `<DSH_HOME>/worlds/<worldId>/room/`，也是宿主的工作区。[`createHome`](../../src/life/home.ts) 注册工作区，在其中建立或恢复一个家会话。家 ID 写入 `life.json`，被归档或消失时会尝试新建；可迁入仍有效的旧家。家是主动活动发生的位置，普通会话仍由 DSH 管理。[`inWorld`](../../src/sourceArchive.ts) 结合普通会话、预设和房间工作区成员关系做准入，[workspace membership](../../src/archiveSelection.ts) 用规范化实际路径和宿主工作区列表判断，避免同一会话同时归入多个房间。子代理和委派会话不属于普通会话。平台群会话多数独立，由 [shared/sessions.ts](../../src/ecosystem/shared/sessions.ts) 按平台、账号、聊天类型和会话 ID 映射进房间工作区。QQ 是否走家由 [routing.ts](../../src/ecosystem/qq-native/routing.ts) 和 `bindHomeSession` 决定。

## 世界运行时与记忆

- **归档。** [`createWorldRuntime`](../../src/runtime.ts) 接管世界内的归档、上下文和记忆工具，监听会话、Agent、请求和模型流事件。`createSourceArchive` 分页回放宿主日志，记录来源会话游标和纳入时间，配合会话事件继续归档。[`extractConversationRecords`](../../src/archive.ts) 筛取对话来源与可见内容，注入块及一般工具过程不进聊天归档。[`createArchiveStore`](../../src/store.ts) 事务提交 SQLite 正本与增量进度，`conversations/` 按日导出供人阅读。归档范围 `home` 或 `workspace` 由 [archiveSelection.ts](../../src/archiveSelection.ts) 控制，改动重启生效。停用期间的内容按恢复边界跳过。
- **人设与近期记忆。** [persona.ts](../../src/persona.ts) 读写人设卡，和伙伴自行维护的 `room/我.md` 分开。[promptSection.ts](../../src/promptSection.ts) 组装人设、世界模板和自述，覆盖世界会话的宿主人设槽；入房、冷会话恢复、压缩或控制台应用时刷新。近期块用 [history.ts](../../src/history.ts) 与 [notes.ts](../../src/notes.ts) 拼最近的笔记和原文，过滤请求中已有消息。[runtime.ts](../../src/runtime.ts) 在请求前重查归属并移除失效上下文，根级守卫必要时阻止携带旧世界内容的请求。构建新块失败会保留旧块并记故障。
- **长期检索。** [`createMemory`](../../src/memory.ts) 统一聊天、日记和认识页，结合 [memoryStore.ts](../../src/memoryStore.ts)、[memoryFiles.ts](../../src/memoryFiles.ts)、[memoryMatch.ts](../../src/memoryMatch.ts) 查询。聊天读取归档原表，文件读取原件并保留读取缓存；没有另外持久化的检索索引。工具和控制台共用服务，按会话可见范围过滤、分页，资料变化导致旧游标失效时需重新查询。工具在 [memoryTools.ts](../../src/memoryTools.ts)，包括 `memory_find`、`memory_read`、`wiki_open`、`note_add` 及按条件注册的 `memory_image`。后者走宿主附件库。
- **时间、事件和压缩。** [timeContext.ts](../../src/timeContext.ts) 将宿主采样换算到世界时区，首步或时间变化等条件下补当前时间。随消息来的引用和群上下文放在消息前，「别处的动静」按步骤放入，再由请求边界检查。[`ToolFreeCompaction`](../../src/compaction.ts) 可作为 `dsh-world/compaction` 使用，清除工具负载、临时上下文和部分生活线消息，保存对话摘要及工具名。超窗时分段归并，摘要成功后才提交替换。现代预设用自身压缩服务，控制台与回顾后压缩复用家会话的实际服务。见 [compactionSwap.ts](../../src/compactionSwap.ts)、[console/homeApply.ts](../../src/console/homeApply.ts) 和 [NOTES.md](../../NOTES.md#默认换用只留对话的压缩)。

当前实现的 `createPromptSections.sync` 用 `inWorld` 控制整段插件人设和提示词，移出房间即撤掉覆盖。[CONTRIBUTING.md](../../CONTRIBUTING.md#世界的作用范围) 中「工作区外允许人设」的描述比当前实现宽。对于 profile 级压缩，选用了 `dsh-world/compaction` 的其他会话仍可能受其影响。后续调整这两处前应先对齐文档与预期。

## 生活线、工具与事件

[`createLifeRuntime`](../../src/life/runtime.ts) 管家会话、作息和独立任务投递。生活线用 `nextJob` 与 [`createAlarmTimer`](../../src/life/alarmTimer.ts) 调度问候、每日回顾和唯一由伙伴维护的活动闹钟。`plan_next` 保存一条下一步安排，`check_alarm` 查看，`cancel_alarm` 取消。上一次未留安排时可走早晨兜底。每日回顾由 `lookBack` 提供日记、自述和归档线索，日记正文由伙伴用宿主文件工具写；[journal.ts](../../src/life/journal.ts) 记录家里工具活动，[diary.ts](../../src/life/diary.ts) 管理日期与自述快照。回顾完成后可请求压缩。花费由宿主用量事件和 [turnCost.ts](../../src/life/turnCost.ts) 等统计。

投递通过宿主 Agent 入箱，实际观察回合开始后确认；`life.json` 保留待确认投递及安排。[alarmTurn.ts](../../src/life/alarmTurn.ts) 与 `reconcile`、`neverRan` 处理重启、计划超时或回合未开始等情形。文件写入用 [lifeStore.ts](../../src/life/lifeStore.ts) 的临时文件与替换。世界开关、关键异常和适配器错误由 [faults.ts](../../src/faults.ts) 汇入控制台健康状态。

工具用宿主 `defineTool` 定义参数、输出与执行函数，通过当前 `agent.ctx.tools` 注册。[memoryTools.ts](../../src/memoryTools.ts) 维护世界通用工具，[life/toolRegistry.ts](../../src/life/toolRegistry.ts) 向符合范围的会话挂闹钟工具，向当前家挂相册和按模块变化的额外工具。QQ 和微信按各自会话挂载渠道工具。[worldScope.ts](../../src/worldScope.ts) 在新宿主用注册条件控制每步可见性，所有支持版本在执行时再检查；异步 I/O 前后也要重验相应世界和账号范围。[workspacePermissions.ts](../../src/workspacePermissions.ts) 只给房间中新建的符合条件的会话设默认权限，宿主负责权限模式与执行策略，模块再做自己的目标、白名单和路径校验。

[`createElsewhere`](../../src/elsewhere.ts) 聚合普通会话、QQ、微信及小屋等来源，每个来源实现 `ElsewhereSource.news(now, session)`，用 `key` 标识位置、`mark` 表示变化。它按会话去重，来源自行维护未读和阅读方法；成功压缩或离开工作区时可清除已报告标记。例子是 [sessionNews.ts](../../src/sessionNews.ts) 读归档新增记录，读到某来源最新内容后清零。消息类摘要只报数量、最后发言人和时间；小屋报告可观察事实。群聊沿用 [history.ts](../../src/history.ts) 的保密措辞。桌面「信箱」另由 [inbox.ts](../../src/ecosystem/computer/inbox/inbox.ts) 汇总通知，在适合时给家会话报一次，语义和「别处的动静」不同。

## 小屋、生态与控制台

**小屋。** [`createCottageModule`](../../src/cottage/index.ts) 在小屋包可用、生活线运行且用户打开开关时工作。它向家提供 `cottage look/go/do`，从已安装包的 [places.js](../../packages/dsh-world-room/js/places.js) 读取布局与生成规则。[life.ts](../../src/cottage/life.ts) 的 `CottageState`、`ACTIONS`、`goTo`、`act`、`cropNow` 掌管场所校验、做饭、晾衣、天气、耕作。状态保存在 `cottage.json`，含生成版本、种子、位置、时间戳及分块改动。读取时按当前时间计算成熟、湿度等状态，没有常驻的小屋定时器。完成或缺水通过「别处的动静」在自然回合呈现。家要准时回来可自己定生活线闹钟。

[console/room.ts](../../src/console/room.ts) 按 profile 解析静态包和版本，按世界 URL 提供资源。Three.js 页面通过 iframe 嵌入，按相对 URL 读取快照；[main.js](../../packages/dsh-world-room/js/main.js)、[routine.js](../../packages/dsh-world-room/js/routine.js)、[land.js](../../packages/dsh-world-room/js/land.js) 分别组织场景、角色动作和分块渲染。生活开关关闭时页面仍可从快照展示，打开后反映真实状态。庭院基底由 [world.js](../../packages/dsh-world-room/js/world.js) 按种子生成；生成器版本变更会被服务侧检查，涉及旧存档时需显式处理。

| 接入 | 源码与边界 |
| --- | --- |
| QQ | [qq-native/index.ts](../../src/ecosystem/qq-native/index.ts) 编排，`onebot-ws.ts` 接 OneBot v11，`routing.ts`、`tools.ts`、`outbox.ts` 处理会话、工具和投递。用白名单、真实提及和引用元数据触发回复；SDK 已退出核心安装路径。[`qq/route.ts`](../../src/ecosystem/qq/route.ts) 提供控制台接口。QQ 阳台有自己的可选 WS 端口。 |
| 微信 | [wechat/index.ts](../../src/ecosystem/wechat/index.ts) 的宿主 HTTP 模块和 [Windows 适配器](../../src/ecosystem/wechat/windows/README.md) 分工，使用世界内连接元数据和发送队列。进程管理在 `supervisor.ts`，平台数据与投递处理在独立文件，真实集成依赖指定 Windows 客户端及账号。 |
| 浏览器、桌面 | [computer/index.ts](../../src/ecosystem/computer/index.ts) 汇集 CDP 浏览器、录制和操作流程。浏览器使用 `<world>/browser/` 与单独浏览器配置，已学操作落 `procedures/`；桌面模块由 Windows PowerShell 驱动，前台操作需显式授权，作用于当前 Windows 桌面。 |
| 本地程序、手机 | [bridge/](../../src/ecosystem/bridge/) 提供 Token 保护的家入口，[`shared/outlets.ts`](../../src/ecosystem/shared/outlets.ts) 提供事件推送。独立包 [dsh-an-shore](../../src/ecosystem/an/README.md) 提供手机页面及小屋轻量视图，自己监听端口，复用世界及家会话，有单独管理权限开关。 |

控制台客户端 [client/index.js](../../client/index.js) 将「世界控制台」插入 DSH `settings.section`，维护世界选择、视图、刷新和错误回显。后端 [worldRoutes.ts](../../src/worldRoutes.ts) 提供世界列表和选择，[console/snapshot.ts](../../src/console/snapshot.ts) 汇集世界、模块、日志摘要及健康信息，[console/routes.ts](../../src/console/routes.ts) 校验请求并转给 `ConsoleActions`。请求以 `/dsh-world/worlds/<worldId>/` 为前缀，主写接口用 POST、JSON 和 `x-dsh-world: 1`，并检查 Host 和跨站来源。宿主负责服务端口及 Web 登录。

## 数据位置

| 层级 | 内容 |
| --- | --- |
| `<DSH_HOME>/profiles/<profile>/` | 宿主管理的 bundle 清单、profile 补丁、依赖和锁文件；还可有叠加到所有 profile 的 home 级补丁 |
| `<DSH_HOME>/sessions/`、`storages/`、`attachments/`、`logs/` | 宿主会话日志、工作区等持久化数据、按内容寻址的附件及运行日志；在同一 home 内共享宿主管理的存储 |
| `<DSH_HOME>/worlds/<worldId>/` | `world.json`、`life.json`、`archive.sqlite`、`conversations/`；人设、世界及闹钟模板、日记、`room/` 和 `prompt-history/` |
| 同一世界目录下按需生成 | 小屋状态、活动、相册 SQLite、表情、QQ 通道配置和队列、微信连接和队列、桥文件、浏览器和操作流程 |

配置可为日记、人设、模板、自述等指定外部路径。记忆图片引用通常指向宿主附件，世界目录的独立备份只覆盖世界自身文件；自定义路径、原始会话、附件和适配器状态需按实际布局单独纳入备份。见 [README 数据表](../../README.md#她的东西放在哪) 和 [NOTES 图片说明](../../NOTES.md#图片)。

## 对应的扩展点

| 需求 | 现有接法 |
| --- | --- |
| 加智能体工具 | 参考同范围的 `defineTool`，走世界工具注册器、家专属 extras 或平台注册器。用宿主给的 Agent 推导会话、世界和权限，参数只描述动作。在等待、执行和发送边界重验，并回收注册。 |
| 加独立模块 | 平台接入放 `src/ecosystem/<channel>/`，其他功能按现有 `src/cottage/` 的模块方式建立独立入口。用 [index.ts](../../src/index.ts) 做最小注入和启停接线；按需同步类型、配置和控制台开关。复用身份、消息排队、归档和 `Faults`，让关闭能够释放资源。 |
| 加小屋场所或活动 | 在 `places.js` 更新稳定的场所 ID、别名和坐标，核对前端路径、场景或注视点。活动规则在 `ACTIONS` 校验位置和前置状态，并补工具说明、快照和状态恢复。 |
| 加带时间演化的环境 | 以小屋为例，把状态、版本校验、动作、根据时间推导的视图和持久化放在自己模块中。用世界目录内独立存档，注入时钟，复用可选事实接口；需要严格时刻的活动继续由伙伴使用原有闹钟。 |
| 扩展控制台 | 从 `SnapshotDeps` 或 `ConsoleActions` 接入，补服务端输入校验、分页和错误结果，再连客户端标签或设置卡。静态内容可沿小屋独立包路径接入。 |

先确认修改影响的是哪个世界、哪些会话和何时生效。默认关闭可选功能，保留旧配置和存档读取路径，归档和对话历史经既有入口处理。新增工具、状态注入与生活线核心改动拟贡献上游时，遵循 [CONTRIBUTING.md](../../CONTRIBUTING.md#生活线与她的主动性) 的 Issue 流程。
