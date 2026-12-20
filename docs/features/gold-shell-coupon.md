# 兑换金贝壳券自动化 (docs/features/gold-shell-coupon.md)

2026-10-07：Focus 文案“兑换获得/结算弹窗”改为“兑换获得或结算弹窗”，避免 MFAAvalonia 路径解析告警；门禁、点击与返回链不变。代码级验证完成，本次未操作 MFA/模拟器。

## 一、功能定位

“兑换金贝壳券”(`GoldShellCouponTask`) 是开心水族箱贝壳体系下的常驻自动化子功能。支持从鱼缸 1/2 贝壳入口、鱼缸 3、鱼缸选择器或贝壳分类页就地启动。鱼缸 3 没有贝壳入口，须先识别鱼缸编号、切回鱼缸 1 并确认页面，才能点击入口。进入金贝壳页面后检查右上角“兑换”按钮；点击兑换后必须经过兑换后状态验证（按钮消失或结算弹窗）；若经多次复核无可兑换或今日已兑换，则作为正常完成分支退出；随后通过两级状态驱动返回安全回到主鱼缸。

> 金贝壳主页使用用户提供的 `金贝壳_识别.png`（ROI `[515, 360, 232, 195]`）作为正向门禁。仅有左上角返回按钮不能当作金贝壳主页，避免海星宠物页误判。

该功能既可作为独立任务（`GoldShellCouponTask`）运行，也可作为子任务接入【日常收尾】(`DailyRoutineTask`) 串行容器。

## 已完成问题记录

- 2026-11-17：15:49 原生日志显示绿勾匹配得分 0.921472，识别框 `[793,449,64,64]`，实际点击 `(816,450)` 落在框的上沿，随后画面仍为扣券确认。`StopTask` 又使 `DailyRoutineTask` 被标为成功。改为兑换正文与绿勾同帧命中才点绿勾中心，点击后最多等待 5 秒，仍无法确认结果则返回 FAILED。独立入口和日常进入本步骤时均可从已打开的确认弹窗接手，只识别到正文时安全失败。15:51 的后续日志走的是未识别到兑换按钮的回缸分支，无法据此确认 15:49 的点击生效。
- 本次使用 MaaDebugger 1.20.1 和 MaaFramework 5.12.3 检查用户截图中的游戏预览。裁出并还原到 1280×720 后，正文置信度 0.988537，绿勾模板 0.924769，组合门禁命中绿勾框 `[796,449,64,64]`。金海豚局内、乐队鱼确认和普通开贝壳三张画面均未通过该门禁。322 条正则、1005 个节点的原生资源加载和 Agent 注册引用通过。实机兑换及结算待自然验证。
- v0.8.2 发布时已同步 `dev/test_gold_shell_coupon.py` 和 `dev/test_daily_routine_scheduler.py`。独立任务和日常入口都先检查完整确认弹窗，再检查仅有正文的失败分支，最后判断底层页面。金贝壳专项还检查确认后等待超时进入 `GoldShellCouponExchangeVerifyFailed`，由 `FailTaskAction` 向调用方报告失败。
- 2026-09-16：点击兑换后出现消耗确认对号时，右上角兑换按钮仍在是正常状态；旧逻辑把它当作未生效并停止。已补对号、太好了结算及两次返回，并使用金贝壳专属模板排除海星宠物页。代码级验证完成，实际兑换闭环待自然复测。
- 2026-09-28：12:30:19~20 日志确认鱼缸 3 无贝壳入口，已补编号门禁切回鱼缸 1；12:38:44~45 已在 1 缸，但入口单帧匹配只有 0.545，旧路由立即停止。已在主鱼缸门禁下等待 700ms 并最多重新识别 12 次，不降低阈值或盲点。专项 10 项、Pipeline 资源及 Agent 引用代码级通过，本次未做 MFA/模拟器交互。

---

## 二、Start Contract (步骤可恢复设计)

严格遵守“当前真实截屏判定阶段”与安全降级原则：

