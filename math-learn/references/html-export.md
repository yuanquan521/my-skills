# 离线单文件 HTML 学习单落地规范

查阅时机：**默认在完成单题解析、多题/错题汇总或知识点梳理后立即读取并执行本规范**（仅在互动陪学问答阶段或用户明确要求纯文字回复时跳过）。

---

## 1. 路径、命名与基础底线

- **默认保存目录**：一律保存至 **`/Users/chengwei/Downloads/`**（即 `~/Downloads/`）；仅当用户明确指定其他路径时写入指定路径。
- **文件名规范**：
  - 单题：`小学数学-<核心模型或主题>解析.html`（如 `/Users/chengwei/Downloads/小学数学-火车过桥行程问题解析.html`）。
  - 多题 / 错题汇总：`小学数学-错题解析汇总-<日期或主题>.html`。
  - 知识点与例题合集：`小学数学-<学段或专题>重难点整理.html`。
  - 同名防覆盖：若目标文件已存在，在扩展名前追加 `-2` 或时间戳（如 `-20261127-1605`）。
- **离线自包含**：所有 CSS、内联 JS、内联 SVG 和原题图片（Base64 Data URI）全部内嵌在单个 `.html` 文件内，零外部 CDN 依赖，断网可直接打开与打印。
- **纯文本数学符号**：延续 [SKILL.md](../SKILL.md) 第 1 节规范，零 LaTeX 源码。

---

## 2. 导出路由优先级

1. **优先方案：自包含单文件 HTML 模板（直接生成）**
   - 当需要**点击展开答案交互**、**大字号/大图示/宽版面阅读体验**、**知识点梳理 + 例题、多题汇总、错题本、变式练习学习单**，或纯净 A4 打印版时，**直接按第 3 节规范生成自包含单文件 HTML**，不再默认路由到固定窄栏的 `answer-me-with-html`（`am.mjs`）。
2. **可选方案：联动 `answer-me-with-html`（`am.mjs`）**
   - 仅当用户明确偏好 `answer-me-with-html` 侧边大纲风格，或题目核心需要其现成统计图 DSL（`chart bar/line/pie`、`flow LR`）且不要求点击展开答案与宽版大字排版时选用（见第 4 节）。

---

## 3. 优先方案：点击展答案 + 大字大图宽版面 HTML 规范

### 3.1 交互规范：点击才展示答案（默认隐藏）

- **适用场景**：知识点梳理 + 例题、多题汇总、错题本、举一反三变式练习等需要孩子先独立思考再对答案的场景（以及用户要求隐藏答案时）。
- **原生折叠组件（零外部依赖）**：每道题的思路、解析与答案默认折叠，使用原生 `<details class="answer-box">`：
  ```html
  <details class="answer-box">
    <summary>点击查看思路与答案</summary>
    <div class="answer-body">
      <!-- 分步思路、解析配图、验算与最终答案 -->
      <p class="final-ans">答案：<code>...</code></p>
    </div>
  </details>
  ```
- **顶部批量控制工具栏**：顶部放置「全部展开答案 / 全部收起」两个按钮，配极简内联 `<script>` 控制所有 `details.answer-box` 的 `open` 状态；多模块/多知识点页面同时提供顶部快捷锚点导航（`.quick-nav`）。
- **题图防剧透原则**：题干区的配图（几何图形、线段图、示意图）**只标注原题印刷已知条件**，不在题图中提前画出辅助线、推导中间量或答案数据；辅助线割补图、推导演示图放在展开后的 `.answer-body` 解析区内。

### 3.2 版面、字号与大图示参数

面向小学生与家长同屏阅读，遵循**宽版面少留白 · 大字号 · 大图示**标准：

