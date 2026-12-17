# 权限矩阵

## 授权模型

- **身份**：账号（`users`）通过 `user_roles` 绑定一个或多个角色；多角色账号登录时先选身份，令牌只带所选角色。
- **角色**：`roles` 表定义内置/自定义/岗位角色（下表）。12 个基础角色硬编码于 `internal/auth/rbac.go`（与基线 roles 表一致）；`auditor`（0139）、`procurement`（0226 PM 种子）等由迁移追加；自定义角色 ID 形如 `role_xxxxxxxxxxxx`。
- **资源权限**：`sys_role_permission` 按「角色 × 资源类型 × 资源键 × 动作位」授权，`effect` 表示允许/拒绝，变更留痕在 `sys_role_permission_log`。
- **页面可见性**：`roles.nav` 是角色的默认可见模块，前端据此裁剪导航；服务端仍逐接口校验，页面裁剪不等于授权。
- **1.1 新增模块**：预算及采购（`pm`，导航原名「项目及预算」）、工单与绩效（`ticket`）、知识库（`kb`）、外来人员（`visitor`）同样按「角色 × 模块 × 动作位」授权；`vicepresident`（分管院长）为业务只读 + 二级审批角色。
- **外部单位**（`roles.external=1`）：只报送材料，不能进入内部处置页面，由计算机信息中心负责人代填。

三权分立：平台系统管理员、系统管理员、审计管理员不得由同一账号兼任。1.2.0（B4/A-03）起，平台管理员默认**不再**拥有审计读权限，也不再无条件代行网络准入审批/表单签署；紧急场景需在“应急代行”申请限时授权（默认 30 分钟、必填事由、写审计、审计管理员事后复核）。

## 角色清单

| 角色 ID | 名称 | 角色类型 | 默认可见模块 | 职责摘要 |
|---|---|---|---|---|
| `platformadmin` | 平台系统管理员 | 平台 | scenarios, projects, ledger, admin, knowledge, report, replay, screen, dictionary | 账号/角色/剧本/字典维护、备份，不参与业务推演；默认无审计读，紧急审计/审批走限时应急代行 |
| `commander` | 院应急指挥部 | 内部 | dashboard, workbench, collab, projects, evidence, replay, evaluation, ledger, opinion | 研判决策、启动/终止预案、审批上报与口径 |
| `vicepresident` | 分管院长 | 内部 | workbench, collab, knowledge | 业务模块只读；网络与边界策略变更二级审批 |
| `itlead` | 计算机信息中心负责人 | 内部 | dashboard, workbench, collab, evidence, replay, knowledge, screen | 科内统筹、研判、汇总简报、分配技术任务、代填 |
| `duty` | 计算机信息中心值班员 | 内部 | workbench, collab, knowledge | 接收告警、核实记录、第一时间上报 |
| `netsec` | 网络安全管理员 | 内部 | workbench, collab, evidence, knowledge | IP 封堵、ACL 调整、隔离、流量排查、样本上传 |
| `sysadmin` | 系统管理员 | 内部 | workbench, collab, evidence, knowledge | HIS/EMR/LIS/PACS 停机、灾备切换、备份校验 |
| `auditor` | 审计管理员 | 内部 | audit | 只读查看与导出审计日志，不参与配置与数据修改 |
| `medlead` | 医务处 | 内部 | workbench, knowledge, collab | 业务影响评估、纸质兜底、临床指引 |
| `office` | 院办 | 内部 | workbench, collab, knowledge, opinion | 对外口径、全院通知、舆情回应 |
| `procurement` | 采购办经办 | 内部 | pm | 信息化项目采购协同：采购结果签收与合同回传（0226 种子播种，nav 仅 `pm`） |
| `outpatient` | 门诊部 | 内部 | workbench, collab, knowledge | 门诊业务恢复、补录核对与双签 |
| `clinical` | 收费窗口 | 内部 | workbench, collab, knowledge | 患者沟通、公告张贴、诉求登记 |
| `labdirector` | 检验科主任 | 内部 | workbench, collab, knowledge | 检验结果真实性核定 |
| `insurance` | 医保办 | 内部 | workbench, collab, knowledge | 医保结算核查与止损 |
| `legal` | 法务 | 内部 | workbench, collab, knowledge | 法律审核、个人信息保护影响评估会签 |
| `数据安全管理员`（`role_mvnaewi63am`） | 数据安全管理员 | 自定义 | workbench, collab | 故障后核查备份、配合系统恢复 |
| `cac` | 市网信办 | 外部 | workbench, collab, opinion, knowledge, evidence | 舆情管控指导、依法监管、接收通报（仅报送材料） |
| `cyberpolice` | 市网安大队 | 外部 | workbench, collab, evidence, knowledge | 接收报案材料、取证指引（仅报送材料） |
| `healthbureau` | 市卫生健康局 | 外部 | workbench, collab, knowledge | 行业主管：接收上报、督办处置（仅报送材料） |
| `isp` | 运营商 | 外部 | workbench, collab, knowledge | 链路保障、清洗/封禁回执（仅报送材料） |

> 自定义角色的 ID 形如 `role_xxxxxxxxxxxx`，由后台创建时生成；内置角色 ID 固定，升级与迁移以 ID 为准。

## 1.2.0 凭据与职责分离

- **凭据解密**：网络设备账号口令与资产账号口令默认仅 `netsec`、`sysadmin` 可查看；`duty` 仅可查看台账，`itlead`/`platformadmin` 默认不可解密。查看需重新验证登录口令、填写事由，明文单次展示并写审计告警；平台管理员需持对应模块的限时应急授权。1.4.x 起凭据**明文查看入口按部门**判定：仅账号归属"计算机信息中心"的用户显示入口（`CanViewCredentialByOrg`），解密动作仍受上述角色与事由约束。
- **工单职责分离**：处理人不得评价自己、不得确认自己提交的处理结果、不得调整本人工单的计分口径；已结算周期的评价、重开与计分调整冻结；强制重结需 `force=true` + 原因并留审计。
- **代确认/代评估（1.3.0 起）**：`itlead`（计算机信息中心负责人）可对工单做代确认、对测评问题做代评估；1.3.6 起允许其对应的自审例外场景。
- **账号生命周期**：删除用户改为停用归档（`users.deleted_at`），不物理删除，保留历史经办人关联。
- **本系统审计权限**：事件查询/导出/报告查看按“审计读/导出”授权；告警扫描、告警处置、周期报告生成、规则阈值修改仅 `auditor`；`sysadmin` 与无应急授权的 `platformadmin` 均不可访问。平台管理员应急代行只读，不授予告警处置与报告生成。

## 运营建议

- 授权矩阵在 **系统设置 → 角色授权矩阵**（`mlps-settings-authz.html`）维护，改动实时写 `sys_role_permission` 并记审计。
- 新增剧本/模块后，先确认 `roles.nav` 是否需要同步，再在授权矩阵补资源动作。
- 外部单位账号只授予 `workbench`/`collab`/`knowledge` 等报送相关页面，禁止授予 `evidence` 之外的技术处置资源。
