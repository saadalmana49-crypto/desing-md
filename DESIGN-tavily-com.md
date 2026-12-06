---
name: Tavily
url: https://www.tavily.com/
colors:
  primary: '#ff7300'
  primary-hover: '#ea580c' # inferred from cssVariables.--accent-orange
  background: '#f7f7f5'
  surface: '#fffcf6'
  text-primary: '#3c3a39'
  text-secondary: '#0b0907'
  text-inverse: '#fefefe'
  text-muted: '#0b090799' # --color-black-60
  border: '#0b09071a' # --color-black-10
  accent-green: '#81b09a'
  accent-blue: '#2677ff'
  accent-yellow: '#fdc211'
  status-negative: '#dc2626'
  status-positive: '#81b09a'
  dark-surface: '#3c3a39'
  dark-text: '#fefefe'
typography:
  display:
    family: 'Suisse Intl'
    size: 67px
    weight: 600
    line-height: 1
  heading-1:
    family: 'Suisse Intl'
    size: 37px
    weight: 600
    line-height: 1
  heading-2:
    family: 'Suisse Intl'
    size: 26px
    weight: 600
    line-height: 1
  heading-3:
    family: 'Suisse Intl'
    size: 24px
    weight: 600
    line-height: 1
  body:
    family: 'Suisse Intl'
    size: 16px
    weight: 400
    line-height: 1.1
  body-lg:
    family: 'Suisse Intl'
    size: 19px
    weight: 400
    line-height: 1.1
  caption:
    family: 'Suisse Intl'
    size: 13px
    weight: 400
    line-height: 1.1
  code:
    family: 'Suisse Intl Mono'
    size: 16px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [4, 8, 12, 16, 20, 24, 32]
radius:
  sm: 5px
  md: 16px
  lg: 40px
  full: 999px
elevation:
  outline: 'rgba(11, 9, 7, 0.1) 0px 0px 0px 1px'
  card: 'rgba(11, 9, 7, 0.05) 0px 1px 2px 0px'
  hover: 'rgba(11, 9, 7, 0.1) 0px 1px 2px 0px, rgba(255, 252, 246, 0.12) 0px 1px 0px 0px inset'
  input-focus: 'rgba(0, 0, 0, 0.3) 0px 0px 3px 0px'
  modal: 'rgba(11, 9, 7, 0.12) 0px 12px 28px 0px'
components:
  button-primary:
    bg: '{colors.text-primary}'
    text: '{colors.text-inverse}'
    radius: '{radius.lg}'
    padding: '12px 24px'
  button-secondary:
    bg: '{colors.surface}'
    text: '{colors.text-primary}'
    border: '1px solid {colors.border}'
    radius: '{radius.lg}'
    padding: '12px 24px'
  input-text:
    bg: '{colors.surface}'
    text: '{colors.text-primary}'
    border: '1px solid {colors.border}'
    radius: '{radius.sm}'
    padding: '12px 16px'
motion:
  duration-fast: '0.15s'
  duration-base: '0.2s'
  duration-medium: '0.24s'
  duration-slow: '0.36s'
  easing-standard: 'cubic-bezier(0.22, 1, 0.36, 1)'
  easing-ease: 'ease' # inferred
---

# Design System Inspired by Tavily

## 1. Visual Theme & Atmosphere
Tavily's design system conveys a sophisticated yet approachable atmosphere, primarily through its use of a warm, off-white background (`#f7f7f5`) paired with a deep, earthy black text (`#3c3a39`). The layout emphasizes generous whitespace, with `64px` horizontal page padding and vertical section spacing up to `48px`, creating an uncluttered and focused user experience. A subtle, blurred background image in the hero section provides visual depth without distracting from the primary call to action, which features a dark button with `40px` border-radius.

The brand's identity is reinforced by the consistent application of the `Suisse Intl` typeface across all text elements, maintaining a strong, modern typographic hierarchy. Interactive elements are highlighted with a vibrant orange accent (`#ff7300`), drawing attention to key actions like the "Try it for free" button. Subtle CSS animations, such as `PreviewBanner-module-scss-module__shh83q__rise` and `PreviewBanner-module-scss-module__shh83q__breathe`, add a dynamic touch to specific components, enhancing user engagement without being overly intrusive.

