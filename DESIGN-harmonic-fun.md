---
name: Harmonic
url: https://www.harmonic.fun
colors:
  primary: '#03439b'
  background: '#ffffff'
  background-tint: '#f7f7f7'
  text-primary: '#222222'
  text-muted: '#6b6b6b'
  text-inverse: '#ffffff'
  text-accent: '#03439b'
  accent-cyan: '#80ffff'
  accent-yellow: '#f2ae2c'
  border-light: '#ececec'
  border-dark: '#222222'
  dark-surface: '#171717'
  dark-text: '#ffffff'
  dark-text-muted: '#6b6b6b'
  nav-hover-bg: 'rgba(255, 255, 255, 0.05)'
  nav-line: 'rgba(255, 255, 255, 0.12)'
  proof-line: 'rgba(23, 23, 23, 0.08)'
  proof-line-strong: 'rgba(23, 23, 23, 0.16)'
  proof-negated: '#c62828'
  proof-negated-text: '#990505'
  proof-proved: '#61a232'
  proof-proved-text: '#387016'
typography:
  display:
    family: 'Roboto'
    size: 96px
    weight: 700
    line-height: 0.99
    letter-spacing: -0.035em
  h1:
    family: 'Roboto'
    size: 56px
    weight: 700
    line-height: 1.2
  h2:
    family: 'Roboto'
    size: 26px
    weight: 700
    line-height: 1.2
  h3:
    family: 'Roboto'
    size: 20px
    weight: 400
    line-height: 1.5
  body:
    family: 'Roboto'
    size: 18px
    weight: 400
    line-height: 1.5
  caption:
    family: 'Roboto'
    size: 13px
    weight: 400
    line-height: 20px
  code:
    family: 'JetBrains Mono'
    size: 16px
    weight: 400
    line-height: 1.5
  code-md:
    family: 'JetBrains Mono'
    size: 13px
    weight: 400
    line-height: 20px
  code-sm:
    family: 'JetBrains Mono'
    size: 12px
    weight: 400
    line-height: 20px
  code-xs:
    family: 'JetBrains Mono'
    size: 11px
    weight: 400
    line-height: 16px
spacing:
  base: 4px
  scale: [0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96]
radius:
  sm: 2px
  md: 6px
  lg: 8px
  full: 999px
  circle: 50px
elevation:
  z-neg-10: -10
  z-neg-5: -5
  z-neg-1: -1
  z-1: 1
  z-10: 10
  z-30: 30
motion:
  duration-fast: '0.16s'
  duration-base: '0.2s'
  duration-link: '0.24s'
  duration-step-card: '0.4s'
  easing-standard: 'cubic-bezier(0.4, 0, 0.2, 1)'
  easing-ease-out: 'cubic-bezier(0, 0, 0.2, 1)'
  easing-card: 'cubic-bezier(0.23, 1, 0.32, 1)'
  easing-link: 'cubic-bezier(0.22, 1, 0.36, 1)'
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.text-inverse}'
    border: '{colors.text-inverse}'
    radius: '0px'
    padding: '10px 16px'
    font-weight: '500'
    font-size: '13px'
  button-secondary:
    bg: 'transparent'
    text: '{colors.primary}'
    border: '{colors.primary}'
    radius: '0px'
    padding: '9px 16px'
    font-weight: '500'
    font-size: '13px'
  button-tertiary:
    bg: '{colors.background}'
    text: '{colors.text-primary}'
    border: '{colors.text-primary}'
    radius: '0px'
    padding: '10px 16px'
    font-weight: '500'
    font-size: '13px'
  card:
    bg: '{colors.background-tint}'
    text: '{colors.text-primary}'
    radius: '{radius.sm}'
    padding: '24px'
  input-text:
    bg: '{colors.background}'
    text: '{colors.text-primary}'
    border: '{colors.border-light}'
    radius: '{radius.sm}'
    padding: '10px 12px'
  nav-link:
    text: '{colors.text-inverse}'
    text-active: '{colors.text-inverse}'
    padding: '8px 12px'
