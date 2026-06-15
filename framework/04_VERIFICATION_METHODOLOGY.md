# Verification Methodology
## Self-Reported vs. Actual: How to Validate Client Data

---

## Principle

> **"Trust, but verify. Then report the delta."**

Every intake form contains a mix of accurate data, honest guesses, optimistic rounding, and occasional fabrication. The analyst's job is NOT to catch liars — it's to establish a **verified baseline** that both the client and the analyst can trust.

The delta between self-reported and verified data is itself a diagnostic signal:
- **Under-reporters** (verified > self-reported) = strong trust signal
- **Accurate reporters** (±10%) = normal
- **Over-reporters** (self-reported > verified by >20%) = caution needed
- **Fabricators** (gross inflation or invented metrics) = credibility crisis

---

## Verification Tiers

### Tier 1: Independently Verifiable (Must Verify)
Data points you can check without the client's help. **Always verify these.**

| Data Point | Verification Method | Time Required |
|---|---|---|
| Social media follower counts | Visit each profile directly | 2 min per platform |
| Social media post count | Visit profile | 1 min |
| Verification/checkmark status | Check profile badge | 30 sec |
| Bio text and links | Read profile | 1 min |
| Website existence, SSL, basic functionality | Visit URL | 2 min |
| Website content (hero text, navigation, social links, team page) | Browse the site | 10–15 min |
| Handle availability on other platforms | Search each platform | 2 min per platform |
| Google search results for brand name | Google it | 2 min |
| App store listing (if applicable) | Search App Store / Google Play | 3 min |
| Public reviews (Google, Yelp, G2, Capterra, Trustpilot) | Search review platforms | 5 min |
| On-chain data (crypto only) | DexScreener, Etherscan, Solscan | 5 min |
| Product pricing (if public) | Visit pricing page | 2 min |

### Tier 2: Client-Assisted Verification (Request Proof)
Data you can't verify independently but can ask for screenshots or exports.

| Data Point | What to Request | Red Flags |
|---|---|---|
| Website traffic (pageviews, visitors, sessions) | GA4 screenshot showing date range and metrics | Numbers don't match what's stated; screenshot looks edited |
| Email list size | ESP dashboard screenshot (Mailchimp, ConvertKit, etc.) | Round numbers (exactly 1,000) |
| Engagement rates | Platform analytics screenshot | "Per Grok" or AI-estimated rates |
| Revenue/financial data | Stripe/payment dashboard screenshot (with sensitive data redacted) | Reluctance to share any proof |
| App downloads/MAU | App Store Connect or Google Play Console screenshot | |
| Ad spend and ROAS | Ad platform dashboard screenshot | |

### Tier 3: Trust-Only (Cannot Verify)
Data you must accept at face value. **Flag but don't challenge.**

| Data Point | Why Unverifiable | Mitigation |
|---|---|---|
| Cash balance / runway | Private financial information | Note as "self-reported; not independently verified" |
| Team morale / culture scores | Subjective self-assessment | Cross-reference with observable signals (team turnover, public disputes) |
| Internal processes | Not externally visible | Look for proxy signals (documentation quality, response time) |
| Founder experience claims | Can partially verify via LinkedIn/public records | Google founder names; check LinkedIn |
| Equity split / tension | Private legal matter | Note as "self-reported" |

---

## The Verification Comparison Table

This table is a **required section** in every scrub report.

### Format

| Metric | Self-Reported | Verified | Delta | Verification Method | Assessment |
|---|:---:|:---:|:---:|---|---|
| X Followers | [number] | [number] | [+/- %] | Direct profile visit | ✅/⚠️/❌ |
| Telegram Members | [number] | [number] | [+/- %] | Direct group visit | ✅/⚠️/❌ |
| Monthly Revenue | [number] | [number or "unverified"] | [if available] | Trust-only | ✅/⚠️ |
| Engagement Rate | [number] | [estimated range] | [if available] | Observed post performance | ✅/⚠️/❌ |
| ... | ... | ... | ... | ... | ... |

