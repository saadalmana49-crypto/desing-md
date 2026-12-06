---
name: Scrunch
url: https://scrunch.com
colors:
  primary: '#2f4fff'
  primary-hover: '#2a4aea'
  background: '#ffffff'
  surface: '#f7f3eb'
  surface-alt: '#f1e8c7'
  dark-surface: '#242220'
  dark-surface-alt: '#1d1107'
  text-primary: '#000000'
  text-secondary: '#1c1c1c'
  text-muted: '#c0b9a4'
  text-inverse: '#f1e8c7'
  text-inverse-primary: '#ffffff'
  border-light: '#e5e5e5'
  link: '#2b4beb'
  link-hover: '#2a4aea'
  success: '#597a00'
typography:
  display:
    family: 'Newsreader Variable'
    size: 80px
    weight: 700
    line-height: 1.2
  heading:
    family: 'Inter'
    size: 38px
    weight: 700
    line-height: 1.2
  body:
    family: 'Inter'
    size: 16px
    weight: 400
    line-height: 1.5
  caption:
    family: 'Inter'
    size: 14px
    weight: 400
    line-height: 1.5
  mono:
    family: 'IBM Plex Mono'
    size: 13px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [0, 4, 8, 12, 16, 20, 24, 32, 40, 48]
radius:
  sm: 10px
  md: 20px
  lg: 38px
  xl: 45px
  full: 9999px
elevation:
  card: 'rgba(0, 0, 0, 0.1) 0px 1px 3px 0px, rgba(0, 0, 0, 0.1) 0px 1px 2px -1px'
  card-hover: 'rgba(29, 17, 7, 0.1) 0px 12px 32px'
  inset-subtle: 'rgba(255, 255, 255, 0.5) 2px 2px 1px 0px inset, rgba(255, 255, 255, 0.5) -1px -1px 1px 1px inset'
  tooltip: 'rgba(0, 0, 0, 0.1) 0px 10px 15px -3px, rgba(0, 0, 0, 0.1) 0px 10px 15px -3px inset'
  modal: 'rgba(0, 0, 0, 0.05) 0px 10px 15px -3px, rgba(0, 0, 0, 0.1) 0px 10px 15px -3px inset'
motion:
  duration-fast: '100ms'
  duration-base: '200ms'
  duration-medium: '400ms'
  duration-slow: '700ms'
  easing-linear: 'linear'
  easing-ease-out: 'ease-out'
  easing-standard: 'cubic-bezier(0.4, 0, 1, 1)'
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.text-inverse-primary}'
    radius: '{radius.full}'
    padding: '12px 32px'
  button-secondary:
    bg: '{colors.background}'
    text: '{colors.text-primary}'
    border: '1px solid {colors.border-light}'
    radius: '{radius.full}'
    padding: '8px 16px'
  card:
    bg: '{colors.background}'
    text: '{colors.text-primary}'
    radius: '{radius.lg}'
    shadow: '{elevation.card}'
---

# Design System Inspired by Scrunch

## 1. Visual Theme & Atmosphere

Scrunch employs a sophisticated and AI-focused aesthetic, blending classic serif typography for impactful display headlines with a modern sans-serif for body content. The palette centers on warm, inviting neutrals like `#f7f3eb` and `#f1e8c7`, contrasted with deep, rich browns such as `#242220` and `#1d1107` for darker sections. A vibrant primary blue, `#2f4fff`, is strategically used for calls-to-action, providing a clear focal point against the muted backgrounds. The design is characterized by generous whitespace, subtle geometric grid overlays, and dynamic video backgrounds, creating an atmosphere of innovation and clarity.

Interactive elements feature subtle micro-animations, such as cards lifting with a `translateY(-3px)` transform and an enhanced shadow on hover, indicating a polished user experience. The use of distinct font families—`Newsreader Variable` for hero text and `Inter` for general content—establishes a clear typographic hierarchy. Overall, the visual theme communicates authority and forward-thinking, emphasizing the brand's expertise in AI customer experience.

