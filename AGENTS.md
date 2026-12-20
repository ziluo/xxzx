# AGENTS.md

本文件为本仓库（`xxzx · 七年级全科离线学习笔记`）的 AI Coding Agent 工作指南与核心约束，随项目演进持续维护。开始任何改动前请先阅读本文件。

---

## 1. 项目定位与核心原则

- **纯离线、单文件 HTML 架构**：无构建工具、无包管理器、无后端、无任何外部 CDN / 字体外链 / 第三方脚本依赖。所有 CSS、内联 SVG、内嵌数据与原生 JS 均保留在各自 HTML 文件内，双击 `file://` 即可完整运行。
- **面向对象**：浙江七年级学生及家长伴学；UI 文案、解题思路与记忆提示均使用简洁、友好的中文表达。

---

## 2. 教材版本红线（严禁混淆）

后续新增、修订或扩充任何学科内容时，必须严格遵守以下版本基准（详见 [docs/curriculum-spec.md](./docs/curriculum-spec.md)）：

| 学科 | 教材版本 | 对应文件 | 当前规模 | 关键边界 |
| :--- | :--- | :--- | :--- | :--- |
| **英语** | 人教版（2024/2025 新课标）七上/下 | `grade7-english.html` | 14 单元 · 265 词条 · 14 讲语法 · 14 篇完形（140 题） | 完形填空须 100% 覆盖单元词条、零超纲词汇 |
| **英语专项（三大时态）** | 人教版新课标七上/下专训 | `english-tenses-course.html` | 5 讲 · 10 母题 · 15 巩固题 · 基础/进阶诊断测（各 5 题） | 聚焦 be 动词、一般现在时、现在进行时、一般过去时与三大时态混考，含 90 组合互动时态实验室与不规则动词速查 |
| **英语专项（词法介词）** | 人教版新课标七上/下专训 | `english-words-prep-course.html` | 5 讲 · 10 母题 · 15 巩固题 · 基础/进阶诊断测（各 5 题） | 聚焦名词单复数/所有格、人称与物主代词、基/序数词与时间/方位介词，含 28 组合代词四格与 `in/on/at` 实验室 |
| **英语专项（句型转换）** | 人教版新课标七上/下专训 | `english-sentences-course.html` | 5 讲 · 10 母题 · 15 巩固题 · 基础/进阶诊断测（各 5 题） | 聚焦肯否疑“一找二借三还原”、特殊疑问句、There be、情态动词与祈使句，含 6×3×4 步句型手术台实验室 |
| **英语专项（综合提分）** | 人教版新课标七上/下专训 | `english-skills-course.html` | 4 讲 · 8 母题 · 12 巩固题 · 基础/进阶诊断测（各 4 题） | 聚焦连词避坑、语法填空有/无提示词策略、阅读定位与三段式写作升级，含 5 线索语法填空与 6 主题写作实验室 |
| **数学** | 浙教版（2024/2025 新课标）七上/下 | `grade7-math.html` | 12 章 · 48 专题 · 12 讲方法 · 17 张矢量图 | 七上含**实数**；七下含**整式乘除 / 因式分解 / 分式**；**不含**平面直角坐标系与不等式 |
| **科学** | 浙教版（2024/2025 新课标新版）七上/下 | `grade7-science.html` | 10 章 · 40 考点 · 10 讲实验/工程 · 19 张矢量图 | 上/下册各 5 章，含**物质微观结构**与两章**技术与工程** |
| **数学专项（方程）** | 浙教版七上第 5 章专训 | `math-linear-equation-course.html` | 6 讲 · 12 母题 · 18 巩固题 · 基础/进阶诊断测（各 6 题） | 聚焦一元一次方程列方程思路与三级渐进提示 |
| **数学专项（度分秒）** | 浙教版七上第 6 章专训 | `math-dms-course.html` | 6 讲 · 12 母题 · 18 巩固题 · 基础/进阶诊断测（各 6 题） | 聚焦 60 进制双向换算、四则借进位与几何/钟面综合，含互动分步换算器 |
| **科学专项（七上第1章）** | 浙教版新课标七上第 1 章专训 | `science-ch1-course.html` | 4 讲 · 8 母题 · 12 巩固题 · 基础/进阶诊断测（各 4 题） | 聚焦刻度尺估读、量筒仰俯视、不准温度计换算与控制变量法，含互动测量实验台 |
| **科学专项（七上第2章）** | 浙教版新课标七上第 2 章专训 | `science-ch2-course.html` | 5 讲 · 10 母题 · 15 巩固题 · 基础/进阶诊断测（各 5 题） | 聚焦显微镜移像污点、临时装片与动植物细胞、动植物分类及二歧检索表，含互动显微镜模拟器 |
| **科学专项（七上第3章）** | 浙教版新课标七上第 3 章专训 | `science-ch3-course.html` | 4 讲 · 8 母题 · 12 巩固题 · 基础/进阶诊断测（各 4 题） | 聚焦经纬网与 `20°W/160°E` 东西半球、比例尺、太阳结构与宇宙层次，含互动经纬网实验室 |
| **科学专项（七上第4章）** | 浙教版新课标七上第 4 章专训 | `science-ch4-course.html` | 5 讲 · 10 母题 · 15 巩固题 · 基础/进阶诊断测（各 5 题） | 聚焦参照物与平均速度、自转公转与浙江杆影、月相日/月食与六大板块，含互动速度/节气月相实验台 |
| **科学专项（七上第5章）** | 浙教版新课标七上第 5 章专训 | `science-ch5-course.html` | 4 讲 · 8 母题 · 12 巩固题 · 基础/进阶诊断测（各 4 题） | 聚焦科学/技术/工程辨析、工程设计五步闭环、纸桥承重与保温装置迭代，含互动纸桥实验台 |
| **总览首页** | 三科聚合门户 | `index.html` | 汇总 **353** 个核心知识点 | 聚合 `localStorage` 掌握进度并提供快捷入口 |

