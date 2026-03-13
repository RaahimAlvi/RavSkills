# Full Examples

## Product Selfie with Character Reference (JSON)

This example shows the most complete JSON prompt format, including character_reference, objects, text_ocr, and semantic_relationships.

```json
{
  "meta": {
    "image_quality": "High",
    "image_type": "Photo",
    "aspect_ratio": "9:16"
  },
  "character_reference": {
    "instruction": "Use the attached reference sheet as the absolute ground truth for the subject's facial features, skin texture, and body proportions. The output must be a 1:1 match of the character provided."
  },
  "global_context": {
    "scene_description": "An outdoor covered patio or deck area adjacent to a residential house. The background features light beige or gray vinyl siding with horizontal planks on the left. Directly behind is a large sliding glass door with a white frame. The glass reflects the outdoor environment, showing bare trees and a blue sky, as well as the interior of the house where a lit chandelier-style light fixture is visible.",
    "time_of_day": "Daytime",
    "weather_atmosphere": "Clear, serene, natural daylight",
    "lighting": {
      "source": "Natural",
      "direction": "Frontal/Diffused",
      "quality": "Soft",
      "color_temp": "Neutral"
    }
  },
  "color_palette": {
    "dominant_hex_estimates": [
      "#F5F5F5",
      "#007EA7",
      "#8B8B8B",
      "#2F2F2F",
      "#C4A484"
    ],
    "accent_colors": [
      "Electric Cyan",
      "Gold",
      "Tortoiseshell Brown"
    ],
    "contrast_level": "Medium"
  },
  "composition": {
    "camera_angle": "Eye-level",
    "framing": "Close-up (Selfie framing)",
    "depth_of_field": "Deep (Subject and immediate background in focus)",
    "focal_point": "The supplement bottle and the subject"
  },
  "subject": {
    "pose": {
      "body_position": "Standing",
      "gesture": "Left hand raised holding a bottle near shoulder height; Right arm extended forward out of frame suggesting a selfie capture",
      "head_angle": "Facing camera",
      "body_angle": "Frontal",
      "expression_mood": "Neutral/Calm"
    },
    "clothing": {
      "outfit_description": "A plain white hooded sweatshirt (hoodie)",
      "style": "Casual/Loungewear",
      "colors": [
        "White"
      ],
      "fabric_details": [
        "Soft cotton fleece texture",
        "Ribbed cuff on left sleeve",
        "Drawstring hood folds"
      ],
      "accessories": [
        "Tortoiseshell round eyeglasses",
        "Multiple small gold hoop earrings on right ear (viewer's left)",
        "Single cartilage gold hoop earring"
      ]
    },
    "position_in_frame": "Center",
    "prominence": "Foreground"
  },
  "objects": [
    {
      "id": "obj_001",
      "label": "Supplement Bottle",
      "category": "Prop/Product",
      "location": "Mid-right (held by subject)",
      "prominence": "Foreground",
      "visual_attributes": {
        "color": "Translucent cyan/blue bottle with white cap",
        "texture": "Smooth plastic",
        "material": "Plastic",
        "state": "New",
        "dimensions_relative": "Hand-sized"
      },
      "micro_details": [
        "White screw-top lid with vertical ridges",
        "Label wraps around bottle",
        "Gummies visible inside through translucent plastic"
      ]
    },
    {
      "id": "obj_002",
      "label": "Sliding Glass Door",
      "category": "Architecture",
      "location": "Background Center/Right",
      "prominence": "Background",
      "visual_attributes": {
        "color": "White frame, dark reflective glass",
        "texture": "Glass/Metal",
        "material": "Glass/Vinyl",
        "state": "Clean",
        "dimensions_relative": "Large vertical structure"
      },
      "micro_details": [
        "Reflection of interior chandelier with three bulbs lit",
        "Reflection of exterior trees and sky",
        "White handle mechanism visible on frame"
      ]
    },
    {
      "id": "obj_003",
      "label": "Vinyl Siding",
      "category": "Architecture",
      "location": "Background Left",
      "prominence": "Background",
      "visual_attributes": {
        "color": "Light Gray/Beige",
        "texture": "Horizontal plank texture",
        "material": "Vinyl",
        "state": "Exterior wall",
        "dimensions_relative": "Wall surface"
      },
      "micro_details": [
        "Horizontal shadow lines between planks",
        "Corner trim piece on far left"
      ]
    },
    {
      "id": "obj_004",
      "label": "Patio Furniture",
      "category": "Furniture",
      "location": "Background Far Left",
      "prominence": "Background",
      "visual_attributes": {
        "color": "Grey/Black metal",
        "texture": "Smooth",
        "material": "Metal/Fabric",
        "state": "Outdoor",
        "dimensions_relative": "Partial view"
      },
      "micro_details": [
        "Tubular metal frame visible",
        "Cushion partially visible"
      ]
    }
  ],
  "text_ocr": {
    "present": true,
    "content": [
      {
        "text": "goli",
        "location": "Blue Bottle Label",
        "font_style": "Sans-serif Lowercase Bold",
        "legibility": "Clear"
      },
      {
        "text": "NUTRITION",
        "location": "Blue Bottle Label (under logo)",
        "font_style": "Sans-serif Uppercase Small",
        "legibility": "Clear"
      },
      {
        "text": "ASHWAGANDHA",
        "location": "Blue Bottle Label (center)",
        "font_style": "Sans-serif Uppercase Bold",
        "legibility": "Clear"
      },
      {
        "text": "GUMMIES",
        "location": "Blue Bottle Label (under Ashwagandha)",
        "font_style": "Sans-serif Uppercase",
        "legibility": "Clear"
      },
      {
        "text": "Relax Restore Unwind",
        "location": "Blue Bottle Label (bottom left)",
        "font_style": "Sans-serif Small",
        "legibility": "Clear"
      },
      {
        "text": "60",
        "location": "Blue Bottle Label (bottom right)",
        "font_style": "Bold Number",
        "legibility": "Clear"
      },
      {
        "text": "DIETARY SUPPLEMENT",
        "location": "Blue Bottle Label (bottom edge)",
        "font_style": "Sans-serif Tiny",
        "legibility": "Clear"
      }
    ]
  },
  "semantic_relationships": [
    "Subject is holding Supplement Bottle in left hand",
    "Subject is positioned in front of Sliding Glass Door and Vinyl Siding",
    "Sliding Glass Door reflects interior lighting and exterior trees",
    "Glasses are worn on Subject's face",
    "Earrings are attached to Subject's right ear"
  ]
}
```