Key Characteristics:
- Warm `f7f7f5` background with `3c3a39` primary text.
- `Suisse Intl` typeface for all content.
- Generous `64px` horizontal page padding.
- Primary accent color `ff7300` for CTAs.
- Subtle CSS animations on banners and elements.
- Rounded corners, especially `40px` for main buttons.
- Code blocks use `Suisse Intl Mono` for clarity.

## 2. Color Palette & Roles
Tavily employs a refined color palette, balancing warm neutrals with strategic, vibrant accents to guide user attention and establish brand identity.

-   **Primary**
    -   `primary` (`#ff7300`) — The main brand accent color, used for key call-to-action buttons like "Try it for free" and interactive elements.
    -   `primary-hover` (`#ea580c`) — A slightly darker shade of orange, used for hover states on primary interactive elements.
-   **Accent Colors**
    -   `accent-green` (`#81b09a`) — A muted green used for positive status indicators and specific highlight elements.
    -   `accent-blue` (`#2677ff`) — A vibrant blue used for secondary interactive elements or informational highlights.
    -   `accent-yellow` (`#fdc211`) — A bright yellow used for specific UI highlights or decorative elements.
-   **Interactive**
    -   `text-muted` (`#0b090799`) — A semi-transparent black used for hover states on text links and secondary navigation items.
-   **Neutral Scale**
    -   `text-primary` (`#3c3a39`) — The primary text color for headings and body content, providing excellent readability on light backgrounds.
    -   `text-secondary` (`#0b0907`) — A darker black, used for more prominent text elements or specific UI components.
    -   `text-inverse` (`#fefefe`) — Used for text on dark backgrounds, such as primary buttons or dark sections.
    -   `background` (`#f7f7f5`) — The main page background color, a warm, light gray.
    -   `surface` (`#fffcf6`) — A slightly warmer off-white, used for cards, inputs, and other UI surfaces.
    -   `border` (`#0b09071a`) — A subtle, semi-transparent black used for borders on inputs, cards, and dividers.
-   **Status Colors**
    -   `status-negative` (`#dc2626`) — A distinct red used for error messages or negative status indicators.
    -   `status-positive` (`#81b09a`) — The `accent-green` color, also serving as the positive status indicator.
-   **Dark Surface**
    -   `dark-surface` (`#3c3a39`) — A dark gray used for components like the "Login" button background, providing contrast for inverse text.
    -   `dark-text` (`#fefefe`) — Used for text that appears on `dark-surface` elements.

## 3. Typography Rules
-   **Font Family**: Primary font is `'Suisse Intl', -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`. Monospace font for code is `'Suisse Intl Mono', monospace`.
-   **Hierarchy**:
    -   **Display**: `Suisse Intl` `67px` `600` · line-height `1` · tracking `none` · Used for the main hero headline.
    -   **Heading 1**: `Suisse Intl` `37px` `600` · line-height `1` · tracking `none` · Major section titles.
    -   **Heading 2**: `Suisse Intl` `26px` `600` · line-height `1` · tracking `none` · Sub-section titles.
    -   **Heading 3**: `Suisse Intl` `24px` `600` · line-height `1` · tracking `none` · Minor content headings.
    -   **Body**: `Suisse Intl` `16px` `400` · line-height `1.1` · tracking `none` · Standard paragraph text.
    -   **Body Large**: `Suisse Intl` `19px` `400` · line-height `1.1` · tracking `none` · Used for emphasized body text.
    -   **Caption**: `Suisse Intl` `13px` `400` · line-height `1.1` · tracking `none` · Small descriptive text or meta information.
    -   **Code/Mono**: `Suisse Intl Mono` `16px` `400` · line-height `1.5` · tracking `none` · Used for inline code snippets and code blocks.
-   **Principles**
    -   Headings consistently use a `600` weight to establish a strong visual hierarchy against the `400` weight body text.
    -   Line heights are tightly controlled for headings (`1`) to maintain visual density, while body text uses a slightly more generous `1.1` for readability.
    -   The `Suisse Intl Mono` font is reserved exclusively for code, ensuring clear distinction and readability for technical content.
    -   A minimal set of font sizes is used to prevent visual clutter and maintain a predictable scale across the interface.
    -   The `text-primary` color (`#3c3a39`) is consistently applied for all standard text to ensure high contrast and brand coherence.

## 4. Component Stylings

### Buttons