---

## 3. 架构约定：路由、存储键与内嵌数据

### 3.1 Hash 路由

| 页面 | 支持的 Hash 路由 |
| :--- | :--- |
| `grade7-english.html` | `#all`、`#unit/{1..14}`、`#word/{id}`、`#grammar/all`、`#grammar/{1..14}`、`#cloze/all`、`#cloze/{1..14}` |
| `english-tenses-course.html` / `english-words-prep-course.html` / `english-sentences-course.html` | `#overview`、`#lesson/{1..5}`、`#quiz`、`#quiz-adv` |
| `english-skills-course.html` | `#overview`、`#lesson/{1..4}`、`#quiz`、`#quiz-adv` |
| `grade7-math.html` | `#all`、`#chapter/{1..12}`、`#item/{m01..m48}`、`#method/all`、`#method/{1..12}` |
| `grade7-science.html` | `#all`、`#chapter/{1..10}`、`#item/{s01..s40}`、`#lab/all`、`#lab/{1..10}` |
| `math-linear-equation-course.html` | `#overview`、`#lesson/{1..6}`、`#quiz`、`#quiz-adv` |
| `math-dms-course.html` | `#overview`、`#lesson/{1..6}`、`#quiz`、`#quiz-adv` |
| `science-ch1-course.html` / `science-ch3-course.html` / `science-ch5-course.html` | `#overview`、`#lesson/{1..4}`、`#quiz`、`#quiz-adv` |
| `science-ch2-course.html` / `science-ch4-course.html` | `#overview`、`#lesson/{1..5}`、`#quiz`、`#quiz-adv` |

### 3.2 `localStorage` 存储键与跨文件联动

