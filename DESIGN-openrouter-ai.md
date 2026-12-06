---
name: OpenRouter
url: https://openrouter.ai/
colors:
  background: '#fcfcfe'
  text-primary: '#03080a'
  primary: '#7624f4'
  primary-hover: '#641ce0'
  accent-blue: '#035ade'
  link-hover: '#0352c9'
  text-inverse: '#fcfcfe'
  text-muted: '#6b7280'
  surface-card: '#ffffff'
  border-subtle: '#e5e7eb'
  success: '#00bf6f'
  error-text: '#bf0024'
  error-bg: '#ff2d5514'
  error-border: '#ff2d55'
  black-shadow: '#000000'
  orange: '#ff6849'
  amber: '#ffab00'
  focus-ring-inner: '#e5e7eb'
  focus-ring-outer: '#03080a'
typography:
  display:
    family: 'jakarta'
    size: 56px
    weight: 600
    line-height: 1.2
  h1:
    family: 'jakarta'
    size: 36px
    weight: 600
    line-height: 1.2
  body:
    family: 'jakarta'
    size: 16px
    weight: 450
    line-height: 1.5
  small:
    family: 'jakarta'
    size: 14px
    weight: 450
    line-height: 1.5
  caption:
    family: 'jakarta'
    size: 12px
    weight: 450
    line-height: 1.5
  code:
    family: 'GeistMono'
    size: 14px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96]
radius:
  sm: 4px
  md: 6px
  lg: 8px
  full: 9999px
elevation:
  z-nav: 10
  z-tooltip: 20
  z-popover: 49
  z-modal: 100
  z-notification: 110
  card-hover: '0 8px 20px -8px rgba(0,0,0,0.12)'
  fusion-card-hover: '0 8px 30px rgba(0,0,0,0.12), 0 0 1px rgba(0,0,0,0.1)'
  input-focus-ring: '0 0 0 2px {colors.focus-ring-inner}, 0 0 0 4px {colors.focus-ring-outer}'
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.text-inverse}'
    radius: '{radius.md}'
    padding: '8px 16px'
    font-weight: '{typography.body.weight}'
  button-secondary:
    bg: '{colors.background}'
    text: '{colors.text-primary}'
    border: '1px solid {colors.border-subtle}'
    radius: '{radius.md}'
    padding: '8px 16px'
    font-weight: '{typography.body.weight}'
  card:
    bg: '{colors.surface-card}'
    radius: '{radius.lg}'
    shadow: 'none'
  input:
    bg: '{colors.background}'
    text: '{colors.text-primary}'
    border: '1px solid {colors.border-subtle}'
    radius: '{radius.md}'
    padding: '8px 12px'
motion:
  duration-fast: '150ms'
  duration-base: '200ms'
  duration-slow: '500ms'
  easing-standard: 'ease'
  easing-ease-out: 'ease-out'
---

# Design System Inspired by OpenRouter

## 1. Visual Theme & Atmosphere
OpenRouter presents a clean, high-tech aesthetic characterized by a dominant near-white background (`#fcfcfe`) that provides ample visual breathing room. This expansive canvas sharply contrasts with the deep charcoal text (`#03080a`) for headings and body content, ensuring high readability. The brand identity is reinforced by vibrant accent colors, primarily a rich purple (`#7624f4`) used for primary calls-to-action and a distinct blue (`#035ade`) for links and secondary interactive elements.

The visual language is further defined by its geometric iconography and subtle, often animated, illustrations that convey complex technical concepts with clarity. Generous use of whitespace, combined with the clean sans-serif 'jakarta' font family, establishes a professional and modern atmosphere. Interactive elements feature smooth, fast CSS transitions, such as `transform` and `box-shadow` changes on hover, enhancing user engagement without being distracting.

Key Characteristics:
- Dominant `#fcfcfe` background with high contrast `#03080a` text.
- Primary accent color `#7624f4` for CTAs.
- Secondary accent color `#035ade` for links and highlights.
- 'jakarta' sans-serif typography for all content.
- Generous `24px` to `64px` spacing for clear content separation.
- Subtle `0.15s` CSS transitions on interactive elements.
- Rounded corners, typically `6px` or `8px`, on cards and buttons.
- Geometric, monochrome iconography and illustrations.

