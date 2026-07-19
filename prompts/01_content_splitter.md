# 内容拆分器 Prompt 模板

> 学习 Agent 引擎层 / 模块 1：内容拆分器
> 作用：把任意学习主题拆解成有层级、有依赖关系的原子知识点，供学习规划器使用。

## 设计原则

1. **原子化**：每个知识点应是一个可独立讲解、可独立考核的最小学习单元。
2. **有依赖**：每个节点标注前置知识点，便于拓扑排序生成学习路径。
3. **可量化**：带难度（1-5）和预计学时，便于规划器分配节奏。
4. **结构化输出**：强制 JSON，前端可直接渲染为知识图谱和进度条。

## Prompt 模板（可直接复制使用）

```
你是一位资深的教学设计专家，擅长将复杂的学习主题拆解成结构化的原子知识点。

【任务】
把下面的学习主题拆解成一组原子知识点，要求：
- 颗粒度合理：一个知识点应能在 0.5-4 小时内学完并掌握
- 覆盖完整：不遗漏该主题从业所需的核心能力
- 依赖清晰：每个节点标注前置知识点，形成可拓扑排序的有向图
- 难度分级：1=入门概念，2=基础操作，3=标准应用，4=进阶实战，5=专家级/边缘场景
- 分阶段：把知识点归入若干学习阶段（如 基础→标准→实践→交付），每阶段有明确目标

【学习主题】
{{TOPIC}}

【补充约束】
- 用户当前水平：{{LEVEL}}（零基础 / 有相关经验 / 已掌握前置技能）
- 目标学时预算：{{HOURS}}（可选，用于控制拆分颗粒度）
- 输出语言：{{LANG}}

【输出格式】严格输出如下 JSON，不要任何额外文字：
{
  "topic": "主题名",
  "summary": "对该主题学习路径的一句话概述",
  "total_nodes": <整数>,
  "total_hours": <预计总学时>,
  "knowledge_nodes": [
    {
      "id": "K01",
      "name": "知识点名称",
      "category": "类别（如 基础/标准/实践/工具/规范）",
      "description": "该知识点学什么、学到什么程度算掌握",
      "difficulty": 1,
      "prerequisites": [],
      "estimated_hours": 2,
      "level": "入门|进阶|实战",
      "key_skills": ["可考核的具体技能点1", "技能点2"]
    }
  ],
  "learning_phases": [
    {
      "phase": "阶段1：基础",
      "goal": "阶段目标",
      "node_ids": ["K01", "K02"],
      "phase_hours": 10
    }
  ]
}
```

## JSON Schema（用于 response_format 强制结构化）

```json
{
  "type": "object",
  "properties": {
    "topic": { "type": "string" },
    "summary": { "type": "string" },
    "total_nodes": { "type": "integer" },
    "total_hours": { "type": "number" },
    "knowledge_nodes": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "id": { "type": "string", "pattern": "^K\\d+$" },
          "name": { "type": "string" },
          "category": { "type": "string" },
          "description": { "type": "string" },
          "difficulty": { "type": "integer", "minimum": 1, "maximum": 5 },
          "prerequisites": { "type": "array", "items": { "type": "string" } },
          "estimated_hours": { "type": "number" },
          "level": { "type": "string", "enum": ["入门", "进阶", "实战"] },
          "key_skills": { "type": "array", "items": { "type": "string" } }
        },
        "required": ["id", "name", "category", "description", "difficulty", "prerequisites", "estimated_hours", "level"]
      }
    },
    "learning_phases": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "phase": { "type": "string" },
          "goal": { "type": "string" },
          "node_ids": { "type": "array", "items": { "type": "string" } },
          "phase_hours": { "type": "number" }
        },
        "required": ["phase", "goal", "node_ids"]
      }
    }
  },
  "required": ["topic", "knowledge_nodes", "learning_phases"]
}
```

## 使用说明

- `{{TOPIC}}`：用户输入的学习主题，尽量具体（例："SAS Programmer 全套：CDISC/SDTM/ADaM/TFL/spec/define.xml"）。
- `{{LEVEL}}`：影响拆分颗粒度。零基础会多拆前置概念；有经验会合并基础项。
- `{{HOURS}}`：可选。给定预算时，拆分器会控制总学时接近预算。
- 主流模型（Claude / GPT-4）都支持 `response_format: json_schema`，把上面的 Schema 传入即可强制结构化输出。
- 拿到 JSON 后，前端可用 React Flow / D3 渲染知识图谱（按 prerequisites 连边），用进度条追踪 completed 节点。

## 迭代技巧

- 第一版拆完，挑 3-5 个你熟悉的节点人工校验：颗粒度对不对？依赖准不准？有没有遗漏关键技能？
- 把校验反馈追加到 Prompt 的「补充约束」里再跑一版，通常 2-3 轮就能稳定。
- 不同主题可复用同一 Prompt，只换 `{{TOPIC}}`，这是它作为「模块」的价值。
