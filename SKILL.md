---
name: gzh-writer
description: 公众号文章一站式创作：按十万加博主的13段节奏起草 + 公众号HTML适配 + 去AI味改写，输出可直接粘贴到公众号后台的inline HTML。触发词：写公众号、公众号文章、帮我写一篇推文、套模板写、公众号排版、公众号适配、去AI味。适用于把任意话题/素材变成一篇完整的公众号文章。
---

# gzh-writer — 公众号文章一站式创作

把任意话题/素材，按固定 13 段节奏起草正文 → 套模板排版 → 公众号 HTML 适配 → 去 AI 味改写，输出可直接复制到公众号后台的文章。

## 工作流（按顺序执行）

### Phase 1：收素材

用户没给具体话题时，问一句："这篇要写什么主题？有没有真实场景/对话/数据可以用作开头？"

13 段风格强依赖具体素材，不要凭空写。

### Phase 2：列大纲

按 13 段结构写纯文字提纲（每段一行），给用户确认。

### Phase 3：生成 HTML

确认大纲后，套 `assets/template.html` 的样式结构写出完整 HTML。首次使用时询问用户的公众号名、作者名、一句话简介，替换模板中的 `{{占位符}}`。

### Phase 4：公众号适配 + 去 AI 味

对生成的 HTML 做诊断和修复（见下方"适配检查项"和"去 AI 味规则"）。

### Phase 5：自检

逐条过自检清单，确认无误后交付。

---

## 13 段固定结构

每段是一个独立 `<p>`，**一句一段**，中间不要硬塞过渡词。

| # | 角色 | 要点 |
|---|---|---|
| 1-3 | 场景引入 + 抛疑问 | 一句话场景开场，推进一句，再抛一个具体疑问 |
| 4-5 | 反常识 + 案例 | 跟直觉相反的判断，配数据/段子佐证（最多两行） |
| 6-7 | 小反转 + 过渡 | "我以为A，结果是B"认知颠覆，再用画面感切断前文 |
| 8-9 | 加粗黑字 + 红色金句 | 黑色加粗接住过渡，红色金句是全篇核心钩子 |
| 10-11 | 补刀 + 展开 | 平实补充金句逻辑，1-2句展开 |
| 12-13 | 拉回读者 + 结尾暴论 | 从"他"转向"你"给动作，最后一击红色加粗收尾 |

可根据内容分章节，加橙色章节标题（见 HTML 格式部分）。

## 段落长度铁律

- **一句一段**，中文逗号能拆就拆成句号
- 单段不超两行（约40中文字），超了立刻拆
- 段间 `margin:0 0 20px 0`
- 整篇 13 段总字数 400-700 字，靠节奏不靠字数

## 金句写法（第9、13段）

**必须满足**至少两条：
- 反常识：跟读者默认认知相反
- 具体数字：拒绝抽象
- 画面感：能在脑子里出图

**必须避免：**
- 押韵对仗（AI味）
- 排比三连（"是A，是B，是C"）
- "不仅X，更重要的是Y" / "从A到B的飞跃" / "真正的X是Y"
- 大词：赋能、闭环、抓手、分水岭、降维打击
- 心灵鸡汤式收束（"愿你…""我们终将…"）

---

## HTML 输出格式

所有样式 inline，无 `<style>` 块，无 `class`，无 `flex/grid`。套 `assets/template.html` 的结构。

正文段：
```html
<p style="margin:0 0 20px 0;">正文一句话。</p>
```

加粗黑字（第8段）：
```html
<p style="margin:0 0 20px 0;"><strong style="color:#1a1a1a;">加粗顿句。</strong></p>
```

红色金句（第9、13段）：
```html
<p style="margin:0 0 28px 0;"><strong style="color:#dc2626;">红色暴论。</strong></p>
```