---

# Design System Inspired by Harmonic

## 1. Visual Theme & Atmosphere
Harmonic's design system conveys mathematical precision and high-tech sophistication through a minimalist aesthetic. The dominant brand blue, `#03439b`, is used for key interactive elements and as a pervasive overlay on hero imagery, creating a consistent, authoritative tone. This is contrasted with a clean `#ffffff` background and subtle `#f7f7f7` tinted sections, often featuring a fine grain texture, which adds a tactile quality to an otherwise flat interface. Typography is anchored by the `Roboto` family for all textual content, complemented by `JetBrains Mono` for code and technical explanations, reinforcing the theme of verifiable software.

The user experience is enhanced by subtle CSS animations, including keyframe-driven effects like `hero-grain` and `marquee`, and smooth transitions on interactive elements. The overall impression is one of clarity, rigor, and understated power, with a strong emphasis on content and functionality over decorative flourishes. A distinct bright cyan section (`#80ffff`) provides a vibrant visual break, highlighting key product features.

**Key Characteristics**
*   Primary brand blue (`#03439b`) for authority.
*   Clean, high-contrast text on light backgrounds.
*   `Roboto` for prose, `JetBrains Mono` for code.
*   Subtle background grain texture in `#f7f7f7` sections.
*   Minimalist layout with generous `64px` vertical spacing.
*   Sharp, `0px` border-radius on primary buttons.
*   CSS keyframe animations for dynamic accents.

## 2. Color Palette & Roles
The Harmonic color palette is built around a strong brand blue, a versatile neutral scale, and specific accent colors for emphasis and feedback.

-   **Primary**:
    -   `primary` (`#03439b`) — The core brand blue, used for primary calls to action, active states, and as a dominant overlay color in hero sections.
-   **Accent Colors**:
    -   `accent-cyan` (`#80ffff`) — A bright, vibrant cyan used for striking visual breaks and highlighting specific product features or sections.
    -   `accent-yellow` (`#f2ae2c`) — A warm yellow used sparingly, primarily for minor accents or specific iconography.
-   **Interactive**:
    -   `nav-hover-bg` (`rgba(255, 255, 255, 0.05)`) — A subtle white transparency used for hover states on navigation items, providing visual feedback on dark backgrounds.
    -   `proof-negated` (`#c62828`) — A distinct red indicating a negated or problematic proof state.
    -   `proof-negated-text` (`#990505`) — A darker red used for text associated with negated proof states.
    -   `proof-proved` (`#61a232`) — A clear green indicating a successfully proved state.
    -   `proof-proved-text` (`#387016`) — A darker green used for text associated with proved states.
-   **Neutral Scale**:
    -   `background` (`#ffffff`) — The main background color for most page content, ensuring high contrast.
    -   `background-tint` (`#f7f7f7`) — A light grey used for subtle section backgrounds and card surfaces, often with a fine grain texture.
    -   `text-primary` (`#222222`) — The default dark grey for primary body text and headings on light backgrounds.
    -   `text-muted` (`#6b6b6b`) — A medium grey for secondary text, captions, and less prominent information.
    -   `text-inverse` (`#ffffff`) — White text used on dark backgrounds or primary colored elements like buttons.
    -   `dark-surface` (`#171717`) — A very dark grey used for sections with a dark background, often for brand partners or footer.
    -   `dark-text` (`#ffffff`) — White text used on `dark-surface` backgrounds.
    -   `dark-text-muted` (`#6b6b6b`) — Muted text on dark backgrounds, maintaining consistency with light backgrounds.
