# FoodFlow 功能与工程审计状态

> 审计日期：2026-11-20  
> 仓库：`Tony855/foodflow`  
> 原始审计基准：`331e30db62e1f2846813e2ad07c142024dcc22de`（历史基准；最新状态见第 9 节）  
> 本文件区分“代码已实现”“自动化测试通过”和“真实生产验收”，不能仅凭代码或文档存在就判定功能已完成。

## 1. 本轮已合并的治理修复

| PR | 合并提交 | 内容 |
|---|---|---|
| #2 | `8b7b2384f43b27c6be3417eeeed87f89b51d04e0` | 每日依赖/代码/回归审计、CodeQL、修复 minimatch 漏洞、修正 Dependabot 配置 |
| #5 | `e8d2304e45e810941f96f4c71b062d5c0cef79a8` | Telegram 外发 worker 改为显式 opt-in，首次安装默认关闭 |
| #3 | `752cb0b71a44f7ccd6acb4ac9683fcce6fec90f8` | 安装器、升级脚本、部署文档统一使用 Tony855/foodflow |
| #4 | `3eea5f62a3e6d222e7efc68b4870d37b8a4e9f46` | 每日完整审计、每日安装兼容矩阵、重复路由/函数审计、GitHub Actions Dependabot |
| #6 | `81707ea6b9ccf763b7be32c725a936e6defbb095` | 新增当前功能与工程审计状态追踪文档 |
| #7 | `331e30db62e1f2846813e2ad07c142024dcc22de` | Dependabot 将 GitHub Actions checkout 从 v6 更新至 v7，所有适用检查通过 |
| #8 | `5f58bdf45c7815966bbefa8aa84cb8fe622b99bb` | 更新审计状态文档基准 |
| #9 | `e30879db26caadae6d19d46e1904c92a6278e122` | 刷新审计证据并将长期路线图标记为历史规划 |

## 2. 自动化审计机制

- `daily-security-audit.yml`：每天 08:00 柬埔寨时间执行；运行完整 npm 依赖漏洞审计、仓库静态审计、重复路由/跨文件函数检查、多语言检查和完整 Node 测试。
- CodeQL：对 PR、main push、每日计划任务执行 JavaScript/TypeScript `security-extended` 分析。
- `installer-compat.yml`：每天 08:00 柬埔寨时间运行 Debian/Ubuntu 安装兼容矩阵，并在 PR/main push 时运行。
- Dependabot：npm 与 GitHub Actions 每周检查更新。
- ChatGPT 每日审计任务：`Asia/Phnom_Penh`，每日 08:00；检查最新 main、PR head、CI、依赖、安全、财务、租户隔离和部署进度。只在所有适用检查成功后才允许通过 PR 合并；需要生产凭据或人工验收的项目必须阻止自动合并。

## 3. 已验证的自动化基线

以下数据来自 PR #2 合并后 main 提交 `8b7b2384f43b27c6be3417eeeed87f89b51d04e0` 的完整审计和 CI。PR #3、#4、#5 的最终 PR head 也分别通过其适用 CI、CodeQL、数据库矩阵和安装兼容检查。

- Node 测试：805 项，779 通过、0 失败、26 跳过。
- 26 项跳过原因是通用测试作业未设置 `MYSQL_INTEGRATION_URL`；MySQL 8.4 与 MariaDB 10.11、11.4、11.8、12.3 的独立数据库集成作业会执行相应财务、迁移、备份恢复和 Telegram outbox 测试，并已通过。
- npm 全依赖审计：0 vulnerabilities。
- 生产依赖审计：CI 通过。
- CodeQL 分析作业：通过。作业成功不等于声明安全告警数量为零。
- 安装兼容矩阵：Debian 12、Debian 13、Ubuntu 22.04、24.04、26.04 均通过。
- 最新 main `331e30db62e1f2846813e2ad07c142024dcc22de` 的合并后 CI、CodeQL/每日安全工作流和五种 Linux 安装兼容工作流均已通过；CI 中 MySQL 8.4 与 MariaDB 10.11/11.4/11.8/12.3 全部成功。
- 静态审计：306 个 JavaScript 文件语法通过；8 个前端页面的内联事件处理器对账通过；8 个页面的静态 DOM ID 对账通过。
- 后端：23 个路由文件全部被 server.js 注册；48 个 service、7 个 middleware、3 个 db、7 个 config 模块均被引用。
- API 对账：102 个前端 API 调用均能找到后端定义（静态识别到 170 个后端接口定义）。
- 多语言：中文、英文、越南语、泰语、高棉语严格 key 检查通过；每种语言 1232 个顶层 key、17 个分类。

静态审计仍报告候选项：157 个疑似未使用的语言 key、90 个疑似未使用的 CSS class、6 个疑似未使用的 window 导出。它们是静态启发式结果，可能包含动态引用；未核实前不得批量删除。另有 174 个动态拼接候选被审计脚本标记为误报。

## 4. 功能完成状态

| 功能域 | 当前判断 | 尚未完成的验收 |
|---|---|---|
| 顾客扫码点餐、菜单、购物车、下单 | 核心代码和自动化测试已交付 | 真实手机、扫码桌台和门店现场 E2E |
| 服务员桌台、订单操作 | 核心代码和自动化测试已交付 | 多设备并发和现场验收 |
| 后厨 KDS、出餐状态 | 核心代码和自动化测试已交付 | 实际厨房屏幕、打印机和断网恢复验收 |
| 收银、现金结算、退款 | 核心代码和自动化测试已交付 | 真实收款、真实退款及交班验收 |
| 商户/门店/超级管理 | 核心权限与租户测试已交付 | 生产权限矩阵及跨租户攻击测试 |
| 财务总账、对账、人工匹配、异常/SLA、月结、导出 | provider-neutral 核心及数据库集成已交付 | 真实银行流水格式、财务签字和真实月结验收 |
| ABA PayWay / Bakong | 有验证/查询 adapter 和测试 | 尚无可投入生产的 HTTP provider callback ingress 与完整 verified-event processor；未自动结算订单、自动过账总账 |
| Telegram 通知 | outbox、门店接收者、客户绑定/webhook 代码和测试已交付；worker 默认关闭 | 真实 Bot、Webhook、多商户 staging、重试/恢复和备份恢复 E2E |
| 备份/恢复 | MySQL/MariaDB 自动化集成测试已交付 | 真实生产备份恢复演练、RPO/RTO 验收 |
| 单机安装 | 五种 Debian/Ubuntu 安装 CI 通过 | 用户目标服务器的实际安装验收 |
| 多节点/Redis/Socket.IO | 有配置与启动保护代码 | 真实多节点部署、节点故障和网络分区测试 |
| 监控与运维 | 健康检查、日志、备份和诊断工具存在 | 生产 APM、指标、告警、值班流程和恢复演练 |

## 5. 重要未解决风险与阻塞

1. **main 分支保护未启用**：本次检查 `main.protected=false`，且仓库 rulesets 列表为空。需要仓库管理员在 GitHub Settings 配置 main 分支规则：要求 PR、要求最新 CI/CodeQL/数据库矩阵/安装矩阵通过、禁止直接推送和强制推送。当前自动化仍采用 PR 流程，但 GitHub 服务器端没有强制保护。
2. **支付生产闭环未完成**：PayWay/Bakong helper 和 provider-neutral inbox 不等于已接通 callback、订单状态转换、退款和财务分录。需要商户 sandbox 凭据、账户映射、支付方官方合同和财务确认。
3. **Telegram 生产验收未完成**：worker 已安全改为 opt-in；完成 staging 验收后才能显式启用。
4. **缺少浏览器端 E2E 和代码覆盖率门槛**：现有 805 项 Node 测试很有价值，但不能替代真实浏览器、设备、打印机和用户流程验收。
5. **生产环境未部署/未操作**：本轮没有访问真实生产数据库、支付凭据、Telegram token 或客户数据；没有执行生产迁移、真实支付、真实退款或灾备恢复。
6. **静态死代码候选尚未逐项人工分类**：语言 key、CSS 和全局导出告警需要逐项验证，不得直接删除。
7. **历史路线图需要整理**：`LONG_TERM_IMPROVEMENT_PLAN.md` 和部分旧审计/财务跟踪文档包含历史阶段、旧仓库链接和过期状态。此状态文件作为当前功能验收基线；历史文档应逐步标注为历史记录或更新。

## 6. 下一批优先顺序

1. 验证 PR #2/#3/#4/#5 合并后的最新 main CI、每日审计和安装矩阵；每日任务下次执行为 2026-11-20 08:00（柬埔寨时间）。
2. 请求管理员启用 main 分支保护与 required status checks。
3. 对 157 个语言 key、90 个 CSS class、6 个全局导出逐项分类，删除前必须有静态/动态引用证据。
4. 增加浏览器 E2E（顾客下单→厨房接单→收银结算→退款）和跨商户隔离场景。
5. 完成 ABA/Bakong callback ingress、事件处理器、订单/总账闭环和 sandbox 验收。
6. 完成 Telegram staging 验收、真实备份恢复演练和多节点故障注入。
7. 每日更新本文件中的已实现/部分实现/未实现/阻塞状态，记录最新 main SHA、PR、CI、风险和证据。

## 7. 进度统计规则

当前不报告虚构的“完成百分比”。必须先为每个功能建立可执行验收项和权重，再按“已实现且测试通过 / 部分实现 / 未实现 / 生产验收阻塞”统计。只有有自动化或人工验收证据的功能才能计入完成。


## 8. 2026-11-19 最新主分支复核补充

本节覆盖上述原始审计基准之后的 PR #7、#8 以及 PR #8 合并后的主分支验证；若与前文旧基准 SHA 或旧待办描述冲突，以本节为准。

- 最新 main：`5f58bdf45c7815966bbefa8aa84cb8fe622b99bb`。
- 已合并 PR：#2、#3、#4、#5、#6、#7、#8；当前开放 PR：0。
- PR #8 刷新了本审计状态文档，合并后需要再次核实其自身 post-merge 检查。
- 最新 main 的 GitHub Actions 运行结果：
  - Daily Security and Quality Audit run `44458740786`：CodeQL static security analysis = success；Dependencies and regression suite = skipped（该任务只在 schedule / workflow_dispatch 运行，push 触发时跳过符合 workflow 条件，不代表当日完整依赖/回归审计已执行）。
  - CI run `44458740763`：validate、MySQL finance integration、MariaDB finance integration 10.11 / 11.4 / 11.8 / 12.3 全部 success。
  - Installer Compatibility run `44458740772`：Debian 12 / 13、Ubuntu 22.04 / 24.04 / 26.04 全部 success。
- 因此，最新 main 的 post-merge CI、数据库集成、CodeQL 和安装兼容矩阵已完成并通过；每日完整依赖审计仍以每日 schedule / 手动触发结果为准，不能把 push 触发时 skipped 的 job 计作成功执行。
- 仓库仍未启用 main branch protection，Rulesets 仍需管理员在 GitHub Settings 中手动配置；不能把 PR 流程等同于服务器端分支保护。
- 历史路线图 `LONG_TERM_IMPROVEMENT_PLAN.md` 中描述的若干待办是早期规划，不应直接视为当前事实；应结合当前代码和本审计状态文档重新核对后再执行。



## 9. PR #9 合并后的最新状态（2026-11-19）

本节为当前最新状态，优先级高于第 1、3、6、8 节中较早的 main SHA、PR 数量和待办描述。

- 最新 main：`e30879db26caadae6d19d46e1904c92a6278e122`（PR #9 squash merge）。
- 已合并 PR：#2、#3、#4、#5、#6、#7、#8、#9；PR #9 已合并，无开放 PR（应以每次每日检查时 GitHub 实时结果为准）。
- PR #9 head `0900e529807b4f839e9d71827188d1d57bef691d` 的适用检查全部通过：
  - CI `44542782284`：validate、MySQL 8.4、MariaDB 10.11/11.4/11.8/12.3 全部 success。
  - CodeQL `44542782346`：success；Dependencies and regression suite = skipped（PR/push 不运行该 job，只有 schedule / workflow_dispatch 运行）。
  - Installer Compatibility `44542782312`：Debian 12/13、Ubuntu 22.04/24.04/26.04 全部 success。
- PR #9 合并后 main push 触发的工作流：
  - CI run `44543453401`。
  - Daily Security and Quality Audit run `44543453475`；CodeQL 正在运行，完整依赖/回归 job 在 push 事件中按设计 skipped。
  - 本节写入时，以上 post-merge main runs 尚未全部完成；不得把 PR head 检查等同于 main push 检查。
- 每日完整依赖审计实际 job 只在 `schedule` / `workflow_dispatch` 运行，命令包括 `npm audit --audit-level=moderate`、Python 审计脚本编译、代码/重复路由审计、多语言严格检查和 `npm test`。PR/push 的 skipped 是预期条件，不是成功执行记录。
- 每日安装兼容矩阵每天 08:00 柬埔寨时间执行；PR #9 head 的五种 Linux 环境均已成功。
- 仓库 main branch protection / rulesets 尚未启用。管理员仍需手动设置要求 PR、required checks、禁止 force-push 和删除；在 GitHub 确认生效前，不得报告已启用。
- `LONG_TERM_IMPROVEMENT_PLAN.md` 已加历史规划提示；当前实际功能状态以本文件的证据矩阵为准。


## 10. 2026-11-20 每日复核

本节为 2026-11-20 08:37（Asia/Phnom_Penh）的最新复核记录；旧章节中的 PR 数量、待办日期和运行状态均视为历史记录，以本节为准。

### 仓库与变更状态

- 最新 main：`e30879db26caadae6d19d46e1904c92a6278e122`，提交信息为 PR #9 的审计基准更新。
- 已合并 PR：#2、#3、#4、#5、#6、#7、#8、#9。
- 当前开放 PR：#10（`docs/update-audit-after-pr9`），base 为 main，检查时 head 为 `956c1283915aff08a0c0fd60b3ccbe200a9c9bbd`；mergeable=true，无 review submissions、无 inline review threads。
- 当前开放 issue：0。
- PR #10 仅修改本审计文档。复核发现合并记录表中 #7/#8/#9 行被写入字面量 `\n`，导致 Markdown 表格断行错误；本次已修正为真实换行。此修正会产生新的 PR head，旧 head 的检查结果不得用于新 head 的合并判定。

### main 合并后验证证据

