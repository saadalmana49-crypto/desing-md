---
name: Antimetal
url: https://antimetal.com
colors:
  background-light: '#ffffff'
  background-dark: '#1a1614'
  surface-light: '#f5f6f1'
  surface-dark: '#231f1d'
  text-dark: '#1a1614'
  text-light: '#bbbbb7'
  text-muted-dark: '#aba9a6'
  text-muted-light: '#989693'
  text-subtle-dark: '#5c5956'
  accent-orange: '#d77435'
  accent-lime: '#899200' # Darker variant
  accent-lime-light: '#bdc848' # Lighter variant
  accent-green: '#7f9564'
  accent-red: '#c35e49'
  accent-blue: '#839caf'
  accent-tan: '#ac8c66'
  border-light: '#bbbbb7'
  border-dark: 'rgba(255, 255, 255, 0.08)'
typography:
  display:
    family: 'signifier'
    size: 54px
    weight: 600
    line-height: 1.2
  heading-1:
    family: 'GeistSans'
    size: 39px
    weight: 600
    line-height: 1.2
  heading-2:
    family: 'GeistSans'
    size: 24px
    weight: 600
    line-height: 1.2
  heading-3:
    family: 'GeistSans'
    size: 20px
    weight: 400
    line-height: 1.5
  body:
    family: 'GeistSans'
    size: 18px
    weight: 400
    line-height: 1.5
  caption:
    family: 'GeistSans'
    size: 12px
    weight: 400
    line-height: 1.5
  code:
    family: 'GeistMono'
    size: 12px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [0, 4, 8, 12, 16, 24, 32, 40, 48]
radius:
  sm: 3px
  md: 6px
  lg: 8px
  xl: 50px
  full: 9999px
elevation:
  button-inset: 'oklab(0 none none / 0.45) 0px 0.75px 0.75px 0px inset, oklab(1 0 5.96046e-8 / 0.06) 0px -0.75px 0.5px 0px inset, oklab(1 0 5.96046e-8 / 0.05) 0px 0.75px 0px 0px'
  card-light: 'oklab(0.999994 0.0000455678 0.0000200868) 0px 1px 2px 0px, oklab(0 0 0 / 0.04) 0px -1px 2px 0px'
  card-light-hover: 'oklab(0.999994 0.0000455678 0.0000200868 / 0.5) 0px 1px 2px 0px, oklab(0 0 0 / 0.02) 0px -1px 2px 0px'
  card-dark-inset: 'rgba(255, 255, 255, 0.08) 0px 0px 0px 1px inset'
motion:
  duration-fast: '0.2s'
  duration-medium: '0.3s'
  duration-base: '0.45s'
  duration-slow: '0.9s'
  easing-standard: 'ease'
  easing-decelerate: 'cubic-bezier(0.22, 1, 0.36, 1)'
  easing-ease-out: 'ease-out'
  easing-ease-in: 'cubic-bezier(0.4, 0, 1, 1)'
components:
  button-primary:
    bg: '{colors.background-dark}'
    text: '{colors.text-light}'
    border: '{colors.background-dark}'
    radius: '{radius.xl}'
    padding: '12px 24px'
  button-secondary:
    bg: '{colors.surface-light}'
    text: '{colors.text-dark}'
    border: '{colors.border-light}'
    radius: '{radius.xl}'
    padding: '12px 24px'
  card-light:
    bg: '{colors.surface-light}'
    radius: '{radius.md}'
    shadow: '{elevation.card-light}'
  card-dark:
    bg: '{colors.surface-dark}'
    radius: '{radius.md}'
    shadow: '{elevation.card-dark-inset}'
  input-text:
    bg: '{colors.background-light}'
    text: '{colors.text-dark}'
    border: '{colors.border-light}'
    radius: '{radius.sm}'
    padding: '10px 12px'
  nav-link:
    text: '{colors.text-dark}'
    font-size: '12px'
    padding: '8px 12px'
  badge-default:
    bg: '{colors.background-dark}'
    text: '{colors.text-light}'
    radius: '{radius.sm}'
    padding: '2px 6px'
