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

## 8. Regional Benchmark Tiers / 区域基准分层

Blended global metrics hide huge regional variance. Always segment by market tier when evaluating performance.

### Tier Definitions

| Tier | Markets | Characteristics |
|------|---------|----------------|
| **T1** | US, JP, KR, UK, DE, AU | Highest CPI, highest LTV, mature players, strong ARPPU |
| **T2** | TW, SEA (SG, MY, TH), BR, MX, FR, IT | Moderate CPI, moderate LTV, growing markets |
| **T3** | IN, ID, PH, rest of LATAM, Africa | Low CPI, low LTV, high volume potential |

### Retention Benchmarks by Tier

| Tier | Genre | D1 | D7 | D30 |
|------|-------|-----|-----|------|
| **T1** | SLG | 35-45% | 18-25% | 10-16% |
| **T1** | Mid-core | 38-48% | 20-28% | 10-14% |
| **T1** | Casual | 42-52% | 22-32% | 12-18% |
| **T2** | SLG | 28-38% | 14-20% | 7-12% |
| **T2** | Mid-core | 32-42% | 16-22% | 7-11% |
| **T2** | Casual | 38-48% | 18-28% | 9-14% |
| **T3** | SLG | 22-32% | 10-16% | 5-9% |
| **T3** | Mid-core | 25-35% | 12-18% | 5-8% |
| **T3** | Casual | 32-42% | 15-22% | 7-11% |

### CPI and LTV Benchmarks by Tier

| Tier | Genre | CPI Range | D30 LTV | ARPU | Paying Rate |
|------|-------|-----------|---------|------|-------------|
| **T1** | SLG | $5-12 | $10-30 | $2-5 | 4-8% |
| **T1** | Mid-core | $3-8 | $6-18 | $1-3 | 3-7% |
| **T1** | Casual | $1.5-4 | $4-12 | $0.5-2 | 5-12% |
| **T2** | SLG | $2-5 | $4-12 | $0.8-2 | 3-6% |
| **T2** | Mid-core | $1-3 | $2-8 | $0.4-1.2 | 2-5% |
| **T2** | Casual | $0.5-2 | $1.5-5 | $0.3-0.8 | 4-9% |
| **T3** | SLG | $0.5-2 | $1-4 | $0.2-0.6 | 2-4% |
| **T3** | Mid-core | $0.3-1.5 | $0.5-3 | $0.1-0.4 | 1-3% |
| **T3** | Casual | $0.1-0.8 | $0.3-2 | $0.05-0.2 | 2-6% |

**Key insight**: A game with "25% D7 retention" could be underperforming in T1 but outperforming in T3. Always specify market tier when reporting benchmarks. When setting targets, weight by revenue contribution (T1 often = 60-70% of revenue despite 20-30% of installs).

---

## 9. Revenue Concentration Analysis / 收入集中度分析

### Whale / Dolphin / Minnow Framework

Revenue in games is highly concentrated among a small number of payers. Understanding this distribution is critical for monetization health.

**Player spending segments**:

| Segment | Definition | Typical Monthly Spend |
|---------|-----------|----------------------|
| **Whale** | Top 1-2% of payers | $500+ |
| **Dolphin** | Top 3-15% of payers | $50-500 |
| **Minnow** | Remaining payers | $1-50 |
| **Free** | Non-paying users | $0 (ad revenue only) |

### Revenue Distribution Benchmarks by Genre

| Genre | Top 1% Payers | Top 5% Payers | Top 10% Payers | Bottom 90% Payers |
|-------|--------------|---------------|----------------|-------------------|
| **SLG** | 30-50% of revenue | 60-70% | 75-85% | 15-25% |
| **Gacha RPG** | 35-55% | 65-75% | 80-90% | 10-20% |
| **Mid-core** | 25-40% | 50-65% | 70-80% | 20-30% |
| **Casual** | 15-25% | 35-50% | 50-60% | 40-50% |
| **Hyper-casual** | 10-20% | 25-40% | 40-50% | 50-60% |

### Health Indicators

| Signal | Healthy | Warning | Critical |
|--------|---------|---------|----------|
| Top 1% revenue share | 20-35% | 35-50% | > 50% (whale dependency) |
| Whale ARPPU / Overall ARPPU | 5-15x | 15-30x | > 30x (extreme concentration) |
| Revenue Gini coefficient | 0.6-0.75 | 0.75-0.85 | > 0.85 |
| % revenue from top 100 spenders | < 20% | 20-40% | > 40% (fragile) |

### Metrics to Track

