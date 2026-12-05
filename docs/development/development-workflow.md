# Fork 开发与上游贡献

## 本地仓库核对

2026-12-05，源码包版本 `0.8.8`，本地当前分支 `dev`，HEAD `8fa1ecc119c62980f240f4d150c0918a4979ee83`（`Merge branch 'main' into dev`）。标签 `v0.8.8` 指向稳定分支提交 `2e94755`；当前 `git describe` 为 `v0.8.8-27-g8fa1ecc`。以下远程分支比较使用本机已有引用。

| 配置 | 当前值 |
| --- | --- |
| `origin` 抓取与推送 URL | `https://github.com/chenkezhen480/dsh-world.git`，原作者仓库 |
| `github` 抓取与推送 URL | `https://github.com/FeiyueDong/dsh-world.git`，个人 Fork |
| `upstream` | 尚未配置 |
| `dev` | 追踪 `origin/dev`，本地领先 2 个提交；与本地记录的 `github/dev` 等同 |
| `main` | 追踪 `origin/main`，当前与 `github/main` 都是 `2e94755` |
| `fy-dev` | 在 `8fa1ecc`，本地未设追踪；本地记录的 `github/fy-dev` 也在此处 |
| 默认推送 | 未设置 `remote.pushDefault`、分支 `pushRemote` 或 `push.default`。按 Git 默认 `simple`，在 `dev` 省略远程运行 `git push` 会选择原作者的 `origin`。 |

调整前，用户明确授权的个人推送请写出 `github` 和目标分支。Git 的默认规则见 [git-push](https://git-scm.com/docs/git-push)。远程名与追踪关系已核对，保留原配置。

## 建议的远程布局

长期使用 `origin` 指向个人 Fork，`upstream` 指向原作者；本地 `dev` 和 `main` 追踪个人 Fork 的同名分支。下面是日后明确决定调整时的命令。先用 `git remote -v` 和 `git branch -vv` 确认现在仍是上述布局，两次重命名会更新本地远程追踪引用和关联配置。

```powershell
git remote rename origin upstream
git remote rename github origin
git branch --set-upstream-to=origin/dev dev
git branch --set-upstream-to=origin/main main
git config --local remote.pushDefault origin
git remote -v
git branch -vv
git config --local --get remote.pushDefault
```

若只是先把现有个人开发分支用于工作，继续使用 `fy-dev` 也可以；待确认远程引用后再选择是否让它追踪个人 Fork 同名分支。上面的命令只调整本地命名、追踪和默认路由。

## 日常开发与同步

1. 个人 Fork 是功能、实验和内部开发文档的主要仓库。从合适的开发基线按主题开分支，保留稳定的上游参照，便于看差异。分开处理实验、个人定制和准备贡献的通用改动。
2. 改完按范围验证。检查 `git status --short`、`git diff --check` 和待提交差异，尤其是配置与测试夹具。代码验证按 [本机指南](development-environment.md#构建测试和包检查) 及 [上游要求](../../CONTRIBUTING.md#实现与验证)。纯文档核对路径、链接和内容。提交用小写前缀和简短主题，如 `docs: record isolated development setup`。可用 `feat:`、`fix:`、`docs:`、`refactor:`、`test:`、`perf:`、`build:`、`chore:`。
3. 确认远程名称已调整后，先 `git fetch upstream` 更新本地远程引用，接着用 `git log --left-right --oneline upstream/dev...dev` 和 `git diff upstream/dev...dev` 检视分歧。需要整合时在单独分支明确选定待合的提交、验证影响后再决定是否同步个人分支。保留已共享的历史，禁止自动合并、强推和破坏性重置。旧远程布局仍在时，只读比较使用原作者的 `origin/dev`。
4. 提交与推送需用户明确授权。即使已调整默认路由，推送前仍核对远程 URL 和分支。个人推送与创建上游 PR 分别授权。

## 把通用改动贡献给上游

[CONTRIBUTING.md](../../CONTRIBUTING.md#分支与-pr) 要求普通 PR 以原作者仓库的 `dev` 为目标；`main` 用于维护者发布，`test` 是维护者试用分支。实际准备 PR 时再抓取最新上游 `dev`，用独立贡献分支整理相关提交，核对 `upstream/dev...HEAD` 中只有当前议题的代码、测试和必要文档。个人 Fork 的实验、运行资料和 `docs/development/` 留在个人开发分支。

涉及生活线核心、闹钟、家会话、回顾、世界提示词、近期记忆注入、给伙伴新增工具或新状态等，按 [生活线规则](../../CONTRIBUTING.md#生活线与她的主动性) 先开 Issue。外部依赖需按 [依赖规则](../../CONTRIBUTING.md#外部依赖) 讨论可选性、用途与许可证。PR 写清是否涉及内核、对已有行为与旧存档的影响、依赖和版本、实际验证与尚未覆盖的平台。提交前至少执行 `npm run typecheck` 和 `npm test`，涉及安装和发布面时再走编译、包冒烟和对应平台验证。每个 PR 只解决一个问题。

## 正式运行数据保护

- 正式 DSH_HOME、profile、依赖及适配器状态只供正式环境使用。把开发配置、临时包、位于开发 home 的虚构数据和日志留在 `.host/` 或 `artifacts/`。真实对话、人设、自述、日记、会话导出、SQLite、附件、浏览器登录状态、外部账号及令牌均不得进入 Git、PR 或 npm 包。
- 测试夹具使用合成数据。需要复现旧存档格式时只构造最小结构样例。分享故障定位资料前核对 URL 查询、环境变量、输出路径、聊天及账号数据。
- 正式备份覆盖 profile、宿主会话和世界文件，并核对 `attachments/`、配置指定的外置内容和适配器数据。[更新脚本](../../scripts/update-world.mjs) 的自动备份包含 profile、会话和世界，宿主附件仍需按 [注意事项](../../NOTES.md#备份或搬家时要带上图片仓库) 一起保存。依照 [隔离指南](development-environment.md#正式安装和隔离边界) 在测试进程里试装。
