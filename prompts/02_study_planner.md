# 学习规划器 Prompt 模板

> 学习 Agent 引擎层 / 模块 2：学习规划器
> 作用：把模块 1 输出的知识点列表，结合用户的可用时间和节奏，生成可执行的周/日学习计划。

## 设计原则

1. **拓扑优先**：严格按 prerequisites 排序，前置节点未完成不安排后续。
2. **难度均衡**：不连续安排多个高难度（4-5）节点，用概念/复习节点穿插。
3. **实战集中**：学时 >3h 的实践节点尽量安排在能连续投入的时间块（如周末），避免拆得太碎。
4. **周期缓冲**：每周留 1 天缓冲，用于补进度或复习巩固。
5. **里程碑检查**：每阶段结束设 checkpoint，确认掌握再进入下阶段。
6. **可执行**：计划精确到"今天学哪个节点、学多久"，而不是"这周学阶段 3"。

## 输入

```json
{
  "knowledge_map": "<模块1输出的完整JSON>",
  "daily_hours": 2,
  "weekly_pattern": "工作日2h + 周末灵活",
  "target_date": null,
  "rest_preference": "每周1天缓冲"
}
```

## Prompt 模板

```
你是一位资深的学习规划师，擅长把结构化的知识图谱转化为可执行的日程计划。

【任务】
基于下面的知识图谱和用户的时间约束，生成一份周学习计划。要求：

1. 拓扑排序：严格按 prerequisites 决定学习顺序，前置未完成不安排后续
2. 难度均衡：避免连续安排 3 个以上高难度(4-5)节点，用概念或复习穿插
3. 实战时间块：estimated_hours > 3 的实践节点，优先安排在能连续投入的日子（如周末）
4. 每周节奏：工作日学习 + 1 天缓冲复习 + 周末可加量
5. 里程碑：每个学习阶段结束设 checkpoint，列出"掌握确认问题"
6. 复习机制：新节点学完后 1 天、3 天、7 天安排快速复习（约 15-30 分钟）
7. 弹性：每周计划留 10-15% 余量，用于补进度或深挖

【知识图谱】
{{KNOWLEDGE_MAP_JSON}}

【时间约束】
- 每天可用学时：{{DAILY_HOURS}}
- 每周可用：{{WEEKLY_PATTERN}}
- 目标完成日期：{{TARGET_DATE}}（null 则由你根据总量反推合理周期）
- 休息偏好：{{REST_PREFERENCE}}

【输出格式】严格输出如下 JSON：
{
  "plan_summary": {
    "total_weeks": <整数>,
    "weekly_hours_avg": <数字>,
    "start_date_recommended": "建议开始日期说明",
    "completion_note": "完成说明"
  },
  "weekly_plans": [
    {
      "week": 1,
      "phase_focus": "阶段1：SAS 编程基础",
      "total_hours": 12,
      "days": [
        {
          "day": "周一",
          "hours": 2,
          "tasks": [
            {"node_id": "K01", "action": "学习", "minutes": 120}
          ]
        }
      ],
      "milestone": {"name": "里程碑名", "check_questions": ["确认问题1","问题2"]},
      "review": ["本周复习的节点ID"],
      "buffer_day": "周日"
    }
  ],
  "review_schedule": [
    {"node_id": "K01", "review_at": ["学后1天","学后3天","学后7天"]}
  ]
}
```

## 规划算法要点（供实现参考）

1. **拓扑排序**：对 knowledge_nodes 按 prerequisites 做 Kahn 算法，得到合法学习顺序。
2. **背包分配**：每天容量 = daily_hours，把节点按拓扑序装进每天，超容的拆到次日。
3. **实战块检测**：node.category == "实践" 且 estimated_hours > 3 时，标记为"需连续时间块"，优先排到周末。
4. **难度平滑**：滑动窗口检查连续 3 个节点的 difficulty 均值，>3.5 时插入复习/缓冲。
5. **复习回填**：节点学完后，在 +1/+3/+7 天的日计划里插入 15-30 分钟复习项。

## 使用说明

- `{{KNOWLEDGE_MAP_JSON}}`：直接传模块 1 输出的完整 JSON。
- `{{DAILY_HOURS}}` / `{{WEEKLY_PATTERN}}`：用户的时间约束，决定计划颗粒度。
- `{{TARGET_DATE}}`：有截止日时按日倒推；无截止日时按总量反推合理周期（建议每周 10-15h，留缓冲）。
- 输出的 weekly_plans 可直接渲染为日历视图，days 是每日待办，milestone 是阶段检查点。

## 与模块 1 的衔接

```
模块1 内容拆分器 → 输出 knowledge_map JSON
        ↓ 作为输入
模块2 学习规划器 → 输出 weekly_plans JSON
        ↓ 作为输入
模块3 实例生成器 → 针对当天 node_id 生成讲解/示例/练习
```

三个模块串起来，就是完整的学习 Agent 引擎层。
