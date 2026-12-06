---
name: Superscale
url: https://superscale.ai
colors:
  primary: '#fdfbf8' # Off-white, used for main text on dark backgrounds and primary button text.
  background-dark: '#0b0a09' # Main dark background color.
  background-light: '#f0eeea' # Light section background (chalk).
  text-primary: '#131210' # Dark text on light backgrounds (ink).
  text-inverse: '#fdfbf8' # Light text on dark backgrounds (off).
  text-muted: '#8c8981' # Muted text on dark backgrounds (pebble).
  text-light-muted: '#746c64' # Muted text on light backgrounds (stone).
  accent-orange: '#ff5a0a' # Bright orange, used in the logo and some highlights.
  surface-dark: '#1d1b17' # Dark surface for cards and containers (sheet-ground).
  surface-light: '#fdfbf8' # Light surface for cards and containers (off).
  border-dark: 'rgb(253 251 248 / 0.1)' # Subtle border on dark elements (glass-edge).
  border-light: 'rgb(19 18 16 / 0.1)' # Subtle border on light elements (from light theme menu-edge).
  interactive-hover-dark: 'rgb(253 251 248 / 0.07)' # Hover state for dark interactive elements (menu-hover).
  interactive-hover-light: 'rgb(19 18 16 / 0.045)' # Hover state for light interactive elements (light theme menu-hover).
  focus-ring: 'rgba(253, 251, 248, 0.6)' # Focus outline color.
typography:
  display:
    family: 'Replica, sans-serif'
    size: 76px
    weight: 400
    line-height: 1.2
  heading:
    family: 'Replica, sans-serif'
    size: 51px
    weight: 400
    line-height: 1.2
  body:
    family: 'Replica, sans-serif'
    size: 18px
    weight: 400
    line-height: 1.5
  caption:
    family: 'Replica, sans-serif'
    size: 15px
    weight: 400
    line-height: 1.5
  code:
    family: 'Geist Mono, monospace'
    size: 15px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [0, 4, 8, 12, 16, 20, 24, 32, 40, 48]
radius:
  sm: 4px
  md: 10px
  lg: 16px
  xl: 28px
  full: 999px
elevation:
  outline-dark: 'rgb(11, 10, 9) 0px 0px 0px 2.5488px'
  outline-light: 'rgb(253, 251, 248) 0px 0px 0px 2.5488px'
  card-inset-dark: 'rgba(253, 251, 248, 0.24) 0px 0px 0px 0.5px inset'
  card-inset-light: 'rgba(253, 251, 248, 0.1) 0px 0px 0px 0.5px inset, rgba(253, 251, 248, 0.1) 0px 0.5px 0px 0px inset'
  hero-overlay: 'rgba(0, 0, 0, 0.35) 0px -16px 48px 0px'
  menu-dark: 'inset 0 0 0 0.5px rgb(253 251 248 / 0.14),0 30px 60px -20px rgb(0 0 0 / 0.8)'
  menu-light: 'inset 0 0 0 0.5px rgb(19 18 16 / 0.1),0 1px 2px rgb(19 18 16 / 0.04),0 16px 40px -16px rgb(19 18 16 / 0.18)'
motion:
  duration-fast: '0.12s'
  duration-base: '0.2s'
  duration-long: '0.34s'
  easing-out: 'cubic-bezier(0.16,1,0.3,1)'
  easing-resolve: 'cubic-bezier(0.45,0.5,0.25,1)'
  easing-settle: 'cubic-bezier(0.34,1.4,0.5,1)'
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.background-dark}'
    radius: '{radius.md}'
    padding: '0px 16px 1px 16px'
    font: '15px 400 Replica, sans-serif'
  button-secondary:
    bg: '{colors.background-dark}'
    text: '{colors.text-inverse}'
    border: '1px solid {colors.text-inverse}'
    radius: '{radius.md}'
    padding: '0px 16px 1px 16px'
    font: '15px 400 Replica, sans-serif'
  card-dark:
    bg: '{colors.surface-dark}'
    text: '{colors.text-inverse}'
    radius: '{radius.lg}'
    shadow: '{elevation.card-inset-dark}'
  card-light:
    bg: '{colors.background-light}'
    text: '{colors.text-primary}'
    radius: '{radius.lg}'
    shadow: '{elevation.card-inset-light}'
