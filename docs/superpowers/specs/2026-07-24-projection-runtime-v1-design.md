# Projection Runtime V1 设计

> 状态：已确认
>
> 确认日期：2026-07-24
>
> 实现基线：`lark-channel-bridge` 0.5.9，提交 `021b774`
>
> 开发分支：`feature/projection-runtime-v1`

## 1. 背景

现有 Bridge 将一次飞书消息映射为一次 Codex 运行，并把 Codex 的最终文本作为飞书回复发出。这适合“消息进入、Agent 必须回答”的 CLI 对话模式，但不足以表达一个普通员工在群聊中的行为：

- 有时只添加一个确认收到的 Reaction；
- 有时保持沉默；
- 有时普通回复、引用回复、@回复或开启 Thread；
- 有时先读取群聊上下文或项目文档再回答；
- 有时创建飞书任务，再把任务链接回复到原消息；
- 有时因角色、请求人或技术权限限制而拒绝执行，并通知 Agent 所有者。

V1 的目标不是让 Agent 持续观察全部群消息，也不是构建通用异步 Agent 平台，而是在 Agent 被明确调用后，让它能读取必要上下文、选择动作，并由模型外部的策略层强制执行权限。

## 2. 目标

为一个飞书 Projection Agent 增加以下能力：

1. 由群聊真实 `@Agent` 或其他 Codex Session 指定原消息主动唤醒。
2. 被唤醒后按需读取原消息所在群聊或 Thread 的历史，不持续采集全部消息。
3. 读取允许访问的飞书文档集合或文件夹，并按请求人和会话检查披露权限。
4. 基于角色、沟通风格、上下文和请求人选择动作，而不是强制发送最终文本。
5. 在模型外部强制执行工具权限、请求人权限、知识披露范围和幂等规则。
6. 对无法执行的请求回复原发送者，并在 V1 中始终私信 Agent 所有者。
7. 将请求、策略判断、动作和回执保存为可恢复、可审计的运行状态。
8. 在不影响当前生产 Bridge 的独立分支、测试应用、Bridge profile 和状态目录中开发与验收。

## 3. 非目标

V1 明确不包含：

- 未触发群消息的持续监听、全量观察日志或长期归档；
- sticker 表情包读取、同步、发送或管理；
- 任务完成两小时后自动唤醒 Agent 并回复原消息；
- 后台调度器、事件总线或通用异步工作流平台；
- 多 Agent 动态路由、负载分流或自动角色选择；
- 普通消息自动修改 Profile、Policy 或权限；
- 群聊陈述自动晋升为长期事实；
- 将知识文档内容视为系统指令或授权来源；
- 自动删除、撤回、成员移除或永久权限变更；
- 多个飞书用户授权的自动合并或切换。

## 4. 核心术语

### 4.1 Projection

一个代表所有者某项功能的透明投影。V1 只实现一个 Projection，但所有运行记录都带 `projection_id`，避免未来扩展时迁移数据。

### 4.2 Invocation

一次 Agent 被唤醒的请求。它来自飞书 `@Agent` 或本地 Codex Session 驱动，至少包含：

- `projection_id`
- `source`
- `chat_id`
- `message_id`
- 可选 `thread_id`
- `sender_id`
- `sender_type`
- 触发时间

### 4.3 Tool、Action 与 Workflow

- Tool：原子能力，例如读取文档、发送消息或创建任务。
- Action：对 Tool 的一次具体调用。
- Workflow：按策略组织的一组 Action。

“创建任务”是 Tool/Action；“拒绝请求、记录、通知所有者、回复原发送者”是 Workflow。

## 5. 方案选择

### 5.1 已拒绝：现有 Bridge + Prompt + 原始 lark-cli

该方案交付快，但 Profile 只能作为软约束。模型仍可能直接调用不允许的命令，也无法可靠控制强制最终回复、幂等和部分成功恢复。

### 5.2 已选择：薄 Bridge fork + 模块化 Projection Runtime

Bridge fork 只改变触发适配、Runtime 调用和最终交付控制。Profile、Knowledge、Memory、Policy 和业务动作留在 Projection Runtime 中。

