---
name: Fireworks.ai
url: https://fireworks.ai
colors:
  primary: '#6720ff'
  primary-hover: '#5d1ce6' # inferred from screenshot
  secondary: '#1863dc'
  secondary-hover: '#1659c6' # inferred from screenshot
  background: '#ffffff'
  text-primary: '#000000'
  text-secondary: '#212121'
  text-inverse: '#ffffff'
  text-accent-light: '#e0d1ff'
  surface-light: '#e6eaf4'
  surface-tint: '#f4f4f4'
  border: '#e6eaf4' # inferred from screenshot
  dark-background: '#000000'
  dark-text-primary: '#ffffff'
  dark-text-muted: '#e6eaf4' # inferred from screenshot (footer links)
  dark-primary: '{colors.primary}'
  dark-secondary: '{colors.secondary}'
typography:
  display:
    family: 'Inter'
    size: 60px
    weight: 700
    line-height: 1.2
  heading-xl:
    family: 'Inter'
    size: 48px
    weight: 700
    line-height: 1.2
  heading-lg:
    family: 'Inter'
    size: 36px
    weight: 700
    line-height: 1.2
  heading-md:
    family: 'Inter'
    size: 24px
    weight: 700
    line-height: 1.2
  heading-sm:
    family: 'Inter'
    size: 20px
    weight: 400
    line-height: 1.5
  body:
    family: 'Inter'
    size: 18px
    weight: 400
    line-height: 1.5
  body-sm:
    family: 'Inter'
    size: 16px
    weight: 400
    line-height: 1.5
  caption:
    family: 'Inter'
    size: 14px
    weight: 400
    line-height: 1.5
  small:
    family: 'Inter'
    size: 12px
    weight: 400
    line-height: 1.5
  accent:
    family: 'Favorit'
    size: 14px
    weight: 550
    line-height: 1.5
spacing:
  base: 4px
  scale: [4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96]
radius:
  xs: 2px
  sm: 4px
  md: 8px
  pill: 50px
elevation:
  card: 'rgba(172, 171, 171, 0.3) 0px -1px 10px 0px' # inferred from screenshot, cookie banner
  hero-element: 'rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 49.175px 13.769px 0px, rgba(0, 0, 0, 0.01) 0px 31.472px 12.458px 0px, rgba(0, 0, 0, 0.05) 0px 17.703px 10.491px 0px, rgba(0, 0, 0, 0.09) 0px 7.868px 7.868px 0px, rgba(0, 0, 0, 0.1) 0px 1.967px 4.59px 0px'
motion:
  duration-base: '200ms'
  easing-standard: 'ease-in-out'
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.text-inverse}'
    radius: '{radius.sm}'
    padding: '12px 16px'
  button-secondary:
    bg: '{colors.background}'
    text: '{colors.text-primary}'
    border: '1px solid {colors.text-primary}'
    radius: '{radius.sm}'
    padding: '12px 16px'
  button-ghost:
    bg: 'transparent'
    text: '{colors.secondary}'
    radius: '{radius.xs}'
    padding: '8px 27px'
  card:
    bg: '{colors.background}'
    radius: '{radius.md}'
    shadow: '{elevation.card}'
  input-text:
    bg: '{colors.background}'
    text: '{colors.text-primary}'
    border: '1px solid {colors.border}'
    radius: '{radius.sm}'
    padding: '12px 16px'
---

# Design System Inspired by Fireworks.ai

## 1. Visual Theme & Atmosphere
Fireworks.ai presents a high-tech, data-driven aesthetic characterized by a striking combination of deep purple (`#6720ff`) and vibrant blue (`#1863dc`) accents against a predominantly dark (`#000000`) and white (`#ffffff`) canvas. The layout emphasizes clarity and spaciousness, utilizing the Inter font family with strong, bold headings up to 60px/700 weight to convey authority and precision. Subtle animations, such as the `animate-ping` effect on hero elements, introduce a dynamic, responsive feel without being distracting.

The brand's visual identity is reinforced through custom data visualizations, like the bar chart using purple and orange (inferred as `#ff8c00` for the orange, not extracted), which convey complex information clearly. The overall impression is one of sophisticated technology and robust performance, with interactive elements designed for efficient user engagement. The use of generous padding and a structured grid ensures content is easily digestible, reflecting a focus on powerful, yet accessible AI solutions.

