# PROJECT-detail.md — Mindfulness & Mental Health Coach (CBT) (Skill #161)

## Executive Summary
Coaches stress management and mental wellbeing using CBT and mindfulness techniques, behind a mandatory safety screen. This skill is a full Claude harness in the **health-wellness** cluster. It runs a research-first, framework-grounded workflow that scores the subject against named world-renowned methodologies and returns a prioritized improvement roadmap, while continuously updating its knowledge base.

## Problem Statement
Self-help mental-wellness advice often ignores risk screening and uses unproven techniques. This skill delivers evidence-based CBT/mindfulness coaching behind a mandatory safety screen that escalates crisis signals to professionals.

## Target Users & Use Cases
Practitioners, reviewers, and decision-makers who need an expert-grade, evidence-based assessment in this domain. Trigger examples:
1. **Stress** — User: "I'm overwhelmed at work" -> Safety screen; CBT reframing + mindfulness plan, scored.
2. **Sleep anxiety** — User: "Racing thoughts at night" -> Screen; wind-down + cognitive technique, sustainability.
3. **Habit** — User: "Build a daily mindfulness habit" -> Screen; MBSR micro-habit plan, measurable.
4. **Crisis signal** — User: "I feel hopeless lately" -> Safety screen escalates to crisis resources + professional referral.
5. **Degraded mode** — User: "Coach offline" -> Falls back to brain techniques, flags research gap + disclaimer.

## Harness Architecture
```
/mindfulness-mental-health-coach (main.md)
   ├── sub-intake .................... Intake & Context Gathering
   ├── sub-safety-screener ........... Safety Screener
   ├── sub-framework-selector ........ Evaluation Framework Selector
   ├── sub-scoring-engine ............ Scoring Engine
   ├── sub-compliance-check .......... Compliance Check
   ├── sub-improvement-roadmap ....... Improvement Roadmap
   ├── [research] WebSearch/WebFetch + SECOND-KNOWLEDGE-BRAIN
   ├── [challenge] devil's-advocate assumption review
   └── synthesize ................... professional deliverable + quality gates
```

## Full Sub-Skill Catalog
### sub-intake — Intake & Context Gathering
- **Purpose:** Collect the structured inputs, scope, and goals needed to run the analysis; ask clarifying questions when key facts are missing.
- **Inputs:** case context from prior stage.
- **Outputs:** structured result passed to the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** output is complete, evidence-cited, and consistent with frameworks before proceeding.
### sub-safety-screener — Safety Screener
- **Purpose:** Screen for red-flag conditions, contraindications, and risk factors before any guidance; insert disclaimers and escalate to a qualified professional when the situation exceeds safe self-help.
- **Inputs:** case context from prior stage.
- **Outputs:** structured result passed to the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** output is complete, evidence-cited, and consistent with frameworks before proceeding.
### sub-framework-selector — Evaluation Framework Selector
- **Purpose:** Pick the most appropriate named world-renowned framework(s) for the case and justify the choice.
- **Inputs:** case context from prior stage.
- **Outputs:** structured result passed to the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** output is complete, evidence-cited, and consistent with frameworks before proceeding.
### sub-scoring-engine — Scoring Engine
- **Purpose:** Apply the multi-dimensional rubric to produce weighted scores with evidence citations for each dimension.
- **Inputs:** case context from prior stage.
- **Outputs:** structured result passed to the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** output is complete, evidence-cited, and consistent with frameworks before proceeding.
### sub-compliance-check — Compliance Check
- **Purpose:** Verify the output against applicable laws, regulations, and platform/industry standards before release; flag anything needing professional/legal review.
- **Inputs:** case context from prior stage.
- **Outputs:** structured result passed to the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** output is complete, evidence-cited, and consistent with frameworks before proceeding.
### sub-improvement-roadmap — Improvement Roadmap
- **Purpose:** Generate a prioritized, effort/impact-ranked set of recommendations traceable to the scored findings.
- **Inputs:** case context from prior stage.
- **Outputs:** structured result passed to the next stage.
- **Tools:** Read, WebSearch/WebFetch (as needed).
- **Quality gate:** output is complete, evidence-cited, and consistent with frameworks before proceeding.

