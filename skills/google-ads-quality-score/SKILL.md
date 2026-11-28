---
name: google-ads-quality-score
description: >-
  Diagnoses, tracks, and improves Google Ads Quality Score across every keyword. Use when user asks about Quality Score, QS optimization, high CPCs from quality issues, ad rank improvement, expected CTR, ad relevance, landing page experience, or "below average" quality components.
---

# Google Ads Quality Score Optimization

Source: Agent Skills™ by googleadsagent.ai

## Description

Systematic framework for diagnosing, tracking, and improving Quality Score across every keyword in a Google Ads account. Quality Score (1–10) directly impacts ad rank, CPC, and ad eligibility. A one-point QS improvement reduces CPCs by 10–15%.

Decomposes Quality Score into three sub-components — Expected Click-Through Rate (eCTR), Ad Relevance, and Landing Page Experience — with targeted improvement strategies for each. Tracks historical QS trends at keyword level to identify degradation patterns and correlate changes with account modifications.

Prioritizes improvement efforts by spend volume. A QS improvement on a $1,000/day keyword has far greater impact than the same improvement on a $5/day keyword.

## Use When

- User asks about "Quality Score" or "QS optimization"
- User mentions "high CPCs" that may relate to quality issues
- User wants to "improve ad rank" without increasing bids
- User asks about "expected CTR", "ad relevance", or "landing page experience"
- User mentions "below average" quality components
- User wants to "reduce cost per click" through quality improvements
- User asks "why aren't my ads showing" (may be QS related)
- User wants to "track Quality Score changes over time"

## Implementation

### Spend-Weighted Impact Score

```javascript
function calculateWeightedImpact(keyword) {
  const monthlySpend      = keyword.costMicros / 1_000_000;
  const qsDeficit         = 10 - keyword.qualityScore;
  const cpcSavingsPerPoint = keyword.avgCpc * 0.12;  // ~12% CPC reduction per QS point
  return monthlySpend * qsDeficit * cpcSavingsPerPoint;
}
```

### Component-Specific Strategies

```javascript
const STRATEGIES = {
  expectedCtr: [
    'Test new ad copy with stronger CTAs and benefit statements',
    'Add sitelink and callout extensions to increase ad real estate',
    'Refine audience targeting to reach higher-intent users',
    'Use ad customizers for time-sensitive or location-specific messaging'
  ],
  adRelevance: [
    'Restructure ad groups to tighter keyword themes (max 15–20 keywords)',
    'Include exact keyword text in at least 2 headlines per RSA',
    'Use dynamic keyword insertion where natural',
    'Create SKAGs for highest-spend keywords with persistent relevance issues'
  ],
  landingPageExperience: [
    'Improve page load speed (target <3 seconds on mobile)',
    'Ensure keyword-relevant content appears above the fold',
    'Add trust signals: reviews, certifications, security badges',
    'Optimize mobile layout with clear CTA and minimal form fields'
  ]
};
```

### CPC Savings Estimation

```javascript
function estimateCPCSavings(keywords) {
  return keywords
    .filter(kw => kw.qualityScore < 7)
    .reduce((total, kw) => {
      const targetQS      = Math.min(kw.qualityScore + 2, 10);
      const improvement   = targetQS - kw.qualityScore;
      const cpcReduction  = improvement * 0.12;
      return total + (kw.monthlySpend * cpcReduction);
    }, 0);
}
```

## QS Component Decision Tree

```
Quality Score below 7?
├── Expected CTR = Below Average?
│   ├── → Test new ad headlines with stronger CTAs
│   ├── → Add ad extensions (sitelinks, callouts, structured snippets)
│   └── → Review audience targeting for intent alignment
│
├── Ad Relevance = Below Average?
│   ├── → Tighten ad groups (fewer, more themed keywords)
│   ├── → Include keyword text in RSA headlines
│   └── → Consider SKAGs for critical keywords
│
└── Landing Page Experience = Below Average?
    ├── → Audit mobile page speed (PageSpeed Insights)
    ├── → Ensure keyword appears above the fold
    └── → Add trust signals and simplify conversion path
```

## QS Impact on CPC

| Your QS | vs. QS 7 (baseline) | CPC Multiplier |
|---------|---------------------|----------------|
| 10      | +3 points           | 0.67× (33% cheaper) |
| 9       | +2 points           | 0.78×          |
| 8       | +1 point            | 0.89×          |
| 7       | baseline            | 1.00×          |
| 6       | -1 point            | 1.14×          |
| 5       | -2 points           | 1.33×          |
| 4       | -3 points           | 1.60×          |
| 3       | -4 points           | 2.00×          |

## Best Practices

1. Focus QS improvements on keywords accounting for top 80% of spend
2. Target "below average" sub-components first — they offer highest leverage
3. Restructure ad groups with >30 keywords into tighter thematic clusters
4. Ensure every ad group has at least 3 RSAs with headlines matching core keywords
5. Track QS weekly, not daily, to filter out Google's short-term fluctuations
6. Don't chase QS on low-volume keywords (<100 monthly impressions) — signal is unreliable
7. Improve landing page speed systemically for account-wide impact
8. Calculate estimated CPC savings to justify landing page investment to stakeholders
9. Accept QS 7–8 as the realistic target for most keywords
10. Correlate QS changes with specific account modifications using historical data

## Keywords

quality score, QS optimization, expected CTR, ad relevance, landing page experience, google ads quality score, CPC reduction, ad rank improvement, quality score tracking, keyword quality, quality score components, below average quality score
