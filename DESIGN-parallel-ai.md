---
name: Parallel
url: https://parallel.ai
colors:
  primary: '#ff590a'
  primary-hover: '#fb631b'
  background: '#ffffff'
  background-secondary: '#eeeeee'
  background-light: '#f6f6f6'
  background-tint: '#f5f4f1'
  text-primary: '#181818'
  text-secondary: '#858483'
  text-tertiary: '#5c5b59'
  text-muted: '#adadac'
  text-inverse: '#ffffff'
  text-link: '#0d6ea5'
  text-link-hover: '#fb631b'
  border: '#e5e5e5'
  border-secondary: '#d6d6d6'
  blue-accent-light: '#8fb6cc'
  blue-accent-medium: '#bcd3e0'
  orange-accent-light: '#f4793f'
  green-accent: '#00ae4c'
  dark-surface: '#434343'
  disabled-bg: '#858483'
  disabled-text: '#adadac'
  input-focus-border: '#8fb6cc'
typography:
  display:
    family: 'gerstnerProgramm'
    size: 32px
    weight: 700
    line-height: 1.2
  heading-two:
    family: 'gerstnerProgramm'
    size: 26px
    weight: 700
    line-height: 1.2
  heading-three:
    family: 'gerstnerProgramm'
    size: 20px
    weight: 400
    line-height: 1.5
  body:
    family: 'gerstnerProgramm'
    size: 16px
    weight: 400
    line-height: 1.5
  body-sm:
    family: 'gerstnerProgramm'
    size: 13px
    weight: 400
    line-height: 1.5
  caption:
    family: 'gerstnerProgramm'
    size: 12px
    weight: 400
    line-height: 1.5
  mono:
    family: 'ftSystemMono'
    size: 14px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [0, 4, 8, 12, 16, 20, 24, 32, 40]
radius:
  xxs: 1px
  xs: 2px
  sm: 4px
  md: 6px
elevation:
  card: 'rgba(0, 0, 0, 0.03) 0px 1.5px 0.75px 0px, rgba(0, 0, 0, 0.02) 0px 3px 0.5px 0px, rgba(0, 0, 0, 0.01) 0px 5px 0.5px 0px'
  card-hover: 'rgba(0, 0, 0, 0.09) 0px 96px 76px, rgba(0, 0, 0, 0.07) 0px 40px 32px, rgba(0, 0, 0, 0.055) 0px 21px 17px'
  input-focus: 'rgba(0, 0, 0, 0.01) 0px 3px 1px, rgba(0, 0, 0, 0.02) 0px 2px 1px, rgba(0, 0, 0, 0.03) 0px 1px 1px, rgba(0, 0, 0, 0.01) 0'
  interactive-lift: 'rgba(0, 0, 0, 0.02) 0px 0px 0px 0.6px, rgba(0, 0, 0, 0.1) 0px 1.2px 1.2px 0px, rgba(0, 0, 0, 0.12) 0px 2.4px 3.6px -2.4px'
  modal: 'rgba(0, 0, 0, 0.25) 0px 4px 4px 0px'
layout:
  max-width: 1280px
  columns: 12
  gutter: 24px
  breakpoints:
    mobile-small: 440px
    mobile-large: 640px
    tablet: 767px
    desktop: 1160px
    desktop-large: 1600px
motion:
  duration-fast: '0.15s'
  duration-base: '0.18s'
  duration-medium: '0.3s'
  duration-slow: '0.7s'
  easing-standard: 'cubic-bezier(0.22, 1, 0.36, 1)'
  easing-ease-out: 'cubic-bezier(.3,.7,.2,1)'
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.text-inverse}'
    radius: '{radius.xxs}'
    padding: '12px 24px'
  card:
    bg: '{colors.background}'
    radius: '{radius.sm}'
    shadow: '{elevation.card}'
  input:
    bg: '{colors.background}'
    border: '1px solid {colors.border}'
    radius: '{radius.xxs}'
    focus-border: '{colors.input-focus-border}'
---

# Design System Inspired by Parallel

## 1. Visual Theme & Atmosphere
Parallel's design system conveys a sense of technical precision and data-driven intelligence through a clean, structured aesthetic. The primary brand color, a vibrant orange (`#ff590a`), serves as a focal point for calls to action and key interactive elements, contrasting sharply with a predominantly neutral palette of `#ffffff` backgrounds and `#181818` text. Typography relies heavily on the `gerstnerProgramm` serif font for headings and body, lending a sophisticated yet legible tone, while `ftSystemMono` is reserved for code and technical labels, reinforcing the platform's developer-centric nature. The layout features ample whitespace and subtle, layered shadows, creating a sense of depth and focus on content.

