# Design System Document: The Precision Tech Identity

## 1. Overview & Creative North Star: "The Digital Guardian"
This design system is built to move beyond the generic "IT Repair Shop" aesthetic, elevating Tamilanda Computers into a world-class technology partner. The **Creative North Star** is **"The Digital Guardian"**—a concept that balances high-security precision with approachable expertise.

We break the "template" look by avoiding rigid boxes and heavy borders. Instead, we use **intentional asymmetry**, where high-quality hardware imagery overlaps container boundaries, and **editorial typography scales** that prioritize white space over density. The result is a layout that feels curated, not automated; a digital experience that mirrors the meticulous care of a master technician.

---

## 2. Colors: Tonal Architecture
Our palette uses deep blues to establish authority and electric cyans to signal modern innovation. However, the sophistication lies in how these colors are layered. This design system operates in `dark` mode, emphasizing the "Digital Guardian" theme with deep, rich tones.

### The "No-Line" Rule
**Explicit Instruction:** Designers are prohibited from using 1px solid borders to section content. Boundaries must be defined solely through:
- **Background Color Shifts:** Placing a `surface-container-low` section against a `surface` background.
- **Tonal Transitions:** Using subtle shifts between neutral tokens to guide the eye.

### Surface Hierarchy & Nesting
Treat the UI as physical layers of frosted glass and fine paper.
- **Base Layer:** `surface` (#f7f9fb)
- **Primary Content Blocks:** `surface-container-low` (#f2f4f6)
- **Interactive Cards:** `surface-container-lowest` (#ffffff) for maximum "pop."
- **Nesting:** An inner module (like a technical spec sheet) should use a tier slightly higher or lower than its parent to define importance without structural lines.

### The "Glass & Gradient" Rule
To escape the "flat" look, use **Glassmorphism** for floating navigation and modal overlays. Apply `surface-variant` at 60% opacity with a `20px` backdrop-blur.
- **Signature Textures:** For Hero CTAs, use a linear gradient: `primary` (#0D47A1) to `primary-container` (#0d47a1). This adds a "lithium-ion" glow that feels high-tech and premium.

---

## 3. Typography: The Editorial Edge
We pair **Manrope** (Display/Headlines) with **Inter** (Title/Body) to create a "Tech-Editorial" feel. Manrope provides a modern, geometric authority, while Inter ensures clinical readability for complex technical specs.

- **Display-LG (Manrope, 3.5rem):** Reserved for hero value propositions. Use `-0.02em` letter spacing for a tighter, premium look.
- **Headline-MD (Manrope, 1.75rem):** Used for service categories (e.g., "CCTV Solutions").
- **Title-MD (Inter, 1.125rem):** Bold weight. Used for product names and feature headers.
- **Body-LG (Inter, 1rem):** Default for service descriptions. Use a line height of `1.6` to ensure the "approachable" personality shines through.

**Hierarchy Note:** Always lead with high-contrast scale. A massive `Display-LG` headline next to a light `Body-LG` description creates the intentional asymmetry required for this system.

---

## 4. Elevation & Depth: Tonal Layering
Traditional drop shadows are too "web 2.0" for this brand. We achieve depth through atmospheric light.

- **The Layering Principle:** Stack `surface-container-lowest` (#ffffff) elements on top of `surface-container` (#eceef0) to create a natural lift.
- **Ambient Shadows:** For "floating" components (e.g., a CCTV live-view hover), use a shadow with a blur of `40px`, an offset of `Y: 12`, and 6% opacity using the `on-surface` color (#191c1e). It should feel like a soft glow, not a shadow.
- **The "Ghost Border" Fallback:** If a divider is mandatory for accessibility, use the `outline-variant` token at **15% opacity**. High-contrast borders are strictly forbidden.
- **Glassmorphism:** Use semi-transparent `secondary-fixed-dim` (#49d7f4) with a backdrop blur for status chips to make them feel integrated into the hardware imagery.

---

## 5. Components: Precision Elements

### Buttons
- **Primary:** `primary` (#0D47A1) background with `on-primary` (#ffffff) text. Radius: `md` (0.375rem). Apply a subtle 2px inner-shadow (white at 10%) on the top edge to give it a "machined" feel.
- **Secondary:** `secondary-container` (#54e0fd) with `on-secondary-container` (#006170). Use this for "Request a Quote" actions.

### Cards & Service Modules
- **Forbid Divider Lines:** Separate hardware specs using `0.75rem` of vertical white space or a shift to `surface-container-high`.
- **Imagery:** Cards should feature high-resolution, "macro" shots of technology (e.g., a close-up of a camera lens or a clean motherboard). The image should bleed to the edge of the card.

### Technical Input Fields
- **State:** `surface-container-lowest` background with a `Ghost Border` (outline-variant @ 20%).
- **Focus State:** Transition the border to `secondary` (#006879) and add a `2px` outer glow using `secondary-fixed` at 30% opacity.

### CCTV Status Chips
- Use `secondary-container` for "Active" and `error_container` for "System Alert." These should be pill-shaped (`full` roundedness) and use `label-md` typography.

---

## 6. Do's and Don'ts

### Do:
*   **Do** overlap elements. Let a high-quality CCTV camera PNG "break" out of its container and overlap a headline.
*   **Do** use extreme white space. Let the technology breathe.
*   **Do** use "surface-on-surface" layering to define sections rather than lines.
*   **Do** use localized imagery. Show Tamilanda’s expert team in clean, professional environments.

### Don't:
*   **Don't** use 100% black. Use `on-surface` (#191c1e) for all "black" text to maintain a premium, soft-touch feel.
*   **Don't** use standard "Blue/Yellow" tech tropes. Stick to the sophisticated Deep Blue/Electric Cyan spectrum.
*   **Don't** use harsh shadows. If the shadow is clearly visible, it’s too dark.
*   **Don't** use generic stock photos. If the tech looks dated (e.g., an old monitor), it violates the "World-Class" personality.

### Accessibility Note:
While we use tonal layering, ensure that text contrast against backgrounds always meets WCAG AA standards. Use `on-surface-variant` (#434652) only for secondary labels, never for primary body copy.