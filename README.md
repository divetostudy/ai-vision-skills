# AI 视觉识别 Skills 合集

> 三层金字塔结构的 Agent Skills，把「**图片 → AI 视觉模型 → 结构化字段**」的实战经验，沉淀为可被 AI 编程助手复用的方法论。**Claude Code 与 OpenAI Codex 通用。**

---

## 这是什么

这是一套 **三个相互引用的 Agent Skills（技能包）**，源自一个生产级「AI 视觉识别后端」项目的架构经验沉淀。

**「技能（Skill）」是什么？**
技能是装进 AI 编程助手（Claude Code / Codex）里的「**能力 + 方法论**」。装上之后，当你的开发需求匹配某个技能时，AI 助手会**自动调用**它、按这套经过验证的方法论来辅助你——而不是凭空发挥。相当于给 AI 配了一本「专家操作手册」。

本合集把「让 AI 看懂图片、提取结构化信息」这件事，拆成三个**粒度递进**的技能：从最底层的「让 AI 稳定吐 JSON」，到中层的「图片字段提取单链路」，再到顶层的「搭建整个识别后端工程」。

**跨工具通用**：采用 [Agent Skills 开放标准](https://agents.md/)（`SKILL.md` 格式），Claude Code 和 OpenAI Codex 都原生支持，**文件内容完全一致，只有安装路径不同**（见下文「部署」）。

---

## 解决什么问题

做「AI + 图片识别」类项目时，常见的坑，以及本合集的对策：

| 痛点 | 对应技能 | 对策 |
|------|:---:|------|
| LLM 返回的 JSON 不干净（裹代码块、字段名混乱、空值多样） | ① | 解析容错 + 字段名归一化 + 空值/类型兜底 |
| 一次性让模型「既分类又提所有字段」，准确率低 | ② | 两阶段提取：先定位类别，再针对性提字段 |
| 高并发打爆模型 API、任务中断无法恢复、成本失控 | ③ | 异步编排：限流/重试/熔断/取消/重启恢复 + 成本可观测 |
| 分类规则硬编码，改一次要重新发版 | ③ | 配置驱动：分类树/字段定义全部外部 JSON |

---

## 三个技能

### ① `ai-structured-json` — AI 结构化 JSON 提取（底层 · 零业务）

**一句话**：让大模型稳定返回结构化字段，并把脏输出洗净。

- **约束模型输出**：字段定义清单 + `response_format=json_object` + 降温度
- **递进式解析容错**：直接解析 → 剥代码块 → 重试 → 空兜底，**永不抛异常**
- **字段名归一化**：全局别名表 + camelCase↔snake_case + 中文键名兼容
- **空值统一**：`null` / 空串 / `"null"` 一律判空
- **类型强转**：整数 / 日期 / 人名分隔符
- **推导式回填**：标准字段未命中时从语义文本推断

**何时用**：任何「LLM + structured output」场景，与业务无关——这是复用面最广的一个。

### ② `image-field-extraction` — 图片字段提取与格式化（中层）

**一句话**：把一张图片变成「结构化字段 + 一句自然语言说明」。

- 图片预处理（MIME 探测、哈希去重）
- 调用视觉模型（data URL、messages 结构、json_object）
- **两阶段提取（灵魂）**：第一阶段只定位类别 + 生成说明，第二阶段按字段模板补全
- 说明生成（来源优先级 + 冗余清理 + 截断）
- 预填字段合并策略（哪些字段优先信任人工）

**何时用**：需要从图片提取结构化字段，且不同类别有不同字段集合。
**依赖**：引用 ① 做字段后处理。

### ③ `vision-recognition-backend` — 搭建 AI 视觉识别后端工程（顶层）

**一句话**：从零搭建「批量图片 → 识别 → 落库」的后端工程蓝图。

- **六层分层架构**（接入 / 异步任务 / 识别引擎 / 模型客户端 / 后处理 / 持久）
- 两阶段识别引擎（引用 ②）
- **配置驱动的领域分类体系**（三份外部 JSON，不硬编码）
- **异步批量任务编排**：Semaphore 限流、异常安全许可证、重试退避、熔断、协作式取消、僵尸任务恢复、进度与成功率判定
- 领域标准数据后处理三板斧（校验 / 推导 / 匹配 + Token 归一化 + 别名表）
- 成本与可观测性（token 估算、调用计数、结构化日志、Prometheus）
- 数据模型（任务 / 记录状态机 + 字段三态）

**何时用**：启动新项目，或把已有项目改造为可靠的识别流水线。
**依赖**：引用 ①②；细节下沉到 `references/`（架构详解、异步编排代码骨架、配置驱动设计、目录结构）。

---

## 金字塔关系

```text
③ vision-recognition-backend   搭建 AI 视觉识别后端工程（顶层方法论）
        ▲ 引用
② image-field-extraction       图片 → 视觉模型 → 字段提取 → 格式化（中层单链路）
        ▲ 引用
① ai-structured-json           AI 稳定返回结构化 JSON 字段（底层原子能力）
```

**组合用法**：
- **只用 ①**：项目只需「让 AI 吐 JSON + 字段归一化」，不涉及图片。
- **① + ②**：要做图片识别，但已有工程框架，只补「单链路识别」。
- **① + ② + ③**：从零搭建完整工程，三层全用。

---

## 部署

三个技能的 `SKILL.md` 文件内容对两个工具完全一致，**只需安装到对应工具的目录**。

### 方式 A：给 Claude Code 用

```bash
# 安装到用户级（所有项目可用），三个都装：
cp -r ai-structured-json image-field-extraction vision-recognition-backend ~/.claude/skills/

# 或只装某一个到项目级：
cp -r vision-recognition-backend .claude/skills/

# 或软链（便于随仓库更新自动同步）：
ln -s "$PWD/vision-recognition-backend" ~/.claude/skills/vision-recognition-backend
```

### 方式 B：给 OpenAI Codex 用

```bash
# 安装到 Codex 用户级 skills 目录：
cp -r ai-structured-json image-field-extraction vision-recognition-backend ~/.codex/skills/

# 也可用 Codex 内置的 skill 安装器（详见官方文档）：
#   在 Codex 会话里调用 $skill-installer
```

> Codex 的 skill 目录与安装器细节以[官方文档](https://learn.chatgpt.com/docs/build-skills)为准；本合集的 `SKILL.md` 格式本身与 Claude Code 完全兼容，无需改动。

### 验证安装

- **Claude Code**：在会话里输入 `/skills`，应能看到三个技能；也可直接描述需求让其自动触发。
- **Codex**：新开会话，描述匹配的需求，确认技能被调用。

---

## 使用示例（典型工作流）

装好后，**你不需要手动调用技能**——正常用自然语言提需求，AI 助手会自动匹配并应用：

| 你说的话 | 自动触发的技能 |
|----------|:---:|
| 「这段 AI 返回的 JSON 老解析失败，字段名还乱七八糟」 | ① |
| 「帮我从这批图片里提取结构化字段，不同类型字段还不一样」 | ①② |
| 「我要搭一个批量图片识别的后端，要稳、能扛并发、能恢复」 | ①②③ |
| 「模型 API 经常被限流 429，任务一中断就全崩」 | ③（异步编排） |

也可以显式触发：Claude Code 里 `/技能名`，Codex 里按其技能调用方式。

---

## 目录结构

```text
skills/
├── README.md                         # 本文件
├── ai-structured-json/
│   └── SKILL.md                      # ① 底层
├── image-field-extraction/
│   └── SKILL.md                      # ② 中层
└── vision-recognition-backend/
    ├── SKILL.md                      # ③ 顶层主文件
    └── references/                   # ③ 细节下沉
        ├── architecture.md           #   六层架构 + 数据流
        ├── async-task-pattern.md     #   异步编排 + 代码骨架
        ├── config-driven-taxonomy.md #   配置驱动分类体系
        └── directory-layout.md       #   推荐目录结构
```

---

## 设计原则

- **去业务化**：三个技能均抽象为通用方法论，不含特定领域术语，最大化复用面。
- **Progressive Disclosure**：主文件（SKILL.md）保持精炼，细节下沉到 `references/`。
- **DRY 互引**：上层引用下层、不重复阐述，统一用 `[[skill-name]]` 语法。
- **跨工具标准**：遵循 [Agent Skills 开放标准](https://agents.md/)，Claude Code / Codex 通用。

---

## 参考来源

- [Agent Skills 开放标准（agents.md）](https://agents.md/)
- [Codex：用 AGENTS.md 自定义指令](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
- [Codex：构建 Skills](https://learn.chatgpt.com/docs/build-skills)
- [OpenAI Skills API 文档](https://developers.openai.com/api/docs/guides/tools-skills)
