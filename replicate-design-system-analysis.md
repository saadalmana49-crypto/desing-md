# Replicate Design System Analysis

> Source: https://replicate.com/  
> Measured: May 17, 2026  
> Analysis by DesignMD

---

---
name: Replicate
url: https://replicate.com/
colors:
  primary: '#000000'
  background: '#fcfcfc'
  surface: '#f0f0f0'
  text-primary: '#202020'
  text-inverse: '#ffffff'
  text-muted: '#646464'
  text-accent: '#ea2804'
  border: '#bbbbbb'
  dark-surface: '#202020'
  dark-text: '#ffffff'
typography:
  display:
    family: 'rb-freigeist-neue'
    size: 72px
    weight: 400
    line-height: 1.1
  heading:
    family: 'rb-freigeist-neue'
    size: 30px
    weight: 400
    line-height: 1.2
  body:
    family: 'basier-square'
    size: 16px
    weight: 400
    line-height: 1.5
  code:
    family: 'jetbrains-mono'
    size: 14px
    weight: 400
    line-height: 1.6
spacing:
  base: 4px
  scale: [4, 8, 12, 16, 24, 32, 48, 64, 96, 128]
radius:
  sm: 2px
  md: 4px
  full: 9999px
  none: 0px
elevation:
  interactive: 'rgba(0, 0, 0, 0.25) 0px 25px 50px -12px'
  accent-glow: 'rgb(228, 199, 103) 0px 1px 2px 0px'
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.text-inverse}'
    radius: '{radius.none}'
    padding: '12px 16px'
  card:
    bg: '{colors.background}'
    radius: '{radius.none}'
    border: '1px solid {colors.text-primary}'
    shadow: 'none'
---

## 1. Visual Theme & Atmosphere
Replicate's design system is a high-contrast, developer-first framework that balances utilitarian clarity with a bold, expressive brand identity. The core aesthetic is defined by its typography: massive `72px` headlines in the characterful `rb-freigeist-neue` font are set against clean, readable `16px` body copy in `basier-square`. This creates a confident, impactful hierarchy. The color palette is almost entirely monochrome, using `#fcfcfc` white, `#202020` text, and `#000000` for primary calls-to-action, which makes the rare use of accent color `#ea2804` for interactive states particularly effective.

The system's signature element is the vibrant, noisy gradient that transitions from pink to yellow in the hero section, providing a dramatic counterpoint to the otherwise stark, functional layout. This duality—expressive color paired with brutalist structure—is central to the brand. Components feature sharp `0px` border-radii, and separation is achieved with thin `1px` borders rather than shadows, reinforcing a precise, engineered feel. The presence of autoplaying videos and subtle CSS transitions on interaction provides a layer of dynamic feedback without compromising the clean, focused user experience.

**Key Characteristics:**
*   **Typographic Contrast:** `rb-freigeist-neue` at `72px` for display vs. `basier-square` at `16px` for body.
*   **Monochrome Core:** A strict palette of `#fcfcfc`, `#202020`, and `#000000` dominates the UI.
*   **Signature Gradient:** A vibrant pink-to-yellow noisy gradient serves as the primary visual flourish.
*   **Brutalist Components:** Sharp `0px` border-radius on buttons, inputs, and cards.
*   **Code-First:** `jetbrains-mono` is used for all code snippets, prioritizing developer readability.
*   **Border-Based Separation:** Thin `1px` borders are preferred over shadows for defining layout.
*   **Dark Mode Sections:** High-contrast dark sections use `#202020` backgrounds with `#ffffff` text.

## 2. Color Palette & Roles
The palette is minimal and high-contrast, relying on a neutral scale for structure and a single, powerful red for interactive accents.

### Primary
*   **Black (`#000000`)**: The primary action color, used for all major "Get Started" buttons and as a background for the dark "Scale" section.

