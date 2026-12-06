---
name: Reflection
url: https://reflection.ai
colors:
  primary: '#24310f'
  background: '#f8f6f0'
  text-primary: '#1a1b1a'
  text-inverse: '#ffffff'
  text-muted: '#525252'
  surface-light: '#f1ede1'
  surface-dark-accent: '#1e3207'
  accent-lime: '#cee04b'
  accent-lime-bright: '#dcef54'
  border-light: '#e5e5e5'
  shadow-default: 'rgba(1, 1, 63, 0.1)'
typography:
  display:
    family: 'NaN Serf B'
    size: 58px
    weight: 400
    line-height: 1.2
    letter-spacing: -0.05em
  heading-xl:
    family: 'NaN Serf B'
    size: 40px
    weight: 400
    line-height: 1.2
    letter-spacing: -0.05em
  heading-s:
    family: 'NaN Serf B'
    size: 32px
    weight: 350
    line-height: 1.1
    letter-spacing: -0.03em
  body:
    family: 'NaN Serf Sans'
    size: 16px
    weight: 400
    line-height: 1.5
  body-s:
    family: 'NaN Serf Sans'
    size: 14px
    weight: 400
    line-height: 1.5
  caption:
    family: 'NaN Serf Sans'
    size: 12px
    weight: 400
    line-height: 1.5
  code:
    family: 'ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace'
    size: 14px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [4, 8, 12, 16, 20, 24, 32, 40, 48]
radius:
  sm: 4px
  md: 6px
  lg: 12px
  xl: 16px
  full: 9999px
elevation:
  card: '0px 2px 19px -4px {colors.shadow-default}'
motion:
  duration-micro: '120ms'
  duration-fast: '150ms'
  duration-base: '250ms'
  duration-medium: '300ms'
  duration-hero: '1s'
  easing-standard: 'ease-in-out'
  easing-ease-out: 'ease-out'
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.text-inverse}'
    radius: '{radius.full}'
    padding: '12px 24px'
    font-weight: 500
  button-secondary:
    bg: '{colors.background}'
    text: '{colors.text-primary}'
    border: '1px solid {colors.text-primary}'
    radius: '{radius.full}'
    padding: '12px 24px'
    font-weight: 400
  card:
    bg: '{colors.surface-light}'
    radius: '{radius.xl}'
    shadow: '{elevation.card}'
---

# Design System Inspired by Reflection

## 1. Visual Theme & Atmosphere

Reflection.ai employs a sophisticated and organic visual theme, characterized by a dominant palette of off-white (`#f8f6f0`), dark forest green (`#24310f`), and bright lime green (`#cee04b`). Typography blends the elegant serif `NaN Serf B` for impactful display headings (e.g., "Introducing Beam" at 58px) with the highly legible sans-serif `NaN Serf Sans` for body text (16px). A signature visual element is the dynamic, dotted concentric circle animation that subtly introduces hero content, driven by CSS keyframe animations like `hero-ring-rotate-in` over 4 seconds.

The aesthetic balances a natural, earthy feel with a tech-forward precision, evident in the clean line-art iconography and abstract photography that often features subtle dotted overlays. Generous use of whitespace, particularly 48px vertical spacing between sections, creates a calm and focused user experience. Interactive elements, such as buttons and highlighted icons, consistently leverage the vibrant `#cee04b` lime green, providing clear points of engagement against the muted background.

**Key Characteristics**
- **Earthy Palette**: Dark green (`#24310f`) and off-white (`#f8f6f0`).
- **Accent Lime**: Bright `#cee04b` for interactive elements and icons.
- **Typographic Contrast**: Serif `NaN Serf B` for headings, sans-serif `NaN Serf Sans` for body.
- **Dotted Animations**: CSS keyframe-driven concentric circle patterns.
- **Line-Art Icons**: Geometric, monochrome dark green or lime green.
- **Ample Whitespace**: Significant 48px+ vertical padding between content blocks.
- **Rounded Forms**: Buttons and cards feature `6px` to `16px` border radii.