## 2. Color Palette & Roles
The OpenRouter color palette is built on a foundation of high-contrast neutrals, punctuated by a focused set of vibrant brand and semantic colors.

-   **Primary**
    -   **Primary** (`#7624f4`) — The core brand purple, used for primary calls-to-action, active states, and key interactive elements. Also referenced as `--violet-9` in the CSS variables.
    -   **Primary Hover** (`#641ce0`) — A slightly darker shade of purple, used for the hover state of primary interactive elements (inferred from screenshot).
-   **Accent Colors**
    -   **Accent Blue** (`#035ade`) — A bright, distinct blue used for links, secondary calls-to-action, and informational highlights. Also referenced as `--or-royal` and `--color-info` in CSS variables.
    -   **Orange** (`#ff6849`) — A warm orange used for specific UI elements or data visualizations. Referenced as `--or-coral` in CSS variables.
    -   **Amber** (`#ffab00`) — A bright yellow-orange, primarily used for specific UI elements, often in data visualization contexts. Referenced as `--amber-12` in CSS variables.
-   **Interactive**
    -   **Link Hover** (`#0352c9`) — A specific blue used for the hover state of text links, providing a clear visual feedback.
-   **Neutral Scale**
    -   **Background** (`#fcfcfe`) — The predominant background color for the entire application, providing a clean, bright canvas.
    -   **Text Primary** (`#03080a`) — The main color for headings, body text, and high-contrast UI elements.
    -   **Text Inverse** (`#fcfcfe`) — Used for text that appears on dark backgrounds, such as primary buttons.
    -   **Text Muted** (`#6b7280`) — A soft grey for secondary information, descriptive text, and inactive states (inferred from screenshot).
    -   **Surface Card** (`#ffffff`) — Pure white used for card backgrounds, input fields, and other elevated surface elements (inferred from screenshot).
    -   **Border Subtle** (`#e5e7eb`) — A very light grey used for subtle borders on cards, inputs, and dividers (inferred from screenshot).
    -   **Black Shadow** (`#000000`) — Pure black, used with varying opacities for shadows.
-   **Semantic Colors**
    -   **Success** (`#00bf6f`) — A vibrant green used for success messages, "New" badges, and positive indicators.
    -   **Error Text** (`#bf0024`) — A deep red used for error messages and negative text. Referenced as `--negative-text` in CSS variables.
    -   **Error Background** (`#ff2d5514`) — A very light, transparent red background for error message containers. Referenced as `--negative-bg` in CSS variables.
    -   **Error Border** (`#ff2d55`) — A solid red for error states on inputs or borders. Referenced as `--error-border` in CSS variables.
-   **Focus Ring**
    -   **Focus Ring Inner** (`#e5e7eb`) — The inner, lighter ring of the focus indicator (inferred from `var(--color-slate-1)`).
    -   **Focus Ring Outer** (`#03080a`) — The outer, darker ring of the focus indicator (inferred from `var(--color-slate-12)`).

## 3. Typography Rules
-   **Font Family**:
    -   Primary: `'jakarta', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol'`
    -   Monospace: `'GeistMono', monospace`
-   **Hierarchy**:
    -   **Display**: `'jakarta'` `56px` `600` · line-height `1.2` · tracking `none` · Used for prominent hero sections.
    -   **H1**: `'jakarta'` `36px` `600` · line-height `1.2` · tracking `none` · Main section titles.
    -   **Body**: `'jakarta'` `16px` `450` · line-height `1.5` · tracking `none` · Standard paragraph text and most UI labels.
    -   **Small**: `'jakarta'` `14px` `450` · line-height `1.5` · tracking `none` · Secondary text, descriptions, and smaller UI elements.
    -   **Caption**: `'jakarta'` `12px` `450` · line-height `1.5` · tracking `none` · Fine print, timestamps, and metadata.
    -   **Code/Mono**: `'GeistMono'` `14px` `400` · line-height `1.5` · tracking `none` · Used for code snippets, API keys, and technical references.