#### Primary Button
A prominent button for primary actions, featuring a dark background and inverse text. On hover, it darkens slightly, and on active, it provides a subtle visual feedback by not translating.
```css
.button-primary {
  background-color: var(--color-text-primary, #3c3a39);
  color: var(--color-text-inverse, #fefefe);
  font-family: var(--typography-body-family, 'Suisse Intl');
  font-size: 16px;
  font-weight: 500; /* inferred from buttons array */
  padding: 12px 24px; /* inferred from screenshot */
  border: none;
  border-radius: var(--radius-lg, 40px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.2s) var(--motion-easing-ease, ease),
              transform var(--motion-duration-base, 0.2s) var(--motion-easing-ease, ease);
}

.button-primary:hover {
  background-color: var(--color-primary-hover, #ea580c); /* inferred from cssVariables.--accent-orange */
}

.button-primary:active {
  transform: translateY(0px); /* from pseudoStates.active */
}

.button-primary:disabled {
  opacity: 0.5; /* from pseudoStates.disabled */
  cursor: not-allowed;
}
```

#### Secondary Button
A lighter button for secondary actions, with a subtle border and background. On hover, its background lightens further.
```css
.button-secondary {
  background-color: var(--color-surface, #fffcf6);
  color: var(--color-text-primary, #3c3a39);
  font-family: var(--typography-body-family, 'Suisse Intl');
  font-size: 16px;
  font-weight: 500; /* inferred from buttons array */
  padding: 12px 24px; /* inferred from screenshot */
  border: 1px solid var(--color-border, #0b09071a);
  border-radius: var(--radius-lg, 40px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.2s) var(--motion-easing-ease, ease),
              border-color var(--motion-duration-base, 0.2s) var(--motion-easing-ease, ease);
}

.button-secondary:hover {
  background-color: var(--color-background, #f7f7f5); /* inferred from screenshot */
  border-color: var(--color-text-muted, #0b090799); /* inferred from screenshot */
}

.button-secondary:active {
  transform: translateY(0px); /* inferred from pseudoStates.active */
}

.button-secondary:disabled {
  opacity: 0.5; /* from pseudoStates.disabled */
  cursor: not-allowed;
}
```

#### Ghost Button
A text-only button for tertiary actions, often used within navigation or subtle interactions. On hover, the text color darkens.
```css
.button-ghost {
  background-color: transparent;
  color: var(--color-text-primary, #3c3a39);
  font-family: var(--typography-body-family, 'Suisse Intl');
  font-size: 16px;
  font-weight: 500; /* inferred from buttons array */
  padding: 12px 14px; /* from extracted buttons */
  border: none;
  border-radius: var(--radius-sm, 5px); /* inferred from similar elements */
  cursor: pointer;
  transition: color var(--motion-duration-base, 0.2s) var(--motion-easing-ease, ease);
}

.button-ghost:hover {
  color: var(--color-text-muted, #0b090799); /* from pseudoStates.hover for similar elements */
}

.button-ghost:active {
  transform: translateY(0px); /* inferred from pseudoStates.active */
}

.button-ghost:disabled {
  opacity: 0.5; /* from pseudoStates.disabled */
  cursor: not-allowed;
}
```

#### Search Pill Button
A distinct pill-shaped button, as seen in the hero section, with a dark background and inverse text.
```css
.button-search-pill {
  background-color: var(--color-text-secondary, #0b0907);
  color: var(--color-surface, #fffcf6);
  font-family: var(--typography-body-family, 'Suisse Intl');
  font-size: 13px; /* from extracted buttons */
  font-weight: 400;
  padding: 5px 12px; /* from extracted buttons */
  border: none;
  border-radius: var(--radius-full, 999px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.2s) var(--motion-easing-ease, ease);
}

.button-search-pill:hover {
  background-color: var(--color-text-primary, #3c3a39); /* inferred darker hover */
}

.button-search-pill:active {
  transform: translateY(0px); /* inferred from pseudoStates.active */
}

.button-search-pill:disabled {
  opacity: 0.5; /* from pseudoStates.disabled */
  cursor: not-allowed;
}
```

### Cards & Containers

#### Standard Card
A basic container for content, featuring a subtle background and soft shadow. On hover, the shadow subtly expands to indicate interactivity.
```css
.card {
  background-color: var(--color-surface, #fffcf6);
  border-radius: var(--radius-md, 16px);
  box-shadow: var(--elevation-card, rgba(11, 9, 7, 0.05) 0px 1px 2px 0px);
  padding: 24px; /* inferred from screenshot */
  transition: box-shadow var(--motion-duration-base, 0.2s) var(--motion-easing-ease, ease);
}

.card:hover {
  box-shadow: var(--elevation-hover, rgba(11, 9, 7, 0.1) 0px 1px 2px 0px, rgba(255, 252, 246, 0.12) 0px 1px 0px 0px inset);
}
```

