---
name: look-unit-production
description: LOOK（National Geographic Learning）单元六课课件生产标准。当需要为 LOOK 某一单元生产 Lesson 1–6 的互动课件（Slides / Workbook / Teacher Prep），或需要判断"这一课该有哪些环节、每页该干什么、视觉与验收是否达标"时使用。内置六课框架卡（L1 六环节 · L2 七阶段阅读 · L3 八阶段拼读 · L4 视频定式 · L5 七环节写作 · L6 复习 7 页）、通用视觉与交互硬标准、11 步生产流程、验收清单与工程坑。
version: 1.0
agent_created: true
---

# LOOK 单元课件生产技能 v1.0

> **这份文件是生产依据，不是参考读物。** 做新单元时，先按本文件的课型卡定环节与页序，再填内容。
> **基准**：LOOK 1 Unit 8 "On the Farm" 六课定稿（L4 / L6 未改）。
> **优先级**：老师当次口头指令 > 本文件 > 单元 README > 历史模板。

---

## 0. 换电脑怎么用（首次安装）

```bash
# 1) 克隆仓库（假设仓库名 look-unit-production）
git clone <your-repo-url> ~/look-unit-production

# 2) 装进技能目录（二选一）
cp -R ~/look-unit-production ~/.workbuddy/skills/look-unit-production
# 或者软链，改仓库即生效
ln -s ~/look-unit-production ~/.workbuddy/skills/look-unit-production
```

装好后，新会话里说「用 look-unit-production 给 LOOK1 U9 做 Lesson 1」即可加载本文件。

**本包不含图片资产与构建脚本**——它们属于具体单元项目（如 `LOOK1-U08-Farm-Animals/04_products/`）。换机器时只需带本包 + 目标单元的教材页/闪卡包，即可产出同规格课件。

---

## 1. 六课总览（先看这张表）

| 课 | 课型 | 页数 | 结构关键词 | 首屏 |
|---|---|---|---|---|
| **L1** | 词汇 + 语法 + 句型 | 15 | **六环节**：目标 → 导入 → 词汇语法 → 游戏 → 独立输出 → 复习 | **教学目标** |
| **L2** | 阅读 | 15 | **七阶段**：目标 → Before(P2–P3) → 逐段(P4–P7) → 信息组织(P8–P10) → 语言聚焦(P11–P13) → 输出(P14) → 复习(P15) | 教学目标 |
| **L3** | 拼读 + 歌谣 | 15 | **八阶段 v2.0**：目标 → 情境热身 → Discovery → Guided → Independent → Application → Transfer → Review | 双线目标 |
| **L4** | 视频听力 | 15 | 定式：Picture Walk → Mission → First Watch → Second Watch ×4 → Organize → Connect → Your Turn → Game → Transfer | 封面 |
| **L5** | 写作 | 15 | **七环节**：目标 → 导入 → 词汇+游戏 → 句子+游戏 → 导图整合 → 独立写作 → 总结 | 写作目标 |
| **L6** | 复习 + 测评 | 7（4 为最小骨架） | Round 1 Words → Round 2 Talk → Round 3 Reading → Story ×3 → Round 4 Sounds | Round 1 |

页数可变，**环节不可变**。装不进就报冲突 + 给最小方案，等老师批准，⛔ 自行删环节。

---

## 2. 跨课通用硬标准

### 2.1 页面结构（四态）

1. 每页 = **一个教学任务 + 一个有意义互动**。没有任务的页不排。
2. 四态：**Initial（只有场景/问题）→ Response（学生先说）→ Click/Reveal（教师点击才给答案）→ Final（答案在屏上）**。
3. **教师点击驱动**；⛔ autoplay、⛔ 定时翻页。
4. 每页 **≥1 个揭示点**；写作/自查类页可用「点击逐行」「点击打勾」代替。
5. 答案不提前上屏；只有打印版 PDF 才全展开。

### 2.2 视觉基准（= U8 L2 v8 定稿）

| 项 | 值 |
|---|---|
| 页面 | 1920 × 1080（16:9） |
| 标题 `s-title` | **56px** |
| 副标 `s-sub` | **27px** |
| 环节标签 `kicker` | **20px**，胶囊底 |
| 页码圆 | **100px**，字号 54 |
| 字重 | Fredoka **800**（标题/卡片/句子统一） |
| 卡片 | 白底、**22px 圆角**、`0 14px 30px rgba(14,42,78,.10)` |
| 奶油面板 | `#FFF8E4` + **10px 橙条** `#E87519` |
| 主文字色 | `#0E2A4E` |