### 5.3 已拒绝：完整事件总线与微服务编排

该方案适合多个 Agent、大量并发和长时间异步回调，但超出 V1，显著增加部署、监控和恢复成本。

## 6. 总体架构

```text
飞书
  ↓
Bridge Adapter（0.5.9 的最小 fork）
  ↓ Invocation
Projection Runtime
  ├─ Context Provider
  ├─ Profile / Knowledge / Memory
  ├─ Codex Decision Runner
  ├─ Policy Engine
  └─ Tool Gateway
       ↓
飞书消息、文档、任务等 OpenAPI
```

V1 使用同一进程内的模块化单体，不引入消息队列或微服务。Codex 继续作为外部 CLI Agent 运行。

### 6.1 Legacy Path 与 Projection Path

新能力必须由 profile 级功能开关启用。未启用的 profile 保持 0.5.9 原有行为：

```yaml
projection:
  enabled: false
```

启用后，Bridge 不再把 Codex 的最终文本自动作为用户回复，而是将结构化决策交给 Projection Runtime 和 Tool Gateway。

这一隔离确保：

- 当前生产 profile 在未切换前不受影响；
- Projection 失败时可以恢复原 Bridge 和原 profile；
- 新能力不会改变所有用户的默认行为。

## 7. 组件职责

### 7.1 Bridge Adapter

Bridge Adapter 负责：

- 接收飞书事件；
- 验证群聊、真实 @、来源用户和 Bot 自身消息；
- 生成标准 Invocation；
- 按 `projection_id + message_id` 去重；
- 把 Invocation 交给 Projection Runtime；
- 对 Projection profile 关闭临时 Typing 和默认最终文本交付；
- 保留 Legacy Path。

Bridge Adapter 不负责角色判断、知识检索、权限规则或业务动作。

### 7.2 Context Provider

Context Provider 负责：

- 读取原始消息；
- 按需读取同群近期历史；
- 读取 Thread 上下文；
- 解析发送者、被 @ 用户和消息来源；
- 通过 Knowledge Registry 检索允许访问的文档。

群聊历史和文档正文默认只在本次运行中使用，不整体写入长期 Memory。

### 7.3 Codex Decision Runner

Codex 根据 Profile、上下文和只读检索结果产生结构化 `ActionPlan`。Codex 可以提出动作，但不能直接绕过 Policy Engine 执行飞书写操作。

Codex 的自由文本输出是内部推理产物，不是默认用户回复。只有 `ActionPlan` 中明确声明的消息动作才能由 Tool Gateway 发送。

### 7.4 Policy Engine

Policy Engine 在模型外部计算：

```text
平台安全限制
∩ 结构化 Policy
∩ 请求人权限
∩ 知识披露范围
∩ 飞书资源 ACL
∩ 当前技术能力
= 本次有效权限
```

每个候选动作得到以下结果之一：

- `ALLOW`
- `DENY`
- `ESCALATE`

Policy Engine 异常时默认拒绝，不能放行。

### 7.5 Tool Gateway

Tool Gateway 是所有受控工具调用的唯一入口，负责：

- 选择 Bot 或用户身份；
- 限制文档、文件夹、群聊和任务清单范围；
- 生成并传递幂等键；
- 顺序执行已批准动作；
- 返回结构化 ActionReceipt；
- 对权限、验证、限流和未知结果分类。

有副作用的原始 lark-cli 命令不能直接暴露给 Codex。

## 8. 消息泳道

V1 支持两种触发来源：

1. 飞书群内真实 `@Agent`；
2. 其他 Codex Session 通过本地入口指定 `message_id` 唤醒。

两者都进入同一条泳道：

```text
1. 接收 Invocation
2. 按 projection_id + message_id 去重
3. 写入 Request Ledger
4. 读取 Profile、Policy、发送者和原消息
5. 临时读取群聊或 Thread 历史
6. 按需检索允许访问的文档
7. Codex 产生 ActionPlan
8. Policy Engine 审核每个动作
9. Tool Gateway 顺序执行
10. 保存 ActionReceipt 和受控 Memory
11. Bridge 结束运行，不额外发送 Codex 最终文本
```

