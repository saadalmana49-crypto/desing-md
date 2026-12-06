---
name: Composio
url: https://composio.dev
colors:
  primary: '#0007cd'
  primary-hover: '#0009f0'
  primary-active: '#0005a8'
  accent-blue: '#51a2ff'
  accent-orange: '#c9604b'
  highlight-green: '#d4ff4a'
  highlight-green-dark: '#c9f53a'
  background-light: '#ffffff'
  background-tint: '#f6f6f6'
  background-dark: '#0f0f0f'
  surface-light: '#ffffff'
  surface-dark: '#1e1e1e'
  text-primary-light: '#0f0f0f'
  text-primary-dark: '#ffffff'
  text-muted-light: '#8e8e8e' # inferred from oklch(55.6% 0 0)
  text-muted-dark: '#8d867e'
  border-light: '#e5e5e5' # inferred from screenshot
  border-dark: '#2c2c2c'
  border-link-dark: '#f0f0f0' # inferred from oklch(94% 0 0)
typography:
  display:
    family: 'geistSans'
    size: 64px
    weight: 600
    line-height: 1.2
  h1:
    family: 'geistSans'
    size: 46px
    weight: 600
    line-height: 1.2
  h2:
    family: 'geistSans'
    size: 26px
    weight: 600
    line-height: 1.2
  body:
    family: 'geistSans'
    size: 16px
    weight: 400
    line-height: 1.5
  caption:
    family: 'geistSans'
    size: 14px
    weight: 400
    line-height: 1.5
  code:
    family: 'JetBrains Mono'
    size: 14px
    weight: 400
    line-height: 1.6
spacing:
  base: 4px
  scale: [4, 8, 12, 16, 20, 24, 32, 40, 48, 64]
radius:
  sm: 4px
  md: 8px
  lg: 10px
  xl: 18px
  full: 9999px
elevation:
  card: 'rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.1) 0px 1px 3px 0px, rgba(0, 0, 0, 0.1) 0px 1px 2px -1px'
  card-hover: 'rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.1) 0px 10px 15px -3px, rgba(0, 0, 0, 0.1) 0px 4px 6px -4px'
  inset-border-dark: 'oklab(1 0 5.96046e-8 / 0.22) 0px 1px 0px 0px inset, oklab(1 0 5.96046e-8 / 0.06) 0px 0px 0px 1px inset, oklab(0 none none / 0.45) 0px 30px 60px -20px'
motion:
  duration-fast: '0.15s'
  easing-standard: 'cubic-bezier(.4,0,1,1)'
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.text-primary-dark}'
    radius: '{radius.lg}'
    padding: '12px 24px'
  button-secondary:
    bg: 'transparent'
    text: '{colors.text-primary-dark}'
    border: '1px solid {colors.text-primary-dark}'
    radius: '{radius.lg}'
    padding: '12px 24px'
  button-ghost:
    bg: 'transparent'
    text: '{colors.text-primary-dark}'
    radius: '{radius.sm}'
    padding: '0px 8px'
  card:
    bg: '{colors.surface-light}'
    radius: '{radius.lg}'
    shadow: '{elevation.card}'
    border: '1px solid {colors.border-light}'
  input:
    bg: '{colors.background-light}'
    text: '{colors.text-primary-light}'
    border: '1px solid {colors.border-light}'
    radius: '{radius.md}'
    padding: '8px 12px'
  nav-link:
    text: '{colors.text-primary-dark}'
    padding: '8px 12px'
    font-size: '14px'
    font-weight: '400'
  link-standard:
    text: '{colors.accent-blue}'
    text-decoration: 'underline'
    underline-offset: '2px'
  badge-copy:
    bg: '{colors.background-light}'
    text: '{colors.text-primary-light}'
    radius: '{radius.lg}'
    padding: '0px 12px'
---

# Design System Inspired by Composio

