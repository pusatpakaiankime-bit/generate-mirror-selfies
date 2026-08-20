# Video prompt rules — dynamic camera only

Use these rules only after the final mirror-selfie images exist. Each image is the exact first frame for its own image-to-video prompt.

## Output

- For the complete workflow, output exactly four video prompts in this order:
  1. Image 1 Kling Chinese prompt.
  2. Image 1 OMNI Flash English prompt.
  3. Image 2 Kling Chinese prompt.
  4. Image 2 OMNI Flash English prompt.
- Label every prompt with its video number, language/target, recommended duration and actual amplitude mode. Default to `中大幅度跟随` / `Medium-large tracking`; use `大幅度同步跟随` / `Large synchronized tracking` only when the user explicitly requests large movement.
- Use these heading patterns:
  - `视频 1｜可灵中文｜推荐时长：8 秒｜运镜：中大幅度跟随`
  - `Video 1 | OMNI Flash English | Recommended duration: 8s | Camera: Medium-large tracking`
  - `视频 2｜可灵中文｜推荐时长：8 秒｜运镜：中大幅度跟随`
  - `Video 2 | OMNI Flash English | Recommended duration: 8s | Camera: Medium-large tracking`
- Normally recommend 8 seconds when two or three actions include a stance transition. Use 6 seconds when one or two simple actions are sufficient.
- Base every action on the actual first-frame pose, hand placement, crop, product and scene.
- Keep prompts concise and directive. Put negative constraints on a separate line.
- Include `9:16`. Put the target and duration in the heading, not inside the prompt body.
- Provide prompts only. Do not invoke a paid video model unless the user separately requests actual generation and confirms parameters.

## OMNI Flash English prompts

- Write the two OMNI Flash prompts entirely in English.
- Begin with `Use the uploaded image as the exact first frame.`
- Require `Single continuous unbroken mirror-selfie shot, no scene cuts.`
- Keep the positive prompt compact: first-frame state, two or three actions, one camera move, continuity locks and `9:16`.
- End the positive prompt with `Keep everything else unchanged.`
- Put a concise English `Negative:` line below it.
- Preserve the same action sequence, pose transition, camera pattern and locks as its matching Chinese prompt without translating unnecessary repetition.

## Non-negotiable continuity

- The phone-holding hand remains raised and the phone covers the face throughout.
- Use only the free hand for gestures. Never say left or right.
- Preserve the product, wearing method, model, hijab, background, mirror shape, frame, reflection geometry, crop and lighting.
- Keep the full body, product hem and shoes visible for trousers, long skirts, dresses and footwear.
- If no back reference exists, remain front-facing or at most slightly angled within 45 degrees; never turn around or reveal the back.
- Keep all motion physically coherent with the floor perspective and synchronised mirror reflection.
- For near-floor-length Kaftans, keep the hem 1–2 cm above the floor, fully cover the ankles, reveal only the shoe tips and never lift, shorten or drag the hem.

## Dynamic-camera requirement

Every prompt must use continuous camera motion. Default to medium-large amplitude. Never use a fixed, locked-off, fully static or light-tracking camera.

- Make the tracking distance clearly visible while keeping relative framing stable.
- Follow real forward, backward or diagonal character displacement; do not keep the character in place for the entire clip.
- Ease naturally into and out of every camera move. Keep the full body, garment hem and shoes continuously visible.

Choose a different camera pattern for the two prompts and rotate patterns across later batches:

1. Medium smooth push-in toward the mirror reflection, then stabilise into a natural follow.
2. Medium phone-synchronised tracking while the model takes one or two steps.
3. Medium slow pull-back reveal while retaining full-body scale.
4. Medium lateral parallax follow while remaining entirely within the mirror viewpoint.
5. Medium push-in followed by a controlled retreat toward the original composition.
6. Medium beat-synchronised tracking through walking displacement and the final pose.
7. Medium vertical-and-forward follow that briefly emphasises the product hem or shoes and returns to the full-body composition without cropping.

For the default medium-large mode, make the displacement and tracking clearly stronger than medium while keeping full-body stability. For explicit large-movement test mode, allow up to three long natural steps plus one pronounced diagonal or lateral step, with a noticeable mirror-view push-in, lateral follow and controlled pull-back. Even in large mode, do not use large orbits, 360-degree moves, whip pans, camera drops, sudden zooms, strong rotations, running, jumping, movement behind the model, or any camera move that leaves the mirror perspective.

## Safe action library

Normally choose two or three coherent, medium-large actions that suit the product and differ between the two prompts. Use one or two simple actions only for a 6-second prompt. Use normal everyday speed. For explicit large-movement test mode, enlarge travel distance and camera path rather than stacking extra hand gestures. Rotate both actions and combinations across later batches; do not permanently bind one image to one action. Product-display actions are the main library. Use no more than one lifestyle action in a batch of two prompts.

The approved library contains 28 effective actions: 18 core actions plus the 10 conditional category-specific actions below. Do not count movement or final stance as a hand-action category.

### Movement and stance

- Take one slow step forward.
- Step back half a step.
- Shift weight from one leg to the other.
- Move half a step diagonally while remaining front-facing.
- Return to a relaxed crossed-foot stance.
- Take two small natural steps forward, then one natural step back.
- Slightly angle the body no more than 45 degrees and return front.
- Rise lightly onto the toes and settle into a final pose.

### Product-led free-hand actions