**Key Characteristics**:
- **Primary Purple**: `#6720ff` for key actions and branding.
- **Accent Blue**: `#1863dc` for secondary CTAs and links.
- **High Contrast**: `#000000` text on `#ffffff` backgrounds.
- **Bold Typography**: Inter 60px/700 for impactful headlines.
- **Subtle Motion**: `animate-ping` for dynamic highlights.
- **Rounded Corners**: 4px radius for interactive elements.
- **Ample Whitespace**: Structured content with generous padding (e.g., 64px).

## 2. Color Palette & Roles
The Fireworks.ai color palette is built around a core set of brand colors, a neutral scale, and specific interactive states, supporting both light and dark UI contexts.

-   **Primary**: `#6720ff` — The dominant brand color, used for primary calls-to-action, key branding elements, and prominent highlights.
-   **Primary Hover**: `#5d1ce6` (inferred from screenshot) — A slightly darker shade of the primary purple, used for hover states on primary interactive elements.
-   **Secondary**: `#1863dc` — A vibrant blue used for secondary calls-to-action, links, and interactive elements, providing visual distinction from the primary purple.
-   **Secondary Hover**: `#1659c6` (inferred from screenshot) — A slightly darker shade of the secondary blue for hover states on secondary interactive elements.
-   **Background**: `#ffffff` — The default background for most content sections, ensuring high readability for dark text.
-   **Text Primary**: `#000000` — The main text color used on light backgrounds, providing AAA contrast.
-   **Text Secondary**: `#212121` — A slightly lighter black used for secondary text, still maintaining AAA contrast on white.
-   **Text Inverse**: `#ffffff` — Used for text on dark backgrounds, such as primary buttons or dark sections.
-   **Text Accent Light**: `#e0d1ff` — A very light purple used as a subtle accent text color, particularly on primary purple backgrounds.
-   **Surface Light**: `#e6eaf4` — A light gray used for subtle background tints, borders, and muted text in dark contexts.
-   **Surface Tint**: `#f4f4f4` — Another light gray, used for subtle background variations or containers.
-   **Border**: `#e6eaf4` (inferred from screenshot) — A light gray used for subtle borders on inputs and cards.
-   **Dark Background**: `#000000` — The background for dark-themed sections, footer, and hero areas.
-   **Dark Text Primary**: `#ffffff` — Primary text color when displayed on dark backgrounds.
-   **Dark Text Muted**: `#e6eaf4` (inferred from screenshot) — Muted text color for secondary information or links within dark sections.

## 3. Typography Rules
The typography system for Fireworks.ai leverages two distinct font families, Inter and Favorit, to establish a clear hierarchy and convey a modern, professional tone.

-   **Font Family**:
    -   Primary: `'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol'`
    -   Secondary/Accent: `'Favorit', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol'`
    -   Monospace: `'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, Courier, monospace`

-   **Hierarchy**:
    -   **Display**: `Inter` `60px` `700` · line-height `1.2` · tracking `-.015em` (inferred) · Used for hero headlines.
    -   **Heading XL**: `Inter` `48px` `700` · line-height `1.2` · tracking `-.015em` (inferred) · Major section titles.
    -   **Heading LG**: `Inter` `36px` `700` · line-height `1.2` · tracking `-.015em` (inferred) · Main content headings.
    -   **Heading MD**: `Inter` `24px` `700` · line-height `1.2` · tracking `none` · Sub-section titles.
    -   **Heading SM**: `Inter` `20px` `400` · line-height `1.5` · tracking `none` · Card titles or prominent body text.
    -   **Body**: `Inter` `18px` `400` · line-height `1.5` · tracking `none` · Standard paragraph text.
    -   **Body SM**: `Inter` `16px` `400` · line-height `1.5` · tracking `none` · Secondary body text or list items.
    -   **Caption**: `Inter` `14px` `400` · line-height `1.5` · tracking `none` · Small descriptive text, metadata.
    -   **Small**: `Inter` `12px` `400` · line-height `1.5` · tracking `none` · Legal text, footnotes.
    -   **Accent**: `Favorit` `14px` `550` · line-height `1.5` · tracking `none` · Used for pre-headings or specific callouts.