## 1. Visual Theme & Atmosphere
Composio's design is characterized by a high-contrast aesthetic, primarily using a dark `#0f0f0f` background in its hero sections paired with crisp white `#ffffff` text and vibrant accents. The primary brand color, a deep blue `#0007cd`, is used for key calls-to-action, drawing immediate attention. Subtle gradients of blue, purple, and teal lines animate in the background of the hero, adding a dynamic, high-tech feel without distracting from the content. The layout emphasizes clean lines and ample negative space, particularly in the light sections, using a `geistSans` typeface for both headings and body text, complemented by `JetBrains Mono` for code snippets and technical labels.

The overall atmosphere is one of precision, innovation, and clarity, reflecting the platform's focus on AI integration. Components feature soft, consistent `10px` rounded corners and subtle shadows, which provide a sense of depth without heavy visual clutter. Interactive elements, such as navigation links and logos, incorporate subtle `opacity` and `transform: scale(1.2)` animations on hover, enhancing user engagement. The use of `cssAnimations` for elements like the logo loop further reinforces the dynamic and modern brand identity.

**Key Characteristics**:
*   High-contrast dark hero with dynamic blue/teal line animations.
*   Primary typeface `geistSans` for readability and modern appeal.
*   Accent blue `#0007cd` for critical interactive elements.
*   Consistent `10px` border-radius on cards and buttons.
*   Ample `24px` to `48px` vertical spacing for clear content separation.
*   Subtle `0.15s` `background-color` transitions on interactive elements.
*   `JetBrains Mono` provides a technical, code-friendly aesthetic.

## 2. Color Palette & Roles
Composio employs a focused color palette to establish clear hierarchy and brand identity, leveraging both dark and light themes.

-   **Primary**:
    -   `primary` (`#0007cd`) — The core brand blue, used for primary calls-to-action, key interactive elements, and brand recognition.
    -   `primary-hover` (`#0009f0`) — A slightly lighter shade of the primary blue, indicating interactive hover states.
    -   `primary-active` (`#0005a8`) — A darker, more saturated blue for active or pressed states.
-   **Accent Colors**:
    -   `accent-blue` (`#51a2ff`) — A brighter, lighter blue used for secondary highlights, links, and to draw attention to specific text elements.
    -   `accent-orange` (`#c9604b`) — A warm, earthy orange, used sparingly for specific brand elements or to denote a particular AI model like Claude.
    -   `highlight-green` (`#d4ff4a`) — A vibrant, almost neon green used for success indicators or to highlight code syntax in light mode.
    -   `highlight-green-dark` (`#c9f53a`) — A slightly desaturated version of the highlight green, used for success indicators in dark mode.
-   **Neutral Scale**:
    -   `background-light` (`#ffffff`) — The main background color for light-themed sections, providing a clean canvas.
    -   `background-tint` (`#f6f6f6`) — A very subtle light grey used for secondary background areas or to provide slight visual separation.
    -   `background-dark` (`#0f0f0f`) — The dominant background color for hero sections and dark-themed components, providing high contrast.
-   **Surface & Borders**:
    -   `surface-light` (`#ffffff`) — Used for card backgrounds and other elevated elements on light backgrounds.
    -   `surface-dark` (`#1e1e1e`) — Used for card backgrounds and other elevated elements on dark backgrounds.
    -   `border-light` (`#e5e5e5`) — A subtle light grey border for cards and inputs on light backgrounds.
    -   `border-dark` (`#2c2c2c`) — A darker grey border used for interactive elements and containers in dark mode.
    -   `border-link-dark` (`#f0f0f0`) — A very light grey border used for specific interactive elements like the "COMPOSIO" badge in the dark navigation.
-   **Text Colors**:
    -   `text-primary-light` (`#0f0f0f`) — The default text color for content on light backgrounds, ensuring high readability.
    -   `text-primary-dark` (`#ffffff`) — The default text color for content on dark backgrounds.
    -   `text-muted-light` (`#8e8e8e`) — A medium grey for secondary or less emphasized text on light backgrounds.
    -   `text-muted-dark` (`#8d867e`) — A medium grey for secondary or less emphasized text on dark backgrounds, often seen in terminal themes.

## 3. Typography Rules
-   **Font Family**:
    -   Primary: `'geistSans', ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans", sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji'`
    -   Monospace: `'JetBrains Mono', "JetBrains Mono Fallback", ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace`