---

# Design System Inspired by Superscale

## 1. Visual Theme & Atmosphere

Superscale presents a sophisticated, dark-themed interface, predominantly featuring a `#0b0a09` background paired with `#fdfbf8` text, creating a high-contrast, professional aesthetic. The brand's identity is strongly conveyed by a prominent 3D-rendered "E3" icon, displaying a subtle orange-to-light-orange gradient, which serves as a central visual anchor. Typography relies heavily on the `Replica` font, set at a consistent `400` weight across all sizes, contributing to a clean, technical, and modern feel.

The design system integrates subtle CSS keyframe animations and canvas elements, enhancing interactivity without distracting from the content. A secondary light theme is present for specific sections, utilizing a `#f0eeea` background with `#131210` text, maintaining the same typographic rigor and clean lines. Generous `24px` column gaps and `clamp(20px,4vw,64px)` section gutters ensure ample whitespace, providing clarity and focus on the data-driven content.

Key Characteristics:
- Dominant dark theme (`#0b0a09`) with high contrast text (`#fdfbf8`).
- Signature 3D "E3" icon with orange gradient (`#ff5a0a`).
- Exclusive use of `Replica` font at `400` weight for all text.
- Ample whitespace with `24px` column gaps and `64px` section padding.
- Subtle CSS keyframe animations for interactive elements.
- Clean, rounded corners with `10px` for buttons and `16px` for cards.
- Minimalist iconography, primarily monochrome.

## 2. Color Palette & Roles

Superscale's color palette is built around a strong dark/light contrast, augmented by a single accent color and a refined neutral scale.

-   **Primary**
    -   `primary`: `#fdfbf8` (off) — The core interactive color, used for primary button backgrounds and inverse text on dark surfaces.
-   **Accent Colors**
    -   `accent-orange`: `#ff5a0a` (orange) — A vibrant accent used for the brand's logo and subtle highlights.
-   **Interactive**
    -   `interactive-hover-dark`: `rgb(253 251 248 / 0.07)` (menu-hover) — A subtle, translucent off-white for hover states on dark backgrounds.
    -   `interactive-hover-light`: `rgb(19 18 16 / 0.045)` (light theme menu-hover) — A subtle, translucent dark for hover states on light backgrounds.
    -   `focus-ring`: `rgba(253, 251, 248, 0.6)` — A semi-transparent off-white used for focus indicators.
-   **Neutral Scale**
    -   `background-dark`: `#0b0a09` (night) — The primary dark background color for the interface.
    -   `background-light`: `#f0eeea` (chalk) — A soft, light background used for specific sections and light mode.
    -   `text-primary`: `#131210` (ink) — The main text color used on light backgrounds.
    -   `text-inverse`: `#fdfbf8` (off) — The main text color used on dark backgrounds.
    -   `text-muted`: `#8c8981` (pebble) — A muted gray for secondary text and subtle details on dark backgrounds.
    -   `text-light-muted`: `#746c64` (stone) — A darker muted gray for secondary text on light backgrounds.
    -   `surface-dark`: `#1d1b17` (sheet-ground) — A slightly lighter dark shade used for cards and containers on the main dark background.
    -   `surface-light`: `#fdfbf8` (off) — A light surface color for cards and containers on the light background.
-   **Surface & Borders**
    -   `border-dark`: `rgb(253 251 248 / 0.1)` (glass-edge) — A translucent off-white used for subtle borders and dividers on dark surfaces.
    -   `border-light`: `rgb(19 18 16 / 0.1)` (light theme menu-edge) — A translucent dark used for subtle borders and dividers on light surfaces.