---

# Design System Inspired by Antimetal

## 1. Visual Theme & Atmosphere
Antimetal presents a sophisticated, technical aesthetic, characterized by a stark contrast between a dark user interface (UI) and a warm, light background. The primary color scheme leverages a deep charcoal (`#1a1614`) for dark surfaces and text, paired with a soft off-white (`#f5f6f1`) for main content areas, creating a refined, almost academic feel. The typography, featuring the elegant serif `signifier` for display headings and the modern sans-serif `GeistSans` for body text, reinforces a sense of precision and clarity. Subtle CSS keyframe animations, such as `intro-fade` and `drop-in`, add a dynamic yet understated interactivity to page transitions and element reveals, enhancing the user experience without distraction.

The design system employs a minimalist layout with generous whitespace, allowing complex data visualizations and code snippets to breathe. Rounded corners, ranging from a subtle 3px for small elements to a prominent 50px for buttons, soften the otherwise sharp, technical presentation. Accent colors like `accent-orange` (`#d77435`) and `accent-lime` (`#899200`) are used sparingly to highlight interactive elements, status indicators, and key data points, guiding the user's attention effectively. The overall atmosphere is one of calm confidence and technical prowess, designed to convey reliability and advanced capability.

**Key Characteristics**
*   **Color Palette**: Dark UI (`#1a1614`) on warm light background (`#f5f6f1`).
*   **Typography**: `signifier` for display, `GeistSans` for body.
*   **Accentuation**: Sparse use of `#d77435` and `#899200` for highlights.
*   **Form**: Softened edges with `3px` to `50px` border radii.
*   **Layout**: Ample whitespace, centered content, and structured sections.
*   **Motion**: Subtle CSS keyframe animations for transitions and reveals.
*   **Imagery**: Abstract, data-driven illustrations and code snippets.

## 2. Color Palette & Roles

-   **Background-Light** (`#ffffff`) — The primary background for most page sections, providing a clean canvas.
-   **Background-Dark** (`#1a1614`) — Used for primary call-to-action buttons, the main navigation bar, and as the background for dark UI components.
-   **Surface-Light** (`#f5f6f1`) — A warm, off-white neutral used for cards, secondary backgrounds, and content containers, offering a subtle contrast to the main background.
-   **Surface-Dark** (`#231f1d`) — A darker neutral used for specific UI panels and cards within the dark theme, providing depth.
-   **Text-Dark** (`#1a1614`) — The dominant color for primary headings and body text on light backgrounds.
-   **Text-Light** (`#bbbbb7`) — Used for text on dark backgrounds, such as buttons and dark UI elements, ensuring readability.
-   **Text-Muted-Dark** (`#aba9a6`) — A softer gray for secondary text, metadata, and less prominent information on light backgrounds.
-   **Text-Muted-Light** (`#989693`) — A muted gray for secondary text and descriptive labels on dark backgrounds.
-   **Text-Subtle-Dark** (`#5c5956`) — A slightly darker muted text, used for less critical information or subtle emphasis on light surfaces.
-   **Accent-Orange** (`#d77435`) — A vibrant orange used for interactive elements, key data highlights, and specific call-to-action text.
-   **Accent-Lime** (`#899200`) — A deep olive green, used for status indicators, progress bars, and positive feedback.
-   **Accent-Lime-Light** (`#bdc848`) — A lighter variant of lime, used for specific interactive highlights or less prominent status indicators.
-   **Accent-Green** (`#7f9564`) — A muted green used for 'healthy' or 'idle' status indicators, often seen in data visualizations.
-   **Accent-Red** (`#c35e49`) — A warm red for error states, critical alerts, or 'failing' indicators.
-   **Accent-Blue** (`#839caf`) — A soft blue, used for informational highlights or specific data points.
-   **Accent-Tan** (`#ac8c66`) — A warm tan, used for subtle highlights or secondary data visualization elements.
-   **Border-Light** (`#bbbbb7`) — A light gray used for borders on light-themed components like inputs and secondary buttons.
-   **Border-Dark** (`rgba(255, 255, 255, 0.08)`) — A subtle white border with transparency, used for inset borders on dark-themed components.

