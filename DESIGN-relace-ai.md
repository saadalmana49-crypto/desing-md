---
name: Relace
url: https://relace.ai
colors:
  primary: '#fcaa2d'
  primary-hover: '#e69a2a' # (inferred from screenshot)
  primary-active: '#cc8824' # (inferred from screenshot)
  background: '#fffef2'
  background-dark: '#191918'
  text-primary: '#000000'
  text-secondary: '#191918'
  text-muted: '#bab9b0'
  text-on-primary: '#ffffff' # (inferred from screenshot)
  surface: '#d1d0c6'
  surface-light: '#f3f2e7'
  border: '#bab9b0'
  border-dark: '#bab9b0' # (inferred from screenshot)
  link-hover: '#000000' # (from pseudoStates, resolves to text-primary)
  link-decoration-hover: '#000000' # (from pseudoStates, resolves to text-primary)
typography:
  display:
    family: 'Parabole Trial Regular Text'
    size: 64px
    weight: 400
    line-height: 1.2
  heading-1:
    family: 'Parabole Trial Regular Text'
    size: 40px
    weight: 400
    line-height: 1.2
  heading-2:
    family: 'Parabole Trial Regular Text'
    size: 36px
    weight: 400
    line-height: 1.2
  heading-3:
    family: 'Parabole Trial Regular Text'
    size: 20px
    weight: 400
    line-height: 1.2
  body:
    family: 'sans-serif' # Fallback: Karla, Inter
    size: 16px
    weight: 400
    line-height: 1.5
  caption:
    family: 'sans-serif' # Fallback: Karla, Inter
    size: 12px
    weight: 400
    line-height: 1.5
  caption-sm:
    family: 'sans-serif' # Fallback: Karla, Inter
    size: 10px
    weight: 400
    line-height: 1.5
  code:
    family: 'Decima Mono Pro Regular'
    size: 12px
    weight: 400
    line-height: 1.1em
    letter-spacing: 0.03em
spacing:
  base: 4px
  scale: [0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 96]
radius:
  sm: 2px
  md: 50px
  full: 800px
motion:
  duration-base: '0.4s'
  easing-standard: 'cubic-bezier(0.44, 0, 0.56, 1)'
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.text-on-primary}'
    radius: '{radius.md}'
    padding: '12px 24px'
  button-secondary:
    bg: '{colors.background}'
    text: '{colors.text-secondary}'
    radius: '{radius.md}'
    padding: '12px 24px'
    border: '1px solid {colors.border}'
  card:
    bg: '{colors.surface}'
    radius: '{radius.sm}'
    padding: '24px'
  input:
    bg: '{colors.background}'
    text: '{colors.text-secondary}'
    border: '1px solid {colors.border}'
    radius: '{radius.sm}'
    padding: '10px 12px'
---

# Design System Inspired by Relace

## 1. Visual Theme & Atmosphere
Relace presents a warm, sophisticated digital experience, primarily defined by its inviting off-white background (`#fffef2`) contrasted with a vibrant orange accent (`#fcaa2d`). The typography blends a distinctive serif font, "Parabole Trial Regular Text," for impactful headlines (e.g., 64px display text) with a clean sans-serif for body content, creating a balance of classic elegance and modern clarity. Subtle background imagery featuring natural landscapes with abstract geometric overlays adds depth without distracting, reinforcing a technical yet approachable brand identity.

The site utilizes generous whitespace and a structured layout to emphasize key information and interactive elements, such as the prominent primary button in `#fcaa2d`. Interactive elements are designed for clear feedback, with detected Lottie animations contributing to a dynamic, engaging user experience without heavy page transitions. The overall atmosphere is one of calm confidence, supporting a brand focused on advanced AI for coding agents.

**Key Characteristics**
- Warm off-white background: `#fffef2`
- Energetic orange accent: `#fcaa2d`
- Serif display typography: `Parabole Trial Regular Text`
- Ample whitespace and structured layouts.
- Subtle background textures and Lottie animations.
- Clear, high-contrast text: `#000000` and `#191918`.
- Minimalist card design with `2px` border radius.

## 2. Color Palette & Roles
Relace employs a focused color palette that balances warmth with professionalism, using a bright accent to draw attention to key actions.