-   **Surface & Borders**:
    -   `border-light` (`#ececec`) — A very light grey used for subtle borders, dividers, and input fields on light backgrounds.
    -   `border-dark` (`#222222`) — A dark grey used for borders on elements against dark backgrounds, such as outlined buttons in the header.
    -   `nav-line` (`rgba(255, 255, 255, 0.12)`) — A subtle white transparency used for dividers within the navigation on dark backgrounds.
    -   `proof-line` (`rgba(23, 23, 23, 0.08)`) — A light transparent grey border for proof elements.
    -   `proof-line-strong` (`rgba(23, 23, 23, 0.16)`) — A slightly stronger transparent grey border for proof elements.

## 3. Typography Rules
-   **Font Family**:
    -   Primary: `'Roboto', 'Helvetica Neue', 'Arial', 'sans-serif'`
    -   Monospace: `'JetBrains Mono', 'JetBrains Mono fallback', 'monospace'`
-   **Hierarchy**:
    -   **Display**: `Roboto` `96px` `700` · line-height `0.99` · tracking `-0.035em` · Used for the main hero headline, conveying strong impact.
    -   **H1**: `Roboto` `56px` `700` · line-height `1.2` · tracking `none` · Major section titles, bold and commanding.
    -   **H2**: `Roboto` `26px` `700` · line-height `1.2` · tracking `none` · Sub-section headings, maintaining a strong visual hierarchy.
    -   **H3**: `Roboto` `20px` `400` · line-height `1.5` · tracking `none` · Supporting headings, often used for feature titles or detailed sections.
    -   **Body**: `Roboto` `18px` `400` · line-height `1.5` · tracking `none` · Standard paragraph text for readability.
    -   **Caption**: `Roboto` `13px` `400` · line-height `20px` · tracking `none` · Small, secondary text such as metadata, legal notes, or labels.
    -   **Code/Mono**: `JetBrains Mono` `16px` `400` · line-height `1.5` · tracking `none` · Used for code snippets, variable names, and technical output.
    -   **Code-MD**: `JetBrains Mono` `13px` `400` · line-height `20px` · tracking `none` · Smaller code or technical text, often in interactive elements.
    -   **Code-SM**: `JetBrains Mono` `12px` `400` · line-height `20px` · tracking `none` · Even smaller code or technical text for compact displays.
    -   **Code-XS**: `JetBrains Mono` `11px` `400` · line-height `16px` · tracking `none` · Smallest code or technical text, for very fine print.
-   **Principles**:
    -   **Clarity and Authority**: Prioritize `Roboto` with strong weights (700) for headings to establish clear hierarchy and a professional tone.
    -   **Technical Distinction**: Reserve `JetBrains Mono` exclusively for code, data, and technical output to visually differentiate it from prose.
    -   **Readability First**: Body text is set at `18px` with a `1.5` line-height for optimal readability on various screens.
    -   **Controlled Density**: Letter spacing is slightly tightened (`-0.035em`) on display headings to maintain visual density and impact.

## 4. Component Stylings

### Buttons
Harmonic uses distinct button styles: a solid primary button, an outlined secondary button, and a tertiary button for less prominent actions. All buttons feature a crisp, unrounded aesthetic and subtle hover transitions.

#### Primary Button
A solid background button for the main call to action, with white text.
```css
.button-primary {
  background-color: var(--color-primary, #03439b);
  color: var(--color-text-inverse, #ffffff);
  font-family: 'Roboto', sans-serif;
  font-size: 13px;
  font-weight: 500;
  padding: 10px 16px;
  border: 1px solid var(--color-text-inverse, #ffffff);
  border-radius: 0px;
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)),
              color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.button-primary:hover {
  background-color: var(--color-text-inverse, #ffffff); /* inferred from screenshot */
  color: var(--color-primary, #03439b); /* inferred from screenshot */
  border-color: var(--color-primary, #03439b); /* inferred from screenshot */
}

.button-primary:active {
  background-color: var(--color-primary, #03439b); /* inferred from screenshot */
  color: var(--color-text-inverse, #ffffff); /* inferred from screenshot */
  opacity: 0.9; /* inferred from screenshot */
  transition-duration: 0s; /* inferred from screenshot */
}

.button-primary:disabled {
  background-color: var(--color-background-tint, #f7f7f7); /* inferred from screenshot */
  color: var(--color-text-muted, #6b6b6b); /* inferred from screenshot */
  border-color: var(--color-border-light, #ececec); /* inferred from screenshot */
  cursor: not-allowed;
}
```

