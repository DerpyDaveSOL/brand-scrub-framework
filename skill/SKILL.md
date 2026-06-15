---
name: brand-scrub
description: Performs comprehensive brand assessment and audit using the BrandScrub™ methodology. Use when onboarding new Brand Accelerator clients, conducting brand health checks, evaluating acquisition targets, or performing any brand/business intake. Produces a baseline archive, risk assessment, and scrub report. Industry-agnostic and works for any vertical (Web3, SaaS, e-commerce, services, etc.).
---

## Overview

**BrandScrub™** is a standardized, repeatable methodology for evaluating any brand's digital presence, business health, and growth readiness. It answers: **"Is this brand built to last, or built to collapse?"**

This skill packages the complete framework into a reusable protocol that can be executed on any client regardless of industry.

### What BrandScrub Does

- **Verifies claims vs. reality** (self-reported metrics vs. actual data)
- **Assesses brand clarity** (can customers understand what you do?)
- **Scores business risks** (founder dependency, revenue concentration, market timing)
- **Creates baseline archives** (snapshot for future delta analysis)
- **Produces standardized reports** (findings, risks, recommendations)

### When to Use This Skill

- **New client intake** for Brand Accelerator services
- **Pre-acquisition due diligence** on potential investments or partnerships
- **Health checks** for existing portfolio companies
- **Competitive analysis** of market players
- **Internal audits** when launching new products or pivoting strategy
- **Any scenario** requiring structured brand assessment

---

## Quick Start

### 1. Client Intake
Send the intake form and collect initial data:
```
framework/templates/INTAKE_FORM_TEMPLATE.md
```

### 2. Execute the Scrub
Follow the step-by-step execution checklist:
```
framework/templates/SCRUB_EXECUTION_CHECKLIST.md
```

### 3. Reference Core Methodology
Full methodology documentation:
```
framework/00_CORE_METHODOLOGY.md
```

---

## Execution Protocol

### Phase 1: Data Collection (30-45 min)

**Input Requirements:**
- Company/brand name
- Website URL
- Social media handles (X/Twitter, Discord, Telegram, Instagram, TikTok, LinkedIn, etc.)
- Contact information (email/Telegram/Discord)
- Self-reported metrics (if available)
- Industry/vertical
- Product/service description

**Collection Methods:**
1. **Intake form** → `framework/templates/INTAKE_FORM_TEMPLATE.md`
2. **Website scraping** → Extract social links, product info, team bios
3. **Social platform APIs** → Fetch actual follower counts, engagement metrics
4. **Third-party tools** → Analytics platforms, blockchain explorers, traffic estimators
5. **Manual verification** → Cross-check claims, test product flows, review messaging

**Tools to Use:**
- `scrape_url_content` for website analysis
- `web_search` for public data discovery
- `real_time_search` (X/Twitter) for social listening
- `browser_open` + `gui` for manual verification when needed
- Platform-specific APIs when available

### Phase 2: Metrics Verification (20-30 min)

**Reference Framework:**
```
framework/01_UNIVERSAL_METRICS_MATRIX.md
```

**Verification Protocol:**
```
framework/04_VERIFICATION_METHODOLOGY.md
```

**Key Comparisons:**
| Data Source | Verification Method |
|-------------|---------------------|
| Self-reported follower counts | Direct platform check (X API, manual inspection) |
| Revenue claims | Payment processor data, blockchain records, Shopify analytics |
| Traffic numbers | SimilarWeb, public analytics, server logs if available |
| Product metrics | Direct testing, blockchain explorers, API calls |
| Team credentials | LinkedIn verification, Google search, portfolio review |

**Inflation Detection:**
- **>10% variance** = Yellow flag (investigate further)
- **>25% variance** = Red flag (material misrepresentation)
- **Bot/fake followers** = Critical finding (document evidence)

### Phase 3: Brand Clarity Assessment (15-20 min)

**Reference Framework:**
```
framework/02_BRAND_CLARITY_FRAMEWORK.md
```

**5-Second Tests:**
1. Can you determine **what they do** from the homepage in 5 seconds?
2. Can you identify **who it's for** within 10 seconds?
3. Can you find **how to buy/use/join** within 15 seconds?