-   **Primary**
    -   `primary`: `#fcaa2d` — The core brand accent, used for primary calls-to-action, highlights, and interactive elements.
    -   `primary-hover`: `#e69a2a` — A slightly darker shade of orange for hover states on primary interactive elements (inferred from screenshot).
    -   `primary-active`: `#cc8824` — An even darker orange for active states on primary interactive elements (inferred from screenshot).
    -   `text-on-primary`: `#ffffff` — Pure white text used exclusively on the primary orange background for maximum contrast and readability (inferred from screenshot).

-   **Neutral Scale**
    -   `background`: `#fffef2` — The dominant warm off-white background color used across most sections of the site.
    -   `background-dark`: `#191918` — A deep charcoal used for darker sections or text elements, providing strong contrast.
    -   `text-primary`: `#000000` — Pure black, used for main headings and critical body text on light backgrounds.
    -   `text-secondary`: `#191918` — A dark charcoal, used for secondary text, body copy, and elements on light backgrounds.
    -   `text-muted`: `#bab9b0` — A light, desaturated grey used for subtle text, captions, or less prominent information.
    -   `surface`: `#d1d0c6` — A light, cool grey used for card backgrounds, subtle containers, and feature blocks.
    -   `surface-light`: `#f3f2e2` — A very light, almost white, neutral tone used for lighter card backgrounds and subtle distinctions.
    -   `border`: `#bab9b0` — A light grey used for subtle borders on cards, inputs, and secondary buttons.
    -   `border-dark`: `#bab9b0` — A light grey used for borders on dark backgrounds (inferred from screenshot).

## 3. Typography Rules
Relace establishes a clear typographic hierarchy using a distinct serif for display and headings, complemented by a clean sans-serif for body text.

-   **Font Family**:
    -   Primary Headings: `'Parabole Trial Regular Text'`, sans-serif
    -   Body Text: `'sans-serif'` (with `Karla` and `Inter` as common fallbacks observed in CSS variables)
    -   Monospace: `'Decima Mono Pro Regular'`, monospace

-   **Hierarchy**:
    -   **Display**: `Parabole Trial Regular Text` `64px` `400` · line-height `1.2` · tracking `none` · Used for hero titles and major section headings.
    -   **H1**: `Parabole Trial Regular Text` `40px` `400` · line-height `1.2` · tracking `none` · Used for main page titles and prominent content headings.
    -   **H2**: `Parabole Trial Regular Text` `36px` `400` · line-height `1.2` · tracking `none` · Used for major sub-sections.
    -   **H3**: `Parabole Trial Regular Text` `20px` `400` · line-height `1.2` · tracking `none` · Used for minor headings and emphasized text.
    -   **Body**: `sans-serif` `16px` `400` · line-height `1.5` · tracking `none` · Standard text for paragraphs and descriptive content.
    -   **Caption**: `sans-serif` `12px` `400` · line-height `1.5` · tracking `none` · Used for supplementary information, labels, and meta-text.
    -   **Caption Small**: `sans-serif` `10px` `400` · line-height `1.5` · tracking `none` · Used for very fine print or minor annotations.
    -   **Code/Mono**: `Decima Mono Pro Regular` `12px` `400` · line-height `1.1em` · tracking `0.03em` · Used for code snippets or technical labels.

-   **Principles**
    -   **Distinctive Headings**: Utilize `Parabole Trial Regular Text` for all headings to establish a clear, elegant brand voice.
    -   **Readability**: Maintain generous line-heights, especially for body text (1.5), to ensure comfort across devices.
    -   **Functional Monospace**: Reserve `Decima Mono Pro Regular` for specific technical contexts, ensuring it stands out with its distinct letter-spacing.
    -   **Minimal Weight Variation**: Rely primarily on `400` (Regular) and `500` (Medium) weights, avoiding excessive bolding or italics for emphasis.
    -   **Contextual Sizing**: Apply `10px` and `12px` caption sizes for subtle annotations, preventing visual clutter in dense sections.

## 4. Component Stylings

### Buttons
Relace buttons are designed for clear calls-to-action, using a pill-shaped radius and subtle transitions for interactive feedback.

