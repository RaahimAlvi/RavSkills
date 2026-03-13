---
name: image-prompt-writer
description: Write detailed image generation prompts for AI image models (Nano Banana Pro, Midjourney). Supports plain-text and JSON formats with character sheet integration. Use when creating prompts for product shots, UGC selfies, portraits, studio photos, or any AI image generation. Triggers on "image prompt", "write a prompt for", "generate an image of", "product photo prompt", "UGC image".
---

# Image Prompt Writer

Generate image prompts in two formats: **plain-text** (simple) or **JSON** (detailed, consistent).

## Quick Start

1. Ask the user: plain-text or JSON format?
2. Ask what kind of image (UGC selfie, product shot, portrait, studio photo, etc.)
3. Ask if they have a character sheet to use
4. Generate the prompt following the appropriate structure

## Format Selection

- **Plain-text**: Simpler, faster. Good for quick iterations. See `references/plain-text-structure.md`
- **JSON**: More detailed, more consistent results. Better for complex scenes. See `references/json-structure.md`

## Character Sheet Integration

When the user has a character sheet, follow `references/character-sheets.md`:
- Remove face/hair descriptions from the prompt
- Add the character_reference instruction block
- The character sheet image gets attached alongside the prompt in the image generator

## Parameters (Plain-text only)

See `references/parameters.md` for --ar, --no, --stylize flags.

Key rule: Keep --stylize LOW for UGC content. High stylize makes images look artistic, not realistic.

## UGC-Specific Guidelines

- Use "raw unedited smartphone selfie" or "user-generated content aesthetic" in style
- Include lens distortion, digital noise, natural imperfections
- Avoid professional lighting, bokeh, perfect composition
- Always use --ar 9:16 for TikTok/Reels
- Use --no to exclude: professional camera, bokeh, makeup, 3d render

## Full Examples

See `references/examples.md` for complete prompt examples with all fields populated.

## Output

Always output the complete prompt ready to paste into the image generator. For JSON, output valid JSON. For plain-text, output a single paragraph with parameters at the end.
