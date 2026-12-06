---
name: fal
url: https://fal.ai
colors:
  background-light-purple: '#ece8ff'
  background-dark: '#161618'
  dark-surface: '#202022'
  background-white: '#ffffff'
  dark-primary-bg: '#2b0b6a'
  accent-blue: '#99edff'
  accent-dark: '#0d0b00'
  text-primary: '#000000'
  text-on-dark: '#dad4ff'
  text-inverse: '#fafafa'
  text-muted: '#494950'
  primary-link-hover: '#681de4'
  error-bg-dark: '#200305'
  error-text-dark: '#ffc2c5'
typography:
  display:
    family: 'focal'
    size: 30px
    weight: 600
    line-height: 1.2
  heading:
    family: 'focal'
    size: 18px
    weight: 500
    line-height: 1.5
  body:
    family: 'focal'
    size: 16px
    weight: 500
    line-height: 1.5
  small:
    family: 'focal'
    size: 14px
    weight: 500
    line-height: 1.5
  caption:
    family: 'focal'
    size: 13px
    weight: 500
    line-height: 1.5
  code:
    family: 'chivoMono'
    size: 14px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [4, 8, 12, 16, 20, 24, 32, 40, 96]
radius:
  xs: 2px
  sm: 4px
  full: 9999px
elevation:
  border-like: 'rgb(236, 232, 255) 0px 0px 0px 1px'
  focus-ring: '0 0 0 2px rgba(0, 0, 0, 0)'
motion:
  duration-base: '200ms'
  easing-standard: 'cubic-bezier(0.4, 0, 0.2, 1)'
components:
  button-primary:
    bg: '{colors.accent-blue}'
    text: '{colors.text-primary}'
    radius: '{radius.sm}'
    padding: '8px 16px'
  button-secondary:
    bg: '{colors.accent-dark}'
    text: '{colors.text-inverse}'
    radius: '{radius.sm}'
    padding: '8px 16px'
  button-ghost:
    bg: 'transparent'
    text: '{colors.accent-dark}'
    border: '1px solid {colors.accent-dark}'
    radius: '{radius.sm}'
    padding: '8px 16px'
  card:
    bg: '{colors.background-white}'
    radius: '{radius.sm}'
    shadow: '{elevation.border-like}'
  input:
    bg: '{colors.background-white}'
    text: '{colors.text-primary}'
    border: '1px solid #e0e0e0'
    radius: '{radius.sm}'
    padding: '10px 12px'
---

# Design System Inspired by fal

## 1. Visual Theme & Atmosphere
The fal design system presents a high-contrast, technically oriented aesthetic, primarily utilizing a vibrant light purple background (`#ece8ff`) paired with stark black text (`#000000`). Key interactive elements are highlighted with a bright light blue (`#99edff`) for primary calls-to-action and a deep, almost black, background (`#0d0b00`) for secondary actions. The overall impression is one of clarity and precision, with ample whitespace and a clean, modern sans-serif typography. The top navigation bar introduces a strong dark purple (`#2b0b6a`) which grounds the header and contrasts sharply with the main content area.

The visual language incorporates subtle animation through CSS keyframes, including `copy-text-shimmer` and `error-page-code-jolt`, suggesting a dynamic and responsive user experience. The use of distinct background colors for different sections, such as the light blue footer background (`#99edff`), creates clear visual segmentation. Components feature minimal border radii of `4px` and `2px`, maintaining a sense of soft modernity without appearing overly rounded.

**Key Characteristics**:
- High contrast: `#000000` text on `#ece8ff` background.
- Primary CTA: Light blue button (`#99edff`).
- Dark header: Deep purple (`#2b0b6a`).
- Clean typography: 'focal' sans-serif for all text.
- Subtle rounding: `4px` and `2px` border radii.
- CSS animations: `copy-text-shimmer` for dynamic elements.
- Ample whitespace: Clear separation between content blocks.

## 2. Color Palette & Roles
The fal color palette is built around a vibrant, high-contrast scheme, balancing light and dark tones with specific accent hues for interactivity and branding.

-   **Primary**
    -   **dark-primary-bg** (`#2b0b6a`) — Used for the main fixed navigation bar background, providing a strong brand presence.
    -   **accent-blue** (`#99edff`) — The primary interactive color, used for prominent call-to-action buttons like "Contact Sales" and section backgrounds.
    -   **accent-dark** (`#0d0b00`) — A deep, almost black, color used for secondary buttons like "Login" and "Try again", and as a text accent.