## 2. Color Palette & Roles

- **Primary (`#24310f`)** — The deep forest green serves as the brand's primary identity color, used for prominent section backgrounds, primary call-to-action buttons, and the main logo.
- **Background (`#f8f6f0`)** — A warm, off-white hue functioning as the default page background and for light-themed card surfaces, providing a clean canvas.
- **Text Primary (`#1a1b1a`)** — A very dark gray, almost black, used for primary body text, headings, and high-contrast elements on light backgrounds.
- **Text Inverse (`#ffffff`)** — Pure white text, reserved for use on dark backgrounds like the primary green, ensuring optimal readability.
- **Text Muted (`#525252`)** — A medium gray used for secondary information, less prominent text, and subtle details, offering a softer contrast.
- **Surface Light (`#f1ede1`)** — A warm, slightly darker off-white accent background, used for feature cards and specific content sections to provide subtle visual separation.
- **Surface Dark Accent (`#1e3207`)** — A darker shade of green, used for subtle background elements or borders within dark sections, adding depth.
- **Accent Lime (`#cee04b`)** — A vibrant lime green, used for interactive elements, icons, highlights, and visual indicators, drawing user attention.
- **Accent Lime Bright (`#dcef54`)** — A slightly brighter lime green, used for more prominent interactive states or key highlights, ensuring high visibility.
- **Border Light (`#e5e5e5`)** — A light gray used for subtle borders, such as around the cookie consent dialog, providing minimal structural definition.
- **Shadow Default (`rgba(1, 1, 63, 0.1)`)** — A subtle, cool-toned shadow color used for elevation effects, contributing to a sense of depth.

## 3. Typography Rules

- **Font Family**: Primary headings use `'NaN Serf B'`, while body text and general UI elements use `'NaN Serf Sans', system-ui, -apple-system, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif`. Monospace text utilizes `'ui-monospace', SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace` for code.

- **Hierarchy**:
  - **Display**: `'NaN Serf B'` `58px` `400` · line-height `1.2` · tracking `-.05em` · Used for prominent hero titles.
  - **H1**: `'NaN Serf B'` `40px` `400` · line-height `1.2` · tracking `-.05em` · Main section headings.
  - **H2**: `'NaN Serf B'` `32px` `350` · line-height `1.1` · tracking `-.03em` · Prominent subheadings and feature titles.
  - **Body**: `'NaN Serf Sans'` `16px` `400` · line-height `1.5` · Standard paragraph text for readability.
  - **Body Small**: `'NaN Serf Sans'` `14px` `400` · line-height `1.5` · Secondary text, navigation items, and detailed descriptions.
  - **Caption**: `'NaN Serf Sans'` `12px` `400` · line-height `1.5` · Metadata, legal disclaimers, and minor annotations.
  - **Code**: `'ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace'` `14px` `400` · line-height `1.5` · For inline code snippets and code blocks.

- **Principles**
  - **Serif for Impact**: `NaN Serf B` is reserved for large, impactful headlines to establish a strong brand voice.
  - **Sans-serif for Legibility**: `NaN Serf Sans` is consistently used for all body text and UI elements to ensure clear readability at various sizes.
  - **Generous Line-Height**: A line-height of 1.5 for body text ensures comfortable reading and ample vertical rhythm.
  - **Subtle Letter-Spacing**: Display and heading styles incorporate negative letter-spacing to enhance visual density and sophistication.
  - **Clear Hierarchy**: Distinct font sizes and weights are applied to create a clear visual hierarchy, guiding the user through content.

## 4. Component Stylings

### Buttons

Buttons feature a full border-radius, creating a pill-like shape. Interaction states are designed to be smooth and responsive, with subtle visual feedback.