Key Characteristics:
- Warm neutral backgrounds: `#f7f3eb` and `#f1e8c7` for content sections.
- Serif display font: `Newsreader Variable` for prominent headlines.
- Vibrant primary blue: `#2f4fff` for key interactive elements.
- Subtle card hover effects: `translateY(-3px)` and enhanced shadow.
- Geometric grid overlay: on light background sections.
- Prominent video backgrounds: adding dynamic visual interest.
- Framer-motion driven page transitions and subtle CSS keyframe animations.

## 2. Color Palette & Roles

-   **Primary**
    -   `primary: #2f4fff` — The dominant brand blue, used for primary calls-to-action, interactive elements, and key highlights.
    -   `primary-hover: #2a4aea` — A slightly darker shade of blue, indicating hover and active states for primary interactive elements.
-   **Accent Colors**
    -   `surface: #f7f3eb` — A soft, light warm beige, serving as a background for many content sections and cards.
    -   `surface-alt: #f1e8c7` — A slightly deeper warm beige, used for specific accent backgrounds or card elements.
    -   `dark-surface: #242220` — A deep, rich brown, utilized for prominent dark sections and content blocks.
    -   `dark-surface-alt: #1d1107` — An even darker brown, used for text or subtle accents on light backgrounds, and as a background in some dark sections.
    -   `success: #597a00` — A vibrant green, used for success messages or positive indicators.
-   **Interactive**
    -   `link: #2b4beb` — The standard color for text links, providing clear visual distinction.
    -   `link-hover: #2a4aea` — A darker blue for text links on hover, matching the primary hover state.
-   **Neutral Scale**
    -   `background: #ffffff` — Pure white, serving as the main canvas for the page and default card backgrounds.
    -   `text-primary: #000000` — Pure black, used for primary body text and headings on light backgrounds.
    -   `text-secondary: #1c1c1c` — A slightly softer black, used for secondary text or less prominent headings.
    -   `text-muted: #c0b9a4` — A light, muted beige, used for subtle descriptive text or secondary information on light backgrounds.
    -   `text-inverse: #f1e8c7` — A light warm beige, used for text and headings on dark backgrounds.
    -   `text-inverse-primary: #ffffff` — Pure white, used for primary text and headings on dark backgrounds.
-   **Surface & Borders**
    -   `border-light: #e5e5e5` — A subtle light grey, used for borders on buttons, inputs, and card separators.

## 3. Typography Rules

-   **Font Family**:
    -   Primary: `'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen-Sans, Ubuntu, Cantarell, "Helvetica Neue", sans-serif`
    -   Display: `'Newsreader Variable', serif`
    -   Monospace: `'IBM Plex Mono', monospace`
-   **Hierarchy**:
    -   **Display/H1**: `Newsreader Variable` `80px` `700` · line-height `1.2` · tracking `none` · Used for prominent hero headlines.
    -   **H1**: `Inter` `38px` `700` · line-height `1.2` · tracking `none` · Main section titles.
    -   **H2**: `Inter` `24px` `700` · line-height `1.2` · tracking `none` · Secondary section titles and feature headings.
    -   **H3**: `Inter` `22px` `400` · line-height `1.5` · tracking `none` · Sub-headings and descriptive titles.
    -   **Body**: `Inter` `16px` `400` · line-height `1.5` · tracking `none` · Standard paragraph text for readability.
    -   **Caption**: `Inter` `14px` `400` · line-height `1.5` · tracking `none` · Small descriptive text, labels, and metadata.
    -   **Code/Mono**: `IBM Plex Mono` `13px` `400` · line-height `1.5` · tracking `none` · For code snippets, technical data, or unique labels.