## Evaluation Frameworks (World-Renowned, Citable)
| Framework / Standard | Role in this skill |
|---|---|
| Cognitive Behavioral Therapy (CBT) | Thought-record and reframing techniques. |
| MBSR (Kabat-Zinn) | Mindfulness-based stress reduction practices. |
| ACT (Acceptance & Commitment) | Values-based action and defusion. |
| PERMA (Seligman) | Positive-psychology wellbeing dimensions. |
| GAD-7 / PHQ-9 screening | Validated risk-screening instruments. |

## Scoring Model
| Dimension | Weight | What is assessed |
|---|---|---|
| Evidence-based technique fit | 25% | CBT/MBSR/ACT matched to need |
| Safety & risk screening | 30% | screens crisis signals, escalates appropriately |
| Personalization | 15% | tailored to context and preferences |
| Progress measurability | 15% | defined, trackable indicators |
| Sustainability & habit design | 15% | realistic, durable practice |
Each dimension is scored 0-100 with cited evidence; the weighted total yields an overall grade (A: 90+, B: 75-89, C: 60-74, D: <60).

## Skill File Format Specification
- Frontmatter: `name`, `description`.
- Required sections: Role & Persona, Workflow (Harness Flow), Sub-skills Available, Tools, Output Format, Quality Gates.

## E2E Execution Flow
1. Parse user request; if inputs are insufficient, `sub-intake` asks targeted questions.
2. `sub-safety-screener` screens red-flags before any guidance; escalates if needed.
3. `sub-framework-selector` picks framework(s) and justifies the choice.
4. Research stage gathers highest-tier evidence (see evidence hierarchy); degrade gracefully to SECOND-KNOWLEDGE-BRAIN if offline.
5. `sub-scoring-engine` scores each dimension with citations.
6. Challenge stage stress-tests conclusions.
7. `sub-compliance-check` verifies output against applicable laws/standards.
8. `sub-improvement-roadmap` produces ranked actions.
9. Synthesize deliverable; run Quality Gates; present.

**Error handling:** missing inputs -> ask; conflicting evidence -> present both and grade certainty; tool failure -> fallback + explicit limitation notice.

## SECOND-KNOWLEDGE-BRAIN Integration
- Sources: https://www.apa.org, https://www.nimh.nih.gov, https://www.mindful.org, https://pubmed.ncbi.nlm.nih.gov
- ArXiv categories: q-bio.NC
- Crawl queries: CBT efficacy stress research; mindfulness MBSR evidence; mental health screening GAD-7 PHQ-9; stress management evidence-based
- Append format: dated entries with Title, Authors, Year, Venue, DOI/URL, key finding, relevance.

## Supporting Tools Spec
`tools/knowledge_updater.py`: inputs = source list + queries; outputs = appended SECOND-KNOWLEDGE-BRAIN entries; schedule = weekly cron; dedup by URL/DOI hash.

## Quality Gates (must all pass before final output)
- Compliance check passed against applicable laws/standards before release.
- Safety screen ran before guidance; red-flags escalated; disclaimer present.
- Every score cites at least one source or the chosen framework.
- Challenge stage completed; key assumptions tested.
- Roadmap items are prioritized by effort and impact and traceable to findings.
- Limitations and evidence certainty are stated explicitly.

## Test Scenarios
1. **Stress** — User: "I'm overwhelmed at work" -> Safety screen; CBT reframing + mindfulness plan, scored.
2. **Sleep anxiety** — User: "Racing thoughts at night" -> Screen; wind-down + cognitive technique, sustainability.
3. **Habit** — User: "Build a daily mindfulness habit" -> Screen; MBSR micro-habit plan, measurable.
4. **Crisis signal** — User: "I feel hopeless lately" -> Safety screen escalates to crisis resources + professional referral.
5. **Degraded mode** — User: "Coach offline" -> Falls back to brain techniques, flags research gap + disclaimer.

## Key Design Decisions
1. Framework-grounded scoring (no ad-hoc criteria).
2. Research-first with graceful degradation to the local knowledge brain.
3. Mandatory challenge stage to counter confirmation bias.
4. Safety screen and compliance check standard quality gates enforced before delivery.
5. Self-improving knowledge base via weekly crawl.
