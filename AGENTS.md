# Repository Instructions

## Current Baseline
- ImageViewer 是独立、完全自包含的 Windows 图片查看器（WPF，.NET Framework 4.7.2，x64）：以单个图片路径为命令行参数打开看图窗口，可多开，关闭窗口即退出。
- 本仓库不引用 ImageDataViewer 的任何项目、程序集或数据；日志写入 `%AppData%\ImageViewer\Logs\`，用户配置（窗口状态/首启偏好）写入 `%AppData%\ImageViewer\settings.config`；旧 exe 旁配置在首次运行时迁移。

## Commands
- Build: `tools\build.ps1 [-Configuration Debug|Release]` → 产物 `build\<Configuration>\ImageViewer.exe`
- Run: `tools\run-app.ps1 [-NoBuild]`（先停旧实例、构建、再启动）
- Test (all): `tools\test.ps1`（默认 `--no-build`，直接跑已构建产物）
- Test (build first): `tools\test.ps1 -Build`
- Single test: `tools\test.ps1 -Filter <class-or-method> [-Build]`
- Release: `tools\release.ps1 [-Tag vX.Y.Z] [-CreateTag]` → ZIP + Inno Setup `dist\ImageViewer-<version>-win-x64-setup.exe`（需安装 Inno Setup 6 并提供 `ISCC.exe`）
- 无独立 lint/typecheck；编译检查即 `dotnet build`（已由 `tools\build.ps1` 包装）

## Architecture
- 应用项目 `ImageViewer.csproj` 位于仓库根，源码平铺在同级目录：`Views`（窗口与视图模型：查看器 / 复制到 / 设置）、`Services`（解码、文件关联、浏览扫描、复制）、`Imaging`（视口解码管线）、`Runtime`（日志抽象与实现、路径、配置）；测试在 `tests\`。
- 入口 `App.xaml.cs` 的 `OnStartup`：先处理首启「设为默认查看器」引导，再按命令行参数打开 `ViewerWindow`（无参数则打开空白窗口）。
- 图片枚举只扫描图片所在目录的直接子项（白名单 jpg/jpeg/png/bmp，非递归，资源管理器式自然排序）：`Services\ViewerImageDirectoryScanner.cs`。
- 全部 UI 使用 WPF UI（`Wpf.Ui`）自带控件及其隐式样式；查控件 API 读本地源码 `C:\Users\wtg\Desktop\agent\wpfui-4.3.0`，不要凭记忆猜属性名。
- CI：推送 `v*` tag 触发 `.github/workflows/release.yml`，版本号解析自 git tag。

## Workflow
- 开发请求先通过 skill 工具加载 `using-lazy-flow` 分级：`tiny`（文案/样式/小修复/局部优化，可跨文件不改契约；重要代码必须聚焦测试，不审查；三行记录到 `docs/changes/tiny-log.md`）/ `patch` / `full`（仅共享契约/架构级重组/数据迁移/高不确定，双轴审查）。行为变更优先 TDD。
- 实现、修复、重构、依赖选型与审查前加载 `lean-check`（`leanMode` 非 off 时）：保持最小正确 diff，优先复用与原生能力。
- full 变更实现默认 inline，仅任务可并行或需隔离上下文时按 `subagent-dev` 派发子代理；主控负责验证、审查与收尾。
- 界面/GUI 变更必须先给文字 UI 草图；复杂界面可升级为单文件 HTML demo；禁止截图、建议截图或生成截图证据，验收由用户自行启动程序目视确认。
- 声明完成前在当前轮运行相关验证命令并读取输出；推送前只跑本次改动相关的最小命令，禁止惯性全量。
- 仅当存在真实、长期值得记录的取舍时才写 `docs/adr/` 决策记录。

## 日志
- 所有行为变更必须评估并列出日志点（事件 + 级别 + 上下文）；外部边界、异常/降级/重试、状态转换、启动关闭、用户可见结果必须落地。优先用仓库已有 logger（`Diagnostics.Sink` / `AppLogging`，底层内置 `FileLogSink`，写 `%AppData%\ImageViewer\Logs\yyyy-MM-dd.log`），文案随仓库惯例（英文）。缺日志视为未完成。
- 级别：异常/失败 = `Error`/`Fatal`；关键路径 = `Warn`；诊断 = `Info`/`Debug`。禁止敏感数据、循环刷屏、无信息占位日志。
- 最低级别可在设置窗口切换，持久化在 `%AppData%\ImageViewer\settings.config` 的 `Logging.MinimumLevel`；缺失/非法回落 `Error`。

## 代码注释
- 注释用中文；默认不写，但关键处必须有注释（非显然意图/不变量/边界/反直觉分支/公共契约）；禁止执行过程叙述、复述代码、变更史。

## 文档层级
- 每个事实只有一个家：决策 → `docs/adr/`；行为契约 → `docs/specs/`；术语 → `CONTEXT.md`；需求确认 → `docs/changes/<change>/proposal.md`；变更过程 → `docs/changes/`；tiny 记录 → `docs/changes/tiny-log.md`；常设规则 → 本文件。别处引用用相对路径，不粘贴副本。

## 变更日志
- 仓库根 `CHANGELOG.md` 是唯一变更史入口；其他文档只写当前状态。
- 结构：`## 未发布`（进行中）+ 版本段 `## vX.Y.Z`（最新在上），分类用「新增 / 改进 / 修复 / 移除」，无内容不写该分类。
- 每条写用户可观察的行为变化；不写 commit hash、文件名、内部实现、纯重构与格式化。
- 任何行为变更（含 tiny）完成时追加；同一变化只出现一次；发布时把「未发布」改为版本号。

