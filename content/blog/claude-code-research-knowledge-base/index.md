---
title: "Raw In, Wiki Out: Compiling Research Literature into a Knowledge Base with Claude Code"
date: 2026-10-24
categories: ["ai-agent"]
tags: ["Claude Code", "Obsidian", "Knowledge Management", "Research Literature", "MinerU", "Personal Knowledge Base"]
description: "No vector database and no Obsidian plugins: a Raw/wiki split, a command pipeline, and index-first retrieval compile papers, articles, and protocols into a rebuildable research knowledge base."
---

{{< callout type="error" emoji="🤖" >}}
**AI disclosure**: The outline of this article was determined by the author. AI tools (Claude and DeepSeek) assisted with drafting the initial manuscript, Chinese–English translation, and formatting. The author has reviewed all content and takes final responsibility for its accuracy.
{{< /callout >}}

At one point I had three parallel "knowledge bases" on my computer: a folder of paper PDFs, an Obsidian vault of experimental protocols, and a browser bookmarks folder I could never finish reading. They had one thing in common—saving something felt like a win, but when I needed it, I could not find any of it.

The problem was never "reading". It was "organizing". Tagging papers, building bidirectional links, and writing summaries are valuable activities, but they are repetitive and tedious, so they always lose to "just save it for now".

Then I changed my approach: instead of asking Claude to chat with me, I made it a compiler. I only drop material into `Raw/`; it compiles that material into a structured `wiki/`. The idea comes from a public LLM + Markdown knowledge-base method by Andrej Karpathy: no vector database, no RAG, just let the model read and write Markdown files. A Chinese article, "Sharing My Experience: Building an AI Knowledge Base with LLM + Obsidian", summarized it as a "knowledge compiler" and added prompt details and physical isolation. I adapted a version for my own research workflow and have run it for more than half a year.

This article covers three things: what the library looks like now, how papers enter it and how they are retrieved, and why I did not turn it into RAG or make the Obsidian plugin the workhorse. It is not a from-scratch tutorial but an architecture retrospective after running the system; at the end I give a minimal starting plan.

<!--more-->

## 1. First, Boundaries: This Is Not RAG, and Not "AI Notes"

### 1.1 Three Responsibilities

There are only three roles in this system:

- `Raw/`: raw material collected by a human, **read-only**. Papers, web articles, reagent manuals, and SOPs all live here.
- `wiki/`: the AI-compiled output, **rebuildable**. Source summaries, concept entries, and indexes live here.
- `output/`: runtime output. Q&A records, health-check reports, article drafts.

The most important thing is not the directory names but this boundary: **`Raw/` is the source of truth; `wiki/` is a build artifact.** If the AI's output quality collapses someday, you can delete `wiki/` entirely and recompile it from `Raw/`. The original material is never polluted by the compilation process.

This is the same idea as the "physical folder isolation" in that Zhihu article; I simply drew the line between `Raw/` and `wiki/` instead of between `sources/` and `wiki_by_llm/`.

### 1.2 How It Differs from RAG

It looks like RAG, but the retrieval unit is completely different.

| Dimension | Typical RAG | This system |
|------|----------|----------|
| Retrieval unit | Text chunks + vectors | Concept entries + source summaries + indexes |
| Infrastructure | Vector store, embeddings, chunking parameters | Plain Markdown + grep |
| Update method | Re-index | Changes take effect as soon as the file is saved |
| Explainability | Similarity scores | Every step points to a specific file |
| Suitable scale | Tens of thousands of documents or more | Tens to hundreds of documents |

The core problem of RAG is "finding relevant fragments in a large body of text"; the core problem of a personal research library is "I know I saved something, but I cannot find where it is". The latter is more like a library catalog than a search engine. A catalog does not need vectors; it needs **stable naming, summaries, and cross-links**.

### 1.3 Where the Method Comes From and What I Changed

The "knowledge compiler" metaphor comes from that Zhihu article. Its two most valuable lines are:

> You rarely need to edit nodes in the Wiki directly; that is already territory where the LLM roams freely.

> To repeat the iron rule: the LLM writes; you only read.

