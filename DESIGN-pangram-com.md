---
name: Pangram
url: https://www.pangram.com
colors:
  primary: '#ff6106'
  background: '#ffffff'
  background-alt: '#f8f7f6'
  background-subtle: '#f3f3f3'
  text-primary: '#14201e'
  text-secondary: '#777777'
  text-dark-blue: '#2f3a56'
  text-inverse: '#ffffff'
  accent-green: '#15502e'
  accent-dark-green: '#1a4039'
  accent-yellow: '#ffe782'
  accent-purple: '#f4beff'
  accent-magenta: '#ad05a6'
  border: '#e2e8f0'
  focus-ring: 'rgba(59, 130, 246, 0.5)'
  shadow-ai-color: '#ff4d06'
  shadow-human-color: '#118d57'
  shadow-mixed-hover-color: '#ffab0077'
  shadow-mixed-thick-color: '#b77b01'
typography:
  display:
    family: 'headingFont'
    size: 56px
    weight: 400
    line-height: 1.2
  h1:
    family: 'headingFont'
    size: 36px
    weight: 400
    line-height: 1.2
  h2:
    family: 'headingFont'
    size: 30px
    weight: 400
    line-height: 1.2
  h3:
    family: 'headingFont'
    size: 24px
    weight: 400
    line-height: 1.2
  h4:
    family: 'IBM Plex Sans'
    size: 18px
    weight: 500
    line-height: 1.4
  body:
    family: 'IBM Plex Sans'
    size: 16px
    weight: 400
    line-height: 1.5
  body-small:
    family: 'IBM Plex Sans'
    size: 14px
    weight: 400
    line-height: 1.5
  caption:
    family: 'IBM Plex Sans'
    size: 12px
    weight: 400
    line-height: 1.5
  code:
    family: 'IBM Plex Mono'
    size: 14px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [4, 8, 12, 16, 20, 24, 32, 40, 48, 64]
radius:
  xs: 4px
  sm: 6px
  md: 8px
  lg: 10px
  xl: 12px
  full: 9999px
elevation:
  card-sm: 'rgba(0, 0, 0, 0.05) 0px 1px 2px 0px'
  card-lg: 'rgba(145, 158, 171, 0.16) 0px 8px 16px 0px'
  focus-ring: 'rgb(255, 255, 255) 0px 0px 0px 0px, rgba(59, 130, 246, 0.5) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px'
  shadow-ai: '0px 1px #ff4d06'
  shadow-ai-thick: '0px 2px #ff4d06'
  shadow-human: '1px 1px #118d57'
  shadow-mixed-hover: '0px 2px #ffab0077'
  shadow-mixed-thick: '0px 2px #b77b01'
motion:
  duration-fast: '0.15s'
  duration-base: '0.3s'
  duration-medium: '1s'
  duration-long: '2s'
  duration-extra-long: '3s'
  duration-marquee: '20s'
  easing-ease-out: 'ease-out'
  easing-linear: 'linear'
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.text-inverse}'
    radius: '{radius.sm}'
    padding: '8px 16px'
  button-secondary:
    bg: '{colors.background}'
    text: '{colors.text-primary}'
    border: '{colors.border}'
    radius: '{radius.sm}'
    padding: '8px 16px'
  card:
    bg: '{colors.background}'
    text: '{colors.text-primary}'
    radius: '{radius.md}'
    shadow: '{elevation.card-sm}'
  input:
    bg: '{colors.background}'
    text: '{colors.text-primary}'
    border: '{colors.border}'
    radius: '{radius.sm}'
    padding: '8px 12px'
---

# Design System Inspired by Pangram

## 1. Visual Theme & Atmosphere
Pangram employs a clean, functional aesthetic with playful and vibrant accents, creating an approachable yet authoritative feel. The primary background is a crisp `{colors.background}` white, often contrasted with sections featuring a subtle `{colors.background-alt}` off-white. Typography is dominated by a bold `headingFont` for display text, paired with the highly legible `IBM Plex Sans` for body content, set in `{colors.text-primary}` dark charcoal. Distinctive hand-drawn illustrations with a slightly isometric style and a vibrant, diverse palette of accent colors like `{colors.accent-yellow}` and `{colors.accent-purple}` are used to break up content and add visual interest.

