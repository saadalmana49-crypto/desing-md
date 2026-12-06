---
name: ResembleAI
url: https://www.resemble.ai
colors:
  primary: '#121614'
  primary-light: '#dbf5ed'
  accent-teal: '#184940'
  background: '#ffffff'
  background-neutral: '#f7f5f3'
  background-dark: '#0f1f1a'
  text-primary: '#242625'
  text-secondary: '#494b4a'
  text-muted: '#b6b2ad'
  text-inverse: '#fbfbfa'
  border: '#e5dfd6'
  border-dark: '#8a8885'
  button-primary-hover: '#494b4a'
  button-secondary-hover: 'rgba(18, 22, 20, 0.04)'
  link-hover: '#121614'
  focus-ring: 'rgba(10, 13, 18, 0.2)'
  overlay-subtle: 'rgba(18, 22, 20, 0.04)'
typography:
  display:
    family: 'Inter'
    size: 48px
    weight: 600
    line-height: 1.2
  heading-1:
    family: 'Inter'
    size: 36px
    weight: 600
    line-height: 1.2
  heading-2:
    family: 'Inter'
    size: 28px
    weight: 600
    line-height: 1.2
  heading-3:
    family: 'Inter'
    size: 22px
    weight: 400
    line-height: 1.5
  heading-4:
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
    size: 14px
    weight: 400
    line-height: 1.5
  caption:
    family: 'Inter'
    size: 13px
    weight: 400
    line-height: 1.5
  code:
    family: 'Geist Mono'
    size: 14px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [4, 8, 12, 16, 20, 24, 32]
radius:
  sm: 2px
  md: 4px
  full: 50px
elevation:
  card: 'rgba(10, 13, 18, 0.05) 0px 1px 2px 0px, rgba(10, 13, 18, 0.05) 0px -2px 0px 0px inset, rgba(10, 13, 18, 0.18) 0px 0px 0px 0px inset'
  focus: 'rgba(10, 13, 18, 0.2) 0px 0px 3px 0px'
layout:
  breakpoints:
    mobile-sm: 430px
    mobile-lg: 479px
    tablet: 767px
    desktop: 991px
    desktop-lg: 1280px
motion:
  duration-fast: '100ms'
  duration-base: '200ms'
  easing-default: 'cubic-bezier(0.77, 0, 0.175, 1)'
  easing-button: 'cubic-bezier(0.645, 0.045, 0.355, 1)'
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.text-inverse}'
    radius: '{radius.sm}'
    padding: '10px 14px'
  button-secondary:
    bg: '{colors.primary-light}'
    text: '{colors.primary}'
    radius: '{radius.sm}'
    padding: '10px 14px'
  card:
    bg: '{colors.primary}'
    text: '{colors.text-inverse}'
    radius: '{radius.md}'
    shadow: '{elevation.card}'
  input:
    bg: '{colors.background}'
    border: '1px solid {colors.border}'
    radius: '3px'
    text: '{colors.text-primary}'
---

# Design System Inspired by ResembleAI

## 1. Visual Theme & Atmosphere
Resemble AI presents a professional, data-driven aesthetic, balancing deep, dark backgrounds with crisp, light foreground elements. The primary color palette revolves around a deep grey-black (`#121614`) and a dark teal-grey (`#0f1f1a`), accented by a vibrant light green (`#dbf5ed`). Typography uses the highly legible Inter font for all text, maintaining clarity across data-heavy interfaces. Subtle CSS animations, such as `hr-inc-marquee-left` and `hr-inc-marquee-right`, provide dynamic movement without distracting from the core content.

The visual theme is further enhanced by striking hero imagery that often features a "glitch art" or pixelated effect, contrasting organic forms with digital disruption. This visual motif reinforces the brand's focus on deepfake detection and responsible AI. Interaction states are defined by subtle background color shifts and `translateY(1px)` transforms, ensuring a responsive and engaging user experience across interactive elements like buttons and links.

**Key Characteristics**
- Dark backgrounds (`#0f1f1a`, `#121614`) with light text (`#fbfbfa`).
- Inter font for all text, with Geist Mono for code.
- Primary actions in deep grey-black (`#121614`), secondary in light green (`#dbf5ed`).
- Subtle 2px border radii on interactive elements.
- Pixelated imagery and data visualizations underscore AI focus.
- Micro-interactions use `200ms` `cubic-bezier(0.77, 0, 0.175, 1)` transitions.
- Z-index values range from `-1000` for background elements to `100` for the header.

