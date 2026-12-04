# LOOK 单元课件生产技能（look-unit-production）

National Geographic **LOOK** 教材单元六课（Lesson 1–6）互动课件的生产标准与工作流。
目标：**换一台电脑，只要装上这个仓库，就能产出同样质量的课件。**

基准版本：LOOK 1 Unit 8 "On the Farm" 六课定稿（2026-12-04）。

---

## 里面有什么

```
look-unit-production/
├── SKILL.md                                 主文件：六课框架卡 + 通用标准 + 流程 + 验收 + 工程坑
├── README.md                                本文件
└── references/
    ├── LOOK_Unit_Production_Standard_v1.0.md    完整标准（含 U8 逐页参照）
    ├── LOOK_Slide_Interaction_System_v1.0.md    互动四态与组件
    ├── LOOK_Slides_Visual_Spec_v2.md            视觉规范
    ├── LOOK_Slide_Typography_Spec.md          字号表
    ├── LOOK_Reading_Structure_v1.0.html           L2 阅读结构图
    └── LOOK_Phonics_Structure_v2.0.html           L3 拼读结构图
```

**不含**：图片素材、视频、具体单元的构建脚本。它们属于单元项目目录，换机器时单独带。

---

## 安装（新电脑）

```bash
git clone <your-repo-url> ~/look-unit-production

# 装进技能目录
cp -R ~/look-unit-production ~/.workbuddy/skills/look-unit-production

# 或软链（改仓库即生效）
ln -s ~/look-unit-production ~/.workbuddy/skills/look-unit-production
```

装好后在会话里说：

> 用 look-unit-production 给 LOOK1 Unit 9 做 Lesson 1，教材页 p.92–93。

---

## 六课框架速查

| 课 | 课型 | 页数 | 结构 |
|---|---|---|---|
| L1 | 词汇 + 语法 + 句型 | 15 | 六环节：教学目标 → 导入 → 词汇语法 → 游戏 → 独立输出 → 复习 |
| L2 | 阅读 | 15 | 七阶段：目标 → Before → 逐段读(P4–P7) → 信息组织 → 语言聚焦 → 输出 → 复习 |
| L3 | 拼读 + 歌谣 | 15 | 八阶段：目标 → 热身 → I do/We do/You do → Guided → 独立 → 应用 → Transfer → 复习 |
| L4 | 视频听力 | 15 | 定式：Picture Walk → Mission → First Watch → Second Watch×4 → Organize → Connect → Your Turn → Game → Transfer |
| L5 | 写作 | 15 | 七环节：目标 → 导入 → 词汇+游戏 → 句子+游戏 → 导图整合 → 独立写作 → 总结 |
| L6 | 复习 + 测评 | 7（4 为最小） | Round 1–4 + 故事 3 页 |

**页数可变，环节不可变。** 装不进就报冲突 + 给最小方案，等确认。

---

## 核心原则（先记住这五条）

1. **内容先于形式**：规格（页序 + 每页任务 + 上屏语言）确认后才动版式。
2. **框架不可动**：只往框架里填内容、加互动，不另起 CSS 类、不改页序。
3. **屏幕零废话**：不放讲师台词、操作提示、流程带；只留场景 + 核心语言。
4. **教师点击驱动**：答案不预置，点击才给；不 autoplay。
5. **旧版不归档**：新版定稿后旧文件移走，不堆 `_versions/`。

---

## 视觉基准（一页记住）

- 1920×1080，标题 56 / 副标 27 / kicker 20 / 页码圆 100，Fredoka 800
- 卡片：白底 22 圆角 + `0 14px 30px rgba(14,42,78,.10)`
- 奶油面板 `#FFF8E4` + 10px 橙条 `#E87519`
- 语义色：Coral 词/语法 · Orange 答案 · Blue 句型 · Green 归类 · Yellow 发现
- 可见文字纯英文：零 CJK、零 emoji、零 IPA

---

## 怎么生产一课（最短路径）

1. 读教材页 + TR，确认词汇/句型/拼读目标。
2. 写规格：页序 + 每页任务 + 互动 + 上屏语言 → **交老师确认**。
3. 套本仓库对应课型卡定结构。
4. 套视觉基准写页源与互动。
5. 构建 → 机检（页数/溢出/文字/图片）。
6. 导出讲评 PDF，核文本层（页数、零 CJK）。
7. 逐页看截图，修图文关系。
8. 交付：软链 + 双检 + 清中间件 + 移走旧版。

---

## 版本

| 版本 | 日期 | 说明 |
|---|---|---|
| v1.0 | 2026-12-04 | 首次成文，基准 = LOOK 1 Unit 8 六课定稿 |

变更规则：老师下发新框架 → 先改本仓库，再改课件；单课变更只动该课卡。

---

## 建议的 .gitignore

```gitignore
.DS_Store
_tmp*/
*.pdf
*.mp4
*.b64
node_modules/
```
（PDF 若是交付物，按需保留；几百 MB 的视频不要进仓库。）