```text
GoldShellCouponTask -> GoldShellCouponRouter
                         ├─ 阶段 4: 已打开扣券确认弹窗 -> 同帧确认正文和绿勾 -> 点绿勾中心
                         ├─ 阶段 3: 已在金贝壳主页 (GoldShellCouponVerifyGoldPage / 金贝壳_识别.png)
                         ├─ 阶段 2: 已在贝壳分类页 (GoldShellCouponVerifyCategoryPage) -> 点击进入金贝壳
                         ├─ 阶段 1: 鱼缸 1/2 有贝壳入口 -> 点击贝壳入口
                         ├─ 鱼缸 3 / 2 编号门禁 -> 展开选择器 -> 选择鱼缸 1 -> 确认鱼缸 1 -> 再识别入口
                         ├─ 鱼缸选择器已展开 -> 选择鱼缸 1 -> 确认鱼缸 1 -> 再识别入口
                         ├─ 仍在主鱼缸但入口暂不可见 -> 等待 700ms 重新截图，最多 12 次
                         ├─ 误入海星宠物页 (萌/乖/亮海星) -> 点击返回后重新走 Router
                         └─ 未知状态 -> GoldShellCouponAbort (安全停止，严禁盲点)
```

- **阶段 4（扣券确认弹窗）**：正文和绿勾同帧命中时，只点识别框中心一次，再等兑换结果。只命中正文时安全失败，避免点击弹窗背景。仅在这次兑换流程内处理结算弹窗。
- **阶段 3（金贝壳主页）**：命中 `金贝壳_识别.png`（ROI `[515, 360, 232, 195]`）后直接检查兑换按钮。
- **阶段 2（贝壳分类页）**：命中顶部 `开贝壳_误触识别.png`（ROI `[498, 80, 280, 191]`），在 `[904, 579, 108, 40]` OCR 识别点击右侧“进入”按钮。
- **阶段 1（鱼缸 1/2）**：命中 `开贝壳_入口.png`（ROI `[289, 492, 168, 139]`），点击进入分类页。
- **主鱼缸入口暂不可见**：先以 `主界面特征.png` 确认仍在鱼缸，再等待 700ms 重走入口识别，最多 12 次；该分支与绿野寻仙踪日常复用的普通开贝壳入口恢复方式一致，但加了上限。超限或主鱼缸门禁失败时安全停止，不降低贝壳入口匹配阈值。
- **鱼缸 3 / 2**：入口未命中时，先用对应的 `patrol/鱼缸*_主页面编号.png` 核实当前鱼缸，点击编号展开选择器；只在 `patrol/鱼缸1_入口.png` 命中后选择鱼缸 1，待 `patrol/鱼缸1_主页面编号.png` 再次命中才寻找贝壳入口。选择器已展开时直接从该层恢复。切缸门禁未命中安全停止；进入 1 缸后入口暂不可见可按上述方式等待重试，不用固定坐标兜底。
- **误入海星宠物页**：顶部 OCR `[萌乖亮]海星` 后点击左上角“返回”，再从 Router 重试。
- **未识别到兑换 / 误入开贝壳大章鱼页**：点击左上角返回两次回到鱼缸，经双出口继续日常收尾，不报错停止。

---

## 三、状态机流转与核心契约