The visual experience is enhanced by dynamic elements, including two autoplay videos and several CSS animations, which introduce subtle motion and interactivity without distracting from the core information. Card elements (`.pw-home .qcard`, `.pw-home .prompt-card`) exhibit a distinct hover effect, lifting with an exaggerated shadow (`rgba(0, 0, 0, 0.09) 0px 96px 76px`) and a `translateY(-4px)` transform, signaling interactivity. The presence of grid-like patterns and subtle background textures (`#eeeeee`, `#f5f4f1`) further grounds the design in a structured, analytical context.

**Key Characteristics**
-   Primary brand accent: `#ff590a` orange for CTAs.
-   Dual typeface system: `gerstnerProgramm` and `ftSystemMono`.
-   Dominant neutral palette: `#ffffff` backgrounds, `#181818` text.
-   Subtle, layered shadows for depth, like `{elevation.card}`.
-   Generous whitespace, with `4px` based spacing scale.
-   Interactive elements feature `translateY` and shadow transforms on hover.
-   Minimal border radii, with `{radius.xxs}` (`1px`) and `{radius.sm}` (`4px`).

## 2. Color Palette & Roles

-   **Primary**:
    -   `primary` (`#ff590a`) — The core brand orange, used for primary calls to action, active states, and key highlights.
    -   `primary-hover` (`#fb631b`) — A slightly darker orange, used for hover states on primary interactive elements and as a general text accent.

-   **Accent Colors**:
    -   `blue-accent-light` (`#8fb6cc`) — A soft, muted blue used for subtle background tints and input focus outlines.
    -   `blue-accent-medium` (`#bcd3e0`) — A slightly darker blue, used for decorative elements or secondary highlights.
    -   `orange-accent-light` (`#f4793f`) — A lighter shade of orange, observed in specific link hover states.
    -   `green-accent` (`#00ae4c`) — Used for success indicators or specific feature highlights.

-   **Interactive**:
    -   `text-link` (`#0d6ea5`) — Standard blue for inline text links.
    -   `text-link-hover` (`#fb631b`) — The primary-hover orange, indicating an interactive link state.
    -   `input-focus-border` (`#8fb6cc`) — The light blue accent, used for the outline color on focused input fields.

-   **Neutral Scale**:
    -   `background` (`#ffffff`) — The predominant background color for the main content areas.
    -   `background-secondary` (`#eeeeee`) — A light grey background, used for subtle section breaks or disabled states.
    -   `background-light` (`#f6f6f6`) — A very light grey, used for subtle background variations.
    -   `background-tint` (`#f5f4f1`) — A warm, off-white tint used for specific content sections.
    -   `text-primary` (`#181818`) — The main dark text color for headings and body content.
    -   `text-secondary` (`#858483`) — A medium grey, used for secondary text, metadata, and inactive states.
    -   `text-tertiary` (`#5c5b59`) — A darker grey, used for specific interactive text on hover.
    -   `text-muted` (`#adadac`) — A lighter grey, used for disabled text or subtle hints.
    -   `text-inverse` (`#ffffff`) — White text, used on dark backgrounds or primary buttons.
    -   `dark-surface` (`#434343`) — A dark background color, used for specific sections or elements (e.g., footer).

-   **Surface & Borders**:
    -   `border` (`#e5e5e5`) — A light grey border color, used for separating elements and defining input fields.
    -   `border-secondary` (`#d6d6d6`) — A slightly darker grey border, used for more subtle divisions or decorative lines.

## 3. Typography Rules

-   **Font Family**:
    -   Primary: `'gerstnerProgramm', 'gerstnerProgramm Fallback', sans-serif`
    -   Monospace: `'ftSystemMono', 'ftSystemMono Fallback', monospace`

