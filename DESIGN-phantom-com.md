---
name: Phantom
url: https://phantom.com
colors:
  primary: '#3c315b'
  background: '#f4f2f4'
  text-primary: '#3c315b'
  text-inverse: '#fffdf8'
  text-muted: '#86848d'
  surface-light: '#fdfcfe'
  surface-medium: '#e2dffe'
  surface-dark: '#1c1c1c'
  accent-purple: '#ab9ff2'
  accent-light-purple: '#f5f2ff'
  accent-blue: '#4a87f2'
  accent-yellow: '#ffffc4'
  accent-pink: '#ffdadc'
  accent-green: '#2ec08b'
  border-subtle: '#e9e8ea'
  border-strong: '#3c315b'
  focus-ring: '#ff7243'
typography:
  display-xl:
    family: 'Phantom'
    size: 96px
    weight: 700
    line-height: 1.2
  display-lg:
    family: 'Phantom'
    size: 80px
    weight: 700
    line-height: 1.2
  display-md:
    family: 'Phantom'
    size: 64px
    weight: 700
    line-height: 1.2
  heading-md:
    family: 'Phantom'
    size: 30px
    weight: 700
    line-height: 1.2
  heading-sm:
    family: 'Phantom'
    size: 24px
    weight: 700
    line-height: 1.2
  body-lg:
    family: 'Phantom'
    size: 20px
    weight: 400
    line-height: 1.5
  body:
    family: 'Phantom'
    size: 16px
    weight: 400
    line-height: 1.5
  caption:
    family: 'Phantom'
    size: 13px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [4, 8, 12, 16, 20, 24, 32, 48, 64, 96, 128]
radius:
  sm: 16px
  md: 24px
  lg: 32px
  full: 96px
elevation:
  card: 'rgb(226, 223, 254) 0px 0px 4px 0px'
components:
  button-primary:
    bg: '{colors.surface-medium}'
    text: '{colors.text-primary}'
    border: '{colors.border-strong}'
    radius: '{radius.full}'
    padding: '32px 32px'
  button-secondary:
    bg: '{colors.surface-light}'
    text: '{colors.text-primary}'
    border: '{colors.border-strong}'
    radius: '{radius.lg}'
    padding: '16px 32px'
  button-ghost:
    bg: 'transparent'
    text: '{colors.text-inverse}'
    border: '{colors.text-inverse}'
    radius: '{radius.lg}'
    padding: '16px 16px'
  card:
    bg: '{colors.surface-light}'
    radius: '{radius.md}'
    shadow: '{elevation.card}'
  input:
    bg: '{colors.surface-light}'
    border: '{colors.border-subtle}'
    radius: '{radius.sm}'
    padding: '12px 16px'
motion:
  duration-fast: '0.15s'
  duration-base: '0.2s'
  duration-medium: '0.26s'
  duration-slow: '0.4s'
  easing-standard: 'cubic-bezier(0.22, 1, 0.36, 1)'
---

# Design System Inspired by Phantom

## 1. Visual Theme & Atmosphere
Phantom's design system exudes a modern, digitally-native aesthetic, characterized by a soft, ethereal palette of light purples, deep violet text, and vibrant, glossy 3D illustrations. The primary background color is a subtle `#f4f2f4` (Light Gray-Purple), providing a calm canvas for the brand's signature `#3c315b` (Deep Violet) text and interactive elements. Rounded corners are ubiquitous, with radii like `24px` on cards and `96px` on primary buttons, contributing to a friendly and approachable feel.

The visual identity is further defined by dynamic, semi-transparent 3D-rendered elements and abstract shapes that animate subtly, suggesting fluidity and innovation. Key interactive elements, such as buttons, feature distinct border styles and generous padding, ensuring high affordance. The brand effectively uses `rgb(226, 223, 254) 0px 0px 4px 0px` for subtle elevation, providing depth without heaviness. CSS animations are detected, indicating a focus on micro-interactions and smooth state transitions.