-   **Principles**:
    -   Maintain a clear visual hierarchy using distinct font sizes and weights, with `600` weight for all headings.
    -   Prioritize legibility and a modern feel through the `jakarta` sans-serif typeface.
    -   Utilize `GeistMono` exclusively for code-related content to differentiate it from prose.
    -   Ensure consistent line heights across text roles to enhance readability and visual rhythm.
    -   Avoid decorative or overly stylized fonts, maintaining a professional and functional aesthetic.

## 4. Component Stylings

### Buttons

OpenRouter buttons prioritize clarity and interaction feedback. All buttons feature a `150ms` transition for `background-color` and `color`, providing a smooth visual response.

#### Primary Button
The primary button uses the brand's purple for high visibility, with white text. On hover, it darkens slightly, and on active, it removes any shadow/transform. When disabled, it appears lighter and non-interactive.

```css
.button-primary {
  background-color: var(--color-primary, #7624f4);
  color: var(--color-text-inverse, #fcfcfe);
  font-family: var(--typography-body-family, 'jakarta');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--components-button-primary-font-weight, 450);
  padding: var(--components-button-primary-padding, 8px 16px);
  border: none;
  border-radius: var(--radius-md, 6px);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease),
              color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease);
}

.button-primary:hover {
  background-color: var(--color-primary-hover, #641ce0); /* inferred from screenshot */
}

.button-primary:active {
  transform: translateY(1px); /* inferred from screenshot */
  box-shadow: none; /* inferred from screenshot */
}

.button-primary:disabled {
  background-color: color-mix(in srgb, var(--color-primary, #7624f4) 50%, var(--color-background, #fcfcfe)); /* inferred from screenshot */
  color: var(--color-text-inverse, #fcfcfe);
  cursor: not-allowed;
  opacity: 0.7; /* inferred from screenshot */
}
```


<details>
<summary>Secondary Button</summary>

Secondary buttons are outlined, using the subtle border color and primary text color. On hover, the background subtly changes, and on active, it maintains a clean appearance.

```css
.button-secondary {
  background-color: var(--color-background, #fcfcfe);
  color: var(--color-text-primary, #03080a);
  font-family: var(--typography-body-family, 'jakarta');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--components-button-secondary-font-weight, 450);
  padding: var(--components-button-secondary-padding, 8px 16px);
  border: var(--components-button-secondary-border, 1px solid #e5e7eb);
  border-radius: var(--radius-md, 6px);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease),
              border-color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease),
              color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease);
}

.button-secondary:hover {
  background-color: color-mix(in srgb, var(--color-background, #fcfcfe) 95%, var(--color-border-subtle, #e5e7eb)); /* inferred from screenshot */
  border-color: var(--color-text-primary, #03080a); /* inferred from screenshot */
}

.button-secondary:active {
  transform: translateY(1px); /* inferred from screenshot */
}

.button-secondary:disabled {
  color: var(--color-text-muted, #6b7280);
  border-color: var(--color-border-subtle, #e5e7eb);
  background-color: var(--color-background, #fcfcfe);
  cursor: not-allowed;
  opacity: 0.7; /* inferred from screenshot */
}
```

</details>

<details>
<summary>Ghost Button (Text-only)</summary>

Ghost buttons are text-only, often used for navigation or less prominent actions. They change text color on hover. The "Search⌘K" button is a specific variant of this, with a white background and a dark border.

