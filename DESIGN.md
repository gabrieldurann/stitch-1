# Design System Specification: The Private Ledger

## 1. Overview & Creative North Star
**Creative North Star: "The Digital Atelier"**
This design system rejects the frantic, "gamified" aesthetics of modern fintech. Instead, it draws inspiration from high-end editorial layouts and bespoke private banking stationery. The goal is to create an interface that feels like a heavy, cream-colored invitation—substantial, quiet, and authoritative. 

We break the "template" look through **intentional asymmetry** and **breathable white space**. By leveraging a high-contrast typography scale (large, elegant serifs against microscopic, precise sans-serifs), we create a sense of curated importance. Every element must feel like it was placed by a human hand, not a layout engine.

---

## 2. Colors & Surface Philosophy
The palette is rooted in organic, archival tones. We avoid pure blacks and vibrant neon "action" colors in favor of deep "Ink" and "Soil" tones.

### Surface Hierarchy & Nesting
To move beyond a flat grid, we treat the UI as a series of physical layers.
- **The "No-Line" Rule:** 1px solid borders for sectioning are strictly prohibited. Boundaries are defined solely through background color shifts. Use `surface_container_low` (#f6f3ee) for large sections sitting on a `surface` (#fcf9f4) background.
- **Surface Tiers:** Use `surface_container_lowest` (#ffffff) for high-priority cards to create a "paper on wood" effect. Nest these within `surface_container` (#f0ede8) regions to establish a clear hierarchy without visual noise.
- **The "Glass & Gradient" Rule:** For floating navigation or modal overlays, use **Glassmorphism**. Apply `surface_bright` at 80% opacity with a `20px` backdrop-blur. 
- **Signature Textures:** Main CTAs or Hero sections should utilize a subtle linear gradient from `primary` (#05152b) to `primary_container` (#1b2a41) at a 135-degree angle. This provides a "midnight leather" sheen that flat colors cannot replicate.

---

## 3. Typography
The type system is a dialogue between tradition and precision.

*   **Headlines (The Authority):** Using `notoSerif`. This serif choice provides the "Old Money" weight. `display-lg` (3.5rem) should be used for account totals or section headers to command attention.
*   **Data & Labels (The Precision):** Using `manrope`. A geometric sans-serif that ensures financial data remains legible at small scales. 
*   **Visual Hierarchy:** Pair a `headline-sm` title with a `label-md` uppercase sub-header in `secondary` (#77574d) to evoke the feeling of a vintage ledger.

---

## 4. Elevation & Depth
We convey status through **Tonal Layering**, not structural lines.

*   **The Layering Principle:** Depth is achieved by "stacking." A `surface_container_lowest` card sitting on a `surface_container_low` background creates a natural, soft lift.
*   **Ambient Shadows:** If a card requires a "floating" effect (e.g., a modal), use a shadow with a 40px blur, 0% spread, and an opacity of 6% using the `on_surface` color. This mimics natural light falling on fine paper.
*   **The "Ghost Border" Fallback:** If accessibility requires a container boundary, use a "Ghost Border": the `outline_variant` (#c5c6ce) at 15% opacity. Never use 100% opaque borders.
*   **Interactive Radius:** Use the `sm` (0.125rem) or `md` (0.375rem) roundedness for a sharp, tailored look. Avoid the `full` radius unless for small status indicators; "old money" is architectural and structured, not bubbly.

---

## 5. Components

### Buttons
*   **Primary:** Background `primary` (#05152b), text `on_primary` (#ffffff). Shape: `sm` (0.125rem) radius. This represents the "Seal of Authority."
*   **Secondary:** Background `secondary_container` (#fed3c7), text `on_secondary_container` (#795950). Use for "Soft Actions" like adding a note.
*   **Tertiary:** No background. Text `primary` with a 1px underline in `outline_variant` at 40% opacity.

### Input Fields
*   **Style:** Minimalist underline only. The underline uses `outline_variant`. On focus, it transitions to `primary` (#05152b) at 2px thickness. 
*   **Labels:** Always use `label-md` in `on_surface_variant`. 

### Cards & Lists
*   **Rule:** Forbid the use of divider lines. 
*   **Execution:** Separate list items using the `3` (1rem) spacing scale. Use `surface_container_low` backgrounds for every even-numbered row to create a "zebra stripe" that is tonal rather than structural.

### Premium Components
*   **The Portfolio Ribbon:** A horizontal scroll of `surface_container_highest` cards with `headline-md` serif figures.
*   **The Statement Header:** A full-width `tertiary_container` (#152f22) block with `on_tertiary_container` (#7b9887) text to highlight high-net-worth status or growth periods.

---

## 6. Do’s and Don’ts

### Do:
*   **Embrace Asymmetry:** Place labels off-center or use wide margins (Scale `12` or `16`) to create an editorial feel.
*   **Use Tonal Accents:** Use `tertiary` (Forest Green) for positive financial trends and `secondary` (Mocha) for neutral information.
*   **Prioritize Breathing Room:** When in doubt, increase the spacing by one level on the scale.

### Don’t:
*   **Don't use "App Blue":** Avoid standard digital blues. Our `primary` is a deep Navy/Ink, not a screen-bright cobalt.
*   **Don't use drop shadows on everything:** Use them only for elements that "physically" sit above the page (Modals/Popovers).
*   **Don't use iconography as a crutch:** This system relies on typography. Icons should be thin-stroke (1px) and used sparingly.