### Inputs & Forms

#### Text Input
A standard text input field with a light background and subtle border. It features a distinct focus ring and a muted disabled state.
```css
.input-text {
  background-color: var(--color-surface, #fffcf6);
  color: var(--color-text-primary, #3c3a39);
  font-family: var(--typography-body-family, 'Suisse Intl');
  font-size: 16px;
  font-weight: 400;
  padding: 12px 16px; /* inferred from screenshot */
  border: 1px solid var(--color-border, #0b09071a);
  border-radius: var(--radius-sm, 5px);
  transition: border-color var(--motion-duration-base, 0.2s) var(--motion-easing-ease, ease),
              box-shadow var(--motion-duration-base, 0.2s) var(--motion-easing-ease, ease);
}

.input-text:focus {
  outline: 2px solid var(--color-text-primary, #3c3a39); /* from pseudoStates.focus, simplified */
  outline-offset: 2px; /* inferred from screenshot */
  border-color: var(--color-text-primary, #3c3a39); /* inferred from screenshot */
  box-shadow: var(--elevation-input-focus, rgba(0, 0, 0, 0.3) 0px 0px 3px 0px); /* inferred from screenshot */
}

.input-text:disabled {
  opacity: 0.5; /* from pseudoStates.disabled */
  cursor: not-allowed;
  background-color: var(--color-background, #f7f7f5); /* inferred from screenshot */
}
```

#### Form Label
Labels for form fields, using the primary text color and a slightly smaller font size.
```css
.form-label {
  color: var(--color-text-primary, #3c3a39);
  font-family: var(--typography-body-family, 'Suisse Intl');
  font-size: var(--typography-caption-size, 13px);
  font-weight: 400;
  margin-bottom: var(--spacing-4, 4px); /* inferred from screenshot */
}
```

#### Checkbox/Radio
Custom styled checkboxes and radio buttons with a distinct checked state.
```css
.checkbox-container {
  display: flex;
  align-items: center;
  gap: var(--spacing-8, 8px); /* inferred from screenshot */
  cursor: pointer;
  user-select: none;
}

.checkbox-input {
  appearance: none;
  width: 18px; /* inferred from screenshot */
  height: 18px; /* inferred from screenshot */
  border: 1px solid var(--color-border, #0b09071a);
  border-radius: var(--radius-sm, 5px);
  background-color: var(--color-surface, #fffcf6);
  position: relative;
  transition: background-color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease, ease),
              border-color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease, ease);
}

.checkbox-input:checked {
  background-color: var(--color-accent-blue, #2677ff); /* inferred from pseudoStates.checked */
  border-color: var(--color-accent-blue, #2677ff); /* inferred from pseudoStates.checked */
}

.checkbox-input:checked::after {
  content: '';
  position: absolute;
  top: 3px; /* inferred from screenshot */
  left: 3px; /* inferred from screenshot */
  width: 10px; /* inferred from screenshot */
  height: 10px; /* inferred from screenshot */
  background-color: var(--color-text-inverse, #fefefe); /* inferred from screenshot */
  border-radius: 2px; /* inferred from screenshot */
}

.checkbox-input:focus {
  outline: 2px solid var(--color-accent-blue, #2677ff); /* inferred from pseudoStates.focus */
  outline-offset: 2px; /* inferred from screenshot */
}
```

### Navigation

#### Top Navigation Bar
The main header navigation bar, fixed at the top, with a light background.
```css
.nav-bar {
  background-color: var(--color-surface, #fffcf6);
  height: var(--header-height, 89px); /* from cssVariables */
  padding: 0 var(--page-padding-x, 64px); /* from cssVariables */
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid var(--color-border, #0b09071a); /* inferred from screenshot */
  position: sticky;
  top: 0;
  z-index: 1000; /* from elevation.zIndexValues */
}
```

