---
name: Adapty
url: https://adapty.io
colors:
  primary: '#6f50fa'
  primary-hover: '#5e3dd8' # (inferred from button border)
  primary-active: '#4f2fb9' # (inferred from screenshot)
  primary-disabled-bg: '#a08fc2'
  primary-disabled-text: '#eeeaf3'
  accent-purple-light: '#8878fd'
  accent-purple-medium: '#7456fc'
  accent-purple-dark: '#6720ff'
  accent-green: '#16a34a'
  background: '#ffffff'
  surface: '#f9f9fd'
  surface-light: '#eeedf2'
  surface-border: '#e5e5df'
  text-primary: '#363630'
  text-secondary: '#302b36'
  text-muted: '#75677f'
  text-dark: '#070706'
  text-darker: '#111111'
  text-on-primary: '#fafaf9'
  focus-ring-color: 'rgba(116, 86, 252, 0.25)'
  dark-background: '#070706'
  dark-text: '#fafaf9'
  dark-border: '#22221d'
typography:
  display:
    family: 'Manrope'
    size: 48px
    weight: 400
    line-height: 1.2
  heading-1:
    family: 'Manrope'
    size: 48px
    weight: 400
    line-height: 1.2
  heading-2:
    family: 'Manrope'
    size: 24px
    weight: 400
    line-height: 1.2
  heading-3:
    family: 'Manrope'
    size: 20px
    weight: 400
    line-height: 1.2
  body:
    family: 'Inter'
    size: 18px
    weight: 400
    line-height: 1.2
  caption:
    family: 'Inter'
    size: 14px
    weight: 400
    line-height: 1.5
  small:
    family: 'Inter'
    size: 11px
    weight: 500
    line-height: 1.5
  code:
    family: 'ui-monospace'
    size: 14px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [0, 4, 8, 12, 16, 20, 24, 32, 40, 64]
radius:
  sm: 7px
  md: 10px
  lg: 20px
  full: 9999px
elevation:
  card-sm: '0 1px 2px 0px rgba(54, 54, 48, 0.05)'
  card-md: '0 4px 8px -2px rgba(54, 54, 48, 0.1), 0 2px 4px -2px rgba(54, 54, 48, 0.05)'
  card-lg: '0 0.81px 1.62px 0px rgba(17, 17, 17, 0.04), 0 9.723px 25.927px 0px rgba(0, 0, 0, 0.28)'
  focus-ring: '0px 0px 0px 1px rgba(116, 86, 252, 0.25)'
motion:
  duration-fast: '50ms'
  duration-base: '250ms'
  duration-story: '600ms'
  easing-standard: 'cubic-bezier(0.4, 0, 0.2, 1)'
  easing-lead: 'cubic-bezier(.2,.8,.2,1)'
  easing-trail: 'cubic-bezier(.75,0,.25,1)'
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.text-on-primary}'
    radius: '{radius.md}'
    padding: '0px 14px'
  button-secondary:
    bg: '{colors.background}'
    text: '{colors.text-primary}'
    border: '{colors.surface-border}'
    radius: '{radius.md}'
    padding: '0px 14px'
  button-ghost:
    bg: 'transparent'
    text: '{colors.text-primary}'
    border: 'none'
    radius: '{radius.md}'
    padding: '0px 14px'
  card:
    bg: '{colors.background}'
    radius: '{radius.md}'
    shadow: '{elevation.card-sm}'
  input:
    bg: '{colors.background}'
    border: '{colors.surface-border}'
    radius: '{radius.md}'
    padding: '10px 12px'
  nav-link:
    text: '{colors.text-primary}'
    font-size: '14px'
    font-weight: '500'
    padding: '4px 10px'
---

# Design System Inspired by Adapty

## 1. Visual Theme & Atmosphere
Adapty's design system conveys a modern, sophisticated, and high-tech feel, centered around a vibrant purple primary color (`#6f50fa`) and a clean, spacious layout. Headings are set in the `Manrope` font, providing a distinct, impactful presence, while body text uses `Inter` for clear readability. The site heavily utilizes ample whitespace, with a base spacing unit of 4px, creating a sense of calm and focus around key content and interactive elements.