**语义色（只有这五种，不新增）**

- Coral `#E92E3C` — 目标词、语法焦点
- Orange `#E87519` — 答案输出
- Blue `#2A7FC0` — 句型框架
- Green `#188B70` — 归类、完成、自评
- Yellow `#FFD22F` — 发现、提示、选中

**字号硬门（不许缩字号救版面）**

| 类型 | 区间 |
|---|---|
| 重点词 / 答案 | 40–64px |
| 句子 / 正文 | 30–42px |
| 标题 | 46–56px |
| 标签 / 小注 | 20–24px |
| 主图 | ≥700px 宽；词卡图 ≥420px |

### 2.3 屏幕纪律（老师原话：这不是读书，这是互动的 HTML）

- ⛔ 讲师台词卡：`PROMPT / EXPECTED / FOLLOW-UP`、`TEACHER / CLUE / KIDS`
- ⛔ 操作提示：`tap / tap or drag / Tap a word / Click here`
- ⛔ 流程带（`Talk · Build · Sort…`）、装饰 pill、页脚备注
- ⛔ 与教学无关的标题层、引导脚本
- 屏幕上只留：**场景/人物 + 核心语言**；核心语言点击才出现
- 保留：kicker、标题、一句副标题

### 2.4 图片

- 一律用**教师指定闪卡包**（U8 为 `u8-*.jpg` 900×900；紧裁版 `*-trim.jpg` 800×800）。
- 按**显示尺寸 ×2** 取源，构建时断言源宽 ≥ 2×显示宽；⛔ 放大糊图。
- ⛔ 外部图库混入、⛔ AI 生成图（老师给图/PDF 除外）。
- 同一课内画风统一；教材类一律高清实拍，不用矢量小图顶替。

### 2.5 语言

- 可见文字**纯英文**：CJK = 0、零 emoji、零音标。
- 只用**本单元已学**或本课显式新增（新增须在 Master 标注）。
- 不把口头能力当书面能力；不假设学生会未学的词句。
- 基本句型 / 课堂提问 / 故事句 / chant 必须上屏，⛔ 只给孤立单词。

### 2.6 交付

| 产物 | 格式 | 说明 |
|---|---|---|
| Slides 上课版 | HTML | 互动、答案隐藏 |
| Slides 讲评版 | PDF | 全展开 |
| Workbook | HTML + 可填写 PDF + 打印 PDF | 学生版零答案 |
| Teacher Prep | HTML + PDF | A4，8 页定式 |

- 交付目录用软链指向实体文件，交前**双检**（`test -f`）。
- `present_files` 传实体路径。
- **旧版不归档**：新版定稿后旧文件从交付目录移走，不建 `_versions/` 堆档。
- 交付后清掉 QA 截图、contact 表、构建中间件。

---

## 3. 六课逐课规定

### L1 · 词汇 + 语法 + 句型（15 页）

**六环节（顺序不可增删、不可合并、不可调换）**

| 环节 | kicker |
|---|---|
| ① 教学目标 | `What are we learning today?` |
| ② 导入（情境 / 看图说话 / 背景 / 预测 / 线索） | `Warm up` |
| ③ 重点词汇和表达 | `vocabulary and grammar` |
| ④ 游戏互动，加深印象 | `Games` |
| ⑤ 学生独立练习 / 输出 | `Independent practice and output` |
| ⑥ 复习 | `Close` |

**页级硬规则**

1. **第 1 页必须是教学目标页**，写清本课核心词汇与表达（例：8 个农场动物 + can / can't）。
2. **第 2 页是导入**（原情境 Welcome 页下移到第 2 页）。
3. 其余页整体顺延；每页 kicker 用上表标识，可加 `· 小主题`。
4. **凡不属于教学目标的页删除**（个人 chart 页、无关 Word Bank）。
5. 页数与呈现可变，环节不可变。

**U8 语言参照（15 页）**：Welcome → 四谷仓找 donkey → 听音指认 → A Dog Can Walk（can / can't）→ Can It …? → Yes / No → 两句对照 → 动物说话 → A Duck Can Swim（建句）→ At the Farm（气泡）→ Can It …? 四动物 → Who Can Do What?（打勾表）→ 调查与报告 → I like / I don't like → Be Kind to Animals

> U8 这版 P1 是 Welcome，是 12-02 定稿的素材版。**只借语言与页面素材，⛔ 照抄页序**；新单元一律从 P1 教学目标起排。

