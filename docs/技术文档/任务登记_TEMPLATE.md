# {PROJECT_NAME} 任务登记模板

状态：`Draft`

负责人：`{OWNER}`

最后核对：`{YYYY-MM-DD}`

> 本表统一管理当前独立任务、维护任务、测试任务、发布任务和 RoadMap 中的未完成主线任务。任务身份沿用项目已审核的编号规则；本模板不分配真实编号，也不表示需求、设计或实现已经批准。

## 1. 登记规则

- 分类和编号以 `{TASK_NUMBERING_RULE_PATH}` 为准。
- 路线、优先级、需求和阶段门禁以 `{ROADMAP_PATH}` 为准。
- 先核对现有任务、历史提交、主记录、RoadMap和Session索引，避免重复登记。
- 任务号、策略/优先级、阶段/批次和Session编号分别记录，不能互相推算。
- 未确认正式编号时写“待确认”，不编造编号或预占项目序列。
- 预留、已批准、进行中、待验收、已完成、暂缓、归档等状态按实际证据更新。
- 任务登记可以记录模型建议与负责人确认的实际模型；不得写入Provider密钥、个人路由配置或其他敏感信息。
- 登记不是需求审核、设计批准、实现授权、验收通过或发布授权。

## 2. 当前任务

| 任务身份 | 类别/优先级 | RoadMap位置 | 对应Session | 主记录/需求入口 | 状态与下一步 | 依赖 | 已有授权/禁止事项 | 模型（建议/实际） |
|---|---|---|---|---|---|---|---|---|
| `{TASK_ID}` | `{FT/RF/CH/TS/RL或其他}` / `{PRIORITY}` | `{ROADMAP_STAGE}` | `{SESSION_ID_OR_PENDING}` | `{PATHS}` | `{STATUS_AND_NEXT_ACTION}` | `{DEPENDENCIES}` | `{AUTHORIZATION_BOUNDARY}` | `{RECOMMENDED}` / `{ACTUAL_OR_PENDING}` |

### 2.1 当前任务填写要求

每项当前任务至少记录：

1. 目标、范围和不包含范围；
2. 当前工作流阶段和审核门禁；
3. 已批准、待确认、未授权和禁止操作；
4. 依赖、前置任务、并行任务和共同影响；
5. 执行Session及实际接续关系；
6. 主记录、设计、测试、版本和交付材料入口；
7. 完成标准及当前证据；
8. 准确下一步和停止条件。

## 3. 任务归属判断

每次新增事项先判断：

| 判断结果 | 处理 |
|---|---|
| 原任务批准范围内接续 | 在原执行Session继续，更新当前阶段和恢复点 |
| 原任务需求或设计变更 | 回到变更审核，不直接扩大原任务实现 |
| 独立新任务 | 核对编号、登记独立任务并准备对应Session |
| 尚需澄清的想法/待办 | 保留为候选或待确认项，不当作开发授权 |

现场实施、联调与验收，以及产品重构、新功能开发和维护等目标或授权边界不同的工作，默认分别建立任务入口和Session；确需混用时先说明范围、规则、授权和返回点，取得负责人明确授权。

## 4. 新任务登记清单

```text
任务身份：{TASK_ID_OR_PENDING}
任务名称：{TASK_NAME}
类别：{TASK_CATEGORY}
RoadMap位置：{ROADMAP_STAGE_OR_NONE}
负责人：{OWNER}
目标：{GOAL}
范围内：{IN_SCOPE}
不包含：{OUT_OF_SCOPE}
当前阶段：{CURRENT_STAGE}
依赖/前置：{DEPENDENCIES}
计划Session：{SESSION_ID_OR_PENDING}
主记录：{MAIN_RECORD_PATH}
需求/设计/验收入口：{PATHS}
审核点：{REVIEW_GATES}
已有授权：{AUTHORIZED_ACTIONS}
禁止事项：{PROHIBITED_ACTIONS}
模型建议：{RECOMMENDED_MODEL_OR_NOT_APPLICABLE}
实际模型：{CONFIRMED_MODEL_OR_PENDING}
完成标准：{DONE_CRITERIA}
下一步：{NEXT_ACTION}
```

## 5. 已归档任务

归档保留任务身份、完成/取消结论、主记录、验收依据、关联提交、Session关系和历史边界。

| 任务身份 | 题名 | 最终类别 | 对应Session | 主记录 | 归档依据 | 模型（建议/实际） |
|---|---|---|---|---|---|---|
| `{TASK_ID}` | `{TITLE}` | `{CATEGORY}` | `{SESSION_ID_OR_NONE}` | `{PATH}` | `{EVIDENCE_OR_COMMIT}` | `{MODEL_FACTS}` |

归档不等于所有外部门禁完成；未包含的现场、发布、部署或兼容事项必须明确保留。

## 6. 状态更新与历史保全

- 状态只依据当前提交、验证、文档和负责人反馈更新。
- 旧状态保留时间、来源和适用范围，不把历史通过写成当前事实。
- 失败、撤回、暂缓、替代和取消事项保留原编号与证据。
- 归档后新增工作先判断是否属于原任务恢复、变更或独立任务，不静默复用旧授权。
- 同一任务的不同Session可以使用不同模型；每个Session的实际模型和确认依据分别登记。

## 7. 与Session索引的分工

- 任务登记：任务身份、类别、状态、依赖、授权和主记录。
- Session索引：完整前后关系、会话主题、初始化/切换/归档路径和每个Session的真实状态。
- 任务可对应多个Session；Session可记录独立任务但不得改变任务身份。
- 单个Session编号不能用来推断任务号、优先级、阶段或完成状态。