橙色章节标题：
```html
<p style="text-align:center;margin:36px 0 4px 0;font-size:20px;font-weight:bold;color:#f97316;">01 标题</p>
<p style="text-align:center;margin:0 0 22px 0;color:#f97316;font-size:14px;letter-spacing:4px;">—</p>
```

原创标签：
```html
<p style="text-align:center;margin:18px 0 28px 0;">
  <span style="display:inline-block;background-color:#000;color:#fff;padding:6px 16px;font-size:15px;font-weight:bold;letter-spacing:1px;">这是{{作者名}}的第 N 篇原创</span>
</p>
```

卡片（福利/引用等）：
```html
<table style="width:100%;border-collapse:separate;border-spacing:0;margin:0 0 28px 0;table-layout:fixed;">
  <tr>
    <td style="background-color:#fdf2f8;border-radius:10px;padding:16px 18px;">
      <p style="margin:0;font-size:14px;color:#3a3a3a;line-height:1.8;">卡片内容</p>
    </td>
  </tr>
</table>
```

---

## 公众号适配检查项

生成 HTML 后必须逐项检查并修复：

| 检查项 | 问题 | 修法 |
|---|---|---|
| `<style>` 块 | 公众号 sanitizer 丢弃 | 全部搬到 `style=""` |
| `display:grid/flex` | 会被剥掉 | 改 `<table>` 单列 |
| `linear-gradient` | 会被剥掉 | 改 `background-color` |
| `background:` 简写 | 部分版本被剥 | 改 `background-color:` |
| `</strong>：` | 冒号被甩到下一行 | 把冒号放进 `<strong>` 内 |
| `<code>` 无 word-break | 长英文溢出 | 加 `word-break:break-all;overflow-wrap:anywhere` |
| SVG 写死宽度 | 窄屏溢出 | 用 `viewBox` + `width:100%;height:auto` |
| 两栏布局 | 公众号会塌 | 改 `<table>` 单列，行间空 `<td>` 当间距 |

## 去 AI 味规则

### 一等（看到就改）

赋能/加持、闭环/打通闭环、抓手/落地/顶层设计、分水岭/里程碑/质的飞跃、赛道/风口/窗口期、降维打击 → 删掉或换具体动词。

### 二等（频繁出现就改）

| 句式 | 处理 |
|---|---|
| 不是X，而是Y | 仅保留具体工程对比用法，升华版全删 |
| 不仅A，更重要的是B | 拆成两句平实陈述 |
| 真正的X是Y | 改成"X在这里指的是Y" |
| 本质上就是/归根结底 | 全篇最多保留1次 |
| 众所周知/不难发现 | 删 |

### 三等（堆多了就改）

心脏/灵魂/大脑/基石/桥梁（比喻）→ 全文最多1-2次。排比三连 → 全文最多1次。生态/心智/认知/维度 → 密集出现就改。

## 术语处理

- 首次出现：中文全名+括号缩写，如"有向无环图（DAG）"
- 后续出现：仍带中文括号注解
- 开发者常识词（JSON/HTTP/API/SDK）不用注解

---

## 自检清单（生成后必过一遍）

- [ ] 一句一段？有没有超两行的段？
- [ ] 第9、13段反常识+具体+不押韵？
- [ ] 有没有"不是…而是…""真正的""不仅…更""赋能""闭环""分水岭"？
- [ ] 有没有押韵对仗的金句？
- [ ] 结尾是鸡汤还是具体观察？
- [ ] 无 `<style>` 块、无 grid/flex/gradient？
- [ ] 无 `</strong>：` 冒号换行问题？
- [ ] `<table>` 有 `table-layout:fixed`？
- [ ] 无 `background:` 简写？

## 不要做

- 不要为了凑13段硬塞内容，没东西写就跟用户讨论
- 不要把"反转"写成"对比"，反转是认知颠覆
- 不要主动加 emoji
- 不要在金句里玩对偶，"A不B，C不D"本身就是AI味
- 不要在结尾喊口号
- 不要默认大改，先诊断再修
- 金句全篇不超过3条，多了稀释
