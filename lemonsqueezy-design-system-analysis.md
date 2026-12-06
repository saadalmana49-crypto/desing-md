# Lemon Squeezy Design System Analysis

> Source: https://www.lemonsqueezy.com/  
> Measured: May 17, 2026  
> Analysis by DesignMD

---

---
name: Lemon Squeezy
url: https://www.lemonsqueezy.com/
colors:
  primary: '#5423e7'
  background: '#ffffff'
  surface: '#f7f7f8'
  text-primary: '#121217'
  text-muted: '#6c6c89'
  text-inverse: '#ffffff'
  accent-yellow: '#ffc233'
  accent-orange: '#ff571f'
  accent-orchid: '#cf75ff'
  accent-green: '#1e874c'
  accent-blue: '#0075ad'
  border: '#d1d1db'
typography:
  display:
    family: 'Circularpro book'
    size: 80px
    weight: 400
    line-height: 1.1
  heading:
    family: 'Circularpro book'
    size: 38px
    weight: 400
    line-height: 1.2
  body:
    family: 'Inter'
    size: 18px
    weight: 400
    line-height: 1.5
  small:
    family: 'Inter'
    size: 16px
    weight: 500
    line-height: 1.5
spacing:
  base: 4px
  scale: [4, 8, 12, 16, 20, 24, 32, 40, 48, 64]
radius:
  sm: 8px
  lg: 32px
  full: 40px
components:
  button-primary:
    bg: '{colors.background}'
    text: '{colors.text-primary}'
    radius: '{radius.full}'
    padding: '12px 24px'
  button-accent:
    bg: '{colors.accent-orchid}'
    text: '{colors.text-inverse}'
    radius: '{radius.full}'
    padding: '12px 24px'
---

## 1. Visual Theme & Atmosphere
Lemon Squeezy's design is built on a foundation of vibrant, high-contrast color and friendly, rounded typography. The primary brand expression combines a deep, energetic purple (`#5423e7`) with a cheerful lemon yellow (`#ffc233`). The layout eschews traditional card-based containers in favor of bold, full-width color blocks, creating a confident and modern feel. This structure relies on generous whitespace and a strict spacing scale (base 4px) to maintain clarity and rhythm down the page. No significant motion or animation was detected; the design's energy comes from its static composition and color theory.

The typographic system is a key differentiator, pairing the soft, geometric `Circularpro book` for large, welcoming headlines (up to 80px) with the highly legible `Inter` for all body and UI copy (typically 16px or 18px). This dual-family approach separates aspirational messaging from functional text. The most distinct visual element is the pill-shaped button, which uses a large `40px` border-radius to create a soft, approachable call to action that is used consistently for all primary and secondary actions.

**Key Characteristics:**
*   **Primary Palette:** Deep purple `#5423e7` paired with lemon yellow `#ffc233`.
*   **Typography:** `Circularpro book` for headlines, `Inter` for body copy.
*   **Layout:** Bold, full-width color blocks instead of shadowed cards.
*   **Buttons:** Distinctive pill shape with a `40px` border-radius.
*   **Depth:** Flat design with no box-shadows on primary components.
*   **Iconography:** Minimal, single-color, line-style SVG icons.
*   **Spacing:** Generous use of a 4px-based scale, with `64px` for section padding.

## 2. Color Palette & Roles
The palette is characterized by a strong primary purple and a set of vibrant, fruity accents. The neutral scale is minimal, providing high contrast for readability.

### Primary
*   **Brand Purple (`#5423e7`)**: The core brand color, used for hero sections, backgrounds, and major structural elements.
*   **White (`#ffffff`)**: Used as the primary background for content areas and as the background for the main CTA button.

### Accent Colors
*   **Lemon Yellow (`#ffc233`)**: The secondary brand color, used for the logo and top-level announcement banners.
*   **Squeezy Orange (`#ff571f`)**: A tertiary accent used for highlighting specific case studies or secondary buttons.
*   **Orchid (`#cf75ff`)**: A lighter purple/pink used for accents and secondary buttons, providing a softer alternative to the main purple.