| 维度 | 桌面 / 平板浏览器标准 | A4 打印（`@media print`） |
|---|---|---|
| 阅读容器 `.page` | `width: 100%; max-width: 1400px–1560px; margin: 0 auto; padding: 20px 24px 56px;`（不限制在 `860px` 窄栏） | `max-width: none; padding: 0;` |
| 基准正文 `html, body` | `font-size: 22px–24px; line-height: 1.75–1.8;` | `font-size: 14px;`（节省纸张） |
| 顶部标题 `h1` | `32px–34px` | 随基准缩放 |
| 章节 / 知识点标题 `h2` | `26px–28px` | 随基准缩放 |
| 题目正文 `.question` | `24px–25px`，`font-weight: 600` | 随基准缩放 |
| 辅助提示 / 选项 / 表格 / 导航 / 按钮 / 展开栏 | **不低于 `20px`**（推荐 `20px–23px`） | 隐藏 `.toolbar-actions`、`.quick-nav` |
| 内联 SVG 示意图 | 常规 `width="480"`–`660"`，配 `style="max-width: 100%; height: auto"` 自适应，线条与字号清晰 | 自适应不裁切 |
| 多卡片并排对比（如多种算理想法 `.idea-grid`） | 优先 **2 列宽网格**（`grid-template-columns: repeat(2, minmax(0, 1fr))`），窄屏 `@media (max-width: 720px)` 自动切单列，避免挤压缩小图示 | 自动适配列宽 |

### 3.3 暖白纸面视觉与 A4 打印规则

- **视觉配色**：暖白背景 `#FAF9F6`、纯白卡片 `#FFFFFF`（边框 `#E5E7EB`）、深灰正文 `#1F2937`、主强调深蓝 `#1D4ED8`、折叠答案栏浅蓝 `#EFF6FF` + 边框 `#BFDBFE`、易错警示框浅红底 `#FEF2F2` + 左侧红条 `#DC2626`、关键算式 `<code>` 浅灰底 `#F3F4F6` 加粗。
- **原题图片内嵌**：本地原题照片转为 Base64 Data URI（`<img src="data:image/...;base64,...">`），保证单文件转发可离线显示。
- **A4 打印规则**：内置 `@page { size: A4; margin: 12mm; }` 与 `@media print`（白底 `#FFFFFF`、`font-size: 14px`、隐藏 `.toolbar-actions, .quick-nav`、移除卡片阴影、关键卡片加 `break-inside: avoid` 防跨页截断；若用户需要“先做后对答案”的纸质打印版，将答案区设 `break-before: page`）。

### 3.4 核心结构参考片段