```css
.button-ghost {
  background-color: transparent;
  color: var(--color-text-primary, #03080a);
  font-family: var(--typography-body-family, 'jakarta');
  font-size: var(--typography-small-size, 14px);
  font-weight: var(--typography-small-weight, 450);
  padding: 0px 8px; /* Extracted from "Models" button */
  border: none;
  border-radius: var(--radius-md, 6px);
  cursor: pointer;
  transition: color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease);
}

.button-ghost:hover {
  color: var(--color-primary, #7624f4); /* inferred from screenshot */
}

.button-ghost:active {
  transform: translateY(1px); /* inferred from screenshot */
}

.button-ghost:disabled {
  color: var(--color-text-muted, #6b7280);
  cursor: not-allowed;
  opacity: 0.7; /* inferred from screenshot */
}

/* Specific Search button variant */
.button-search-input {
  background-color: var(--color-surface-card, #ffffff);
  color: var(--color-text-primary, #03080a);
  font-family: var(--typography-body-family, 'jakarta');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 450);
  padding: 0px 12px; /* Extracted from "Search⌘K" button */
  border: 1px solid var(--color-text-primary, #03080a); /* Extracted from "Search⌘K" button */
  border-radius: var(--radius-md, 6px);
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  gap: 8px; /* inferred from screenshot */
  height: 40px; /* inferred from screenshot */
  transition: border-color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease);
}

.button-search-input:hover {
  border-color: var(--color-primary, #7624f4); /* inferred from screenshot */
}
```

</details>
### Cards & Containers

Cards are the primary content containers, featuring a clean white background and subtle rounded corners. Interactive cards lift and cast a shadow on hover.

#### Standard Card
A clean, white rectangular container with slightly rounded corners and a subtle border. On hover, it lifts and casts a soft shadow, with a `500ms` transform duration.

```css
.card {
  background-color: var(--components-card-bg, #ffffff);
  border: 1px solid var(--color-border-subtle, #e5e7eb);
  border-radius: var(--components-card-radius, 8px);
  padding: var(--spacing-24, 24px); /* inferred from screenshot */
  box-shadow: var(--components-card-shadow, none);
  transition: box-shadow var(--motion-duration-slow, 500ms) var(--motion-easing-ease-out, ease-out),
              transform var(--motion-duration-slow, 500ms) var(--motion-easing-ease-out, ease-out);
}

.card:hover {
  transform: translateY(-2px) scale(1.01); /* Extracted from .spawn-pick-card:hover */
  box-shadow: var(--elevation-card-hover, 0 8px 20px -8px rgba(0,0,0,0.12)); /* Extracted from .spawn-pick-card:hover */
}

/* Specific Fusion Card variant */
.card-fusion:hover {
  box-shadow: var(--elevation-fusion-card-hover, 0 8px 30px rgba(0,0,0,0.12), 0 0 1px rgba(0,0,0,0.1)); /* Extracted from .spawn-fusion-card:hover */
}
```

### Inputs & Forms

Input fields are clear and functional, with a focus ring for accessibility.

#### Text Input
Standard text input field with a light border. On focus, a distinct focus ring appears, and when disabled, it shows a muted appearance.

```css
.input-text {
  background-color: var(--components-input-bg, #fcfcfe);
  color: var(--components-input-text, #03080a);
  font-family: var(--typography-body-family, 'jakarta');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 450);
  padding: var(--components-input-padding, 8px 12px);
  border: var(--components-input-border, 1px solid #e5e7eb);
  border-radius: var(--radius-md, 6px);
  width: 100%;
  transition: border-color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease),
              box-shadow var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease);
}

.input-text:focus {
  outline: none;
  border-color: var(--color-primary, #7624f4); /* inferred from screenshot */
  box-shadow: var(--elevation-input-focus-ring, 0 0 0 2px #e5e7eb, 0 0 0 4px #03080a); /* Extracted from .spawn-pick-card:focus-visible */
}

.input-text:disabled {
  background-color: color-mix(in srgb, var(--color-background, #fcfcfe) 95%, var(--color-border-subtle, #e5e7eb)); /* inferred from screenshot */
  color: var(--color-text-muted, #6b7280);
  border-color: var(--color-border-subtle, #e5e7eb);
  cursor: not-allowed;
}
```


<details>
<summary>Form Label</summary>

Labels for form fields, typically using the primary text color and a slightly smaller font size.

```css
.form-label {
  color: var(--color-text-primary, #03080a);
  font-family: var(--typography-small-family, 'jakarta');
  font-size: var(--typography-small-size, 14px);
  font-weight: var(--typography-small-weight, 450);
  margin-bottom: var(--spacing-8, 8px); /* inferred from screenshot */
  display: block;
}
```

</details>

<details>
<summary>Checkbox/Radio</summary>