## 2. Color Palette & Roles
Resemble AI's color palette is designed for clarity and impact, segmenting content into distinct visual hierarchies.

-   **Primary**:
    -   `primary` (`#121614`) — The dominant dark grey-black, used for primary call-to-action backgrounds, dark section backgrounds, and primary text on light surfaces.
    -   `primary-light` (`#dbf5ed`) — A light green, serving as the background for secondary calls-to-action and subtle accents.
-   **Accent Colors**:
    -   `accent-teal` (`#184940`) — A dark teal, used for subtle brand accents and interactive elements like some links.
-   **Neutral Scale**:
    -   `background` (`#ffffff`) — The main light background for page sections.
    -   `background-neutral` (`#f7f5f3`) — A subtle off-white used for less prominent background areas.
    -   `background-dark` (`#0f1f1a`) — A dark teal-grey, used for prominent dark sections and cards.
    -   `text-primary` (`#242625`) — The main dark grey for body text on light backgrounds.
    -   `text-secondary` (`#494b4a`) — A medium grey for secondary text, descriptions, and some button hover states.
    -   `text-muted` (`#b6b2ad`) — A light grey for subtle text, footers, and inactive navigation links.
    -   `text-inverse` (`#fbfbfa`) — A near-white used for text on dark backgrounds.
-   **Surface & Borders**:
    -   `border` (`#e5dfd6`) — A light grey used for subtle borders on inputs and containers.
    -   `border-dark` (`#8a8885`) — A medium grey, inferred for borders on dark elements or subtle dividers.
-   **Interactive**:
    -   `button-primary-hover` (`#494b4a`) — The background color for `primary` buttons on hover.
    -   `button-secondary-hover` (`rgba(18, 22, 20, 0.04)`) — A subtle dark overlay for `primary-light` buttons on hover.
    -   `link-hover` (`#121614`) — The text color for links on hover, matching the `primary` color.
    -   `focus-ring` (`rgba(10, 13, 18, 0.2)`) — A semi-transparent dark grey used for focus rings.
    -   `overlay-subtle` (`rgba(18, 22, 20, 0.04)`) — A reusable subtle dark overlay for interactive elements.

## 3. Typography Rules
Resemble AI employs a clear and functional typographic system, prioritizing readability and information hierarchy using the Inter font family.

-   **Font Family**:
    -   Primary: 'Inter', system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, Cantarell, "Open Sans", "Helvetica Neue", sans-serif
    -   Monospace: 'Geist Mono', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace
-   **Hierarchy**:
    -   **Display**: 'Inter' 48px 600 · line-height 1.2 · tracking none · Used for prominent hero headlines.
    -   **H1**: 'Inter' 36px 600 · line-height 1.2 · tracking none · Main section titles.
    -   **H2**: 'Inter' 28px 600 · line-height 1.2 · tracking none · Sub-section headings.
    -   **H3**: 'Inter' 22px 400 · line-height 1.5 · tracking none · Content block titles.
    -   **H4**: 'Inter' 20px 400 · line-height 1.5 · tracking none · Smaller content headings or emphasized body text.
    -   **Body**: 'Inter' 18px 400 · line-height 1.5 · tracking none · Standard paragraph text.
    -   **Body Small**: 'Inter' 14px 400 · line-height 1.5 · tracking none · Auxiliary text, labels, and metadata.
    -   **Caption**: 'Inter' 13px 400 · line-height 1.5 · tracking none · Fine print and footnotes.
    -   **Code/Mono**: 'Geist Mono' 14px 400 · line-height 1.5 · tracking none · Code snippets and technical data.
-   **Principles**:
    -   Utilize Inter's versatility across all textual content to maintain a unified brand voice.
    -   Maintain a clear visual hierarchy by varying font size and weight, with `600` for headings and `400` for body text.
    -   Prioritize generous line-heights of `1.5` for body and smaller text for optimal readability.
    -   Use 'Geist Mono' specifically for code or data representations to distinguish technical content.
    -   Avoid mixing font families outside of the designated monospace use to preserve visual consistency.

## 4. Component Stylings

### Buttons

#### Primary Button
A dark, high-contrast button for primary actions, featuring crisp white text and subtle interaction feedback.