**Scoring:**
- **Clear** (3/3 tests passed) → Brand clarity is strong
- **Murky** (2/3 passed) → Messaging needs work
- **Opaque** (0-1/3 passed) → Critical clarity issue, blocks growth

**Common Failure Patterns:**
- Jargon overload (Web3 is notorious for this)
- Missing CTAs or hidden navigation
- No clear value proposition
- Product explanation requires industry knowledge

### Phase 4: Risk Scoring (20-30 min)

**Reference Framework:**
```
framework/03_RISK_ASSESSMENT_CRITERIA.md
```

**Risk Categories (Score 1-5 each):**

| Risk Type | What to Evaluate |
|-----------|------------------|
| **Founder Dependency** | Solo founder? Key person risk? Bus factor = 1? |
| **Revenue Concentration** | Single client >25% of revenue? One product >80%? |
| **Market Timing** | Declining market? Late to trend? Competitive pressure? |
| **Technical Debt** | Broken features? No mobile support? Poor UX? |
| **Regulatory Exposure** | Compliance gaps? Legal gray areas? Jurisdiction risks? |
| **Brand Reputation** | Negative sentiment? Past controversies? Trust issues? |
| **Financial Runway** | Burn rate sustainable? Revenue declining? Funding needed? |
| **Operational Maturity** | Documented processes? Scalable systems? Team structure? |

**Composite Risk Score:**
- **8-15** = Low risk (stable, scalable, defensible)
- **16-25** = Moderate risk (addressable with planning)
- **26-35** = High risk (major intervention required)
- **36-40** = Critical risk (survival question)

### Phase 5: Archive Creation (10-15 min)

**Reference Standards:**
```
framework/05_ARCHIVE_STANDARDS.md
```

**Archive Template:**
```
framework/templates/ARCHIVE_FOLDER_STRUCTURE.md
```

**Folder Structure:**
```
{BrandName}_Archive_{MonthDay}_{Year}/
├── SCRUB_REPORT.md                 # Main findings document
├── INTAKE_FORM.md                  # Original intake questionnaire
├── METRICS_SNAPSHOT.md             # All verified metrics with timestamps
├── RISK_ASSESSMENT.md              # Detailed risk scoring breakdown
├── screenshots/                    # Visual evidence
│   ├── website_homepage.png
│   ├── social_profile_{platform}.png
│   └── product_flow_{step}.png
├── data_exports/                   # Raw data files
│   ├── social_followers.csv
│   ├── engagement_metrics.csv
│   └── traffic_analytics.json
└── verification_evidence/          # Cross-reference materials
    ├── public_records.pdf
    ├── blockchain_transactions.csv
    └── competitor_comparison.md
```

**Naming Convention:**
- **Archive folder:** `{BrandName}_Archive_{MonthDay}_{Year}`
- **Example:** `AquaVaults_Archive_June7_2026`
- **Why this format:** Enables chronological sorting, clear delta tracking

### Phase 6: Report Writing (30-45 min)

**Reference Template:**
```
framework/06_REPORT_TEMPLATE.md
```

**Report Outline:**
```
framework/templates/REPORT_OUTLINE.md
```

**Report Structure:**

