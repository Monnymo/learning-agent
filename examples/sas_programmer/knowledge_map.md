# SAS Programmer 知识拆分结果（v2）

> 由内容拆分器（Prompt 模板 v1，迭代第 2 版输出）
> 主题：SAS Programmer 全套技能（CDISC / SDTM / ADaM / TFL / SDTM spec / ADaM spec / define.xml）
> 用户水平：零基础起步，目标达到可独立交付临床数据提交包的从业水平

## v2 相对 v1 的变更

| 变更项 | v1 | v2 | 原因 |
|--------|----|----|------|
| K16 SDTM 构建 | 1 个综合节点 6h | 拆成 5 个域构建节点 共 11.5h | 用户要求按域拆细 |
| K22 ADaM 构建 | 1 个综合节点 5h | 拆成 3 个数据集构建节点 共 9.5h | 用户要求按域拆细 |
| 阶段 1 SAS 基础 | 21h（可压缩） | 21h（不压缩） | 用户无 SAS 经验 |
| 端到端实战 | 无 | 新增 K37，8h | 用户要求实践 |
| 总节点数 | 30 | 37 | — |
| 总学时 | 97 | 107 | — |

---

## 一、主题概述

SAS Programmer 在制药/临床研究行业的工作链路是固定的数据流水线：
**原始数据 → SDTM（标准化制表）→ ADaM（分析数据集）→ TFL（表格图清单）→ 提交包（含 define.xml）**。
v2 按域拆细了 SDTM 和 ADaM 的构建实践，并新增端到端实战节点，让"学到就能做出"。

---

## 二、知识点总览表

| ID | 知识点 | 类别 | 难度 | 学时 | 阶段 |
|----|--------|------|------|------|------|
| K01 | SAS 环境与程序结构 | 基础 | 1 | 2 | 1 基础 |
| K02 | DATA 步与数据处理 | 基础 | 2 | 4 | 1 基础 |
| K03 | PROC 步与统计分析 | 基础 | 2 | 3 | 1 基础 |
| K04 | PROC SQL | 基础 | 3 | 3 | 1 基础 |
| K05 | SAS 宏编程（Macro） | 基础 | 3 | 4 | 1 基础 |
| K06 | 高级数据处理技巧 | 基础 | 3 | 3 | 1 基础 |
| K07 | ODS 输出系统 | 基础 | 2 | 2 | 1 基础 |
| K08 | 临床试验数据流与角色定位 | 规范 | 1 | 1.5 | 2 标准基础 |
| K09 | CDISC 标准体系总览 | 规范 | 2 | 2 | 2 标准基础 |
| K10 | 受控术语（CT） | 规范 | 2 | 1.5 | 2 标准基础 |
| K11 | SDTM 核心概念 | 标准 | 2 | 3 | 3 SDTM |
| K12 | SDTM IG 与变量分类 | 标准 | 3 | 3 | 3 SDTM |
| K13 | 特殊用途域（DM/SE/SV/SUPP/CO） | 标准 | 3 | 3 | 3 SDTM |
| K14 | 干预/事件/发现类域概念 | 标准 | 3 | 3 | 3 SDTM |
| K15 | SDTM spec 撰写方法 | 实践 | 4 | 4 | 3 SDTM |
| K16 | SDTM DM 域构建实践 | 实践 | 3 | 2 | 3 SDTM |
| K17 | SDTM AE 域构建实践 | 实践 | 4 | 2.5 | 3 SDTM |
| K18 | SDTM EX 域构建实践 | 实践 | 4 | 2 | 3 SDTM |
| K19 | SDTM LB 域构建实践 | 实践 | 4 | 3 | 3 SDTM |
| K20 | SDTM SUPP 域构建实践 | 实践 | 3 | 2 | 3 SDTM |
| K21 | ADaM 核心概念与 IG | 标准 | 3 | 3 | 4 ADaM |
| K22 | ADSL 结构 | 标准 | 3 | 2 | 4 ADaM |
| K23 | BDS 结构 ADaM 概念 | 标准 | 4 | 3 | 4 ADaM |
| K24 | ADaM 派生变量与 QVAL | 标准 | 4 | 2.5 | 4 ADaM |
| K25 | ADaM spec 撰写方法 | 实践 | 4 | 3 | 4 ADaM |
| K26 | ADSL 数据集构建实践 | 实践 | 4 | 3 | 4 ADaM |
| K27 | ADAE 数据集构建实践 | 实践 | 4 | 3 | 4 ADaM |
| K28 | ADLB 数据集构建实践 | 实践 | 4 | 3.5 | 4 ADaM |
| K29 | TFL 规范与 mock shell | 实践 | 3 | 2 | 5 TFL |
| K30 | Tables 生成 | 实践 | 3 | 3 | 5 TFL |
| K31 | Figures 生成 | 实践 | 3 | 2.5 | 5 TFL |
| K32 | Listings 生成 | 实践 | 2 | 2 | 5 TFL |
| K33 | Define-XML 规范 | 规范 | 4 | 3 | 6 define.xml |
| K34 | define.xml 元数据描述与生成 | 实践 | 4 | 4 | 6 define.xml |
| K35 | Pinnacle 21 验证与规则修复 | 工具 | 3 | 3 | 7 质量交付 |
| K36 | 提交包构成与 Reviewer's Guide | 实践 | 4 | 3 | 7 质量交付 |
| K37 | 端到端 Demo 项目实战 | 实践 | 5 | 8 | 7 质量交付 |

