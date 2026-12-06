---
name: Harvey
url: https://www.harvey.ai
colors:
  primary: '#0f0e0d'
  background: '#fafaf9'
  text-primary: '#0f0e0d'
  text-inverse: '#fafaf9'
  accent: '#f6f202'
  surface: '#f2f1f0'
  surface-dark: '#1f1d1a'
  text-muted: '#706d66'
  text-secondary: '#8f8b85'
  border: '#cccac6'
  border-dark: '#33312c'
  focus-ring: '#8f8b85'
  button-primary-bg: '#0f0e0d'
  button-primary-text: '#fafaf9'
  button-secondary-border: '#0f0e0d'
  button-secondary-text: '#0f0e0d'
  button-ghost-text: '#0f0e0d'
  button-ghost-hover-text: '#706d66'
  badge-in-progress-bg: '#f6f202'
  badge-in-progress-text: '#33312c'
typography:
  display:
    family: 'HarveySerifFont'
    size: 80px
    weight: 500
    line-height: 1
  h1:
    family: 'HarveySansFont'
    size: 36px
    weight: 500
    line-height: 1.2
  h2:
    family: 'HarveySansFont'
    size: 24px
    weight: 500
    line-height: 1.2
  body:
    family: 'HarveySansFont'
    size: 16px
    weight: 400
    line-height: 1.5
  caption:
    family: 'HarveySansFont'
    size: 14px
    weight: 400
    line-height: 1.5
  code:
    family: 'ui-monospace,SFMono-Regular,Menlo,Monaco,Consolas,"Liberation Mono","Courier New",monospace'
    size: 14px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 128]
radius:
  sm: 3px
  md: 4px
  lg: 8px
  full: 9999px
elevation:
  card: 'rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.1) 0px 10px 15px -3px, rgba(0, 0, 0, 0.1) 0px 4px 6px -4px'
  z-base: -1
  z-interactive: 1
  z-navigation: 100
  z-dropdown: 10000
  z-modal: 2147483647
layout:
  max-width: 1728px
motion:
  duration-base: '200ms'
  easing-standard: 'ease-in-out'
  form-transition: 'all 0.2s ease-in-out'
components:
  button-primary:
    bg: '{colors.button-primary-bg}'
    text: '{colors.button-primary-text}'
    radius: '{radius.md}'
    padding: '12px 24px'
  button-secondary:
    bg: 'transparent'
    text: '{colors.button-secondary-text}'
    border: '{colors.button-secondary-border}'
    radius: '{radius.md}'
    padding: '12px 24px'
  card:
    bg: '{colors.surface-dark}'
    text: '{colors.text-inverse}'
    radius: '{radius.lg}'
    padding: '32px 40px'
  input:
    bg: '{colors.background}'
    text: '{colors.text-primary}'
    border: '{colors.border}'
    radius: '{radius.md}'
    padding: '12px 16px'
---

# Design System Inspired by Harvey

## 1. Visual Theme & Atmosphere
Harvey presents a sophisticated and authoritative aesthetic, primarily defined by its stark contrast between a deep charcoal (`#0f0e0d`) and a warm off-white (`#fafaf9`). Large display headings, set in the elegant `HarveySerifFont` at `80px` with a `500` weight, command attention, while the `HarveySansFont` maintains clarity for body text at `16px`. The layout features generous negative space, particularly in horizontal sections, emphasizing content and creating a sense of calm professionalism.

The brand's identity is further reinforced by a subtle, almost imperceptible background texture on dark sections, adding depth without distraction (inferred from screenshot). A vibrant yellow (`#f6f202`) serves as a rare, high-impact accent, drawing the eye to key statuses or interactive elements. The system incorporates `canvas` animations and `cssAnimations` for subtle dynamic touches, contributing to a modern, responsive user experience.

Key Characteristics:
- High contrast palette: `#0f0e0d` and `#fafaf9`.
- Serif display font: `HarveySerifFont` for large titles.
- Sans-serif body font: `HarveySansFont` for readability.
- Ample whitespace: `32px` to `64px` section padding.
- Subtle accent color: `#f6f202` for highlights.
- Rounded corners: `8px` radius on cards and `4px` on buttons.
- Dynamic elements: Canvas and CSS animations detected.