### Neutral Scale
*   **White (`#fcfcfc`)**: The primary background color for the entire site, providing a bright, clean canvas.
*   **Near Black (`#202020`)**: The primary text color, ensuring high readability (15.88:1 contrast on white). Also used as a dark surface background.
*   **Medium Gray (`#646464`)**: Used for secondary or muted text, such as descriptions and metadata.
*   **Light Gray (`#bbbbbb`)**: Primarily used for borders and disabled text states. Its contrast on white is poor (1.87:1) and should not be used for body copy.
*   **White Inverse (`#ffffff`)**: Used for all text on dark (`#000000` or `#202020`) backgrounds.

### Surface & Borders
*   **Light Surface (`#f0f0f0`)**: A subtle off-white used for contained surfaces like the active tab in a code block.
*   **Border (`#bbbbbb`)**: The standard color for subtle borders around secondary buttons and inactive elements.

### Accent & Interactive
*   **Accent Red (`#ea2804`)**: The main accent color, used for link hover states and highlights within the dark-themed sections.

## 3. Typography Rules
Replicate uses a dual-family system: a distinctive display font for headlines and a neutral sans-serif for body and UI text. Code is given its own first-class monospace font.

*   **Font Family**:
    *   **Display/Heading**: `rb-freigeist-neue`, `sans-serif`
    *   **Body/UI**: `basier-square`, `sans-serif`
    *   **Monospace**: `jetbrains-mono`, `monospace`

*   **Hierarchy**:

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Display | rb-freigeist-neue | 72px | 400 | 1.1 | -0.02em (inferred) | Hero and major section titles. |
| H1 | rb-freigeist-neue | 48px | 400 | 1.2 | -0.01em (inferred) | Secondary page titles. |
| H2 | rb-freigeist-neue | 30px | 400 | 1.2 | normal | Section headings. |
| H3 | basier-square | 20px | 600 | 1.4 | normal | Sub-headings and card titles. |
| Body | basier-square | 16px | 400 | 1.5 | normal | Main paragraph and component text. |
| Caption | basier-square | 12px | 400 | 1.5 | normal | Metadata, legal text, small labels. |
| Code/Mono | jetbrains-mono | 14px | 400 | 1.6 | normal | All code examples and technical references. |

*   **Principles**:
    *   **Impactful Headlines**: Use `rb-freigeist-neue` exclusively for large, attention-grabbing titles. Its unique character is a core part of the brand.
    *   **Utilitarian Body**: `basier-square` provides a neutral, highly readable foundation for all informational and UI content.
    *   **Developer-Centric Readability**: `jetbrains-mono` is consistently applied to all code blocks, demonstrating a clear focus on the target audience.
    *   **Strict Weighting**: The system heavily favors a normal `400` weight for almost all text, using `600` only for specific sub-heading emphasis.

## 4. Component Stylings

### Buttons
Buttons are sharp, high-contrast, and have no border-radius. Interaction is communicated through subtle background shifts and a minimal transform.

**Primary Button**
Used for the most important actions, like "Get started for free".

```css
.btn-primary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 12px 16px;
  font-family: 'basier-square', sans-serif;
  font-size: 18px;
  font-weight: 400;
  color: var(--color-text-inverse, #ffffff);
  background-color: var(--color-primary, #000000);
  border: 1px solid var(--color-primary, #000000);
  border-radius: 0px;
  cursor: pointer;
  transition: background-color 0.2s ease-out, transform 0.1s ease-out;
}

.btn-primary:hover {
  background-color: var(--color-text-primary, #202020); /* inferred from screenshot */
  border-color: var(--color-text-primary, #202020); /* inferred from screenshot */
}

.btn-primary:active {
  transform: scale(0.98);
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  transform: none;
}
```

**Secondary Button**
For secondary actions, like "Push a model". It features a transparent background with a visible border.