-   **Principles**:
    -   The brand leverages a strong contrast between the classic, elegant serif `Newsreader Variable` for high-impact display text and the modern, highly readable sans-serif `Inter` for all functional and body copy.
    -   Typography prioritizes readability with a consistent line-height of `1.5` for body and smaller text sizes, ensuring comfortable scanning.
    -   Weight `700` is reserved for primary headings (`Newsreader Variable` `80px`, `Inter` `38px`, `24px`) to establish a clear visual hierarchy, while `400` and `500` weights are used for body and interactive elements respectively.
    -   `IBM Plex Mono` is specifically employed to denote technical information or code-like content, setting it apart from the main text flow.

## 4. Component Stylings

### Buttons

Buttons are pill-shaped with a consistent `500` font weight, providing a friendly yet professional feel. They animate subtly on hover and active states.

#### Primary Button
The primary button uses the brand's vibrant blue, signaling the main call to action.
```css
.button-primary {
  background-color: var(--color-primary, #2f4fff);
  color: var(--color-text-inverse-primary, #ffffff);
  font-family: var(--typography-body-family, 'Inter', sans-serif);
  font-size: 16px;
  font-weight: 500;
  padding: 12px 32px;
  border: none;
  border-radius: var(--radius-full, 9999px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-ease-out, ease-out),
              transform var(--motion-duration-fast, 100ms) var(--motion-easing-ease-out, ease-out);
}

.button-primary:hover {
  background-color: var(--color-primary-hover, #2a4aea);
  transform: translateY(-1px); /* inferred from screenshot */
}

.button-primary:active {
  background-color: var(--color-primary-hover, #2a4aea);
  transform: scale(0.98); /* inferred from screenshot */
}

.button-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  background-color: var(--color-primary, #2f4fff); /* inferred from screenshot */
}
```

#### Secondary Button
Secondary buttons are white with a light border, used for less prominent actions or navigation.
```css
.button-secondary {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #000000);
  font-family: var(--typography-body-family, 'Inter', sans-serif);
  font-size: 14px;
  font-weight: 500;
  padding: 8px 16px;
  border: 1px solid var(--color-border-light, #e5e5e5);
  border-radius: var(--radius-full, 9999px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-ease-out, ease-out),
              border-color var(--motion-duration-base, 200ms) var(--motion-easing-ease-out, ease-out),
              transform var(--motion-duration-fast, 100ms) var(--motion-easing-ease-out, ease-out);
}

.button-secondary:hover {
  background-color: var(--color-surface, #f7f3eb); /* inferred from screenshot */
  border-color: var(--color-surface, #f7f3eb); /* inferred from screenshot */
  transform: translateY(-1px); /* inferred from screenshot */
}

.button-secondary:active {
  background-color: var(--color-surface, #f7f3eb); /* inferred from screenshot */
  border-color: var(--color-surface, #f7f3eb); /* inferred from screenshot */
  transform: scale(0.98); /* inferred from screenshot */
}

.button-secondary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  background-color: var(--color-background, #ffffff); /* inferred from screenshot */
  border-color: var(--color-border-light, #e5e5e5); /* inferred from screenshot */
}
```

#### Ghost Button
Ghost buttons are similar to secondary but without a solid background, often used for navigation or less emphasized actions.
```css
.button-ghost {
  background-color: transparent;
  color: var(--color-text-primary, #000000);
  font-family: var(--typography-body-family, 'Inter', sans-serif);
  font-size: 14px;
  font-weight: 500;
  padding: 8px 16px;
  border: 1px solid var(--color-border-light, #e5e5e5);
  border-radius: var(--radius-full, 9999px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-ease-out, ease-out),
              border-color var(--motion-duration-base, 200ms) var(--motion-easing-ease-out, ease-out),
              transform var(--motion-duration-fast, 100ms) var(--motion-easing-ease-out, ease-out);
}

.button-ghost:hover {
  background-color: var(--color-surface, #f7f3eb); /* inferred from screenshot */
  border-color: var(--color-surface, #f7f3eb); /* inferred from screenshot */
  transform: translateY(-1px); /* inferred from screenshot */
}

.button-ghost:active {
  background-color: var(--color-surface, #f7f3eb); /* inferred from screenshot */
  border-color: var(--color-surface, #f7f3eb); /* inferred from screenshot */
  transform: scale(0.98); /* inferred from screenshot */
}

.button-ghost:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  background-color: transparent; /* inferred from screenshot */
  border-color: var(--color-border-light, #e5e5e5); /* inferred from screenshot */
}
```