The brand's identity is reinforced by the strategic use of `{colors.primary}` orange for primary calls-to-action, providing high contrast and clear visual guidance. Subtle CSS keyframe animations, such as `marquee` for scrolling text and `fadeIn` for content entry, add a dynamic layer without being distracting. The overall impression is one of modern reliability, balancing serious functionality with an engaging, user-friendly presentation.

**Key Characteristics**
-   Primary brand color: `{colors.primary}` orange for CTAs.
-   Clean backgrounds: `{colors.background}` and `{colors.background-alt}`.
-   Dual font system: `headingFont` for headlines, `IBM Plex Sans` for body.
-   Hand-drawn, colorful illustrations with soft shadows.
-   Ample whitespace with a `{spacing.base}` 4px grid.
-   Subtle CSS keyframe animations for dynamic content.
-   Rounded corners: `{radius.sm}` 6px and `{radius.md}` 8px are common.

## 2. Color Palette & Roles
Pangram's color palette balances a strong primary accent with a versatile neutral scale and a range of vibrant, illustrative hues.

-   **Primary**
    -   `primary` (`#ff6106`) — The main brand color, used for primary buttons, active states, and key highlights.
-   **Accent Colors**
    -   `accent-green` (`#15502e`) — Used for specific feature highlights and text accents, particularly in darker sections.
    -   `accent-dark-green` (`#1a4039`) — A deeper green, often seen as a background for inverse text.
    -   `accent-yellow` (`#ffe782`) — A soft, warm accent used in illustrations and subtle highlights.
    -   `accent-purple` (`#f4beff`) — A light, playful purple, frequently appearing in illustrations and as a text accent.
    -   `accent-magenta` (`#ad05a6`) — A vibrant magenta used for specific text highlights.
    -   `shadow-ai-color` (`#ff4d06`) — A distinct orange used for AI-related shadow effects.
    -   `shadow-human-color` (`#118d57`) — A deep green used for human-related shadow effects.
    -   `shadow-mixed-hover-color` (`#ffab0077`) — A translucent amber used for mixed AI/human hover states.
    -   `shadow-mixed-thick-color` (`#b77b01`) — A deep amber used for mixed AI/human thick shadow effects.
-   **Interactive**
    -   `focus-ring` (`rgba(59, 130, 246, 0.5)`) — A semi-transparent blue used for visual focus indicators.
-   **Neutral Scale**
    -   `text-primary` (`#14201e`) — The dominant dark charcoal color for most body text and headings.
    -   `text-secondary` (`#777777`) — A medium gray used for secondary text, captions, and muted information.
    -   `text-dark-blue` (`#2f3a56`) — A dark blue used for specific text elements, less frequent than primary text.
    -   `text-inverse` (`#ffffff`) — Pure white, used for text on primary colored backgrounds or dark surfaces.
-   **Surface & Borders**
    -   `background` (`#ffffff`) — The main page background color.
    -   `background-alt` (`#f8f7f6`) — A light, off-white background for sections and cards.
    -   `background-subtle` (`#f3f3f3`) — An even lighter gray, used for subtle distinctions in backgrounds.
    -   `border` (`#e2e8f0`) — A light gray used for borders on inputs, cards, and secondary buttons.

## 3. Typography Rules
-   **Font Family**:
    -   Primary Headings: `'headingFont'`, `ui-sans-serif`, `system-ui`, `sans-serif`
    -   Body Text: `'IBM Plex Sans'`, `ui-sans-serif`, `system-ui`, `sans-serif`
    -   Monospace: `'IBM Plex Mono'`, `monospace`
-   **Hierarchy**:
    -   **Display**: `headingFont` `56px` `400` · line-height `1.2` · tracking `none` · Used for hero headlines.
    -   **H1**: `headingFont` `36px` `400` · line-height `1.2` · tracking `none` · Major section titles.
    -   **H2**: `headingFont` `30px` `400` · line-height `1.2` · tracking `none` · Secondary section titles.
    -   **H3**: `headingFont` `24px` `400` · line-height `1.2` · tracking `none` · Sub-section headings.
    -   **H4**: `IBM Plex Sans` `18px` `500` · line-height `1.4` · tracking `none` · Card titles or emphasized text.
    -   **Body**: `IBM Plex Sans` `16px` `400` · line-height `1.5` · tracking `none` · Standard paragraph text.
    -   **Body Small**: `IBM Plex Sans` `14px` `400` · line-height `1.5` · tracking `none` · Smaller paragraph text or detailed descriptions.
    -   **Caption**: `IBM Plex Sans` `12px` `400` · line-height `1.5` · tracking `none` · Metadata, footnotes, or minor labels.
    -   **Code/Mono**: `IBM Plex Mono` `14px` `400` · line-height `1.5` · tracking `none` · Code snippets or technical terms.
