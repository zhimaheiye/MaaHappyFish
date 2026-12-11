# MaaHappyFish 导航地图 (AGENTS.md)

## 项目概述
开心水族箱挂机小助手（MaaHappyFish）是一个基于 MaaFramework 和 Python Agent 的自动化黑盒测试工具，专为 MuMu 模拟器环境设计，提供收鱼、定时喂海星、挂机巡检等自动化辅助功能，并附带 MFAAvalonia 桌面 UI。

## 开发环境启动命令
- **设备要求**: MuMu 模拟器 v5+，按当前实例核对 ADB 地址。本项目开发机的 1 号实例使用 `127.0.0.1:16416`。
- **运行客户端**: 开发机使用 `tools/start-dev-client.cmd` 启动 `client_avalonia/` 下的 MFAAvalonia。台式机日常运行与数据用途见 [项目现状](PROJECT_STATUS.md)。
- **独立计算器**: `python tools/fish_food_calculator.py`
- **每日魔幻拼图离线求解器**: `python tools/daily_magic_puzzle.py`

## 文档路由表
| 遇到问题 | 查阅文档 |
| --- | --- |
| 需了解整体架构或边界约束 | `PRODUCT.md` |
| 查看当前正式版与机器运行状态 | `PROJECT_STATUS.md` |
| 本机开发环境迁移、Python、开发启动入口与证据仓库位置 | `docs/development-environment.md` |
| 查看或登记待修复问题 | `ISSUES.md` |
| 查看用户尚未正式立项的长期想法/粗略备忘 | `待办.md`；它不是 Bug 跟踪器。条目一旦进入正式开发或形成可执行问题，应迁移到对应功能文档 / `ISSUES.md`，并从 `待办.md` 删除，避免双份事实源 |
| 接手当前工作或查看进度 | `docs/handoff/CURRENT.md` |
| 新 Agent 接手、查询开发流程/用户偏好/历史事故 | `docs/handoff/DEVELOPMENT_PLAYBOOK.md` |
| 查询游戏资源、消耗与实机测试授权 | `docs/game-knowledge.md` |
| 维护"收鱼产物"单缸挂机功能 | `docs/features/collect-fish.md` |
| 维护"多鱼缸巡检"循环任务 | `docs/features/patrol.md` |
| 维护"海星喂食"定时机制 | `docs/features/starfish-feeding.md` |
| 维护"鱼食预算"计算逻辑 | `docs/features/fish-food-budget.md` |
| 维护"购买鱼食"独立模块 | `docs/features/buy-fish-food.md` |
| 维护"活动页面/每日签到/特惠礼包/快报/升级弹窗"全局处理 | `docs/features/daily-sign.md` |
| 维护"开贝壳"活动自动化 | `docs/features/open-shell.md` |
| 维护"兑换金贝壳券"日常与独立任务 | `docs/features/gold-shell-coupon.md` |
| 维护"宝石礼盒兑换"七配方自动化 | `docs/features/gem-gift-box.md` |
| 维护"宝石订单"完成与丢弃循环 | `docs/features/gem-order.md` |
| 维护"好友摸宝"巡访与采集 | `docs/features/friend-gem.md` |
| 维护"海牛先生"周末喂食活动 | `docs/features/manatee.md` |
| 维护"钓鱼达人"导航与活动 | `docs/features/fishing.md` |
| 维护"海獭摸宝"特定宝石寻宝与采集 | `docs/features/sea-otter-gem.md` |
| 维护"乐队鱼演出"邀请与演出活动 | `docs/features/band-fish.md` |
| 维护"深海寻鱼（免费次数）"独立任务 | `docs/features/sea-dive.md` |
| 维护"鱼宝乐园"手工偏好孵化任务 | `docs/features/fish-baby-hatch.md` |
| 维护"浪漫满屋"情侣鱼祝福 | `docs/features/romantic-house.md` |
| 维护"金海豚小游戏"活动自动化 | `docs/features/golden-dolphin.md` |
| 维护"每日魔幻拼图"离线标格、最短路径与后续 Swipe 执行 | `docs/features/daily-magic-puzzle.md` |
| 维护"购物狂欢季"棋盘拖拽合成、已有体力与保险箱生成 | `docs/features/shopping-carnival.md`（不获取体力，保险箱产物为锁定棋子） |
| 维护"公主任务"奖励列领取 | `docs/features/princess-task.md` |
| 维护"绿野寻仙踪"入口/任务/返回与日常开贝壳买鱼 | `docs/features/green-wild.md` |
| 维护"摇一摇小游戏"活动自动化 | `docs/features/shake-game.md` |
| 维护"驯鹿鱼送收礼物"日常子任务 | `docs/features/reindeer-fish.md` |
| 维护"日常收尾"每日串联总控任务 | `docs/features/daily-routine.md` |
| 维护"精彩活动体力"酿月食香第一卡片 | `docs/features/activity-energy.md` |
| 维护限时活动识别失败时的截图、轨迹与日志接管包 | `docs/features/activity-takeover.md`；当前仅注册 Action，正式任务未接线 |
| 讨论可选外部 LLM Agent 托管、能力调用契约、跨任务调度与自维护边界 | `docs/agent-supervisor-proposal.md`（长期提案，尚未实现；MaaHappyFish 本体仍不依赖 AI） |
| 维护"许愿神灯"独立活动任务 | `docs/features/wishing-lamp.md` |
| 维护"秘境之门"独立与日常送鱼任务 | `docs/features/secret-realm-gate.md` |
| 维护"手机看广告"连续自动化 | `docs/features/mobile-ads.md` |
| 查询全任务步骤可恢复导航审查与新增任务接入要求 | `docs/features/start-navigation-audit.md` |
| 打包发布新版本、推送 Tag、发布 CI 门禁核验与版本号升级 | `docs/release-workflow.md`（唯一权威文档；调度技能：`.agents/skills/maa-release-workflow/SKILL.md`）。从 2026-10-06 起只构建并发布 Windows x86_64 与 Windows aarch64；macOS、Linux、Android 暂停，确有对应用户时再按该文档加回 |
| 当且仅当项目版本号达到 1.0.0 正式完结发版时触发小红书抽奖活动 | `docs/v1.0-rednote-lottery.md`（维护者本机私有/本地里程碑文档；仅在版本号达到 1.0.0 且文件存在时触发，文件不存在时不得猜测，其余所有版本绝对不触发） |
| 查询游戏通用 UI 识别约定 | `docs/ui-conventions.md` |
| 维护客户端项目图标与任务面板 | `docs/features/client-appearance.md` |
| 排查客户端更新下载、TLS、半包与安装状态 | `docs/features/client-update.md` |
| 排查客户端闪退、Windows 崩溃转储、提交内存耗尽与开发依赖串用 | `docs/features/client-stability.md` |
| 拉取双仓库并分析、修复、清理自动化运行错误日志 | `.agents/skills/maa-log-repair-workflow/SKILL.md`（执行入口；证据结论仍回写对应功能文档与交接文档） |

