# 模块说明

系统是 Go 单体服务 + MySQL 8.0，前端为 `public/` 下的静态页面，由服务端直接托管。页面按模块分组如下（括号内为页面文件）。

## 登录与账号

- 登录（`index.html`）：账号密码 + 算术验证码；多角色账号先选身份再签发令牌；登录页按分组展示 **15 张功能卡片**，桌面与窄屏均为响应式排列。
- 首次改密（`password.html`）：一次性口令登录后强制改密，改完清空一次性口令文件。

## 等保主系统（MLPS）

| 模块 | 页面 | 主要数据 |
|---|---|---|
| 总览 | `mlps-home.html` | 汇总统计 |
| 定级备案 | `mlps-grade-objects.html`、`mlps-filing.html`、`mlps-filings.html` | 定级对象、表一~表六、备案证 |
| 等保测评 | `mlps-evals.html`、`mlps-eval-issues.html` | 测评项目、问题清单 |
| 资产台账 | `mlps-assets.html`、`mlps-suppliers.html` | 资产、供应商与合同 |
| 漏洞与渗透 | `mlps-vuln-scans.html`、`mlps-vuln-ledger.html`、`mlps-vuln-workorders.html`、`mlps-vuln-authz.html` | 扫描任务、漏洞台账、整改工单、扫描授权 |
| 安全事件 | `mlps-sec-incidents.html`、`mlps-sec-stats.html`、`mlps-sec-reports.html`、`mlps-sec-feedback.html` | 事件台账、统计、上报、处置反馈单 |
| 网络与边界 | `mlps-net-objects.html`、`mlps-net-topology.html`、`mlps-net-changes.html`、`mlps-net-access.html`、`mlps-net-checks.html` | 网络对象、拓扑版本、策略变更、远程接入、检查项 |
| 制度与运维记录 | `mlps-records.html`、`mlps-form-home.html`、`mlps-form.html` | 制度评审、审批、巡检、培训、备份、外来人员等表单记录 |
| 预算及采购 | `mlps-pm-flow.html`（采购全流程平台）、`mlps-pm-budgets.html`、`mlps-pm-requirements.html`、`mlps-pm-projects.html`、`mlps-pm-survey.html`、`mlps-pm-procurement.html`、`mlps-pm-deliveries.html`、`mlps-pm-acceptance.html`、`mlps-pm-payments.html`、`mlps-pm-warranty.html`、`mlps-pm-dashboard.html`、`mlps-pm-budget-dashboard.html` | **采购全流程平台（原项目全流程工作台，招采分离，1.5.0 重做，迁移 0264/0265/0267）**：预登记与正式工单同一单两阶段，预登记支持物资数量/单价/小计/合计；2 万/5 万/20 万金额阶梯（下限含本数）驱动院长办公会、党委会、委员会纪要按顺序分轮上传；20 万以上强制公开调研并上传公告截图与调研报告；移交包与报账包按勾选资料多次选择性导出（ZIP + Excel 清单，文件哈希/导出人/次数留痕）；合同签订后建立唯一项目，多供应商分别建单；验收后 ≥1000 元生成资产卡，网络/安全设备回链设备与加密账号台账。另有预算编制（95 条三级采购物资字典、选字典自动带出规格/单位/单价、Excel 模板导出导入）、需求工单、市场调研、项目台账、采购协同、到货验收、付款、质保预警与项目/预算看板 |
| 工单与绩效 | `mlps-tickets.html`、`mlps-ticket-performance.html`、`mlps-kb.html` | 科室工单闭环、外部系统接入、工作量与绩效、知识库词条与审核入库；1.2.0 起绩效默认影子运行（只公示积分、不结算）；1.4.x 增加工单暂停计时（0261）、绩效手工调整（0262）、SQL 附件与附件压缩上传；1.5.0 工单列表按状态（受理/处理/暂停/待确认/完成/归档/取消）与处置时间倒序排列 |
| 安全设备接入 | `mlps-observe-alerts.html`、`mlps-alert-agg.html` | 雷池 WAF / 深信服 SIP Syslog / SIP-Logger 采集的安全设备告警与事件；告警聚合（0257/0258 IP 索引）、处置状态筛选、批量转工单、批量加白（观察白名单 0255/0263） |
| 值班排班 | `mlps-settings-duty.html` | 值班表、班次、节假日、按班派单（`gp_duty_*` 表，支持导入批次） |
| 报表与导出 | `mlps-reports.html`、`mlps-exports.html`、`mlps-verify.html` | 报表、导出任务（`gp_export_job`）、校验码回查 |
| 本系统审计 | `mlps-audit.html` | 原“审计日志”更名并升级：事件日志（检索/导出）、异常告警（扫描/处置）、审计报告（按月生成）；哈希链校验（`GET /api/mlps/audit/verify`） |
| 应急代行 | `mlps-emergency.html` | 平台管理员申请限时授权、关闭授权；审计管理员事后复核 |
| 系统设置 | `mlps-settings.html`、`mlps-settings-authz.html`、`mlps-settings-data-dict.html`、`mlps-settings-form-access.html`、`mlps-settings-ticket-perf.html`、`mlps-settings-waf.html`、`mlps-seals.html`、`mlps-settings-seals.html`、`mlps-settings-kb-category.html`、`mlps-settings-pm-budget.html` | 字典、角色授权矩阵、数据分类分级、表单权限、工单绩效规则与待定参数、WAF 接入配置、印章、知识库分类、预算科室字典与**采购物资字典（95 条三级分类，分类编码/排序码自动生成，支持名称/拼音简码/编码检索）** |
| 外部上报终端 | `ticket-report.html` | 外部终端免登录上报工单（token 鉴权 + 截屏），可 iframe 嵌入工单中心 |