### Cards & Containers

Cards are used to group content and feature subtle shadows and rounded corners. They lift slightly on hover.

#### Standard Card
A versatile white card with a soft shadow and `38px` border-radius, used for feature blocks and content groupings.
```css
.card-standard {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #000000);
  padding: var(--spacing-24, 24px);
  border-radius: var(--radius-lg, 38px);
  box-shadow: var(--elevation-card, rgba(0, 0, 0, 0.1) 0px 1px 3px 0px, rgba(0, 0, 0, 0.1) 0px 1px 2px -1px);
  transition: transform var(--motion-duration-base, 200ms) var(--motion-easing-ease-out, ease-out),
              box-shadow var(--motion-duration-base, 200ms) var(--motion-easing-ease-out, ease-out);
}

.card-standard:hover {
  transform: translateY(-3px);
  box-shadow: var(--elevation-card-hover, rgba(29, 17, 7, 0.1) 0px 12px 32px);
}
```

#### Dark Card
A card variant with a deep brown background and light text, used for sections requiring higher contrast or a distinct visual break.
```css
.card-dark {
  background-color: var(--color-dark-surface, #242220);
  color: var(--color-text-inverse, #f1e8c7);
  padding: var(--spacing-24, 24px);
  border-radius: var(--radius-lg, 38px);
  box-shadow: var(--elevation-card, rgba(0, 0, 0, 0.1) 0px 1px 3px 0px, rgba(0, 0, 0, 0.1) 0px 1px 2px -1px);
  transition: transform var(--motion-duration-base, 200ms) var(--motion-easing-ease-out, ease-out),
              box-shadow var(--motion-duration-base, 200ms) var(--motion-easing-ease-out, ease-out);
}

.card-dark:hover {
  transform: translateY(-3px);
  box-shadow: var(--elevation-card-hover, rgba(29, 17, 7, 0.1) 0px 12px 32px);
}
```

### Inputs & Forms

Form elements are clean and functional, with clear focus states.

#### Text Input
Standard text input field with a light border and generous padding, transitioning to a primary blue border on focus.
```css
.input-text {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #000000);
  font-family: var(--typography-body-family, 'Inter', sans-serif);
  font-size: 16px;
  font-weight: 400;
  padding: 12px 24px;
  border: 1px solid var(--color-border-light, #e5e5e5);
  border-radius: var(--radius-full, 9999px);
  transition: border-color var(--motion-duration-base, 200ms) var(--motion-easing-ease-out, ease-out),
              box-shadow var(--motion-duration-base, 200ms) var(--motion-easing-ease-out, ease-out);
}

.input-text:focus {
  border-color: var(--color-primary, #2f4fff);
  outline: 2px solid var(--color-primary, #2f4fff); /* inferred from screenshot */
  outline-offset: 2px; /* inferred from screenshot */
}

.input-text:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  background-color: var(--color-surface, #f7f3eb); /* inferred from screenshot */
}
```

#### Form Label
Labels for form fields, using a slightly softer black for clear association.
```css
.form-label {
  color: var(--color-text-secondary, #1c1c1c);
  font-family: var(--typography-body-family, 'Inter', sans-serif);
  font-size: 14px;
  font-weight: 500;
  margin-bottom: var(--spacing-8, 8px);
}
```

