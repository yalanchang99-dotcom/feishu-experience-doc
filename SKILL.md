---
name: feishu-experience-doc
description: 沉淀对话经验为飞书知识库文档。当用户说「经验」时触发：提取当次对话的「问题→解决→机制」，按固定骨架与黄色高亮规范成文，用 lark-cli 创建并挂载到指定 wiki 节点，完成后把链接发给用户。
---

# 经验沉淀文档（Feishu Experience Doc）

## 核心定位

把对话中跑通的一次「发现问题 → 找到解法 → 沉淀机制」固化为一篇飞书知识库文档，形成可分享、可系列化的经验库。适用于用户以触发词「经验」发起的沉淀请求；不适用于普通周报、会议纪要或长篇教程（那些是别的体裁）。

文档全部通过 `lark-cli`（lark-doc / lark-wiki 技能链路）创建，正文遵循一套固定骨架与标注规范，保证同系列文档风格一致。

---

## 触发场景

- 用户说「经验」「沉淀一下」「把这次做成文档」等，意图是把当前对话的问题与解法沉淀成文；
- 用户说「记到知识库」「发到小雅实操」，且当次对话确有「问题→解决→机制」完整链路；
- 用户给出一个已命名的机制（如「跨任务记忆共享机制」），要求为其建立独立文档。

不触发：纯问答、一次性操作指令、用户只要口头总结不要文档。

---

## 工作流

### Step 1：取材——从当前对话提取三要素

从对话中提取并逐条确认（素材不全时先追问，不要臆造）：

1. **问题**：遇到了什么现象（第一人称，具体动作与后果）；
2. **解决**：做了什么改动、改了哪个文件/配置/机制；
3. **机制**：值得命名的约定或方法（如有名字，全文沿用该名）。

同时盘点可用素材：对话中是否已产出示意图（HTML/PNG）、表格数据、结论金句。

### Step 2：命名与挂载点解析

- 文档标题固定格式：`经验｜<主题>`，主题用机制名或最短概括（例：`经验｜跨任务记忆共享机制`）；
- 挂载点：读取本技能目录下 `config.local.md`（含 `PARENT_NODE_TOKEN` / `SPACE_ID`）；
- 若 config 缺失或用户给了新的 wiki 链接：`lark-cli wiki +node-get --node-token '<wiki_url>' --as user --format json` 解析出 `space_id` 与 `node_token`，并回写 `config.local.md`。

### Step 3：成文——init-draft 并撰写 XML

```bash
lark-cli docs +script --command init-draft --presentation-decision '<完整JSON>' --format json
```

`presentation_decision` 的 `visual_plan.blocks` 按实际需要声明（表格无硬性约束；有示意图时声明 `img`）。然后在工作区写出完整 XML，硬性骨架如下：

```xml
<title>经验｜<主题></title>
<p>引言一句：这套机制解决什么问题、学会后得到什么（不写"作为讲师沉淀"类姿态句）</p>
<h1>一、是什么</h1>
<p>问题现象，第一人称；<span background-color="yellow">关键因果短语</span>用黄色高亮</p>
<h1>二、为什么</h1>
<p>根因；结构化对比信息用 table（如多层对比），表头用默认灰</p>
<h1>三、怎么办</h1>
<p>解法动作，含具体文件/配置/路径</p>
<h1>四、机制（<机制名>）</h1>
<ol><li>约定一；</li><li>约定二；</li>…</ol>
<callout emoji="💡" background-color="light-orange" border-color="orange"><p>一句话概括：现象是…根因是…办法是…</p></callout>
<h1>五、机制路径图</h1>  <!-- 有示意图时 -->
<img path="@./diagram.png" caption="<图名>"/>
<hr/>
<p>沉淀人：<名字> ｜ <YYYY 年 M 月 D 日></p>
```

写作红线：节标题不带括号注释；无铺垫句与教学延伸节；高亮标短语不标整段，每节 1–2 处；文内日期用实际日期。

### Step 4：校验并创建挂载

```bash
# 先校验
lark-cli docs +script --command parse --content "@./<draft>.xml" --format json
# assessment.status == passed 才继续
# 再创建（--parent-token 用 Step 2 的节点 token）
lark-cli docs +create --doc-format xml --content "@./<draft>.xml" --parent-token <PARENT_NODE_TOKEN> --as user --format json
```

检查返回：`ok=true` 且 `document.document_id` 存在；warning `4011`（XML 声明头被移除）属正常降级可忽略；其余 warning 必须回查确认。创建后用 `wiki +node-list --parent-node-token <PARENT_NODE_TOKEN>` 确认新节点已挂载，拿到 `node_token`。

### Step 5：配图（可选，仅当 Step 1 盘点出素材）

- 已有本地 PNG：直接在 Step 3 XML 中用 `<img path="@./xx.png"/>`；
- 只有 HTML 源：Chrome headless 截图出 PNG（`--no-sandbox` + 独立 `--user-data-dir`，PIL 自动裁白边）后再引用；
- 创建后补图：`lark-cli docs +media-insert --doc <document_id> --file ./xx.png`（注意传 document_id，不传 /wiki/ URL）。

### Step 6：回查并交付链接

```bash
lark-cli docs +fetch --doc <document_id> --as user --format json
```

核对：标题正确、各节齐全、高亮生效、图片块存在、无空列表残留。全部通过后，把 **wiki 形式链接**（`https://<域名>/wiki/<node_token>`）发给用户，并附一句文档结构摘要。

---

## 输出格式

交付消息固定结构：

```
经验文档已沉淀：《经验｜<主题》>
<wiki 链接>
结构：一、是什么 → 二、为什么（含对比表）→ 三、怎么办 → 四、机制 → 五、机制路径图 → 💡一句话概括
```

文档结构以 Step 3 骨架为准；机制条目数按实际内容 3–6 条。

---

## Gotchas

1. **block_delete 区间必须同父**：h1/p/ol/table 是文档级兄弟节点，li 在 ol 内部。删整节时要把「标题+引导段」（同父区间）与「列表项」（ol 内区间）拆成两次操作，跨容器区间直接报错。
2. **块 ID 一次写操作后全部失效**：每次 block_replace/delete/insert 后必须重新 `docs +fetch --detail with-ids` 拿新 ID；用户可能正在同时编辑，revision 会跳变（实测 50→52），永远以最新 fetch 为准，不要沿用上一轮 ID。
3. **`/wiki/` URL 不能传给 docs +media-insert / +update**：要用 create 返回的 `document_id`（即 obj_token）；wiki 链接只用于最终交付给用户。
4. **黄色高亮用 `<span background-color="yellow">`**：只包短语不包整段；从 HTML 迁移内容时不要带 `text-shadow` 等行内样式，服务端会剥离并可能压暗文字。
5. **create 返回的 warning 要逐条判断**：`4011`（声明头移除）可忽略；涉及资源（img/whiteboard）的 warning 说明该块可能未上传成功，必须 fetch 回查图片块是否存在。
6. **git 发布时脱敏**：`config.local.md` 含真实 space_id/node_token，必须加入 `.gitignore`；公开仓库的 SKILL.md 与 README 一律用 `<PARENT_NODE_TOKEN>` / `<SPACE_ID>` 占位符。
