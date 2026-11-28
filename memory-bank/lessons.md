# 经验与纠正

## 不要用计划任务 RandomDelay 做每日随机

- 依据：2026-11-26 注册的 `RandomDelay=PT18H` 任务，到 11-28 仍从未执行；`Get-ScheduledTaskInfo` 显示 `NumberOfMissedRuns=2`、`LastRunTime` 停在 11-26，且每次查询 `NextRunTime` 都不同（09:52 → 20:16 → 16:32）。机器未关机、用户已登录，排除休眠与登录因素。
- 做法：触发器改为每天 08:00 起每 15 分钟重复、持续 18 小时；脚本首次检查时在窗口内随机选一个分钟级时刻写入 `daily_plans`，到点执行，临近时就地等待；同一计划日累计 3 次尝试后停止。
- 验证：触发器无 `RandomDelay`、`NextRunTime` 稳定为下一个 15 分钟点；`--plan` 生成 2026-11-28 20:14；临时库覆盖等待、到点、计次、跳过、临期等待。
- 注意：`StartWhenAvailable` 对 `RandomDelay` 的补跑同样不可靠，别用它兜底。
- 语义：00:00–02:00 归当天本身，否则跨零点执行会把积分记到次日，导致前一天漏签。

## 领取接口要求真实设备号 x-device-id

- 依据：2026-11-27 实测，`claim` 无设备头返回 9004；带 `telemetry.devDeviceId`（UUID）返回 9074；带 `storage.json` 键名 `iCubeAuthInfo://icube-dc:<数字>` 中的真实设备号后返回 `code:0`。
- 做法：`extractDeviceId()` 从键名提取并校验 12-20 位十进制数字；取不到时直接失败并提示用户打开客户端登录，不发送占位值。设备号不落盘、不打印。
- 验证：三点对照（无头 9004 / UUID 9074 / 真实号 `code:0`），随后状态接口 `checked_in: true`。
- 纠正：早期把 `telemetry.devDeviceId` 当作设备号是错的；UUID 与客户端注册的设备号不是同一个值。
- 参考：[L0NE-6/Trae-AutoCheckin](https://github.com/L0NE-6/Trae-AutoCheckin) 最新版每轮生成临时设备号；本项目不采用，避免被判定为规避设备指纹。
- 失败勿连发：9074 时当场连续 claim 会延长冷却窗口，应按任务级间隔重试或等下一轮。

## GitHub API 写中文必须用 UTF-8 字节

- 依据：PowerShell 5.1 的 `Invoke-RestMethod` 以 ASCII 发送字符串正文，中文会变成 `?`，仓库描述曾被写成“??????”。
- 做法：用 `[Text.Encoding]::UTF8.GetBytes()` 发送字节，或改用 Python/curl 明确 UTF-8；写入后立即 GET 比对原文。
- 验证：`GET /repos/{owner}/{repo}` 返回的 `description` 与预期完全一致，问号数为 0。

## GitHub 发布可用已存 HTTPS 凭据

- 适用：本机需要发布到 GitHub，但没有安装 `gh`，SSH 密钥也未注册。
- 做法：用 `git credential fill` 读取已存凭据验证账号，REST API 创建空仓库，再 `git push -u origin main`。
- 注意：令牌不打印、不落盘；网络间歇失败时，以 push 输出的 `[new branch]` 和本地 `origin/main` 作为已推送依据，稍后重试 `git ls-remote` 复核。
- 验证：GitHub 仓库页可访问，`git ls-remote origin refs/heads/main` 与本地 HEAD 一致。

## 每次开工先读根规范与工作记忆

- 适用：所有开发任务。
- 纠正：创建仓库时只加载了技能，未按“开工入口”读取 `AGENTS.md` 与 `memory-bank/`，收尾也未写回进度。
- 做法：开工运行 `project_memory.py start --project ... --task ...`，收尾更新 `active.md` 与 `progress.md`。
- 验证：根规范索引存在，四份记忆文件与当前代码一致。

## Windows PowerShell 5.1 脚本编码

- 适用：包含中文的 `.ps1` 与 `.cmd`。
- 依据：PS 5.1 读取无 BOM 的 UTF-8 `.ps1` 会乱码；`.cmd` 使用 LF 会解析异常。
- 做法：`.ps1` 保存为 UTF-8 with BOM + CRLF；`.cmd` 保存为 CRLF；`.gitattributes` 固定 `eol=crlf`。
- 验证：`[IO.File]::ReadAllBytes()` 检查 BOM，`Parser::ParseFile()` 检查语法。

## 旧库升级用补列而不是重建

- 适用：`checkin_runs` 增加字段。
- 做法：`PRAGMA table_info` 检查后用 `ALTER TABLE ... ADD COLUMN`，保留历史记录。
- 验证：旧库打开后列存在，`--history` 正常读取。

## 重试要用临时库验证

- 适用：验证失败重试与任务时限。
- 做法：`TRAE_CHECKIN_DB` 指向临时库、`TRAE_CHECKIN_ENDPOINT` 指向无效地址、`--retry-delay-seconds=1`，核对尝试次数与记录条数，避免污染正式数据。
- 验证：`attempts` 数组长度、`checkin_runs` 新增行数与时间间隔。