- Relax the free hand naturally.
- Neaten or trace the neckline without covering product details.
- Smooth the garment hem or trouser side to show drape.
- Gently pinch the fabric once. Demonstrate stretch only when elasticity is clearly supported by the product image or supplied product information; otherwise show only thickness, drape or texture without deforming the garment.
- Lift a supported waistband slightly or hook a visible drawstring once to show the waistline.
- Slide the free hand over the shoulder line to show a dropped-shoulder cut.
- Neaten a sleeve cuff naturally while walking.
- Sweep fingertips once across the fabric surface to show texture.
- Hook or adjust a visible bag strap once.
- Lightly lift one side of a skirt hem without exposing legs or changing modesty.
- Pat or use a pocket only when that exact pocket is visible in the product reference.
- Smooth the coat lapel or front edge with one hand.
- For trousers, smoothly trace the supported waistband, side seam, thigh line or hem; use a pocket only when it is clearly visible in the product reference.
- Briefly look down toward the trouser hem or shoes while the phone remains over the face.

### Conditional category-specific actions — 10

Use one of these only when the exact feature is clearly visible in the product image, visible in the first frame, or explicitly supported by supplied product information. If the feature is absent or uncertain, skip the action rather than inventing it.

1. Trace visible knit ribs once to demonstrate the knit structure without stretching it.
2. Lightly touch or neaten one visible button without opening or changing the garment.
3. Slide fingertips once along a visible zipper without opening or closing it.
4. Gently separate the outer neckline to reveal an inner layer only when that inner layer is already clearly visible and locked.
5. Briefly lift the outer garment edge to reveal an inner layer only when the layer is clearly visible and the action does not expose skin or unsupported construction.
6. Lightly adjust one visible garment or bag shoulder strap without changing its length or placement.
7. Lightly open or shape the mouth of a real visible pocket without inserting the hand deeply or revealing an invented pocket interior.
8. Smooth one visible pleat group or trace the pleat origin without changing the number, direction or spacing of pleats.
9. Give one gentle garment-hem shake and let the fabric settle naturally; do not use this for structured, rigid, heavily printed or near-floor-length Kaftan hems.
10. For a hijab model, gently smooth the visible hijab drape or neaten the chest-length hijab tail once without changing the wrap, coverage, length or exposing hair.

### Lifestyle actions — maximum one per batch

- Give one small natural wave.
- For a non-hijab model whose hair is visible in the first frame, the free hand may lightly tuck, sweep or lift a small section of hair once. Keep it gentle; do not use a dramatic hair flip.
- For a non-hijab model, gently neaten hair near one ear once.
- Gently neaten a visible collar or necklace once.
- Lightly touch the chin once while the phone continues to cover all facial features.
- Use no more than one lifestyle action across the two prompts in a batch, and transition into and out of it naturally.

### Hijab-safe actions

- Gently adjust one outer hijab edge using only the free hand.
- Give one small natural wave only when the batch has no other lifestyle action.
- A hijab model may neaten a visible collar or lightly touch the chin, but may not use any hair or ear-hair action.
- Never expose or touch hair.

## Product selection

- For skirts: prioritise waistband, pleat origin, skirt swing and fabric drape.
- For trousers: prioritise silhouette, leg line, hem movement and supported pockets.
- For tops: prioritise neckline, sleeves, front details, fit and hem.
- For coats or outerwear: prioritise lapels, front opening, length and supported pockets.
- For shoes: retain a full-body view and use a tiny foot placement change or brief downward glance.
- For complete outfits: choose one primary garment feature per prompt so motion stays simple.
- Pair a movement action with one product-display action. Optionally substitute one lifestyle action in no more than one of the two prompts. Avoid stacking several hand actions back to back.
- Use at most one conditional category-specific action in a prompt. Never combine two reveal/opening actions in the same prompt.
- The two prompts in one batch must use different action combinations and different approved camera patterns.

## Forbidden actions

- Two-handed hearts, palms together, both hands on waist, folded arms or any gesture that releases the phone.
- V signs or scissor-hand gestures, OK signs, rock signs, number gestures, overhead large hearts and touching or tapping the mirror.
- Hair flipping, hair touching or ear-hair adjustment for a hijab model; dramatic or repeated hair flipping for any model.
- Stiff, exaggerated, repetitive or overly fast waving and gestures. Natural small gestures are allowed.
- Turning around, back-facing poses, half turns that reveal the back, large spins or “回头杀” without a back reference.
- Jumping, squatting or large fast movement that risks garment and mirror deformation.
- Actions unsupported by the product, especially invented pockets.
- Invented or altered buttons, zippers, drawstrings, straps, inner layers, pocket interiors, pleats, knit ribs or hijab construction.

## Prompt structure

Write in this order:

1. `以首帧图为起点` plus the actual first-frame pose and full-body state.
2. First-beat movement hook.
3. Two or three safe actions for the normal 8-second structure, or one or two simple actions for a 6-second prompt.
4. A continuous dynamic camera pattern from the approved list.
5. Lock sentence preserving product, model, hijab, scene, mirror and full-body crop.
6. Realistic, coherent motion and `9:16`.

Negative line must include applicable items from: fixed camera, phone leaving face, visible facial features, both hands leaving phone, exposed hair or hair touching for a hijab model, dramatic hair flipping, V/scissor/OK/rock/number/overhead-heart gestures, touching the mirror, unnatural or exaggerated gestures, unsupported back view, invented pocket, invented or altered button/zipper/drawstring/strap/inner layer/pleat/knit rib/hijab construction, cropped product or shoes, half-body framing, outfit change, background drift, mirror deformation, reflection mismatch, extra limbs or fingers, flicker and camera leaving mirror view.
