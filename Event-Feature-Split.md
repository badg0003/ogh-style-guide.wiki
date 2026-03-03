# Component: Event Feature Split (OGH-CMP-EventFeatureSplit)

A two-column **featured event** block used to promote a single upcoming event (or announcement) with supporting image.

---

## When to use
- Highlight **one** upcoming event on Home or a landing page.
- Promote time-sensitive announcements (guest speaker, conference, special meeting).

**Avoid** using this component repeatedly on the same page. Use it as a single feature.

---

## Anatomy
1. **Container** (constrained to site grid)
2. **Content column** (left by default)
   - Title (H2-style)
   - Description (Paragraph 1)
   - Optional meta line (Small/Meta)
   - Optional CTA button (Secondary or Text+Icon)
3. **Image column** (right by default)
   - One image (speaker photo / event image)
   - Crop-safe; must work with object-fit cover

---

## Layout specs

### Desktop
- **Columns:** 50/50 split
- **Max width:** match site grid (recommend 1200px max; keep aligned with other constrained sections)
- **Column gap:** 48–64px
- **Vertical padding (section):** 64px top / 64px bottom
- **Alignment:** content vertically centered relative to image

### Mobile
- **Stack:** content first, image second
- **Section padding:** 48px top / 48px bottom
- **Gap (stacked):** 24px between content and image
- **Text align:** left

---

## Typography

### Title (Event title)
- **Font:** Libre Franklin
- **Size:** 32px (desktop), 26px (mobile)
- **Weight:** 600
- **Line height:** 1.2–1.3
- **Color:** `#39301C`

### Description
- **Size:** 18px (desktop), 16px (mobile)
- **Weight:** 400
- **Line height:** 1.6–1.7
- **Color:** `#505050`
- **Max text width:** ~520–600px (avoid very long measure)

### Optional meta line (date/time/location)
- **Size:** 14px
- **Weight:** 600
- **Letter spacing:** 0.02–0.04em (optional)
- **Color:** `#716039`

---

## Color + background

### Section background (choose one)
- **Default:** `#FFFFFF`
- **Alt (warm):** `#F6F2EA` (Gold-10)

### Accents
- Links / CTA emphasis: `#AA9055`
- Avoid introducing non-palette beige tones.

---

## Image specs

### Desktop image box
- **Preferred aspect:** 4:3 or 1:1 (choose one and stick to it site-wide)
- **Display behavior:** *cover* crop (centered)
- **Minimum displayed size:** 520px wide × 320px tall (approx; depends on grid)

### Quality rules
- If source images are low-res (common with video stills), **do not upscale to huge sizes**.
- Prefer:
  - Slight crop-in rather than stretching
  - Optional subtle overlay tint using brand tones (very light) if needed to unify

### Borders / radius (optional)
- **Border radius:** 8px (if used, use consistently with cards)
- **No heavy shadow**

---

## CTA rules (optional)

Choose **one**:
- **Secondary (Outline)** for a clear action (e.g., “Learn more”)
- **Text + Icon** for a lighter action (e.g., “View details ›”)

**Do not** use Primary (Filled) unless it is the single dominant CTA on the page.

---

## Content rules
- Title should be short (ideally 3–7 words).
- Description should be 1–2 sentences (max ~160 characters is a good target).
- If date/time is important, include a meta line.

---

## Accessibility
- Ensure text contrast meets WCAG (especially if using Gold-10 background).
- Image must have meaningful alt text (e.g., “David Booth and spouse” or “Guest speaker for March missionary report”).
- If the whole component is clickable, ensure focus states are visible and tap targets meet 44px height minimum.

---

## Wix implementation notes (practical)
- Build as a **strip/section** with a **2-column layout**.
- Constrain with your site grid (do not full-bleed unless intentional).
- Set section padding (top/bottom) explicitly to 64px desktop / 48px mobile.
- For images: use **crop/fit** settings to simulate *object-fit: cover*.
- Keep the image in its own container box to preserve consistent aspect ratio across events.

---

## Variations (allowed)
- Swap image to left / text to right (keep typography identical).
- Background alternate `#F6F2EA` for contrast against adjacent white sections.

---

## Naming
**Component name:** Event Feature Split  
**Short code:** OGH-CMP-EventFeatureSplit