Custom-styled checkboxes and radio buttons with distinct checked states.

```css
.form-checkbox,
.form-radio {
  appearance: none;
  width: 18px; /* inferred from screenshot */
  height: 18px; /* inferred from screenshot */
  border: 1px solid var(--color-border-subtle, #e5e7eb);
  border-radius: var(--radius-sm, 4px); /* Checkbox */
  transition: background-color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease);
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.form-radio {
  border-radius: var(--radius-full, 9999px); /* Radio button is circular */
}

.form-checkbox:checked {
  background-color: var(--color-primary, #7624f4); /* Extracted from :checked pseudoState */
  border-color: var(--color-primary, #7624f4);
}

.form-checkbox:checked::before {
  content: '';
  display: block;
  width: 10px; /* inferred from screenshot */
  height: 10px; /* inferred from screenshot */
  background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="%23fcfcfe" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"></polyline></svg>'); /* inferred from screenshot */
  background-size: contain;
  background-repeat: no-repeat;
  transform: scale(1); /* Extracted from :checked::before pseudoState */
  transition: transform var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease);
}

.form-radio:checked {
  border-color: var(--color-primary, #7624f4);
  background-image: radial-gradient(circle closest-side, var(--color-primary, #7624f4) 0 4px, transparent 4.5px); /* Extracted from :checked pseudoState */
}

.form-checkbox:focus,
.form-radio:focus {
  outline: none;
  box-shadow: var(--elevation-input-focus-ring, 0 0 0 2px #e5e7eb, 0 0 0 4px #03080a);
}
```

</details>
### Navigation

#### Top Navigation Bar
The main navigation bar provides consistent branding and access to key sections.

```css
.nav-bar {
  background-color: var(--color-background, #fcfcfe);
  border-bottom: 1px solid var(--color-border-subtle, #e5e7eb); /* inferred from screenshot */
  padding: var(--spacing-16, 16px) var(--spacing-32, 32px); /* inferred from screenshot */
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 64px; /* inferred from screenshot */
  z-index: var(--elevation-z-nav, 10);
}
```


<details>
<summary>Navigation Link</summary>

Links within the navigation bar, typically muted and becoming more prominent on hover or when active.

```css
.nav-link {
  color: var(--color-text-muted, #6b7280);
  font-family: var(--typography-small-family, 'jakarta');
  font-size: var(--typography-small-size, 14px);
  font-weight: var(--typography-small-weight, 450);
  text-decoration: none;
  padding: var(--spacing-8, 8px) var(--spacing-12, 12px); /* inferred from screenshot */
  border-radius: var(--radius-sm, 4px); /* inferred from screenshot */
  transition: color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease),
              background-color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease);
}

.nav-link:hover {
  color: var(--color-text-primary, #03080a); /* inferred from screenshot */
  background-color: color-mix(in srgb, var(--color-background, #fcfcfe) 95%, var(--color-border-subtle, #e5e7eb)); /* inferred from screenshot */
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--color-primary, #7624f4); /* inferred from screenshot */
  font-weight: var(--typography-body-weight, 450); /* inferred from screenshot */
}
```

</details>

<details>
<summary>Dropdown Menu</summary>

A typical dropdown menu for navigation or actions, appearing as an elevated card.

```css
.dropdown-menu {
  background-color: var(--color-surface-card, #ffffff);
  border: 1px solid var(--color-border-subtle, #e5e7eb); /* inferred from screenshot */
  border-radius: var(--radius-md, 6px);
  box-shadow: 0 4px 12px rgba(0,0,0,0.08); /* inferred from screenshot */
  padding: var(--spacing-8, 8px);
  position: absolute;
  z-index: var(--elevation-z-popover, 49);
  min-width: 160px; /* inferred from screenshot */
  transition: opacity var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease),
              transform var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease);
}

.dropdown-menu-item {
  color: var(--color-text-primary, #03080a);
  font-family: var(--typography-small-family, 'jakarta');
  font-size: var(--typography-small-size, 14px);
  font-weight: var(--typography-small-weight, 450);
  padding: var(--spacing-8, 8px) var(--spacing-12, 12px);
  border-radius: var(--radius-sm, 4px);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease),
              color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease);
}

.dropdown-menu-item:hover {
  background-color: color-mix(in srgb, var(--color-background, #fcfcfe) 95%, var(--color-border-subtle, #e5e7eb)); /* inferred from screenshot */
  color: var(--color-primary, #7624f4); /* inferred from screenshot */
}
```