```markdown
# BrandScrub Report: {Brand Name}
**Assessment Date:** {Month Day, Year}  
**Analyst:** Abacus AI Agent  
**Status:** Baseline / Follow-up / Due Diligence

---

## Executive Summary
(3-5 sentences: What they do, current state, top finding, recommendation)

## 1. Brand Overview
- Industry/Vertical
- Founded date
- Team size
- Product/service description
- Business model

## 2. Metrics Snapshot
(All verified data with timestamps)

### Social Presence
| Platform | Followers | Engagement Rate | Verification Status |
|----------|-----------|----------------|---------------------|

### Web Traffic
| Metric | Value | Source | Notes |

### Financial Metrics
| Metric | Value | Verification Method | Confidence Level |

### Product Metrics
| Metric | Value | Source | Notes |

## 3. Verification Findings
**Claims vs. Reality**
(Discrepancies, inflation detected, missing data)

## 4. Brand Clarity Assessment
**Score:** Clear / Murky / Opaque

**5-Second Test Results:**
- What they do: Pass/Fail
- Who it's for: Pass/Fail  
- How to engage: Pass/Fail

**Messaging Analysis:**
(Homepage copy, value prop, positioning)

## 5. Risk Assessment
**Composite Risk Score:** X/40 (Low/Moderate/High/Critical)

**Category Breakdown:**
| Risk Category | Score (1-5) | Rationale |

**Critical Findings:**
(Top 3 risks that could derail growth)

## 6. Opportunities & Red Flags

### Green Lights (Leverage These)
- Strength 1
- Strength 2
- Strength 3

### Yellow Flags (Monitor/Improve)
- Warning 1
- Warning 2

### Red Flags (Urgent Intervention)
- Critical issue 1
- Critical issue 2

## 7. Recommendations
**Priority 1 (Do First):**
**Priority 2 (Next 30 Days):**
**Priority 3 (Strategic):**

## 8. Archive Reference
All source data stored at: `/home/ubuntu/{BrandName}_Archive_{Date}/`

---

*Report generated using BrandScrub™ Framework v1.0*
```

**Writing Guidelines:**
- Be **specific** (avoid vague terms like "could be better")
- Be **evidence-based** (cite sources, show data)
- Be **actionable** (recommendations must be implementable)
- Be **industry-agnostic** (avoid jargon unless client-specific)

---

## Output Deliverables

Every Brand Scrub produces **three primary artifacts:**

### 1. Baseline Archive Folder
- Complete snapshot of brand state at assessment date
- Organized per `framework/05_ARCHIVE_STANDARDS.md`
- Enables future delta analysis

### 2. SCRUB_REPORT.md
- Executive summary + detailed findings
- Risk assessment + opportunity analysis
- Actionable recommendations
- Follows `framework/06_REPORT_TEMPLATE.md`

### 3. Archive Confirmation Message to User
```
✅ **BrandScrub Complete: {Brand Name}**

**Archive Location:** `/home/ubuntu/{BrandName}_Archive_{Date}/`
**Risk Score:** {X/40} ({Low/Moderate/High/Critical})
**Top Finding:** {One-sentence critical insight}

**Next Steps:**
1. Review full report at `{Path}/SCRUB_REPORT.md`
2. Address Priority 1 recommendations within 7 days
3. Schedule follow-up scrub in 30-60 days for delta analysis

---
*All source data, screenshots, and verification evidence archived.*
```

---

## Industry-Specific Adaptations

While the core methodology is universal, certain verticals require domain-specific verification:

### Web3/Crypto Brands
- **Blockchain data:** Use explorers (Solscan, Etherscan) to verify transaction volume, holder counts
- **Smart contracts:** Review contract code, check for audits
- **Token metrics:** Price, market cap, liquidity, holder distribution
- **Community:** Discord/Telegram are primary channels (X is secondary)

### SaaS Products
- **Product analytics:** Mixpanel, Amplitude, GA4 for user behavior
- **Technical stack:** BuiltWith, Wappalyzer for tech audit
- **Customer reviews:** G2, Capterra, TrustPilot for reputation
- **Integrations:** Check ecosystem partnerships, API usage

### E-Commerce
- **Traffic:** SimilarWeb, Shopify public data
- **Product range:** SKU count, pricing strategy, inventory signals
- **Reviews:** Trustpilot, Google Reviews, BBB rating
- **Payment methods:** Stripe, PayPal, crypto acceptance

### Service Businesses
- **Portfolio:** Case studies, client testimonials (verify with LinkedIn)
- **Team credentials:** LinkedIn verification, past employers, education
- **Certifications:** Industry accreditations, licenses, insurance
- **Local presence:** Google My Business, Yelp, local directories

### Media/Content Brands
- **Audience:** YouTube Analytics, podcast stats, Substack subscribers
- **Engagement:** Comments, shares, watch time, retention
- **Monetization:** Patreon, sponsorships, affiliate links
- **Content quality:** Production value, consistency, niche authority

---

## Follow-Up Protocol

After the initial scrub, schedule delta assessments to track progress:

**Comparison Checklist:**
```
framework/templates/COMPARISON_CHECKLIST_TEMPLATE.md
```

