---
name: google-ads-competitor-analysis
description: >-
  Transforms Google Ads auction data into competitive intelligence. Use when user asks about competitor analysis, auction insights, who they compete against, why CPCs are rising, impression share, market share, overlap rate, outranking share, or competitor ads and messaging.
---

# Google Ads Competitor Analysis

Source: Agent Skills™ by googleadsagent.ai

## Description

Transforms Google Ads auction data into actionable competitive intelligence. Systematically analyzes auction insights, ad preview results, and competitive metrics to map the competitive landscape across every campaign and keyword. Identifies who you compete against, how often they appear alongside your ads, and where you win or lose the visibility battle.

Builds competitor profiles tracking behavior over time: detecting when competitors increase aggression (rising overlap and position-above rates), identifying seasonal patterns, and estimating competitor budgets and bidding strategies from impression share trends. Combined with ad copy analysis, reveals competitor messaging strategies, offer structures, and USPs.

## Use When

- User asks about "competitor analysis" or "competitive landscape"
- User mentions "auction insights" or "who am I competing against"
- User wants to know "why my CPCs are rising" (competitive pressure)
- User asks about "impression share" or "market share"
- User mentions "competitor ads" or "what are competitors doing"
- User wants "competitive positioning" or "competitive strategy"
- User asks about "overlap rate" or "outranking share"
- User mentions "losing impression share to competitors"

## Implementation

### Competitor Threat Scoring

```javascript
function calculateThreatScore(competitor) {
  // Weights: overlap 30%, position above 30%, outranking 25%, IS 15%
  return (
    average(competitor.overlapRate)        * 0.30 +
    average(competitor.positionAboveRate)  * 0.30 +
    average(competitor.outrankingShare)    * 0.25 +
    average(competitor.impressionShare)    * 0.15
  ) * 100;
}
```

### Competitive Strategy Generator

```javascript
function generateCompetitiveStrategy(competitor) {
  const isAggressive = competitor.avgPositionAboveRate > 0.6 && competitor.avgOverlapRate > 0.8;
  const isVulnerable = competitor.avgImpressionShare < 0.3 && competitor.avgOverlapRate > 0.5;

  if (isAggressive) return {
    strategy: 'DEFEND',
    actions: [
      'Increase bids on overlapping keywords',
      'Improve ad copy to differentiate messaging',
      'Strengthen landing page experience for shared keywords',
      'Review budget adequacy — impression share lost to budget vs. rank?'
    ]
  };

  if (isVulnerable) return {
    strategy: 'ATTACK',
    actions: [
      'Increase budget on campaigns where this competitor appears',
      'Analyze their ad copy for messaging gaps to exploit',
      'Extend coverage to keywords they rank for but you do not',
      'Test competing on their highest-traffic terms'
    ]
  };

  return { strategy: 'MONITOR', actions: ['Track weekly, no action needed yet'] };
}
```

### Market Share Estimation

```javascript
function estimateMarketShare(yourData) {
  const avgIS     = average(yourData.map(r => r.impressionShare));
  const topOfPage = average(yourData.map(r => r.topOfPageRate));
  return {
    estimatedSearchShare: avgIS,
    topOfPagePresence:    topOfPage,
    growthOpportunity:    1 - avgIS,
    primaryLossReason:    avgIS < 0.5 ? 'rank_or_budget' : 'market_leader'
  };
}
```

## Key Metrics to Track

| Metric | What It Means | Action Threshold |
|--------|--------------|-----------------|
| Overlap Rate | How often competitor appears when you do | >70% = major competitor |
| Position Above Rate | How often they rank above you | >50% = investigate |
| Outranking Share | How often you outrank them | <40% = review bids/QS |
| Impression Share | Their share of available impressions | >60% = dominant player |

## Best Practices

1. Review auction insights at campaign and keyword levels for different perspectives
2. Track competitor trends monthly to detect strategic shifts early
3. Focus competitive response on keywords where you have Quality Score advantages
4. Don't engage bidding wars on every front — choose battles by margin and conversion data
5. Analyze competitor ad copy and landing pages for differentiation opportunities
6. Monitor new entrants closely — early aggression often signals sustained investment
7. Use impression share lost to rank vs. budget to diagnose issues
8. Build response playbooks for your top 3–5 competitors
9. Factor seasonal competitive patterns into budget planning
10. Combine auction insights with SpyFu/SEMrush for a complete picture

## Keywords

competitor analysis, auction insights, impression share, overlap rate, position above rate, outranking share, competitive intelligence, market share, google ads competition, competitive strategy, competitor ads, search competition
