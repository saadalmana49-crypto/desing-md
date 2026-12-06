---
name: Profound
url: https://www.tryprofound.com/
colors:
  primary: '#5dabff'
  primary-dark: '#08379b'
  primary-green: '#05df72'
  background: '#000000'
  surface: '#141416'
  surface-secondary: '#1a1a1c'
  surface-tertiary: '#333333'
  text-inverse: '#edf2f5'
  text-primary: '#222222'
  text-muted: '#828282'
  text-subtle: '#9f9f9f'
  text-disabled: '#505050'
  border-subtle: '#232323'
  button-primary-bg: '#ffffff'
  button-primary-text: '#222222'
  button-primary-hover-bg: '#cdcdcd'
  button-secondary-bg: '#1a1a1c'
  button-secondary-text: '#edf2f5'
  button-secondary-hover-bg: '#232323'
  button-ghost-text: '#828282'
  button-ghost-hover-text: '#edf2f5'
  input-border: '#232323'
  input-focus-border: '#5dabff'
  cookie-category-hover-bg: '#e9eff4'
  cookie-category-hover-bg-dark: '#242c31'
typography:
  family: 'interVariable, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, Cantarell, "Open Sans", "Helvetica Neue", sans-serif'
  display:
    family: 'interVariable'
    size: 56px
    weight: 600
    line-height: 1.2
  heading1:
    family: 'interVariable'
    size: 48px
    weight: 600
    line-height: 1.2
  heading2:
    family: 'interVariable'
    size: 32px
    weight: 600
    line-height: 1.2
  heading3:
    family: 'interVariable'
    size: 24px
    weight: 600
    line-height: 1.2
  body:
    family: 'interVariable'
    size: 18px
    weight: 400
    line-height: 1.5
  caption:
    family: 'interVariable'
    size: 14px
    weight: 400
    line-height: 1.5
  small:
    family: 'interVariable'
    size: 13px
    weight: 400
    line-height: 1.5
  mono:
    family: 'ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace'
    size: 16px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64]
radius:
  sm: 4px
  md: 8px
  lg: 16px
  full: 9999px
elevation:
  focus-ring: 'rgba(51, 51, 51, 1) 0px 0px 0px 1px'
  card: 'rgba(0, 0, 0, 0) 0px 1px 2px 0px, rgba(0, 0, 0, 0) 0px 2px 4px 0px, rgb(43, 43, 47) 0px 0px 0px 1px'
  interactive-accent-ring: 'rgb(5, 223, 114) 0px 0px 0px 1px'
  dropdown: 'rgba(0, 0, 0, 0.59) 0px 17.79px 38.916px 0px'
  inner-glow: 'rgba(255, 255, 255, 0.02) 0px -1.24px 4.266px 0px inset, rgba(255, 255, 255, 0.2) 0px 0px 19.97px 0px inset'
components:
  button-primary:
    bg: '{colors.button-primary-bg}'
    text: '{colors.button-primary-text}'
    radius: '{radius.md}'
    padding: '8px 16px'
  button-secondary:
    bg: '{colors.button-secondary-bg}'
    text: '{colors.button-secondary-text}'
    radius: '{radius.sm}'
    padding: '8px 12px'
  card:
    bg: '{colors.surface}'
    radius: '{radius.md}'
    shadow: '{elevation.card}'
  input:
    bg: '{colors.surface-secondary}'
    text: '{colors.text-inverse}'
    border: '{colors.input-border}'
    radius: '{radius.sm}'
motion:
  duration-fast: '0.15s'
  duration-base: '0.25s'
  easing-standard: 'cubic-bezier(0.25, 0.46, 0.45, 0.94)'
layout:
  breakpoints:
    mobile: 640px
---

# Design System Inspired by Profound

