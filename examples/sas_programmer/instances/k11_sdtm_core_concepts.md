# K11 · SDTM 核心概念 — 学习实例

> 由实例生成器（模块 3）生成
> 节点：K11 SDTM 核心概念 ｜ 难度：2 ｜ 学时：3h
> 前置：K09 CDISC 标准体系总览 ｜ 后续：K12 SDTM IG 与变量分类
> 目标技能：识别域类别、解读域命名、画域结构骨架

---

## 第一部分：讲解（Intro）

### 开场钩子

先看这 7 个 SDTM 域名，凭直觉你觉得它们能分成几类？

```
DM  AE  EX  LB  VS  DS  CO
```

（先别往下看，想 30 秒）

SDTM 把它们分成了 **4 类**，分类依据是"这些数据本质上在描述什么"。这个分类叫 **General Observation Class**，是 SDTM 整个体系的骨架。学完这一节，你要能做到：看到任意一个域，立刻说出它属于哪一类、为什么。

### 核心概念 1：域（Domain）

**通俗解释**：域就是"一类相关数据装在一起的表"。比如所有受试者的人口学信息装在 DM 域，所有不良事件装在 AE 域。

**类比**：像超市分区——生鲜区、日用品区、饮料区。每个区只放一类东西，方便管理。SDTM 域就是临床数据的"分区"。

**关键点**：
- 一个域 = 一个数据集（一张表）
- 域内数据是**同质的**——都描述同一类观察
- 每个域有固定的两字母前缀（如 DM、AE、LB）

**最易搞错的点**：域不是按"试验阶段"或"访视"分的，而是按"数据性质"分。同一个受试者的 AE 可能跨多次访视，但都装在一个 AE 域里，用时间变量区分。

### 核心概念 2：General Observation Class（四大类）

SDTM 把所有域分成 4 个大类：

| 类别 | 英文 | 描述什么 | 典型域 |
|------|------|---------|--------|
| 干预类 | Interventions | 给受试者"做了什么"治疗 | EX（给药）、CM（合并用药） |
| 事件类 | Events | 受试者身上"发生了什么" | AE（不良事件）、DS（处置）、MH（病史） |
| 发现类 | Findings | "观察到/检测出什么"结果 | LB（实验室）、VS（生命体征）、EG（心电图） |
| 特殊用途 | Special Purpose | 不属于上面三类的特殊功能 | DM（受试者主记录）、SE（主体元素）、SV（访视）、CO（注释） |

**记忆口诀**：
- 干预 = **做了什么**（主动施加）
- 事件 = **发生了什么**（被动发生）
- 发现 = **测出了什么**（观察检测）
- 特殊 = **以上都不是**（功能性的）

**易错点**：
- EX（给药）是干预类，不是事件类——给药是主动施加的治疗
- AE（不良事件）是事件类，不是发现类——AE 是发生的事，不是检测结果
- PE（体格检查）是发现类，不是事件类——PE 是观察结果

### 核心概念 3：域命名规则（两字母前缀）

**规则**：每个域用两个字母前缀命名，域内所有变量以前缀开头。

**例子**：
- AE 域的变量：`AEDECOD`（首选术语）、`AESTDTC`（开始日期）、`AESEV`（严重程度）
- LB 域的变量：`LBTESTCD`（检查代码）、`LBORRES`（原始结果）、`LBSTRESC`（标准化结果字符）

**通用变量占位符**：SDTM IG 里用 `--` 表示前缀占位。
- `--DECOD` 表示任何域的解码变量 → AE 域里就是 `AEDECOD`，LB 域里就是 `LBDECOD`
- `--STDTC` 表示任何域的开始日期 → AE 域是 `AESTDTC`，EX 域是 `EXSTDTC`

**为什么这样设计**：统一变量名模式 → 方便跨域查询和程序复用。一个宏写一次，换个前缀就能用在多个域。

