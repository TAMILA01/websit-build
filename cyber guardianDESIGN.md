# Design System Specification: Digital Guardian (Dark Mode)

## 1. Overview & Creative North Star
This design system is anchored by the **"Digital Guardian"** creative north star. It moves beyond the clinical sterility of traditional security dashboards to create a "Tactical Editorial" experience. It is designed to feel like a high-end, secure vault—sophisticated, impenetrable, yet effortlessly fluid.

To break the "standard template" look, this system rejects rigid, boxed-in grids in favor of **intentional asymmetry** and **tonal depth**. We use expansive whitespace (breathing room) and overlapping typographic elements to create a sense of professional authority. The interface doesn't just display data; it curates it within a sleek, cinematic environment.

---

## 2. Colors: Tonal Architecture
The palette is built on deep slates and blacks, using the primary brand blue (`#0D47A1`) as a core structural anchor rather than a loud highlight.

### The "No-Line" Rule
**Explicit Instruction:** 1px solid borders are strictly prohibited for sectioning or containment. Boundaries must be defined solely through:
1.  **Background Shifts:** Transitioning from `surface` to `surface-container-low`.
2.  **Tonal Transitions:** Using depth to imply the start and end of a functional area.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers, similar to stacked sheets of obsidian or frosted glass.
*   **Base:** `surface` (`#0b1326`) / `surface-dim`.
*   **Layout Sections:** Use `surface-container-low` (`#131b2e`) to define major regions.
*   **Active Elements:** Use `surface-container-high` (`#222a3d`) or `highest` (`#2d3449`) to pull critical content toward the user.

### Glass & Gradient (The Polish)
To provide visual "soul," use subtle gradients. 
*   **Hero CTAs:** Transition from `primary` (`#b0c6ff`) to `primary-container` (`#0d47a1`) at a 135° angle.
*   **Glassmorphism:** For floating modals or navigation rails, use `surface-bright` (`#31394d`) at 60% opacity with a `24px` backdrop-blur. This allows the deep slate background to bleed through, creating an integrated, premium feel.

---

## 3. Typography: The Editorial Voice
We utilize **Manrope** for its technical precision and modern geometric forms. The hierarchy is designed to feel like a high-end security report.

*   **Display (lg/md/sm):** Used for "Impact Moments." Keep tracking tight (-2%) to feel authoritative.
*   **Headlines (lg/md/sm):** High-contrast `on-surface` (`#dae2fd`). These are the primary anchors for the eye.
*   **Body (lg/md/sm):** Use `on-surface-variant` (`#c3c6d4`) for secondary text to create a natural hierarchy and reduce eye strain in dark mode.
*   **Labels (md/sm):** Always uppercase with +5% letter spacing. Use `tertiary` (`#00daf3`) for technical labels to evoke a "high-tech" readout aesthetic.

---

## 4. Elevation & Depth: Tonal Layering
Traditional drop shadows are too "web 2.0" for this system. Hierarchy is achieved through **The Layering Principle**.

*   **Natural Lift:** Instead of a shadow, place a `surface-container-lowest` (`#060e20`) card onto a `surface-container-low` background. The slight darkening creates a "recessed" or "inset" feel that implies security.
*   **Ambient Shadows:** If an element must float (e.g., a critical alert), use a shadow color tinted with the `primary` hue: `rgba(13, 71, 161, 0.08)` with a 40px blur.
*   **The Ghost Border:** If accessibility requires a stroke, use `outline-variant` (`#434652`) at **15% opacity**. This creates a suggestion of a boundary without cluttering the visual field.

---

## 5. Components

### Buttons
*   **Primary:** High-gloss. Gradient from `primary` to `primary-container`. `0.375rem` (md) radius.
*   **Secondary:** Ghost-style. No background. `outline` color text with a `tertiary` (cyan) hover glow.
*   **Tertiary:** `on-tertiary-container` text on a transparent base; used for low-priority utility actions.

### Cards & Lists
*   **Rule:** Zero divider lines. 
*   **Separation:** Use `1.5rem` to `2rem` of vertical whitespace or a subtle background shift to `surface-container-highest` on hover. 
*   **Interactive State:** On hover, a card should shift from `surface-container` to `surface-bright` with a `2px` left-accent of `tertiary` cyan.

### Input Fields
*   **Style:** Minimalist. `surface-container-lowest` background with a subtle `outline-variant` bottom-only stroke. 
*   **Focus:** The bottom stroke expands to `primary` blue with a soft `tertiary` outer glow.

### Signature Component: The "Security Pulse"
*   A custom status chip using `tertiary_container` (`#00545e`) with a breathing (opacity pulse) `tertiary` dot. It conveys the "Guardian" aspect—always watching, always active.

---

## 6. Do’s and Don’ts

### Do
*   **Use Asymmetry:** Place a `Display-lg` headline off-center to create an editorial, bespoke layout.
*   **Embrace Cyan:** Use the `tertiary` (`#00daf3`) color sparingly for data points, "active" states, and micro-interactions to signify high-tech precision.
*   **Layer with Intent:** Ensure that the most interactive elements are always on the "highest" surface tier.

### Don't
*   **No Pure Black:** Avoid `#000000`. Use the specified `surface` tones to maintain depth and prevent "smearing" on OLED screens.
*   **No High-Opacity Borders:** Avoid 100% opaque lines. They break the fluid, "Digital Guardian" aesthetic.
*   **No Standard Grids:** Avoid perfectly symmetrical 3-column card layouts. Vary the widths (e.g., a 2/3 - 1/3 split) to maintain the editorial feel.