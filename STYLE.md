# Visual Style & Animation DNA (`STYLE.md`)

## 1. Overall Art Style & Medium
- **Visual Medium:** 2.5D Hybrid Motion Comic. Combines clean, cel-shaded 2D vector characters in the foreground with semi-painterly, atmospheric, richly textured 2D illustrated backgrounds (occasionally utilizing depth-of-field blur to separate planes).
- **Line Work Details:**
  - **Characters:** Consistent, medium-thick clean ink outlines (~2–4 px equivalent at 1080p). Pure black (`#000000`) to very dark tinted charcoal (`#121216`). Minimal taper; uniform, crisp vector-like edges. Internal detail lines (hair strands, fabric folds, facial creases) are slightly thinner (~1–2 px).
  - **Environments:** Softly lined or completely lineless in exterior establishing shots and deep background layers. Foreground props (beds, kitchen counters, decorative pots) use slightly heavier, slightly rougher dark brown/slate outlines (`#1A1512` to `#0E1117`).
- **Surface Texture:**
  - **Characters:** Flat, clean color fills with smooth, soft-edged airbrushed gradient shading inside cel-shaded forms. Zero halftone dots or watercolor bleed.
  - **Environments:** Matte painterly shading with subtle ambient fog/haze, light grunge/weathering on exterior masonry and walls, and crisp repeating geometric/floral patterns on interior wallpapers and textiles.

---

## 2. Color Palette & Grading
- **Dominant Background / Night Shadows:**
  - Deep Midnight Slate: `#0A0F1A`
  - Dark Steel Blue: `#142238`
  - Muted Alleyway Shadow: `#1C2630`
  - Deep Interior Charcoal: `#0D0E12`
- **Mid-Tones & Environment Walls / Surfaces:**
  - Overcast Sky / Concrete: `#3B4D61`
  - Aged Stucco / Wood Cabinets: `#4A3F35`
  - Interior Wallpaper Teal/Slate: `#2C3E4A`
  - Paved Road Mid-tone: `#283342`
- **Accent / Light Sources:**
  - Warm Amber Streetlight / Interior Lamp: `#E89A3C`
  - Neon Cyan / Cool Streetlight: `#3CE0E8`
  - Bright Window Daylight / Moon Core: `#EBF4FF`
  - Horror Red/Crimson Flare (title/accent): `#8B1A1A`
  - Soft Kitchen Sunlight Bounce: `#FFE2B8`
- **Skin Tones & Clothing Saturation:**
  - **Skin Tones:** Natural, warm South Asian mid-tones ranging from `#C68E68` (lit) to `#8A5B40` (night/shadow), desaturated slightly under cool night grading (`#6B504A`).
  - **Clothing Saturation:** Low-to-moderate saturation. Earthy, muted greens (`#6D8C69`), slate blues (`#4A6B82`), dark charcoal sarees (`#2A2E35`), and off-whites (`#C5C9CC`).

---

## 3. Lighting & Shadow System
- **Shadow Type:** Hybrid cel-shaded and soft gradient shadows. Characters use hard-edged shadow blocks for major forms (chin, hair under-layer) blended with subtle soft airbrushed gradients along cheeks and shoulders. Environments use soft directional gradients and ambient occlusion in corners.
- **Rim Lighting:**
  - **Night Exteriors:** Thin (1–3 px), crisp cool blue/cyan rim light (`#6AA8D4`) or warm amber rim light (`#F0A854`) tracing the edges of hair, shoulders, and jawline depending on the nearest light source.
  - **Warm Interiors:** Soft peach/gold rim light (`#FFD5A1`) along the side facing windows or open doorways.
- **Ambient Mood, Vignette, & Fog:**
  - **Mood:** High-contrast chiaroscuro for horror beats; muted cool slate for night scenes; dusty, golden-hour warmth for daytime interiors.
  - **Vignette:** Moderate-to-heavy dark radial vignette on night exteriors and tense close-ups.
  - **Fog / Haze:** Layered semi-transparent volumetric mist (`#2A3F59` at 15–35% opacity) drifting slowly across streets and lower backgrounds.
  - **Light Cones:** Soft Gaussian bloom halos around streetlights, headlights, and moon flares; subtle volumetric light rays fanning outward from bright backlights.

---

## 4. Character Design Spec
- **Proportions:** Semi-realistic adult proportions (approx. 7–7.5 heads tall). Clean, grounded silhouettes with realistic shoulder-to-hip ratios.
- **Facial Features:**
  - Expressive, semi-stylized almond-shaped eyes with thick dark upper lash lines, clean white sclera, and small dark irises (supernatural/possessed states use solid pale icy-white `#C8F0FF` eyes with tiny pinhole pupils).
  - Defined, slightly thick dark eyebrows capable of high emotional tilt.
  - Simple, economical line work for noses (bridge shadow + nostril ticks) and lips (clean contour lines with subtle muted shading).
- **Hair & Clothing:**
  - Hair is drawn in grouped, flowing chunks/ribbons with dark base fills (`#14151A`) and minimal, stylized glossy highlight streaks (`#2C323D` or rim-tinted).
  - Clothing relies on authentic everyday silhouettes (kurtas with subtle tonal embroidery, denim jeans, dark cotton sarees, hoodies/jackets) with minimal, purposeful fold lines.


---

## 5. Depth, Backgrounds & Camera Composition
- **Layering:** Separate foreground characters, midground street props (shutters, scooters, streetlights), and blurred background city/sky planes for 2.5D parallax.
- **Depth of Field:** Apply moderate-to-heavy Gaussian blur to background layers during close-ups and over-the-shoulder phone shots.
- **Camera Language:** Slow push-ins/Ken Burns zooms on establishing shots, low-angle framing for tension, subtle handheld shake ramping up during the chase, hard cuts into the empty *gali*.

## 6. Nano Banana 3 Prompt Suffix (Characters Only)
`2D motion comic illustration, clean uniform dark ink outlines (#121216, 2-4px), flat cel-shaded colors with subtle soft gradient shading, semi-realistic South Asian proportions (7-7.5 heads), muted night-ready clothing saturation, cool blue-slate night rim light (#6AA8D4), zero halftone dots, true transparent PNG background, no checkerboard.`
