---
name: veo-prompt-writer
description: Write video generation prompts for Veo 3.1 (talking head UGC, product demos, app screen demos) and guide Kling 2.6 motion control workflows. Also covers voice swap post-production. Use when creating video prompts, animating base images, replicating viral videos with custom characters, or planning UGC video production.
---

# Veo Prompt Writer

Generate video prompts for Veo 3.1 image-to-video and guide Kling 2.6 motion workflows.

## Prerequisites

Before writing a Veo prompt, the user needs a **base image** generated with Nano Banana Pro (use the image-prompt-writer skill for that). Veo works as image-to-video.

## Veo 3.1 Prompt Writing

Follow the formula: `[Camera] + [Action + Emotion] + [Dialogue] + [End Beat] + [Audio] + [Negatives]`

See `references/veo-prompt-formula.md` for the full formula breakdown and examples.

### Key Rules
- Write dialogue naturally — avoid scripted/robotic phrasing
- Include micro-expressions and delivery notes inline with dialogue
- Always end with a clear beat (nod, smirk, freeze)
- Always add "(no subtitles, no text overlays)" as negatives
- Keep movements minimal for screen-showing content (see `references/screen-tips.md`)

## Kling 2.6 Motion Control

For replicating movements from reference videos. See `references/kling-workflow.md`.

## Voice Post-Production

After video generation, see `references/voice-swap.md` for consistent voice workflow.

## Workflow Decision

| Goal | Tool |
|------|------|
| Talking head with dialogue | Veo 3.1 |
| Replicate movements from a video | Kling 2.6 |
| Voice consistency across videos | ElevenLabs / fish.audio |

## Output

Output a single prompt block ready to paste into Veo 3.1. Keep it as one paragraph — no JSON needed for video prompts.