- CI run [44543453401](https://github.com/Tony855/foodflow/actions/runs/44543453401)：validate、MySQL 8.4、MariaDB 10.11、11.4、11.8、12.3 全部 success。
- Daily Security and Quality Audit run [44543453475](https://github.com/Tony855/foodflow/actions/runs/44543453475)：CodeQL static security analysis = success；Dependencies and regression suite = skipped（push 事件按 workflow 条件跳过，不代表执行通过）。
- Installer Compatibility run [44543453444](https://github.com/Tony855/foodflow/actions/runs/44543453444)：Debian 12、Debian 13、Ubuntu 22.04、24.04、26.04 全部 success。
- 因此，main SHA `e30879db26caadae6d19d46e1904c92a6278e122` 的合并后 CI、数据库矩阵、CodeQL 作业和安装矩阵均已完成并成功；但上述 push 触发的完整依赖/回归 job 被跳过。

### PR #10 原 head 检查证据（修正文档前）

- CI run [44543671786](https://github.com/Tony855/foodflow/actions/runs/44543671786)：validate、MySQL 8.4、MariaDB 10.11/11.4/11.8/12.3 全部 success。
- CodeQL run [44543671719](https://github.com/Tony855/foodflow/actions/runs/44543671719)：CodeQL success；Dependencies and regression suite skipped（PR 事件按条件跳过）。
- Installer run [44543671724](https://github.com/Tony855/foodflow/actions/runs/44543671724)：五种 Debian/Ubuntu 环境全部 success。
- 以上仅属于旧 head `956c1283915aff08a0c0fd60b3ccbe200a9c9bbd`。修正提交后必须重新检查新 head 的所有适用工作流；当前不合并 PR #10。

### 每日依赖审计与漏洞状态

- 截至本次检查时间 08:37，Actions 最近运行列表中尚未出现 2026-11-20 的 schedule 事件。今日完整 `npm audit --audit-level=moderate`、静态审计、多语言严格检查和完整 `npm test` 尚无新的运行证据；不能用 push/PR 中被 skipped 的 job 替代。
- 已知的 `npm audit` 0 vulnerabilities 证据属于 2026-11-19 的历史审计基线，不代表本日重新扫描。
- main 的 CodeQL 作业成功，但本轮未能取得 Dependabot / code-scanning alerts 的实时告警清单；不得据此宣称当前告警数为零。
- Dependabot 的 npm 与 GitHub Actions 周更配置仍在；最近可见的自动升级 PR 均已完成，但这不等同于实时漏洞告警清单。
- 本次 PR 同时将 `daily-security-audit.yml` 的完整依赖/回归 job 条件扩展为 `schedule` / `workflow_dispatch` / `pull_request`，确保每个 PR head 运行全量 `npm audit --audit-level=moderate`、静态审计、严格 i18n 与完整 `npm test`；新 head 的该 job 结果必须重新核验。

### 分支治理状态

- main 分支 API 当前返回 `protected=false`，branch protection 显示 disabled；仓库 rulesets 列表为空。
- **高优先级治理风险：main 未启用服务器端分支保护。** 必须由仓库管理员配置要求 PR、required status checks（validate、MySQL/MariaDB 数据库矩阵、CodeQL、Debian/Ubuntu 安装矩阵）、禁止 force-push 和删除。不能把现有 PR 协作流程当作分支保护已经生效。

### 功能与安全状态

- 顾客扫码点餐、服务员桌台、KDS、收银/退款、商户与门店管理、财务对账/月结：核心代码与自动化测试已有历史证据；真实设备、门店、财务签字和跨租户生产攻击验收仍未完成。
- ABA PayWay / Bakong / KHQR：存在 adapter、查询/验证 helper 和测试；生产 callback ingress、verified-event processor、订单自动结算、退款回调与总账自动过账闭环仍未完成，必须等待官方协议、sandbox 凭据和财务映射确认。
- Telegram：outbox/webhook 代码已交付，worker 默认关闭；需要真实 Bot、Webhook、多商户 staging 与失败恢复 E2E。
- 数据库迁移与备份恢复：MySQL/MariaDB 自动化集成矩阵历史通过；没有生产备份恢复演练、RPO/RTO 签收，也不得在没有环境验收时执行破坏性迁移。
- 多节点 Redis/Socket.IO：有实现与配置，缺真实多节点和故障注入验收。
- 浏览器 E2E 与覆盖率门槛：尚无完整用户旅程 E2E / coverage gate 证据。
- 静态审计警告的最近已知基线仍为 157 个疑似未用 i18n key、90 个疑似未用 CSS class、6 个疑似未用 window export；174 个动态拼接候选被标记为误报。由于本日完整 schedule 审计尚无运行结果，这些数字不是本日重新计算结果，禁止据此批量删除。

### 下一批优先事项

1. 复核今日 schedule 是否启动；取得运行后检查 npm audit、静态审计、严格 i18n 与完整 Node 测试的逐项结果。
2. 修正 PR #10 的 Markdown 表格换行后，等待新 head 的 CI、CodeQL、数据库矩阵和安装矩阵全部完成，再决定是否 squash merge。
3. 管理员启用 main branch protection / rulesets，并设置全部 required checks。
4. 增加浏览器端顾客下单→KDS→收银→退款和跨商户隔离 E2E。
5. 继续推进 ABA/Bakong callback 与 KHQR 支付状态、退款、总账的 sandbox 闭环；没有凭据和财务审批时不得合并业务规则变更。
6. 完成 Telegram staging、生产备份恢复演练、RPO/RTO 和多节点故障注入验收。


## 11. PR #10 合并与 2026-11-20 最终复核

本节为本日最新状态，覆盖第 10 节中 PR #10 尚未合并时的快照。

### 主分支与 PR 状态

- 最新 main：`f3dce0696aa2b24d40965396e114ddc0bca63307`，由 PR #10 squash merge 产生；PR #10 合并提交：`f3dce0696aa2b24d40965396e114ddc0bca63307`。
- 已合并 PR：#2、#3、#4、#5、#6、#7、#8、#9、#10。
- PR #10 合并后、PR #11 创建前：开放 PR 0、开放 issue 0；本节审计文档当前通过 PR #11（`docs/audit-nov20-after-pr10`）提交，PR #11 仍待验证。
- PR #10 head：`5828fd37e818d1cf40dcff8e466aaa9ed936d807`；变更仅涉及 `.github/workflows/daily-security-audit.yml` 与本审计文档，无业务/支付规则、数据库迁移或生产凭据变更。

### PR #10 head 的完整验证

- CI run [44655378276](https://github.com/Tony855/foodflow/actions/runs/44655378276)：validate、MySQL 8.4、MariaDB 10.11、11.4、11.8、12.3 全部 success。
- Daily Security and Quality Audit run [44655377896](https://github.com/Tony855/foodflow/actions/runs/44655377896)：Dependencies and regression suite = success；CodeQL static security analysis = success。
- Installer Compatibility run [44655378107](https://github.com/Tony855/foodflow/actions/runs/44655378107)：Debian 12、Debian 13、Ubuntu 22.04、24.04、26.04 全部 success。
- 全量 `npm audit --audit-level=moderate`：`found 0 vulnerabilities`。
- 完整 Node 测试：805 项，779 pass、0 fail、26 skipped；26 项因通用 job 未设置 `MYSQL_INTEGRATION_URL` 而跳过，MySQL 8.4 与 MariaDB 10.11/11.4/11.8/12.3 的独立数据库集成作业均成功。
- 静态审计：306 个 JS 文件语法通过；8 个页面 inline handler 与 DOM ID 对账通过；23 个 route files 全部注册；48 services、7 middleware、3 db、7 config 均被引用；102 个前端 API 调用均能找到后端定义（识别到 170 个后端定义）；206 个接口未发现同 method/path 重复。
- 静态候选警告：157 个疑似未使用 i18n key、90 个疑似未使用 CSS class、6 个疑似未使用 window export；174 个动态拼接候选为已知误报。不得在未逐项确认动态引用前删除。CodeQL 作业成功不等于告警数量为零；本轮未取得独立的 Dependabot/code-scanning alerts 清单。

### PR #10 合并后的 main 验证

- CI run [44655672200](https://github.com/Tony855/foodflow/actions/runs/44655672200)：validate、MySQL 8.4、MariaDB 10.11/11.4/11.8/12.3 全部 success。
- Daily Security and Quality Audit run [44655672860](https://github.com/Tony855/foodflow/actions/runs/44655672860)：CodeQL success；Dependencies and regression suite skipped（push 事件按条件跳过；PR #10 head 的完整 job 已成功执行）。
- Installer Compatibility run [44655672068](https://github.com/Tony855/foodflow/actions/runs/44655672068)：Debian 12/13、Ubuntu 22.04/24.04/26.04 全部 success。
- 因此 main `f3dce0696aa2b24d40965396e114ddc0bca63307` 的合并后 CI、数据库矩阵、CodeQL 作业与安装矩阵均已完成并通过。

### 每日 schedule 与分支治理

- 截至 2026-11-20 08:47（柬埔寨时间），main 的 Actions 最近运行列表仍未出现今日 `schedule` 事件；本日全量依赖/回归审计已通过 PR #10 head 的 run `44655377896` 完成，但不能将其冒充为 main 上的 schedule run。
- PR #10 已把完整依赖/回归 job 扩展为在 `schedule`、`workflow_dispatch` 和 `pull_request` 事件运行，避免后续 PR 的全量审计被跳过。
- main 当前 `protected=false`、branch protection disabled、rulesets 列表为空。**高优先级治理风险仍未解除**：管理员必须启用要求 PR、required status checks、禁止 force-push 和删除；在服务器端规则生效前不得声称 main 已受保护。

### 功能验收状态与阻塞

- 已实现且有自动化测试证据：顾客扫码点餐、服务员桌台、KDS、收银基础流程、租户/角色核心授权、财务对账与月结核心、备份/恢复集成测试、KHQR 状态与并发保护测试。
- 部分实现：ABA PayWay / Bakong adapters 与查询/验证 helper；财务 provider-neutral ledger/reconciliation；Telegram outbox/webhook；Redis/Socket.IO 多节点配置。
- 未实现/未闭环：生产可用支付 callback ingress 与 verified-event processor、自动订单结算与总账自动过账、完整自动退款回调、浏览器端完整 E2E/覆盖率门槛。
- 生产验收阻塞：支付方 sandbox/商户凭据与官方合同、财务账户映射和签字；真实 Telegram Bot/Webhook staging；生产备份恢复与 RPO/RTO 演练；多节点故障注入；真实门店设备/打印机/浏览器验收。
- 不报告虚构完成百分比；生产凭据、真实支付方、客户数据与生产数据库均未在本轮访问。

### 下一批优先事项

1. 管理员启用 main branch protection / rulesets 并配置全部 required checks。
2. 继续补充浏览器 E2E：顾客下单→KDS→收银→退款，并增加跨商户对象授权攻击测试。
3. 在 sandbox 与财务审批后实现 ABA/Bakong callback、verified-event processor、订单状态与总账/退款闭环。
4. 完成 Telegram 多商户 staging、备份恢复演练、RPO/RTO 与 Redis 多节点故障注入。
5. 逐项人工分类静态死代码候选；禁止按静态启发式结果直接批量删除。


## 12. 2026-11-21 每日复核

本节为 2026-11-21（Asia/Phnom_Penh）复核；旧章节中的开放 PR 数量与运行状态仅作为历史记录。

### 仓库状态与合并记录

- main 最新 SHA：`b7fa1228dee85ce17db1897eca81822b20bcea86`，由 PR #11 squash merge 产生。
- 已合并 PR：#2、#3、#4、#5、#6、#7、#8、#9、#10、#11（共 10 个已记录合并 PR）。
- 当前开放 PR：0；当前开放 issue：0（GitHub 搜索实时结果）。
- PR #11：`docs/audit-nov20-after-pr10`，head `52232557ec95618a05dbd53c4a66f9e668bdaca5`，已于 2026-11-21 squash merge，合并 commit `b7fa1228dee85ce17db1897eca81822b20bcea86`。仅更新审计文档，无业务/支付规则、数据库迁移或生产凭据变更。

### PR #11 head 的适用验证

- CI run [44656018085](https://github.com/Tony855/foodflow/actions/runs/44656018085)：validate、MySQL 8.4、MariaDB 10.11、11.4、11.8、12.3 全部 success。
- Daily Security and Quality Audit run [44656018044](https://github.com/Tony855/foodflow/actions/runs/44656018044)：CodeQL success；完整 Dependencies and regression suite success。
- Installer Compatibility run [44656018047](https://github.com/Tony855/foodflow/actions/runs/44656018047)：Debian 12/13、Ubuntu 22.04/24.04/26.04 全部 success。
- 完整依赖审计：`npm audit --audit-level=moderate` 输出 `found 0 vulnerabilities`。
- Node 回归：805 tests，779 pass、0 fail、26 skipped；26 项是通用测试任务未设置 `MYSQL_INTEGRATION_URL` 的独立集成测试，数据库矩阵单独执行成功。
- 静态审计、严格 i18n 和审计脚本编译步骤全部成功。历史静态候选警告仍需人工分类；未逐项验证前禁止批量删除。
- Codex PR review 任务曾因使用额度限制而失败；该失败关联旧 commit `9c3463a...`，没有形成 inline review thread 或正式 review submission。不能将它称为通过的 review；但 PR #11 最新 head 的所有 GitHub Actions 适用检查均成功。

### PR #11 合并后 main 检查

- GitHub API 确认 main 指向 `b7fa1228dee85ce17db1897eca81822b20bcea86`，PR #11 已合并。
- follow-up API 复核取得 post-merge run：CI [44853077364](https://github.com/Tony855/foodflow/actions/runs/44853077364) 仍运行中，validate、MySQL 8.4、MariaDB 11.4/11.8 success，MariaDB 10.11/12.3 pending；Installer Compatibility [44853077336](https://github.com/Tony855/foodflow/actions/runs/44853077336) 五个 Debian/Ubuntu job 全部 success；Daily Security and Quality Audit [44853077274](https://github.com/Tony855/foodflow/actions/runs/44853077274) CodeQL success，Dependencies and regression suite = skipped（push 事件按条件跳过）。
- PR #11 head 的完整依赖/回归与测试通过可作为该文档变更的验证证据，但不能替代 post-merge main 的完整验证。今日 schedule run 尚未取得独立记录；上一份 schedule 成功运行属于 2026-11-20 的旧 main SHA `f3dce...`，不作为本日证据。

### 安全与治理

- main branch protection：`protected=false`、protection disabled、required status checks enforcement off。
- Rulesets：API 返回空列表。
- **高优先级治理风险仍存在**：必须由管理员启用 PR、required checks、禁止 force-push 和删除；当前连接无权修改这些管理设置。
- npm audit 最新证据为 PR #11 head（合并前）0 vulnerabilities；本轮未取得独立实时 Dependabot/code-scanning alerts 列表，不能宣称所有安全告警为零。

### 功能与验收状态

- 已实现且有自动化测试证据：扫码点餐、桌台/服务员、KDS、收银基础流程、租户与角色核心授权、财务对账/月结核心、备份恢复集成测试等。
- 部分实现：ABA PayWay/Bakong adapters 和验证查询 helper、provider-neutral 财务核心、Telegram outbox/webhook、多节点配置。
- 未闭环：生产支付 callback ingress 与 verified-event processor、自动订单结算/总账过账、完整自动退款 callback、浏览器完整 E2E 与覆盖率门槛。
- 生产验收阻塞：支付方 sandbox/商户凭据与官方协议、财务账户映射及签字、真实 Telegram Bot/webhook staging、生产恢复演练与 RPO/RTO、多节点故障注入、门店设备/打印机验收。
- 未访问生产数据库、支付凭据、客户数据或真实生产环境；未执行生产迁移/支付/退款。

### 下一批优先事项

1. 继续验证 main post-merge Actions 与每日 schedule；需获得完整 run/check 数据后才能确认。
2. 管理员启用 main protection / rulesets 与 required checks。
3. 增加顾客下单→KDS→收银→退款的浏览器 E2E，并补跨租户攻击验证。
4. 在 sandbox 和财务审批后闭环 ABA/Bakong callback、KHQR、退款和总账。
5. 完成 Telegram staging、生产备份恢复、RPO/RTO 和多节点故障注入。
6. 分类静态死代码候选，禁止凭启发式结果批量删除。


## 13. 2026-11-22 每日复核

本节记录 2026-11-22（Asia/Phnom_Penh）复核。所有状态均以本节注明的 SHA、run ID 和检查时间为准；后续状态变化应追加更新，不覆盖历史证据。

### 仓库、PR 与 issue 状态

- main 最新 SHA：`9028373d4331a1b99d21d6036b4a3730d44051cf`，由 PR #12 squash merge 产生。
- 已合并 PR：#2、#3、#4、#5、#6、#7、#8、#9、#10、#11、#12（共 11 个已记录合并 PR）。
- 当前开放 PR：0；当前开放 issue：0（分别读取 pulls?state=open 与 issues?state=open，并从 issues 响应中过滤 pull_request 项）。
- PR #12：`docs/audit-nov21`，head `2980673ffa585061d18f9c3f34564a61ca94a3a4`，base `b7fa1228dee85ce17db1897eca81822b20bcea86`；于 2026-11-22 01:41:54Z squash merge，合并 commit `9028373d4331a1b99d21d6036b4a3730d44051cf`。仅修改本审计文档（1 个文件、52 additions、0 deletions），无业务/支付规则、数据库迁移或生产凭据变更；无 review threads、review comments 或 issue comments。

### PR #12 最新 head 的完整验证

- CI run [44853252313](https://github.com/Tony855/foodflow/actions/runs/44853252313)：validate、MySQL 8.4、MariaDB 10.11、11.4、11.8、12.3 全部 success。
- Daily Security and Quality Audit run [44853252312](https://github.com/Tony855/foodflow/actions/runs/44853252312)：Dependencies and regression suite success；CodeQL static security analysis success。
- Installer Compatibility run [44853252319](https://github.com/Tony855/foodflow/actions/runs/44853252319)：Debian 12/13、Ubuntu 22.04/24.04/26.04 全部 success。
- 完整依赖审计：`npm audit --audit-level=moderate` 输出 `found 0 vulnerabilities`；生产依赖额外审计 `npm audit --omit=dev --audit-level=high` 也输出 `found 0 vulnerabilities`。
- Node 回归：805 tests，779 pass、0 fail、26 skipped。26 项因通用测试任务未配置 `MYSQL_INTEGRATION_URL` 而跳过；数据库矩阵在独立服务中执行。MySQL 集成日志另报告 23 tests、23 pass、0 fail、0 skipped。
- 依赖审计、审计脚本编译、仓库静态审计、重复路由/跨文件函数检查、严格多语言检查及完整测试均成功。
- 回归覆盖的具体安全路径包括：财务路由要求管理员认证与 finance permission；缺少 actor context 时拒绝 body/query actor spoofing；租户/门店对象范围 fail-closed；PayWay callback 缺少 secret、无效 JSON 和嵌套字段时拒绝；Bakong 未找到/失败结果不视为已付款；KHQR 重试幂等、旧 QR 确认窗口失效及并发状态变更保护；退款请求要求有界 idempotency key；备份恢复审计与 session invalidation 在同一事务中。
- CodeQL job 成功仅表示分析作业成功，不等同于 GitHub 所有安全告警为零。

### PR #12 合并后的 main 验证（截至 2026-11-22 08:43，Asia/Phnom_Penh）

- main 当前指向 `9028373d4331a1b99d21d6036b4a3730d44051cf`。
- CI [44972668588](https://github.com/Tony855/foodflow/actions/runs/44972668588)：validate success、MySQL 8.4 success；MariaDB 10.11/11.4/11.8/12.3 仍 in_progress。
- Daily Security and Quality Audit [44972668571](https://github.com/Tony855/foodflow/actions/runs/44972668571)：CodeQL in_progress；Dependencies and regression suite = skipped（push 事件按当前 workflow 条件跳过，不代表通过）。PR #12 head 的完整依赖/回归任务已成功。
- Installer Compatibility [44972668536](https://github.com/Tony855/foodflow/actions/runs/44972668536)：Debian 12/13、Ubuntu 22.04/24.04/26.04 全部 success。
- 因 CI 数据库矩阵和 CodeQL 仍在运行，当前 main combined status 为 pending；不得标记 post-merge 全部通过。

### 每日 schedule、依赖漏洞与安全告警

- 当前 workflow 文件 `.github/workflows/daily-security-audit.yml` 和 `.github/workflows/installer-compat.yml` 均配置 `cron: "0 1 * * *"`，注释目标为柬埔寨时间 08:00（UTC+7）。
- 最近 schedule：Daily Security and Quality Audit [44883532490](https://github.com/Tony855/foodflow/actions/runs/44883532490)，2026-11-21 08:09:26Z，在 main SHA `b7fa1228dee85ce17db1897eca81822b20bcea86` 上 success；Installer Compatibility [44883331634](https://github.com/Tony855/foodflow/actions/runs/44883331634) 同日 success。2026-11-20 的 schedule run [44701412839](https://github.com/Tony855/foodflow/actions/runs/44701412839) 与 [44700979704](https://github.com/Tony855/foodflow/actions/runs/44700979704) 也 success。
- 截至 2026-11-22 08:43（柬埔寨时间），Actions schedule 列表尚无 2026-11-22 的 schedule run。应继续观察 GitHub schedule dispatch 是否延迟/漏触发；不能用 PR 或 push run 冒充当日 schedule。
- PR #12 head 的全量 npm audit 为 0 vulnerabilities。Dependabot 与 code-scanning alerts 的独立实时列表无法通过当前 GitHub 集成端点读取，告警状态未知；不得宣称告警数为零。
- main branch push 的 CodeQL 仍运行中；PR #12 head CodeQL success。不能把不同 SHA 的结果混用。

### 静态审计警告

- PR #12 head 的审计脚本编译、静态仓库审计、重复路由/跨文件函数检查、严格 i18n 检查全部 success。
- 最近可核实的候选警告基线仍为：157 个疑似未使用 i18n key、90 个疑似未使用 CSS class、6 个疑似未使用 window export；174 个动态拼接候选属于已知误报。上述数值是最近已记录的静态候选基线，不声称在本日重新人工确认；不得仅凭启发式结果删除。
- CI 环境日志包含 Redis memory overcommit 未启用提示、MariaDB io_uring 权限不足后回退 libaio、测试容器 MySQL TLS/临时配置提示；相关任务成功，这些是 runner/容器环境警告，不应误报为应用测试失败。

### main 分支治理

- GitHub branch API 返回 `protected=false`、protection disabled、required status checks enforcement off。
- Repository rulesets API 返回空列表。
- **高优先级治理风险仍存在**：管理员须在 Settings → Rules → Rulesets 对 main 启用 PR required、required status checks（validate、MySQL 8.4、MariaDB 10.11/11.4/11.8/12.3、CodeQL、Debian 12/13、Ubuntu 22.04/24.04/26.04）、禁止 force-push 和删除。当前集成无权写入/读取 branch protection 管理接口；不得声称 main 已受保护。

### 功能实现与生产验收状态

- 已实现且有自动化测试证据：扫码点餐、桌台/服务员、KDS、收银基础流程、租户与角色核心授权、财务对账/月结核心、备份恢复集成测试。
- 部分实现：ABA PayWay/Bakong adapters 与查询/验证 helper、provider-neutral ledger/reconciliation、Telegram outbox/webhook、多节点 Redis/Socket.IO 配置。
- 未闭环：生产支付 callback ingress 与 verified-event processor、自动订单结算/总账过账、完整自动退款 callback、完整浏览器用户旅程 E2E 与覆盖率门槛。
- 生产验收阻塞：支付方 sandbox/商户凭据与官方协议、财务账户映射及签字、真实 Telegram Bot/Webhook 多商户 staging、生产备份恢复演练与 RPO/RTO、多节点故障注入、真实门店设备/打印机/浏览器验收。
- 本轮未访问生产数据库、客户数据、生产支付凭据或真实生产环境；未执行生产迁移、支付或退款。

### 下一批优先事项

1. 等待 main SHA `9028373...` 的 CI 数据库矩阵与 CodeQL 全部完成，再记录 post-merge 最终结果。
2. 持续观察 2026-11-22 schedule run 是否触发；若连续延迟/漏触发，再调整 cron 到避开整点高峰的分钟并经 PR 验证。
3. 管理员启用 main branch protection / rulesets 与 required checks。
4. 增加顾客下单→KDS→收银→退款的浏览器 E2E，并补跨租户对象授权攻击测试。
5. 在支付方 sandbox 与财务审批后闭环 ABA/Bakong callback、KHQR、退款和总账；无凭据/审批时不得修改业务规则。
6. 完成 Telegram 多商户 staging、生产备份恢复演练、RPO/RTO 与 Redis 多节点故障注入。
7. 人工分类静态候选警告；不得按启发式结果批量删除。


## 14. 2026-11-23 每日复核

本节记录 2026-11-23 08:05（Asia/Phnom_Penh）复核。由于当前 GitHub 集成无法列出所有 Actions runs 或直接读取 branch protection/rulesets 管理接口，本节对这两类项目明确区分最新已核实证据与今日未能重新读取的状态，不把历史数据冒充今日实时结果。

### 仓库、PR、Issue 与 main

- 最新已确认 main SHA：`5d3060b45f9ff7f8f4f26806bafd494432a8103f`（PR #13 squash merge）。
- 最近提交搜索结果仍指向该 main commit；本次未发现更晚提交。
- 当前开放 PR：0（GitHub PR 查询）。
- 当前开放 Issue：0（GitHub Issue 搜索）。
- 已记录合并 PR：#2–#13，共 12 个（含 PR #12、#13）。
- PR #13 合并后 main 的 post-merge CI、CodeQL 和安装矩阵已完成，结果见下节。

### main post-merge 验证

- CI run [44973055785](https://github.com/Tony855/foodflow/actions/runs/44973055785)：validate、MySQL 8.4、MariaDB 10.11、11.4、11.8、12.3 全部 success。工作任务日志确认 finance integration、migration、backup/restore 和 Telegram outbox integration 子任务执行成功。
- Daily Security and Quality Audit run [44973055766](https://github.com/Tony855/foodflow/actions/runs/44973055766)：CodeQL static security analysis success；Dependencies and regression suite = skipped（push 事件按 workflow 条件跳过，不能计为执行通过）。
- Installer Compatibility run [44973055751](https://github.com/Tony855/foodflow/actions/runs/44973055751)：Debian 12/13、Ubuntu 22.04/24.04/26.04 全部 success。
- 因此 main SHA `5d3060b...` 的 post-merge CI/数据库矩阵、CodeQL job 和安装兼容矩阵已完成并成功；完整依赖/回归任务没有在该 push run 上执行。
- 该 main commit 对应 PR #13 的合并内容。PR #13 head 上已执行完整 Dependencies and regression suite、CodeQL、CI/数据库矩阵和安装矩阵并全部成功；该 head 的全量 npm audit 输出 0 vulnerabilities。此 PR-head 证据不能冒充 main schedule run。

### 依赖、测试和安全证据

- PR #13 head 的 `npm audit --audit-level=moderate`：0 vulnerabilities；生产依赖审计 `npm audit --omit=dev --audit-level=high`：0 vulnerabilities。
- Node suite：805 tests，779 pass、0 fail、26 skipped；26 项为通用测试任务未配置 `MYSQL_INTEGRATION_URL` 的独立数据库测试。
- MySQL/MariaDB 集成测试单独运行。可核实的 MariaDB 10.11 日志显示 finance integration 23 tests、23 pass、0 fail、0 skipped；session migration、backup/restore 和 Telegram outbox integration 子任务各自通过。
- CodeQL job success 不等于 GitHub 所有安全告警为零。当前集成仍未取得独立 Dependabot / code-scanning alerts 的实时列表，告警清单状态未知。
- 本次未访问生产数据库、客户数据、支付凭据或真实生产环境；未执行生产支付、退款或数据库迁移。

### 每日 schedule 状态

- `daily-security-audit.yml` 与 `installer-compat.yml` 配置 `cron: "0 1 * * *"`（UTC 01:00，即柬埔寨时间 08:00）。
- 当前运行时为 08:05，GitHub Actions runs 列表端点不可由当前连接读取；本次未能确认 2026-11-23 schedule 是否已启动/完成，也未能独立确认 2026-11-22 schedule run。
- 最新可核实的 schedule 记录仍是前述历史 run（2026-11-21）。不能用 PR/push run 代替每日 schedule run。
- 过去记录中的 schedule 时间戳与预期 UTC 时间有偏差，需要继续观察；目前不擅自修改 cron，待取得完整 run list 后再判断是否漏触发或延迟。

### 静态审计与功能验收

- 最近可核实静态候选基线：157 个疑似未使用 i18n key、90 个疑似未使用 CSS class、6 个疑似未使用 window export、174 个动态拼接候选（已识别为误报）。本日 schedule 未能独立确认，因此不声称这些数字今日重新计算。
- 已实现且有自动化测试证据：顾客扫码点餐、桌台/服务员、KDS、收银基础流程、租户/角色核心授权、财务对账/月结核心、备份恢复集成测试。
- 部分实现：ABA PayWay/Bakong adapters 与查询/验证 helper、provider-neutral 财务核心、Telegram outbox/webhook、多节点 Redis/Socket.IO 配置。
- 未闭环：生产支付 callback ingress 与 verified-event processor、自动订单结算/总账过账、完整自动退款 callback、浏览器完整 E2E 与 coverage gate。
- 生产验收阻塞：支付方 sandbox/商户凭据与官方协议、财务账户映射和签字、真实 Telegram staging、生产备份恢复/RPO/RTO、Redis/Socket.IO 多节点故障注入、真实门店设备/打印机验收。

### main branch protection / rulesets

- 最新可核实管理状态来自 2026-11-22 的读取：`protected=false`、branch protection disabled、required status enforcement off、rulesets 列表为空。
- 本日无法通过当前 GitHub 集成重新读取这些管理端点；不得把 2026-11-22 的读数冒充 2026-11-23 的实时确认。
- **高优先级治理风险仍未解除（最新已核实状态为未启用）**。管理员必须在 Settings → Rules → Rulesets 对 main 启用 PR、required checks（validate、MySQL 8.4、MariaDB 10.11/11.4/11.8/12.3、CodeQL、Debian 12/13、Ubuntu 22.04/24.04/26.04）、禁止 force-push 和删除，并在生效后重新验证。

### 下一批优先事项

1. 取得 main SHA `5d3060b...` 的每日 schedule runs/checks 列表，核实 2026-11-23 完整依赖审计、静态审计、i18n 与测试结果；若未触发，分析时间偏差后通过 PR 调整。
2. 管理员启用 main branch protection / rulesets 和全部 required checks。
3. 增加浏览器 E2E（顾客下单 → KDS → 收银 → 退款）与跨租户对象授权攻击测试。
4. 在 sandbox 与财务审批后推进 ABA/Bakong callback、KHQR、退款及总账闭环。
5. 完成 Telegram 多商户 staging、生产备份恢复演练/RPO/RTO 与多节点故障注入。
6. 对静态候选逐项分类；不得仅凭启发式结果批量删除。


## 15. 2026-11-24 每日复核

本节记录 2026-11-24 08:35（Asia/Phnom_Penh）复核。只将可核实的 API/Actions 证据计为事实；当前 main push 的检查仍在运行。

### 仓库、PR、Issue 与 main

- 最新 main SHA：`8c4f44b0845f515c4b1a4cc5ab537c1c197bec38`，由 PR #14 squash merge 产生。
- PR #14：已合并，merge commit 为 `8c4f44b0845f515c4b1a4cc5ab537c1c197bec38`；只修改审计文档，无应用代码、业务/支付规则、数据库迁移或生产凭据变更。
- 已记录合并 PR：#2–#14，共 13 个。
- 当前开放 PR：0；当前开放 Issue：0（GitHub API 搜索结果）。
- PR #14 最新 head `77786dc4096e3e53d7bed05d5896240ef2c4fab5` 的 CI、完整依赖/回归审计、CodeQL、数据库矩阵及安装兼容矩阵全部 success；无 review threads、无 review submissions、无冲突。已转 Ready 并 squash merge。

### PR #14 head 验证证据

- CI run [45092630945](https://github.com/Tony855/foodflow/actions/runs/45092630945)：validate、MySQL 8.4、MariaDB 10.11/11.4/11.8/12.3 全部 success。
- Daily Security and Quality Audit run [45092630908](https://github.com/Tony855/foodflow/actions/runs/45092630908)：Dependencies and regression suite success；CodeQL success。
- Installer Compatibility run [45092630930](https://github.com/Tony855/foodflow/actions/runs/45092630930)：Debian 12/13、Ubuntu 22.04/24.04/26.04 全部 success。
- PR #14 仅变更 `docs/FEATURE-AUDIT-STATUS-2026-11-19.md`，无业务代码或迁移。

### 最新每日 schedule（2026-11-23）

- Daily Security and Quality Audit schedule run [45141719537](https://github.com/Tony855/foodflow/actions/runs/45141719537)：success；Dependencies and regression suite 与 CodeQL 均 success。运行 SHA 为 `5d3060b45f9ff7f8f4f26806bafd494432a8103f`（PR #14 合并前的 main，PR #14 仅文档）。
- Installer Compatibility schedule run [45141103249](https://github.com/Tony855/foodflow/actions/runs/45141103249)：success；Debian 12/13、Ubuntu 22.04/24.04/26.04 全部 success。
- 完整 npm audit 两次输出 `found 0 vulnerabilities`；Node suite：805 tests，779 pass、0 fail、26 skipped（26 项因通用任务未配置 `MYSQL_INTEGRATION_URL`，独立数据库矩阵另行执行）。
- 本次 schedule 在 2026-11-23 约 08:49Z（柬埔寨时间 15:49）才记录成功，较 cron 目标 UTC 01:00 明显延迟。之前 11-20、11-21、11-22 的 schedule 记录也有较大延迟。GitHub schedule 可能延迟，暂不擅自改 cron。
- 2026-11-24 的 schedule run 截至本次 08:35（柬埔寨时间）尚未出现在 main runs 列表；继续观察，不能将 main push 或前一天 schedule 冒充本日 schedule。

### PR #14 合并后的 main 验证（SHA `8c4f44b...`）

- CI run [45306254757](https://github.com/Tony855/foodflow/actions/runs/45306254757)：MySQL 8.4 success；validate 与 MariaDB 10.11/11.4/11.8/12.3 jobs 仍 in_progress。
- Daily Security and Quality Audit run [45306254883](https://github.com/Tony855/foodflow/actions/runs/45306254883)：CodeQL in_progress；Dependencies and regression suite = skipped（push 事件按条件跳过，不能计作执行成功）。前一天 schedule run 的完整审计成功，但 SHA 不同。
- Installer Compatibility run [45306254945](https://github.com/Tony855/foodflow/actions/runs/45306254945)：Ubuntu 26.04、Debian 12 success；Ubuntu 22.04、Ubuntu 24.04、Debian 13 仍 in_progress。
- **合并后 main 检查尚未全部完成，不能报告 post-merge 全部通过。**

### 依赖、安全及静态审计

- 最新完整 npm audit 证据来自 2026-11-23 schedule SHA `5d3060b...`，结果 0 vulnerabilities；PR #14 仅文档变更。
- CodeQL 作业于 2026-11-23 schedule 成功。Dependabot/code-scanning alerts 的独立实时清单仍未取得；不能宣称所有 GitHub 安全告警为零。
- 最新可核实静态候选基线：157 疑似未使用 i18n key、90 疑似未使用 CSS class、6 疑似未使用 window export、174 动态拼接候选（已识别为误报）。这些数字来自已记录审计日志，不声称今日重新计算或人工确认；未逐项核实前禁止批量删除。
- 认证授权、跨租户隔离、KHQR/退款幂等、财务数据完整性及备份恢复的自动化测试仍有历史证据；生产渗透测试、真实支付方 sandbox、财务签字、恢复演练和浏览器 E2E 未完成。

### main branch protection / rulesets

- 本次 Rulesets API 读取结果：`[]`（空列表）。
- Branch protection endpoint 返回 403 `Resource not accessible by integration`，今日无法重新读取其直接状态。
- 最近一次可核实直接 branch-protection 读数（2026-11-22）为 `protected=false`、protection disabled、required status enforcement off。
- **高优先级治理风险仍未解除（最新已核实状态为未启用）**。管理员须对 main 设置 PR required、required status checks（validate、MySQL 8.4、MariaDB 10.11/11.4/11.8/12.3、CodeQL、Debian 12/13、Ubuntu 22.04/24.04/26.04）、禁止 force-push 和删除；启用后须重新读取验证。

### 下一批优先事项

1. 等待 main SHA `8c4f44b...` 的 CI、数据库矩阵、CodeQL 与安装矩阵全部结束，记录最终 post-merge 状态。
2. 继续核实 2026-11-24 schedule 是否延迟触发；观察后再判断是否通过 PR 调整 cron。
3. 管理员启用并验证 main protection / rulesets。
4. 批量增加顾客下单 → KDS → 收银 → 退款浏览器 E2E，以及跨租户攻击测试。
5. 在支付方 sandbox 与财务审批后闭环 ABA/Bakong/KHQR callback、退款和总账；缺凭据/审批时不得改变规则。
6. 完成 Telegram staging、生产备份恢复演练、RPO/RTO、多节点故障注入，并人工分类静态候选警告。


### 15.1 PR #14 合并后 main checks 最终结果（2026-11-24 08:38，Asia/Phnom_Penh）

- main SHA `8c4f44b0845f515c4b1a4cc5ab537c1c197bec38` 的 CI run [45306254757](https://github.com/Tony855/foodflow/actions/runs/45306254757) 最终全部 success：validate、MySQL 8.4、MariaDB 10.11、11.4、11.8、12.3。
- Daily Security and Quality Audit push run [45306254883](https://github.com/Tony855/foodflow/actions/runs/45306254883)：CodeQL success；Dependencies and regression suite = skipped（push event 条件）。此 SHA 的代码与 PR #14 仅文档更新；完整依赖/回归任务已在 2026-11-23 schedule run [45141719537](https://github.com/Tony855/foodflow/actions/runs/45141719537) 上成功执行。
- Installer Compatibility run [45306254945](https://github.com/Tony855/foodflow/actions/runs/45306254945) 五种环境全部 success：Debian 12/13、Ubuntu 22.04/24.04/26.04。
- 因此 PR #14 merge commit 的 post-merge CI、数据库矩阵、CodeQL job 和安装兼容矩阵全部完成并成功；完整依赖/回归在 post-merge push run 中被跳过，不计作执行通过。



### 15.2 PR #16 合并后的 main 复核（2026-11-24，Asia/Phnom_Penh）

本节为 15.0/15.1 之后的增量复核；以下 SHA、run 与结果优先用于描述 PR #16 合并后的当前状态。历史小节保留审计轨迹，不应再将其中的旧 main SHA 当作当前 main。

- PR #16（安装器仓库路径、Git 来源验证、Token 安全处理与部署文档）已于 2026-11-24 03:16:33 UTC squash merge。merge commit：`ca9d873c87a731afcee0293b72d57fe044901ca3`；main 当前指向该提交。
- PR #16 head `9181d98862f1947f55ff6cd965cf969de50b98af` 的 CI run [45318065978](https://github.com/Tony855/foodflow/actions/runs/45318065978)、Daily Security and Quality Audit run [45318066024](https://github.com/Tony855/foodflow/actions/runs/45318066024)、Installer Compatibility run [45318066033](https://github.com/Tony855/foodflow/actions/runs/45318066033) 全部 success；所有 job 均完成。
- 合并后 main push 的 CI run [45318354683](https://github.com/Tony855/foodflow/actions/runs/45318354683)：validate、MySQL 8.4、MariaDB 10.11/11.4/11.8/12.3 全部 success。validate 测试日志：809 tests、783 pass、0 fail、26 skipped；26 项因该通用 job 未配置 MYSQL_INTEGRATION_URL 而跳过，独立 MySQL/MariaDB 集成矩阵已执行成功。生产依赖审计输出 found 0 vulnerabilities。
- 合并后 main push 的 Installer Compatibility run [45318354604](https://github.com/Tony855/foodflow/actions/runs/45318354604)：Debian 12/13、Ubuntu 22.04/24.04/26.04 全部 success。
- 合并后 main push 的 Daily Security and Quality Audit run [45318354622](https://github.com/Tony855/foodflow/actions/runs/45318354622)：CodeQL success；Dependencies and regression suite 为 skipped（workflow 条件明确不在 push 事件运行该 job）。不得将 skipped 记录为完整依赖审计通过。最近一次完整 schedule 证据仍为 2026-11-23 run [45141719537](https://github.com/Tony855/foodflow/actions/runs/45141719537)，运行 SHA `5d3060b45f9ff7f8f4f26806bafd494432a8103f`，其依赖与回归、CodeQL 均 success；它不是 PR #16 合并后的 SHA。
- 仓库 main 分支保护读取：GitHub branch API 返回 `protected=false`，protection disabled，required status enforcement off；Rulesets 列表为空。该项仍是高优先级治理风险，尚未由代码或 CI 解决。当前连接无法通过只读 GitHub 接口替管理员写入分支保护设置。
- PR #15（本审计文档）分支基于旧 main `8c4f44b...`，相对当前 main `ca9d873...` 落后 1 个提交；本节更新后必须对最新 PR head 重新跑检查，不得沿用此前旧 head 的检查结果。

### 下一批行动

1. 核验 2026-11-24 的每日 schedule 是否实际触发并完成完整依赖/回归审计；若仍未出现，记录为待观察，不用 push 事件替代。
2. 管理员启用 main branch protection / rulesets，要求 PR 与全部关键 CI、安全、数据库和安装兼容检查；禁止 force-push 与删除，并在启用后读取验证。
3. 继续为顾客下单 → KDS → 收银 → 退款补充浏览器端到端验收，以及跨租户对象级授权测试。
4. 真实支付方 sandbox、财务账户映射与签字、Telegram 多商户 staging、生产备份恢复/RPO/RTO、多节点故障注入仍需真实环境和授权，不能由静态测试代替。


### 15.3 PR #17 合并后的 main 完整复核（2026-11-24 03:32 UTC）

本节记录 PR #17 合并后 main SHA `3d6635d96071f4658a26c1f837140782c3383dde` 的同一提交验证结果。PR #17 仅调整 `.github/workflows/daily-security-audit.yml` 的依赖/回归任务条件，将 `push` 事件纳入执行范围；没有修改应用业务逻辑、数据库 schema 或生产凭据。

#### PR #17 与 main 工作流

- PR #17（`ci: run dependency regression audit on main pushes`）head `e01d616ada072c91ee1831fa81b1e79eff1717d2` 的 CI、Installer Compatibility、Daily Security and Quality Audit 全部 success；MariaDB/MySQL 矩阵、五种安装系统、Dependencies and regression suite、CodeQL 均完成。
- PR #17 于 2026-11-24 03:27:45 UTC squash merge；merge commit/main HEAD：`3d6635d96071f4658a26c1f837140782c3383dde`。
- main push CI [45319678261](https://github.com/Tony855/foodflow/actions/runs/45319678261)：validate、MySQL、MariaDB 10.11/11.4/11.8/12.3 全部 success。
- main push Installer Compatibility [45319678264](https://github.com/Tony855/foodflow/actions/runs/45319678264)：Debian 12/13、Ubuntu 22.04/24.04/26.04 全部 success。
- main push Daily Security and Quality Audit [45319678342](https://github.com/Tony855/foodflow/actions/runs/45319678342)：Dependencies and regression suite success；CodeQL success。**修复后 push 事件不再跳过完整依赖/回归任务。**
- 三个 main push workflows 均以同一 SHA `3d6635d...` 运行并最终 completed/success；无跨 SHA 结果混用。

#### 依赖、测试和静态安全扫描

- main push validate 日志：783 pass、0 fail、26 skipped。26 项是未在通用 validate job 中配置 `MYSQL_INTEGRATION_URL` 的独立数据库测试；不能把 skipped 计为通过。
- main push 的完整依赖/回归 job：`npm audit --audit-level=moderate` 与 `npm audit --omit=dev --audit-level=high` 均输出 `found 0 vulnerabilities`；回归日志显示 783 pass、26 skipped。
- MariaDB 11.4 和 12.3 集成任务日志分别显示主 Node 测试 782 pass、27 skipped，随后 finance integration 23 pass、0 skipped；其他迁移/集成子任务各有独立成功记录。不同 job 因环境变量配置不同而有不同 skipped 数，不能合并成一个未经核实的总测试数。
- CodeQL 成功扫描本次调用范围内 305/305 个 JavaScript 文件及 11/11 个 HTML 文件。CodeQL job success 不等于所有 GitHub code-scanning / Dependabot alerts 为零；当前仍未取得独立 alerts 清单。
- validate 与数据库日志中的 Redis 默认配置提示属于测试容器环境信息；对应 jobs 成功，不作为应用失败报告。

#### 仓库治理与开放工作

- 当前开放 PR：0；当前开放 Issue：0（合并后 API 复核）。
- Rulesets API 返回空列表；main branch protection endpoint 返回 403 `Resource not accessible by integration`。当前连接无法读取 branch protection 管理接口，不能证明 required checks 或保护规则已启用。
- **高优先级治理风险仍待管理员处理**：在 GitHub Settings → Rules → Rulesets 为 main 配置 PR required、required status checks（validate、MySQL、MariaDB 10.11/11.4/11.8/12.3、Dependencies and regression suite、CodeQL、Debian 12/13、Ubuntu 22.04/24.04/26.04），禁止 force-push 与删除；设置后需重新读取验证。
- 生产验收仍未闭环：支付方 sandbox/商户凭据及官方协议、生产支付 callback ingress/verified-event processor、自动退款 callback、自动订单结算与总账过账、财务账户映射及签字、Telegram 多商户 staging、生产备份恢复与 RPO/RTO、多节点 Redis/Socket.IO 故障注入、真实门店设备/打印机和完整浏览器下单→KDS→收银→退款 E2E、跨租户/跨门店对象授权攻击测试。
- 静态审计候选（157 疑似未使用 i18n key、90 疑似未使用 CSS class、6 疑似未使用 window export、174 动态拼接候选）尚未逐项人工分类；不得仅凭启发式批量删除。
- 本轮只在 GitHub Actions 测试环境执行验证；未访问生产数据库、客户数据或支付凭据，未执行生产支付/退款/迁移。

#### 下一批行动

1. 追加并验证浏览器端到端订单旅程及跨租户/门店对象授权攻击测试。
2. 在真实支付方 sandbox 与财务审批到位后，闭环支付回调、退款和总账过账。
3. 完成 Telegram 多商户 staging、生产备份恢复演练/RPO/RTO 和 Redis 多节点故障注入。
4. 由仓库管理员启用 main branch protection / rulesets，并验证 required checks 生效。
5. 人工分类静态审计候选，不按启发式结果直接删除。


## 16. 2026-11-25 每日全面审计（Asia/Phnom Penh 08:31）

本节记录今日审计快照；旧章节中的 SHA、PR 数量和状态均为历史记录，当前状态以本节和 GitHub 实时结果为准。此更新在独立 PR 中提交，不直接写入 main。

### main 与合并记录

- 本次审计开始时最新 main：`0e806d9ecfb6d453330ce74dd4de43e49fd0fd03`。
- PR #41（`style(cashier): consolidate order tag CSS）已 squash merge，合并提交：`0e806d9ecfb6d453330ce74dd4de43e49fd0fd03`；PR head：`84b4b19145c63e8f1c73db6c8756468c9ac20ef5`。
- PR #41 仅变更 `assets/cashier.css` 与 `tests/cashier-order-card-tags-css.test.js`：将重复的订单标签 CSS 合并为唯一规则，保留 `margin-top: 8px`、`width: 100%`、flex/wrap，并补充静态回归测试；没有支付/订单业务规则、数据库迁移或生产凭据变更。
- PR #41 merge 前 head SHA 的 CI、Daily Security and Quality Audit、Installer Compatibility 均成功：CI run `45343831859`、Audit run `45343831775`、Installer run `45343831809`。
- 合并后 main 同 SHA 的工作流正在运行，不能用 PR head 检查替代：
  - CI run `45526485340`：validate 与 MariaDB 10.11/11.4/11.8/12.3 jobs 仍运行；MySQL integration job 已成功。
  - Daily Security and Quality Audit run `45526485339`：Dependencies/regression 与 CodeQL jobs 仍运行。
  - Installer Compatibility run `45526485361`：Debian 12/13、Ubuntu 22.04/24.04/26.04 jobs 仍运行。
- 合并后检查尚未全部完成，故本节写入时不能确认 main 的 post-merge CI/security/installer 完整通过。

### PR / Issue 状态

- 开放 PR：#19（Draft，旧审计文档）、#33（admin 1024px CSS）、#36（super dashboard unused CSS）、#37（admin unused form/tab-icon CSS）。
- PR #33、#36、#37 当前 head 的 CI、Audit、Installer 检查历史结果均为 success；但它们的 base SHA 仍是合并 PR #41 前的 `a315a710222a6d8c9b739073fb215455d9c1ccec`。需要刷新/更新基线并重新验证；不以旧 base 检查直接合并。
- PR #37 的 GitHub mergeable 状态为 false，需解决冲突/不可合并状态后再验证。PR #19 仍为 Draft，不推进合并。
- 当前开放 issue：0。

### 依赖、安全与静态审计证据

- 最新完成的完整每日审计仍是 2026-11-24 run `45377977891`，针对 main SHA `a315a710222a6d8c9b739073fb215455d9c1ccec`。其 Dependencies and regression suite 与 CodeQL jobs 均 success。
- 该每日审计的 `npm audit` / `npm audit --audit-level=moderate` 输出：`found 0 vulnerabilities`。这是 2026-11-24 的扫描结果，不是 2026-11-25 新扫描。
- 2026-11-24 Node 测试：830 tests、804 pass、0 fail、26 skipped。26 项是通用 job 未设置 `MYSQL_INTEGRATION_URL` 的数据库测试；独立 MySQL/MariaDB 集成矩阵负责相应数据库覆盖。
- 2026-11-24 CodeQL job success；本次 invocation 扫描 314/314 JavaScript 文件及 11/11 HTML 文件，SARIF 上传成功。不能据此声称 GitHub 当前全部 code-scanning alerts 已清零。
- 静态审计启发式警告：157 个疑似未用 i18n key、79 个疑似未用 CSS class、6 个疑似未用 `window.xxx` 导出。未人工确认前不批量删除；这些不是已确认缺陷或本日重新计算结果。
- CI Redis 容器日志提示 `vm.overcommit_memory` 未启用及使用默认 Redis 配置；另有 CodeQL cache reservation warning。它们是测试环境/缓存警告，未导致该审计失败，不代表已验证生产 Redis 配置。
- Dependabot 的 weekly npm / GitHub Actions 更新配置存在；但本次连接无法读取 Dependabot alerts 与 code-scanning alerts 的实时列表（接口权限/可访问性受限），因此告警总数状态为未知，不能报告为零。
- 2026-11-25 main post-merge Daily Audit 尚未完成；需等 run `45526485339` 结束后才能报告当日扫描与回归结果。

### 治理风险（高优先级）

- main 分支 API 返回 `protected=false`；仓库 rulesets 查询返回空列表。Branch-protection 读取接口对当前 GitHub 连接返回 403（权限不足）。
- **main 分支保护尚未启用/无法验证生效**。需要仓库管理员设置 PR-only、required checks（CI validate、MySQL/MariaDB 集成、CodeQL/依赖审计、Debian/Ubuntu installer matrix）、禁止 force-push 与删除。当前不得宣称 main 已受保护。

### 功能状态与生产验收阻塞

- 顾客扫码点餐、服务员、KDS、收银/退款、商户/门店隔离、财务对账/月结等有代码与细粒度自动化测试证据，但缺真实浏览器端完整旅程、设备、门店及生产验收。
- PayWay/Bakong/KHQR：验证 helper/adapters 与测试存在；生产 callback ingress、verified-event processor、自动订单结算、退款回调和自动总账过账仍需 provider sandbox、真实凭据、账户映射与财务确认。没有在本轮改动或自动验证业务规则。
- Telegram outbox/webhook 代码有测试，worker 默认关闭；真实 bot、multi-merchant staging 与恢复验收仍阻塞。
- MySQL/MariaDB 自动化迁移/财务/备份恢复测试有历史证据；未执行生产迁移、生产备份恢复演练或 RPO/RTO 签收。
- 浏览器 E2E、覆盖率门槛、生产 APM/告警、真实打印设备、多节点故障注入仍未验收。未报告虚构的功能完成百分比。

### 下一批优先项

1. 完成 PR #41 merge 后 main SHA `0e806d9ecfb6d453330ce74dd4de43e49fd0fd03` 的 CI、Daily Security and Quality Audit、Installer Compatibility 同 SHA 验证。
2. 更新 PR #33/#36 的 base 并重新跑完整检查；解决 PR #37 的 mergeability blocker；对过期 Draft PR #19 重新核对文档事实。
3. 请求管理员启用 main branch protection/rulesets 并验证 required checks。
4. 增加浏览器 E2E：扫码点餐 → KDS → 收银结算 → 退款；扩展跨租户/门店 IDOR 测试覆盖订单、退款、菜单、打印、Socket.IO、导出。
5. 获得 provider sandbox 与财务审批后再完成 PayWay/Bakong callback、退款、订单与总账闭环；完成 Telegram staging、生产备份恢复/RPO/RTO 和多节点故障注入。
6. 对 157/79/6 静态候选逐项取证，禁止直接批量删除。


#### 16.1 PR #41 合并后验证进度（2026-11-25 08:34）

- main SHA `0e806d9ecfb6d453330ce74dd4de43e49fd0fd03` 的 CI `validate` job 已 success：831 tests、805 pass、0 fail、26 skipped；生产依赖审计输出 `found 0 vulnerabilities`。26 项 skipped 是未在通用 validate job 配置 MySQL integration URL 的数据库集成测试。
- CI run `45526485340`：MySQL finance integration 已 success；MariaDB 10.11/11.4/11.8/12.3 jobs 仍 in progress。validate 已 success。
- Installer run `45526485361`：Debian 12/13、Ubuntu 24.04/26.04 已 success；Ubuntu 22.04 仍 in progress。
- Daily Audit run `45526485339`：Dependencies/regression 与 CodeQL jobs 仍 in progress。尚未报告本日完整 npm audit、CodeQL 和回归结果。
- PR #42（本审计文档更新）head SHA 在本补充提交后需重新核验其检查；该 PR 保持 Draft，不直接合并 main。


#### 16.2 Main post-merge audit/security/installer 已完成（2026-11-25 08:35）

- Daily Security and Quality Audit run `45526485339`（同 SHA `0e806d9ecfb6d453330ce74dd4de43e49fd0fd03`）：Dependencies and regression suite = success；CodeQL static security analysis = success。
- Installer Compatibility run `45526485361`：Debian 12、Debian 13、Ubuntu 22.04、Ubuntu 24.04、Ubuntu 26.04 全部 success。
- Main CI run `45526485340`：validate、MySQL integration、MariaDB 11.8、12.3 已 success；MariaDB 10.11 与 11.4 仍 in progress。CI 数据库矩阵尚未全完成。
- 因此 main 同 SHA 的完整 CI（包括 MariaDB 10.11/11.4）仍待完成；不可提前宣告全部 post-merge CI 成功。


#### 16.3 PR #41 合并后 main 全部 CI / 数据库矩阵完成（2026-11-25 08:36）

- main CI run `45526485340` 同 SHA `0e806d9ecfb6d453330ce74dd4de43e49fd0fd03` 的全部 jobs 已 success：validate、MySQL integration、MariaDB 10.11/11.4/11.8/12.3。
- validate：831 tests、805 pass、0 fail、26 skipped；生产依赖审计 `found 0 vulnerabilities`。26 项 skipped 的通用 job 缺少 MySQL integration URL，数据库矩阵在独立 jobs 中执行。
- MySQL 8.4 与 MariaDB 10.11/11.4/11.8/12.3 finance integration：每个矩阵 job 的 23 tests、23 pass、0 fail、0 skipped；另外 session-token migration、Telegram outbox/migration 等独立集成子测试均 success。
- Daily Security and Quality Audit run `45526485339`：Dependencies and regression suite 与 CodeQL 均 success；本次 npm audit 两次输出均为 `found 0 vulnerabilities`。CodeQL 扫描 315/315 JavaScript、11/11 HTML 文件，SARIF upload 完成，job success。
- Installer Compatibility run `45526485361`：Debian 12/13、Ubuntu 22.04/24.04/26.04 全部 success。
- 因此 PR #41 squash merge 后 main SHA `0e806d9ecfb6d453330ce74dd4de43e49fd0fd03` 的 post-merge CI、数据库矩阵、Daily Security and Quality Audit/CodeQL 与安装矩阵全部完成并成功。该结果只证明自动化验证，不等于真实生产支付、设备或灾备验收。


## 17. 2026-11-26 每日全面审计（Asia/Phnom Penh 08:35）

本节记录 2026-11-26 可核实的 GitHub 数据、PR head 检查与代码/测试证据。未取得的管理端、生产环境和 scheduled-run 证据明确标为未知；本更新仍通过独立 PR，不直接推送 main。

### 最新 main、合并与 Issues

- 最新可核实 main SHA：`0e806d9ecfb6d453330ce74dd4de43e49fd0fd03`，本次 commit 搜索未发现更新提交。
- PR #41 已 squash merge；merge commit 为上述 SHA。其 post-merge CI、MySQL 8.4、MariaDB 10.11/11.4/11.8/12.3、CodeQL/依赖审计与五种安装兼容测试均已于 2026-11-25 完成成功。此处以 PR #41 合并后同 SHA run 记录为证据。
- 开放 PR：#42（本审计记录 Draft）、#33（admin 1024px CSS）、#36（super dashboard CSS cleanup）、#37（admin CSS cleanup，mergeable=false）、#19（旧审计文档 Draft）。
- GitHub issue 查询本轮返回 0 个开放 Issue；搜索 API 未返回条目。
- PR #33、#36、#37、#19 相对最新 main 均已分叉/落后：#33 behind 6、ahead 2；#36 behind 4、ahead 6；#37 behind 4、ahead 3；#19 behind 17、ahead 1。PR #33/#36/#37 的旧 head checks 虽已成功，但这些分支未基于当前 main 重建检查，故本轮不合并；#37 mergeable=false。#19 仍 Draft。

### PR #42 当前 head 的验证（本次更新前）

- PR #42 head：`bf5a45e10a51f936a8bebb753fc4808a407d093f`；Draft，mergeable=true，diff 仅修改审计文档。
- CI run `45526774674`：validate、MySQL integration、MariaDB 10.11/11.4/11.8/12.3 jobs 全部 success。
- Daily Security and Quality Audit run `45526774729`：Dependencies and regression suite、CodeQL static security analysis 全部 success。
- Installer Compatibility run `45526774644`：Debian 12/13、Ubuntu 22.04/24.04/26.04 全部 success。
- 该 head 的完整依赖审计输出 `found 0 vulnerabilities`（两次 npm audit）；Node suite 831 tests、805 pass、0 fail、26 skipped。26 项是通用测试任务未设置 `MYSQL_INTEGRATION_URL` 的数据库测试；独立 MySQL/MariaDB 矩阵另行执行。
- CodeQL 日志显示本次 code-scanning workflow 未发现问题并成功上传 SARIF；这不等于 GitHub 当前所有 Dependabot/code-scanning alert 清单已独立清零，实时 alerts 列表仍无法读取。
- PR #42 的 head checks 完成且成功，但本节更新会改变 head SHA，旧结果不能用于新 head 的合并判定。

### 认证授权、租户隔离、订单/KHQR/退款与财务一致性

- 本轮读取 main 的相关测试文件：`tests/auth-store-scope.test.js`、`tests/order-store-scope.test.js`、`tests/financial-reconciliation-object-authorization.test.js`。这些测试验证失效商户/门店 session fail closed、订单 scope 不依赖伪造 store ID、财务 reconciliation item/alert/exception 跨租户 ID 猜测拒绝且无业务/审计写入、month-close 和 journal export 使用认证租户/actor context。
- PR #42 的完整回归日志也包含 KHQR retry/idempotency、已发行 QR guard、并发状态变化拒绝、事务/审计 rollback、token 不回显、扫描 session rate-limit fail closed 等测试通过记录。
- 这些是自动化/静态测试证据，不是全站生产渗透测试或完整订单→支付→退款→总账真实闭环验收。PayWay/Bakong/KHQR 生产 callback ingress、verified-event processor、自动结算/过账及外部 provider sandbox 仍阻塞；未改变未经审批的支付规则。
- 财务与迁移：MySQL/MariaDB integration jobs 有自动化证据；未执行生产数据库迁移、生产支付/退款或真实备份恢复演练。

### 依赖、代码安全与安装兼容

- PR #42 head 的 npm audit：0 vulnerabilities（head 变化后须重新验证）。
- CodeQL workflow success；独立 Dependabot/code-scanning alerts inventory 本轮无法读取，告警数量未知。
- Dependabot weekly npm 与 GitHub Actions 更新配置存在；本轮未读取可用的独立 Dependabot alerts 列表。
- PR #42 head 的 CI 数据库矩阵与安装兼容矩阵均已成功；新 head 更新后必须重新运行。
- Main 的 schedule-triggered run 列表当前无法由连接读取（workflow-run 查询仅返回 PR-triggered runs）；因此不声称 2026-11-26 main schedule run 已成功。PR audit run 结果与 main schedule 结果不可互换。

### 静态警告与功能状态

- 最近可核实的静态启发式候选仍是 157 个疑似未用 i18n key、79 个疑似未用 CSS class、6 个疑似未用 `window.xxx` 导出、174 个动态拼接候选（历史已识别误报）；本日未重新计算/人工逐项确认，不据此删除。
- 核心点餐、桌台/服务员、KDS、收银/退款、租户/门店授权、财务对账/月结：代码及细粒度自动化测试有证据；真实浏览器 E2E、现场设备、跨租户全对象攻击测试与生产验收仍部分/阻塞。
- Telegram outbox/webhook 有代码与测试，worker 默认关闭；真实 Bot、多商户 staging、失败恢复验收仍阻塞。
- 数据库迁移、备份/恢复测试有 CI 证据；真实生产恢复/RPO/RTO 签收未完成。
- 未计算或宣称虚构功能完成百分比。

### main 分支保护 / rulesets — 高优先级治理风险

- 最近直接可核实的 branch protection 读数为 disabled/`protected=false`（2026-11-25）；本轮 branch-protection 端点仍无法通过当前连接读取（403 权限限制）。
- 本轮未取得新的 Rulesets API 读取；最近可核实的直接读数为空列表，无法确认 required checks 强制生效。
- **高优先级风险：main 保护未启用或无法验证生效。** 管理员需配置 PR-only、required checks（validate、MySQL/MariaDB 矩阵、完整依赖/回归、CodeQL、五种安装环境）、禁止 force-push 和删除，并在启用后重新读取确认。不得声称 main 已受保护。

### 下一批优先项

1. 更新 PR #33/#36/#37 至最新 main 并重新运行完整 checks；解决 #37 mergeability；对 #19 重新核对事实并决定关闭/更新。
2. 由管理员启用并验证 main branch protection/rulesets。
3. 增加完整浏览器 E2E（扫码点餐→KDS→收银→退款）及跨租户对象级测试，涵盖订单、退款、菜单、打印、Socket.IO、导出。
4. 在真实 provider sandbox 与财务审批后闭环 PayWay/Bakong/KHQR callback、退款、订单与总账；完成 Telegram staging、生产备份恢复/RPO/RTO、多节点故障注入。
5. 静态候选逐项取证；未经确认不得批量删除。


## 18. 2026-11-27 每日全面审计（08:41 Asia/Phnom Penh）

本节记录今日已可核实的 GitHub 状态、合并与 post-merge 工作流。对尚在运行、权限不可读或需要生产/人工验收的事项明确保留阻塞；此更新在独立分支/PR 提交，不直接推送 main。

### Main、PR #42 合并与 post-merge 验证

- 本轮开始时 main SHA 为 `0e806d9ecfb6d453330ce74dd4de43e49fd0fd03`；PR #42（`docs: record 2026-11-25 and 26 daily audits`）在检查全通过后转为 Ready，并于 2026-11-27 01:42:21 UTC squash merge。
- PR #42 head SHA：`486c2c6039889711a30e7360cffc05a698e563b4`；merge commit/main SHA：`69bdee0e7cea1320ffb7448f2238d31c73a684d4`。
- PR #42 diff 仅更新 `docs/FEATURE-AUDIT-STATUS-2026-11-19.md`，7 commits、144 行新增；无业务/支付规则、schema/migration、生产凭据或生产配置变更。
- PR #42 最新 head 的 CI run `45737123466`、Daily Security and Quality Audit run `45737123485`、Installer Compatibility run `45737123871` 全部 success。CI 的 validate、MySQL 与 MariaDB 10.11/11.4/11.8/12.3 jobs；Audit 的 Dependencies/regression 与 CodeQL jobs；安装兼容五种环境均已完成成功。该 PR head 检查用于 PR 合并前判定。
- Merge commit `69bdee0e7cea1320ffb7448f2238d31c73a684d4` 的 main push post-merge 工作流目前尚未完成：CI run `45924094284`、Daily Security and Quality Audit run `45924094324`、Installer Compatibility run `45924094241` 均 in progress。不能以 PR head 检查代替 main post-merge 检查。

### PR / Issue 当前状态

- 开放 Issues：0（本次 repository-scoped issue search 未返回开放 issue）。
- 开放 PR：#19（Draft）、#33、#36、#37；PR #42 已合并。
- PR #33：head `c8e3ab98f3a080d648dd845f5945da3737b5b7b6`，相对 main ahead 2 / behind 7，mergeable=false；变更涉及 admin 1024px offset/padding 与静态回归测试。旧 head CI/Audit/Installer 曾 success，但基线过期，不据此合并。
- PR #36：head `1f114fc094c54bfbdb41e108f4b99abd2c7e793c`，ahead 6 / behind 5，mergeable=false；旧 head 移除 super dashboard CSS，补静态测试。main 已包含部分 selector 清理，但 `.login-lang-select` 与 `.stat-card .unit` 仍存在；代码搜索本轮服务暂时断开，未确认动态引用，因此不直接删除或合并。
- PR #37：head `9c68cf700f8044d1b8f5276735e6cd831ad681be`，ahead 3 / behind 5，mergeable=false；`.admin-form` 删除已在 main 出现，但 `.tab-icon` selector 仍存在。未完成引用核查和冲突处理，不合并。
- PR #19：head `e8010fe3db4fa7cc99853f746c86062a42461cbd`，ahead 1 / behind 18，mergeable=false，仍 Draft；其文档基线过期，需重新核实或关闭。
- 上述 PR 的旧检查历史成功不等于当前基线的完整验证；需先更新/重建 branch，核对 diff，再在最新 head 运行全部适用检查。

### 依赖、漏洞与代码安全

- 最近已完成的 main 每日审计证据是 2026-11-26 run `45790785256`，main SHA `0e806d9ecfb6d453330ce74dd4de43e49fd0fd03`：Dependencies/regression 与 CodeQL jobs success。Installer run `45790430092` 同 SHA 的五种 Debian/Ubuntu 环境 success。
- 该已完成审计的 npm audit 与完整 regression suite success；历史同 SHA 日志曾报告 0 vulnerabilities，但今日 main SHA `69bdee0e7cea1320ffb7448f2238d31c73a684d4` 的审计仍在运行，今日最新结果尚未知。
- 今日 main push Audit run `45924094324`：Dependencies and regression suite 与 CodeQL jobs 均 in progress；不能报告今日新 head 已扫描成功。
- Dependabot weekly npm/Actions 更新配置已有历史证据；本轮 GitHub connector 无法读取 Dependabot alert 与 code-scanning alert 独立清单，告警数量未知。CodeQL job success 不能等同于全部 GitHub alerts 清零。
- Code-search 请求本轮出现连接中断，故未批量删除疑似未使用 CSS。静态候选基线 157 i18n、79 CSS、6 window export、174 动态拼接误报是历史数据，本日未重新计算/人工分类。

### 认证授权、租户隔离、订单、KHQR、退款与财务

- main 已有 `tests/auth-store-scope.test.js`、`tests/order-store-scope.test.js`、`tests/financial-reconciliation-object-authorization.test.js` 的细粒度自动化证据：失效 session fail closed、订单店铺 scope、财务对账对象跨租户 ID 猜测拒绝且无写入、month-close actor context 与 journal export tenant scope。
- 已有 KHQR idempotency/retry、issued QR state guard、并发状态变化拒绝、事务/审计 rollback 与 token 不回显测试历史证据。此类测试不是全站渗透或真实支付闭环验收。
- PayWay/Bakong/KHQR 生产 callback ingress、verified-event processor、自动订单结算、退款 callback 与自动总账过账仍需 provider sandbox、真实凭据、账户映射和财务批准；本轮未改变业务/支付规则。
- MySQL/MariaDB 数据库矩阵有迁移/财务集成/备份恢复自动化证据；未执行生产数据库迁移、真实支付、退款或生产灾备演练。

### 数据库、安装、前后端功能与验收阻塞

- PR #42 head 的数据库集成矩阵与安装兼容矩阵全部 success；merge commit `69bdee0e7cea1320ffb7448f2238d31c73a684d4` 的 CI/安装矩阵目前仍运行，尚无 post-merge 结论。
- 顾客扫码点餐、服务员/桌台、KDS、收银/退款、租户隔离、财务对账/月结等核心代码和细粒度测试有证据；真实手机/打印设备、浏览器完整旅程、全站跨租户 IDOR、现场和生产验收未完成。
- Telegram outbox/webhook 有代码与测试、worker 默认关闭；真实 bot、多商户 staging 与恢复验收仍阻塞。
- 生产备份恢复/RPO/RTO 签收、APM/告警、Redis/Socket.IO 多节点故障注入、覆盖率门槛及真实设备验收未完成。
- 不报告虚构的功能完成百分比；代码/文档存在不等于生产功能验收。

### main branch protection / rulesets — 高优先级治理风险

- 本轮 rulesets endpoint 读数为空列表（`[]`）；branch-protection endpoint 返回 403 权限不足，无法直接读取当前保护配置。此前直接读取曾报告 `protected=false`，但本轮不能验证是否已改变。
- **高优先级风险：main 保护尚未验证生效，不能声称已受保护。** 管理员应配置 PR-only、required checks（CI validate、MySQL/MariaDB、完整依赖/回归、CodeQL、Debian/Ubuntu installer matrix）、禁止 force-push/删除，并启用后重新读取验证。

### 下一批计划

1. 完成 main SHA `69bdee0e7cea1320ffb7448f2238d31c73a684d4` 的 post-merge CI、Daily Security Audit/CodeQL 与 Installer Compatibility；检查失败则读取日志修复并重新验证。
2. 将 PR #33/#36/#37 更新至最新 main，解决 mergeability，逐项确认 CSS 引用及 diff，再在新 head 上跑完整检查；对 #19 重新核实内容/基线并决定更新或关闭。
3. 管理员启用 main protection/rulesets，并验证 required checks 生效。
4. 建立浏览器 E2E：扫码下单→KDS→收银→退款，扩展跨租户对象授权测试。
5. 在支付方 sandbox 和财务审批可用后闭环 callback、退款和总账；完成 Telegram staging、生产备份恢复/RPO/RTO、多节点故障注入。
6. 重新运行静态审计并对候选逐项取证，禁止按启发式结果批量删除。


#### 18.1 PR #43 合并后的复核及 CSS 批次跟踪（2026-11-27 08:47）

- PR #43（今日审计文档）head `08fb507bba40e4a0766d4aec18e8a8c8c30b781b` 的 CI `45924202239`、Daily Security and Quality Audit `45924202212`、Installer Compatibility `45924202202` 全部 success；PR #43 于 2026-11-27 01:45:57 UTC squash merge，main SHA 为 `b2eb432b79ac0b062b5ff87c1cf38951195f1964`。
- PR #43 仅更新本审计文档，60 行新增；未改变业务、支付规则、schema/migration、生产凭据或生产配置。
- PR #43 merge commit 的 main push post-merge CI run `45924436623`、Daily Security and Quality Audit `45924436606`、Installer Compatibility `45924436603` 本次读取时仍 in progress。尚未报告同 SHA post-merge 完整验证成功。
- CSS cleanup 批次 PR #44：将 PR #33/#36/#37 的可安全 CSS cleanup 重新基于最新 main 组合，避免在旧分支直接合并。新 merge commit head `81b051749476f2c3a65f35bc73cbc6f0af413d42` 已将 main 文档提交纳入 PR branch；新 head checks 尚未完成/全部可见，PR 保持 Draft。
- PR #44 变更仅涉及 admin/super CSS 与静态回归测试：1024px admin-modules duplicate rule consolidation、无 source consumer 的 tab-icon、login-lang-select、stat-card unit selector cleanup；不涉及业务/支付规则、schema/migration、凭据或生产配置。旧 PR #33/#36/#37 暂不关闭，待替代 PR 的最新 head 验证成功并合并后再标记 superseded。
- 本次 branch protection/rulesets 读数仍无法验证；高优先级治理风险继续保留。


## 19. 2026-11-28 每日全面审计与 PR #44 合并记录（08:19 Asia/Phnom Penh）

本节记录今日 GitHub 实时状态、PR #44 合并前验证证据及其 main post-merge 检查快照。未取得的安全告警清单和生产验收明确保留未知/阻塞。

### Main 与合并记录

- 最新 main SHA：`d3037c9e84bf86285358317601bd56a019376f11`，PR #44 squash merge。
- PR #44 head：`81b051749476f2c3a65f35bc73cbc6f0af413d42`；merge commit/main SHA：`d3037c9e84bf86285358317601bd56a019376f11`。
- PR #44 diff 仅修改 `assets/admin.css`、`assets/super.css`、`tests/css-audit-cleanup.test.js`，51 additions/5 deletions。包含 admin 1024px duplicate rule consolidation 与 padding 唯一规则、移除无消费者的 `.tab-icon`、`.login-lang-select`、`.stat-card .unit` CSS selector，并新增 3 项静态回归契约测试；未改变业务/支付/退款/财务规则、schema/migration、生产凭据或生产配置。
- PR #44 已在所有适用 head 检查完成成功后转 Ready，并于 2026-11-28 01:20:35 UTC squash merge。旧 PR #33/#36/#37 已评论说明被 #44 替代并关闭；旧审计 Draft PR #19 已评论说明被新审计记录替代并关闭。
- 当前开放 PR：#45（本审计文档 follow-up，待更新本日结果与重新验证）。当前开放 Issues：0。

### PR #44 head 检查证据（merge 前）

- CI run `45924514998`：validate、MySQL 8.4、MariaDB 10.11/11.4/11.8/12.3 全部 success。validate 测试：834 tests、808 pass、0 fail、26 skipped；26 项为通用 validate 未配置 MYSQL_INTEGRATION_URL 的独立数据库测试，数据库矩阵另行运行。
- CI validate production dependency audit：`found 0 vulnerabilities`。
- Daily Security and Quality Audit run `45924515027`：Dependencies and regression suite 与 CodeQL static security analysis 全部 success；完整 npm audit 两次输出均为 `found 0 vulnerabilities`。
- Installer Compatibility run `45924515065`：Debian 12、Debian 13、Ubuntu 22.04、24.04、26.04 全部 success。
- MySQL 8.4 财务集成：23 tests、23 pass、0 fail、0 skipped；session-token migration、backup/restore、Telegram outbox 子测试均 success。MariaDB 10.11/11.4/11.8/12.3 独立集成 jobs 全部 success。
- CodeQL job success，SARIF 分析/上传作业完成；不能据此声称所有 GitHub code-scanning alerts 已清零。

### Main post-merge 检查（当前仍运行）

- Main CI push run `46092622760`：validate、MySQL 8.4、MariaDB 10.11/11.4/11.8/12.3 jobs 当前 in progress。
- Installer Compatibility push run `46092622795`：Debian 12/13、Ubuntu 22.04/24.04/26.04 jobs 当前 in progress。
- Daily Security and Quality Audit push run `46092622799`：Dependencies and regression suite、CodeQL jobs 当前 in progress。
- PR #44 head 检查成功不能替代 main 同 SHA post-merge 检查；本节写入时 main post-merge 尚未完成，不能宣告全部 post-merge 成功。

### 安全告警、依赖与静态审计

- PR #44 head 的 npm audit：0 vulnerabilities；CodeQL job success。
- 本次 GitHub connector 无法读取 Dependabot alerts 与 code-scanning alerts 的独立实时清单；告警数量未知。CodeQL 成功与 npm audit 0 不等同于 GitHub 当前全部 alerts 清零。
- 静态启发式候选基线（157 i18n key、79 CSS class、6 window export、174 动态拼接误报）是历史结果，本日未重新计算或人工逐项核实；不据此批量删除。
- 没有本轮确认的新支付、授权、租户隔离或财务规则漏洞。已有 auth/store scope、order scope、财务对象授权、KHQR 幂等/状态保护、事务 rollback、token redaction 等测试证据仍属于自动化证据，不是完整生产渗透/真实支付验收。

### 功能、迁移与生产验收状态

- 顾客扫码点餐、服务员/桌台、KDS、收银/退款、租户隔离、财务对账/月结：核心代码与测试有证据；真实浏览器 E2E、设备、全站跨租户攻击和生产验收未完成。
- PayWay/Bakong/KHQR 生产 callback ingress、verified-event processor、自动结算、退款 callback 与总账自动过账仍需 provider sandbox、凭据、账户映射和财务审批；本轮未改变业务规则。
- MySQL/MariaDB 自动化迁移/财务/备份恢复测试有通过证据；未执行生产迁移、真实支付/退款或生产备份恢复/RPO/RTO 演练。
- Telegram worker 默认关闭；真实 Bot、multi-merchant staging 与恢复验收仍阻塞。浏览器 E2E、coverage gate、APM/告警、打印设备、多节点故障注入仍未验收。
- 不报告虚构的功能完成百分比。

### main branch protection / rulesets — 高优先级治理风险

- 本次 main branch API 直接返回 `protected=false`；`protection.enabled=false`，required status checks enforcement 为 off。
- Rulesets API 返回空列表 `[]`。
- **高优先级风险：main 未启用服务器端分支保护。** 管理员应配置 PR-only、required checks（CI validate、MySQL/MariaDB、完整依赖/回归、CodeQL、五种安装环境）、禁止 force-push 和删除，并启用后重新读取验证。不得声称 main 已受保护。

### 下一批优先事项

1. 等待 main SHA `d3037c9e84bf86285358317601bd56a019376f11` 的 CI、Daily Security and Quality Audit/CodeQL、Installer Compatibility 全部完成；失败则读取日志修复并重新验证。
2. 更新 PR #45 文档记录本日 #44 合并、post-merge runs 和旧 PR 关闭情况；在最新 head 上重新跑适用检查后再决定合并。
3. 请求管理员启用并验证 main branch protection/rulesets。
4. 增加完整浏览器 E2E 与跨租户对象攻击测试，涵盖扫码下单→KDS→收银→退款及订单、菜单、打印、Socket.IO、导出。
5. 在 sandbox/财务审批可用后完成支付 callback、退款与总账闭环；完成 Telegram staging、生产备份恢复/RPO/RTO、多节点故障注入。
6. 静态候选逐项取证；未经确认不得批量删除。


#### 19.1 PR #44 main post-merge 验证完成（2026-11-28 08:21）

- Main SHA `d3037c9e84bf86285358317601bd56a019376f11` 的 CI push run `46092622760` 全部 jobs success：validate、MySQL 8.4、MariaDB 10.11/11.4/11.8/12.3。
- Validate：834 tests、808 pass、0 fail、26 skipped；26 项因通用 validate 未配置 `MYSQL_INTEGRATION_URL` 跳过，独立数据库矩阵另行执行。生产依赖审计输出 `found 0 vulnerabilities`。
- MySQL 8.4 与 MariaDB 10.11/11.4/11.8/12.3 finance integration、session-token migration、backup/restore、Telegram outbox integration jobs 全部 success。
- Daily Security and Quality Audit push run `46092622799`：Dependencies and regression suite 与 CodeQL static security analysis 均 success；完整 npm audit 两次输出 `found 0 vulnerabilities`，CodeQL SARIF 已成功上传。
- Installer Compatibility push run `46092622795`：Debian 12、Debian 13、Ubuntu 22.04、24.04、26.04 全部 success。
- 因此 main SHA `d3037c9e84bf86285358317601bd56a019376f11` 的 post-merge CI、数据库矩阵、每日依赖/回归/CodeQL 与安装兼容矩阵已完成并成功；自动化证据不等于真实生产支付、设备、渗透或灾备验收。
- 本补充会更新 PR #45 head；新 head 的 CI、CodeQL、依赖审计、数据库矩阵和安装矩阵必须重新验证。PR #45 仍保持 Draft，未合并。


#### 19.2 2026-11-28 静态审计重新计算（main SHA d3037c9）

- 静态仓库审计的关键对账通过：8 个页面的 JS/HTML 对账；23/23 routes 已由 server.js 注册；48 services、7 middleware、3 db、7 config 模块均被引用；102 个前端 API 调用均可找到后端定义（静态识别 170 个后端定义）。
- 多语言检查：中文 `zh.json` 1275 keys，静态引用 1002；静态未使用候选 157；174 个动态拼接候选被脚本标为误报。
- CSS 静态检查：620 个定义、617 个 HTML/JS 引用，11 个拼接前缀，77 个疑似未使用 class（启发式候选，未逐项核实）。
- window export 检查：6 个疑似未使用候选（未逐项核实）。
- 以上数字来自今日 main push audit run `46092622799` 的已成功依赖/回归 job，已重新计算；未人工逐项核实候选，不据此批量删除。
- CI/installer 测试容器日志出现非致命环境警告（Redis `vm.overcommit_memory`、容器 systemd 用户/组缺失、`update-alternatives` 未配置 my.cnf、`/etc/resolv.conf` busy）。相关 job 均 success；这些是测试容器环境警告，未确认是 FoodFlow 应用缺陷，生产服务器环境需另行验收。
- 本补充会更新 PR #45 head；最新 head 的 CI、CodeQL、依赖审计、数据库矩阵和安装兼容测试需重新验证，PR #45 继续保持 Draft。


## 20. 2026-11-29 每日审计、PR #45 合并及验证限制（08:23 Asia/Phnom Penh）

### Main 与 PR 状态

- PR #45 已在 2026-11-29 01:23:46 UTC squash merge；merge commit：`281554b1add995b164252215268fb5d7cc014df8`。PR #45 head `df3fc352831ae038c98f4696767917f9c4a22217`。
- PR #45 的 diff 仅修改本文件 `docs/FEATURE-AUDIT-STATUS-2026-11-19.md`，新增 91 行；未修改业务/支付规则、数据库 schema/migration、生产凭据或生产配置。
- 以 GitHub PR metadata 确认 #45 closed/merged，merge SHA 与上述一致；本次查询未发现其他开放 PR，repository-scoped open issue search 返回 0。
- Main 最新可核实 commit 为 PR #45 merge SHA `281554b1add995b164252215268fb5d7cc014df8`。本次 connector 无法独立读取 main branch ref 的 SHA，因此以 merged PR commit 作为当前 main 记录；若后续发生并行提交需重新核对。

### PR #45 最新 head 的合并前检查证据

- PR head `df3fc352831ae038c98f4696767917f9c4a22217`：PR state open、mergeable=true、Draft 转 Ready 后 head 未改变，随后 squash merge。
- CI run `46092849014`：validate、MySQL 8.4、MariaDB 10.11/11.4/11.8/12.3 jobs 全部 success。
- Validate：831? 本次读取到的 PR #45 job summary未直接重新取 test count；上一日 #44 main audit基线为 834 tests/808 pass/0 fail/26 skipped。PR #45 run job 已 success，但本次未重新读取完整 test summary，不重复断言数字。
- Daily Security and Quality Audit run `46092849089`：Dependencies and regression suite 与 CodeQL static security analysis jobs 全部 success。
- Installer Compatibility run `46092849115`：Debian 12/13、Ubuntu 22.04/24.04/26.04 全部 success。
- PR #45 combined status API 返回空 statuses；独立 Actions run 查询确认以上三 workflow 均 completed/success。检查只覆盖 PR head，不等于合并后 push checks。

### 合并后验证

- Merge commit `281554b1add995b164252215268fb5d7cc014df8` 已通过 GitHub PR/commit metadata 核验。
- 当前 GitHub connector workflow-run 查询仅返回 PR-triggered runs，merge SHA 查询未返回 push/schedule workflow runs；combined-status 查询亦未提供 status checks。尝试使用公开 web 搜索 run SHA未取得结果，公开 API branch endpoint亦不可由 web 工具读取。
- **因此 main 同 SHA post-merge CI、CodeQL、每日依赖审计和安装矩阵状态本日无法独立核实；不得声称 post-merge checks 已成功。** 需在 Actions 页面直接核对该 merge commit 的 push runs。

### 依赖、安全与代码审计范围

- PR #45 merge 前的 Daily Security and Quality Audit、CodeQL 与依赖/回归 jobs 成功；本次未重新读取 npm audit 原始日志与 GitHub Dependabot/code-scanning alert inventory，告警数量未知。
- 本次重新读取 `.github/workflows/ci.yml`、`.github/workflows/daily-security-audit.yml`、`.github/workflows/installer-compat.yml`，确认 CI push/PR triggers、daily audit schedule/CodeQL、五种 Debian/Ubuntu installer matrix 与 job permission 定义存在；本次未执行这些 workflows 本地测试。
- 重新读取 `tests/auth-store-scope.test.js` 与 `tests/financial-reconciliation-object-authorization.test.js` 的部分内容，确认已有 cashier store/merchant scope 与财务 reconciliation item 跨租户拒绝测试。未运行这些测试；仅为静态读取证据，不代表本日完整认证/租户/财务代码审计。
- Dependabot/code-scanning alert inventory 无法独立读取，告警数未知；不能据此报告 alert 清零。
- 静态候选（i18n、CSS、window exports）本日未重新计算或逐项人工核实，沿用上日记录仅作历史参考，不据此删除。

### 功能与生产验收阻塞

- 核心扫码点餐、桌台/服务员、KDS、收银/退款、租户隔离、财务对账/月结仍有历史自动化证据；本日没有真实浏览器 E2E、跨租户完整渗透或现场设备验收证据。
- PayWay/Bakong/KHQR callback/verified-event processor、自动结算/退款/总账仍需 provider sandbox、凭据、账户映射与财务审批；本日未执行真实支付或退款。
- 生产备份恢复/RPO/RTO、多节点故障注入、Telegram staging、APM/告警与设备验收仍未完成；本日未执行生产迁移或恢复演练。
- 不报告虚构的功能完成百分比。

### Main branch protection / rulesets — 高优先级治理风险

- 最新直接可核实的 branch protection/rulesets 读数来自 2026-11-28：`protected=false`、`protection.enabled=false`、required checks enforcement off、rulesets API `[]`。
- 本日 connector 未提供 branch protection/ruleset 查询动作，无法重新读取验证状态是否变化。
- **高优先级风险仍未解除/本日无法验证：不得声称 main 已受保护。** 管理员需配置 PR-only、required CI/security/database/installer checks、禁止 force-push 与删除，并在启用后重新读取验证。

### 下一批

1. 通过 GitHub Actions 页面核验 merge SHA `281554b1add995b164252215268fb5d7cc014df8` 的 main push CI、Daily Security/Quality/CodeQL 与 installer matrix；失败则修复并通过独立 PR。
2. 读取 Dependabot/code-scanning alerts inventory 与最新 npm audit 日志，明确数量和处理状态。
3. 启用/验证 main rulesets 与 required checks。
4. 扩展 browser E2E、全站跨租户攻击测试、真实支付 sandbox、退款与总账闭环。
5. 完成 Telegram staging、生产备份恢复/RPO/RTO、多节点故障注入及真实设备验收。
6. 静态候选逐项取证；未确认前不批量删除。


## 21. 2026-11-30 每日审计与 PR #46 更新（08:40 Asia/Phnom Penh）

### Main 与 PR / Issues

- 本日直接读取 main branch API，最新 SHA 为 `281554b1add995b164252215268fb5d7cc014df8`；未发现并行 main commit。
- Open PR search：仅 PR #46；repository-scoped open issues：0。
- PR #46 当前仍为 Draft；本节更新将产生新 head，旧 head 检查不能作为新 head 的验证证据。
- PR #46 仅为审计文档变更，未修改业务/支付规则、数据库 schema/migration、生产凭据或生产配置。

### PR #45 merge SHA 的 post-merge checks — 已补充核实

昨日记录中 post-merge runs 无法通过当时的查询方式读取；本日通过 Actions runs API 查询 head SHA 后已核实 main push runs 均完成成功：

- CI push run `46210983178`：validate、MySQL 8.4、MariaDB 10.11/11.4/11.8/12.3 全部 success。
- Daily Security and Quality Audit push run `46210983175`：Dependencies and regression suite、CodeQL static security analysis success。
- Installer Compatibility push run `46210983161`：Debian 12/13、Ubuntu 22.04/24.04/26.04 全部 success。
- 因此 PR #45 merge SHA `281554b1add995b164252215268fb5d7cc014df8` 的 post-merge CI、依赖/安全审计、数据库矩阵及安装兼容 checks 已完成成功；修正昨日“无法独立核实”的记录。

### 最新 main 的 scheduled Daily Security and Quality Audit

- Run `46243014355`（schedule，head SHA `281554b1add995b164252215268fb5d7cc014df8`）全部 success。
- Dependencies and regression suite：834 tests、808 pass、0 fail、26 skipped。
- npm audit 两次输出均为 `found 0 vulnerabilities`。
- CodeQL：316/316 JavaScript files、11/11 HTML files 已扫描，job success；存在 cache reservation warning（cache race），非分析失败。
- GitHub Dependabot 与 code-scanning alerts 独立列表未能通过当前连接读取，告警清单/数量未知；不得声称 GitHub alerts 全部清零。

### Scheduled Installer Compatibility — 外部网络失败与重试

- Scheduled run `46242696103`（head SHA `281554b1add995b164252215268fb5d7cc014df8`）attempt 1：Debian 12/13 success；Ubuntu 22.04、24.04、26.04 failure。
- 失败日志显示 Ubuntu apt archive/security HTTP 端点连接超时（port 80），apt index 未更新，导致 ca-certificates、curl、gnupg、dirmngr、nginx、redis-server、systemd 等 package 无 candidate/无法定位，退出码 100。日志证据指向 runner/container 外部镜像/网络连接失败，未发现 FoodFlow 安装代码错误证据。
- 已触发失败 jobs rerun（attempt 2）。本日随后核实 run status completed/success：Debian 12/13 与 Ubuntu 22.04、24.04、26.04 全部 success。Ubuntu apt 网络超时在重试中恢复；目前没有证据指向 FoodFlow installer 代码缺陷。
- 该失败不是 PR #46 head 的 CI failure；但属于 main scheduled compatibility audit 未解决项。若重试持续失败，将考虑独立 PR 改进 CI apt retry/HTTPS 可靠性，避免无证据更改安装业务路径。

### PR #46 前一 head 验证证据

- Head `a55741ee3a2df0709133d95f8c94df4348395f90` 的 CI run `46211050102`、Daily Security and Quality Audit run `46211050100`、Installer Compatibility run `46211050077` 均 completed/success。
- CI：834 tests、808 pass、0 fail、26 skipped；MySQL 8.4 与 MariaDB 10.11/11.4/11.8/12.3 matrix 全部 success。
- Dependencies and regression suite、CodeQL success；npm audit 输出 0 vulnerabilities。
- Debian 12/13 与 Ubuntu 22.04/24.04/26.04 compatibility jobs 全部 success。
- 本次新增 audit section 会更新 PR #46 head，以上只是旧 head 证据；新的 head 必须重新运行所有适用 checks。

### 认证授权、租户、支付/财务与生产验收范围

- 本日未发现或确认新的应用安全/支付业务漏洞；本日未运行全站人工渗透、浏览器 E2E 或真实支付验收。
- 现有认证/门店 scope、订单 scope、财务对账对象授权、KHQR idempotency/QR generation guard、事务与审计 rollback、token redaction tests 属历史自动化证据；不等于本日全量代码审计或生产验收。
- PayWay/Bakong/KHQR callback/verified-event processor、自动结算/退款/总账仍需 provider sandbox、凭据、账户映射及财务审批；本日未改变支付规则、未执行真实支付或退款。
- 生产备份恢复/RPO/RTO、Telegram staging、多节点故障注入、APM/告警、浏览器完整旅程、现场设备与跨租户全站攻击测试仍未验收。未执行生产迁移或生产恢复演练。

### Main branch protection / rulesets — 高优先级治理风险

- 本日 main branch API 返回 `protected=false`、`protection.enabled=false`、required checks enforcement off。
- Rulesets API 返回空列表 `[]`。
- **main 未启用分支保护；高优先级治理风险未解除。** 管理员需配置 PR-only、required CI/security/database/installer checks、禁止 force-push/删除，并启用后重新读取验证。不得声称 main 已受保护。

### 下一批

1. scheduled installer compatibility run `46242696103` attempt 2 已全部通过；后续监控镜像网络偶发性，不因单次网络失败改动安装业务路径。
2. 更新 PR #46 head 后重新核验 CI、CodeQL、dependency audit、MySQL/MariaDB matrix、installer matrix，所有 checks 完成成功且 mergeable 后才可合并。
3. 启用/验证 main rulesets/branch protection。
4. 扩展浏览器 E2E、跨租户对象攻击测试、支付 sandbox callback/退款/总账闭环。
5. 完成 Telegram staging、生产备份恢复/RPO/RTO、多节点故障注入、APM 与设备验收。
6. 读取 Dependabot/code-scanning alerts inventory；逐项取证静态候选，未经确认不批量删除。


## 22. 2026-12-01 每日审计与依赖更新（01:17 UTC）

### Main、合并记录与当前检查状态

- 当前 main SHA：`2bfc00f7d5245db3e08524c104953774cce51c19`；该 commit 为 PR #47（Terser 5.51.2 → 5.51.4）squash merge。
- PR #47 merge commit：`2bfc00f7d5245db3e08524c104953774cce51c19`，合并时间 `2026-12-01T01:16:54Z`；未直接推送 main。
- PR #47 merge 后的 main push checks 当前仍在运行，尚不得宣告成功：
  - CI run `46552083567`
  - Daily Security and Quality Audit / CodeQL run `46552083518`
  - Installer Compatibility run `46552083463`
- main 当前 open issues：0。待审 Dependabot PR：#48 Jimp 2.2.0、#49 Redis 6.4.0；本次检查时两者均开放且 mergeable，尚未合并。

### PR #47 — Terser 5.51.2 → 5.51.4（已合并）

- PR head：`0145af7091782df9e1cc63da07e8fed5fd4d8379`；diff 仅 package.json / package-lock.json，dev dependency patch update，未改变业务、支付、数据库迁移或生产配置。
- PR 合并前 CI run `46374203712`、Daily Security and Quality Audit run `46374203707`、Installer Compatibility run `46374203710` 全部 completed/success。
- CI：834 tests、808 pass、0 fail、26 skipped；26 项是通用 validate 未配置 MYSQL_INTEGRATION_URL 的数据库测试，独立数据库矩阵另行运行。npm audit `found 0 vulnerabilities`。
- MySQL 8.4、MariaDB 10.11/11.4/11.8/12.3 集成矩阵、CodeQL/Dependencies regression、Debian 12/13 与 Ubuntu 22.04/24.04/26.04 安装兼容矩阵均成功。
- Terser 5.51.3 changelog 包含 sourceMap.content 来源代码泄漏修复；5.51.4 亦移除误带 source maps。此次锁定更新是低风险 dev dependency patch。
- Merge 后 main push checks 正在运行；完成状态将在下一次补充更新中确认。

### PR #48 — Jimp 1.6.1 → 2.2.0（待合并）

- PR head：`c463dc5eaf097f192cfc84bf6443bdc52870ef1a`，diff 仅 package.json / package-lock.json；这是 major-version upgrade，尚未合并。
- PR checks：CI run `46374226884`、Daily Security and Quality Audit run `46374227048`、Installer Compatibility run `46374226971` 全部 completed/success。834 tests、808 pass、0 fail、26 skipped；npm audit 0 vulnerabilities，CodeQL success，MySQL/MariaDB 矩阵及五种安装环境全部成功。
- 静态兼容检查：FoodFlow 当前 Node engine `>=26 <27`，满足 Jimp 2 的 Node >=22 要求；读取 `image-compress.js` 与 `qr-image.js`，现有代码使用 `Jimp.read`、`resize({w|h})`、`getBuffer` 与 bitmap 数据。Jimp 2 migration guide 保持大部分 v1 API。
- Regression run 已通过 `tests/image-smoke.test.js` 中生成二维码解码及图片压缩/缩小/原子写入/重新读取测试；仍应视为 major update，合并前重新核对最新 head、mergeable 与 checks。
- 本次未修改图像处理代码；未执行生产上传/二维码扫描验收。

### PR #49 — Redis 6.3.1 → 6.4.0（待合并）

- PR head：`f0ecc0c1625f102dc50eb18818317ed4f7dbf03b`，diff 仅 package.json / package-lock.json；未改变业务规则或生产配置。
- PR checks：CI run `46374258408`、Daily Security and Quality Audit run `46374258400`、Installer Compatibility run `46374258417` 全部 completed/success。834 tests、808 pass、0 fail、26 skipped；npm audit 0 vulnerabilities，CodeQL success，MySQL/MariaDB matrix 与五种安装环境全部成功。
- Redis 6.4.0 更新仍需合并前重新读取最新 head、mergeability 和 checks；本次尚未合并。

### 安全、认证授权、租户、支付/财务、迁移及生产验收

- 本日 PR checks 的 npm audit 均显示 0 vulnerabilities；CodeQL jobs 成功。但 GitHub Dependabot 与 code-scanning alerts 独立清单仍无法由当前 connector 权限读取，告警库存/数量未知，不得报告 GitHub alerts 清零。
- 认证、店铺/租户 scope、订单对象授权、财务 reconciliation 对象权限、KHQR/PayWay 状态保护、token redaction 与 rollback 等仍有历史自动化测试证据；本日未运行全站人工渗透、完整 browser E2E 或生产支付验收。
- 本日没有确认新的应用安全、租户隔离或财务一致性漏洞；该结论仅限本日已检视的 dependency PR diff、CI 与有限静态阅读，不代表全面审计结论。
- PayWay/Bakong/KHQR provider callback、verified-event processor、自动 settlement/refund/ledger、真实 sandbox/凭据、Telegram staging、生产备份恢复/RPO/RTO、多节点故障注入、APM/告警、打印/现场设备及跨租户完整 E2E 仍为生产验收阻塞。
- 本日未执行生产迁移、生产支付/退款、生产备份恢复或破坏性变更；未修改业务/支付规则。

### Main branch protection / rulesets — 高优先级治理风险

- Main branch API 当前返回 `protected=false`、`protection.enabled=false`、required checks enforcement off；rulesets API 返回空列表 `[]`。
- **高优先级治理风险仍未解除：main 无服务器端 branch protection/rulesets。** 管理员应配置 PR-only、required CI/security/database/installer checks、禁止 force-push/删除，并启用后重新读取验证。不得声称 main 已受保护。

### 下一批优先事项

1. 完成并核验 main SHA `2bfc00f7d5245db3e08524c104953774cce51c19` 的 post-merge CI、security/CodeQL、installer checks；失败则读取日志修复。
2. 在 post-merge checks 成功后，按顺序审查/合并 PR #49 Redis 与 PR #48 Jimp；每次 merge 后重新核验 main SHA、push CI/security/installer checks。
3. 更新本审计 PR 记录上述 post-merge runs 与 dependency merge evidence；新 head checks 全部成功后才可 squash merge。
4. 管理员启用并验证 main branch protection/rulesets。
5. 扩展跨租户完整 browser E2E、支付 sandbox callback/退款/总账闭环、Telegram staging、生产备份恢复/RPO/RTO、多节点故障注入与现场设备验收。
6. 获取 GitHub Dependabot/code-scanning alert inventory；对静态 i18n/CSS/window export candidates 逐项取证，不未经确认批量删除。


#### 22.1 PR #47 post-merge verification completed; PR #49 merged (01:20 UTC)

- PR #47 merge SHA `2bfc00f7d5245db3e08524c104953774cce51c19` post-merge runs completed successfully:
  - CI `46552083567`: validate 834 tests / 808 pass / 0 fail / 26 skipped; MySQL 8.4 and MariaDB 10.11/11.4/11.8/12.3 matrix all success.
  - Daily Security and Quality Audit `46552083518`: dependency/regression suite and CodeQL success; npm audit 0 vulnerabilities; CodeQL scanned 316/316 JS and 11/11 HTML files.
  - Installer Compatibility `46552083463`: Debian 12/13 and Ubuntu 22.04/24.04/26.04 all success.
- PR #49 Redis 6.3.1 → 6.4.0 was reviewed, pre-merge CI/security/installer matrix passed, and squash merged at `2026-12-01T01:19:14Z`; merge SHA `6010616c93a731ab368d55a5bf6f9f27812d6c7f`. This is the current main SHA at the time of this supplemental update.
- PR #49 post-merge runs for main SHA `6010616c93a731ab368d55a5bf6f9f27812d6c7f` remain pending:
  - CI run `46552389857`: validate and MySQL success; MariaDB 10.11 and 11.4 success; MariaDB 11.8 and 12.3 finance/backup-restore jobs still in progress.
  - Daily Security and Quality Audit run `46552389921`: dependencies/regression success; CodeQL success.
  - Installer Compatibility run `46552389956`: Debian 12/13 and Ubuntu 22.04/24.04/26.04 all success.
- PR #49 post-merge CI is not yet fully complete; do not merge PR #48 while the remaining database matrix jobs are running.


#### 22.2 PR #49 post-merge checks completed; PR #48 Jimp 2.2.0 merged (01:22 UTC)

- PR #49 merge SHA `6010616c93a731ab368d55a5bf6f9f27812d6c7f` post-merge runs completed successfully:
  - CI `46552389857`: validate 834 tests / 808 pass / 0 fail / 26 skipped; MySQL 8.4 and MariaDB 10.11/11.4/11.8/12.3 all success.
  - Daily Security and Quality Audit `46552389921`: dependency/regression and CodeQL success; npm audit 0 vulnerabilities.
  - Installer Compatibility `46552389956`: Debian 12/13 and Ubuntu 22.04/24.04/26.04 all success.
- PR #48 Jimp 1.6.1 → 2.2.0 was rechecked for latest head `c463dc5eaf097f192cfc84bf6443bdc52870ef1a`, mergeable=true, non-Draft. Pre-merge CI `46374226884`, Security/CodeQL `46374227048`, Installer `46374226971` all success; 834 tests / 808 pass / 0 fail / 26 skipped, npm audit 0 vulnerabilities; image-smoke QR decode and image-compression tests passed. The package update only changed package.json/package-lock.json.
- PR #48 squash merge completed at `2026-12-01T01:21:42Z`; merge commit/current main SHA `fac8ce904a514790aa308bcff29272890adcaded`.
- PR #48 post-merge runs are now queued/in progress and not yet complete:
  - CI run `46552719105`
  - Daily Security and Quality Audit / CodeQL run `46552719173`
  - Installer Compatibility run `46552719170`
- No further dependency PRs are open. Current open PR is this audit document PR #50 (Draft); open issues remain 0.


#### 22.3 Merge timestamp corrections and current post-merge status

- PR #49 merged at `2026-12-01T01:19:14Z`; PR #48 merged at `2026-12-01T01:21:42Z` (verified from merged PR metadata).
- Current main SHA `fac8ce904a514790aa308bcff29272890adcaded`; post-merge CI `46552719105`, Daily Security/Quality/CodeQL `46552719173`, Installer Compatibility `46552719170` are still in progress as of this supplemental update. CI validate, database matrix, security and installer jobs must all finish successfully before PR #50 can be made Ready or merged.
