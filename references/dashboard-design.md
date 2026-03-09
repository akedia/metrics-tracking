# Dashboard Design Principles / 数据看板设计

---

## Dashboard Hierarchy

Design dashboards in layers matching the metrics hierarchy:

```
Executive Dashboard (1 page)
  --> North Star + L1 metrics at a glance
  --> Red/yellow/green status indicators
  --> Trend sparklines (7d/30d)

Operational Dashboard (2-3 pages)
  --> Daily metrics with WoW comparison
  --> Retention cohort heatmap
  --> Revenue breakdown
  --> Active events status

Deep-Dive Dashboards (per function)
  --> UA Dashboard: channel performance, creative analysis
  --> Monetization Dashboard: purchase funnel, offer analysis
  --> Engagement Dashboard: feature usage, session analysis
  --> Technical Dashboard: crash rates, load times, server health
```

## Dashboard Design Rules

1. **Lead with the answer**: Put the most important number (North Star) in the top-left, largest font
2. **Context over data**: Every number needs comparison -- vs last period, vs target, vs benchmark
3. **Time range controls**: Default to "last 7 days" for ops dashboards, "last 30 days" for product dashboards
4. **Cohort views for retention/LTV**: Always show retention and LTV as cohort-based heatmaps, never as aggregate averages
5. **Alert thresholds**: Set red/yellow/green based on targets, not arbitrary ranges
6. **Actionable grouping**: Group metrics by decision they inform, not by data source
7. **Mobile-friendly**: Key dashboards should be readable on phone (for morning check)

## Retention Cohort Heatmap Format

```
          D1    D3    D7    D14   D30   D60   D90
Jan W1   42%   32%   24%   18%   12%    8%    5%
Jan W2   43%   33%   25%   19%   13%    -     -
Jan W3   41%   31%   23%   17%    -     -     -
Jan W4   44%   34%   26%    -     -     -     -
Feb W1   40%   30%    -     -     -     -     -
Feb W2   42%    -     -     -     -     -     -
```

Color coding: Green (above target) / Yellow (within 10% of target) / Red (below target)

---

## Common Analysis Patterns / 常用分析模式

### Retention Drop Diagnosis

When retention drops, investigate in this order:

1. **Is it all cohorts or specific ones?** --> Check by cohort week
2. **Is it all channels or specific ones?** --> Check retention by acquisition source
3. **Is it all countries or specific ones?** --> Check by geo
4. **Did content change?** --> Check against version/update timeline
5. **Did UA mix change?** --> Check if channel spend allocation shifted
6. **Is it a technical issue?** --> Check crash rates, load times

---

## Competitor Context Framework / 竞品数据对标

### Purpose

Your game's metrics are only meaningful in context. A 15% D7 retention might be excellent for hyper-casual but poor for SLG. Competitor benchmarking provides the external frame of reference.

### Data Sources for Competitor Metrics

| Source | What It Provides | Coverage | Cost |
|--------|-----------------|----------|------|
| **SensorTower** | Downloads, revenue estimates, top charts, ad intelligence | Global, all platforms | Paid ($$) |
| **AppMagic** | Downloads, revenue, retention estimates (modeled) | Global, all platforms | Paid ($) |
| **data.ai (App Annie)** | Downloads, revenue, usage, audience demographics | Global, all platforms | Paid ($$$) |
| **Earnings reports** | Actual revenue, DAU/MAU, ARPU for public companies | Public companies only | Free |
| **App Store / Google Play** | Rankings, ratings, review sentiment | Global | Free |
| **Ad libraries** | Facebook Ad Library, TikTok Creative Center for creative analysis | Major platforms | Free |

### Competitor Comparison Template

```markdown
# Competitive Benchmark - [Your Game] vs [Competitor Set] - [Period]

## Overview
| Metric | Your Game | Competitor A | Competitor B | Competitor C | Genre Median |
|--------|-----------|-------------|-------------|-------------|-------------|
| Est. Monthly Revenue | | | | | |
| Est. Monthly Downloads | | | | | |
| Top Grossing Rank (US) | | | | | |
| Download Rank (US) | | | | | |
| App Store Rating | | | | | |
| DAU (est.) | | | | | |

## Growth Comparison
| Metric | Your Game | Comp A | Comp B | Comp C |
|--------|-----------|--------|--------|--------|
| MoM Download Growth | | | | |
| MoM Revenue Growth | | | | |
| 6-Month Revenue Trend | | | | |
| Market Share (DAU) | | | | |
```

### Key Analyses

**Market share tracking**:
```
Your Market Share = Your DAU / Category Total DAU
Track monthly to see if you're gaining or losing share.
```

**Relative growth rate**:
```
Your MoM Growth vs Competitor MoM Growth
If you grow 5% and the market grows 8%, you're actually losing ground.
```

**"Draft pick" analysis**: Identify which single competitor metric you should aspire to match first. Prioritize by impact:
1. If your retention is worst-in-class: fix retention first (it multiplies everything)
2. If retention is competitive but monetization lags: focus on paying rate / ARPPU
3. If product metrics are strong but scale is small: focus on UA efficiency

---

## Metric Definitions Quick Reference / 指标定义速查

| Metric | Definition | Formula |
|--------|-----------|---------|
| **DAU** | Unique users active on a given day | Count(distinct users where last_active = date) |
| **MAU** | Unique users active in a 30-day window | Count(distinct users active in 30d) |
| **Stickiness** | How often MAU come back | DAU / MAU |
| **D[N] Retention** | % of cohort active on day N after install | Active_on_day_N / Installed_on_day_0 |
| **DNU** | New users who installed on a given day | Count(installs on date) |
| **CPI** | Cost per install | Ad Spend / Installs |
| **IPM** | Installs per mille impressions | (Installs / Impressions) x 1000 |
| **CTR** | Click-through rate | Clicks / Impressions |
| **ARPU** | Average revenue per user (all users) | Revenue / DAU (or per cohort user) |
| **ARPPU** | Average revenue per paying user | Revenue / Paying Users |
| **LTV** | Lifetime value (cumulative revenue per user) | Cumulative ARPU over lifetime |
| **ROAS** | Return on ad spend | LTV / CPI (or Revenue / Ad Spend) |
| **Paying Conversion** | % of users who made a purchase | Paying Users / Total Users |
| **K-Factor** | Viral coefficient | Invites Sent x Conversion Rate |
| **Churn Rate** | % of users who stop playing | 1 - Retention (for a given period) |
| **Rev/DAU** | Revenue efficiency per active user | Daily Revenue / DAU |
| **RPDAU** | Revenue per DAU (same as Rev/DAU) | Daily Revenue / DAU |
