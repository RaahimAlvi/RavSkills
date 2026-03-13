# Character Sheet Integration

When using a character sheet, REMOVE facial features from the prompt and add the character_reference block instead.

## Plain-text Prefix
Start with:
"Use the attached reference sheet as the absolute ground truth for the subject's facial features, skin texture, and body proportions. The output must be a 1:1 match of the character provided.
The subject is the [man/woman] from the reference image."

Then continue with the rest of the prompt (clothing, pose, environment, etc.) but SKIP face/hair descriptions.

## JSON Block
Add this block and REMOVE the "face" and "hair" keys:
```json
"character_reference": {
  "instruction": "Use the attached reference sheet as the absolute ground truth for the subject's facial features, skin texture, and body proportions. The output must be a 1:1 match of the character provided."
}
```