## 2. Color Palette & Roles
Harvey's color palette is built on a foundation of high contrast neutrals, punctuated by a singular, bright accent.

-   **Primary**:
    -   `primary`: `#0f0e0d` — The dominant dark color, used for main backgrounds, primary text on light surfaces, and primary button backgrounds.
    -   `text-primary`: `#0f0e0d` — Standard text color on light backgrounds.
    -   `text-inverse`: `#fafaf9` — Text color used on dark backgrounds and for primary button text.
-   **Accent Colors**:
    -   `accent`: `#f6f202` — A vibrant yellow used sparingly for highlights, status indicators, and subtle interactive elements.
-   **Interactive**:
    -   `focus-ring`: `#8f8b85` — A muted gray used for outlining interactive elements on focus.
    -   `button-primary-bg`: `#0f0e0d` — Background for primary call-to-action buttons.
    -   `button-primary-text`: `#fafaf9` — Text for primary call-to-action buttons.
    -   `button-secondary-border`: `#0f0e0d` — Border for secondary outline buttons.
    -   `button-secondary-text`: `#0f0e0d` — Text for secondary outline buttons.
    -   `button-ghost-text`: `#0f0e0d` — Text for ghost buttons on light backgrounds.
    -   `button-ghost-hover-text`: `#706d66` — Text color for ghost buttons on hover (inferred from screenshot).
-   **Neutral Scale**:
    -   `text-muted`: `#706d66` — Secondary text color for less prominent information on light backgrounds.
    -   `text-secondary`: `#8f8b85` — A lighter gray, used for tertiary text or subtle details.
    -   `border-dark`: `#33312c` — A dark gray used for borders or disabled text on dark backgrounds.
-   **Surface & Borders**:
    -   `background`: `#fafaf9` — The primary light background color for most page sections.
    -   `surface`: `#f2f1f0` — A slightly darker off-white, used for subtle background variations or containers.
    -   `surface-dark`: `#1f1d1a` — A slightly lighter dark background, used for cards or secondary dark sections.
    -   `border`: `#cccac6` — A light gray used for subtle borders on light backgrounds.

## 3. Typography Rules
-   **Font Family**:
    -   Primary: `'HarveySansFont', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, Cantarell, "Open Sans", "Helvetica Neue", sans-serif`
    -   Display: `'HarveySerifFont', serif` (inferred from screenshot)
    -   Monospace: `'ui-monospace', SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace`
-   **Hierarchy**:
    -   **Display**: `HarveySerifFont` `80px` `500` · line-height `1` · tracking `none` · Used for prominent hero headlines.
    -   **H1**: `HarveySansFont` `36px` `500` · line-height `1.2` · tracking `none` · Used for major section titles.
    -   **H2**: `HarveySansFont` `24px` `500` · line-height `1.2` · tracking `none` · Used for sub-section titles and prominent feature names.
    -   **Body**: `HarveySansFont` `16px` `400` · line-height `1.5` · tracking `none` · Standard paragraph text for readability.
    -   **Caption**: `HarveySansFont` `14px` `400` · line-height `1.5` · tracking `none` · Used for metadata, small labels, and less emphasized text.
    -   **Code/Mono**: `ui-monospace,SFMono-Regular,...` `14px` `400` · line-height `1.5` · tracking `none` · Used for code snippets or technical data.
-   **Principles**:
    -   The `HarveySerifFont` is reserved exclusively for high-impact display text, creating a distinct visual identity for primary messages.
    -   `HarveySansFont` ensures high readability across all other content, maintaining a consistent professional tone.
    -   A consistent `500` weight is applied to all heading levels for strong visual presence, while `400` is used for body and caption text for optimal legibility.
    -   Ample line-heights (1.2 for headings, 1.5 for body) improve readability and create a spacious, inviting text block.
    -   Typography is primarily dark text on light backgrounds or light text on dark backgrounds, leveraging the high contrast palette.

## 4. Component Stylings

### Buttons