> **路由表职责**：上面的表是仓库入口级总路由；`docs/handoff/DEVELOPMENT_PLAYBOOK.md` 维护“信息类型 → 权威来源”的接手视角，`CURRENT.md`/功能文档只维护各自主题内的局部链接。三处可以同时存在，但不要把它们当成三份需要逐行同步的同一张表；新增长期文档时至少更新本入口表，并按实际职责更新相关局部入口。
>
> **Git ahead/behind 口径**：`ahead N` 只表示当前本地分支相对其配置 upstream 在那个时点多出的 commit 数，不是“本批产生了 N 个提交”的稳定事实。push 后应重新读取远端/跟踪引用再判断；历史对话中的 `ahead N` 不进入长期项目状态。

## 新 Agent 对话接手顺序（必须执行）

新加入的 Agent 在当前对话或后续对话中接手项目前，按以下顺序建立上下文，不能只看最后一条用户消息就直接改代码：

1. 完整阅读本文件 `AGENTS.md`，先掌握硬规则、工具边界和文档路由；
2. 阅读 `PRODUCT.md`，确认项目定位、架构、禁止事项与非目标；
3. 阅读 `docs/handoff/CURRENT.md`，区分“代码已实现”“代码级验证通过”“MFA 实机通过”和“仍待取证”；
4. 阅读 `docs/handoff/DEVELOPMENT_PLAYBOOK.md`，了解用户偏好、证据模式、AGY 边界和历史事故；尤其执行第四节“先自行判断，再决定是否提问”，不得把已有授权、可查证现场或常规技术选择重新交给用户决定；
5. 根据文档路由表阅读本次任务对应的 `docs/features/*.md`；涉及资源消耗时再读 `docs/game-knowledge.md`，涉及模板/OCR/通用按钮时再读 `docs/ui-conventions.md`；
6. 执行 `git status --short`，检查当前差异与未跟踪文件；修 bug 时同时定位对应时间段的 MFA/MaaFramework 日志；
7. 最后再阅读目标 Pipeline、Agent 实现和相应 `dev/test_*.py`，建立“需求 -> 当前 UI 状态 -> 节点 -> Action/Reco -> 测试”的完整映射后才能修改。

详细的接手检查表、证据模式和验证矩阵见 `docs/handoff/DEVELOPMENT_PLAYBOOK.md`。实时代码、日志和当前用户纠正的优先级始终高于历史文档；发现冲突时先修正文档，不得沿用已被用户否定的结论。