### Neutral Scale
*   **Text Primary (`#121217`)**: The default text color for all body copy, ensuring maximum readability on light backgrounds.
*   **Text Muted (`#6c6c89`)**: Used for secondary information, captions, and helper text. Provides a softer tone than Text Primary.
*   **Text Inverse (`#ffffff`)**: Used for all text on dark or vibrant backgrounds like Brand Purple.

### Surface & Borders
*   **Light Surface (`#f7f7f8`)**: A subtle off-white used for section backgrounds to differentiate from the pure white canvas.
*   **Border (`#d1d1db`)**: The standard border color for inputs and subtle dividers.

### Semantic Text
*   **Success Green (`#1e874c`)**: Used for positive feedback, success states, and "Subscribed" badges.
*   **Info Blue (`#0075ad`)**: Used for informational links or highlights within text.
*   **Alert Red (`#d50b3e`)**: Used for error messaging or critical alerts (inferred usage).

## 3. Typography Rules
The system uses two distinct font families to create a clear hierarchy between messaging and content.

*   **Font Family**:
    *   **Headings**: `Circularpro book`, `sans-serif`
    *   **Body & UI**: `Inter`, `sans-serif`

*   **Hierarchy**:
| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Display | Circularpro book | 80px | 400 | 1.1 | -1.5px (inferred) | For primary page titles and hero messaging. |
| H1 | Circularpro book | 56px | 400 | 1.2 | -1px (inferred) | Major section headings. |
| H2 | Circularpro book | 38px | 400 | 1.2 | -0.5px (inferred) | Subsection headings. |
| H3 | Inter | 26px | 500 | 1.3 | Normal | Content headings within sections. |
| Body Large | Inter | 18px | 400 | 1.5 | Normal | Primary paragraph text. |
| Body | Inter | 16px | 400 | 1.5 | Normal | Secondary paragraph text, UI labels. |
| Small/Button | Inter | 16px | 500 | 1.5 | Normal | Used in buttons and smaller UI elements. |
| Caption | Inter | 14px | 400 | 1.4 | Normal | Helper text, metadata, legal copy. |

*   **Principles**:
    *   **Strict Role Separation**: `Circularpro book` is exclusively for large, attention-grabbing headlines. `Inter` is used for everything else to ensure clarity and legibility.
    *   **Generous Leading**: Line heights are consistently spacious (1.5 for body, 1.2 for headings) to enhance readability and create an open, airy feel.
    *   **Weight Contrast**: Headings use a lighter weight (400) at a large size, while interactive elements like buttons use a heavier weight (500) at a smaller size for emphasis.

## 4. Component Stylings

### Buttons
Buttons are a cornerstone of the UI, defined by their soft, pill-like shape.

**Primary Button**
The main call-to-action, typically white to contrast with colorful backgrounds.

```css
.button-primary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 12px 24px;
  background-color: var(--white, #ffffff);
  color: var(--black-2, #121217);
  font-family: 'Inter', sans-serif;
  font-size: 18px;
  font-weight: 500;
  line-height: 1.5;
  border: 1px solid transparent;
  border-radius: 40px;
  text-decoration: none;
  cursor: pointer;
  transition: transform 0.2s ease-out, background-color 0.2s ease-out;
}

.button-primary:hover {
  transform: translateY(-2px);
  background-color: #f7f7f8; /* inferred from screenshot */
}

.button-primary:active {
  transform: translateY(0);
  background-color: #e8e8ed; /* inferred from screenshot */
}

.button-primary:disabled {
  background-color: #f7f7f8;
  color: #a9a9bc; /* inferred from screenshot */
  cursor: not-allowed;
  transform: none;
}
```

**Accent Button**
Used for secondary actions, adopting one of the vibrant accent colors.