**合计：37 个知识点 / 约 107 学时 / 7 个阶段**

---

## 三、学习阶段划分

### 阶段 1：SAS 编程基础（21 学时）
**目标**：能独立用 SAS 读写数据、清洗、汇总、输出报表，为后续标准数据集构建打底。
**节点**：K01–K07
**说明**：你零基础起步，这一阶段不压缩，务必把 DATA 步、宏、ODS 跑熟——后面所有 SDTM/ADaM 构建都建立在这些之上。

### 阶段 2：临床试验与 CDISC 基础（5 学时）
**目标**：理解 SAS Programmer 在临床试验数据流中的位置，建立 CDISC 标准体系的全局认知。
**节点**：K08–K10

### 阶段 3：SDTM 标准与实践（27.5 学时）
**目标**：能读懂 SDTM IG，撰写 SDTM spec，并把原始数据按域逐一构建成合规的 SDTM 数据集。
**节点**：K11–K20
**说明**：v2 把构建实践按域拆成 5 个节点（DM/AE/EX/LB/SUPP），分别覆盖特殊用途、事件类、干预类、发现类（含值级映射）、补充限定。每个域单独练，掌握一个再上下一个。

### 阶段 4：ADaM 标准与实践（23 学时）
**目标**：能基于 SDTM 构建 ADaM 分析数据集，撰写 ADaM spec，理解派生逻辑。
**节点**：K21–K28
**说明**：v2 把构建实践拆成 3 个节点（ADSL/ADAE/ADLB），分别覆盖受试者水平、基础 BDS、参数化 BDS。

### 阶段 5：TFLs（9.5 学时）
**目标**：能根据 mock shell 生成合规的 Tables、Figures、Listings。
**节点**：K29–K32

### 阶段 6：define.xml（7 学时）
**目标**：理解 Define-XML 规范，能用 SAS 或工具生成 define.xml。
**节点**：K33–K34

### 阶段 7：质量与提交 + 端到端实战（14 学时）
**目标**：能做 P21 验证、组装提交包，并独立完成一个端到端 demo 项目。
**节点**：K35–K37
**说明**：K37 端到端实战是 v2 新增——拿一个 demo 研究，从 raw 数据一路跑到提交包，把前 6 个阶段串起来。这是巩固阶段，建议放在最后做。

---

## 四、完整结构化 JSON