## 3. Typography Rules

-   **Font Family**:
    -   Primary UI: `'Replica', sans-serif`
    -   Monospace: `'Geist Mono', monospace`
    -   Fallback: `Times New Roman, serif` (observed in extracted data but not actively used for UI)
-   **Hierarchy**:
    -   **Display (H1)**: `Replica` `76px` `400` · line-height `1.2` · tracking `none` · Used for primary hero headlines.
    -   **Heading (H2)**: `Replica` `51px` `400` · line-height `1.2` · tracking `none` · Used for major section titles.
    -   **H3**: `Replica` `20px` `400` · line-height `1.5` · tracking `none` · Used for sub-headings and prominent labels.
    -   **Body**: `Replica` `18px` `400` · line-height `1.5` · tracking `none` · Standard body text for paragraphs and descriptions.
    -   **Body Small**: `Replica` `17px` `400` · line-height `1.5` · tracking `none` · Slightly smaller body text.
    -   **Body Smallest**: `Replica` `16px` `400` · line-height `1.5` · tracking `none` · Even smaller body text.
    -   **Caption**: `Replica` `15px` `400` · line-height `1.5` · tracking `none` · Used for metadata, small labels, and secondary information.
    -   **Code/Mono**: `Geist Mono` `15px` `400` · line-height `1.5` · tracking `none` · Used for code snippets or technical data.
-   **Principles**:
    -   **Singular Weight**: The design system strictly employs a `400` font weight across all typographic elements, establishing a consistent and understated tone.
    -   **Generous Line Height**: Body and caption text utilize a `1.5` line-height, ensuring readability and visual comfort, especially on dark backgrounds.
    -   **Clear Hierarchy**: Visual hierarchy is established primarily through font size and strategic use of whitespace, rather than varying font weights.
    -   **Functional Monospace**: `Geist Mono` is reserved for specific technical contexts, providing a clear distinction for code or data.

## 4. Component Stylings

### Buttons

Buttons feature a clean, minimalist design with rounded corners and subtle transitions. All buttons use `Replica` font at `15px` with `400` weight.

#### Primary Button

A high-contrast button for primary calls to action, using the `primary` off-white as its background. On hover, the background subtly darkens, and when active, it provides a tactile scale down effect.

```css
.button-primary {
  background-color: var(--color-primary, #fdfbf8);
  color: var(--color-background-dark, #0b0a09);
  font-family: var(--typography-body-family, 'Replica', sans-serif);
  font-size: 15px;
  font-weight: 400;
  padding: 0px 16px 1px 16px;
  border: none;
  border-radius: var(--radius-md, 10px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.2s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1)), transform var(--motion-duration-fast, 0.12s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1));
}

.button-primary:hover {
  background-color: var(--color-text-light-muted, #746c64); /* inferred from screenshot */
}

.button-primary:active {
  transform: scale(0.97);
}

.button-primary:disabled {
  opacity: 0.5; /* inferred from screenshot */
  cursor: not-allowed;
}
```

#### Secondary Button

A dark button with a light border, used for secondary actions or when a less prominent call to action is needed.

```css
.button-secondary {
  background-color: var(--color-background-dark, #0b0a09);
  color: var(--color-text-inverse, #fdfbf8);
  font-family: var(--typography-body-family, 'Replica', sans-serif);
  font-size: 15px;
  font-weight: 400;
  padding: 0px 16px 1px 16px;
  border: 1px solid var(--color-text-inverse, #fdfbf8);
  border-radius: var(--radius-md, 10px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.2s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1)), color var(--motion-duration-base, 0.2s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1)), transform var(--motion-duration-fast, 0.12s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1));
}

.button-secondary:hover {
  background-color: var(--color-interactive-hover-dark, rgb(253 251 248 / 0.07));
}

.button-secondary:active {
  transform: scale(0.97);
}

.button-secondary:disabled {
  opacity: 0.5; /* inferred from screenshot */
  cursor: not-allowed;
}
```