- **Revenue Gini coefficient**: Measures inequality in spending distribution (0 = perfectly equal, 1 = one person pays everything)
- **Whale ARPPU vs overall ARPPU ratio**: How much more do whales spend compared to the average payer?
- **% revenue from top 100 spenders**: Absolute concentration risk -- if a handful of players leave, how much revenue is lost?
- **Paying user distribution curve**: Plot cumulative revenue % against cumulative payer % (Lorenz curve)

### Action Framework

**When concentration is too high** (top 1% > 50%):
- Revenue is fragile -- losing a few whales can crater monthly revenue
- Expand mid-tier monetization: battle passes, subscriptions, smaller IAP bundles
- Add more social/competitive features that drive dolphin spending
- Diversify revenue streams (ads, subscriptions) to reduce IAP dependency

**When concentration is too low** (top 1% < 15%):
- May indicate ceiling on spending (no depth for high spenders)
- Add premium content tiers, exclusive items, VIP programs
- Ensure progression systems support deep spending at high levels
- Review pricing: bundles may be too cheap to differentiate spending tiers

---

## 10. Seasonal Adjustment Guide / 季节性调整

### Monthly Seasonality Patterns for Mobile Games

Understanding seasonality is essential for fair metric comparisons. Raw MoM changes often conflate seasonal effects with organic performance changes.

| Period | Season | Typical Impact | Notes |
|--------|--------|---------------|-------|
| **Jan** | Post-holiday dip | DAU -10-20%, Revenue -15-25% | Gift card installs churn quickly; holiday spending hangover |
| **Feb** | Chinese New Year (APAC) | APAC DAU +10-20%, revenue spike in CN/TW/SEA | Minimal impact in Western markets |
| **Mar** | Spring recovery | Gradual recovery toward baseline | Tax refund spending in US |
| **Apr-May** | Steady state | Baseline period, good for clean testing | Pre-summer UA competition heats up |
| **Jun** | Summer start | DAU +5-10% for casual, flat for SLG | School vacation begins, more play time |
| **Jul-Aug** | Summer peak | DAU peak for casual/mid-core | Gamescom (Aug) drives press and installs |
| **Sep** | Back-to-school | DAU dip -5-10% | iOS major release can disrupt SDK/tracking |
| **Oct** | Halloween events | Revenue +5-15% from seasonal events | Strong event window for live-ops games |
| **Nov** | Pre-holiday + Black Friday | UA CPI spikes 20-50%, revenue +10-20% | Black Friday/Cyber Monday IAP sales |
| **Dec** | Holiday peak | Revenue peak (+20-40%), DAU peak | Christmas spending surge, year-end budget flush from UA teams |

### Fair Metric Comparison Methods

**Year-over-Year (YoY) comparison**: The gold standard for removing seasonality.
- Compare Jan 2026 vs Jan 2025, not Jan vs Dec
- Works best when you have 12+ months of data
- Caveat: market conditions change YoY (IDFA, new competitors)

**Seasonal index calculation**:
```
Seasonal Index = Month Average / Annual Average

Example: If December revenue is typically 1.3x annual average:
  Seasonally Adjusted December Revenue = Actual / 1.3

If actual December revenue = $130K and seasonal index = 1.3:
  Adjusted = $130K / 1.3 = $100K (true underlying performance)
```

**Attribution template**:
> "This metric moved X%, of which approximately Y% is seasonal effect and Z% is organic change."
>
> Example: "Revenue grew 25% MoM in December. Based on historical seasonal index of 1.2, approximately 15-20% is seasonal uplift and 5-10% is organic growth from the new battle pass."

### Major Events That Distort Metrics

Beyond normal seasonality, watch for these disruption events:
- **IDFA / privacy changes**: Can cause sudden CPI spikes and attribution gaps
- **Major OS updates**: iOS/Android updates can break SDK tracking temporarily
- **Competitor launches**: A major launch in your genre can steal DAU and spike CPI
- **Platform featuring**: Being featured on App Store/Google Play causes a DNU spike with lower-quality traffic
- **Macro events**: Economic downturns reduce discretionary spending; pandemic increased play time

Always annotate your dashboards and review documents with these events for context.

---

## 11. Go/No-Go Decision Framework / 上线决策框架

A quantitative framework for deciding whether to scale, hold, or pivot after soft launch or early launch.

### Decision Matrix for SLG / Mid-core Games

| Signal | Scale (Green) | Hold (Yellow) | Pivot (Red) |
|--------|--------------|---------------|-------------|
| D30 LTV / CPI | > 1.0x | 0.6-1.0x | < 0.6x |
| D7 Retention | > 20% | 12-20% | < 12% |
| D30 Retention | > 10% | 6-10% | < 6% |
| Paying Rate | > 4% | 2-4% | < 2% |
| D30 LTV (SLG) | > $8 | $3-8 | < $3 |
| D30 LTV (Mid-core) | > $5 | $2-5 | < $2 |
| Projected D365 ROAS | > 150% | 80-150% | < 80% |