```css
.btn-secondary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 8px 12px;
  font-family: 'basier-square', sans-serif;
  font-size: 16px;
  font-weight: 400;
  color: var(--color-text-primary, #202020);
  background-color: transparent;
  border: 1px solid var(--color-text-primary, #202020);
  border-radius: 0px;
  cursor: pointer;
  transition: background-color 0.2s ease-out, color 0.2s ease-out;
}

.btn-secondary:hover {
  background-color: var(--color-text-primary, #202020);
  color: var(--color-text-inverse, #ffffff);
}

.btn-secondary:active {
  background-color: var(--color-primary, #000000);
  transform: scale(0.98);
}

.btn-secondary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  background-color: transparent;
  color: var(--color-text-muted, #646464);
  border-color: var(--color-border, #bbbbbb);
}
```

**Ghost / Text Button**
Used for tertiary actions or within component groups, like language selection tabs.

```css
.btn-ghost {
  padding: 10px 8px;
  font-family: 'basier-square', sans-serif;
  font-size: 14px;
  font-weight: 400;
  color: var(--color-text-muted, #646464);
  background-color: transparent;
  border: none;
  border-bottom: 2px solid transparent; /* For active state */
  border-radius: 0;
  cursor: pointer;
  transition: color 0.2s ease-out, border-color 0.2s ease-out;
}

.btn-ghost:hover {
  color: var(--color-text-primary, #202020);
}

.btn-ghost[aria-selected="true"] {
  color: var(--color-text-primary, #202020);
  border-bottom-color: var(--color-text-primary, #202020);
}

.btn-ghost:disabled {
  color: var(--color-border, #bbbbbb);
  cursor: not-allowed;
}
```

### Cards & Containers
Cards are stark and defined by a single, thin black border. They do not use shadows for elevation.

```css
.card {
  background-color: var(--color-background, #fcfcfc);
  border: 1px solid var(--color-text-primary, #202020);
  border-radius: 0px;
  padding: 24px;
  transition: background-color 0.2s ease-out;
}

.card:hover {
  background-color: var(--color-surface, #f0f0f0); /* inferred from general hover patterns */
}
```

### Inputs & Forms
Form elements follow the same sharp, functional aesthetic. Focus is indicated by a subtle box-shadow ring.

```css
.form-input {
  width: 100%;
  padding: 10px 12px;
  font-family: 'basier-square', sans-serif;
  font-size: 16px;
  color: var(--color-text-primary, #202020);
  background-color: var(--color-background, #fcfcfc);
  border: 1px solid var(--color-border, #bbbbbb);
  border-radius: 0px;
  transition: border-color 0.2s ease-out, box-shadow 0.2s ease-out;
}

.form-input:focus {
  outline: none;
  border-color: var(--color-text-primary, #202020);
  box-shadow: 0 0 0 2px rgba(32, 32, 32, 0.2);
}

.form-input:disabled {
  opacity: 0.5;
  background-color: var(--color-surface, #f0f0f0);
  cursor: not-allowed;
}

.form-label {
  display: block;
  font-family: 'basier-square', sans-serif;
  font-size: 14px;
  font-weight: 600;
  color: var(--color-text-primary, #202020);
  margin-bottom: 8px;
}
```

### Navigation
Navigation is clean and text-based.

```css
.nav-link {
  padding: 8px 12px;
  font-family: 'basier-square', sans-serif;
  font-size: 16px;
  font-weight: 400;
  color: var(--color-text-primary, #202020);
  text-decoration: none;
  transition: color 0.2s ease-out;
}

.nav-link:hover {
  color: var(--color-text-muted, #646464);
}

.nav-link[aria-current="page"] {
  /* No specific active state observed, but could be a subtle underline */
  text-decoration: underline;
  text-decoration-thickness: 1px;
  text-underline-offset: 4px;
}
```

### Links
Standard text links are underlined on hover and adopt the accent red color.

```css
.link {
  color: var(--color-text-primary, #202020);
  text-decoration: underline;
  text-decoration-thickness: 1px;
  text-underline-offset: 2px;
  transition: color 0.2s ease-out;
}

.link:hover {
  color: var(--color-text-accent, #ea2804);
}

.link:visited {
  color: var(--color-text-primary, #202020); /* No distinct visited state observed */
}
```