-   **Principles**
    -   Headline impact is achieved through the unique `headingFont` and generous `56px` sizing, ensuring visual prominence for key messages.
    -   Readability for longer text blocks relies on `IBM Plex Sans` at `16px` with a `1.5` line-height, providing a clean and comfortable reading experience.
    -   Hierarchical distinction is maintained by varying font sizes and weights, with headings predominantly `400` weight and body text also `400`, but with `500` for emphasized elements like H4.
    -   A consistent line-height of `1.2` for all headings ensures tight vertical rhythm, while `1.5` for body text promotes legibility.

## 4. Component Stylings

### Buttons
Pangram utilizes distinct button styles to guide user interaction, each with clear visual feedback for interactive states and a subtle `transform` on active.

#### Primary Button
A prominent call-to-action button with a vibrant background and inverse text, indicating primary actions. On hover, the background darkens slightly, and on active, it scales down.
```css
.button-primary {
  background-color: var(--color-primary, #ff6106);
  color: var(--color-text-inverse, #ffffff);
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 16px;
  font-weight: 500;
  padding: 8px 16px;
  border: none;
  border-radius: var(--radius-sm, 6px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.3s) var(--motion-easing-ease-out, ease-out),
              transform var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, ease-out);
}

.button-primary:hover {
  background-color: #e65705; /* inferred from screenshot */
}

.button-primary:active {
  transform: scale(0.98); /* inferred from screenshot */
  background-color: #cc4d04; /* inferred from screenshot */
}

.button-primary:disabled {
  opacity: 0.5;
  cursor: default;
  background-color: var(--color-primary, #ff6106);
  transform: none;
}
```

#### Secondary Button
A outlined button for secondary actions, maintaining brand aesthetic while being less visually dominant than the primary button.
```css
.button-secondary {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #14201e);
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 16px;
  font-weight: 500;
  padding: 8px 16px;
  border: 1px solid var(--color-border, #e2e8f0);
  border-radius: var(--radius-sm, 6px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.3s) var(--motion-easing-ease-out, ease-out),
              border-color var(--motion-duration-base, 0.3s) var(--motion-easing-ease-out, ease-out),
              transform var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, ease-out);
}

.button-secondary:hover {
  background-color: var(--color-background-subtle, #f3f3f3); /* inferred from screenshot */
  border-color: var(--color-text-secondary, #777777); /* inferred from screenshot */
}

.button-secondary:active {
  transform: scale(0.98); /* inferred from screenshot */
  background-color: var(--color-background-alt, #f8f7f6); /* inferred from screenshot */
}

.button-secondary:disabled {
  opacity: 0.5;
  cursor: default;
  background-color: var(--color-background, #ffffff);
  border-color: var(--color-border, #e2e8f0);
  transform: none;
}
```

#### Ghost Button
A text-only button for tertiary actions or navigation, with minimal styling.
```css
.button-ghost {
  background-color: transparent;
  color: var(--color-text-primary, #14201e);
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 16px;
  font-weight: 400;
  padding: 8px 10px; /* Extracted from button data */
  border: none;
  border-radius: var(--radius-sm, 6px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.3s) var(--motion-easing-ease-out, ease-out),
              color var(--motion-duration-base, 0.3s) var(--motion-easing-ease-out, ease-out);
}

.button-ghost:hover {
  background-color: var(--color-background-subtle, #f3f3f3); /* inferred from screenshot */
  color: var(--color-text-primary, #14201e);
}

.button-ghost:active {
  background-color: var(--color-background-alt, #f8f7f6); /* inferred from screenshot */
  color: var(--color-text-primary, #14201e);
}

.button-ghost:disabled {
  opacity: 0.5;
  cursor: default;
  background-color: transparent;
  color: var(--color-text-primary, #14201e);
}
```

### Cards & Containers
Cards are used to group related content, featuring a subtle shadow and rounded corners. On hover, the shadow subtly expands to indicate interactivity.

