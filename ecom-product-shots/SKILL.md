---
name: ecom-product-shots
description: Generate high-quality eCom product photography prompts using AI characters. Guides the full workflow from supplier image extraction to studio-quality shots with consistent characters wearing/holding products. Use when creating product photos, eCom imagery, or studio shots with AI-generated models.
---

# eCom Product Shots

Generate studio-quality product photography with consistent AI characters.

## Full Workflow

See `references/workflow.md` for the complete step-by-step process:
1. Extract product from supplier image (Gemini Gem)
2. Get/use character sheet (Gemini Gem)
3. Generate studio shots (Nano Banana Pro)

## Writing Prompts

See `references/prompt-examples.md` for:
- Two complete examples (seated and standing)
- A reusable template
- Pose ideas

### Prompt Structure
Every eCom prompt follows this pattern:
1. Character reference instruction (always first)
2. Product description (what they're wearing/holding)
3. Pose and framing
4. Lighting and background (usually soft studio, white bg)
5. Output quality (2K)

### Key Rules
- Always start with the character reference instruction
- Describe the product from the extracted image
- Keep backgrounds clean (seamless white or neutral studio)
- Soft, diffuse studio lighting is standard
- Specify full-body or half-body based on the product
- Add "2K output" for quality

## Output

Output a complete plain-text prompt ready to paste into Nano Banana Pro alongside the character sheet and extracted product images.
