---
title: "Raw 进，Wiki 出：用 Claude Code 把科研文献编译成知识库"
date: 2026-10-24
categories: ["ai-agent"]
tags:
- Claude Code
- Obsidian
- 知识管理
- 科研文献
- MinerU
- 个人知识库
description: "不建向量库、不依赖 Obsidian 插件：用 Raw/wiki 分层、命令流水线与索引优先检索，把论文、文章和 Protocol 编译成可重建的科研知识库。"
---

{{< callout type="error" emoji="🤖" >}}
**AI 使用声明**：本文的大纲由作者确定，AI 工具（Claude 与 DeepSeek）辅助完成初稿起草与格式整理。作者已审校本文全部内容，并对准确性承担最终责任。
{{< /callout >}}

我电脑里曾经有三个平行的"知识库"：一个装论文 PDF 的文件夹，一个存实验 Protocol 的 Obsidian 库，还有一个永远翻不完的浏览器收藏夹。它们的共同点是——收藏的时候觉得自己赚了，要用的时候一个都找不到。

问题从来不在"读"，而在"整理"。给文献打标签、建双链、写摘要，这些事情价值很高，但重复且枯燥，最后一定会输给"先存着再说"。

后来我换了一个思路：不让 Claude 陪我聊天，让它当编译器。我只负责把材料丢进 `Raw/`，它负责把材料编译成结构化的 `wiki/`。这个思路来自 Andrej Karpathy 公开的一套 LLM + Markdown 知识库方法：不建向量数据库，不搭 RAG，直接让模型读写 Markdown 文件。中文互联网上那篇《分享我的经验：基于 LLM + Obsidian 搭建 AI知识库》把它总结成"知识编译器"，并补上了提示词和物理隔离的细节。我按自己的科研场景改造了一版，跑了半年多。

这篇文章讲三件事：这套库现在长什么样、科研论文怎么进去和怎么被检索、以及我为什么没有把它做成 RAG，也没有把 Obsidian 插件当主力。它不是从零教程，而是一份运行后的架构复盘；文末会给一个最小起步方案。

<!--more-->

## 一、 先界定：这不是 RAG，也不是"AI 笔记"

### 1. 三层职责

这套系统里只有三种角色：

- `Raw/`：人收集的原始材料，**只读**。论文、网页文章、试剂说明书、SOP 都放这里。
- `wiki/`：AI 编译出来的产物，**可重建**。来源摘要、概念条目、索引都在这里。
- `output/`：运行时产物。问答记录、健康检查报告、文章草稿。

最重要的不是目录名，而是这条边界：**`Raw/` 是事实源，`wiki/` 是构建产物。** 如果哪天 AI 输出质量崩了，你可以把 `wiki/` 整个删掉，重新从 `Raw/` 编译一遍。原始材料永远不会被编译过程污染。

这和那篇知乎文章里的"文件夹物理隔离"是同一个想法，只是我把隔离线画在 `Raw/` 和 `wiki/` 之间，而不是 `sources/` 和 `wiki_by_llm/` 之间。

### 2. 和 RAG 的区别

它看起来像 RAG，但检索单元完全不同。

| 维度 | 常见 RAG | 这套系统 |
|------|----------|----------|
| 检索单元 | 文本切片 + 向量 | 概念条目 + 来源摘要 + 索引 |
| 基础设施 | 向量库、embedding、切片参数 | 纯 Markdown + grep |
| 更新方式 | 重新索引 | 文件改完即生效 |
| 可解释性 | 相似度分数 | 每一步都能指出具体文件 |
| 适用规模 | 数万篇以上 | 数十到数百篇 |

RAG 的核心问题是"从大量文本里找回相关片段"；个人科研库的核心问题是"我知道自己存过什么，但找不到它在哪"。后者更像图书馆的目录，而不是搜索引擎。目录不需要向量，它需要**稳定的命名、摘要和交叉链接**。

### 3. 这套方法的来源与我的改动

"知识编译器"这个比喻来自知乎那篇文章。它最值钱的两句话是：

> 你很少需要直接去编辑 Wiki 里的节点，那已经是 LLM 肆意驰骋的地盘了。

> 再说一遍那个铁律：LLM 写，你只管看。

我保留了这两个原则，但做了三处改造：