#### Standard Card
A versatile container for content, with a light background and a soft shadow.
```css
.card {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #14201e);
  padding: var(--spacing-4xl, 40px); /* inferred from screenshot */
  border: 1px solid var(--color-border, #e2e8f0); /* inferred from screenshot */
  border-radius: var(--radius-md, 8px);
  box-shadow: var(--elevation-card-sm, rgba(0, 0, 0, 0.05) 0px 1px 2px 0px);
  transition: box-shadow var(--motion-duration-base, 0.3s) var(--motion-easing-ease-out, ease-out);
}

.card:hover {
  box-shadow: var(--elevation-card-lg, rgba(145, 158, 171, 0.16) 0px 8px 16px 0px);
}
```

### Inputs & Forms
Form elements are clean and functional, with clear visual states for focus and disability.

#### Text Input
A standard text input field with a light background and border, providing a clear focus ring on interaction.
```css
.input-text {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #14201e);
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 16px;
  font-weight: 400;
  padding: 8px 12px; /* inferred from screenshot */
  border: 1px solid var(--color-border, #e2e8f0);
  border-radius: var(--radius-sm, 6px);
  transition: border-color var(--motion-duration-base, 0.3s) var(--motion-easing-ease-out, ease-out),
              box-shadow var(--motion-duration-base, 0.3s) var(--motion-easing-ease-out, ease-out);
}

.input-text:focus {
  outline: none;
  border-color: var(--color-focus-ring, rgba(59, 130, 246, 0.5));
  box-shadow: var(--elevation-focus-ring, rgb(255, 255, 255) 0px 0px 0px 0px, rgba(59, 130, 246, 0.5) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px);
}

.input-text:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  background-color: var(--color-background-subtle, #f3f3f3); /* inferred from screenshot */
}
```

#### Form Label
Standard label for form fields.
```css
.form-label {
  color: var(--color-text-primary, #14201e);
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 14px;
  font-weight: 500; /* inferred from screenshot */
  line-height: 1.5;
  margin-bottom: var(--spacing-xs, 4px);
  display: block;
}
```

#### Checkbox/Radio
Custom styled checkboxes and radio buttons (inferred minimal styling for consistency).
```css
.checkbox, .radio {
  appearance: none;
  width: 16px; /* inferred from screenshot */
  height: 16px; /* inferred from screenshot */
  border: 1px solid var(--color-border, #e2e8f0);
  border-radius: var(--radius-xs, 4px); /* square for checkbox, full for radio */
  background-color: var(--color-background, #ffffff);
  cursor: pointer;
  vertical-align: middle;
  transition: background-color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, ease-out),
              border-color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, ease-out);
}

.radio {
  border-radius: var(--radius-full, 9999px);
}

.checkbox:checked, .radio:checked {
  background-color: var(--color-primary, #ff6106);
  border-color: var(--color-primary, #ff6106);
}

.checkbox:focus, .radio:focus {
  outline: none;
  box-shadow: 0 0 0 2px var(--color-focus-ring, rgba(59, 130, 246, 0.5)); /* inferred from screenshot */
}

.checkbox:disabled, .radio:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
```

### Navigation
The navigation system is clean and uses ghost buttons for primary links, with a distinct primary button for key actions.

#### Top Navigation Bar
The main navigation bar is a clean, fixed element at the top, providing global access.
```css
.nav-bar {
  background-color: var(--color-background, #ffffff);
  border-bottom: 1px solid var(--color-border, #e2e8f0); /* inferred from screenshot */
  padding: var(--spacing-lg, 16px) var(--spacing-4xl, 40px); /* inferred from screenshot */
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: sticky;
  top: 0;
  z-index: 10;
}
```

#### Navigation Link
Individual links within the navigation, styled as ghost buttons.
```css
.nav-link {
  color: var(--color-text-primary, #14201e);
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 16px;
  font-weight: 400;
  padding: 8px 10px; /* Extracted from button data */
  text-decoration: none;
  border-radius: var(--radius-sm, 6px);
  transition: background-color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, ease-out),
              color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, ease-out);
}

.nav-link:hover {
  background-color: var(--color-background-subtle, #f3f3f3); /* inferred from screenshot */
  color: var(--color-text-primary, #14201e);
}

.nav-link.active,
.nav-link[aria-current="page"] {
  background-color: var(--color-background-alt, #f8f7f6); /* inferred from screenshot */
  color: var(--color-text-primary, #14201e);
  font-weight: 500; /* inferred from screenshot */
}

.nav-link:visited {
  color: var(--color-text-primary, #14201e); /* Links remain primary text color after visit */
}
```