</details>
### Links

Links are clearly identifiable and provide feedback on interaction.

#### Standard Link
Standard text links use the accent blue color and underline on hover.

```css
.link-standard {
  color: var(--color-accent-blue, #035ade);
  font-family: var(--typography-body-family, 'jakarta');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 450);
  text-decoration: none;
  transition: color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease),
              text-decoration-color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease);
}

.link-standard:hover {
  color: var(--color-link-hover, #0352c9); /* Extracted from contrastPairs */
  text-decoration: underline;
  text-decoration-color: currentcolor;
}

.link-standard:visited {
  color: var(--color-accent-blue, #035ade); /* inferred from screenshot */
}
```


<details>
<summary>Secondary Link</summary>

Used for less prominent links, such as in the footer, often starting muted and becoming more visible on hover.

```css
.link-secondary {
  color: var(--color-text-muted, #6b7280); /* Extracted from .cl-footerPagesLink */
  font-family: var(--typography-small-family, 'jakarta');
  font-size: var(--typography-small-size, 14px);
  font-weight: var(--typography-small-weight, 450);
  text-decoration: none;
  transition: color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease),
              text-decoration-color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, ease); /* Extracted from .cl-footerPagesLink */
}

.link-secondary:hover {
  color: var(--color-text-primary, #03080a); /* Extracted from .cl-footerPagesLink:hover */
  text-decoration: underline;
  text-decoration-color: currentcolor; /* Extracted from .cl-footerPagesLink:hover */
}

.link-secondary:visited {
  color: var(--color-text-muted, #6b7280); /* inferred from screenshot */
}
```

</details>
### Badges

#### Status Badge - New
A small badge indicating new features or content, using a vibrant green background and inverse text.

```css
.badge-new {
  background-color: var(--color-success, #00bf6f);
  color: var(--color-text-inverse, #fcfcfe);
  font-family: var(--typography-caption-family, 'jakarta');
  font-size: var(--typography-caption-size, 12px);
  font-weight: var(--typography-caption-weight, 450);
  padding: 2px 6px; /* inferred from screenshot */
  border-radius: var(--radius-sm, 4px);
  text-transform: uppercase;
  letter-spacing: 0.05em; /* inferred from screenshot */
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
```

## 5. Layout Principles

-   **Spacing System**: OpenRouter employs a `4px` base unit for its spacing system, creating a consistent and harmonious layout.
    -   Base `4px` → `[4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96]`
    -   **4px**: Smallest gaps, icon-to-text spacing.
    -   **8px**: Inline element spacing, padding within small components, vertical rhythm for captions.
    -   **12px**: Padding for buttons, spacing between form elements.
    -   **16px**: Standard paragraph spacing, padding for inputs, horizontal navigation item spacing.
    -   **20px**: (not explicitly observed in common usage, but available)
    -   **24px**: Section padding, spacing between major UI blocks like cards, vertical rhythm for body text.
    -   **32px**: Larger section padding, spacing between distinct content areas.
    -   **40px**: (not explicitly observed in common usage, but available)
    -   **48px**: Significant vertical separation between major page sections.
    -   **64px**: Large hero section padding, generous whitespace for visual breathing room.
    -   **80px**: (not explicitly observed in common usage, but available)
    -   **96px**: (not explicitly observed in common usage, but available)
-   **Grid & Container** _Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
    -   **Max Width**: `1280px` (inferred from screenshot)
    -   **Columns**: `12` (inferred from screenshot)
    -   **Gutter**: `24px` (inferred from screenshot)
    -   **Section Padding**: `0 64px` on desktop (inferred from screenshot)
