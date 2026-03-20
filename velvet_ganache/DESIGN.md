# Design System Strategy: The Confectioner’s Atelier

## 1. Overview & Creative North Star: "The Digital Curator"
This design system rejects the clinical, "boxed-in" nature of traditional admin dashboards. Instead, it adopts the persona of **The Digital Curator**—an editorial-first approach that treats inventory management like a high-end chocolate gallery.

The "ChocoRose" experience is defined by **intentional asymmetry** and **tonal depth**. We move away from the rigid, 1px-bordered grid and toward a layout that feels like a series of layered, premium cardstocks. By utilizing the contrast between the organic warmth of `notoSerif` and the precision of `manrope`, we create a space that is professional enough for logistics but sweet enough for a luxury chocolatier.

---

## 2. Colors & Surface Philosophy
The palette is a sophisticated dialogue between the "blush" of rose-infused chocolate and the "luster" of silver foil packaging.

### The "No-Line" Rule
**Borders are forbidden for structural sectioning.** Boundaries must be defined solely through background color shifts. To separate a sidebar from a main content area, place a `surface-container-low` section against a `surface` background. This creates a soft, architectural transition rather than a hard, technical break.

### Surface Hierarchy & Nesting
Treat the UI as a physical stack of luxury materials:
*   **Base Layer:** `surface` (#f9f9fb) – The canvas.
*   **Secondary Content Areas:** `surface-container-low` (#f3f3f5) – Use for side navigation or background grouping.
*   **Primary Action Cards:** `surface-container-lowest` (#ffffff) – Use this to make data "pop" off the page.
*   **Floating Elements:** Use `surface-bright` (#f9f9fb) with a backdrop blur to simulate frosted glass.

### The "Glass & Silver" Rule
To achieve the "metallic silver" requirement, do not use flat greys. Instead:
*   Use `secondary-fixed-dim` (#c7c6c6) for icons and subtle accents.
*   Apply a **Glassmorphism** effect to floating headers or modals: `surface_container_lowest` at 80% opacity with a `20px` backdrop-blur. This mimics the silver-leaf or translucent vellum used in high-end chocolate packaging.

---

## 3. Typography: Editorial Authority
We use a high-contrast type scale to guide the eye and establish brand prestige.

*   **The Signature (Display & Headlines):** `notoSerif` is our "Artisan" voice. Use `display-md` or `headline-lg` for dashboard summaries (e.g., "Total Revenue") to give the data a prestigious, editorial feel.
*   **The Precision (Body & Labels):** `manrope` is our "Logistics" voice. It provides clean, geometric readability for SKU numbers, inventory counts, and data tables.
*   **Tonal Hierarchy:** Headlines should use `on_surface` (#1a1c1d), while secondary labels use `on_surface_variant` (#5a4044) to introduce a warm, cocoa-tinted depth to the text.

---

## 4. Elevation & Depth: Tonal Layering
Traditional drop shadows are too "tech." We achieve depth through **Layering Principles**:

*   **Ambient Shadows:** If an element must float (like a "Create New Order" modal), use an ultra-diffused shadow: `box-shadow: 0 12px 40px rgba(171, 44, 93, 0.06);`. This tints the shadow with our `surface_tint` (#ab2c5d), making the shadow feel like a natural reflection of the pink palette.
*   **The Ghost Border:** For input fields or interactive elements where a boundary is functional, use `outline-variant` (#e3bdc3) at **20% opacity**. It should be felt, not seen.
*   **Interactive Lift:** On hover, a card should not move; instead, transition its background from `surface-container-lowest` to `surface-container-high`. This "tonal swell" is more sophisticated than a physical "bounce."

---

## 5. Components

### Buttons: The "Satin" Finish
*   **Primary:** Background `primary` (#a22556) with `on_primary` (#ffffff) text. Use a subtle linear gradient from `primary` to `primary_container` (#c33f6f) to give it a satin-like sheen.
*   **Secondary (The Silver Button):** Background `secondary-fixed` (#e3e2e2) with `on_secondary_fixed` (#1a1c1c). This provides the metallic counterpoint to the pink-heavy UI.
*   **Rounding:** Use `xl` (0.75rem) for buttons to maintain a soft, approachable feel.

### Input Fields: The "Vellum" Input
*   **State:** No 1px border. Use `surface-container-highest` (#e2e2e4) as a solid background fill.
*   **Focus:** Transition the background to `surface-container-lowest` (#ffffff) and add a `1px` "Ghost Border" using `surface_tint` at 30% opacity.

### Cards & Lists: The "Gallery" Layout
*   **Forbid Dividers:** Do not use lines between list items. Use `spacing-4` (1.4rem) of vertical white space to separate items.
*   **Product Cards:** Use `surface-container-lowest` with a `0.5rem` (`lg`) corner radius. The image of the chocolate should bleed to the edges of the card at the top.

### Specialized Component: The "Flavor Chip"
*   **Usage:** For categorizing chocolate types (e.g., Dark, Milk, Truffle).
*   **Style:** Use `tertiary-fixed` (#ffd9e4) background with `on_tertiary_fixed` (#330f1f) text. This creates a "sweet" secondary accent that differentiates product attributes from UI actions.

---

## 6. Do’s and Don’ts

### Do:
*   **Do** use `notoSerif` for numbers in large data visualizations; it makes the revenue look like a luxury price tag.
*   **Do** use asymmetrical margins. For example, a wider left margin on a header creates an "editorial" feel.
*   **Do** use `primary-fixed` (#ffd9e1) for subtle background highlights behind text to create a "highlighter" effect on important metrics.

### Don’t:
*   **Don’t** use pure black (#000000). Use `on_surface` (#1a1c1d) to keep the look soft and premium.
*   **Don’t** use standard 1px grey dividers. If you must separate content, use a background color shift or a wide `8` (2.75rem) spacing gap.
*   **Don’t** use high-saturation "Error Red." Use the refined `error` token (#ba1a1a) which leans toward a "raspberry" tone, keeping it within the brand's culinary palette.