-   **Hierarchy**:
    -   **Display**: `geistSans` `64px` `600` · line-height `1.2` · tracking `none` · Used for prominent hero headlines.
    -   **H1**: `geistSans` `46px` `600` · line-height `1.2` · tracking `none` · Main section titles.
    -   **H2**: `geistSans` `26px` `600` · line-height `1.2` · tracking `none` · Sub-section titles and prominent feature headers.
    -   **Body**: `geistSans` `16px` `400` · line-height `1.5` · tracking `none` · Standard paragraph text for readability.
    -   **Caption**: `geistSans` `14px` `400` · line-height `1.5` · tracking `none` · Smaller descriptive text, labels, and metadata.
    -   **Code/Mono**: `JetBrains Mono` `14px` `400` · line-height `1.6` · tracking `none` · Used for code blocks, terminal output, and technical labels.
-   **Principles**:
    -   **Modern Readability**: `geistSans` is consistently used across all primary text elements, ensuring a clean and modern reading experience with excellent legibility.
    -   **Technical Distinction**: `JetBrains Mono` is reserved for code, terminal interfaces, and small technical labels, clearly differentiating technical content from general prose.
    -   **Clear Hierarchy**: A robust typographic scale from `64px` display to `14px` caption ensures a clear visual hierarchy, guiding the user's eye through content.
    -   **Generous Line Height**: Body text maintains a `1.5` line height, promoting comfortable reading, especially in longer paragraphs.
    -   **Minimal Tracking**: Tracking is generally `normal`, preserving the intended character spacing of the chosen typefaces.

## 4. Component Stylings
Each component is designed with clear states and micro-interactions to enhance user feedback and experience.

### Buttons
Composio buttons feature distinct styles for primary actions, secondary actions, and navigation, all with smooth transitions.

#### Primary Button
The primary button, like "GET STARTED - FREE", is a solid brand blue with white text, signaling the most important action. On hover, its background subtly brightens, and on active, it darkens.
```css
.button-primary {
  background-color: var(--color-primary, #0007cd);
  color: var(--color-text-primary-dark, #ffffff);
  font-family: var(--typography-body-family, 'geistSans');
  font-size: 16px; /* inferred from screenshot */
  font-weight: 400; /* inferred from screenshot */
  padding: 12px 24px; /* inferred from screenshot */
  border: none;
  border-radius: var(--radius-lg, 10px);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(.4,0,1,1));
}

.button-primary:hover {
  background-color: var(--color-primary-hover, #0009f0);
}

.button-primary:active {
  background-color: var(--color-primary-active, #0005a8);
}

.button-primary:disabled {
  background-color: var(--color-text-muted-light, #8e8e8e); /* inferred from screenshot */
  color: var(--color-background-light, #ffffff); /* inferred from screenshot */
  cursor: not-allowed;
}
```

#### Secondary Button
The secondary button, such as "GET A DEMO", is outlined with white text, providing a clear but less emphatic call to action. On hover, its background fills with a subtle dark tint, and on active, it darkens further.
```css
.button-secondary {
  background-color: transparent;
  color: var(--color-text-primary-dark, #ffffff);
  font-family: var(--typography-body-family, 'geistSans');
  font-size: 16px; /* inferred from screenshot */
  font-weight: 400; /* inferred from screenshot */
  padding: 12px 24px; /* inferred from screenshot */
  border: 1px solid var(--color-text-primary-dark, #ffffff);
  border-radius: var(--radius-lg, 10px);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(.4,0,1,1)), border-color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(.4,0,1,1));
}

.button-secondary:hover {
  background-color: rgba(255, 255, 255, 0.1); /* inferred from screenshot */
  border-color: rgba(255, 255, 255, 0.8); /* inferred from screenshot */
}

.button-secondary:active {
  background-color: rgba(255, 255, 255, 0.2); /* inferred from screenshot */
}

.button-secondary:disabled {
  border-color: var(--color-text-muted-dark, #8d867e); /* inferred from screenshot */
  color: var(--color-text-muted-dark, #8d867e); /* inferred from screenshot */
  cursor: not-allowed;
}
```