### Decision Matrix for Casual Games

| Signal | Scale (Green) | Hold (Yellow) | Pivot (Red) |
|--------|--------------|---------------|-------------|
| D30 LTV / CPI | > 1.2x | 0.7-1.2x | < 0.7x |
| D7 Retention | > 25% | 15-25% | < 15% |
| D30 Retention | > 12% | 7-12% | < 7% |
| Paying Rate | > 6% | 3-6% | < 3% |
| D30 LTV | > $4 | $1.5-4 | < $1.5 |
| Projected D365 ROAS | > 200% | 100-200% | < 100% |

### Decision Logic

**SCALE** (4+ metrics green):
- Increase UA budget by 50-100% over 2-4 weeks
- Expand to additional channels and geos
- Shift focus to creative optimization and channel diversification
- Set D60/D90 ROAS milestones for continued scaling

**HOLD** (mixed signals, fewer than 4 green, fewer than 3 red):
- Identify the top 2 underperforming metrics
- Design targeted experiments to fix them within 30 days
- Maintain current UA spend -- do not scale until metrics improve
- Re-evaluate after 30 days with new cohort data
- If still HOLD after 60 days, escalate to pivot discussion

**PIVOT** (3+ metrics red):
- Fundamental product changes are needed (economy redesign, core loop changes, new meta-game)
- Reduce UA spend to minimum (organic + small test budgets only)
- Set a 60-90 day timeline for redesign + re-test
- If still red after redesign: recommend kill/sunset decision

### CPI Sensitivity Analysis

Use this table to understand breakeven requirements at different CPI levels:

| CPI | Required D30 LTV (ROAS=100%) | Required D365 LTV (ROAS=150%) | Required Paying Rate (at ARPPU=$40) |
|-----|-----|------|------|
| $1 | $1 | $1.50 | 2.5% |
| $3 | $3 | $4.50 | 7.5% |
| $5 | $5 | $7.50 | 12.5% |
| $8 | $8 | $12 | 20% |
| $10 | $10 | $15 | 25% |
| $15 | $15 | $22.50 | 37.5% |

**Reading the table**: "At CPI=$5, you need D365 LTV of at least $7.50 to achieve 150% ROAS. At ARPPU=$40, that requires 12.5% paying conversion -- unrealistic for most games, so either reduce CPI or increase ARPPU."

---

## 12. Manual Data Entry Template / 手动数据录入模板

When DataIn is not connected or data is incomplete, use this template to collect metrics from the PM or analyst.

### Data Collection Template

```
Please provide the following metrics (leave blank if unavailable):

| Metric | Value | Period | Source |
|--------|-------|--------|--------|
| DAU | | [date] | |
| MAU | | [month] | |
| DNU | | [date range] | |
| D1 Retention | | [cohort date] | |
| D7 Retention | | | |
| D30 Retention | | | |
| ARPU | | [period] | |
| ARPPU | | | |
| Paying Rate | | | |
| CPI by channel | | | |
| LTV (D7/D30/D60) | | | |
| Daily Revenue | | | |
| Monthly Revenue | | | |
```

### Instructions for the Data Provider

- **If you have a CSV or spreadsheet**: Paste it directly into the chat. Column headers will be auto-detected.
- **If you have screenshots**: Describe the key numbers visible in the screenshot. Include the source tool name (e.g., Adjust, AppsFlyer, Firebase, internal BI).
- **If data is partial**: Fill in what you have. Missing fields will be noted as gaps in the analysis. Partial data is better than no data.
- **Specify the time period**: Always note whether values are daily, weekly, or monthly. For retention, specify the cohort install date.
- **Note the source**: Different tools may calculate metrics differently (e.g., AppsFlyer vs Firebase retention). Knowing the source helps calibrate.

### Minimum Viable Data for Each Review Type

| Review Type | Minimum Required Metrics |
|-------------|-------------------------|
| **Weekly ops** | DAU, DNU, Revenue, D1 Retention |
| **Monthly product** | DAU, MAU, DNU, D1/D7/D30 Retention, Revenue, LTV (D30), CPI |
| **Quarterly business** | All of monthly + ROAS, P&L data, LTV curves |
| **Launch review** | DNU, D1/D7 Retention, CPI, Tutorial Completion, First Purchase Rate |
| **UA review** | DNU by channel, CPI by channel, D7 ROAS by channel, Creative CTR |

---

## 13. Competitor Context Framework / 竞品数据对标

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

This prioritization prevents trying to improve everything at once and focuses effort on the highest-leverage gap.

---

## 14. Metric Definitions Quick Reference / 指标定义速查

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