```mermaid
flowchart TD
    Task[GoldShellCouponTask] --> Router{GoldShellCouponRouter 步骤恢复}
    
    Router -- 阶段4: 已打开扣券确认 --> ConfirmPopup
    Router -- 阶段3: 已在金贝壳主页 --> VerifyGold[GoldShellCouponVerifyGoldPage]
    Router -- 阶段2: 已在分类页 --> VerifyCat[GoldShellCouponVerifyCategoryPage]
    Router -- 阶段1: 鱼缸1/2有入口 --> Entry[GoldShellCouponEntry: 点击开贝壳_入口.png]
    Router -- 鱼缸3/2编号或已展开选择器 --> Switch[选择鱼缸1并确认编号]
    Switch --> Entry
    Router -- 仍在主鱼缸但入口不可见 --> Wait[主鱼缸门禁 + 700ms 有界等待]
    Wait --> Router
    Router -- 误入海星宠物页 --> Starfish[GoldShellCouponStarfishMisTouch -> 返回 -> Router]
    Router -- 未知状态 --> Abort[GoldShellCouponAbort: 安全停止]

    %% 阶段1 -> 阶段2
    Entry --> VerifyCat

    %% 阶段2 -> 阶段3
    VerifyCat --> EnterGold[GoldShellCouponEnterGold: [904,579,108,40] OCR ^进入$ 并点击]
    EnterGold --> VerifyGold[GoldShellCouponVerifyGoldPage: CheckGoldShellPageReco 专属门禁]

    %% 阶段3 兑换逻辑
    VerifyGold --> CheckExchange{GoldShellCouponCheckExchange: [1136,41,91,35] OCR ^[兑兌][换換]$}
    
    CheckExchange -- 命中兑换 --> DoExchange[GoldShellCouponCheckExchange: 点击兑换]
    DoExchange --> PostRouter{GoldShellCouponPostExchangeRouter 状态验证}
    
    PostRouter -- 先看加好友文案 --> RejectAddFriend[GoldShellCouponRejectAddFriend: 不点绿勾，改为返回]
    PostRouter -- 其次: 消耗确认对号弹窗 --> ConfirmPopup[GoldShellCouponConfirmPopup: 点击绿色勾选]
    ConfirmPopup --> PostConfirm[GoldShellCouponPostConfirmRouter]

    PostRouter -- 结算: 太好了 --> GreatBtn[GoldShellCouponGreatButton: [568,512,153,51] OCR 点击太好了]
    PostConfirm -- 结算: 太好了 --> GreatBtn
    GreatBtn --> ReturnCat[GoldShellCouponReturnCategory: 点击左上角返回]

    PostRouter -- 方案B: 出现获得/结算弹窗 --> RewardPopup[GoldShellCouponRewardPopup: 点击确定关闭]
    PostConfirm -- 方案B --> RewardPopup
    RewardPopup --> ReturnCat

    PostRouter -- 方案A: 兑换按钮已消失 --> ExchDisappeared[GoldShellCouponExchangeDisappeared: CheckExchangeDisappearedReco]
    PostConfirm -- 方案A --> ExchDisappeared
    ExchDisappeared --> ReturnCat

    PostRouter -- 5秒未确认兑换进展 --> ExchFailed[GoldShellCouponExchangeVerifyFailed: FailTaskAction]
    PostConfirm -- 5秒未确认兑换结果 --> ExchFailed

    CheckExchange -- 未命中 --> RetryExchange[GoldShellCouponExchangeRetry: 短暂延迟后再次识别兑换]
    RetryExchange -- 命中 --> PostRouter
    RetryExchange -- 仍未命中 --> NoExchange[GoldShellCouponNoExchange: 判定为无可兑换/已兑换]
    NoExchange --> ReturnCat

    %% 状态驱动两级返回
    ReturnCat --> VerifyCatAfterReturn[GoldShellCouponVerifyCategoryAfterReturn: 确认命中开贝壳_误触识别.png]
    VerifyCatAfterReturn --> ReturnTank[GoldShellCouponReturnTank: 点击分类页左上角返回]
    ReturnTank --> VerifyTank[GoldShellCouponVerifyTank: 命中主界面特征.png -> GoldShellCouponDoneAction]
    
    %% 双出口
    VerifyTank --> DualExit1[DailyRoutineReturnIfActive: active=True -> DailyRoutineDispatcher]
    VerifyTank --> DualExit2[DailyRoutineStandaloneDone: active=False -> 正常退出]
```

---

## 四、核心识别参数与动作规范 (1280×720)

