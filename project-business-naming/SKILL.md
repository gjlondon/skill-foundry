---
name: project-business-naming
description: Create and evaluate names for projects, products, startups, and businesses with a structured discovery, strategy expansion, scoring, and validation workflow. Use when users ask to brainstorm names, compare options, refine a shortlist, or run high-level domain/handle/trademark risk checks.
---

# Project Business Naming

## Overview

Generate strong candidate names and defend them with clear reasoning. Prioritize memorability, clarity, distinctiveness, and practical viability (domain and handle fit, pronunciation, and obvious conflict checks).

## Intake Brief

Collect or infer these inputs before generating names:

- What is being named: company, product, feature, project, agency, etc.
- Target audience and market category.
- Brand personality: serious/playful, premium/accessible, technical/human.
- Must-include and must-avoid words, roots, and themes.
- Style constraints: length, language, phonetics, punctuation, abbreviations.
- Practical constraints: domain and social handle preferences, geography, legal risk tolerance.

If the brief is incomplete, continue with explicit assumptions instead of blocking.

## Workflow

### 1. Frame the Naming Territory

State the category conventions and decide where to conform versus differentiate.
Use at least 4 strategy families in every run:

- Descriptive (clear and literal).
- Suggestive/Evocative (metaphor or imagery).
- Constructed (portmanteau, blend, invented word).
- Structural plays (compound, clipping, prefix/suffix pattern, mild respelling).

See [strategy-catalog.md](references/strategy-catalog.md) for tactics.

### 2. Generate Broadly, Then Narrow

Generate 24 to 40 raw options first. Avoid premature filtering.
Then remove clear misses and keep 12 to 15 serious candidates.

### 3. Score with a Transparent Rubric

Score each serious candidate from 1 to 5 on:

- Memorability
- Clarity/Relevance
- Distinctiveness
- Pronunciation/Spelling Ease
- Brand Stretch Potential
- Domain/Handle Practicality

Use [scoring-rubric.md](references/scoring-rubric.md) for definitions and penalties.
Call out tradeoffs; do not hide weak dimensions.

### 4. Diagnose and Improve

For weak names, diagnose issues at these layers:

- Phonetic: awkward rhythm, ambiguous stress, difficult consonant clusters.
- Semantic: vague meaning, negative associations, weak emotional signal.
- Structural: overused morphemes, generic suffixes, poor visual form.
- Category/Cultural: cliché in category, unintended regional connotations.

Iterate by editing stems, swapping strategy family, or changing morphology.

### 5. Run Practical Validation

Run lightweight checks before final recommendations:

- Domain feasibility by testing likely TLD combinations and short variants.
- Social handle sanity (consistency and obvious collisions).
- Obvious trademark conflict screen (same category, famous marks).

Do not present legal conclusions. Mark legal checks as preliminary and recommend professional clearance for launch decisions.

## Anti-Patterns to Avoid

- Produce only one naming style.
- Rank names without showing criteria.
- Prefer novelty over pronounceability.
- Use trendy but exhausted patterns blindly.
- Ignore international pronunciation or negative connotations.
- Suggest names with obvious direct collisions.

## Output Format

Return results in this order:

1. Assumptions and constraints used.
2. Naming strategy coverage summary.
3. Shortlist table (8 to 12 entries) with scores and one-line rationale.
4. Top 3 recommendations with "why this wins," key risk, and best-fit use case.
5. Next-step validation checklist.

Use this shortlist table format:

| Name | Strategy | Total Score (/30) | Key Strength | Primary Risk |
|---|---|---:|---|---|
| ExampleName | Evocative | 25 | Memorable and ownable | Slightly abstract |

## Fast-Path Mode

When the user asks for "quick ideas," still provide quality guardrails:

- Ask up to 3 brief clarifying questions; if unanswered, proceed with assumptions.
- Provide at least 16 names across at least 4 strategy families.
- Highlight top 5 with concise rationale and one warning each.
