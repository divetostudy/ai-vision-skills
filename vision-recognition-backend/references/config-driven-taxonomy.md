# 配置驱动的领域分类体系

本文展开 SKILL.md「配置驱动的领域分类体系」——如何用三份外部 JSON 把「分类规则」与「字段定义」从代码中剥离。

## 为什么要配置驱动

- 分类体系会随业务演进，硬编码意味着每次调整都要改代码 + 重新部署。
- 不同部署环境（不同客户 / 领域）需要不同分类树。
- 让非开发人员（领域专家）也能维护规则。

## 三份配置

### 1. 分类树（classification_rules.json）

定义层级 + 关键词规则，用于「零成本」的规则匹配分类：

```json
{
  "phases": [
    {
      "phase_name": "阶段A",
      "data_types": [
        {
          "class_name": "ClassA", "display_name": "类别A展示名",
          "nodes": [
            {
              "node_id": "ClassA.node1", "node_name": "节点1",
              "keywords": { "exact": ["精确词1"], "fuzzy": ["模糊词1", "模糊词2"] }
            }
          ]
        }
      ]
    }
  ]
}
```

- 层级：阶段(phase) → 类别(class / data_type) → 节点(node)。
- 每个节点带 `exact`（精确匹配，命中即定）和 `fuzzy`（模糊匹配，命中 ≥2 个才定）关键词。
- 加载到内存：`nodeId → NodeRule`、`nodeName → nodeId` 反查表。

### 2. 字段定义（field_mappings.json）

定义每个节点要提取哪些字段：

```json
{
  "nodes": {
    "ClassA.node1": {
      "phase": "阶段A", "class_name": "ClassA", "node_name": "节点1",
      "fields": [
        {"name": "date", "label": "日期", "type": "Date"},
        {"name": "location", "label": "位置", "type": "String"}
      ]
    }
  }
}
```

- 第二阶段提取时，按 nodeId 取这里的字段定义构建 prompt。
- 加载到 `nodeId → List<FieldDef>`。

### 3. 层级真源（structured_hierarchy_overrides.json）

节点的层级名称真值 + 文件名推断 hints，用于把模型返回的「节点名」反查回标准节点，并支持按文件名兜底推断：

```json
{
  "ClassA.node1": {
    "level1_name": "阶段A", "level2_name": "类别A展示名",
    "level3_name": "节点1", "level4_name": null,
    "filename_hints": ["节点1", "简称1"]
  }
}
```

## 加载与覆盖机制

```java
@PostConstruct
void load() {
    File external = new File(externalPath, "classification_rules.json");
    InputStream is = external.exists()
        ? new FileInputStream(external)                         // 外部路径优先
        : new ClassPathResource("data/classification_rules.json").getInputStream();
    parse(read(is));
}
```

- **外部路径优先**：配置项（如 `app.config.external-path`）指定的目录若有同名文件，覆盖 classpath 默认值。
- 这样能在不改代码、不重新打包的前提下，替换某环境的分类规则。

## 分类决策的三层兜底（备用方案）

配置驱动分类时，按成本从低到高：

1. **关键词规则匹配**（零 API 成本）：用标题 / 白板文字里的关键词命中分类树。
2. **模型合并调用**（1 次 API）：规则未命中时，让模型分类。
3. **兜底节点**：全部失败归入一个默认节点（如 `*.default`）。

> 当前主流程采用更优的「两阶段」方案（见 [[image-field-extraction]]），上述三层决策为兼容 / 备用。
