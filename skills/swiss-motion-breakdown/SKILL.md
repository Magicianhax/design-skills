---
name: Swiss motion breakdown
description: Use when creating snappy 9:16 Swiss or brutalist motion graphics videos, product reveal reels, or HTML/canvas animation sequences using the 11-beat grid, crosshair, and expo-out grammar.
---

# Swiss motion breakdown

Use this grammar to build snappy, technical 9:16 vertical product showcase or visual study reels inspired by Swiss / brutalist motion design.

## Technical spec
- **Canvas:** `1080×1920` (9:16 vertical), `30fps`, ~18.6 seconds total.
- **Palette:** Near-black (`#0A0A0A`), off-white (`#F3F3F0`), and one Swiss red (`#E8291C`) accent (optional cobalt `#1C47FF` only for sharp contrast beats).
- **Typography:** Expanded neo-grotesque for display words + crisp monospace for HUD corners and spec labels.
- **HUD frame:** Corner anchors across every beat — `FIG.XX` (top-left), subject label (top-right), source/URL (bottom-left), running timestamp `00.00` (bottom-right).
- **Motion math:** Expo-out easing (`1 - 2^-10t`) for fast start and hard settle. Snap every event time to exact frame boundaries (`Math.ceil(t * fps) / fps`). Pair cuts and pops with tight audio clicks/thumps.

## 11-beat sequence
1. **0.0s — Subject pop-in:** Centered subject scales gently (`0.86 → 1.0`) onto the clean off-white ground.
2. **1.3s — Structural grid:** Red guide lines draw in along thirds (`x=360/720`, `y=640/1280`), followed by a thin red technical circle, diagonals, and corner crosshairs.
3. **2.1–2.6s — Identity reveal:** Masked display name rises smoothly upward, a red spec badge wipes open beneath it, and monospace spec lines stagger in.
4. **3.1–4.3s — Macro push-in:** Deep zoom (`~4.2×–4.6×`) onto one focal detail, ending with a brief crisp flash frame (`~0.1s`). (Ensure high-res source imagery so deep zooms stay sharp.)
5. **5.3s — Red grid takeover:** Snappy cut to red structural framing.
6. **5.7s — Detail callout crops:** Four cropped detail boxes slide in sequentially with concise real labels.
7. **7.1s — Curved path slide:** A curve draws across the frame and the crops glide along it.
8. **9.1s — Letter-by-letter pop:** Key display word snaps in one glyph at a time.
9. **10.7s — Headline flip:** Secondary phrase or tagline reveals cleanly.
10. **12.4s — Mosaic morph:** Stepped pixel-dissolve / mosaic cuts transition back into the final composition.
11. **15.3–18.6s — Title with image box:** Bold final display word where one letter is replaced by a live image/data crop box, accented with a crosshair and clean subtitle underneath.

## Quality checks
- Ensure source screenshots/photos are high enough resolution that the `4×+` macro beat doesn't turn soft.
- Keep edge headers well inside safe margins so corner HUD labels never clip.
- Size the final title word generously so it dominates the closing frame.