1. **把 `Raw/` 设成绝对只读**，连格式清洗都必须通过 `/ingest`，避免"顺手改一下"导致源头不可信。
2. **加了一份强制的检索协议**，规定 Agent 必须先读索引、再 grep、最后精读，禁止全库暴力扫描。
3. **把流程拆成四个命令**，让"清洗"和"理解"分开，出错时能定位到具体阶段。

## 二、 架构总览：三层目录与一份"运行时宪法"

### 1. 数据流

```text
Personal Knowledge Base/
├── Raw/                    人类收集，只读
│   ├── papers/             论文 PDF + 提取后的 Markdown
│   ├── articles/           网页文章
│   ├── protocols/          试剂/仪器说明书、SOP
│   └── misc/
│
├── wiki/                   AI 编译产物，可重建
│   ├── summaries/          一来源一摘要
│   ├── concepts/           一概念一文件
│   └── indexes/            All-Sources.md / All-Concepts.md
│
├── output/                 查询、体检、草稿
├── brain/profile.md        写作风格与兴趣
├── templates/              summary / concept 模板
└── CLAUDE.md               运行时规则
```

编译链路是单向的：

```text
Raw/ ──/ingest──▶ 规范源文件（status: uncompiled）
                     │
                     ▼
                 /compile
                     │
      ┌──────────────┼──────────────┐
      ▼              ▼              ▼
 summaries/      concepts/      indexes/
      └──────────────┴──────────────┘
                     │
          ┌──────────┴──────────┐
          ▼                     ▼
       /query                 /lint
          │                     │
     output/qa/           output/health/
```

### 2. 写权限的边界

这个架构里最重要的是写权限，而不是目录名：

- `Raw/` 只由人和 `/ingest` 写，编译过程永远不覆盖原文；
- `wiki/` 只由 `/compile` 写，人只读；
- `output/` 只由 `/query`、`/lint`、`/blog` 写，属于运行时产物；
- `brain/` 由人维护，给 Agent 提供写作风格和研究兴趣的上下文。

边界清楚之后，目录叫什么反而不重要。

### 3. CLAUDE.md 与检索协议

`CLAUDE.md` 不是写给人看的项目说明，而是 Agent 每次会话都会加载的"运行时宪法"。它只有 46 行，但有几条是硬的。

最重要的是 Query Protocol：

```text
1. Read the indexes first — wiki/indexes/All-Concepts.md and All-Sources.md
2. Grep for keywords — search wiki/concepts/ and wiki/summaries/
3. Read matched files — only the files that grep finds
4. Answer with citations — use [[wikilinks]] to cite sources
5. Never fabricate — if the vault lacks info, say so
```

下面还列了四条禁止行为：

- 不允许启动 Explore/Agent 子代理去"扫描"或"列出"知识库目录；
- 不允许用 Glob 手动遍历目录；
- 不允许不查库、直接凭常识回答知识库相关问题；
- 不允许用"目录清单"冒充答案。

为什么要写得这么死？因为 LLM 的默认行为是"尽量帮你多看一点"。在一个有 300 多个 Markdown 文件的库里，这种勤快会变成灾难：上下文被无关文件占满，真正相关的几条反而被淹没。**先索引、再 grep、最后精读**，本质上是在用文件系统模拟一个可审计的检索器。

### 4. 当前规模

截至 2026-10，这个库的实际体量：

| 区域 | 数量 |
|------|------|
| `Raw/` 总文件 | 207 |
| 其中论文 | 21（6 个 PDF + 15 个已提取 Markdown） |
| 其中网页文章 | 25 |
| 其中 Protocol / 说明书 | 159 |
| `wiki/` Markdown | 313 |
| 概念条目 | 157（其中约 66 个是 stub） |
| 来源摘要 | 154（66 个顶层摘要 + 88 个 protocol 转储） |

它不算大，但已经足够验证一个判断：**个人科研知识库的瓶颈不是存储，而是命名和检索纪律。**

## 三、 命令撑起整条流水线