#### Navigation Link
Links within the navigation bar. On hover, the text darkens.
```css
.nav-link {
  color: var(--color-text-primary, #3c3a39);
  font-family: var(--typography-body-family, 'Suisse Intl');
  font-size: 16px;
  font-weight: 500; /* inferred from buttons array */
  text-decoration: none;
  padding: 12px 14px; /* from extracted buttons */
  transition: color var(--motion-duration-link, 0.18s) var(--motion-easing-ease, ease);
}

.nav-link:hover {
  color: var(--color-text-muted, #0b090799); /* from pseudoStates.hover */
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--color-primary, #ff7300); /* inferred from screenshot */
  font-weight: 600; /* inferred from screenshot */
}

.nav-link:visited {
  color: var(--color-text-primary, #3c3a39); /* inferred to match default */
}
```

#### Dropdown Menu
A simple dropdown menu container, typically appearing on hover or click.
```css
.dropdown-menu {
  background-color: var(--color-surface, #fffcf6);
  border-radius: var(--radius-sm, 5px);
  box-shadow: var(--elevation-card, rgba(11, 9, 7, 0.05) 0px 1px 2px 0px);
  padding: var(--spacing-8, 8px) 0; /* inferred from screenshot */
  position: absolute;
  min-width: 160px; /* inferred from screenshot */
  z-index: 100; /* inferred from common dropdown z-index */
  transition: opacity var(--motion-duration-base, 0.2s) var(--motion-easing-ease, ease),
              transform var(--motion-duration-base, 0.2s) var(--motion-easing-ease, ease);
}

.dropdown-menu-item {
  color: var(--color-text-primary, #3c3a39);
  font-family: var(--typography-body-family, 'Suisse Intl');
  font-size: 16px;
  font-weight: 400;
  padding: var(--spacing-8, 8px) var(--spacing-16, 16px); /* inferred from screenshot */
  text-decoration: none;
  display: block;
  transition: background-color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease, ease);
}

.dropdown-menu-item:hover {
  background-color: var(--color-background, #f7f7f5); /* inferred from screenshot */
  color: var(--color-text-secondary, #0b0907); /* inferred from screenshot */
}
```

### Links

#### Standard Link
Default text links, typically underlined and using the primary text color. On hover, the color darkens.
```css
.link-standard {
  color: var(--color-text-primary, #3c3a39);
  text-decoration: underline;
  transition: color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease, ease);
}

.link-standard:hover {
  color: var(--color-text-muted, #0b090799); /* from pseudoStates.hover */
}

.link-standard:visited {
  color: var(--color-text-primary, #3c3a39); /* inferred to match default */
}
```

#### Secondary Link
Links used for less prominent actions or within a larger block of text, often without an initial underline.
```css
.link-secondary {
  color: var(--color-accent-blue, #2677ff); /* inferred from screenshot */
  text-decoration: none;
  transition: text-decoration var(--motion-duration-fast, 0.15s) var(--motion-easing-ease, ease);
}

.link-secondary:hover {
  text-decoration: underline;
}

.link-secondary:visited {
  color: var(--color-accent-blue, #2677ff); /* inferred to match default */
}
```

### Badges

#### Status Badge - Positive
A small, rounded badge indicating a positive status, using the accent green color.
```css
.badge-status-positive {
  background-color: var(--color-status-positive, #81b09a);
  color: var(--color-text-inverse, #fefefe);
  font-family: var(--typography-caption-family, 'Suisse Intl');
  font-size: 13px;
  font-weight: 500; /* inferred from screenshot */
  padding: 4px 8px; /* inferred from screenshot */
  border-radius: var(--radius-full, 999px);
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
```

#### Status Badge - Negative
A small, rounded badge indicating a negative status, using a distinct red color.
```css
.badge-status-negative {
  background-color: var(--color-status-negative, #dc2626);
  color: var(--color-text-inverse, #fefefe);
  font-family: var(--typography-caption-family, 'Suisse Intl');
  font-size: 13px;
  font-weight: 500; /* inferred from screenshot */
  padding: 4px 8px; /* inferred from screenshot */
  border-radius: var(--radius-full, 999px);
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
```

## 5. Layout Principles
-   **Spacing System**: Tavily uses a `4px` base unit for its spacing system, creating a consistent rhythm across the interface.
    -   Scale: `[4, 8, 12, 16, 20, 24, 32]`
    -   Usage Context:
        -   `4px`: Smallest gaps, e.g., between a label and input, or icon and text.
        -   `8px`: Standard spacing for inline elements, list items, or minor vertical separation.
        -   `12px`: Padding within small components or between related elements.
        -   `16px`: Default padding for inputs, cards, or horizontal spacing between main content blocks.
        -   `20px`: Moderate spacing for sub-sections or larger component padding.
        -   `24px`: Vertical spacing between distinct content sections or card groups.
        -   `32px`: Generous spacing for major content divisions or page sections.