Buttons feature clear, high-contrast states with subtle transitions for a responsive feel. All buttons maintain a `4px` border-radius.

#### Primary Button
A solid, dark button for primary calls-to-action, like "Request a Demo".
```css
.button-primary {
  background-color: var(--colors-button-primary-bg, #0f0e0d);
  color: var(--colors-button-primary-text, #fafaf9);
  font-family: var(--typography-body-family, 'HarveySansFont', sans-serif);
  font-size: 16px; /* inferred from screenshot */
  font-weight: 500;
  padding: 12px 24px;
  border: none;
  border-radius: var(--radius-md, 4px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out),
              color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.button-primary:hover {
  background-color: var(--colors-surface-dark, #1f1d1a); /* inferred from screenshot */
}

.button-primary:active {
  background-color: var(--colors-primary, #0f0e0d); /* inferred from screenshot */
  transform: translateY(1px); /* inferred from screenshot */
}

.button-primary:disabled {
  opacity: 0.5; /* inferred from screenshot */
  cursor: not-allowed;
}
```


<details>
<summary>Secondary Button</summary>

An outlined button for important but not primary actions, like "More About Security".
```css
.button-secondary {
  background-color: transparent;
  color: var(--colors-button-secondary-text, #0f0e0d);
  font-family: var(--typography-body-family, 'HarveySansFont', sans-serif);
  font-size: 16px; /* inferred from screenshot */
  font-weight: 500;
  padding: 12px 24px;
  border: 1px solid var(--colors-button-secondary-border, #0f0e0d);
  border-radius: var(--radius-md, 4px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out),
              color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out),
              border-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.button-secondary:hover {
  background-color: var(--colors-primary, #0f0e0d); /* inferred from screenshot */
  color: var(--colors-text-inverse, #fafaf9); /* inferred from screenshot */
  border-color: var(--colors-primary, #0f0e0d);
}

.button-secondary:active {
  background-color: var(--colors-surface-dark, #1f1d1a); /* inferred from screenshot */
  color: var(--colors-text-inverse, #fafaf9); /* inferred from screenshot */
  border-color: var(--colors-surface-dark, #1f1d1a); /* inferred from screenshot */
  transform: translateY(1px); /* inferred from screenshot */
}

.button-secondary:disabled {
  opacity: 0.5; /* inferred from screenshot */
  cursor: not-allowed;
}
```

</details>

<details>
<summary>Ghost Button</summary>

A text-only button, often used in navigation or for less emphasized actions, like "Login".
```css
.button-ghost {
  background-color: transparent;
  color: var(--colors-button-ghost-text, #0f0e0d);
  font-family: var(--typography-body-family, 'HarveySansFont', sans-serif);
  font-size: 14px;
  font-weight: 500;
  padding: 7px 12px;
  border: none;
  border-radius: var(--radius-md, 4px);
  cursor: pointer;
  transition: color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.button-ghost:hover {
  color: var(--colors-button-ghost-hover-text, #706d66);
}

.button-ghost:active {
  color: var(--colors-primary, #0f0e0d); /* inferred from screenshot */
}

.button-ghost:disabled {
  opacity: 0.5; /* inferred from screenshot */
  cursor: not-allowed;
}
```

</details>
### Cards & Containers

#### Standard Card
Used for feature sections like "For Law Firms" and "For In-House," featuring a dark background and subtle shadow on hover.
```css
.card-standard {
  background-color: var(--colors-surface-dark, #1f1d1a);
  color: var(--colors-text-inverse, #fafaf9);
  padding: 32px 40px; /* inferred from screenshot */
  border-radius: var(--radius-lg, 8px);
  box-shadow: none;
  transition: box-shadow var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.card-standard:hover {
  box-shadow: var(--elevation-card, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.1) 0px 10px 15px -3px, rgba(0, 0, 0, 0.1) 0px 4px 6px -4px);
  transform: translateY(-2px); /* inferred from screenshot */
  transition: transform var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out),
              box-shadow var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}
```

### Inputs & Forms