A signature element is the dynamic use of glowing purple gradients and abstract, layered 3D-ish illustrations, particularly in hero sections and background overlays, which add depth and a futuristic touch. Subtle `cssAnimations` and `canvas` elements (3 detected each) enhance interactivity without being distracting, contributing to an engaging user experience. Darker sections (`#070706`) are used strategically to highlight key statistics and product features, providing visual contrast.

**Key Characteristics**
- Primary purple accent (`#6f50fa`) for CTAs and branding.
- `Manrope` for headings (48px) and `Inter` for body text (18px).
- Abundant whitespace with a 4px spacing scale.
- Glowing purple gradients and abstract 3D illustrations.
- Subtle CSS and canvas animations for interactive elements.
- Card elements feature `10px` rounded corners and soft shadows.
- Navigation links use `14px` text with `500` weight.

## 2. Color Palette & Roles
Adapty employs a focused color palette primarily driven by shades of purple, complemented by a robust neutral scale and a single accent green.

-   **Primary**: `#6f50fa` – The core brand purple, used for primary calls-to-action, interactive elements, and key branding accents.
-   **Primary Hover**: `#5e3dd8` – A slightly darker shade of purple, used for hover states on primary interactive elements.
-   **Primary Active**: `#4f2fb9` – A darker purple, indicating an active or pressed state for primary elements.
-   **Primary Disabled Background**: `#a08fc2` – A muted, lighter purple used for the background of disabled primary buttons.
-   **Primary Disabled Text**: `#eeeaf3` – A very light, muted purple used for text on disabled primary buttons.
-   **Accent Purple Light**: `#8878fd` – A lighter, more vibrant purple used for subtle highlights, text accents, and decorative elements.
-   **Accent Purple Medium**: `#7456fc` – A mid-tone purple, often seen in gradients and supporting visual elements.
-   **Accent Purple Dark**: `#6720ff` – A deeper purple, used for richer accents and in gradient transitions.
-   **Accent Green**: `#16a34a` – A distinct green used for success indicators, positive statistics, and specific callouts.
-   **Background**: `#ffffff` – The dominant background color for most sections, providing a clean canvas.
-   **Surface**: `#f9f9fd` – A very light, almost white, off-white used for subtle background tints and card surfaces.
-   **Surface Light**: `#eeedf2` – A slightly darker neutral background, used for subtle differentiation of sections or components.
-   **Surface Border**: `#e5e5df` – A light grey used for borders around cards, inputs, and other structural elements.
-   **Text Primary**: `#363630` – The main dark grey for body text and primary content.
-   **Text Secondary**: `#302b36` – A slightly different dark grey, used for secondary text or less prominent content.
-   **Text Muted**: `#75677f` – A medium grey for captions, secondary information, and disabled text.
-   **Text Dark**: `#070706` – A very dark grey, used for high-contrast headlines on light backgrounds.
-   **Text Darker**: `#111111` – Another very dark grey, similar to `text-dark`, for strong emphasis.
-   **Text on Primary**: `#fafaf9` – A near-white color specifically used for text on primary purple backgrounds.
-   **Focus Ring Color**: `rgba(116, 86, 252, 0.25)` – The translucent purple used for interactive element focus rings.
-   **Dark Background**: `#070706` – A deep charcoal background used for inverse sections and dark mode contexts.
-   **Dark Text**: `#fafaf9` – The primary text color used on dark backgrounds.
-   **Dark Border**: `#22221d` – A dark grey border color for elements within dark mode sections.

## 3. Typography Rules
Adapty's typography blends a modern display font with a highly readable body font, establishing a clear visual hierarchy.

-   **Font Family**:
    -   Primary: `'Manrope', sans-serif`
    -   Body: `'Inter', sans-serif`
    -   Monospace: `'ui-monospace', 'SFMono-Regular', 'Menlo', 'Monaco', 'Consolas', 'Liberation Mono', 'Courier New', monospace`