#### Secondary Button
An outlined button using the primary brand blue for text and border, with a transparent background.
```css
.button-secondary {
  background-color: transparent;
  color: var(--color-primary, #03439b);
  font-family: 'Roboto', sans-serif;
  font-size: 13px;
  font-weight: 500;
  padding: 9px 16px;
  border: 1px solid var(--color-primary, #03439b);
  border-radius: 0px;
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)),
              color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.button-secondary:hover {
  background-color: var(--color-primary, #03439b); /* inferred from screenshot */
  color: var(--color-text-inverse, #ffffff); /* inferred from screenshot */
}

.button-secondary:active {
  background-color: var(--color-primary, #03439b); /* inferred from screenshot */
  color: var(--color-text-inverse, #ffffff); /* inferred from screenshot */
  opacity: 0.9; /* inferred from screenshot */
  transition-duration: 0s; /* inferred from screenshot */
}

.button-secondary:disabled {
  border-color: var(--color-border-light, #ececec); /* inferred from screenshot */
  color: var(--color-text-muted, #6b6b6b); /* inferred from screenshot */
  cursor: not-allowed;
}
```

#### Tertiary Button
An outlined button with a white background and dark text, used for less prominent actions, often in dark contexts.
```css
.button-tertiary {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #222222);
  font-family: 'Roboto', sans-serif;
  font-size: 13px;
  font-weight: 500;
  padding: 10px 16px;
  border: 1px solid var(--color-border-dark, #222222);
  border-radius: 0px;
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)),
              color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.button-tertiary:hover {
  background-color: var(--color-text-primary, #222222); /* inferred from screenshot */
  color: var(--color-text-inverse, #ffffff); /* inferred from screenshot */
  border-color: var(--color-text-primary, #222222); /* inferred from screenshot */
}

.button-tertiary:active {
  background-color: var(--color-text-primary, #222222); /* inferred from screenshot */
  color: var(--color-text-inverse, #ffffff); /* inferred from screenshot */
  opacity: 0.9; /* inferred from screenshot */
  transition-duration: 0s; /* inferred from screenshot */
}

.button-tertiary:disabled {
  background-color: var(--color-background-tint, #f7f7f7); /* inferred from screenshot */
  color: var(--color-text-muted, #6b6b6b); /* inferred from screenshot */
  border-color: var(--color-border-light, #ececec); /* inferred from screenshot */
  cursor: not-allowed;
}
```

### Cards & Containers
Cards are used for content grouping, featuring a light grey background and subtle rounded corners. Interactive cards respond with a slight background change on hover.

#### Standard Card
A content container with a light background and a subtle border radius.
```css
.card {
  background-color: var(--color-background-tint, #f7f7f7);
  color: var(--color-text-primary, #222222);
  padding: var(--spacing-6, 24px);
  border-radius: var(--radius-sm, 2px);
  border: 1px solid var(--color-border-light, #ececec); /* inferred from screenshot */
  transition: background-color var(--motion-duration-base, 0.2s) var(--motion-easing-card, cubic-bezier(0.23, 1, 0.32, 1));
}

.card:hover {
  background-color: rgba(255, 255, 255, 0.05); /* from .row:hover pseudoState, applied to card-like elements */
  cursor: pointer;
}

.card:active {
  transition-duration: 0s; /* from pseudoState */
}
```

### Inputs & Forms
Form elements are clean and functional, with a focus on clear states for interaction and accessibility.

