# xxzx · 七年级全科离线学习笔记（Grade 7 Study Notes）

> **初中教辅 by AI** —— 一套面向浙江七年级学生的**纯离线、单文件 HTML** 全科同步学习与专项教辅站点，无任何外部依赖或构建步骤，直接用浏览器打开即可学习并本地保存掌握进度。

---

## 一、三科教材版本与内容总览

> **重要约定（后续新增或修订内容须严格遵守）**：
> - **英语**：人教版（2024/2025 新课标版）七年级上、下册
> - **数学**：浙教版（2024/2025 新课标版）七年级上、下册
> - **科学**：浙教版（2024/2025 新课标新版）七年级上、下册

| 文件 | 学科与版本 | 内容规模 | 核心功能 |
| :--- | :--- | :--- | :--- |
| [index.html](./index.html) | 三科总览首页 | 总计 **353** 个核心知识点 | 聚合三科掌握进度、一键直达词库/语法/完形/专题/实验/专训课 |
| [grade7-english.html](./grade7-english.html) | 英语 · **人教版** | 14 单元 · 265 词条 · 14 讲语法 · 14 篇完形（140 题） | 慢速朗读（`speechSynthesis`）、音标读法、搭配词形、高亮例句、「遮住中文 / 英文」自测、100% 覆盖单元词条的同步完形填空 |
| [english-tenses-course.html](./english-tenses-course.html) | 英语专项课 · **人教版七上/下** | 5 讲阶梯课 · 10 母题 · 15 巩固题 · 基础/进阶双诊断测（各 5 题） | 动词与三大核心时态：be 动词配对、一般现在时三单与助动词、现在进行时、一般过去时及混考破局，含 90 组合时态互动实验室与不规则动词速查 |
| [english-words-prep-course.html](./english-words-prep-course.html) | 英语专项课 · **人教版七上/下** | 5 讲阶梯课 · 10 母题 · 15 巩固题 · 基础/进阶双诊断测（各 5 题） | 词法核心与介词：名词单复数与所有格、人称/物主代词四格、基/序数词日期时刻与 `in/on/at` 及方位介词，含 28 组合代词四格与 `in/on/at` 实验室 |
| [english-sentences-course.html](./english-sentences-course.html) | 英语专项课 · **人教版七上/下** | 5 讲阶梯课 · 10 母题 · 15 巩固题 · 基础/进阶双诊断测（各 5 题） | 句型转换与功能句：“一找二借三还原”肯否疑、特殊疑问词、There be 就近原则、情态动词与祈使句，含 6×3×4 步句型手术台实验室 |
| [english-skills-course.html](./english-skills-course.html) | 英语专项课 · **人教版七上/下** | 4 讲方法论 · 8 母题 · 12 巩固题 · 基础/进阶双诊断测（各 4 题） | 综合提分专训：连词逻辑避坑、语法填空有/无提示词实战、阅读圈词定位与三段式写作句式升级，含 5 线索语法填空与 6 主题写作实验室 |
| [grade7-math.html](./grade7-math.html) | 数学 · **浙教版** | 12 章节 · 48 核心专题 · 12 讲方法 · 17 张矢量图 | 核心公式、要点拆解、「先想再看」自查例题、高频错解对比、完全平方公式互动面积实验室 |
| [grade7-science.html](./grade7-science.html) | 科学 · **浙教版新课标** | 10 章节 · 40 核心考点 · 10 讲实验/工程 · 19 张矢量图 | 物理/化学/生物/地理/工程融合整理、生活情景自查、必考实验探究与操作避坑、密度 $m\text{-}V$ 互动实验室 |
| [math-linear-equation-course.html](./math-linear-equation-course.html) | 数学专项课 · **浙教版七上第5章** | 6 讲阶梯课 · 12 母题 · 18 巩固题 · 基础/进阶双诊断测（各 6 题） | 专治一元一次方程“找不到做题思路”，含中文→代数式翻译翻翻卡、思路侦探三步拆解、三级渐进提示与基础/进阶薄弱讲次诊断 |
| [math-dms-course.html](./math-dms-course.html) | 数学专项课 · **浙教版七上第6章** | 6 讲阶梯课 · 12 母题 · 18 巩固题 · 基础/进阶双诊断测（各 6 题） | 专治度分秒“60 进制踩坑与借位除法出错”，含互动 60 进制分步换算器、秒译翻翻卡、6 张思维图解与基础/进阶双诊断测 |
| [science-ch1-course.html](./science-ch1-course.html) | 科学专项课 · **浙教版七上第1章** | 4 讲阶梯课 · 8 母题 · 12 巩固题 · 基础/进阶双诊断测（各 4 题） | 探索自然的科学：刻度尺估读、量筒仰俯视与排水法、不准温度计换算与控制变量法，含互动量筒/刻度尺实验台与 6 张热身卡 |
| [science-ch2-course.html](./science-ch2-course.html) | 科学专项课 · **浙教版七上第2章** | 5 讲阶梯课 · 10 母题 · 15 巩固题 · 基础/进阶双诊断测（各 5 题） | 丰富多彩的生命世界：显微镜移像/污点、临时装片与动植物细胞、植物/动物五大类群与二歧检索表，含互动显微镜模拟器 |
| [science-ch3-course.html](./science-ch3-course.html) | 科学专项课 · **浙教版七上第3章** | 4 讲阶梯课 · 8 母题 · 12 巩固题 · 基础/进阶双诊断测（各 4 题） | 广袤浩瀚的宇宙：经纬网与 `20°W/160°E` 东西半球、比例尺、太阳活动与八大行星、光年与宇宙尺度，含互动经纬网实验室 |
| [science-ch4-course.html](./science-ch4-course.html) | 科学专项课 · **浙教版七上第4章** | 5 讲阶梯课 · 10 母题 · 15 巩固题 · 基础/进阶双诊断测（各 5 题） | 多种多样的运动：参照物与平均速度、地球自转公转与浙江杆影、月相日/月食、六大板块与地震带，含互动速度/节气月相实验室 |
| [science-ch5-course.html](./science-ch5-course.html) | 科学专项课 · **浙教版七上第5章** | 4 讲阶梯课 · 8 母题 · 12 巩固题 · 基础/进阶双诊断测（各 4 题） | 探索技术与工程的世界：科学/技术/工程辨析、工程设计五步闭环、纸桥承重优化与保温装置迭代，含互动纸桥结构实验台 |

