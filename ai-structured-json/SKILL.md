---
name: ai-structured-json
description: 当需要让大模型稳定返回结构化 JSON、对 LLM 输出做解析容错、字段名归一化(camelCase/snake_case/中文键名兼容)与空值兜底时使用。触发词："让AI返回JSON"、"结构化字段提取"、"LLM输出解析"、"字段归一化"。
---

# AI 结构化 JSON 提取

## 概述

调用大模型让它返回结构化字段时，模型的真实输出往往「不干净」：可能被 ```` ```json ```` 代码块包裹、前后夹带解释性文字、字段名一会儿 camelCase 一会儿 snake_case 一会儿中文、空值有时是 `null` 有时是空串有时是字符串 `"null"`。本技能提供一套从「**约束输出 → 解析容错 → 字段归一化 → 空值/类型兜底 → 推导回填**」的完整方法论，把不稳定的模型输出稳健地变成可用的结构化数据。

贯穿始终的核心原则：**永不因解析失败而抛异常**——所有兜底都返回安全的空值/空集合，让上层流程继续推进，而不是整个任务崩溃。

## 何时使用

- 需要 LLM 返回结构化字段（键值对 / 对象）而非自由文本。
- 模型输出需要落库或参与后续逻辑，必须可靠解析。
- 字段名来源混乱（不同模型、不同版本、中英文混用）需要统一到一套标准键。
- 适合任何「LLM + structured output」场景，与具体业务无关。

## 核心方法论

### 1. 约束模型输出（源头治理）

让模型「愿意且只能」吐 JSON，从源头降低脏数据概率：

- **注入字段定义清单**：在 prompt 里逐条列出每个字段的 `fieldName(label)`，并明确要求「严格使用以下 fieldName，不得改写、翻译、概括、增删字或自造字段名」。这比空泛地说「返回 JSON」有效得多。
- **强制 JSON 模式**：调用时设置 `response_format = { "type": "json_object" }`（OpenAI / Moonshot 等主流接口均支持），从接口层保证输出是合法 JSON。
- **降温度求稳**：非推理模型把 `temperature` 调到 0.1 左右以提高稳定性；推理类模型(thinking / reasoning)则保持默认——它们通常不接受自定义 temperature。
- **示例与约束并用**：给出返回格式骨架，并附「只返回 JSON / 无法识别的字段设为 null / 日期统一 YYYY-MM-DD」等硬约束。

### 2. 解析容错（递进式，永不抛异常）

不要假设模型输出就是合法 JSON，按以下顺序逐级尝试，任何一级成功即返回：

1. 直接 `JSON.parse`。
2. 失败则**清理后重试**：去掉首尾空白 → 剥离 ```` ```json ```` / ```` ``` ```` 代码块围栏 → 截取第一个 `{` 到最后一个 `}` 之间的子串（剔除 JSON 外的解释文字）。
3. 清理后再 `JSON.parse`。
4. 仍然失败 → 返回空对象 / 空集合，**记录日志但不抛异常**。

配套：提供 `parseToMap` / `parse<T>` / `parseToNode` 等多种重载适配不同上层需求；对象序列化失败时回退为 `"{}"`。

### 3. 字段名归一化（最关键的一步）

同一个语义字段，模型可能返回 `recordLocation`、`record_location`、`位置`、`locationArea` 等多种键名。归一化按优先级查找标准键：

1. **全局别名表**：维护一份 `别名 → 标准键` 映射（持续收集现场常见说法），优先命中。
2. **大小写/下划线互转**：camelCase ↔ snake_case 双向尝试。
3. **Token 归一化**：去空格、去中英文标点、转小写后再比对。
4. **多候选键**：每个标准字段维护一组 `candidateKeys`（标准键 + 别名 + 常见变体），依次查找。

建议以 **camelCase 为标准键**，向下兼容 snake_case 与中文键名。

### 4. 空值统一

判空时把以下三种一律视为「空」：`null`、空字符串 `""`、字面量字符串 `"null"`（模型经常把空值输出成字符串 `"null"`）。封装一个 `isBlankValue(value)` 统一判断，落库 / 合并字段时全部按空处理，避免「"null" 被当成有效值」的潜在 bug。

### 5. 类型强转

对特定类型字段做规范化，转换失败一律给 `null` 而非报错：

- **整数**：`toIntegerOrNull`。
- **日期**：兼容多种格式（`YYYY-MM-DD`、`YYYY/MM/DD`、`YYYY年MM月DD日`、`YYYY.MM.DD`），统一输出 `YYYY-MM-DD`。
- **人名 / 多人字段**：把 `/ ／ 、 ; ；` 等分隔符统一替换成全角逗号 `，`。

### 6. 推导式回填（锦上添花）

标准字段未命中时，从已有的语义文本推断关联字段。例如「标准实体名」缺失，但能从「作业名称」或自由文本里推导出来。规则：先查直接映射表 → 再对文本做 Token 归一化后模糊匹配 → 命中则回填。这一步失败不影响主流程。

## 示例

**字段定义注入 prompt 片段：**

```
可选类别及其字段（严格使用以下 fieldName）：
- categoryA
  字段: date(日期), location(位置), item_spec(物品规格), quantity(数量)
返回格式：{ "fields": { 各字段键值对 } }
注意：只返回 JSON；无法识别的字段设为 null；日期用 YYYY-MM-DD。
```

**递进式解析伪代码：**

```text
function parseLoose(raw):
    if raw is null or blank: return {}
    try: return JSON.parse(raw)
    cleaned = stripCodeFence(raw).extractBetween('{', '}')
    try: return JSON.parse(cleaned)
    return {}                      # 永不抛异常
```

**字段归一化伪代码：**

```text
function normalizeKey(rawKey, aliasTable, standardKeys):
    if rawKey in aliasTable: return aliasTable[rawKey]
    if toSnake(rawKey) in standardKeys: return toSnake(rawKey)
    if toCamel(rawKey) in standardKeys: return toCamel(rawKey)
    return matchByToken(stripPunct(rawKey).lower())
```

## 参考

本技能方法论的参考实现（仅作参考，非运行依赖）：

- 递进式 JSON 解析与容错：项目的 `JsonParser` 工具类。
- 字段名归一化、空值统一、类型强转、推导回填：项目的 `StructuredFieldNormalizer` 服务。
