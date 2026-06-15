# Report Template Structure
## Standard Sections for Any BrandScrub Report

---

## Overview

Every BrandScrub report follows this section structure. Sections A–K are standard. Sections may be expanded or contracted based on the client's complexity, but the **section order and naming must remain consistent** across all reports for comparability.

---

## Report Header

```markdown
# {ClientName} — Complete Brand Scrub Report
**BrandScrub™ Assessment**
**Report Date:** {Date}
**Prepared by:** {Analyst / Team Name}
**Client #:** {Sequential Number}
**Classification:** Standalone Client Assessment
**Intake Form Submitted:** {Date or "N/A — social audit only"}
```

---

## Section A: Client Profile

**Purpose:** Establish who the client is, what they do, and the key facts about their business.

### Required Subsections

1. **Business Identity Table**
   | Field | Detail |
   |---|---|
   | Company Name | |
   | Industry | |
   | Founded | |
   | Current Stage | |
   | Business Model | |
   | Website | |
   | Primary Contact | |

2. **Founder/Leadership Profiles**
   - Name, role, experience, previous exits, equity split
   - For small teams: note who does what (many founders fill 4+ roles)

3. **Value Proposition**
   - Verbatim brand description from intake
   - Target audience
   - Stated competitive advantage

4. **Team Composition**
   - Roles filled vs. vacant (use ✅/❌ checklist format)
   - Team culture scores (if provided)

5. **Stage Contradictions** (if any)
   - Flag mismatches between self-reported stage and actual metrics

---

## Section B: Verified Metrics Dashboard

**Purpose:** Present all verified data in a single, scannable section.

### Required Subsections

1. **Social Media Metrics** — Every platform checked (even "zero/not present")
2. **Product/Customer Metrics** — Industry-specific (token holders, subscribers, customers, etc.)
3. **Website Metrics** — Traffic, sources, quality signals
4. **Revenue & Expenses** — Income, costs, burn rate, runway

### Format
Use tables with clear labels. Flag anomalies inline with ⚠️ icons and blockquote explanations.

---

## Section C: Self-Reported vs. Verified Comparison

**Purpose:** Establish credibility of the client's data and reveal blind spots.

### Required Elements
1. **Comparison table** with columns: Metric | Self-Reported | Verified | Delta | Assessment
2. **Integrity Verdict** (Honest / Accurate / Optimistic / Credibility Concern)
3. **Qualitative assessment gaps** — Where self-perception diverges from reality (e.g., brand consistency rated 4.8/5 but brand name is triple-identity confusion)

See `04_VERIFICATION_METHODOLOGY.md` for detailed scoring criteria.

---

## Section D: Brand Clarity Assessment

**Purpose:** Determine whether customers and prospects understand the brand.

### Required Elements
1. **5-Second Test result** with letter grade (A through F)
2. **Homepage hero text** quoted verbatim with analysis
3. **Social profile bio** quoted with analysis
4. **Brand identity cohesion assessment** (naming consistency, handle alignment, visual identity)
5. **"What Do You Do?" indicator** from intake form
6. **Supporting infrastructure check** (About page, How It Works, FAQ, Pricing, Testimonials)
7. **Brand clarity gaps** — Enumerated list of specific deficiencies
8. **Counterbalancing strengths** — What the brand does well (to balance the criticism)

See `02_BRAND_CLARITY_FRAMEWORK.md` for the complete scoring methodology.

---

## Section E: Risk Assessment Matrix

**Purpose:** Identify, categorize, and prioritize all risks.

### Required Elements
1. **Risk Dashboard table** — All 8 risk categories rated 🔴/🟠/🟡/🟢
2. **Deep-dive paragraphs** for every 🔴 Critical and 🟠 High risk
3. **Self-Assessment vs. Reality table** — Where client's risk perception diverges from verified reality
4. **Failure pattern identification** — Which of the 8 predictive failure patterns are present?

See `03_RISK_ASSESSMENT_CRITERIA.md` for scoring rubrics and failure pattern definitions.

---

## Section F: Competitive Positioning

**Purpose:** Place the brand in its market context.