---

## 二、快速使用方式

1. 双击打开 [index.html](./index.html) 进入总览门户（或在任意现代桌面/平板/手机浏览器中打开对应 HTML 文件）。
2. 在各学科详情页支持键盘快捷操作：
   - `←` / `→`：切换上一个 / 下一个词条或知识点
   - `Esc`：返回列表页并恢复原滚动位置
3. 所有掌握勾选、完形最高分、专项课练习与诊断成绩均自动保存在浏览器 `localStorage` 中，纯本地离线存储。

---

## 三、页面 Hash 路由与本地存储键

### 1. Hash 路由约定

- **英语 (`grade7-english.html`)**：`#all`、`#unit/{1..14}`、`#word/{id}`、`#grammar/all`、`#grammar/{1..14}`、`#cloze/all`、`#cloze/{1..14}`
- **英语三大核心考点专项课（`english-tenses-course.html` / `english-words-prep-course.html` / `english-sentences-course.html`）**：`#overview`、`#lesson/{1..5}`、`#quiz`、`#quiz-adv`
- **英语综合提分专项课（`english-skills-course.html`）**：`#overview`、`#lesson/{1..4}`、`#quiz`、`#quiz-adv`
- **数学 (`grade7-math.html`)**：`#all`、`#chapter/{1..12}`、`#item/{m01..m48}`、`#method/all`、`#method/{1..12}`
- **科学 (`grade7-science.html`)**：`#all`、`#chapter/{1..10}`、`#item/{s01..s40}`、`#lab/all`、`#lab/{1..10}`
- **一元一次方程专项课 (`math-linear-equation-course.html`)**：`#overview`、`#lesson/{1..6}`、`#quiz`、`#quiz-adv`
- **度分秒专项课 (`math-dms-course.html`)**：`#overview`、`#lesson/{1..6}`、`#quiz`、`#quiz-adv`
- **科学七上专项课（第1/3/5章 `science-ch1/3/5-course.html`）**：`#overview`、`#lesson/{1..4}`、`#quiz`、`#quiz-adv`
- **科学七上专项课（第2/4章 `science-ch2/4-course.html`）**：`#overview`、`#lesson/{1..5}`、`#quiz`、`#quiz-adv`

### 2. `localStorage` 存储键清单

