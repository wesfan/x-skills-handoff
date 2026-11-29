---
name: x-collect
description: "围绕 X 内容选题收集热点与可引用资料。"

---

# X Collect

> Adapted from [x-collect](https://github.com/kangarooking/x-skills/tree/95f4c6e4221f785fbf13b4a365eb44771605c431/x-collect). Modified for Codex and structured handoff between the three skills.

Collect trending topics and research materials for X content creation using a systematic 4-round web search strategy.

## Prerequisites

- WebSearch tool available
- Internet connection

## Optional State (ContextStore)

If available, leverage user preference state to improve search quality:

- State dir: `~/.codex/skills/x-create/state/`
- Positive samples: `liked_topics.json` (preferred topics/entities/sources)
- Negative samples: `rejected_topics.json` (avoid low-value/repetitive topics)

If state files don't exist, proceed normally.

## Workflow

### Input

User provides:
- **Topic** (required): The subject to research (e.g., "AI Agent最新进展", "Claude 4 发布")
- **Language** (optional): Output language, defaults to Chinese (zh-CN)

### 4-Round Search Strategy

Simulate human research thinking process with progressive depth.

**Query expansion rules (lightweight):**

- Start with user `topic`
- Add 2-5 query variants based on:
  - **User profile** (domains/persona if known)
  - **liked_topics.json** high-frequency keywords/entities (if available)
- Keep ~20% queries as **exploration** (cross-domain / adjacent keywords) to avoid information bubble

**Dedup & clustering (at the end of each round):**

- Merge near-duplicate URLs/titles
- Group materials into topic clusters (rough tags are fine)

**Round 1: Official Sources (权威信息)**
```
Search: "{topic} 官方文档"
Search: "{topic} GitHub"
Search: "{topic} official announcement"
```
Goal: Get authoritative first-hand information

**Round 2: Technical Analysis (技术解析)**
```
Search: "{topic} 详细介绍"
Search: "{topic} 教程 tutorial"
Search: "{topic} how it works"
```
Goal: Understand technical details and mechanisms

**Round 3: Comparison & Reviews (对比评测)**
```
Search: "{topic} vs {competitor}"
Search: "{topic} 评测 review"
Search: "{topic} pros cons"
```
Goal: Get different perspectives and comparisons

**Round 4: Supplementary Verification (补充验证)**
```
# Analyze gaps from previous rounds
missing_info = analyze_gaps(previous_results)
Search: "{missing_info}"
Search: "{topic} 最新 latest 2024 2025"
```
Goal: Fill information gaps and get latest updates

### Output Format

Build one ordered list of source records, then render the material list and `MATERIALS_JSON` from it. Include every record in both views with the same `material_id`. Put source IDs next to factual claims in the summary and controversy sections so `x-filter` can trace them.

- Assign the report a `handoff_id` unique to this run, for example a timestamp and compact topic slug. Reuse it when editing the same report. Assign each item a unique `material_id` such as `M01` or `M02` and keep the ID fixed within this handoff.
- Create one item per source or evidence origin. If an earnings release provides the guidance and a news article reports the price reaction, keep them in separate items and cite both IDs when discussing their relationship.
- `source_type` is `user_note`, `official`, `industry_research`, `media`, `social`, or `other`. `url` must identify the source itself. When there is no source URL, including for supplied notes and tool samples, use `null`, name the source in `title`, and record the scope in `qualifier`. Set `published_at` to the known publication date or timestamp in ISO 8601 format, or `null` when unknown.
- Each `evidence` entry has a `statement`, a `kind`, and an optional `qualifier`. Use these kinds to distinguish how the statement is supported:
  - `reported_fact` for a reported fact or result.
  - `company_guidance` for a company's outlook or guidance.
  - `forecast` for a research or other third-party prediction.
  - `market_observation` for an observed price, market reaction, or other market data.
  - `social_sample` for an individual post or a defined set of social results.
  - `interpretation` for analysis drawn from the source. Attribute it to the author or state that it is the collector's inference.
  - `user_note` for a statement taken from supplied notes.
- Add a `qualifier` when needed to preserve material context such as a sample's scope, count, or time window, a measurement window, or an assumption. Keep the `summary` and `key_points` consistent with the evidence. Leave unsupported claims out of the source records and surface meaningful gaps explicitly.
- Keep `quality_score_0_10`, `topic_cluster`, and `hook_candidates` when available. Keep potential angles and suggested post types in the readable report when useful.

Use this report structure:

```markdown
# {Topic} 素材收集报告

## 收集时间
{timestamp}

交接编号 `{handoff_id}`

## 核心信息
- **官方定义**: ...
- **关键特性**: ...
- **最新动态**: ...

## 素材列表

### M01 · 素材标题
- **来源**: {url，或在没有链接时写明来源名称}
- **来源类型**: {source_type}
- **发布日期**: {日期、时间或未知}
- **摘要**: 2-3句话概括
- **证据**: {statement}（{kind}，按需写明 {qualifier}）
- **关键点**:
  - 要点1
  - 要点2
- **潜在选题角度**: ...
- **推荐推文类型**: [高价值干货/犀利观点/热点评论/故事洞察/技术解析]
- **QualityScore (0-10)**: ...
- **TopicCluster**: ...
- **HookCandidates**:
  - ...

### M02 · 素材标题
...

## 热度分析
- **当前热度**: 高/中/低
- **趋势**: 上升/稳定/下降
- **讨论焦点**: ...

## 争议点
- 争议1: ...
- 争议2: ...

## 下一步建议
使用 `/x-filter` 对素材进行打分筛选
```

Append the machine-readable handoff below for `x-filter` and hooks/state ingestion. Use the `### MATERIALS_JSON` heading followed by one `json` code fence. Keep only the JSON object inside the fence, with all material records in `items`.

### MATERIALS_JSON

```json
{
  "schema_version": "x_skills.materials.v1",
  "handoff_id": "2026-07-07T09:54:14Z-memory-hbm",
  "topic": "HBM 与存储周期",
  "timestamp": "2026-07-07T09:54:14Z",
  "items": [
    {
      "material_id": "M01",
      "title": "美光 FY2026 Q3 管理层发言",
      "url": "https://investors.micron.com/static-files/631b1a32-5537-46ae-8f40-82e42fc79dfe",
      "source_type": "official",
      "published_at": null,
      "summary": "管理层预计 DRAM 和 NAND 的供需紧张可能延续至 2027 年之后。",
      "key_points": ["美光管理层给出了供需紧张的时间展望。"],
      "evidence": [
        {
          "statement": "美光管理层预计 DRAM 和 NAND 的供需紧张可能延续至 2027 年之后。",
          "kind": "company_guidance",
          "qualifier": "这是一份管理层展望，适用范围是 DRAM 和 NAND。"
        }
      ],
      "quality_score_0_10": 9,
      "topic_cluster": "供需时滞",
      "hook_candidates": []
    }
  ]
}
```

## Execution Steps

1. **Receive topic** from user
2. **Execute Round 1** searches (official sources)
3. **Execute Round 2** searches (technical analysis)
4. **Execute Round 3** searches (comparisons)
5. **Analyze gaps** from rounds 1-3
6. **Execute Round 4** searches (fill gaps)
7. **Synthesize results** into the source record list and render the readable report
8. **Output MATERIALS_JSON** for `x-filter` and hooks/state ingestion. Check that it parses and includes every material ID used in the readable list.
9. **(Optional) Append event** for feedback loop:
   - `python ~/.codex/skills/x-create/scripts/x_state.py event --event collect.completed --payload-json '{"topic":"...","items_count":12,"explore_ratio":0.2}'`
10. **Report summary** to user

## Example

User: `/x-collect Claude MCP协议`

Expected behavior:
1. Search "Claude MCP协议 官方文档"
2. Search "MCP Model Context Protocol GitHub"
3. Search "MCP协议 详细介绍"
4. Search "MCP协议 教程"
5. Search "MCP vs function calling"
6. Search "MCP协议 评测"
7. Identify gaps: need more about security, adoption rate
8. Search "MCP协议 安全性"
9. Search "MCP协议 最新 2025"
10. Generate structured material report

## Integration

After collection, suggest:
```
素材收集完成！共找到 X 条相关素材。

下一步：运行 /x-filter 对素材进行打分筛选，≥7分的选题将进入创作池。
```

## Tips

- For trending topics, prioritize recency (2024-2025)
- For technical topics, prioritize official docs and GitHub
- For controversial topics, collect multiple perspectives
- Record the source URL when available