| 命令 | 输入 | 核心动作 | 输出 |
|------|------|----------|------|
| `/ingest` | 网页文章、论文 Markdown | 去广告、补 YAML、标 `status: uncompiled` | `Raw/` 中的规范源文件 |
| `/compile` | 未编译的来源 | 生成摘要、抽取概念、补双链、重建索引 | `wiki/summaries`、`wiki/concepts`、两个 index |
| `/query` | 自然语言问题 | 索引 → grep → 读命中 → 带引用回答 | 回答；可存 `output/qa` |
| `/lint` | 全库 | 孤儿、矛盾、stub、断链、陈旧未编译 | `output/health/<date>-health-report.md` |
| `/blog` | 查询沉淀 | 扩写成 1500–2500 词草稿 | `output/drafts/` |

前四个是主干，`/blog` 是可选的回流出口：让"盘问知识库"的产出也能沉淀，而不是聊完就丢。

### 1. `/ingest`：只登记，不理解

`/ingest` 做的是脏活：删广告、删导航栏、合并重复标题、补 front matter，然后标上 `status: uncompiled`。它明确**不加 wikilink**——链接是理解阶段的产物，不是清洗阶段的产物。

这个拆分很重要。清洗和理解是两种错误：清洗错了，原文还在，可以重跑；理解错了，如果直接覆盖原文，就不可逆了。

### 2. `/compile`：把来源变成摘要与概念

`/compile` 扫描所有 `status: uncompiled`（或缺少 `status`）的文件，为每个来源生成一份摘要：

```markdown
---
title: "<source title>"
source_file: "[[<original filename>]]"
created: 2026-10-24
---

<3–5 段摘要，用自己的话重写>

## Key Concepts
- [[Concept]]: 一句话说明

## Source
Originally from: [[<source file>]]
```

然后抽取概念。如果概念文件不存在，就新建一个 2–3 段的定义；如果已经存在，就追加一节 `## From <source title>`。**跨论文的聚合就是这样长出来的**：比如一篇 HBV 论文可以同时贡献到 `[[HBV]]`、`[[HBsAg]]`、`[[功能性治愈]]` 几个节点，下一个问题就能从任意一个节点走回来。

最后，它把源文件标成 `status: compiled`，重建 `All-Sources.md` 和 `All-Concepts.md`。

### 3. `/query`：先索引，再搜索，最后精读

`/query` 不直接读全库。它先看两个索引，知道"这个库里有什么"；再用关键词 grep，把候选缩到个位数；最后只读命中的文件，回答时用 `[[wikilink]]` 标出处。

如果库里没有足够信息，它必须说"没有"，并建议补哪些来源。这条规则看起来保守，但它保护的是整个库的可信度：**一个会承认不知道的知识库，比一个什么都能答的聊天窗口有用得多。**

### 4. `/lint`：承认系统会腐化

`/lint` 做四类检查：孤儿概念、定义矛盾或过短的 stub、断链、以及漏编译的源文件。报告写到 `output/health/`。

它不是锦上添花。任何靠人维护的目录都会腐化，靠 AI 维护的目录腐化得更快，因为 AI 会不断生成新的概念名。没有 lint，半年后你会得到 157 个概念，其中 66 个是只有一句话的空壳。

### 5. 为什么用自然语言命令而不是脚本

这些命令本质上是 `.claude/commands/*.md` 里的自然语言指令，不是 Python 脚本。好处是可读、可改、跨模型复用——同一套 `ingest/compile/query/lint`，我另存了一份 `AGENTS.md` 给 Codex 用。

代价是确定性不如脚本：同样的输入，两次编译的措辞可能不同。所以关键产物（摘要、概念）仍然需要人抽查，尤其是数字和引用。

## 四、 科研论文怎么进库：从 PDF 到可检索概念

这是整套系统里最"科研"的部分。完整链路是这样的。

### 1. 收集与解析

论文 PDF 放进 `Raw/papers/`。目前有 21 个条目，其中 6 个还是 PDF，15 个已经转成 Markdown。

PDF 转 Markdown 用 MinerU：

```bash
mineru-open-api flash-extract "Raw/papers/paper.pdf" -o ./output/
```

我用的 flash 模式对文件大小和页数有限制（约 10 MB / 20 页），适合大多数单篇论文。更大的文件、需要 OCR 的扫描版，或者要保留 LaTeX 公式结构的，走 `extract` 模式。选它的原因是表格和公式的还原质量比直接复制 PDF 文本好得多——对免疫学论文来说，表格里的滴度、亲和力数值往往比正文更重要。