I kept those two principles but made three changes:

1. **Make `Raw/` absolutely read-only.** Even format cleaning must go through `/ingest`, preventing a "quick fix" from making the source untrustworthy.
2. **Add a mandatory retrieval protocol.** The Agent must read the indexes first, then grep, and only then read closely; brute-force scanning of the whole library is forbidden.
3. **Split the workflow into four commands**, separating "cleaning" from "understanding" so that failures can be traced to a specific stage.

## 2. Architecture Overview: Three Layers of Directories and a "Runtime Constitution"

### 2.1 Data Flow

```text
Personal Knowledge Base/
├── Raw/                    collected by humans, read-only
│   ├── papers/             paper PDFs + extracted Markdown
│   ├── articles/           web articles
│   ├── protocols/          reagent/instrument manuals, SOPs
│   └── misc/
│
├── wiki/                   AI-compiled output, rebuildable
│   ├── summaries/          one summary per source
│   ├── concepts/           one file per concept
│   └── indexes/            All-Sources.md / All-Concepts.md
│
├── output/                 queries, health checks, drafts
├── brain/profile.md        writing style and interests
├── templates/              summary / concept templates
└── CLAUDE.md               runtime rules
```

The compilation chain is one-way:

```text
Raw/ ──/ingest──▶ normalized source files (status: uncompiled)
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

### 2.2 The Boundary of Write Permissions

In this architecture, write permissions matter more than directory names:

- `Raw/` is written only by humans and `/ingest`; compilation never overwrites the original text.
- `wiki/` is written only by `/compile`; humans only read it.
- `output/` is written only by `/query`, `/lint`, and `/blog`; it is runtime output.
- `brain/` is maintained by humans and gives the Agent context about writing style and research interests.

Once the boundaries are clear, the directory names matter much less.

### 2.3 CLAUDE.md and the Retrieval Protocol

`CLAUDE.md` is not a project description written for humans; it is a "runtime constitution" loaded at the start of every Agent session. It is only 46 lines long, but several rules are hard constraints.

The most important one is the Query Protocol:

```text
1. Read the indexes first — wiki/indexes/All-Concepts.md and All-Sources.md
2. Grep for keywords — search wiki/concepts/ and wiki/summaries/
3. Read matched files — only the files that grep finds
4. Answer with citations — use [[wikilinks]] to cite sources
5. Never fabricate — if the vault lacks info, say so
```

Below it are four prohibitions:

- Do not launch Explore/Agent subagents to "scan" or "list" the knowledge-base directories.
- Do not use Glob to traverse directories manually.
- Do not answer knowledge-base questions from general knowledge without consulting the library.
- Do not pass off a "directory listing" as an answer.

Why make it so rigid? Because the LLM's default behavior is to "look at as much as possible to help you". In a library with more than 300 Markdown files, that diligence becomes a disaster: the context fills with irrelevant files, and the few truly relevant items drown. **Index first, grep second, read closely last** is essentially using the filesystem to simulate an auditable retriever.

### 2.4 Current Scale

As of October 2026, the actual size of the library:

| Area | Count |
|------|------|
| Total files in `Raw/` | 207 |
| Of which papers | 21 (6 PDFs + 15 extracted Markdown files) |
| Of which web articles | 25 |
| Of which protocols / manuals | 159 |
| Markdown files in `wiki/` | 313 |
| Concept entries | 157 (about 66 of them are stubs) |
| Source summaries | 154 (66 top-level summaries + 88 protocol dumps) |

It is not large, but it is enough to validate one judgment: **the bottleneck of a personal research knowledge base is not storage but naming and retrieval discipline.**

## 3. Commands Carry the Whole Pipeline

| Command | Input | Core action | Output |
|------|------|----------|------|
| `/ingest` | Web articles, paper Markdown | Remove ads, add YAML, mark `status: uncompiled` | Normalized source files in `Raw/` |
| `/compile` | Uncompiled sources | Generate summaries, extract concepts, add wikilinks, rebuild indexes | `wiki/summaries`, `wiki/concepts`, the two indexes |
| `/query` | Natural-language questions | Index → grep → read matches → answer with citations | An answer; optionally saved to `output/qa` |
| `/lint` | The whole library | Orphans, contradictions, stubs, broken links, stale uncompiled files | `output/health/<date>-health-report.md` |
| `/blog` | Distilled queries | Expand into a 1,500–2,500-word draft | `output/drafts/` |

The first four are the trunk. `/blog` is an optional feedback outlet: it lets the output of "interrogating the knowledge base" accumulate instead of disappearing after the conversation.

### 3.1 `/ingest`: Register Only, Do Not Understand

`/ingest` does the dirty work: remove ads, remove navigation bars, merge duplicate headings, add front matter, and mark the file `status: uncompiled`. It explicitly **does not add wikilinks**—links are a product of the understanding stage, not the cleaning stage.

This split matters. Cleaning and understanding fail in different ways: if cleaning goes wrong, the original text is still there and you can rerun; if understanding goes wrong and you overwrite the original, the damage is irreversible.

### 3.2 `/compile`: Turn Sources into Summaries and Concepts

`/compile` scans every file marked `status: uncompiled` (or missing `status`) and generates a summary for each source:

```markdown
---
title: "<source title>"
source_file: "[[<original filename>]]"
created: 2026-10-24
---