### Required Elements
1. **Named competitors** from intake + analyst-identified competitors
2. **Scale gap table** (audience size, revenue, team size, age comparison)
3. **Differentiation analysis** — What's unique? Is it structural or executional? Is it defensible?
4. **Realistic competitive set** — Who they're actually competing against at their current scale (not aspirational)
5. **Strategic positioning assessment** — 1–2 paragraph synthesis

---

## Section G: Recommendations

**Purpose:** Provide specific, actionable, prioritized guidance.

### Priority Tiers
| Tier | Label | Timeline | Criteria |
|---|---|---|---|
| **P0** | Do This Week | 0–7 days | Critical blockers or trivial-effort, high-impact fixes |
| **P1** | Do This Month | 1–4 weeks | High-impact strategic moves requiring moderate effort |
| **P2** | Do in 1–2 Months | 4–8 weeks | Important but requires planning or resources |
| **P3** | Do in 3–6 Months | 8–24 weeks | Foundational changes with long-term payoff |

### Format for Each Recommendation
```markdown
### {Number}. {Action Title} ({Timeline})
**Problem:** {1–2 sentences describing the specific problem}
**Recommendation:** {Specific action to take}
**Expected Impact:** {What changes if they do this}
**Effort:** {Low / Medium / High}
```

### Quality Rules
- Every recommendation must be **specific** (not "improve social media")
- Every recommendation must include **effort estimate**
- Every recommendation must include **expected impact**
- Recommendations should reference data from earlier sections
- Include math where applicable ("At 1% conversion on 60K pageviews = 600 subscribers/month")

---

## Section H: Cross-Client Comparison (Optional)

**Purpose:** Contextual benchmarking against other assessed brands (only if the analyst has other scrubs to compare).

### Format
| Metric | Client A | Client B | **This Client** |
|---|---|---|---|
| [metric] | [value] | [value] | **[value]** |

**Note:** This section is internal/contextual. For standalone client deliverables, it may be excluded or replaced with industry benchmarks.

---

## Section I: Baseline Snapshot

**Purpose:** Lock all metrics at a specific point in time for future comparison.

### Required Elements
1. **Lock statement:**
   ```markdown
   > 🔒 LOCKED METRICS — All numbers below are as of {Date} and serve as the
   > official baseline for all future comparisons.
   ```

2. **Metric tables** organized by category:
   - Social & Audience
   - Website & Traffic
   - Revenue & Financial
   - Product/Customer
   - Content & Engagement

3. **Every metric must appear** — even zero/absent ones ("Discord Members: 0 (no presence)")

4. **Immutability:** This section must never be edited after initial creation. If corrections are needed, append a "Corrections" subsection — never modify the original values.

---

## Section J: Summary & Priority Matrix

**Purpose:** Executive-level synthesis and action roadmap.

### Required Elements
1. **Executive Assessment** — 3–5 sentence summary of the brand's overall health
2. **Top 3 Critical Issues** — The most important things to fix
3. **Priority Action Matrix** — All recommendations in a single table:

   | Priority | Action | Impact | Effort | Timeline |
   |:---:|---|---|---|---|
   | P0 | [action] | 🔴/🟠/🟡 | Low/Med/High | [when] |

---

## Section K: Archive Reference

**Purpose:** Link to all supporting files and evidence.

### Required Elements
1. **Archive folder path**
2. **File manifest** with description of each file
3. **Source document references** (intake form, research materials)

---

## Report Formatting Standards

| Element | Standard |
|---|---|
| **Headers** | H1 for report title; H2 for sections (A–K); H3 for subsections |
| **Tables** | Markdown tables with header row; align numbers right where possible |
| **Risk icons** | 🔴 Critical, 🟠 High, 🟡 Medium, 🟢 Minor |
| **Status icons** | ✅ Present/Good, ❌ Absent/Bad, ⚠️ Warning/Caution |
| **Blockquotes** | Use for verbatim client quotes and important callouts |
| **Anomaly flags** | Use ⚠️ with blockquote explanation inline |
| **Report length** | 400–700 lines of markdown (shorter for simple brands, longer for complex ones) |
| **Delivery formats** | Markdown (.md) + Word (.docx) + PDF (.pdf) |

---

*Report Template Structure v1.0 — BrandScrub™ Framework*