| 节点名称 | 识别方式 | 模板 / Expected | ROI `[x, y, w, h]` | 动作 | 说明 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `GoldShellCouponEntry` | `TemplateMatch` (0.8) | `开贝壳_入口.png` | `[289, 492, 168, 139]` | `Click` | 主鱼缸贝壳入口 |
| `GoldShellCouponRetryEntryFromMainTank` | `TemplateMatch` (0.7) | `主界面特征.png` | `[0, 200, 150, 400]` | `DoNothing` | 入口暂不可见时等待 700ms 并重走路由，最多 12 次 |
| `GoldShellCouponTank2ToPicker` / `GoldShellCouponTank3ToPicker` | `TemplateMatch` (0.85) | `patrol/鱼缸2/3_主页面编号.png` | `[40, 32, 45, 48]` | `Click` | 识别当前缸编号后展开选择器 |
| `GoldShellCouponPickerTank1` | `TemplateMatch` (0.78) | `patrol/鱼缸1_入口.png` | `[135, 10, 75, 80]` | `Click` | 仅在选择器展开时选择鱼缸 1 |
| `GoldShellCouponVerifyTank1BeforeEntry` | `TemplateMatch` (0.85) | `patrol/鱼缸1_主页面编号.png` | `[40, 32, 45, 48]` | `DoNothing` | 切缸后确认鱼缸 1，方可重新识别贝壳入口 |
| `GoldShellCouponVerifyCategoryPage` | `TemplateMatch` (0.8) | `开贝壳_误触识别.png` | `[498, 80, 280, 191]` | `DoNothing` | 贝壳分类页门禁（粉色小章鱼特征） |
| `GoldShellCouponEnterGold` | `OCR` | `^进入$` | `[904, 579, 108, 40]` | `Click` | 分类页右侧金贝壳“进入”按钮 |
| `GoldShellCouponGoldPageIdentity` | `TemplateMatch` (0.8) | `金贝壳_识别.png` | `[515, 360, 232, 195]` | `DoNothing` | 金贝壳主页正向识别模板 |
| `GoldShellCouponVerifyGoldPage` | `Custom` | `CheckGoldShellPageReco` | 必须命中 `金贝壳_识别.png` | `DoNothing` | 金贝壳主页专属门禁（排斥分类页/海星页） |
| `GoldShellCouponGreatButton` | `OCR` | `^太好了$` | `[568, 512, 153, 51]` | `Click` | 点完对号后的结算按钮，点击命中文字后再两次返回 |
| `GoldShellCouponCheckExchange` | `OCR` | `^[兑兌][换換]$` | `[1136, 41, 91, 35]` | `Click` | 右上角兑换按钮（兼容繁简体） |
| `GoldShellCouponExchangeRetry` | `OCR` | `^[兑兌][换換]$` | `[1136, 41, 91, 35]` | `Click` | 兑换按钮重试节点 |
| `GoldShellCouponPostExchangeRouter` | `DirectHit` | - | - | `DoNothing` | 兑换后先排除加好友文案，再识别确认对号 |
| `GoldShellCouponRejectAddFriend` | `OCR` | `不是你的好友\|加他为好友\|加好友邀请已经发出` | `[250, 140, 820, 400]` | `DoNothing` | 画面是加好友提示时不点绿色勾选，改为返回分类页 |
| `GoldShellCouponConfirmText` | `OCR` | “兑换金贝壳券需要消耗”（兼容繁简混排） | `[505, 292, 426, 78]` | `FailTaskAction` | 用作绿勾的前置识别；在启动路由中单独命中时安全失败 |
| `GoldShellCouponConfirmPopup` | `And` | 确认正文和 `绿色勾选按钮.png`（0.8） | 绿勾 `[751, 404, 153, 150]` | `ClickRecognizedCenterAction` | `box_index: 1` 取绿勾框。此时右上角兑换按钮仍可见 |
| `GoldShellCouponPostConfirmRouter` | `DirectHit` | - | - | `DoNothing` | 点完对号后再核实结算弹窗或兑换按钮消失 |
| `GoldShellCouponRewardPopup` | `OCR` | `^(确定\|確定\|恭喜\|获得\|獲得\|奖励\|獎勵)$` | 全屏 | `Click` | 方案 B: 结算获得弹窗关闭 |
| `GoldShellCouponExchangeDisappeared` | `Custom` | `CheckExchangeDisappearedReco` | `[1136, 41, 91, 35]` | `DoNothing` | 方案 A: 兑换按钮消失确认 |
| `GoldShellCouponExchangeVerifyFailed` | `DirectHit` | - | - | `FailTaskAction` | 等待兑换进展或结果超时后，向独立任务或日常返回 FAILED |
| `GoldShellCouponReturnCategory` | `OCR` | `返回` | `[0, 0, 189, 146]` | `Click` | 第 1 次返回：从金贝壳页返回分类页 |
| `GoldShellCouponVerifyCategoryAfterReturn` | `TemplateMatch` (0.8) | `开贝壳_误触识别.png` | `[498, 80, 280, 191]` | `DoNothing` | 中间状态门禁：确认退回分类页后方可下发下一点击 |
| `GoldShellCouponReturnTank` | `OCR` | `返回` | `[0, 0, 189, 146]` | `Click` | 第 2 次返回：从分类页返回主鱼缸 |
| `GoldShellCouponVerifyTank` | `TemplateMatch` (0.7) | `主界面特征.png` | `[0, 200, 150, 400]` | `Custom` (`GoldShellCouponDoneAction`) | 确认真正回到鱼缸后标记完成并推进队列 (带幂等防护) |

