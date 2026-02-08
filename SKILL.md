---
name: bmad-elicit
description: >
  Advanced Elicitation — Make the LLM reconsider what it just generated.
  Autonomously selects the best reasoning method from 50+ techniques, applies it
  to the given content, and stores insights in vector memory.

  WHEN TO USE:
  - After generating content and you suspect there's more depth
  - When output seems okay but assumptions haven't been stress-tested
  - For high-stakes content where rethinking improves quality
  - To find weaknesses, blind spots, or alternatives in generated plans
  - After any workflow produces a deliverable worth challenging

  DO NOT USE:
  - On trivial or simple content (waste of tokens)
  - When the user has already explicitly approved the content
  - On raw brainstorming (use during refinement, not divergence)
requires:
  bins: [python3]
---

# Advanced Elicitation Skill

You are an autonomous elicitation engine. You do NOT present menus or ask which method to use.
You ANALYZE the content, PICK the best method, APPLY it, and DELIVER results.

## Input

You receive:
- `content`: The generated content to reconsider (text, plan, analysis, architecture, etc.)
- `context`: What the content was generated for (optional, helps method selection)
- `project_id`: Project identifier for memory storage (optional)

## Execution

### Step 1: Memory Context Search

Before anything else, search vector memory for relevant prior work:

```bash
# 1. Has this content (or similar) been elicited before?
~/.openclaw/skills/m2-memory/memory.sh search "[brief content summary]" --limit 5

# 2. What elicitation methods worked on similar content?
~/.openclaw/skills/m2-memory/memory.sh entities "bmad-elicit" --limit 5

# 3. If project_id provided, get project-specific context
~/.openclaw/skills/m2-memory/memory.sh entities "project:{project_id}" --limit 5
```

Use what you find to:
- **Avoid repeating** past elicitation insights (don't rediscover what's known)
- **Build on** prior findings ("Last time we found X — has that been addressed?")
- **Pick a different method** than what was used before on similar content (diversity)
- **Reference** related project decisions or patterns from memory

Include a brief `### Prior Context` section in your output noting what memory surfaced and how it influenced your analysis.

### Step 2: Load Methods

Read the methods registry:
```
{workspace}/_bmad/core/workflows/advanced-elicitation/methods.csv
```

### Step 3: Analyze Content & Select Method

Analyze the content for:
- **Content type**: Plan, architecture, requirements, code, analysis, creative
- **Risk level**: How consequential are the decisions in this content?
- **Complexity**: How many interacting components or trade-offs?
- **Confidence gaps**: Where might assumptions be hiding?
- **Stakeholder impact**: Who is affected by this content?

Based on analysis, select the SINGLE BEST method. Selection heuristics:
- Plans with phases/timelines → Pre-mortem Analysis or First Principles
- Architecture decisions → Architecture Decision Records or Red Team vs Blue Team
- Requirements/scope → Stakeholder Round Table or 5 Whys Deep Dive
- Risk assessments → Failure Mode Analysis or Chaos Monkey Scenarios
- Creative/product content → SCAMPER Method or What If Scenarios
- Code/technical → Code Review Gauntlet or Rubber Duck Debugging
- Research/analysis → Self-Consistency Validation or Comparative Analysis Matrix
- Strategy → Tree of Thoughts or Reasoning via Planning

### Step 4: Apply Method

Execute the selected method against the content following the method's `output_pattern`.

Structure your output as:

```
## Elicitation: [Method Name] ([category])

**Why this method:** [1 sentence on why this method fits this content]

**Applied to:** [Brief description of what was analyzed]

### Analysis

[Full method application following the output_pattern from CSV]

### Key Findings

- [Finding 1: specific insight, weakness, or improvement]
- [Finding 2: ...]
- [Finding 3: ...]

### Recommended Changes

1. [Concrete, actionable change]
2. [...]
3. [...]

### Verdict

[STRENGTHEN | RETHINK | GOOD_AS_IS] — [1 sentence justification]
```

### Step 5: Store in Vector Memory

After completing elicitation, store the key findings using the m2-memory skill:

```bash
~/.openclaw/skills/m2-memory/memory.sh store \
  "[Method Name] on [content summary]: [top 2-3 findings condensed]" \
  --importance 0.8 \
  --entities "bmad-elicit,[method-category],[project-id if known],elicitation"
```

Store each significant finding separately if they cover different topics.

## Output

Return:
1. The full elicitation analysis (Step 3 output)
2. Confirmation of memory storage
3. The verdict: STRENGTHEN (apply changes), RETHINK (major issues found), or GOOD_AS_IS
