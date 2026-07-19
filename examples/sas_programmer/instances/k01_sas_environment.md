# K01 · SAS 环境与程序结构 — 学习实例

> 由实例生成器（模块 3）生成
> 节点：K01 SAS 环境与程序结构 ｜ 难度：1 ｜ 学时：2h
> 前置：无（这是第一个节点）｜ 后续：K02 DATA 步与数据处理
> 目标技能：运行 SAS 程序、理解 libref、查看数据集属性

**这是你学习 SAS Programmer 的第一课。** 在开始内容前，先搞定环境——没有 SAS 跑不了代码，光看是学不会的。

---

## 第 0 步：装 SAS（约 30 分钟，必做）

### 推荐：SAS OnDemand for Academics（免费云端版）

理由：免费、不用装本地软件、浏览器打开就能用、版本是 SAS Viya（最新）。

**注册步骤**：
1. 打开 https://www.sas.com/en_us/software/on-demand-for-academics.html
2. 点 "Get Free Access" → 选 "SAS OnDemand for Academics"
3. 用邮箱注册（学术邮箱优先，普通邮箱也行）
4. 注册后登录 https://welcome.oda.sas.com
5. 点 "SAS Studio" → 浏览器打开 SAS Studio 界面

**界面认识**：
- 左侧：导航区（逻辑库、文件、文件夹）
- 中间：代码编辑器（写代码的地方）
- 右侧：结果区（运行结果、日志）
- 上方工具栏：运行按钮（小人图标）

**验证装好了**：在代码编辑器输入下面这行，点运行：

```sas
proc print data=sashelp.class;
run;
```

如果右侧结果区出现一张表（Name/Sex/Age/Height/Weight），说明环境 OK，可以开始学了。

### 备选方案（如果 OnDemand 注册有问题）

- **SAS University Edition**：已停更但仍可下载老版本，本地虚拟机跑
- **公司 SAS 环境**：如果你公司有 SAS，直接用公司的
- **SAS Viya 试用**：https://www.sas.com 申请试用

> 装好了再往下看。装不上的话告诉我报错信息，我帮你排查。

---

## 第一部分：讲解（Intro）

### 开场：SAS 程序长什么样？

先看一段最简单的 SAS 程序，有个直觉：

```sas
* 第一步：用 DATA 步造一张表;
data myclass;
    set sashelp.class;
    if age >= 13;
run;

* 第二步：用 PROC 步打印这张表;
proc print data=myclass;
run;
```

这段程序干了两件事：
1. **DATA 步**（`data ... run;`）：从系统自带的 `sashelp.class` 表里取出年龄≥13的人，存成新表 `myclass`
2. **PROC 步**（`proc ... run;`）：把 `myclass` 打印出来

**关键直觉**：SAS 程序就两类砖块——**DATA 步造数据，PROC 步用数据**。整个 SAS 编程就是用这两种砖块搭房子。

### 核心概念 1：程序结构（DATA 步 + PROC 步）

| 砖块 | 关键字 | 作用 | 类比 |
|------|--------|------|------|
| DATA 步 | `data` | 创建/修改数据集 | 后厨备料（切菜、装盘） |
| PROC 步 | `proc` | 分析/打印/汇总数据 | 上菜/摆盘（把料做成菜） |

**语法规则**（新手必记）：
1. 每条语句以**分号 `;`** 结尾——忘了分号是新手第一大坑
2. **不区分大小写**——`Data`、`DATA`、`data` 等价
3. `run;` 表示一个步骤结束
4. 注释两种写法：`* 注释;` 或 `/* 注释 */`

**最易搞错的点**：分号。SAS 不会提示"你忘了分号"，它会把下一行也算进来，然后报莫名其妙的错。**报错先查分号**。

### 核心概念 2：逻辑库（Library / libref）

**通俗解释**：逻辑库是给文件夹起的"别名"，方便在代码里引用。

**类比**：像给文件夹建快捷方式。文件夹路径 `C:\mydata\project1` 太长，给它起个名 `myproj`，以后代码里写 `myproj.data1` 就等于 `C:\mydata\project1\data1`。

**三个要点**：
1. **定义逻辑库**用 `libname` 语句：
   ```sas
   libname myproj "C:\mydata\project1";
   ```
2. **引用数据集**用 `逻辑库.数据集名` 格式：
   ```sas
   data myproj.newdata;  * 存到 myproj 逻辑库;
   ```