**Primary Button**
A prominent, orange-filled button for primary actions, with white text.
```css
.button-primary {
  background-color: var(--colors-primary, #fcaa2d);
  color: var(--colors-text-on-primary, #ffffff);
  font-family: var(--typography-body-family, sans-serif);
  font-size: 16px;
  font-weight: 400;
  padding: 12px 24px;
  border: none;
  border-radius: var(--radius-md, 50px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.4s) var(--motion-easing-standard, cubic-bezier(0.44, 0, 0.56, 1));
}

.button-primary:hover {
  background-color: var(--colors-primary-hover, #e69a2a); /* inferred from screenshot */
}

.button-primary:active {
  background-color: var(--colors-primary-active, #cc8824); /* inferred from screenshot */
  transform: translateY(1px); /* inferred from screenshot */
}

.button-primary:disabled {
  background-color: var(--colors-primary, #fcaa2d);
  opacity: 0.6; /* inferred from screenshot */
  cursor: not-allowed;
}
```

**Secondary Button**
A subtle, light-background button for secondary actions, with dark text and a light border.
```css
.button-secondary {
  background-color: var(--colors-background, #fffef2);
  color: var(--colors-text-secondary, #191918);
  font-family: var(--typography-body-family, sans-serif);
  font-size: 16px;
  font-weight: 400;
  padding: 12px 24px;
  border: 1px solid var(--colors-border, #bab9b0);
  border-radius: var(--radius-md, 50px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.4s) var(--motion-easing-standard, cubic-bezier(0.44, 0, 0.56, 1)),
              border-color var(--motion-duration-base, 0.4s) var(--motion-easing-standard, cubic-bezier(0.44, 0, 0.56, 1));
}

.button-secondary:hover {
  background-color: var(--colors-surface-light, #f3f2e7); /* inferred from screenshot */
  border-color: var(--colors-text-muted, #bab9b0); /* inferred from screenshot */
}

.button-secondary:active {
  background-color: var(--colors-surface, #d1d0c6); /* inferred from screenshot */
  border-color: var(--colors-text-muted, #bab9b0); /* inferred from screenshot */
  transform: translateY(1px); /* inferred from screenshot */
}

.button-secondary:disabled {
  background-color: var(--colors-background, #fffef2);
  color: var(--colors-text-muted, #bab9b0);
  border-color: var(--colors-border, #bab9b0);
  opacity: 0.6; /* inferred from screenshot */
  cursor: not-allowed;
}
```

**Ghost Button**
A text-only button for tertiary actions, often used within navigation or inline.
```css
.button-ghost {
  background-color: transparent;
  color: var(--colors-text-secondary, #191918);
  font-family: var(--typography-body-family, sans-serif);
  font-size: 16px;
  font-weight: 400;
  padding: 8px 12px;
  border: none;
  border-radius: var(--radius-sm, 2px);
  cursor: pointer;
  transition: color var(--motion-duration-base, 0.4s) var(--motion-easing-standard, cubic-bezier(0.44, 0, 0.56, 1));
}

.button-ghost:hover {
  color: var(--colors-text-primary, #000000); /* inferred from screenshot */
  text-decoration: underline; /* inferred from screenshot */
}

.button-ghost:active {
  color: var(--colors-text-primary, #000000); /* inferred from screenshot */
  text-decoration: underline; /* inferred from screenshot */
}

.button-ghost:disabled {
  color: var(--colors-text-muted, #bab9b0);
  opacity: 0.6; /* inferred from screenshot */
  cursor: not-allowed;
}
```

### Cards & Containers
Relace uses subtle, light-colored cards with minimal border radius to segment content.

**Standard Card**
A light grey card used for testimonials, feature blocks, and content grouping.
```css
.card {
  background-color: var(--colors-surface, #d1d0c6);
  color: var(--colors-text-secondary, #191918);
  font-family: var(--typography-body-family, sans-serif);
  font-size: 16px;
  font-weight: 400;
  padding: 24px;
  border: none;
  border-radius: var(--radius-sm, 2px);
  transition: background-color var(--motion-duration-base, 0.4s) var(--motion-easing-standard, cubic-bezier(0.44, 0, 0.56, 1));
}

.card:hover {
  background-color: var(--colors-surface-light, #f3f2e7); /* inferred from screenshot */
}
```