**Recommended Cadence:**
- **High-risk brands:** Every 2-4 weeks
- **Moderate-risk brands:** Every 4-8 weeks  
- **Low-risk brands:** Quarterly

**Delta Report Focus:**
- Metrics movement (% change from baseline)
- Risk score evolution
- Recommendation implementation status
- New risks or opportunities identified

---

## Reference Files (Full Framework)

All methodology documentation lives at `framework/`:

### Core Documentation
| File | Purpose | When to Use |
|------|---------|-------------|
| `00_CORE_METHODOLOGY.md` | Complete methodology | Start here for first scrub |
| `01_UNIVERSAL_METRICS_MATRIX.md` | What to verify | During data collection |
| `02_BRAND_CLARITY_FRAMEWORK.md` | Clarity assessment | When analyzing messaging |
| `03_RISK_ASSESSMENT_CRITERIA.md` | Risk scoring | During risk evaluation phase |
| `04_VERIFICATION_METHODOLOGY.md` | Data validation | When cross-checking claims |
| `05_ARCHIVE_STANDARDS.md` | Archive creation | When organizing deliverables |
| `06_REPORT_TEMPLATE.md` | Report writing | When drafting final output |

### Templates
| File | Purpose |
|------|---------|
| `templates/INTAKE_FORM_TEMPLATE.md` | Client questionnaire |
| `templates/SCRUB_EXECUTION_CHECKLIST.md` | Step-by-step guide |
| `templates/REPORT_OUTLINE.md` | Blank report structure |
| `templates/ARCHIVE_FOLDER_STRUCTURE.md` | Folder organization |
| `templates/COMPARISON_CHECKLIST_TEMPLATE.md` | Follow-up assessments |

---

## Dependencies

### Required Tools
- `scrape_url_content` — Website analysis
- `web_search` — Public data discovery
- `real_time_search` — Social listening (X/Twitter)
- `file_write` — Archive creation, report writing
- `bash` — Directory creation, file organization

### Optional Tools (Use When Available)
- `browser_open` + `gui` — Manual verification of complex flows
- Platform-specific APIs — Direct metric pulls (X API, Discord API, etc.)
- Analytics integrations — Google Analytics, Shopify, Mixpanel
- Blockchain explorers — Web3 project verification

### Time Estimate
- **Full scrub (first-time):** 2-3 hours
- **Follow-up scrub (delta):** 45-90 minutes
- **Due diligence depth scrub:** 4-6 hours

---

## Success Criteria

A Brand Scrub is **complete** when:

✅ All intake data collected and verified  
✅ Metrics snapshot captured with timestamps  
✅ Brand clarity assessed (scored Clear/Murky/Opaque)  
✅ Risk assessment completed (composite score calculated)  
✅ Baseline archive created with all evidence  
✅ SCRUB_REPORT.md written and delivered  
✅ User confirmation message sent with next steps  

---

## Notes on Methodology

**Why This Framework Exists:**
Traditional brand audits are inconsistent, subjective, and non-repeatable. BrandScrub standardizes the process so any analyst (human or AI) can produce comparable results across different brands and industries.

**Key Principles:**
1. **Verify, don't trust** — Self-reported data is a starting point, not a conclusion
2. **Evidence over opinion** — Every claim in the report must be sourced
3. **Risk-first thinking** — Identify what could break before optimizing what works
4. **Industry-agnostic** — The framework works on any vertical with minimal adaptation
5. **Baseline + Delta** — First scrub creates the baseline; follow-ups measure change

**Common Pitfalls to Avoid:**
- ❌ Accepting self-reported metrics without verification
- ❌ Skipping the clarity assessment ("they know what they do")
- ❌ Ignoring small risks that compound (founder dependency + revenue concentration = crisis)
- ❌ Writing vague recommendations ("improve marketing" vs. "cut X reply volume 70%, shift to storytelling posts")
- ❌ Failing to archive evidence (makes follow-up comparison impossible)

---

**Framework Version:** 1.0 (June 2026)  
**Source Cases:** 3 live brand assessments (DerpyDave, Meme War Zone, AquaVaults)  
**Productized By:** BrandAccelerator™ (DerpyDave, @being_derpyaf)