#### Text Input
Standard text input field with a light border and a clear focus state.
```css
.input-text {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #222222);
  font-family: 'Roboto', sans-serif;
  font-size: 16px; /* inferred from body text size */
  font-weight: 400;
  padding: 10px 12px;
  border: 1px solid var(--color-border-light, #ececec);
  border-radius: var(--radius-sm, 2px);
  transition: border-color var(--motion-duration-fast, 0.16s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.input-text:focus {
  border-color: var(--color-primary, #03439b);
  outline: 2px solid var(--color-primary, #03439b); /* inferred from screenshot */
  outline-offset: 2px; /* inferred from screenshot */
}

.input-text:disabled {
  background-color: var(--color-background-tint, #f7f7f7);
  color: var(--color-text-muted, #6b6b6b);
  border-color: var(--color-border-light, #ececec);
  cursor: not-allowed;
}
```

#### Form Label
Labels are simple and direct, using the primary text color.
```css
.form-label {
  color: var(--color-text-primary, #222222);
  font-family: 'Roboto', sans-serif;
  font-size: 16px; /* inferred from body text size */
  font-weight: 500; /* inferred from screenshot */
  margin-bottom: var(--spacing-2, 8px);
  display: block;
}
```

#### Checkbox/Radio
(none observed in source)

### Navigation
The top navigation bar is clean and functional, with clear links and an active state.

#### Top Navigation Bar
A fixed navigation bar with a transparent background that becomes solid blue on scroll (inferred).
```css
.nav-bar {
  background-color: var(--color-nav-bg, rgba(0, 0, 0, 0)); /* from cssVariables */
  color: var(--color-nav-fg, var(--color-text-inverse, #ffffff)); /* from cssVariables */
  font-family: 'JetBrains Mono', monospace; /* from cssVariables */
  padding: var(--spacing-nav-inset, 30px) var(--spacing-nav, 64px); /* from cssVariables */
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: var(--elevation-z-30, 30);
  transition: background-color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

/* Example of scrolled state (inferred) */
.nav-bar.scrolled {
  background-color: var(--color-primary, #03439b); /* inferred from screenshot */
}
```

#### Navigation Link
Individual links within the navigation, with a subtle hover effect and an active state.
```css
.nav-link {
  color: var(--color-text-inverse, #ffffff);
  font-family: 'JetBrains Mono', monospace;
  font-size: 15px; /* from --text-mono-nav */
  font-weight: 400;
  padding: var(--spacing-2, 8px) var(--spacing-3, 12px); /* inferred from screenshot */
  text-decoration: none;
  position: relative;
  transition: opacity var(--motion-duration-base, 0.2s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.nav-link:hover {
  opacity: 0.8; /* inferred from screenshot */
  background-color: var(--color-nav-hover-bg, rgba(255, 255, 255, 0.05)); /* from pseudoStates */
  border-radius: var(--radius-sm, 2px); /* inferred from screenshot */
}

.nav-link.active,
.nav-link[aria-current="page"] {
  font-weight: 500; /* inferred from screenshot */
  opacity: 1;
  color: var(--color-text-inverse, #ffffff);
  /* Underline effect for active state (inferred from common patterns) */
  &::after {
    content: '';
    position: absolute;
    left: var(--spacing-2, 8px);
    right: var(--spacing-2, 8px);
    bottom: var(--spacing-1, 4px);
    height: 2px;
    background-color: var(--color-text-inverse, #ffffff);
  }
}
```