-   **Hierarchy**:
    -   **Display**: `gerstnerProgramm` `32px` `700` · line-height `1.2` · tracking `none` · Used for prominent hero headlines.
    -   **H2**: `gerstnerProgramm` `26px` `700` · line-height `1.2` · tracking `none` · Used for major section titles.
    -   **H3**: `gerstnerProgramm` `20px` `400` · line-height `1.5` · tracking `none` · Used for subheadings and feature titles.
    -   **Body**: `gerstnerProgramm` `16px` `400` · line-height `1.5` · tracking `none` · Standard text for paragraphs and long-form content.
    -   **Body Small**: `gerstnerProgramm` `13px` `400` · line-height `1.5` · tracking `none` · Used for secondary navigation, small descriptions, and labels.
    -   **Caption**: `gerstnerProgramm` `12px` `400` · line-height `1.5` · tracking `none` · Used for legal text, timestamps, and very fine print.
    -   **Code/Mono**: `ftSystemMono` `14px` `400` · line-height `1.5` · tracking `0.05em` · Used for code snippets, technical terms, and command-line prompts.

-   **Principles**:
    -   Headings (`Display`, `H2`) leverage the bold `700` weight of `gerstnerProgramm` to establish clear visual hierarchy and impact.
    -   Body and secondary text (`H3`, `Body`, `Body Small`, `Caption`) use the `400` weight of `gerstnerProgramm` for optimal readability and a softer appearance.
    -   The `ftSystemMono` typeface is strictly reserved for technical contexts, ensuring a clear distinction for code and system-level information.
    -   Generous line heights (1.2 to 1.5) are applied across the typographic scale to enhance readability and visual comfort.
    -   Tracking is generally `none` for `gerstnerProgramm` but `0.05em` for `ftSystemMono` to improve character distinction in code.

## 4. Component Stylings

### Buttons

Buttons feature subtle `1px` rounding and distinct hover/active states, with transitions for a responsive feel.

#### Primary Button
A prominent orange button for primary calls to action, with white text.

```css
.button-primary {
  background-color: var(--colors-primary, #ff590a);
  color: var(--colors-text-inverse, #ffffff);
  font-family: var(--typography-body-family, 'gerstnerProgramm');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  padding: 12px 24px; /* inferred from screenshot */
  border: none;
  border-radius: var(--radius-xxs, 1px);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, cubic-bezier(.3,.7,.2,1)),
              transform var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, cubic-bezier(.3,.7,.2,1));
}

.button-primary:hover {
  background-color: var(--colors-primary-hover, #fb631b);
}

.button-primary:active {
  transform: scale(0.97); /* inferred from pseudoStates.active for .pw-home .hero-field__run */
}

.button-primary:disabled {
  background-color: var(--colors-disabled-bg, #858483); /* from pseudoStates.disabled for .portal-module__XlPxua__button */
  color: var(--colors-disabled-text, #adadac); /* from pseudoStates.disabled for .portal-module__XlPxua__button */
  cursor: default;
}
```

#### Secondary Button
A neutral button for secondary actions, with dark text and a light border.

```css
.button-secondary {
  background-color: var(--colors-background, #ffffff);
  color: var(--colors-text-primary, #181818);
  font-family: var(--typography-body-family, 'gerstnerProgramm');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  padding: 12px 24px; /* inferred from screenshot */
  border: 1px solid var(--colors-border, #e5e5e5);
  border-radius: var(--radius-xxs, 1px);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, cubic-bezier(.3,.7,.2,1)),
              border-color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, cubic-bezier(.3,.7,.2,1)),
              color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, cubic-bezier(.3,.7,.2,1));
}

.button-secondary:hover {
  background-color: var(--colors-background-secondary, #eeeeee);
  border-color: var(--colors-border-secondary, #d6d6d6); /* inferred from screenshot */
}

.button-secondary:active {
  transform: scale(0.97); /* inferred from screenshot */
}

.button-secondary:disabled {
  background-color: var(--colors-background-secondary, #eeeeee);
  color: var(--colors-text-muted, #adadac);
  border-color: var(--colors-border, #e5e5e5);
  cursor: default;
}
```

#### Ghost Button
A text-only button for tertiary actions, often within content.

```css
.button-ghost {
  background-color: transparent;
  color: var(--colors-text-secondary, #858483);
  font-family: var(--typography-body-sm-family, 'gerstnerProgramm');
  font-size: var(--typography-body-sm-size, 13px);
  font-weight: var(--typography-body-sm-weight, 400);
  padding: 8px 12px; /* inferred from screenshot */
  border: none;
  border-radius: var(--radius-xxs, 1px);
  cursor: pointer;
  transition: color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, cubic-bezier(.3,.7,.2,1));
}

.button-ghost:hover {
  color: var(--colors-text-primary, #181818);
}

.button-ghost:active {
  color: var(--colors-text-tertiary, #5c5b59); /* inferred from screenshot */
  transform: scale(0.98); /* inferred from screenshot */
}

.button-ghost:disabled {
  color: var(--colors-text-muted, #adadac);
  cursor: default;
}
```