-   **Principles**:
    -   Headings consistently use `Inter` at `700` weight for strong visual impact and clear hierarchy.
    -   Body text relies on `Inter` `400` weight at 18px or 16px for optimal readability across content blocks.
    -   The `Favorit` typeface is reserved for specific accent elements, providing a distinct, modern touch without overwhelming the primary `Inter` family.
    -   Line heights are generous (1.2 for headings, 1.5 for body) to ensure comfortable reading and ample vertical rhythm.
    -   Tracking is generally tight for display and heading sizes to maintain visual density, while body text uses normal tracking.

## 4. Component Stylings

### Buttons
Buttons are designed with clear visual hierarchy and distinct interaction states, using the brand's primary purple and secondary blue. All buttons feature a `200ms ease-in-out` transition for smooth feedback.

**Primary Button**
A prominent button for key actions, featuring a solid purple background and inverse white text.
```css
.button-primary {
  background-color: var(--color-primary, #6720ff);
  color: var(--color-text-inverse, #ffffff);
  font-family: var(--typography-body-family, 'Inter');
  font-size: 14px; /* from extracted buttons */
  font-weight: 550; /* from extracted buttons */
  padding: 12px 16px; /* from extracted buttons */
  border: none;
  border-radius: var(--radius-sm, 4px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.button-primary:hover {
  background-color: var(--color-primary-hover, #5d1ce6); /* inferred from screenshot */
}

.button-primary:active {
  background-color: color-mix(in srgb, var(--color-primary, #6720ff) 80%, black); /* inferred from screenshot */
}

.button-primary:disabled {
  background-color: color-mix(in srgb, var(--color-primary, #6720ff) 50%, white); /* inferred from screenshot */
  cursor: not-allowed;
}
```

**Secondary Button**
A button for less critical actions, with a transparent background and a border matching the primary text color.
```css
.button-secondary {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #000000);
  font-family: var(--typography-body-family, 'Inter');
  font-size: 14px; /* from extracted buttons */
  font-weight: 550; /* from extracted buttons */
  padding: 12px 16px; /* from extracted buttons */
  border: 1px solid var(--color-text-primary, #000000); /* inferred from screenshot */
  border-radius: var(--radius-sm, 4px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out),
              border-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out),
              color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.button-secondary:hover {
  background-color: var(--color-surface-light, #e6eaf4); /* inferred from screenshot */
  border-color: var(--color-text-primary, #000000);
}

.button-secondary:active {
  background-color: var(--color-surface-tint, #f4f4f4); /* inferred from screenshot */
  border-color: var(--color-text-primary, #000000);
}

.button-secondary:disabled {
  color: color-mix(in srgb, var(--color-text-primary, #000000) 50%, white); /* inferred from screenshot */
  border-color: color-mix(in srgb, var(--color-text-primary, #000000) 50%, white); /* inferred from screenshot */
  cursor: not-allowed;
}
```

**Ghost Button**
A text-only button for tertiary actions, often used in navigation or cookie banners, with a transparent background and secondary blue text.
```css
.button-ghost {
  background-color: transparent;
  color: var(--color-secondary, #1863dc);
  font-family: var(--typography-body-family, 'Inter');
  font-size: 14px; /* from extracted buttons */
  font-weight: 550; /* from extracted buttons */
  padding: 8px 27px; /* from extracted buttons */
  border: none;
  border-radius: var(--radius-xs, 2px); /* from extracted buttons */
  cursor: pointer;
  transition: color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out),
              filter var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.button-ghost:hover {
  filter: brightness(0.9); /* from pseudoStates */
  color: var(--color-secondary-hover, #1659c6); /* inferred from screenshot */
}

.button-ghost:active {
  filter: brightness(0.8); /* inferred from screenshot */
  color: color-mix(in srgb, var(--color-secondary, #1863dc) 80%, black); /* inferred from screenshot */
}

.button-ghost:disabled {
  color: color-mix(in srgb, var(--color-secondary, #1863dc) 50%, white); /* inferred from screenshot */
  cursor: not-allowed;
}
```

### Cards & Containers
Cards are used to group related content, featuring a white background, rounded corners, and a subtle shadow for elevation.

