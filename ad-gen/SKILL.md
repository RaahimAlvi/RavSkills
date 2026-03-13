---
name: ad-gen
description: End-to-end AI ad generation pipeline. Takes a competitor ad transcript and product info, then walks through the full flow — script analysis, hook/script writing, image prompt generation, video prompt generation, and post-production guidance. Orchestrates the swipe-analyzer, hook-script-analyzer, image-prompt-writer, and veo-prompt-writer skills in sequence. Use when the user wants to create an ad, says "make an ad", "ad gen", "generate an ad", "create a UGC ad", or wants to replicate a competitor's ad for their product.
---

# Ad Generation Pipeline

Orchestrate the full ad creation flow from competitor reference to final video.

## Required Inputs

Collect these before starting. Ask for anything missing:

1. **Competitor ad transcript** — the script/text of the ad to use as reference
2. **Product info** — what the user is selling (name, what it does, key benefits)
3. **Target audience** — who the ad is for
4. **Character sheet** — confirm the user has one (if not, direct them to create one via the Character Sheet Generator Gem in Gemini first)
5. **Platform** — TikTok, Reels, or both (defaults to both, 9:16 vertical)

## Pipeline Steps

Execute these IN ORDER. Complete each step fully before moving to the next. Use the referenced skill at each step by reading its SKILL.md and references.

### Step 1: Analyze Competitor Ad
**Skill:** `/swipe-analyzer`

Feed the competitor transcript. Extract:
- Hook type and why it works
- Emotional arc (what emotion it starts with, how it shifts)
- Structure (how many beats, progression)
- Voice and tone
- CTA pattern

Present the breakdown to the user. Ask: "Does this capture what you like about this ad? Anything you want to keep or change for yours?"

### Step 2: Write Ad Script
**Skill:** `/hook-script-analyzer`

Using the structural patterns from Step 1, generate script variations for the user's product. Provide:
- 3-5 hook variations
- For each hook, a full beat-by-beat script:
  - Hook (2 seconds)
  - Problem/tension (what the audience feels)
  - Solution/value (the product)
  - Proof/result (optional but powerful)
  - CTA (soft or hard based on user preference)
- Dialogue written naturally — no LLM slop
- Delivery notes (tone, pauses, expressions)

Ask the user to pick their favorite or combine elements.

### Step 3: Generate Base Image Prompt
**Skill:** `/image-prompt-writer`

Based on the chosen script, generate an image prompt for the first frame:
- Use JSON format for consistency
- Include character_reference block
- Set up the scene matching the script (environment, clothing, product placement)
- UGC aesthetic (unless user specifies otherwise)
- 9:16 aspect ratio

Output the complete prompt. Tell the user:
"Take this prompt + your character sheet → Nano Banana Pro in Gemini. If your ad shows a physical product, also attach the product image."

### Step 4: Generate Video Prompt
**Skill:** `/veo-prompt-writer`

Once the user has their base image, generate the Veo 3.1 prompt:
- Follow the formula: [Camera] + [Action + Emotion] + [Dialogue] + [End Beat] + [Audio] + [Negatives]
- Map the script from Step 2 into natural spoken dialogue
- Include micro-expressions and delivery cues
- Always add "(no subtitles, no text overlays)"

Output the complete prompt. Tell the user:
"Take this prompt + your base image → Veo 3.1 in Gemini."

### Step 5: Post-Production Guidance

After video generation, provide:
- **Voice swap** (if needed): CapCut extract audio → ElevenLabs/fish.audio → stitch back
- **If showing phone screen**: Remind about slow movements to prevent text melting
- **If replicating specific movements**: Suggest Kling 2.6 with the reference video instead of Veo

## Flow Summary

```
USER PROVIDES: Competitor transcript + Product info + Audience
                           ↓
STEP 1: /swipe-analyzer → Structural breakdown
                           ↓
STEP 2: /hook-script-analyzer → Script variations → User picks one
                           ↓
STEP 3: /image-prompt-writer → Base image prompt → User generates in Gemini
                           ↓
STEP 4: /veo-prompt-writer → Video prompt → User generates in Gemini
                           ↓
STEP 5: Post-production guidance (voice swap, editing)
                           ↓
DONE: Ready to post
```

## Important Notes

- Always wait for user confirmation before moving to the next step
- If the user doesn't have a character sheet yet, STOP and direct them to create one first
- For physical products, remind them they need an extracted product image (Product Extractor Gem in Gemini)
- Keep all generated content in the user's voice — never generic LLM tone
- Each step builds on the previous — don't skip steps