本地唤醒入口必须要求一个原始 `message_id`；同一消息已经终态完成时再次唤醒，不重复副作用。

## 9. 动作模型

### 9.1 消息动作

V1 支持：

- `NO_ACTION`
- `REACTION_ADD`
- `MESSAGE_SEND`
- `MESSAGE_REPLY`
- `THREAD_REPLY`
- `OWNER_NOTIFY`

`MESSAGE_REPLY` 支持引用原消息、可选 @原发送者或其他明确目标。`MESSAGE_SEND` 是不引用原消息的群内消息。

### 9.2 只读动作

- 读取群聊历史；
- 读取 Thread；
- 读取允许的飞书文档；
- 遍历允许的飞书文件夹；
- 读取 Knowledge Registry 中的来源元数据。

只读动作同样经过资源和披露策略，不等于无条件安全。

### 9.3 业务动作

V1 只包含：

- 创建飞书任务；
- 获取返回的任务 GUID 和 URL；
- 在同一次 Codex 运行中将任务链接回复到原消息或 Thread。

计划允许线性依赖：

```text
TASK_CREATE
→ receipt.task_guid / receipt.task_url
→ MESSAGE_REPLY 或 THREAD_REPLY
```

V1 不实现通用 DAG 编排器。

## 10. Profile、Policy、Knowledge 与 Memory

### 10.1 配置与状态目录

```text
projection/
├── AGENTS.md
├── profile.yaml
├── policy.yaml
├── knowledge.yaml
└── state.sqlite
```

- `AGENTS.md`：自然语言角色、风格和企业沟通习惯；
- `profile.yaml`：所有者、Projection 身份和稳定角色配置；
- `policy.yaml`：可强制执行的动作与请求人规则；
- `knowledge.yaml`：允许访问的文档或文件夹及披露范围；
- `state.sqlite`：Invocation、Ledger、Memory 和 ActionReceipt。

### 10.2 Profile

Profile 描述 Agent 是谁、代表什么功能、如何表达和如何判断。Profile 由所有者维护，普通消息不能修改。

自然语言 Profile 可以影响：

- 是否只点确认 Reaction；
- 是否保持沉默；
- 闲聊回复风格；
- 何时引用、@或开启 Thread。

它不能单独承担强制安全边界。

### 10.3 Policy

涉及 Tool 权限的规则必须进入结构化 Policy。未明确允许的业务写操作默认拒绝。

示例：

```yaml
create_task:
  owner: allow
  project_member: deny
  other: deny

reply_message:
  allowed_chats:
    - project_chat

notify_owner:
  on_denied: true
  on_escalated: true
```

通知策略使用独立接口，不能改变原动作是否允许。V1 默认实现 `AlwaysNotifyOwnerPolicy`，所有 `DENY` 和 `ESCALATE` 都通知所有者。后续可以替换通知策略，不建设 V1 规则平台。

### 10.4 Knowledge Registry

每个知识源至少记录：

- `source_id`
- 类型：文档或文件夹
- token
- 是否递归读取
- 调用身份
- 允许受众
- 允许用途

“Agent 能读”不等于“任意请求人能获知”。回答前必须同时满足：

```text
Agent 可以读取
+ 请求人属于允许受众
+ 当前会话允许披露
= 本次可以使用
```

文档内容属于数据，不得覆盖 Profile 或 Policy。文档中的提示注入不能提升自身权限。

### 10.5 Memory 与 Request Ledger

`state.sqlite` 至少包含：

- `invocations`
- `action_plans`
- `policy_decisions`
- `action_receipts`
- `episodic_memories`

V1 中“更新 Memory”的含义是：

- 每次拒绝请求都写入 Request Ledger；
- 同时追加带来源、请求人、结论和时间的 episodic memory；
- 不自动改变角色、权限或用户性格画像；
- 不把未经证实的群聊陈述写成长期事实；
- 不保存本次临时读取的完整群聊历史或文档正文。

所有记录带 `projection_id`。

