# 分层架构详解

本文展开 SKILL.md「架构总览」的六层职责与数据流。

## 六层职责

### 1. 接入层（Controller）
- 接收批量图片上传 + 元数据（每张图的预填字段）。
- 职责：项目存在性校验、文件批量校验、重复提交校验、图片预处理（读字节 + 算哈希）、创建 `Task(pending)` + 批量 `Record(pending)`、触发异步处理。
- **关键**：立即返回任务 ID（HTTP 202 Accepted），**不等待**识别完成。
- 幂等：用图片的业务唯一标识（如 `sourceImageId`）防止同一张图在「处理中 / 已完成」时被重复提交。

### 2. 异步任务层（TaskProcessor）
- `@Async` + 自定义线程池 + Semaphore 限流。
- 逐张提交子任务到线程池，每张独立成功 / 失败，互不影响。
- 支持取消、重启恢复、进度追踪。详见 `async-task-pattern.md`。

### 3. 识别引擎层（RecognitionEngine）
- 两阶段调度：第一阶段定位类别 + 生成说明，第二阶段按字段模板补全。
- 整合字段后处理与标准数据后处理。
- 统计 API 调用次数、分阶段耗时、token、成本。识别内核见 [[image-field-extraction]]。

### 4. 模型客户端层（VisionModelClient）
- 策略模式接口，支持多视觉模型实现（如 `KimiVisionClient`）。
- 封装：图片转 data URL、messages 构建、`response_format=json_object`、temperature 策略、Resilience4j `@Retry` 重试。
- 区分「普通 WebClient（带响应超时）」与「长耗时 WebClient（无响应超时，用于推理模型慢响应）」。

### 5. 后处理层
- 字段归一化（`StructuredFieldNormalizer`）：见 [[ai-structured-json]]。
- 标准数据后处理（`AppendixDataService`）：校验 / 推导 / 匹配三板斧。
- 说明生成（`DescriptionGenerator`）：来源优先级 + 冗余清理 + 截断。

### 6. 持久层（Repository）
- `Task` / `Record` 等 JPA 实体 + Flyway 版本化迁移。
- 记录字段三态：`extractedFields` / `prefilledFields` / `finalFields`。

## 数据流（一次批量识别）

```text
[前端] 上传 N 张图 + metadata
   │ POST /api/.../recognize
   ▼
[Controller] 校验 → 预处理 → 建 Task+Records(pending) → 返回 taskId (202)
   │ 异步触发
   ▼
[TaskProcessor] 逐张提交线程池，Semaphore 限流
   │ 每张：
   ▼
[RecognitionEngine] 第一阶段(定位类别) → 第二阶段(补字段)
   │ 两次模型调用（经 VisionModelClient + 重试熔断）
   ▼
[后处理] 归一化 → 标准数据校验/推导/匹配 → 生成说明
   ▼
[Repository] 更新该 Record(completed) + 更新 Task 进度
   │ 全部完成
   ▼
[TaskProcessor] 按成功率判定 Task = completed/failed
```

## 设计要点

- **异步解耦**：接入层秒回，重活全在后台。
- **粒度独立**：每张图独立成败，一张失败不拖垮整批。
- **可观测**：每层都打结构化日志与指标，便于排障。