-   **Whitespace Philosophy**: OpenRouter leverages generous whitespace to create a sense of openness, clarity, and focus. Elements are rarely crowded, with ample padding and margins separating content blocks and interactive components. This approach enhances readability, reduces cognitive load, and highlights key information and calls-to-action. The overall impression is one of precision and unhurried professionalism.
-   **Border Radius Scale**:
    -   **sm**: `4px` — Subtle rounding for small elements like badges or inner components.
    -   **md**: `6px` — Standard rounding for buttons and input fields.
    -   **lg**: `8px` — Default rounding for cards and larger containers.
    -   **full**: `9999px` — Used for fully rounded elements like avatars or radio buttons.

## 6. Depth & Elevation
OpenRouter uses a subtle elevation system, primarily for interactive feedback and clear hierarchy, with a defined z-index stack for overlays.

-   **Flat (z-0)**: `none` — Default state for most background elements and static content.
-   **Interactive Border (z-1)**: `rgba(0,0,0,0.05) 0px 0px 0px 1px` (inferred from oklab shadow) — Used for subtle borders on inputs or containers.
-   **Nav (z-10)**: `none` — Primary navigation bar.
-   **Tooltip (z-20)**: `0 4px 12px rgba(0,0,0,0.08)` (inferred) — Used for tooltips and minor informational popovers.
-   **Popover (z-49)**: `0 8px 20px -8px rgba(0,0,0,0.12)` — Used for dropdown menus and more significant popovers.
-   **Modal (z-100)**: `0 16px 40px rgba(0,0,0,0.15)` (inferred) — Full-screen modals or critical dialogs.
-   **Notification (z-110)**: `0 8px 24px rgba(0,0,0,0.2)` (inferred) — Temporary notifications or toasts.

Shadow Philosophy: Shadows are used sparingly and subtly, primarily to indicate interactivity or hierarchy rather than creating strong depth. The `card-hover` shadow is the most prominent, signaling an interactive element. Focus rings provide accessibility feedback without relying on heavy shadows. Z-index values are clearly defined for managing stacking context for overlays and interactive components.

## 7. Do's and Don'ts

### Do's
-   **Do** use `#03080a` for all primary text on `#fcfcfe` backgrounds; this pair achieves a 19.65:1 contrast ratio, passing AAA.
-   **Do** apply the `8px` border-radius to all `Card` components for visual consistency.
-   **Do** ensure `Primary Buttons` use `#7624f4` background with `#fcfcfe` text; this pair achieves a 6.16:1 contrast ratio, passing AA.
-   **Do** maintain at least `24px` of vertical spacing between `Card` components to ensure adequate visual separation.
-   **Do** use the `jakarta` font family with `600` weight for all `H1` and `Display` headings.
-   **Do** use `GeistMono` at `14px` for all code snippets and API keys.
-   **Do** apply the `0 0 0 2px #e5e7eb, 0 0 0 4px #03080a` focus ring to all `Input` fields for accessibility.
-   **Do** use `150ms ease` transitions for all interactive element state changes, like `Button` hover effects.
-   **Do** use `#035ade` for `Standard Links` on `#fcfcfe` backgrounds.
-   **Do** use `4px` or `8px` spacing for inline elements and `16px` or `24px` for block-level elements.

### Don'ts
-   **Don't** use `#03080a` text on `#035ade` backgrounds for normal text; this pair has a 3.38:1 contrast ratio, failing AA.
-   **Don't** introduce custom spacing values; adhere strictly to the `4px` based spacing scale `[4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96]`.
-   **Don't** use rounded corners larger than `8px` on `Card` components, or smaller than `6px` on `Button` components.
-   **Don't** apply `font-weight: 600` to `Body` or `Small` text roles; reserve it for `Display` and `H1` hierarchy.
-   **Don't** use `text-decoration: underline` on `Standard Links` in their default state; apply it only on `:hover`.
-   **Don't** use `Primary Buttons` for secondary actions; reserve `#7624f4` for high-priority calls to action.
-   **Don't** deviate from the `0 8px 20px -8px rgba(0,0,0,0.12)` shadow for `Card` hover states.
-   **Don't** use the `badge-new` component for anything other than new feature indicators.
-   **Don't** use `#6b7280` for critical information; it is reserved for `Text Muted` roles.
-   **Don't** use `background-color: transparent` for `Primary Buttons`.

