# Gemini POMP — Right upper-arm / shoulder fill component C

## Reference images

**Original source (300 × 573 px; authoritative character design and pixel canvas)**

![Original female_n upper body](https://raw.githubusercontent.com/gancing2/pomp-gemini-assets/main/source/female_n_upper_body.png)

Direct URL:
https://raw.githubusercontent.com/gancing2/pomp-gemini-assets/main/source/female_n_upper_body.png

**A — extracted original right arm layer (do not modify)**

![A right arm layer](https://raw.githubusercontent.com/gancing2/pomp-gemini-assets/main/layers/female_n_right_arm_A.png)

Direct URL:
https://raw.githubusercontent.com/gancing2/pomp-gemini-assets/main/layers/female_n_right_arm_A.png

**B — torso layer after right-arm separation (do not modify)**

![B torso layer](https://raw.githubusercontent.com/gancing2/pomp-gemini-assets/main/layers/female_n_torso_B.png)

Direct URL:
https://raw.githubusercontent.com/gancing2/pomp-gemini-assets/main/layers/female_n_torso_B.png

**A+B reassembled reference (overall appearance / alignment)**

![A B reassembled preview](https://raw.githubusercontent.com/gancing2/pomp-gemini-assets/main/previews/female_n_upper_body_reassembled_AB.png)

Direct URL:
https://raw.githubusercontent.com/gancing2/pomp-gemini-assets/main/previews/female_n_upper_body_reassembled_AB.png

**Right-arm ownership mask (white = A/right arm ownership)**

![Right arm ownership mask](https://raw.githubusercontent.com/gancing2/pomp-gemini-assets/main/masks/right_arm_mask.png)

Direct URL:
https://raw.githubusercontent.com/gancing2/pomp-gemini-assets/main/masks/right_arm_mask.png

---

## Task

Create **only a new transparent fill component C** that reconstructs the missing proximal right upper-arm / shoulder-to-axilla connector area currently hidden by the torso. This is an image inpainting / anatomical continuation task, not a geometric shape-drawing task.

Study the original source and the A/B separation carefully. Infer the character's existing art style, skin tone, contour treatment, shading, anatomy, and exact shoulder/upper-arm direction from the references.

### Strict preservation rules

1. A and B are locked source assets. Do not repaint, regenerate, resize, shift, crop, recolor, or otherwise modify either layer.
2. Do not redraw the whole arm, shoulder, chest, or torso.
3. Generate only the missing proximal upper-arm / shoulder-axilla continuation needed to connect naturally with A and extend behind B.
4. C must be a separate RGBA PNG on the exact same **300 × 573 px** canvas and coordinate system.
5. Pixels outside the newly reconstructed region must be fully transparent (alpha = 0).
6. C must contain only newly generated pixels. Do not copy visible pixels from A or B into C.
7. The new region should extend sufficiently underneath B so that when the arm is rotated or lifted during skeletal animation, no hole appears at the shoulder connection.
8. Match the original pixel-art rendering and native resolution. Do not introduce blur, antialiasing, photographic texture, new outlines, or a different style.
9. Do not alter the existing A/B split or their ownership. C is an independent extra layer and is not part of the A/B toggle.

### Required outputs

- One transparent RGBA PNG named `female_n_right_arm_fill_C.png`, exactly 300 × 573 px.
- A preview of C alone over a checkerboard or neutral background.
- A preview of A + C.
- A preview of B occluding the combined A + C, demonstrating the correct layer order: **A + C behind B**.

If you cannot reliably infer the hidden anatomy, state what is ambiguous and ask for clarification rather than inventing a different character design. Prioritize anatomical continuity and faithful style over adding detail.