-   **Hierarchy**:
    -   **Display / H1**: `Manrope` `48px` `400` · line-height `1.2` · tracking `none` · Used for prominent hero headlines.
    -   **H2**: `Manrope` `24px` `400` · line-height `1.2` · tracking `none` · Used for major section titles.
    -   **H3**: `Manrope` `20px` `400` · line-height `1.2` · tracking `none` · Used for sub-section titles and key feature headings.
    -   **Body**: `Inter` `18px` `400` · line-height `1.2` · tracking `none` · Standard text for paragraphs and detailed content.
    -   **Caption**: `Inter` `14px` `400` · line-height `1.5` · tracking `none` · Used for descriptive text, meta-information, and small labels.
    -   **Small**: `Inter` `11px` `500` · line-height `1.5` · tracking `none` · Used for very small labels, tags, and navigation items.
    -   **Code/Mono**: `ui-monospace` `14px` `400` · line-height `1.5` · tracking `none` · Used for code snippets and technical text.
-   **Principles**:
    -   Headlines leverage the `Manrope` typeface to create a strong, contemporary brand voice.
    -   `Inter` is consistently applied for all body and functional text, ensuring optimal readability across various content types.
    -   A relatively tight line-height of `1.2` is used for headings, while body and caption text use a more open `1.5` for comfort.
    -   Font weights are generally light to regular (400) for most text, with `500` used for navigation and small interactive elements to provide subtle emphasis.
    -   The `48px` `Manrope` display font is reserved exclusively for the most impactful, top-level messages.

## 4. Component Stylings

### Buttons
Buttons feature a consistent `10px` border-radius and `500` font-weight, providing a soft, approachable, yet confident feel. Interactions are smooth, with `50ms` transitions for background changes.

#### Primary Button
The main call-to-action button, featuring the brand's primary purple.
```css
.btn-primary {
  background-color: var(--color-primary, #6f50fa);
  color: var(--color-text-on-primary, #fafaf9);
  font-family: var(--typography-small-family, 'Inter');
  font-size: var(--typography-small-size, 14px);
  font-weight: var(--typography-small-weight, 500);
  padding: 0px 14px; /* from extracted tokens */
  border: none;
  border-radius: var(--radius-md, 10px);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 50ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
  height: 36px; /* inferred from screenshot */
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.btn-primary:hover {
  background-color: var(--color-primary-hover, #5e3dd8);
}

.btn-primary:active {
  background-color: var(--color-primary-active, #4f2fb9);
}

.btn-primary:disabled {
  background-color: var(--color-primary-disabled-bg, #a08fc2);
  color: var(--color-primary-disabled-text, #eeeaf3);
  cursor: not-allowed;
}
```

#### Secondary Button
Used for less prominent actions, often with a white background and subtle border.
```css
.btn-secondary {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #363630);
  font-family: var(--typography-small-family, 'Inter');
  font-size: var(--typography-small-size, 14px);
  font-weight: var(--typography-small-weight, 500);
  padding: 0px 14px; /* from extracted tokens */
  border: 1px solid var(--color-surface-border, #e5e5df);
  border-radius: var(--radius-md, 10px);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 50ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)),
              border-color var(--motion-duration-fast, 50ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
  height: 36px; /* inferred from screenshot */
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.btn-secondary:hover {
  background-color: var(--color-surface, #f9f9fd); /* inferred from screenshot */
  border-color: var(--color-primary, #6f50fa); /* inferred from screenshot */
}

.btn-secondary:active {
  background-color: var(--color-surface-light, #eeedf2); /* inferred from screenshot */
  border-color: var(--color-primary-active, #4f2fb9); /* inferred from screenshot */
}

.btn-secondary:disabled {
  background-color: var(--color-surface, #f9f9fd); /* inferred from screenshot */
  color: var(--color-text-muted, #75677f);
  border-color: var(--color-surface-light, #eeedf2); /* inferred from screenshot */
  cursor: not-allowed;
}
```