### 2. 登记元数据

`/ingest` 会给每篇论文补上 front matter。以库里真实的一篇为例：

```yaml
---
title: "Antibody sequence determinants of viral antigen specificity"
source: "https://journals.asm.org/doi/10.1128/mbio.01560-24"
author:
  - "[[Abu-Shmais AA]]"
  - "[[Vukovich MJ]]"
created: 2026-05-03
tags:
  - "clippings"
status: compiled
---
```

注意作者名也是 `[[wikilink]]`。这是设计上的意图：让作者也成为知识节点，以后可以从作者页反查。不过目前作者页还没有补齐，`/lint` 会把这类断链列为待办。

### 3. 生成摘要与概念

`/compile` 生成的摘要不是原文的压缩，而是**用自己的话重写**。上面那篇论文的摘要开头是：

> Abu-Shmais 等人（2024, mBio）利用 LIBRA-seq 技术对 10 名健康供体的 B 细胞进行了大规模抗原特异性分析，筛选了涵盖 5 个病毒科的 20 种病毒抗原……最重要的发现是确定了公共抗体克隆的 CDRH3 氨基酸相似性阈值——CDRH3 氨基酸一致性 >70% 是预测它们具有相同抗原特异性的临界点。

摘要末尾挂上 `[[LIBRA-seq]]`、`[[Public Clonotype]]`、`[[CDRH3]]`、`[[Somatic Hypermutation]]` 等概念链接。`/compile` 的设计是：概念文件存在就追加，不存在就新建。真正的难点不是写入，而是**命名一致性**——如果下一次它写成 `CDR-H3`，就会多出一个节点。这也是 `/lint` 要查的东西：概念文件的复用，才是知识库从"文件堆"变成"网络"的地方。

### 4. 索引

编译完成后，两个索引会重建。`All-Sources.md` 是一张来源总表：

| Title | Date | Category | Summary Link |
|-------|------|----------|--------------|
| Circulating HBsAg-specific B cells in functional cure | 2026-04-24 | HBV Immunology | `[[hbv-bsag-b-cell-functional-cure]]` |
| Antibody sequence determinants of viral antigen specificity | 2026-05-26 | Antibody Engineering | `[[antibody-sequence-viral-specificity]]` |

表中的 `[[...]]` 是 Obsidian 内部链接，不是本站链接。

`All-Concepts.md` 是概念总表，带状态（compiled / stub）和分类。检索时先读这两张表，相当于先看图书馆的目录，而不是直接冲进书架。

### 5. 检索链路

假设我问："HBV 功能性治愈和 B 细胞有什么关系？"

实际发生的是：

1. 读 `All-Sources.md`，看到 15 条 `HBV Immunology` 来源；
2. grep `HBsAg`、`functional cure`、`B cell`，命中若干摘要和 `[[HBV]]`、`[[功能性治愈]]` 概念；
3. 只读命中的 3–5 个文件，比如 `hbv-bsag-b-cell-functional-cure`、`hbv-functional-cure-immune-response-2022`；
4. 用 `[[wikilink]]` 引用来源回答；如果几篇结论冲突，把冲突指出来。

第 3 步是关键：它读的是**摘要和概念**，不是全库 313 个文件。这也是为什么我敢说"百篇规模不需要向量库"——真正被送进上下文的，始终只是命中的那一小撮。

### 6. 边界：它不替代文献管理器

这套系统不存 BibTeX，不做 PDF 批注，不管理引文格式。Zotero 仍然是文献管理器，`Raw/` 里的 PDF 和 DOI 才是权威来源。知识库负责的是另一件事：**把"这篇论文讲了什么"变成可检索、可交叉引用的结构。**

## 五、 为什么不建向量数据库

### 1. 百篇规模的现实

Karpathy 那套方法的前提是个人规模：大约 100 篇文章、40 万词。在这个量级上，让 LLM 读结构化摘要，效果不比向量检索差，但系统简单一个数量级。

我的库原始文件更多（207 个），但真正结构化的顶层摘要只有 66 篇，其余是 88 个 protocol 转储。检索时先读索引，命中后再读几个文件，上下文压力完全可控。

### 2. 三层检索的可解释性