<3–5 paragraph summary, rewritten in your own words>

## Key Concepts
- [[Concept]]: one-sentence explanation

## Source
Originally from: [[<source file>]]
```

It then extracts concepts. If a concept file does not exist, it creates a 2–3 paragraph definition; if it already exists, it appends a `## From <source title>` section. **This is how cross-paper aggregation grows**: for example, one HBV paper can contribute to `[[HBV]]`, `[[HBsAg]]`, and `[[功能性治愈]]` at the same time, and the next question can walk back from any of those nodes.

Finally, it marks the source file `status: compiled` and rebuilds `All-Sources.md` and `All-Concepts.md`.

### 3.3 `/query`: Index First, Then Search, Then Read Closely

`/query` does not read the whole library directly. It first looks at the two indexes to learn "what is in this library"; then uses keyword grep to narrow candidates to single digits; finally reads only the matched files and cites sources with `[[wikilink]]`.

If the library does not contain enough information, it must say "I don't have it" and suggest which sources to add. This rule looks conservative, but it protects the credibility of the whole library: **a knowledge base that admits what it does not know is far more useful than a chat window that can answer anything.**

### 3.4 `/lint`: Admit That the System Decays

`/lint` performs four kinds of checks: orphan concepts, contradictory or too-short stubs, broken links, and sources that were never compiled. The report is written to `output/health/`.

It is not a nice-to-have. Any catalog maintained by humans decays; a catalog maintained by AI decays even faster, because AI keeps generating new concept names. Without lint, six months later you will have 157 concepts, 66 of which are one-sentence shells.

### 3.5 Why Natural-Language Commands Instead of Scripts

These commands are essentially natural-language instructions in `.claude/commands/*.md`, not Python scripts. The advantage is readability, editability, and cross-model reuse—I saved another copy of the same `ingest/compile/query/lint` workflow as `AGENTS.md` for Codex.

The cost is less determinism than scripts: for the same input, two compilations may phrase things differently. So key outputs (summaries and concepts) still need human spot checks, especially numbers and citations.

## 4. How Papers Enter the Library: From PDF to Retrievable Concepts

This is the most "research-specific" part of the system. The complete chain looks like this.

### 4.1 Collection and Parsing

Paper PDFs go into `Raw/papers/`. There are currently 21 items, of which 6 are still PDFs and 15 have been converted to Markdown.

PDF-to-Markdown conversion uses MinerU:

```bash
mineru-open-api flash-extract "Raw/papers/paper.pdf" -o ./output/
```

The flash mode I use has limits on file size and page count (about 10 MB / 20 pages), which suits most single papers. Larger files, scanned documents that need OCR, or documents whose LaTeX formula structure must be preserved should use `extract` mode. I chose it because its restoration of tables and formulas is much better than copying PDF text directly—for immunology papers, the titers and affinity values in tables are often more important than the main text.