## 核心文件速查表
| 文件路径 | 模块说明 | 关键注意点 |
| --- | --- | --- |
| `agent/main.py` | Agent 子进程入口 | 参数解析通过 `socket_id=` 前缀匹配。 |
| `agent/my_reco.py` | Python 自定义识别器 | 包含 `CheckDutyCycleReco`, `CheckStarfishTimerReco`, `CheckOpenShellLoopReco`，注意去 emoji。 |
| `agent/my_action.py` | Python 自定义动作 | 包含 `CalcFishingFoodAction`、`FishingCastAndBiteQTEAction`、`SeaOtterHarvestAction` 等。 |
| `agent/runtime_state.py` | 共享运行时状态容器 | 解耦 `my_action.py` 与 `my_reco.py` 的循环引用。 |
| `agent/param_utils.py` | 参数安全解析工具 | 所有 CustomAction/CustomRecognition 统一使用 `parse_dict_param`，防御 `"null"` 字符串。 |
| `agent/requirements-release.txt` | 发布依赖清单 | 新增第三方 import 必须同步更新此文件。 |
| `assets/interface.json` | 任务选项配置 | 修改后需手动同步至 `client_avalonia/` 和 `client/`。 |
| `assets/resource/pipeline/` | 模块化任务流水线目录 | 包含 `common/`、`routine/`、`features/` 业务流水线及 `collect_fish.json` 主干。原 `my_task.json` 保留为 `.bak` 回滚备份。资源目录内若残留活的 `my_task.json`（例如整目录拷贝自其它机器），MaaFramework 会递归加载全部 JSON，重复节点 key 直接导致 `IMaaResource failed to load resources`；删除残留文件即可恢复（2026-09 现场排查记录）。 |
| `assets/resource/pipeline/collect_fish.json` | 任务主干流水线 | `client_avalonia/resource` 通过 junction 链接至此，修改一处即可生效。 |
| `dev/test_pipeline_regex.py` | Pipeline 正则双层校验 | 修改 Pipeline 后**必须**运行，防止 `std::regex` 加载失败。 |
| `dev/test_agent_registration_refs.py` | Pipeline 引用一致性校验 | 静态确保 Pipeline 引用的所有 custom_action/reco 均在 Agent 中注册。 |
| `dev/test_release_agent_imports.py` | 发布包 import 冒烟测试 | 在 embedded Python 环境下验证所有依赖可正常导入。 |
| `dev/test_update_contract.py` | 自动更新契约静态门禁 | 静态校验 interface.json、github 字段、SemVer、资产命名匹配与包排他性。 |
| `docs/release-workflow.md` | 版本发布工作流唯一权威文档 | 调度入口在 `.agents/skills/maa-release-workflow/SKILL.md`。详述前置 Git 检查、静态门禁、两阶段状态沉淀与 CI 监控。 |

---

## 本地协作与验证范围（2026-11-16 从 MaaYuan 迁入）

本节完整落在本仓库，后续接手不依赖读取 `D:\MaaYuan`。它约束本文和技能中的测试、调试、同步建议；用户在当前会话的明确授权优先，普通修复授权不得自动扩展范围。

- 本地功能修改优先限于 `assets` 的任务入口、素材和 Pipeline；确需自定义逻辑时修改 `agent`。未经另外明确授权，不新增或扩展本地测试、测试目录、模拟回放、结果断言脚本，不修改 check／CI 或为此增加依赖配置。已有测试文件也不能以“未新建”为由增加用例；必要接口适配同样须先说明用途并取得许可。
- 本文明确要求的既有正则、资源加载、注册引用、导入、编译及差异门禁可按相应变更运行；其它测试执行按具体授权范围判断，不再默认扩大到任意专项／全仓测试。不先制造失败测试，也不因已有门禁而擅自改断言。MaaDebugger 调试不等于授权编写测试或辅助脚本；临时文件、忽略目录或 `debug` 目录均非例外。
- 功能开发、Pipeline 调整、识别素材修改及报错排查必须使用用户已安装的 MaaDebugger 做相关调试，普通日志、静态检查和模拟流程不能替代；先确认版本与接入方式，无法接入则说明具体阻碍，不擅自重装或升级。原图识别、模拟逻辑和实机结果分开记录；同一未变化实现已有真实调试证据时可明确引用，不冒充本次重新实测。
- MaaDebugger 要求不授予游戏输入或桌面控制权。模拟器截图、识别、点击与滑动一律使用 maa-mcp；没有明确许可不得换成 computer-use，maa-mcp 不可用时报告阻碍。需要用户关闭或重启程序时告知用户操作，不自行重启。
- 不修改或恢复 GPU／CPU 推理后端、性能选项及其它用户运行配置；任何此类操作均先说明依据、影响、不确定性并取得明确同意。程序退出不代表同意。既有授权下必要的运行版同步不等于配置修改授权，不为同步新增或保留部署脚本。
- 联网查询、下载、推送、PR、评论及发布等外部交互须有用户明确许可；已有本次许可内直接推进，不重复询问。已提交到外部的内容不得擅自撤回、回滚、关闭或重写。
- 备份按需，优先版本控制，不每次复制、不散落备份目录；确需备份只保留必要文件并说明用途，结束检查清理不再需要的本次备份，不碰用户文件、旧 stash 或其它任务资料。
- Wiki 下载原图及裁剪、缩放、转码等衍生识别素材仅限本地，禁止推送到公开或私有远端；其它本机原始证据也须先检查来源和敏感内容。