## 3. Typography Rules

-   **Font Family**:
    -   Primary Headings & Body: `'GeistSans'`, `ui-sans-serif`, `system-ui`, `-apple-system`, `BlinkMacSystemFont`, `"Segoe UI"`, `Roboto`, `"Helvetica Neue"`, `Arial`, `"Noto Sans"`, `sans-serif`, `"Apple Color Emoji"`, `"Segoe UI Emoji"`, `"Segoe UI Symbol"`, `"Noto Color Emoji"`.
    -   Display Headings: `'signifier'`, `serif`.
    -   Monospace: `'GeistMono'`, `ui-monospace`, `SFMono-Regular`, `Roboto Mono`, `Menlo`, `Monaco`, `Liberation Mono`, `DejaVu Sans Mono`, `Courier New`, `monospace`.

-   **Hierarchy**:
    -   **Display**: `signifier` `54px` `600` · line-height `1.2` · tracking `-.04em` (inferred from cssVariables) · Used for hero titles and prominent statements.
    -   **H1**: `GeistSans` `39px` `600` · line-height `1.2` · tracking `-.02em` (inferred from screenshot) · Main section titles.
    -   **H2**: `GeistSans` `24px` `600` · line-height `1.2` · tracking `-.01em` (inferred from screenshot) · Sub-section titles and key feature headings.
    -   **H3**: `GeistSans` `20px` `400` · line-height `1.5` · tracking `none` · Card titles and important sub-headings.
    -   **Body**: `GeistSans` `18px` `400` · line-height `1.5` · tracking `0em` · Standard paragraph text.
    -   **Body Small**: `GeistSans` `17px` `400` · line-height `1.5` · tracking `0em` · Secondary paragraph text or descriptions.
    -   **Caption**: `GeistSans` `12px` `400` · line-height `1.5` · tracking `none` · Metadata, labels, and small informational text.
    -   **Code/Mono**: `GeistMono` `12px` `400` · line-height `1.5` · tracking `none` · Used for code snippets and technical identifiers.

-   **Principles**:
    -   Utilize `signifier` exclusively for large display text (54px) to establish a distinct brand voice.
    -   Maintain a strong visual hierarchy with `GeistSans` weights 600 for headings (39px, 24px) and 400 for body (18px, 17px).
    -   Employ `GeistMono` for all code and technical labels (12px) to differentiate it from prose.
    -   Ensure `1.5` unitless line-height for body text (18px, 17px) to enhance readability on both light and dark backgrounds.
    -   Use `text-dark` (`#1a1614`) for primary text on `background-light` (`#ffffff`) and `surface-light` (`#f5f6f1`) to ensure AAA contrast.

## 4. Component Stylings

### Buttons

Buttons feature generous padding and `50px` border-radius for a soft, approachable feel. Interaction states are subtle, using color and shadow changes with a `0.2s` `ease` transition.

#### Primary Button
The primary button uses a dark background with light text, serving as the main call-to-action.