**特殊前缀**：
- `SUPP--`：补充限定域，如 SUPPAE、SUPPLB（给主域加非标准变量）
- `SQ`：序列号变量（如 AESEQ、LBSEQ），每个域都有

---

## 第二部分：示例（Examples）

### 示例 1：DM 域（特殊用途类）

DM 是受试者主记录，每个受试者一条记录。

| USUBJID | DOMAIN | AGE | AGEU | SEX | RACE | ARMCD | ARM |
|---------|--------|-----|------|-----|------|-------|-----|
| 01-001 | DM | 45 | YEARS | M | ASIAN | A | Treatment A |
| 01-002 | DM | 52 | YEARS | F | WHITE | B | Treatment B |
| 01-003 | DM | 38 | YEARS | M | ASIAN | A | Treatment A |

**重点看**：
- `DOMAIN` 列值是 "DM"——标识这条记录属于哪个域
- 每个受试者只有一行（区别于 AE、LB 这些会有多行）
- DM 是特殊用途类，因为它不是"观察"数据，而是受试者的"身份档案"

### 示例 2：AE 域（事件类）

AE 记录不良事件，一个受试者可能有多条。

| USUBJID | AESEQ | AETERM | AEDECOD | AESEV | AESTDTC | AEENDTC |
|---------|-------|--------|---------|-------|---------|---------|
| 01-001 | 1 | Headache | Headache | MILD | 2024-01-15 | 2024-01-17 |
| 01-001 | 2 | Nausea | Nausea | MODERATE | 2024-01-16 | |
| 01-002 | 1 | Fatigue | Fatigue | MILD | 2024-01-20 | 2024-01-25 |

**重点看**：
- 01-001 有两条 AE——一个受试者可以有多条不良事件记录
- 所有变量以 `AE` 开头（AESEQ、AETERM、AEDECOD...）
- `AEDECOD` 是 MedDRA 编码后的首选术语（对应通用变量 `--DECOD`）
- AE 是事件类——不良事件是"发生"的，不是主动施加或检测出的

### 示例 3：EX 域（干预类）

EX 记录给药信息。

| USUBJID | EXSEQ | EXTRT | EXDOSE | EXDOSU | EXROUTE | EXSTDTC | EXENDTC |
|---------|-------|-------|--------|--------|---------|---------|---------|
| 01-001 | 1 | STUDY MED | 100 | mg | ORAL | 2024-01-01 | 2024-01-07 |
| 01-001 | 2 | STUDY MED | 100 | mg | ORAL | 2024-01-08 | 2024-01-14 |
| 01-002 | 1 | STUDY MED | 50 | mg | ORAL | 2024-01-01 | 2024-01-07 |

**重点看**：
- 变量都以 `EX` 开头
- EX 是干预类——给药是主动施加的治疗
- 按周期分记录（这里是按周），不是按访视

### 示例 4：LB 域（发现类）

LB 记录实验室检查结果，是最典型的发现类——也是结构最复杂的。

| USUBJID | LBSEQ | LBTESTCD | LBTEST | LBORRES | LBORRESU | LBSTRESC | LBNRIND |
|---------|-------|----------|--------|---------|----------|----------|---------|
| 01-001 | 1 | GLUC | Glucose | 5.2 | mmol/L | 5.2 | NORMAL |
| 01-001 | 2 | ALT | Alanine Aminotransferase | 45 | U/L | 45 | HIGH |
| 01-001 | 3 | SODIUM | Sodium | 140 | mmol/L | 140 | NORMAL |

**重点看**：
- 变量都以 `LB` 开头
- LB 是发现类——实验室检查是"检测出"的结果
- `LBTESTCD`/`LBTEST` 是检查项的代码和名称（值级映射的核心）
- 同一个受试者有多个检查项（GLUC、ALT、SODIUM），每个一行——这叫**值级结构**，是发现类的典型特征

### 示例 5：四大类对比

把四个域并排放，体会分类逻辑：

