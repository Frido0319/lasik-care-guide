# 近视手术注意事项单页 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 制作一份清新温柔风的近视手术女生全流程注意事项单页 HTML，部署到 GitHub Pages 公网可访问。

**Architecture:** 单文件 `index.html`，内联 CSS + 内联 SVG，零 JS、零外部依赖。视觉由 hallmark skill 的 Bloom 温柔主题落地，文案经 humanizer 润色，部署到 `Frido0319/lasik-care-guide` 的 GitHub Pages。

**Tech Stack:** 纯 HTML5 + CSS3（无框架、无构建）。部署用 `gh` CLI。

## Global Constraints

- 单文件 `index.html`，**零外部请求**：字体用系统字体栈，图标用内联 SVG，不引 CDN
- 纯静态，**不加任何 JavaScript**
- 内容源：`docs/superpowers/specs/2026-08-13-lasik-care-design.md` §4 内容大纲（6 阶段 + 提醒横幅 + 免责声明），条目不得随意增删
- 视觉：奶白纸底 `#FFFAF6`；6 阶段马卡龙色 `#F9DAD5 / #F7E8DC / #F5E3CF / #E8E2F4 / #DCEAE0 / #DCE7F0`；文字主色 `#3D3A38`；强调 `#E8A8A0`；卡片圆角 16px；行距 1.8
- 移动端（375px）单列、桌面端两栏，无横向滚动
- 页面必须含免责声明「具体请以你的主刀医生医嘱为准」
- 部署仓库名 `lasik-care-guide`，账号 `Frido0319`

---

### Task 1: hallmark 生成 index.html 页面主体

**Files:**
- Create: `index.html`（单文件，内联 `<style>` + 内联 `<svg>`）

**Interfaces:**
- Consumes: 设计文档 `docs/superpowers/specs/2026-08-13-lasik-care-design.md` 的 §3 结构 + §4 内容 + §5 视觉
- Produces: `index.html` 完整页面，后续任务只在其上做文案润色与质检，不改结构

- [ ] **Step 1: 读取 hallmark skill 规则**

读取 `/home/ubuntu20/.claude/skills/hallmark/SKILL.md`，按其 Design flow 执行（pre-flight 为全新空目录，跳过；genre 默认 editorial；主题选 Bloom 温柔系）。

- [ ] **Step 2: 按 §5 视觉规范生成完整页面**

生成 `index.html`，必须包含：
- `<head>`：`<meta charset="utf-8">`、`<meta name="viewport" content="width=device-width, initial-scale=1">`、`<title>近视手术后，好好照顾自己</title>`
- HERO：大标题 + 副标题「全流程恢复指南 · 术前到长期」+ 温柔渐变背景
- 吸顶导航：6 个锚点（`#pre` `#day0` `#day1` `#week1` `#month1` `#longterm`）
- 6 张分阶段卡片，内容逐条来自设计文档 §4（每条前有 ✓ 圆点）
- 每阶段卡片配内联 SVG 图标 + 马卡龙底色（按顺序对应 6 色）
- 每阶段末尾一句温柔鼓励语
- ⚠ 关键提醒横幅（不揉眼 / 眼睛不进水 / 别漏停眼药 / 异常立即就医）
- 底部免责声明「具体请以你的主刀医生医嘱为准」
- 色板 / 字体栈 / 圆角 / 行距严格按 Global Constraints

- [ ] **Step 3: 验证 HTML 合法 + 无外部依赖**

运行：
```bash
cd "/home/ubuntu20/桌面/project/Github仓库/近视手术注意事项" && python3 -c "
import html.parser, sys
class P(html.parser.HTMLParser): pass
P().feed(open('index.html').read()); print('HTML 解析 OK')"
```
同时 `grep -cE 'https?://|src=' index.html` 应输出 0（无外部请求）。

- [ ] **Step 4: 本机起服务肉眼检查**

```bash
cd "/home/ubuntu20/桌面/project/Github仓库/近视手术注意事项" && python3 -m http.server 8000 &
```
浏览器打开 `http://localhost:8000`，确认 HERO/导航/6 卡片/横幅/免责声明全部渲染，视觉为温柔风。

- [ ] **Step 5: Commit**

```bash
cd "/home/ubuntu20/桌面/project/Github仓库/近视手术注意事项" && git add index.html && git commit -m "feat: hallmark 生成近视手术注意事项单页

Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

### Task 2: humanizer 润色文案

**Files:**
- Modify: `index.html`（仅 `<body>` 内可见文本，不动结构/样式）

**Interfaces:**
- Consumes: Task 1 生成的页面
- Produces: 文案自然化的页面，结构类名不变

- [ ] **Step 1: 读取 humanizer 规则**

读取 `/home/ubuntu20/.claude/skills/humanizer/SKILL.md`，按其去 AI 味规则评估文案。

- [ ] **Step 2: 逐段润色可见文案**

对 HERO、6 阶段条目、提醒横幅、免责声明的**中文可见文本**做去 AI 味处理：去掉模板腔（"此外""值得注意的是""确保"等）、让语气像人写的、保留医学准确性、不改变任何注意事项的事实内容。

- [ ] **Step 3: 复核润色未改事实**

对照设计文档 §4，逐条确认 6 阶段条目的事实点未因润色而丢失或歪曲。

- [ ] **Step 4: Commit**

```bash
cd "/home/ubuntu20/桌面/project/Github仓库/近视手术注意事项" && git add index.html && git commit -m "style: humanizer 润色文案去AI味

Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