#### Primary Button
A prominent call-to-action button with a dark green background and white text.
```css
.button-primary {
  background-color: var(--color-primary, #24310f);
  color: var(--color-text-inverse, #ffffff);
  font-family: var(--typography-body-family, 'NaN Serf Sans');
  font-size: 14px; /* Inferred from screenshot, matches `buttons` token */
  font-weight: var(--components-button-primary-font-weight, 500);
  padding: var(--components-button-primary-padding, 12px 24px);
  border: none;
  border-radius: var(--radius-full, 9999px);
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--spacing-8, 8px); /* inferred from screenshot */
  transition: background-color var(--motion-duration-fast, 150ms) var(--motion-easing-ease-out, ease-out),
              transform var(--motion-duration-fast, 150ms) var(--motion-easing-ease-out, ease-out);
}

.button-primary:hover {
  background-color: var(--color-surface-dark-accent, #1e3207); /* inferred from screenshot */
  transform: translateY(-1px); /* inferred from screenshot */
}

.button-primary:active {
  background-color: var(--color-surface-dark-accent, #1e3207); /* inferred from screenshot */
  transform: translateY(0); /* inferred from screenshot */
}

.button-primary:disabled {
  background-color: var(--color-primary, #24310f); /* inferred from screenshot */
  opacity: 0.5; /* inferred from screenshot */
  cursor: not-allowed;
}
```

#### Secondary Button
A less prominent button with a light background, dark text, and a dark border.
```css
.button-secondary {
  background-color: var(--color-background, #f8f6f0);
  color: var(--color-text-primary, #1a1b1a);
  font-family: var(--typography-body-family, 'NaN Serf Sans');
  font-size: 14px; /* Inferred from screenshot, matches `buttons` token */
  font-weight: var(--components-button-secondary-font-weight, 400);
  padding: var(--components-button-secondary-padding, 12px 24px);
  border: 1px solid var(--color-text-primary, #1a1b1a);
  border-radius: var(--radius-full, 9999px);
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: var(--spacing-8, 8px); /* inferred from screenshot */
  transition: background-color var(--motion-duration-fast, 150ms) var(--motion-easing-ease-out, ease-out),
              color var(--motion-duration-fast, 150ms) var(--motion-easing-ease-out, ease-out),
              border-color var(--motion-duration-fast, 150ms) var(--motion-easing-ease-out, ease-out),
              transform var(--motion-duration-fast, 150ms) var(--motion-easing-ease-out, ease-out);
}

.button-secondary:hover {
  background-color: var(--color-surface-light, #f1ede1); /* inferred from screenshot */
  color: var(--color-text-primary, #1a1b1a);
  border-color: var(--color-text-primary, #1a1b1a);
  transform: translateY(-1px); /* inferred from screenshot */
}

.button-secondary:active {
  background-color: var(--color-surface-light, #f1ede1); /* inferred from screenshot */
  color: var(--color-text-primary, #1a1b1a);
  border-color: var(--color-text-primary, #1a1b1a);
  transform: translateY(0); /* inferred from screenshot */
}

.button-secondary:disabled {
  background-color: var(--color-background, #f8f6f0);
  color: var(--color-text-muted, #525252); /* inferred from screenshot */
  border-color: var(--color-text-muted, #525252); /* inferred from screenshot */
  opacity: 0.7; /* inferred from screenshot */
  cursor: not-allowed;
}
```

#### Ghost Button (Text-only)
A button that appears as plain text, often used for secondary actions within a content block.
```css
.button-ghost {
  background: none;
  color: var(--color-text-primary, #1a1b1a);
  font-family: var(--typography-body-family, 'NaN Serf Sans');
  font-size: 14px; /* inferred from screenshot */
  font-weight: 400; /* inferred from screenshot */
  padding: 8px 12px; /* inferred from screenshot */
  border: none;
  border-radius: var(--radius-md, 6px);
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: var(--spacing-4, 4px); /* inferred from screenshot */
  transition: color var(--motion-duration-fast, 150ms) var(--motion-easing-ease-out, ease-out),
              background-color var(--motion-duration-fast, 150ms) var(--motion-easing-ease-out, ease-out);
}

.button-ghost:hover {
  color: var(--color-primary, #24310f); /* inferred from screenshot */
  background-color: rgba(36, 49, 15, 0.05); /* inferred from screenshot */
}

.button-ghost:active {
  color: var(--color-primary, #24310f); /* inferred from screenshot */
  background-color: rgba(36, 49, 15, 0.1); /* inferred from screenshot */
}

.button-ghost:disabled {
  color: var(--color-text-muted, #525252); /* inferred from screenshot */
  opacity: 0.6; /* inferred from screenshot */
  cursor: not-allowed;
}
```