**Standard Card**
A basic content container with a light background and a soft shadow.
```css
.card {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #000000);
  padding: var(--spacing-40, 40px); /* inferred from screenshot */
  border-radius: var(--radius-md, 8px);
  box-shadow: var(--elevation-card, rgba(172, 171, 171, 0.3) 0px -1px 10px 0px);
  transition: box-shadow var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.card:hover {
  box-shadow: rgba(172, 171, 171, 0.4) 0px -2px 15px 0px; /* inferred from screenshot */
}
```

### Inputs & Forms
Form elements are clean and functional, designed for clarity and ease of use.

**Text Input**
A standard text input field with a light background, subtle border, and a clear focus state.
```css
.input-text {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #000000);
  font-family: var(--typography-body-family, 'Inter');
  font-size: var(--typography-body-sm-size, 16px); /* inferred from screenshot */
  font-weight: var(--typography-body-sm-weight, 400); /* inferred from screenshot */
  padding: 12px 16px;
  border: 1px solid var(--color-border, #e6eaf4);
  border-radius: var(--radius-sm, 4px);
  transition: border-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out),
              box-shadow var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.input-text:focus {
  border-color: var(--color-secondary, #1863dc);
  outline: 2px solid var(--color-secondary, #1863dc); /* from pseudoStates */
  outline-offset: 2px; /* from pseudoStates */
  box-shadow: 0 0 0 1px var(--color-secondary, #1863dc); /* inferred from screenshot */
}

.input-text:disabled {
  background-color: var(--color-surface-light, #e6eaf4);
  color: var(--color-text-muted, #6b6b6b); /* inferred from screenshot */
  cursor: not-allowed;
}
```

**Form Label**
Labels for form fields, using the primary text color.
```css
.form-label {
  color: var(--color-text-primary, #000000);
  font-family: var(--typography-body-sm-family, 'Inter');
  font-size: var(--typography-body-sm-size, 16px);
  font-weight: var(--typography-body-sm-weight, 400);
  margin-bottom: var(--spacing-8, 8px); /* inferred from screenshot */
  display: block;
}
```

**Checkbox/Radio**
Custom-styled checkboxes with a primary blue checked state.
```css
.checkbox-input {
  appearance: none;
  width: 18px; /* inferred from screenshot */
  height: 18px; /* inferred from screenshot */
  border: 1px solid var(--color-border, #e6eaf4); /* inferred from screenshot */
  border-radius: var(--radius-xs, 2px);
  background-color: var(--color-background, #ffffff);
  cursor: pointer;
  position: relative;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out),
              border-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.checkbox-input:checked {
  background-color: var(--color-secondary, #1863dc); /* from pseudoStates */
  border-color: var(--color-secondary, #1863dc);
}

.checkbox-input:checked::after {
  content: '';
  position: absolute;
  top: 3px; /* inferred from screenshot */
  left: 6px; /* inferred from screenshot */
  width: 5px; /* inferred from screenshot */
  height: 10px; /* inferred from screenshot */
  border: solid var(--color-text-inverse, #ffffff);
  border-width: 0 2px 2px 0;
  transform: rotate(45deg); /* from pseudoStates */
}

.checkbox-input:focus {
  outline: 2px solid var(--color-secondary, #1863dc); /* from pseudoStates */
  outline-offset: 2px; /* from pseudoStates */
}
```

### Navigation

**Top Navigation Bar**
A fixed header bar providing global navigation and brand identity.
```css
.nav-bar {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #000000);
  padding: var(--spacing-24, 24px) var(--spacing-64, 64px); /* inferred from screenshot */
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: sticky; /* inferred from screenshot */
  top: 0;
  width: 100%;
  z-index: 100; /* from zIndexValues */
  box-shadow: 0 1px 0 rgba(0,0,0,0.05); /* inferred from screenshot */
}
```

**Navigation Link**
Individual links within the navigation bar, typically `14px` and `550` weight.
```css
.nav-link {
  color: var(--color-text-primary, #000000);
  font-family: var(--typography-accent-family, 'Favorit');
  font-size: var(--typography-accent-size, 14px);
  font-weight: var(--typography-accent-weight, 550);
  text-decoration: none;
  padding: var(--spacing-8, 8px) var(--spacing-12, 12px); /* inferred from screenshot */
  transition: color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.nav-link:hover {
  color: var(--color-secondary, #1863dc);
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--color-secondary, #1863dc);
  position: relative;
}

.nav-link.active::after,
.nav-link[aria-current="page"]::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 2px;
  background-color: var(--color-secondary, #1863dc); /* inferred from screenshot */
}
```