```css
.button-primary {
  background-color: var(--color-primary, #121614);
  color: var(--color-text-inverse, #fbfbfa);
  font-family: var(--typography-body-family, 'Inter');
  font-size: 14px; /* from extracted buttons */
  font-weight: 600; /* from extracted buttons */
  padding: 10px 14px;
  border: none;
  border-radius: var(--radius-sm, 2px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-button, cubic-bezier(0.645, 0.045, 0.355, 1)), transform var(--motion-duration-base, 200ms) var(--motion-easing-button, cubic-bezier(0.645, 0.045, 0.355, 1));
}

.button-primary:hover {
  background-color: var(--color-button-primary-hover, #494b4a);
}

.button-primary:active {
  transform: translateY(1px);
  box-shadow: none;
}

.button-primary:disabled {
  cursor: not-allowed;
  filter: brightness(90%);
}
```

#### Secondary Button
A light green button for secondary actions, using the primary dark text color and a subtle overlay on hover.

```css
.button-secondary {
  background-color: var(--color-primary-light, #dbf5ed);
  color: var(--color-primary, #121614);
  font-family: var(--typography-body-family, 'Inter');
  font-size: 14px; /* from extracted buttons */
  font-weight: 600; /* from extracted buttons */
  padding: 10px 14px;
  border: 1px solid var(--color-primary, #121614); /* from extracted buttons */
  border-radius: var(--radius-sm, 2px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-button, cubic-bezier(0.645, 0.045, 0.355, 1)), transform var(--motion-duration-base, 200ms) var(--motion-easing-button, cubic-bezier(0.645, 0.045, 0.355, 1));
}

.button-secondary:hover {
  background-color: var(--color-primary-light, #dbf5ed); /* base color */
  box-shadow: inset 0 0 0 999px var(--color-overlay-subtle, rgba(18, 22, 20, 0.04)); /* inferred from screenshot */
}

.button-secondary:active {
  transform: translateY(1px);
  box-shadow: none;
}

.button-secondary:disabled {
  cursor: not-allowed;
  filter: brightness(90%);
}
```

#### Ghost Button
Text-only buttons used for navigation or less prominent actions, with a subtle color change on hover.

```css
.button-ghost {
  background-color: transparent;
  color: var(--color-text-primary, #242625);
  font-family: var(--typography-body-family, 'Inter');
  font-size: 14px; /* from extracted buttons */
  font-weight: 400; /* from extracted buttons */
  padding: 0;
  border: none;
  border-radius: 0;
  cursor: pointer;
  transition: color var(--motion-duration-base, 200ms) var(--motion-easing-default, cubic-bezier(0.77, 0, 0.175, 1));
}

.button-ghost:hover {
  color: var(--color-link-hover, #121614);
}

.button-ghost:active {
  color: var(--color-primary, #121614); /* inferred from screenshot */
  transform: translateY(1px); /* inferred from screenshot */
}

.button-ghost:disabled {
  cursor: not-allowed;
  opacity: 0.6; /* inferred from screenshot */
}
```

### Cards & Containers

#### Standard Card
A dark card used for content blocks, often within dark sections, featuring light text and a subtle shadow.

```css
.card {
  background-color: var(--color-background-dark, #0f1f1a);
  color: var(--color-text-inverse, #fbfbfa);
  padding: var(--spacing-24, 24px);
  border-radius: var(--radius-md, 4px);
  box-shadow: var(--elevation-card, rgba(10, 13, 18, 0.05) 0px 1px 2px 0px, rgba(10, 13, 18, 0.05) 0px -2px 0px 0px inset, rgba(10, 13, 18, 0.18) 0px 0px 0px 0px inset);
  transition: box-shadow var(--motion-duration-base, 200ms) var(--motion-easing-default, cubic-bezier(0.77, 0, 0.175, 1));
}

.card:hover {
  box-shadow: 0px 2px 8px rgba(10, 13, 18, 0.1), var(--elevation-card, rgba(10, 13, 18, 0.05) 0px 1px 2px 0px, rgba(10, 13, 18, 0.05) 0px -2px 0px 0px inset, rgba(10, 13, 18, 0.18) 0px 0px 0px 0px inset); /* inferred from screenshot */
}
```

### Inputs & Forms

#### Text Input
A standard text input field with a light background, subtle border, and a clear focus state.