## 1. Visual Theme & Atmosphere
Profound's design system cultivates a sophisticated, data-centric atmosphere through a predominantly dark interface, utilizing `#000000` as its primary background and `#141416` for surface elements. This dark canvas accentuates key information and interactive elements, which are highlighted with vibrant accent colors like `#5dabff` (blue) and `#05df72` (green). Typography, primarily set in `interVariable` with weights of 400, 500, and 600, ensures clarity and a modern feel, particularly for display text at `56px`. The overall aesthetic is clean and precise, with subtle rounded corners (`8px`) and minimal, yet impactful, shadow effects that provide depth without distraction.

The brand's visual identity is strongly tied to its data visualization and AI-driven workflow diagrams, which feature line-based iconography and glowing accents. Motion is subtly integrated through CSS animations such as `content-fade-in` and `cursor-float`, enhancing interactivity without overwhelming the user. The interplay of dark backgrounds, crisp typography, and strategic color accents creates an environment that feels both professional and approachable, effectively conveying the platform's advanced capabilities in AI search optimization.

**Key Characteristics**
-   Deep dark backgrounds (`#000000`, `#141416`).
-   Vibrant accent colors: `#5dabff` (blue) and `#05df72` (green).
-   `interVariable` font for all text, emphasizing clarity.
-   Subtle `8px` rounded corners on cards and buttons.
-   Minimalist line iconography with accent colors.
-   Data flow diagrams as a signature visual element.
-   CSS animations for subtle interactive feedback.

## 2. Color Palette & Roles
Profound's color palette is built around a dark theme, using a range of dark grays for backgrounds and surfaces, contrasted with bright text and strategic accent hues.

-   **Primary**
    -   `primary` (`#5dabff`) — The main interactive blue, used for links, active states, and key highlights.
    -   `primary-dark` (`#08379b`) — A deeper blue, potentially for hover states or subtle brand elements.
    -   `primary-green` (`#05df72`) — A vibrant green used for success indicators, positive metrics, and interactive accents.

-   **Neutral Scale**
    -   `background` (`#000000`) — The dominant background color for the entire application.
    -   `surface` (`#141416`) — Used for cards, sections, and distinct content blocks on the main background.
    -   `surface-secondary` (`#1a1a1c`) — A slightly darker surface, used for input fields and nested containers.
    -   `surface-tertiary` (`#333333`) — A muted dark gray, used for less prominent backgrounds like the cookie consent banner.
    -   `background-light` (`#ffffff`) — Used for primary button backgrounds and sometimes as an alternative text-inverse color.

-   **Text Colors**
    -   `text-inverse` (`#edf2f5`) — The primary text color used on dark backgrounds for readability.
    -   `text-primary` (`#222222`) — The primary text color used on light backgrounds, such as on primary buttons.
    -   `text-muted` (`#828282`) — Secondary text color for descriptions, labels, and less emphasized content.
    -   `text-subtle` (`#9f9f9f`) — Tertiary text color, used for hints or very subtle information.
    -   `text-disabled` (`#505050`) — Used for disabled states or extremely subtle, non-critical text.

-   **Borders & Interaction States**
    -   `border-subtle` (`#232323`) — A dark, subtle border color for separating elements or providing structure on dark surfaces.
    -   `button-primary-bg` (`#ffffff`) — Background for the main call-to-action buttons.
    -   `button-primary-text` (`#222222`) — Text color for primary buttons.
    -   `button-primary-hover-bg` (`#cdcdcd`) — Hover background for primary buttons.
    -   `button-secondary-bg` (`#1a1a1c`) — Background for secondary dark-themed buttons.
    -   `button-secondary-text` (`#edf2f5`) — Text color for secondary dark-themed buttons.
    -   `button-secondary-hover-bg` (`#232323`) — Hover background for secondary dark-themed buttons.
    -   `button-ghost-text` (`#828282`) — Text color for ghost buttons, often in navigation.
    -   `button-ghost-hover-text` (`#edf2f5`) — Hover text color for ghost buttons.
    -   `input-border` (`#232323`) — Default border color for input fields.
    -   `input-focus-border` (`#5dabff`) — Border color for input fields when focused.
    -   `cookie-category-hover-bg` (`#e9eff4`) — Hover background for cookie category blocks in light mode (cookie banner).
    -   `cookie-category-hover-bg-dark` (`#242c31`) — Hover background for cookie category blocks in dark mode (cookie banner).

