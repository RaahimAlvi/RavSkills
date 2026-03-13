# JSON Prompt Structure

## Schema

```json
{
  "meta": {},
  "subject": {},
  "face": {},
  "hair": {},
  "clothing": {},
  "accessories": {},
  "environment": {},
  "lighting": {},
  "camera": {},
  "style": {}
}
```

## Full Example: Male Portrait

```json
{
  "meta": {
    "type": "portrait",
    "aspect_ratio": "3:4",
    "resolution": "high",
    "purpose": "editorial portrait photography"
  },
  "subject": {
    "gender": "male",
    "age": "early 40s",
    "ethnicity": "Southeast Asian",
    "body_type": "lean, angular build",
    "skin": "warm olive undertone, subtle sun damage on cheekbones, visible pores, natural texture",
    "expression": "contemplative, slight asymmetrical smile, relaxed brow",
    "pose": "three-quarter view, chin slightly lifted, shoulders angled away from camera"
  },
  "face": {
    "shape": "oblong with strong jawline",
    "forehead": "medium height, two faint horizontal lines",
    "eyebrows": "thick, natural, slightly uneven with a few gray hairs",
    "eyes": "deep brown, hooded lids, crow's feet at outer corners, slight dark circles underneath",
    "nose": "prominent bridge, slightly wide nostrils",
    "cheekbones": "high and defined",
    "lips": "medium fullness, natural mauve tone, slightly chapped",
    "chin": "square with subtle cleft",
    "facial_hair": "three-day stubble, salt and pepper pattern concentrated at chin and jawline",
    "distinguishing_marks": "small scar through left eyebrow, faint acne scarring on cheeks"
  },
  "hair": {
    "length": "short on sides, slightly longer on top",
    "texture": "thick, straight with slight wave at the front",
    "color": "black with distinguished gray at temples and scattered throughout",
    "style": "pushed back loosely, slightly disheveled, natural movement",
    "hairline": "mild recession at temples"
  },
  "clothing": {
    "top": "faded navy linen shirt, top two buttons undone, sleeves rolled to forearms",
    "fit": "relaxed but tailored",
    "condition": "slightly wrinkled, lived-in look",
    "visible_details": "collar slightly askew, chest hair visible at neckline"
  },
  "accessories": {
    "jewelry": "thin gold wedding band on left hand, worn leather cord bracelet on right wrist",
    "eyewear": "none",
    "watch": "vintage automatic watch with scratched crystal and brown leather strap"
  },
  "environment": {
    "setting": "outdoor cafe terrace",
    "background": "soft blur of weathered stucco wall in warm terracotta, out-of-focus greenery",
    "time_of_day": "late afternoon, golden hour",
    "atmosphere": "warm, Mediterranean, relaxed"
  },
  "lighting": {
    "type": "natural golden hour sunlight",
    "direction": "coming from camera left at 45-degree angle",
    "quality": "soft and warm with gentle shadows",
    "highlights": "subtle rim light on right side of face and shoulder",
    "shadows": "soft shadows under brow and jaw, not harsh"
  },
  "camera": {
    "lens": "85mm prime",
    "aperture": "f/2.0",
    "depth_of_field": "shallow, subject sharp, background creamy bokeh",
    "focus_point": "nearest eye",
    "angle": "eye level, slightly below subject",
    "distance": "medium close-up, head and upper chest visible"
  },
  "style": {
    "genre": "editorial portrait",
    "mood": "warm, introspective, authentic",
    "color_palette": "warm earth tones, navy, gold, terracotta",
    "post_processing": "minimal retouching, natural skin texture preserved, slight warmth added, subtle vignette",
    "reference_aesthetic": "contemporary magazine portrait, candid yet composed"
  }
}
```