```css
.input-text {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #242625);
  font-family: var(--typography-body-family, 'Inter');
  font-size: 16px; /* inferred from screenshot */
  font-weight: 400;
  padding: 10px 12px; /* inferred from screenshot */
  border: 1px solid var(--color-border, #e5dfd6);
  border-radius: 3px; /* from cssVariables */
  transition: border-color var(--motion-duration-fast, 100ms) var(--motion-easing-default, cubic-bezier(0.77, 0, 0.175, 1)), box-shadow var(--motion-duration-fast, 100ms) var(--motion-easing-default, cubic-bezier(0.77, 0, 0.175, 1));
}

.input-text:focus {
  border-color: var(--color-accent-teal, #184940); /* inferred from screenshot */
  outline: none;
  box-shadow: var(--elevation-focus, rgba(10, 13, 18, 0.2) 0px 0px 3px 0px);
}

.input-text:disabled {
  cursor: not-allowed;
  background-color: var(--color-background-neutral, #f7f5f3);
  color: var(--color-text-muted, #b6b2ad);
}
```

#### Form Label
Labels for form fields, using the primary text color and a standard body font size.

```css
.form-label {
  display: block;
  color: var(--color-text-primary, #242625);
  font-family: var(--typography-body-family, 'Inter');
  font-size: 14px; /* inferred from screenshot */
  font-weight: 400;
  margin-bottom: var(--spacing-8, 8px);
}
```

#### Checkbox/Radio
Custom styled checkboxes and radio buttons, using subtle borders and a primary accent for the checked state.

```css
.checkbox-input,
.radio-input {
  appearance: none;
  display: inline-block;
  width: 18px; /* inferred from screenshot */
  height: 18px; /* inferred from screenshot */
  margin-right: var(--spacing-8, 8px);
  border: 1px solid var(--color-border, #e5dfd6);
  background-color: var(--color-background, #ffffff);
  cursor: pointer;
  transition: border-color var(--motion-duration-fast, 100ms) var(--motion-easing-default, cubic-bezier(0.77, 0, 0.175, 1)), background-color var(--motion-duration-fast, 100ms) var(--motion-easing-default, cubic-bezier(0.77, 0, 0.175, 1));
}

.checkbox-input {
  border-radius: var(--radius-sm, 2px);
}

.radio-input {
  border-radius: var(--radius-full, 50px);
}

.checkbox-input:checked,
.radio-input:checked {
  background-color: var(--color-accent-teal, #184940); /* inferred from screenshot */
  border-color: var(--color-accent-teal, #184940); /* inferred from screenshot */
}

.checkbox-input:checked::after,
.radio-input:checked::after {
  content: '';
  display: block;
  width: 8px; /* inferred from screenshot */
  height: 8px; /* inferred from screenshot */
  margin: 4px; /* inferred from screenshot */
  background-color: var(--color-text-inverse, #fbfbfa); /* inferred from screenshot */
  border-radius: 50%; /* for radio, square for checkbox */
}

.checkbox-input:checked::after {
  border-radius: 0;
}

.checkbox-input:focus,
.radio-input:focus {
  outline: none;
  box-shadow: var(--elevation-focus, rgba(10, 13, 18, 0.2) 0px 0px 3px 0px);
}

.checkbox-input:disabled,
.radio-input:disabled {
  cursor: not-allowed;
  opacity: 0.6;
}
```

### Navigation

#### Top Navigation Bar
A fixed header bar providing global navigation, featuring the brand logo, navigation links, and primary/secondary action buttons.

```css
.navigation-bar {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #242625);
  padding: var(--spacing-20, 20px) var(--spacing-32, 32px); /* inferred from screenshot */
  border-bottom: 1px solid var(--color-border, #e5dfd6); /* inferred from screenshot */
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: sticky;
  top: 0;
  width: 100%;
  z-index: 100; /* from elevation.zIndexValues */
}
```

#### Navigation Link
Links within the navigation bar and footer, typically muted until hovered or active.

```css
.navigation-link {
  color: var(--color-text-muted, #b6b2ad);
  font-family: var(--typography-body-family, 'Inter');
  font-size: 14px; /* from extracted buttons */
  font-weight: 400; /* from extracted buttons */
  text-decoration: none;
  padding: var(--spacing-8, 8px) var(--spacing-12, 12px); /* inferred from screenshot */
  transition: color var(--motion-duration-base, 200ms) var(--motion-easing-default, cubic-bezier(0.77, 0, 0.175, 1));
}

.navigation-link:hover {
  color: var(--color-text-primary, #242625);
}

.navigation-link.active,
.navigation-link[aria-current="page"] {
  color: var(--color-primary, #121614); /* inferred from screenshot */
  font-weight: 500; /* inferred from screenshot */
}
```

