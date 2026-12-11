# 客户端图标与任务面板

发布安装脚本使用项目 `happyfish.ico` 生成安装目录的 `Assets/logo.ico`，供 MFAAvalonia 客户端显示项目图标；开发客户端同步方式见 `tools/sync_dev_client.ps1`。

2026-09-15 已完成项目图标接入，并将图标变更纳入发布工作流触发条件。当次完成代码级验证，未做客户端 UI 测试。

## 两个图标通道

图标有两套来源，改其一不会影响另一个：

- **运行时图标**（托盘、MFA 界面左上角）：读安装目录的 `Assets/logo.ico`，由发布安装脚本从 `happyfish.ico` 生成；
- **资源管理器 / 快捷方式图标**：读 exe 文件内嵌的 PE 图标资源，只换 `logo.ico` 不会改变它们，必须在打包阶段把图标写进 `MaaHappyFish.exe`。

打包阶段的嵌入路径（当前实现，以 HEAD 为准）：

1. `tools/embed_exe_icon.py`：先在 `tools/.icon-patch/`（已 gitignore）内 `npm install resedit`，再调用 node 脚本重写 exe 的 PE 图标资源；
2. `tools/set_exe_icon.mjs`：用 resedit 把 `happyfish.ico` 的全部图标组替换进 exe，使资源管理器与快捷方式显示项目图标；
3. `dev/test_update_contract.py` 断言上述工具存在，且 CI verify job 会检查发行包 `bundle/MaaHappyFish.exe` 确实内嵌了 `happyfish.ico` 的图像 payload，防止打包时漏嵌。

`happyfish.ico` 应包含多尺寸图像（16/32 等），保证资源管理器小图标与托盘显示清晰。

## 自动化任务面板

本项目的定制桌面客户端在首页左栏的任务列表上方提供「开心水族箱自动化任务」。通过「启动时」和「结束后」选择当前实例的队列行为。两个下拉框和「设置 → 启动设置」使用同一个设置模型，包括各控制器的结束选项、实例切换及运行期间的禁用规则。定时触发时间仍在定时设置中配置。

官方 MFAAvalonia v2.16.0 的首页只有五张卡片。它使用 `mfa_layout.json`，任务列表占满左栏。定制客户端使用独立的布局标识与 `assets/resource/mfa_layout_start_end.json`，默认将左栏前两行给操作卡片，后六行给列表。两种客户端分别保存首页布局。

### 从官方源码重建本机定制版

基线为官方 v2.16.0，提交 `b27ee67894970816cb0c73ec727e4437fc58c80e`。在该版本的干净源码目录应用本仓库的补丁，然后使用 .NET 10 SDK 构建。以本机 Windows x64 开发目录为例：

```powershell
git apply D:/happyfishgame/tools/mfa/task-start-end.patch
dotnet restore MFAAvalonia/MFAAvalonia.csproj -r win-x64 --configfile MFAAvalonia/NuGet.Config
dotnet build MFAAvalonia/MFAAvalonia.csproj -c Release -r win-x64 --no-restore
```

退出开发客户端后，将构建输出中的 `MFAAvalonia.Core.dll` 替换到同一官方基线的 `client_avalonia/libs/`。开发客户端的资源目录已链接到本仓库。当前发行工作流仍组合官方预编译客户端，更新至官方整包后需要重新核对基线并构建补丁。

2026-11-22 已完成 Windows x64 Release 编译和本机安装。已核对新旧程序集的标识与引用一致、编译后的任务页包含卡片及启动设置绑定、安装文件与编译产物 SHA256 一致。首页显示和切换选项后的实际保存效果待客户端打开后验证。本机保留了替换前的单个原版文件 `temp/mfa-dashboard-official-v2.16.0.dll`，便于回退。