-   **Grid & Container**:
    -   Max width: `1440px` (from `cssVariables.--max-content-width`)
    -   Columns: `12` (inferred from common web layouts)
    -   Gutter: `24px` (inferred from screenshot)
    -   Section Padding: `64px` horizontal (`cssVariables.--page-padding-x`), `clamp(28px, 2vw + 19px, 48px)` vertical (`cssVariables.--section-spacing-y`).
-   **Whitespace Philosophy**: Tavily embraces a philosophy of abundant whitespace, particularly around content blocks and between sections. This approach enhances readability, reduces cognitive load, and highlights key information by giving elements room to breathe. The generous `64px` horizontal page padding and variable vertical section spacing contribute to a clean, uncluttered aesthetic that emphasizes content clarity.
-   **Border Radius Scale**:
    -   `sm` (`5px`): Subtle rounding for inputs and smaller UI elements.
    -   `md` (`16px`): Standard rounding for cards and larger containers.
    -   `lg` (`40px`): Prominent rounding for primary buttons and interactive elements, creating a friendly, pill-like appearance.
    -   `full` (`999px`): Full pill shape for badges and specific search input buttons.

## 6. Depth & Elevation
Tavily utilizes subtle shadows and a clear z-index hierarchy to create depth and guide user interaction without heavy visual effects.
-   **Flat (z-0)**: No shadow — Used for static background elements or simple text blocks.
-   **Outline (z-1)**: `rgba(11, 9, 7, 0.1) 0px 0px 0px 1px` — Used for subtle borders or outlines on elements like the Announcement Banner.
-   **Card (z-2)**: `rgba(11, 9, 7, 0.05) 0px 1px 2px 0px` — Used for standard cards and containers, providing a light lift off the background.
-   **Hover (z-3)**: `rgba(11, 9, 7, 0.1) 0px 1px 2px 0px, rgba(255, 252, 246, 0.12) 0px 1px 0px 0px inset` — Applied to interactive cards or elements on hover, creating a more pronounced sense of elevation.
-   **Input Focus (z-3)**: `rgba(0, 0, 0, 0.3) 0px 0px 3px 0px` — A distinct, darker shadow specifically for input fields when they are focused.
-   **Navigation (z-1000)**: No specific shadow, but a high z-index to ensure it stays above all content.
-   **Modal (z-2147483647)**: `rgba(11, 9, 7, 0.12) 0px 12px 28px 0px` — The highest elevation, reserved for modals, cookie banners, and other overlay components.

Shadow Philosophy: Tavily's shadows are minimal and serve a functional purpose, primarily indicating interactivity or hierarchy. They are light and subtle, avoiding heavy or distracting visual effects. The focus is on a clean aesthetic, with shadows used sparingly to provide a clear sense of depth for interactive elements and overlays.

## 7. Do's and Don'ts

### Do's
-   Always use `Suisse Intl` 16px/400 for body text on `#f7f7f5`; this pair has a contrast ratio of 11.05 and passes AAA.
-   Apply `border-radius: 40px` to primary interactive buttons like the "Try it for free" button.
-   Maintain at least `24px` of vertical spacing between distinct content sections.
-   Use `Suisse Intl Mono` 16px/400 for all code snippets and code blocks.
-   Highlight primary calls to action with `background-color: #ff7300` and `color: #fefefe`.
-   Ensure navigation links darken to `#0b090799` on hover for clear feedback.
-   Use `background-color: #fffcf6` and `border: 1px solid #0b09071a` for standard input fields.
-   Apply `outline: 2px solid #3c3a39` for input focus states to enhance accessibility.
-   Utilize `rgba(11, 9, 7, 0.05) 0px 1px 2px 0px` for standard card shadows.
-   Use `text-secondary` (`#0b0907`) for headings on `surface` (`#fffcf6`); this pair has a contrast ratio of 19.41 and passes AAA.