#### Text Input
Standard text input field with a light background and a clear focus ring.
```css
.input-text {
  background-color: var(--colors-background, #fafaf9);
  color: var(--colors-text-primary, #0f0e0d);
  font-family: var(--typography-body-family, 'HarveySansFont', sans-serif);
  font-size: 16px;
  font-weight: 400;
  padding: 12px 16px;
  border: 1px solid var(--colors-border, #cccac6);
  border-radius: var(--radius-md, 4px);
  transition: border-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out),
              box-shadow var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.input-text:focus {
  outline: none;
  border-color: var(--colors-focus-ring, #8f8b85);
  box-shadow: 0 0 0 2px var(--colors-focus-ring, #8f8b85), 0 0 0 4px var(--colors-focus-ring, #8f8b85);
}

.input-text:disabled {
  color: var(--colors-border-dark, #33312c);
  background-color: var(--colors-surface, #f2f1f0); /* inferred from screenshot */
  cursor: not-allowed;
}
```


<details>
<summary>Form Label</summary>

Labels for form fields, typically above the input.
```css
.form-label {
  color: var(--colors-text-primary, #0f0e0d);
  font-family: var(--typography-body-family, 'HarveySansFont', sans-serif);
  font-size: 16px;
  font-weight: 500; /* inferred from screenshot */
  margin-bottom: var(--spacing-4, 4px); /* inferred from screenshot */
  display: block;
}
```

</details>

<details>
<summary>Checkbox/Radio</summary>

Custom styled checkbox with a background color change on check.
```css
.input-checkbox {
  appearance: none;
  width: 18px; /* inferred from screenshot */
  height: 18px; /* inferred from screenshot */
  border: 1px solid var(--colors-border, #cccac6);
  border-radius: var(--radius-sm, 3px);
  background-color: var(--colors-background, #fafaf9);
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out),
              border-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.input-checkbox:checked {
  background-color: var(--colors-primary, #0f0e0d); /* inferred from screenshot */
  border-color: var(--colors-primary, #0f0e0d);
  background-image: url("data:image/svg+xml,%3Csvg width='10' height='8' viewBox='0 0 10 8' fill='none' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M8.4375 1.5625L3.75 6.25L1.5625 4.0625' stroke='%23FAFAF9' stroke-width='1.5' stroke-linecap='round' stroke-linejoin='round'/%3E%3C/svg%3E"); /* inferred checkmark color */
  background-size: 80%; /* inferred from screenshot */
  background-repeat: no-repeat;
  background-position: center;
}

.input-checkbox:focus {
  outline: none;
  box-shadow: 0 0 0 2px var(--colors-focus-ring, #8f8b85); /* inferred from screenshot */
}

.input-checkbox:disabled {
  opacity: 0.5; /* inferred from screenshot */
  cursor: not-allowed;
}
```

</details>
### Navigation

#### Top Navigation Bar
The main header bar, featuring the logo and primary navigation links.
```css
.nav-top-bar {
  background-color: var(--colors-background, #fafaf9);
  color: var(--colors-text-primary, #0f0e0d);
  padding: var(--spacing-24, 24px) var(--spacing-48, 48px); /* inferred from screenshot */
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: var(--header-height, 106px); /* from cssVariables */
  position: sticky;
  top: 0;
  z-index: var(--elevation-z-navigation, 100);
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}
```


<details>
<summary>Navigation Link</summary>

Individual links within the navigation, with subtle hover effects.
```css
.nav-link {
  color: var(--colors-text-primary, #0f0e0d);
  font-family: var(--typography-caption-family, 'HarveySansFont', sans-serif);
  font-size: 14px;
  font-weight: 500;
  text-decoration: none;
  padding: var(--spacing-8, 8px) var(--spacing-12, 12px); /* inferred from screenshot */
  border-radius: var(--radius-md, 4px); /* inferred from screenshot */
  transition: color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out),
              background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.nav-link:hover {
  color: var(--colors-button-ghost-hover-text, #706d66);
  background-color: var(--colors-surface, #f2f1f0); /* inferred from screenshot */
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--colors-primary, #0f0e0d); /* inferred from screenshot */
  font-weight: 500;
  text-decoration: underline; /* inferred from screenshot */
  text-underline-offset: 4px; /* inferred from screenshot */
}
```