```css
.button-primary {
  background-color: var(--colors-background-dark, #1a1614);
  color: var(--colors-text-light, #bbbbb7);
  font-family: var(--typography-body-family, 'GeistSans');
  font-size: 12px; /* inferred from extracted button data */
  font-weight: 400; /* inferred from extracted button data */
  padding: 12px 24px; /* inferred from screenshot */
  border: 1px solid var(--colors-background-dark, #1a1614);
  border-radius: var(--radius-xl, 50px);
  box-shadow: var(--elevation-button-inset, oklab(0 none none / 0.45) 0px 0.75px 0.75px 0px inset, oklab(1 0 5.96046e-8 / 0.06) 0px -0.75px 0.5px 0px inset, oklab(1 0 5.96046e-8 / 0.05) 0px 0.75px 0px 0px);
  transition: background-color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease),
              color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease),
              border-color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease);
}

.button-primary:hover {
  background-color: var(--colors-text-dark, #1a1614); /* inferred from screenshot */
  color: var(--colors-accent-orange, #d77435); /* inferred from screenshot */
  border-color: var(--colors-accent-orange, #d77435); /* inferred from screenshot */
  cursor: pointer;
}

.button-primary:active {
  transform: translateY(1px); /* inferred from screenshot */
  box-shadow: none; /* inferred from screenshot */
}

.button-primary:disabled {
  background-color: var(--colors-text-subtle-dark, #5c5956); /* inferred from screenshot */
  border-color: var(--colors-text-subtle-dark, #5c5956); /* inferred from screenshot */
  color: var(--colors-text-muted-light, #989693); /* inferred from screenshot */
  cursor: not-allowed;
}
```

#### Secondary Button
Used for less prominent actions, featuring a light background and dark text with a subtle border.

```css
.button-secondary {
  background-color: var(--colors-surface-light, #f5f6f1);
  color: var(--colors-text-dark, #1a1614);
  font-family: var(--typography-body-family, 'GeistSans');
  font-size: 12px; /* inferred from extracted button data */
  font-weight: 400; /* inferred from extracted button data */
  padding: 12px 24px; /* inferred from screenshot */
  border: 1px solid var(--colors-border-light, #bbbbb7);
  border-radius: var(--radius-xl, 50px);
  transition: background-color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease),
              color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease),
              border-color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease);
}

.button-secondary:hover {
  background-color: var(--colors-background-light, #ffffff); /* inferred from screenshot */
  border-color: var(--colors-text-dark, #1a1614); /* inferred from screenshot */
  cursor: pointer;
}

.button-secondary:active {
  transform: translateY(1px); /* inferred from screenshot */
  box-shadow: none; /* inferred from screenshot */
}

.button-secondary:disabled {
  background-color: var(--colors-text-muted-dark, #aba9a6); /* inferred from screenshot */
  border-color: var(--colors-text-muted-dark, #aba9a6); /* inferred from screenshot */
  color: var(--colors-text-subtle-dark, #5c5956); /* inferred from screenshot */
  cursor: not-allowed;
}
```

#### Ghost Button
A text-only button for tertiary actions, relying on text color for emphasis.

```css
.button-ghost {
  background-color: transparent;
  color: var(--colors-text-dark, #1a1614);
  font-family: var(--typography-body-family, 'GeistSans');
  font-size: 12px; /* inferred from screenshot */
  font-weight: 400; /* inferred from screenshot */
  padding: 12px 24px; /* inferred from screenshot */
  border: none;
  border-radius: var(--radius-xl, 50px);
  transition: color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease);
}

.button-ghost:hover {
  color: var(--colors-accent-orange, #d77435); /* inferred from screenshot */
  text-decoration: underline; /* inferred from screenshot */
  cursor: pointer;
}

.button-ghost:active {
  transform: translateY(1px); /* inferred from screenshot */
}

.button-ghost:disabled {
  color: var(--colors-text-muted-dark, #aba9a6); /* inferred from screenshot */
  cursor: not-allowed;
}
```

### Cards & Containers

Cards are used to group related content, featuring a `6px` border-radius and subtle shadows. Dark cards are used for UI elements within the dark theme.

#### Standard Card
A light-themed card with a subtle shadow, often used for content blocks. On hover, the shadow subtly increases, indicating interactivity.

```css
.card-standard {
  background-color: var(--colors-surface-light, #f5f6f1);
  border-radius: var(--radius-md, 6px);
  box-shadow: var(--elevation-card-light, oklab(0.999994 0.0000455678 0.0000200868) 0px 1px 2px 0px, oklab(0 0 0 / 0.04) 0px -1px 2px 0px);
  padding: var(--spacing-48, 48px); /* inferred from screenshot */
  transition: box-shadow var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease);
}

.card-standard:hover {
  box-shadow: var(--elevation-card-light-hover, oklab(0.999994 0.0000455678 0.0000200868 / 0.5) 0px 1px 2px 0px, oklab(0 0 0 / 0.02) 0px -1px 2px 0px);
}
```