#### Ghost Button

A text-only button for tertiary actions, often used within navigation or as subtle prompts.

```css
.button-ghost {
  background: none;
  color: var(--color-text-inverse, #fdfbf8);
  font-family: var(--typography-body-family, 'Replica', sans-serif);
  font-size: 15px;
  font-weight: 400;
  padding: 0px 16px 1px 16px;
  border: none;
  border-radius: var(--radius-md, 10px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.2s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1)), color var(--motion-duration-base, 0.2s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1));
}

.button-ghost:hover {
  background-color: var(--color-interactive-hover-dark, rgb(253 251 248 / 0.07));
  color: var(--color-text-inverse, #fdfbf8);
}

.button-ghost:active {
  transform: scale(0.97); /* inferred from screenshot */
}

.button-ghost:disabled {
  opacity: 0.5; /* inferred from screenshot */
  cursor: not-allowed;
}
```

### Cards & Containers

Cards are used to group content, featuring subtle inset shadows and rounded corners.

#### Dark Card

Used on the main dark background, these cards have a slightly lighter dark background and a subtle inset border. On hover, the background darkens slightly.

```css
.card-dark {
  background-color: var(--color-surface-dark, #1d1b17);
  color: var(--color-text-inverse, #fdfbf8);
  border: none;
  border-radius: var(--radius-lg, 16px);
  box-shadow: var(--elevation-card-inset-dark, rgba(253, 251, 248, 0.24) 0px 0px 0px 0.5px inset);
  padding: 24px; /* inferred from screenshot */
  transition: background-color var(--motion-duration-base, 0.2s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1));
}

.card-dark:hover {
  background-color: var(--color-background-dark, #0b0a09); /* inferred from screenshot */
}
```

#### Light Card

Used within the light background sections, these cards feature a light background and a subtle inset border.

```css
.card-light {
  background-color: var(--color-background-light, #f0eeea);
  color: var(--color-text-primary, #131210);
  border: none;
  border-radius: var(--radius-lg, 16px);
  box-shadow: var(--elevation-card-inset-light, rgba(253, 251, 248, 0.1) 0px 0px 0px 0.5px inset, rgba(253, 251, 248, 0.1) 0px 0.5px 0px 0px inset);
  padding: 24px; /* inferred from screenshot */
  transition: background-color var(--motion-duration-base, 0.2s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1));
}

.card-light:hover {
  background-color: var(--color-primary, #fdfbf8); /* inferred from screenshot */
}
```

### Inputs & Forms

Form elements are designed with a dark, minimalist aesthetic, featuring subtle borders and clear focus states.

#### Text Input

A standard text input field with a dark background and light text, featuring a subtle border and a prominent focus ring.

```css
.input-text {
  background-color: var(--color-surface-dark, #1d1b17);
  color: var(--color-text-inverse, #fdfbf8);
  font-family: var(--typography-body-family, 'Replica', sans-serif);
  font-size: 18px;
  font-weight: 400;
  padding: 12px 16px; /* inferred from screenshot */
  border: 1px solid var(--color-border-dark, rgb(253 251 248 / 0.1));
  border-radius: var(--radius-sm, 4px);
  transition: border-color var(--motion-duration-base, 0.2s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1)), box-shadow var(--motion-duration-base, 0.2s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1));
}

.input-text:focus {
  outline: 1.5px solid var(--color-focus-ring, rgba(253, 251, 248, 0.6));
  outline-offset: 2px;
  border-color: transparent; /* inferred from screenshot */
}

.input-text:disabled {
  opacity: 0.5; /* inferred from screenshot */
  cursor: not-allowed;
}
```

#### Form Label

Labels are typically set in muted text to distinguish them from input values.

```css
.form-label {
  color: var(--color-text-muted, #8c8981);
  font-family: var(--typography-caption-family, 'Replica', sans-serif);
  font-size: 15px;
  font-weight: 400;
  margin-bottom: var(--spacing-4, 4px); /* inferred from screenshot */
}
```