```json
{
  "topic": "SAS Programmer 全套技能（CDISC/SDTM/ADaM/TFL/spec/define.xml）",
  "summary": "围绕临床数据流水线 原始数据→SDTM→ADaM→TFL→提交包，从 SAS 语言基础到 CDISC 标准再到按域实践与端到端交付，共 7 阶段 37 节点。",
  "version": "v2",
  "total_nodes": 37,
  "total_hours": 107,
  "knowledge_nodes": [
    {
      "id": "K01", "name": "SAS 环境与程序结构", "category": "基础",
      "description": "了解 SAS Studio/EG 环境，程序由 DATA 步和 PROC 步组成，掌握逻辑库、数据集、变量属性等基本概念",
      "difficulty": 1, "prerequisites": [], "estimated_hours": 2, "level": "入门",
      "key_skills": ["运行 SAS 程序", "理解 libref/ref", "查看数据集属性"]
    },
    {
      "id": "K02", "name": "DATA 步与数据处理", "category": "基础",
      "description": "用 DATA 步读入/合并/派生数据，掌握 set/merge/keep/drop/where/if-then/retain/array 等语句",
      "difficulty": 2, "prerequisites": ["K01"], "estimated_hours": 4, "level": "入门",
      "key_skills": ["数据集合并", "派生变量", "条件与循环处理"]
    },
    {
      "id": "K03", "name": "PROC 步与统计分析", "category": "基础",
      "description": "常用 PROC：SORT/PRINT/MEANS/FREQ/TABULATE/TRANSPOSE/REPORT，能做基本描述性统计",
      "difficulty": 2, "prerequisites": ["K01"], "estimated_hours": 3, "level": "入门",
      "key_skills": ["数据汇总", "转置", "报表输出"]
    },
    {
      "id": "K04", "name": "PROC SQL", "category": "基础",
      "description": "用 SQL 在 SAS 内做连接/子查询/集合操作，理解 SQL 与 DATA 步的取舍",
      "difficulty": 3, "prerequisites": ["K02", "K03"], "estimated_hours": 3, "level": "进阶",
      "key_skills": ["多表 join", "子查询", "SQL 与 DATA 步互换"]
    },
    {
      "id": "K05", "name": "SAS 宏编程（Macro）", "category": "基础",
      "description": "宏变量、宏定义、宏函数、宏循环与条件，能编写参数化宏实现代码复用",
      "difficulty": 3, "prerequisites": ["K02", "K03"], "estimated_hours": 4, "level": "进阶",
      "key_skills": ["%macro 定义", "宏参数传递", "动态生成代码"]
    },
    {
      "id": "K06", "name": "高级数据处理技巧", "category": "基础",
      "description": "FORMAT/INFORMAT、RETAIN、数组、FIRST./LAST.、BY 组处理等临床编程高频技巧",
      "difficulty": 3, "prerequisites": ["K02"], "estimated_hours": 3, "level": "进阶",
      "key_skills": ["自定义 FORMAT", "BY 组首末标记", "数组批量处理"]
    },
    {
      "id": "K07", "name": "ODS 输出系统", "category": "基础",
      "description": "ODS RTF/PDF/EXCEL/HTML，PROC TEMPLATE 自定义样式，为 TFL 输出打底",
      "difficulty": 2, "prerequisites": ["K03"], "estimated_hours": 2, "level": "入门",
      "key_skills": ["ODS 目标切换", "样式模板", "结果导出多格式"]
    },
    {
      "id": "K08", "name": "临床试验数据流与角色定位", "category": "规范",
      "description": "理解临床试验从方案→采集→SDTM→ADaM→TFL→提交的完整数据流，明确 SAS Programmer 的职责边界",
      "difficulty": 1, "prerequisites": [], "estimated_hours": 1.5, "level": "入门",
      "key_skills": ["画数据流图", "说明各环节产物", "区分 Programmer/Stat 职责"]
    },
    {
      "id": "K09", "name": "CDISC 标准体系总览", "category": "规范",
      "description": "CDASH/SDTM/ADaM/Define-XML/Controlled Terminology 的定位与相互关系，标准版本与发布机制",
      "difficulty": 2, "prerequisites": ["K08"], "estimated_hours": 2, "level": "入门",
      "key_skills": ["说明各标准定位", "查询 CDISC 网站版本", "区分 IG 与模型"]
    },
    {
      "id": "K10", "name": "受控术语（Controlled Terminology）", "category": "规范",
      "description": "CT 包的作用、如何按版本订阅、在 SDTM/ADaM 中如何应用与校验",
      "difficulty": 2, "prerequisites": ["K09"], "estimated_hours": 1.5, "level": "进阶",
      "key_skills": ["查找 CT 代码", "按版本匹配", "识别 CT 违规"]
    },
    {
      "id": "K11", "name": "SDTM 核心概念", "category": "标准",
      "description": "域（Domain）、General Observation Class（Interventions/Events/Findings/Special Purpose）、域命名规则（两字母前缀）",
      "difficulty": 2, "prerequisites": ["K09"], "estimated_hours": 3, "level": "进阶",
      "key_skills": ["识别域类别", "解读域命名", "画域结构骨架"]
    },
    {
      "id": "K12", "name": "SDTM IG 与变量分类", "category": "标准",
      "description": "SDTMIG 的结构与使用方法，变量四分类（Identifier/Topic/Qualifier/Timing）及 Required/Expected/Permissible",
      "difficulty": 3, "prerequisites": ["K11"], "estimated_hours": 3, "level": "进阶",
      "key_skills": ["查 IG 定位域", "判断变量分类", "确定变量必要性"]
    },
    {
      "id": "K13", "name": "特殊用途域（DM/SE/SV/SUPP/CO）", "category": "标准",
      "description": "DM 受试者主记录、SE 主体元素、SV 访视计划、SUPP-- 补充限定、CO 注释域的结构与用途",
      "difficulty": 3, "prerequisites": ["K12"], "estimated_hours": 3, "level": "进阶",
      "key_skills": ["构建 DM", "处理 SUPP 域", "关联 SE/SV"]
    },
    {
      "id": "K14", "name": "干预/事件/发现类域概念", "category": "标准",
      "description": "EX/DS（干预）、AE/MH/CE（事件）、LB/VS/EG/PE（发现）等高频域的结构与构建要点概览，为按域构建打底",
      "difficulty": 3, "prerequisites": ["K12"], "estimated_hours": 3, "level": "进阶",
      "key_skills": ["识别三大类域", "理解值级映射", "对照 IG 举例"]
    },
    {
      "id": "K15", "name": "SDTM spec 撰写方法", "category": "实践",
      "description": "SDTM spec（aCRF/spec 文档）的结构：域清单、变量定义、派生逻辑、来源映射、注释规范",
      "difficulty": 4, "prerequisites": ["K12", "K13", "K14"], "estimated_hours": 4, "level": "实战",
      "key_skills": ["写域/变量定义表", "描述派生逻辑", "标注 aCRF 来源"]
    },
    {
      "id": "K16", "name": "SDTM DM 域构建实践", "category": "实践",
      "description": "构建受试者主记录域 DM：从 raw demographics 映射，处理 USUBJID/AGE/SEX/RACE/ARMCD 等核心变量，关联 SUPPDM",
      "difficulty": 3, "prerequisites": ["K02", "K06", "K13", "K15"], "estimated_hours": 2, "level": "实战",
      "key_skills": ["建 DM 数据集", "处理人口学变量", "关联 SUPPDM"]
    },
    {
      "id": "K17", "name": "SDTM AE 域构建实践", "category": "实践",
      "description": "构建不良事件域 AE：事件类代表，处理 AEDECOD/AEBODSYS（MedDRA 编码）、严重性 flag、时间变量",
      "difficulty": 4, "prerequisites": ["K16"], "estimated_hours": 2.5, "level": "实战",
      "key_skills": ["建 AE 数据集", "MedDRA 编码映射", "处理 AE 严重性/相关性"]
    },
    {
      "id": "K18", "name": "SDTM EX 域构建实践", "category": "实践",
      "description": "构建给药域 EX：干预类代表，处理剂量/给药途径/时间窗口，从 CRF 或 EC 数据派生",
      "difficulty": 4, "prerequisites": ["K16"], "estimated_hours": 2, "level": "实战",
      "key_skills": ["建 EX 数据集", "剂量/途径派生", "时间窗口处理"]
    },
    {
      "id": "K19", "name": "SDTM LB 域构建实践", "category": "实践",
      "description": "构建实验室检查域 LB：发现类代表，值级映射（--TESTCD/--TEST/--ORRES/--STRESC），处理单位、参考范围、异常 flag",
      "difficulty": 4, "prerequisites": ["K16"], "estimated_hours": 3, "level": "实战",
      "key_skills": ["建 LB 数据集", "值级映射", "处理单位与参考范围"]
    },
    {
      "id": "K20", "name": "SDTM SUPP 域构建实践", "category": "实践",
      "description": "构建 SUPP-- 补充限定域：把非标准变量拆到 SUPP，处理 RDOMAIN/IDVAR/IDVARVAL/QNAM/QLABEL/QVAL",
      "difficulty": 3, "prerequisites": ["K13", "K16"], "estimated_hours": 2, "level": "实战",
      "key_skills": ["拆 SUPP 域", "处理 QVAL", "关联父域"]
    },
    {
      "id": "K21", "name": "ADaM 核心概念与 IG", "category": "标准",
      "description": "ADaM 模型、ADaM IG、ADaM 基本原则（可溯源/分析就绪），ADSL 与 BDS 两大结构族",
      "difficulty": 3, "prerequisites": ["K11", "K16"], "estimated_hours": 3, "level": "进阶",
      "key_skills": ["说明 ADaM 原则", "区分 ADSL/BDS", "查 ADaM IG"]
    },
    {
      "id": "K22", "name": "ADSL 结构", "category": "标准",
      "description": "受试者水平分析数据集 ADSL 的标准变量（人口学/处置/分层/终点 flag）与从 SDTM 派生的方法",
      "difficulty": 3, "prerequisites": ["K21"], "estimated_hours": 2, "level": "进阶",
      "key_skills": ["说明 ADSL 变量", "派生处置变量", "设置 flag"]
    },
    {
      "id": "K23", "name": "BDS 结构 ADaM 概念", "category": "标准",
      "description": "基本数据结构 BDS 的参数化模型（PARAM/PARAMCD），ADAE/ADLB/ADVS 等典型结构的概念",
      "difficulty": 4, "prerequisites": ["K21", "K22"], "estimated_hours": 3, "level": "进阶",
      "key_skills": ["说明 BDS 结构", "设置 PARAM/PARAMCD", "区分分析用途"]
    },
    {
      "id": "K24", "name": "ADaM 派生变量与 QVAL", "category": "标准",
      "description": "ADaM 派生变量规范、从 SUPP-- 回填到 ADaM 的 QVAL 技术、分析期衍生（ASEQ/APERIOD）",
      "difficulty": 4, "prerequisites": ["K23"], "estimated_hours": 2.5, "level": "实战",
      "key_skills": ["QVAL 回填", "派生分析期", "处理 ASEQ"]
    },
    {
      "id": "K25", "name": "ADaM spec 撰写方法", "category": "实践",
      "description": "ADaM spec 结构：数据集清单、变量定义、派生逻辑、SDTM 来源映射、分析目的说明",
      "difficulty": 4, "prerequisites": ["K15", "K21", "K23"], "estimated_hours": 3, "level": "实战",
      "key_skills": ["写 ADaM 变量定义", "映射 SDTM 来源", "说明分析用途"]
    },
    {
      "id": "K26", "name": "ADSL 数据集构建实践", "category": "实践",
      "description": "从 SDTM（DM/DS/SE/SV/AE 等）派生构建 ADSL：人口学、处置、分层、ITT/SAF/EFF flag",
      "difficulty": 4, "prerequisites": ["K16", "K17", "K22", "K25"], "estimated_hours": 3, "level": "实战",
      "key_skills": ["完整建 ADSL", "派生处置/分层", "设置分析 flag"]
    },
    {
      "id": "K27", "name": "ADAE 数据集构建实践", "category": "实践",
      "description": "基于 SDTM AE + ADSL 构建 ADAE：基础 BDS 结构，处理 TRTA/TRTP、治疗期 flag、严重性派生",
      "difficulty": 4, "prerequisites": ["K17", "K23", "K26"], "estimated_hours": 3, "level": "实战",
      "key_skills": ["建 ADAE", "处理 TRTA/TRTP", "治疗期 flag"]
    },
    {
      "id": "K28", "name": "ADLB 数据集构建实践", "category": "实践",
      "description": "基于 SDTM LB + ADSL 构建 ADLB：参数化 BDS，处理 PARAM 派生、基线、变化值、异常 flag",
      "difficulty": 4, "prerequisites": ["K19", "K23", "K26"], "estimated_hours": 3.5, "level": "实战",
      "key_skills": ["建 ADLB", "派生基线/变化值", "处理 PARAM"]
    },
    {
      "id": "K29", "name": "TFL 规范与 mock shell", "category": "实践",
      "description": "TFLs 的分类与规范，读懂 mock shell（表格模板），理解编号、人口学基线、标题脚注约定",
      "difficulty": 3, "prerequisites": ["K07", "K28"], "estimated_hours": 2, "level": "实战",
      "key_skills": ["读 mock shell", "规划 TFL 结构", "套用编号规范"]
    },
    {
      "id": "K30", "name": "Tables 生成", "category": "实践",
      "description": "用 PROC REPORT/TABULATE/TEMPLATE + 宏生成符合规范的统计表格（N/%/中位数等）",
      "difficulty": 3, "prerequisites": ["K05", "K07", "K29"], "estimated_hours": 3, "level": "实战",
      "key_skills": ["生成人口学表", "生成疗效表", "模板复用"]
    },
    {
      "id": "K31", "name": "Figures 生成", "category": "实践",
      "description": "用 SGPLOT/GTL 生成 Kaplan-Meier 曲线、瀑布图、变化图等临床常用图形",
      "difficulty": 3, "prerequisites": ["K07", "K29"], "estimated_hours": 2.5, "level": "实战",
      "key_skills": ["KM 曲线", "瀑布图", "GTL 模板"]
    },
    {
      "id": "K32", "name": "Listings 生成", "category": "实践",
      "description": "用 PROC REPORT 生成受试者级数据 listing，处理分页、重复标题、脚注与排序",
      "difficulty": 2, "prerequisites": ["K07", "K29"], "estimated_hours": 2, "level": "实战",
      "key_skills": ["生成 listing", "分页控制", "排序与标题"]
    },
    {
      "id": "K33", "name": "Define-XML 规范", "category": "规范",
      "description": "Define-XML 2.0 的结构与元素：ItemGroupDef/ItemDef/ValueListDef/WhereClause/CodeList，元数据如何描述",
      "difficulty": 4, "prerequisites": ["K12", "K21"], "estimated_hours": 3, "level": "实战",
      "key_skills": ["解读 define.xml", "定位元素", "理解元数据层级"]
    },
    {
      "id": "K34", "name": "define.xml 元数据描述与生成", "category": "实践",
      "description": "用 SAS 代码（XML 库）或工具（Pinnacle 21 / 开源工具）从 spec 生成 define.xml 并手工校验",
      "difficulty": 4, "prerequisites": ["K33", "K15", "K25"], "estimated_hours": 4, "level": "实战",
      "key_skills": ["SAS 生成 xml", "工具生成", "手工修正元素"]
    },
    {
      "id": "K35", "name": "Pinnacle 21 验证与规则修复", "category": "工具",
      "description": "用 Pinnacle 21 校验 SDTM/ADaM/define.xml，解读违规规则并修复（CT/格式/必要性/关系）",
      "difficulty": 3, "prerequisites": ["K20", "K28", "K34"], "estimated_hours": 3, "level": "实战",
      "key_skills": ["运行 P21 校验", "解读违规报告", "逐条修复"]
    },
    {
      "id": "K36", "name": "提交包构成与 Reviewer's Guide", "category": "实践",
      "description": "监管提交包（SDRG/ADRG/数据集/define/程序/README）的构成与撰写，FDA/NMPA 提交要求差异",
      "difficulty": 4, "prerequisites": ["K35"], "estimated_hours": 3, "level": "实战",
      "key_skills": ["组装提交包", "写 SDRG/ADRG", "区分 FDA/NMPA 要求"]
    },
    {
      "id": "K37", "name": "端到端 Demo 项目实战", "category": "实践",
      "description": "拿一个 demo 研究（如 CDISC pilot sample），从 raw 数据一路跑到提交包：SDTM 全域→ADaM→TFL→define.xml→P21 验证→提交包。把前 6 阶段串起来，独立完成",
      "difficulty": 5, "prerequisites": ["K16", "K17", "K18", "K19", "K20", "K26", "K27", "K28", "K30", "K31", "K32", "K34", "K35", "K36"],
      "estimated_hours": 8, "level": "实战",
      "key_skills": ["端到端跑通", "自查合规", "产出可提交包"]
    }
  ],
  "learning_phases": [
    { "phase": "阶段1：SAS 编程基础", "goal": "独立用 SAS 读写/清洗/汇总/输出", "node_ids": ["K01","K02","K03","K04","K05","K06","K07"], "phase_hours": 21 },
    { "phase": "阶段2：临床试验与 CDISC 基础", "goal": "理解数据流与 CDISC 标准体系", "node_ids": ["K08","K09","K10"], "phase_hours": 5 },
    { "phase": "阶段3：SDTM 标准与实践", "goal": "能撰 spec 并按域构建合规 SDTM", "node_ids": ["K11","K12","K13","K14","K15","K16","K17","K18","K19","K20"], "phase_hours": 27.5 },
    { "phase": "阶段4：ADaM 标准与实践", "goal": "能基于 SDTM 构建分析就绪 ADaM", "node_ids": ["K21","K22","K23","K24","K25","K26","K27","K28"], "phase_hours": 23 },
    { "phase": "阶段5：TFLs", "goal": "根据 mock shell 生成合规 TFL", "node_ids": ["K29","K30","K31","K32"], "phase_hours": 9.5 },
    { "phase": "阶段6：define.xml", "goal": "生成描述 SDTM/ADaM 的 define.xml", "node_ids": ["K33","K34"], "phase_hours": 7 },
    { "phase": "阶段7：质量交付 + 端到端实战", "goal": "P21 验证 + 组装提交包 + 独立跑通 demo", "node_ids": ["K35","K36","K37"], "phase_hours": 14 }
  ]
}
```