## 3. Typography Rules
-   **Font Family**: `interVariable, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, Cantarell, "Open Sans", "Helvetica Neue", sans-serif`
-   **Hierarchy**:
    -   **Display**: `interVariable` `56px` `600` · line-height `1.2` · tracking `none` · Used for prominent hero headlines.
    -   **H1**: `interVariable` `48px` `600` · line-height `1.2` · tracking `none` · Main section titles.
    -   **H2**: `interVariable` `32px` `600` · line-height `1.2` · tracking `none` · Sub-section headings.
    -   **H3**: `interVariable` `24px` `600` · line-height `1.2` · tracking `none` · Card titles and prominent labels.
    -   **Body**: `interVariable` `18px` `400` · line-height `1.5` · tracking `none` · Standard paragraph text for readability.
    -   **Caption**: `interVariable` `14px` `400` · line-height `1.5` · tracking `none` · Secondary information, metadata, and small labels.
    -   **Small**: `interVariable` `13px` `400` · line-height `1.5` · tracking `none` · Very fine print or supplemental details.
    -   **Code/Mono**: `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace` `16px` `400` · line-height `1.5` · tracking `none` · Used for code snippets or fixed-width data.
-   **Principles**
    -   **Clarity First**: Prioritize legibility on dark backgrounds using `text-inverse` (`#edf2f5`) for all primary text.
    -   **Structured Hierarchy**: Utilize the `interVariable` font with varying sizes and a `600` weight for headings (Display, H1, H2, H3) to establish a clear content hierarchy.
    -   **Consistent Line Height**: Maintain a `1.5` line-height for body and caption text to ensure comfortable reading.
    -   **Purposeful Weight Usage**: Reserve `font-weight: 600` for headings and key interactive elements to draw attention, while `font-weight: 400` is used for body text.

## 4. Component Stylings

### Buttons

#### Primary Button
A prominent call-to-action button with a light background and dark text, designed for high visibility. Features a subtle hover effect.

```css
.button-primary {
  background-color: var(--button-primary-bg, #ffffff);
  color: var(--button-primary-text, #222222);
  font-family: var(--typography-family, 'interVariable', sans-serif);
  font-size: 16px;
  font-weight: 500;
  padding: 8px 16px;
  border: none;
  border-radius: var(--radius-md, 8px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.25s) var(--motion-easing-standard, cubic-bezier(0.25, 0.46, 0.45, 0.94));
}

.button-primary:hover {
  background-color: var(--button-primary-hover-bg, #cdcdcd);
}

.button-primary:active {
  background-color: var(--button-primary-hover-bg, #cdcdcd); /* inferred from screenshot */
  transform: translateY(1px); /* inferred from screenshot */
}

.button-primary:disabled {
  background-color: var(--colors-text-disabled, #505050); /* inferred from screenshot */
  color: var(--colors-text-subtle, #9f9f9f); /* inferred from screenshot */
  cursor: not-allowed;
}
```

#### Secondary Button
A dark-themed button used for secondary actions, maintaining consistency with the overall dark interface. Features a subtle background change on hover.