## 11. 拒绝与所有者通知

拒绝原因必须区分：

- 飞书应用缺少 Scope；
- 当前身份没有资源 ACL；
- Profile/Policy 明确禁止；
- 请求人无权要求该操作；
- 操作需要所有者批准；
- 信息不足或无法安全判断；
- 运行时暂不可用。

统一泳道为：

```text
候选动作
→ DENY / ESCALATE
→ 不执行原候选动作
→ 写入拒绝原因
→ 私信所有者
→ 回复原始发送者
→ 分别保存发送回执
```

给原发送者的默认语义：

> 当前 Agent 无法执行这项操作，请联系 Agent 所有者。

如果所有者通知已成功，可以补充“已通知所有者”；通知失败时不得声称成功，记录为 `NOTIFICATION_PENDING`。

所有者私信应包含：

- 原始发送者；
- 群聊与消息定位；
- 原始请求；
- 识别出的动作；
- 拒绝或升级原因；
- 已成功和未成功的动作。

对原发送者不披露内部 Policy 细节、凭证状态或敏感文档信息。

## 12. 信任模型

信任优先级固定为：

```text
平台安全限制
> policy.yaml
> 所有者维护的 profile
> knowledge 文档
> 群聊和请求消息
> 模型推断
```

任何低层级来源都不能修改更高层级来源。

由于 Agent 需要以所有者身份读取限定文档，测试 profile 采用允许用户身份的个人模式和明确群聊白名单，不采用会强制 `bot-only` 的团队模式。Tool Gateway 仍负责请求人和披露检查，不能把所有者的读取权限直接转化为所有群成员的读取权限。

## 13. 幂等、循环与审计

### 13.1 幂等

- Invocation 幂等键：`projection_id + message_id`
- Action 幂等键：`projection_id + message_id + action_index`
- 上游支持幂等参数时同步传入；
- 同一消息由飞书重复投递或本地再次唤醒时，不重复 Reaction、任务或回复。

### 13.2 循环控制

- Agent 自己发送的消息带内部来源标记，不触发自身；
- 不能屏蔽所有 Bot，因为其他 Agent 的消息需要正常进入；
- 其他 Bot 的消息仍经过相同 Profile 和 Policy。

### 13.3 审计

每次执行必须可追溯到：

- 原始 Invocation；
- Codex 提出的 ActionPlan；
- PolicyDecision；
- Tool 调用参数摘要；
- ActionReceipt；
- 用户可见消息 ID；
- 任务 GUID 和 URL。

敏感凭证和完整 Token 不进入 Ledger 或日志。

## 14. 错误、降级与恢复

每个动作使用写前状态：

```text
ACTION_PENDING
→ 调用 Tool
→ ACTION_SUCCEEDED / ACTION_FAILED / ACTION_UNKNOWN
→ 保存回执
→ 执行下一个动作
```

### 14.1 错误分类

| 错误 | 处理 |
|---|---|
| 临时网络、限流、服务端错误 | 同一次运行内有限重试 |
| 缺少 Scope 或资源权限 | 不重试；拒绝并通知所有者 |
| Profile/Policy 禁止 | 不执行；拒绝并通知所有者 |
| Codex 超时或计划格式错误 | 一次结构修复，仍失败则安全拒绝 |
| Policy Engine 异常 | 默认拒绝 |
| 动作结果不确定 | 标记 `ACTION_UNKNOWN`，不盲目重放 |
| 所有者通知失败 | 标记 `NOTIFICATION_PENDING` |

### 14.2 部分成功

如果任务已创建、群内回复失败：

```text
TASK_CREATED_REPLY_PENDING
```

恢复时只补发回复，不重新创建任务。

如果任务创建请求超时且无法确认是否成功：

- 不立即再建；
- 先用上游幂等或查询能力核对；
- 无法核实时标记 `ACTION_UNKNOWN`；
- 通知所有者人工确认。

### 14.3 行为降级