3. **临时库 vs 永久库**：
   - `work` 是临时库——存在这里的表关掉 SAS 就没了
   - 自己定义的库是永久库——重启 SAS 还在

**默认的 work 库**：直接写 `data mydata;` 不带前缀，默认存到 work，临时表。

**系统自带库**：`sashelp` 是系统自带的样例数据库，里面有 class/cars/heart 等表，学习时拿来练手。

### 核心概念 3：数据集（Dataset）

**数据集 = 一张表**，由两部分组成：

| 概念 | 说明 | 类比 |
|------|------|------|
| 观测（Observation） | 一行数据 | Excel 的一行 |
| 变量（Variable） | 一列字段 | Excel 的一列 |

**变量属性**（4 个，PROC CONTENTS 能看）：
1. **名称**：字母开头，≤32 字符
2. **类型**：字符型（Character）或数值型（Numeric）——只有这两种，没有日期型（日期是数值型的一种）
3. **长度**：存储字节数，字符默认 8，数值默认 8
4. **格式**：显示样式，如 `date9.` 显示成 `01JAN2024`

**易错点**：
- SAS **没有日期型变量**——日期是"从 1960-01-01 算起的天数"（数值型）。1960-01-02 = 1，1960-01-01 = 0，1959-12-31 = -1。
- 字符型变量区分大小写——`"M"` 和 `"m"` 是不同的值。

---

## 第二部分：示例（Examples）

### 示例 1：你的第一个 SAS 程序

把下面代码贴到 SAS Studio，点运行：

```sas
* 1. 用 DATA 步创建一张表;
data work.myfirst;
    input name $ age height;
    datalines;
Alice 25 165
Bob 30 178
Carol 28 170
;
run;

* 2. 用 PROC 步打印这张表;
proc print data=work.myfirst;
run;

* 3. 用 PROC 步算平均年龄;
proc means data=work.myfirst mean;
    var age;
run;
```

**重点看**：
- `input name $ age height;`——`$` 表示 name 是字符型，age/height 默认数值型
- `datalines;` 后面跟数据，分号结束
- 三个步骤：DATA 步造表 → PROC PRINT 打印 → PROC MEANS 算均值
- 结果区会出现两张表：一张是打印结果，一张是均值结果

### 示例 2：查看数据集属性（PROC CONTENTS）

```sas
* 查看 sashelp.class 的属性;
proc contents data=sashelp.class;
run;
```

**结果解读**（重点看这几栏）：
- **Data Set Name**：数据集名
- **Observations**：观测数（行数）——class 是 19
- **Variables**：变量数（列数）——class 是 5
- **Alphabetic List of Variables and Attributes**：每个变量的 Type（Num/Char）、Length、Format

**为什么要看 CONTENTS**：拿到一张陌生数据集，第一步永远是 `PROC CONTENTS`——先搞清楚有哪些变量、什么类型，再决定怎么处理。这是 SAS Programmer 的基本功。

### 示例 3：逻辑库操作

```sas
* 1. 定义一个永久库（注意路径要存在）;
* OnDemand 用 Linux 路径，本地 SAS 用 Windows 路径;
libname mylib "/home/用户名/mydata";

* 2. 把表存到永久库;
data mylib.savedata;
    set sashelp.class;
run;

* 3. 引用永久库的表;
proc print data=mylib.savedata(obs=5);
run;

* 4. 查看所有逻辑库;
libname _all_ list;
```

**重点看**：
- `libname` 定义后，`mylib.savedata` 就是一张表
- `obs=5` 是数据集选项，只打印前 5 行
- `libname _all_ list;` 列出当前所有逻辑库

> 注意：OnDemand 是 Linux 环境，路径用 `/home/用户名/...`。本地 Windows SAS 用 `C:\...`。这个差异新手容易踩坑。

---

## 第三部分：练习（Exercises）

> 请先自己做完再看答案。SAS 必须动手才能学会——光看答案等于没学。

### 练习 1（操作题）｜考「运行 SAS 程序」

写一段 SAS 程序：
1. 用 DATA 步创建一张表 `work.friends`，包含 3 个朋友的信息（姓名、年龄、城市）
2. 用 PROC PRINT 打印这张表
3. 用 PROC MEANS 算平均年龄

<details>
<summary>点击看参考答案</summary>

```sas
data work.friends;
    input name $ age city $;
    datalines;
Tom 28 Beijing
Jerry 30 Shanghai
Lucy 26 Guangzhou
;
run;

proc print data=work.friends;
run;

proc means data=work.friends mean;
    var age;
run;
```