### Inputs & Forms
Relace inputs are clean and functional, with clear focus states.

**Text Input**
A standard text input field with a light background and subtle border.
```css
.input-text {
  background-color: var(--colors-background, #fffef2);
  color: var(--colors-text-secondary, #191918);
  font-family: var(--typography-body-family, sans-serif);
  font-size: 16px;
  font-weight: 400;
  padding: 10px 12px;
  border: 1px solid var(--colors-border, #bab9b0);
  border-radius: var(--radius-sm, 2px);
  transition: border-color var(--motion-duration-base, 0.4s) var(--motion-easing-standard, cubic-bezier(0.44, 0, 0.56, 1)),
              box-shadow var(--motion-duration-base, 0.4s) var(--motion-easing-standard, cubic-bezier(0.44, 0, 0.56, 1));
}

.input-text:focus {
  border-color: var(--colors-primary, #fcaa2d);
  outline: none;
  box-shadow: 0 0 0 2px var(--colors-primary, #fcaa2d); /* inferred from screenshot */
}

.input-text:disabled {
  background-color: var(--colors-surface-light, #f3f2e7);
  color: var(--colors-text-muted, #bab9b0);
  border-color: var(--colors-border, #bab9b0);
  cursor: not-allowed;
}
```

**Form Label**
Labels for form fields, using a slightly smaller font size.
```css
.form-label {
  color: var(--colors-text-secondary, #191918);
  font-family: var(--typography-body-family, sans-serif);
  font-size: 12px;
  font-weight: 400;
  margin-bottom: 4px;
  display: block;
}
```

**Checkbox/Radio**
(None observed in source)

### Navigation
Relace features a clean top navigation bar with clear links.

**Top Navigation Bar**
The main header navigation bar, typically fixed at the top.
```css
.nav-bar {
  background-color: var(--colors-background, #fffef2);
  padding: 16px 32px; /* inferred from screenshot */
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: none; /* inferred from screenshot */
}
```

**Navigation Link**
Individual links within the navigation bar.
```css
.nav-link {
  color: var(--colors-text-secondary, #191918);
  font-family: var(--typography-body-family, sans-serif);
  font-size: 16px;
  font-weight: 400;
  text-decoration: none;
  padding: 8px 12px;
  transition: color var(--motion-duration-base, 0.4s) var(--motion-easing-standard, cubic-bezier(0.44, 0, 0.56, 1)),
              text-decoration-color var(--motion-duration-base, 0.4s) var(--motion-easing-standard, cubic-bezier(0.44, 0, 0.56, 1));
}

.nav-link:hover {
  color: var(--colors-link-hover, #000000); /* from pseudoStates */
  text-decoration: underline; /* inferred from screenshot */
  text-decoration-color: var(--colors-link-decoration-hover, #000000); /* from pseudoStates */
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--colors-text-primary, #000000); /* inferred from screenshot */
  font-weight: 500; /* inferred from screenshot */
}
```

**Dropdown Menu**
(None observed in source)

### Links
Standard text links are subtle and gain prominence on hover.

**Standard Link**
Inline text links within body copy or content.
```css
.link-standard {
  color: var(--colors-text-secondary, #191918);
  text-decoration: underline; /* inferred from screenshot */
  text-decoration-color: var(--colors-text-muted, #bab9b0); /* inferred from screenshot */
  transition: color var(--motion-duration-base, 0.4s) var(--motion-easing-standard, cubic-bezier(0.44, 0, 0.56, 1)),
              text-decoration-color var(--motion-duration-base, 0.4s) var(--motion-easing-standard, cubic-bezier(0.44, 0, 0.56, 1));
}

.link-standard:hover {
  color: var(--colors-link-hover, #000000); /* from pseudoStates */
  text-decoration-color: var(--colors-link-decoration-hover, #000000); /* from pseudoStates */
}

.link-standard:visited {
  color: var(--colors-text-secondary, #191918); /* inferred from screenshot */
  text-decoration-color: var(--colors-text-muted, #bab9b0); /* inferred from screenshot */
}
```

**Secondary Link**
(None observed as distinct from Standard Link or Ghost Button)

### Badges
(None observed in source)