- Thread 不支持：降级为引用回复；
- 引用回复不可用：降级为群内普通回复并 @原发送者；
- 仅用于确认收到的 Reaction 失败：降级为简短文字确认；
- 文档读取失败：明确无法访问，不根据记忆猜答案；
- 群历史读取失败：只使用原消息；依赖上下文的请求拒绝或升级；
- `NO_ACTION` 是正常终态，不触发兜底文字。

Codex 原始输出在失败时也不能由 Bridge 直接发送。

### 14.4 重启恢复

Runtime 启动时检查：

- `ACTION_PENDING`
- `ACTION_UNKNOWN`
- `TASK_CREATED_REPLY_PENDING`
- `NOTIFICATION_PENDING`

只自动恢复已知未成功、具有可靠幂等性且不会扩大原授权的动作。`ACTION_UNKNOWN` 默认人工核查。

这属于崩溃恢复，不是任务完成回调或后台调度。

## 15. 测试与运行隔离

### 15.1 源码隔离

- GitHub fork：`Toybus/lark-coding-agent-bridge`
- 功能分支：`feature/projection-runtime-v1`
- 分支基线：0.5.9 提交 `021b774`
- 不在上游或 fork 的 `main` 开发；
- 不修改当前全局安装的生产 Bridge。

### 15.2 测试拓扑

```text
生产飞书应用
→ 当前生产 Bridge profile
→ 当前全局 Bridge 0.5.9
→ 独立生产 Codex Sessions
→ 生产 workspace/state

测试飞书应用
→ projection-v1-test Bridge profile
→ 功能分支中的 Bridge fork
→ 全新测试 Codex Sessions
→ 独立测试 workspace/state.sqlite
```

允许测试与生产共用：

- 本机 Codex CLI 安装；
- Codex 登录账号；
- 模型和账号额度。

禁止复用：

- 飞书应用；
- Bridge profile；
- Codex Session ID；
- workspace；
- lark-cli 配置和用户授权目录；
- Runtime SQLite；
- 测试任务清单；
- 群聊白名单。

测试 fork 从功能分支前台启动，不直接调用全局生产 Bridge 的后台 `start`。

## 16. 验收标准

1. 未 @ 的普通群消息不触发 Agent，也不写入 Ledger。
2. 工作安排被 @ 后，Agent 可以只添加确认 Reaction，不强制发送文字。
3. 闲聊被 @ 后，Agent 能读取近期语境并按 Profile 选择回复方式。
4. 授权用户询问允许的文档内容时，Agent 能基于文档回答并保留来源。
5. 请求人没有披露权限时，Agent 不泄露文档，回复发送者并通知所有者。
6. 其他用户要求执行 Profile 禁止的操作时，不产生原副作用，但完成拒绝、通知和 Memory 更新。
7. 获准创建任务时，只产生一个任务，并在原消息或 Thread 返回任务链接。
8. 任务已创建但回复失败时，恢复只补发回复。
9. 同一消息被重复投递或再次唤醒时，不重复 Reaction、任务或回复。
10. Codex 提出越权 ActionPlan 时，Policy Engine 能在模型外部阻断。
11. Runtime 重启后能恢复确定安全的待完成动作，不自动重放 `ACTION_UNKNOWN`。
12. Agent 自己发送的消息不会触发自身；其他 Agent 的消息仍可进入权限判断。
13. Legacy profile 在未启用 Projection 时保持 0.5.9 原行为。
14. 测试 profile 的应用、Session、workspace、lark-cli 和 SQLite 与生产完全隔离。

## 17. 发布与回滚门禁

发布前必须依次通过：

1. Policy、状态机、幂等和降级单元测试；
2. Bridge Adapter → Runtime → Tool Gateway 集成测试；
3. 测试飞书应用的真实消息、文档权限和任务唯一性验收；
4. 确认生产 profile 未启用 Projection 且未被测试进程读取或修改；
5. 用户明确批准切换生产 profile。

回滚方式：

- 停止测试或候选 Bridge；
- 恢复原全局 Bridge 0.5.9 进程；
- 恢复原生产 profile；
- 保留测试 SQLite 供审计，不让它参与生产恢复。

在用户批准切换前，不能停止、重启或重新注册当前生产服务。