**检查点**：
- `name $` 和 `city $` 的 `$` 不能漏——不加会变成数值型，"Tom" 就读不进去
- `datalines;` 后面直接跟数据，最后单独一行分号 `;` 结束
- PROC MEANS 的 `var age;` 指定算哪个变量

**常见错误**：忘了 `$` → 日志报错"Invalid data for name"；忘了分号 → 报莫名其妙的语法错。
</details>

### 练习 2（选择题）｜考「理解程序结构」

以下哪段是**合法的 SAS 程序结构**？

- A. 只有 DATA 步，没有 PROC 步
- B. 只有 PROC 步，没有 DATA 步
- C. DATA 步和 PROC 步交替
- D. 以上都合法

<details>
<summary>点击看答案与解析</summary>

**答案：D**

**解析**：
- A 合法：你可以只用 DATA 步造表，不打印不分析。比如 `data a; set b; run;` 就是合法程序。
- B 合法：你可以只用 PROC 步处理已有数据。比如 `proc print data=sashelp.class; run;` 没有DATA步也完全OK。
- C 合法：实际工作中 DATA 步和 PROC 步通常交替出现——造表、打印、再造表、再分析。
- D 正确：SAS 程序没有强制"必须两类都有"，按需使用。

**记忆点**：DATA 步和 PROC 步是独立砖块，要几个、怎么排都行。
</details>

### 练习 3（判断题）｜考「理解 libref」

判断对错：`data work.test;` 创建的表在关闭 SAS 后会丢失，而 `data mylib.test;`（mylib 是永久库）创建的表重启 SAS 后还在。

<details>
<summary>点击看答案与解析</summary>

**答案：对**

**解析**：
- `work` 是 SAS 内置的**临时库**，存在这里的表会在 SAS 会话结束时清除。
- `mylib` 是你用 `libname` 定义的**永久库**，指向真实文件夹，表会以文件形式（`.sas7bdat`）存在硬盘上，重启 SAS 后用 `libname` 重新定义就能访问。

**实际工作中的意义**：
- 调试时用 `work`（临时表）——跑完就丢，不占空间
- 最终产出用永久库——要保存、要复用、要提交

**记忆点**：`work` = 内存，`libname` 定义的库 = 硬盘。
</details>

### 练习 4（操作题）｜考「查看数据集属性」

用 `PROC CONTENTS` 查看 `sashelp.cars` 数据集，回答：
1. 这个数据集有多少个变量？
2. 变量 `MSRP` 的类型是什么（Num 还是 Char）？
3. 变量 `Make` 的长度是多少？

<details>
<summary>点击看答案</summary>

```sas
proc contents data=sashelp.cars;
run;
```

**答案**：
1. **15 个变量**（Variables: 15）
2. `MSRP` 是 **Num（数值型）**——价格用数字存
3. `Make` 长度是 **8**——字符型默认长度

**检查点**：
- 你能在 CONTENTS 输出的 "Alphabetic List of Variables and Attributes" 表里找到这三个信息
- Type 列：Num = 数值型，Char = 字符型
- Length 列：字节数

**为什么练这个**：以后拿到客户的 raw 数据，第一步永远是 CONTENTS——你要先知道每个变量什么类型、多长，才能决定怎么处理。这是 SAS Programmer 每天都做的事。
</details>

### 练习 5（简答题）｜考「综合理解」

SAS 里日期 `01JAN2024` 存成数值 `23376`。请解释这个数字是怎么来的，以及为什么 SAS 要这样存日期。

<details>
<summary>点击看答案与解析</summary>

**参考答案**：

`23376` 是 `01JAN2024` 距离 **1960-01-01** 的天数。

- SAS 的日期纪元是 **1960-01-01 = 0**
- 1960-01-02 = 1
- 1960-01-03 = 2
- ...
- 2024-01-01 = 23376（从 1960-01-01 到 2024-01-01 共 23376 天）

所以 SAS 里**日期本质是数值型**——存的是"距离 1960-01-01 的天数"。

**为什么这样存**：
1. 用数值存日期才能做**日期运算**——`enddate - startdate` 直接得到间隔天数
2. 用数值存才能用 `PROC MEANS` 算平均日期、用 `PROC FREQ` 做日期频数
3. 统一成数值后，日期排序、比较都和普通数字一样

