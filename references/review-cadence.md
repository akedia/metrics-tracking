# Metric Review Cadences / 数据复盘节奏

---

## Weekly Ops Review / 周运营复盘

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

---

## Monthly Product Review / 月度产品复盘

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

---

## Quarterly Business Review (QBR) / 季度业务复盘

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

---

## /metrics-review Command Workflow / 指标复盘流程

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

Fill in the appropriate review template with:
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

## Manual Data Entry Template / 手动数据录入模板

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