| 存储 Key | 所属页面 | 用途与结构 |
| :--- | :--- | :--- |
| `grade7_happy_learned_v1` | `grade7-english.html` & `index.html` | 英语 265 词条已掌握映射（`{ v001: true, ... }`） |
| `grade7_cloze_scores_v1` | `grade7-english.html` | 英语 14 单元完形填空最高分（`{ "1": { best: 10, total: 10 }, ... }`） |
| `grade7_eng_tenses_course_v1` | `english-tenses-course.html` | 英语三大时态专项课 15 道巩固题勾选与基础/进阶两套 5 题诊断测最高分 |
| `grade7_eng_words_course_v1` | `english-words-prep-course.html` | 英语词法介词专项课 15 道巩固题勾选与基础/进阶两套 5 题诊断测最高分 |
| `grade7_eng_sentences_course_v1` | `english-sentences-course.html` | 英语句型转换专项课 15 道巩固题勾选与基础/进阶两套 5 题诊断测最高分 |
| `grade7_eng_skills_course_v1` | `english-skills-course.html` | 英语综合提分专项课 12 道巩固题勾选与基础/进阶两套 4 题诊断测最高分 |
| `grade7_zjb_math_learned_v2` | `grade7-math.html` & `index.html` | 浙教版数学 48 专题已掌握映射（`{ m01: true, ... }`） |
| `grade7_zjb_science_learned_v2` | `grade7-science.html` & `index.html` | 浙教版新课标科学 40 考点已掌握映射（`{ s01: true, ... }`） |
| `grade7_eq_course_v1` | `math-linear-equation-course.html` | 一元一次方程专项课 18 道巩固题勾选与基础/进阶两套 6 题诊断测最高分 |
| `grade7_dms_course_v1` | `math-dms-course.html` | 度分秒专项课 18 道巩固题勾选与基础/进阶两套 6 题诊断测最高分 |
| `grade7_sci_ch1_course_v1` | `science-ch1-course.html` | 科学七上第1章专项课 12 道巩固题勾选与基础/进阶两套 4 题诊断测最高分 |
| `grade7_sci_ch2_course_v1` | `science-ch2-course.html` | 科学七上第2章专项课 15 道巩固题勾选与基础/进阶两套 5 题诊断测最高分 |
| `grade7_sci_ch3_course_v1` | `science-ch3-course.html` | 科学七上第3章专项课 12 道巩固题勾选与基础/进阶两套 4 题诊断测最高分 |
| `grade7_sci_ch4_course_v1` | `science-ch4-course.html` | 科学七上第4章专项课 15 道巩固题勾选与基础/进阶两套 5 题诊断测最高分 |
| `grade7_sci_ch5_course_v1` | `science-ch5-course.html` | 科学七上第5章专项课 12 道巩固题勾选与基础/进阶两套 4 题诊断测最高分 |

> 升级题库或更换教材版本导致 ID 集合变化时，应同步递增 `STORAGE_KEY` 版本号并更新 `index.html` 中的 `TOTALS` 与 `countKeys()` 调用，避免旧数据计数错位。

---

## 四、视觉与工程维护规范

- **统一柔和粉彩视觉体系**：共享 CSS 变量（`--bg: #faf8f7`、`--rose: #d97288`、`--lilac: #8879c4`、`--mint: #4a9d7c`、`--amber: #c9863c`、`--sky: #5593b8`），左侧固定目录栏 + 右侧卡片/详情区 + 移动端抽屉菜单。
- **纯单文件离线结构**：每个 HTML 自带完整 CSS、内嵌 JSON 数据、内联高清 SVG 与原生 JS，不依赖 CDN、字体外链或打包工具。
- **数据数组约定**：
  - 英语：`VOCAB_DATA`、`GRAMMAR_DATA`、`ENG_SVGS`、`CLOZE_DATA_1` + `CLOZE_DATA_2` → `CLOZE_DATA`
  - 数学：`ITEMS_DATA`、`METHODS_DATA`、`SVGS_DATA`
  - 科学：`ITEMS_DATA`、`LABS_DATA`、`SVGS_DATA`
  - 专项课：`COURSE`、`SVGS`
- **质量校验习惯**：修改任一 HTML 后，建议用 Node.js 提取 `<script>` 做语法检查（`new Function`）与 VM 渲染自检，并用 Python 脚本校验公式运算与数据完整性。

---

## 五、相关文档

- [AGENTS.md](./AGENTS.md)：面向 AI Coding Agent 的架构约束、教材版本红线、验证命令与文档持续维护规范。
- [docs/curriculum-spec.md](./docs/curriculum-spec.md)：三科完整章节目录、英语完形命题规范、数学/科学浙教版教研结构、英语/数学/科学各专项教辅课设计与项目演进记录。