## 5. Layout Principles
Relace employs a spacious and structured layout, emphasizing clarity and content hierarchy.

-   **Spacing System**:
    Base unit: `4px`.
    Scale: `[0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 96]` px.
    -   `4px`: Smallest increments, for tight inline elements or icon-text spacing.
    -   `8px`: Minor spacing, between related text elements or small icons/labels.
    -   `12px`: Standard padding for buttons, input fields, and small component gaps.
    -   `16px`: Default vertical spacing between paragraphs or list items.
    -   `20px`: Moderate spacing, often for internal component padding or small section breaks.
    -   `24px`: Standard padding within cards, vertical spacing between major content blocks.
    -   `32px`: Larger spacing for section subheadings or horizontal component separation.
    -   `40px`: Significant vertical separation between sections or major content groups.
    -   `48px`: Large section padding or spacing for hero elements.
    -   `64px`: Generous spacing for main section top/bottom padding, creating visual breathing room.
    -   `96px`: Extra large spacing for hero sections or full page breaks.

-   **Grid & Container** *(Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density.)*
    -   Max Width: `1280px` (inferred from screenshot)
    -   Columns: `12` (inferred from screenshot)
    -   Gutter: `24px` (inferred from screenshot)
    -   Section Padding: `64px` vertical, `32px` horizontal (inferred from screenshot)

-   **Whitespace Philosophy**:
    Relace leverages ample whitespace to create a sense of calm and focus. Content blocks are separated by significant vertical and horizontal padding, allowing elements to breathe and preventing visual clutter. This generous use of space enhances readability and highlights key information, contributing to the brand's sophisticated and unhurried aesthetic.

-   **Border Radius Scale**:
    -   `sm`: `2px` — Used for subtle, crisp corners on cards, inputs, and minor containers.
    -   `md`: `50px` — Applied to buttons and interactive elements for a distinct pill-shaped appearance.
    -   `full`: `800px` — Used for elements requiring a fully rounded, circular, or pill shape (e.g., avatars, large badges).

## 6. Depth & Elevation
Relace primarily achieves depth through layering of content and subtle background color shifts, rather than pronounced shadows. Explicit `z-index` values are used for functional stacking.

-   **Base (z-0)**: `none` — Default stacking for most content, cards, and background elements.
-   **Layered Content (z-1)**: `none` — Used for elements that visually sit slightly above the base, like interactive elements within a section.
-   **Interactive Overlays (z-10)**: `none` — Applied to elements like tooltips or dropdowns that need to appear above general content.
-   **Modal/Fixed UI (z-100)**: `none` — Reserved for fixed headers or full-screen modals.
-   **Editor Bar (z-2147483647)**: `none` — Specific to the Framer editor bar, ensuring it always remains on top.

**Shadow Philosophy**
Relace intentionally avoids heavy drop shadows, opting for a clean, flat aesthetic. Depth is instead conveyed through the strategic use of background colors for different content blocks (e.g., `#d1d0c6` cards on a `#fffef2` background) and the clear visual hierarchy established by spacing and typography. Functional stacking is managed through explicit z-index values for interactive overlays and fixed UI elements.

## 7. Do's and Don'ts

### Do's
-   **Do** use `Parabole Trial Regular Text` `64px` `400` for hero titles on the `#fffef2` background.
-   **Do** ensure all primary buttons use the `#fcaa2d` background with `#ffffff` text and `50px` border-radius.
-   **Do** maintain `24px` vertical spacing between `Standard Card` components.
-   **Do** apply `1px solid #bab9b0` borders to all `Text Input` fields.
-   **Do** use `sans-serif` `16px` `400` for all main body text, ensuring a `1.5` line-height.
-   **Do** highlight interactive `nav-link` elements with `color: #000000` and an underline on `:hover`.
-   **Do** use `12px` `400` `Decima Mono Pro Regular` with `0.03em` letter-spacing for code snippets.
-   **Do** use `#000000` on `#fffef2` for body text; measured ratio `20.71` passes AAA.
-   **Do** ensure `#191918` on `#d1d0c6` for text in cards; measured ratio `11.35` passes AAA.