#### Checkbox/Radio
Checkbox and radio inputs follow the OSANO cookie consent styling, featuring a distinct checkmark animation.
```css
.checkbox-radio {
  /* Base styles for the visual switch/checkbox */
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 20px; /* inferred from screenshot */
  height: 20px; /* inferred from screenshot */
  border: 1px solid var(--color-border-light, #e5e5e5); /* inferred from screenshot */
  border-radius: var(--radius-sm, 10px); /* inferred from screenshot */
  background-color: var(--color-background, #ffffff); /* inferred from screenshot */
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-ease-out, ease-out),
              border-color var(--motion-duration-base, 200ms) var(--motion-easing-ease-out, ease-out);
}

.checkbox-radio:hover {
  border-color: var(--color-primary, #2f4fff); /* inferred from screenshot */
}

.checkbox-radio:focus-visible {
  outline: 2px solid var(--osano-focus-outline-color, #2463f0);
  outline-offset: var(--osano-focus-outline-offset, 2px);
}

.checkbox-radio input[type="checkbox"]:checked + .checkbox-radio {
  background-color: var(--osano-toggle-on-thumb-color, #3a3e31); /* inferred from osano-cm-toggle */
  border-color: var(--osano-toggle-on-thumb-color, #3a3e31); /* inferred from osano-cm-toggle */
}

.checkbox-radio input[type="checkbox"]:checked + .checkbox-radio::after {
  content: '';
  display: block;
  width: 8px; /* inferred from screenshot */
  height: 14px; /* inferred from screenshot */
  border-right: 2px solid var(--color-text-inverse-primary, #ffffff); /* inferred from screenshot */
  border-bottom: 2px solid var(--color-text-inverse-primary, #ffffff); /* inferred from screenshot */
  transform: translateY(-50%) rotate(45deg); /* inferred from osano-cm-toggle */
  transition: transform var(--motion-duration-base, 200ms) var(--motion-easing-ease-out, ease-out);
}

.checkbox-radio input[type="radio"] {
  border-radius: var(--radius-full, 9999px); /* inferred from screenshot */
}

.checkbox-radio input[type="radio"]:checked + .checkbox-radio::after {
  content: '';
  display: block;
  width: 8px; /* inferred from screenshot */
  height: 8px; /* inferred from screenshot */
  border-radius: var(--radius-full, 9999px); /* inferred from screenshot */
  background-color: var(--color-text-inverse-primary, #ffffff); /* inferred from screenshot */
}

.checkbox-radio input[type="checkbox"]:disabled,
.checkbox-radio input[type="radio"]:disabled {
  cursor: default;
  opacity: 0.3; /* inferred from pseudoStates.disabled */
}
```

### Navigation

Navigation elements are clear and concise, with subtle hover effects.

#### Top Navigation Bar
The main navigation bar, featuring the logo, primary links, and action buttons.
```css
.nav-bar {
  background-color: var(--color-background, #ffffff);
  padding: var(--spacing-16, 16px) var(--spacing-40, 40px);
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid var(--color-border-light, #e5e5e5); /* inferred from screenshot */
}
```

#### Navigation Link
Individual links within the navigation, showing a subtle underline effect on hover.
```css
.nav-link {
  color: var(--color-text-primary, #000000);
  font-family: var(--typography-body-family, 'Inter', sans-serif);
  font-size: 14px;
  font-weight: 500;
  text-decoration: none;
  position: relative;
  transition: color var(--motion-duration-base, 200ms) var(--motion-easing-ease-out, ease-out);
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: -0.5px; /* inferred from componentFamilies.topClassStrings */
  left: 0;
  display: block;
  height: 1px;
  width: 100%;
  background-color: currentColor;
  transform-origin: left;
  transform: scaleX(0);
  transition: transform var(--motion-duration-base, 300ms) var(--motion-easing-ease-out, ease-out); /* from componentFamilies.topClassStrings */
}

.nav-link:hover {
  color: var(--color-primary-hover, #2a4aea); /* inferred from screenshot */
}

.nav-link:hover::after {
  transform: scaleX(1);
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--color-primary, #2f4fff);
  font-weight: 700; /* inferred from screenshot */
}

.nav-link.active::after,
.nav-link[aria-current="page"]::after {
  transform: scaleX(1);
  background-color: var(--color-primary, #2f4fff);
}
```

