# Universal Metrics Matrix
## What to Verify Across Any Industry

---

## Overview

This matrix defines the **complete set of metrics** that a BrandScrub assesses, organized into 5 pillars. Each metric includes:
- **What it measures** (definition)
- **How to verify it** (methodology)
- **Industry-specific equivalents** (crypto → universal)
- **Red flag thresholds** (when to worry)

---

## Pillar 1: Audience & Distribution (Weight: 30%)

### 1A. Social Media Presence

| Metric | Definition | How to Verify | Red Flag Threshold |
|---|---|---|---|
| **Follower count** (per platform) | Total followers/subscribers on each social platform | Visit profile directly; screenshot | N/A (context-dependent) |
| **Platform coverage** | Number of platforms with active presence (>1 post/week) | Check all 10+ major platforms | Active on <2 platforms |
| **Platform dependency %** | % of total audience on the single largest platform | Sum all platform audiences; calculate top-platform share | >70% on one platform |
| **Handle availability** | Whether the brand controls its preferred handle on all platforms | Search each platform for the brand's handle | Preferred handle squatted on any top-5 platform |
| **Verification status** | Whether accounts are verified/authenticated | Check verification badges | Unverified on primary platform |
| **Follower:following ratio** | Followers divided by following | Simple division from profile | <1.5:1 suggests follow-for-follow |
| **Follower growth rate** (30/90 day) | Net new followers as % of starting count | Compare intake data to verified current; request analytics | Negative growth; or >50% decline from prior period |
| **Audience quality signals** | Active %, verified %, geographic distribution | X Analytics (if available); engagement patterns | >30% inactive followers |

### 1B. Owned Communication Channels

| Metric | Definition | How to Verify | Red Flag Threshold |
|---|---|---|---|
| **Email subscribers** | Size of email list | Trust-only (cannot verify externally) | Zero email list for any brand with >1K social followers |
| **SMS/text subscribers** | Size of SMS list | Trust-only | N/A (industry-dependent) |
| **Community members** (Discord/Slack/Telegram/Forum) | Size of owned community platforms | Join and count; check online ratio | Community exists but <1% daily active |
| **Online/active ratio** | Members online now ÷ total members | Check at consistent time of day | <5% online during business hours |
| **Newsletter open rate** | % of emails opened | Trust-only; ask for ESP screenshot | <15% open rate |
| **Newsletter click rate** | % of opens that click | Trust-only | <2% CTR |

### 1C. Product/Customer Metrics (Industry-Specific Equivalents)

| Universal Metric | Crypto Equivalent | SaaS Equivalent | E-Commerce Equivalent | Service Business Equivalent |
|---|---|---|---|---|
| **Total customers/users** | Token holders / wallet addresses | Active subscribers | Customers with purchase history | Active client accounts |
| **Customer growth (30-day)** | Holder change / new wallets | MRR growth / new subscribers | New customer acquisition | New client signups |
| **Customer retention** | Holder retention rate | Churn rate / NRR | Repeat purchase rate | Client retention rate |
| **Product adoption** | Bonding curve progress / TVL | Feature adoption rate | Cart-to-purchase conversion | Project completion rate |
| **Transaction volume** | On-chain volume (SOL/ETH) | Usage volume / API calls | GMV / order count | Revenue per client |
| **Community engagement** | DAO participation / governance votes | Community forum activity | Review submission rate | NPS score / referral rate |

### How to Verify Product Metrics

| Industry | Verification Method |
|---|---|
| **Crypto/Web3** | DexScreener, CoinGecko, Etherscan/Solscan (on-chain data is public) |
| **SaaS** | Trust-only for most; check G2/Capterra reviews for usage signals |
| **E-Commerce** | Trust-only for revenue; check product reviews, shipping estimates for activity signals |
| **App** | App Annie / Sensor Tower for download estimates; App Store ratings/review count |
| **Local Business** | Google Business reviews, Yelp, foot traffic estimates |
| **Creator/Media** | Social Blade for YouTube; podcast download estimates from ranking |

---

## Pillar 2: Web Presence & Traffic (Weight: 20%)

### 2A. Website Fundamentals