Key Characteristics:
-   Soft light purple background (`#f4f2f4`).
-   Deep violet text (`#3c315b`) for strong contrast.
-   Rounded corners (e.g., `24px`, `32px`, `96px`) everywhere.
-   Glossy, semi-transparent 3D illustrations.
-   Subtle, tinted box-shadows for depth.
-   Generous spacing and ample whitespace.
-   CSS animations for smooth transitions.

## 2. Color Palette & Roles
-   **Primary**
    -   `primary`: `#3c315b` – Dominant text color, strong borders, and key interactive elements.
-   **Accent Colors**
    -   `accent-purple`: `#ab9ff2` – Used for highlights, secondary text accents, and interactive states like navigation link hovers.
    -   `accent-light-purple`: `#f5f2ff` – Very light purple used for subtle background tints and decorative elements.
    -   `accent-blue`: `#4a87f2` – A vibrant blue accent found within illustrations and feature cards.
    -   `accent-yellow`: `#ffffc4` – A bright yellow accent used in illustrations for visual pop.
    -   `accent-pink`: `#ffdadc` – A soft pink accent, typically seen in illustrations.
    -   `accent-green`: `#2ec08b` – A fresh green accent, used in illustrations.
-   **Interactive**
    -   `focus-ring`: `#ff7243` – A bright orange used for visible focus outlines on interactive elements.
-   **Neutral Scale**
    -   `background`: `#f4f2f4` – The primary page background color.
    -   `surface-light`: `#fdfcfe` – Used for card backgrounds, input fields, and other elevated surfaces.
    -   `surface-medium`: `#e2dffe` – A light purple used for primary button backgrounds and subtle section tints.
    -   `surface-dark`: `#1c1c1c` – A dark gray used for specific sections or as an alternative text color on light backgrounds.
    -   `text-primary`: `#3c315b` – Main body text and heading color.
    -   `text-inverse`: `#fffdf8` – Text color used on dark or colored backgrounds for contrast.
    -   `text-muted`: `#86848d` – Secondary text, captions, and less prominent information.
-   **Surface & Borders**
    -   `border-subtle`: `#e9e8ea` – Light gray for subtle borders on inputs or dividers.
    -   `border-strong`: `#3c315b` – Dark violet for prominent borders, often on buttons.

## 3. Typography Rules
-   **Font Family**:
    -   Primary: `'Phantom'`, `sans-serif`
    -   Monospace: `'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, Courier, monospace` (inferred)
-   **Hierarchy**:
    -   **Display XL**: `Phantom` `96px` `700` · line-height `1.2` · tracking `none` · For hero headlines.
    -   **Display LG**: `Phantom` `80px` `700` · line-height `1.2` · tracking `none` · For large section titles.
    -   **Display MD**: `Phantom` `64px` `700` · line-height `1.2` · tracking `none` · For prominent sub-headings.
    -   **Heading MD**: `Phantom` `30px` `700` · line-height `1.2` · tracking `none` · For primary content headings.
    -   **Heading SM**: `Phantom` `24px` `700` · line-height `1.2` · tracking `none` · For secondary content headings.
    -   **Body LG**: `Phantom` `20px` `400` · line-height `1.5` · tracking `none` · For emphasized body text or introductory paragraphs.
    -   **Body**: `Phantom` `16px` `400` · line-height `1.5` · tracking `none` · Standard paragraph text.
    -   **Caption**: `Phantom` `13px` `400` · line-height `1.5` · tracking `none` · For legal text, metadata, and small annotations.
-   **Principles**:
    -   Headings consistently use the `Phantom` font at `700` weight, establishing clear visual hierarchy.
    -   Body text and captions are set in `Phantom` `400` for optimal readability and a consistent brand voice.
    -   Generous line-heights (e.g., `1.5` for body text) ensure comfortable reading across all text sizes.
    -   The typographic scale emphasizes larger display sizes for impact, balanced by a clear progression for content hierarchy.
    -   Minimal letter-spacing is used, maintaining the natural character of the `Phantom` typeface.

## 4. Component Stylings

### Buttons