```css
.button-accent {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 12px 24px;
  background-color: var(--plum-500, #cf75ff);
  color: var(--white, #ffffff);
  font-family: 'Inter', sans-serif;
  font-size: 16px;
  font-weight: 500;
  line-height: 1.5;
  border: none;
  border-radius: 40px;
  text-decoration: none;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.button-accent:hover {
  background-color: #c462f7; /* inferred from screenshot */
}

.button-accent:active {
  background-color: #b94ff2; /* inferred from screenshot */
}

.button-accent:disabled {
  background-color: #e8e8ed;
  color: #a9a9bc;
  cursor: not-allowed;
}
```

**Ghost Button**
Used in contexts like navigation where a borderless, text-only button is needed.

```css
.button-ghost {
  padding: 8px 16px;
  background-color: transparent;
  color: var(--white, #ffffff);
  font-family: 'Inter', sans-serif;
  font-size: 15px;
  font-weight: 400;
  border: none;
  border-radius: 8px;
  text-decoration: none;
  cursor: pointer;
  transition: background-color 0.2s ease, color 0.2s ease;
}

.button-ghost:hover {
  background-color: rgba(255, 255, 255, 0.1); /* inferred from screenshot */
}

.button-ghost:active {
  background-color: rgba(255, 255, 255, 0.15); /* inferred from screenshot */
}

.button-ghost:disabled {
  color: rgba(255, 255, 255, 0.4);
  background-color: transparent;
  cursor: not-allowed;
}
```

### Cards & Containers
The system favors colored content blocks over traditional, shadowed cards.

**Feature Block**
A simple container with padding and a background color, used to segment content.

```css
.feature-block {
  background-color: var(--grey-50, #f7f7f8);
  padding: 48px;
  border-radius: 20px; /* inferred from screenshot */
  transition: background-color 0.3s ease;
}

/* No hover state defined, as these are typically static content blocks */
```