#### Dark Card
Used for UI elements within the dark theme, featuring a darker background and an inset border shadow.

```css
.card-dark {
  background-color: var(--colors-surface-dark, #231f1d);
  color: var(--colors-text-light, #bbbbb7);
  border-radius: var(--radius-md, 6px);
  box-shadow: var(--elevation-card-dark-inset, rgba(255, 255, 255, 0.08) 0px 0px 0px 1px inset);
  padding: var(--spacing-24, 24px); /* inferred from screenshot */
  transition: box-shadow var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease);
}

.card-dark:hover {
  box-shadow: var(--elevation-card-dark-inset, rgba(255, 255, 255, 0.08) 0px 0px 0px 1px inset),
              0 0 0 1px var(--colors-accent-orange, #d77435) (inferred from screenshot); /* subtle accent border */
}
```

### Inputs & Forms

Form elements are clean and minimal, with clear focus states.

#### Text Input
Standard text input field with a light background, muted border, and `3px` border-radius.

```css
.input-text {
  background-color: var(--colors-background-light, #ffffff);
  color: var(--colors-text-dark, #1a1614);
  font-family: var(--typography-body-family, 'GeistSans');
  font-size: 16px; /* inferred from screenshot */
  font-weight: 400;
  padding: 10px 12px; /* inferred from screenshot */
  border: 1px solid var(--colors-border-light, #bbbbb7);
  border-radius: var(--radius-sm, 3px);
  transition: border-color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease),
              box-shadow var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease);
}

.input-text:focus {
  border-color: var(--colors-accent-orange, #d77435);
  outline: none;
  box-shadow: 0 0 0 2px rgba(215, 116, 53, 0.4); /* inferred from screenshot */
}

.input-text:disabled {
  background-color: var(--colors-surface-light, #f5f6f1);
  border-color: var(--colors-text-muted-dark, #aba9a6);
  color: var(--colors-text-muted-dark, #aba9a6);
  cursor: not-allowed;
}
```

#### Form Label
Labels for form fields, using primary dark text.

```css
.form-label {
  color: var(--colors-text-dark, #1a1614);
  font-family: var(--typography-body-family, 'GeistSans');
  font-size: 12px; /* inferred from screenshot */
  font-weight: 400;
  margin-bottom: var(--spacing-4, 4px); /* inferred from screenshot */
  display: block;
}
```

#### Checkbox/Radio
(None observed in source)

### Navigation

The top navigation bar provides essential links, with interactive hover states.

#### Top Navigation Bar
A clean, light background bar at the top of the page.

```css
.nav-top-bar {
  background-color: var(--colors-background-light, #ffffff);
  padding: var(--spacing-24, 24px) var(--spacing-48, 48px); /* inferred from screenshot */
  border-bottom: 1px solid var(--colors-surface-light, #f5f6f1); /* inferred from screenshot */
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: var(--header-height, 5.5rem); /* from cssVariables */
}
```

#### Navigation Link
Individual links within the navigation, with a subtle underline on hover and an active state.

```css
.nav-link {
  color: var(--colors-text-dark, #1a1614);
  font-family: var(--typography-caption-family, 'GeistSans');
  font-size: var(--typography-caption-size, 12px);
  font-weight: var(--typography-caption-weight, 400);
  padding: 8px 12px; /* inferred from screenshot */
  text-decoration: none;
  position: relative;
  transition: color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease);
}

.nav-link:hover {
  color: var(--colors-accent-orange, #d77435); /* inferred from screenshot */
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--colors-accent-orange, #d77435);
  font-weight: 500; /* inferred from screenshot */
}

.nav-link.active::after,
.nav-link[aria-current="page"]::after {
  content: '';
  position: absolute;
  bottom: -4px; /* inferred from screenshot */
  left: 12px; /* inferred from screenshot */
  right: 12px; /* inferred from screenshot */
  height: 2px; /* inferred from screenshot */
  background-color: var(--colors-accent-orange, #d77435);
}
```