### Cards & Containers

Cards are minimal with subtle shadows and a distinct hover effect that lifts them.

#### Standard Card
A basic container for content, featuring a light background and a subtle shadow.

```css
.card {
  background-color: var(--colors-background, #ffffff);
  color: var(--colors-text-primary, #181818);
  padding: 24px; /* inferred from screenshot */
  border: 1px solid var(--colors-border, #e5e5e5); /* inferred from screenshot */
  border-radius: var(--radius-sm, 4px);
  box-shadow: var(--elevation-card, rgba(0, 0, 0, 0.03) 0px 1.5px 0.75px 0px, rgba(0, 0, 0, 0.02) 0px 3px 0.5px 0px, rgba(0, 0, 0, 0.01) 0px 5px 0.5px 0px);
  transition: transform var(--motion-duration-base, 0.18s) var(--motion-easing-standard, cubic-bezier(0.22, 1, 0.36, 1)),
              box-shadow var(--motion-duration-base, 0.18s) var(--motion-easing-standard, cubic-bezier(0.22, 1, 0.36, 1));
}

.card:hover {
  transform: translateY(-4px); /* from pseudoStates.hover for .pw-home .qcard */
  box-shadow: var(--elevation-card-hover, rgba(0, 0, 0, 0.09) 0px 96px 76px, rgba(0, 0, 0, 0.07) 0px 40px 32px, rgba(0, 0, 0, 0.055) 0px 21px 17px);
}
```

### Inputs & Forms

Input fields are clean and minimal, with a clear focus state indicated by a blue outline.

#### Text Input
A standard text input field, with a subtle border and a distinct focus ring.

```css
.input-text {
  background-color: var(--colors-background, #ffffff);
  color: var(--colors-text-primary, #181818);
  font-family: var(--typography-body-family, 'gerstnerProgramm');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  padding: 10px 12px; /* inferred from screenshot */
  border: 1px solid var(--colors-border, #e5e5e5);
  border-radius: var(--radius-xxs, 1px);
  transition: border-color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, cubic-bezier(.3,.7,.2,1)),
              box-shadow var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, cubic-bezier(.3,.7,.2,1));
}

.input-text:focus {
  outline: 2px solid var(--colors-input-focus-border, #8fb6cc); /* from pseudoStates.focus for .portal-module__XlPxua__input */
  outline-offset: 2px; /* inferred from pseudoStates.focus for .pw-views .tiers__knob */
  border-color: var(--colors-input-focus-border, #8fb6cc); /* inferred from screenshot */
  box-shadow: var(--elevation-input-focus, rgba(0, 0, 0, 0.01) 0px 3px 1px, rgba(0, 0, 0, 0.02) 0px 2px 1px, rgba(0, 0, 0, 0.03) 0px 1px 1px, rgba(0, 0, 0, 0.01) 0);
}

.input-text:disabled {
  background-color: var(--colors-background-secondary, #eeeeee);
  color: var(--colors-text-muted, #adadac);
  border-color: var(--colors-border, #e5e5e5);
  cursor: not-allowed;
}
```

#### Form Label
Standard label for form fields.

```css
.form-label {
  color: var(--colors-text-primary, #181818);
  font-family: var(--typography-body-sm-family, 'gerstnerProgramm');
  font-size: var(--typography-body-sm-size, 13px);
  font-weight: var(--typography-body-sm-weight, 400);
  margin-bottom: var(--spacing-4, 4px);
  display: block;
}
```

#### Checkbox/Radio
(None observed in source)

### Navigation

The top navigation bar features subtle styling and clear interactive states for links.

#### Top Navigation Bar
The main header navigation bar, fixed at the top.

```css
.nav-bar {
  background-color: var(--colors-background, #ffffff);
  color: var(--colors-text-primary, #181818);
  height: 64px; /* inferred from screenshot */
  padding: 0 var(--spacing-24, 24px); /* inferred from screenshot */
  border-bottom: 1px solid var(--colors-border, #e5e5e5); /* inferred from screenshot */
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: sticky;
  top: 0;
  z-index: 30; /* from elevation.zIndexValues for header.w-container.not-machine:sticky */
}
```

