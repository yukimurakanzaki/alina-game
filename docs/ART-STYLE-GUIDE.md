# AI art style guide (v1 — draft for Gilang to approve)

**In plain words:** AI image tools make beautiful single pictures but a *different* style every time. A children's app looks professional only when every animal looks like it came from the same artist. This guide is the "artist's brief": a locked look, a copy-paste prompt, and a checklist so you can accept or reject each image in 30 seconds.

**The honest risk [Likely]:** consistency, not beauty, is what usually fails. Also, AI output is a flat picture; for Rive animation (blinking, ear wiggle) we need the character cut into layers. Plan for that from the first image, see §6.

## 1. The look (locked once you approve it)
**Working name: "Soft Storybook."** Chunky, rounded, friendly shapes; soft gradients (not flat vector, not photoreal); gentle matte "felt-toy" texture; thick-ish, slightly darker same-hue outline (not black); big shiny simple eyes with one highlight; rosy cheeks; no sharp points; no scary teeth; every animal faces **front or 3/4 front**, centered, whole body visible, with a small soft ground shadow.

**Palette (anchors, not exhaustive):** warm cream `#FFF6E5`, sky `#BFE6FF`, grass `#8ED081`, sunshine `#FFD166`, coral `#FF8A7A`, berry `#B56CC9`, ink-brown outline `#5A3E36`. Max 5 dominant hues per image. Colours must pass the colour-blind check in §5.

**Light:** one soft light from top-left; gentle rim light; no hard cast shadows except the ground shadow.

**Never:** text or letters in the image, watermarks, extra animals, props the child may confuse (a hat on a cow in the "find the cow" game), realistic gore or teeth, dark backgrounds, busy backgrounds behind characters.

## 2. Prompt template (copy, fill the `{brackets}`)
```
A {subject, e.g. "friendly cow"} character for a toddler's learning game, in the "Soft Storybook" style:
chunky rounded shapes, soft matte felt-toy texture, gentle gradients, thick slightly darker same-colour outline,
big simple glossy eyes with a single highlight, rosy cheeks, gentle smile, no sharp points, no teeth.
Front view, centered, whole body visible, standing on a small soft ground shadow.
Colour palette: warm cream, {2-3 subject colours}, soft coral accents. Soft top-left light.
Plain transparent-friendly pure white background (#FFFFFF), no other objects, no text, no watermark.
Square composition, 2048x2048, consistent with the reference image(s) attached.
```
**Always attach 1–3 approved reference images** (the "style anchors", §3) to the generator if the tool allows it. Do not rely on words alone.
**Negative prompt (if supported):** `text, letters, watermark, realistic, photo, dark, scary, sharp teeth, extra limbs, busy background, shadow on background, cropped`.

## 3. Process: how to get a consistent set
1. **Pick the tool and lock it.** Same tool, same model/version for the whole set (note name + version in `docs/art/LOG.md`). Switching tools mid-set is the number-one cause of an inconsistent look.
2. **Make the 3 style anchors first:** cow, cat, duck (different shapes and colours). Iterate until you love them. Claude reviews against §5; Gilang approves. Save them as `docs/art/anchors/`.
3. **Every new subject** uses the template + all 3 anchors as references. Generate 4–8 variants, pick the best, don't edit prompts wildly.
4. **Log each accepted image** in `docs/art/LOG.md`: filename, tool + version, full prompt, seed if available, date. (Needed for Play Store "AI-generated content" disclosure and to reproduce the look.)
5. **Post-process** (Gilang or a hired designer, or via a ticket): remove background → transparent PNG; trim; export `1x` (1024 px longest side) and `2x` (2048); compress with oxipng or export WebP; name `{item}.png`, `{item}@2x.png`.
6. **Review batch** of 6+ items together in the actual app screenshots (not one by one). Style drift shows only side by side.

## 4. Sizes and files
| Asset | Master size | Shipped size | Format | Notes |
|---|---|---|---|---|
| Item art | 2048×2048 | 1x 1024, 2x 2048 | PNG/WebP, transparent | Centered, ~8% padding |
| Category cover | 2048×2048 | same | PNG/WebP | Shows 2–3 items, no text |
| Backgrounds | 2732×2048 landscape + 2048×2732 portrait | same | WebP | Calm, low contrast, nothing tappable-looking |
| App icon | 1024×1024 | per Play spec | PNG | Play Store hi-res icon 512×512, no transparency |
| Feature graphic | 1024×500 | same | PNG/JPG | Play listing; no phone frames |

Safe zone: keep character within the central 80% so cropping on tablets/phones never cuts ears or tails.

## 5. Accept / reject checklist (30 seconds per image)
- [ ] Same outline thickness and colour logic as anchors
- [ ] Same eye style (size, highlight position)
- [ ] Same level of texture/gradient, same light direction
- [ ] Silhouette is recognisable in solid black at 64 px (a toddler recognises shape first)
- [ ] Unique silhouette vs. other animals in the pack (no two confusable)
- [ ] No text, watermark, extra objects, odd hands/paws, extra legs
- [ ] Whole body visible, centered, front or 3/4
- [ ] Colour-blind safe: item remains identifiable in a deuteranopia simulation; colour-based levels also differ in brightness
- [ ] Friendly face; nothing that could scare a 3-year-old
- [ ] Looks right on phone *and* tablet screenshot

## 6. Preparing art for animation (Rive or tween)
**For tweens (default):** one clean full-body image is enough.
**For Rive:** ask the generator for the character **in parts or in a flat neutral pose**, then separate layers: body, head, each ear, eyes (open), eyelids/closed eyes, mouth (closed/open), tail, legs if they move. Tools: Canva "separate image layers" or Photopea/Photoshop; or hire a Rive animator for the first 3 animals and reuse their rig as the template. **Budget honestly:** rigging is the real cost, not generating pictures. Ticket T-007 tells us whether Rive is worth it before you commit time.
Rule: **no animation work starts on an animal until its static art passes §5.**

## 7. Licensing and disclosure
- Check the tool's terms allow commercial use and keep the receipt/plan name in `docs/art/LOG.md`.
- Google Play requires honest disclosure for AI-generated content in some policy areas; Claude will check the current rule when preparing the store listing (T-020).
- Do not prompt with living artists' names or existing characters.

## 8. Prompts per planned category (starting list; edit freely)
Animals: cow, cat, dog, duck, chicken, goat (+ later buffalo, fish, frog, elephant, rabbit, bird). Home: cup, spoon, chair, lamp, clock, phone, bed, door. For household items use the same "felt-toy" material with a face-less design (no eyes) unless the game later adds characters.

## 9. UI art
Buttons: big rounded pills/circles, ≥ 96 dp, icon-only (play triangle, speaker, home, flag for language), 3 states (idle, pressed, disabled). Language flags are the only "text-like" UI and are shown only in the parent area plus the home screen toggle; use flag icons (🇮🇩 / 🇬🇧 style), never words.