-   **Accent Colors**
    -   **background-light-purple** (`#ece8ff`) — The dominant background color for most content sections, offering a bright and clean canvas.
    -   **primary-link-hover** (`#681de4`) — A vibrant purple used for interactive link hover states, derived from the site's primary color variables.

-   **Interactive**
    -   **accent-blue** (`#99edff`) — Base background for primary interactive elements.
    -   **accent-dark** (`#0d0b00`) — Base background for secondary interactive elements.
    -   **primary-link-hover** (`#681de4`) — Specific color for link hover states.

-   **Neutral Scale**
    -   **text-primary** (`#000000`) — The main text color, used for headings, body copy, and most content on light backgrounds.
    -   **text-on-dark** (`#dad4ff`) — A light purple text color specifically designed for legibility on dark backgrounds.
    -   **text-inverse** (`#fafafa`) — A near-white text color used on very dark backgrounds, such as the secondary button.
    -   **text-muted** (`#494950`) — A medium gray used for less prominent text, such as descriptions or secondary information.

-   **Surface & Borders**
    -   **background-white** (`#ffffff`) — Used for specific surface elements like the cookie consent banner, providing a clean, distinct overlay.
    -   **dark-background** (`#161618`) — A very dark gray used for background elements in dark mode contexts or specific sections.
    -   **dark-surface** (`#202022`) — A slightly lighter dark gray used for surface elements within dark sections.

-   **Error & Warning**
    -   **error-bg-dark** (`#200305`) — A deep red background inferred for error notifications in a dark theme context.
    -   **error-text-dark** (`#ffc2c5`) — A light red text color inferred for error messages on dark backgrounds.

## 3. Typography Rules
-   **Font Family**: The primary typeface is 'focal', a modern sans-serif. For specific applications, 'public-sans-rounded' provides a softer, rounded alternative. Code blocks utilize 'chivoMono', a distinct monospace font.
    -   `font-family: 'focal', ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans", sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";`
    -   `font-family: 'publicSansRounded', ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans", sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji";`
    -   `font-family: 'chivoMono', ui-monospace, monospace;`

-   **Hierarchy**:
    -   **Display**: `focal` `30px` `600` · line-height `1.2` · tracking `none` · Used for prominent page titles and hero sections.
    -   **Heading**: `focal` `18px` `500` · line-height `1.5` · tracking `none` · Used for section titles and important sub-headings.
    -   **Body**: `focal` `16px` `500` · line-height `1.5` · tracking `none` · Standard text for paragraphs and general content.
    -   **Small**: `focal` `14px` `500` · line-height `1.5` · tracking `none` · Used for secondary information, form labels, and minor details.
    -   **Caption**: `focal` `13px` `500` · line-height `1.5` · tracking `none` · Smallest text for navigation links and legal disclaimers.
    -   **Code/Mono**: `chivoMono` `14px` `400` · line-height `1.5` · tracking `none` · Specifically for code snippets and technical output.

-   **Principles**
    -   Prioritize legibility with 'focal' as the primary font for all content, ensuring consistency.
    -   Maintain a clear visual hierarchy using distinct font sizes and weights, with `600` for display and `500` for most other text.
    -   Utilize `publicSansRounded` sparingly for specific, softer UI elements to add character without disrupting overall consistency.
    -   Ensure `1.5` line-height for body and smaller text to enhance readability across paragraphs.
    -   Employ 'chivoMono' exclusively for technical content, clearly distinguishing it from narrative text.

## 4. Component Stylings

### Buttons

Buttons on fal.ai are designed for clear interaction, featuring distinct background colors and subtle transitions. All buttons use `4px` border-radius for a consistent, slightly rounded aesthetic.

#### Primary Button
The primary button, like "Contact Sales," uses a vibrant light blue background and black text, signaling a key action. On hover, the background darkens slightly.

