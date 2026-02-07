---
name: metrics-tracking
description: |
  Game product metrics tracking, analysis, and review system for game PMs.
  Use when: (1) Setting up or reviewing product metrics hierarchy (North Star, L1, L2),
  (2) Running weekly/monthly/quarterly metrics reviews with trend analysis,
  (3) Designing dashboards or reporting templates for game operations,
  (4) Setting OKRs and targets for retention, LTV, ARPU benchmarks,
  (5) Analyzing launch performance vs projections,
  (6) Reviewing UA efficiency (CPI, ROAS, LTV/CPI ratio).
  Triggers: "metrics review", "metrics tracking", "OKR", "dashboard design",
  "retention analysis", "LTV analysis", "UA review", "launch review",
  "数据复盘", "指标分析", "数据看板", "指标追踪", "周报数据",
  "留存分析", "付费分析", "买量复盘", "运营数据", "产品指标"
---

# Game Product Metrics Tracking

A comprehensive metrics framework for game product managers covering metric hierarchies, review cadences, goal setting, and dashboard design -- all tailored to the game industry.

## DataIn Integration / 数据源集成

**You have access to the `datain-query` skill** which can pull real game metrics from the DataIn API. When performing any metrics review, always suggest pulling actual data first:

```
Available via datain-query:
- Retention: D1, D3, D7, D14, D30, D60, D90
- LTV: by cohort day (7d, 30d, 60d, 90d, 180d, 365d)
- ROI: by cohort day, by channel, by country
- ARPU / ARPPU: by cohort
- DNU: daily new users by channel/country
- DAU: daily active users
- Revenue: daily/monthly, by game
- CPU: cost per user (CPI equivalent)
```

When running a metrics review, start by querying DataIn for the relevant time period before analyzing trends.

---

## 1. Game Metrics Hierarchy / 游戏指标体系

### North Star Metric / 北极星指标

The single metric that best captures the core value your game delivers. Choose based on game type:

| Game Genre | Recommended North Star | Why |
|------------|----------------------|-----|
| SLG / 4X | Weekly Active Paying Users | Paying engagement drives long-term revenue in deep strategy games |
| Casual / Puzzle | D7 Retention | Habit formation is the key growth driver |
| Mid-core RPG | DAU | Active base size drives both social features and revenue |
| Hyper-casual | D1 Retention | Fast churn makes early retention the critical filter |
| Live-service / Gacha | Monthly Revenue per DAU | Monetization efficiency across the active base |
| Battle Royale / Competitive | Peak Concurrent Users (PCU) | Matchmaking quality depends on concurrent population |

### L1 Health Indicators / 一级健康指标

These are the 4-6 metrics that, together with the North Star, give a complete picture of game health. They map to the game lifecycle funnel:

```
Acquisition --> Activation --> Engagement --> Retention --> Monetization --> Referral
```

| Pillar | Key L1 Metrics | Healthy Range (varies by genre) |
|--------|---------------|-------------------------------|
| **Acquisition** | DNU, CPI, IPM (installs per mille), organic ratio | Organic > 30% of total installs |
| **Activation** | Tutorial completion rate, first core-loop completion, first session length | Tutorial > 70%, first loop > 50% |
| **Engagement** | DAU/MAU stickiness, sessions/day, avg session length, core loop completion rate | Stickiness > 20% (casual) to > 40% (SLG) |
| **Retention** | D1, D7, D30 retention | See genre benchmarks below |
| **Monetization** | ARPU, ARPPU, paying conversion, LTV(30d), revenue per DAU | Paying conversion 2-5% (mid-core) |
| **Referral** | K-factor, invite send rate, social feature adoption | K > 0.1 for organic boost |

### L2 Diagnostic Metrics / 二级诊断指标

Dig into L2 when an L1 metric moves unexpectedly. These help you find the root cause:

**Retention diagnostics:**
- Retention by acquisition source (organic vs paid, by channel)
- Retention by device tier / country / cohort week
- Churn funnel: where in the session flow do users drop?
- Return user ratio (resurrected / total DAU)

**Monetization diagnostics:**
- Revenue by source: IAP, ads, subscription, battle pass
- Purchase frequency distribution (whales vs dolphins vs minnows)
- First purchase timing (days since install)
- Bundle/offer conversion rates
- Ad ARPDAU, ad eCPM, ad frequency per user