### Assessment Icons
| Icon | Meaning | Criteria |
|---|---|---|
| ✅ **Honest** | Self-reported matches or is lower than verified | Within ±10% OR under-reported |
| ⚠️ **Inflated** | Self-reported is moderately higher than verified | Over-reported by 10–50% |
| ❌ **Fabricated** | Self-reported is grossly higher than verified, or data doesn't exist | Over-reported by >50% OR metric is invented |
| 🟦 **Unverifiable** | Cannot be independently checked | Trust-only metric |

---

## Integrity Verdict Framework

After completing the verification table, assign an overall integrity verdict:

### ✅ HONEST REPORTERS
**Criteria:** All verifiable metrics are accurate or under-reported.
**What it signals:** Founders are building genuinely and not inflating to impress. Strong trust foundation for the advisory relationship.
**Report language:** *"All self-reported metrics verified at or above claimed levels. This is a strong credibility signal — under-reporting is rare and indicates founders who prioritize accuracy over optics."*
**Observed in:** CrypticPump (under-reported X followers by 11.5%, Telegram by 2.6%, token holders by 9.7%)

### ✅ ACCURATE REPORTERS
**Criteria:** All verifiable metrics within ±10%.
**What it signals:** Normal data hygiene. Founders are reporting from dashboards, not guessing.
**Report language:** *"Self-reported metrics align with independently verified data within normal variance."*

### ⚠️ OPTIMISTIC REPORTERS
**Criteria:** 1–2 metrics inflated by 10–50%; others accurate.
**What it signals:** Likely rounding up or using a favorable measurement method. Not dishonest, but not precise.
**Report language:** *"Most metrics verified accurately. [Specific metric(s)] showed moderate inflation (±X%), likely due to [measurement method difference / rounding / outdated data]."*

### ❌ CREDIBILITY CONCERN
**Criteria:** Multiple metrics inflated by >50%, OR key metrics appear fabricated.
**What it signals:** Founders are either deeply uninformed about their own data or intentionally misleading.
**Report language:** *"Significant discrepancies found between self-reported and verified data. [Specific details]. Recommend all self-reported metrics be treated with caution until independently validated."*
**Observed in:** AquaVaults (claimed "100%" engagement rate; actual ~12%)

---

## Common Inflation Patterns

| What They Inflate | How to Catch It | Why They Do It |
|---|---|---|
| **Follower counts** | Compare to live profile (always up-to-date) | Used old number that was rounded up |
| **Engagement rate** | Calculate from observed posts; check methodology | Used AI tool estimate instead of actual analytics |
| **Website traffic** | Request GA4 screenshot; cross-reference with platform analytics (Shopify, etc.) | Different analytics tools give different numbers |
| **Revenue** | Request payment dashboard screenshot; calculate from known metrics (volume × fee rate) | Counting gross volume as revenue |
| **Team size** | Count named individuals vs. claimed FTE | Counting advisors, part-time helpers, and future hires as current team |
| **Brand consistency** | Self-rated 4.8/5 but brand name is 3 names in a trenchcoat | Founders see their brand through the lens of their own understanding, not a stranger's |
| **Platform survival** | Check actual platform dependency % | Founders believe their product would survive; they forget their audience wouldn't find them |

---

## Verification Workflow

```
1. Extract all quantitative claims from intake form
   ↓
2. Categorize each as Tier 1 / Tier 2 / Tier 3
   ↓
3. Verify all Tier 1 metrics (independently)
   ↓
4. Request proof for Tier 2 metrics (screenshots)
   ↓
5. Flag Tier 3 metrics as "self-reported; unverified"
   ↓
6. Build the Verification Comparison Table
   ↓
7. Assign the Integrity Verdict
   ↓
8. Include in report Section C
```

**Total time for verification phase:** 45–90 minutes (depending on number of platforms and industry complexity).

---

*Verification Methodology v1.0 — BrandScrub™ Framework*