**必上屏语言**：`A ___ can ___.` / `A ___ can't ___.` / `Can a ___ ___? — Yes, it can. / No, it can't.` / VALUE

**⛔ 禁止**：孤立单词展示与机械跟读 · 无关游戏 · 教师示范代替学生输出 · 为凑页数重复内容

---

### L2 · 阅读（15 页）

**结构 = 四阶段分区 + 七阶段职责**

| 页 | 阶段 | 职责 |
|---|---|---|
| P1 | 目标 | 本课阅读目标 + 核心句型 |
| P2–P3 | Before Reading | 情境导入 + 观察预测 |
| P4–P7 | Paragraph-by-Paragraph | **一页一自然段**；页内先 Top-down 读懂段落，再 Bottom-up 处理词汇与句子 |
| P8–P10 | Information Organization | 导图 / 信息关系 / 复述 |
| P11–P13 | Language Focus | 词汇迁移 / 同词新语境 / 语法 |
| P14 | Output & Transfer | 输出任务（如 Be a Little Farmer） |
| P15 | Review | 复习 + Exit Ticket |

**硬规则**

1. ⛔ 不把 First / Second / Close Reading 拆成三批独立页面；**逐段读，词汇在段内解决**。
2. **P8 导图**：分支初始只有问句与 `?`；词卡放对后**图片与答案一起出现**。
3. **P10 复述**：地图 + 编号圆点 + 点开弹出**图片 + 整句**，保留三轮支架（整句 → 关键词 → 导游）。
4. P11–P13 每页必须**增加新的应用要求**，⛔ 重复 P4–P7 的练习凑页数。
5. 视觉即本文件基准（L2 v8 是基准本身）。

---

### L3 · 拼读 + 歌谣（15 页）

**八阶段 v2.0（老师亲定，唯一框架）**

| 页 | 阶段 | 内容 |
|---|---|---|
| P1 | Objectives | **双线目标：听说 4 条 + 拼读 4 条**，不混为一谈 |
| P2–P3 | Contextual warm-up | 情境里先听到目标音 |
| P4 | Phonics discovery · I do | 教师示范一个词：逐字母 → 单词 → 图片 |
| P5 | Phonics discovery · We do | 全班跟做第二个词 |
| P6 | Phonics discovery · You do | 换首音，词族收口（如 -en） |
| P7 | Guided practice · 五词 | 五个目标词并排，逐词拼读 |
| P8 | Guided practice · **LANGUAGE** | 语言任务（如数腿），页上挂 LANGUAGE 标签 |
| P9 | Guided practice · **PHONICS** | 拼读任务（找词/加星），页上挂 PHONICS 标签 |
| P10 | **Independent practice** | **独立成页**：只给图 + 缺一个字母，⛔ 无整词、⛔ 无示范 |
| P11–P13 | Contextual application | 回到故事：情节推进 + 复述 |
| P14 | **Phonics transfer** | 课本没有的五个新词，先读后出图（测迁移） |
| P15 | Review | 歌谣 + 六条自评 |

**课前蓝图五问（动笔前先答）**：① target sound ② target words（五个）③ listen & speak 目标 ④ practice gradient（I do → We do → You do）⑤ transfer words（五个）

**五原则**：Context before phonics · Sound before names · Blending before memorization · Practice before independence · Application before transfer

**揭示与标红**

- 拼读页一律**逐字母揭示**：字母先不可见 → 点击逐个出 → 再出单词 →（有图）再出图。
- 全册含目标音的 CVC 词**加粗 + Coral 标红**（U8 为含 e：bed / leg / hen / pen / pet / yes / ten / red / web / wet / den / jet）。
- 课件是**上课呈现**，不是 teacher prep：⛔ TEACHER / CLUE / KIDS 台词卡。

**⛔ 禁止**：只读课文里的词（transfer 必须课外新词）· 把数腿当拼读练习 · 独立页给整词 · 缩字号救版面

---

### L4 · 视频听力（15 页，定式不变）

| 页 | 环节 |
|---|---|
| P1 | 封面 |
| P2 | Before · Picture Walk：三张照片 |
| P3 | Before · Listen and Order：谁第一 |
| P4 | Before · Watching Mission：四件事 |
| P5 | First Watch · Main Idea（整片） |
| P6–P9 | Second Watch 1–4：一人一国，各 60–70s |
| P10 | Organize · 分类表 |
| P11 | Connect · Same or Different? |
| P12 | Your Turn · 采访两位朋友 |
| P13 | Your Turn · Book p.84 Draw and Say |
| P14 | Game · Reporters 三轮 |
| P15 | Transfer · Report It |

