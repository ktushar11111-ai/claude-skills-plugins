---
name: google-ads-ad-copy
description: >-
  Generates high-performance Google Ads responsive search ad (RSA) copy with headlines, descriptions, A/B testing plans, and pin strategy. Use when user asks to write ad copy, generate ads, create headlines or descriptions, improve ad strength, test ad variants, improve CTR, optimize RSAs, or use dynamic keyword insertion (DKI).
---

# Google Ads Ad Copy Generation

Source: Agent Skills™ by googleadsagent.ai

## Description

Produces high-performance responsive search ad (RSA) copy using AI-driven generation calibrated against ad performance data. Generates headlines (up to 15, max 30 chars each) and descriptions (up to 4, max 90 chars each), optimizing for ad strength, CTR, and conversion relevance while following Google Ads editorial policies.

Applies copywriting frameworks including AIDA (Attention, Interest, Desire, Action), PAS (Problem, Agitate, Solve), and benefit-driven messaging. Incorporates dynamic keyword insertion (DKI) where appropriate, manages pin strategies, and generates A/B testing variants. Scores each ad against Google's ad strength criteria before output.

## Use When

- User asks to "write ad copy" or "generate ads"
- User wants "new headlines" or "new descriptions" for RSAs
- User mentions "ad strength" improvement
- User asks for "A/B test variants" or "ad testing"
- User wants to "improve click-through rate" on ads
- User mentions "responsive search ads" or "RSA optimization"
- User asks about "dynamic keyword insertion" or "DKI"
- User wants "pin strategy" recommendations
- User asks to "refresh stale ad copy" or "combat ad fatigue"

## Implementation

### Character Limits and Constraints

```
Headlines:    max 30 characters each, up to 15 total
Descriptions: max 90 characters each, up to 4 total
DKI syntax:   {KeyWord:Default Text}
```

### Ad Strength Scoring

```javascript
function evaluateAdStrength(headlines, descriptions) {
  let score = 0;
  const unique = new Set(headlines.map(h => h.text.toLowerCase()));
  if (unique.size >= 8)                               score += 25;
  if (headlines.some(h => h.includesKeyword))         score += 15;
  if (headlines.some(h => h.includesCTA))             score += 15;
  if (headlines.some(h => h.includesNumber))          score += 10;
  if (descriptions.length >= 4)                       score += 15;
  if (descriptions.some(d => d.includesCTA))          score += 10;
  if (descriptions.some(d => d.includesUSP))          score += 10;
  if (score >= 80) return 'Excellent';
  if (score >= 60) return 'Good';
  if (score >= 40) return 'Average';
  return 'Poor';
}
```

### Pin Strategy

```javascript
function generatePinStrategy(headlines, descriptions) {
  return {
    pin_position_1: headlines.filter(h => h.type === 'brand' || h.type === 'primary_keyword'),
    pin_position_2: headlines.filter(h => h.type === 'benefit' || h.type === 'usp'),
    pin_position_3: headlines.filter(h => h.type === 'cta' || h.type === 'offer'),
    desc_1: descriptions.filter(d => d.type === 'primary'),
    desc_2: descriptions.filter(d => d.type === 'supporting')
  };
}
```

### A/B Test Plan

```javascript
function createABTestPlan(adVariants) {
  return {
    control: adVariants[0],
    tests: adVariants.slice(1),
    criteria: {
      primaryMetric: 'conversion_rate',
      minImpressions: 1000,
      confidenceLevel: 0.95
    },
    rules: {
      winner: 'statistically_significant_improvement',
      loser:  'statistically_significant_decline'
    }
  };
}
```

## Copywriting Frameworks

**AIDA:** Attention → Interest → Desire → Action
**PAS:**  Problem → Agitate → Solve
**Benefit-led:** Primary benefit → Proof → CTA

## Headline Templates (fill in your specifics)

```
[Keyword] – [Primary Benefit]           (e.g. "Accounting Software – Save 5 Hrs/Week")
[Number] [Benefit] + [Social Proof]     (e.g. "10,000+ Happy Customers")
[CTA] + [Urgency/Offer]                 (e.g. "Get a Free Quote Today")
[Pain Point] + [Solution]               (e.g. "Tired of Slow Pages? Fix It Now")
[Brand] + [USP]                         (e.g. "Acme Inc – No Setup Fees")
```

## Best Practices

1. Provide at least 10 unique headlines for maximum algorithm flexibility
2. Include at least one headline with a clear CTA
3. Use DKI sparingly and only when the default text reads naturally
4. Pin headlines only for brand or compliance requirements
5. Test at least 3 ad variants per ad group before drawing conclusions
6. Wait for 1,000+ impressions before pausing underperformers
7. Include numbers, percentages, or specific offers in 2–3 headlines
8. Mirror landing page language in descriptions for better Quality Score
9. Refresh ad copy quarterly to combat ad fatigue
10. Optimize for conversions, not just ad strength score

## Keywords

ad copy generation, responsive search ads, RSA, headline generation, description writing, ad strength, A/B testing ads, dynamic keyword insertion, DKI, pin strategy, CTR optimization, ad fatigue, google ads copywriting