#### Ghost Button
A text-only button, typically used for secondary navigation or less emphasized actions, with a subtle text color change on hover.
```css
.btn-ghost {
  background-color: transparent;
  color: var(--color-text-primary, #363630);
  font-family: var(--typography-small-family, 'Inter');
  font-size: var(--typography-small-size, 14px);
  font-weight: var(--typography-small-weight, 500);
  padding: 0px 14px; /* from extracted tokens */
  border: none;
  border-radius: var(--radius-md, 10px);
  cursor: pointer;
  transition: color var(--motion-duration-fast, 50ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
  height: 36px; /* inferred from screenshot */
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

.btn-ghost:hover {
  color: var(--color-primary, #6f50fa); /* inferred from screenshot */
}

.btn-ghost:active {
  color: var(--color-primary-active, #4f2fb9); /* inferred from screenshot */
}

.btn-ghost:disabled {
  color: var(--color-text-muted, #75677f);
  cursor: not-allowed;
}
```

### Cards & Containers
Cards are defined by a clean white background, `10px` rounded corners, and a subtle shadow, lifting content off the page. On hover, the shadow subtly expands to indicate interactivity.

#### Standard Card
```css
.card {
  background-color: var(--color-background, #ffffff);
  border-radius: var(--radius-md, 10px);
  box-shadow: var(--elevation-card-sm, 0 1px 2px 0px rgba(54, 54, 48, 0.05));
  padding: var(--spacing-24, 24px); /* inferred from screenshot */
  transition: box-shadow var(--motion-duration-base, 250ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.card:hover {
  box-shadow: var(--elevation-card-md, 0 4px 8px -2px rgba(54, 54, 48, 0.1), 0 2px 4px -2px rgba(54, 54, 48, 0.05));
}
```

### Inputs & Forms
Input fields are clean and minimalist, with a light border and a clear focus ring for accessibility.

#### Text Input
```css
.input-text {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #363630);
  font-family: var(--typography-body-family, 'Inter');
  font-size: var(--typography-body-size, 18px);
  font-weight: var(--typography-body-weight, 400);
  padding: 10px 12px; /* inferred from screenshot */
  border: 1px solid var(--color-surface-border, #e5e5df);
  border-radius: var(--radius-md, 10px);
  width: 100%;
  box-sizing: border-box;
  transition: border-color var(--motion-duration-fast, 50ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)),
              box-shadow var(--motion-duration-fast, 50ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.input-text:focus {
  outline: none;
  border-color: var(--color-primary, #6f50fa); /* inferred from screenshot */
  box-shadow: var(--elevation-focus-ring, 0px 0px 0px 1px rgba(116, 86, 252, 0.25));
}

.input-text:disabled {
  background-color: var(--color-surface, #f9f9fd);
  color: var(--color-text-muted, #75677f);
  border-color: var(--color-surface-light, #eeedf2);
  cursor: not-allowed;
}
```

#### Form Label
```css
.form-label {
  color: var(--color-text-primary, #363630);
  font-family: var(--typography-caption-family, 'Inter');
  font-size: var(--typography-caption-size, 14px);
  font-weight: var(--typography-caption-weight, 400);
  line-height: var(--typography-caption-line-height, 1.5);
  display: block;
  margin-bottom: var(--spacing-8, 8px); /* inferred from screenshot */
}
```

#### Checkbox/Radio
(none observed in source)

### Navigation
Navigation elements are clean and functional, with clear hover states and an active indicator.

#### Top Navigation Bar
A fixed header bar providing global navigation and brand identity, with a defined height.
```css
.nav-bar {
  background-color: var(--color-background, #ffffff);
  height: 64px; /* from cssVariables.--header-height */
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 var(--spacing-24, 24px); /* inferred from screenshot */
  border-bottom: 1px solid var(--color-surface-border, #e5e5df); /* inferred from screenshot */
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: var(--z-header, 60);
}
```