| Metric | Definition | How to Verify | Red Flag Threshold |
|---|---|---|---|
| **Website exists and loads** | URL resolves, SSL active, page renders | Visit URL | No website / SSL error / broken |
| **Mobile responsive** | Site works on mobile devices | Test with mobile viewport | Not responsive (esp. if >50% mobile traffic) |
| **Social links present** | Links to social profiles visible on website | Inspect header/footer/sidebar | Missing links to active social accounts |
| **Team/About page** | Information about who runs the brand | Check navigation | No team page for any product handling money/data |
| **Contact information** | Way to reach the brand | Check footer/contact page | No contact method visible |

### 2B. Traffic Analytics

| Metric | Definition | Source | Red Flag Threshold |
|---|---|---|---|
| **Monthly pageviews** | Total page loads per month | Self-reported (request GA screenshot) | N/A (context-dependent) |
| **Unique visitors** | Distinct users per month | Self-reported | Pageviews:visitors ratio >20:1 (bot signal) |
| **Total sessions** | User visit sessions per month | Self-reported | Sharp decline (>30% MoM) without explanation |
| **Traffic source breakdown** | % from organic, paid, social, direct, referral, email | Self-reported | >80% from single source; >50% "unattributed" |
| **Pages per session** | Average pages viewed per visit | Self-reported | >15 pages/session without explanation (bot or misconfig) |
| **Bounce rate** | % of single-page sessions | Self-reported | >70% for non-blog content |
| **Return visitor rate** | % of visitors who have visited before | Self-reported | <5% for an established brand (no retention) |
| **Geographic concentration** | Top countries by traffic | Self-reported | >80% from a country that doesn't match the target market |
| **Device split** | Mobile vs. desktop vs. tablet | Self-reported | >80% mobile with desktop-only design |

### 2C. Traffic Anomaly Detection

Common anomalies to check:
| Anomaly | Signal | Likely Cause |
|---|---|---|
| Pageviews ↑↑ while visitors ↓↓ | Divergent trend | Bot traffic or analytics misconfiguration |
| >80% unattributed traffic | Source blindspot | UTM not configured; referrer stripping |
| Pages/session >20 | Extreme stickiness or bots | Power users OR bot scraping |
| 95%+ new visitors | No retention | Audience churns completely each month |
| Traffic collapses >50% MoM | Crash | Algorithm change, lost paid source, or seasonal |

---

## Pillar 3: Revenue & Business Health (Weight: 25%)

### 3A. Revenue Metrics

| Metric | Definition | How to Verify | Red Flag Threshold |
|---|---|---|---|
| **Monthly revenue** | Total income last complete month | Trust-only | $0 for a brand >6 months old |
| **Revenue sources** | Breakdown by stream | Trust-only | Single source >80% of total |
| **Revenue growth** (MoM/QoQ) | Period-over-period change | Trust-only; compare to audience growth for plausibility | Declining for 3+ consecutive months |
| **Revenue per user (ARPU)** | Revenue ÷ active users | Calculate from provided data | ARPU declining while acquisition costs rise |

### 3B. Cost & Sustainability

| Metric | Definition | Red Flag Threshold |
|---|---|---|
| **Monthly operating expenses** | Total monthly costs | Expenses >3x revenue with <12 months runway |
| **Monthly burn rate** | Revenue minus expenses (if negative) | Burn accelerating without revenue growth |
| **Cash balance** | Available capital | <6 months of runway at current burn |
| **Runway (months)** | Cash ÷ monthly burn | <6 months without a clear path to revenue |
| **Customer acquisition cost (CAC)** | Cost to acquire one customer | CAC > LTV |
| **Customer lifetime value (LTV)** | Total revenue from an average customer | LTV:CAC ratio <3:1 |
| **Unit economics** | Profit per transaction | Negative unit economics without scale path |

### 3C. Revenue Stage Assessment

| Stage | Revenue Signal | Burn Signal | Appropriate Risk Level |
|---|---|---|---|
| **Pre-launch** | $0 (expected) | Runway matters | Low (if launching soon) |
| **Pre-revenue** | $0 (concerning if >6mo old) | Runway critical | Medium–High |
| **Early revenue** | <$1K/month; <3 revenue streams | Still burning | Medium |
| **Growth** | >$1K/month; growing >10% MoM | Burn declining | Low–Medium |
| **Scale** | >$10K/month; unit economics positive | Profitable or near | Low |
| **Mature** | Stable; growth <5% MoM | Profitable | Maintenance risk only |

---

## Pillar 4: Team & Leadership (Weight: 15%)

### 4A. Team Composition