### Cards & Containers

#### Standard Card
Content containers with a warm off-white background and a subtle shadow, featuring a generous border radius.
```css
.card {
  background-color: var(--components-card-bg, #f1ede1);
  color: var(--color-text-primary, #1a1b1a);
  padding: var(--spacing-32, 32px); /* inferred from screenshot */
  border-radius: var(--components-card-radius, 16px);
  box-shadow: var(--components-card-shadow, 0px 2px 19px -4px rgba(1, 1, 63, 0.1));
  transition: box-shadow var(--motion-duration-base, 250ms) var(--motion-easing-standard, ease-in-out),
              transform var(--motion-duration-base, 250ms) var(--motion-easing-standard, ease-in-out);
}

.card:hover {
  box-shadow: 0px 4px 24px -6px var(--colors-shadow-default, rgba(1, 1, 63, 0.15)); /* inferred from screenshot */
  transform: translateY(-2px); /* inferred from screenshot */
}
```

#### Feature Card
A variant of the standard card, often used for highlighting key features, with a distinct lime green icon.
```css
.card-feature {
  background-color: var(--colors-surface-light, #f1ede1);
  color: var(--colors-text-primary, #1a1b1a);
  padding: var(--spacing-24, 24px); /* inferred from screenshot */
  border-radius: var(--radius-xl, 16px);
  box-shadow: var(--elevation-card, 0px 2px 19px -4px rgba(1, 1, 63, 0.1));
  display: flex;
  flex-direction: column;
  gap: var(--spacing-16, 16px);
  transition: box-shadow var(--motion-duration-base, 250ms) var(--motion-easing-standard, ease-in-out),
              transform var(--motion-duration-base, 250ms) var(--motion-easing-standard, ease-in-out);
}

.card-feature .icon {
  color: var(--colors-accent-lime, #cee04b);
  fill: var(--colors-accent-lime, #cee04b);
  width: var(--spacing-40, 40px); /* inferred from screenshot */
  height: var(--spacing-40, 40px); /* inferred from screenshot */
}

.card-feature:hover {
  box-shadow: 0px 4px 24px -6px var(--colors-shadow-default, rgba(1, 1, 63, 0.15)); /* inferred from screenshot */
  transform: translateY(-2px); /* inferred from screenshot */
}
```

### Inputs & Forms

#### Text Input
Standard text input field with a light background and subtle border.
```css
.input-text {
  background-color: var(--color-background, #f8f6f0);
  color: var(--color-text-primary, #1a1b1a);
  font-family: var(--typography-body-family, 'NaN Serf Sans');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  padding: 10px 16px; /* inferred from screenshot */
  border: 1px solid var(--color-border-light, #e5e5e5);
  border-radius: var(--radius-lg, 12px);
  width: 100%;
  transition: border-color var(--motion-duration-fast, 150ms) var(--motion-easing-ease-out, ease-out),
              box-shadow var(--motion-duration-fast, 150ms) var(--motion-easing-ease-out, ease-out);
}

.input-text:focus {
  border-color: var(--color-accent-lime, #cee04b);
  outline: none;
  box-shadow: 0 0 0 2px rgba(206, 224, 75, 0.3); /* inferred from screenshot */
}

.input-text:disabled {
  background-color: var(--color-surface-light, #f1ede1); /* inferred from screenshot */
  color: var(--color-text-muted, #525252); /* inferred from screenshot */
  cursor: not-allowed;
}
```