#### Navigation Link
Individual links within the navigation bar.

```css
.nav-link {
  color: var(--colors-text-secondary, #858483);
  font-family: var(--typography-body-sm-family, 'gerstnerProgramm');
  font-size: var(--typography-body-sm-size, 13px);
  font-weight: var(--typography-body-sm-weight, 400);
  text-decoration: none;
  padding: var(--spacing-8, 8px) var(--spacing-12, 12px); /* inferred from screenshot */
  transition: color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, cubic-bezier(.3,.7,.2,1));
}

.nav-link:hover {
  color: var(--colors-text-primary, #181818);
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--colors-text-link, #0d6ea5); /* inferred from active:text-primary class */
  font-weight: var(--typography-body-sm-weight, 400); /* remains same */
}
```

#### Dropdown Menu
(None explicitly visible, inferring based on general style)

```css
.dropdown-menu {
  background-color: var(--colors-background, #ffffff);
  border: 1px solid var(--colors-border, #e5e5e5);
  border-radius: var(--radius-sm, 4px);
  box-shadow: var(--elevation-card, rgba(0, 0, 0, 0.03) 0px 1.5px 0.75px 0px, rgba(0, 0, 0, 0.02) 0px 3px 0.5px 0px, rgba(0, 0, 0, 0.01) 0px 5px 0.5px 0px); /* inferred from screenshot */
  padding: var(--spacing-8, 8px) 0;
  min-width: 160px; /* inferred from screenshot */
  z-index: 20; /* inferred from zIndexValues */
}

.dropdown-menu-item {
  color: var(--colors-text-primary, #181818);
  font-family: var(--typography-body-sm-family, 'gerstnerProgramm');
  font-size: var(--typography-body-sm-size, 13px);
  font-weight: var(--typography-body-sm-weight, 400);
  padding: var(--spacing-8, 8px) var(--spacing-16, 16px);
  text-decoration: none;
  display: block;
  transition: background-color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, cubic-bezier(.3,.7,.2,1));
}

.dropdown-menu-item:hover {
  background-color: var(--colors-background-secondary, #eeeeee);
}
```

### Links

Links are clearly distinguishable with blue text and an orange hover state.

#### Standard Link
Inline text links with a default underline.

```css
.link-standard {
  color: var(--colors-text-link, #0d6ea5);
  text-decoration: underline;
  transition: color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, cubic-bezier(.3,.7,.2,1));
}

.link-standard:hover {
  color: var(--colors-text-link-hover, #fb631b);
}

.link-standard:visited {
  color: var(--colors-text-link, #0d6ea5); /* inferred from screenshot */
}
```

#### Secondary Link
Links that appear within secondary content or as part of a larger interactive block, often without an initial underline.

```css
.link-secondary {
  color: var(--colors-text-secondary, #858483);
  text-decoration: none;
  transition: color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, cubic-bezier(.3,.7,.2,1)),
              text-decoration var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, cubic-bezier(.3,.7,.2,1));
}

.link-secondary:hover {
  color: var(--colors-text-primary, #181818);
  text-decoration: underline;
}

.link-secondary:visited {
  color: var(--colors-text-secondary, #858483); /* inferred from screenshot */
}
```

### Badges
(none observed in source)

## 5. Layout Principles

-   **Spacing System**: Parallel utilizes a `4px` base unit, creating a consistent and harmonious spacing system.
    -   Scale: `0, 4, 8, 12, 16, 20, 24, 32, 40` px.
    -   Usage Context:
        -   `0px`: Reset for margins/padding.
        -   `4px`: Smallest internal padding, spacing between icons and text.
        -   `8px`: Standard small spacing, padding for dropdown items.
        -   `12px`: Spacing between minor elements, button horizontal padding.
        -   `16px`: Medium spacing, internal card padding.
        -   `20px`: Moderate spacing, often between related content blocks.
        -   `24px`: Section padding, spacing between major components.
        -   `32px`: Larger vertical spacing between sections.
        -   `40px`: Generous spacing for distinct content separation.

-   **Grid & Container**:
    The primary content is constrained within a `1280px` maximum width, centered on the page. A `12-column` grid is implicitly used for content distribution, with a `24px` gutter between columns to maintain clarity. Main sections typically feature `64px` of vertical padding.