### Don'ts
-   **Don't** use `#fcaa2d` text on a `#fffef2` background; measured ratio `1.9` fails AA.
-   **Don't** introduce custom spacing values; adhere strictly to the `4px` base scale `[0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 96]`.
-   **Don't** apply border-radius values other than `2px` or `50px` to `Standard Card` or `Primary Button` components.
-   **Don't** use `Parabole Trial Regular Text` for `Caption` or `Body` text roles.
-   **Don't** use any explicit box-shadows on `Standard Card` components; rely on background color for depth.
-   **Don't** use `#bab9b0` for primary text on `#fffef2`; this combination is too low contrast for main content.
-   **Don't** deviate from the `0.4s cubic-bezier(0.44, 0, 0.56, 1)` transition for interactive elements.
-   **Don't** use a `Text Input` without a visible `:focus` state indicated by a `2px` `#fcaa2d` box-shadow.

## 8. Responsive Behavior
*Note: breakpoints below are extracted from the source. Adjust to the brand's actual media queries when implementing.*

-   **Extracted Breakpoints**:
    -   **Mobile** (~809px): Layouts typically stack vertically; navigation often collapses into a hamburger menu.
    -   **Tablet** (~810px-1199px): Content adapts to two or three columns; typography scales down slightly.
    -   **Desktop** (>1199px): Full desktop layout with multi-column grids and generous spacing.

-   **Touch Targets**:
    -   Minimum touch target size for interactive elements like buttons and links should be `44px` x `44px` (inferred from best practices).
    -   Ensure a minimum of `8px` spacing between adjacent touch targets (inferred from best practices).

-   **Collapsing Strategy**:
    -   **Navigation**: The main navigation links collapse into a hamburger menu icon below `810px`; the `Primary Button` in the header remains visible.
    -   **Cards**: Multi-column card layouts (e.g., testimonial cards, feature blocks) stack vertically on mobile breakpoints.
    -   **Typography**: Display and heading font sizes scale down proportionally on mobile to fit smaller viewports while maintaining hierarchy.
    -   **Padding**: Section padding reduces from `64px` to `32px` or `24px` vertically on mobile to optimize screen real estate.
    -   **Forms**: Input fields and form elements maintain full width on mobile, with labels stacking above inputs.
    -   **Spacing**: Smaller spacing values (e.g., `16px` or `20px`) become more prevalent on mobile to condense content.

## 9. Agent Prompt Guide

-   **Quick Color Reference**:
    -   `primary`: `#fcaa2d`
    -   `primary-hover`: `#e69a2a`
    -   `primary-active`: `#cc8824`
    -   `background`: `#fffef2`
    -   `background-dark`: `#191918`
    -   `text-primary`: `#000000`
    -   `text-secondary`: `#191918`
    -   `text-muted`: `#bab9b0`
    -   `text-on-primary`: `#ffffff`
    -   `surface`: `#d1d0c6`
    -   `surface-light`: `#f3f2e7`
    -   `border`: `#bab9b0`
    -   `border-dark`: `#bab9b0`
    -   `link-hover`: `#000000`
    -   `link-decoration-hover`: `#000000`

-   **Iteration Guide**:
    1.  Always use `#fcaa2d` for `Primary Button` backgrounds and `#ffffff` for their text.
    2.  Ensure all buttons have a `50px` `border-radius` for a pill shape.
    3.  Apply `Parabole Trial Regular Text` `64px` `400` with `1.2` line-height for hero display text.
    4.  Utilize `sans-serif` `16px` `400` with `1.5` line-height for all main body content.
    5.  Space elements using the `4px` base scale, preferring `24px` for vertical component separation.
    6.  `Standard Card` components should have a `2px` `border-radius` and use `#d1d0c6` as background.
    7.  All `Text Input` fields must show a `2px` `#fcaa2d` `box-shadow` on `:focus`.
    8.  Navigation links (`.nav-link`) should change `color` to `#000000` and underline on `:hover`.
    9.  No explicit box-shadows are used for elevation; depth is via `z-index` and background color shifts.
    10. Ensure `#000000` on `#fffef2` text has a contrast ratio of `20.71` (AAA).
    11. Collapse navigation into a hamburger menu for viewports under `810px`.
    12. Avoid `#fcaa2d` text on `#fffef2` backgrounds due to failing AA contrast (`1.9` ratio).