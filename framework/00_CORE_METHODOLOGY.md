# BrandScrub™ Core Methodology
## Step-by-Step Scrub Protocol

---

## Overview

A BrandScrub is a **structured, evidence-based assessment** of a brand's digital presence, business health, and growth readiness. It takes raw data from an intake form and independently verified sources, then produces an actionable report with locked baseline metrics, risk ratings, and prioritized recommendations.

**Duration:** 4–8 hours (analyst time)
**Inputs:** Completed intake form + public data access
**Outputs:** Scrub report + baseline snapshot + archive folder + comparison checklist

---

## The 7 Phases

```
Phase 1: Intake Processing      (30–45 min)
Phase 2: Independent Verification (60–90 min)
Phase 3: Brand Clarity Assessment  (30–45 min)
Phase 4: Risk Assessment           (30–45 min)
Phase 5: Competitive Positioning   (30–45 min)
Phase 6: Report Assembly           (60–90 min)
Phase 7: Archive & Handoff         (15–30 min)
```

---

## Phase 1: Intake Processing

### Objective
Extract, structure, and flag all data from the client's intake form.

### Steps

1. **Extract raw data** into a structured markdown file:
   - Company overview (name, industry, founded date, stage, business model)
   - Contact information
   - Founder/team profiles
   - Self-reported metrics (social, web, financial, product)
   - Self-assessed risk responses
   - Goals and concerns

