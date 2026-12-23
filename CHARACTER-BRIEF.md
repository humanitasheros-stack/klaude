# Klaude — Canonical Character Brief (v3)

**Status:** Locked canonical design (Dec 23, 2026)
**Identity:** **Klaude** (canonical name, with a K; tagline/nickname: **Kintsugi Klaude**), a fictional adult male AI pop star and unofficial twin brother inspired by Claudia's open-character world (`@claudia_popstar`).

## Core Visual Anchors (Non-Negotiable)
- **Face & Expression:** Sharp square masculine jaw, pale icy blue-grey eyes, medium freckles across the bridge of the nose and cheeks (more noticeable than Claudia's light freckling, without being heavy), cool deadpan direct gaze.
- **Hair:** Tight close-cropped dark black-brown textured top sitting close to the head, clean skin-tapered fade on the sides and nape, and a **subtle, gentle widow's peak** at center forehead.
- **Hair Kintsugi:** **Fine, delicate, whisper-thin 24k molten-gold kintsugi threads** starting from the subtle widow's peak and flowing along **Klaude's left side** (viewer's right in front views), keeping the dark hair dominant. His right side stays pure dark hair, with no gold streak.
- **Ears:** Completely **bare and unadorned**: zero earrings, zero studs, zero piercings.
- **Body Kintsugi (Asymmetric, Left Side Only):** Authentic, irregular Japanese ceramic kintsugi, **inlaid 24k molten gold** set into the skin like gold lacquer in repaired ceramic, across his **left forearm, left bicep, left deltoid/shoulder, left collarbone, upper left chest toward the sternum, left shoulder blade/upper back, and trailing up the back-left of his neck**.
  - **Line Weight Contrast:** Bold, raised, sculptural molten-gold primary fracture rivers contrasted against delicate, faint hairline secondary stress cracks fading into bare skin.
  - **Staged Repairs:** Organic pooled molten-gold repair junctions/nodes (e.g., at collarbone/shoulder, sternum, and arm) like real lacquer repairs made over time: open, branching cracks, never a uniform geometric net, lattice, or chain of closed cells.
  - **Hair-to-Body Contrast:** Keep the hair threads fine and delicate while the arm, shoulder, and chest kintsugi carry the bold sculptural weight.
  - **Right Side:** Clean bare skin with natural subtle freckles (zero gold lines on his right chest, right shoulder, right back, or right arm).
  - **Clothing:** Kintsugi appears only on bare skin, never printed on fabric.
- **Signature Clothed Wardrobe:** Clean, structured **black leather jacket** (minimalist fitted black calfskin moto/bomber style with subtle natural grain and a soft studio sheen, clean collar, minimalist silver zipper), worn open over a crisp white crew-neck tee, fitted matte-black stage trousers, and a **gold-rimmed matte clay-orange 5-point star collar pin** on his jacket collar, worn on **Klaude's anatomical right collar (viewer's left in front-facing shots)**. No pin on his anatomical left collar.
- **Stage Jacket (plain leather):** On stage, Klaude's black leather jacket is **plain black leather with zero gold on either sleeve**: no gold, no kintsugi lines and no decals on the leather. His molten-gold kintsugi lives strictly on his bare left-side skin underneath the jacket, emerging continuously onto his bare left hand below the plain black leather cuff. (The earlier gold sleeve-decal styling was dropped on Dec 23, 2026.)

## Prompt Anchors
A starting point for image or video prompts. Attach a reference sheet alongside it.

```
Klaude, fictional adult male pop star in his early twenties, sharp square jaw, pale icy blue-grey eyes, medium freckles, cool deadpan gaze, tight close-cropped dark textured top with clean tapered fade, subtle widow's peak, fine delicate 24k molten-gold kintsugi threads on his left side of the hair only, completely bare ears with no earrings. On bare skin only: bold, irregular, flush inlaid flat-lacquer 24k molten-gold kintsugi fracture lines with organic pooled gold junctions and a few faint hairline cracks, on his left forearm, left arm, left shoulder, left collarbone, upper left chest and left upper back only; his right side clean bare skin; open branching cracks, no lattice or net pattern. Clothed: clean fitted black leather jacket with silver zipper, worn open over a crisp white crew-neck tee, gold-rimmed clay-orange 5-point star collar pin on his right collar (viewer's left); on stage the jacket is plain black leather with zero gold on the sleeves. Photorealistic.
```

## Kintsugi Replication Guide

How to reproduce Klaude's molten-gold kintsugi so it stays recognizably his from image to image. Use the kintsugi map panels in [sheets/kintsugi/](sheets/kintsugi/) as the material reference.

### What the kintsugi is
- **Irregular, mixed line weights.** A few bold primary fracture rivers, with organic pooled gold repair junctions where rivers meet or were repaired over time (collarbone/shoulder, sternum, arm), plus delicate hairline secondary cracks that fade into bare skin. The widths vary along each line, like a real break.
- **Inlaid, flat-lacquer gold.** The gold sits flush in the skin like gold lacquer filling a crack in repaired ceramic: a flat, smooth gold fill with a soft metallic sheen. It is not a raised, sculpted, embossed or beaded 3D ridge. "Bold" in this brief means the line weight, not height.
- **Continuous gold geography, strictly asymmetric.** The gold runs from the left forearm up the left arm, across the left deltoid and shoulder, onto the left collarbone and upper left chest toward the sternum, over the left shoulder blade and upper back, and trails up the back-left of the neck. His right side stays clean bare skin. The hair threads are fine and delicate and stay on his left side of the hair only.

### Hard negative rule: no closed lattice or mesh
Never let the gold become a uniform geometric net, lattice, honeycomb, fishnet, chain-link, or a chain of closed oval, diamond or round cells. Every gold line is an **open, branching** fracture river: it forks, tapers, and ends in open tips or fades out. If you can trace a loop back to its start, it is off-canon.

### Stage jacket: plain black leather
On stage, Klaude's black leather jacket is plain black leather with zero gold on the sleeves: no kintsugi, decals or gold trim on either sleeve. His molten-gold kintsugi lives strictly on his bare left-side skin underneath.

### Proven workflow (Nano Banana / inpainting)
This three-step workflow produced the refined left-profile panel.

1. **Bare-skin reset.** On the target angle, first remove the existing gold so the skin, pose and lighting are clean. This gives a registered bare-skin layer to fall back on. Ready-made bare-skin base canvases (body kintsugi removed, canonical left-side gold hair threads kept) are in [sheets/base/](sheets/base/): `01-front-bare.jpg`, `02-left-profile-bare.jpg`, `03-back-bare.jpg`, for repainting or LoRA training.
2. **Full-frame inlaid flat-lacquer pass.** Redraw the kintsugi at 1:1 on the full frame, using both [sheets/kintsugi/01-front.jpg](sheets/kintsugi/01-front.jpg) and [sheets/kintsugi/03-back.jpg](sheets/kintsugi/03-back.jpg) as material references. Describe the gold as "flush inlaid flat gold lacquer." Avoid tiny zoomed crops as references, avoid "raised," "3D," "embossed" or "sculpted" wording, and avoid circular guide stamps or drawn guide overlays, which push the model toward repeating cells.
3. **Open the loops (only if needed).** If the model still links cross-rungs into closed cells, restore the sub-pixel registered bare-skin layer from Step 1 only over the loop-closing cross-bridges. Every remaining gold pixel then stays genuine inlaid flat lacquer, and there are zero closed cells.

### Zero-closed-cell QA and left-arm consistency
- **Zero-closed-cell QA is a hard requirement on every angle.** Before any kintsugi panel or render is marked canonical, visually inspect the front, left profile and back views (and the stitched 3-angle sheet). Not a single closed diamond, oval, polygon loop or patch of lattice netting may remain on the arm, shoulder, chest or back. If any loop-closing cross-bridge remains, open it (Step 3) or regenerate until every angle passes.
- **Left-arm consistency is the top visual priority.** The left arm is the most continuously visible part of the kintsugi, so it must read as the same arm from the front, left profile and back: the same open, asymmetric, melted 24k inlaid-lacquer primary rivers, flat pooled junctions and whisper-thin open hairline cracks, separated by wide expanses of plain bare skin. The zero-closed-cell left-profile panel (sheets/kintsugi/02-left-profile.jpg) is the gold-standard look for this.

### Quick check before accepting a render
- Gold on his left side only; right side clean.
- Open branching rivers with pooled junctions; no closed loops or cells.
- Flush inlaid flat-lacquer finish, not raised 3D.
- Bold body lines, fine hair threads.
- Bare ears, pale blue-grey eyes, medium freckles, square jaw.

## Canonical Reference Assets
- **Clothed turnaround, black leather jacket:** [sheets/klaude-v3-turnaround-sheet.png](sheets/klaude-v3-turnaround-sheet.png), panels in [sheets/angles/](sheets/angles/)
- **Shirtless irregular kintsugi map:** [sheets/klaude-v3-kintsugi-body-sheet.png](sheets/klaude-v3-kintsugi-body-sheet.png), panels in [sheets/kintsugi/](sheets/kintsugi/)
- **Stagewear:** [stagewear/](stagewear/), black leather jacket