#### Dropdown Menu
A contextual menu that appears on hover or click, typically for nested navigation.
```css
.dropdown-menu {
  background-color: var(--color-background, #ffffff);
  border: 1px solid var(--color-border, #e2e8f0);
  border-radius: var(--radius-md, 8px);
  box-shadow: var(--elevation-card-sm, rgba(0, 0, 0, 0.05) 0px 1px 2px 0px);
  padding: var(--spacing-sm, 8px) 0;
  min-width: 180px; /* inferred from screenshot */
  z-index: 20; /* inferred from screenshot */
  transition: opacity var(--motion-duration-base, 0.3s) var(--motion-easing-ease-out, ease-out),
              transform var(--motion-duration-base, 0.3s) var(--motion-easing-ease-out, ease-out);
}

.dropdown-menu-item {
  color: var(--color-text-primary, #14201e);
  font-family: 'IBM Plex Sans', sans-serif;
  font-size: 16px;
  font-weight: 400;
  padding: var(--spacing-sm, 8px) var(--spacing-md, 12px);
  text-decoration: none;
  display: block;
  transition: background-color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, ease-out);
}

.dropdown-menu-item:hover {
  background-color: var(--color-background-subtle, #f3f3f3);
  color: var(--color-text-primary, #14201e);
}
```

### Links
Standard text links are underlined and change color on hover.

#### Standard Link
A typical inline text link.
```css
.link-standard {
  color: var(--color-text-primary, #14201e); /* inferred from screenshot, often dark text */
  text-decoration: underline;
  transition: color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, ease-out);
}

.link-standard:hover {
  color: var(--color-primary, #ff6106);
  text-decoration: underline; /* inferred from screenshot */
}

.link-standard:visited {
  color: var(--color-text-dark-blue, #2f3a56); /* inferred from screenshot */
}
```

#### Secondary Link
A less prominent link, often used for "read more" or supplementary information.
```css
.link-secondary {
  color: var(--color-text-secondary, #777777);
  text-decoration: none;
  transition: color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, ease-out),
              text-decoration var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, ease-out);
}

.link-secondary:hover {
  color: var(--color-primary, #ff6106); /* inferred from screenshot */
  text-decoration: underline;
}

.link-secondary:visited {
  color: var(--color-text-secondary, #777777); /* inferred from screenshot */
}
```

### Badges
(none observed in source)

## 5. Layout Principles
-   **Spacing System**: Pangram uses a `4px` base unit for a consistent and flexible spacing system.
    -   Base `4px` → `[4, 8, 12, 16, 20, 24, 32, 40, 48, 64]`
    -   `xs` (`4px`): Smallest inline spacing, spacing between icons and text.
    -   `sm` (`8px`): Spacing for small elements, internal padding in compact components.
    -   `md` (`12px`): Standard internal padding for inputs and buttons.
    -   `lg` (`16px`): Vertical spacing between small content blocks, padding for navigation items.
    -   `xl` (`20px`): Moderate spacing for lists or grouped items.
    -   `2xl` (`24px`): Default vertical spacing between components, card internal padding.
    -   `3xl` (`32px`): Larger spacing between major content sections.
    -   `4xl` (`40px`): Section padding, significant horizontal spacing.
    -   `5xl` (`48px`): Large vertical separation between distinct content areas.
    -   `6xl` (`64px`): Maximum padding for hero sections and major content blocks.
-   **Grid & Container**:
    -   Max width: `1280px` (inferred from screenshot)
    -   Columns: `12` (inferred from screenshot)
    -   Gutter: `24px` (inferred from screenshot)
    -   Section Padding: `40px 64px` (horizontal padding `4xl`, vertical `6xl` for hero sections)