-   **Whitespace Philosophy**: Parallel embraces generous whitespace to create a clean, uncluttered interface that directs user focus. Ample padding and margins around content blocks prevent visual density, allowing elements to breathe. This approach emphasizes the content itself, making complex information digestible and enhancing readability, particularly in data-heavy displays.

-   **Border Radius Scale**:
    -   `xxs` (`1px`): Applied for minimal rounding on interactive elements like buttons and input fields, providing a subtle softness.
    -   `xs` (`2px`): Used for slightly more rounded elements or smaller components.
    -   `sm` (`4px`): Standard radius for cards and larger containers, offering a friendly yet professional appearance.
    -   `md` (`6px`): Used for specific larger elements or where a more pronounced curve is desired.

## 6. Depth & Elevation

Parallel employs a subtle, layered elevation system, primarily using shadows to denote hierarchy and interactivity.

-   **Flat (z-0)**: `none` — Used for background elements, base surfaces, and non-interactive content.
-   **Base (z-1)**: `rgba(0, 0, 0, 0.03) 0px 1.5px 0.75px 0px, rgba(0, 0, 0, 0.02) 0px 3px 0.5px 0px, rgba(0, 0, 0, 0.01) 0px 5px 0.5px 0px` — Applied to standard cards and content blocks, providing a subtle lift from the background.
-   **Interactive Lift (z-2)**: `rgba(0, 0, 0, 0.02) 0px 0px 0px 0.6px, rgba(0, 0, 0, 0.1) 0px 1.2px 1.2px 0px, rgba(0, 0, 0, 0.12) 0px 2.4px 3.6px -2.4px` — Used for interactive elements that slightly elevate on hover or focus, such as smaller interactive cards or controls.
-   **Sticky Header (z-30)**: `none` (shadow is applied via `border-bottom` on `nav-bar`) — Reserved for the sticky top navigation bar to ensure it remains above content.
-   **Modal/Overlay (z-20)**: `rgba(0, 0, 0, 0.25) 0px 4px 4px 0px` — Used for modal dialogs, dropdowns, or tooltips to ensure they appear above all other content.

**Shadow Philosophy**: Parallel's shadow philosophy is about subtle differentiation rather than dramatic depth. Shadows are typically light and diffused, creating a sense of layered content without appearing heavy. The `card-hover` shadow is an exception, providing a more pronounced visual cue to indicate interactivity and a "lifting" effect. Focus rings use a light `input-focus` shadow in combination with a colored outline for clarity.

## 7. Do's and Don'ts

### Do's
-   Use `gerstnerProgramm` 700 for Display (`32px`) and H2 (`26px`) to establish strong visual hierarchy.
-   Ensure body text (`16px`/`400` `gerstnerProgramm`) on `#ffffff` backgrounds maintains AAA contrast (ratio 17.76).
-   Apply `{colors.primary}` (`#ff590a`) exclusively for primary calls to action and key brand highlights.
-   Maintain `4px` increments from the spacing scale for consistent internal component padding and element separation.
-   Use `{radius.xxs}` (`1px`) for subtle corner rounding on interactive elements like buttons and inputs.
-   Pair `#181818` text on `#eeeeee` backgrounds for AAA contrast (ratio 15.3).
-   Utilize `ftSystemMono` (`14px`/`400`) for all code blocks and technical labels.
-   Apply `transform: translateY(-4px)` and `{elevation.card-hover}` shadow on Card hover states.
-   Use `{colors.text-link}` (`#0d6ea5`) for standard links, transitioning to `{colors.text-link-hover}` (`#fb631b`) on hover.

### Don'ts
-   Avoid using `#858483` text on `#ffffff` backgrounds, as its 3.73 ratio only passes AA-large.
-   Do not use `#ff590a` for general body text; reserve it for interactive elements.
-   Never introduce custom spacing values outside the `[0, 4, 8, 12, 16, 20, 24, 32, 40]` scale.
-   Do not apply shadows other than `{elevation.card}` to standard cards in their resting state.
-   Avoid using `ftSystemMono` for primary headings or long-form body content.
-   Do not use `text-decoration: underline` for Secondary Links in their default state.
-   Never use a `border-radius` larger than `{radius.sm}` (`4px`) on standard components.
-   Do not use `#fb631b` on `#ffffff` for primary text, its 3.04 ratio fails AA.
-   Avoid using `text-secondary` (`#858483`) for critical information on light backgrounds due to lower contrast.

