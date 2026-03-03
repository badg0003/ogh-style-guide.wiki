**Component name:** Blog Post Card  
**Short code:** OGH-CMP-BlogCard  
**Last updated:** 2026-03-03

A reusable card for listing blog posts (sermon articles) in a **3‑column grid**.

---

## Goals

- Calm, editorial tone (not “YouTube thumbnail” vibe)
- Consistent image framing regardless of source quality
- Clear hierarchy: **Title → Meta → Excerpt → CTA**
- Works in a 3‑up grid on desktop; collapses cleanly on mobile

---

## Anatomy

1. **Card container**
2. **Image** (featured image)
3. **Meta line** (date · speaker optional)
4. **Title**
5. **Excerpt** (optional but recommended)
6. **CTA** (Text + Icon)

---

## Grid layout

### Desktop (3‑up)

- **Columns:** 3
- **Gap:** 32px (min) / 48px (ideal)
- **Card min width:** 320px
- **Card max width:** 420px (avoid overly wide cards)
- **Section padding:** 100px top / 100px bottom (per site standard)

### Tablet

- **Columns:** 2
- **Gap:** 24–32px

### Mobile

- **Columns:** 1
- **Gap:** 20–24px
- **Section padding:** 60–72px top / 60–72px bottom

---

## Card container

- **Background:** `#FFFFFF`
- **Border:** `1px solid #E6DAC7` (Gold‑30)
- **Border radius:** 8px
- **Shadow:** subtle only (optional)
  - Aim for ~5–8% opacity, low blur
- **Overflow:** hidden (so the image radius is clean)

### Internal padding

- **Desktop:** 24px left/right, 20px top/bottom (content area)
- **Mobile:** 20px all around

> Note: Image sits above content with no padding (full width).

---

## Image rules

### Frame

- **Aspect ratio:** **16:9** (required)
- **Behavior:** cover crop (centered)
- **Corner treatment:** inherit card radius (top corners)

### Display size (typical)

- In a 3‑up grid, 16:9 lands roughly **180–220px** tall depending on card width.

### Quality normalization (important)

Because many images are low‑res video stills:

- Prefer a consistent crop rather than scaling images taller
- If an image looks harsh/noisy, apply a very light **warm tint overlay** (optional):
  - Overlay color: `#39301C` at 8–12% opacity **or** `#716039` at 8–12%
- Avoid sharpening or high-contrast edits.

---

## Typography

All type uses **Libre Franklin**.

### Meta line (date / speaker)

- **Size:** 14px
- **Weight:** 600
- **Color:** `#716039`
- **Letter spacing:** 0.02em (optional)

**Spacing:** 14–16px below image

Example:

`Feb 22, 2026 · Eugene Higgins`

### Title

- **Size:** 20px (desktop), 18–20px (mobile)
- **Weight:** 600
- **Line height:** 1.3
- **Color:** `#39301C`
- **Max lines:** 2 (avoid tall cards)

**Spacing:** 10–12px below meta

### Excerpt

- **Size:** 16px
- **Weight:** 400
- **Line height:** 1.6
- **Color:** `#505050`
- **Max lines:** 3

**Spacing:** 14–16px below title

---

## CTA

Use the **Text + Icon** style (no filled buttons in grids).

- **Text:** `Read more` (or `View message`)
- **Color:** `#AA9055`
- **Weight:** 600
- **Icon:** `›`
- **Spacing:** 6–8px

**Placement:** bottom of card content area.

**Hover:** slightly darker gold + optional subtle underline.

---

## Hover / interaction

Keep hover effects restrained.

- **Card hover:** slight shadow increase (optional)
- **No scaling**
- **No image zoom** (avoid “promo” feel)

Focus state (keyboard):
- Visible outline or border emphasis.

---

## Content rules

- **Title:** 3–10 words ideal
- **Excerpt:** 120–160 characters ideal
- Avoid long paragraphs in cards
- If speaker is unknown or not relevant, omit speaker from meta line

---

## Accessibility

- Ensure text contrast meets WCAG
- Ensure the clickable target is clear
- If the whole card is clickable:
  - Maintain a visible focus indicator
  - Ensure minimum tap target height of 44px for interactive elements

---

## Wix implementation notes

- Use a **repeater** or **blog list** layout with custom styling.
- Enforce a consistent image crop:
  - Use a fixed image container with cropping (“Fill” / “Crop”)
  - Maintain 16:9 by setting image box dimensions consistently.
- Keep cards constrained to the grid (avoid full-bleed).

---

## Variations (allowed)

- **No excerpt** (meta + title + CTA only) for denser listings
- **Gold‑10 section background** (`#F6F2EA`) with **white cards** for contrast

---

## Naming

**Component name:** Blog Post Card  
**Short code:** OGH-CMP-BlogCard
