# Product Nine-Grid Video Prompt Templates

## Product Image Audit

Use this checklist when inspecting an input product image:

```text
Audit the product image for commercial generation readiness.
Return:
1. pass / needs-optimization / blocked
2. short reasons
3. recommended fixes

Criteria:
- Product is sharp and fully visible.
- Label/logo/text are readable enough to preserve.
- Background is clean or easy to replace.
- Angle is attractive for advertising.
- Lighting is even and color is natural.
- Product geometry is not warped or partially hidden.
```

## GPT-Image-2 Product Optimization

```text
Optimize this product photo for advertising use.

Preserve exactly:
- Product shape, proportions, material, color, logo, label, and visible text.
- The product angle unless a tiny perspective correction is needed.

Improve only:
- Clean opaque background, preferably white or very light gray.
- Natural studio lighting.
- Crisp product edges.
- Subtle realistic contact shadow.
- Minor dust, noise, compression artifacts, and crop issues.

Do not:
- Redesign the product.
- Change the label, logo, package text, color, or structure.
- Add extra objects, watermarks, random text, or decorative clutter.

Output a polished commercial product image suitable as the source reference for social media promotional graphics.
```

## Nine-Grid Promotional Image

```text
Create one square 3x3 nine-grid promotional image for this product.

Product:
[product name/category]

Audience:
[target audience]

Campaign message:
[main selling point]

Required copy:
[required Chinese text, slogans, benefits, CTA]

Layout:
- Exactly 3 columns and 3 rows.
- Clear grid boundaries.
- Each cell must work as an independent social media tile after cropping.
- Keep text centered with safe margins away from dividers.
- Use readable Chinese typography.
- No random English, no watermark, no misspelled text.

Cell plan:
1. Cover: product hero and title "[title]"
2. Pain point: [pain point]
3. Product solution: [solution]
4. Benefit 1: [benefit]
5. Benefit 2: [benefit]
6. Benefit 3: [benefit]
7. Use scene: [scene]
8. Proof/comparison: [proof]
9. CTA: [call to action]

Style:
[premium magazine / clean ecommerce / warm lifestyle / tech minimal / hand-drawn science]

Keep the product visually consistent with the reference image.
```

## Alternative Grid Concepts

Generate multiple options by changing the cell plan:

```text
Option A: hero-selling-points
1 cover, 1 pain point, 1 product hero, 3 benefits, 1 use scene, 1 trust proof, 1 CTA.

Option B: before-after
1 cover, 2 pain/problem cells, 1 product transformation cell, 3 comparison cells, 1 result cell, 1 CTA.

Option C: tutorial
1 cover, 6 usage steps, 1 result/proof cell, 1 CTA.

Option D: brand-kit
1 product hero, 1 brand story, 1 color palette, 3 features, 1 lifestyle scene, 1 packaging detail, 1 CTA.
```

## Super-Seed2-Lite Multi-Reference Video

```text
Use the product reference image and the nine-grid promotional reference image to create a 15-second vertical product advertising video.

Important composition rules:
- Fill the vertical 9:16 frame. Do not place the square nine-grid as a small horizontal strip with large white margins.
- Do not create a wide side-scrolling gallery or repeat the same nine-grid many times.
- Do not enlarge the transparent film into an abstract floating wire outline.
- Keep the phone and screen protector realistic and stable.
- Use mostly gentle push-in, tilt, parallax, and clean card transitions. Avoid aggressive morphing.
- Treat the nine-grid reference as a design board and visual style source, not as a literal object that must slide across the screen for the whole video.

Video structure:
- 0-3s: full-frame product hero reveal. The phone and transparent film occupy the center 70-85% of the vertical frame, with premium clean lighting.
- 3-6s: installation close-up. A hand aligns the clear hydrogel film onto the phone screen; motion is slow and realistic.
- 6-10s: show selected benefit cards inspired by the nine-grid, one or two cards at a time, filling the vertical frame. Keep readable Chinese headings, no tiny dense text.
- 10-13s: return to the product hero with subtle visual callouts for full cover, clear touch, anti-scratch, and 4 pcs pack.
- 13-15s: final centered product packshot and simple CTA frame using the same clean ecommerce style.

Requirements:
- Preserve the product identity, logo, label, shape, and color.
- Preserve the nine-grid visual style and only the key Chinese headings; do not try to reproduce every tiny paragraph.
- Smooth camera motion, clean transitions, no flicker, no warped product.
- Commercial short-video pacing, suitable for social media promotion.
- No extra watermarks, random text, or unrelated objects.

Duration: 15 seconds.
Aspect ratio: 9:16 unless user requests otherwise.
```