#### Form Label
Text label associated with form inputs.
```css
.form-label {
  color: var(--color-text-primary, #1a1b1a);
  font-family: var(--typography-body-s-family, 'NaN Serf Sans');
  font-size: var(--typography-body-s-size, 14px);
  font-weight: var(--typography-body-s-weight, 400);
  line-height: var(--typography-body-s-line-height, 1.5);
  display: block;
  margin-bottom: var(--spacing-8, 8px);
}
```

#### Checkbox/Radio
Custom styled checkbox or radio button.
```css
.checkbox, .radio {
  appearance: none;
  width: 20px; /* inferred from screenshot */
  height: 20px; /* inferred from screenshot */
  border: 2px solid var(--color-text-primary, #1a1b1a);
  border-radius: var(--radius-sm, 4px); /* square for checkbox, full for radio */
  display: inline-block;
  vertical-align: middle;
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 150ms) var(--motion-easing-ease-out, ease-out),
              border-color var(--motion-duration-fast, 150ms) var(--motion-easing-ease-out, ease-out);
}

.radio {
  border-radius: var(--radius-full, 9999px);
}

.checkbox:checked, .radio:checked {
  background-color: var(--color-accent-lime, #cee04b);
  border-color: var(--color-accent-lime, #cee04b);
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 16 16' fill='white' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M12.207 4.793a1 1 0 010 1.414l-5 5a1 1 0 01-1.414 0l-2-2a1 1 0 011.414-1.414L6.5 9.086l4.293-4.293a1 1 0 011.414 0z'/%3E%3C/svg%3E"); /* inferred from screenshot */
  background-size: 100% 100%;
  background-position: center;
  background-repeat: no-repeat;
}

.radio:checked {
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 16 16' fill='white' xmlns='http://www.w3.org/2000/svg'%3E%3Ccircle cx='8' cy='8' r='4'/%3E%3C/svg%3E"); /* inferred from screenshot */
}

.checkbox:disabled, .radio:disabled {
  border-color: var(--color-text-muted, #525252);
  background-color: var(--color-surface-light, #f1ede1); /* inferred from screenshot */
  opacity: 0.7; /* inferred from screenshot */
  cursor: not-allowed;
}
```

### Navigation

#### Top Navigation Bar
The header bar containing the logo and main navigation links.
```css
.navbar {
  background-color: var(--color-background, #f8f6f0);
  padding: var(--spacing-24, 24px) var(--spacing-48, 48px); /* inferred from screenshot */
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 50; /* from elevation.zIndexValues */
  box-shadow: none; /* inferred from screenshot */
  transition: background-color var(--motion-duration-base, 250ms) var(--motion-easing-standard, ease-in-out);
}

.navbar-logo {
  height: 24px; /* inferred from screenshot */
  width: auto;
}
```

#### Navigation Link
Individual links within the navigation bar.
```css
.nav-link {
  color: rgba(26, 27, 26, 0.7); /* text-fg/70 from topClassStrings */
  font-family: var(--typography-body-s-family, 'NaN Serf Sans');
  font-size: var(--typography-body-s-size, 14px);
  font-weight: 400;
  line-height: var(--typography-body-s-line-height, 1.5);
  text-decoration: none;
  position: relative;
  display: inline-flex;
  align-items: center;
  gap: var(--spacing-4, 4px);
  transition: color var(--motion-duration-fast, 150ms) var(--motion-easing-ease-out, ease-out);
}

.nav-link::after {
  content: '';
  position: absolute;
  right: -10px; /* inferred from screenshot */
  top: 50%;
  transform: translateY(-50%);
  width: 6px; /* inferred from screenshot */
  height: 6px; /* inferred from screenshot */
  background-color: var(--color-accent-lime, #cee04b); /* inferred from screenshot */
  border-radius: var(--radius-full, 9999px);
  opacity: 0;
  transition: opacity var(--motion-duration-fast, 150ms) var(--motion-easing-ease-out, ease-out);
}

.nav-link:hover {
  color: var(--color-text-primary, #1a1b1a);
}

.nav-link:hover::after {
  opacity: 1;
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--color-text-primary, #1a1b1a);
}

.nav-link.active::after,
.nav-link[aria-current="page"]::after {
  opacity: 1;
}
```