-   **Whitespace Philosophy**: Pangram leverages generous whitespace, particularly vertical spacing, to create a sense of openness and reduce visual clutter. This approach emphasizes content hierarchy, allowing elements like headlines and illustrations to breathe and stand out. Content blocks are clearly separated by `32px` to `64px` of vertical space, contributing to a clean and organized layout.
-   **Border Radius Scale**:
    -   `xs` (`4px`): Smallest radius, used for checkboxes or tight elements.
    -   `sm` (`6px`): Standard radius for buttons and input fields.
    -   `md` (`8px`): Default radius for cards and larger containers.
    -   `lg` (`10px`): Slightly larger radius for specific UI elements.
    -   `xl` (`12px`): Larger radius for prominent cards or containers.
    -   `full` (`9999px`): Used for pill-shaped elements or avatars.

## 6. Depth & Elevation
Pangram uses shadows subtly to indicate interactivity and hierarchy, with distinct shadow styles for different interactive elements and a clear z-index ladder.

-   **Flat (z-0)**: `none` — Default state for most background elements.
-   **Interactive (z-1)**: `var(--elevation-card-sm, rgba(0, 0, 0, 0.05) 0px 1px 2px 0px)` — Used for standard cards and interactive elements in their resting state.
-   **Hover (z-2)**: `var(--elevation-card-lg, rgba(145, 158, 171, 0.16) 0px 8px 16px 0px)` — Applied to cards and interactive components on hover to indicate elevated focus.
-   **Focus Ring (z-3)**: `var(--elevation-focus-ring, rgb(255, 255, 255) 0px 0px 0px 0px, rgba(59, 130, 246, 0.5) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px)` — Visible outline for keyboard focusable elements.
-   **Dropdown/Tooltip (z-10)**: `var(--elevation-card-sm)` (inferred) — Used for dropdown menus, tooltips, and cookie banners.
-   **Sticky Header (z-20)**: `none` (with `border-bottom`) — Used for the main navigation bar when sticky.

**Shadow Philosophy**
Shadows are employed sparingly to add a subtle sense of depth and hierarchy, primarily indicating interactive states or grouping content. The `card-sm` shadow provides a soft lift for static elements, while the `card-lg` shadow on hover creates a more pronounced visual feedback. Unique, colored shadows like `shadow-ai` and `shadow-human` are used for specific content types, adding thematic visual cues. Focus rings ensure accessibility by providing clear visual indicators for keyboard navigation.

## 7. Do's and Don'ts

### Do's
-   Always use `{colors.primary}` (`#ff6106`) for the Primary Button background to ensure high visibility.
-   Pair `headingFont` at `56px` with `IBM Plex Sans` at `16px` for hero sections to maintain typographic hierarchy.
-   Apply `border-radius: {radius.md}` (`8px`) to all Cards for a consistent soft-edged aesthetic.
-   Ensure all interactive elements, like Inputs, display a `focus-ring` using `rgba(59, 130, 246, 0.5)` on `:focus`.
-   Separate major content blocks with at least `{spacing.3xl}` (`32px`) of vertical spacing.
-   Use `{colors.text-primary}` (`#14201e`) for body text on `{colors.background-alt}` (`#f8f7f6`); measured ratio 15.64, passes AAA.
-   Utilize the `card-lg` shadow (`rgba(145, 158, 171, 0.16) 0px 8px 16px 0px`) for Card `:hover` states.
-   Maintain `font-weight: 500` for the Secondary Button text to give it subtle emphasis.
-   Use `{colors.text-inverse}` (`#ffffff`) on `{colors.accent-dark-green}` (`#1a4039`); measured ratio 11.44, passes AAA.
-   Apply `border: 1px solid {colors.border}` (`#e2e8f0`) to Text Inputs in their default state.

### Don'ts
-   Do not use `{colors.primary}` (`#ff6106`) for body text on `{colors.background-alt}` (`#f8f7f6`); measured ratio 2.82, fails AA.
-   Avoid using `font-weight: 700` for any body text; reserve it for specific display elements if needed.
-   Do not introduce spacing values outside the `{spacing.scale}` `[4, 8, 12, 16, 20, 24, 32, 40, 48, 64]` system.
-   Never use `{colors.text-secondary}` (`#777777`) for small text on `{colors.background-alt}` (`#f8f7f6`); measured ratio 4.19, only passes AA-large.
-   Do not apply shadows to the Top Navigation Bar; use `border-bottom: 1px solid {colors.border}` instead.
-   Avoid using `border-radius: {radius.full}` (`9999px`) on standard Cards or Inputs.
-   Do not change the `text-decoration` of a Standard Link on hover; only change its color to `{colors.primary}`.
-   Do not use `opacity: 1` for disabled states; always use `opacity: 0.5` or `0.3`.
-   Avoid mixing `headingFont` with `IBM Plex Mono` for general UI elements.
-   Do not use `{colors.accent-purple}` (`#f4beff`) as a primary text color.