#### Checkbox/Radio

Custom-styled checkboxes and radio buttons (not explicitly visible in screenshot, but `checked` pseudo-state detected for `cky-switch`).

```css
.checkbox-container {
  display: flex;
  align-items: center;
  gap: var(--spacing-8, 8px); /* inferred from screenshot */
  cursor: pointer;
}

.checkbox-input {
  appearance: none;
  width: 20px; /* inferred from screenshot */
  height: 20px; /* inferred from screenshot */
  border: 1px solid var(--color-text-muted, #8c8981); /* inferred from screenshot */
  border-radius: var(--radius-sm, 4px);
  background-color: var(--color-background-dark, #0b0a09); /* inferred from screenshot */
  transition: background-color var(--motion-duration-fast, 0.12s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1)), border-color var(--motion-duration-fast, 0.12s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1));
  position: relative;
  flex-shrink: 0;
}

.checkbox-input:checked {
  background-color: rgb(24, 99, 220); /* from pseudoStates.checked */
  border-color: rgb(24, 99, 220); /* inferred from pseudoStates.checked */
}

.checkbox-input:checked::before {
  content: '';
  display: block;
  width: 10px; /* inferred from screenshot */
  height: 10px; /* inferred from screenshot */
  background-color: var(--color-text-inverse, #fdfbf8); /* inferred from screenshot */
  mask: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="white"><path d="M9 16.17L4.83 12l-1.42 1.41L9 19 21 7l-1.41-1.41z"/></svg>') no-repeat center; /* inferred from screenshot */
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
}

.checkbox-input:focus {
  outline: 1.5px solid var(--color-focus-ring, rgba(253, 251, 248, 0.6));
  outline-offset: 2px;
}
```

### Navigation

The navigation system is clean and unobtrusive, designed for easy access to key sections.

#### Top Navigation Bar

A dark, minimalist navigation bar with subtle borders and light text links. It maintains a fixed position at the top.

```css
.top-nav-bar {
  background-color: var(--color-background-dark, #0b0a09);
  color: var(--color-text-inverse, #fdfbf8);
  padding: var(--spacing-20, 20px) var(--spacing-32, 32px); /* inferred from screenshot */
  border-bottom: 1px solid var(--color-border-dark, rgb(253 251 248 / 0.1)); /* inferred from screenshot */
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: sticky;
  top: 0;
  z-index: 40;
  transition: background-color var(--motion-duration-base, 0.2s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1)), box-shadow var(--motion-duration-base, 0.2s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1));
}
```

#### Navigation Link

Standard links within the navigation bar, featuring a subtle hover effect.

```css
.nav-link {
  color: var(--color-text-inverse, #fdfbf8);
  font-family: var(--typography-body-family, 'Replica', sans-serif);
  font-size: 15px; /* inferred from screenshot */
  font-weight: 400;
  text-decoration: none;
  padding: var(--spacing-8, 8px) var(--spacing-12, 12px); /* inferred from screenshot */
  border-radius: var(--radius-sm, 4px); /* inferred from screenshot */
  transition: background-color var(--motion-duration-fast, 0.12s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1)), color var(--motion-duration-fast, 0.12s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1));
}

.nav-link:hover {
  background-color: var(--color-interactive-hover-dark, rgb(253 251 248 / 0.07));
  color: var(--color-text-inverse, #fdfbf8);
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--color-accent-orange, #ff5a0a); /* inferred from screenshot */
  background-color: transparent;
}
```

#### Dropdown Menu

(None explicitly observed in screenshot, but commonly paired with top navigation. Inferred based on general theme.)