#### Primary Button
A prominent, full-rounded button used for primary calls to action like "Download Phantom." It features a light purple background with deep violet text and border. On hover, it subtly scales down and its background shifts to a lighter gray-purple.

```css
.button-primary {
  background-color: var(--color-surface-medium, #e2dffe);
  color: var(--color-text-primary, #3c315b);
  font-family: var(--typography-body-family, 'Phantom'), sans-serif;
  font-size: 16px;
  font-weight: 400;
  padding: 32px 32px;
  border: 1px solid var(--color-border-strong, #3c315b);
  border-radius: var(--radius-full, 96px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, cubic-bezier(0.22, 1, 0.36, 1)),
              transform var(--motion-duration-base, 0.2s) var(--motion-easing-standard, cubic-bezier(0.22, 1, 0.36, 1));
}

.button-primary:hover {
  background-color: var(--color-background, #f4f2f4); /* Inferred from .rnw1vp0:hover */
  transform: scale(0.989); /* From .rnw1vp0:hover */
}

.button-primary:active {
  transform: scale(0.98); /* inferred from screenshot */
}

.button-primary:disabled {
  opacity: 0.4; /* From _1rffjwg0:disabled */
  cursor: default;
  background-color: transparent; /* From _1rffjwg0:disabled */
  border-color: var(--color-text-muted, #86848d); /* inferred from screenshot */
  color: var(--color-text-muted, #86848d); /* inferred from screenshot */
}
```

#### Secondary Button
A slightly less prominent button, often used for secondary actions or sign-up flows. It has a very light background with deep violet text and border, featuring large rounded corners.

```css
.button-secondary {
  background-color: var(--color-surface-light, #fdfcfe);
  color: var(--color-text-primary, #3c315b);
  font-family: var(--typography-body-family, 'Phantom'), sans-serif;
  font-size: 13.3333px; /* From extracted buttons */
  font-weight: 400;
  padding: 16px 32px; /* From extracted buttons */
  border: 1px solid var(--color-border-strong, #3c315b);
  border-radius: var(--radius-lg, 32px);
  cursor: pointer;
  transition: opacity var(--motion-duration-base, 0.2s) var(--motion-easing-standard, cubic-bezier(0.22, 1, 0.36, 1));
}

.button-secondary:hover {
  opacity: 0.8; /* From .c6q9c54:hover */
}

.button-secondary:active {
  opacity: 0.6; /* inferred from screenshot */
}

.button-secondary:disabled {
  opacity: 0.4; /* From _1rffjwg0:disabled */
  cursor: default;
  background-color: transparent; /* From _1rffjwg0:disabled */
  border-color: var(--color-text-muted, #86848d); /* inferred from screenshot */
  color: var(--color-text-muted, #86848d); /* inferred from screenshot */
}
```

#### Ghost Button
A transparent button with inverse text and border, typically used on dark backgrounds or as a subtle call to action.

```css
.button-ghost {
  background-color: transparent;
  color: var(--color-text-inverse, #fffdf8);
  font-family: var(--typography-body-family, 'Phantom'), sans-serif;
  font-size: 13.3333px; /* From extracted buttons */
  font-weight: 400;
  padding: 16px 16px; /* From extracted buttons */
  border: 1px solid var(--color-text-inverse, #fffdf8);
  border-radius: var(--radius-lg, 32px);
  cursor: pointer;
  transition: opacity var(--motion-duration-base, 0.2s) var(--motion-easing-standard, cubic-bezier(0.22, 1, 0.36, 1));
}

.button-ghost:hover {
  opacity: 0.8; /* inferred from screenshot */
}

.button-ghost:active {
  opacity: 0.6; /* inferred from screenshot */
}

.button-ghost:disabled {
  opacity: 0.4; /* From _1rffjwg0:disabled */
  cursor: default;
  border-color: var(--color-text-muted, #86848d); /* inferred from screenshot */
  color: var(--color-text-muted, #86848d); /* inferred from screenshot */
}
```

### Cards & Containers

#### Standard Card
A versatile container for content, featuring a light background, rounded corners, and a subtle light purple shadow for elevation. On hover, its opacity slightly reduces.