#### Dropdown Menu
A contextual menu appearing on hover or click, providing additional navigation options.

```css
.dropdown-menu {
  background-color: var(--color-background, #ffffff);
  border: 1px solid var(--color-border, #e5dfd6);
  border-radius: var(--radius-sm, 2px);
  box-shadow: 0px 4px 12px rgba(0,0,0,0.08); /* inferred from screenshot */
  padding: var(--spacing-8, 8px) 0;
  position: absolute;
  min-width: 160px; /* inferred from screenshot */
  z-index: 10; /* inferred from screenshot */
  opacity: 0;
  visibility: hidden;
  transform: translateY(10px);
  transition: opacity var(--motion-duration-base, 200ms) var(--motion-easing-default, cubic-bezier(0.77, 0, 0.175, 1)), transform var(--motion-duration-base, 200ms) var(--motion-easing-default, cubic-bezier(0.77, 0, 0.175, 1));
}

.dropdown-menu.open {
  opacity: 1;
  visibility: visible;
  transform: translateY(0);
}

.dropdown-menu-item {
  color: var(--color-text-primary, #242625);
  font-family: var(--typography-body-family, 'Inter');
  font-size: 14px; /* inferred from screenshot */
  font-weight: 400;
  padding: var(--spacing-8, 8px) var(--spacing-16, 16px);
  text-decoration: none;
  display: block;
  white-space: nowrap;
  transition: background-color var(--motion-duration-fast, 100ms) var(--motion-easing-default, cubic-bezier(0.77, 0, 0.175, 1));
}

.dropdown-menu-item:hover {
  background-color: var(--color-background-neutral, #f7f5f3);
}
```

### Links

#### Standard Link
Default inline text links, typically using the accent teal color and underlining on hover.

```css
.link-standard {
  color: var(--color-accent-teal, #184940);
  font-family: var(--typography-body-family, 'Inter');
  font-size: inherit;
  font-weight: inherit;
  text-decoration: none;
  transition: color var(--motion-duration-fast, 100ms) var(--motion-easing-default, cubic-bezier(0.77, 0, 0.175, 1)), text-decoration-color var(--motion-duration-fast, 100ms) var(--motion-easing-default, cubic-bezier(0.77, 0, 0.175, 1));
}

.link-standard:hover {
  color: var(--color-link-hover, #121614);
  text-decoration: underline; /* inferred from screenshot */
  text-decoration-color: var(--color-link-hover, #121614); /* inferred from screenshot */
}

.link-standard:visited {
  color: var(--color-text-secondary, #494b4a); /* inferred from screenshot */
}
```

#### Secondary Link
Muted links used in less prominent areas like footers or secondary content, with a subtle hover effect.

```css
.link-secondary {
  color: var(--color-text-muted, #b6b2ad);
  font-family: var(--typography-body-family, 'Inter');
  font-size: inherit;
  font-weight: inherit;
  text-decoration: none;
  transition: color var(--motion-duration-fast, 100ms) var(--motion-easing-default, cubic-bezier(0.77, 0, 0.175, 1));
}

.link-secondary:hover {
  color: var(--color-text-primary, #242625);
}

.link-secondary:visited {
  color: var(--color-text-secondary, #494b4a); /* inferred from screenshot */
}
```

### Badges
(none observed in source)

## 5. Layout Principles
Resemble AI utilizes a disciplined spacing system and a fluid grid to ensure content is well-organized and visually balanced.

-   **Spacing System**:
    Base unit `4px` → scale `[4, 8, 12, 16, 20, 24, 32]`.
    -   `4px`: Smallest element spacing, e.g., icon to text.
    -   `8px`: Default spacing for inline elements, small gaps.
    -   `12px`: Padding within smaller components, e.g., button text.
    -   `16px`: Standard paragraph margins, list item spacing.
    -   `20px`: Vertical padding for navigation bar, larger component internal spacing.
    -   `24px`: Section component padding, card internal padding.
    -   `32px`: Horizontal page padding, major vertical content separation.
