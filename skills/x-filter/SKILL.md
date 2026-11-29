---
name: x-filter
description: "依据既定账号标准给已收集的 X 选题评分和筛选。"

---

# X Filter

> Adapted from [x-filter](https://github.com/kangarooking/x-skills/tree/95f4c6e4221f785fbf13b4a365eb44771605c431/x-filter). Modified for Codex and structured handoff between the three skills.

Score and filter collected materials for X content creation. Topics scoring ≥7 points enter the creation pool.

## Scoring System (满分10分)

| Criteria | Weight | Description |
|----------|--------|-------------|
| **热度/趋势** | 4分 | Current popularity and trend momentum |
| **争议性** | 2分 | Discussion potential and debate value |
| **高价值** | 3分 | Information density and actionable insights |
| **账号定位相关** | 1分 | Alignment with account positioning |

**Threshold**: ≥7分 enters creation pool

## Prerequisites

- Materials from x-collect (or manual input)
- Account profile, if available. Use the fallback below when running without x-create.

## Optional State (Feedback Loop)

If available, use persisted state to improve filtering:

- State dir: `~/.codex/skills/x-create/state/`
- Negative samples: `rejected_topics.json` (SimilarityFilter)
- Events log: `events.jsonl` (optional analytics)

If state files don't exist, proceed normally.

## Workflow

### Input

Accept materials from:
1. **x-collect output** - Read the `MATERIALS_JSON` block and its evidence records when present. Use the structured material report when the block is absent.
2. **Manual list** - User-provided topics/URLs
3. **Raw text** - Unstructured content to evaluate

Preserve any upstream `material_id` exactly as supplied. Link each candidate to the records that support its angle through `material_ids`. With manual or older input, use existing IDs where they can be mapped to actual records and use an empty array when none are available. A missing ID alone does not determine evidence status. Never invent an upstream ID.

Copy the upstream `handoff_id` into `FILTER_JSON`. If the input has no `handoff_id`, assign a unique one to this filter handoff and reuse it for revisions. A new handoff ID does not create upstream evidence references.

### Scoring Process

For each material/topic, score multiple dimensions and combine with weights.

**Weighted score (recommended):**

`FinalScore = Σ(w_i × s_i) - NegPenalty`

Where:
- `s_i` are per-dimension scores (0..max)
- `w_i` come from `references/user-profile.md` (fallback to defaults)
- `NegPenalty` is derived from similarity to rejected topics and other negative signals

**1. 热度/趋势 (Trending Score: 0-4)**
```
4分: 当前热门话题，大量讨论
3分: 近期热点，关注度上升
2分: 稳定话题，持续有人讨论
1分: 小众话题，关注度有限
0分: 过时话题，几乎无人讨论
```

**(Optional) 新鲜度 (Freshness)**
- If you can infer recency from sources, either:
  - fold it into Trending score, or
  - add a small bonus/penalty (e.g., +0.5 for <72h, -0.5 for >30d)

**2. 争议性 (Controversy Score: 0-2)**
```
2分: 明显争议，多方观点对立
1分: 存在不同看法，可引发讨论
0分: 共识性话题，难以引发讨论
```

**3. 高价值 (Value Score: 0-3)**
```
3分: 硬核干货，可直接指导行动
2分: 有价值信息，提供新视角
1分: 一般信息，了解即可
0分: 低价值，无实质内容
```

**4. 账号定位相关 (Relevance Score: 0-1)**
```
1分: 与账号定位高度相关
0分: 与账号定位关联较弱
```

Check user profile at: `~/.codex/skills/x-create/references/user-profile.md`
If not found, assume domains: [AI/科技, 创业, 个人成长]

**SimilarityFilter (Negative Samples):**

- If `~/.codex/skills/x-create/state/rejected_topics.json` exists, compare each candidate topic to rejected items.
- If max similarity ≥ 0.85: mark as likely duplicate/low-value → strong penalty or direct reject.
- If 0.75 ≤ similarity < 0.85: apply soft penalty (e.g., -2 points) and explain why.

(Implementation via script):
- `python ~/.codex/skills/x-create/scripts/x_state.py similarity --against rejected --text "{topic}" --topk 3`

### Output Format

Assign each candidate a stable `candidate_id` such as `T01` when it is first recorded. Reuse it in the report, in the JSON, and in revisions to the same handoff. Do not renumber candidates after sorting. The feedback state uses `topic_id` separately.

Include every scored candidate in the Markdown report and in `FILTER_JSON`, including rejected candidates and candidates excluded by the existing cluster deduplication step. Record any such exclusion in `reasons`. Keep each candidate's ID, score, tier, angle, format, evidence references, and evidence gaps consistent across both.

For every candidate provide a specific `angle`, one `recommended_format` (`short`, `thread`, or `reply`), and an `evidence_status` independent of the score and tier. Use `ready` when the available evidence supports the proposed angle and `needs_evidence` when an important claim still needs support. Record each specific gap in `evidence_gaps`, or use an empty array when there are no gaps. Keep the gap visible even if the candidate scored high enough to enter the creation pool.

Set `recommendation.primary_candidate_id` to a ready candidate in the creation pool and explain the choice in `recommendation.reason`. If there is no ready recommendation, use `null` for the ID and state why.

```markdown
# 选题筛选报告

## 筛选时间
{timestamp}

## 用户定位
- 领域: {domains}
- 人设: {persona_style}

## 筛选结果

### Tier A：入选创作池 (≥7分)

#### {candidate_id} {Topic Title} - **{final_score}分**
| 热度 | 争议性 | 高价值 | 相关性 | 负向惩罚 |
|------|--------|--------|--------|----------|
| {trending}/4 | {controversy}/2 | {value}/3 | {relevance}/1 | -{neg_penalty} |

- **推荐类型**: {recommended_format}
- **推荐风格**: [高价值干货/犀利观点/热点评论/故事洞察/技术解析]
- **创作角度**: {angle}
- **评分依据**: {reasons}
- **证据出处**: {material_ids}
- **证据状态及待补项**: {evidence_status}, {evidence_gaps}
- **相似度命中（可选）**: {max_similarity} - matched: {matched_ids}

### Tier B：待定 (5-6分)

{本档候选，沿用上面的候选字段}

### Tier C：淘汰 (<5分)

{本档候选，沿用上面的候选字段}

## 创作建议

入选 {n} 个选题。
首推 {primary_candidate_id}（无首推时写“暂无”）。{reason}
```

Append the machine-readable handoff under the `### FILTER_JSON` heading. The fence contains valid JSON only.

### FILTER_JSON

```json
{
  "schema_version": "x_skills.filter.v1",
  "handoff_id": "2026-07-07T09:54:14Z-memory-hbm",
  "timestamp": "2026-07-07T10:00:00Z",
  "profile": {
    "domains": ["AI/科技", "投资理财"],
    "persona_style": "机制拆解"
  },
  "recommendation": {
    "primary_candidate_id": "T01",
    "reason": "这个切入点承接供需讨论，可用管理层展望说明为什么要继续跟踪供给。"
  },
  "items": [
    {
      "candidate_id": "T01",
      "topic": "HBM 会改变存储周期吗？",
      "material_ids": ["M01"],
      "angle": "由供需展望切入，说明看周期还需观察新增产能和涨价斜率。",
      "recommended_format": "short",
      "evidence_status": "ready",
      "evidence_gaps": [],
      "scores": {
        "trending": 3,
        "controversy": 2,
        "value": 3,
        "relevance": 1,
        "neg_penalty": 0
      },
      "final_score": 9,
      "tier": "A",
      "reasons": ["适合机制拆解，并有管理层展望可供引用。"],
      "similarity": {
        "max": 0.0,
        "matched": []
      }
    }
  ]
}
```

## Execution Steps

1. **Load materials** from x-collect or user input
2. **Read user profile** for relevance scoring and weights
3. **(Optional) SimilarityFilter** against rejected topics
4. **Score each material** on criteria and compute `FinalScore`
5. **Diversity adjustments (recommended)**:
   - Apply source/domain attenuation: `score *= 0.6^(N-1)` for repeated sources
   - Dedup per topic cluster: keep best-scoring item per cluster
6. **Categorize**: Tier A ≥7, Tier B 5-6, Tier C <5
7. **Output report** + `FILTER_JSON` with matching coverage and the evidence needed for handoff
8. **(Optional) Persist feedback-loop state**:
   - Write Tier C items to rejected set:
     - `python ~/.codex/skills/x-create/scripts/x_state.py reject --topic-json '{"title":"...","reason":"...","stage":"filter"}'`
   - Append event:
     - `python ~/.codex/skills/x-create/scripts/x_state.py event --event filter.scored --payload-json '{"accepted":3,"maybe":2,"rejected":7}'`

## Example

Input from x-collect:
```
素材1: Claude 4.5 Opus发布
素材2: AI编程助手对比评测
素材3: OpenAI最新裁员新闻
```

Scoring:
```
Claude 4.5 Opus发布:
- 热度: 4/4 (刚发布，热门话题)
- 争议性: 1/2 (性能vs价格讨论)
- 高价值: 3/3 (新能力详解)
- 相关性: 1/1 (AI/科技相关)
- 总分: 9/10 ✓ 入选

AI编程助手对比评测:
- 热度: 2/4 (持续话题)
- 争议性: 2/2 (Cursor vs Copilot争论)
- 高价值: 3/3 (实用对比)
- 相关性: 1/1 (科技相关)
- 总分: 8/10 ✓ 入选

OpenAI最新裁员新闻:
- 热度: 3/4 (近期热点)
- 争议性: 1/2 (有讨论)
- 高价值: 1/3 (信息价值有限)
- 相关性: 0/1 (非核心领域)
- 总分: 5/10 × 待定
```

## Customization

Users can customize weights in user-profile.md:
```yaml
scoring:
  trending: 4      # 热度权重
  controversy: 2   # 争议性权重
  value: 3         # 高价值权重
  relevance: 1     # 相关性权重
  threshold: 7     # 入选阈值
```

## Integration

Pass `FILTER_JSON` with the complete `MATERIALS_JSON` block or a subset of its records in the same envelope to `x-create`. If the user will be choosing from multiple offered candidates, include the records needed by those candidates. Preserve `handoff_id` and include the records referenced by the selected candidate's `material_ids` with their original IDs, links, and evidence limits. Forward the recommendation reason, angle, format, evidence status, and gaps. For manual or older input without IDs, pass the relevant original links or text alongside the JSON if available.

Suggest `/x-create {选题}` for a ready primary recommendation. When no primary candidate is ready, report what evidence is missing.