```css
.card {
  background-color: var(--color-surface-light, #fdfcfe);
  border-radius: var(--radius-md, 24px);
  box-shadow: var(--elevation-card, rgb(226, 223, 254) 0px 0px 4px 0px);
  padding: 32px; /* inferred from screenshot */
  transition: opacity var(--motion-duration-base, 0.2s) var(--motion-easing-standard, cubic-bezier(0.22, 1, 0.36, 1));
}

.card:hover {
  opacity: 0.8; /* inferred from .c6q9c54:hover on similar elements */
}
```

#### Feature Card (e.g., Move Money)
These cards feature a semi-transparent, glossy appearance with internal gradients and 3D illustrations, often on a light purple background. They are primarily decorative and informational.

```css
.feature-card {
  background: rgba(255, 255, 255, 0.6); /* inferred from screenshot */
  backdrop-filter: blur(10px); /* inferred from screenshot */
  border-radius: var(--radius-md, 24px);
  padding: 24px; /* inferred from screenshot */
  color: var(--color-text-primary, #3c315b);
  border: 1px solid rgba(255, 255, 255, 0.2); /* inferred from screenshot */
  box-shadow: 0px 4px 12px rgba(0, 0, 0, 0.05); /* inferred from screenshot */
  transition: transform var(--motion-duration-base, 0.2s) var(--motion-easing-standard, cubic-bezier(0.22, 1, 0.36, 1));
}

.feature-card:hover {
  transform: translateY(-4px); /* inferred from screenshot */
}
```

### Inputs & Forms

#### Text Input
Standard text input field with a light background and subtle border. It features a distinct orange focus ring for accessibility.

```css
.input-text {
  background-color: var(--color-surface-light, #fdfcfe);
  color: var(--color-text-primary, #3c315b);
  font-family: var(--typography-body-family, 'Phantom'), sans-serif;
  font-size: 16px;
  font-weight: 400;
  padding: 12px 16px; /* inferred from screenshot */
  border: 1px solid var(--color-border-subtle, #e9e8ea);
  border-radius: var(--radius-sm, 16px);
  transition: border-color var(--motion-duration-fast, 0.15s) ease-in-out,
              box-shadow var(--motion-duration-fast, 0.15s) ease-in-out;
}

.input-text:focus {
  outline: 4px solid var(--color-focus-ring, #ff7243); /* From _5vy7tr1:focus-visible */
  outline-offset: 2px; /* inferred from screenshot */
  border-color: var(--color-focus-ring, #ff7243); /* inferred from screenshot */
}

.input-text:disabled {
  opacity: 0.4; /* From _1rffjwg0:disabled */
  cursor: default;
  background-color: var(--color-background, #f4f2f4); /* inferred from screenshot */
}
```

#### Form Label
Standard label for form elements, using the primary text color and body font size.

```css
.form-label {
  color: var(--color-text-primary, #3c315b);
  font-family: var(--typography-body-family, 'Phantom'), sans-serif;
  font-size: 16px;
  font-weight: 400;
  margin-bottom: 8px; /* inferred from screenshot */
  display: block;
}
```

#### Checkbox/Radio
(none observed in source)

### Navigation

#### Top Navigation Bar
The main header navigation, featuring a light gray-purple background, deep violet links, and a prominent call-to-action button.

```css
.nav-bar {
  background-color: var(--color-background, #f4f2f4);
  padding: 16px 32px; /* inferred from screenshot */
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid var(--color-border-subtle, #e9e8ea); /* inferred from screenshot */
  position: sticky;
  top: 0;
  z-index: 10; /* From extracted zIndexValues */
}
```

#### Navigation Link
Individual links within the navigation bar, using the primary text color. On hover, they change to an accent purple.