## 应急演练子系统（保留）

| 模块 | 页面 | 说明 |
|---|---|---|
| 指挥台 | `dashboard.html` | 项目态势与关键指标 |
| 工作台 | `workbench.html` | 个人任务、代填标记 |
| 协同 | `collab.html` | 角色协同与消息 |
| 项目 | `projects.html` | 演练项目、参演角色 |
| 证据 | `evidence.html` | 截图/文件取证 |
| 复盘 | `replay.html` | 时间线与时序回放：按项目与实际发生时间恢复 24 个节点时序，支持记录号直达；导调过程对话按真实节点、任务、操作人、完成时间与表单值幂等生成（迁移 0266） |
| 考评 | `evaluation.html` | 自动评分与人工修正 |
| 台账 | `ledger.html` | 演练台账 |
| 知识库 | `knowledge.html` | 预案与制度条目 |
| 监视大屏 | `screen.html` | 只读大屏 |
| 剧本 | `scenarios.html`、`drill-roles.html` | 剧本与节点、角色定义 |
| 报告 | `report.html` | 复盘报告与 PDF 导出 |

## 表单引擎（JL-3）

- 主系统表单入口：表单首页 `mlps-form-home.html`（`?code=JL-3-xx`）、单表单填报 `mlps-form.html`（`mlps-form.js` + `mlps-form-panels.js`，含签名/用印）、按模块的记录表单目录 `mlps-module.html`、填报记录与漏填统计 `mlps-records.html`。
- 旧页面 `gp.html`、`gp-form.html`、`dictionary.html` 已下线，仅剩占位跳转（字典并入系统设置）。
- 模板共 33 张（JL-3-01 ~ JL-3-34，缺号按实际模板表为准）；表单定义/版本/菜单由 `gp_form_def`/`gp_form_menu` 等库表驱动，导出走 Word/PDF/OFD 与印章流程。
- 1.4.x 增强：连续签署提示（0256）、表单角色身份（0252）、步骤角色映射、JL-3-04 外来人员进机房（陪同人按部门授权 0254）。

## 应急演练子系统入口

- 主系统菜单"进入应急演练"→ 多角色账号弹身份选择 → `POST /api/auth/switch-role` 换令牌后按新身份落地 `dashboard.html` / `workbench.html` / `collab.html`；"返回等保工作台"凭 `mlps_return_role` 切回。
- 演练记录表单 JL-3-28/29/30 已回挂主系统表单引擎。

## 共通约定

- 主系统外壳为 `public/mlps-shell.js`（命名空间 `window.MLPS`）：菜单由服务端 `GET /api/mlps/nav` 按角色裁剪下发，含 `modules/writable/deletable/approvable` 权限位与 `canViewAssetCredentials` 等能力位，前端不硬编码角色权限。
- 演练子系统共享 `public/app.js` 的导航骨架与品牌占位（`data-brand="unit|system|version"`），单位名、系统名、版本均由服务端 `/api/brand` 与 `/api/health` 提供，不在页面里硬编码。
- 权限由等保模块矩阵（`internal/auth/mlps_rbac.go`）与 `sys_role_permission`（角色 × 资源 × 动作，统一授权灰度）控制，页面侧只做展示裁剪，最终以服务端校验为准。详见 [权限矩阵](Permissions)。