```css
.dropdown-menu {
  background-color: var(--color-background-dark, #0b0a09);
  border: 1px solid var(--color-border-dark, rgb(253 251 248 / 0.1));
  border-radius: var(--radius-md, 10px);
  box-shadow: var(--elevation-menu-dark, inset 0 0 0 0.5px rgb(253 251 248 / 0.14),0 30px 60px -20px rgb(0 0 0 / 0.8));
  padding: var(--spacing-8, 8px) 0;
  position: absolute;
  z-index: 50; /* inferred from other z-indices */
  min-width: 160px; /* inferred from screenshot */
  transition: opacity var(--motion-duration-base, 0.2s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1));
}

.dropdown-menu-item {
  color: var(--color-text-inverse, #fdfbf8);
  font-family: var(--typography-body-family, 'Replica', sans-serif);
  font-size: 15px;
  font-weight: 400;
  padding: var(--spacing-8, 8px) var(--spacing-16, 16px);
  text-decoration: none;
  display: block;
  transition: background-color var(--motion-duration-fast, 0.12s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1));
}

.dropdown-menu-item:hover {
  background-color: var(--color-interactive-hover-dark, rgb(253 251 248 / 0.07));
}
```

### Links

Links are understated, relying on color changes for interaction.

#### Standard Link

Standard text links, typically light text on dark backgrounds, with a subtle color change on hover.

```css
.link-standard {
  color: var(--color-text-inverse, #fdfbf8);
  font-family: var(--typography-body-family, 'Replica', sans-serif);
  font-size: 18px; /* inferred from screenshot */
  font-weight: 400;
  text-decoration: none;
  transition: color var(--motion-duration-fast, 0.12s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1));
}

.link-standard:hover {
  color: var(--color-text-muted, #8c8981);
}

.link-standard:visited {
  color: var(--color-text-muted, #8c8981); /* inferred from screenshot */
}
```

#### Secondary Link

Muted links, often used for less critical information or within dense text blocks.

```css
.link-secondary {
  color: var(--color-text-muted, #8c8981);
  font-family: var(--typography-caption-family, 'Replica', sans-serif);
  font-size: 15px; /* inferred from screenshot */
  font-weight: 400;
  text-decoration: none;
  transition: color var(--motion-duration-fast, 0.12s) var(--motion-easing-out, cubic-bezier(0.16,1,0.3,1));
}

.link-secondary:hover {
  color: var(--color-text-inverse, #fdfbf8);
}

.link-secondary:visited {
  color: var(--color-text-light-muted, #746c64); /* inferred from screenshot */
}
```

### Badges

(none observed in source)

## 5. Layout Principles

-   **Spacing System**:
    Base unit `4px` → scale: `0, 4, 8, 12, 16, 20, 24, 32, 40, 48`
    -   `0`: Used for collapsing margins or removing default spacing.
    -   `4px`: Smallest element spacing, e.g., between icon and text.
    -   `8px`: Inline element separation, small vertical gaps.
    -   `12px`: Padding within smaller components or tight vertical stacking.
    -   `16px`: Standard padding for buttons, input fields, and horizontal spacing.
    -   `20px`: Vertical spacing in navigation bars.
    -   `24px`: Standard vertical spacing between content blocks, column gaps.
    -   `32px`: Section padding, larger component spacing.
    -   `40px`: Larger vertical separation between major content areas.
    -   `48px`: Significant vertical spacing, often for hero sections or large content breaks.
-   **Grid & Container**:
    _Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
    -   Max Width: `1312px` (from `--page`)
    -   Columns: `12` (from `--col` calculation)
    -   Gutter: `24px` (from `--col-gap`)
    -   Section Padding: `clamp(20px, 4vw, 64px)` (from `--gut`) horizontal, `48px` vertical (inferred from screenshot).
-   **Whitespace Philosophy**: Superscale utilizes generous dark-themed whitespace to create a sense of calm and focus. Ample padding around content blocks and significant vertical separation between sections ensure that each piece of information has room to breathe, enhancing readability and reducing visual clutter. The dark background further emphasizes content by providing a stark contrast.
-   **Border Radius Scale**:
    -   `sm`: `4px` — Used for input fields and subtle component rounding.
    -   `md`: `10px` — Standard for buttons and smaller interactive elements.
    -   `lg`: `16px` — Applied to cards and larger content containers.
    -   `xl`: `28px` — Used for distinct, larger rounded elements (inferred from `radii`).
    -   `full`: `999px` — For pill-shaped elements like tags or avatars.

