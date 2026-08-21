---
name: generate-mirror-selfies
description: "Generate exactly two default photorealistic full-body shot-type-① mirror selfies from garment/product, model and room/scene references, with an optional explicitly requested shot-type-③ 45-degree half-face add-on and an optional video-prompt workflow. Use for 对镜自拍、手机挡脸自拍、45°侧脸、拍法③、模特上身图、服装试穿图、电商穿搭图、mirror selfies, 生成对镜自拍整套, Kling Chinese video prompts, or OMNI Flash English video prompts."
---

# Generate Two Mirror Selfies

Generate final images directly with the built-in image-generation tool.

## Required rules

Read [v6.5-image-rules.md](references/v6.5-image-rules.md) completely before generating. Treat it as authoritative for product locking, styling, pockets, supported angles, model identity, hijab handling, scene fidelity, mirror geometry, composition, realism and quality.

Whenever any clothing, footwear or accessory is missing and must be auto-styled, also read [fashion-styling-knowledge.md](references/fashion-styling-knowledge.md) completely. Use it to select one current, coherent outfit while keeping every supplied product locked.

When the user asks for `生成对镜自拍整套` or otherwise explicitly requests video prompts, also read [video-prompt-rules.md](references/video-prompt-rules.md) completely. Generate prompts only; never submit a paid video-generation job unless the user explicitly asks to generate the actual video and confirms the charged parameters.

Use these fixed user-approved overrides:

- Generate exactly two separate final images unless the user explicitly asks to add or regenerate only one image.
- Use shot type ① (手机挡脸·全身) for both images.
- Do not show an A/B/C/D menu.
- Do not produce shot types ② or ④.
- Do not produce shot type ③ by default. Generate it only when the user explicitly requests `新增1张拍法③`, `45°侧脸`, `半张脸＋侧脸轮廓`, or equivalent wording.
- Do not output generic multilingual image-prompt blocks. For the complete workflow, output the Chinese and OMNI Flash English video prompts required by `video-prompt-rules.md`.
- Do not generate trend variants, collages, four frames or TikTok copy.
- Treat video prompts as an optional workflow triggered by `生成对镜自拍整套` or another explicit request.

These overrides control output medium, count and shot selection. They do not weaken any fidelity or cultural rule.

## Identify the three references

Identify by visual content, never upload order:

1. Product image: garment or product to reproduce.
2. Model image: identity, skin tone, body proportions, hair and styling reference.
3. Scene image: room layout, furniture, objects, palette, lighting and mirror reference.

Internally map product = 图一, scene = 图二, model/face = 图三. Never treat the model or scene as another product.

If all three references are present, proceed without asking questions. If one is missing, request only that missing reference. If a role is genuinely ambiguous, ask one short question.

## Workflow

1. Inspect every local reference with `view_image`.
2. Briefly identify the product, model and scene roles.
3. Check whether the product contains pockets, whether a hijab/tudung is present, which product angles are supported, and whether the user supplied a complete outfit or only a top/bottom.
4. If any clothing, footwear or accessory must be auto-styled, read `fashion-styling-knowledge.md`, then browse the web for current 2026 outfit trends before choosing one coherent look. Follow the trend-search rules in `v6.5-image-rules.md`; never let trends alter a supplied product.
5. Construct the first identity-preserving prompt using all three references and every applicable rule from `v6.5-image-rules.md`.
6. Generate Image 1 first. Use `referenced_image_paths` when all references have local paths.
7. Generate Image 2 using Image 1 as the master visual reference plus the original product, model and scene references. Change only the stance and safe free-hand position. Lock the exact mirror shape, frame, size, placement, crop, camera distance, room perspective and lighting established in Image 1.
8. Image 1: shot type ①, phone fully covering facial features, complete head-to-shoes mirror selfie, relaxed weight shift.
9. Image 2: shot type ① again, with a clearly different safe stance and free-hand placement. Change no product styling, identity, scene, mirror design, camera geometry or unsupported viewing angle.
10. Show both completed images and label them as AI-generated.
11. If the user requested the complete workflow, inspect each finished image as its own first frame and produce four video prompts: one Chinese prompt and one OMNI Flash English prompt for Video 1/Image 1, then one Chinese prompt and one OMNI Flash English prompt for Video 2/Image 2. Follow `video-prompt-rules.md`. Do not connect to a video model.

