# 高考真题、课标与教材学习入口来源索引

这份索引供 `rebuild-education` 查找题目、课标和教材入口。取用时保留年份、卷名、题号和原始链接，按需要打开单题或单卷，避免把整卷内容复制进仓库。

本次实查日期为 2026-12-20。GitHub 仓库用 GitHub 插件和原始文件打开，官方附件与网页用检索和直接访问核对。公开可读与允许自由转载是两回事，下面分别写清仓库自己的许可、原始试题的权利归属和使用限制。

## 1. 两道真实数学任务起点

两题都来自 [LightYourJourney/gaokao-math-latex](https://github.com/LightYourJourney/gaokao-math-latex/tree/5646be9aceee4ce8cad139531d88b7f338b4f472) 的固定提交 `5646be9aceee4ce8cad139531d88b7f338b4f472`。每卷旁边的 `provenance.json` 记有印刷题号、来源页码、原卷 PDF 哈希和转录复核记录，适合做可追溯的任务起点。

### 2024 年新课标Ⅰ卷数学第 19 题

- **年份、卷名、题号** 2024 年普通高等学校招生全国统一考试新课标Ⅰ卷，也写作新高考Ⅰ卷，数学第 19 题，17 分。
- **题面链接** [2024_新高考Ⅰ卷/questions.tex 第 217 行](https://github.com/LightYourJourney/gaokao-math-latex/blob/5646be9aceee4ce8cad139531d88b7f338b4f472/docs/exams/2024_%E6%96%B0%E9%AB%98%E8%80%83%E2%85%A0%E5%8D%B7/questions.tex#L217)
- **来源复核** [2024_新高考Ⅰ卷/provenance.json](https://github.com/LightYourJourney/gaokao-math-latex/blob/5646be9aceee4ce8cad139531d88b7f338b4f472/docs/exams/2024_%E6%96%B0%E9%AB%98%E8%80%83%E2%85%A0%E5%8D%B7/provenance.json)，记录 `printed_number` 为 19，来源 PDF 第 2 页，转录复核结果为 passed。
- **数学识别特征** 正整数 `m`，长度 `4m+2`、公差不为 0 的等差数列，删去 `a_i` 和 `a_j` 后，把剩余 `4m` 项平均分成 `m` 组，每组 4 项重新构成等差数列，称为 `(i,j)`-可分数列。三问分别是列出 `1≤i<j≤6` 的全部情形、证明 `m≥3` 时的 `(2,13)` 情形、证明随机取两项后成为可分数列的概率 `P_m>1/8`。
- **网页旁证** web search 返回 [知乎文章《2024年新课标I卷高考数学真题及答案解析（完整版）》](https://zhuanlan.zhihu.com/p/700073770)，标题明确对应同年同卷。自动化脚本直接打开返回 403，可能触发反爬或登录要求，因此只作交叉旁证，题面以固定提交的仓库文件为主。文章图文权利归作者和平台。

### 2023 年新课标Ⅰ卷数学第 22 题

- **年份、卷名、题号** 2023 年普通高等学校招生全国统一考试新课标Ⅰ卷，也写作新高考Ⅰ卷，数学第 22 题，12 分。
- **题面链接** [2023_新高考Ⅰ卷/questions.tex 第 251 行](https://github.com/LightYourJourney/gaokao-math-latex/blob/5646be9aceee4ce8cad139531d88b7f338b4f472/docs/exams/2023_%E6%96%B0%E9%AB%98%E8%80%83%E2%85%A0%E5%8D%B7/questions.tex#L251)
- **来源复核** [2023_新高考Ⅰ卷/provenance.json](https://github.com/LightYourJourney/gaokao-math-latex/blob/5646be9aceee4ce8cad139531d88b7f338b4f472/docs/exams/2023_%E6%96%B0%E9%AB%98%E8%80%83%E2%85%A0%E5%8D%B7/provenance.json)，记录 `printed_number` 为 22，来源 PDF 第 2 页，转录复核结果为 passed。
- **数学识别特征** 直角坐标系 `xOy` 中，动点 `P` 到 `x` 轴的距离等于它到定点 `(0,1/2)` 的距离，轨迹记为 `W`。第（1）问求 `W` 的方程，第（2）问已知矩形 `ABCD` 有三个顶点在 `W` 上，证明矩形周长大于 `3√3`。
- **网页旁证** web search 返回 [知乎文章《2023年新课标I卷高考数学真题及答案解析（完整版）》](https://zhuanlan.zhihu.com/p/687896826)，标题与卷名、题号对应。自动化脚本直接打开同样返回 403，只作交叉旁证。文章图文权利归作者和平台。

## 2. 数学题库

想精确追到某一卷某一题，先用 LightYourJourney 的固定提交和 `provenance.json`。想要更大的题库、现成 PDF 和更长的年份跨度，再看 DxAThing。两者的仓库许可都只处理自己整理、转录、排版或重绘的部分，原题本身的权利仍归原命题方或原出版方。

### LightYourJourney/gaokao-math-latex

- **入口** [仓库固定提交](https://github.com/LightYourJourney/gaokao-math-latex/tree/5646be9aceee4ce8cad139531d88b7f338b4f472)、[README](https://github.com/LightYourJourney/gaokao-math-latex/blob/5646be9aceee4ce8cad139531d88b7f338b4f472/README.md)、[试卷索引 index.json](https://github.com/LightYourJourney/gaokao-math-latex/blob/5646be9aceee4ce8cad139531d88b7f338b4f472/docs/exams/index.json)、[清单 manifest.csv](https://github.com/LightYourJourney/gaokao-math-latex/blob/5646be9aceee4ce8cad139531d88b7f338b4f472/docs/exams/manifest.csv)、[来源说明 PROVENANCE.md](https://github.com/LightYourJourney/gaokao-math-latex/blob/5646be9aceee4ce8cad139531d88b7f338b4f472/docs/exams/docs/PROVENANCE.md)。
- **范围、年份与格式** 仓库自述覆盖 1952–2026 年高考数学。每卷有 Markdown 源，含题面、答案要点和解析正文，再由工具生成 LaTeX。几何、函数、统计等题图以 TikZ 或 PGFPlots 重绘为主，源文件适合检索和引用到题。
- **授权情况** 仓库采用 CC BY 4.0，README 说明自己的转录、解析、LaTeX、TikZ 和工具按该许可发布，上游 `deekur/gaokaomath` 也标 CC BY 4.0。原始试题版权仍归原命题方或出版方，转载时保留署名、来源和修改说明。
- **局限** 成品 PDF 不随源码分发。部分原始题图或原卷引用只是逻辑引用，仓库里可能断图。重绘题图与原卷扫描件在细节、比例或标注位置上可能有差异，涉及图形的题应回看来源记录。

### DxAThing/Gaokao-Math-Problems-Compilation

- **入口** [仓库](https://github.com/DxAThing/Gaokao-Math-Problems-Compilation)、[Releases 成品 PDF](https://github.com/DxAThing/Gaokao-Math-Problems-Compilation/releases)。
- **范围、年份与格式** README 自述覆盖 1952–2026 年，共 777 份试卷、16321 道题，含答案解析、LaTeX 源码、TikZ 题图和分类索引。Release 提供试题版与答案解析版 PDF，也能用 XeLaTeX 自行编译。这里的数量是仓库自述，本次没有逐卷重数。
- **授权情况** 仓库自定义 LICENSE 写明，除另有注明的第三方内容外，项目自己整理、编写、排版、重绘的部分采用 CC BY-SA 4.0。转载要署名、注明修改、保留上游 `deekur/gaokaomath` 来源，改编后继续公开发布时按相同许可共享。来源未明的第三方内容不自动适用该许可。
- **局限** 题库体量很大，三千多幅矢量图集中转写，README 自己提示部分图形在比例、细节和标注位置上仍不理想，早期试卷也可能保留原卷印刷错漏或条件残缺。另有少量实景或实物插图保留位图。适合找成品 PDF 和做大规模索引，精确引用单题时仍应看来源和原卷。

## 3. wangshangdian 本人公开题库

在 GitHub 账号 `wangshangdian` 下找到的公开题库是 [wangshangdian/gaokao-physics-chemistry-md](https://github.com/wangshangdian/gaokao-physics-chemistry-md)。内容是物理和化学，本次没有在其账号下发现公开数学题库。

### 总入口与版权说明

- **链接** [仓库](https://github.com/wangshangdian/gaokao-physics-chemistry-md)、[总 README](https://github.com/wangshangdian/gaokao-physics-chemistry-md/blob/main/README.md)、[NOTICE.md](https://github.com/wangshangdian/gaokao-physics-chemistry-md/blob/main/NOTICE.md)。
- **范围与格式** 物理、化学各覆盖 2016–2022、2024–2026 年，共 10 个年份或卷别，均缺 2023 年。每卷有 `题目.md`、`解析.md` 和 `images/` 题图，公式使用 `$...$`，正文按 `### 第N题` 切分。物理 2016 年把题目和解析合在 `解析.md`。
- **授权情况** 原题文字、图片和解析版权归原命题方、出版方或原资源提供方。仓库没有单独的开放许可证。NOTICE 限定用于学习、研究、检索和 AI 辅助学习，不用于商业售卖或冒充官方试题。物理 2022、2025、2026 补卷来自 `hbxt008/gaokaophysics`，该上游标 CC BY-NC 4.0。
- **局限** 2023 年缺卷。PDF 或 OCR 来源的公式可能被文字层拆散，部分化学结构式、装置图和晶胞图在原图中就有缺字或缺式，需要回看题末截图、答案图或原页图。

### 物理分目录

- **入口** [物理 README](https://github.com/wangshangdian/gaokao-physics-chemistry-md/blob/main/%E7%89%A9%E7%90%86/README.md)
- **具体覆盖** 2016–2020 年全国Ⅰ卷理综物理，2021–2022、2024–2026 年河北物理。题号、题量随卷别变化，例如 2024 河北物理 18 题，2025、2026 河北物理各 15 题。原卷说明写在各年表格里。
- **局限** PDF 来源的公式和图上标签偶有拆散。2026 年第 4、5 题是矢量图，正文没有单独抽出图，要看题末原页链接。使用前先看各卷 `_build_report.json`，其中记录图片引用和占位符检查。

### 化学分目录

- **入口** [化学 README](https://github.com/wangshangdian/gaokao-physics-chemistry-md/blob/main/%E5%8C%96%E5%AD%A6/README.md)
- **具体覆盖** 2016–2020 年全国Ⅰ卷理综化学，2021、2024–2026 年河北化学。2022、2025、2026 年由公开索引所引用的资源补齐，原题和单题截图也放在仓库里。
- **局限** 2022 年第 17 题结构图较淡，2025 年第 18 题原图有汉字缺失，2026 年第 3、5、10、12、13、17、18 题有公式、结构式或图式缺失。遇到结构式和合成路线要直接看截图和答案图。2024 年第 13、14 题共用题干，仓库已把共用题干放入两题。

## 4. 跨学科底座：GAOKAO-Bench

- **入口** [仓库固定提交](https://github.com/OpenLMLab/GAOKAO-Bench/tree/6dbb24f8d8439041e5431c4c184a582182a6ce9c)、[README](https://github.com/OpenLMLab/GAOKAO-Bench/blob/6dbb24f8d8439041e5431c4c184a582182a6ce9c/README.md)、[LICENSE](https://github.com/OpenLMLab/GAOKAO-Bench/blob/6dbb24f8d8439041e5431c4c184a582182a6ce9c/LICENSE)、[客观题目录](https://github.com/OpenLMLab/GAOKAO-Bench/tree/6dbb24f8d8439041e5431c4c184a582182a6ce9c/Data/Objective_Questions)、[主观题目录](https://github.com/OpenLMLab/GAOKAO-Bench/tree/6dbb24f8d8439041e5431c4c184a582182a6ce9c/Data/Subjective_Questions)。
- **范围、年份与格式** 2010–2022 年全国高考卷，共 2811 题，其中客观题 1781 题、主观题 1030 题。覆盖语文、数学、英语、物理、化学、生物、思想政治、历史、地理。数据是 JSON，字段包括 `year`、`category`、`question`、`answer`、`analysis`、`index`、`score`，数学和理科公式有不少直接写成 LaTeX。它没有 Markdown 或整卷 LaTeX 工程，适合作为跨科文本题库和对照底本。
- **分科落点** 客观题目录中实际可见 `2010-2022_Biology_MCQs.json`、`2010-2022_Chinese_Modern_Lit.json`、`2010-2022_English_Fill_in_Blanks.json`、`2010-2022_Physics_MCQs.json`、`2010-2022_Chemistry_MCQs.json` 等文件。主观题目录中可见 `2010-2022_Biology_Open-ended_Questions.json`、`2012-2022_English_Language_Error_Correction.json`、`2010-2022_Chinese_Language_Famous_Passages_and_Sentences_Dictation.json`、`2010-2022_Physics_Open-ended_Questions.json`、`2010-2022_Chemistry_Open-ended_Questions.json` 等文件。
- **授权情况** 仓库 LICENSE 为 Apache License 2.0。该许可由仓库方给出，原题及第三方图片、解析的原始权利仍归各自权利人，批量再分发时要留意原题版权。
- **局限** 只到 2022 年，主要收全国卷，不含各省自主命题卷。本次看到的文本里有 OCR 或转录噪声，例如英文拆词和错拼、水印残字、表格被压成普通文字、化学上下标丢失。带图题可能只剩文字，图表条件要回看原卷。README 指向 2023 年及以后的补充项目，本次没有继续核其内容。

## 5. 分科补充入口

### 生物

#### Cognifair/bio-exam-index

- **入口** [仓库](https://github.com/Cognifair/bio-exam-index)、[可直接读取的 index.json](https://cdn.jsdelivr.net/gh/Cognifair/bio-exam-index@v1/index.json)。
- **范围、年份与格式** `index.json` 实际返回 1097 道选择题、218 个考点、25 章，年份为 2022–2026，覆盖 83 套卷。纯 JSON，免鉴权，题干、选项、答案、省份、年份、考点分开存，按章分片。`points.json` 用于按考点找 `root_id`。本次抽看第一章 11 题，字段完整。
- **授权情况** 仓库没有单独的 LICENSE 文件。README 说明真题文字版权归原命题方，索引免费公开用于题目定位、引用和学习检索，不能据此认为原题可自由再分发。
- **局限** 只收选择题，只有题干、选项、答案和考点，不含解析。插图不随索引提供，`has_media` 为真或题干出现 `[图]` 时纯文字缺条件。2026 年题目较新，本次没有逐题核对全库。

### 英语

#### ZhangYixuan-in-BUPT/gaokao-english-exam-database

- **入口** [仓库](https://github.com/ZhangYixuan-in-BUPT/gaokao-english-exam-database)、[structured/database.json](https://github.com/ZhangYixuan-in-BUPT/gaokao-english-exam-database/blob/master/structured/database.json)、[raw-papers](https://github.com/ZhangYixuan-in-BUPT/gaokao-english-exam-database/tree/master/raw-papers)、[extracted-text](https://github.com/ZhangYixuan-in-BUPT/gaokao-english-exam-database/tree/master/extracted-text)。
- **范围、年份与格式** 本次实际解析 `database.json`，版本 7.8，233 套卷、857 篇阅读、3478 道题，年份从 2008 到 2026，其中 2026 年 2 套。按阅读、七选五、完形、语法、写作、读后续写等题型拆成 JSON，含答案、解析、题型和难度标注。另有纯文本原卷和深度提取文本，是英语方向目前最完整的结构化入口。
- **授权情况** 仓库没有 LICENSE，README 声明数据来源为历年高考英语真题，仅供教学研究使用。原始试卷、答案和解析的版权仍归原权利人，再分发需要另行获得许可。
- **局限** README 写有 317 份纯文本原卷，实际 `raw-papers` 目录本次只看到 2008–2022 年，2023–2025 主要在 `extracted-text`，2026 年是少量散放的 txt。`quality_report.json` 仍写 211 套、2700 题，和 `database.json` 的 233 套、3478 题不一致，像是旧报告未更新。2026 年新加入的少量内容也应单独抽查。

#### Zaxaerith/GaokaoENG

- **入口** [仓库](https://github.com/Zaxaerith/GaokaoENG)。
- **范围、年份与格式** README 自述已建 1978–2026 年目录，实际只有 2017–2024 年 8 个年份放了 37 个 Word 或 PDF 文件。本次看到 2023、2024 目录内有新课标Ⅰ卷、新课标Ⅱ卷、甲乙卷等 `.docx`，适合找原卷版式。
- **授权情况** README 明确没有统一许可证，原始试题、答案版权归原作者、命题机构或出版机构，只用于学习、研究和资料整理，第三方材料不能默认可再分发。
- **局限** 年份和卷别不齐，文件数是资料数，完整套数可能更少。目录中混有四省联考、九省联考等适应性考试文件，也有全国卷，使用时逐份认卷名。其余年份多为空目录。

### 语文

#### Calvin1-tech/yuwen-tiku

- **入口** [仓库](https://github.com/Calvin1-tech/yuwen-tiku)、[在线刷题页](https://calvin1-tech.github.io/yuwen-tiku/)。
- **范围、年份与格式** 在线页和仓库可打开。`src/data.json` 实际有 272 条，其中 266 条年份字段为 2010–2022 年全国卷，6 条标成“专项”。单文件 HTML 内含题目、材料、答案和解析，可离线用，也支持打印卷面。另有自编期末专项、2024 和 2025 新课标仿真卷。
- **授权情况** 仓库代码和自编题目标 Apache-2.0。NOTICE 写明 2010–2022 年全国卷语文题来自 GAOKAO-Bench，并称其按 Apache-2.0 发布，答案和解析经过整理补充。原题版权仍要看原始权利人。
- **局限** 只收全国卷，没有地方卷。2024、2025 两套明确标为仿真卷，供熟悉题型用，不能当真实高考卷。README 称 272 道真题，但实际 `data.json` 有 6 条年份字段为“专项”，这 6 条是否全部属于统考真题要逐条看。作文只有材料题，没有范文。

#### Zaxaerith/GaokaoCHN

- **入口** [仓库](https://github.com/Zaxaerith/GaokaoCHN)。
- **范围、年份与格式** README 自述有 2019–2025 年共 7 个年份、28 个 Word 或 PDF 文件。本次看到 2023、2024 目录里有新课标Ⅰ卷、新课标Ⅱ卷、甲乙卷等 `.docx`，适合找原卷文字和版式。
- **授权情况** README 明确没有统一许可证，原题和答案版权归原作者、命题机构或出版机构，只用于学习、研究和资料整理，不能把第三方材料当成开放许可内容。
- **局限** 年份和卷别不完整，目录里混有四省联考、九省联考等文件。格式是 Word 或 PDF，检索和逐题切分不如 JSON，适合作为核对原卷的补充。

### 物理

#### LightYourJourney/gaokao-physics-latex

- **入口** [仓库](https://github.com/LightYourJourney/gaokao-physics-latex)、[README](https://github.com/LightYourJourney/gaokao-physics-latex/blob/main/README.md)。
- **范围、年份与格式** 面向湖南考生。Markdown 含解析和插图，覆盖 2020 年全国Ⅰ卷物理部分和 2021–2026 年湖南物理，共 7 套。`physics/` 把这 7 套重排成可单独编译的 LaTeX 工程，题图使用 TikZ 重绘。
- **授权情况** README 说明仓库自己的整理、LaTeX 源、TikZ 重绘图和脚本采用 CC BY 4.0。随真题转录的解析版权归原编写方，不在这项许可范围内。原题来自 `wl.eywedu.com` 的 Word 文档。
- **局限** 这是湖南方向的物理库，不覆盖全国各省。2017–2019 年明确缺卷。题图有重绘，公式和图形细节需要与来源原卷对照。想找全国Ⅰ卷理综物理的 Markdown，优先看上面的 `wangshangdian` 题库。

## 6. 课标与教材学习入口

### 教育部普通高中课程方案和课程标准（2017 年版 2020 年修订）

- **入口** [教育部通知页](https://www.moe.gov.cn/srcsite/A26/s8001/202006/t20200603_462199.html)、[官方附件 ZIP](https://www.moe.gov.cn/srcsite/A26/s8001/202006/W020200603315372317586.zip)。
- **范围、年份与格式** 官方通知发布于 2020-06-03。附件 ZIP 实测可完整下载，大小 38,598,043 字节，内含 21 个 PDF，包括 1 份普通高中课程方案和 20 科课程标准。和本项目直接相关的文件包括语文第 2 份、数学第 3 份、英语第 4 份、物理第 8 份、化学第 9 份、生物学第 10 份。适合查高中各科核心素养、课程结构、内容要求和学业质量。
- **授权情况** 教育部政府门户网站主动公开的政策文件，页面和附件没有 CC 等开放许可标注。可以引用出处查阅，批量转载或商用整理要按政府网站使用规则和著作权规定处理。
- **局限** 只用于查普通高中的课程要求和学业质量，题目仍从上面的题库取。ZIP 较大，手机端不便直接阅读，需要解压后按学科取单个 PDF。

### 义务教育课程方案和课程标准（2022 年版）

- **入口** [国务院政策文件库通知页](https://www.gov.cn/zhengce/zhengceku/2022-04/21/content_5686535.htm)、[义务教育数学课程标准 PDF](https://www.gov.cn/zhengce/zhengceku/2022-04/21/P020231110625858986255.pdf)。
- **范围、年份与格式** 教育部教材〔2022〕2 号，2022 年发布，2022 年秋季学期起执行。通知页附 17 个 PDF，包括课程方案和道德与法治、语文、数学、英语、物理、化学、生物学等 16 科课程标准。页面可开，数学 PDF 实测为有效 PDF，约 40 MB。适合查义务教育阶段的基础要求，用来衔接高中内容。
- **授权情况** 国务院政策文件库主动公开的政府文件，没有 CC 等开放许可标注。可引用出处查阅，整本转发或商业使用要另行注意政府网站条款和著作权。
- **局限** 这是义务教育阶段文件，不能直接代替高中课标或高考考纲。单科 PDF 体积较大，按需取用。

### 国家中小学智慧教育平台教材入口

- **入口** [平台首页](https://basic.smartedu.cn/)、[教材学习页](https://basic.smartedu.cn/tchMaterial)、[原域名 zxx.edu.cn](https://www.zxx.edu.cn/)。
- **范围、年份与格式** 教育部主办的国家中小学智慧教育平台，面向中小学教学和学习，含课程教学、教材等资源。网页端资源，具体教材版本、年级、册次和是否可在手机端直接打开，以平台当时列表为准。
- **授权情况** 官方公益教育平台，检索结果显示平台资源可免费使用。页面没有给教材内容开放许可，教材版权归各编写出版单位，不能把平台可读当成可转载或再发布。
- **局限** 本次直接打开首页和原域名返回 200，自动化访问 `/tchMaterial` 子页返回 403，浏览器端交互、登录要求和具体下载按钮本次没有实际点验。需要自己用浏览器打开，按学段、学科、版本筛选。

### 人民教育出版社中小学教材电子版

- **入口** [人教社教材电子版](https://jc.pep.com.cn/)。
- **范围、年份与格式** 页面标题为“中小学教材电子版”，是人教社官方电子教材入口，按学段、学科、年级等条件筛选。网页应用的脚本中可见“在线阅读”按钮，指向每本教材的阅读地址。适合查人教版课本原文和目录。
- **授权情况** 页面页脚明确写有“版权所有 人民教育出版社”，没有开放许可。仅供官方平台在线阅读，不能把电子版教材打包转载、出售或公开再分发。
- **局限** 只覆盖人教社版本，其他出版社教材要看各自的官方入口。页面是 JavaScript 应用，本次只核到首页、脚本和在线阅读入口，没有逐册打开，也没有确认所有册次都可离线下载。

## 7. 取用顺序与缺口

- **数学** 先取上面两道固定到行的真题。需要大范围 Markdown、LaTeX 和逐题来源时用 LightYourJourney，需要长年份成品 PDF 和 TikZ 工程时用 DxAThing。
- **物理与化学** 先看 `wangshangdian/gaokao-physics-chemistry-md`，它的题面、解析、图片分开，最适合继续整理。2023 年缺卷，2010–2022 年的缺项可用 GAOKAO-Bench 对照，湖南物理的 LaTeX 工程可用 LightYourJourney。
- **生物** 2010–2022 年用 GAOKAO-Bench 找客观题和主观题。2022–2026 年补充选择题可用 Cognifair 的 JSON 索引，带图题和解析要另找原卷。
- **语文** 2010–2022 年先用 GAOKAO-Bench，想要浏览器刷题和打印可用 yuwen-tiku，想核 2023、2024 年原卷 Word 可看 GaokaoCHN。地方卷和 2023 年后的系统结构化真题仍缺。
- **英语** 2010–2022 年有 Apache-2.0 的 GAOKAO-Bench 做底本。2008–2026 年的系统结构化数据看 ZhangYixuan 的数据库，但仓库无许可证且报告数字有新旧不一致，取用前先抽查。要原卷 Word 可看 GaokaoENG。
- **本次没有采用 GAOKAO-Eval 作为取题入口** [open-compass/GAOKAO-Eval 新课标结果目录](https://github.com/open-compass/GAOKAO-Eval/tree/3a532f1cfbe14b83bf3a5da7017d6494e8bfe9ae/results/%E6%96%B0%E8%AF%BE%E6%A0%87) 实际打开后，每个 notebook 主要放参考作答、模型输出和评分线索，代码引用的 `../data/...jsonl` 在固定提交的仓库树里找不到对应数据文件。仓库也没有 LICENSE。它适合研究模型评测记录，直接取完整题面应回到本索引里的题库或该仓库 README 指向的高考直通车。
- **仍然缺的东西** 数学、物理、化学的 Markdown 或 LaTeX 底子最好。生物、语文、英语目前主要靠 JSON、HTML 或 Word，权威原卷扫描件、带图题、地方卷和 2023 年后的完整结构化数据仍有空缺，后续补充时要继续逐份核对年份、卷名和题号。