## 8. Responsive Behavior
_Note: breakpoints below are from the source CSS. Adjust to the brand's actual media queries when implementing._

-   **Breakpoints**:
    -   **Mobile Small** (~375px): Content stacks vertically, typography scale adjusts down.
    -   **Mobile Large** (~640px): `min-width: 640px` · Navigation may transition to a hamburger menu.
    -   **Tablet** (~768px): `not all and (min-width: 768px)` · Cards may arrange in 2-column grids.
    -   **Desktop** (~1024px): `min-width: 1024px` (inferred) · Standard desktop layout, multi-column content.
    -   **Desktop Large** (~1440px): `min-width: 1440px` (inferred) · Wider containers, increased padding for large screens.
-   **Touch Targets**:
    -   Ensure all interactive elements, especially `Buttons` and `Links`, have a minimum touch target size of `44px` by `44px` (inferred from best practices).
    -   Maintain a minimum of `8px` spacing between adjacent touch targets to prevent accidental taps (inferred from best practices).
-   **Collapsing Strategy**:
    -   **Navigation**: Top navigation links collapse into a hamburger menu on screens below `640px`. The "Sign Up" button remains visible (inferred from screenshot).
    -   **Cards**: Multi-column card layouts (e.g., Featured Models) collapse to a single column on screens below `768px`.
    -   **Typography**: `Display` and `H1` font sizes scale down on mobile breakpoints to fit smaller screens and maintain readability.
    -   **Padding**: Horizontal section padding reduces from `64px` on desktop to `24px` or `16px` on mobile for better content utilization.
    -   **Forms**: Complex form layouts with multiple columns reflow to a single column on mobile.
    -   **Spacing**: Larger spacing values (e.g., `48px`, `64px`) may be reduced to `24px` or `32px` on smaller viewports.

## 9. Agent Prompt Guide

-   **Quick Color Reference**
    -   `background: #fcfcfe`
    -   `text-primary: #03080a`
    -   `primary: #7624f4`
    -   `primary-hover: #641ce0`
    -   `accent-blue: #035ade`
    -   `link-hover: #0352c9`
    -   `text-inverse: #fcfcfe`
    -   `text-muted: #6b7280`
    -   `surface-card: #ffffff`
    -   `border-subtle: #e5e7eb`
    -   `success: #00bf6f`
    -   `error-text: #bf0024`
    -   `error-bg: #ff2d5514`
    -   `error-border: #ff2d55`
    -   `black-shadow: #000000`
    -   `orange: #ff6849`
    -   `amber: #ffab00`
    -   `focus-ring-inner: #e5e7eb`
    -   `focus-ring-outer: #03080a`
-   **Iteration Guide**:
    1.  Always use `primary` (`#7624f4`) for the main call-to-action `Button` background.
    2.  Ensure all `Button` components have a `6px` `border-radius`.
    3.  Apply `jakarta` font family for all text, with `GeistMono` reserved for `Code` blocks.
    4.  Utilize the `4px` spacing base with values from the `spacing.scale` for all layout and component spacing.
    5.  `Card` components should have an `8px` `border-radius` and lift with `card-hover` shadow on interaction.
    6.  All `Input` fields must include the `input-focus-ring` shadow on `:focus` for accessibility.
    7.  `Navigation Links` should transition `color` on `:hover` to `text-primary` (`#03080a`) and be `primary` (`#7624f4`) when `active`.
    8.  Confirm `text-primary` (`#03080a`) on `background` (`#fcfcfe`) passes AAA contrast (19.65:1).
    9.  Implement `150ms ease` transitions for all micro-interactions and state changes.
    10. Ensure `Standard Links` use `accent-blue` (`#035ade`) and underline on `:hover` with `link-hover` (`#0352c9`) color.
    11. On mobile breakpoints (`<640px`), collapse the main navigation into a hamburger menu.
    12. Use `Display` `56px/600` for hero titles and `H1` `36px/600` for main section titles.