## 开发与架构硬规则 (Hard Architectural Rules)

### Bug 修复后的文档闭环规则 (Bug Documentation Closure)

- 用户要求修复的 Bug 在实现完成并通过约定的代码级验证后，交付前必须同步检查 `ISSUES.md`、`docs/handoff/CURRENT.md`、`PROJECT_STATUS.md` 和对应功能文档。
- `ISSUES.md` 只保存尚未完成的问题与明确登记的优化待办，不设已完成批次或历史归档区。已完成的 Bug 必须从待办列表删除，证据、修复说明和验证边界迁入对应功能文档；没有功能文档时新建并加入文档路由表。禁止仅更新代码而遗留失效待办。
- 若用户本次只要求代码修复、不要求 MFA/模拟器测试，应标记“代码级验证完成，本次未做实机测试”，但不得因此继续把该 Bug 记作待修复；仍需实机验证的独立业务分支可以作为单独验证事项保留。
- 若 Bug 只完成了一部分，只保留尚未满足的具体子项，不得继续使用已经过期的整条原始待办描述。
- 用户明确说明为本次 Bug 临时复制到项目目录的日志、测试报告或现场截图，只用于本轮取证；任务修复并完成代码级验证后，必须核对准确路径并删除这些临时副本，同时在交付结果中说明已清理。不得据此删除项目长期保留的正式日志或证据资产。

### Bug 修改流程规则 (Direct Bug Fix Workflow)

- 排查点击后没有到达预期页面，先对齐同一次操作的前置画面、实际落点和后续画面时间。控件尚未就绪时，等它可操作再点；已点击但转场较慢时，按实测时序给后继页面合理的等待时间；落点在边缘或点偏时，修正首次点击的有效位置。后续画面迟到时只需继续观察。
- 第二次成功只能证明那一次成功。新增补点需要证据说明首次动作确实未生效，并确认当前控件仍可操作、重复输入不会产生额外消耗或重复提交。确需重试时限定次数并验证结果。首次结果不明时保留现场，等下一份运行数据补足原因。
- 新增或修复终端失败分支时，若应向调用方报告失败，使用无 `next` / `on_error` 的 `FailTaskAction` 显式返回 False；MaaFramework 的 `StopTask` 可能返回 SUCCEEDED，不能把它作为业务完成证据。不得机械替换业务正常退出用的 StopTask。
- 每日到点调度的去重日期由真正激活的 Action 在启动前持久化；Recognition 只读取。日期标记“已尝试”而非“已完成”。Agent 重启不得恢复旧页面或返回栈；按本次业务限制的重试计数须在入口重置，避免跨日累计。现有三档自然日窗口与验证见 `docs/features/daily-routine.md`。
- 定时复用独立任务必须使用明确来源的完整配置，不得替用户硬编码“全选”或忽略子参数。当前日常引用通过 `MFA_INSTANCE_ID` 读取本实例保存的任务，空名称只允许唯一候选；重名、缺失或不支持的参数安全失败。以 `Context.clone()` 隔离参数，真实完成与主鱼缸门禁均通过后才返回调用者。顶层 Tasker 生命周期清理日常 active、未完成队列及返回栈；子调用不得被当作新队列任务清理。新增可引用配置组须补 `dev/test_daily_plan.py`，详见日常功能文档。

- 检查 `ISSUES.md` 或其它待办文档时，若事项属于用户已授权的修复/优化范围、现有代码与日志足以确认方案，且可在当前机器安全完成，应直接修复并完成代码级验证和文档闭环，不仅汇报“可以修复”。缺少现场证据、需求不明或需用户操作其它机器的子项继续保留具体待办，禁止猜测性实现。
- 修复 Bug 时不要求先新增或运行“预期失败”的回归测试来复现失败；先直接阅读当前文档、代码和已有现场证据，能够确认根因时立即做最小修改。
- 测试用于修改完成后的代码级验证和防止以后回退；新增或修改契约断言须遵守上方协作范围并另获授权，不得把“先制造一次失败测试”作为开始修复的固定步骤。
- 根因仍不明确、且属于用户准备后续实机观察或优化的事项时，保留为待验证/待优化，不为满足测试流程而猜测性修改。

### 通用能力文档闭环规则 (Cross-feature Documentation Closure)

当一次修改新增、统一或审查可跨多个任务复用的能力时，例如步骤可恢复启动、Deepest-First 导航、全局弹窗处理、通用返回、统一配置方式、调度容器或资源安全门禁，文档是实现的一部分，禁止只改代码：

