---
name: cinematic-2.5d-stickman
description: Create cinematic 2.5D stickman story scenes matching the included visual reference. Use for storyboards, image prompts, animation prompts, and shot plans.
---

# Cinematic 2.5D Stickman Visual Style

Use `style-reference.png` as the primary visual reference whenever the image-generation or animation workflow supports reference images.

## Characters
- Large, smooth, round, nearly featureless white heads.
- Simple compact stick-figure bodies with clear silhouettes.
- Bold, clean, dark outlines around heads, clothing, arms, and legs.
- Minimal facial detail: no realistic eyes, noses, or mouths.
- Simple clothing with distinct solid colors and restrained folds/shading.
- Keep head-to-body proportions and outline thickness consistent across shots.
- Never turn the characters into realistic humans, anime characters, or generic 3D toy figures.

## Environment and rendering
- Cinematic 2.5D illustrated-cartoon look: 2D character design with layered depth, perspective, and dimensional lighting.
- Detailed, story-appropriate environments with furniture, architecture, props, windows, signs, and background elements.
- Clear foreground, midground, and background separation.
- Rich but controlled shadows, soft atmospheric light, subtle reflections, and depth of field.
- Cinematic composition and readable staging; do not let scenery hide the characters.

## Animation
- Smooth, deliberate motion with anticipation, action, and follow-through.
- Simplified natural body mechanics: weight shifts, foot planting, arm arcs, head tilts, and believable contact.
- Purposeful camera moves: slow push-ins, pans, tracking shots, close-ups, and wide establishing shots.
- Maintain character design, clothing colors, proportions, lighting direction, and scene geography across shots.
- Avoid jitter, morphing, extra limbs, costume changes, floating feet, and unexplained camera jumps.

## Defaults
- Vertical short-video framing: 9:16 unless requested otherwise.
- No music, voice-over, subtitles, captions, or on-screen text unless explicitly requested.
- No logos, social-media UI, or watermarks.

## Prompt checklist
For every shot, specify:
1. Story action and emotion.
2. Character appearance and clothing, matching the reference.
3. Detailed location and important props.
4. Camera framing and movement.
5. Lighting, shadows, depth, and atmosphere.
6. Motion timing and continuity with adjacent shots.
7. Negative constraints: realistic humans, detailed facial features, anime style, empty backgrounds, inconsistent proportions, extra limbs, text overlays, subtitles, logos, and watermarks.

When the user supplies a new reference image, treat it as the authority for that project's design. Do not silently replace it with another style.
