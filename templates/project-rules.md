# 项目规则模板 · Project Rules Template

> 复制到你自己的（私有）项目里填写，并把路径写进 `config` 的 `PROJECT_RULES`。技能包讲通用做法，这份文件讲「这个项目现在怎么做」。
> 不写密码、令牌或密钥。含内部地址、账号或人名的版本不要放进公开仓库。
>
> Copy this into your own (private) project, fill it in, and set its path as `PROJECT_RULES` in `config`. The skills cover general practice; this file says how this project works right now.
> No passwords, tokens or keys. Never put a version with internal addresses, accounts or names in a public repository.

最后更新 / Last updated: `YYYY-MM-DD`

## 优先级 · Priority
安全红线 > 用户最新原话 > **本文件** > 技能包里的通用规则。
被取代的旧规则不删，标「已废止（被 MM-DD 规则取代）」。

Safety red lines > the user's latest words > **this file** > the general rules in the skills.
Do not delete a superseded rule; mark it "Deprecated (superseded by the MM-DD rule)".

## 0. 一个 AI 接手：5 分钟上手 · One AI Taking Over: a 5-Minute Start
没有多个助手时，一个 AI 合并承担全部角色，规则照样适用。

With no separate assistants, one AI covers every role and the same rules apply.

1. 读 `skills/security-redlines`、`conventions/common-conventions.md` 和本文件。 — Read the security red lines, the common conventions and this file.
2. 确认环境和访问出口可用（第 1 节）。 — Check the environment and access route (section 1).
3. 从任务列表和分配表确定待测清单（第 2 节）。 — Get the test list from the task list and the assignment sheet (section 2).
4. 看未完成的事：进行中的通道、保护列表、未复测的缺陷。 — Look at unfinished work: running channels, the protection list, defects awaiting retest.
5. 用例 → 造数 → 执行（`fast-test-execution`）→ 报告 → 提单 → 复测闭环 → 打分门禁。 — Cases → data → execution (`fast-test-execution`) → report → tickets → retest → scoring gate.

## 1. 环境与执行 · Environment and Execution
| 项 / Item | 本项目取值 / This project |
|---|---|
| 只在哪个环境下结论 / Only environment for conclusions | {TEST_ENV} |
| 不测的环境 / Not tested | {DEV_ENV} |
| 执行机 / Execution hosts | {EXECUTION_HOSTS} |
| 出网转发机（只转发）/ Egress host (forwards only) | {EGRESS_HOST} |
| 后台访问出口 / Admin access route | {ADMIN_ACCESS_ROUTE} |

## 2. 任务与分配 · Tasks and Assignment
- 待测清单来源 / Source of the test list: {MY_TASK_LIST} + `<分配表 / assignment sheet>`
- 按分配表转派，不按业务线一刀切。 — Reassign by the sheet, not by whole business line.
- 永不关闭的任务 / Tasks never to close: `<编号 / IDs>`

## 3. 受保护的数据与账号 · Protected Data and Accounts
| 对象（写用途名）/ Item (purpose name) | 禁止 / Do not | 持有 / Held by | 到期 / Until |
|---|---|---|---|
| `<样本账号 / sample account>` | 改状态 / change its state | `<通道 / channel>` | `<日期 / date>` |

- 能否新建账号 / May new accounts be created: `<否，复用现有 / no, reuse existing>`
- 登录失败 / On a failed login: 停下回报，不重试 / stop and report, no retry

## 4. 提单、复测、关单 · Filing, Retesting, Closing
- 慢接口阈值 / Slow-API threshold: {SLOW_API_THRESHOLD_MS} ms
- 批量复测默认跳过 / Skipped in batch retests: {RETEST_SKIP_PLATFORMS}
- 直接关单的条件 / Close directly when: `<测完、无存疑、无未关缺陷 / tested, nothing in doubt, no open defects>`

## 5. 沟通边界 · Communication Boundaries
- 只读不发 / Read-only contacts: {READ_ONLY_CONTACTS}
- 有人请假时问谁、缺陷仍指派给谁 / When someone is away, whom to ask and who still gets the ticket: `<…>`
- 阻塞逐个需求写清原因和需要用户提供什么。 — For each blocked requirement, state the reason and what is needed from the user.

## 6. 变更记录 · Change Log
| 日期 / Date | 变更 / Change | 依据（原话 + 时间）/ Basis (exact words + time) |
|---|---|---|
| `YYYY-MM-DD` | `<…>` | `<…>` |
