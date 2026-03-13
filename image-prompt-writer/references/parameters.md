# Parameters

Parameters go at the END of plain-text prompts only (not needed for JSON).

## Aspect Ratio: --ar
- 1:1 -- Square (default)
- 9:16 -- Vertical (TikTok, Reels)
- 16:9 -- Horizontal/cinematic (YouTube, movies)

## Negative Prompting: --no
Tell the model what to avoid.
Example: --no professional lighting, makeup, 3d render

## Stylize / Creativity: --s or --stylize [number]
- Low (25-50): Strictly follows instructions. Use for UGC.
- High (750): AI adds artistic twist. May ignore specific details.
- Keep LOW for UGC-related content.