## 6. Depth & Elevation

Superscale employs a subtle elevation system, relying on inset shadows for cards and prominent drop shadows for overlays and menus.

-   **Flat (z-0)**: `none` — Default state for most static content, no perceived depth.
-   **Interactive (z-1)**: `rgb(11, 10, 9) 0px 0px 0px 2.5488px` — Used for focus outlines on interactive elements, providing a clear visual cue.
-   **Card (z-2)**: `rgba(253, 251, 248, 0.24) 0px 0px 0px 0.5px inset` — Subtle inset shadow for dark cards, creating a slight distinction from the background.
-   **Bar Blur (z-39)**: `0 30px 60px -20px rgb(0 0 0 / 0.6)` — Used for elements like blurred backgrounds or subtle overlays beneath higher-level components.
-   **Header (z-40)**: `inset 0 0 0 0.5px rgb(253 251 248 / 0.14),0 30px 60px -20px rgb(0 0 0 / 0.8)` — Applied to the fixed top navigation bar and similar persistent elements, providing distinct separation.
-   **Modal (z-9999999)**: `rgba(0, 0, 0, 0.5) 0px 0px 0px 9999px` (inferred from screenshot) — Used for full-screen overlays like cookie consent banners or modals, ensuring they appear above all other content.

Shadow Philosophy: The system uses delicate inset shadows for content containers to provide subtle separation on dark surfaces. More pronounced drop shadows are reserved for critical UI elements like navigation bars and modals, ensuring they command attention and clearly indicate their elevated stacking context. Focus states are highlighted with a distinct outline rather than a shadow.

## 7. Do's and Don'ts

### Do's

-   Always use `#fdfbf8` for body text on `#0b0a09` backgrounds; measured ratio 19.15 passes AAA.
-   Ensure interactive elements like the Primary Button (`#fdfbf8` background) use `#131210` for text, maintaining AAA contrast.
-   Apply `Replica` font with `400` weight consistently across all text sizes from `15px` to `76px`.
-   Utilize `24px` for column gaps and `48px` for vertical section padding to maintain ample whitespace.
-   Use `10px` border-radius for buttons and `16px` for cards to ensure consistent rounded aesthetics.
-   Implement `outline: 1.5px solid rgba(253, 251, 248, 0.6)` for input focus states for clear accessibility.
-   Use `background-color: rgb(253 251 248 / 0.07)` for hover states on dark navigation links.
-   Maintain `transform: scale(0.97)` for active button states to provide tactile feedback.
-   Apply `rgba(253, 251, 248, 0.24) 0px 0px 0px 0.5px inset` for dark card shadows.
-   Use `Replica 76px/400` for display text and `Replica 18px/400` for body text to establish clear hierarchy.

### Don'ts

-   Never use `#fdfbf8` text on `#ffffff` backgrounds; measured ratio 1.03 fails AA.
-   Avoid using `#746c64` text on `#0b0a09` backgrounds for body text; measured ratio 3.84 only passes AA-large.
-   Do not introduce additional font weights beyond `400` for `Replica` or `Geist Mono`.
-   Do not use spacing values outside the `0, 4, 8, 12, 16, 20, 24, 32, 40, 48` scale.
-   Do not apply `16px` border-radius to buttons; reserve `10px` for buttons and `16px` for cards.
-   Avoid using drop shadows on cards; use the specified inset shadows (`rgba(253, 251, 248, 0.24) 0px 0px 0px 0.5px inset`).
-   Do not use `background-color: #ff5a0a` for standard buttons, reserve it for accent elements.
-   Avoid placing more than two Cards vertically without at least `24px` of vertical spacing.
-   Do not use `Geist Mono` for body text; it is reserved for code and technical data.
-   Do not use `text-decoration: underline` for standard links; rely on color changes and hover states.

