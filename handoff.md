# Pixelmatch SSIM 进度与交接

最近更新为北京时间 2026-11-30。维护分支为 `codex/local-gaussian-ssim`。目前按个人兴趣维护，以下赛事排期作为历史记录。

申报方向为“已有项目维护”，已通过报名初审，走季度优秀社区项目评选路径。章程第 5.2 节列出社区项目参与季度评选的流程，第六章将 150 元启动支持与 350 元完成支持列为新生态项目建设的基础共建激励。当前赛道无需新项目的月度验收，也不计入这 500 元支持。第二赛季度为 2026 年 11 月至 2027 年 1 月，具体评选安排以组委会通知为准。[正式章程](https://bxup9uklfcb.feishu.cn/wiki/Dx4Bwd6D1i3GfHkajQCcF7SznEd) · [十一月赛程](https://moonbitlang.github.io/Hackathon2026/)

| 内部计划 | 工作 | 状态 |
| --- | --- | --- |
| 11 月 6 日 | 确认报名初审结果，定下 CLI 首版范围 | 报名初审通过，CLI 范围已定 |
| 11 月 7 日 | 接入 GitHub 三后端和 CLI 自动验证，记录远端证据 | 手动触发和 push 触发均已验证，6 个作业全部通过 |
| 11 月 8 日 | 整理成果说明，汇总贡献、复现与质量证据 | 草稿、链接与时间核对、新目录复现均已完成 |
| 11 月 10 日 | 核对维护赛道规则，将成果说明改为季度评选材料 | 已按章程纠正赛道流程及奖励口径 |
| 11 月 9–13 日 | 按生产使用场景验证文件输出、并发运行、异常输入和资源边界 | 11 月 10 日完成写盘和并发，11 月 11 日完成异常输入和两档大图实测 |
| 11 月 9–11 日 | 两张 PNG → 局部 Gaussian SSIM → PNG 相似度图与 JSON | 11 月 6 日完成首版与本地验证 |
| 11 月 12–13 日 | 从公开 Fork 干净克隆复现 README 示例，保留输入、输出与测试证据 | 11 月 6 日完成 CLI 样例，11 月 12 日完成 TodoMVC 两组对照 |
| 11 月 11 日 | 用浏览器界面截图并排展示上游像素差异与 SSIM 相似度图 | TodoMVC 两个受控场景已完成并可复现 |
| 11 月 12 日 | 更新 Issue #6 的英文评论草稿，明确建议的评审范围 | 草稿已更新，待参赛者审阅 |
| 11 月 16–20 日 | 汇总专项结果，核对上游来源与许可证，整理展示版本 | 工程自查和截图案例已汇总 |
| 11 月下旬起 | 留意第二赛季度评选安排，按通知更新材料 | 具体评选安排待组委会通知 |

日期为内部排期。季度评选按组委会通知执行。

## 季度评选材料与工程证据

下表沿用初审邮件提及的四个维度组织工程证据。季度评选的具体标准与材料要求以对应通知为准。

| 展示维度 | 仓库证据 | 状态 |
| --- | --- | --- |
| 项目完成度 | `src/ssim.mbt`、PNG CLI、README 命令、`examples/ssim-cli/` 输入与参考输出 | 本地与干净克隆已验证，首版 CLI 使用 Node.js 与默认窗口 |
| 代码质量 | 三后端库测试、独立数值验证、CLI 端到端测试、GitHub Actions 日志 | 已验证写盘、并发、异常输入及两档大图的单进程运行 |
| 开源合规性 | Apache-2.0 `LICENSE`、README 上游与 Issue 链接、`moon.mod` 依赖声明 | 来源与许可证已列明 |
| 与 MoonBit 生态相关性 | 纯 MoonBit SSIM 与命令行流程、复用 `mizchi/image`、对接上游 Issue #6 | 实现与来源可追溯 |

11 月实际新增功能提交为 `06d88af`，时间为北京时间 2026-11-06。P0 原始时间与验证记录见历史报告。上游协作与季度评选进展按后续实际结果记录。

季度评选材料已汇总上述证据、历史时间、工具链要求和首版限制。[季度评选材料](docs/acceptance-2026-11.zh-CN.md)

## 生产使用场景自查

2026-11-08，参赛者要求按生产使用标准检查项目，并提供另一位参赛者因并发写盘竞态退回的案例，作为风险参考。该案例涉及多个账号并发登录和临时文件重命名失败。下面的检查是本项目的工程自查，范围以 PNG CLI 的实际行为为准。

| 场景 | 当前证据 | 下一步验证 |
| --- | --- | --- |
| 并发运行 | 两组各 8 进程，覆盖独立路径和共享路径。Windows 连续 5 轮通过，Linux CI 通过 | 共享路径保留最后一次成功替换的完整 PNG，进程分别输出 JSON |
| 写入中断与落盘失败 | 旧版本在写入 8 字节后注入 I/O 错误会破坏已有 PNG。修复后，写入与替换故障均保留旧 PNG、报告错误并清理临时文件 | 回归用例已接入现有 CLI 测试 |
| 异常输入 | 覆盖截断 PNG、输入文件缺失、参数错误及 11×11 最小窗口。截断输入会报错并保留旧图 | 回归用例已接入现有 CLI 测试 |
| 资源边界 | Windows 单进程实测 1080p 和 4K，各三次。4K 耗时 8.01–8.80 秒，峰值最高约 1.54 GiB | 用同一脚本复测资源开销，当前数据来自合成 PNG |
| 可复现交付 | 干净克隆与远端 CI 已通过 | 每项新增场景保留命令、输入、预期、实际结果及对应修复提交 |

本轮专项自查已覆盖写盘、并发、异常输入及单进程资源消耗。TodoMVC 浏览器截图案例补充了视觉回归场景中的实际输出。[截图对照](examples/ssim-visual/README.md)

## 2026-11-30

- 为 TodoMVC 截图加入离线交互对照页。在同一位置拖动分界线，可以把基准图与变化后的截图、像素差异图或 SSIM 图对照。两个场景沿用已复现的 MoonBit 输出。[示例说明与入口](examples/ssim-visual/README.md)

## 2026-11-12

- 从公开 Fork 的 `codex/local-gaussian-ssim` 分支全新克隆并检出 `4298af3`。在 Windows 11、MoonBit CLI 0.1.20261104、moonc 0.10.20、Node.js 24.22.1 下，按案例 README 执行 `moon update` 及两次 `moon run --target js --release --deny-warn`。边框变深和文字消失两组输出共四张 PNG，均与对应参考图逐字节一致，复现后的检出状态干净。[固定版本的复现命令](https://github.com/sgy1023-crt/pixelmatch/blob/4298af3ea261b9c387fa1287265fe0f7fdaae87c/examples/ssim-visual/README.md#复现) · [该版本的 CI](https://github.com/sgy1023-crt/pixelmatch/actions/runs/42980905425)
- 上游 Issue #6 仍开放。英文评论草稿已补上可运行的 PNG CLI、TodoMVC 截图案例和公开验证证据，拟询问维护者是否先评审库 API、数值 map、测试和文档，再单独评审 CLI。草稿留待参赛者审阅。[上游 Issue #6](https://github.com/mizchi/pixelmatch/issues/6)

## 2026-11-11

- 从正常 PNG 移除文件尾的 IEND 块后，旧 CLI 仍输出成功 JSON 并替换已有 PNG。编解码依赖允许在像素数据完整时结束解析，CLI 现要求独立 PNG 以完整 IEND 块收尾。回归确认截断输入返回 1、stderr 含输入路径、stdout 为空且旧图字节保留。[修复提交](https://github.com/sgy1023-crt/pixelmatch/commit/4e5568475a1b1ec95400a890937a3ee30a1f964d) · [PNG 规范](https://www.w3.org/TR/png-3/#11IEND)
- CLI 新增 8 项端到端用例，涵盖 IDAT 和 IEND 截断、缺失输入、错误参数、11×11 通过及任一边为 10 像素时拒绝。Windows 17 项通过，POSIX 专项跳过。JS、Wasm-GC、Native 库测试各 59/59，严格检查通过。Release CLI 的 README 示例输出与仓库参考图 SHA-256 一致。
- 运行 `moon build --target js --release --deny-warn src/cmd/pixelmatch` 和 `node tools/ssim_cli_bench.mjs`。两档合成 RGBA8 PNG 各启动三次独立 Node.js 进程，覆盖解码、SSIM、编码、写盘和 JSON。1080p 中位数 1.53 秒、最高峰值 488.26 MiB，4K 中位数 8.32 秒、最高峰值 1578.72 MiB。脚本、环境、逐次数据和限制见评选材料。[端到端实测](docs/acceptance-2026-11.zh-CN.md#已记录的性能)
- 修复提交推送后自动触发 CI，6 个作业全部成功。Linux CLI 18/18 通过，包含 POSIX 专项，README 示例与参考图一致。远端示例产物保留至 2026-12-11。[远端 CI](https://github.com/sgy1023-crt/pixelmatch/actions/runs/42978699983)
- 完成 TodoMVC 浏览器截图对照。边框变深时，原有像素比较默认阈值计 0 个差异像素，阈值调至 0.02 后计 88 个，SSIM 图标出边框附近。待办文字消失时，默认像素比较计 241 个差异像素，SSIM 图在文字区域变暗，整体分数仍为 0.99576。已保存固定输入、两种输出和复现命令，并用正式 CLI 核对 SSIM 图。[案例与证据](examples/ssim-visual/README.md)

## 2026-11-10

- 核对正式章程第 5.2 节和第六章，确认“已有项目维护”走季度评选，150 元启动支持和 350 元完成支持适用于新生态项目建设。
- 更正此前根据初审邮件通用措辞制定的月度验收计划。成果说明转为季度评选材料，生产使用场景自查作为工程质量计划继续跟踪。
- 用测试进程的 I/O 故障注入复现旧 PNG 被部分写入覆盖，根因为 CLI 直接打开目标文件写入。常规 8 进程并发在旧版本的样例中通过，本轮发现的问题集中在失败后的文件状态。
- 改用目标目录中的唯一临时文件，完成写入、刷新与关闭后原子替换。输出目录需要创建和替换权限。保留符号链接所指向的路径及目标文件的基本 POSIX 权限位，其他硬链接保留原文件内容。[修复提交](https://github.com/sgy1023-crt/pixelmatch/commit/33bf45fd39c8c5c414b688e81a2a1c22c806fb24)
- 复验使用 `moon build --target js --release --deny-warn src/cmd/pixelmatch` 和 `node --test tools/ssim_cli_test.mjs`。Windows 9 项通过，POSIX 专项跳过。Windows 并发两场景各连续通过 5 轮，Linux CI 10 项全部通过，包含符号链接和权限位用例。[修复提交的 CI](https://github.com/sgy1023-crt/pixelmatch/actions/runs/42762861381)
- 本地三后端库测试各 59/59，严格检查通过，修复提交的远端 CI 共 6 个作业全部成功。README 示例的 PNG SHA-256 与参考图一致，远端生成的 `ssim-cli-demo` 产物保留至 2026-12-10。

## 2026-11-08

- 根据初审邮件提及的四个维度编写中文成果说明初稿，列明本人新增贡献、十月底 P0 与十一月新增工作的实际提交时间。
- 草稿固定引用已成功验证的代码基线 `a3af3df` 与 CI 运行，给出干净克隆命令、输入与参考输出、JSON 分数、测试结果、历史性能及首版限制。
- 核查公开 Fork、默认成果分支、最新 CI 成功状态和产物有效期。上游 Issue #6 仍开放，当前成果分支尚无上游 PR。
- README 加入草稿入口，API 文档中的 CLI 状态同步为已实现。P0 历史报告继续通过日期区分历史结果。
- 全部本地链接可解析，提交表中 8 条 AuthorDate／CommitDate 与 Git 一致。按草稿命令在新目录检出基线，PNG 与参考输出 SHA-256 一致，CLI 测试 5/5 通过。
- 当时按月度验收准备的流程已于 11 月 10 日更正，见上方赛道说明。
- 参赛者追加生产使用质量要求，并说明截图为他人的验收退回案例。已检查 CLI 文件写入路径与现有测试，记录并发、写入中断和资源边界的证据缺口，将专项自查安排在 11 月 9–13 日。

## 2026-11-07

- 仓库 Actions 总开关允许运行，工作流状态为 active，但检查时没有运行记录，也没有提交检查结果。现有设置不足以确定此前缺少运行的原因。
- CI 增加 JS、Wasm-GC、Native 库测试矩阵和独立 PNG CLI 作业，分别执行显式后端检查。测试命令设置 60 秒硬超时。
- CLI 作业将从检出代码构建、跑端到端测试、复现 README 示例并核对 PNG，保留相似度图与 JSON 产物 30 天。
- 工作流包含成果分支 push、pull_request 和 workflow_dispatch 入口，Actions 已显式启用。手动与 push 入口均已产生真实成功运行。
- 官方历史工具链下载地址返回 HTTP 403，CI 沿用官方 latest 安装入口，并在日志记录实际 MoonBit 与 Node.js 版本。
- 首次远端 MoonBit CLI 0.1.20261104 / moonc 0.10.20 将旧 `derive(...)` 语法作为弃用警告，严格检查因此失败。Color、SsimOptions、SsimError 的三处声明已迁移为 `#derive(...)`，README 已注明工具链要求。本地使用工作区的隔离工具链 `.ci-toolchain/runtime`，在 0.10.20 上三后端分别 59/59 测试通过，三目标严格检查通过。[首次运行](https://github.com/sgy1023-crt/pixelmatch/actions/runs/42347873621)
- 修复提交 `490f6c6` 的远端复验完成，JS、Wasm-GC、Native 三个库作业、PNG CLI 作业，以及原有 Linux/macOS 性能作业全部成功。库作业分别通过 59 项测试及严格检查，CLI 通过 5 项端到端测试与 README 示例复现。[成功运行](https://github.com/sgy1023-crt/pixelmatch/actions/runs/42348679102)
- 已下载并核对远端 `ssim-cli-demo` 产物，JSON 得分为 `0.99843089310234`，PNG 与仓库参考图 SHA-256 一致。产物保留至 2026-12-07，评选材料若需更新可再次运行工作流。
- 推送进度提交 `44eb356` 已自动触发 CI，6 个作业全部成功。工作流结构与表达式通过 actionlint 1.7.12 校验，README 已展示分支 CI 状态。[push 成功运行](https://github.com/sgy1023-crt/pixelmatch/actions/runs/42348872024)
- 本轮 CI 和工程证据清单整理已完成。

## 2026-11-06

- 报名初审已通过，确认邮件要求继续围绕申报方向开发并保留可追踪的仓库记录。
- P0 基线是 `978b468e2fe7bca90dc5d043e28022679079f8b1`。既有 SSIM 库计算、数值 map、灰度转换和三后端验证见 [P0 验证报告](docs/ssim-validation.md)。
- P1 增加独立的 MoonBit CLI 入口，首版用 JS 后端和 Node.js 运行。沿用 `mizchi/image` PNG 编解码及 P0 的 SSIM 与展示映射。
- 首版参数为 `ssim before.png after.png --output ssim-map.png`。正常输出为灰度 PNG 和一行 JSON，失败使用 stderr 和非零退出状态。
- README 已加入可复制的命令、样例分数和上游来源。输入与参考输出位于 `examples/ssim-cli/`。
- 样例实测分数为 `0.99843089310234`，输出 96×64 灰度相似度 PNG。独立解码检查确认未改动的角点为白色，变色区域更暗。
- JS、Wasm-GC、Native 的 `moon test --target <目标> --deny-warn` 和 `moon check --target <目标> --deny-warn` 通过。CLI Release 构建和 `node --test tools/ssim_cli_test.mjs` 通过，覆盖同图、局部变化、尺寸不匹配、无效 PNG 和目标路径不可写。
- 验证环境为 Windows、MoonBit CLI 0.1.20261028、Node.js 24.22.1。CLI 首版支持 Node.js，Wasm-GC 和 Native 的结果为库回归测试。
- P1 功能提交为 `06d88af`。从该提交的干净克隆执行 README 命令，生成的 PNG 与参考图 SHA-256 一致，CLI 端到端测试 5/5 通过。
- 下一步整理可复现的成果与提交证据。

后续每次更新本文件时，补上日期、实际改动、验证命令与结果、已知问题及下一步，并同步上表的状态。