## 8. Responsive Behavior

-   **Suggested Breakpoints**:
    -   **Mobile Small** (~440px): Stack single-column layouts; adjust typography to `body-sm`.
    -   **Mobile Large** (~640px): Refine spacing; enable two-column layouts where appropriate.
    -   **Tablet** (~767px): Navigation collapses to a hamburger menu; cards may stack or reflow.
    -   **Desktop** (~1160px): Full desktop navigation; multi-column layouts become standard.
    -   **Desktop Large** (~1600px): Max width container expands; additional content density or larger margins.

-   **Touch Targets**:
    -   Interactive elements like buttons and links should maintain a minimum touch target size of `44px` by `44px` (inferred).
    -   Ensure a minimum of `8px` spacing between adjacent touch targets to prevent accidental activation (inferred).

-   **Collapsing Strategy**:
    -   **Navigation**: The main navigation bar (`nav-bar`) transitions from a horizontal list to a hamburger menu at `tablet` breakpoint.
    -   **Cards**: Cards (`card`) will reflow from multi-column grids to single-column stacking on `mobile-large` and `tablet` breakpoints.
    -   **Typography**: Display and heading sizes may scale down by `20-30%` on `mobile-small` to fit smaller viewports.
    -   **Padding**: Section vertical padding may reduce from `64px` to `32px` on `mobile-large` to optimize vertical space.
    -   **Forms**: Complex form layouts with multiple columns will collapse to a single column on `mobile-large` breakpoints.
    -   **Spacing**: Horizontal spacing between elements will generally reduce by `50%` on `mobile-small` to maximize content area.

## 9. Agent Prompt Guide

-   **Quick Color Reference**:
    -   `primary`: `#ff590a`
    -   `primary-hover`: `#fb631b`
    -   `background`: `#ffffff`
    -   `background-secondary`: `#eeeeee`
    -   `background-light`: `#f6f6f6`
    -   `background-tint`: `#f5f4f1`
    -   `text-primary`: `#181818`
    -   `text-secondary`: `#858483`
    -   `text-tertiary`: `#5c5b59`
    -   `text-muted`: `#adadac`
    -   `text-inverse`: `#ffffff`
    -   `text-link`: `#0d6ea5`
    -   `text-link-hover`: `#fb631b`
    -   `border`: `#e5e5e5`
    -   `border-secondary`: `#d6d6d6`
    -   `blue-accent-light`: `#8fb6cc`
    -   `blue-accent-medium`: `#bcd3e0`
    -   `orange-accent-light`: `#f4793f`
    -   `green-accent`: `#00ae4c`
    -   `dark-surface`: `#434343`
    -   `disabled-bg`: `#858483`
    -   `disabled-text`: `#adadac`
    -   `input-focus-border`: `#8fb6cc`

-   **Iteration Guide**:
    1.  Always use `gerstnerProgramm` as the primary font and `ftSystemMono` for code/technical labels.
    2.  Ensure all primary CTAs use `{colors.primary}` (`#ff590a`) with `{colors.text-inverse}` (`#ffffff`) text.
    3.  Apply `{radius.xxs}` (`1px`) for buttons and inputs, and `{radius.sm}` (`4px`) for cards.
    4.  Utilize the `4px` spacing base for all layout and component padding, selecting values from the `spacing.scale`.
    5.  Implement `{elevation.card}` for default card shadows and `{elevation.card-hover}` for hover states, including `transform: translateY(-4px)`.
    6.  Ensure all text inputs have a `1px` `{colors.border}` and a `2px` `{colors.input-focus-border}` outline on focus.
    7.  Standard links should be `{colors.text-link}` (`#0d6ea5`) and underline, changing to `{colors.text-link-hover}` (`#fb631b`) on hover.
    8.  Body text (`16px`/`400` `gerstnerProgramm`) on `{colors.background}` (`#ffffff`) must maintain AAA contrast.
    9.  The Top Navigation Bar should be sticky (z-index `30`) and collapse to a hamburger menu at the `tablet` breakpoint (`767px`).
    10. Button hover/active states should include `transition: background-color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-out, cubic-bezier(.3,.7,.2,1))`.
    11. On mobile breakpoints, ensure touch targets are at least `44px` by `44px` with `8px` minimum spacing.
    12. For dark backgrounds like `{colors.dark-surface}` (`#434343`), always use `{colors.text-inverse}` (`#ffffff`) for primary text.