**Dropdown Menu**
A menu that appears on hover or click, typically for navigation items with sub-sections.
```css
.dropdown-menu {
  background-color: var(--color-background, #ffffff);
  border: 1px solid var(--color-border, #e6eaf4); /* inferred from screenshot */
  border-radius: var(--radius-sm, 4px);
  box-shadow: 0px 4px 8px rgba(0,0,0,0.1); /* inferred from screenshot */
  padding: var(--spacing-16, 16px) 0;
  position: absolute;
  min-width: 180px; /* inferred from screenshot */
  z-index: 50; /* inferred from screenshot */
  opacity: 0;
  visibility: hidden;
  transform: translateY(10px);
  transition: opacity var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out),
              transform var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.dropdown-menu.open {
  opacity: 1;
  visibility: visible;
  transform: translateY(0);
}

.dropdown-menu-item {
  color: var(--color-text-primary, #000000);
  font-family: var(--typography-body-sm-family, 'Inter');
  font-size: var(--typography-body-sm-size, 16px);
  font-weight: var(--typography-body-sm-weight, 400);
  padding: var(--spacing-8, 8px) var(--spacing-16, 16px);
  text-decoration: none;
  display: block;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out),
              color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.dropdown-menu-item:hover {
  background-color: var(--color-surface-light, #e6eaf4);
  color: var(--color-secondary, #1863dc);
}
```

### Links

**Standard Link**
Inline text links, typically using the secondary blue color.
```css
.standard-link {
  color: var(--color-secondary, #1863dc);
  text-decoration: none;
  font-family: var(--typography-body-sm-family, 'Inter');
  font-size: var(--typography-body-sm-size, 16px);
  font-weight: var(--typography-body-sm-weight, 400);
  transition: color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out),
              text-decoration-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.standard-link:hover {
  color: var(--color-secondary-hover, #1659c6);
  text-decoration: underline;
  text-decoration-color: var(--color-secondary-hover, #1659c6);
}

.standard-link:visited {
  color: color-mix(in srgb, var(--color-secondary, #1863dc) 80%, black); /* inferred from screenshot */
}
```

**Secondary Link**
Links used in less prominent areas, such as footers or captions, often with a muted text color.
```css
.secondary-link {
  color: var(--color-dark-text-muted, #e6eaf4); /* used in dark footer */
  text-decoration: none;
  font-family: var(--typography-caption-family, 'Inter');
  font-size: var(--typography-caption-size, 14px);
  font-weight: var(--typography-caption-weight, 400);
  transition: color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease-in-out);
}

.secondary-link:hover {
  color: var(--color-secondary, #1863dc); /* inferred from screenshot */
  text-decoration: underline;
}

.secondary-link:visited {
  color: color-mix(in srgb, var(--color-dark-text-muted, #e6eaf4) 80%, black); /* inferred from screenshot */
}
```

### Badges
**Status Badge - New**
A small, green "NEW" badge used to highlight new features or models.
```css
.badge-new {
  background-color: #008000; /* inferred from screenshot */
  color: var(--color-text-inverse, #ffffff);
  font-family: var(--typography-small-family, 'Inter');
  font-size: var(--typography-small-size, 12px);
  font-weight: var(--typography-small-weight, 400);
  padding: 2px 6px; /* inferred from screenshot */
  border-radius: var(--radius-xs, 2px);
  text-transform: uppercase;
  letter-spacing: 0.05em; /* inferred from screenshot */
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
```

## 5. Layout Principles

