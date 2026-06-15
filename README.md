# BrandScrub™ Framework

> A standardized, repeatable methodology for evaluating any brand's digital presence, business health, and growth readiness.

**BrandScrub** answers one question: **"Is this brand built to last, or built to collapse?"**

It was developed through live assessments of brands across multiple verticals (Web3 launchpad, swap platform, memecoin directory) and generalized into an **industry-agnostic framework** applicable to any business — Web3, SaaS, e-commerce, services, and beyond.

---

## 📋 Table of Contents

- [What BrandScrub Is](#-what-brandscrub-is)
- [Key Features](#-key-features)
- [Methodology Highlights](#-methodology-highlights)
- [Quick Start](#-quick-start)
- [Repository Structure](#-repository-structure)
- [Usage Examples](#-usage-examples)
- [The Skill](#-the-skill)

---

## 🔍 What BrandScrub Is

BrandScrub is a **productized brand assessment service** — a complete protocol that takes an analyst from raw client intake to a finished, standardized scrub report. It removes guesswork by enforcing the same verification, scoring, and archiving standards on every engagement, so results are comparable across clients and over time.

Use it for:

- **New client intake** for Brand Accelerator services
- **Pre-acquisition due diligence** on investments or partnerships
- **Health checks** for existing portfolio companies
- **Competitive analysis** of market players
- **Internal audits** when launching products or pivoting strategy

---

## ✨ Key Features

| Feature | What It Does |
|---|---|
| **Claims vs. Reality verification** | Catches inflated/self-reported metrics by validating against actual data |
| **Brand Clarity grading** | Scores whether customers can understand what the brand does (5-second test) |
| **Standardized risk scoring** | Consistent rubrics for founder dependency, revenue concentration, market timing, and known failure patterns |
| **Universal Metrics Matrix** | A single checklist of what to verify across social, web, financial, and product dimensions — for any industry |
| **Baseline archives** | Snapshot standards that enable future delta / follow-up analysis |
| **Repeatable reports** | Section-by-section report template for a consistent deliverable every time |

---

## 🧭 Methodology Highlights

The framework is organized as a numbered protocol — start at `00` and work down:

| File | Purpose |
|------|----------|
| **`00_CORE_METHODOLOGY.md`** | The complete step-by-step scrub protocol (**start here**) |
| **`01_UNIVERSAL_METRICS_MATRIX.md`** | What to verify across any industry: social, web, financial, product |
| **`02_BRAND_CLARITY_FRAMEWORK.md`** | How to evaluate if customers understand the brand |
| **`03_RISK_ASSESSMENT_CRITERIA.md`** | Risk categories, scoring rubrics, and common failure patterns |
| **`04_VERIFICATION_METHODOLOGY.md`** | Self-reported vs. actual: how to catch inflation and validate data |
| **`05_ARCHIVE_STANDARDS.md`** | What to capture, how to organize it, naming conventions |
| **`06_REPORT_TEMPLATE.md`** | Section-by-section report structure for any scrub deliverable |

Every methodology document is also provided in **`.docx`** and **`.pdf`** for sharing with non-technical stakeholders.

---

## 🚀 Quick Start

Running a scrub from start to finish:

```text
1. INTAKE      → Send framework/templates/INTAKE_FORM_TEMPLATE.md to the client
2. EXECUTE     → Follow framework/templates/SCRUB_EXECUTION_CHECKLIST.md
3. VERIFY      → Validate claims with framework/04_VERIFICATION_METHODOLOGY.md
4. CLARITY     → Grade messaging with framework/02_BRAND_CLARITY_FRAMEWORK.md
5. RISK        → Score risks with framework/03_RISK_ASSESSMENT_CRITERIA.md
6. REPORT      → Write up using framework/06_REPORT_TEMPLATE.md
7. ARCHIVE     → Store the baseline per framework/05_ARCHIVE_STANDARDS.md
8. FOLLOW-UP   → Schedule a delta review with framework/templates/COMPARISON_CHECKLIST_TEMPLATE.md
```

> **Tip:** The full numbered methodology (`00`–`06`) gives the reasoning behind each step; the `templates/` give you ready-to-fill working documents.

---

## 🗂 Repository Structure

```
brand-scrub-framework/
├── README.md                          ← you are here
├── framework/                         ← the BrandScrub™ methodology
│   ├── README.md                      ← framework-level index
│   ├── 00_CORE_METHODOLOGY.{md,docx,pdf}
│   ├── 01_UNIVERSAL_METRICS_MATRIX.{md,docx,pdf}
│   ├── 02_BRAND_CLARITY_FRAMEWORK.{md,docx,pdf}
│   ├── 03_RISK_ASSESSMENT_CRITERIA.{md,docx,pdf}
│   ├── 04_VERIFICATION_METHODOLOGY.{md,docx,pdf}
│   ├── 05_ARCHIVE_STANDARDS.{md,docx,pdf}
│   ├── 06_REPORT_TEMPLATE.{md,docx,pdf}
│   ├── templates/                     ← ready-to-fill working documents
│   │   ├── INTAKE_FORM_TEMPLATE.{md,docx,pdf}
│   │   ├── SCRUB_EXECUTION_CHECKLIST.{md,docx,pdf}
│   │   ├── REPORT_OUTLINE.{md,docx,pdf}
│   │   ├── ARCHIVE_FOLDER_STRUCTURE.{md,docx,pdf}
│   │   └── COMPARISON_CHECKLIST_TEMPLATE.{md,docx,pdf}
│   └── examples/                      ← reference analysis
│       └── PATTERN_ANALYSIS.{md,docx,pdf}
└── skill/                             ← reusable agent skill
    └── SKILL.md
```

---

## 💡 Usage Examples

**Onboarding a new Brand Accelerator client**

1. Email the client `framework/templates/INTAKE_FORM_TEMPLATE.md`.
2. Once returned, open `framework/templates/SCRUB_EXECUTION_CHECKLIST.md` and work top to bottom.
3. Wherever the client's self-reported numbers appear, cross-check them using `framework/04_VERIFICATION_METHODOLOGY.md` (e.g., claimed engagement rate vs. actual).
4. Grade the homepage/bio with the 5-second test in `framework/02_BRAND_CLARITY_FRAMEWORK.md`.
5. Assign risk scores using the rubrics in `framework/03_RISK_ASSESSMENT_CRITERIA.md`.
6. Fill `framework/templates/REPORT_OUTLINE.md` (structured by `06_REPORT_TEMPLATE.md`) and deliver.
7. Save the baseline archive following `framework/05_ARCHIVE_STANDARDS.md`.

**Pre-acquisition due diligence**

Run the same protocol, but weight `03_RISK_ASSESSMENT_CRITERIA.md` (founder dependency, revenue concentration, burn rate) and `04_VERIFICATION_METHODOLOGY.md` heavily — these surface the gaps between the pitch and the reality.

**Scheduled follow-up / delta review**

Re-run the metrics in `01_UNIVERSAL_METRICS_MATRIX.md`, then use `framework/templates/COMPARISON_CHECKLIST_TEMPLATE.md` to quantify movement against the original baseline archive.

---

## 🧩 The Skill

`skill/SKILL.md` packages this entire framework into a reusable **agent skill** named `brand-scrub`. It encodes the execution protocol — data collection, verification, clarity grading, risk scoring, archiving, and reporting — so the scrub can be run consistently on any client, in any vertical.

The skill's internal references point at the `framework/` directory in this repository, making the repo fully self-contained.

---

*Framework v1.0 — Extracted from live brand assessments (June 2026).*
*BrandScrub™ is a productized service of BrandAccelerator™.*
