# Archive Standards
## What to Capture, How to Organize, Naming Conventions

---

## Purpose

The archive serves three functions:
1. **Evidence preservation** — Screenshots and data proving the baseline state at a specific moment
2. **Comparison infrastructure** — Locked metrics that future assessments measure against
3. **Client deliverable** — A professional, self-contained package the client can reference

---

## Folder Structure

```
{ClientName}_Archive_{MonDD}_{Year}/
├── README.md                              # Archive index and navigation guide
├── BASELINE_SNAPSHOT_{MMMDD}.md           # Locked metrics (NEVER modify after creation)
├── BASELINE_SNAPSHOT_{MMMDD}.docx         # Same content, Word format
├── BASELINE_SNAPSHOT_{MMMDD}.pdf          # Same content, PDF format
├── {clientname}_complete_scrub.md          # Full scrub report
├── {clientname}_complete_scrub.docx       # Same, Word format
├── {clientname}_complete_scrub.pdf        # Same, PDF format
├── COMPARISON_CHECKLIST.md                # Template for follow-up assessment
├── COMPARISON_CHECKLIST.docx
├── COMPARISON_CHECKLIST.pdf
├── screenshots/                           # Visual proof folder
│   ├── x_profile.png                      # Primary X/Twitter profile
│   ├── x_profile_full.png                 # Full profile with pinned post
│   ├── website_homepage_top.png            # Homepage above the fold
│   ├── website_homepage_bottom.png         # Homepage below the fold
│   ├── {platform}_{element}.png            # Platform-specific screenshots
│   └── ...                                # Additional as needed
├── data/                                  # Raw data exports (optional)
│   ├── analytics_export.csv               # Traffic/analytics data
│   ├── social_metrics.csv                 # Social platform data
│   └── ...                                # Additional as needed
└── reports/                               # Sub-reports (if applicable)
    ├── {topic}_analysis.md                # Topical deep-dive reports
    └── ...                                # Additional as needed
```

---

## Naming Conventions

| Element | Convention | Example |
|---|---|---|
| Archive folder | `{ClientName}_Archive_{MonDD}_{Year}/` | `AquaVaults_Archive_June7_2026/` |
| Baseline snapshot | `BASELINE_SNAPSHOT_{MMMDD}.md` | `BASELINE_SNAPSHOT_JUNE7.md` |
| Complete scrub | `{clientname}_complete_scrub.md` | `aquavaults_complete_scrub.md` |
| Comparison checklist | `COMPARISON_CHECKLIST.md` | `COMPARISON_CHECKLIST.md` |
| Screenshots | `{platform}_{element}.png` | `x_profile_verified.png`, `telegram_screenshot.png`, `website_homepage_top.png` |
| README | `README.md` | `README.md` |

**Rules:**
- Folder names: PascalCase for client name, underscores as separators
- File names: lowercase with underscores (except README, BASELINE_SNAPSHOT, COMPARISON_CHECKLIST which are ALLCAPS)
- Dates: Full month name + day (e.g., `June7`, `JUNE7`)
- All deliverables exported in 3 formats: `.md` + `.docx` + `.pdf`

---

## Required Screenshots

Minimum screenshot set for every scrub:

| # | Screenshot | What It Captures | Filename Pattern |
|---|---|---|---|
| 1 | **Primary social profile** | Full profile (avatar, bio, follower count, verification badge) | `x_profile.png` |
| 2 | **Primary social profile expanded** | Profile + pinned post + recent posts | `x_profile_full.png` |
| 3 | **Website homepage (above fold)** | Hero section, navigation, primary CTA | `website_homepage_top.png` |
| 4 | **Website homepage (below fold)** | Footer, secondary content, social links | `website_homepage_bottom.png` |
| 5 | **Each active community platform** | Member count, online count, channel list (if applicable) | `{platform}_screenshot.png` |

**Additional screenshots as applicable:**
| Scenario | Screenshot Needed |
|---|---|
| Token/on-chain product | `dexscreener_token.png` or equivalent |
| App store listing | `appstore_listing.png` |
| Analytics dashboard (if client shares) | `analytics_dashboard.png` |
| Competitor comparison data | `competitor_{name}.png` |
| Dormant platform profiles | `instagram_profile.png`, `tiktok_profile.png` |
| Product/platform interface | `product_interface.png` |

---

## Baseline Snapshot Standards

The baseline snapshot is the **most important file** in the archive. It is the single source of truth for all future comparisons.

### Required Elements

1. **Header block:**
   ```markdown
   # {ClientName} Baseline Snapshot
   ## All Metrics as of {Full Date} — {Context}

   **Capture timestamp:** {Full Date}
   **Status at capture:** {CURRENT STATE}
   **Next comparison:** {Expected follow-up date}

   > 🔒 LOCKED METRICS — Do not modify this file after creation.
   ```

2. **Metric tables** organized by category:
   - Social & Audience
   - Website & Traffic
   - Revenue & Financial
   - Product/Customer
   - Content & Engagement
   - Competitive Position

3. **Each metric must include:**
   - The metric name
   - The baseline value
   - The source (how it was verified)
   - Notes (if applicable)

4. **Immutability statement:**
   ```markdown
   *Snapshot locked {date}. Do not modify — this is the baseline for all future comparisons.*
   ```

---

## Comparison Checklist Standards

Every archive must include a pre-built comparison checklist for the follow-up assessment.

### Required Elements

1. **Header with dates:**
   - Baseline date
   - Planned comparison date
   - Time elapsed

2. **Data collection table** for every baseline metric:
   | Metric | Baseline (Date) | New Value | Change | Source |
   |---|---|---|---|---|
   | [metric] | [locked value] | _______ | _______ | [where to look] |

3. **Strategic questions** to answer at follow-up:
   - Did key recommendations get implemented?
   - Which risks materialized?
   - What new risks emerged?

4. **Expected scenarios** (best/base/worst case):
   - What does success look like at this point?
   - What does failure look like?
   - What does "as expected" look like?

5. **Scoring framework** for the delta assessment.

---

## README Template

```markdown
# {ClientName} — Brand Scrub Archive
## Assessment Date: {Date}

---

### Quick Navigation

| Need | File |
|------|------|
| Locked baseline metrics | `BASELINE_SNAPSHOT_{DATE}.md` |
| Full scrub report | `{clientname}_complete_scrub.md` |
| Follow-up comparison guide | `COMPARISON_CHECKLIST.md` |
| Visual proof | `screenshots/` |
| Raw data | `data/` |

### Assessment Summary
[2–3 sentence overview of key findings]

### Key Metrics at Capture
| Metric | Value |
|---|---|
| [top metric 1] | [value] |
| [top metric 2] | [value] |
| [top metric 3] | [value] |

### Critical Risks Identified
1. [risk 1]
2. [risk 2]
3. [risk 3]

### Next Steps
- [ ] [action item 1]
- [ ] [action item 2]
- [ ] Follow-up comparison on {planned date}

---
*Archive created {date} by BrandScrub™ analysis process.*
```

---

## Quality Checklist

Before finalizing any archive:

- [ ] README exists and is complete
- [ ] Baseline snapshot is locked with date and immutability statement
- [ ] All deliverables exported in 3 formats (.md + .docx + .pdf)
- [ ] Minimum 5 screenshots captured and properly named
- [ ] Comparison checklist pre-built with all baseline values
- [ ] Folder naming follows convention
- [ ] File naming follows convention
- [ ] No placeholder text remains (no "_______" or "TODO")
- [ ] All screenshots are legible and properly cropped

---

*Archive Standards v1.0 — BrandScrub™ Framework*