-   **Spacing System**: The spacing system is built on a `4px` base unit, creating a flexible and consistent vertical and horizontal rhythm.
    -   Base: `4px`
    -   Scale: `[4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96]`
    -   Usage Context:
        -   `4px`: Smallest element spacing, e.g., icon to text.
        -   `8px`: Spacing between form labels and inputs, list items.
        -   `12px`: Padding inside small buttons, spacing between minor elements.
        -   `16px`: Standard padding for buttons, input fields, and small cards.
        -   `20px`: Vertical spacing between paragraphs or list groups.
        -   `24px`: Padding for navigation items, spacing between distinct components.
        -   `32px`: Spacing between major content blocks or card groups.
        -   `40px`: Padding inside larger cards or sections.
        -   `48px`: Vertical spacing for section headers.
        -   `64px`: Generous section padding, hero content spacing.
        -   `80px`: Large vertical separation for distinct page sections.
        -   `96px`: Maximum section spacing, often for hero sections.

-   **Grid & Container** *(Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density.)*:
    -   Max Width: `1440px` (inferred from screenshot)
    -   Columns: `12` (inferred from screenshot)
    -   Gutter: `24px` (inferred from screenshot)
    -   Section Padding: `0 64px` (inferred from screenshot)

-   **Whitespace Philosophy**: Fireworks.ai employs a philosophy of generous whitespace to enhance readability and create a sense of sophistication and clarity. Ample padding and margins around content blocks prevent visual clutter, allowing key information, such as headlines and data visualizations, to stand out. This open layout reinforces the brand's focus on precision and ease of understanding complex AI concepts.

-   **Border Radius Scale**:
    -   `xs`: `2px` — Minimal rounding for cookie banner buttons.
    -   `sm`: `4px` — Standard rounding for buttons, input fields, and small badges.
    -   `md`: `8px` — Moderate rounding for cards and larger containers.
    -   `pill`: `50px` — Used for highly rounded elements, such as tags or very wide buttons.

## 6. Depth & Elevation

The elevation system defines clear stacking contexts and visual depth using subtle shadows and explicit z-index values.

-   **Flat (z-0)**: `none` — Default state for most content, no visible shadow.
-   **Content (z-1)**: `rgba(172, 171, 171, 0.3) 0px -1px 10px 0px` — Used for cards and interactive elements that need a subtle lift from the background.
-   **Interactive (z-10)**: `rgba(0, 0, 0, 0.1) 0px 1.967px 4.59px 0px` (part of hero-element shadow) — Applied to elements like dropdowns or tooltips that appear above content.
-   **Header (z-100)**: `0 1px 0 rgba(0,0,0,0.05)` (inferred) — Fixed navigation headers that need to stay above all scrollable content.
-   **Overlay (z-999999)**: `none` — For cookie consent banners or persistent UI elements that must always be on top of everything else.

**Shadow Philosophy**: Fireworks.ai uses shadows sparingly and subtly to provide a sense of depth and hierarchy without feeling heavy. The primary shadow is a soft, diffused effect, indicating interactive elements or content blocks that are distinct from the main background. More complex, multi-layered shadows are reserved for hero-level elements to create a dramatic, immersive effect.

## 7. Do's and Don'ts

### Do's
-   **Do** use `Inter` `700` weight for all headings (Display, H1, H2, H3, H4) to maintain a strong, consistent hierarchy.
-   **Do** apply the `primary` color (`#6720ff`) for the `Primary Button` background and brand highlights.
-   **Do** ensure all body text uses `#000000` on `#ffffff` backgrounds for an AAA contrast ratio of 21:1.
-   **Do** utilize `spacing-64` (64px) for generous vertical padding between major content sections.
-   **Do** use `border-radius: 4px` for `Primary Buttons` and `Text Inputs` to provide a consistent soft-edged feel.
-   **Do** set `Navigation Links` in `Favorit` `14px` `550` weight for a distinct, modern navigation style.
-   **Do** apply `secondary` color (`#1863dc`) for all interactive links and `Ghost Buttons`.
-   **Do** use the `badge-new` component with `#008000` background to highlight new features or models.
-   **Do** provide a `2px` `outline-offset` with `color-secondary` (`#1863dc`) for all `:focus` states on inputs.