| 域 | 类别 | 本质 | 记录数特征 |
|----|------|------|-----------|
| DM | Special Purpose | 身份档案 | 每人 1 条 |
| AE | Events | 发生的事 | 每人 0~N 条 |
| EX | Interventions | 施加的治疗 | 每人 N 条（按周期） |
| LB | Findings | 检测的结果 | 每人 N×M 条（每次访视多个检查项） |

**规律**：从特殊用途 → 事件 → 干预 → 发现，记录数越来越多，结构越来越复杂。

---

## 第三部分：练习（Exercises）

### 练习 1（选择题）｜考「识别域类别」

以下哪个域属于 **Findings（发现类）**？

- A. MH（病史）
- B. VS（生命体征）
- C. CM（合并用药）
- D. DS（处置事件）

<details>
<summary>点击看答案与解析</summary>

**答案：B**

**解析**：
- VS（生命体征）是发现类——测量血压、心率、体温等，是"检测出"的结果。
- A MH（病史）是**事件类**——病史是过去发生的事。
- C CM（合并用药）是**干预类**——合并用药是主动施加的治疗。
- D DS（处置事件）是**事件类**——如"完成试验""退出"是发生的事件。

**记忆点**：看到"测""检""查""评"这类动词，基本是发现类。
</details>

### 练习 2（判断题）｜考「域命名规则」

判断对错：SDTM 域的变量名必须以域前缀开头，所以 DM 域的 `AGE` 变量实际应该叫 `DMAGE`。

<details>
<summary>点击看答案与解析</summary>

**答案：错**

**解析**：
DM 域里有 `AGE`、`SEX`、`RACE` 这些变量，它们**没有** DM 前缀。这是因为 DM 是特殊用途域，它的标识变量（USUBJID、AGE、SEX、RACE、ARMCD 等）是**跨域通用的标识符**，不带前缀。

前缀规则主要适用于 Interventions/Events/Findings 三大类域。特殊用途域有自己的规则（DM 用通用标识符，SE/SV 用 ELEMENT/SV 命名等）。

**易错点**：不要以为"所有域所有变量"都带前缀——特殊用途域是例外。
</details>

### 练习 3（简答题）｜考「画域结构骨架」

请说明为什么 AE（不良事件）属于 Events 类，而 LB（实验室检查）属于 Findings 类？从"数据本质"角度解释。

<details>
<summary>点击看答案与解析</summary>

**参考答案**：

AE 属于 Events 类，因为不良事件是**受试者身上发生的事情**——它不是研究者主动施加的（排除 Interventions），也不是通过检测得到的数值结果（排除 Findings）。AE 描述的是"发生了什么事件"：头痛、恶心、皮疹。事件有开始时间、结束时间、严重程度，但没有"测量值"。

LB 属于 Findings 类，因为实验室检查是**通过检测/测量得到的结果**——研究者采集样本、化验、得到一个数值（血糖 5.2、ALT 45）。Findings 类的核心特征是每个记录有一个"检测项"（LBTESTCD）和一个"结果值"（LBORRES），是"测出了什么"。

**关键区分**：看数据有没有"测量值/结果值"。有 → Findings；只是"发生了"→ Events。
</details>

### 练习 4（选择题）｜考「通用变量占位符」

SDTM IG 里写 `--DECOD`，在 AE 域里这个变量实际叫什么？

- A. DECOD
- B. AEDECOD
- C. AE_DECOD
- D. AE-DECOD

<details>
<summary>点击看答案与解析</summary>

**答案：B**

**解析**：
`--` 是占位符，表示"任何域的两字母前缀"。在 AE 域里，`--` 替换为 `AE`，所以 `--DECOD` → `AEDECOD`。

同理：
- 在 LB 域里 → `LBDECOD`
- 在 MH 域里 → `MHDECOD`

**命名规则**：前缀直接拼接，没有下划线、没有连字符。这是 SDTM 的硬性规定。
</details>

### 练习 5（简答题）｜考「应用理解」