### 4.2 Registering Metadata

`/ingest` adds front matter to every paper. Here is a real example from the library:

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

Notice that author names are also `[[wikilinks]]`. This is intentional: it makes authors knowledge nodes too, so you can later query from an author page. The author pages are not complete yet, and `/lint` lists these broken links as to-dos.

### 4.3 Generating Summaries and Concepts

The summary generated by `/compile` is not a compression of the original text but a **rewrite in the system's own words**. The summary of the paper above begins:

> Abu-Shmais et al. (2024, mBio) used LIBRA-seq to perform large-scale antigen-specific profiling of B cells from 10 healthy donors, screening 20 viral antigens spanning 5 viral families... The most important finding was the identification of an amino-acid similarity threshold for public antibody clones—CDRH3 amino-acid identity >70% is the cutoff for predicting shared antigen specificity.

The end of the summary attaches concept links such as `[[LIBRA-seq]]`, `[[Public Clonotype]]`, `[[CDRH3]]`, and `[[Somatic Hypermutation]]`. `/compile` is designed to append to an existing concept file or create a new one. The real difficulty is not writing but **naming consistency**—if the next run writes `CDR-H3`, a second node appears. This is also what `/lint` checks: reuse of concept files is where a knowledge base turns from a "pile of files" into a "network".

### 4.4 Indexes

After compilation, the two indexes are rebuilt. `All-Sources.md` is a master table of sources:

| Title | Date | Category | Summary Link |
|-------|------|----------|--------------|
| Circulating HBsAg-specific B cells in functional cure | 2026-04-24 | HBV Immunology | `[[hbv-bsag-b-cell-functional-cure]]` |
| Antibody sequence determinants of viral antigen specificity | 2026-05-26 | Antibody Engineering | `[[antibody-sequence-viral-specificity]]` |

The `[[...]]` entries in the table are Obsidian internal links, not links on this site.

`All-Concepts.md` is the master concept table, with status (compiled / stub) and category. Retrieval reads these two tables first—like checking the library catalog before charging into the shelves.

### 4.5 The Retrieval Chain

Suppose I ask: "How is HBV functional cure related to B cells?"

What actually happens is:

1. Read `All-Sources.md` and see 15 sources under `HBV Immunology`.
2. Grep for `HBsAg`, `functional cure`, and `B cell`, matching several summaries and the concepts `[[HBV]]` and `[[功能性治愈]]`.
3. Read only the 3–5 matched files, such as `hbv-bsag-b-cell-functional-cure` and `hbv-functional-cure-immune-response-2022`.
4. Answer with citations using `[[wikilink]]`; if several papers conflict, point out the conflict.

Step 3 is the key: it reads **summaries and concepts**, not all 313 files. This is why I dare say "a hundred-paper scale does not need a vector store"—what actually enters the context is always just the small set of matches.

### 4.6 Boundary: It Does Not Replace a Reference Manager

This system does not store BibTeX, annotate PDFs, or manage citation styles. Zotero remains the reference manager; the PDFs and DOIs in `Raw/` are the authoritative sources. The knowledge base handles a different job: **turning "what this paper says" into a structure that can be retrieved and cross-referenced.**

## 5. Why No Vector Database

### 5.1 The Reality of a Hundred-Paper Scale

Karpathy's method assumes a personal scale: about 100 articles and 400,000 words. At that magnitude, having an LLM read structured summaries is no worse than vector retrieval, while the system is an order of magnitude simpler.

My library has more raw files (207), but only 66 structured top-level summaries; the rest are 88 protocol dumps. Retrieval reads the indexes first and then a few matched files, so the context load is completely manageable.

### 5.2 The Explainability of Three-Layer Retrieval

The retrieval can be split into three layers:

- **Index** handles navigation: what is in the library and which category it belongs to.
- **grep** handles recall: narrowing hundreds of candidates to a few.
- **Close reading** handles evidence: reading only the matched files and giving specific sources in the answer.