#### Navigation Link
Individual links within the navigation, with a subtle color change on hover.
```css
.nav-link {
  color: var(--color-text-primary, #363630);
  font-family: var(--typography-small-family, 'Inter');
  font-size: var(--typography-small-size, 14px);
  font-weight: var(--typography-small-weight, 500);
  padding: 4px 10px; /* from extracted tokens */
  text-decoration: none;
  transition: color var(--motion-duration-fast, 50ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.nav-link:hover {
  color: var(--color-primary, #6f50fa); /* inferred from screenshot */
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--color-primary, #6f50fa);
  position: relative;
}

.nav-link.active::after,
.nav-link[aria-current="page"]::after {
  content: '';
  position: absolute;
  bottom: -4px; /* inferred from screenshot */
  left: 10px; /* inferred from screenshot */
  right: 10px; /* inferred from screenshot */
  height: 2px; /* inferred from screenshot */
  background-color: var(--color-primary, #6f50fa);
  border-radius: 1px; /* inferred from screenshot */
}
```

#### Dropdown Menu
(none observed in source)

### Links
Links are distinguished by color and underline, with interactive states.

#### Standard Link
Inline text links, typically using the primary text color and underlining.
```css
.link-standard {
  color: var(--color-text-primary, #363630);
  font-family: var(--typography-body-family, 'Inter');
  font-size: var(--typography-body-size, 18px);
  font-weight: var(--typography-body-weight, 400);
  text-decoration: underline;
  transition: color var(--motion-duration-fast, 50ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)),
              text-decoration-color var(--motion-duration-fast, 50ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.link-standard:hover {
  color: var(--color-primary, #6f50fa); /* inferred from screenshot */
  text-decoration-color: var(--color-primary, #6f50fa); /* inferred from screenshot */
}

.link-standard:visited {
  color: var(--color-text-primary, #363630); /* no distinct visited style observed */
}
```

#### Secondary Link
Often used for "Read more" or informational links, without an initial underline.
```css
.link-secondary {
  color: var(--color-text-primary, #363630);
  font-family: var(--typography-body-family, 'Inter');
  font-size: var(--typography-body-size, 18px);
  font-weight: var(--typography-body-weight, 400);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  gap: var(--spacing-4, 4px); /* inferred from screenshot */
  transition: color var(--motion-duration-fast, 50ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)),
              text-decoration var(--motion-duration-fast, 50ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.link-secondary::after {
  content: '→'; /* inferred from screenshot */
  margin-left: var(--spacing-4, 4px);
  transition: transform var(--motion-duration-fast, 50ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.link-secondary:hover {
  color: var(--color-primary, #6f50fa); /* inferred from screenshot */
  text-decoration: underline;
}

.link-secondary:hover::after {
  transform: translateX(2px); /* inferred from screenshot */
}

.link-secondary:visited {
  color: var(--color-text-primary, #363630); /* no distinct visited style observed */
}
```

### Badges
(none observed in source)

## 5. Layout Principles
Adapty's layout prioritizes clarity and visual breathing room, using a consistent spacing system and a fluid grid.

-   **Spacing System**:
    -   Base unit: `4px`
    -   Scale: `[0, 4, 8, 12, 16, 20, 24, 32, 40, 64]`
    -   Usage Context:
        -   `4px`: Micro-spacing, icon-to-text separation.
        -   `8px`: Small element spacing, padding within compact components.
        -   `12px`: Standard padding for inputs, button internal spacing.
        -   `16px`: Vertical spacing between form elements, small component margins.
        -   `20px`: Moderate component spacing, list item padding.
        -   `24px`: Section padding, spacing between major components.
        -   `32px`: Larger vertical spacing, card internal padding.
        -   `40px`: Significant vertical or horizontal separation.
        -   `64px`: Large section breaks, hero padding.

-   **Grid & Container** _Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
    -   Max width: `1280px` (inferred from screenshot)
    -   Columns: `12` (inferred from screenshot)
    -   Gutter: `24px` (inferred from screenshot)
    -   Section Padding: `64px` vertical, `24px` horizontal (inferred from screenshot)

-   **Whitespace Philosophy**: Adapty leverages generous whitespace to create a sense of sophistication and ease of comprehension. Elements are never crowded, allowing content to breathe and guiding the user's eye through key information. Large vertical and horizontal spacing (`32px` to `64px`) is used to delineate sections and create a premium feel, while smaller `4px` and `8px` increments ensure precise alignment and legibility within components.