**Engagement diagnostics:**
- Feature usage heatmap (which features drive retention?)
- Session interval distribution
- Content consumption rate (levels cleared, quests completed)
- Social actions per DAU (guild joins, chat messages, gifts)

**Acquisition diagnostics:**
- CPI by channel / creative / country
- Click-through rate (CTR) by creative variant
- Install-to-registration conversion
- ROAS by cohort day (D1, D7, D30, D60)
- LTV/CPI ratio by channel

---

## 2. Genre Benchmarks / 品类基准

### Retention Benchmarks

| Genre | D1 | D7 | D30 | D90 |
|-------|-----|-----|------|------|
| **SLG** | 30-40% | 15-22% | 8-14% | 4-8% |
| **Mid-core RPG** | 35-45% | 18-25% | 8-12% | 3-6% |
| **Casual Puzzle** | 40-50% | 20-30% | 10-15% | 5-8% |
| **Hyper-casual** | 35-45% | 10-15% | 3-6% | 1-2% |
| **Idle / Merge** | 35-45% | 18-25% | 8-13% | 4-7% |
| **Battle Royale** | 30-40% | 15-20% | 6-10% | 3-5% |

### Monetization Benchmarks

| Genre | Paying Rate | D30 LTV (US) | D30 ARPU | ARPPU |
|-------|------------|-------------|----------|-------|
| **SLG** | 3-8% | $8-25 | $1.5-4.0 | $30-80 |
| **Mid-core RPG** | 3-6% | $5-15 | $0.8-2.5 | $20-50 |
| **Casual Puzzle** | 5-12% | $3-10 | $0.5-1.5 | $8-20 |
| **Hyper-casual** | 1-3% (mostly ads) | $0.3-1.5 | $0.1-0.3 | $3-8 |
| **Gacha RPG** | 5-10% | $10-40 | $2-6 | $40-100 |

### UA Efficiency Benchmarks

| Genre | CPI (US) | CPI (T1 avg) | Target D30 ROAS |
|-------|----------|-------------|----------------|
| **SLG** | $5-15 | $3-8 | 15-25% |
| **Mid-core** | $2-6 | $1-4 | 20-35% |
| **Casual** | $1-3 | $0.5-2 | 30-50% |
| **Hyper-casual** | $0.1-0.5 | $0.05-0.3 | 60-100% |

---

## 3. Goal Setting / OKR Framework for Games / 游戏 OKR 框架

### Quarterly OKR Template

```markdown
## Q[X] 20XX OKR - [Game Name]

### Objective 1: Improve player retention and engagement
- KR1: Raise D7 retention from [current]% to [target]% (+X pp)
- KR2: Increase DAU/MAU stickiness from [current]% to [target]%
- KR3: Grow average session length from [current]min to [target]min

### Objective 2: Optimize monetization efficiency
- KR1: Increase D30 LTV from $[current] to $[target]
- KR2: Lift paying conversion from [current]% to [target]%
- KR3: Achieve ROAS breakeven (LTV > CPI) on [channel] within D[X]

### Objective 3: Scale user acquisition profitably
- KR1: Grow monthly DNU from [current]K to [target]K while maintaining CPI < $[cap]
- KR2: Achieve D60 ROAS > [target]% on top 3 channels
- KR3: Increase organic install share from [current]% to [target]%

### Objective 4: Deliver compelling live-ops content
- KR1: Run [N] major events with avg participation rate > [target]%
- KR2: Achieve [target]% DAU lift during event periods vs baseline
- KR3: Event revenue contribution > [target]% of monthly total
```

### Target Setting Principles

1. **Use cohort-based targets, not aggregate**: "D7 retention for Jan cohorts > 25%" is better than "overall D7 > 25%"
2. **Set improvement ranges**: "+2-4 percentage points" rather than a single target number
3. **Benchmark against genre median first**: Beat median before aiming for top quartile
4. **Factor in game lifecycle stage**:
   - **Pre-launch / Soft launch**: Focus on retention and activation targets
   - **Launch (0-3 months)**: Focus on scaling DNU while holding retention
   - **Growth (3-12 months)**: Focus on LTV/CPI ratio and ROAS
   - **Maturity (12+ months)**: Focus on revenue per DAU and churn reduction
   - **Decline**: Focus on cost efficiency and reactivation