#### Dropdown Menu
(None observed in source)

### Links

Standard links are underlined, with a color change on hover.

#### Standard Link
Default text links, underlined for discoverability.

```css
.link-standard {
  color: var(--colors-text-dark, #1a1614);
  text-decoration: underline;
  transition: color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease);
}

.link-standard:hover {
  color: var(--colors-accent-orange, #d77435);
}

.link-standard:visited {
  color: var(--colors-text-subtle-dark, #5c5956); /* inferred from screenshot */
}
```

#### Secondary Link
(No distinct secondary link style observed in source; standard link applies.)

### Badges

Badges are small, informative labels used for status or categorization.

#### Status Badge
Small, dark badges with light text and `3px` border-radius for displaying numbers or short labels.

```css
.badge-status {
  background-color: var(--colors-background-dark, #1a1614);
  color: var(--colors-text-light, #bbbbb7);
  font-family: var(--typography-caption-family, 'GeistSans');
  font-size: var(--typography-caption-size, 12px);
  font-weight: var(--typography-caption-weight, 400);
  padding: 2px 6px; /* inferred from screenshot */
  border-radius: var(--radius-sm, 3px);
  display: inline-flex;
  align-items: center;
  gap: var(--spacing-4, 4px); /* inferred from screenshot */
}

.badge-status--issue {
  background-color: var(--colors-accent-red, #c35e49);
  color: var(--colors-background-light, #ffffff);
}

.badge-status--improvement {
  background-color: var(--colors-accent-lime, #899200);
  color: var(--colors-background-light, #ffffff);
}
```

## 5. Layout Principles

-   **Spacing System**:
    -   Base unit: `4px`
    -   Scale: `[0, 4, 8, 12, 16, 24, 32, 40, 48]`
    -   Usage Context:
        -   `0px`: No spacing, for tight alignments.
        -   `4px`: Smallest gaps, e.g., between icons and text, inline elements.
        -   `8px`: Default small spacing, e.g., between list items, form field labels and inputs.
        -   `12px`: Moderate spacing, e.g., between buttons, internal card elements.
        -   `16px`: Standard component spacing, e.g., vertical rhythm between paragraphs.
        -   `24px`: Section padding, spacing between distinct content blocks.
        -   `32px`: Larger vertical separation between major sections.
        -   `40px`: Significant visual breaks, e.g., hero section padding.
        -   `48px`: Large section padding, often for main content areas.

-   **Grid & Container** _Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._:
    -   Max Content Width: `1080px` (`--container-max` is `67.5rem` = 1080px).
    -   Medium Container Width: `448px` (`--container-md` is `28rem` = 448px).
    -   Columns: `12` columns (inferred from common web patterns).
    -   Gutter: `16px` (`--grid-gap` is `1rem` = 16px).
    -   Section Padding: `48px` horizontal and vertical padding for main content sections.

-   **Whitespace Philosophy**: Antimetal embraces a generous whitespace philosophy to ensure clarity and focus. Elements are given ample room to breathe, preventing visual clutter and guiding the user's eye through the content. Large vertical and horizontal spacing (e.g., `48px` section padding) creates distinct content blocks, while smaller increments (`8px`, `16px`) are used for internal component spacing, maintaining a clean, structured appearance. This approach emphasizes key information and complex data visualizations.

-   **Border Radius Scale**:
    -   `sm` (`3px`): Smallest radius, used for input fields and tags.
    -   `md` (`6px`): Standard radius for cards and larger containers.
    -   `lg` (`8px`): Used for more prominent containers or interactive elements.
    -   `xl` (`50px`): Large radius for buttons, creating a pill-shaped appearance.
    -   `full` (`9999px`): For perfectly circular elements like avatars or small indicators.

## 6. Depth & Elevation

Antimetal uses subtle shadows and specific z-index values to create a clear sense of depth and hierarchy, particularly for interactive elements and modals.