```css
.nav-link {
  color: var(--color-text-primary, #3c315b);
  font-family: var(--typography-body-family, 'Phantom'), sans-serif;
  font-size: 16px;
  font-weight: 400;
  text-decoration: none;
  padding: 8px 12px; /* inferred from screenshot */
  transition: color var(--motion-duration-fast, 0.15s) ease-in-out;
}

.nav-link:hover {
  color: var(--color-accent-purple, #ab9ff2); /* inferred from screenshot, overriding var(--eofi4s4) */
}

.nav-link.active,
.nav-link[aria-current="page"] {
  font-weight: 700; /* inferred from screenshot */
  border-bottom: 2px solid var(--color-text-primary, #3c315b); /* inferred from screenshot */
  padding-bottom: 6px; /* inferred from screenshot */
}
```

#### Dropdown Menu
(none explicitly visible in screenshot, but inferred from common UI patterns)
A contextual menu that appears upon hovering or clicking a navigation item.

```css
.dropdown-menu {
  background-color: var(--color-surface-light, #fdfcfe);
  border-radius: var(--radius-sm, 16px);
  box-shadow: 0px 4px 12px rgba(0, 0, 0, 0.1); /* inferred from screenshot */
  padding: 16px 0; /* inferred from screenshot */
  min-width: 180px; /* inferred from screenshot */
  position: absolute;
  z-index: 3; /* From extracted zIndexValues */
  transition: opacity var(--motion-duration-fast, 0.15s) ease-out,
              transform var(--motion-duration-fast, 0.15s) ease-out;
}

.dropdown-menu-item {
  color: var(--color-text-primary, #3c315b);
  font-family: var(--typography-body-family, 'Phantom'), sans-serif;
  font-size: 16px;
  font-weight: 400;
  padding: 10px 24px; /* inferred from screenshot */
  text-decoration: none;
  display: block;
  transition: background-color var(--motion-duration-fast, 0.15s) ease-in-out;
}

.dropdown-menu-item:hover {
  background-color: var(--color-background, #f4f2f4); /* inferred from screenshot */
}
```

### Links

#### Standard Link
Inline text links, using the primary text color and an inferred underline. On hover, the color changes to an accent purple.

```css
.link-standard {
  color: var(--color-text-primary, #3c315b);
  text-decoration: underline; /* inferred from screenshot */
  transition: color var(--motion-duration-fast, 0.15s) ease-in-out;
}

.link-standard:hover {
  color: var(--color-accent-purple, #ab9ff2); /* inferred from screenshot */
}

.link-standard:visited {
  color: var(--color-text-muted, #86848d); /* inferred from screenshot */
}
```

#### Secondary Link
Links used for less prominent information, such as footer links, starting with a muted text color.

```css
.link-secondary {
  color: var(--color-text-muted, #86848d);
  text-decoration: none; /* inferred from screenshot */
  transition: color var(--motion-duration-fast, 0.15s) ease-in-out;
}

.link-secondary:hover {
  color: var(--color-text-primary, #3c315b); /* inferred from screenshot */
  text-decoration: underline; /* inferred from screenshot */
}

.link-secondary:visited {
  color: var(--color-text-muted, #86848d); /* inferred from screenshot */
}
```

### Badges
(none observed in source)

## 5. Layout Principles
-   **Spacing System**: Phantom employs a comprehensive spacing system built on a `4px` base unit, allowing for precise control over layout and component alignment.
    -   `4px`: Fine-grained adjustments, icon spacing.
    -   `8px`: Small internal component padding, spacing between inline elements.
    -   `12px`: Input vertical padding, spacing between small text blocks.
    -   `16px`: Component internal padding, spacing between list items.
    -   `20px`: Moderate spacing, often for form elements.
    -   `24px`: Standard component margin, spacing between cards.
    -   `32px`: Sectional padding, button padding.
    -   `48px`: Larger vertical spacing between content blocks.
    -   `64px`: Significant vertical and horizontal section padding.
    -   `96px`: Large section separators, hero section padding.
    -   `128px`: Extra large spacing for dramatic visual breaks.
-   **Grid & Container** *(Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density.)*:
    -   **Max Width**: `1280px` (inferred from screenshot)
    -   **Columns**: `12` (inferred from screenshot)
    -   **Gutter**: `24px` (inferred from screenshot)
    -   **Section Padding**: `96px` vertical, `64px` horizontal (inferred from screenshot)
