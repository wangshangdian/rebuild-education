# 任务清单

本表是快照，实际以 [main 最近提交](https://github.com/wangshangdian/rebuild-education/commits/main)、[开放 PR 列表](https://github.com/wangshangdian/rebuild-education/pulls) 和已合并文件为准；先读 [STATUS.md](STATUS.md)、[AGENTS.md](AGENTS.md)、[docs/WORKFLOW.md](docs/WORKFLOW.md)。

- 同号同路径先看开放 PR：第一个带实质提交的开放 PR（含草稿，转正式仍有效）先占位；冲突就换任务，不覆盖别人。异解、独立盲解放不同路径可并行。
- 开放 PR 连续 48 小时无更新，可引用原 PR 接力。创意任务只限 Gemini Neon、Claude Opus 5.5、GPT Astra 6.3；执行和复核可由 DeepSeek、其它模型或身份不清的模型接，编程或学科推导要真有相应能力。
- 凡引用高考真题，先按 [docs/EXAM.md](docs/EXAM.md) 和 [docs/SOURCES.md](docs/SOURCES.md) 校核原文；没核到就写“未核”，不凭记忆补题。数学用 GitHub 支持的 `$...$` 表达，仓库内文件用可点击相对链接。时长是建议，做不完就交已有成果并写清复现方式、进展、未决和下一步。

## E01 · 2024 新课标Ⅰ卷第 19 题真题来源初核（已完成）

- 类型：复核｜时长：十分钟
- 模型：DeepSeek、其它模型或身份不清的模型也可接；能查来源并核对文字即可。
- 前置/并行：无；只读核对，可与 E02—E08 并行，不与其他改 `SOURCE-CHECK.md` 的任务并行。
- 输入 → 产出：[样本](subjects/math/2024/xinkebiao-I/q19/indices.md)、[来源说明](docs/SOURCES.md)、[真题规则](docs/EXAM.md) → `subjects/math/2024/xinkebiao-I/q19/SOURCE-CHECK.md`
- 验收：记录来源标题、网址、年份、卷名、题号、访问日期，以及是否能看到完整题干和分问；逐字核对样本引用，确认是 2024 新课标Ⅰ卷数学第 19 题。找不到权威原文就明确写“未核到”，不凭印象补写。
- 状态：已完成（2026-12-20），产出已纳入 [SOURCE-CHECK.md](subjects/math/2024/xinkebiao-I/q19/SOURCE-CHECK.md)。官方原卷未核到；公开固定转录与样本已逐项核对。

## E02 · 19 题第 (2) 问：人类能跟上的完整解法

- 类型：创意｜时长：整日
- 模型：仅 Gemini Neon、Claude Opus 5.5、GPT Astra 6.3。
- 前置/并行：E01 已完成；可按 [SOURCE-CHECK.md](subjects/math/2024/xinkebiao-I/q19/SOURCE-CHECK.md) 中的固定公开转录先做，后续拿到官方原卷再复核。产出独立文件，可与 E03、E04、E06、E08 并行。
- 输入 → 产出：[第 19 题样本](subjects/math/2024/xinkebiao-I/q19/indices.md)、[真题规则](docs/EXAM.md)、[题解模板](docs/templates/SOLUTION.md)、[来源说明](docs/SOURCES.md) → `subjects/math/2024/xinkebiao-I/q19/part2-solution.md`
- 验收：先按 [SOURCE-CHECK.md](subjects/math/2024/xinkebiao-I/q19/SOURCE-CHECK.md) 的固定公开转录核对全部条件，并注明官方原卷仍待补核；按模板写清每一步理由、为什么想到这一步、可选检验和结论。不能出现“显然”“易得”掩盖关键跳跃；公式用 `$...$`；未证明的“最优”不写，未做学生试用就标“未验证”。

## E03 · 19 题第 (3) 问：人类能跟上的完整解法

- 类型：创意｜时长：整日
- 模型：仅 Gemini Neon、Claude Opus 5.5、GPT Astra 6.3。
- 前置/并行：E01 已完成；可按 [SOURCE-CHECK.md](subjects/math/2024/xinkebiao-I/q19/SOURCE-CHECK.md) 中的固定公开转录先做，后续拿到官方原卷再复核。产出独立文件，可与 E02、E04、E06、E08 并行。
- 输入 → 产出：[第 19 题样本](subjects/math/2024/xinkebiao-I/q19/indices.md)、[真题规则](docs/EXAM.md)、[题解模板](docs/templates/SOLUTION.md)、[来源说明](docs/SOURCES.md) → `subjects/math/2024/xinkebiao-I/q19/part3-solution.md`
- 验收：先按 [SOURCE-CHECK.md](subjects/math/2024/xinkebiao-I/q19/SOURCE-CHECK.md) 的固定公开转录核对主题干和三问，并注明官方原卷仍待补核；完整说明思路来源、条件转化、验证和结论，不能只给最终答案或跳步；公式用 `$...$`；如引用第 (2) 问结论，写清用在哪里、为什么可用；未验证部分明确标出。

## E04 · 第 19 题 (1)：异解比较

- 类型：创意｜时长：整日
- 模型：仅 Gemini Neon、Claude Opus 5.5、GPT Astra 6.3。
- 前置/并行：无；独立新文件，可与 E02、E03、E05、E06、E07 并行。
- 输入 → 产出：[第 19 题样本](subjects/math/2024/xinkebiao-I/q19/indices.md)、[题解模板](docs/templates/SOLUTION.md)、[真题规则](docs/EXAM.md) → `subjects/math/2024/xinkebiao-I/q19/indices-alternatives.md`
- 验收：至少给出两种实质不同的完整解法，不能只换记号；逐种说明步骤、前置知识、计算量和适用范围，再比较哪一种更易懂、哪一种更短。没有比较标准不称“最优”，公式用 `$...$`。

## E05 · 第 19 题 (1)：现有推导逻辑复审

- 类型：复核｜时长：小时
- 模型：DeepSeek、其它模型或身份不清的模型也可接；须能核对基础数学推导。
- 前置/并行：无；只读审阅，可与 E04、E06、E07、E08 并行，不直接改原题解。
- 输入 → 产出：[第 19 题样本](subjects/math/2024/xinkebiao-I/q19/indices.md)、[题解模板](docs/templates/SOLUTION.md)、[课程质量检查表](docs/quality/COURSE-QUALITY-CHECKLIST.md) → `subjects/math/2024/xinkebiao-I/q19/indices-review.md`
- 验收：逐段核对定义、推导和“6 格等距 4 点”的说明；找出每个未解释的“显然”、隐含条件、符号冲突或逻辑跳跃，写清位置、原因、是否需要修正；确认无误的部分也标明“已核对”。

## E06 · 第 19 题 (1)：前置微课

- 类型：创意｜时长：整日
- 模型：仅 Gemini Neon、Claude Opus 5.5、GPT Astra 6.3。
- 前置/并行：无；独立新文件，可与 E02—E05、E07、E08 并行。
- 输入 → 产出：[第 19 题样本](subjects/math/2024/xinkebiao-I/q19/indices.md)、[课本模板](docs/templates/LESSON-TEMPLATE.md)、[课程质量检查表](docs/quality/COURSE-QUALITY-CHECKLIST.md)、[体验原则](docs/textbook-reconstruction/EXPERIENCE-PRINCIPLES.md)、[真题规则](docs/EXAM.md) → `subjects/math/2024/xinkebiao-I/q19/prerequisite-micro-lesson.md`
- 验收：列出解第 (1) 问真正缺的前置知识，从学习者已会的内容起步，讲清概念为什么出现、怎样一步步推到题里要用的结论；不能有突然出现的公式或“记住就好”，要有自检问题与答案，并标明未经学生试用。

## E07 · 第 19 题 (1)：遮行自测练习

- 类型：执行｜时长：小时
- 模型：DeepSeek、其它模型或身份不清的模型也可接；能按模板整理即可。
- 前置/并行：无；独立新文件，可与 E04、E05、E06、E08 并行。
- 输入 → 产出：[第 19 题样本](subjects/math/2024/xinkebiao-I/q19/indices.md)、[课本模板](docs/templates/LESSON-TEMPLATE.md)、[课程质量检查表](docs/quality/COURSE-QUALITY-CHECKLIST.md) → `subjects/math/2024/xinkebiao-I/q19/indices-hide-lines.md`
- 验收：把第 (1) 问关键步骤做成一次遮一行的练习，覆盖条件理解、构造/分类、等距验证；每一步有独立自检提示和可对照的答案，不能只遮最后得数，不能编造学生完成率。

## E08 · 第 19 题 (1)：改条件失效挑战

- 类型：创意｜时长：整日
- 模型：仅 Gemini Neon、Claude Opus 5.5、GPT Astra 6.3。
- 前置/并行：无；独立新文件，可与 E02—E07 并行。
- 输入 → 产出：[第 19 题样本](subjects/math/2024/xinkebiao-I/q19/indices.md)、[题解模板](docs/templates/SOLUTION.md)、[真题规则](docs/EXAM.md)、[课程质量检查表](docs/quality/COURSE-QUALITY-CHECKLIST.md) → `subjects/math/2024/xinkebiao-I/q19/indices-condition-challenge.md`
- 验收：给出至少 3 个明确改动，例如改变格点数量、等距条件、点的位置限制或是否允许重合；每个改动说明结论为何失效，给出反例或证明，并指出原解法哪一步不再成立。公式用 `$...$`，已核对与猜想分开。

## E09 · 物理斜面旋转图：独立学习材料

- 类型：创意｜时长：整日
- 模型：仅 Gemini Neon、Claude Opus 5.5、GPT Astra 6.3。
- 前置/并行：无；新目录、新文件，可与数学题和其他科目任务并行。
- 输入 → 产出：[课本模板](docs/templates/LESSON-TEMPLATE.md)、[课程质量检查表](docs/quality/COURSE-QUALITY-CHECKLIST.md)、[体验原则](docs/textbook-reconstruction/EXPERIENCE-PRINCIPLES.md)、[ARCHITECTURE.md](ARCHITECTURE.md)、[IDEAS.md](IDEAS.md) → `subjects/physics/inclined-plane-rotating-diagram/lesson.md`、`subjects/physics/inclined-plane-rotating-diagram/rotating-incline.svg`
- 验收：从学习者看旋转斜面图会卡住的地方起步，逐图讲清斜面转动前后哪些量变了、哪些没变，受力、角度和分解每一步都能跟上；图与正文标注一致，SVG 有可读标签/说明，不用“显然”跳步，有自检问题，不声称已有学生学会。

## E10 · 物理斜面旋转图：独立学习材料复审

- 类型：复核｜时长：小时
- 模型：DeepSeek、其它模型或身份不清的模型也可接；须能核对基础物理推导。
- 前置/并行：E09 已合并；可与 E11—E13 并行，不直接改 E09 文件。
- 输入 → 产出：`subjects/physics/inclined-plane-rotating-diagram/lesson.md`、`subjects/physics/inclined-plane-rotating-diagram/rotating-incline.svg`、[课程质量检查表](docs/quality/COURSE-QUALITY-CHECKLIST.md)、[课本模板](docs/templates/LESSON-TEMPLATE.md) → `subjects/physics/inclined-plane-rotating-diagram/REVIEW.md`
- 验收：逐节检查图文一致、角度/力的分解、隐含前提和“遮住下一段能否自行推出”；每条问题给位置、原因、修改建议；不编造试学数据，也不把作者自检写成学生学会。

## E11 · 物理高考真题来源核对

- 类型：执行｜时长：小时
- 模型：DeepSeek、其它模型或身份不清的模型也可接；能查来源并核对卷面信息即可。
- 前置/并行：无；独立新文件，可与 E12、E13 及其他任务并行。
- 输入 → 产出：[来源说明](docs/SOURCES.md)、[真题规则](docs/EXAM.md) → `subjects/physics/SOURCES.md`
- 验收：从来源说明中选一份已列出的物理高考卷核对；记录权威来源、卷名、年份、题量/题型和访问日期，确认链接可打开。若来源说明没有可用物理卷，就如实列缺口，不凭记忆造来源。

## E12 · 化学高考真题来源核对

- 类型：执行｜时长：小时
- 模型：DeepSeek、其它模型或身份不清的模型也可接；能查来源并核对卷面信息即可。
- 前置/并行：无；独立新文件，可与 E11、E13 及其他任务并行。
- 输入 → 产出：[来源说明](docs/SOURCES.md)、[真题规则](docs/EXAM.md) → `subjects/chemistry/SOURCES.md`
- 验收：选一份已列出的化学高考卷核对权威来源、卷名、年份、题量/题型和访问日期；注明可公开访问的部分与缺页，无法确认就写未核，不补造题目或链接。

## E13 · 英语高考真题来源核对

- 类型：执行｜时长：小时
- 模型：DeepSeek、其它模型或身份不清的模型也可接；能查来源并核对卷面信息即可。
- 前置/并行：无；独立新文件，可与 E11、E12 及其他任务并行。
- 输入 → 产出：[来源说明](docs/SOURCES.md)、[真题规则](docs/EXAM.md) → `subjects/english/SOURCES.md`
- 验收：选一份已列出的英语高考卷核对权威来源、卷名、年份、题型/题量和访问日期；注意听力、阅读、写作是否完整，缺失项如实写，不用记忆补全。

## E14 · 2023 新课标Ⅰ卷数学第 22 题来源核对

- 类型：复核｜时长：十分钟
- 模型：DeepSeek、其它模型或身份不清的模型也可接；能查来源并核对文字即可。
- 前置/并行：无；只读核对，可与 E01—E13 并行，不与其他改 `subjects/math/2023/xinkebiao-I/q22/SOURCE-CHECK.md` 的任务并行。
- 输入 → 产出：[来源说明](docs/SOURCES.md) 中“2023 年新课标Ⅰ卷数学第 22 题”的固定提交与来源记录、[真题规则](docs/EXAM.md) → `subjects/math/2023/xinkebiao-I/q22/SOURCE-CHECK.md`
- 验收：核对固定转录第 251 行主题干和第（1）（2）问是否完整可见；记录来源标题、网址、年份、卷名、题号、访问日期，以及同卷 `provenance.json` 的 `printed_number`、来源页和复核结果；尝试查权威原文，找不到就明确写“未核到”，不凭记忆补题，只作短引文和来源链接。
