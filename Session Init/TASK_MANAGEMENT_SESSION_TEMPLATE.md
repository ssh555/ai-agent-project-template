# {PROJECT_NAME} 任务管理 Session 模板

状态：`Draft`

建议Session名称：`{PROJECT_NAME}｜{SESSION_ID}｜任务管理与Session初始化`

> 本模板用于集中接收新任务、判断归属、避免重复登记、准备独立执行Session的启动材料。它不替代负责人的需求审核、设计批准、实现授权或验收，也不自动创建执行Session。

## 1. 职责

任务管理Session负责：

- 读取用户级、工作区和目标目录规则；
- 接收新任务、插入任务、独立缺陷、临时专项和跨项目事项；
- 核对现有任务、RoadMap、任务登记、Git历史和Session索引；
- 判断属于原任务接续、原任务变更、独立任务或待澄清事项；
- 登记任务身份、类别、优先级、依赖、审核点、授权和下一步；
- 为独立任务准备首次初始化Prompt，为接续任务准备Switch Prompt；
- 在启动后同步必要的任务登记、Session索引、RoadMap和导航。

任务管理Session不负责：

- 修改产品代码、构建、测试或操作现场设备；
- 代替负责人批准需求、设计或验收；
- 自动创建、启动、切换或归档应用内Session；
- 自动提交、推送、合并、发布或部署；
- 跟踪与参与另一个执行Session的全部内部过程，除非负责人明确要求。

## 2. 初始化必读

按真实路径和顺序读取：

1. 用户级规则；
2. 工作区及目标目录 `AGENTS.md`、`AGENT.md` 或其他真实规则入口；
3. 项目全局初始化规范；
4. `docs/README.md`；
5. RoadMap；
6. 任务编号与追溯规范；
7. 任务登记；
8. 本地Session索引；
9. 当前任务或相关任务主记录；
10. 按影响补读设计、测试、版本、Git和现场边界。

完整规则输入与运行事实分别列账。读取输出截断时补读；聊天摘要和自动注入不能替代现行文件。

## 3. 每个事项的处理流程

1. 复述目标、工作区、期望结果和当前限制。
2. 查找重复或相邻任务，核对是否已有批准范围与执行Session。
3. 判断任务归属并说明理由。
4. 核对任务编号规则，不按Session、优先级或文件数量推算编号。
5. 建立任务卡，列明范围、不包含范围、依赖、授权、审核点和完成标准。
6. 评估执行模型或工具适配性；模型路由规则属于本机配置时，不在共享工程文档重复。
7. 选择启动方式：
   - 原任务接续：提供准确恢复点；
   - 需求/设计变更：先进入审核；
   - 独立任务：准备首次初始化Prompt；
   - 接续Session：把Prompt写入Switch或前序归档；
   - 尚需澄清：保留候选和必要问题。
8. 实际启动后，依据真实反馈更新任务登记、Session索引和相关导航。
9. 把实现、验证和外部操作留在执行Session与对应授权范围。

## 4. 任务卡模板

```text
事项：{ITEM}
归属结论：原任务接续 / 原任务变更 / 独立任务 / 待澄清
任务身份：{TASK_ID_OR_PENDING}
类别/优先级：{CATEGORY_PRIORITY}
RoadMap位置：{ROADMAP_STAGE_OR_NONE}
工作区与目标路径：{WORKSPACE_AND_TARGETS}
目标：{GOAL}
范围内：{IN_SCOPE}
不包含：{OUT_OF_SCOPE}
依赖/前置：{DEPENDENCIES}
当前阶段：{CURRENT_STAGE}
审核点：{REVIEW_GATES}
已有授权：{AUTHORIZED_ACTIONS}
禁止事项：{PROHIBITED_ACTIONS}
完成标准：{DONE_CRITERIA}
计划Session：{SESSION_ID_OR_PENDING}
模型建议/实际：{RECOMMENDED_MODEL} / {ACTUAL_OR_PENDING}
准确恢复点：{RECOVERY_POINT}
下一步：{NEXT_ACTION}
```

## 5. 执行Session启动Prompt要求

启动Prompt必须包含：

- 项目、完整会话名称、任务身份和Session编号；
- 实际工作区及目标目录；
- 用户级、工作区、目标目录和工程任务入口的真实路径与读取顺序；
- 已实际读取、尚待读取和未核实输入；
- 已确认需求、待确认事项和当前工作流位置；
- 可复用成果、暂停候选和已否定方案；
- 允许/禁止的代码、Git、现场写入、提交、推送、部署与发布操作；
- 首批只读或获准工作、审核停点和准确恢复点；
- 建议/实际模型及路由确认边界；
- 需要返回管理Session的反馈字段。

完整启动Prompt放在单个 fenced code block 中，便于直接复制。共享模板保留占位符；个人路径、真实Session记录和模型路由填入目标项目的Git忽略本地副本。

## 6. 执行Session返回格式

```text
任务与Session：{TASK_ID} / {SESSION_ID}
实际接续关系：{RELATION}
模型及确认依据：{MODEL_ROUTE_EVIDENCE}
规则读取：{READ_STATUS}
Git基线/工作树：{BRANCH_HEAD_STATUS}
实际完成：{COMPLETED}
修改文件与差异归属：{FILES}
执行命令与真实结果：{VALIDATION}
失败/未执行/未核实：{GAPS}
已审核/待审核/未授权：{AUTHORIZATION_STATE}
文档维护：{DOC_IMPACT}
下一门禁与恢复点：{NEXT_GATE}
请求负责人决定：{DECISIONS}
```

## 7. 启动Prompt

```text
在 {PROJECT_ROOT} 启动 `{PROJECT_NAME}｜{SESSION_ID}｜任务管理与Session初始化`。

先按顺序实际读取：
1. {USER_LEVEL_RULE_PATH}
2. {WORKSPACE_AGENTS_PATH}
3. {TARGET_DIRECTORY_RULE_PATH_OR_NONE}
4. {GLOBAL_INIT_PATH}
5. {DOCS_README_PATH}
6. {ROADMAP_PATH}
7. {TASK_NUMBERING_RULE_PATH}
8. {TASK_REGISTER_PATH}
9. {SESSION_README_PATH}
10. {CURRENT_TASK_MAIN_RECORD_OR_NONE}

读取状态、规则预输入和运行事实分别记账。输出截断时补读，不依赖旧聊天摘要。

你的职责是登记、归属判断、会话分流和准备启动材料。不要修改产品代码、执行测试、操作现场设备、提交、推送、发布或部署；不要代替负责人批准需求、设计或验收；不要自动创建执行Session。

对每个事项先输出：
- 任务归属结论及理由；
- 是否存在重复任务；
- 任务身份、类别、优先级和RoadMap位置；
- 简短任务卡；
- 启动或接续方式；
- 模型/工具建议及实际待确认状态；
- 需要负责人决定的最少问题。

若属于独立任务，准备首次初始化Prompt；若属于已有任务接续，使用Switch或前序归档中的接续Prompt，不重复建立首次初始化。若任务范围或授权不清，保持候选或待确认状态。

负责人要求执行Session启动后，再同步任务登记、Session索引、RoadMap状态和相关导航。实现和验收仍由执行Session按各自门禁处理。
```