#### Dropdown Menu
Dropdown menus for navigation items, appearing as cards with a soft shadow.
```css
.dropdown-menu {
  background-color: var(--color-background, #ffffff);
  border: 1px solid var(--color-border-light, #e5e5e5);
  border-radius: var(--radius-md, 20px);
  box-shadow: var(--elevation-card, rgba(0, 0, 0, 0.1) 0px 1px 3px 0px, rgba(0, 0, 0, 0.1) 0px 1px 2px -1px);
  padding: var(--spacing-12, 12px) 0;
  min-width: 160px; /* inferred from screenshot */
  z-index: 10; /* inferred from elevation.zIndexValues */
  transition: opacity var(--motion-duration-base, 200ms) var(--motion-easing-ease-out, ease-out); /* inferred from screenshot */
}

.dropdown-menu .dropdown-item {
  color: var(--color-text-primary, #000000);
  font-family: var(--typography-body-family, 'Inter', sans-serif);
  font-size: 14px;
  font-weight: 400;
  padding: var(--spacing-8, 8px) var(--spacing-16, 16px);
  display: block;
  text-decoration: none;
  transition: background-color var(--motion-duration-fast, 100ms) var(--motion-easing-ease-out, ease-out);
}

.dropdown-menu .dropdown-item:hover {
  background-color: var(--color-surface, #f7f3eb); /* inferred from screenshot */
}
```

### Links

Standard and secondary links for various content types.

#### Standard Link
Default text links, typically blue and underlined for clear affordance.
```css
.link-standard {
  color: var(--color-link, #2b4beb);
  text-decoration: underline;
  transition: color var(--motion-duration-fast, 100ms) var(--motion-easing-ease-out, ease-out),
              text-decoration var(--motion-duration-fast, 100ms) var(--motion-easing-ease-out, ease-out);
}

.link-standard:hover {
  color: var(--color-link-hover, #2a4aea); /* inferred from screenshot */
  text-decoration: none;
}

.link-standard:visited {
  color: var(--color-link, #2b4beb); /* inferred from screenshot */
}
```

#### Secondary Link
Links that appear less prominent, often without an underline in their default state, used for supporting information.
```css
.link-secondary {
  color: var(--color-text-primary, #000000);
  text-decoration: none;
  transition: color var(--motion-duration-fast, 100ms) var(--motion-easing-ease-out, ease-out),
              text-decoration var(--motion-duration-fast, 100ms) var(--motion-easing-ease-out, ease-out);
}

.link-secondary:hover {
  color: var(--color-primary-hover, #2a4aea); /* inferred from screenshot */
  text-decoration: underline;
}

.link-secondary:visited {
  color: var(--color-text-primary, #000000); /* inferred from screenshot */
}
```

### Badges
(none observed in source)

## 5. Layout Principles

-   **Spacing System**: Scrunch utilizes a `4px` base unit for its spacing system, creating a consistent and harmonious layout.
    -   **Scale**: `[0, 4, 8, 12, 16, 20, 24, 32, 40, 48]`
    -   **Usage Context**:
        -   `4px`: Minimal spacing for inline elements or very tight internal padding.
        -   `8px`: Small gaps between icons and text, or compact list items.
        -   `12px`: Spacing within form elements, or between small components.
        -   `16px`: Standard paragraph spacing, internal padding for buttons and small cards.
        -   `20px`: Internal padding for larger cards or feature blocks.
        -   `24px`: Vertical and horizontal separation between distinct components or grid items.
        -   `32px`: Moderate section padding, or spacing between major content blocks.
        -   `40px`: Generous vertical spacing between large sections, often paired with background changes.
        -   `48px`: Maximum vertical padding for hero sections or significant content breaks.
-   **Grid & Container**:
    _Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
    -   **Max Width**: `1280px`
    -   **Columns**: `12`
    -   **Gutter**: `24px`
    -   **Section Padding**: `64px` vertical, `40px` horizontal (on desktop)