#### Ghost Button
Ghost buttons, like the navigation items "PRODUCTS", are text-only, used for less prominent actions or navigation within a dark context. On hover, their text slightly brightens, and on active, it darkens.
```css
.button-ghost {
  background-color: transparent;
  color: var(--color-text-primary-dark, #ffffff);
  font-family: var(--typography-caption-family, 'geistSans');
  font-size: 14px;
  font-weight: 400;
  padding: 0px 8px;
  border: none;
  border-radius: var(--radius-sm, 4px);
  cursor: pointer;
  transition: color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(.4,0,1,1));
}

.button-ghost:hover {
  color: rgba(255, 255, 255, 0.8); /* inferred from screenshot */
}

.button-ghost:active {
  color: rgba(255, 255, 255, 0.6); /* inferred from screenshot */
}

.button-ghost:disabled {
  color: var(--color-text-muted-dark, #8d867e);
  cursor: not-allowed;
}
```

### Cards & Containers
Cards are used to group related content, featuring a subtle shadow and rounded corners. On hover, the shadow subtly expands, giving a sense of lift.

#### Standard Card
Standard cards appear on light backgrounds, encapsulating content with a clean white surface, a light border, and a subtle shadow.
```css
.card-standard {
  background-color: var(--color-surface-light, #ffffff);
  border: 1px solid var(--color-border-light, #e5e5e5);
  border-radius: var(--radius-lg, 10px);
  box-shadow: var(--elevation-card, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.1) 0px 1px 3px 0px, rgba(0, 0, 0, 0.1) 0px 1px 2px -1px);
  padding: var(--spacing-24, 24px); /* inferred from screenshot */
  transition: box-shadow var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(.4,0,1,1));
}

.card-standard:hover {
  box-shadow: var(--elevation-card-hover, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.1) 0px 10px 15px -3px, rgba(0, 0, 0, 0.1) 0px 4px 6px -4px);
}
```

### Inputs & Forms
Form elements are clean and functional, with clear focus states.

#### Text Input
Standard text inputs have a light background, a subtle border, and a distinct blue focus ring.
```css
.input-text {
  background-color: var(--color-background-light, #ffffff);
  color: var(--color-text-primary-light, #0f0f0f);
  font-family: var(--typography-body-family, 'geistSans');
  font-size: 16px; /* inferred from screenshot */
  font-weight: 400;
  padding: 8px 12px;
  border: 1px solid var(--color-border-light, #e5e5e5);
  border-radius: var(--radius-md, 8px);
  transition: border-color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(.4,0,1,1)), box-shadow var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(.4,0,1,1));
}

.input-text:focus {
  border-color: var(--color-primary, #0007cd);
  outline: 2px solid var(--color-primary, #0007cd); /* inferred from screenshot */
  outline-offset: 2px;
  box-shadow: 0 0 0 2px var(--color-primary, #0007cd); /* inferred from screenshot */
}

.input-text:disabled {
  background-color: var(--color-background-tint, #f6f6f6);
  color: var(--color-text-muted-light, #8e8e8e);
  border-color: var(--color-border-light, #e5e5e5);
  cursor: not-allowed;
}
```

#### Form Label
Form labels are simple and clear, using the primary text color.
```css
.form-label {
  color: var(--color-text-primary-light, #0f0f0f);
  font-family: var(--typography-body-family, 'geistSans');
  font-size: 16px;
  font-weight: 400;
  margin-bottom: var(--spacing-8, 8px); /* inferred from screenshot */
  display: block;
}
```

#### Checkbox/Radio
(none observed in source)

### Navigation
The top navigation bar provides clear access to key sections, with interactive links.

#### Top Navigation Bar
The main navigation bar is fixed at the top, featuring a dark background and white text, with a subtle border at the bottom.
```css
.nav-bar {
  background-color: var(--color-background-dark, #0f0f0f);
  color: var(--color-text-primary-dark, #ffffff);
  border-bottom: 1px solid rgba(255, 255, 255, 0.1); /* inferred from screenshot */
  padding: var(--spacing-16, 16px) var(--spacing-32, 32px); /* inferred from screenshot */
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 50; /* from elevation.zIndexValues */
}
```