这套检索可以拆成三层：

- **索引**负责导航：知道库里有什么、在哪一类；
- **grep** 负责召回：把候选从几百缩到几个；
- **精读**负责证据：只读命中文件，回答时给出具体来源。

每一步都能指出"答案是从哪个文件来的"。向量检索也能给出相似度分数，但分数不解释为什么相关；在科研场景里，"为什么相关"往往比"相关"更重要。

### 3. 代价与适用边界

不建向量库不是没有代价：

- 关键词不匹配会漏。比如你搜 "neutralization"，但摘要里写的是 "neutralizing activity"。
- 概念命名不一致会漏。`CDRH3` 和 `CDR-H3` 如果没有统一，就是两个节点。
- 模糊语义查询弱。"找几篇和抗体亲和力成熟相关但方法不同的论文"这种问题，grep 不如向量检索。
- 规模有上限。几百篇还能靠索引和 grep，几万篇就必须上专门的检索系统。

我的缓解办法很土：概念名尽量用领域标准写法，摘要里保留同义词，定期跑 `/lint` 找断链和孤儿。**这套系统适合"我知道自己要找什么"的问题，不适合"帮我发现我没想到的东西"。**

什么时候该上 RAG 或向量库？数万篇文献、多人协作、多模态检索、需要模糊语义召回。我的场景还没到那一步。

## 六、 Obsidian 只是前端，Claudian 不是主力

### 1. Obsidian 负责"看"

我打开 Obsidian 主要做四件事：看关系图、看 backlink、全局搜索、读 properties。它不负责写 `wiki/`。

这不是因为 Obsidian 不能写，而是因为**写的人和看的人应该是两个角色**。人一旦开始手改编译产物，`wiki/` 就不再是可重建的构建产物，`/compile` 的重跑也会变得不安全。知乎那篇文章把这条叫"LLM 写，你只管看"，我完全同意。

### 2. 为什么不用 Claudian 当主力

Claudian 是把 Claude Code 嵌进 Obsidian 的社区插件，我装了，也用过。它的能力不弱，在库里随手问一句很舒服。但它不是我编译知识库的主力，原因只有两个：

**第一，我的工作场景不在 Obsidian。** 我一天里大部分时间在终端和 IDE：写 R、跑单细胞分析、调脚本、管 git。如果每次编译和检索都要切回 Obsidian，就多了一次上下文切换。在 Claude Code CLI 里 `cd` 到库目录，直接输入 `/compile`，做完继续写代码，路径更短。

**第二，外接 DeepSeek 等第三方模型有些麻烦。** Claudian 有自己的一套模型与端点配置；Claude Code CLI 这边通过 CC Switch 管理多供应商（配置方法见[这篇文章]({{< relref "blog/claude-code-deepseek-setup" >}})）。两边各维护一套，换端点时要改两处，时间久了容易漂移。把模型配置收敛到 CLI 一侧，至少只有一个真相源。

### 3. "看库"和"编译库"是两种任务

所以我的结论不是"Claudian 不好"，而是分工不同：

- **看库**：Obsidian + Claudian 很合适，图形化、随手提问、边读边跳转；
- **编译库**：CLI 更顺，批量处理、长任务、可脚本化、和代码工作流同处一个界面。

两者不是替代关系。而且这套系统没有锁定：`Raw/` 和 `wiki/` 都是纯 Markdown，换编辑器、换代理、换模型，文件都还在。

## 七、 运行半年后的真实数据与坑

### 1. 有效的地方

- **`Raw/` 只读**：编译错了可以整目录重来，这是整个系统最值钱的设计。
- **索引先行**：检索成本可控，答案可追溯。
- **强制 wikilink**：概念网络是自然长出来的，不是手工画出来的。
- **命令拆分**：清洗、编译、查询、体检各管一段，出错时知道该重跑哪一步。

### 2. 还没还清的账