```css
.button-secondary {
  background-color: var(--button-secondary-bg, #1a1a1c);
  color: var(--button-secondary-text, #edf2f5);
  font-family: var(--typography-family, 'interVariable', sans-serif);
  font-size: 16px;
  font-weight: 400;
  padding: 8px 12px; /* inferred from screenshot */
  border: none;
  border-radius: var(--radius-sm, 4px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.25s) var(--motion-easing-standard, cubic-bezier(0.25, 0.46, 0.45, 0.94));
}

.button-secondary:hover {
  background-color: var(--button-secondary-hover-bg, #232323);
}

.button-secondary:active {
  background-color: var(--button-secondary-hover-bg, #232323); /* inferred from screenshot */
  transform: translateY(1px); /* inferred from screenshot */
}

.button-secondary:disabled {
  background-color: var(--colors-text-disabled, #505050); /* inferred from screenshot */
  color: var(--colors-text-subtle, #9f9f9f); /* inferred from screenshot */
  cursor: not-allowed;
}
```

#### Ghost Button
A text-only button primarily used in navigation or for less emphasized actions. Text color shifts to `text-inverse` on hover.

```css
.button-ghost {
  background: none;
  color: var(--button-ghost-text, #828282);
  font-family: var(--typography-family, 'interVariable', sans-serif);
  font-size: 14px;
  font-weight: 500;
  padding: 0px 12px;
  border: none;
  border-radius: 0;
  cursor: pointer;
  transition: color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.25, 0.46, 0.45, 0.94));
}

.button-ghost:hover {
  color: var(--button-ghost-hover-text, #edf2f5);
}

.button-ghost:active {
  color: var(--button-ghost-hover-text, #edf2f5); /* inferred from screenshot */
  transform: translateY(1px); /* inferred from screenshot */
}

.button-ghost:disabled {
  color: var(--colors-text-disabled, #505050); /* inferred from screenshot */
  cursor: not-allowed;
}
```

### Cards & Containers

#### Standard Card
A dark-themed container for content, featuring rounded corners and a subtle border/shadow for definition. On hover, the border darkens slightly.

```css
.card {
  background-color: var(--surface, #141416);
  color: var(--text-inverse, #edf2f5);
  padding: var(--spacing-24, 24px); /* inferred from screenshot */
  border: 1px solid var(--border-subtle, #232323); /* inferred from screenshot */
  border-radius: var(--radius-md, 8px);
  box-shadow: var(--elevation-card, rgba(0, 0, 0, 0) 0px 1px 2px 0px, rgba(0, 0, 0, 0) 0px 2px 4px 0px, rgb(43, 43, 47) 0px 0px 0px 1px);
  transition: border-color var(--motion-duration-base, 0.25s) var(--motion-easing-standard, cubic-bezier(0.25, 0.46, 0.45, 0.94));
}

.card:hover {
  border-color: var(--colors-text-muted, #828282); /* inferred from screenshot */
}
```

### Inputs & Forms

#### Text Input
A dark input field with subtle borders, designed to blend with the dark interface. Features a distinct accent blue focus ring.

```css
.input-text {
  background-color: var(--surface-secondary, #1a1a1c);
  color: var(--text-inverse, #edf2f5);
  font-family: var(--typography-family, 'interVariable', sans-serif);
  font-size: 16px;
  font-weight: 400;
  padding: var(--spacing-12, 12px) var(--spacing-16, 16px); /* inferred from screenshot */
  border: 1px solid var(--input-border, #232323);
  border-radius: var(--radius-sm, 4px);
  transition: border-color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.25, 0.46, 0.45, 0.94)), box-shadow var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.25, 0.46, 0.45, 0.94));
}

.input-text:focus {
  border-color: var(--input-focus-border, #5dabff);
  outline: none;
  box-shadow: 0 0 0 2px var(--input-focus-border, #5dabff); /* inferred from screenshot */
}

.input-text:disabled {
  background-color: var(--colors-text-disabled, #505050); /* inferred from screenshot */
  color: var(--colors-text-subtle, #9f9f9f); /* inferred from screenshot */
  cursor: not-allowed;
}
```

#### Form Label
Labels for form elements, using a muted text color to maintain visual hierarchy.

```css
.form-label {
  color: var(--text-muted, #828282);
  font-family: var(--typography-family, 'interVariable', sans-serif);
  font-size: 14px;
  font-weight: 400;
  margin-bottom: var(--spacing-8, 8px); /* inferred from screenshot */
  display: block;
}
```