#### Navigation Link
Navigation links are simple text, designed to be easily scannable and interactive. On hover, their opacity reduces slightly.
```css
.nav-link {
  color: var(--color-text-primary-dark, #ffffff);
  font-family: var(--typography-caption-family, 'geistSans');
  font-size: 14px;
  font-weight: 400;
  padding: 8px 12px;
  text-decoration: none;
  transition: opacity var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(.4,0,1,1));
}

.nav-link:hover {
  opacity: 0.8; /* from pseudoStates.hover */
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--color-primary, #0007cd); /* inferred from screenshot */
  font-weight: 500; /* inferred from screenshot */
}
```

#### Dropdown Menu
(none observed in source)

### Links
Links are distinguished by their accent blue color and underline, with a subtle hover effect.

#### Standard Link
Standard links are `accent-blue` and underlined, used within body text. On hover, their color slightly darkens.
```css
.link-standard {
  color: var(--color-accent-blue, #51a2ff);
  text-decoration: underline;
  text-underline-offset: 2px;
  transition: color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(.4,0,1,1));
}

.link-standard:hover {
  color: var(--color-primary, #0007cd); /* inferred from screenshot */
}

.link-standard:visited {
  color: var(--color-accent-blue, #51a2ff); /* inferred, standard link color */
}
```

#### Secondary Link
(none observed in source)

### Badges
Composio uses badges for specific labels, such as the "Copy prompt" button and the "COMPOSIO" label in the navigation.

#### Copy Prompt Badge
A small, rounded badge used for actions like copying text, featuring a light background and primary text.
```css
.badge-copy {
  background-color: var(--color-background-light, #ffffff);
  color: var(--color-text-primary-light, #0f0f0f);
  font-family: var(--typography-caption-family, 'geistSans');
  font-size: 14px;
  font-weight: 400;
  padding: 0px 12px;
  border: none;
  border-radius: var(--radius-lg, 10px);
  display: inline-flex;
  align-items: center;
  height: 28px; /* inferred from screenshot */
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(.4,0,1,1));
}

.badge-copy:hover {
  background-color: var(--color-background-tint, #f6f6f6); /* inferred from screenshot */
}

.badge-copy:active {
  background-color: var(--color-border-light, #e5e5e5); /* inferred from screenshot */
}
```

#### Navigation Label Badge
The "COMPOSIO" label in the navigation is a unique badge with a monospace font, a subtle border, and a small rounded corner.
```css
.badge-nav-label {
  background-color: transparent;
  color: var(--color-text-primary-dark, #ffffff);
  font-family: var(--typography-code-family, 'JetBrains Mono');
  font-size: 14px;
  font-weight: 400;
  padding: 4px 8px; /* inferred from screenshot */
  border: 1px solid var(--color-border-link-dark, #f0f0f0);
  border-radius: var(--radius-sm, 4px);
  display: inline-flex;
  align-items: center;
  gap: var(--spacing-8, 8px);
  transition: border-color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(.4,0,1,1));
}

.badge-nav-label:hover {
  border-color: var(--color-primary, #0007cd); /* inferred from screenshot */
}
```

## 5. Layout Principles
-   **Spacing System**:
    Base 4px → 4, 8, 12, 16, 20, 24, 32, 40, 48, 64
    -   `4px`: Smallest gaps, icon-to-text spacing.
    -   `8px`: Inline element spacing, small vertical gaps between text lines.
    -   `12px`: Padding for inputs, small button padding.
    -   `16px`: Component internal padding, list item spacing.
    -   `20px`: Moderate vertical spacing, between related content blocks.
    -   `24px`: Standard component padding, vertical spacing between card groups.
    -   `32px`: Sectional padding, spacing between major content blocks.
    -   `40px`: Larger section spacing.
    -   `48px`: Significant vertical separation between distinct sections.
    -   `64px`: Hero section padding, major content block separation.
-   **Grid & Container** _Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._:
    -   **Max Width**: `1280px` (inferred from screenshot)
    -   **Columns**: `12` (inferred from common practice)
    -   **Gutter**: `24px` (inferred from screenshot)
    -   **Section Padding**: `64px 0` (vertical padding, inferred from screenshot)
