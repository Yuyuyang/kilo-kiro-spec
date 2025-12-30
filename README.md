# Kilo Spec Modes

[English](#english) | [中文](#中文)

---

<a name="english"></a>
## English

A custom mode suite for Kilo Code based on the Kiro Spec workflow, implementing Spec-Driven Development.

### Overview

This suite contains four collaborative modes that form a complete software development workflow:

```
📋 Specify → 🎨 Design → ✅ Tasks → 🔨 Implement
```

Each phase has clear inputs, outputs, and approval gates to ensure controllability and traceability.

### Mode List

| Mode | File | Purpose |
|------|------|---------|
| 📋 Specify | `specify-export.yaml` | Transform feature ideas into structured requirements |
| 🎨 Design | `design-export.yaml` | Transform requirements into technical design |
| ✅ Tasks | `tasks-export.yaml` | Transform design into executable task list |
| 🔨 Implement | `implement-export.yaml` | Execute tasks one by one |

### Installation

1. Open Kilo Code settings
2. Navigate to Custom Modes
3. Import each YAML file

Or merge the YAML content into your `.kilocode/modes.yaml` configuration file.

### Workflow Details

#### Phase 1: 📋 Specify (Requirements)

**Purpose**: Transform vague feature ideas into clear, testable requirements

**Input**: User's feature description or idea

**Output**: `specs/{feature-name}/requirements.md`

**Key Features**:
- EARS format for acceptance criteria
- User story format: As a [role], I want [feature], so that [benefit]
- Edge case identification
- Non-functional requirements (performance, security, accessibility)

**EARS Format Examples**:
```
WHEN [event] THEN [System] SHALL [response]
IF [condition] THEN [System] SHALL [response]
WHILE [state] THEN [System] SHALL [behavior]
```

**Approval Gate**: Must wait for explicit user approval before proceeding to Design phase

#### Phase 2: 🎨 Design (Technical Design)

**Purpose**: Transform approved requirements into comprehensive technical design

**Prerequisites**: `specs/{feature-name}/requirements.md` must exist and be approved

**Output**: `specs/{feature-name}/design.md`

**Key Features**:
- System architecture (with Mermaid diagrams)
- Component and interface definitions
- Data model design
- Design decision documentation (with alternatives and rationale)
- Error handling strategies
- Testing strategy (with requirements traceability)

**Design Decision Template**:
```markdown
### Decision: [Title]
**Context:** [Situation]
**Options Considered:**
- Option 1: [Name] - Pros/Cons/Effort
- Option 2: [Name] - Pros/Cons/Effort
**Decision:** [Chosen]
**Rationale:** [Why]
```

**Approval Gate**: Must wait for explicit user approval before proceeding to Tasks phase

#### Phase 3: ✅ Tasks (Task Planning)

**Purpose**: Break down design into executable coding tasks

**Prerequisites**: 
- `specs/{feature-name}/requirements.md` approved
- `specs/{feature-name}/design.md` approved

**Output**: `specs/{feature-name}/tasks.md`

**Key Features**:
- Two-level hierarchy (Epic → Sub-task)
- Checkbox format for tracking
- Requirements references for traceability
- Optional task marking with `*` (for test tasks)
- Checkpoint tasks

**Task Format**:
```markdown
- [ ] 1. [Epic/Major Component]
- [ ] 1.1 [Specific task]
  - [Implementation details]
  - _Requirements: 1.2, 2.1_
- [ ]* 1.2 [Optional test task]
  - [Test details]
  - _Requirements: 1.2_
```

**MVP Selection**: After completing the task list, asks user:
- **Option A**: Keep optional tasks (faster MVP)
- **Option B**: Make all tasks required (comprehensive from start)

**Approval Gate**: Must wait for explicit user approval before proceeding to Implement phase

#### Phase 4: 🔨 Implement (Task Execution)

**Purpose**: Execute tasks one by one according to the task list

**Prerequisites**: 
- `specs/{feature-name}/requirements.md` approved
- `specs/{feature-name}/design.md` approved
- `specs/{feature-name}/tasks.md` approved

**Key Features**:
- **Task list presentation**: Automatically list all pending tasks at session start
- **User confirmation**: Wait for user to select which task(s) to execute
- **Single task execution**: Execute only one task at a time
- **Context loading**: Automatically read all three spec documents
- **Design compliance**: Strictly follow design.md
- **Traceability**: Reference requirements in code comments
- **Verbal status reporting**: Report completion without auto-updating tasks.md
- **Batch update option**: Offer to update tasks.md at end of session
- **Forced stop**: Must wait for user approval after completing a task

**Code Comment Format**:
```typescript
/**
 * User model with validation
 * @requirements 1.2, 2.1
 * @design UserModel from design.md
 */
```

**Execution Flow**:
1. Read spec documents
2. **List all pending tasks for user review**
3. **Wait for user to confirm task selection**
4. Implement selected task
5. Write tests
6. **Report completion verbally (no file update)**
7. **Offer next steps options**
8. **STOP** - Wait for user choice

### File Structure

```
specs/
└── {feature-name}/
    ├── requirements.md    # Requirements document
    ├── design.md          # Design document
    └── tasks.md           # Task list
```

### Usage Example

```
User: I want to add user authentication
[Switch to Specify mode]

Specify: [Generates requirements.md]
Specify: "Do the requirements look good? If so, we can move on to the design phase."

User: Looks good, continue
[Specify mode automatically switches to Design mode using switch_mode tool]

Design: [Generates design.md]
Design: "Does the design look good? If so, we can move on to task planning."

User: approved
[Design mode automatically switches to Tasks mode using switch_mode tool]

Tasks: [Generates tasks.md]
Tasks: "The current task list marks some tasks as optional. Would you like to keep optional tasks (faster MVP) or make all tasks required (comprehensive from start)?"

User: Keep optional tasks
Tasks: "Does the task list look complete? If so, we can begin implementation."

User: Let's go
[Tasks mode automatically switches to Implement mode using switch_mode tool]

User: Execute task 2.1
Implement: [Implements task 2.1]
Implement: "✅ Task 2.1 complete. Would you like to proceed to task 2.2?"
```

### Comparison with Kiro Spec

| Feature | Kiro | Kilo Spec Modes |
|---------|------|-----------------|
| Three-phase workflow | ✅ | ✅ |
| EARS format | ✅ | ✅ |
| Optional task marking `*` | ✅ | ✅ |
| MVP selection prompt | ✅ | ✅ |
| Single task execution | ✅ | ✅ |
| Task list presentation | ✅ (UI) | ✅ (verbal) |
| Checkbox status update | ✅ (automatic) | ⚠️ (on-demand batch) |
| Forced approval wait | ✅ (userInput tool) | ⚠️ (instruction level) |
| Property-Based Testing | ✅ | ❌ (extensible) |

### Best Practices

1. **Follow the sequence**: Specify → Design → Tasks → Implement
2. **Wait for approval**: Wait for explicit user approval after each phase
3. **Single task focus**: Execute only one task in Implement mode
4. **Maintain traceability**: Reference requirement numbers in code
5. **Follow design**: Don't deviate from the architecture in design.md

### Extension

To add Property-Based Testing support, add a Correctness Properties section to `design-export.yaml`.

### License

MIT License

---

<a name="中文"></a>
## 中文

基于 Kiro Spec 工作流设计的 Kilo Code 自定义模式套件，实现规范驱动开发（Spec-Driven Development）。

### 概述

本套件包含四个协同工作的模式，形成完整的软件开发工作流：

```
📋 Specify → 🎨 Design → ✅ Tasks → 🔨 Implement
```

每个阶段都有明确的输入、输出和审批门控，确保开发过程的可控性和可追溯性。

## 模式列表

| 模式 | 文件 | 用途 |
|------|------|------|
| 📋 Specify | `specify-export.yaml` | 将功能想法转化为结构化需求 |
| 🎨 Design | `design-export.yaml` | 将需求转化为技术设计 |
| ✅ Tasks | `tasks-export.yaml` | 将设计转化为可执行任务列表 |
| 🔨 Implement | `implement-export.yaml` | 按任务列表逐个实现代码 |

## 安装

1. 打开 Kilo Code 设置
2. 导航到 Custom Modes
3. 导入各 YAML 文件

或者将 YAML 内容合并到你的 `.kilocode/modes.yaml` 配置文件中。

## 工作流详解

### 阶段 1: 📋 Specify（需求规格）

**目的**: 将模糊的功能想法转化为清晰、可测试的需求

**输入**: 用户的功能描述或想法

**输出**: `specs/{feature-name}/requirements.md`

**核心特性**:
- 使用 EARS 格式编写验收标准
- 用户故事格式: As a [role], I want [feature], so that [benefit]
- 边缘情况识别
- 非功能性需求（性能、安全、可访问性）

**EARS 格式示例**:
```
WHEN [event] THEN [System] SHALL [response]
IF [condition] THEN [System] SHALL [response]
WHILE [state] THEN [System] SHALL [behavior]
```

**审批门控**: 必须等待用户明确批准后才能进入 Design 阶段

---

### 阶段 2: 🎨 Design（技术设计）

**目的**: 将批准的需求转化为全面的技术设计

**前置条件**: `specs/{feature-name}/requirements.md` 必须存在且已批准

**输出**: `specs/{feature-name}/design.md`

**核心特性**:
- 系统架构（含 Mermaid 图表）
- 组件和接口定义
- 数据模型设计
- 设计决策文档（含备选方案和理由）
- 错误处理策略
- 测试策略（含需求可追溯性）

**设计决策模板**:
```markdown
### Decision: [Title]
**Context:** [Situation]
**Options Considered:**
- Option 1: [Name] - Pros/Cons/Effort
- Option 2: [Name] - Pros/Cons/Effort
**Decision:** [Chosen]
**Rationale:** [Why]
```

**审批门控**: 必须等待用户明确批准后才能进入 Tasks 阶段

---

### 阶段 3: ✅ Tasks（任务规划）

**目的**: 将设计分解为可执行的编码任务

**前置条件**: 
- `specs/{feature-name}/requirements.md` 已批准
- `specs/{feature-name}/design.md` 已批准

**输出**: `specs/{feature-name}/tasks.md`

**核心特性**:
- 两级层级结构（Epic → Sub-task）
- Checkbox 格式便于追踪
- 需求引用确保可追溯性
- 可选任务标记 `*`（用于测试任务）
- Checkpoint 任务

**任务格式**:
```markdown
- [ ] 1. [Epic/Major Component]
- [ ] 1.1 [Specific task]
  - [Implementation details]
  - _Requirements: 1.2, 2.1_
- [ ]* 1.2 [Optional test task]
  - [Test details]
  - _Requirements: 1.2_
```

**MVP 选择**: 完成任务列表后，会询问用户：
- **Option A**: 保留可选任务（更快 MVP）
- **Option B**: 所有任务必选（全面覆盖）

**审批门控**: 必须等待用户明确批准后才能进入 Implement 阶段

---

### 阶段 4: 🔨 Implement（任务执行）

**目的**: 按任务列表逐个实现代码

**前置条件**: 
- `specs/{feature-name}/requirements.md` 已批准
- `specs/{feature-name}/design.md` 已批准
- `specs/{feature-name}/tasks.md` 已批准

**核心特性**:
- **任务列表展示**: 会话开始时自动列出所有待执行任务
- **用户确认**: 等待用户选择要执行的任务
- **单任务执行**: 每次只执行一个任务
- **上下文加载**: 自动读取三个 spec 文档
- **设计遵循**: 严格按照 design.md 实现
- **可追溯性**: 代码注释中引用需求
- **口头状态报告**: 完成后口头报告，不自动更新 tasks.md
- **批量更新选项**: 会话结束时提供更新 tasks.md 的选项
- **强制停止**: 完成任务后必须等待用户选择

**代码注释格式**:
```typescript
/**
 * User model with validation
 * @requirements 1.2, 2.1
 * @design UserModel from design.md
 */
```

**执行流程**:
1. 读取 spec 文档
2. **列出所有待执行任务供用户审核**
3. **等待用户确认任务选择**
4. 实现选定任务
5. 编写测试
6. **口头报告完成（不更新文件）**
7. **提供下一步选项**
8. **STOP** - 等待用户选择

## 文件结构

```
specs/
└── {feature-name}/
    ├── requirements.md    # 需求文档
    ├── design.md          # 设计文档
    └── tasks.md           # 任务列表
```

## 使用示例

### 开始新功能

```
User: 我想添加用户认证功能
[切换到 Specify 模式]

Specify: [生成 requirements.md]
Specify: "需求看起来完整吗？如果是，我们可以进入设计阶段。"

User: 看起来不错，继续
[Specify 模式使用 switch_mode 工具自动切换到 Design 模式]

Design: [生成 design.md]
Design: "设计看起来完整吗？如果是，我们可以进入任务规划。"

User: approved
[Design 模式使用 switch_mode 工具自动切换到 Tasks 模式]

Tasks: [生成 tasks.md]
Tasks: "当前任务列表将部分任务标记为可选。你想保留可选任务（更快 MVP）还是所有任务必选（全面覆盖）？"

User: 保留可选任务
Tasks: "任务列表完整吗？如果是，我们可以开始实现。"

User: 开始吧
[Tasks 模式使用 switch_mode 工具自动切换到 Implement 模式]

User: 执行任务 2.1
Implement: [实现任务 2.1]
Implement: "✅ 任务 2.1 完成。要继续执行任务 2.2 吗？"
```

## 与 Kiro Spec 的对比

| 特性 | Kiro | Kilo Spec Modes |
|------|------|-----------------|
| 三阶段工作流 | ✅ | ✅ |
| EARS 格式 | ✅ | ✅ |
| 可选任务标记 `*` | ✅ | ✅ |
| MVP 选择提示 | ✅ | ✅ |
| 单任务执行 | ✅ | ✅ |
| 任务列表展示 | ✅ (UI) | ✅ (口头) |
| Checkbox 状态更新 | ✅ (自动) | ⚠️ (按需批量) |
| 强制审批等待 | ✅ (userInput 工具) | ⚠️ (指令级别) |
| Property-Based Testing | ✅ | ❌ (可扩展) |

## 最佳实践

1. **按顺序执行**: Specify → Design → Tasks → Implement
2. **等待审批**: 每个阶段完成后等待用户明确批准
3. **单任务聚焦**: Implement 模式下只执行一个任务
4. **保持可追溯性**: 代码中引用需求编号
5. **遵循设计**: 不要偏离 design.md 中的架构

## 扩展

如需添加 Property-Based Testing 支持，可在 `design-export.yaml` 中添加 Correctness Properties 章节。

## 许可

MIT License