</details>

<details>
<summary>Dropdown Menu</summary>

A menu that appears on hover or click, often for navigation sub-items.
```css
.dropdown-menu {
  background-color: var(--colors-background-dark, #0f0e0d);
  color: var(--colors-text-inverse, #fafaf9);
  padding: var(--spacing-16, 16px);
  border-radius: var(--radius-lg, 8px);
  box-shadow: var(--elevation-card, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.1) 0px 10px 15px -3px, rgba(0, 0, 0, 0.1) 0px 4px 6px -4px); /* inferred from screenshot */
  position: absolute;
  z-index: var(--elevation-z-dropdown, 10000);
  transition: opacity var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out),
              transform var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.dropdown-menu .dropdown-item {
  color: var(--colors-text-inverse, #fafaf9);
  font-family: var(--typography-body-family, 'HarveySansFont', sans-serif);
  font-size: 16px;
  font-weight: 400;
  padding: var(--spacing-8, 8px) var(--spacing-12, 12px);
  text-decoration: none;
  display: block;
  border-radius: var(--radius-sm, 3px); /* inferred from screenshot */
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.dropdown-menu .dropdown-item:hover {
  background-color: var(--colors-surface-dark, #1f1d1a);
}
```

</details>
### Links

#### Standard Link
Inline text links, typically within body copy.
```css
.link-standard {
  color: var(--colors-primary, #0f0e0d);
  font-family: var(--typography-body-family, 'HarveySansFont', sans-serif);
  font-size: 16px;
  font-weight: 400;
  text-decoration: none;
  transition: color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out),
              text-decoration var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.link-standard:hover {
  color: var(--colors-text-muted, #706d66); /* inferred from screenshot */
  text-decoration: underline;
}

.link-standard:visited {
  color: var(--colors-primary, #0f0e0d); /* inferred from screenshot */
}
```


<details>
<summary>Secondary Link</summary>

Less prominent links, such as "Learn More" or footer links.
```css
.link-secondary {
  color: var(--colors-text-muted, #706d66);
  font-family: var(--typography-caption-family, 'HarveySansFont', sans-serif);
  font-size: 14px;
  font-weight: 400;
  text-decoration: none;
  transition: color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.link-secondary:hover {
  color: var(--colors-primary, #0f0e0d); /* inferred from screenshot */
  text-decoration: underline; /* inferred from screenshot */
}

.link-secondary:visited {
  color: var(--colors-text-muted, #706d66); /* inferred from screenshot */
}
```

</details>
### Badges

#### Status Badge - In Progress
A small badge indicating a status, like "In progress" on documents.
```css
.badge-status-inprogress {
  background-color: var(--colors-badge-in-progress-bg, #f6f202);
  color: var(--colors-badge-in-progress-text, #33312c);
  font-family: var(--typography-caption-family, 'HarveySansFont', sans-serif);
  font-size: 12px; /* inferred from screenshot */
  font-weight: 500; /* inferred from screenshot */
  padding: 4px 8px; /* inferred from screenshot */
  border-radius: var(--radius-md, 4px);
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
```

## 5. Layout Principles
-   **Spacing System**: Harvey utilizes a comprehensive spacing scale based on a `4px` unit, ensuring consistent visual rhythm and hierarchy.
    -   Base: `4px`
    -   Scale: `[4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 128]`
    -   Usage Context:
        -   `4px`, `8px`: Micro-spacing for inline elements, icon-text separation.
        -   `12px`, `16px`: Padding within small components, spacing between form elements.
        -   `20px`, `24px`: Vertical rhythm between content blocks, component internal padding.
        -   `32px`, `40px`: Section padding, spacing between major components.
        -   `48px`, `64px`: Large section breaks, significant vertical separation.
        -   `128px`: Hero section padding, full page vertical separation.
-   **Grid & Container** _Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._:
    -   Max Width: `1728px` (from `--max-width-page-width`)
    -   Columns: 12 (inferred from common practice)
    -   Gutter: `32px` (inferred from screenshot)
    -   Section Padding: `64px` vertical, `48px` horizontal (inferred from screenshot)