2. **Flag inconsistencies immediately** (don't wait for verification):
   - Stage vs. revenue mismatch (e.g., "pre-revenue" but reports $33/month)
   - Business model uncertainty ("unknown" or contradictory answers)
   - Blank fields that should have data (revenue history for a 10-month company)
   - Self-assessment vs. data conflicts ("80% survival" but 100% platform concentration)

3. **Identify what's verifiable** vs. what must be taken on trust:
   - **Verifiable:** Social follower counts, website content, public reviews, on-chain data, app store metrics
   - **Trust-only:** Revenue figures, expenses, team morale, internal processes, cash balance

4. **Create the intake extraction document** with clear section headers matching the report structure.

### Output
`{ClientName}_intake_extracted.md`

---

## Phase 2: Independent Verification

### Objective
Verify every publicly observable claim. Document the delta between self-reported and actual.

See `04_VERIFICATION_METHODOLOGY.md` for detailed verification procedures.

### Steps

1. **Social Platform Sweep** — Check EVERY major platform, not just the ones they listed:

   | Platform | What to Verify | How |
   |---|---|---|
   | X/Twitter | Followers, following, posts, verified status, bio, pinned post, posting cadence | Visit profile directly |
   | Instagram | Followers, posts, reels, stories, bio, link | Visit profile directly |
   | TikTok | Followers, videos, likes, bio link status | Visit profile directly |
   | YouTube | Subscribers, videos, views | Visit channel directly |
   | LinkedIn | Followers, employees listed, company page | Visit page directly |
   | Facebook | Followers/likes, posts, reviews | Visit page directly |
   | Telegram | Members, online count | Join or view public group |
   | Discord | Members, online count, channel activity | Join server |
   | Reddit | Subreddit members, post frequency | Search subreddit |
   | Email List | Cannot verify externally | Trust only |

2. **Website Audit** — Visit the actual website and document:
   - Does it load? SSL? Mobile responsive?
   - What does the hero section say? (5-second test)
   - Are social links present? Where?
   - What CTAs are visible?
   - What trust signals exist? (testimonials, partner logos, security badges, team page)
   - Navigation structure and content organization

3. **Handle & Namespace Audit** — For every platform:
   - Is the brand's preferred handle available?
   - Is it squatted by someone else?
   - Are there SEO collisions with unrelated brands sharing the name?
   - Google the brand name — does the brand appear in the top 3 results?

4. **Product/Service Verification** (industry-specific):
   - **E-commerce:** Check product listings, pricing, reviews, shipping info
   - **SaaS:** Check pricing page, feature list, free trial availability
   - **Marketplace:** Check listings count, activity, user reviews
   - **Web3/Crypto:** Check token data (DexScreener, CoinGecko), smart contract verification, audit reports
   - **Service Business:** Check portfolio, case studies, Google Business reviews
   - **App:** Check app store listing, ratings, download estimates

5. **Build the Verification Comparison Table:**

   | Metric | Self-Reported | Verified | Delta | Assessment |
   |---|---|---|---|---|
   | [metric] | [their number] | [your number] | [+/- %] | ✅ Honest / ⚠️ Inflated / ❌ Fabricated |

6. **Assign Integrity Verdict:**
   - **Under-reporters:** All verifiable metrics lower than actual → strong trust signal
   - **Accurate reporters:** Within ±10% on all metrics → normal trust level
   - **Over-reporters:** 1–2 metrics inflated by >20% → moderate caution
   - **Fabricators:** Multiple metrics grossly inflated or invented → credibility crisis

### Output
- Verification comparison table (included in report)
- Screenshots of all verified platforms (saved to archive)

---

## Phase 3: Brand Clarity Assessment

### Objective
Determine whether customers and prospects can understand what the brand does, who it's for, and why it matters.

See `02_BRAND_CLARITY_FRAMEWORK.md` for the complete scoring rubric.

### Steps

1. **Run the 5-Second Test** on the website homepage:
   - Load the page cold (no prior context)
   - Read only what's visible above the fold
   - Can you answer: "What does this company do?" and "Who is it for?"
   - Grade: A (instantly clear) through F (completely opaque)

2. **Run the 5-Second Test on the primary social profile** (usually X/Twitter):
   - Read the bio, pinned post, and last 3 posts
   - Same questions: What and Who?

3. **Assess Brand Identity Cohesion:**
   - Is the brand name consistent across all platforms?
   - Are there multiple brand names creating confusion? (e.g., parent company vs product vs token)
   - Is the visual identity (logo, colors, tone) consistent?
   - Does the content match the stated value proposition?

4. **Check the "What Do You Do?" Indicator:**
   - From the intake form: How often do customers ask this?
   - From the content: Is there educational/explainer content?
   - From the website: Is there an "About" or "How It Works" page?

5. **Assign Brand Clarity Grade:**
   - **A:** Instantly clear to any visitor. Strong identity. Consistent everywhere.
   - **B:** Mostly clear but missing 1–2 elements. Minor inconsistencies.
   - **C:** Partially clear. Significant gaps in messaging. Identity fragmentation.
   - **D:** Confusing. Multiple brands or vague messaging. Customers regularly don't understand.
   - **F:** Completely unclear. Brand is invisible or indistinguishable.

### Output
Brand Clarity section in report with grade and specific gaps identified.

---

## Phase 4: Risk Assessment

### Objective
Identify, categorize, and rate all risks to the brand's survival and growth.

See `03_RISK_ASSESSMENT_CRITERIA.md` for the complete risk taxonomy and scoring rubrics.

### Steps

1. **Score each of the 8 Universal Risk Categories:**

   | # | Category | What You're Assessing |
   |---|---|---|
   | 1 | Platform Dependency | % of audience on top platform; fallback options |
   | 2 | Revenue Sustainability | Revenue vs. expenses; burn rate; runway |
   | 3 | Brand Clarity | Can customers understand the product? |
   | 4 | Team & Leadership | Solo founder risk; key role vacancies; attention split |
   | 5 | Competitive Positioning | Defensibility; scale gap; moat strength |
   | 6 | Audience Retention | Growth trajectory; churn; engagement trends |
   | 7 | Operational Resilience | What breaks if one thing fails? |
   | 8 | Reputation & Trust | Controversies; trust signals; security posture |

2. **Rate each risk:**
   - 🔴 **Critical** — Existential threat. Must address immediately or business fails.
   - 🟠 **High** — Serious problem. Will constrain growth and may become critical.
   - 🟡 **Medium** — Notable concern. Should address within 1–3 months.
   - 🟢 **Minor** — Worth noting but not urgent. Fix opportunistically.

3. **Compare self-assessment to reality:**
   - Pull the client's own risk responses from the intake form
   - Place them next to your verified findings
   - Call out any dangerous over-confidence (e.g., "80–100% survival" when 100% audience is on one platform)

4. **Write deep-dive paragraphs** for any risk rated Critical or High.

### Output
Risk Dashboard table + deep-dive sections for Critical/High risks.

---

## Phase 5: Competitive Positioning

### Objective
Understand where the brand sits in its market and whether its differentiation is real.

### Steps

1. **Map the competitive landscape:**
   - Use the client's self-identified competitors from the intake form
   - Add 1–2 competitors the client may not have named but should know about
   - Research each: audience size, product scope, pricing, market position

2. **Build the Scale Gap Table:**

   | Metric | Competitor A | Competitor B | Client |
   |---|---|---|---|
   | Audience Size | X | X | X |
   | Revenue/Pricing | X | X | X |
   | Product Breadth | X | X | X |
   | Team Size | X | X | X |
   | Age | X | X | X |

3. **Validate the differentiation claim:**
   - What does the client say makes them different?
   - Is this actually unique, or do competitors offer it too?
   - Is the differentiation **structural** (hard to copy) or **executional** (anyone could replicate)?
   - Could a well-funded competitor replicate it in <6 months?

4. **Identify the realistic competitive set:**
   - Clients often compare themselves to aspirational giants (like a $33/month startup naming CoinGecko as a competitor)
   - Identify who they're **actually competing against** at their current scale
   - Suggest the correct strategic framing

### Output
Competitive positioning section with scale gap table, differentiation analysis, and realistic competitive set.

---

## Phase 6: Report Assembly

### Objective
Assemble all findings into a structured, actionable report.

See `06_REPORT_TEMPLATE.md` for the complete section-by-section template.

### Steps

1. **Assemble the report** following the standard section order:
   - A. Client Profile
   - B. Verified Metrics Dashboard
   - C. Self-Reported vs. Verified Comparison
   - D. Brand Clarity Assessment
   - E. Risk Assessment Matrix
   - F. Competitive Positioning
   - G. Recommendations (prioritized P0–P3)
   - H. Cross-Client Comparison (if applicable)
   - I. Baseline Snapshot (locked metrics)
   - J. Summary & Priority Matrix
   - K. Archive Reference

2. **Write recommendations** as prioritized action items:
   - **P0 (Do This Week):** Critical blockers or trivial fixes
   - **P1 (Do This Month):** High-impact strategic moves
   - **P2 (Do in 1–2 Months):** Important but requires more effort
   - **P3 (Do in 3–6 Months):** Foundational changes that pay off over time

3. **Include specific, actionable language:**
   - BAD: "Improve your social media presence"
   - GOOD: "Add email capture form to your Browse Coins page. At 1% conversion on 60K pageviews, this generates ~600 subscribers/month."

4. **Quality check:**
   - Every claim backed by data (no vague assertions)
   - Every risk rating justified with specific evidence
   - Every recommendation includes effort estimate and expected impact
   - Baseline snapshot has explicit date lock

### Output
`{ClientName}_complete_scrub.md` (primary deliverable)

---

## Phase 7: Archive & Handoff

### Objective
Preserve all evidence, create comparison infrastructure, and deliver to client.

See `05_ARCHIVE_STANDARDS.md` for folder structure and naming conventions.

### Steps

1. **Create the archive folder:**
   ```
   {ClientName}_Archive_{MonthDay}_{Year}/
   ├── README.md
   ├── BASELINE_SNAPSHOT_{DATE}.md / .docx / .pdf
   ├── {clientname}_complete_scrub.md / .docx / .pdf
   ├── COMPARISON_CHECKLIST.md / .docx / .pdf
   ├── screenshots/
   │   ├── x_profile.png
   │   ├── website_homepage.png
   │   ├── [platform]_[element].png
   │   └── ...
   └── data/ (optional: raw exports, CSV dumps)
   ```

2. **Lock the baseline snapshot** with explicit date and "do not modify" language.

3. **Generate the comparison checklist** with:
   - Every baseline metric in a before/after table
   - Strategic questions to answer at the next check-in
   - Expected scenarios (best/base/worst case)
   - Scoring framework for delta assessment

4. **Export deliverables** in 3 formats: `.md` + `.docx` + `.pdf`

5. **Schedule the follow-up** (typically 2–4 weeks after initial scrub).

### Output
Complete archive folder + scheduled follow-up date.

---

## Quality Standards

### Every Scrub MUST:
- [ ] Check **every major platform** (even if the answer is "zero / not present")
- [ ] Run the **5-second brand clarity test** on website AND primary social profile
- [ ] Build a **self-reported vs. verified comparison table** with integrity verdict
- [ ] Rate **all 8 risk categories** with severity levels
- [ ] Lock a **dated baseline snapshot** that can never be modified
- [ ] Capture **visual proof** (screenshots) for every verified platform
- [ ] Deliver **prioritized recommendations** (P0–P3) with specific action language
- [ ] Include a **comparison checklist** for follow-up assessments
- [ ] Export in **3 formats** (Markdown + DOCX + PDF)
- [ ] Create a **structured archive folder** with README

### Every Scrub MUST NOT:
- [ ] Accept self-reported metrics at face value without independent verification
- [ ] Skip platforms because the client said "N/A" (verify absence independently)
- [ ] Use vague risk language ("could be a problem") — always rate with 🔴/🟠/🟡/🟢
- [ ] Deliver recommendations without effort estimates and expected impact
- [ ] Modify baseline snapshots after they're locked

---

*BrandScrub™ Core Methodology v1.0 — June 2026*
