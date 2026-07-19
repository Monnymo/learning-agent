# Learning Agent

一个把任意学习主题转化为可执行学习计划的开源 Prompt 工具集。

基于 LLM 的三个 Prompt 模块，把"我想学 X"变成结构化的知识图谱、可执行的学习日程、可考核的学习实例。**不用写代码，换一个主题就能复用。**

## 它解决什么问题

自学最大的三个痛点：
1. **不知道要学什么**——一个主题铺开来无限大，不知道边界在哪
2. **不知道按什么顺序学**——知识点有依赖，乱学一通事倍功半
3. **学了就忘**——没有练习和复习机制，学完不会用

这个项目用三个 Prompt 模块对应解决：

| 模块 | 作用 | 输入 | 输出 |
|------|------|------|------|
| 模块 1 · 内容拆分器 | 把主题拆成有依赖的知识点 | 学习主题 | 知识图谱（JSON） |
| 模块 2 · 学习规划器 | 把知识点排成可执行日程 | 知识图谱 + 可用时间 | 周/日学习计划（JSON） |
| 模块 3 · 实例生成器 | 给每个知识点生成讲解/示例/练习 | 单个知识点 | 学习实例（JSON） |

三模块串联，形成完整闭环：**拆分 → 规划 → 实例 → 学完反馈 → 调整**。

## 快速开始

### 方式一：直接用 Prompt（推荐）

1. 打开任意支持结构化输出的 LLM（Claude / GPT-4 / GLM 等）
2. 复制 `prompts/01_content_splitter.md` 里的 Prompt 模板
3. 把 `{{TOPIC}}` 替换成你想学的主题（如"机器学习入门""React 全栈"）
4. 运行，得到知识图谱 JSON
5. 把 JSON 喂给 `prompts/02_study_planner.md` 的模板，得到学习计划
6. 每天学一个节点时，把节点信息喂给 `prompts/03_example_generator.md` 的模板，得到当天的学习实例

### 方式二：看现成示例

`examples/sas_programmer/` 目录是一份完整跑通的示例——SAS Programmer 全套技能（CDISC/SDTM/ADaM/TFL/define.xml）：

- `knowledge_map.md` — 37 个知识点的拆分结果
- `study_plan.md` — 10 周学习计划（细化到每天）
- `instances/k01_sas_environment.md` — K01 节点的学习实例
- `instances/k11_sdtm_core_concepts.md` — K11 节点的学习实例

照着这个示例，你就知道用其他主题跑出来会是什么样。

## 目录结构

```
learning-agent/
├── README.md                       # 你正在看的这个
├── LICENSE                         # MIT
├── .gitignore
├── prompts/                        # 三个核心 Prompt 模块（可复用）
│   ├── 01_content_splitter.md      # 内容拆分器
│   ├── 02_study_planner.md         # 学习规划器
│   └── 03_example_generator.md     # 实例生成器
├── examples/                       # 完整示例
│   └── sas_programmer/             # SAS Programmer 主题
│       ├── knowledge_map.md        # 37 节点知识图谱
│       ├── study_plan.md           # 10 周学习计划
│       └── instances/              # 实例生成器产出
│           ├── k01_sas_environment.md
│           └── k11_sdtm_core_concepts.md
└── docs/
    └── architecture.md             # 三模块架构说明
```

## 用其他主题复用

三个 Prompt 模块与具体主题解耦。换主题只需改 `prompts/01_content_splitter.md` 里的 `{{TOPIC}}`：

| 你想学 | 替换 {{TOPIC}} 为 |
|--------|-------------------|
| 前端开发 | "前端开发全套：HTML/CSS/JS/React/工程化" |
| 机器学习 | "机器学习入门：数学基础/经典算法/深度学习/实战" |
| 法律职业资格 | "法考全套：民法/刑法/行政法/诉讼法/商经法" |
| 任何主题 | 你的主题描述（越具体越好） |

拆出知识图谱后，模块 2 和模块 3 完全不用改，直接用。

## 设计原则

1. **Prompt 即工具**——不依赖特定平台或代码，任何 LLM 都能跑
2. **结构化输出**——强制 JSON，前端可渲染为知识图谱、日历、练习卡
3. **可迭代**——Prompt 模板带迭代技巧说明，第一版不满意能调
4. **主题解耦**——Prompt 与内容分离，一份模板适配任意主题

## 适合谁

- 想系统学某个领域但不知从何下手的人
- 想用 LLM 做个性化学习工具的开发者
- 想了解"学习 Agent"怎么设计的 AI 应用构建者

## 贡献

欢迎提交 issue 或 PR：
- 用新主题跑一遍，把示例加到 `examples/`
- 改进 Prompt 模板（颗粒度、依赖准确性、输出格式）
- 补充其他语言的 Prompt 版本

## 许可

[MIT](./LICENSE) — 自由使用、修改、分发，保留版权声明即可。