| 问题 | 表现 | 影响 |
|------|------|------|
| `output/` 与文档里的 `outputs/` 不一致 | 命令写 `outputs/`，实际目录是 `output/` | 报告会分叉到新目录 |
| Protocol 未结构化 | 88 个 MinerU 转储没有 front matter、没有摘要、未进索引 | 只能靠 Obsidian 全局搜索 |
| 索引与文件不同步 | 一篇摘要（`thresholdr-citeseq-denoising`）未进 `All-Sources.md`；概念状态标称 92 compiled / 65 stub，实际 91 / 66 | 索引不能盲信 |
| 概念链接断链 | 部分摘要链接到 `[[CDRH3]]`、`[[LIBRA-seq]]`、`[[Abu-Shmais AA]]` 等尚未创建的概念页 | `/lint` 会报断链，检索走不过去 |
| stub 概念多 | 157 个概念里 66 个只有一句话或空壳 | 检索命中但信息不足 |
| PDF 没有 front matter | 二进制文件无法标 `status` | 编译依赖配套 Markdown |
| 索引列定义漂移 | 命令模板写 `Tags` / `Mentioned In`，实际表头是 `Category` / `Status` | 重跑 `/compile` 可能改表头 |

### 3. 这些坑说明了什么

它们不是"项目失败"，而是系统在提醒你：**编译器也需要 lint。** 一个知识库真正的健康指标，不是文件数，而是"索引是否可信、概念是否复用、断链是否可控"。

下一步我打算做三件事：把 `Raw/protocols/` 里的 88 个转储分层编译成真正的摘要；给概念做一次去重和别名合并；让 `/compile` 在重建索引时校验计数，而不是手写 `Total`。

## 八、 如果你想复刻：最小起步

### 1. 目录骨架

```text
my-vault/
├── Raw/
│   ├── papers/
│   └── articles/
├── wiki/
│   ├── summaries/
│   ├── concepts/
│   └── indexes/
├── output/
├── brain/
└── CLAUDE.md
```

### 2. CLAUDE.md 的五条最小规则

```markdown
## Rules
1. Raw/ 只读；任何清洗只能通过 /ingest。
2. wiki/ 由 AI 维护；人只读，不手改。
3. 所有交叉引用使用 [[wikilink]]。
4. 不编造来源；库中没有就说没有。
5. 回答知识问题前，先读 wiki/indexes/ 下的两个索引，再 grep。
```

### 3. 第一周只做一件事

不要一上来搭全套命令、写模板、配插件。第一周只做：

1. 收集 10 篇你真正会再读的论文，转成 Markdown 放进 `Raw/papers/`；
2. 跑一次 `/compile`；
3. 提 3 个你平时会问的问题，看它能不能带出处答出来。

如果这 3 个问题答得让你愿意继续用，再补 `/lint`，并把网页文章的清洗交给 `/ingest`。如果答不出来，先检查索引和摘要，而不是急着换工具。

### 4. 什么情况下别用这套

- 你不愿意维护纯文本文件，希望一切自动同步；
- 你需要多人实时协作、权限管理；
- 你的资料以图片、视频、扫描件为主，文本化成本太高；
- 你需要的是"帮我发现没想到的关联"，而不是"帮我找回存过的内容"。

最后一种情况，向量检索或专门的文献发现工具更合适。

## 九、 总结

这套系统真正改变的不是我记了多少笔记，而是"整理"这件事的归属。以前整理是人的工作，现在整理是编译步骤；人保留三件事：决定收什么、提出问题、判断答案是否可信。

如果只记三条原则：

1. **`Raw/` 不可变**：事实源永远不被编译过程改写。
2. **`wiki/` 可重建**：AI 的产物随时可以删掉重来。
3. **检索先索引**：先看目录，再 grep，最后精读，禁止全库扫描。

工具会换，模型会换，这三条不会。

## 参考来源

- 鸿枫. [Karpathy 式 AI 知识库搭建指南：让 Claude Code + Obsidian 成为你的第二大脑](https://segmentfault.com/a/1190000047707371). SegmentFault, 2026-04-13.
- 星河AI超创. [分享我的经验：基于 LLM + Obsidian 搭建 AI知识库](https://zhuanlan.zhihu.com/p/2023490623915796469). 知乎, 2026-04-03.
- 站内相关：[Claude Code + CC Switch + DeepSeek 配置教程]({{< relref "blog/claude-code-deepseek-setup" >}})、[Claude Code 接入 MIMO 模型]({{< relref "blog/mimo-multimedia-hook" >}})。
- PDF 解析工具：MinerU（`mineru-open-api`）。