Every step can point to "which file the answer came from". Vector retrieval can also give similarity scores, but a score does not explain why something is relevant; in research, "why it is relevant" is often more important than "it is relevant".

### 5.3 Costs and Applicable Boundaries

Not building a vector store is not free:

- Keyword mismatch causes misses. For example, you search for "neutralization" but the summary says "neutralizing activity".
- Inconsistent concept naming causes misses. If `CDRH3` and `CDR-H3` are not unified, they become two nodes.
- Fuzzy semantic queries are weak. For a question like "find papers related to antibody affinity maturation but with different methods", grep is worse than vector retrieval.
- There is a scale ceiling. Hundreds of papers can still rely on indexes and grep; tens of thousands require a dedicated retrieval system.

My mitigation is crude: use standard field terminology for concept names, keep synonyms in summaries, and run `/lint` regularly to find broken links and orphans. **This system suits questions where "I know what I am looking for"; it does not suit "help me discover something I did not think of".**

When should you adopt RAG or a vector store? Tens of thousands of papers, multi-person collaboration, multimodal retrieval, or a need for fuzzy semantic recall. My use case has not reached that point.

## 6. Obsidian Is Only the Front End; Claudian Is Not the Workhorse

### 6.1 Obsidian Handles "Looking"

I open Obsidian mainly to do four things: view the graph, view backlinks, search globally, and read properties. It is not responsible for writing `wiki/`.

This is not because Obsidian cannot write, but because **the writer and the reader should be two roles**. Once a human starts hand-editing compiled output, `wiki/` is no longer a rebuildable artifact, and rerunning `/compile` becomes unsafe. The Zhihu article calls this "the LLM writes; you only read", and I completely agree.

### 6.2 Why Claudian Is Not the Workhorse

Claudian is a community plugin that embeds Claude Code inside Obsidian. I installed it and used it. It is capable, and asking a quick question inside the vault is pleasant. But it is not the workhorse for compiling my knowledge base, for two reasons:

**First, my work does not happen in Obsidian.** I spend most of the day in a terminal and an IDE: writing R, running single-cell analyses, debugging scripts, managing git. If every compilation and retrieval required switching back to Obsidian, that would add another context switch. In the Claude Code CLI I `cd` into the vault directory, type `/compile`, and continue writing code—a shorter path.

**Second, connecting third-party models such as DeepSeek is a bit cumbersome.** Claudian has its own model and endpoint configuration; on the Claude Code CLI side, CC Switch manages multiple providers (see [this article]({{< relref "blog/claude-code-deepseek-setup" >}})). Maintaining two sets means changing two places when switching endpoints, which drifts over time. Consolidating model configuration on the CLI side at least gives you a single source of truth.

### 6.3 "Looking at the Library" and "Compiling the Library" Are Two Different Tasks

So my conclusion is not "Claudian is bad" but that the division of labor differs:

- **Looking at the library**: Obsidian + Claudian are a good fit—graphical, quick questions, jump around while reading.
- **Compiling the library**: the CLI is smoother—batch processing, long tasks, scriptability, and the same interface as the code workflow.

The two are not substitutes. And the system has no lock-in: `Raw/` and `wiki/` are plain Markdown, so switching editors, proxies, or models leaves the files intact.

## 7. Real Data and Pitfalls After Six Months

### 7.1 What Works

- **`Raw/` read-only**: if compilation goes wrong, the whole directory can be redone. This is the most valuable design in the system.
- **Index-first retrieval**: retrieval cost stays manageable and answers are traceable.
- **Mandatory wikilinks**: the concept network grows naturally rather than being drawn by hand.
- **Command separation**: cleaning, compiling, querying, and health checks each own a stage, so when something breaks you know which step to rerun.

### 7.2 Debts Not Yet Paid