-   **Border Radius Scale**:
    -   `sm`: `7px` – Used for subtle rounding on smaller elements or borders.
    -   `md`: `10px` – Standard radius for buttons, cards, and input fields.
    -   `lg`: `20px` – Used for larger containers or distinct visual elements.
    -   `full`: `9999px` – For pill-shaped elements like tags or avatars.

## 6. Depth & Elevation
Adapty uses a subtle elevation system, primarily through shadows, to create visual hierarchy and indicate interactive states. Z-index values are clearly defined to manage stacking contexts.

-   **Background Elements (z--10)**: `none` — Used for decorative background layers that should always be behind content, like `div.absolute.inset-0`.
-   **Subtle Lift (z--1)**: `none` — Used for elements that are slightly recessed or provide a subtle visual anchor, such as `span.card-lift-shadow`.
-   **Base Content (z-1)**: `none` — Standard stacking context for main content sections, e.g., `section#stories`.
-   **Floating Elements (z-2)**: `none` — For elements that appear slightly above base content, like `div.agents-showcase-module__ZMbmrW__windowPosition`.
-   **Tooltip/Overlay (z-5)**: `none` — For small, temporary overlays or tooltips, e.g., specific `div.agents-showcase-module__ZMbmrW__windowPosition`.
-   **Hero Overlays (z-10)**: `none` — Used for elements that overlay hero sections, such as `div.hero-fade.pointer-events-none`.
-   **Dropdown/Menu (z-50)**: `none` — For interactive menus or dropdowns that appear above most content, e.g., `a.group.relative`.
-   **Fixed Header (z-60)**: `none` — Reserved for the sticky header navigation, ensuring it remains on top, e.g., `header.fixed.inset-x-0`.

**Shadow Philosophy**: Shadows are used sparingly and subtly to provide depth without feeling heavy. The `card-sm` shadow (`0 1px 2px 0px rgba(54, 54, 48, 0.05)`) provides a gentle lift for static cards. On hover, the `card-md` shadow (`0 4px 8px -2px rgba(54, 54, 48, 0.1), 0 2px 4px -2px rgba(54, 54, 48, 0.05)`) indicates interactivity. The `focus-ring` (`0px 0px 0px 1px rgba(116, 86, 252, 0.25)`) is a clear, accessible indicator for interactive elements.

## 7. Do's and Don'ts

### Do's
-   Use `Manrope` `48px` `400` for all primary hero headings to maximize impact.
-   Ensure all body text uses `Inter` `18px` `400` with `1.2` line-height for optimal readability.
-   Apply `10px` border-radius to all buttons, cards, and input fields for a consistent soft aesthetic.
-   Maintain at least `24px` of vertical spacing between consecutive `Card` components.
-   Always use `#6f50fa` for `Primary Button` backgrounds; its text should be `#fafaf9`.
-   Ensure `Text Primary` (`#363630`) on `Background` (`#ffffff`) has a contrast ratio of 11.64, passing AAA.
-   Apply `0px 0px 0px 1px rgba(116, 86, 252, 0.25)` as the focus ring for all interactive elements.
-   Use `4px`, `8px`, `16px`, `24px`, `32px`, `40px`, `64px` from the spacing scale for all layout and component spacing.
-   Utilize `Accent Green` (`#16a34a`) for success messages or positive data points.
-   For navigation links, use `Inter` `14px` `500` with `4px 10px` padding.

### Don'ts
-   Never use `Manrope` for body text; it is reserved for headings to maintain visual hierarchy.
-   Avoid using `#75677f` (Text Muted) on `#f9f9fd` (Surface) for critical information; measured ratio 4.21 fails AA.
-   Do not introduce custom spacing values outside the `[0, 4, 8, 12, 16, 20, 24, 32, 40, 64]` scale.
-   Do not use shadows other than `card-sm`, `card-md`, `card-lg`, or `focus-ring` for elevation.
-   Avoid setting `Primary Button` text in any color other than `#fafaf9` to ensure contrast.
-   Do not use `Accent Purple Light` (`#8878fd`) as a primary interactive color; it's for accents.
-   Never use `Text Darker` (`#111111`) on `Dark Background` (`#070706`); it would result in insufficient contrast.
-   Do not deviate from the `10px` border-radius for standard interactive components like buttons and inputs.
-   Avoid placing `Text Dark` (`#070706`) on `Surface Light` (`#eeedf2`) for body text; measured ratio 19.3 passes AAA.
-   Do not use `Accent Green` (`#16a34a`) for primary calls-to-action; `Primary` purple is reserved for this.

