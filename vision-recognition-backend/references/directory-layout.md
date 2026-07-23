# 推荐目录结构

本文给出 AI 视觉识别后端的标准包结构（以 Spring Boot 为例）。

## 代码包

```text
com.<org>.<app>/
├── <App>Main.java                   # 启动类
├── config/                          # 配置类
│   ├── AppProperties.java           # @ConfigurationProperties 集中配置
│   ├── AsyncConfig.java             # 线程池(taskExecutor)
│   ├── WebClientConfig.java         # 模型 WebClient(普通 + 长耗时)
│   ├── SecurityConfig.java          # 安全
│   ├── CorsConfig / JacksonConfig / JpaConfig / RateLimitConfig
│   └── RequestLoggingFilter.java
├── controller/                      # REST 接口（接入层）
│   ├── RecognizeController.java     # 批量识别入口
│   ├── TaskController.java          # 任务状态 / 取消 / 重识别
│   └── ...                          # 查询 / 统计 / 配置类接口
├── service/                         # 业务服务
│   ├── TaskProcessor.java           # 异步任务编排（核心）
│   ├── RecognitionEngine.java       # 两阶段识别调度
│   ├── ImageProcessor.java          # 图片预处理
│   ├── FieldExtractor.java          # 字段提取
│   ├── CategoryClassifier.java      # 分类器（加载分类树）
│   ├── StructuredSchemaService.java # 层级真源
│   ├── StructuredFieldNormalizer.java  # 字段归一化
│   ├── AppendixDataService.java     # 标准数据后处理
│   ├── DescriptionGenerator.java    # 说明生成
│   ├── CacheService / CleanupService / MonitoringService
│   └── vision/                      # 模型客户端层
│       ├── VisionModelClient.java   # 策略接口
│       ├── KimiVisionClient.java    # 具体模型实现
│       └── UnifiedDetector.java
├── repository/                      # JPA Repository
├── model/
│   ├── dto/                         # 请求 / 响应 DTO
│   ├── entity/                      # JPA 实体(Task / Record ...)
│   ├── enums/                       # 枚举
│   └── mapper/                      # MapStruct 映射
├── exception/                       # 业务异常 + 全局处理
│   └── BusinessException / ErrorCode / GlobalExceptionHandler
├── security/                        # 认证鉴权
└── util/                            # 工具(JsonParser / FileValidator ...)
```

## 资源目录

```text
src/main/resources/
├── application.yml                  # 主配置
├── prompts/                         # 模型提示词模板
│   ├── pass1.md                     # 第一阶段提示词
│   └── pass2.md / pass2_context.md  # 第二阶段提示词(普通 / 带标准数据)
├── data/                            # 领域配置数据(可被外部路径覆盖)
│   ├── classification_rules.json             # 分类树
│   ├── field_mappings.json                   # 字段定义
│   ├── structured_hierarchy_overrides.json   # 层级真源
│   └── appendix/                             # 标准数据清单
├── db/migration/                    # Flyway 迁移脚本 V0..Vn
└── logback-spring.xml               # 日志(结构化)
```

## 命名约定

- 提示词与配置文件可用易读名称（如 `pass1.md`、`完整提示词.md`），代码内引用保持一致即可。
- 配置键用 `app.<module>.<key>` 层级（如 `app.timeout.single-api`、`app.concurrency-limit`）。
- 迁移脚本 `V{n}__描述.sql` 顺序递增，**不改历史脚本**。