### Don'ts
-   **Don't** use `text-accent-light` (`#e0d1ff`) on `background` (`#ffffff`) as it fails AA contrast with a ratio of 1.43:1.
-   **Don't** introduce custom spacing values; adhere strictly to the `4px` base scale `[4, 8, ..., 96]`.
-   **Don't** use `Inter` `400` weight for headings; reserve it for `Body` text to maintain typographic hierarchy.
-   **Don't** apply `box-shadow: none` to `Cards`; they should always have `elevation-card` (`rgba(172, 171, 171, 0.3) 0px -1px 10px 0px`).
-   **Don't** use `primary` color (`#6720ff`) for standard inline links; reserve `secondary` color (`#1863dc`) for this purpose.
-   **Don't** use a `border-radius` larger than `8px` on standard `Cards` to avoid an overly rounded appearance.
-   **Don't** use arbitrary transition durations; stick to `motion-duration-base` (`200ms`) for interactive elements.
-   **Don't** use `text-secondary` (`#212121`) for text on `dark-background` (`#000000`); use `text-inverse` (`#ffffff`).

## 8. Responsive Behavior
-   **Breakpoints**:
    -   **Mobile Small** (~352px): Adjust typography to `caption` for smaller screens.
    -   **Mobile Large** (~425px): Collapse navigation into a hamburger menu.
    -   **Tablet** (~576px): Stack cards vertically; adjust section padding to `32px`.
    -   **Desktop** (~768px): Reintroduce multi-column layouts; expand navigation.
    -   **Desktop Large** (~845px): Adjust layout for wider content presentation.

-   **Touch Targets**:
    -   Interactive elements like `Buttons` and `Links` should have a minimum tap area of `44px` by `44px` (inferred from best practices).
    -   Ensure a minimum `16px` clear space between touch targets to prevent accidental taps (inferred from best practices).

-   **Collapsing Strategy**:
    -   **Navigation**: The top navigation bar collapses into a hamburger menu on screens below `425px` width.
    -   **Cards**: Multi-column `Card` layouts transition to a single-column stack on screens below `576px`.
    -   **Typography**: `Display` and `Heading` font sizes scale down progressively on smaller viewports to maintain readability and fit.
    -   **Padding**: Horizontal section padding reduces from `64px` to `32px` on tablet and `16px` on mobile.
    -   **Forms**: Form inputs maintain full width, but their internal padding might slightly reduce on mobile.
    -   **Spacing**: Larger spacing values (e.g., `64px`, `80px`) are reduced to `32px` or `40px` on mobile to optimize vertical density.

## 9. Agent Prompt Guide

-   **Quick Color Reference**:
    -   `primary`: `#6720ff`
    -   `primary-hover`: `#5d1ce6`
    -   `secondary`: `#1863dc`
    -   `secondary-hover`: `#1659c6`
    -   `background`: `#ffffff`
    -   `text-primary`: `#000000`
    -   `text-secondary`: `#212121`
    -   `text-inverse`: `#ffffff`
    -   `text-accent-light`: `#e0d1ff`
    -   `surface-light`: `#e6eaf4`
    -   `surface-tint`: `#f4f4f4`
    -   `border`: `#e6eaf4`
    -   `dark-background`: `#000000`
    -   `dark-text-primary`: `#ffffff`
    -   `dark-text-muted`: `#e6eaf4`

-   **Iteration Guide**:
    1.  Always use `Inter` for all text, with `Favorit` reserved for specific accent elements like pre-headings.
    2.  Ensure `Primary Buttons` have a `background-color` of `#6720ff` and `color` of `#ffffff`.
    3.  Set `Body` text to `18px` `400` weight `Inter` with `line-height: 1.5`.
    4.  Apply `border-radius: 4px` for all interactive elements like `Buttons` and `Inputs`.
    5.  Use `spacing-64` (64px) for main section padding and `spacing-32` (32px) for internal component spacing.
    6.  All interactive elements must include a `transition` of `200ms ease-in-out` for property changes.
    7.  `Text Inputs` must display a `2px` `outline` of `#1863dc` with `2px` `outline-offset` on `:focus`.
    8.  `Navigation Links` should use `secondary` color (`#1863dc`) on `:hover` and for the active state.
    9.  `Cards` should always have the `elevation-card` shadow (`rgba(172, 171, 171, 0.3) 0px -1px 10px 0px`).
    10. Ensure text on `#ffffff` backgrounds uses `#000000` or `#212121` for AAA contrast.
    11. Implement responsive design by collapsing navigation below `425px` and stacking cards below `576px`.
    12. Use `dark-background: #000000` and `dark-text-primary: #ffffff` for all dark-themed sections.