1. **更新全局规则**：把可复用契约写入 `AGENTS.md`、`docs/handoff/DEVELOPMENT_PLAYBOOK.md` 或对应全局专题文档，使后续新功能默认遵守；不能只留在一次性提示词或对话里。
2. **更新全部受影响功能文档**：每个实际修改的 `docs/features/*.md` 必须同步真实 Start Contract、支持状态、故意不支持状态、证据和验证边界。
3. **维护全局审查表**：步骤可恢复导航统一维护 `docs/features/start-navigation-audit.md`；其它通用能力若已有专题文档则更新原文档，没有时建立轻量级矩阵或清单，避免复制全部业务说明。
4. **同步项目现状**：实现状态变化必须更新 `docs/handoff/CURRENT.md` 与 `PROJECT_STATUS.md`；涉及 Bug 时继续按 Bug 文档闭环规则维护 `ISSUES.md`。
5. **新功能必须接入**：以后新增独立任务或扩展合理启动状态时，交付前必须检查并更新相应全局清单；若不适用或故意不支持，必须写明业务上下文或安全原因。
6. **验证措辞分层**：文档必须区分代码已实现、代码级验证、MFA/模拟器实测和 Live Blocked，不能因通用框架已存在就把尚未取证的单项功能写成已通过。

### 步骤可恢复导航架构 (Step-resumable Navigation)
对于存在连续多步 GUI 流程的任务（`Step 1 -> Step 2 -> Step 3 -> ...`）：
- **禁止硬编码单一起点**：任务入口不得假定用户必然处于 `Step 1`，禁止为了满足线性脚本结构强行退回第一步；
- **状态驱动恢复**：每次任务启动或重启时，必须基于当前真实截屏判定用户处于哪个已支持阶段；
- **真实页面原则**：`Current UI State > historical progress`，严禁使用外部变量或上次记录猜测阶段；
- **重复任务接手与正常新周期分离**：前项失败后 MFAAvalonia 可继续队列，后续同类任务只能依据新的真实画面接手；不得把失败当成功，也不得继承上一任务的运行时状态。长循环任务正常到点开启新周期仍执行完整业务顺序，不能因断点接手路由跳过前段；未知状态继续安全失败。
- **最深阶段优先（Deepest-First）**：
  ```text
  Task -> StartRouter
            ├─ DeepestKnownStage (如已在终态/场景内)
            ├─ IntermediateKnownStage (如已在中间地图/面板)
            └─ EarliestKnownStage (如还在初始主界面)
  ```
- **契约明确**：任务支持的中途启动阶段必须在任务文档与说明（Start Contract）中明确记录。除业务明确要求或中间状态不可安全识别外，一律提供步骤可恢复兼容。

### 动作前置状态确认规则 (Pre-Action State Verification Rule)
**任何自动化点击前，必须显式验证“当前页面所处真实状态”，严禁臆测或直接穿透点击：**
- **严禁跨层盲点**：绝对禁止在上一阶段（如主鱼缸）未确认转换成功时，直接向下一阶段（如游乐园面板）的固定坐标盲目下发点击；
- **禁止失败跌入固定坐标**：当视觉模板或 OCR 未识别到目标时，坚决杜绝“盲点固定坐标保底”（如金海豚盲点 `(674, 468)` 导致点中鱼缸鱼，或乐队鱼未确认选中好友就盲点邀请按钮）；
- **前置状态决定是否输入**：已知转场可以有界等待并重新识别。在允许的等待时间内仍无法确认前置页面或点击目标时，记录显式 `ERROR` 并安全停止。

### 模板资产复核规则 (Template Asset Review Rule)

圆形或小图标的模板矩形可能包含不响应点击的背景角；已通过页面/目标视觉门禁的入口优先复用 `ClickRecognizedCenterAction` 点击当前有效识别框中心，并确认后继页面。共享留言箱到星级好友导航和幸运时刻弹窗处理的取证、点击与关闭契约见 `docs/ui-conventions.md`；新增相关任务须复用这些门禁，不能假定好友入口直接到列表或复用其它活动的关闭模板。

任何由 AGY、脚本或人工截图生成、将用于 `TemplateMatch` 的模板，在进入正式 Pipeline 前必须由主 Agent 完成以下复核：

1. 同时查看模板图与其来源完整截图，确认目标在真实页面中的上下文；
2. 区分固定 UI 元素与随机/动态内容（游动的鱼、粒子、数字、倒计时、背景动画、活动装饰等）；
3. 模板应紧密裁剪到固定且可复现的目标本体，尽量排除圆框外背景、邻近控件和动态元素；
4. 亲自打开最终 PNG 检查裁剪结果，不能只依据 AGY 的文字说明或坐标报告；
5. 若无法可靠判断某个像素区域是否固定、可复现，立即停止采用该模板并请用户判断，禁止带着不确定性继续接入流程。
6. **点击/识别哪里，就从哪里的真实页面状态截图**：不得因为两个控件肉眼看起来相似，就复用另一页面、另一尺寸或另一状态下裁出的模板。即使图案主体相同，缩放、外框、阴影和抗锯齿差异也会导致 TemplateMatch 失效；主页面图标、展开选择器图标、选中态图标必须分别取证、分别验证。