-   **Whitespace Philosophy**: Composio uses generous whitespace to create a sense of openness and focus, particularly evident in the hero section and between major content blocks. This ample negative space enhances readability and allows individual components to breathe, preventing visual clutter and guiding the user's attention to key elements.
-   **Border Radius Scale**:
    -   `sm`: `4px` — Used for small interactive elements, badges.
    -   `md`: `8px` — Standard for input fields and smaller containers.
    -   `lg`: `10px` — Prominent for buttons, cards, and main content blocks.
    -   `xl`: `18px` — Used for larger, more pronounced rounded elements.
    -   `full`: `9999px` — For perfectly circular or pill-shaped elements.

## 6. Depth & Elevation
Composio uses a subtle elevation system to indicate hierarchy and interactivity, primarily through shadows and z-index values.

-   **Background (z--10)**: `none` — Used for background elements that should appear behind the main content, such as hero section visual effects.
-   **Base (z-10)**: `var(--elevation-card, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.1) 0px 1px 3px 0px, rgba(0, 0, 0, 0.1) 0px 1px 2px -1px)` — Applied to standard cards and containers on a flat surface.
-   **Tooltip/Hover (z-20)**: `var(--elevation-card-hover, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.1) 0px 10px 15px -3px, rgba(0, 0, 0, 0.1) 0px 4px 6px -4px)` — Used for interactive elements like cards on hover, or small pop-up tooltips.
-   **Modal/Fixed Header (z-50)**: `none` (shadow is applied to the element itself, not a specific token) — Reserved for critical overlays like modals or the fixed top navigation bar.

**Shadow Philosophy**: Shadows are used sparingly and subtly to provide a sense of depth and hierarchy without being overly dramatic. The `card` shadow is a light, diffused effect, while the `card-hover` shadow is slightly more pronounced, indicating interactivity. Complex `inset-border-dark` shadows are used for specific UI elements like code blocks or terminal interfaces to create a distinct, layered appearance.

## 7. Do's and Don'ts

### Do's
-   **Do** use `geistSans` `64px` `600` for primary hero headlines, paired with `text-primary-dark` `#ffffff` on `background-dark` `#0f0f0f`.
-   **Do** ensure all primary calls-to-action utilize the `Primary Button` component with `background-color: #0007cd`.
-   **Do** maintain `24px` of vertical spacing between `Standard Card` components on light backgrounds.
-   **Do** use `JetBrains Mono` `14px` `400` for all code snippets and technical labels, ensuring a consistent code aesthetic.
-   **Do** apply `border-radius: 10px` to `Primary Button`, `Secondary Button`, and `Standard Card` components for visual consistency.
-   **Do** use `text-primary-light` `#0f0f0f` on `background-light` `#ffffff` for all body text; measured ratio 19.17 passes AAA.
-   **Do** provide a clear `2px` `outline-offset` and `outline-color: #0007cd` for `Text Input` `:focus` states.
-   **Do** use `accent-blue` `#51a2ff` for `Standard Link` text within paragraphs to highlight interactive elements.
-   **Do** ensure `Nav Link` elements have an `opacity` reduction to `0.8` on `:hover` for clear feedback.
-   **Do** use `background-tint` `#f6f6f6` for subtle background differentiation in light sections, providing visual texture.

### Don'ts
-   **Don't** use `accent-blue` `#51a2ff` text directly on `background-light` `#ffffff`; measured ratio 2.64 fails AA contrast.
-   **Don't** introduce custom spacing values; adhere strictly to the `4px` to `64px` spacing scale.
-   **Don't** use `JetBrains Mono` for general body text; reserve it exclusively for code and technical content.
-   **Don't** deviate from the `10px` `border-radius` for major interactive components like `Primary Button` and `Standard Card`.
-   **Don't** use shadows other than `elevation.card` or `elevation.card-hover` for standard UI elements.
-   **Don't** use `text-muted-light` `#8e8e8e` on `background-tint` `#f6f6f6` for critical information; the contrast may be insufficient (inferred).
-   **Don't** apply `text-decoration: none` to `Standard Link` elements; always maintain the `underline` for discoverability.
-   **Don't** use `background-dark` `#0f0f0f` for `Standard Card` elements; use `surface-light` `#ffffff` for light mode cards.
-   **Don't** use `font-weight: 600` for `Body` text; reserve it for `Display` and `H1` roles to maintain hierarchy.
-   **Don't** introduce new brand colors; stick to the defined `primary`, `accent-blue`, and `accent-orange` palette.