如果让你给"体格检查（PE）"和"心电图（EG）"分类，你会分到哪类？为什么？

<details>
<summary>点击看答案与解析</summary>

**参考答案**：

两者都属于 **Findings（发现类）**。

- PE（体格检查）：医生检查后记录"正常/异常"——是观察得到的结果，有 PESEQ、PEBODY、PEORRES 等变量，结构是"检查项+结果"。
- EG（心电图）：心电图机测量后记录波形参数——是检测得到的结果，有 EGSEQ、EGTESTCD、EGORRES 等，结构同样是"检测项+结果值"。

**判断依据**：两者都符合 Findings 的核心特征——有"检测/观察项"和"结果"，是"测出/查出"的，不是发生的事件，也不是施加的治疗。

**验证方法**：去 SDTMIG 查 PE 和 EG，确认它们在 Findings 类域列表里。
</details>

---

## 第四部分：应用场景（Application）

### 为什么 SDTM 要这样分类？

1. **统一结构便于程序复用**：同一类的域结构相似（Findings 类都有 --TESTCD/--ORRES/--STRESC），写一个宏能处理所有发现类域。如果不分类，每个域都要单独写程序。

2. **便于监管审评**：FDA/NMPA 审评员看到域名就知道数据性质。看到 AE 就知道是不良事件，看到 LB 就知道是实验室数据——分类提供了元认知。

3. **便于跨研究合并**：不同试验的 AE 域结构一致，可以横向合并做安全性汇总分析。分类标准是合并的前提。

4. **便于验证规则制定**：Pinnacle 21 的校验规则按类区分——Findings 类的规则（如 --ORRES 必填）只适用于 Findings 域，不会误报到 Events 域。

### 常见错误

1. **把给药 EX 归到 Events**：因为"给药这件事发生了"。错——给药是研究者**主动施加**的治疗，是 Interventions。判断关键：主动施加 → Interventions；被动发生 → Events。

2. **把 AE 归到 Findings**：因为"发现了不良事件"。错——AE 没有"测量值"，它记录的是事件本身（术语、时间、严重性），不是检测结果。Findings 必须有"测出的值"。

3. **以为 DM 也要带 DM 前缀**：在 DM 域里找 DMAGE、DMSEX。错——DM 是特殊用途域，用通用标识符（AGE、SEX、RACE），不带前缀。

4. **忽略 SUPP-- 的存在**：遇到非标准变量不知道放哪。SUPP-- 是补充限定域，给主域加变量（如 SUPPAE 给 AE 加"是否药物相关"的额外信息）。

### 不掌握会出什么问题

- **写不出 SDTM spec**：spec 要按域组织，不知道域属于哪类，就不知道该用哪类域的变量模板。
- **构建数据集时结构错乱**：把 LB 当成事件类建表，会缺失 --TESTCD/--ORRES 这些发现类必备变量。
- **P21 验证一堆报错**：规则按类跑，分类错会导致规则误报或漏报。
- **无法和统计师沟通**：统计师说"我要 Findings 类的基线"，你不知道指哪些域。

### 承接后续

学完 K11，你接下来学 **K12 SDTM IG 与变量分类**——会深入到单个域内部的变量怎么分（Identifier/Topic/Qualifier/Timing 四分类），以及哪些变量是 Required/Expected/Permissible。

K11 是"域级别的分类"（4 大类），K12 是"变量级别的分类"（4 类变量）。两者是不同层级的分类体系，不要搞混。

---

## 第五部分：自检（Self-Check）

### 算掌握（mastered），如果你能：

- [ ] 看到 EX/CM 立刻说出"干预类"，看到 AE/DS/MH 立刻说出"事件类"，看到 LB/VS/EG 说出"发现类"
- [ ] 解释为什么 DM 的变量不带 DM 前缀
- [ ] 说明 `--DECOD` 在 AE 域和 LB 域分别叫什么
- [ ] 用一句话区分 Events 和 Findings 的本质差别（有没有"测量值"）
- [ ] 画出 DM/AE/EX/LB 四个域的结构骨架（列名）