### Maa Pipeline 正则规则 (Maa OCR Regex Rules)
- **Maa OCR expected 字段按正则表达式解析**：任何出现在 `expected` 字段中的文本均会被 MaaFramework 底层作为 `std::regex` 编译校验。
- **括号与特殊字符约束**：若匹配内容含有正则特殊字符（如 `()`, `[]`, `{}`, `.`, `+`, `*`, `?`, `^`, `$`, `|`），必须在 JSON 中进行双反斜杠转义（如 `\\(`），或优先选取不含特殊字符的稳定中文语义关键词（例如优先匹配"刷新体力"而非"0(0点刷新体力)"）。
- **静态强校验约束**：单个节点的正则语法错误会导致整份 Pipeline 加载校验（`PipelineChecker::check_all_regex`）失败，直接引发客户端"资源加载失败"。修改 pipeline 后务必运行 `python dev/test_pipeline_regex.py` 执行双层校验。
- **真实事故案例**：曾将 `expected: "0("` 写入 Pipeline，Maa 将 `(` 当作 `std::regex` 中未配对括号，编译抛出 `Unmatched marking parenthesis`，导致**整个 Pipeline 资源加载失败**。优先使用语义短语（如"刷新体力"）可彻底规避此类风险。

### MFA Focus 文案规则 (Focus Message Path Safety)

- Pipeline `focus` 与 `context.override_pipeline()` 动态注入的 Focus 文案不得包含半角斜杠 `/`。MFAAvalonia 会尝试把这类普通日志解析为本地文件路径，产生 `Focus 内容文件解析失败` 告警。
- 比例、并列状态和时段改用中文表达，例如“今日累计 1 次（上限 3 次）”“鱼饵或体力耗尽”“十点、二十二点”。OCR `expected`、正则和业务数据中的斜杠不受此限制。
- 修改 Pipeline 后运行 `python dev/test_pipeline_regex.py`；该门禁同时检查正则、静态 Focus 文案和 MaaFramework 资源加载。动态 Focus 由对应专项测试验证。

### Release Runtime Dependency Rule（发布运行时依赖规则）

新增 Agent 第三方依赖是高风险操作，遵守以下规则：

1. **开发机能 import 某库 ≠ 正式发布包包含该库**。嵌入式 Python 环境与开发机完全独立。
2. **Agent 新增任何第三方 `import` 时**，必须同步在 `agent/requirements-release.txt` 中声明该依赖。
3. **Windows x64 发布验证必须使用发行包自带的 embedded `python.exe`** 真实执行导入，仅检查文件存在无效。
4. **验证脚本**: `python dev/test_release_agent_imports.py`，验证 `maa`、`numpy`、`cv2` 及所有 Agent 模块完整导入。
5. **CI 硬门禁**: `verify (win, x86_64)` Job 必须在真实 Windows 上下载 artifact 并执行冒烟脚本，通过后方可发布 Release。
6. **发布阻断规定**：若开发环境依赖存在但 `requirements-release.txt` 未声明，视为发布阻断问题，不允许合并/打 tag。

**背景**：v0.4.2 因发行包 embedded Python 缺少 `opencv-python-headless`，导致 `agent/my_action.py` 顶层 `import cv2` 失败，Agent 进程退出，IPC socket 未建立，MFA 报 `Failed to LinkStart agentClient`。v0.4.3 通过上述机制修复并永久防范。

**Agent 启动日志判读**：当前 `agent/main.py` 在 `AgentServer.start_up(socket_id)` 返回后会直接打印“连接成功”再进入 `join()`；这行输出本身不足以证明客户端握手已经完成。排查启动/连接问题时必须结合客户端与 MaaFramework 日志、Agent 进程存活和实际自定义动作/识别器可用性判断，不能把单侧成功文案当作握手证据。

### Execution Environment Boundary（执行环境边界规则）

Agent 运行在用户当前活跃开发机上，以下约束必须严格遵守：

1. **Agent 只能对当前实际运行机器执行命令**，不能访问用户的其他设备（台式机、测试机等）。
2. **用户提到"另一台电脑"不等于 Agent 获得那台机器的访问权**，绝不自行安排任何跨机器操作。
3. **明确禁止**：
   - "把项目复制到台式机"
   - "去另一台电脑测试"
   - "在台式机解压 artifact"
   - 任何假设自己能在另一台机器执行命令的行为
4. **跨机器验证明确区分**：
   - **Agent-side verification**：当前开发机上可执行的验证（如 CI artifact 下载、本地 import 测试）
   - **User-side verification**：需要用户在另一台设备手动操作（如下载 GitHub Release 到台式机运行测试）
5. **优先原则**：若项目已有 CI artifact 或 GitHub Release，优先让用户直接从 GitHub 下载正式产物到目标设备，而非要求用户手工搬运整个开发目录。

### Scarce-resource Exploration（稀缺资源 GUI 探索规则）

游戏内部分操作每次机会稀缺、不可逆、有资源消耗：

**典型稀缺资源**：
- 每天一次的演出体力（乐队鱼）
- 一枚鱼饵（钓鱼）
- 一次寻宝进入机会（海獭）
- 点击后不可逆的货币/体力消耗