#### Dropdown Menu
(None observed in source screenshots, providing a general style based on brand aesthetic)
```css
.dropdown-menu {
  background-color: var(--color-background, #f8f6f0);
  border: 1px solid var(--color-border-light, #e5e5e5);
  border-radius: var(--radius-md, 6px);
  box-shadow: 0px 4px 12px rgba(1, 1, 63, 0.08); /* inferred from screenshot */
  padding: var(--spacing-8, 8px) 0;
  position: absolute;
  z-index: 40; /* inferred from screenshot */
  min-width: 160px; /* inferred from screenshot */
  opacity: 0;
  visibility: hidden;
  transform: translateY(10px);
  transition: opacity var(--motion-duration-base, 250ms) var(--motion-easing-standard, ease-in-out),
              transform var(--motion-duration-base, 250ms) var(--motion-easing-standard, ease-in-out);
}

.dropdown-menu.open {
  opacity: 1;
  visibility: visible;
  transform: translateY(0);
}

.dropdown-menu-item {
  color: var(--color-text-primary, #1a1b1a);
  font-family: var(--typography-body-s-family, 'NaN Serf Sans');
  font-size: var(--typography-body-s-size, 14px);
  padding: var(--spacing-8, 8px) var(--spacing-16, 16px);
  text-decoration: none;
  display: block;
  transition: background-color var(--motion-duration-fast, 150ms) var(--motion-easing-ease-out, ease-out),
              color var(--motion-duration-fast, 150ms) var(--motion-easing-ease-out, ease-out);
}

.dropdown-menu-item:hover {
  background-color: var(--color-surface-light, #f1ede1); /* inferred from screenshot */
  color: var(--color-text-primary, #1a1b1a);
}
```

### Links

#### Standard Link
Inline text links, typically dark text on a light background.
```css
.link-standard {
  color: rgba(26, 27, 26, 0.7); /* text-fg/70 from topClassStrings */
  text-decoration: none;
  position: relative;
  display: inline-flex;
  align-items: center;
  gap: var(--spacing-4, 4px);
  transition: color var(--motion-duration-fast, 150ms) var(--motion-easing-ease-out, ease-out);
}

.link-standard::before {
  content: '';
  position: absolute;
  left: -10px; /* inferred from screenshot */
  top: 50%;
  transform: translateY(-50%);
  width: 6px; /* inferred from screenshot */
  height: 6px; /* inferred from screenshot */
  background-color: var(--color-accent-lime, #cee04b); /* inferred from screenshot */
  border-radius: var(--radius-full, 9999px);
  opacity: 0;
  transition: opacity var(--motion-duration-fast, 150ms) var(--motion-easing-ease-out, ease-out);
}

.link-standard:hover {
  color: var(--color-text-primary, #1a1b1a);
}

.link-standard:hover::before {
  opacity: 1;
}

.link-standard:visited {
  color: var(--color-text-muted, #525252); /* inferred from screenshot */
}
```

#### Secondary Link
Links used for less prominent actions or information, often in a muted color.
```css
.link-secondary {
  color: var(--color-text-muted, #525252);
  text-decoration: none;
  transition: color var(--motion-duration-fast, 150ms) var(--motion-easing-ease-out, ease-out);
}

.link-secondary:hover {
  color: var(--color-text-primary, #1a1b1a); /* inferred from screenshot */
}

.link-secondary:visited {
  color: var(--color-text-muted, #525252); /* inferred from screenshot */
}
```

### Badges
(None observed in source)

## 5. Layout Principles