**显示问题**：数值 `23376` 看起来不像日期，所以 SAS 用**格式**来显示。给变量加 `format date9.`，显示就变成 `01JAN2024`。底层是数字，显示是格式，这是 SAS 的核心设计。

**易错点**：新手看到 `23376` 以为数据错了，其实没错——是没加格式。后面 K02 会学到怎么处理。
</details>

---

## 第四部分：应用场景（Application）

### 为什么从环境+程序结构开始学？

1. **没有环境跑不了代码**——SAS 是必须动手的语言，光看书学不会。第一道坎就是装 SAS，跨过去后面顺。
2. **程序结构是所有后续内容的地基**——DATA 步和 PROC 步贯穿整个 SAS 编程。后面学的 SDTM/ADaM 构建，本质都是 DATA+PROC 的组合。
3. **逻辑库是组织数据的方式**——SAS Programmer 的项目都按逻辑库组织：raw 库放原始数据，sdtm 库放 SDTM 数据集，adam 库放 ADaM。不懂 libname 后面没法管理项目。
4. **PROC CONTENTS 是诊断工具**——每个 SAS Programmer 每天都要看几十次 CONTENTS。这是拿到陌生数据的第一反应。

### 常见错误

1. **忘分号**：新手第一大坑。SAS 不报"缺分号"，而是把下一行拼进来报莫名其妙的错。**报错第一步：检查分号**。
2. **忘 `$`**：字符变量在 `input` 时忘了加 `$`，数据读不进去。
3. **路径用错**：OnDemand 是 Linux 路径（`/home/...`），本地 Windows 是 `C:\...`，混用会报错。
4. **以为有日期型**：SAS 只有字符和数值两种类型，日期是数值。新手会问"怎么声明日期变量"——答案是"用数值型 + 日期格式"。
5. **直接处理陌生数据**：拿到表不看 CONTENTS 就开始写代码，结果变量类型不对、变量名拼错。**永远先 CONTENTS**。

### 不掌握会出什么问题

- 装不上 SAS → 后面所有内容都学不了，先解决环境
- 不懂 DATA/PROC 区分 → 后面写 SDTM 代码时分不清哪步造数据哪步出结果
- 不懂 libname → 无法组织项目文件，数据散乱
- 不懂 CONTENTS → 拿到客户数据两眼一抹黑，不知道有什么变量

### 承接后续

学完 K01，你接下来学 **K02 DATA 步与数据处理**——会深入 DATA 步，学 set/merge/keep/drop/where/if-then/retain/array 等。

K01 是"认识 SAS"，K02 是"用 DATA 步干活"。SAS Programmer 80% 的代码都是 DATA 步，K02 是重中之重。

---

## 第五部分：自检（Self-Check）

### 算掌握（mastered），如果你能：

- [ ] SAS Studio 能打开，能运行代码，能看到结果
- [ ] 解释 DATA 步和 PROC 步的区别（造数据 vs 用数据）
- [ ] 说明 `work` 库和自己 `libname` 定义的库有什么区别
- [ ] 用 `PROC CONTENTS` 查看一个数据集，找到变量类型和长度
- [ ] 解释为什么 SAS 日期 `01JAN2024` 存成 `23376`
- [ ] 独立写出"造表+打印+算均值"的三步程序

### 说明没掌握（weak），如果：

- SAS 装不上 / 打不开 → 先解决环境，告诉我报错
- 分不清 DATA 步和 PROC 步 → 重看示例 1，注意 `data` 和 `proc` 关键字
- 不知道 `work` 是什么 → 重看核心概念 2
- PROC CONTENTS 输出看不懂 → 重看示例 2 的结果解读
- 以为 SAS 有日期型 → 重看练习 5

---

## 今天的学习流程（2 小时安排）

| 时间 | 任务 |
|------|------|
| 0:00-0:30 | 装 SAS OnDemand，注册登录，跑通第一个 `proc print` |
| 0:30-1:00 | 读「讲解」部分，理解 DATA/PROC/libref/数据集 |
| 1:00-1:30 | 跑「示例 1/2/3」的代码，改改参数看变化 |
| 1:30-1:50 | 做「练习 1/4」（动手题），对答案 |
| 1:50-2:00 | 做「练习 2/3/5」（理解题），自检 |

**学完告诉我**：
1. SAS 装好了吗？有没有报错？
2. 5 道练习做对几道？
3. 哪个概念还没懂？

我会根据你的反馈，要么帮你答疑，要么直接生成 K02 的实例让你继续学。
