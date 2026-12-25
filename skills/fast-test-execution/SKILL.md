---
name: fast-test-execution
description: >-
  开测、批量执行、批量复测、补测前使用：接口优先、无头页面只补接口看不到的部分；边跑边记录接口耗时并自动标出慢接口；多通道并行时先声明保护列表；重活放执行机；自己造数和推进状态，不干等；证据随跑随存，复测后把关联用例一起闭环。
  Use before starting, batch-running, batch-retesting or topping up tests: API first, with headless pages only for what an API cannot show; log API timings as you go and flag slow ones automatically; declare a protection list before running parallel channels; put heavy work on execution hosts; create data and advance states yourself instead of waiting; save evidence as you run, and close linked cases after a retest.
---

# 快速执行测试 · Fast Test Execution

`test-execution` 规定怎么判定，本技能讲怎么更快跑完。两者冲突时以 `test-execution` 的判定规则为准。

`test-execution` defines how to judge; this skill covers how to finish sooner. If they conflict, the judgment rules in `test-execution` win.

## 适用角色 · Applicable Roles
测试助手、临时测试助手；一个 AI 独自接手全部角色时同样适用。主管可在派单里直接引用本技能。

Test assistant and temporary test assistants; also a single AI covering every role. The supervisor may cite this skill in a dispatch.

## 触发条件 · Triggers
- 开始执行一个需求的用例，或批量执行、批量复测、补测。
- 用户要求「测得快」「尽快测完」。
- 多个需求同时在测，需要拆成并行通道。

- Starting a requirement's cases, or a batch run, batch retest or top-up run.
- The user asks to test faster or finish soon.
- Several requirements are under test at once and need parallel channels.

## 输入 · Inputs
- 用例、最新需求、口径台账、项目规则 {PROJECT_RULES}（如有）。
- 账号用途（凭证运行时注入，不打印）。
- 执行机 {EXECUTION_HOSTS}、出网转发机 {EGRESS_HOST}、受保护数据 {PROTECTED_DATA}。

- Cases, the latest requirement, the caliber ledger, and the project rules {PROJECT_RULES} if there are any.
- Account purposes (credentials injected at runtime, never printed).
- Execution hosts {EXECUTION_HOSTS}, the egress host {EGRESS_HOST}, and protected data {PROTECTED_DATA}.

## 分步流程 · Step-by-Step Process

### 1. 开测前 60 秒 · The 60-Second Pre-Start Check
1. 环境是 {TEST_ENV}，被测版本已部署，{EGRESS_HOST} 在线（如需要）。
2. 看过近两天的需求变更和口径，排除「设计如此」和环境配置类问题。
3. 确认终端范围；批量复测默认跳过 {RETEST_SKIP_PLATFORMS}，除非需求专属或用户点名。
4. 用例分成「接口可验」和「必须看页面」两类。
5. 缺的数据逐项写好造法；要并行就先写保护列表。

1. The environment is {TEST_ENV}, the version under test is deployed, and {EGRESS_HOST} is online if needed.
2. You have read the last two days of requirement changes and decisions, ruling out "by design" and configuration issues.
3. The platform scope is confirmed; a batch retest skips {RETEST_SKIP_PLATFORMS} by default unless the requirement is specific to it or the user names it.
4. Cases are split into "verifiable by API" and "must be seen on a page".
5. Each missing piece of data has a way to create it; if running in parallel, the protection list is written first.

### 2. 接口优先，页面补位 · API First, Pages for the Rest
- 走接口：造数、字段与权限校验、导出内容、状态流转、并发与幂等。
- 开无头页面：视觉与布局、弹窗与提示文案、窄屏（如 360 / 390 宽）、弱网、必要的截图。
- 不把全量用例在页面上再点一遍。

- By API: data setup, field and permission checks, exported content, state transitions, concurrency and idempotency.
- By headless page: visuals and layout, dialogs and messages, narrow screens (e.g. 360 / 390 wide), slow networks, and required screenshots.
- Do not click through the whole suite again on pages.