#### Dropdown Menu
(none observed in source, but inferred for "Aristotle" link)
```css
.dropdown-menu {
  background-color: var(--color-primary, #03439b); /* inferred from screenshot */
  border-radius: var(--radius-sm, 2px);
  padding: var(--spacing-3, 12px) 0;
  position: absolute;
  top: 100%;
  left: 0;
  min-width: 160px; /* inferred from screenshot */
  box-shadow: 0px 4px 8px rgba(0,0,0,0.2); /* inferred from screenshot */
  opacity: 0;
  visibility: hidden;
  transform: translateY(var(--spacing-2, 8px));
  transition: opacity var(--motion-duration-base, 0.2s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)),
              transform var(--motion-duration-base, 0.2s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.dropdown-menu.open {
  opacity: 1;
  visibility: visible;
  transform: translateY(0);
}

.dropdown-menu-item {
  color: var(--color-text-inverse, #ffffff);
  font-family: 'JetBrains Mono', monospace;
  font-size: 15px;
  padding: var(--spacing-2, 8px) var(--spacing-4, 16px);
  text-decoration: none;
  display: block;
  white-space: nowrap;
  transition: background-color var(--motion-duration-fast, 0.16s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.dropdown-menu-item:hover {
  background-color: var(--color-nav-hover-bg, rgba(255, 255, 255, 0.05));
}
```

### Links
Links are typically underlined and use the primary text color, with a subtle underline animation on hover.

#### Standard Link
Default text links, often underlined and using the primary text color.
```css
.link-standard {
  color: var(--color-text-primary, #222222);
  text-decoration: none;
  position: relative;
  transition: color var(--motion-duration-fast, 0.16s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.link-standard::after {
  content: '';
  position: absolute;
  width: 100%;
  transform: scaleX(0);
  height: 1px; /* inferred from screenshot */
  bottom: -2px; /* inferred from screenshot */
  left: 0;
  background-color: var(--color-primary, #03439b); /* inferred from screenshot */
  transform-origin: bottom right;
  transition: transform var(--motion-duration-link, 0.24s) var(--motion-easing-link, cubic-bezier(0.22, 1, 0.36, 1));
}

.link-standard:hover {
  color: var(--color-primary, #03439b); /* inferred from screenshot */
}

.link-standard:hover::after,
.link-standard:focus-visible::after {
  transform: scaleX(1);
  transform-origin: bottom left;
}

.link-standard:visited {
  color: var(--color-text-primary, #222222); /* inferred: visited links retain primary text color */
}
```

#### Secondary Link
Links used in less prominent areas, such as the footer, often with a more subtle hover effect.
```css
.link-secondary {
  color: var(--color-text-muted, #6b6b6b);
  text-decoration: none;
  transition: color var(--motion-duration-fast, 0.16s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.link-secondary:hover {
  color: var(--color-primary, #03439b); /* inferred from screenshot */
  text-decoration: underline; /* inferred from screenshot */
}

.link-secondary:visited {
  color: var(--color-text-muted, #6b6b6b); /* inferred: visited links retain muted text color */
}
```

### Badges
(none observed in source)

## 5. Layout Principles
-   **Spacing System**:
    -   Base unit: `4px`
    -   Scale: `[0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96]`
    -   Usage Context:
        -   `4px`: Smallest element spacing, e.g., icon to text.
        -   `8px`: Inline element separation, form field margins.
        -   `12px`: Padding inside small components, button text spacing.
        -   `16px`: Component-to-component spacing, paragraph margins.
        -   `20px`: List item spacing, minor vertical separation.
        -   `24px`: Card padding, vertical spacing between content blocks.
        -   `32px`: Section sub-element spacing, larger component margins.
        -   `40px`: Medium section padding, group separation.
        -   `48px`: Significant vertical content separation.
        -   `64px`: Major section padding, large block separation.
        -   `80px`: Hero section top/bottom padding.
        -   `96px`: Max section padding, hero content separation.
-   **Grid & Container** *(Suggested — not measured)*:
    _Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
    -   Max width: `1280px`
    -   Columns: `12`
    -   Gutter: `24px`
    -   Section Padding: `0 64px` (horizontal padding on desktop)
-   **Whitespace Philosophy**:
    Harmonic leverages generous whitespace, particularly vertical spacing, to create a sense of calm and precision. Large `64px` and `96px` gaps between major sections and content blocks provide visual breathing room, allowing complex information to be consumed without feeling overwhelmed. This ample spacing reinforces the minimalist aesthetic and focuses attention on the core content.