**视频三红线**

1. base64 只存一份（`#l4vid`），首次点击转 blob。
2. 视频位必须 `e.stopPropagation()`。
3. PDF 用**剥视频的 print 版**导出。

**本课不变**：页序、页数、视频绑定都不改。

---

### L5 · 写作（15 页，七环节）

| 页 | 环节 | 任务 |
|---|---|---|
| P1 | 教学目标 | Topic + 3–4 条写作目标 + 最终作品卡 |
| P2 | 导入 | 真实情境（谁读、读什么、为什么写） |
| P3–P6 | 词汇复习重现 + 游戏 | 词卡复现 → 猜词 → 动作词 → 配对 |
| P7–P9 | 句子复习 + 游戏 | 打乱词序 → can/can't 两条线 → 随机挑战 |
| P10–P12 | 思维导图整理 / 整合 | 导图分信息 → Planner 填表 → 信息变句子 |
| P13–P14 | 独立写作 | 支架写作 + 自查表 |
| P15 | 总结展示 | 成品最后揭示 + 回到开头的核心问题 |

**硬规则**

1. **先词汇、再句子、最后成篇**：词汇阶段不夹句子任务，句子阶段不要求成篇。
2. **Planner 分三步**：P10 导图分信息 → P11 填 Planner（含词库）→ P12 信息转句子。⛔ 把导图当唯一写作准备。
3. **导图分支按本单元写作要素定**（U8：Animal / Ability / Number / Feeling）。⛔ 硬套外貌分支。
4. **写作支架不逐句填空**：给 5 行句型框架 + 5 条要求，学生用自己的 Planner 写。
5. **成品最后揭示**（P15），⛔ 在 P2 就展示范文。
6. 自查表 5 条必须**行为化**（写了动物 / 用了 can & can't / 写了数量 / 写了感受 / 有大写和句号）。

---

### L6 · 复习 + 测评（7 页；4 页为最小骨架）

| 页 | 环节 |
|---|---|
| P1 | Round 1 · Words：看图说词 |
| P2 | Round 2 · Talk：Can or Can't? |
| P3 | Round 3 · Reading：读前 |
| P4 | Story 1 of 3 |
| P5 | Story 2 of 3 |
| P6 | Story 3 of 3 |
| P7 | Round 4 · Sounds |

**本课不变**：7 页结构、四轮顺序、故事三页不拆不并。
**与「L6 恒 4 页」的关系**：4 页是最小骨架（词 / 说 / 读 / 拼）；需要连贯故事时阅读轮展开为 3 页，总 7 页。⛔ 不因扩页增加轮次。

---

## 4. 生产流程（11 步）

| 步 | 动作 | 产出 | 门 |
|---|---|---|---|
| 0 | 读教材页 / TR / 老师情境指令 | 单元输入清单 | 页码与 TR 核对无误 |
| 1 | 建 **Unit Master**：六课语言清单（词 / 句 / 拼读 / 价值） | `03_lesson_master/L*.md` | 每课语言目标可追溯 |
| 2 | 每课写**设计规格**：页序 + 每页任务 + 互动 + 上屏语言 | 规格文字版 | **老师确认后才动版式** |
| 3 | 定**结构**：套本文件对应课型卡，⛔ 套别的单元骨架 | 页序表 | 环节不缺、页数合理 |
| 4 | 定**视觉**：套通用基准，只换内容 | 组件与样式 | 字号/色/圆角/阴影达标 |
| 5 | 写**页源**：`_l*_pages.src.py` / `.frag`，内容与结构分离 | 页源文件 | 每页 ≥1 揭示点 |
| 6 | 写**互动 JS**：只做本课需要的机制 | 交互脚本 | 无 autoplay、无空引用 |
| 7 | **构建 + 机检**：页数/溢出/文字/图清晰度/禁用词 | HTML | gate 全过 |
| 8 | **导出 PDF**：全展开 + 文本层核验 | PDF | 页数对、零 CJK、零 IPA |
| 9 | **人检**：逐页看截图 | 修订清单 | 图不裁、字不挤、无废话 |
| 10 | **交付**：软链 + 双检 + 清中间件 + 旧版清理 | 交付目录 | 软链全部可打开 |

**两条铁律**