### 3. 顺手记录接口耗时 · Log API Timings Along the Way
- 每个请求写一行到 `ev/<需求>_api_timing_<YYYYMMDD>.csv`：时间、接口、方法、状态码、耗时 ms、关联用例。
- 耗时超过 {SLOW_API_THRESHOLD_MS} ms 自动标出，再测一次排除偶发，留截图后按 `bug-filing` 提单。
- 只管本次需求涉及的接口，不扩展到无关页面。

- Write one row per request to `ev/<requirement>_api_timing_<YYYYMMDD>.csv`: time, endpoint, method, status, duration in ms, linked case.
- Flag anything over {SLOW_API_THRESHOLD_MS} ms, measure once more to rule out a one-off, keep a screenshot, then file it per `bug-filing`.
- Only cover endpoints this requirement touches; do not extend to unrelated pages.

### 4. 并行通道与保护列表 · Parallel Channels and the Protection List
- 按需求、模块、端或研发拆成互不依赖的通道（拆块与权限见 `parallel-helper-scale-out`）。
- 多个通道共用活动、配置或账号时，**先声明保护列表**：哪些东西不能改、不能提前结束、不能踢下线，由谁持有、到什么时候。
- 任何通道都不得结束或改动别人持有的数据；确实要动，先找主管协调。

- Split by requirement, module, platform or developer into independent channels (for chunking and permissions see `parallel-helper-scale-out`).
- When channels share a campaign, a config or an account, **declare the protection list first**: what must not be changed, ended early or signed out, who holds it, and until when.
- No channel may end or change data another channel holds; if it really must, go through the supervisor.

### 5. 重活放执行机 · Heavy Work Goes to Execution Hosts
- 脚本、批量请求、造数和无头浏览器都在 {EXECUTION_HOSTS} 上跑，不占用户电脑。
- 需要白名单出口的请求经 {EGRESS_HOST} 转发，那台机器只做转发。
- 转发机不在线就回报，不绕过访问控制。

- Scripts, batch requests, data setup and headless browsers run on {EXECUTION_HOSTS}, not on the user's computer.
- Requests that need an allow-listed exit go through {EGRESS_HOST}, which only forwards.
- If the egress host is offline, report it; do not work around access controls.

### 6. 自己推进状态，不干等 · Advance States Yourself
| 需要的状态 | 做法 |
|---|---|
| 已完成 / 已撤销 | 调用 {MOCK_API_BASE} 的模拟状态接口 |
| 余额或额度不足 | 模拟入账 |
| 跨天、多日进度 | 造数接口压缩天数 |
| 历史数据 | 今天先造好，次日再复核 |

| State needed | How |
|---|---|
| Completed / reversed | Call the mock state endpoints at {MOCK_API_BASE} |
| Insufficient balance or quota | Simulated posting |
| Cross-day or multi-day progress | Compress the days through the data-setup endpoint |
| Historical data | Create it today, review it tomorrow |

只在 {TEST_ENV} 这样做。需要真实链路结论的用例仍走真实流程，并在报告里注明哪些用了模拟。

Do this only in {TEST_ENV}. Cases that need a conclusion about the real path still take it, and the report states which ones used mocks.

### 7. 会话与配置 · Sessions and Config
- 同一账号复用一次登录会话，不重复登录。
- 密码错误立即停下回报，**不重试**，避免锁号。
- 改配置先记原值，验证完马上改回，报告里写前后值。

- Reuse one login session per account instead of signing in again.
- On a wrong password, stop and report at once; **do not retry**, to avoid a lockout.
- Record the original value before changing a config, restore it right after verifying, and put both values in the report.

### 8. 证据随跑随存，最后闭环 · Save Evidence as You Run, Then Close the Loop
- 命名：`shots/<用例号>_<场景>_<YYYYMMDD_HHMM>.png`、`ev/<用例号>_<接口>_<YYYYMMDD_HHMM>.json`（已删凭证）。
- 失败时直接用现成截图提单，不回头补截。
- 缺陷复测通过后，把因它阻塞或失败的用例一并复测。
- 先确认报告和证据已发布，再清理自己启动的浏览器进程、临时脚本和临时凭证文件。