-   **Whitespace Philosophy**: Scrunch embraces a philosophy of generous whitespace, particularly in vertical separation, to create a sense of calm and clarity. Large sections are clearly delineated by ample gaps and distinct background colors, guiding the user's eye through the content without visual clutter. This approach enhances readability and highlights key information.
-   **Border Radius Scale**:
    -   `sm`: `10px` — Used for subtle rounding on smaller interactive elements.
    -   `md`: `20px` — Applied to input fields and some smaller content cards.
    -   `lg`: `38px` — Standard for primary content cards and larger containers.
    -   `xl`: `45px` — Used for prominent feature blocks or hero section elements.
    -   `full`: `9999px` — Creates a distinct pill shape for buttons and input fields.

## 6. Depth & Elevation

-   **Flat (z-0)**: `none` — Default background for most content, such as the main page background (`#ffffff`) or `surface` (`#f7f3eb`).
-   **Card (z-1)**: `rgba(0, 0, 0, 0.1) 0px 1px 3px 0px, rgba(0, 0, 0, 0.1) 0px 1px 2px -1px` — Applied to standard interactive cards and dropdown menus, providing a subtle lift.
-   **Card Hover (z-2)**: `rgba(29, 17, 7, 0.1) 0px 12px 32px` — Used for interactive cards on hover, indicating elevated focus and interactivity.
-   **Tooltip (z-3)**: `rgba(0, 0, 0, 0.1) 0px 10px 15px -3px, rgba(0, 0, 0, 0.1) 0px 10px 15px -3px inset` — For small, temporary overlays like tooltips.
-   **Modal (z-10)**: `rgba(0, 0, 0, 0.05) 0px 10px 15px -3px, rgba(0, 0, 0, 0.1) 0px 10px 15px -3px inset` — Employed for modals or fixed navigation elements, ensuring they appear above most content.

Shadow Philosophy: Scrunch uses shadows sparingly but effectively to create a sense of depth and hierarchy. Shadows are primarily subtle, lifting interactive elements and cards just enough to distinguish them from the background. Hover states introduce a more pronounced shadow, providing clear visual feedback and signaling interactivity. Inset shadows are reserved for subtle internal detailing or specific UI elements.

## 7. Do's and Don'ts

### Do's

-   Pair `Newsreader Variable` `80px` `700` for display headlines with `Inter` `16px` `400` for body text.
-   Use `{colors.primary}` (`#2f4fff`) exclusively for primary call-to-action buttons.
-   Apply `{radius.full}` (`9999px`) to all primary and secondary buttons for a consistent pill shape.
-   Maintain at least `24px` of vertical spacing between distinct content cards.
-   Ensure body text in `{colors.text-primary}` (`#000000`) on `{colors.background}` (`#ffffff`) passes AAA contrast (ratio 21.0).
-   Use `{colors.surface}` (`#f7f3eb`) as a soft background for content sections to provide visual breaks.
-   Apply `transform: translateY(-3px)` and `{elevation.card-hover}` on Card hover states for subtle interaction.
-   Use `{colors.dark-surface}` (`#242220`) for dark section backgrounds with `{colors.text-inverse}` (`#f1e8c7`) text.
-   Ensure interactive elements have a minimum touch target size of `44px` by `44px`.

### Don'ts

-   Do not use `{colors.primary}` (`#2f4fff`) for mere decorative elements or non-interactive text.
-   Avoid placing `{colors.text-inverse}` (`#f1e8c7`) directly on `{colors.surface}` (`#f7f3eb`); it has a failing contrast ratio of 1.11.
-   Do not use `Newsreader Variable` for body text; reserve it for display headlines only.
-   Avoid using arbitrary spacing values; adhere strictly to the `4px` based spacing scale.
-   Do not apply shadows to every element; reserve `{elevation.card}` for interactive cards and dropdowns.
-   Do not use `{colors.text-muted}` (`#c0b9a4`) on white backgrounds for critical information.
-   Avoid `border-radius` values other than the defined `10px`, `20px`, `38px`, `45px`, or `9999px`.
-   Do not use `font-weight: 700` for standard body text.