| Problem | Symptom | Impact |
|------|------|------|
| `output/` inconsistent with `outputs/` in the docs | Commands write `outputs/`, but the actual directory is `output/` | Reports fork into a new directory |
| Protocols not structured | 88 MinerU dumps have no front matter, no summaries, and are not indexed | Only searchable via Obsidian's global search |
| Index out of sync with files | One summary (`thresholdr-citeseq-denoising`) is missing from `All-Sources.md`; concept status claims 92 compiled / 65 stub, actual 91 / 66 | The index cannot be trusted blindly |
| Broken concept links | Some summaries link to `[[CDRH3]]`, `[[LIBRA-seq]]`, `[[Abu-Shmais AA]]`, and other concept pages that do not exist yet | `/lint` reports broken links; retrieval cannot traverse them |
| Many stub concepts | 66 of 157 concepts are one sentence or empty shells | Retrieval hits them but gets too little information |
| PDFs have no front matter | Binary files cannot carry `status` | Compilation depends on the companion Markdown |
| Index column definitions drift | Command templates say `Tags` / `Mentioned In`, but the actual headers are `Category` / `Status` | Rerunning `/compile` may change the headers |

### 7.3 What These Pitfalls Mean

They are not "project failures"; they are the system reminding you: **a compiler also needs lint.** The real health metric of a knowledge base is not the file count but whether the index is trustworthy, concepts are reused, and broken links are controllable.

My next three steps are: compile the 88 dumps in `Raw/protocols/` into real summaries in layers; deduplicate concepts and merge aliases; and make `/compile` validate counts when rebuilding indexes instead of hand-writing `Total`.

## 8. If You Want to Replicate It: A Minimal Start

### 8.1 Directory Skeleton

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

### 8.2 The Five Minimal Rules for CLAUDE.md

```markdown
## Rules
1. Raw/ is read-only; any cleaning must go through /ingest.
2. wiki/ is maintained by the AI; humans only read, never hand-edit.
3. Use [[wikilink]] for all cross-references.
4. Do not fabricate sources; if the library does not contain it, say so.
5. Before answering a knowledge question, read the two indexes under wiki/indexes/ and then grep.
```

### 8.3 Do Only One Thing in the First Week

Do not start by building the full command set, writing templates, and configuring plugins. In the first week, do only this:

1. Collect 10 papers you would genuinely read again, convert them to Markdown, and put them in `Raw/papers/`.
2. Run `/compile` once.
3. Ask 3 questions you normally ask and see whether it can answer with sources.

If those 3 answers make you want to keep using it, then add `/lint` and hand the cleaning of web articles to `/ingest`. If it cannot answer, check the indexes and summaries first instead of rushing to change tools.

### 8.4 When Not to Use This System

- You do not want to maintain plain-text files and want everything synchronized automatically.
- You need real-time multi-person collaboration and permission management.
- Your material is mostly images, videos, and scans, and the cost of converting it to text is too high.
- What you need is "help me discover connections I did not think of", not "help me find what I saved".

For the last case, vector retrieval or a dedicated literature-discovery tool is a better fit.

## 9. Conclusion

What this system really changed was not how many notes I keep but who owns the act of "organizing". Organizing used to be human work; now it is a compilation step. Humans keep three jobs: deciding what to collect, asking questions, and judging whether an answer is trustworthy.

If you remember only three principles:

1. **`Raw/` is immutable**: the source of truth is never rewritten by the compilation process.
2. **`wiki/` is rebuildable**: the AI's output can be deleted and regenerated at any time.
3. **Retrieval starts with indexes**: read the catalog, then grep, then read closely; never scan the whole library.

Tools will change and models will change; these three will not.

## References

- Hongfeng. [Karpathy-style AI knowledge base guide: making Claude Code + Obsidian your second brain](https://segmentfault.com/a/1190000047707371). SegmentFault, 2026-04-13. (in Chinese)
- Xinghe AI Chaochuang. [Sharing my experience: building an AI knowledge base with LLM + Obsidian](https://zhuanlan.zhihu.com/p/2023490623915796469). Zhihu, 2026-04-03. (in Chinese)
- Related on this site: [Claude Code + CC Switch + DeepSeek setup guide]({{< relref "blog/claude-code-deepseek-setup" >}}), [Connecting Claude Code to the MIMO model]({{< relref "blog/mimo-multimedia-hook" >}}).
- PDF parsing tool: MinerU (`mineru-open-api`).