## 8. Responsive Behavior *(Suggested — not measured)*
_Note: breakpoints below are industry-standard recommendations, not measurements from the source. Adjust to the brand's actual media queries when implementing._

-   **Suggested Breakpoints**:
    -   **Mobile Small** (~375px): Stack primary navigation; scale down display typography.
    -   **Mobile Large** (~640px): Collapse secondary navigation into a hamburger menu.
    -   **Tablet** (~768px): Adjust grid columns from 12 to 8; increase touch target sizes.
    -   **Desktop** (~1024px): Standard 12-column layout; full navigation visible.
    -   **Desktop Large** (~1440px): Max container width applied; content centered.
-   **Touch Targets**:
    -   Minimum interactive element size should be `44px` by `44px` for optimal touch interaction.
    -   Maintain at least `12px` of clear space around all touch targets.
-   **Collapsing Strategy**:
    -   **Navigation**: Top navigation bar links collapse into a hamburger menu below `640px`.
    -   **Cards**: Multi-column `Standard Card` layouts stack vertically on mobile breakpoints.
    -   **Typography**: `Display` and `H1` font sizes scale down proportionally on `Mobile Large` (`64px` to `44px`, `46px` to `32px` respectively).
    -   **Padding**: Horizontal section padding reduces from `64px` to `24px` on mobile.
    -   **Forms**: `Text Input` fields expand to `100%` width within their containers on mobile.
    -   **Spacing**: Vertical spacing between major sections may reduce from `48px` to `32px` on smaller screens.

## 9. Agent Prompt Guide
-   **Quick Color Reference**:
    -   `primary`: `#0007cd`
    -   `primary-hover`: `#0009f0`
    -   `primary-active`: `#0005a8`
    -   `accent-blue`: `#51a2ff`
    -   `accent-orange`: `#c9604b`
    -   `highlight-green`: `#d4ff4a`
    -   `background-light`: `#ffffff`
    -   `background-dark`: `#0f0f0f`
    -   `surface-light`: `#ffffff`
    -   `text-primary-light`: `#0f0f0f`
    -   `text-primary-dark`: `#ffffff`
    -   `text-muted-light`: `#8e8e8e`
    -   `border-light`: `#e5e5e5`
    -   `border-dark`: `#2c2c2c`
-   **Iteration Guide**:
    1.  Always use `primary` `#0007cd` for main CTA backgrounds, with `text-primary-dark` `#ffffff` text.
    2.  Ensure `Display` type is `geistSans` `64px` `600` with `1.2` line-height.
    3.  Apply `border-radius: 10px` to all `Primary Button` and `Standard Card` components.
    4.  Utilize the `spacing` scale `[4, 8, 12, 16, 20, 24, 32, 40, 48, 64]` for all layout and component spacing.
    5.  `Standard Card` elements must use `elevation.card` shadow and `border-light` `#e5e5e5` border.
    6.  `Text Input` fields require a `1px solid border-light` and a `2px` `outline-color: primary` on `:focus`.
    7.  All interactive elements should include a `transition: property duration-fast easing-standard`.
    8.  `Nav Link` items must be `14px` `400` `geistSans` with `text-primary-dark` `#ffffff` and `opacity: 0.8` on `:hover`.
    9.  `Code` blocks must be `JetBrains Mono` `14px` `400` with `1.6` line-height.
    10. Ensure `text-primary-light` `#0f0f0f` on `background-light` `#ffffff` maintains AAA contrast.
    11. Implement `Primary Button` with `12px 24px` padding and `16px` font size.
    12. On mobile, `Display` text should scale down to `44px` to maintain readability within smaller viewports.