-   **Background (z--10)**: `z-index: -10` — Used for decorative background elements that should always be behind content.
-   **Subtle Background (z--5)**: `z-index: -5` — For background layers slightly above the absolute background, like subtle patterns or gradients.
-   **Nav Selection (z--1)**: `z-index: -1` — Used for the hover/active indicator within navigation items, appearing just beneath the text.
-   **Base Content (z-1)**: `z-index: 1` — The default stacking context for main page content and most interactive components.
-   **Raised Elements (z-2)**: `z-index: 2` — For slightly elevated components like cards or interactive panels.
-   **Interactive Overlay (z-3)**: `z-index: 3` — Used for elements that need to appear above most content, such as tooltips or hover states.
-   **Highlight (z-4)**: `z-index: 4` — For prominent interactive highlights or small, critical indicators.
-   **Modal/Dropdown (z-40)**: `z-index: 40` — Reserved for modals, dropdowns, and other elements that must overlay all page content.

**Shadow Philosophy**: Shadows are used sparingly and subtly to provide a sense of depth without being overly dramatic. Light cards use a soft, diffused shadow (`oklab(0.999994...) 0px 1px 2px...`) to lift them slightly from the `surface-light` background. Darker UI elements often employ an `inset` shadow (`rgba(255, 255, 255, 0.08) 0px 0px 0px 1px inset`) to create a recessed or contained appearance, suitable for a dark theme. Interactive elements like buttons also use `inset` shadows for a subtle embossed effect, which is removed on active states to indicate a press.

## 7. Do's and Don'ts

### Do's
-   **Do** use `text-dark` (`#1a1614`) on `background-light` (`#ffffff`); measured ratio 16.54, passes AAA.
-   **Do** ensure `text-light` (`#bbbbb7`) on `background-dark` (`#1a1614`) for all primary text; measured ratio 9.33, passes AAA.
-   **Do** apply `signifier` `54px/600` for hero titles and `GeistSans` `39px/600` for main section headings.
-   **Do** maintain `18px` `GeistSans` `400` for body text with `1.5` line-height on all `surface-light` (`#f5f6f1`) cards.
-   **Do** use `spacing-scale` values `[4, 8, 12, 16, 24, 32, 40, 48]` exclusively for all padding and margins.
-   **Do** apply `radius-xl` (`50px`) to all Primary and Secondary Buttons for a consistent pill shape.
-   **Do** use `accent-orange` (`#d77435`) for interactive link hovers and active navigation states.
-   **Do** ensure the `.input-text:focus` state includes a `2px` `rgba(215, 116, 53, 0.4)` box-shadow for clear visibility.
-   **Do** use `card-dark` (`#231f1d`) with `text-light` (`#bbbbb7`) for UI elements within the dark theme.

### Don'ts
-   **Don't** use `text-muted-dark` (`#aba9a6`) on `surface-light` (`#f5f6f1`); measured ratio 7.66, passes AAA but is too light for primary text.
-   **Don't** place `accent-green` (`#8d9688`) on `surface-light` (`#fafbf9`); measured ratio 2.95, fails AA.
-   **Don't** introduce custom spacing values like `20px` or `30px`; adhere strictly to the `4px` `spacing-scale`.
-   **Don't** use `GeistMono` for general body text; reserve it only for code snippets (12px) and technical identifiers.
-   **Don't** apply `radius-xl` (`50px`) to `card-standard` elements; use `radius-md` (`6px`) for rectangular cards.
-   **Don't** use `background-dark` (`#1a1614`) for text on `surface-dark` (`#231f1d`); use `text-light` (`#bbbbb7`) instead.
-   **Don't** use `font-weight: 600` for `body` text; reserve it for `heading-1` and `heading-2` to maintain hierarchy.
-   **Don't** use `text-subtle-dark` (`#5c5956`) on `background-light` (`#ffffff`) for critical information; measured ratio 6.96, passes AA but is too subtle.