-   **Grid & Container**:
    _Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
    Max width `1280px` (inferred from `desktop-lg` breakpoint), `12` columns (inferred), `24px` gutter (inferred), section padding `64px` vertical, `32px` horizontal (inferred).
-   **Whitespace Philosophy**:
    The design heavily relies on ample whitespace, particularly large vertical and horizontal padding, to create a sense of openness and focus. This clean separation of content blocks enhances readability and allows complex data visualizations to breathe. Darker backgrounds often use more generous padding to create a premium, immersive feel.
-   **Border Radius Scale**:
    -   `sm` (`2px`): Used for subtle rounding on buttons and inputs.
    -   `md` (`4px`): Applied to cards and larger containers for a soft, modern edge.
    -   `full` (`50px`): Used for fully rounded elements like radio buttons or small circular avatars.

## 6. Depth & Elevation
Resemble AI uses subtle shadows and a defined z-index hierarchy to create a sense of depth and guide user attention without being overly intrusive.

-   **Background Layer (z--1000)**: No shadow — Used for large background images or elements that should be behind all content.
-   **Deep Background (z--1)**: No shadow — For background images (`.bg-img`) that sit just behind main content.
-   **Base Content (z-1)**: No shadow — Default stacking for most content elements.
-   **Hero Content (z-2)**: No shadow — Elevated slightly for hero section copy (`.hr-models-hero-copy`).
-   **Card & Interactive (z-10)**: `rgba(10, 13, 18, 0.05) 0px 1px 2px 0px, rgba(10, 13, 18, 0.05) 0px -2px 0px 0px inset, rgba(10, 13, 18, 0.18) 0px 0px 0px 0px inset` — Applied to cards and interactive elements for a subtle lift.
-   **Focus Ring (z-10)**: `rgba(10, 13, 18, 0.2) 0px 0px 3px 0px` — Used for focus states, providing a clear visual indicator.
-   **Overlay (z-89)**: No shadow — For full-screen overlays (`.mega-page-overlay`) that appear below modals.
-   **Backdrop (z-90)**: No shadow — For full-screen backdrops (`.mega-backdrop`) that obscure content behind modals.
-   **Header (z-100)**: No shadow — The highest stacking context for the fixed navigation bar.

**Shadow Philosophy**:
Shadows are used sparingly and subtly, primarily for interactive elements and cards to provide a sense of depth and interactivity. The `card` shadow is complex, combining multiple layers for a nuanced effect, while the `focus` shadow provides a clear, soft glow. The z-index system is well-defined, ensuring consistent layering for overlays, headers, and background elements.

## 7. Do's and Don'ts

### Do's
-   **Do** use `colors.primary` (`#121614`) for primary button backgrounds and `colors.text-inverse` (`#fbfbfa`) for text, passing AAA contrast (18.25).
-   **Do** apply `colors.primary-light` (`#dbf5ed`) for secondary button backgrounds, paired with `colors.primary` (`#121614`) text.
-   **Do** ensure body text (`colors.text-primary`, `#242625`) on `colors.background-neutral` (`#f7f5f3`) maintains AAA contrast (14.0).
-   **Do** use the `Inter` font at `48px` `600` for display headlines to command attention.
-   **Do** maintain a `2px` border radius (`radius.sm`) on all interactive inputs and buttons.
-   **Do** separate major content sections with at least `32px` of vertical spacing (`spacing.32`).
-   **Do** use `colors.accent-teal` (`#184940`) for standard link text, ensuring it stands out.
-   **Do** apply `transform: translateY(1px)` on button `:active` states for a subtle press effect.
-   **Do** use `colors.text-muted` (`#b6b2ad`) on `colors.background-dark` (`#0f1f1a`); it achieves AAA contrast (8.09).
-   **Do** use `Geist Mono` at `14px` for any code snippets or technical data displays.

