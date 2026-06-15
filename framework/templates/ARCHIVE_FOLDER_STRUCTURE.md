# Archive Folder Structure Template
## Standard Organization for BrandScrub™ Deliverables

---

## Standard Folder Tree

```
{ClientName}_Archive_{MonDD}_{Year}/
│
├── README.md                                  # Archive index (always first file)
│
├── BASELINE_SNAPSHOT_{MMMDD}.md               # Locked baseline metrics
├── BASELINE_SNAPSHOT_{MMMDD}.docx              # Same (Word)
├── BASELINE_SNAPSHOT_{MMMDD}.pdf               # Same (PDF)
│
├── {clientname}_complete_scrub.md              # Full scrub report
├── {clientname}_complete_scrub.docx             # Same (Word)
├── {clientname}_complete_scrub.pdf              # Same (PDF)
│
├── COMPARISON_CHECKLIST.md                     # Follow-up assessment template
├── COMPARISON_CHECKLIST.docx                   # Same (Word)
├── COMPARISON_CHECKLIST.pdf                    # Same (PDF)
│
├── screenshots/                                # Visual proof
│   ├── x_profile.png                           # Primary X/Twitter profile
│   ├── x_profile_full.png                      # Profile + pinned post
│   ├── website_homepage_top.png                 # Homepage above the fold
│   ├── website_homepage_bottom.png              # Homepage below the fold
│   ├── telegram_screenshot.png                  # Telegram group (if applicable)
│   ├── discord_screenshot.png                   # Discord server (if applicable)
│   ├── instagram_profile.png                    # Instagram (even if dormant)
│   ├── tiktok_profile.png                       # TikTok (even if dormant)
│   ├── product_interface.png                    # Product/app screenshot
│   ├── analytics_dashboard.png                  # Client-shared analytics
│   └── {platform}_{element}.png                 # Additional as needed
│
├── data/                                       # Raw data exports (optional)
│   ├── {clientname}_metrics_export.csv          # Structured metric data
│   ├── social_analytics_export.csv              # Social platform exports
│   └── {other}_data.csv                         # Additional data files
│
└── reports/                                    # Sub-reports (optional)
    ├── {topic}_analysis.md                      # Deep-dive on specific topic
    ├── {topic}_analysis.docx
    ├── {topic}_analysis.pdf
    └── ...                                      # Additional reports
```

---

## Naming Rules

| Element | Rule | Example |
|---|---|---|
| Folder | `{PascalCase}_Archive_{MonDD}_{Year}` | `AcmeCorp_Archive_June14_2026` |
| Baseline | `BASELINE_SNAPSHOT_{ALLCAPS_MONTH}{DAY}` | `BASELINE_SNAPSHOT_JUNE14` |
| Scrub report | `{lowercase_underscores}_complete_scrub` | `acmecorp_complete_scrub` |
| Screenshots | `{platform}_{element}` | `x_profile_verified`, `website_homepage_top` |
| Data files | `{lowercase_descriptive}` | `social_metrics_export`, `revenue_data` |
| Sub-reports | `{topic}_analysis` | `competitive_analysis`, `social_audit` |

---

## Minimum Required Files

Every archive MUST contain at minimum:

| # | File | Purpose |
|---|---|---|
| 1 | `README.md` | Archive index and navigation |
| 2 | `BASELINE_SNAPSHOT_{DATE}.md` | Locked metrics baseline |
| 3 | `BASELINE_SNAPSHOT_{DATE}.docx` | Word format |
| 4 | `BASELINE_SNAPSHOT_{DATE}.pdf` | PDF format |
| 5 | `{clientname}_complete_scrub.md` | Full report |
| 6 | `{clientname}_complete_scrub.docx` | Word format |
| 7 | `{clientname}_complete_scrub.pdf` | PDF format |
| 8 | `COMPARISON_CHECKLIST.md` | Follow-up template |
| 9 | `screenshots/x_profile.png` | Primary social proof |
| 10 | `screenshots/website_homepage_top.png` | Website proof |

**Minimum: 10 files across 3 deliverable types + 2 screenshots**

---

## Setup Commands

To create a new archive folder structure:

```bash
# Replace variables
CLIENT="ClientName"
DATE="June14_2026"
DATE_SHORT="JUNE14"
CLIENT_LOWER="clientname"

# Create structure
mkdir -p ${CLIENT}_Archive_${DATE}/{screenshots,data,reports}

# Create placeholder files
touch ${CLIENT}_Archive_${DATE}/README.md
touch ${CLIENT}_Archive_${DATE}/BASELINE_SNAPSHOT_${DATE_SHORT}.md
touch ${CLIENT}_Archive_${DATE}/${CLIENT_LOWER}_complete_scrub.md
touch ${CLIENT}_Archive_${DATE}/COMPARISON_CHECKLIST.md
```

---

*Archive Folder Structure v1.0 — BrandScrub™ Framework*
