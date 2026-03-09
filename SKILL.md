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

A metrics framework for game PMs covering metric hierarchies, review cadences, goal setting, and dashboard design.

## DataIn Integration

Use the `datain-query` skill to pull real game metrics (retention, LTV, ROI, ARPU, DNU, DAU, revenue, CPI) before any review. Always query DataIn for the relevant time period first, then analyze trends.

---

## Metrics Hierarchy Overview

### North Star Metric / 北极星指标

| Game Genre | Recommended North Star | Why |
|------------|----------------------|-----|
| SLG / 4X | Weekly Active Paying Users | Paying engagement drives long-term revenue |
| Casual / Puzzle | D7 Retention | Habit formation is the key growth driver |
| Mid-core RPG | DAU | Active base drives social features and revenue |
| Hyper-casual | D1 Retention | Fast churn makes early retention critical |
| Live-service / Gacha | Monthly Revenue per DAU | Monetization efficiency across active base |
| Battle Royale | Peak Concurrent Users (PCU) | Matchmaking quality depends on population |

### L1 Health Indicators / 一级健康指标

```
Acquisition --> Activation --> Engagement --> Retention --> Monetization --> Referral
```

| Pillar | Key L1 Metrics | Healthy Range |
|--------|---------------|---------------|
| **Acquisition** | DNU, CPI, IPM, organic ratio | Organic > 30% of installs |
| **Activation** | Tutorial completion, first loop, first session | Tutorial > 70%, loop > 50% |
| **Engagement** | DAU/MAU, sessions/day, session length | Stickiness 20% (casual) - 40% (SLG) |
| **Retention** | D1, D7, D30 | See benchmarks below |
| **Monetization** | ARPU, ARPPU, paying %, LTV(30d), rev/DAU | Paying 2-5% (mid-core) |
| **Referral** | K-factor, invite rate, social adoption | K > 0.1 for organic boost |

### L2 Diagnostic Metrics / 二级诊断指标

Dig into L2 when an L1 metric moves unexpectedly:

| Area | Key Diagnostics |
|------|----------------|
| **Retention** | By source, device tier, country, cohort; churn funnel; return user ratio |
| **Monetization** | Revenue by source (IAP/ads/sub); whale/dolphin/minnow split; first purchase timing; offer CVR |
| **Engagement** | Feature usage heatmap; session intervals; content consumption; social actions/DAU |
| **Acquisition** | CPI by channel/creative/country; CTR by creative; install-to-reg CVR; ROAS by cohort; LTV/CPI by channel |

---

## Quick Benchmarks Cheat-Sheet

### Retention by Genre (D1 / D7 / D30)

| Genre | D1 | D7 | D30 |
|-------|-----|-----|------|
| **SLG** | 30-40% | 15-22% | 8-14% |
| **Mid-core RPG** | 35-45% | 18-25% | 8-12% |
| **Casual Puzzle** | 40-50% | 20-30% | 10-15% |
| **Hyper-casual** | 35-45% | 10-15% | 3-6% |
| **Idle / Merge** | 35-45% | 18-25% | 8-13% |
| **Battle Royale** | 30-40% | 15-20% | 6-10% |

---

## Reference Files

Load these on demand based on the task at hand:

| Reference | File | Load When |
|-----------|------|-----------|
| **Benchmarks** | `references/benchmarks.md` | Need detailed retention/monetization/UA/regional benchmarks, revenue concentration analysis, or seasonal adjustment guidance |
| **Goal Setting** | `references/goal-setting.md` | Setting OKRs, defining targets, go/no-go decisions, LTV optimization, or ROAS forecasting |
| **Review Cadence** | `references/review-cadence.md` | Running weekly/monthly/quarterly reviews, metrics-review workflow, or manual data collection |
| **Dashboard Design** | `references/dashboard-design.md` | Designing dashboards, diagnosing retention drops, competitor benchmarking, or looking up metric definitions |
| **Launch & UA Review** | `references/launch-review.md` | Analyzing launch performance (D7/D30), running UA channel reviews, or evaluating creative performance |