### Don'ts
-   **Don't** use `colors.text-muted` (`#b6b2ad`) on `colors.background` (`#ffffff`); it fails AA contrast (3.12, inferred).
-   **Don't** introduce custom spacing values; adhere strictly to the `4px` base spacing scale.
-   **Don't** use `Inter` font with a `600` weight for `body` text (`18px`) to avoid visual clutter.
-   **Don't** use `0px` border radius on cards; always apply `radius.md` (`4px`) for consistency.
-   **Don't** use `colors.text-secondary` (`#494b4a`) on `colors.background-neutral` (`#f7f5f3`); it barely passes AA (8.23).
-   **Don't** use any shadow other than `elevation.card` for standard content containers.
-   **Don't** change the `font-family` of navigation links; keep them 'Inter' `400` weight.
-   **Don't** omit the `focus-ring` (`rgba(10, 13, 18, 0.2)`) on interactive input elements.
-   **Don't** use `colors.primary-light` (`#dbf5ed`) for text on `colors.background` (`#ffffff`); it has poor contrast (1.27, inferred).
-   **Don't** use `padding: 0px 0px 0px 0px` on primary or secondary buttons; use `10px 14px` or `12px 18px`.

## 8. Responsive Behavior
Resemble AI's responsive design ensures optimal viewing and interaction across various devices, adapting layout and content presentation.

-   **Suggested Breakpoints**:
    -   **Mobile Small** (~430px): Stack content vertically, prioritize single-column layouts.
    -   **Mobile Large** (~479px): Adjust typography scale, optimize touch targets.
    -   **Tablet** (~767px): Introduce two-column layouts, expand navigation.
    -   **Desktop** (~991px): Full desktop layout with multi-column grids.
    -   **Desktop Large** (~1280px): Maximize content width, generous spacing.
-   **Touch Targets**:
    -   Ensure interactive elements like buttons and links have a minimum size of `44px` by `44px` (inferred).
    -   Maintain at least `8px` (`spacing.8`) of clear space between touch targets.
-   **Collapsing Strategy**:
    -   **Navigation**: Collapse top navigation links into a hamburger menu below `991px`.
    -   **Cards**: Stack `hr-inc-card` elements vertically on screens below `767px`.
    -   **Typography**: Scale down `display` and `heading-1` font sizes by `20%` on mobile.
    -   **Padding**: Reduce horizontal page padding from `32px` to `16px` on mobile devices.
    -   **Forms**: Adjust input fields to `100%` width within their containers on mobile.
    -   **Spacing**: Decrease larger vertical spacing units (e.g., `32px`) by `50%` on mobile.

## 9. Agent Prompt Guide

-   **Quick Color Reference**:
    -   `primary`: `#121614`
    -   `primary-light`: `#dbf5ed`
    -   `accent-teal`: `#184940`
    -   `background`: `#ffffff`
    -   `background-neutral`: `#f7f5f3`
    -   `background-dark`: `#0f1f1a`
    -   `text-primary`: `#242625`
    -   `text-secondary`: `#494b4a`
    -   `text-muted`: `#b6b2ad`
    -   `text-inverse`: `#fbfbfa`
    -   `border`: `#e5dfd6`
    -   `border-dark`: `#8a8885`
    -   `button-primary-hover`: `#494b4a`
    -   `button-secondary-hover`: `rgba(18, 22, 20, 0.04)`
    -   `link-hover`: `#121614`
    -   `focus-ring`: `rgba(10, 13, 18, 0.2)`
    -   `overlay-subtle`: `rgba(18, 22, 20, 0.04)`

-   **Iteration Guide**:
    1.  Always use `Inter` for text, `Geist Mono` for code.
    2.  Always apply `font-weight: 600` for `Display`, `H1`, `H2` and `400` for `Body` text.
    3.  Always use `primary` (`#121614`) for main CTA backgrounds and `primary-light` (`#dbf5ed`) for secondary.
    4.  Always use `10px 14px` padding for standard `button-primary` and `button-secondary`.
    5.  Always apply `radius.sm` (`2px`) to buttons and inputs, `radius.md` (`4px`) to cards.
    6.  Always use `spacing.scale` values `[4, 8, 12, 16, 20, 24, 32]` for all layout and component spacing.
    7.  Always include `transition: all 200ms cubic-bezier(0.77, 0, 0.175, 1)` for interactive elements.
    8.  Always implement `transform: translateY(1px)` for button `:active` states.
    9.  Always ensure `input-text:focus` includes `box-shadow: rgba(10, 13, 18, 0.2) 0px 0px 3px 0px`.
    10. Always use `background-dark` (`#0f1f1a`) for card backgrounds, with `text-inverse` (`#fbfbfa`).
    11. Always collapse navigation links into a hamburger menu below `991px` breakpoint.
    12. Always verify `text-primary` (`#242625`) on `background-neutral` (`#f7f5f3`) for AAA contrast.