-   **Border Radius Scale**:
    -   `sm`: `2px` — Used for subtle rounding on cards, inputs, and minor UI elements.
    -   `md`: `6px` — (not observed extensively, but available)
    -   `lg`: `8px` — (not observed extensively, but available)
    -   `circle`: `50px` — Used for circular elements or avatars.
    -   `full`: `999px` — For pill-shaped elements or fully rounded corners.

## 6. Depth & Elevation
Harmonic's design is predominantly flat, relying on color and typography for hierarchy rather than complex shadows. Elevation is primarily managed through z-index for stacking context, with minimal visual depth cues.
-   **Background (z--10)**: `none` — Used for background elements that should appear beneath all content, like subtle grain overlays.
-   **Deep Background (z--5)**: `none` — For elements slightly above the absolute background but still below main content.
-   **Scrim (z--1)**: `none` — Used for overlays that slightly obscure background content without being fully opaque.
-   **Base Content (z-1)**: `none` — Standard content blocks and sections.
-   **Product Menu (z-10)**: `none` — Specific interactive menus that float above base content.
-   **Navigation (z-30)**: `none` — The main header navigation, ensuring it remains visible above all other page content.

**Shadow Philosophy**
The design system for Harmonic intentionally avoids prominent shadows, contributing to its flat, precise, and modern aesthetic. The focus is on clean lines and clear content presentation. Any perceived depth comes from color contrast, subtle background textures, and strategic use of z-index for layering, rather than traditional `box-shadow` properties.

## 7. Do's and Don'ts

### Do's
-   **Do** use `colors.primary` (`#03439b`) for all calls to action and interactive elements, ensuring a consistent brand presence.
-   **Do** pair `colors.text-primary` (`#222222`) on `colors.background-tint` (`#f7f7f7`); this measured ratio of 14.85 passes AAA.
-   **Do** ensure `colors.text-inverse` (`#ffffff`) is always used on `colors.primary` (`#03439b`) backgrounds, as its 9.21 ratio passes AAA.
-   **Do** apply `spacing.scale` values like `24px` for card padding and `64px` for major section breaks.
-   **Do** use `typography.display` (`96px`/`700`) for hero headlines and `typography.h1` (`56px`/`700`) for main section titles.
-   **Do** use `JetBrains Mono` for all code snippets and technical output, such as `typography.code-md` (`13px`/`20px`).
-   **Do** ensure all interactive elements, like the Primary Button, include a `transition:` property for smooth feedback.
-   **Do** use `border-radius.sm` (`2px`) for subtle rounding on cards and input fields, maintaining a clean edge.
-   **Do** implement the `link-standard` hover effect, which scales the underline from bottom right to bottom left.
-   **Do** use `colors.text-muted` (`#6b6b6b`) on `colors.background-tint` (`#f7f7f7`) only when a 4.97 ratio is acceptable, as it passes AA but not AAA.

### Don'ts
-   **Don't** use `colors.text-primary` (`#222222`) on `colors.background` (`#ffffff`) for any text smaller than 16px, as smaller text may fail AAA contrast.
-   **Don't** introduce custom spacing values; adhere strictly to the `spacing.scale` `[0, 4, 8, ..., 96]` for all layout and component spacing.
-   **Don't** use `Roboto` for code blocks; `JetBrains Mono` is reserved for technical content to maintain visual distinction.
-   **Don't** apply `box-shadow` to cards or containers; the design system emphasizes a flat aesthetic.
-   **Don't** use `colors.accent-cyan` (`#80ffff`) for body text on `colors.background` (`#ffffff`), as its contrast ratio would be too low.
-   **Don't** override the `0px` border-radius on `button-primary` and `button-secondary` components; their sharp edges are a brand characteristic.
-   **Don't** use `typography.h3` (`20px`/`400`) with a weight of 700; it should remain 400 for its intended supporting role.
-   **Don't** use `colors.dark-text-muted` (`#6b6b6b`) on `colors.dark-surface` (`#171717`) for essential information, as its contrast may be insufficient (inferred).
-   **Don't** place `button-tertiary` on `colors.background-tint` (`#f7f7f7`) without sufficient contrast against its `#222222` border.
-   **Don't** use `transition-duration: 0s` on interactive elements unless specifically for an `:active` state, to preserve smooth transitions.