### Badges
Used for filtering and tagging models. They are pill-shaped but with sharp corners.

```css
.badge {
  display: inline-block;
  padding: 4px 12px;
  font-family: 'basier-square', sans-serif;
  font-size: 14px;
  font-weight: 400;
  line-height: 1.5;
  color: var(--color-text-muted, #646464);
  background-color: var(--color-background, #fcfcfc);
  border: 1px solid var(--color-border, #bbbbbb);
  border-radius: 0px;
  cursor: pointer;
  transition: all 0.2s ease-out;
}

.badge:hover {
  color: var(--color-text-primary, #202020);
  border-color: var(--color-text-primary, #202020);
}

.badge[aria-pressed="true"] {
  color: var(--color-text-primary, #202020);
  background-color: var(--color-surface, #f0f0f0);
  border-color: var(--color-text-primary, #202020);
}
```

## 5. Layout Principles

*   **Spacing System**: The system is built on a 4px base unit, with a clear scale for consistent rhythm.
    *   **Base Unit**: 4px
    *   **Scale**: `[4, 8, 12, 16, 24, 32, 48, 64, 96, 128]`
    *   **Usage Context**:
        *   `4px`: Icon padding, tight spacing within components.
        *   `8px`: Gaps between text and icons, small component margins.
        *   `12px`, `16px`: Standard padding inside components like buttons and inputs.
        *   `24px`: Padding inside cards and containers.
        *   `32px`, `48px`: Spacing between elements within a section.
        *   `64px`, `96px`: Vertical spacing between major content sections.
        *   `128px`: Padding for hero sections.

*   **Grid & Container**:
    *   **Max Width**: ~1280px (inferred from screenshot)
    *   **Columns**: 12-column grid for primary content areas.
    *   **Section Padding**: Typically `64px` or `96px` vertically, with `24px` horizontally on smaller screens.

*   **Whitespace Philosophy**: Whitespace is used generously to create focus and separation. Large headlines are given ample room to breathe, and sections are clearly delineated with significant vertical margins. This prevents the dense, technical information from feeling overwhelming.

*   **Border Radius Scale**: The system heavily favors sharp corners.
    *   **`0px` (None)**: The default for all primary containers, buttons, and inputs.
    *   **`2px`, `4px` (Small)**: Used sparingly for minor elements like avatar images within a list.
    *   **`9999px` (Full)**: Reserved exclusively for circular elements like user avatars.

## 6. Depth & Elevation
Depth is used minimally and intentionally. The system prefers flat, border-defined layouts over layered, shadow-heavy interfaces. Shadows are reserved for transient, overlay elements like menus or modals.

| Level | Treatment | Use | Z-Index |
| :--- | :--- | :--- | :--- |
| z-1 | Backdrop | Background video overlays, decorative elements. | -1 |
| z-0 | Flat | Default for all base content, cards, and text. | 1 |
| z-1 | Interactive | Hovered cards, active elements. | 10 |
| z-2 | Header | The main site navigation header. | 20 |
| z-3 | Popover | Dropdown menus, tooltips. | 30 |
| z-4 | Toaster/Modal | Site-wide notifications and modal dialogs. | 9999 |

*   **Shadow Philosophy**: Shadows are a signal of temporary elevation, not a layout tool. The default state for all components is flat (`box-shadow: none`). The main shadow, `rgba(0, 0, 0, 0.25) 0px 25px 50px -12px`, is reserved for elements that appear above the main content flow, such as dropdowns. This makes their appearance a clear, unambiguous event.

## 7. Do's and Don'ts

### Do's
*   **Do** use `rb-freigeist-neue` at `48px` or larger for all page titles.
*   **Do** use `#202020` text on `#fcfcfc` backgrounds for primary body copy.
*   **Do** ensure all code snippets are set in `14px` `jetbrains-mono`.
*   **Do** use `0px` border-radius for all primary and secondary buttons.
*   **Do** keep primary CTAs solid `#000000` with `#ffffff` text.
*   **Do** use the spacing scale: `16px` for padding, `64px` for section separation.
*   **Do** highlight interactive text links with `#ea2804` on hover.
*   **Do** use a `1px solid #202020` border for defining model cards.
*   **Do** use the high-contrast dark theme (`#202020` background, `#ffffff` text) for feature sections.