```html
<style>
* { box-sizing: border-box; }
html, body {
  margin: 0; padding: 0; background: #FAF9F6; color: #1F2937;
  font-family: -apple-system, BlinkMacSystemFont, "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif;
  font-size: 24px; line-height: 1.8;
}
.page { width: 100%; max-width: 1500px; margin: 0 auto; padding: 20px 24px 56px; }
.toolbar { display: flex; flex-wrap: wrap; align-items: center; justify-content: space-between; gap: 16px; padding-bottom: 18px; margin-bottom: 20px; border-bottom: 2px solid #E5E7EB; }
.toolbar h1 { margin: 0; font-size: 34px; color: #111827; }
.btn { cursor: pointer; border-radius: 10px; padding: 12px 22px; font-size: 20px; font-weight: 600; border: 1.5px solid #D1D5DB; }
.btn-primary { background: #1D4ED8; color: #FFFFFF; border-color: #1D4ED8; }
.btn-secondary { background: #FFFFFF; color: #374151; }
.card { background: #FFFFFF; border: 1px solid #E5E7EB; border-radius: 16px; padding: 28px 30px; margin-bottom: 26px; break-inside: avoid; }
.card h2 { margin: 0 0 16px; font-size: 28px; color: #111827; }
.question { margin: 8px 0 14px; font-size: 25px; font-weight: 600; }
.idea-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 16px; margin: 16px 0; }
@media (max-width: 720px) { .idea-grid { grid-template-columns: 1fr; } }
details.answer-box { margin-top: 16px; border: 2px solid #BFDBFE; border-radius: 12px; background: #EFF6FF; overflow: hidden; }
details.answer-box summary { cursor: pointer; list-style: none; padding: 15px 22px; font-weight: 700; font-size: 22px; color: #1D4ED8; display: flex; align-items: center; gap: 10px; user-select: none; }
details.answer-box summary::-webkit-details-marker { display: none; }
details.answer-box summary::before { content: "▶"; font-size: 16px; transition: transform 0.15s; }
details.answer-box[open] summary::before { transform: rotate(90deg); }
details.answer-box[open] summary { border-bottom: 2px solid #DBEAFE; }
.answer-body { padding: 20px 26px 22px; background: #FFFFFF; font-size: 23px; }
.final-ans { margin-top: 16px; padding: 12px 20px; border-radius: 10px; background: #EFF6FF; color: #1E40AF; font-size: 24px; font-weight: 700; }
.warn-box { background: #FEF2F2; border-left: 5px solid #DC2626; border-radius: 10px; padding: 16px 22px; margin: 14px 0; }
code { font-family: ui-monospace, SFMono-Regular, Menlo, monospace; background: #F3F4F6; padding: 2px 8px; border-radius: 6px; font-size: 0.95em; font-weight: 600; color: #111827; }
@page { size: A4; margin: 12mm; }
@media print {
  body { background: #FFFFFF; font-size: 14px; }
  .page { max-width: none; padding: 0; }
  .toolbar-actions, .quick-nav { display: none; }
  .card { box-shadow: none; border-color: #D1D5DB; }
}
</style>
...
<div class="toolbar-actions">
  <button type="button" class="btn btn-primary" onclick="toggleAll(true)">全部展开答案</button>
  <button type="button" class="btn btn-secondary" onclick="toggleAll(false)">全部收起</button>
</div>
...
<script>
function toggleAll(open) {
  document.querySelectorAll('details.answer-box').forEach(function(el) { el.open = open; });
}
</script>
```

---

## 4. 可选方案：联动 `answer-me-with-html` 渲染

仅当命中第 2 节可选条件时，按以下顺序探测 `am.mjs`：

1. `<math-learn-dir>/../answer-me-with-html/scripts/am.mjs`
2. `~/.gemini/config/skills/answer-me-with-html/scripts/am.mjs`、`~/.agents/skills/answer-me-with-html/scripts/am.mjs`、`~/.claude/skills/answer-me-with-html/scripts/am.mjs`、`~/.codex/skills/answer-me-with-html/scripts/am.mjs`
3. 全局命令 `am`

- **推荐 Frontmatter**：`template: doc`、`theme: paper`、`lang: zh`、`style: off`（避免短句检查截断完整推导），显式 `-o "/Users/chengwei/Downloads/小学数学-<核心模型或主题>解析.html"` 输出。
- **`$` 转义防坑**：`answer-me-with-html` 会把成对 `$` 解析为数学公式界定符，若题干含美元金额（如 `$5`），写作“5 美元”或转义为 `\$5`。
- **常用组件搭配**：原题图 `![说明](/abs/path.png)` + `kv cols=2`、数值对比用 `chart bar/line/pie`、几何与线段图用内联 `svg`、头号陷阱用 `callout err`、通用步骤用 `flow LR`。
- **报错重跑**：若返回 `✗ L<line>` 与 `draft: <path>`，修正报错行后用 `node "<am.mjs>" render "<draft-path>" -o "<目标路径>"` 重渲染。

---

## 5. 预览与交付

- **预览方式**：需要打开预览时，使用系统默认浏览器打开（macOS 执行 `open "<绝对路径>"`），严禁使用 Agent 内置浏览器。（若选用 `am.mjs` 且其已自动打开页面，不重复执行 `open`。）
- **最终回复**：在对话中简洁给出**最终答案/核心结论、题眼或错因摘要**以及可点击 `file://` 文件链接，不在对话中粘贴 HTML 源码。