**金币鱼食测试例外**：廉价、普通、高级这三种金币鱼食，在视觉门禁确认标题、金币单价和鱼食袋上半部分后，购买和投放不按稀缺资源处理。详细授权见 `docs/game-knowledge.md`。顶栏钞票堆是开心宝，不能花。此例外不适用于开心宝、星星、钻石、现实付费、其它商品或限次体力。

**开发规范**：
1. 先探索到动作的**前一状态**截图/OCR/ROI，绝不先消耗再观察
2. 优先读取原始证据并使用 MaaDebugger；replay / mock / dry-run 的新增或扩展须另获授权
3. 真正消耗的操作只在**必要阶段且已充分准备**后执行
4. 一次真实机会必须同时尽量采集：screenshot、OCR 文本、bbox 坐标、页面切换时序、完整日志
5. 绝不为了"验证代码是否跑通"而反复消耗稀缺资源

### Phased Collaboration（分阶段协作规则）

**checkpoint 不等于向用户索要决定或重新授权**：主 Agent 先依据已有授权、文档、当前截图与日志完成判断；范围内的阶段检查由主 Agent 自行完成并继续执行，需要时只汇报结论。不能因为“进入新阶段”或出现“稀缺资源”字样就机械停工；先核对具体操作是否已获授权。只有自行查证后仍存在影响正确性或安全的关键歧义，或确实超出现有授权，才询问用户，并说清已查证什么、还缺什么以及为何无法自行决定。具体提问前检查见接手手册第四节。

新功能开发若满足以下任意条件，必须采用分阶段协作模式：
- 步骤多，业务机制尚不清楚
- 涉及稀缺资源
- 需要 GPT 审阅状态机设计

**分阶段模式**：
```
Step 1 探索（截图/OCR/路径）
→ 向 GPT/用户汇报
→ GPT 判断状态机/下一步
→ Step 2
→ 汇报
→ Step 3 ...
```

**Agent 自主范围**：每个 Step 内的普通技术问题（OCR ROI 调整、模板裁剪、日志分析、小型 bug、已授权的验证）Agent 可以自主处理，不需要频繁打断用户。

**需要 checkpoint 的情况**：
- 进入新的业务阶段
- 即将消耗稀缺资源
- 状态机设计存在重大歧义
- 发现与预期行为显著不符的现象

### CustomAction / CustomRecognition 实现规范

- 同一视觉目标的启动恢复与正常执行优先复用已有 Pipeline 识别节点，Python 通过 `context.run_recognition(node, current_frame)` 读取同帧结果；不要另维护一份模板路径、ROI、阈值或在轮询中重复解码模板。更换实现须对真实正负帧核对命中与坐标，不能只靠模拟流程证明等价。
- CustomAction 的等待和输入边界须检查停止：等待期间、截图返回后、下发点击或滑动前、写入完成状态前均要核对 `tasker.stopping/running`。经过时长使用单调时钟；按日期或时刻调度仍使用日历时间，不机械替换。此检查不能中断已经进入原生层的阻塞调用，不宣称解决原生挂死。
- **必须显式返回 `True` / `False`**（Action）或 `RectType | None`（Recognition），不能靠 Python 默认返回 `None`。
- `custom_action_param` 和 `custom_recognition_param` 可能收到字符串 `"null"`（Pipeline 未配置参数时），必须通过 `agent/param_utils.py` 的 `parse_dict_param()` 安全解析，不能直接 `json.loads()`。
- 所有新增 Action/Reco 均需统一走 `param_utils` 工具函数，防御 null、空字符串、类型错误等边界情况。
- **CustomRecognition 副作用与幂等性规则（Recognition Side-Effect & Idempotency Rule）**：MaaFramework 在父节点等待期间评估 `next` 候选列表时，每一帧都在高频轮询候选节点的 `recognition`（单秒可达数十次）。因此**绝对不能把“Recognition 被调用一次”等价为“业务事件发生一次”**：
  - **默认职责**：Recognition 默认应只做画面分析、特征检测与条件判断；
  - **禁止累计一次性业务事件**：严禁在可能被重复评估的 Recognition 中直接累计“完成轮数、奖励次数、资源消耗次数”等一次性业务事件（如手机看广告事故中的 `completed_cycles += 1`）；
  - **一次性业务副作用归属**：此类业务状态变更与计数必须优先放在节点真正命中并激活后执行的 `CustomAction` 中，且在循环或可能重入的流程中辅以幂等状态锁（如 `reward_recorded`）防重；
  - **有状态 Recognition 的幂等要求**：若 Recognition 因计时器、画面缓存、防卡死停滞检测、调度器判断等系统机制必须维护内部状态（如 `CheckScreenStallReco`、`CheckStarfishTimerReco`、`CheckPatrolTimerReco` 等），其状态写入必须具备幂等性，确保在同一画面或同一等待阶段被连续重复评估时，绝不重复制造新的业务事件或破坏调度状态。严禁将所有 Recognition 机械式要求为无状态纯函数。