### Task 3: 响应式与视觉微调

**Files:**
- Modify: `index.html`（`<style>` 内）

**Interfaces:**
- Consumes: Task 2 文案润色后的页面
- Produces: 响应式完整的页面

- [ ] **Step 1: 加移动端媒体查询**

在 `<style>` 内加 `@media (max-width: 768px)`：卡片改单列、导航横向可滚动或收为紧凑条、字号适当缩小；保证 375px 下 `document.documentElement.scrollWidth <= innerWidth`。

- [ ] **Step 2: 检查 4 个宽度**

用浏览器开发者工具或截图验证 375 / 768 / 1440 / 1920 四档：无横向滚动、无两行可点击文本（导航/按钮）、卡片不重叠。

- [ ] **Step 3: 视觉细节核对**

核对卡片圆角 16px、柔和阴影、留白、马卡龙分色顺序正确（浅粉→奶油→浅杏→浅紫→浅绿→浅蓝）。

- [ ] **Step 4: Commit**

```bash
cd "/home/ubuntu20/桌面/project/Github仓库/近视手术注意事项" && git add index.html && git commit -m "style: 响应式与视觉细节微调

Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

### Task 4: code-review 质检

**Files:**
- Modify: `index.html`（按审查结果修复）

**Interfaces:**
- Consumes: Task 3 的页面
- Produces: 审查通过、无缺陷的页面

- [ ] **Step 1: 读取 code-review skill**

读取 `/home/ubuntu20/.claude/skills/code-review/SKILL.md`，按其流程审查 `index.html`。

- [ ] **Step 2: 审查并修复**

审查点：HTML 语义（`<nav>` `<section>` `<h1>-<h6>` 层级）、CSS 是否有冗余/冲突、颜色对比度（文字 `#3D3A38` 在 `#FFFAF6` 上对比度达标）、锚点链接是否对应正确 `id`、有无空链接。

- [ ] **Step 3: 修复后复检 + Commit**

```bash
cd "/home/ubuntu20/桌面/project/Github仓库/近视手术注意事项" && git add index.html && git commit -m "fix: code-review 质检修复

Co-Authored-By: Claude <noreply@anthropic.com>"
```

---

### Task 5: 本地验证（对应 spec §9）

**Files:**
- 无改动，仅验证

- [ ] **Step 1: 逐条核对 spec §9 验证标准**

```bash
# 1. 单文件、无外部请求
cd "/home/ubuntu20/桌面/project/Github仓库/近视手术注意事项" && ls index.html && grep -cE 'https?://|src=' index.html
# 2. 6 阶段内容齐全
grep -cE 'id="(pre|day0|day1|week1|month1|longterm)"' index.html
# 3. 含免责声明
grep -c '主刀医生' index.html
# 4. 含关键提醒横幅
grep -c '别揉' index.html
```
四项输出均应 >0，无外部请求项应为 0。

- [ ] **Step 2: 确认通过后结束**

若任一项不满足，回到对应任务修复后重验。

---

### Task 6: 部署 GitHub Pages

**Files:**
- Create: `README.md`（项目与部署说明）
- 远端：`Frido0319/lasik-care-guide`

**Interfaces:**
- Consumes: Task 5 验证通过的 `index.html`
- Produces: 公网可访问的 `https://Frido0319.github.io/lasik-care-guide/`

- [ ] **Step 1: 写 README.md**

简短说明页面用途 + 部署方式 + 免责声明提示。

- [ ] **Step 2: 本地提交 + 创建远端仓库**

```bash
cd "/home/ubuntu20/桌面/project/Github仓库/近视手术注意事项" && git add README.md && git commit -m "docs: 部署说明

Co-Authored-By: Claude <noreply@anthropic.com>" && \
gh repo create lasik-care-guide --public --source . --remote origin --push
```

- [ ] **Step 3: 启用 GitHub Pages**

```bash
gh api -X POST repos/Frido0319/lasik-care-guide/pages -f "source[branch]=main" -f "source[path]=/" --silent
```
若返回已存在则用 `gh api -X PUT` 更新。等待 1-2 分钟构建。

- [ ] **Step 4: 验证部署**

```bash
curl -sI "https://Frido0319.github.io/lasik-care-guide/" | head -1
```
期望 `HTTP/2 200`。

- [ ] **Step 5: 给用户交付 URL**

输出最终地址 `https://Frido0319.github.io/lasik-care-guide/`，告知可分享。