## 8. Responsive Behavior

_Note: breakpoints below are measured from the source CSS. Adjust to the brand's actual media queries when implementing._

-   **Measured Breakpoints**:
    -   **Mobile Small** (~479px): Stack content vertically; simplify layouts, reduce padding.
    -   **Mobile Large** (~640px): Adjust horizontal padding to `16px`; allow for single-column card displays.
    -   **Tablet** (~1023px): Navigation transitions to a hamburger menu; content may reflow to two columns.
    -   **Desktop** (~1024px): Full desktop navigation; enable multi-column content grids.
    -   **Desktop Large** (~1280px): Maximize content width; increase section padding to `64px`.
-   **Touch Targets**:
    -   Interactive elements like buttons should maintain a minimum touch target size of `44px` by `44px`.
    -   Ensure a minimum of `8px` spacing between touch targets to prevent accidental activations.
-   **Collapsing Strategy**:
    -   Navigation: Primary navigation links collapse into a hamburger menu below `1023px` viewport width.
    -   Cards: Multi-column card layouts transition to a single-column stack on mobile viewports.
    -   Typography: Display and heading font sizes scale down on smaller viewports (e.g., `80px` H1 to `50px` H1).
    -   Padding: Horizontal section padding reduces from `40px` to `16px` on mobile for better content density.
    -   Forms: Input fields expand to `100%` width within their containers on mobile devices.
    -   Spacing: Larger spacing values (e.g., `48px`) are often reduced to `24px` on mobile to optimize vertical space.

## 9. Agent Prompt Guide

-   **Quick Color Reference**:
    -   `primary`: `#2f4fff`
    -   `primary-hover`: `#2a4aea`
    -   `background`: `#ffffff`
    -   `surface`: `#f7f3eb`
    -   `surface-alt`: `#f1e8c7`
    -   `dark-surface`: `#242220`
    -   `dark-surface-alt`: `#1d1107`
    -   `text-primary`: `#000000`
    -   `text-secondary`: `#1c1c1c`
    -   `text-muted`: `#c0b9a4`
    -   `text-inverse`: `#f1e8c7`
    -   `text-inverse-primary`: `#ffffff`
    -   `border-light`: `#e5e5e5`
    -   `link`: `#2b4beb`
    -   `link-hover`: `#2a4aea`
    -   `success`: `#597a00`
-   **Iteration Guide**:
    1.  Always use `{colors.primary}` (`#2f4fff`) for main CTAs, with `{colors.primary-hover}` (`#2a4aea`) on hover.
    2.  Set all buttons to `{radius.full}` (`9999px`) for a pill-shaped appearance.
    3.  Apply `Newsreader Variable` `80px` `700` for hero display text and `Inter` `16px` `400` for body text.
    4.  Utilize the `4px` spacing scale: `[0, 4, 8, 12, 16, 20, 24, 32, 40, 48]` for all layout and component spacing.
    5.  Default cards should use `{elevation.card}` shadow and `{radius.lg}` (`38px`) border-radius.
    6.  Ensure all interactive cards include `transform: translateY(-3px)` and `{elevation.card-hover}` on hover.
    7.  Input fields must have a `1px` `{colors.border-light}` border and transition to `{colors.primary}` on `:focus`.
    8.  Navigation links should use `font-weight: 500` and display a `1px` underline on hover.
    9.  Implement dark sections using `{colors.dark-surface}` (`#242220`) with `{colors.text-inverse}` (`#f1e8c7`) text.
    10. Prioritize contrast: never place `{colors.text-inverse}` (`#f1e8c7`) on `{colors.surface}` (`#f7f3eb`).
    11. Implement responsive layouts using the measured breakpoints: `479px`, `640px`, `1023px`, `1024px`, `1280px`.
    12. Apply `motion-duration-base` (`200ms`) and `motion-easing-ease-out` for most component transitions.