#### Checkbox/Radio
Custom-styled checkboxes and radio buttons (not natively rendered) with a subtle border and accent fill when checked.

```css
.checkbox-container {
  display: flex;
  align-items: center;
  gap: var(--spacing-8, 8px); /* inferred from screenshot */
  cursor: pointer;
}

.checkbox-input {
  appearance: none;
  width: var(--spacing-16, 16px); /* inferred from screenshot */
  height: var(--spacing-16, 16px); /* inferred from screenshot */
  border: 1px solid var(--border-subtle, #232323); /* inferred from screenshot */
  border-radius: var(--radius-sm, 4px);
  background-color: var(--surface-secondary, #1a1a1c); /* inferred from screenshot */
  transition: background-color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.25, 0.46, 0.45, 0.94)), border-color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.25, 0.46, 0.45, 0.94));
}

.checkbox-input:checked {
  background-color: var(--primary, #5dabff); /* inferred from screenshot */
  border-color: var(--primary, #5dabff); /* inferred from screenshot */
}

.checkbox-input:focus {
  outline: none;
  box-shadow: 0 0 0 2px var(--input-focus-border, #5dabff); /* inferred from screenshot */
}

.checkbox-input:disabled {
  background-color: var(--colors-text-disabled, #505050); /* inferred from screenshot */
  border-color: var(--colors-text-disabled, #505050); /* inferred from screenshot */
  cursor: not-allowed;
}
```

### Navigation

#### Top Navigation Bar
A dark, fixed navigation bar at the top of the viewport, providing global access to key sections.

```css
.navbar {
  background-color: var(--background, #000000);
  color: var(--text-muted, #828282);
  padding: var(--spacing-16, 16px) var(--spacing-32, 32px); /* inferred from screenshot */
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 56px; /* from cssVariables.--header-height */
  border-bottom: 1px solid var(--border-subtle, #232323); /* inferred from screenshot */
  position: sticky;
  top: 0;
  width: 100%;
  z-index: 10; /* inferred from z-index values */
}
```

#### Navigation Link
Individual links within the navigation bar, styled as ghost buttons. Text color changes on hover and for the active state.

```css
.nav-link {
  color: var(--button-ghost-text, #828282);
  font-family: var(--typography-family, 'interVariable', sans-serif);
  font-size: 14px;
  font-weight: 500;
  padding: 0 var(--spacing-12, 12px);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  height: 100%;
  transition: color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.25, 0.46, 0.45, 0.94));
}

.nav-link:hover {
  color: var(--button-ghost-hover-text, #edf2f5);
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--text-inverse, #edf2f5); /* inferred from screenshot */
}

.nav-link:visited {
  color: var(--button-ghost-text, #828282); /* inferred from screenshot */
}
```

#### Dropdown Menu
A dark, rounded dropdown panel that appears on hover, providing additional navigation options. Features a distinct shadow.

```css
.dropdown-menu {
  background-color: var(--surface-secondary, #1a1a1c);
  border-radius: var(--radius-md, 8px);
  box-shadow: var(--elevation-dropdown, rgba(0, 0, 0, 0.59) 0px 17.79px 38.916px 0px);
  padding: var(--spacing-8, 8px) 0;
  min-width: 180px; /* inferred from screenshot */
  position: absolute;
  z-index: 10; /* inferred from z-index values */
  opacity: 0;
  visibility: hidden;
  transform: translateY(10px); /* inferred from screenshot */
  transition: opacity var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.25, 0.46, 0.45, 0.94)), transform var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.25, 0.46, 0.45, 0.94));
}

.dropdown-menu.open {
  opacity: 1;
  visibility: visible;
  transform: translateY(0);
}

.dropdown-menu-item {
  color: var(--text-inverse, #edf2f5);
  font-family: var(--typography-family, 'interVariable', sans-serif);
  font-size: 16px;
  font-weight: 400;
  padding: var(--spacing-8, 8px) var(--spacing-16, 16px);
  text-decoration: none;
  display: block;
  transition: background-color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.25, 0.46, 0.45, 0.94));
}

.dropdown-menu-item:hover {
  background-color: var(--surface, #141416); /* inferred from screenshot */
}
```