### Inputs & Forms
(Note: No forms were visible in the source screenshots; this is a conventional implementation based on the brand's aesthetic.)

**Text Input**

```css
.form-input {
  width: 100%;
  padding: 12px 16px;
  font-family: 'Inter', sans-serif;
  font-size: 16px;
  color: var(--black-2, #121217);
  background-color: var(--white, #ffffff);
  border: 1px solid var(--border-color, #d1d1db);
  border-radius: 8px;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.form-input:focus {
  outline: none;
  border-color: var(--purple-500, #7047eb);
  box-shadow: 0 0 0 3px rgba(112, 71, 235, 0.2); /* inferred from screenshot */
}

.form-input:disabled {
  background-color: var(--grey-50, #f7f7f8);
  color: var(--gray-300, #a9a9bc);
  cursor: not-allowed;
}
```

**Form Label**

```css
.form-label {
  display: block;
  margin-bottom: 8px;
  font-family: 'Inter', sans-serif;
  font-size: 14px;
  font-weight: 500;
  color: var(--black-2, #121217);
}
```

### Navigation

**Top Navigation Bar**

```css
.nav-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 24px 48px;
  background-color: var(--blue, #5423e7);
  position: relative;
  z-index: 1001;
}
```

**Navigation Link**

```css
.nav-link {
  padding: 8px 12px;
  color: var(--white, #ffffff);
  font-family: 'Inter', sans-serif;
  font-size: 15px;
  font-weight: 400;
  text-decoration: none;
  border-radius: 8px;
  transition: background-color 0.2s ease;
}

.nav-link:hover {
  background-color: rgba(255, 255, 255, 0.1); /* inferred from screenshot */
}

.nav-link[aria-current="page"],
.nav-link.active {
  /* No visually distinct active state observed, hover is the primary interaction */
  font-weight: 500; /* inferred from screenshot */
}
```

### Links

**Standard Link**

```css
a.link-standard {
  color: var(--purple-500, #7047eb);
  text-decoration: none;
  font-weight: 500;
  transition: text-decoration-color 0.2s ease;
  text-decoration-line: underline;
  text-decoration-color: rgba(112, 71, 235, 0.3);
}

a.link-standard:hover {
  text-decoration-color: var(--purple-500, #7047eb);
}

a.link-standard:visited {
  color: var(--purple-700, #4316ca);
  text-decoration-color: rgba(67, 22, 202, 0.3);
}
```

### Badges

**Status Badge**
Used to indicate a state, such as "Subscribed".

```css
.badge {
  display: inline-block;
  padding: 4px 12px;
  font-family: 'Inter', sans-serif;
  font-size: 14px;
  font-weight: 500;
  border-radius: 20px;
  line-height: 1.4;
}

.badge-success {
  color: var(--green-700, #1e874c);
  background-color: var(--green-50-502, #eefbf4);
}
```

## 5. Layout Principles

*   **Spacing System**: The system is built on a 4px base unit. All margins, paddings, and gaps should use a value from this scale.
    *   **Scale**: `4, 8, 12, 16, 20, 24, 32, 40, 48, 64` (all in px).
    *   **Usage Context**:
        *   `4px`: Micro-spacing within components.
        *   `8px`: Gaps between text and icons, small component padding.
        *   `16px`: Standard component padding (inputs), gap between elements.
        *   `24px`: Padding for larger buttons, vertical gap between list items.
        *   `32px`: Medium-sized container padding.
        *   `48px`, `64px`: Large vertical spacing between page sections.

*   **Grid & Container** _(Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density.)_
    *   **Max Width**: 1280px for the main content container.
    *   **Columns**: 12-column grid for flexible content layout.
    *   **Gutter**: 24px between columns.
    *   **Section Padding**: 64px vertically, 48px horizontally on desktop.

*   **Whitespace Philosophy**: Whitespace is a primary design tool. Generous padding within and between sections creates a relaxed, uncluttered reading experience and allows the vibrant color blocks to stand out. Negative space is used to draw focus to key content and calls to action.

*   **Border Radius Scale**:
    *   `8px`: Standard radius for inputs, small containers, and ghost buttons.
    *   `20px`: Used for larger content panels and feature blocks.
    *   `32px`: An intermediate large radius.
    *   `40px`: The signature "pill" radius for all primary and accent buttons.

## 6. Depth & Elevation
Lemon Squeezy employs a flat design philosophy, creating depth and hierarchy through color, typography, and layout rather than shadows. The `z-index` values are used pragmatically for layering UI elements like navigation and dropdowns.

| Level | Treatment | z-index | Use |
| :--- | :--- | :--- | :--- |
| z-minus-1 | N/A | -1 | Decorative background elements that sit behind content. |
| z-0 | Flat (no shadow) | 0-3 | Default layer for all main page content and components. |
| z-1 | Interactive Hover | N/A | A `translateY(-2px)` transform on primary buttons. |
| z-2 | Dropdown Menu | 900 | Navigation dropdowns, select menus. |
| z-3 | Overlay | 1000 | Active dropdown lists. |
| z-4 | Navigation | 1001 | The main global navigation bar to ensure it's always on top. |

**Shadow Philosophy**: The system intentionally avoids `box-shadow`. Hierarchy is communicated through color blocks and typographic scale. The only exception is a subtle `box-shadow` on focused form inputs, which is an accessibility affordance rather than a stylistic choice.

## 7. Do's and Don'ts

### Do
*   **Do** use `#5423e7` for large hero sections with `#ffffff` text for AAA contrast.
*   **Do** use `Circularpro book` for all headings `38px` or larger.
*   **Do** use `Inter` for all body copy and UI text under `26px`.
*   **Do** apply the `40px` `border-radius` to all primary and accent buttons.
*   **Do** use the full spacing scale; use `64px` for vertical separation of sections.
*   **Do** use `#121217` on `#ffffff` for primary body text.
*   **Do** use `#1e874c` text on an `#eefbf4` background for success badges.
*   **Do** ensure all interactive elements have a `:hover` state, even if it's a subtle transform.
*   **Do** use the `#f7f7f8` surface color to break up long pages of white.

### Don't
*   **Don't** apply `box-shadow` to buttons or content containers.
*   **Don't** use `Inter` for major headlines (H1, H2).
*   **Don't** use a `border-radius` other than `8px` or `40px` for interactive elements.
*   **Don't** use colors other than `#121217` or `#6c6c89` for body text on light backgrounds.
*   **Don't** use muted text `#6c6c89` on the `#f7f7f8` surface; the contrast is only 4.73:1 (AA).
*   **Don't** invent spacing values; stick to the `4px` scale.
*   **Don't** use any color for a primary CTA background other than `#ffffff`.
*   **Don't** underline links by default; use the subtle `text-decoration-color` effect.
*   **Don't** use any font-weight other than `400` or `500`.

## 8. Responsive Behavior
The following breakpoints are based on the measured media queries from the site's CSS.

*   **Breakpoints**:
| Breakpoint Name | Width | Key Changes |
| :--- | :--- | :--- |
| Desktop Large | > 1280px | Max-width container (`1280px`) centers the content. |
| Desktop | 992px - 1280px | Standard desktop layout. Multi-column grids are active. |
| Tablet | 768px - 991px | Grids reflow to fewer columns (e.g., 3-col to 2-col). Nav may collapse. |
| Mobile Large | 480px - 767px | Content stacks vertically. Navigation is collapsed. Section padding is reduced. |
| Mobile Small | < 479px | Typography sizes are reduced slightly. Horizontal padding is minimized. |

*   **Touch Targets**:
    *   All buttons and interactive elements should have a minimum height of `44px`.
    *   Ensure at least `8px` of space between tappable elements.

*   **Collapsing Strategy**:
    *   **Navigation**: The main navigation links collapse into a hamburger menu icon on tablet and mobile.
    *   **Grids**: Multi-column layouts (e.g., feature lists) stack into a single vertical column on mobile.
    *   **Typography**: Display headlines (80px, 56px) scale down significantly on mobile to prevent overflow.
    *   **Padding**: Section padding is reduced from `64px` to `32px` or `24px` on mobile.
    *   **Buttons**: Pill-shaped buttons may span the full width of the screen for easier tapping on mobile.

## 9. Agent Prompt Guide
Use these rules to generate components and layouts that are consistent with the Lemon Squeezy design system.

*   **Quick Color Reference**:
    *   `primary`: `#5423e7` (purple)
    *   `background`: `#ffffff`
    *   `surface`: `#f7f7f8`
    *   `text-primary`: `#121217`
    *   `text-muted`: `#6c6c89`
    *   `text-inverse`: `#ffffff`
    *   `accent-yellow`: `#ffc233`
    *   `accent-orange`: `#ff571f`
    *   `accent-orchid`: `#cf75ff`
    *   `border`: `#d1d1db`

*   **Iteration Guide**:
    1.  **CTAs**: Primary buttons always have a `#ffffff` background, `#121217` text, and a `40px` border-radius.
    2.  **Typography**: Headlines (`<h1>`, `<h2>`) must use the `Circularpro book` font. All other text must use `Inter`.
    3.  **Spacing**: Use values from the scale: `4, 8, 12, 16, 24, 32, 48, 64` (px). Default vertical gap between sections is `64px`.
    4.  **Borders**: Use a `border-radius` of `40px` for buttons and `8px` for inputs/containers.
    5.  **Elevation**: Do not use `box-shadow` on any component except for the `:focus` state of form inputs. The design is flat.
    6.  **Layout**: Build layouts using full-width colored sections with internal content constrained to `1280px`.
    7.  **Interactions**: All interactive elements must have a `:hover` state. For buttons, use a `translateY(-2px)` transform or a subtle background color change.
    8.  **Contrast**: Text on colored backgrounds must be `#ffffff`. Body text on light backgrounds must be `#121217`.
    9.  **Navigation**: The main navigation bar has a `#5423e7` background with `#ffffff` links.
    10. **Forms**: Inputs should have a `1px` `#d1d1db` border and an `8px` border-radius.