## 8. Responsive Behavior *(Suggested — not measured)*
_Note: breakpoints below are industry-standard recommendations, not measurements from the source. Adjust to the brand's actual media queries when implementing._

-   **Suggested Breakpoints**:
    -   **Mobile Small** (~360px): Stack content vertically, reduce padding, simplify navigation.
    -   **Mobile Large** (~480px): Adjust text sizes, optimize image scaling, larger touch targets.
    -   **Tablet** (~768px): Two-column layouts, full navigation, larger typography scale.
    -   **Desktop** (~1024px): Standard multi-column grid, full desktop navigation.
    -   **Desktop Large** (~1440px): Wider content containers, increased whitespace for spacious feel.
-   **Touch Targets**:
    -   Ensure all interactive elements, like buttons and links, have a minimum touch target size of `44px` by `44px`.
    -   Maintain at least `8px` of clear space between touch targets to prevent accidental taps.
-   **Collapsing Strategy**:
    -   **Navigation**: Collapse main navigation links into a hamburger menu on screens below `1024px`; the "Try Aristotle" button remains visible.
    -   **Cards**: Stack `card` components vertically on mobile, transitioning from multi-column layouts.
    -   **Typography**: Scale `typography.display` and `typography.h1` down to smaller sizes on mobile (e.g., `56px` and `34px` respectively).
    -   **Padding**: Reduce horizontal section padding from `64px` to `24px` on smaller viewports.
    -   **Forms**: Form inputs should occupy full width on mobile, with labels stacked above fields.
    -   **Spacing**: Adjust `spacing.scale` values for vertical rhythm, using `24px` instead of `48px` or `64px` for section breaks on mobile.

## 9. Agent Prompt Guide
-   **Quick Color Reference**:
    -   primary: `#03439b`
    -   background: `#ffffff`
    -   background-tint: `#f7f7f7`
    -   text-primary: `#222222`
    -   text-muted: `#6b6b6b`
    -   text-inverse: `#ffffff`
    -   text-accent: `#03439b`
    -   accent-cyan: `#80ffff`
    -   border-light: `#ececec`
    -   dark-surface: `#171717`
    -   nav-hover-bg: `rgba(255, 255, 255, 0.05)`
-   **Iteration Guide**:
    1.  Always use `colors.primary` (`#03439b`) for main CTAs like the `button-primary`.
    2.  Set `typography.body` to `Roboto 18px 400` with `1.5` line-height for all paragraph text.
    3.  Utilize the `spacing.scale` values, prioritizing `16px`, `24px`, `32px`, and `64px` for common element and section separation.
    4.  Apply `border-radius.sm` (`2px`) to all interactive elements and `card` components.
    5.  Ensure `card` components use `colors.background-tint` (`#f7f7f7`) as their background.
    6.  Set `button-primary` height to `40px` (derived from `10px 16px` padding and `13px` font size) and `0px` border-radius.
    7.  Implement `input-text` `:focus` state with a `2px` `colors.primary` (`#03439b`) outline.
    8.  Navigation links should always use `JetBrains Mono 15px 400` and `colors.text-inverse` (`#ffffff`).
    9.  The design system is flat; avoid `box-shadow` for depth.
    10. Ensure `colors.text-primary` (`#222222`) on `colors.background` (`#ffffff`) passes AAA contrast for all text sizes.
    11. Implement `transition: background-color 0.16s cubic-bezier(0.4, 0, 0.2, 1)` for button hover states.
    12. On mobile, collapse the main navigation into a hamburger menu and stack content vertically.