- Naming: `shots/<case>_<scenario>_<YYYYMMDD_HHMM>.png`, `ev/<case>_<endpoint>_<YYYYMMDD_HHMM>.json` (credentials removed).
- On a failure, file with the screenshot you already have rather than going back for one.
- Once a defect passes retest, also rerun the cases it had blocked or failed.
- Confirm the report and evidence are published, then clean up the browser processes, temporary scripts and temporary credential files you created.

## 判定规则 · Judgment Rules
- 接口通过不等于页面通过：涉及展示的用例必须有页面证据。
- 单次超阈值先复测一次；两次都超才提慢接口单。
- 缺历史样本不算阻塞，先自己造；确实造不出才标阻塞，并写清缺什么。

- An API pass is not a page pass: cases about display need page evidence.
- Measure again after one slow result; file a slow-API ticket only when both exceed the threshold.
- Missing historical samples is not a blocker: create them first. Mark it blocked only when that is impossible, and say what is missing.

## 产出模板 · Output Template
```text
通道 / Channel: <需求 requirement / 模块 module>
保护列表 / Protection list: <对象 item>｜持有 held by <通道 channel>｜到 until <时间 time>｜禁止 do not: <改 change / 结束 end / 踢下线 sign out>
结果 / Result: 通过 pass a / 不通过 fail b / 阻塞 blocked c / 未执行 not run d
慢接口 / Slow APIs: <接口 endpoint>｜<ms>, <ms>｜<用例 case>
用了模拟 / Mocks used: <用例 case>｜<状态 state>
已还原 / Restored: <配置 config> <改后 changed> → <原值 original>
```

## 交接对象 · Handover Targets
主管（通道与保护列表）、缺陷助手（经测试助手提单）、测试助手（合并结果）。

Supervisor (channels and protection list), defect assistant (tickets, via the test assistant), test assistant (merging results).

## 禁止项 · Prohibitions
- 未声明保护列表就让多个通道共用数据。
- 在用户电脑上跑批量脚本或有头浏览器（用户要求的除外）。
- 为了快而不留证据。
- 密码错误后重试。
- 把凭证写进耗时表、请求摘要或截图。

- Letting channels share data without a declared protection list.
- Running batch scripts or a headed browser on the user's computer, unless the user asks.
- Skipping evidence to save time.
- Retrying after a wrong password.
- Writing credentials into timing logs, request summaries or screenshots.

## 常见错误 · Common Mistakes
- 全量用例都在页面上点 → 改为接口优先。
- 没记耗时，慢接口漏提 → 在请求封装里统一记录。
- 等真实流程走完或等跨天 → 用模拟接口，提前造数。
- 复测只关缺陷，被它挡住的用例没补测 → 需求关不了。

- Clicking every case through pages → go API first.
- No timings logged, so slow APIs are missed → log them in the shared request wrapper.
- Waiting for the real process or the next day → use mocks and create data early.
- Closing the defect but not rerunning the cases it blocked → the requirement cannot be closed.

## 自检清单 · Self-Check Checklist
- [ ] 接口可验的用例走了接口并记录耗时 — API-verifiable cases ran by API with timings logged
- [ ] 展示类用例有页面证据 — Display cases have page evidence
- [ ] 慢接口已复测并提单 — Slow APIs were measured again and filed
- [ ] 并行通道有保护列表，没有互相影响 — Parallel channels had a protection list and did not affect each other
- [ ] 用了模拟的用例已在报告注明 — Cases that used mocks are noted in the report
- [ ] 配置已还原，关联用例已闭环 — Configs restored, linked cases closed
- [ ] 自己启动的进程和临时文件已清理 — Processes and temporary files you created are cleaned up