| Metric | Definition | Red Flag Threshold |
|---|---|---|
| **Total team size** | Founders + FTE + contractors | Solo founder for a product handling money/data |
| **Founder count** | Number of co-founders | Solo founder with no advisors |
| **Key roles filled** | Which critical functions have dedicated people | No marketing/growth role filled |
| **Key roles vacant** | Which critical functions are missing | >3 key roles vacant |
| **Advisors** | External advisors or board members | Zero advisors after 12+ months |
| **Founder experience** | Relevant industry experience; previous exits | No relevant experience + no advisors |
| **Equity split** | Distribution among founders | Highly unequal split with tension |
| **Team stability** | Departures in last 12 months | Multiple C-level departures |

### 4B. Key Roles Checklist

Check whether each role is filled, shared, or vacant:

| Role | Filled? | By Whom? | Notes |
|---|---|---|---|
| CEO/Founder | | | |
| Product/Technical Lead | | | |
| Marketing/Growth Lead | | | |
| Sales/Business Development | | | |
| Community/Customer Success | | | |
| Finance/Operations | | | |
| Legal/Compliance | | | |

### 4C. Founder Attention Audit

For small teams (≤5 people), the founder's time allocation IS the company's strategy:

| Signal | What It Means |
|---|---|
| Founder's public activity focuses on the brand | Aligned |
| Founder runs multiple projects and this one gets <20% of public attention | Attention split risk |
| Founder's social activity is mostly unrelated to the brand | Severe misalignment |
| Founder is publicly active on side projects that compete for the same audience | Strategic conflict |

---

## Pillar 5: Content & Engagement (Weight: 10%)

### 5A. Content Production

| Metric | Definition | Red Flag Threshold |
|---|---|---|
| **Posting cadence** | Posts per day/week across all platforms | <1 post/week on primary platform |
| **Content diversity** | Mix of content types (educational, promotional, engagement, community) | >80% single type (e.g., all reposts, all replies) |
| **Content quality** | Subjective assessment of production value, writing, originality | Low-effort filler dominating the feed |
| **Video content** | Video production frequency and quality | Zero video for a consumer brand |
| **Long-form content** | Blog posts, articles, newsletters | Zero long-form for a brand positioning as a thought leader |

### 5B. Engagement Metrics

| Metric | Definition | Benchmark | Red Flag |
|---|---|---|---|
| **Engagement rate** (X/Twitter) | (Likes + replies + RTs) ÷ impressions | 1–3% average; >5% exceptional | <0.5% |
| **Engagement rate** (Instagram) | (Likes + comments) ÷ followers | 1–5% average; >5% good | <1% |
| **Engagement rate** (TikTok) | (Likes + comments + shares) ÷ views | 3–10% average | <2% |
| **Avg. reach per post** | Average impressions/views per piece of content | Varies by audience size | Declining for 3+ consecutive months |
| **Content-to-conversion ratio** | % of content that drives measurable action | Varies | Zero content drives action |

### 5C. Brand Consistency

| Element | What to Check |
|---|---|
| **Visual identity** | Logo, colors, typography consistent across platforms? |
| **Tone of voice** | Writing style consistent across platforms? |
| **Messaging** | Core value proposition stated consistently? |
| **Bio alignment** | All platform bios tell the same story? |
| **Cross-linking** | All platforms link to each other and to the website? |

---

## Quick-Reference: Verification Priority by Industry

| Industry | Must-Verify (Public Data) | Trust-Only (Ask for Proof) | Don't Bother |
|---|---|---|---|
| **Crypto/Web3** | Token data, on-chain volume, contract audits, social followers, website | Revenue, expenses, team background | Internal processes |
| **SaaS** | Social followers, website, app store data, G2/Capterra reviews | Revenue, MRR, churn, team size | Internal tooling |
| **E-Commerce** | Social followers, website, product listings, customer reviews | Revenue, AOV, COGS, ad spend | Warehouse operations |
| **Local Business** | Google Business, Yelp, social followers, website | Revenue, foot traffic, employee count | Lease terms |
| **Creator/Media** | Social followers (all platforms), Social Blade data, website | Revenue, sponsorship rates, ad income | Contract details |
| **Agency/Services** | Social followers, website/portfolio, client testimonials | Revenue, client count, team size | Internal processes |

---

*Universal Metrics Matrix v1.0 — BrandScrub™ Framework*