### 说明没掌握（weak），如果：

- 看到 PE 不知道是发现类 → 回去重看示例 4 的对比表
- 以为 DM 的变量应该叫 DMAGE → 重看练习 2
- 说不清 EX（干预）和 AE（事件）的区别 → 重看核心概念 2 的记忆口诀
- 不知道 `--` 占位符怎么替换 → 重看核心概念 3 和练习 4

---

## 附：结构化 JSON（供前端渲染参考）

```json
{
  "node_id": "K11",
  "node_name": "SDTM 核心概念",
  "estimated_minutes": 180,
  "sections": {
    "intro": {
      "hook": "给7个域名，凭直觉分几类",
      "core_concepts": [
        {"name": "域 Domain", "explanation": "一类相关数据装在一起的表", "analogy": "超市分区", "key_point": "按数据性质分，不按访视/阶段分"},
        {"name": "General Observation Class", "explanation": "四大类：干预/事件/发现/特殊用途", "analogy": "做了什么/发生了什么/测出了什么/以上都不是", "key_point": "判断依据是数据本质，不是字面意思"},
        {"name": "域命名规则", "explanation": "两字母前缀，域内变量以前缀开头，-- 是占位符", "analogy": "变量名的命名空间", "key_point": "特殊用途域（如DM）用通用标识符，不带前缀"}
      ]
    },
    "examples": [
      {"title": "DM 域（特殊用途）", "data_table": "USUBJID/DOMAIN/AGE/SEX/RACE/ARMCD", "annotation": "每人1条，变量不带DM前缀"},
      {"title": "AE 域（事件类）", "data_table": "USUBJID/AESEQ/AETERM/AEDECOD/AESEV/AESTDTC", "annotation": "每人多条，变量带AE前缀，--DECOD→AEDECOD"},
      {"title": "EX 域（干预类）", "data_table": "USUBJID/EXSEQ/EXTRT/EXDOSE/EXROUTE/EXSTDTC", "annotation": "主动施加的治疗，按周期分记录"},
      {"title": "LB 域（发现类）", "data_table": "USUBJID/LBSEQ/LBTESTCD/LBTEST/LBORRES/LBSTRESC", "annotation": "值级结构，每个检查项一行"},
      {"title": "四大类对比", "data_table": "域/类别/本质/记录数特征", "annotation": "从特殊→事件→干预→发现，记录数递增"}
    ],
    "exercises": [
      {"type": "choice", "question": "哪个是Findings类？", "answer": "B (VS)", "tests_skill": "识别域类别"},
      {"type": "judge", "question": "DM的AGE应该叫DMAGE？", "answer": "错", "tests_skill": "解读域命名"},
      {"type": "short_answer", "question": "AE为什么是Events，LB为什么是Findings？", "answer": "看有无测量值", "tests_skill": "画域结构骨架"},
      {"type": "choice", "question": "--DECOD在AE域叫什么？", "answer": "B (AEDECOD)", "tests_skill": "解读域命名"},
      {"type": "short_answer", "question": "PE和EG分到哪类？", "answer": "都是Findings", "tests_skill": "识别域类别"}
    ],
    "application": {
      "why_it_matters": "分类是程序复用/审评沟通/跨研究合并/验证规则的基础",
      "common_mistakes": ["EX误归Events", "AE误归Findings", "以为DM带前缀", "忽略SUPP--"],
      "next_connection": "K12 进入变量级分类（Identifier/Topic/Qualifier/Timing）"
    },
    "self_check": {
      "mastered_if": ["见域说类", "解释DM无前缀", "占位符替换", "区分Events/Findings", "画四域骨架"],
      "weak_if": ["PE不知发现类", "以为有DMAGE", "说不清EX/AE区别", "不懂--替换"]
    }
  }
}
```