### Links

#### Standard Link
Default text links, using the primary accent blue. On hover, the link's color remains consistent while a subtle underline appears.

```css
.link-standard {
  color: var(--primary, #5dabff);
  text-decoration: none;
  position: relative;
  transition: color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.25, 0.46, 0.45, 0.94));
}

.link-standard::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  width: 100%;
  height: 1px;
  background-color: var(--primary, #5dabff);
  transform: scaleX(0);
  transform-origin: bottom right;
  transition: transform var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.25, 0.46, 0.45, 0.94));
}

.link-standard:hover::after {
  transform: scaleX(1);
  transform-origin: bottom left;
}

.link-standard:visited {
  color: var(--primary, #5dabff); /* inferred from screenshot */
}
```

#### Secondary Link
Links used for less critical information, typically within body text, using a muted text color.

```css
.link-secondary {
  color: var(--text-muted, #828282);
  text-decoration: none;
  transition: color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.25, 0.46, 0.45, 0.94));
}

.link-secondary:hover {
  color: var(--text-inverse, #edf2f5); /* inferred from screenshot */
  text-decoration: underline; /* inferred from screenshot */
}

.link-secondary:visited {
  color: var(--text-muted, #828282); /* inferred from screenshot */
}
```

### Badges

#### Status Badge
Used to indicate status or a specific data point, with distinct background and text colors. Observed with green for positive indicators.

```css
.badge-status {
  background-color: var(--primary-green, #05df72); /* inferred from screenshot */
  color: var(--text-primary, #222222); /* inferred from screenshot */
  font-family: var(--typography-family, 'interVariable', sans-serif);
  font-size: 13px;
  font-weight: 500;
  padding: var(--spacing-4, 4px) var(--spacing-8, 8px); /* inferred from screenshot */
  border-radius: var(--radius-full, 9999px);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  white-space: nowrap;
}

.badge-status.info {
  background-color: var(--primary, #5dabff); /* inferred from screenshot */
  color: var(--text-primary, #222222); /* inferred from screenshot */
}
```

## 5. Layout Principles
-   **Spacing System**: Profound employs a granular spacing system based on a `4px` unit, providing precise control over element placement and content density.
    -   Base `4px` → `0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 64`
    -   **Usage Context**:
        -   `0px`: No spacing, for tight alignments.
        -   `4px`: Smallest element spacing, e.g., icon to text.
        -   `8px`: Default small spacing, e.g., between form fields.
        -   `12px`: Padding for smaller buttons, internal component spacing.
        -   `16px`: Standard padding for buttons, input fields, and list items.
        -   `20px`: Moderate spacing for internal sections.
        -   `24px`: Padding for cards, vertical spacing between content blocks.
        -   `32px`: Larger spacing for section headers, significant content separation.
        -   `40px`: Generous vertical spacing between major sections.
        -   `48px`: Large section padding or hero element spacing.
        -   `64px`: Maximum spacing for hero sections and major content divisions.
-   **Grid & Container** _Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._: The content is typically centered within a maximum width to ensure readability. A 12-column grid is implied for flexible content arrangement.
    -   Max width: `1280px` (inferred from screenshot)
    -   Columns: `12` (inferred from screenshot)
    -   Gutter: `24px` (inferred from screenshot)
    -   Section padding: `64px` vertical, `32px` horizontal (inferred from screenshot)