- **引用完整性门禁**：修改 Pipeline 或 Agent 后**必须**运行 `python dev/test_agent_registration_refs.py`，保证 Pipeline 中所有引用的 `custom_action` / `custom_recognition` 均在 Agent 中存在对应注册，禁止悬空引用。
- **观测与日志非阻断原则**：观测/日志逻辑不应成为关键业务流的必经 CustomAction，除非该 Action 本身承担必要状态变更。避免因日志动作未注册或回调异常而阻断核心导航。

### GitHub In-App Auto-Update Contract (程序内原生自动更新契约)

MaaHappyFish 采用 MFAAvalonia 原生支持的二合一整包（UI + MaaFW + Agent + Python + Resource）程序内自动更新机制：

1. **配置格式契约**：
   - `interface.json` 中的 `github` 字段必须为纯文本 URL（如 `"github": "https://github.com/zhimaheiye/MaaHappyFish"`），严禁末尾斜杠，严禁写成 markdown 链接格式 `[https://...]`。
   - 三份 `interface.json`（`assets/`、`client/`、`client_avalonia/`）必须保持版本号与内容字节级完全一致。
2. **整包原子覆盖契约（Full Package Update）**：
   - 发行包包含根目录核心应用文件（`MaaHappyFish.exe`、`MFAAvalonia.dll`、`MaaFramework.dll` 等），触发 MFA 的二合一整包覆盖机制（`ContainsCoreApplicationFiles`）。
   - 第一阶段清理旧 `resource/` 与 `agent/` 并覆盖至数据目录；第二阶段覆盖安装目录中的所有程序与 `python/` 环境文件。
   - 运行中的启动文件通过热替换重命名为 `.backupMFA` 并自动重启生效。
3. **用户配置非破坏性契约（Non-Destructive User Config）**：
   - 用户的本地设置（`config/`、`logs/`、`debug/`、设备连接与绑定状态）受保护，更新流程绝不覆盖或擦除。
4. **CI 门禁与发布防线**：
   - 静态校验脚本 `dev/test_update_contract.py` 纳入本地与 CI 硬门禁，发版前必须 100% 通过校验。
   - 资产匹配确保兼容 `\b(?:win|windows)-(?:x64|x86_64)\b` 规则，发布资产命名保持 `MaaHappyFish-win-x86_64-v*.zip`。

### Tool Boundaries & Environment Protection (工具职责边界与环境保护硬规则)

在执行复合型自动化与协同任务时，必须严格区分工具的物理定位与控制边界，**严禁跨界越权操作**：

1. **FastCTX（命令行环境辅助）**：
   - 任务涉及查看代码、执行终端命令、编译、测试、Git 操作或环境检查时，**优先考虑使用 FastCTX**；
   - 避免大量零散命令导致上下文丢失；若连续出现命令失败，必须立即停下重新检查工具选择，严禁盲目重复重试。
2. **maa-mcp（Android 模拟器与游戏客户端专控）**：
   - 唯一职责是操作 Android 模拟器 / 游戏客户端（截图、点击、输入、滑动、OCR、MaaFramework 调试）；
   - **严禁使用 maa-mcp 或 ADB 窥探/控制 Windows 物理窗口、枚举 Windows 应用、操作浏览器或桌面软件**；
   - **ADB 绝不等于 Windows 窗口管理工具**，严禁使用 ADB 查询电脑窗口或查找浏览器。
3. **Kimi 插件（GPT 协作通信通道）**：
   - 用户提供目标浏览器窗口与 GPT 对话链接时，**必须且只能新建 Agent 专用浏览器页面**（`navigate` with `newTab: true`, `group_title: agent:...`）；
   - 必须核验返回的专属标识（`tabId` 与 `agent:` 标签组），确认工作上下文与用户页面物理隔离；
   - **严禁使用 `active: true` 借用用户当前活跃标签**，绝不切换用户正在看的页面，绝不修改用户网页状态；
   - 未检测到 Agent 专属标识时，严禁将当前页面当作工作页面，必须重新建立或向用户汇报。
4. **用户环境保护原则（电脑非纯测试机）**：
   - 任何操作前执行“三确认”：确认操作对象、确认当前窗口、确认当前设备；
   - 发现连续失败、环境不确定或工具异常时，立即触发熔断，停止执行，向 GPT/用户汇报后依规恢复。

### v1.0.0 完结里程碑触发门禁 (Milestone Trigger Gate: v1.0.0 Only)

- **唯一触发条件**：当且仅当本项目版本号正式推进至 **`1.0.0`**（即工具 1.0 版本正式完结发版）时，才触发执行本地文档 `docs/v1.0-rednote-lottery.md` 中的小红书抽奖活动流程。
- **严格禁止提前触发**：在版本号未达到 `1.0.0`（例如处于当前所有 `0.x.x` 阶段）时，任何 Agent 或自动化工作流**绝对不得提前触发、引用或执行该文件**。
- **本地私有文档约束**：该文档在 `.gitignore` 中标记为维护者本机私有文件。若文件在当前工作区不存在，严禁自行猜测或造假生成抽奖流程，只能报告本地文档不可用。