-   **Whitespace Philosophy**: Phantom utilizes generous whitespace to create a sense of openness and calm. Elements are given ample breathing room, preventing visual clutter and guiding the user's eye through the content. This approach enhances readability and emphasizes key information and illustrations.
-   **Border Radius Scale**:
    -   `sm`: `16px` – Used for subtle rounding on inputs and small elements.
    -   `md`: `24px` – Standard for cards, larger containers, and some interactive elements.
    -   `lg`: `32px` – Applied to buttons and more prominent rounded sections.
    -   `full`: `96px` – Used for highly rounded or capsule-shaped buttons and circular elements.

## 6. Depth & Elevation
-   **Flat (z-0)**: `none` — Default state for most background elements and flat surfaces like the main page background (`#f4f2f4`).
-   **Card (z-1)**: `rgb(226, 223, 254) 0px 0px 4px 0px` — Used for standard cards and subtle elevated content blocks, providing a soft, tinted lift.
-   **Interactive (z-2)**: `0px 2px 8px rgba(0,0,0,0.08)` (inferred from screenshot) — Applied to interactive elements like dropdown items or hover states that need a slight lift.
-   **Overlay (z-3)**: `0px 4px 16px rgba(0,0,0,0.12)` (inferred from screenshot) — Used for transient elements like dropdown menus or tooltips.
-   **Sticky Header (z-10)**: `0px 2px 4px rgba(0,0,0,0.05)` (inferred from screenshot) — For the fixed navigation bar, ensuring it stays above scrolling content.
-   **Modal (z-20)**: `0px 8px 24px rgba(0,0,0,0.15)` (inferred from screenshot) — For full-screen modals or prominent overlays, ensuring they appear on top of all other content.

Shadow Philosophy: Phantom's elevation system is subtle and light, primarily using a soft, tinted shadow (`rgb(226, 223, 254)`) to create a sense of depth. Shadows are generally minimal, avoiding heavy or stark contrasts, and are used to gently lift elements from the background rather than creating strong separation.

## 7. Do's and Don'ts

### Do's
-   Always use `Phantom 700` for all headings (Display XL, LG, MD, Heading MD, SM) to maintain strong visual hierarchy.
-   Ensure primary body text (`Phantom 16px 400`) is always set on backgrounds with sufficient contrast, such as `#3c315b` on `#fdfcfe` (ratio 11.52, passes AAA).
-   Utilize the `96px` and `128px` spacing values to create generous vertical separation between major content sections.
-   Apply `border-radius: 96px` to the Primary Button for its distinctive capsule shape.
-   For interactive elements like the Text Input, ensure the `outline: 4px solid #ff7243` focus ring is always visible.
-   Pair `text-muted` (`#86848d`) with `surface-light` (`#fdfcfe`) for secondary information, as it provides an acceptable contrast ratio of 3.6 (passes AA-large).
-   Maintain a `line-height` of `1.5` for all body and caption text to ensure optimal readability.
-   Use `border-subtle` (`#e9e8ea`) for input borders and `border-strong` (`#3c315b`) for buttons to differentiate interactive element prominence.

### Don'ts
-   Never use `text-inverse` (`#fffdf8`) on `accent-light-purple` (`#f5f2ff`), as their contrast ratio of 1.09 fails AA and AAA.
-   Avoid introducing custom spacing values; stick strictly to the `4px` based scale: `4, 8, 12, 16, 20, 24, 32, 48, 64, 96, 128px`.
-   Do not apply `box-shadow: none` to cards; always use the `elevation.card` shadow (`rgb(226, 223, 254) 0px 0px 4px 0px`).
-   Refrain from using `Phantom 400` for any heading role; reserve `Phantom 700` for all headings.
-   Do not use `text-muted` (`#86848d`) as the main body text color on `background` (`#f4f2f4`) as it may reduce readability for longer content blocks.
-   Avoid applying `border-radius` values other than `16px`, `24px`, `32px`, or `96px` to components.
-   Do not use `accent-purple` (`#ab9ff2`) as the background for primary text; while `#3c315b` on `#ab9ff2` passes AA (ratio 5.03), it's not the primary brand pairing.
-   Do not use `background-color: transparent` for a Primary Button in its default state; it must always have `surface-medium` (`#e2dffe`).