---

## 五、依赖关系关键路径（v2）

学习的关键链路（去掉任何一环都会断）：

```
阶段1: K01→K02→K06 ─────────────────────────────┐
阶段3: K11→K12→K14→K15→K16(DM)→K17(AE)         │
                          │                      │
                  K16→K19(LB)─┐                  │
阶段4:        K21→K22→K23→K26(ADSL)→K27(ADAE)    │
                          │                      │
                  K23→K28(ADLB)                  │
阶段5:        K29→K30/31/32 ←─K28─────────────────┘
阶段6:        K33→K34
阶段7:        K35→K36→K37(端到端，依赖几乎所有实践节点)
```

**最长依赖路径**：K01→K02→K06→K16→K17→K21→K23→K26→K27→K29→K30→K37，约 12 个节点、不可压缩。

**v2 拆细后可并行的点**：
- 阶段 3：K17(AE)/K18(EX)/K19(LB)/K20(SUPP) 学完 K16 后可任意顺序练
- 阶段 4：K27(ADAE)/K28(ADLB) 学完 K26 后可并行
- 阶段 5：K30/K31/K32 三个 TFL 可并行做

**端到端节点 K37 的定位**：它是"整合检验"——前置依赖 14 个实践节点，必须等阶段 3-6 的实践都做完再开始。如果你发现 K37 跑不动，说明前面某个域构建没真掌握，这正是它的价值。

---

## 六、v2 自评

| 维度 | v1 | v2 | 说明 |
|------|----|----|------|
| 颗粒度 | 综合实战偏大 | 按域拆细，单点 2-4h | K16-K20、K26-K28 各域单独可练 |
| 覆盖度 | 完整 | 完整 + 端到端 | 新增 K37 串起全流程 |
| 实践强度 | 中 | 高 | 拆细后每个域都动手，加 K37 整合 |
| 总学时 | 97 | 107 | 拆细增加练习量 + 端到端 8h，合理 |
| 适合零基础 | 是 | 更是 | 阶段 1 不压缩，构建按域渐进 |

**v2 已落地你全部 3 条反馈**。如果这版拆分你认可，下一步我建议进入**模块 2：学习规划器**——基于这 37 个节点 + 你的可用时间/每日学习时长，生成一份具体的每日/每周学习计划。