| 存储键 | 所属页面 | 关联常量 / 说明 |
| :--- | :--- | :--- |
| `grade7_happy_learned_v1` | `grade7-english.html` & `index.html` | `STORAGE_KEY`；265 词条掌握映射 `{ v001: true, ... }` |
| `grade7_cloze_scores_v1` | `grade7-english.html` | `CLOZE_STORAGE_KEY`；14 单元完形最高分 `{ "1": { best, total }, ... }` |
| `grade7_eng_tenses_course_v1` | `english-tenses-course.html` | `STORE_KEY`；三大时态专项 15 题巩固勾选与基础/进阶 5 题诊断测最高分（`quizBest` / `quizAdvBest`） |
| `grade7_eng_words_course_v1` | `english-words-prep-course.html` | `STORE_KEY`；词法介词专项 15 题巩固勾选与基础/进阶 5 题诊断测最高分（`quizBest` / `quizAdvBest`） |
| `grade7_eng_sentences_course_v1` | `english-sentences-course.html` | `STORE_KEY`；句型转换专项 15 题巩固勾选与基础/进阶 5 题诊断测最高分（`quizBest` / `quizAdvBest`） |
| `grade7_eng_skills_course_v1` | `english-skills-course.html` | `STORE_KEY`；综合提分专项 12 题巩固勾选与基础/进阶 4 题诊断测最高分（`quizBest` / `quizAdvBest`） |
| `grade7_zjb_math_learned_v2` | `grade7-math.html` & `index.html` | `STORAGE_KEY`；48 专题掌握映射 `{ m01: true, ... }` |
| `grade7_zjb_science_learned_v2` | `grade7-science.html` & `index.html` | `STORAGE_KEY`；40 考点掌握映射 `{ s01: true, ... }` |
| `grade7_eq_course_v1` | `math-linear-equation-course.html` | `STORE_KEY`；巩固题勾选与基础/进阶诊断测最高分（`quizBest` / `quizAdvBest`） |
| `grade7_dms_course_v1` | `math-dms-course.html` | `STORE_KEY`；度分秒专项 18 题巩固勾选与基础/进阶诊断测最高分（`quizBest` / `quizAdvBest`） |
| `grade7_sci_ch1_course_v1` | `science-ch1-course.html` | `STORE_KEY`；七上第 1 章 12 题巩固勾选与基础/进阶 4 题诊断测最高分（`quizBest` / `quizAdvBest`） |
| `grade7_sci_ch2_course_v1` | `science-ch2-course.html` | `STORE_KEY`；七上第 2 章 15 题巩固勾选与基础/进阶 5 题诊断测最高分（`quizBest` / `quizAdvBest`） |
| `grade7_sci_ch3_course_v1` | `science-ch3-course.html` | `STORE_KEY`；七上第 3 章 12 题巩固勾选与基础/进阶 4 题诊断测最高分（`quizBest` / `quizAdvBest`） |
| `grade7_sci_ch4_course_v1` | `science-ch4-course.html` | `STORE_KEY`；七上第 4 章 15 题巩固勾选与基础/进阶 5 题诊断测最高分（`quizBest` / `quizAdvBest`） |
| `grade7_sci_ch5_course_v1` | `science-ch5-course.html` | `STORE_KEY`；七上第 5 章 12 题巩固勾选与基础/进阶 4 题诊断测最高分（`quizBest` / `quizAdvBest`） |

**联动规则**：
- 增删学科词条/专题/考点时，必须同步更新 `index.html` 中的 `TOTALS`、页面展示数字、以及 `README.md` / `docs/curriculum-spec.md`。
- 若导致已有 ID 集合失效或重编，必须递增对应 `STORAGE_KEY` 版本号，并同步更新 `index.html` 中的 `countKeys(...)` 调用，防止旧缓存造成计数错位。
- 新增独立专项页面时，应在 `index.html` 与对应学科页同时挂载清晰入口。

### 3.3 内嵌数据常量

- `grade7-english.html`：`VOCAB_DATA`、`GRAMMAR_DATA`、`ENG_SVGS`、`CLOZE_DATA_1` + `CLOZE_DATA_2` → `CLOZE_DATA`
- `grade7-math.html`：`ITEMS_DATA`、`METHODS_DATA`、`SVGS_DATA`
- `grade7-science.html`：`ITEMS_DATA`、`LABS_DATA`、`SVGS_DATA`
- `english-tenses-course.html`、`english-words-prep-course.html`、`english-sentences-course.html`、`english-skills-course.html`、`math-linear-equation-course.html`、`math-dms-course.html`、`science-ch{1..5}-course.html`：`COURSE`、`SVGS`

---

## 4. 视觉与交互设计规范

- **统一柔和粉彩配色**（`:root` CSS 变量）：
  - 背景 `--bg: #faf8f7`，卡片 `--surface: #ffffff`，边框 `--border: #ede7e9`
  - 主色系：`--rose: #d97288`（英语/主强调）、`--lilac: #8879c4`（数学/音标/次强调）、`--mint: #4a9d7c`（科学/已掌握/完形）、`--amber: #c9863c`（提示/易错）、`--sky: #5593b8`（例句/图解）