## 8. Responsive Behavior
-   **Suggested Breakpoints**:
    -   **Mobile Small** (~375px): Typography scales down (e.g., Display MD to 48px), main navigation collapses into a hamburger menu.
    -   **Mobile Large** (~767px): Cards stack vertically, horizontal padding reduces to `24px`, larger touch targets for interactive elements.
    -   **Tablet** (~1023px): Layouts may shift to two columns, complex tables become scrollable, navigation might show a subset of links.
    -   **Desktop** (~1279px): Full 12-column grid is active, main navigation fully visible, generous `64px` horizontal padding.
    -   **Desktop Large** (>1280px): Content is centered within a `1280px` max-width container, maintaining ample whitespace.
-   **Touch Targets**:
    -   All interactive elements like buttons and links should have a minimum touch target size of `48px` by `48px` (inferred from screenshot).
    -   Ensure a minimum spacing of `16px` between touch targets to prevent accidental taps (inferred from screenshot).
-   **Collapsing Strategy**:
    -   **Navigation**: The top navigation bar collapses into a hamburger menu icon below `767px`, with the "Download Phantom" Primary Button often remaining visible.
    -   **Cards**: Multi-column card layouts transition to a single-column stack on screens smaller than `767px`, maintaining `24px` vertical spacing.
    -   **Typography**: Display headings (e.g., `display-xl`) scale down to `64px` or `48px` on mobile to fit screen width and maintain readability.
    -   **Padding**: Horizontal section padding reduces from `64px` to `24px` on mobile, and vertical padding may also be slightly reduced.
    -   **Forms**: Multi-field form layouts (if any) convert to a single-column arrangement on mobile, with inputs taking full width.

## 9. Agent Prompt Guide
-   **Quick Color Reference**:
    -   primary: `#3c315b`
    -   background: `#f4f2f4`
    -   text-primary: `#3c315b`
    -   text-inverse: `#fffdf8`
    -   text-muted: `#86848d`
    -   surface-light: `#fdfcfe`
    -   surface-medium: `#e2dffe`
    -   surface-dark: `#1c1c1c`
    -   accent-purple: `#ab9ff2`
    -   accent-light-purple: `#f5f2ff`
    -   accent-blue: `#4a87f2`
    -   accent-yellow: `#ffffc4`
    -   accent-pink: `#ffdadc`
    -   accent-green: `#2ec08b`
    -   border-subtle: `#e9e8ea`
    -   border-strong: `#3c315b`
    -   focus-ring: `#ff7243`
-   **Iteration Guide**:
    1.  Always use `Phantom` font for all text elements.
    2.  Set all headings to `font-weight: 700`.
    3.  Ensure primary calls to action use the Primary Button style with `border-radius: 96px`.
    4.  Apply `border-radius: 24px` to all Card components.
    5.  Use `padding: 32px 32px` for the Primary Button and `16px 32px` for the Secondary Button.
    6.  For Text Inputs, apply `border: 1px solid #e9e8ea` and a `4px solid #ff7243` outline on `:focus`.
    7.  Maintain `line-height: 1.5` for all body and caption text.
    8.  Utilize spacing values from the `4px` scale (`4, 8, 12, 16, 20, 24, 32, 48, 64, 96, 128px`).
    9.  Implement hover states with `transition: opacity 0.2s cubic-bezier(0.22, 1, 0.36, 1)` or `transform 0.2s cubic-bezier(0.22, 1, 0.36, 1)`.
    10. Ensure `#3c315b` text on `#fdfcfe` backgrounds for AAA contrast.
    11. Implement mobile layouts by collapsing navigation below `767px` and stacking multi-column sections.
    12. Apply `rgb(226, 223, 254) 0px 0px 4px 0px` as the default shadow for Card components.