### Don'ts
*   **Don't** use rounded corners on primary buttons, inputs, or cards.
*   **Don't** use `#bbbbbb` text on the `#fcfcfc` background; its 1.87:1 contrast ratio fails accessibility.
*   **Don't** use `basier-square` for H1/H2 headings; reserve it for body copy and H3+.
*   **Don't** apply shadows to static layout cards; use `1px` borders instead.
*   **Don't** use any color other than `#000000` for primary button backgrounds.
*   **Don't** invent spacing values like `18px` or `30px`; stick to the `4px` based scale.
*   **Don't** use gradients anywhere except the hero background and footer accent stripes.
*   **Don't** use a font-weight other than `400` for `rb-freigeist-neue` display text.

## 8. Responsive Behavior
*Note: The breakpoints below are measured from the source CSS and reflect the site's actual media queries.*

*   **Breakpoints**:

| Breakpoint Name | Width | Key Changes |
| :--- | :--- | :--- |
| Mobile | < 640px | Single-column layout. Navigation collapses into a hamburger menu. Font sizes are scaled down. |
| Tablet | 768px+ | Two-column layouts are introduced. Hero text size decreases. |
| Desktop | 1024px+ | Full navigation is visible. Main content uses a wider container. Three and four-column grids are common. |
| Desktop Large | 1280px+ | Maximum content width is reached. Whitespace and margins increase to fill the space. |

*   **Touch Targets**:
    *   All buttons and interactive elements should have a minimum height of `44px`.
    *   Ensure at least `8px` of space between adjacent touch targets.

*   **Collapsing Strategy**:
    *   **Navigation**: The primary navigation links collapse into a hamburger menu icon on mobile. The primary "Try for free" CTA remains visible.
    *   **Cards**: Grids of cards (e.g., model explorers) stack vertically into a single column on mobile.
    *   **Typography**: Display headlines (`72px`) are significantly reduced on mobile to prevent overflow and maintain readability.
    *   **Code Blocks**: Code snippets become horizontally scrollable on mobile to preserve formatting and prevent wrapping.
    *   **Spacing**: Vertical spacing between sections is reduced from `96px` to `48px` on mobile to improve content density.

## 9. Agent Prompt Guide

*   **Quick Color Reference**:
    *   `primary`: `#000000` (CTAs, dark sections)
    *   `background`: `#fcfcfc` (Main BG)
    *   `text-primary`: `#202020` (Body text)
    *   `text-inverse`: `#ffffff` (Text on dark)
    *   `text-muted`: `#646464` (Secondary text)
    *   `text-accent`: `#ea2804` (Link hover)
    *   `border`: `#bbbbbb` (Subtle borders)

*   **Iteration Guide**:
    1.  **CTAs**: Always use a solid `#000000` background with `#ffffff` text for primary buttons.
    2.  **Headings**: Always use `rb-freigeist-neue` with a `400` weight for H1/H2.
    3.  **Body Text**: Always use `basier-square` at `16px` with `400` weight.
    4.  **Code**: Always use `jetbrains-mono` at `14px`.
    5.  **Corners**: Always use `border-radius: 0px` for buttons, inputs, and cards.
    6.  **Spacing**: Always use values from the scale: `4, 8, 16, 24, 32, 64, 96, 128`.
    7.  **Separation**: Always use a `1px` border for card separation, not shadows.
    8.  **Interaction**: Always use `#ea2804` for the hover state of text links.
    9.  **Contrast**: Always use `#202020` text on `#fcfcfc` backgrounds for body copy to meet AAA standards.
    10. **Layout**: Default to a single-column layout below `640px`.
    11. **Dark Sections**: When creating a dark section, use `#202020` as the background and `#ffffff` for all text.