---

## 五、关键业务设计与防御策略

### 1. 金贝壳主页专属门禁 (`CheckGoldShellPageReco`)
严禁单独使用通用返回按钮作为金贝壳门禁。`CheckGoldShellPageReco` 采用双向验证：
- **严格正向验证**：必须命中 `金贝壳_识别.png`（ROI `[515, 360, 232, 195]`）；
- **严格负向排斥**：检测到贝壳分类页小章鱼、进入按钮或主鱼缸特征时返回 `None`；
- **海星宠物页**：只有返回按钮、没有金贝壳模板时不得过门。命中 `[萌乖亮]海星` 后点击返回，再从 Router 重试。

### 2. 兑换后结果验证 (`GoldShellCouponPostExchangeRouter`)
严禁点击“兑换”后仅靠 `post_delay` 就假定成功并返回。点击后流入状态验证路由器：
- **优先：消耗确认对号** (`GoldShellCouponConfirmPopup`)：实机正文为“兑换金贝壳券需要消耗25个贝壳券，是否继续呢？”。正文与绿色对号同帧命中才点击绿勾中心。此弹窗出现时右上角“兑换”按钮依然存在；
- **结算：太好了** (`GoldShellCouponGreatButton`)：点完对号后，在 `[568, 512, 153, 51]` OCR 点击“太好了”，再执行两次返回；
- **方案 A (按钮消失)**：点完对号后再通过 `CheckExchangeDisappearedReco` 核实 `[1136, 41, 91, 35]` 兑换文字已消失；
- **方案 B (结算弹窗)**：通过 `GoldShellCouponRewardPopup` 捕获并关闭获得/结算弹窗；
- **异常熔断 (`GoldShellCouponExchangeVerifyFailed`)**：两个结果路由均以 `on_error` 接入失败节点，最多等待 5 秒。点击失败或超时均由 `FailTaskAction` 报告 FAILED，不重复提交确认。

### 3. 未识别到“兑换”时的语义收紧
- 只有在金贝壳主页专属门禁成立 + 多次复核均无兑换按钮时，才流转到 `GoldShellCouponNoExchange`，正常结束并安全返回鱼缸。

### 4. 两级状态驱动返回（杜绝盲点连续穿透）
- 第 1 次点击返回后，必须由 `GoldShellCouponVerifyCategoryAfterReturn` 重新命中 `开贝壳_误触识别.png` 确认回到分类页；
- 确认分类页后，才执行第 2 次返回点击；
- 最后必须由 `GoldShellCouponVerifyTank` 命中 `主界面特征.png`，杜绝半途退出导致后续任务失步。

### 5. DoneAction 幂等防护与双出口路由
- **幂等防护**：`GoldShellCouponDoneAction` 检查 `step == "GOLD_SHELL_COUPON"` 且 `status != "DONE"`，重复触发或断点重试时忽略，防止 `queue.pop(0)` 导致调度队列异常弹出；
- **日常收尾中 (`active=True`)**：更新状态并安全推进下一任务，流转回 `DailyRoutineDispatcher`；
- **独立运行时 (`active=False`)**：不触碰调度队列，通过 `DailyRoutineStandaloneDone` 正常退出。