-   **Whitespace Philosophy**: Profound utilizes generous dark whitespace (`#000000`) to create a sense of openness and focus. This ample negative space helps to isolate content blocks, reduce visual clutter, and guide the user's eye towards key information and interactive elements, enhancing the data-driven and sophisticated aesthetic.
-   **Border Radius Scale**: A small, consistent set of border radii is used to soften edges without compromising the clean, modern feel.
    -   `sm` (`4px`): Used for input fields, smaller buttons, and subtle component rounding.
    -   `md` (`8px`): Standard for cards, primary buttons, and larger interactive elements.
    -   `lg` (`16px`): For larger containers or distinct visual elements (not widely used, inferred as a possible option).
    -   `full` (`9999px`): For pill-shaped elements like status badges.

## 6. Depth & Elevation
Profound uses a subtle elevation system, relying on dark shadows and borders to create depth, primarily for interactive elements and modals.

-   **Flat (z-0)**: `none` — Default state for most background elements and static content.
-   **Interactive (z-1)**: `var(--elevation-card, rgba(0, 0, 0, 0) 0px 1px 2px 0px, rgba(0, 0, 0, 0) 0px 2px 4px 0px, rgb(43, 43, 47) 0px 0px 0px 1px)` — Applied to cards and interactive blocks for a slight lift.
-   **Focus Ring (z-2)**: `var(--elevation-focus-ring, rgba(51, 51, 51, 1) 0px 0px 0px 1px)` — A thin, dark ring for focused interactive elements.
-   **Accent Focus (z-3)**: `var(--elevation-interactive-accent-ring, rgb(5, 223, 114) 0px 0px 0px 1px)` — A vibrant green ring for specific interactive focus states.
-   **Dropdown/Tooltip (z-10)**: `var(--elevation-dropdown, rgba(0, 0, 0, 0.59) 0px 17.79px 38.916px 0px)` — Used for dropdown menus and tooltips to ensure they appear above content.
-   **Modal/Overlay (z-99)**: `var(--elevation-dropdown, rgba(0, 0, 0, 0.59) 0px 17.79px 38.916px 0px)` — For full-screen overlays and modals, ensuring they are the topmost layer.

**Shadow Philosophy**: Shadows are used sparingly and with high subtlety, primarily to delineate interactive components like cards and input fields from the dark background. The focus is on a crisp, almost border-like shadow for cards and a clear, functional ring for focus states. Larger, softer shadows are reserved for transient elements like dropdowns to clearly separate them from underlying content.

## 7. Do's and Don'ts

### Do's
-   **Do** use `text-inverse` (`#edf2f5`) for all primary text on `background` (`#000000`) to maintain an 18.62:1 contrast ratio, passing AAA.
-   **Do** apply `font-weight: 600` to `Display 56px` and `H1 48px` headings to establish clear visual hierarchy.
-   **Do** utilize `spacing-24` (`24px`) for vertical separation between `Card` components to ensure sufficient breathing room.
-   **Do** ensure `Primary Buttons` use `button-primary-bg` (`#ffffff`) and `button-primary-text` (`#222222`) for a 15.91:1 contrast ratio, passing AAA.
-   **Do** round all `Card` and `Primary Button` corners with `radius-md` (`8px`) for a consistent soft aesthetic.
-   **Do** use `link-standard` (`#5dabff`) for all primary interactive links, ensuring they stand out against dark backgrounds.
-   **Do** apply `input-focus-border` (`#5dabff`) as a 2px outline on `Text Input` fields when focused.
-   **Do** use `primary-green` (`#05df72`) for `Status Badges` indicating positive metrics or success.