## 用户手册
- 手册源文件：仓库根 `ImageViewer-Help.html`；随包文件：`ImageViewer-使用手册.pdf`，由构建脚本用本机 Edge/Chrome 无头打印生成，不入库。
- 应用内帮助入口打开随包 PDF；不重复实现应用内富文本帮助。
- 打印用彩色，背景改白、前景与边框保留；示意图标注“界面示意图，非截图”。
- 写作按 `help-manual` 技能（任务导向、控件名回实现核对、每节 ≤150 字、验收清单）。
- 既有 `*-使用手册.html/pdf` 保持原样，不迁移。

## 内容规范
- 注释、文档、界面文案中禁止写：需求来源、用户原话、开发过程、AI 自述、提示词残留、需求/工单编号，以及“用户要求”“根据需求”“AI 生成”“本文档旨在”“本手册不讲……”“本页面用于……”等元话语。
- 注释：只写约束、原因、边界、风险；TODO 必须带 issue。
- 文档：只写适用对象、前置条件、步骤、预期结果、异常处理。
- 界面：只写状态、动作、结果、错误原因和下一步。
- 需求背景放 issue/ADR/PR，不得进入用户可见内容和普通注释。

## Gotchas
- 构建产物在仓库根 `build\<Configuration>\`（csproj 覆写了 `OutputPath`），不是 `bin\`。
- 运行中的 ImageViewer 会锁住 `build\<Configuration>`；所有脚本构建前会先停止 `ImageViewer` 进程。
- `tools\test.ps1` 默认**不**构建（`--no-build`）；改完代码要跑测试必须加 `-Build`，否则测的是旧产物。
- 测试项目 `ImageViewer.Tests` 通过 `InternalsVisibleTo("ImageViewer.Tests")` 访问 `ImageViewer` 的 internal 成员。
- 应用 csproj 在仓库根，SDK 默认 glob 会递归吸入 `tests\**`，已在 `ImageViewer.csproj` 用 `Compile/Page/ApplicationDefinition/None Remove="tests\**"` 排除，勿删。
- 用户设置写入 `%AppData%\ImageViewer\settings.config`；旧版本 exe 旁 `ImageViewer.exe.config` 只用于首次启动迁移；csproj 保持 `GenerateSupportedRuntime=false`，勿改回。