- **Spacing System**: The design system uses a base unit of `4px` with a comprehensive scale to ensure consistent spacing across all elements.
  - Scale: `4px`, `8px`, `12px`, `16px`, `20px`, `24px`, `32px`, `40px`, `48px`.
  - Usage Context:
    - `4px`, `8px`: Smallest gaps, icon-to-text spacing, tight element separation.
    - `12px`, `16px`: Internal padding for buttons, input fields, and list item spacing.
    - `20px`, `24px`: Component padding, spacing between smaller sections or grouped elements.
    - `32px`, `40px`: Vertical spacing between major content blocks, card padding.
    - `48px`: Large section padding, generous whitespace for visual breathing room.

- **Grid & Container** *(Suggested — not measured)*:
  _Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
  - Max Width: `1280px`
  - Columns: `12`
  - Gutter: `24px`
  - Section Padding: `48px` horizontal, `64px` vertical.

- **Whitespace Philosophy**: Reflection.ai embraces a philosophy of generous whitespace, particularly large vertical gaps between content sections and ample padding within components. This creates a calm, uncluttered, and premium feel, allowing content to breathe and enhancing focus on key information. The off-white background (`#f8f6f0`) serves as a neutral canvas, making the content and interactive elements stand out.

- **Border Radius Scale**:
  - `sm: 4px` — Subtle rounding for small elements like checkboxes or internal component details.
  - `md: 6px` — Standard rounding for interactive elements like buttons and form fields.
  - `lg: 12px` — Moderate rounding for larger interactive components or small cards.
  - `xl: 16px` — Prominent rounding for main content cards and containers.
  - `full: 9999px` — Used for pill-shaped elements and certain interactive indicators.

## 6. Depth & Elevation

- **Flat (z-0)**: `none` — Default state for background elements and non-interactive surfaces.
- **Card (z-10)**: `0px 2px 19px -4px rgba(1, 1, 63, 0.1)` — Used for standard cards and feature blocks, providing a subtle lift from the background.
- **Hover (z-20)**: `0px 4px 24px -6px rgba(1, 1, 63, 0.15)` (inferred from screenshot) — Applied to interactive cards or elements on hover, indicating interactivity and a slight lift.
- **Overlay (z-40)**: `0 0 0 9999px rgba(0,0,0,0.5)` (inferred from screenshot) — For full-screen overlays such as modals or lightboxes, creating a strong visual separation.
- **Header (z-50)**: `none` — Fixed navigation bar, positioned above other content but without an explicit shadow in its default state.

**Shadow Philosophy**: The design system uses subtle, single-direction shadows with a cool `rgba(1, 1, 63, 0.1)` tint. Shadows are primarily employed to distinguish interactive components and content cards, providing a gentle sense of depth and hierarchy without appearing heavy. Hover states introduce a slightly more pronounced shadow to visually reinforce interaction.

## 7. Do's and Don'ts

### Do's
- **Do** use `NaN Serf B` at `58px` `400` for hero titles, ensuring a strong visual impact.
- **Do** maintain body text in `NaN Serf Sans` `16px` `400` on `#f8f6f0` for AAA readability (ratio 15.99).
- **Do** apply `12px 24px` padding and `9999px` border-radius to the Primary Button (`#24310f`).
- **Do** ensure all interactive elements, like buttons and links, provide visual feedback on hover using `ease-out` transitions.
- **Do** use `48px` vertical spacing between major content sections to maintain ample whitespace.
- **Do** pair `#ffffff` text on `#24310f` backgrounds for high contrast (ratio 13.87, AAA).
- **Do** use `16px` border-radius for all `card` components to maintain a consistent rounded aesthetic.
- **Do** highlight interactive icons and key elements using `accent-lime` (`#cee04b`).
- **Do** ensure form input fields show a `2px` `accent-lime` (`#cee04b`) focus ring.
- **Do** use the `4px`, `8px`, `12px`, `16px`, `20px`, `24px`, `32px`, `40px`, `48px` spacing scale consistently.