---

## 4. Metric Review Cadences / 数据复盘节奏

### Weekly Ops Review / 周运营复盘

**Frequency**: Every Monday
**Duration**: 30-60 min
**Attendees**: PM, ops lead, UA lead

**Agenda template**:

```markdown
# Weekly Ops Review - [Game Name] - Week of [Date]

## 1. Key Metrics Snapshot (vs last week / vs target)
| Metric | This Week | Last Week | WoW Change | Target | Status |
|--------|-----------|-----------|------------|--------|--------|
| DAU (avg) | | | | | |
| DNU (total) | | | | | |
| Revenue (total) | | | | | |
| Rev/DAU | | | | | |
| D1 Retention | | | | | |
| Paying Conversion | | | | | |
| CPI (blended) | | | | | |

## 2. Active Events & Content
- Event name, dates, participation rate, revenue contribution

## 3. UA Performance
- Top 3 channels by spend: CPI, ROAS trends
- Creative performance: top/bottom performers

## 4. Issues & Bugs
- Player-reported issues, crash rates, critical bugs

## 5. Actions for Next Week
- [ ] Action item 1 (owner, deadline)
- [ ] Action item 2 (owner, deadline)
```

**DataIn queries to run before the meeting**:
```
Use datain-query to pull:
1. DAU trend for last 14 days
2. DNU by channel for last 7 days
3. D1 retention for last 7 day cohorts
4. Revenue (daily) for last 14 days
```

### Monthly Product Review / 月度产品复盘

**Frequency**: First week of each month
**Duration**: 60-90 min
**Attendees**: PM, lead designer, UA lead, monetization lead

**Agenda template**:

```markdown
# Monthly Product Review - [Game Name] - [Month Year]

## 1. Month Summary
| Metric | This Month | Last Month | MoM Change | Target | YTD |
|--------|-----------|------------|------------|--------|-----|
| MAU | | | | | |
| Avg DAU | | | | | |
| Total Revenue | | | | | |
| Total DNU | | | | | |
| Avg CPI | | | | | |
| D30 LTV (cohort) | | | | | |
| D30 ROAS | | | | | |

## 2. Retention Cohort Analysis
- D1/D7/D30 by monthly cohort (last 6 months trend)
- Retention by source (organic vs paid, by channel)
- Retention by country tier

## 3. LTV Curves
- LTV progression: D7 → D14 → D30 → D60 → D90
- LTV by acquisition channel
- LTV forecast vs actual for older cohorts

## 4. Feature Adoption
- New features released this month
- Adoption rate, impact on retention/engagement
- Feature usage vs engagement correlation

## 5. Monetization Deep Dive
- Revenue mix: IAP vs ads vs subscription
- Whale/dolphin/minnow distribution shift
- New offer/bundle performance
- ARPPU trend

## 6. Strategic Decisions
- What to double down on
- What to cut or deprioritize
- Next month's key initiatives
```

**DataIn queries to run before the meeting**:
```
Use datain-query to pull:
1. DAU daily trend for last 60 days
2. D1/D7/D30 retention for monthly cohorts (last 6 months)
3. LTV at D7/D30/D60 for monthly cohorts
4. DNU by channel for last 30 days
5. Revenue daily for last 60 days
```

### Quarterly Business Review (QBR) / 季度业务复盘

**Frequency**: End of each quarter
**Duration**: 2-3 hours
**Attendees**: GM, PM, leads from all functions, finance

**Agenda template**:

```markdown
# Quarterly Business Review - [Game Name] - Q[X] 20XX

## 1. OKR Scorecard
| Objective | KR | Target | Actual | Score |
|-----------|-----|--------|--------|-------|
| Retention | D7 > X% | | | |
| Monetization | LTV > $X | | | |
| UA | DNU > XK | | | |
| Live-ops | Event participation > X% | | | |

## 2. P&L Summary
| Line Item | Q Actual | Q Budget | Variance | YTD |
|-----------|----------|----------|----------|-----|
| Gross Revenue | | | | |
| Platform Fees (30%) | | | | |
| Net Revenue | | | | |
| UA Spend | | | | |
| Dev/Ops Cost | | | | |
| Contribution Margin | | | | |

## 3. Market Position
- Genre ranking movement (top grossing, downloads)
- Competitor launches and their impact
- Market size trends for genre

## 4. Cohort Economics
- LTV/CPI ratio trend by quarter
- Payback period trend
- ROI by channel (D30, D60, D90)

## 5. Next Quarter Plan
- OKR draft for Q[X+1]
- Key feature roadmap
- UA budget request and channel strategy
- Risk factors and mitigation
```