## 8. Responsive Behavior
Note: breakpoints below are derived from the source's actual media queries.

-   **Suggested Breakpoints**:
    -   **Mobile Small** (~420px): Adjust card padding to `24px`; stack navigation links vertically.
    -   **Mobile Large** (~640px): Realign two-column layouts to single column; increase body font size to `16px`.
    -   **Tablet** (~768px): Navigation typically collapses into a hamburger menu; adjust larger typography to `30px`.
    -   **Desktop** (~1024px): Standard desktop layout; reintroduce multi-column grids.
    -   **Desktop Large** (~1280px): Maximize content width; expand section padding to `64px`.
-   **Touch Targets**:
    -   Maintain a minimum touch target size of `44px` by `44px` for all interactive elements (inferred from best practices).
    -   Ensure at least `8px` of clear space around touch targets to prevent accidental taps (inferred from best practices).
-   **Collapsing Strategy**:
    -   **Navigation**: The main navigation bar (`.nav-bar`) collapses into a hamburger menu icon below `768px`.
    -   **Cards**: Cards (`.card`) stack vertically on mobile breakpoints, maintaining their internal padding.
    -   **Typography**: Display headlines (`.display`) scale down to `36px` on mobile, while body text remains `16px`.
    -   **Padding**: Horizontal section padding reduces from `40px` to `24px` on smaller screens.
    -   **Forms**: Form inputs (`.input-text`) maintain full width, with labels stacking above them.
    -   **Spacing**: Vertical spacing between major sections reduces from `64px` to `32px` on mobile.

## 9. Agent Prompt Guide
-   **Quick Color Reference**
    -   `primary`: `#ff6106`
    -   `background`: `#ffffff`
    -   `background-alt`: `#f8f7f6`
    -   `background-subtle`: `#f3f3f3`
    -   `text-primary`: `#14201e`
    -   `text-secondary`: `#777777`
    -   `text-dark-blue`: `#2f3a56`
    -   `text-inverse`: `#ffffff`
    -   `accent-green`: `#15502e`
    -   `accent-dark-green`: `#1a4039`
    -   `accent-yellow`: `#ffe782`
    -   `accent-purple`: `#f4beff`
    -   `accent-magenta`: `#ad05a6`
    -   `border`: `#e2e8f0`
    -   `focus-ring`: `rgba(59, 130, 246, 0.5)`
    -   `shadow-ai-color`: `#ff4d06`
    -   `shadow-human-color`: `#118d57`
    -   `shadow-mixed-hover-color`: `#ffab0077`
    -   `shadow-mixed-thick-color`: `#b77b01`
-   **Iteration Guide**:
    1.  Always use the Primary Button (`.button-primary`) for main calls-to-action with `{colors.primary}` background.
    2.  Ensure all display typography uses `headingFont` with `font-weight: 400`.
    3.  Apply `{spacing.base}` (`4px`) as the smallest unit in all spacing decisions.
    4.  Use `{radius.md}` (`8px`) for default card and container border-radius.
    5.  Set default button height via `padding: 8px 16px` for primary and secondary variants.
    6.  Implement `:focus` states for inputs with `box-shadow: var(--elevation-focus-ring)`.
    7.  Navigation links (`.nav-link`) should use `background-color: var(--color-background-subtle, #f3f3f3)` on hover.
    8.  Cards (`.card`) must transition to `box-shadow: var(--elevation-card-lg)` on hover.
    9.  Ensure body text (`.body`) on `{colors.background-alt}` (`#f8f7f6`) uses `{colors.text-primary}` (`#14201e`) for AAA contrast.
    10. Implement `transition: background-color var(--motion-duration-base, 0.3s) var(--motion-easing-ease-out, ease-out)` for all interactive background changes.
    11. Use `transform: scale(0.98)` on button `:active` states with `var(--motion-duration-fast, 0.15s)`.
    12. On mobile, collapse navigation links into a hamburger menu below `768px` viewport width.