- **内容先于形式**：规格没确认，不反复调版式。
- **框架不可动**：只往框架里填内容、加互动，⛔ 另起 CSS 类 / 视觉语言 / 页序。

---

## 5. 验收清单

### 每课通用（12 条）

1. 页数与本课型卡一致（或差异有说明）
2. 环节齐全、顺序正确、kicker 用规定文案
3. 第 1 页是本课型规定的首屏（L1 = 教学目标）
4. 每页 ≥1 个揭示点 / 互动
5. 初始态只有场景/问题，答案不预置
6. 无 `s-note` / `tap` 提示 / 流程带 / 讲师台词
7. 标题 56、副标 27、kicker 20、页码圆 100
8. 卡片 22 圆角 + 标准阴影；奶油面板 10px 橙条
9. 语义色只用规定五种
10. 可见文字零 CJK、零 emoji、零 IPA
11. 图片源宽 ≥ 2× 显示宽，主体不被裁
12. 零溢出（`scrollHeight ≤ clientHeight + 3`）

### 分课加检

| 课 | 加检 |
|---|---|
| L1 | 目标词 + can/can't + VALUE 全在；导入在 P2；无孤立单词页 |
| L2 | 一页一段；P8 图与答案同现；P10 三轮复述；P11–P13 不重复 |
| L3 | 双线目标；LANGUAGE / PHONICS 分标；P10 无整词；P14 课外新词；目标音 CVC 标红 |
| L4 | 视频三红线；P6–P9 各绑 60–70s；PDF 剥视频 |
| L5 | 词→句→篇三段不混；Planner 三步；成品最后揭示；自查 5 条 |
| L6 | 7 页；四轮顺序；故事三页不拆 |

---

## 6. 工程坑（都是踩过的）

1. **幻影溢出**：隐藏元素的 `transform: translateY(10px)` 会把 `scrollHeight` 顶出去 8–10px，看着像布局超高。常显元素写 `transform: none !important` 即归零。
2. **模板 `.can > b`** 是序号圆牌样式，会把 `.ct` 里想加粗的 `<b>` 变成圆牌 → 必须写 `.can .ct b{display:inline;...}` 还原。
3. **模板 `.can .ct{opacity:.42}`** 会让正文发灰 → 显式 `opacity:1`。
4. **`.l7-pic img{object-fit:cover}`** 会裁动物 → 补 `.l7-pic.fit img{object-fit:contain}`。
5. **`createTreeWalker` 在 `document` 上**，不是 element 方法（`document.createTreeWalker(root, ...)`）。
6. **JS 空引用**：删了 `#ordTarget`、结果条在容器外等情况，脚本必须判空或改 `document.querySelector`。
7. **PDF 逐行揭示**：`@media print` 要让答案层 `opacity:1`、`display` 恢复，否则 PDF 缺答案。
8. **grid 溢出**：容器加 `grid-template-rows: minmax(0,1fr)`，并覆盖模板的 `.s-main > *:first-child{margin-top:auto}`。
9. **配对/排序类**：记录已完成顺序的编号（`data-n`），否则 PDF 看不出配对关系。
10. **打印态与屏幕态要分别验证**：屏幕看初始态，PDF 看全展开；两边都过才算完。

---

## 7. 版本

| 版本 | 日期 | 变更 |
|---|---|---|
| v1.0 | 2026-12-04 | 首次成文。基准 = LOOK 1 Unit 8 六课定稿；L1 六环节、L2 七阶段、L3 八阶段 v2.0、L5 七环节、L4/L6 既有定式；视觉 = L2 v8。 |

**变更规则**

- 老师下发新框架 → **先改本文件，再改课件**。
- 只改某一课 → 在该课卡下加日期与变更行，不动其他课。
- 与本文件冲突的历史模板 / README 自动失效。

---

## 附：本包文件

```
look-unit-production/
├── SKILL.md                                  ← 本文件（自包含，可独立使用）
├── README.md                                 ← GitHub 说明与安装
└── references/
    ├── LOOK_Unit_Production_Standard_v1.0.md    完整标准（含 U8 逐页参照）
    ├── LOOK_Slide_Interaction_System_v1.0.md    互动四态与组件
    ├── LOOK_Slides_Visual_Spec_v2.md            视觉规范
    ├── LOOK_Slide_Typography_Spec.md          字号表
    ├── LOOK_Reading_Structure_v1.0.html           L2 结构图（页面版）
    └── LOOK_Phonics_Structure_v2.0.html           L3 结构图（页面版）
```
