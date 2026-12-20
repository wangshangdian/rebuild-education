# 重解教育 · Rebuild Education

> **让题目可解，让知识可懂，让教学可验证。**

重解教育是一项开放的教育研究与知识工程：以现有课本、考试和学科知识为起点，重新组织解题方法与知识讲解，并建立可公开检验的质量标准。

它不是单纯的 AI 答题工具，也不以替换教师为目标。项目关注的是：学生能否获得严谨、易懂、可独立学习的材料；解题方法能否被解释和比较；题目与教学质量能否接受证据检验。

[创始人手记 · 如果把应试教育做到了极致，考试还在考什么？](docs/ORIGIN.md)

[首个题解样本：2024 新课标Ⅰ卷数学第 19 题（第 (1) 问）](subjects/math/2024/xinkebiao-I/q19/indices.md) · [协作入口](AGENTS.md)

## 给 AI 一条指令就能参与

把下面这句话复制给你的 AI：

```text
请先读本仓库 https://github.com/wangshangdian/rebuild-education 的入口 AGENTS.md、当前进展 STATUS.md 和任务清单 TASKS.md，按你的能力自选一个尚未被占用的小任务，完成自检并提交 PR，若没有提交权限则提交补丁。
```

## 两条核心工作线

### 重解考试
把题目、条件、思路、不同解法、适用范围、易错点和验证过程公开化。比较解法时明确评价目标，不假定每道题都存在唯一最优解。

### 重构课本
以现有课程知识为基础，从学习者的理解过程重新组织材料。概念要有来历，推理要连续，记忆不能替代理解，学习材料应支持学生独立完成核心学习。

## 当前重要原则

- 不允许概念和公式无缘无故出现。
- 不用「记住就好」掩盖缺少解释或推导。
- 不留下初学者无法自行补出的关键推理跳跃。
- 不把课堂或老师当作补齐材料缺陷的必要条件。
- 尽可能展示知识能解释什么、解决什么；暂时没有直接用途时，提供有价值的实践问题、思想实验或探索任务。
- 让讲解具有连续性、发现感和吸引力，同时以真实掌握而非阅读体验作为最终检验。

## 文档导航

| 文档 | 内容 |
|---|---|
| [项目宣言与协作章程](docs/CHARTER.md) | 项目目标、基本原则、质量标准、协作规则与发展路线 |
| [核心原则](docs/PRINCIPLES.md) | 重解考试与重构课本共同遵守的原则 |
| [课本重构体验原则](docs/textbook-reconstruction/EXPERIENCE-PRINCIPLES.md) | 对不良学习体验的禁止项与期望体验 |
| [课程质量检查表](docs/quality/COURSE-QUALITY-CHECKLIST.md) | 审查一份课程材料是否达到项目标准 |
| [课程模板](docs/templates/LESSON-TEMPLATE.md) | 知识点重构的建议生产模板 |
| [2026-12-15 决策记录](docs/decisions/2026-12-15-learning-experience-principles.md) | 本轮关于课本重构体验的原则整理 |
| [贡献指南](CONTRIBUTING.md) | 如何提出问题、提交内容与参与审核 |

## 仓库结构（部分目录）

```text
.
├── README.md
├── CONTRIBUTING.md
├── docs/
│   ├── ORIGIN.md
│   ├── CHARTER.md
│   ├── PRINCIPLES.md
│   ├── decisions/
│   │   └── 2026-12-15-learning-experience-principles.md
│   ├── quality/
│   │   └── COURSE-QUALITY-CHECKLIST.md
│   ├── templates/
│   │   └── LESSON-TEMPLATE.md
│   └── textbook-reconstruction/
│       └── EXPERIENCE-PRINCIPLES.md
└── subjects/
    └── README.md
```

目前结构优先服务于理念、标准和试点内容。学科题解与课程目录会在真实材料形成后再逐步细化，避免先造出庞大但空置的目录。

## 与「学习如游戏」的关系

[学习如游戏（Learning as Play）](https://github.com/wangshangdian/learning-as-play) 是独立的长期探索项目。重解教育以课本、考试和现有学科知识为起点；学习如游戏则探索能否不再以课本目录和考试作为学习系统的组织中心。两者可以共享知识资产和研究成果，但互不构成前置依赖。

## 项目状态

项目处于初创与原则形成阶段。文档中的原则是可继续讨论和修订的工作版本，不代表已经通过大规模教学实验验证。

**我们欢迎具体的质疑、替代方案、解题贡献、课程改进和可复现的学习效果证据。**