## 8. Responsive Behavior
_Note: breakpoints below are measured from the source CSS. Adjust to the brand's actual media queries when implementing._

-   **Measured Breakpoints**:
    -   **Mobile Small** (~600px): Elements reflow to single column; padding reduces to `16px` horizontal.
    -   **Mobile Large** (~767px): Navigation may collapse into a hamburger menu; typography scales down.
    -   **Tablet** (~768px): Layout shifts to a two-column grid; larger touch targets are enabled.
    -   **Desktop** (~1024px): Standard desktop layout with multi-column grids; full navigation visible.
    -   **Desktop Large** (~1024px): Content containers expand slightly; more generous spacing applied.
-   **Touch Targets**:
    -   Ensure a minimum touch target size of `44px` for all interactive elements (inferred).
    -   Maintain at least `8px` clear space between adjacent touch targets (inferred).
-   **Collapsing Strategy**:
    -   Navigation: Top navigation links collapse into a hamburger menu below `767px`.
    -   Cards: Multi-column card layouts collapse to a single column on mobile (`max-width: 767px`).
    -   Typography: Display and heading font sizes scale down by 20-30% on mobile breakpoints.
    -   Padding: Horizontal section padding reduces from `24px` to `16px` on mobile.
    -   Forms: Input fields maintain full width but stack vertically on smaller screens.
    -   Spacing: Vertical spacing between major sections may reduce by 25% on mobile.

## 9. Agent Prompt Guide
-   **Quick Color Reference**
    -   primary: `#6f50fa`
    -   primary-hover: `#5e3dd8`
    -   primary-active: `#4f2fb9`
    -   primary-disabled-bg: `#a08fc2`
    -   primary-disabled-text: `#eeeaf3`
    -   accent-purple-light: `#8878fd`
    -   accent-purple-medium: `#7456fc`
    -   accent-purple-dark: `#6720ff`
    -   accent-green: `#16a34a`
    -   background: `#ffffff`
    -   surface: `#f9f9fd`
    -   surface-light: `#eeedf2`
    -   surface-border: `#e5e5df`
    -   text-primary: `#363630`
    -   text-secondary: `#302b36`
    -   text-muted: `#75677f`
    -   text-dark: `#070706`
    -   text-darker: `#111111`
    -   text-on-primary: `#fafaf9`
    -   focus-ring-color: `rgba(116, 86, 252, 0.25)`
    -   dark-background: `#070706`
    -   dark-text: `#fafaf9`
    -   dark-border: `#22221d`
-   **Iteration Guide**:
    1.  Always use `Manrope` for headings and `Inter` for body text.
    2.  Primary CTAs must use `Primary` (`#6f50fa`) background with `Text on Primary` (`#fafaf9`) text.
    3.  All interactive elements require a `focus-ring` of `0px 0px 0px 1px rgba(116, 86, 252, 0.25)`.
    4.  Apply `10px` border-radius (`radius.md`) to all buttons, cards, and input fields.
    5.  Utilize the spacing scale `[0, 4, 8, 12, 16, 20, 24, 32, 40, 64]` for all layout and component spacing.
    6.  Ensure `Text Primary` (`#363630`) on `Background` (`#ffffff`) passes AAA contrast.
    7.  Buttons should have a minimum height of `36px` and `0px 14px` horizontal padding.
    8.  Navigation links should be `Inter` `14px` `500` with `4px 10px` padding.
    9.  Cards use `card-sm` shadow by default, transitioning to `card-md` on hover.
    10. Implement smooth transitions of `50ms` for color changes on interactive elements.
    11. Design for mobile-first, with breakpoints at `600px`, `767px`, `768px`, and `1024px`.
    12. Use `Accent Green` (`#16a34a`) exclusively for success indicators.