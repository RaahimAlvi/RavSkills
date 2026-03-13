---
name: competitive-ads-extractor
description: Extracts and analyzes competitors' ads from ad libraries (Facebook, LinkedIn, etc.) to understand what messaging, problems, and creative approaches are working. Helps inspire and improve your own ad campaigns.
---

# Competitive Ads Extractor

Extracts competitors' ads from ad libraries and analyzes what's working -- problems highlighted, use cases targeted, and copy/creative that resonates.

## When to Use

- Researching competitor ad strategies
- Finding inspiration for ad campaigns
- Understanding market positioning
- Identifying successful ad patterns and messaging

## Workflow

1. **Extract Ads**: Navigate to the ad library (Facebook Ad Library, LinkedIn, etc.) and scrape all active ads for the target competitor
2. **Capture Screenshots**: Save visual copies of all ads to `competitor-ads/<company>/`
3. **Analyze Messaging**: Identify problems, use cases, value props, and audience segments
4. **Categorize**: Group ads by theme, audience, or format
5. **Identify Patterns**: Find common successful approaches across ads
6. **Generate Report**: Produce structured analysis with actionable insights

## Analysis Structure

For each competitor, produce:

### Overview
- Total active ads count
- Primary themes with distribution percentages
- Ad formats breakdown (static vs video)
- CTA patterns

### Problems Being Highlighted
- Each pain point with example copy
- Frequency (how many ads use this angle)
- Why it works

### Creative Patterns
- Visual styles (before/after, product screenshots, social proof)
- Which patterns appear most frequently
- Format effectiveness indicators

### Copy Analysis
- Best-performing headline structures
- Body copy patterns (length, tone, specificity)
- Audience-specific messaging variations

### Recommendations
- Actionable takeaways for the user's own campaigns
- Gaps in competitor messaging to exploit
- Patterns worth testing

## Example

**User**: "Extract ads from Notion on Facebook Ad Library and tell me what messaging is working."

**Process**:
1. Access Facebook Ad Library, search for Notion
2. Extract all active ads with screenshots
3. Save to `competitor-ads/notion/`
4. Analyze messaging themes, creative patterns, copy formulas
5. Produce structured report

**Output includes**:
- Theme distribution (e.g., Productivity 35%, Collaboration 30%, Templates 20%, AI 15%)
- Top pain points with example copy ("Stop switching between 10 different tools")
- Creative patterns (before/after splits, feature GIFs, social proof)
- Best headlines ranked with analysis
- Audience segmentation insights (founders vs team leads vs enterprise)
- Specific recommendations for the user's own ads

## Advanced Prompts

### Trend Tracking
```
Compare [Competitor]'s ads from Q1 vs Q2. What messaging has changed?
```

### Multi-Competitor Analysis
```
Extract ads from [Company A], [Company B], [Company C]. What are the common patterns? Where do they differ?
```

### Platform Comparison
```
Get LinkedIn ads from [Competitor] and compare with their Facebook ads. How does B2B vs B2C positioning differ?
```

## Notes

- Use only for research and inspiration, not direct copying
- Save ads monthly to track messaging evolution over time
- Compare across platforms -- LinkedIn vs Facebook messaging differs significantly
- Look at adjacent competitors too, not just direct ones
