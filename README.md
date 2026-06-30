# Mindfulness & Mental Health Coach (CBT)

> An evidence-based coaching system that delivers CBT and mindfulness techniques behind a mandatory safety screen.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Status: Production Ready](https://img.shields.io/badge/Status-Production%20Ready-brightgreen.svg)]()
[![Phase: Complete](https://img.shields.io/badge/Phase-100%25%20Complete-success.svg)]()

---

## Overview

This skill provides stress management and mental wellbeing coaching using Cognitive Behavioral Therapy (CBT) and mindfulness techniques. It operates behind a mandatory safety screen that escalates crisis signals to professional resources, ensuring appropriate support for every situation.

### What It Does

- Screens for safety risks before providing any guidance
- Selects evidence-based frameworks (CBT, MBSR, ACT) matched to user needs
- Researches current evidence using authoritative sources
- Scores approaches across multiple dimensions with citations
- Generates prioritized improvement roadmaps
- Verifies compliance with laws and ethical standards before output

### What It Does NOT Do

- Diagnose mental health conditions
- Provide treatment or therapy
- Replace professional mental health care
- Make medical claims or guarantees
- Attempt crisis intervention beyond resource referral

---

## Features

### Safety-First Architecture

```
User Request → Safety Screen → [BLOCK if crisis] → Guidance
```

The safety screen runs FIRST, before any coaching guidance. If red flags are detected:
- Crisis resources are provided immediately
- Professional referral is recommended
- Normal guidance flow is blocked

### Evidence-Based Frameworks

| Framework | Best For | Evidence Strength |
|-----------|----------|-------------------|
| CBT | Thought patterns, anxiety, stress | Strong |
| MBSR | Stress reduction, sleep, habits | Strong |
| ACT | Values-based living, acceptance | Moderate-Strong |
| PERMA | Wellbeing enhancement | Moderate |

### Multi-Dimensional Scoring

Each approach is evaluated across 5 dimensions:

1. **Evidence-based technique fit (25%)** - Framework matched to need
2. **Safety & risk screening (30%)** - Crisis signals appropriately screened
3. **Personalization (15%)** - Tailored to context and preferences
4. **Progress measurability (15%)** - Defined, trackable indicators
5. **Sustainability & habit design (15%)** - Realistic, durable practice

### Self-Improving Knowledge Base

The system automatically updates its knowledge base weekly using:
- ArXiv research papers (q-bio.NC category)
- Authoritative sources (APA, NIMH, Mindful.org, PubMed)
- Relevance scoring and deduplication
- Graceful degradation when research unavailable

---

## Architecture

```
mindfulness-mental-health-coach/
├── skills/
│   ├── main.md                    # Main harness orchestration
│   ├── sub-intake.md              # Intake & context gathering
│   ├── sub-safety-screener.md     # Safety screening (MANDATORY gate)
│   ├── sub-framework-selector.md  # Framework selection
│   ├── sub-scoring-engine.md       # Multi-dimensional scoring
│   ├── sub-compliance-check.md    # Compliance verification
│   └── sub-improvement-roadmap.md  # Prioritized recommendations
├── tools/
│   └── knowledge_updater.py        # Weekly knowledge base updates
├── tests/
│   └── test-scenarios.md           # Comprehensive test scenarios
├── SECOND-KNOWLEDGE-BRAIN.md       # Self-improving knowledge base
├── PROJECT-detail.md               # Full technical specification
├── CLAUDE.md                       # Project instructions
└── README.md                       # This file
```

### Harness Flow

```
1. Intake → Gather comprehensive context
2. Safety Screen → MANDATORY gate (blocks if crisis detected)
3. Framework Selection → Choose evidence-based approach
4. Research → Gather current evidence from authoritative sources
5. Scoring → Evaluate across 5 dimensions with citations
6. Challenge → Test assumptions and alternatives
7. Compliance Check → Verify against laws/standards (blocks if issues)
8. Roadmap → Generate prioritized recommendations
9. Synthesis → Assemble professional deliverable
```

---

## Installation

### Prerequisites

- Python 3.8 or higher (for knowledge updater)
- Claude Code or compatible AI agent system

### Setup

1. Clone this repository:
```bash
git clone https://github.com/dungnotnull/mindfulness-mental-health-coach.git
cd mindfulness-mental-health-coach
```

2. Install Python dependencies (for knowledge updater):
```bash
pip install crawl4ai requests beautifulsoup4
```

3. Configure weekly knowledge updates (optional):
```bash
# Add to crontab for weekly execution
0 2 * * 0 /usr/bin/python3 /path/to/tools/knowledge_updater.py
```

---

## Usage

### As a Claude Code Skill

This skill integrates with Claude Code's skill system. Invoke it by name:

```
User: "I'm feeling overwhelmed with work stress. Can you help?"
```

The skill will:
1. Run intake to understand your situation
2. Screen for safety risks
3. Select appropriate frameworks
4. Research current evidence
5. Score the approach with citations
6. Generate a personalized roadmap

### Example Interactions

**Stress Management:**
```
Input: "I'm overwhelmed at work and can't switch off at home"
Output: Safety screen → MBSR + CBT plan with daily practices
```

**Sleep Difficulties:**
```
Input: "Racing thoughts keep me awake at night"
Output: Safety screen → CBT-I techniques + wind-down routine
```

**Habit Building:**
```
Input: "I want to build a daily mindfulness habit"
Output: Safety screen → MBSR micro-habit plan with tracking
```

**Crisis Response:**
```
Input: "I feel hopeless lately"
Output: Immediate crisis resources + professional referral
        (Normal guidance blocked)
```

---

## Safety & Compliance

### Mandatory Safety Screen

The safety screen is non-negotiable and runs before ANY guidance:

- **Crisis Signals:** Self-harm, harm to others, severe psychiatric symptoms
- **High-Risk Indicators:** Depression, anxiety, substance use, eating disorders
- **Moderate-Risk Factors:** Mild-moderate symptoms, recent life events

### Crisis Resources

When crisis signals are detected, these resources are provided:
- **Crisis Text Line:** Text HOME to 741741
- **National Suicide Prevention Lifeline:** Call or text 988 (US)
- **Emergency Services:** Call 911 (US) or local emergency number

### Compliance Framework

The system verifies output against:
- Medical/health regulations (FDA, FTC, HIPAA considerations)
- Mental health professional standards
- Platform/industry guidelines
- Data protection and privacy requirements

### Scope Limitations

This system:
- Provides educational and supportive information only
- Does not diagnose or treat mental health conditions
- Does not replace professional mental health care
- Always recommends professional care when clinically indicated
- Includes prominent disclaimers about limitations

---

## Evidence Base

### Key Research Sources

- **American Psychological Association (APA):** https://www.apa.org
- **National Institute of Mental Health (NIMH):** https://www.nimh.nih.gov
- **Mindful.org:** https://www.mindful.org
- **PubMed (NIH):** https://pubmed.ncbi.nlm.nih.gov
- **ArXiv (q-bio.NC):** Neuroscience and cognition research

### Representative Research

- **Hofmann et al. (2010):** CBT efficacy meta-analysis
- **Khoury et al. (2015):** Mindfulness interventions meta-analysis
- **A-Tjak et al. (2015):** ACT effectiveness meta-analysis
- **Segal et al. (2002):** MBCT for depression relapse prevention
- **Kabat-Zinn et al. (1992):** MBSR for chronic pain

---

## Development Status

### Phase Completion

| Phase | Status | Description |
|-------|--------|-------------|
| Phase 0 | ✅ Complete | Research & skill architecture |
| Phase 1 | ✅ Complete | Core sub-skills implementation |
| Phase 2 | ✅ Complete | Main harness & quality gates |
| Phase 3 | ✅ Complete | Knowledge base pipeline |
| Phase 4 | ✅ Complete | Testing & validation |
| Phase 5 | ✅ Complete | Integration & cross-skill wiring |

### Production Readiness

- ✅ All code is production-grade (no stubs or placeholders)
- ✅ Comprehensive safety and compliance checking
- ✅ Evidence-based frameworks with citations
- ✅ Self-improving knowledge base
- ✅ Detailed test scenarios with validation
- ✅ Full documentation
- ✅ Ready for open-source release

---

## Testing

### Test Scenarios

Five comprehensive test scenarios validate the system:

1. **Stress Management:** CBT + MBSR approach with evidence citations
2. **Sleep Anxiety:** CBT-I techniques with medical screening
3. **Habit Formation:** MBSR micro-habit plan with sustainability focus
4. **Crisis Signal:** Immediate escalation and flow blocking
5. **Degraded Mode:** Knowledge base fallback with limitation handling

Each scenario includes:
- Detailed execution steps for all 9 stages
- Expected behaviors and validation criteria
- Quality gate verification
- Edge case coverage

---

## Contributing

This project is part of the health-wellness cluster. Contributions are welcome:

1. Ensure all code passes quality gates
2. Maintain safety-first architecture
3. Include evidence citations for frameworks
4. Add tests for new features
5. Update documentation accordingly

### Development Guidelines

- Never bypass the safety screen
- Always include evidence citations
- Maintain scope limitations (no diagnostic/treatment claims)
- Test degraded mode handling
- Verify compliance before output

---

## License

MIT License - see LICENSE file for details.

---

## Acknowledgments

### Frameworks & Research
- **Cognitive Behavioral Therapy (CBT)** - Aaron Beck, Albert Ellis
- **Mindfulness-Based Stress Reduction (MBSR)** - Jon Kabat-Zinn
- **Acceptance and Commitment Therapy (ACT)** - Steven Hayes
- **PERMA Model** - Martin Seligman

### Assessment Tools
- **GAD-7** - Spitzer et al.
- **PHQ-9** - Kroenke et al.

### Institutions
- American Psychological Association (APA)
- National Institute of Mental Health (NIMH)
- National Institute for Health and Care Excellence (NICE)

---

## Disclaimer

This skill provides educational and wellness support only. It is not a substitute for professional mental health care, diagnosis, or treatment. If you are experiencing a mental health emergency, please contact emergency services or a crisis hotline immediately.

**For clinical mental health support, consult:**
- A licensed mental health professional
- Your primary care physician
- Your insurance's mental health benefits
- Local mental health resources

---

## Contact & Support

- **Repository:** https://github.com/dungnotnull/mindfulness-mental-health-coach
- **Issues:** https://github.com/dungnotnull/mindfulness-mental-health-coach/issues

**For Mental Health Support:**
- **Crisis Text Line:** Text HOME to 741741
- **National Suicide Prevention Lifeline:** 988 (US)
- **International Resources:** https://findahelpline.com/

---

*Built with care for wellbeing. Prioritizing safety, evidence, and ethical practice.*