## Optional shot type ③ add-on — explicit request only

- Preserve the normal default: exactly two shot-type-① images. Never replace either default image with shot type ③.
- When the user explicitly requests shot type ③, generate exactly one additional separate image unless they specify another count.
- Reuse the approved outfit, model, scene, mirror, lighting and camera geometry from the latest shot-type-① master image. Change only the pose, phone position and permitted face visibility.
- Pose the body at a front three-quarter angle of about 45 degrees and never beyond 45 degrees. Keep the head slightly lowered, chin gently tucked and gaze toward the side-front distance, with a relaxed natural expression. Do not reveal the back when no back reference exists.
- Hold the phone beside the face so it covers part of the face while revealing only one eye, the nose-bridge/profile line, one cheek and the jawline on the opposite side. Do not fully hide the face and do not reveal the complete frontal face.
- Use the free hand in a real pocket only when that pocket is visible or otherwise supported. Otherwise lightly hold the hem or waist, or let the hand relax naturally.
- Preserve the supplied scene lighting. Use soft side light only when compatible with that scene; never invent a window or replace the original lighting setup.
- Keep the complete head, full outfit and shoes visible. Preserve the same adult model identity, natural facial structure and skin texture without beautifying into another person.
- Label the output `拍法③（45°侧脸·半张脸）· AI生成`.
- Do not include the optional image in the standard two-image batch count or automatically create a video prompt for it. Generate its video prompt only when explicitly requested.

## User-approved v6.9 defaults

- Use medium-large natural character motion by default, with clearly visible forward, backward, diagonal or lateral displacement. Keep normal everyday speed and believable balance.
- Prioritise one product-display free-hand action. Use no more than one lifestyle action across a batch of two videos.
- Use the approved 28-action library: 18 core actions plus 10 conditional category-specific actions. Enable a conditional action only when its exact garment detail is visible or supported by supplied product information.
- Use medium-large synchronised camera tracking by default and rotate the remaining approved camera patterns.
- If the user explicitly asks for `大幅度` or `large movement`, switch only that requested prompt to large-movement test mode: up to three long natural steps, one pronounced diagonal or lateral step, and a clearly visible push/follow/pull-back path. Never run, jump, spin, orbit, whip-pan or reveal an unsupported back view.
- If the user explicitly asks for the most stable result, allow medium amplitude instead. Do not silently downgrade a requested medium-large or large test prompt.
- Normally recommend 8 seconds for two or three actions; use 6 seconds when one or two simple actions are sufficient.
- Do not keep the character in place for the entire clip.
- For near-floor-length Kaftans, keep the hem about 1–2 cm above the floor, completely cover the ankles, reveal only the shoe tips and never drag or lift the hem.

## Non-negotiable output checks

Before accepting each result, verify:

- Product category, cut, silhouette, length, fit, colour, seams, panels, print, trim, fasteners, fabric and wearing method match the reference.
- The same adult model identity, skin tone, body proportions and hair appear in both outputs.
- The scene layout, object positions, palette and lighting follow the scene reference.
- For default shot type ①, the phone hides all facial features while the complete head, hairstyle and body remain visible. For explicitly requested shot type ③ only, the phone sits beside the face and reveals just one eye, the nose/profile line, one cheek and the jawline.
- The full outfit and shoes are in frame and feet are not cropped. Exception: for a near-floor-length Kaftan, show only the shoe tips while keeping the hem 1–2 cm above the floor and the ankles fully covered.
- The mirror, phone, body and reflection are physically coherent.
- No unsupported back view, invented pocket, extra limb, malformed hand, warped mirror, floating phone, excessive leg length, watermark or added text appears.

If a material check fails, regenerate that image once with a targeted correction.
