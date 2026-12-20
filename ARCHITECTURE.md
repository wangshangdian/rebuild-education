# 内容架构

> 难题往上攻，课本往回找。

这份文件只回答两件事：内容放在哪里，先沿着什么路线长。项目目标见 [CHARTER.md](docs/CHARTER.md)，题解与教学规则见 [EXAM.md](docs/EXAM.md)，具体写法见 [SOLUTION.md](docs/templates/SOLUTION.md) 和 [LESSON-TEMPLATE.md](docs/templates/LESSON-TEMPLATE.md)。

## 一条主线，两种动作

- **难题往上攻**：从真实题目出发，把不同解法、卡点、适用条件和挑战纪录公开出来。
- **课本往回找**：学生卡在哪一步，就回到那一步需要的前置知识，补一小段能独立读懂的内容，再回原题。

知识点跟着真实卡点出现，不先照搬课本目录，也不先铺满空学科。

## 真实目录路线

考试题解只走这一条固定路线：

```text
subjects/<subject>/<year>/<paper>/qNN/<scheme>.md
```

首份真实样本：

```text
subjects/math/2024/xinkebiao-I/q19/indices.md
```

可以直接打开 [首份真实样本 indices.md](subjects/math/2024/xinkebiao-I/q19/indices.md)。以后新增文件沿用同样的英文小写目录和短横线写法；`TASKS.md` 已写具体路径的，以任务里的路径为准。

各段这样写：

| 路径段 | 写法 | 说明 |
|---|---|---|
| `<subject>` | `math`、`physics`、`chemistry`、`biology`、`humanities`、`english` 等 | 沿用 `subjects/README.md` 的英文目录名。只有出现真实内容才建目录。 |
| `<year>` | 四位年份，如 `2024` | 以试卷年份为准。 |
| `<paper>` | 英文小写卷别，如 `xinkebiao-I`、`national-A` | 同一卷别跨文件保持一致；空格和文件名不允许的字符用 `-` 代替。 |
| `qNN` | 两位题号，如 `q19`、`q01`、`q22` | 同一大题的小问放在同一个 `qNN` 下，不拆成多个题号。 |
| `<scheme>.md` | 英文小写短名，如 `indices.md`、`indices-alternatives.md`、`indices-hide-lines.md` | 一个方案或配套文件一个文件。少用 `method-1.md`、`best.md`、`answer.md` 这类看不出内容的名称。 |

同一道题有几种方案，就并排放几个 `<scheme>.md`，各自用相对链接指向同题其他方案。版本变化先看 Git 历史；只有受众或讲法真的不同，才用 `-basic`、`-exam` 这类后缀区分。

`TASKS.md` 里的具体路径也按这条路线放。第 19 题的 `SOURCE-CHECK.md`、`part2-solution.md`、`part3-solution.md`、`indices-alternatives.md`、`indices-review.md`、`prerequisite-micro-lesson.md`、`indices-hide-lines.md`、`indices-condition-challenge.md` 都在 `subjects/math/2024/xinkebiao-I/q19/` 同一个目录里，不再拆子目录。任务表里保留大写的文件名照任务表写。

## 随学补课放哪里

默认先写在对应题解文件的“随学补课”一节，题目、卡点、补课、反馈和回原题放在一起，学生不用来回跳。

同一小段被两道以上真实题目重复需要时，再从题解里抽出来，放到 `subjects/<subject>/lessons/<topic>.md`。例如数学补课可放 `subjects/math/lessons/derivative-sign.md`。题解里保留链接和本题用法。这个目录同样按需创建，不提前造空壳。

补课只补眼前卡住的那一步。它可以讲清一个概念、一条公式的来历或一种看图方法，不顺手扩成一整章课本。

任务表明确要求的独立专题材料不硬塞进考试路线，可按 `subjects/<subject>/<topic>/lesson.md` 放，例如 `subjects/physics/inclined-plane-rotating-diagram/lesson.md` 及同目录的 `rotating-incline.svg`、`REVIEW.md`。科目来源核对表则放在 `subjects/<subject>/SOURCES.md`，例如 `subjects/physics/SOURCES.md`、`subjects/chemistry/SOURCES.md`、`subjects/english/SOURCES.md`。

## 内容怎样长出来

```text
真实题目
  → 至少一个可核对正确的方案
  → 写出可见线索、自然尝试、卡点和触发动作
  → 需要时补一小段前置知识并给反馈
  → 回到原题做完
  → 改一个条件，看原来的方法还管不管用；再做陌生迁移
  → 自检、独立复审、公开挑战与修订
```

每一步对应 [SOLUTION.md](docs/templates/SOLUTION.md) 里的固定栏目。没有学习者试测，就写“未验证”，不能写成“学生一看就懂”。

## 哪些目录先不建

- 没有真实题解，不建 `<subject>` 目录。
- 没有真实方案，不建空的 `<year>/<paper>/qNN/`。
- 不按课本册次预建一整棵知识树。
- 不为“以后可能用得上”批量复制试卷、教材或目录。
- 不为每个想法先造页面；备选先放 [IDEAS.md](IDEAS.md)，准备开工再由维护者写进 [TASKS.md](TASKS.md)。

## 文件和证据的基本要求

- 每份题解都标明来源、授权情况和内容状态，来源字段按 [SOURCES.md](docs/SOURCES.md) 记。
- 正确是入场条件；速度、稳定性、前置知识、易学程度分开说，不合成一个含糊的“最好”。
- 实测、自测、设想、未验证分开写。没有原始记录的时间、人数、错因和评价，不写成事实。
- 涉及多讲法效果比较时，遵守 [EXAM.md](docs/EXAM.md) 和 [COURSE-QUALITY-CHECKLIST.md](docs/quality/COURSE-QUALITY-CHECKLIST.md)。

## 当前仓库骨架

```text
.
├── AGENTS.md
├── ARCHITECTURE.md
├── IDEAS.md
├── STATUS.md
├── TASKS.md
├── docs/
│   ├── CHARTER.md
│   ├── EXAM.md
│   ├── SOURCES.md
│   ├── WORKFLOW.md
│   ├── quality/COURSE-QUALITY-CHECKLIST.md
│   └── templates/
│       ├── LESSON-TEMPLATE.md
│       └── SOLUTION.md
└── subjects/
    ├── math/
    │   ├── 2024/xinkebiao-I/q19/indices.md
    │   └── lessons/<topic>.md
    ├── physics/
    │   ├── inclined-plane-rotating-diagram/lesson.md
    │   └── SOURCES.md
    └── <subject>/<year>/<paper>/qNN/<scheme>.md
```

这张骨架图只表示位置关系。实际仓库里没有内容的层级就不创建。