-   **Whitespace Philosophy**: Whitespace is a critical element in Harvey's design, used to create a sense of calm and focus. Generous padding and margins around content blocks, particularly large `64px` vertical spacing between sections, ensure elements breathe and hierarchy is clear. This ample negative space emphasizes the content and prevents visual clutter, aligning with a professional and premium aesthetic.
-   **Border Radius Scale**:
    -   `sm`: `3px` — Subtle rounding for checkboxes or very small elements.
    -   `md`: `4px` — Standard rounding for buttons, input fields, and badges.
    -   `lg`: `8px` — More pronounced rounding for cards and larger containers.
    -   `full`: `9999px` — Used for circular elements like avatars or pills.

## 6. Depth & Elevation
Harvey uses subtle shadows and a precise z-index hierarchy to create depth and manage overlapping content, particularly for interactive elements.

-   **Base (z-0)**: `-1` — Used for background `canvas` elements that sit beneath all content.
-   **Interactive (z-1)**: `1` — Applied to mobile dropdown menus or elements that appear above base content but below main navigation.
-   **Header (z-2)**: `100` — Reserved for the fixed `header` navigation bar, ensuring it always stays on top of scrolling page content.
-   **Dropdown (z-3)**: `10000` — Used for complex dropdown menus, ensuring they overlay navigation and content.
-   **Modal (z-4)**: `2147483647` — The highest z-index, reserved for critical overlays like the `transcend-consent-manager` modal, ensuring it is always visible above all other elements.

Shadow Philosophy: The design employs a single, subtle shadow for interactive elements like cards on hover. This `rgba(0, 0, 0, 0.1) 0px 10px 15px -3px, rgba(0, 0, 0, 0.1) 0px 4px 6px -4px` shadow provides a gentle lift, indicating interactivity without being overly dramatic. It's used sparingly to highlight focus or elevate components, maintaining the clean and uncluttered visual theme.

## 7. Do's and Don'ts

### Do's
-   Use `HarveySerifFont` `80px` `500` for the main page title on `background #fafaf9` to establish brand authority.
-   Ensure body text in `HarveySansFont` `16px` `400` on `background #fafaf9` maintains a `18.46:1` contrast ratio with `text-primary #0f0e0d`.
-   Apply `border-radius: 4px` to all `button` components and `input` fields for a consistent, soft edge.
-   Use `spacing-32 (32px)` for horizontal padding between main content blocks to ensure ample breathing room.
-   Highlight "In Progress" status with `badge-in-progress-bg #f6f202` and `badge-in-progress-text #33312c` for clear visibility.
-   Set `primary button` background to `button-primary-bg #0f0e0d` with `button-primary-text #fafaf9` for high-impact calls-to-action.
-   Ensure all form inputs display a `box-shadow: 0 0 0 2px #8f8b85, 0 0 0 4px #8f8b85` on `:focus` for accessibility.
-   Use `text-muted #706d66` for secondary links on `background #fafaf9` where the contrast ratio is `4.94:1`, passing AA.
-   Maintain `text-primary #0f0e0d` on `surface #f2f1f0` with a `17.1:1` contrast ratio for headings within light containers.
-   Pair `text #33312c` on `accent #f6f202` for a `10.9:1` contrast ratio, ensuring badge readability.

### Don'ts
-   Do not use `text-muted #706d66` for primary body text on `background #fafaf9`; its `4.94:1` ratio is too low for AAA.
-   Avoid introducing `border-radius` values other than `3px`, `4px`, or `8px` to maintain visual consistency.
-   Never use `text-secondary #8f8b85` as primary text on `background #fafaf9`; its `3.1:1` ratio fails AA.
-   Do not use `spacing` values outside the defined `[4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 128]` scale.
-   Do not apply `elevation.card` shadow to every component; reserve it for interactive `card-standard:hover` states.
-   Avoid using `HarveySerifFont` for body text; it is specifically for `display` titles.
-   Do not use `button-ghost-text #0f0e0d` on `background-dark #0f0e0d` as it would have insufficient contrast.
-   Avoid placing `text-inverse #fafaf9` on `accent #f6f202`; the contrast ratio of `1.07:1` fails AA.
-   Do not use `text-inverse #ffffff` on `background #fafaf9`; the contrast is too low.
-   Do not use `font-weight: 400` for `H1` or `H2` titles; `font-weight: 500` is required for headings.