## 8. Responsive Behavior

Note: breakpoints below are measured from the source.

-   **Measured Breakpoints**:
    -   **Mobile Small** (~352px): Adjusts layout for very small screens, often single-column.
    -   **Mobile Large** (~480px): Optimizes content for most smartphones, stacks elements.
    -   **Tablet** (~640px): Adapts for tablets in portrait mode, potentially two-column layouts.
    -   **Tablet Landscape** (~760px): Adjusts for tablets in landscape, wider content blocks.
    -   **Desktop Small** (~900px): Transitions to desktop-like layouts, but still compact.
-   **Touch Targets**:
    -   Ensure all interactive elements, especially buttons and links, have a minimum touch target size of `44px` by `44px` (inferred from common accessibility standards).
    -   Maintain at least `8px` of clear space around touch targets to prevent accidental activations.
-   **Collapsing Strategy**:
    -   **Navigation**: The top navigation bar (`.top-nav-bar`) will likely collapse into a hamburger menu icon below `640px` (inferred from common patterns).
    -   **Cards**: Multiple column card layouts will stack vertically on screens below `640px`, transitioning to a single column.
    -   **Typography**: Display and Heading text sizes (`76px`, `51px`) will scale down proportionally on smaller viewports (e.g., `51px` on mobile for display).
    -   **Padding**: Section padding (`clamp(20px,4vw,64px)`) will reduce on mobile to `20px` to maximize content area.
    -   **Forms**: Multi-column form layouts will collapse into single columns on screens below `640px`.
    -   **Spacing**: Horizontal spacing between elements will decrease on smaller screens, prioritizing vertical stacking.

## 9. Agent Prompt Guide

-   **Quick Color Reference**
    -   `primary`: `#fdfbf8`
    -   `background-dark`: `#0b0a09`
    -   `background-light`: `#f0eeea`
    -   `text-primary`: `#131210`
    -   `text-inverse`: `#fdfbf8`
    -   `text-muted`: `#8c8981`
    -   `text-light-muted`: `#746c64`
    -   `accent-orange`: `#ff5a0a`
    -   `surface-dark`: `#1d1b17`
    -   `surface-light`: `#fdfbf8`
    -   `border-dark`: `rgb(253 251 248 / 0.1)`
    -   `border-light`: `rgb(19 18 16 / 0.1)`
    -   `interactive-hover-dark`: `rgb(253 251 248 / 0.07)`
    -   `interactive-hover-light`: `rgb(19 18 16 / 0.045)`
    -   `focus-ring`: `rgba(253, 251, 248, 0.6)`
-   **Iteration Guide**:
    1.  Always use `Replica` font at `400` weight for all UI text.
    2.  Set primary CTA buttons with `#fdfbf8` background, `#131210` text, and `10px` border-radius.
    3.  Maintain a base spacing unit of `4px` and use values from the `0, 4, 8, 12, 16, 20, 24, 32, 40, 48` scale.
    4.  Apply `16px` border-radius to all cards and containers.
    5.  Ensure input fields have `4px` border-radius and a `1.5px` solid `rgba(253, 251, 248, 0.6)` focus ring.
    6.  Use `transform: scale(0.97)` for all button active states.
    7.  Implement `background-color: rgb(253 251 248 / 0.07)` for hover states on dark interactive elements.
    8.  Utilize `inset 0 0 0 0.5px rgba(253, 251, 248, 0.24)` for dark card shadows.
    9.  Ensure text color `#fdfbf8` on background `#0b0a09` passes AAA contrast.
    10. Design for mobile-first, collapsing multi-column layouts to single columns below `640px`.
    11. Use `0.2s cubic-bezier(0.16,1,0.3,1)` for standard transitions on interactive elements.
    12. The top navigation bar should use z-index `40` and feature `0 30px 60px -20px rgb(0 0 0 / 0.8)` shadow.