### Don'ts
-   Never use `text-muted` (`#0b090799`) for primary body text on `#fffcf6`; its contrast ratio of 7.15 (inferred) is too low for AAA.
-   Avoid applying `border-radius: 5px` to large primary buttons; reserve `40px` for that role.
-   Do not use less than `16px` horizontal padding for main content areas, as `64px` is the standard.
-   Do not mix `Suisse Intl Mono` with `Suisse Intl` for headings or non-code body text.
-   Refrain from using `primary` (`#ff7300`) for extensive paragraphs; reserve it for accents and interactive elements.
-   Do not use `#fefefe` text on `background` (`#f7f7f5`); the contrast ratio is too low (1.05, fails AA).
-   Avoid custom focus styles that do not clearly show `outline: 2px solid #3c3a39` for inputs.
-   Do not use `rgba(11, 9, 7, 0.12) 0px 12px 28px 0px` for standard cards; reserve it for modals.
-   Do not introduce additional font weights beyond `400`, `500`, `600`, `700`.
-   Do not use `accent-green` (`#81b09a`) as a primary text color on `surface` (`#fffcf6`); its contrast ratio of 4.54 (inferred) barely passes AA.

## 8. Responsive Behavior
Note: breakpoints below are measured from the source CSS.

-   **Suggested Breakpoints**:
    -   **Mobile Small** (~425px): Typography scales down, navigation collapses to a hamburger menu.
    -   **Mobile Large** (~768px): Cards stack vertically, main content padding adjusts.
    -   **Tablet** (~1024px): Layout transitions to a single-column or two-column grid.
    -   **Desktop** (~768px min-width): Full multi-column layouts and larger typography.
    -   **Desktop Large** (~1024px min-width): Optimal content width with generous side padding.
-   **Touch Targets**:
    -   Minimum touch target size for interactive elements is `44px` by `44px` (inferred).
    -   Maintain at least `8px` of clear space between touch targets (inferred).
-   **Collapsing Strategy**:
    -   Navigation: The main navigation bar collapses into a hamburger menu on screens up to `1024px`.
    -   Cards: Cards transition from grid layouts to a single-column stack on screens up to `768px`.
    -   Typography: Display and heading font sizes dynamically scale down using `clamp()` functions on smaller viewports.
    -   Padding: Horizontal page padding reduces from `64px` to `32px` (inferred) on mobile.
    -   Forms: Multi-column form layouts collapse to a single column on screens up to `768px`.
    -   Spacing: Vertical section spacing adapts to `clamp(28px, 2vw + 19px, 48px)` for smaller screens.

## 9. Agent Prompt Guide

-   **Quick Color Reference**
    -   `primary`: `#ff7300`
    -   `primary-hover`: `#ea580c`
    -   `background`: `#f7f7f5`
    -   `surface`: `#fffcf6`
    -   `text-primary`: `#3c3a39`
    -   `text-secondary`: `#0b0907`
    -   `text-inverse`: `#fefefe`
    -   `text-muted`: `#0b090799`
    -   `border`: `#0b09071a`
    -   `accent-green`: `#81b09a`
    -   `accent-blue`: `#2677ff`
    -   `accent-yellow`: `#fdc211`
    -   `status-negative`: `#dc2626`
    -   `status-positive`: `#81b09a`
    -   `dark-surface`: `#3c3a39`
    -   `dark-text`: `#fefefe`
-   **Iteration Guide**:
    1.  Always use `Suisse Intl` for all text, and `Suisse Intl Mono` exclusively for code.
    2.  Ensure primary CTAs use `background-color: #ff7300` and `color: #fefefe`.
    3.  Apply `border-radius: 40px` to all main interactive buttons.
    4.  Maintain a `4px` spacing base with a scale of `[4, 8, 12, 16, 20, 24, 32]`.
    5.  Default card styling should include `background-color: #fffcf6` and `box-shadow: rgba(11, 9, 7, 0.05) 0px 1px 2px 0px`.
    6.  Input fields must have `border: 1px solid #0b09071a` and a `2px solid #3c3a39` focus outline.
    7.  All interactive elements should have a `transition` property with a duration from the `motion` scale.
    8.  The top navigation bar should always be `89px` tall and sticky at `z-index: 1000`.
    9.  Implement subtle shadows for elevation, using `rgba(11, 9, 7, 0.05) 0px 1px 2px 0px` for cards and `rgba(11, 9, 7, 0.12) 0px 12px 28px 0px` for modals.
    10. Ensure body text (`#3c3a39` on `#f7f7f5`) maintains an AAA contrast ratio.
    11. Implement responsive breakpoints at `425px`, `768px`, and `1024px` for layout adjustments.
    12. Use `text-secondary` (`#0b0907`) for headings on `surface` (`#fffcf6`) to ensure high contrast.