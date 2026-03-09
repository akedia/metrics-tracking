# Goal Setting / OKR Framework for Games / 游戏 OKR 框架

---

## Quarterly OKR Template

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

## Target Setting Principles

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

## Go/No-Go Decision Framework / 上线决策框架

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

## LTV Optimization Levers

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

## ROAS Forecasting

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