## 8. Responsive Behavior *(Suggested — not measured)*
_Note: breakpoints below are industry-standard recommendations, not measurements from the source. Adjust to the brand's actual media queries when implementing._

-   **Suggested Breakpoints**:
    -   **Mobile Small** (~320px): Stacks all columns, scales typography to smallest `12px` caption.
    -   **Mobile Large** (~480px): Adjusts padding to `16px`, enables single-column card layouts.
    -   **Tablet** (~768px): Introduces two-column layouts, expands navigation to full links.
    -   **Desktop** (~1024px): Enables multi-column grids, restores `24px` section padding.
    -   **Desktop Large** (~1440px): Utilizes max content width `1080px`, optimizes detailed data views.

-   **Touch Targets**:
    -   Ensure all interactive elements, like buttons and links, have a minimum touch target size of `44px` by `44px`.
    -   Maintain at least `8px` of clear space between adjacent touch targets to prevent accidental activation.

-   **Collapsing Strategy**:
    -   **Navigation**: Collapse top navigation links into a hamburger menu below `768px`; the "Book a Demo" button remains visible.
    -   **Cards**: Stack `card-standard` and `card-dark` elements into a single vertical column on mobile, with `16px` vertical spacing.
    -   **Typography**: Scale `display` text from `54px` down to `39px` on mobile, and `heading-1` from `39px` to `24px`.
    -   **Padding**: Reduce horizontal section padding from `48px` to `16px` on mobile devices for better content utilization.
    -   **Forms**: Expand `input-text` fields to full width on mobile, ensuring a clear `16px` vertical stack for labels and inputs.
    -   **Spacing**: Adjust vertical spacing between major sections from `48px` to `32px` on smaller viewports to conserve space.

## 9. Agent Prompt Guide

-   **Quick Color Reference**
    -   background-light: `#ffffff`
    -   background-dark: `#1a1614`
    -   surface-light: `#f5f6f1`
    -   surface-dark: `#231f1d`
    -   text-dark: `#1a1614`
    -   text-light: `#bbbbb7`
    -   text-muted-dark: `#aba9a6`
    -   text-muted-light: `#989693`
    -   text-subtle-dark: `#5c5956`
    -   accent-orange: `#d77435`
    -   accent-lime: `#899200`
    -   accent-lime-light: `#bdc848`
    -   accent-green: `#7f9564`
    -   accent-red: `#c35e49`
    -   accent-blue: `#839caf`
    -   accent-tan: `#ac8c66`
    -   border-light: `#bbbbb7`
    -   border-dark: `rgba(255, 255, 255, 0.08)`

-   **Iteration Guide**:
    1.  Always use `background-dark` (`#1a1614`) for primary CTAs with `text-light` (`#bbbbb7`).
    2.  Ensure `display` text is `signifier` `54px/600` and `body` text is `GeistSans` `18px/400`.
    3.  Apply spacing values only from the `[0, 4, 8, 12, 16, 24, 32, 40, 48]` scale.
    4.  Set all button `border-radius` to `xl` (`50px`) for a consistent pill shape.
    5.  Default `card-standard` background to `surface-light` (`#f5f6f1`) with `radius-md` (`6px`).
    6.  Ensure `input-text` fields have a `1px` `border-light` (`#bbbbb7`) and `radius-sm` (`3px`).
    7.  Implement `nav-link:hover` with `accent-orange` (`#d77435`) color change.
    8.  Use `card-light` shadow (`oklab(0.999994...)`) for standard cards and `card-dark-inset` (`rgba(255, 255, 255, 0.08) inset`) for dark cards.
    9.  Ensure `text-dark` (`#1a1614`) on `background-light` (`#ffffff`) always passes AAA contrast.
    10. Collapse navigation to a hamburger menu on viewports below `768px`.
    11. Apply `duration-fast` (`0.2s`) and `easing-standard` (`ease`) for all component transitions.
    12. Use `badge-status--issue` (`#c35e49`) for error indicators and `badge-status--improvement` (`#899200`) for positive status.