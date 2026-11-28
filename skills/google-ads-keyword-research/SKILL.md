---
name: google-ads-keyword-research
description: >-
  Systematic keyword discovery, expansion, and optimization for Google Ads campaigns. Use when user asks for keyword research, keyword ideas, negative keywords, match types, search term mining, keyword grouping, ad group structure, or wants to reduce wasted spend.
---

# Google Ads Keyword Research

Source: Agent Skills™ by googleadsagent.ai

## Description

Systematic keyword discovery, expansion, and optimization for Google Ads campaigns. Builds keyword universes through semantic variations, competitor mining, search term report analysis, long-tail discovery, and intent-based grouping.

Match type selection evaluates each keyword against conversion probability, search volume, competition intensity, and CPC economics. Broad match paired with smart bidding, phrase match for high-intent variations, exact match for proven converters.

Negative keyword management mines search term reports for irrelevant queries and builds hierarchical negative lists at account, campaign, and ad-group levels.

## Use When

- User asks for "keyword research" or "keyword ideas"
- User wants to "expand keywords" or "find new keywords"
- User mentions "negative keywords" or "search term mining"
- User asks about "match types" (broad, phrase, exact)
- User wants to "reduce wasted spend" on irrelevant queries
- User asks to "build a keyword list" or "keyword strategy"
- User mentions "keyword grouping" or "ad group structure"
- User wants "long-tail keywords" or "low competition keywords"
- User asks to "analyze search terms" or "query mining"

## Implementation

### Match Type Assignment

```javascript
function assignMatchType(keyword) {
  if (keyword.conversionRate > 0.05 && keyword.volume < 1000) return 'EXACT';
  if (keyword.intent === 'transactional' && keyword.wordCount >= 3) return 'PHRASE';
  if (keyword.volume > 5000 && keyword.competitorPresence) return 'BROAD';
  return 'PHRASE';
}

function classifyIntent(text) {
  text = text.toLowerCase();
  if (['buy','order','purchase','price','cost','hire','book'].some(s => text.includes(s))) return 'transactional';
  if (['best','top','review','compare','vs','alternative'].some(s => text.includes(s)))    return 'commercial';
  if (['how','what','why','when','guide','tutorial','tips'].some(s => text.includes(s)))   return 'informational';
  return 'commercial';
}
```

### Negative Keyword Mining

```javascript
function mineNegativeKeywords(searchTerms) {
  return searchTerms.filter(t =>
    t.clicks > 0 && t.conversions === 0 &&
    (t.costMicros > 5_000_000 || t.ctr < 0.01 || t.intent === 'informational')
  );
}
```

### Ad Group Grouping

```javascript
function groupKeywordsIntoAdGroups(keywords, maxPerGroup = 20) {
  const themes = extractThemes(keywords);
  return themes.flatMap(theme => {
    const themeKws = keywords.filter(kw => kw.theme === theme.id);
    return themeKws.length <= maxPerGroup
      ? [{ theme: theme.name, keywords: themeKws }]
      : splitBySubTheme(themeKws, maxPerGroup);
  });
}
```

## Best Practices

1. Start with 5–10 core seed keywords for your highest-value products/services
2. Group by intent and theme into tightly themed ad groups (10–20 keywords)
3. Use exact match for proven high-converting terms
4. Pair broad match exclusively with smart bidding (tCPA / tROAS)
5. Review search term reports weekly and add negatives proactively
6. Build shared negative keyword lists for universally irrelevant terms (jobs, free, DIY)
7. Include long-tail keywords (3+ words) for high-intent specificity
8. Pause keywords consistently scoring below QS 4
9. Use campaign-level negatives to prevent keyword cannibalization
10. Re-run keyword expansion quarterly for seasonal and trending queries

## Keywords

keyword research, keyword expansion, negative keywords, match type, broad match, phrase match, exact match, search term mining, keyword grouping, ad group structure, long-tail keywords, google ads keywords, ppc keywords