### Don'ts
-   **Don't** use `text-disabled` (`#505050`) on `background` (`#000000`); its 2.6:1 contrast ratio fails AA and is illegible.
-   **Don't** introduce custom spacing values; strictly adhere to the `4px` spacing `scale` (e.g., `4, 8, 12, 16, 24, 32px`).
-   **Don't** use `font-weight: 400` for `H1` or `H2` headings; reserve `font-weight: 600` for these roles.
-   **Don't** apply `box-shadow: none` to `Card` components; they require `elevation-card` for subtle depth.
-   **Don't** use `button-ghost-text` (`#828282`) for primary calls to action; `Primary Buttons` are reserved for this.
-   **Don't** vary the `border-radius` of `Text Inputs` from `radius-sm` (`4px`).
-   **Don't** use `text-muted` (`#828282`) for `Navigation Links` in an active state; `text-inverse` (`#edf2f5`) is required.
-   **Don't** use `text-subtle` (`#9f9f9f`) for important labels; its 7.93:1 contrast on `#000000` is for secondary information only.

## 8. Responsive Behavior
_Note: breakpoints below are derived from the extracted `640px` media queries, with additional industry-standard recommendations. Adjust to the brand's actual media queries when implementing._

-   **Suggested Breakpoints**:
    -   **Mobile** (~640px): Layout shifts to single-column, navigation becomes a hamburger menu.
    -   **Tablet** (~768px): Two-column layouts become common, larger typography for headings.
    -   **Desktop** (~1024px): Multi-column layouts, full navigation bar, detailed data visualizations.
    -   **Desktop Large** (~1440px): Wider containers, increased padding, and more complex grid structures.
-   **Touch Targets**:
    -   Minimum interactive element size: `44px` by `44px` (inferred from common accessibility standards).
    -   Minimum spacing between touch targets: `8px` (inferred from `spacing-8`).
-   **Collapsing Strategy**:
    -   **Navigation**: At `640px` (mobile), the main navigation links collapse into a hamburger menu. The "Get a Demo" `Primary Button` remains visible.
    -   **Cards**: Multi-column `Card` layouts transition to a single-column stack on screens below `640px`.
    -   **Typography**: `Display 56px` and `H1 48px` headings scale down to `48px` and `32px` respectively on mobile to fit screen width.
    -   **Padding**: Horizontal section padding reduces from `32px` to `16px` on mobile screens.
    -   **Forms**: Input fields and form elements maintain their full width but reduce horizontal padding on mobile.

## 9. Agent Prompt Guide
-   **Quick Color Reference**
    -   `primary`: `#5dabff`
    -   `primary-dark`: `#08379b`
    -   `primary-green`: `#05df72`
    -   `background`: `#000000`
    -   `surface`: `#141416`
    -   `surface-secondary`: `#1a1a1c`
    -   `surface-tertiary`: `#333333`
    -   `text-inverse`: `#edf2f5`
    -   `text-primary`: `#222222`
    -   `text-muted`: `#828282`
    -   `text-subtle`: `#9f9f9f`
    -   `text-disabled`: `#505050`
    -   `border-subtle`: `#232323`
    -   `button-primary-bg`: `#ffffff`
    -   `button-primary-text`: `#222222`
    -   `button-primary-hover-bg`: `#cdcdcd`
    -   `button-secondary-bg`: `#1a1a1c`
    -   `button-secondary-text`: `#edf2f5`
    -   `button-secondary-hover-bg`: `#232323`
    -   `button-ghost-text`: `#828282`
    -   `button-ghost-hover-text`: `#edf2f5`
    -   `input-border`: `#232323`
    -   `input-focus-border`: `#5dabff`
-   **Iteration Guide**:
    1.  Always use `background` (`#000000`) as the base page background.
    2.  All primary text on dark backgrounds must be `text-inverse` (`#edf2f5`).
    3.  CTAs should primarily use the `Primary Button` styling with `button-primary-bg` (`#ffffff`) and `button-primary-text` (`#222222`).
    4.  Apply `font-weight: 600` for all headings (Display, H1, H2, H3) using the `interVariable` font.
    5.  Strictly adhere to the `4px` spacing `scale` for all margins and padding.
    6.  Use `radius-md` (`8px`) for `Card` components and `Primary Buttons`.
    7.  Ensure `Text Input` fields have `input-border` (`#232323`) and a `2px` `input-focus-border` (`#5dab