### Don'ts
- **Don't** use `#ffffff` text directly on the `#f8f6f0` background; measured ratio 1.08 fails AA.
- **Don't** introduce custom spacing values outside the `4px` base scale (e.g., avoid `10px` or `30px`).
- **Don't** use `NaN Serf B` for body text; it is reserved for headings and display.
- **Don't** apply shadows to elements that are not interactive or intended for elevation.
- **Don't** use `text-muted` (`#525252`) on `surface-light` (`#f1ede1`) for critical information; while it passes AAA (ratio 7.23), it's best for secondary content.
- **Don't** deviate from the `9999px` border-radius for pill-shaped buttons like the Primary Button.
- **Don't** use `accent-lime` (`#cee04b`) as a primary background color for large sections.
- **Don't** use `14px` font size for primary body text; reserve `16px` for optimal readability.
- **Don't** omit the subtle dot indicator on navigation links (`.nav-link`) on hover or active states.
- **Don't** use `0px` border-radius for cards; always apply at least `16px`.

## 8. Responsive Behavior *(Suggested — not measured)*

_Note: breakpoints below are industry-standard recommendations, not measurements from the source. Adjust to the brand's actual media queries when implementing._

- **Suggested Breakpoints**:
  - **Mobile Small** (~320px): Content stacks vertically; increased vertical padding.
  - **Mobile Large** (~480px): Single column layout with larger typography for readability.
  - **Tablet** (~768px): Navigation collapses into a hamburger menu; content may begin a two-column layout.
  - **Desktop** (~1024px): Full navigation visible; multi-column layouts for main content areas.
  - **Desktop Large** (~1440px): Wider content containers; increased horizontal padding.

- **Touch Targets**:
  - Minimum touch target size: `44px` by `44px` for all interactive elements.
  - Minimum spacing between touch targets: `8px` to prevent accidental taps.

- **Collapsing Strategy**:
  - **Navigation**: Top navigation links collapse into a hamburger menu icon on tablet (`~768px`) and smaller viewports.
  - **Cards**: Multi-column card layouts transition to a single-column stack on mobile (`~480px`).
  - **Typography**: Display and heading font sizes scale down on smaller screens for better fit and legibility.
  - **Padding**: Horizontal and vertical section padding reduces on mobile to maximize content area.
  - **Forms**: Input fields maintain full width, but their vertical spacing may be adjusted for tighter layouts.
  - **Spacing**: Larger spacing values (e.g., `48px`) may reduce to `32px` or `24px` on mobile.

## 9. Agent Prompt Guide

- **Quick Color Reference**
  - Primary: `#24310f`
  - Background: `#f8f6f0`
  - Text Primary: `#1a1b1a`
  - Text Inverse: `#ffffff`
  - Text Muted: `#525252`
  - Surface Light: `#f1ede1`
  - Surface Dark Accent: `#1e3207`
  - Accent Lime: `#cee04b`
  - Accent Lime Bright: `#dcef54`
  - Border Light: `#e5e5e5`
  - Shadow Default: `rgba(1, 1, 63, 0.1)`

- **Iteration Guide**:
  1. Always use `NaN Serf B` for headings and `NaN Serf Sans` for body text.
  2. Ensure all primary CTAs are `button-primary` with `#24310f` background and `9999px` radius.
  3. Apply `12px 24px` padding to all standard buttons.
  4. Utilize the `4px` spacing scale (`4, 8, 12, 16, 20, 24, 32, 40, 48`) for all layout and component spacing.
  5. All cards must have `16px` border-radius and the `elevation.card` shadow.
  6. Input fields require a `1px` `#e5e5e5` border and `12px` border-radius.
  7. Implement `250ms ease-in-out` transitions for color and background changes.
  8. Navigation links should be `14px` `NaN Serf Sans` and show a `6px` `#cee04b` dot on hover.
  9. Ensure `text-primary` (`#1a1b1a`) on `background` (`#f8f6f0`) for all main text content.
  10. Use `accent-lime` (`#cee04b`) for interactive icons and focus states.
  11. Collapse navigation into a hamburger menu at `768px` viewport width.
  12. Apply `0px 2px 19px -4px rgba(1, 1, 63, 0.1)` for card shadows.