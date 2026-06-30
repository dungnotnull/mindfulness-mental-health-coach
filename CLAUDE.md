# CLAUDE.md — Mindfulness & Mental Health Coach (CBT) (Skill #161)

**Slug:** `mindfulness-mental-health-coach`  •  **Cluster:** `health-wellness`  •  **Source idea:** 161  •  **Phase:** Built (v1)

## Tagline
Coaches stress management and mental wellbeing using CBT and mindfulness techniques, behind a mandatory safety screen.

## Problem This Skill Solves
Self-help mental-wellness advice often ignores risk screening and uses unproven techniques. This skill delivers evidence-based CBT/mindfulness coaching behind a mandatory safety screen that escalates crisis signals to professionals.

## Harness Flow Summary
1. **Intake** (`sub-intake`) — gather structured inputs, scope, goals.
2. **Safety screen** (`sub-safety-screener`) — screen red-flags before guidance.
3. **Framework selection** (`sub-framework-selector`) — choose named world-renowned framework(s).
4. **Research** (WebSearch/WebFetch + SECOND-KNOWLEDGE-BRAIN) — gather highest-tier evidence.
5. **Scoring** (`sub-scoring-engine`) — multi-dimensional weighted scores with citations.
6. **Challenge** — devil's-advocate review of assumptions and weak evidence.
7. **Compliance check** (`sub-compliance-check`) — verify against laws/standards.
**Roadmap** (`sub-improvement-roadmap`) — prioritized effort/impact recommendations.
**Synthesize** — assemble the professional deliverable; pass Quality Gates.

## Gates
- **Safety gate:** `sub-safety-screener` MUST run before any guidance (safety-gated cluster).
- **Compliance gate:** `sub-compliance-check` MUST run before final output (regulated content).

## Sub-skills
- `skills/sub-intake.md` — Intake & Context Gathering: Collect the structured inputs, scope, and goals needed to run the analysis; ask clarifying questions when key facts are missing.
- `skills/sub-safety-screener.md` — Safety Screener: Screen for red-flag conditions, contraindications, and risk factors before any guidance; insert disclaimers and escalate to a qualified professional when the situation exceeds safe self-help.
- `skills/sub-framework-selector.md` — Evaluation Framework Selector: Pick the most appropriate named world-renowned framework(s) for the case and justify the choice.
- `skills/sub-scoring-engine.md` — Scoring Engine: Apply the multi-dimensional rubric to produce weighted scores with evidence citations for each dimension.
- `skills/sub-compliance-check.md` — Compliance Check: Verify the output against applicable laws, regulations, and platform/industry standards before release; flag anything needing professional/legal review.
- `skills/sub-improvement-roadmap.md` — Improvement Roadmap: Generate a prioritized, effort/impact-ranked set of recommendations traceable to the scored findings.

## Tools Required
- `WebSearch`, `WebFetch` — live evidence and standards updates
- `Read`, `Write` — load knowledge base, emit deliverables
- `Bash` — run `tools/knowledge_updater.py`
- Skill tool — invoke sub-skills in sequence

## Knowledge Sources
- ArXiv: q-bio.NC
- Authoritative domain sources:
  - https://www.apa.org
  - https://www.nimh.nih.gov
  - https://www.mindful.org
  - https://pubmed.ncbi.nlm.nih.gov
- Crawl queries: CBT efficacy stress research; mindfulness MBSR evidence; mental health screening GAD-7 PHQ-9; stress management evidence-based

## Supporting Tools
- `tools/knowledge_updater.py` — crawl4ai pipeline that grows `SECOND-KNOWLEDGE-BRAIN.md` (weekly cron recommended).

## Active Development Tasks
- [x] Scaffold full deliverable set
- [x] Define 6 sub-skills
- [ ] Expand SECOND-KNOWLEDGE-BRAIN with first live crawl
- [ ] Add regression cases from real user runs

## Related Root Docs
- `PROJECT-detail.md` — full technical spec
- `PROJECT-DEVELOPMENT-PHASE-TRACKING.md` — phase roadmap
- `SECOND-KNOWLEDGE-BRAIN.md` — self-improving knowledge base