```css
.button-primary {
  background-color: var(--color-accent-blue, #99edff);
  color: var(--color-text-primary, #000000);
  font-family: var(--typography-body-family, 'focal');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 500);
  padding: 8px 16px;
  border: none;
  border-radius: var(--radius-sm, 4px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.button-primary:hover {
  background-color: color-mix(in srgb, var(--color-accent-blue, #99edff 90%, black 10%); /* inferred from screenshot */
}

.button-primary:active {
  background-color: color-mix(in srgb, var(--color-accent-blue, #99edff) 80%, black 20%); /* inferred from screenshot */
  transform: translateY(1px); /* inferred from screenshot */
}

.button-primary:disabled {
  opacity: 0.5; /* inferred from screenshot */
  cursor: not-allowed;
}

#### Secondary Button
The secondary button, like "Login" or "Try again," uses a dark background with inverse text, providing a strong but less prominent call to action.

```css
.button-secondary {
  background-color: var(--color-accent-dark, #0d0b00);
  color: var(--color-text-inverse, #fafafa);
  font-family: var(--typography-body-family, 'focal');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 600); /* Extracted from "Try again" button */
  padding: 8px 16px;
  border: none;
  border-radius: var(--radius-sm, 4px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.button-secondary:hover {
  background-color: color-mix(in srgb, var(--color-accent-dark, #0d0b00) 90%, white 10%); /* inferred from screenshot */
}

.button-secondary:active {
  background-color: color-mix(in srgb, var(--color-accent-dark, #0d0b00) 80%, white 20%); /* inferred from screenshot */
  transform: translateY(1px); /* inferred from screenshot */
}

.button-secondary:disabled {
  opacity: 0.5; /* inferred from screenshot */
  cursor: not-allowed;
}

#### Ghost Button
The ghost button, such as "Check status page," features a transparent background with a dark border and text, used for less emphasized actions.

```css
.button-ghost {
  background-color: transparent;
  color: var(--color-accent-dark, #0d0b00);
  font-family: var(--typography-body-family, 'focal');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 500);
  padding: 8px 16px;
  border: 1px solid var(--color-accent-dark, #0d0b00);
  border-radius: var(--radius-sm, 4px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)), color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.button-ghost:hover {
  background-color: var(--color-accent-dark, #0d0b00); /* inferred from screenshot */
  color: var(--color-text-inverse, #fafafa); /* inferred from screenshot */
}

.button-ghost:active {
  background-color: color-mix(in srgb, var(--color-accent-dark, #0d0b00) 90%, white 10%); /* inferred from screenshot */
  color: var(--color-text-inverse, #fafafa);
  transform: translateY(1px); /* inferred from screenshot */
}

.button-ghost:disabled {
  opacity: 0.5; /* inferred from screenshot */
  cursor: not-allowed;
  border-color: color-mix(in srgb, var(--color-accent-dark, #0d0b00) 50%, transparent 50%); /* inferred from screenshot */
  color: color-mix(in srgb, var(--color-accent-dark, #0d0b00) 50%, transparent 50%); /* inferred from screenshot */
}

### Cards & Containers
The cookie consent banner serves as a standard card example, featuring a clean white background, subtle border, and rounded corners.

#### Standard Card
A simple container for content, offering a clear visual boundary and a slight elevation.

```css
.card {
  background-color: var(--color-background-white, #ffffff);
  color: var(--color-text-primary, #000000);
  padding: 24px; /* inferred from screenshot */
  border: 1px solid var(--color-background-light-purple, #ece8ff); /* inferred from screenshot, matching shadow color */
  border-radius: var(--radius-sm, 4px);
  box-shadow: var(--elevation-border-like, rgb(236, 232, 255) 0px 0px 0px 1px);
  transition: box-shadow var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.card:hover {
  box-shadow: 0px 2px 8px rgba(0,0,0,0.08); /* inferred from screenshot */
}
```

### Inputs & Forms
Form elements are clean and functional, designed for clarity and ease of use.

#### Text Input
Standard text input field with a subtle border and focus state.

```css
.input-text {
  background-color: var(--color-background-white, #ffffff);
  color: var(--color-text-primary, #000000);
  font-family: var(--typography-body-family, 'focal');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400); /* inferred from screenshot */
  padding: 10px 12px; /* inferred from screenshot */
  border: 1px solid #e0e0e0; /* inferred from screenshot */
  border-radius: var(--radius-sm, 4px);
  transition: border-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)), box-shadow var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.input-text:focus {
  border-color: var(--color-primary-link-hover, #681de4); /* inferred from screenshot */
  outline: none;
  box-shadow: 0 0 0 2px rgba(104, 29, 228, 0.2); /* inferred from screenshot, using primary-link-hover */
}

.input-text:disabled {
  background-color: #f0f0f0; /* inferred from screenshot */
  color: var(--color-text-muted, #494950);
  cursor: not-allowed;
  border-color: #d0d0d0; /* inferred from screenshot */
}

#### Form Label
Labels for form fields, using a slightly smaller font size for hierarchy.

```css
.form-label {
  color: var(--color-text-primary, #000000);
  font-family: var(--typography-small-family, 'focal');
  font-size: var(--typography-small-size, 14px);
  font-weight: var(--typography-small-weight, 500);
  margin-bottom: 4px; /* inferred from screenshot */
  display: block;
}
```

#### Checkbox/Radio
(none observed in source)

### Navigation
The top navigation bar is fixed, providing consistent access to key sections.

#### Top Navigation Bar
A fixed header with brand logo and navigation links.

```css
.navbar {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  background-color: var(--color-dark-primary-bg, #2b0b6a);
  color: var(--color-text-on-dark, #dad4ff);
  padding: 16px 32px; /* inferred from screenshot */
  display: flex;
  align-items: center;
  justify-content: space-between;
  z-index: 120; /* Extracted from elevation.zIndexValues */
  box-shadow: 0 2px 4px rgba(0,0,0,0.1); /* inferred from screenshot */
}
```

#### Navigation Link
Links within the navigation bar, designed for clarity against a dark background.

```css
.nav-link {
  color: var(--color-text-on-dark, #dad4ff);
  font-family: var(--typography-caption-family, 'focal');
  font-size: var(--typography-caption-size, 13px);
  font-weight: var(--typography-caption-weight, 500);
  text-decoration: none;
  padding: 8px 12px; /* inferred from screenshot */
  transition: color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.nav-link:hover {
  color: var(--color-primary-link-hover, #681de4);
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--color-primary-link-hover, #681de4); /* inferred from screenshot */
  font-weight: var(--typography-body-weight, 600); /* inferred from screenshot */
}
```

#### Dropdown Menu
(none observed in source)

### Links
Links are clearly distinguishable and provide visual feedback on interaction.

#### Standard Link
Default text links, typically found within body copy or informational sections.

```css
.link-standard {
  color: var(--color-text-primary, #000000);
  text-decoration: underline;
  text-decoration-color: var(--color-text-primary, #000000); /* inferred from screenshot */
  transition: color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)), text-decoration-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.link-standard:hover {
  color: var(--color-primary-link-hover, #681de4);
  text-decoration-color: var(--color-primary-link-hover, #681de4);
}

.link-standard:visited {
  color: var(--color-primary-link-hover, #681de4); /* inferred from screenshot */
}
```

#### Secondary Link
Links used in footers or less prominent areas, often with a smaller text size.

```css
.link-secondary {
  color: var(--color-text-primary, #000000);
  font-family: var(--typography-small-family, 'focal');
  font-size: var(--typography-small-size, 14px);
  font-weight: var(--typography-small-weight, 500);
  text-decoration: none;
  transition: color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)), text-decoration-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.link-secondary:hover {
  color: var(--color-primary-link-hover, #681de4);
  text-decoration: underline; /* inferred from screenshot */
  text-decoration-color: var(--color-primary-link-hover, #681de4); /* inferred from screenshot */
}

.link-secondary:visited {
  color: var(--color-primary-link-hover, #681de4); /* inferred from screenshot */
}
```

### Badges
(none observed in source)

## 5. Layout Principles
-   **Spacing System**: The fal design system uses a base unit of `4px`, creating a consistent and modular spacing scale.
    -   Base `4px` → `4px`, `8px`, `12px`, `16px`, `20px`, `24px`, `32px`, `40px`, `96px`.
    -   **Usage Context**:
        -   `4px`: Smallest element spacing, e.g., between icon and text.
        -   `8px`: Default spacing for related items, e.g., between list items or form fields.
        -   `12px`: Padding within smaller components or between minor elements.
        -   `16px`: Standard vertical rhythm for paragraphs, button padding.
        -   `20px`: Moderate spacing for component separation.
        -   `24px`: Section padding, spacing between distinct content blocks.
        -   `32px`: Larger vertical spacing, main content padding.
        -   `40px`: Significant separation between major sections.
        -   `96px`: Hero section padding, large content breaks.
-   **Grid & Container** _Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
    -   **Max Width**: `1280px` (inferred from screenshot)
    -   **Columns**: `12` (inferred from screenshot)
    -   **Gutter**: `24px` (inferred from screenshot)
    -   **Section Padding**: `40px 96px` (inferred from screenshot)
-   **Whitespace Philosophy**: fal leverages generous whitespace to create a sense of openness and reduce visual clutter. Large `96px` vertical spacing separates major content blocks, while `24px` padding within components ensures content breathes. This ample use of negative space enhances focus on key information and interactive elements, contributing to a clean and professional aesthetic.
-   **Border Radius Scale**:
    -   `xs`: `2px` — Used for very subtle rounding on small elements.
    -   `sm`: `4px` — Standard for buttons, cards, and input fields.
    -   `full`: `9999px` — For pill-shaped elements or avatars.

## 6. Depth & Elevation
The fal design system uses a subtle approach to depth, primarily relying on borders and a minimal shadow for interactive elements, with a clear z-index hierarchy for stacking contexts.

-   **Background Decor (z--1)**: `none` — Used for decorative elements that should appear behind all content, like the `error-page__decor`.
-   **SVG Elements (z-2)**: `none` — Default stacking for SVG graphics.
-   **Relative Z-10 (z-10)**: `none` — Standard elevation for elements needing to appear above immediate siblings.
-   **Absolute Top-1/2 (z-20)**: `none` — Used for elements positioned absolutely, slightly above standard content.
-   **Fixed Navigation (z-120)**: `0 2px 4px rgba(0,0,0,0.1)` (inferred from screenshot) — The main navigation bar, fixed at the top, requires a high z-index to always be visible.
-   **Modal/Banner (z-2147483646)**: `rgb(236, 232, 255) 0px 0px 0px 1px` (from `elevation.border-like`) — The highest stacking context, reserved for critical overlays like consent banners or modals.

**Shadow Philosophy**: Shadows are used sparingly and subtly, primarily for defining interactive elements or conveying a slight lift. The `0px 0px 0px 1px` shadow with a `rgb(236, 232, 255)` color acts more like a soft border or outline than a traditional drop shadow, reinforcing the clean aesthetic. More pronounced shadows are reserved for high-priority elements like fixed navigation or modals to ensure visibility.

## 7. Do's and Don'ts

### Do's
-   **Do** use `text-primary` (`#000000`) on `background-white` (`#ffffff`) for body text, ensuring an excellent 21:1 contrast ratio.
-   **Do** ensure all primary buttons use `accent-blue` (`#99edff`) background with `text-primary` (`#000000`) text for clear calls to action.
-   **Do** apply `4px` border-radius (`radius.sm`) to all interactive components like buttons and input fields for a consistent, soft edge.
-   **Do** use `focal` `30px` `600` for display headings to establish clear visual hierarchy.
-   **Do** maintain a minimum of `24px` vertical spacing between distinct content blocks to prevent visual clutter.
-   **Do** use `dark-primary-bg` (`#2b0b6a`) for the fixed navigation bar, providing a strong brand anchor.
-   **Do** ensure navigation links on `dark-primary-bg` (`#2b0b6a`) use `text-on-dark` (`#dad4ff`) for readability.
-   **Do** highlight interactive links with `primary-link-hover` (`#681de4`) on hover, including `text-decoration-color`.
-   **Do** use `chivoMono` for all code snippets and technical text to distinguish it from narrative content.
-   **Do** ensure `text-inverse` (`#fafafa`) on `dark-surface` (`#202022`) maintains a 15.58:1 contrast ratio for dark mode readability.

### Don'ts
-   **Don't** use `text-primary` (`#000000`) on `background-light-purple` (`#ece8ff`) for large blocks of text; while it passes AAA (17.55:1), `accent-dark` (`#0d0b00`) on `background-light-purple` (16.48:1) is visually softer for general content.
-   **Don't** introduce custom spacing values; adhere strictly to the `4px` spacing scale (`4, 8, 12, 16, 20, 24, 32, 40, 96px`).
-   **Don't** use `text-muted` (`#494950`) on `background-light-purple` (`#ece8ff`) for critical information; its 7.46:1 ratio is sufficient for AA, but `text-primary` is preferred for core content.
-   **Don't** use `19191a` on `161618` as a text/background pair; it fails WCAG AA with a 1.03:1 contrast ratio.
-   **Don't** use `publicSansRounded` for display headings; reserve `focal` `30px` `600` for that role.
-   **Don't** apply `border-radius: 2px` (`radius.xs`) to large components; `4px` (`radius.sm`) is the standard for cards and buttons.
-   **Don't** use `text-primary` (`#000000`) for navigation links on `dark-primary-bg` (`#2b0b6a`); `text-on-dark` (`#dad4ff`) is the designated color.
-   **Don't** omit the `transition` property on interactive elements; ensure `background-color` and `color` changes are animated over `200ms`.
-   **Don't** use `font-weight: 200` for any body text; `500` is the standard weight for readability.
-   **Don't** place elements with `z-index: -1` over standard content; this layer is strictly for background decorative elements.

## 8. Responsive Behavior
_Note: breakpoints below are from the source's actual media queries. Adjust to the brand's actual media queries when implementing._

-   **Breakpoints**:
    -   **Mobile Small** (~600px): Navigation often collapses into a hamburger menu.
    -   **Mobile Large** (~640px): Layout shifts to single-column for content blocks.
    -   **Tablet** (~767px): Cards may stack vertically; typography sizes might scale down.
    -   **Tablet Large** (~900px): Adjustments for slightly wider tablet views, more complex layouts.
    -   **Desktop** (~1023px): Full desktop layout, multi-column grids are active.
    -   **Desktop Large** (~768px min-width): Specific rules for larger screens, potentially wider containers.
-   **Touch Targets**:
    -   Ensure all interactive elements, especially buttons, have a minimum touch target size of `44px` by `44px` (inferred).
    -   Maintain at least `8px` of clear space around touch targets to prevent accidental taps (inferred).
-   **Collapsing Strategy**:
    -   **Navigation**: The top navigation bar (`.navbar`) collapses into a hamburger menu below `1023px` (inferred), with `Contact Sales` button potentially becoming a primary mobile CTA.
    -   **Cards**: Multiple column card layouts transition to a single column below `767px`, stacking vertically with `24px` vertical spacing.
    -   **Typography**: Display headings (`focal` `30px` `600`) may scale down to `24px` on mobile screens below `600px` to conserve space.
    -   **Padding**: Horizontal section padding, typically `96px` on desktop, reduces to `24px` or `16px` on mobile.
    -   **Forms**: Multi-column form layouts transform into single-column layouts on smaller screens, with labels stacked above inputs.
    -   **Spacing**: Larger spacing values like `40px` and `96px` are often reduced to `24px` or `32px` on mobile to optimize screen real estate.

## 9. Agent Prompt Guide
-   **Quick Color Reference**
    -   `background-light-purple`: `#ece8ff`
    -   `background-dark`: `#161618`
    -   `dark-surface`: `#202022`
    -   `background-white`: `#ffffff`
    -   `dark-primary-bg`: `#2b0b6a`
    -   `accent-blue`: `#99edff`
    -   `accent-dark`: `#0d0b00`
    -   `text-primary`: `#000000`
    -   `text-on-dark`: `#dad4ff`
    -   `text-inverse`: `#fafafa`
    -   `text-muted`: `#494950`
    -   `primary-link-hover`: `#681de4`
    -   `error-bg-dark`: `#200305`
    -   `error-text-dark`: `#ffc2c5`
-   **Iteration Guide**
    1.  Always use `accent-blue` (`#99edff`) for primary CTAs, with `text-primary` (`#000000`) text.
    2.  Ensure display typography is `focal` `30px` `600` with `1.2` line-height.
    3.  Adhere to the `4px` spacing scale, using values `4, 8, 12, 16, 20, 24, 32, 40, 96px`.
    4.  Apply `radius.sm` (`4px`) to all buttons, cards, and input fields.
    5.  Default cards should have `background-white` (`#ffffff`), `padding: 24px`, and `box-shadow: rgb(236, 232, 255) 0px 0px 0px 1px`.
    6.  Buttons must include `:hover`, `:active`, and `:disabled` states with smooth `200ms` transitions.
    7.  Input fields require a `:focus` state with a `primary-link-hover` (`#681de4`) border and subtle `box-shadow`.
    8.  Navigation links on `dark-primary-bg` (`#2b0b6a`) must use `text-on-dark` (`#dad4ff`) and `primary-link-hover` (`#681de4`) on hover.
    9.  The highest z-index (`2147483646`) is reserved for critical full-screen banners or modals.
    10. Ensure `text-primary` (`#000000`) on `background-white` (`#ffffff`) passes AAA contrast (21:1).
    11. Implement responsive layouts that collapse multi-column sections to single-column below `767px` breakpoint.
    12. Use `accent-dark` (`#0d0b00`) for secondary buttons with `text-inverse` (`#fafafa`) for clear distinction.