### Launch Review / 上线复盘

**Timing**: Day 7 (quick check) and Day 30 (full review) after launch

**Day 7 Quick Check**:

```markdown
# Launch Review - [Game Name] - Day 7

## 1. D1-D7 Metrics vs Projections
| Metric | Projected | Actual | Delta | Assessment |
|--------|-----------|--------|-------|------------|
| D1 Installs | | | | |
| D1 Retention | | | | |
| D7 Retention | | | | |
| D7 DAU | | | | |
| CPI (launch burst) | | | | |
| Tutorial Completion | | | | |
| First Purchase Rate | | | | |
| Crash Rate | | | | |

## 2. Critical Issues
- Showstopper bugs or crashes
- Server stability
- Onboarding drop-off points

## 3. Immediate Actions
- [ ] Fix / hotfix items
- [ ] UA adjustments (pause bad channels, scale good ones)
- [ ] Economy tuning if conversion too low/high
```

**Day 30 Full Review**:

```markdown
# Launch Review - [Game Name] - Day 30

## 1. D1-D30 Metrics vs Projections
| Metric | Projected | Actual | Delta |
|--------|-----------|--------|-------|
| Total Installs | | | |
| D1 / D7 / D14 / D30 Retention | | | |
| D30 LTV | | | |
| D30 ARPU | | | |
| Paying Conversion (D30) | | | |
| DAU (Day 30) | | | |
| Total Revenue | | | |
| Blended CPI | | | |
| D30 ROAS | | | |

## 2. Retention Curve Shape
- Is the curve flattening? At what day?
- How does it compare to genre benchmark?
- Early cohort vs later cohort comparison

## 3. Monetization Assessment
- First purchase timing distribution
- Revenue concentration (top 1%/5%/10% of payers)
- Ad revenue contribution (if applicable)

## 4. UA Scalability Assessment
- CPI elasticity: how much does CPI rise with spend increase?
- Best performing channels and creatives
- Projected LTV/CPI at scale

## 5. Go / No-Go Decision
- [ ] Continue scaling UA
- [ ] Hold UA, improve product first
- [ ] Soft-pivot (major feature/economy changes needed)
- [ ] Sunset / kill decision
```

### UA Review / 买量复盘

**Frequency**: Bi-weekly or monthly
**Focus**: Acquisition efficiency and channel optimization

```markdown
# UA Review - [Game Name] - [Date Range]

## 1. Spend & Volume Summary
| Channel | Spend | Installs | CPI | D7 Retention | D7 ROAS |
|---------|-------|----------|-----|-------------|---------|
| Facebook | | | | | |
| Google UAC | | | | | |
| TikTok | | | | | |
| Apple Search Ads | | | | | |
| Unity Ads | | | | | |
| Organic | - | | - | | - |
| **Total** | | | | | |

## 2. LTV/CPI Ratio by Channel
| Channel | CPI | D30 LTV | LTV/CPI | D60 LTV (proj) | Projected Payback |
|---------|-----|---------|---------|-----------------|-------------------|
| | | | | | |

## 3. Creative Performance
| Creative ID | Impressions | CTR | IPM | CPI | Spend | Status |
|-------------|-------------|-----|-----|-----|-------|--------|
| | | | | | | Scale/Hold/Kill |

## 4. Country Tier Performance
| Tier | Countries | Spend Share | CPI | ROAS | Action |
|------|-----------|-------------|-----|------|--------|
| T1 | US, JP, KR | | | | |
| T2 | EU, TW, AU | | | | |
| T3 | SEA, LATAM | | | | |

## 5. Decisions
- Budget reallocation plan
- Channels to scale / pause / test
- Creative direction for next sprint
```

---