## 8. Responsive Behavior
_Note: breakpoints below are actual measurements from the source. Adjust to the brand's actual media queries when implementing._

-   **Measured Breakpoints**:
    -   **Mobile Small** (~640px): Layouts stack vertically; typography scales down.
    -   **Tablet** (~768px): Navigation may transition to a hamburger menu; two-column layouts emerge.
    -   **Desktop** (~1106px): Full desktop navigation appears; multi-column content layouts are enabled.
-   **Touch Targets**:
    -   Interactive elements like buttons and navigation links maintain a minimum touch target size of `48px` x `48px` (inferred from screenshot).
    -   Ensure a minimum of `8px` spacing between adjacent touch targets for comfortable interaction.
-   **Collapsing Strategy**:
    -   Navigation: The top navigation bar collapses into a hamburger menu below `768px`; primary CTA buttons remain visible.
    -   Cards: Multi-column card layouts stack vertically on screens smaller than `768px`, maintaining `32px` vertical spacing.
    -   Typography: Display `80px` titles scale down to `36px` on mobile to fit screen width, maintaining `line-height: 1.2`.
    -   Padding: Horizontal section padding reduces from `48px` to `24px` on mobile for better content utilization.
    -   Forms: Form fields maintain `12px 16px` padding but may stack vertically below `768px` for single-column input.
    -   Spacing: Large `64px` vertical section spacing reduces to `32px` on mobile to optimize screen real estate.

## 9. Agent Prompt Guide
-   **Quick Color Reference**:
    -   `primary`: `#0f0e0d`
    -   `background`: `#fafaf9`
    -   `text-primary`: `#0f0e0d`
    -   `text-inverse`: `#fafaf9`
    -   `accent`: `#f6f202`
    -   `surface`: `#f2f1f0`
    -   `surface-dark`: `#1f1d1a`
    -   `text-muted`: `#706d66`
    -   `text-secondary`: `#8f8b85`
    -   `border`: `#cccac6`
    -   `border-dark`: `#33312c`
    -   `focus-ring`: `#8f8b85`
-   **Iteration Guide**:
    1.  Always use `button-primary-bg #0f0e0d` with `button-primary-text #fafaf9` for main CTAs.
    2.  Ensure display typography uses `HarveySerifFont 80px 500` for hero sections.
    3.  Apply `spacing` values from the `[4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 128]` scale.
    4.  All interactive components should have `border-radius: 4px` (md).
    5.  Cards should default to `surface-dark #1f1d1a` background with `text-inverse #fafaf9`.
    6.  Primary buttons should have a minimum height of `48px` (inferred from screenshot).
    7.  Input fields must show `box-shadow: 0 0 0 2px #8f8b85, 0 0 0 4px #8f8b85` on focus.
    8.  Navigation links should transition `color` on hover using `200ms ease-in-out`.
    9.  Use `z-navigation 100` for the main header and `z-dropdown 10000` for dropdowns.
    10. Ensure text `text-primary #0f0e0d` on `background #fafaf9` maintains AAA contrast.
    11. Implement responsive stacking of content blocks below `768px` viewport width.
    12. Apply `elevation.card` shadow only on hover for `card-standard` components.

<!-- DESIGNMD_VALIDATOR_WARNINGS
{
  "version": 1,
  "generatedAt": "2026-10-10T13:55:37.337Z",
  "summary": {
    "unpairedBanned": 1,
    "bannedPhrase": 0,
    "total": 1
  },
  "warnings": [
    {
      "kind": "unpaired-banned-word",
      "term": "modern",
      "sentence": "The system incorporates `canvas` animations and `cssAnimations` for subtle dynamic touches, contributing to a modern, responsive user experience."
    }
  ]
}
-->