- **布局与响应式**：桌面端左侧固定目录栏（`272px`）+ 右侧内容区；`<= 900px` 切换为顶部栏 + 抽屉式侧边栏。
- **通用交互约定**：
  - 详情页支持 `←` / `→` 切题与 `Esc` 返回列表（恢复 `lastListScrollY`），输入框聚焦时不截获快捷键。
  - 英语词库列表的「遮住中文自测」（`hideZh`）与「遮住英文自测」（`hideEn`）保持**互斥切换**；开启「遮住英文自测」时须同时模糊 `.tile-word` 与 `.tile-ipa`，悬停或 `.peek` 清晰显示；`resetUnitFilters()` 须同步重置所有筛选与自测开关。
  - 卡片内快捷按钮（如朗读 `🔊`、掌握 `✓`）须调用 `ev.stopPropagation()`，避免误触发整卡跳转。
- **安全渲染**：所有插值到 `innerHTML` 的动态数据文本必须经 `escapeHtml()` 转义（特别是数学不等号 `<` / `>`、化学式与英语引号），仅对明确受控的 SVG 或高亮 HTML 片段做原始输出。

---

## 5. 编辑超大 HTML 文件的实践建议

- 学科 HTML 文件中，数据常量（如 `VOCAB_DATA`、`ITEMS_DATA`）常为**超长单行 JSON**（数万至数十万字节）。
- **定位代码优先使用搜索/行号分段读取**，避免把整行大 JSON 盲目塞进上下文。
- **批量修改数据优先编写临时 Node.js / Python 脚本解析修改并写回**，避免对超长单行做易出错的纯文本替换；修改 UI/CSS/JS 逻辑时使用精准局部编辑。

---

## 6. 改动后必做验证

每次修改任一 HTML 文件后，交付前至少完成以下检查：

1. **JS 语法校验**（所有改动的 HTML）：
   ```bash
   node -e '
   const fs = require("fs");
   for (const f of ["index.html","grade7-english.html","grade7-math.html","grade7-science.html","english-tenses-course.html","english-words-prep-course.html","english-sentences-course.html","english-skills-course.html","math-linear-equation-course.html","math-dms-course.html","science-ch1-course.html","science-ch2-course.html","science-ch3-course.html","science-ch4-course.html","science-ch5-course.html"]) {
     const html = fs.readFileSync(f, "utf8");
     const scripts = [...html.matchAll(/<script>([\s\S]*?)<\/script>/g)].map(m => m[1]);
     scripts.forEach(code => new Function(code));
     console.log("Syntax OK:", f);
   }'
   ```
2. **核心交互 VM 渲染自检**：针对本次改动的交互函数（筛选、开关、路由、判分、进度统计等），使用 Node `vm` + 最小 DOM mock 执行并断言渲染结果。
3. **教研内容专项校验**（涉及内容增改时）：
   - 英语完形改动：校验单元词条 100% 覆盖、每篇 10 题 4 选项、无超纲词、答案分布无连续 3 同字母。
   - 数学/科学/专项课改动：用 Python / Node 精确验算每道新增或修改题目的方程、数值与单位，禁止仅靠心算。

---

## 7. 文档持续维护规范

为防止文档与代码漂移，Agent 在完成功能或结构变更时须同步检查并更新以下三份文档：

1. **`AGENTS.md`（本文件）**：
   - 新增/删除/重命名 HTML 文件、数据常量、Hash 路由或 `localStorage` 键时，必须同步更新第 2、3 节。
   - 新增跨页面设计规范、重要交互不变量（如互斥规则、新通用组件）或踩坑经验时，精炼补充到对应章节。
   - **保持精炼且只记录现行事实**：旧规则被替代时直接覆盖，不把本文件写成流水账日志。
2. **[README.md](./README.md)**：同步面向使用者的功能总览、知识点规模、使用说明与存储键表格。
3. **[docs/curriculum-spec.md](./docs/curriculum-spec.md)**：同步教材目录、教研命题规范，并在「八、项目演进记录（Changelog）」按日期追加重大里程碑记录。