## 5. Dashboard Design Principles / 数据看板设计

### Dashboard Hierarchy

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

### Dashboard Design Rules

1. **Lead with the answer**: Put the most important number (North Star) in the top-left, largest font
2. **Context over data**: Every number needs comparison -- vs last period, vs target, vs benchmark
3. **Time range controls**: Default to "last 7 days" for ops dashboards, "last 30 days" for product dashboards
4. **Cohort views for retention/LTV**: Always show retention and LTV as cohort-based heatmaps, never as aggregate averages
5. **Alert thresholds**: Set red/yellow/green based on targets, not arbitrary ranges
6. **Actionable grouping**: Group metrics by decision they inform, not by data source
7. **Mobile-friendly**: Key dashboards should be readable on phone (for morning check)

### Retention Cohort Heatmap Format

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

## 6. /metrics-review Command Workflow / 指标复盘流程

When the user asks to run a metrics review, follow this structured workflow:

### Step 1: Determine Review Type

Ask or infer the review type:
- **Weekly ops** (default if not specified)
- **Monthly product**
- **Quarterly business**
- **Launch** (specify day 7 or day 30)
- **UA review**

### Step 2: Identify the Game and Time Period

- Which game? (needed for DataIn queries)
- What time period? (default: last 7 days for weekly, last 30 days for monthly)

### Step 3: Pull Data via DataIn

Use the `datain-query` skill to pull relevant metrics. Example for weekly review:

```
Query DataIn for [game_name]:
1. DAU daily for last 14 days
2. DNU by channel for last 7 days
3. D1 retention for last 7 cohort days
4. Daily revenue for last 14 days
5. CPI by channel for last 7 days (if available)
```

### Step 4: Analyze Trends

For each metric:
1. **Current value** vs previous period (WoW or MoM)
2. **Trend direction**: improving, stable, or declining
3. **Distance from target**: on track, at risk, or off track
4. **Anomaly detection**: any unusual spikes or drops

### Step 5: Generate Review Document

Fill in the appropriate review template (from Section 4 above) with:
- Actual data from DataIn
- Calculated deltas and trends
- Status indicators (on track / at risk / off track)
- Suggested focus areas and action items

### Step 6: Recommend Actions

Based on the data, suggest 3-5 prioritized actions:
- What to investigate further
- What to optimize
- What to escalate
- What experiments to run

---

## 7. Common Analysis Patterns / 常用分析模式

### Retention Drop Diagnosis

When retention drops, investigate in this order:

1. **Is it all cohorts or specific ones?** --> Check by cohort week
2. **Is it all channels or specific ones?** --> Check retention by acquisition source
3. **Is it all countries or specific ones?** --> Check by geo
4. **Did content change?** --> Check against version/update timeline
5. **Did UA mix change?** --> Check if channel spend allocation shifted
6. **Is it a technical issue?** --> Check crash rates, load times

### LTV Optimization Levers

```
LTV = ARPU x Lifetime
    = (Paying Rate x ARPPU) x (1 / churn rate)

To improve LTV:
├── Increase Paying Rate
│   ├── Better first-purchase offers (timing, price point)
│   ├── More IAP touchpoints in core loop
│   └── Starter packs and battle pass
├── Increase ARPPU
│   ├── Deeper progression systems
│   ├── More spending sinks at high levels
│   └── Whale-friendly content (exclusive items, VIP tiers)
└── Increase Lifetime (reduce churn)
    ├── Better D1-D7 onboarding
    ├── Social features (guilds, friends)
    ├── Regular content updates / live-ops
    └── Win-back campaigns for churned users
```

### ROAS Forecasting

```
D[X] ROAS = D[X] LTV / CPI

Key projection model:
- Use historical LTV curves to project from known data points
- D7 LTV typically = 15-25% of D365 LTV (varies by genre)
- D30 LTV typically = 30-45% of D365 LTV
- D60 LTV typically = 45-60% of D365 LTV

Projection formula (simplified):
  Projected_D365_LTV = D30_LTV / genre_D30_ratio

  Example (SLG): D30 LTV = $8, ratio = 0.35
  Projected D365 LTV = $8 / 0.35 = $22.86
```

---

## 8. Metric Definitions Quick Reference / 指标定义速查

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
