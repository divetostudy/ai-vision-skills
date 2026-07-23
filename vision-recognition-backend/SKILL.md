---
name: vision-recognition-backend
description: 当需要从零搭建一个 AI 视觉识别类后端工程时使用本技能——分层架构、配置驱动的领域分类体系、异步批量任务编排(并发限流/重试/熔断/取消/重启恢复)、成本与可观测性。触发词："搭建识别后端"、"视觉识别工程"、"图片识别流水线"、"批量图片处理架构"。
---

# 搭建 AI 视觉识别后端工程

## 概述

当你需要从零搭建一个「批量接收图片 → 调视觉模型识别 → 提取结构化字段 → 落库可查」的后端工程时，本技能提供一整套经过实战验证的架构方法论：分层职责、两阶段识别引擎、配置驱动的领域分类体系、健壮的异步任务编排（限流 / 重试 / 熔断 / 取消 / 重启恢复）、成本与可观测性设计。

本技能是金字塔顶层，把 [[image-field-extraction]]（单链路识别）和 [[ai-structured-json]]（字段归一化）作为子能力整合进工程框架。展开细节见同目录 `references/`。

## 何时使用

- 从零启动一个 AI 视觉识别类后端项目，需要架构蓝图。
- 已有项目要改造为「批量 + 异步 + 可靠」的识别流水线。
- 需要解决「高并发打爆模型 API」「任务中断如何恢复」「成本不可控」等工程难题。

## 架构总览

采用六层分层，职责单向依赖：

```text
接入层      Controller：接收上传、校验、建任务、立即返回（异步）
   ↓
异步任务层  TaskProcessor：限流编排、重试、取消、恢复、进度追踪
   ↓
识别引擎层  RecognitionEngine：两阶段识别调度（定位类别 → 补字段）
   ↓
模型客户端层 VisionModelClient：封装视觉模型 HTTP 调用、重试熔断
   ↓
后处理层    归一化 + 标准数据校验/推导/匹配 + 说明生成
   ↓
持久层      Repository：任务表、记录表（状态机 + 字段三态）
```

> 各层职责详解见 `references/architecture.md`。

## 核心方法论

### 1. 分层职责划分

- **Controller**：只做「校验 + 建任务 + 触发异步」，立即返回任务 ID，**绝不阻塞**等待识别完成。
- **TaskProcessor**：批量任务的异步编排核心（详见下文第 4 点）。
- **RecognitionEngine**：两阶段识别的调度者——见 [[image-field-extraction]]。
- **VisionModelClient**：用策略模式抽象视觉模型（支持多模型切换），封装 HTTP 调用 + Resilience4j 重试熔断。
- **后处理**：字段归一化（[[ai-structured-json]]）+ 领域标准数据三板斧 + 说明生成。
- **Repository**：持久化任务与记录。

### 2. 两阶段识别引擎

识别调度逻辑见 [[image-field-extraction]] 的「两阶段提取」。引擎层负责把「定位类别 → 补字段 → 后处理」串起来，并统计每次 API 调用次数与分阶段耗时。

### 3. 配置驱动的领域分类体系（不硬编码）

分类树、字段定义、层级真源**全部用外部 JSON 配置**，代码只负责加载与查询，支持「外部路径覆盖 classpath 默认值」——便于不改代码即可调整规则。三份配置各司其职：

- **分类树**：定义「阶段 → 类别 → 节点」的层级 + 每个节点的关键词规则。
- **字段定义**：每个节点对应一组 fieldName / label / type。
- **层级真源**：节点的层级名称真值 + 文件名推断 hints，用于把模型返回的节点名反查回标准节点。

> 设计细节见 `references/config-driven-taxonomy.md`。

### 4. 异步批量任务编排（工程核心难点）

这是最容易踩坑的部分：

- **并发限流**：用 `Semaphore(concurrencyLimit)` 控制同时调用模型 API 的数量，避免打爆配额。
- **许可证异常安全**：`acquire` 后用标志位标记「已拿到」，`finally` 里只在确实拿到时才 `release`，避免泄漏或重复释放。
- **重试退避**：普通失败用短退避（如 `1.5s × 次数`）；**限流(429)用长退避**（如 35s）单独区分。
- **熔断**：用 Resilience4j CircuitBreaker 包裹模型调用，连续失败时快速失败而非堆积请求。
- **协作式取消**：维护取消标志位 + `future.cancel(true)` + 在每个关键步骤前检查「任务是否已取消」，已取消则抛 `CancellationException` 并跳过落库。
- **重启恢复**：启动时扫描超时的 `processing` 任务（僵尸任务）标记为 `failed`，避免重启后卡死。
- **进度与成功率**：实时更新已处理 / 失败数与进度百分比；任务结束时按成功率阈值判定 `completed` / `failed`。

> 完整模式 + 最小代码骨架见 `references/async-task-pattern.md`。

### 5. 领域标准数据后处理（三板斧）

模型提取的「自由文本」字段，再用领域标准库做后处理以提升规范性：

- **校验**：检查提取值是否在标准清单中（不在则保留原值但记日志，不强制覆盖——可能是新增项）。
- **推导**：关键字段缺失时从关联字段推导（如从「主体名称」推「所属分组」）——先查直接映射，再 Token 归一化模糊匹配。
- **匹配**：自由文本与标准条目做相似度匹配（完全匹配 > 包含 > 最长公共子串），命中则回填标准值。

核心工具是 **Token 归一化**（去括号内容、去通用后缀、去分隔符、转小写）+ **别名表**（现场说法 → 标准名）。字段名层面的归一化见 [[ai-structured-json]]。

### 6. 成本与可观测性

- **Token 与成本**：记录每次调用的 `total_tokens`，按 input/output 拆分估算成本（如 input 4 元 / output 21 元 每百万 token）；token 缺失时按 API 调用次数 × 经验值兜底估算。
- **调用计数与耗时**：每条记录落库 `apiCallCount`、`processingTimeMs`、分阶段耗时。
- **结构化日志 + 指标**：JSON 结构化日志 + Micrometer/Prometheus 暴露指标，便于排障与监控。

### 7. 数据模型设计

- **任务表**：状态机 `pending → processing → completed / failed / cancelled`，含进度、成功数、失败数、起止时间。
- **记录表**：每张图一条，状态同上。
- **字段三态**：分别存「模型提取字段」「用户预填字段」「最终合并字段」，便于追溯与重新识别。

## 推荐目录结构

标准包划分见 `references/directory-layout.md`。要点：`controller / service / service/vision / repository / model(dto|entity|enums|mapper) / config / util / security`，资源目录 `resources/{prompts,data,db/migration}`。

## 技术选型建议

| 关注点 | 选型 | 为什么 |
|--------|------|--------|
| 框架 | Spring Boot 3 + Java 21 | 生态成熟，record/虚拟线程适配数据建模与异步 |
| 模型调用 | WebFlux WebClient | 非阻塞 + 灵活超时控制，适合调外部 API |
| 持久化 | JPA + Flyway | ORM + 版本化数据库迁移 |
| 缓存 | Caffeine | 进程内高性能缓存 |
| 韧性 | Resilience4j | 重试 + 熔断 + 限流一体 |
| 文件类型 | Apache Tika | 文件头探测，不信任上传方声明 |
| 文档 | springdoc-openapi | 自动生成 Swagger |
| 监控 | Actuator + Micrometer/Prometheus | 开箱即用的指标暴露 |

## 关联技能

- [[image-field-extraction]] —— 单链路识别（两阶段提取），本技能的识别内核。
- [[ai-structured-json]] —— 字段归一化与解析容错，识别结果的后处理基础。
