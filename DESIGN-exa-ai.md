---
name: Exa
url: https://exa.ai
colors:
  primary: '#1f40ed'
  primary-dark: '#0035d0'
  background: '#ffffff'
  background-tint: '#f2f1f0'
  background-secondary: '#f5f5f5'
  background-fainter: '#fcfcfc'
  surface: '#faf9f7'
  text-primary: '#111827'
  text-secondary: '#444444'
  text-muted: '#787572'
  text-inverse: '#ffffff'
  border: '#e2dfda'
  dark-surface: '#181815'
  dark-background: '#000000'
  dark-text: '#ffffff'
  dark-text-muted: '#9ca3af'
  focus-ring: 'rgb(59 130 246 / 0.5)'
typography:
  display:
    family: 'Arizona'
    size: 50px
    weight: 400
    line-height: 1.2
  h1:
    family: 'Arizona'
    size: 37px
    weight: 400
    line-height: 1.2
  h2:
    family: 'Arizona'
    size: 26px
    weight: 400
    line-height: 1.2
  h3:
    family: 'Arizona'
    size: 22px
    weight: 400
    line-height: 1.2
  body:
    family: 'ABCDiatype'
    size: 16px
    weight: 400
    line-height: 1.5
  small:
    family: 'ABCDiatype'
    size: 13px
    weight: 400
    line-height: 1.5
  caption:
    family: 'ABCDiatype'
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
  scale: [0, 4, 8, 12, 16, 20, 24, 32]
radius:
  sm: 2px
  md: 4px
  lg: 8px
  full: 50px
elevation:
  card: '0 1px 2px 0 rgba(0, 0, 0, 0.05)'
  hover: '0 1px 2px 0 rgba(0, 0, 0, 0.08), 0 4px 12px 0 rgba(0, 0, 0, 0.06)'
  popover: '0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -4px rgba(0, 0, 0, 0.1)'
motion:
  duration-fast: '150ms'
  duration-base: '300ms'
  easing-standard: 'cubic-bezier(0.22,1,0.36,1)'
layout:
  breakpoints:
    mobile-sm: 600px
    mobile-lg: 767px
    tablet: 768px
    desktop: 1024px
    desktop-lg: 1280px
components:
  button-primary:
    bg: '{colors.dark-background}'
    text: '{colors.text-inverse}'
    radius: '{radius.md}'
    padding: '12px 24px'
  card:
    bg: '{colors.surface}'
    radius: '{radius.md}'
    shadow: '{elevation.card}'
  input:
    bg: '{colors.background}'
    text: '{colors.text-primary}'
    border: '{colors.border}'
    radius: '{radius.md}'
    padding: '8px 12px'
---

# Design System Inspired by Exa

## 1. Visual Theme & Atmosphere
Exa's design system projects a sophisticated, data-driven identity through a stark contrast of `white` backgrounds (`#ffffff`) and deep `black` (`#000000`) or near-black (`#181815`) sections. Headings are set in the traditional serif `Arizona` font, providing a classic counterpoint to the modern sans-serif `ABCDiatype` used for body text. The primary interactive color is a vibrant blue, `{colors.primary}` (`#1f40ed`), which consistently highlights calls to action and important links. The layout emphasizes generous whitespace, particularly 32px vertical spacing between sections, creating a sense of clarity and focus on the complex information presented.

The aesthetic is further defined by subtle interactive elements and data visualizations. Cards feature a soft shadow, `{elevation.card}`, providing a gentle lift, while interactive elements respond with `transition-colors` over `150ms` and `opacity` changes on hover. The site incorporates `video` elements and `cssAnimations` like `ping` and `pulse` to draw attention to key metrics and features, reinforcing its dynamic and forward-thinking nature. The overall impression is one of precision and high-tech capability, designed to convey trust and performance in the AI domain.

**Key Characteristics**
*   High contrast: `white` (`#ffffff`) and `black` (`#000000`) dominate.
*   Typographic pairing: `Arizona` serif for display, `ABCDiatype` sans-serif for body.
*   Primary accent: Vibrant blue (`#1f40ed`) for interactive elements.
*   Subtle elevation: `0 1px 2px rgba(0,0,0,0.05)` shadow on cards.
*   Generous spacing: `32px` vertical padding for content separation.
*   Interactive feedback: `opacity` and `color` transitions (`150ms`).
*   Data visualization: Prominent use of charts and code blocks.

## 2. Color Palette & Roles

-   **Primary**
    -   **Primary Blue** (`#1f40ed`) — The main brand blue, used for key interactive elements, primary links, and accentuating important text.
    -   **Primary Dark Blue** (`#0035d0`) — A darker shade of the brand blue, often seen as a hover state for primary elements or as a background in some code blocks.

-   **Neutral Scale**
    -   **Text Primary** (`#111827`) — The default dark color for primary body text and headings on light backgrounds.
    -   **Text Secondary** (`#444444`) — Used for supporting text, labels, and less emphasized content on light backgrounds.
    -   **Text Muted** (`#787572`) — A lighter grey for secondary information, captions, and subtle descriptions.
    -   **Text Inverse** (`#ffffff`) — White text used exclusively on dark backgrounds or primary colored elements for maximum contrast.

-   **Surface & Borders**
    -   **Background White** (`#ffffff`) — The predominant background color for the main content areas and overall page.
    -   **Background Tint** (`#f2f1f0`) — A very light grey used for subtle sectioning or secondary background areas.
    -   **Background Secondary** (`#f5f5f5`) — A slightly darker light grey, used for subtle differentiation of content blocks.
    -   **Background Fainter** (`#fcfcfc`) — An almost white background, used for very subtle distinctions.
    -   **Surface Light** (`#faf9f7`) — An off-white used for card backgrounds and other contained content areas.
    -   **Border Light** (`#e2dfda`) — A light grey used for subtle borders, dividers, and input field outlines.

-   **Dark Mode / Dark Surfaces**
    -   **Dark Surface** (`#181815`) — A deep charcoal background used for prominent dark sections, such as the "Exa leads across benchmarks" block.
    -   **Dark Background** (`#000000`) — Pure black, used for primary buttons and certain background elements.
    -   **Dark Text** (`#ffffff`) — White text, used on dark backgrounds for readability.
    -   **Dark Text Muted** (`#9ca3af`) — A light grey text used for secondary information on dark backgrounds.

-   **Interactive States**
    -   **Focus Ring Blue** (`rgb(59 130 246 / 0.5)`) — The translucent blue used for focus indicators, ensuring accessibility.

## 3. Typography Rules

-   **Font Family**:
    -   Primary Headings: `'Arizona', Georgia, serif`
    -   Primary Body: `'ABCDiatype', 'Inter', sans-serif`
    -   Monospace/Code: `'GeistMono', monospace`

-   **Hierarchy**:
    -   **Display**: `Arizona` `50px` `400` · line-height `1.2` · tracking `normal` · Used for the main hero headline.
    -   **H1**: `Arizona` `37px` `400` · line-height `1.2` · tracking `normal` · Major section titles.
    -   **H2**: `Arizona` `26px` `400` · line-height `1.2` · tracking `normal` · Sub-section titles.
    -   **H3**: `Arizona` `22px` `400` · line-height `1.2` · tracking `normal` · Card titles or prominent subheadings.
    -   **Body**: `ABCDiatype` `16px` `400` · line-height `1.5` · tracking `normal` · Standard paragraph text.
    -   **Small**: `ABCDiatype` `13px` `400` · line-height `1.5` · tracking `normal` · Used for descriptive text in components or secondary information.
    -   **Caption**: `ABCDiatype` `12px` `400` · line-height `1.5` · tracking `normal` · Smallest text for metadata, labels, or footnotes.
    -   **Code/Mono**: `GeistMono` `12px` `400` · line-height `1.5` · tracking `normal` · Used for code snippets and technical terms.

-   **Principles**
    -   Pair the elegant `Arizona` serif for all major headings with the clean `ABCDiatype` sans-serif for body text to establish a clear visual hierarchy and distinct brand voice.
    -   Maintain a `400` font weight across most text elements, reserving `500` and `600` for specific functional elements like navigation or button text to provide subtle emphasis without visual clutter.
    -   Utilize `1.2` line height for display and heading typography to keep large text compact, transitioning to `1.5` for body and caption text to ensure optimal readability.
    -   Employ `GeistMono` for all code examples and technical data to visually differentiate it and enhance its specific readability.
    -   Avoid using `Arizona` for body text or `ABCDiatype` for display-level headings to preserve the intended typographic contrast and hierarchy.

## 4. Component Stylings

### Buttons

Buttons leverage a minimal aesthetic with clear states for interaction, using `150ms cubic-bezier(0.22,1,0.36,1)` transitions for smooth feedback.

#### Primary Button
A prominent black button with white text, used for primary calls to action. On hover, it darkens slightly, and when active, it provides a subtle `translateY` press effect. Disabled states reduce opacity.

```css
.button-primary {
  background-color: var(--colors-dark-background, #000000);
  color: var(--colors-text-inverse, #ffffff);
  font-family: var(--typography-body-family, 'ABCDiatype'), sans-serif;
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  padding: 12px 24px;
  border: none;
  border-radius: var(--radius-md, 4px);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, cubic-bezier(0.22,1,0.36,1)),
              transform var(--motion-duration-fast, 150ms) var(--motion-easing-standard, cubic-bezier(0.22,1,0.36,1));
}

.button-primary:hover {
  background-color: var(--colors-dark-surface, #181815); /* inferred from screenshot */
}

.button-primary:active {
  transform: translateY(1px); /* inferred from screenshot */
}

.button-primary:disabled {
  opacity: 0.5; /* inferred from extracted disabled:opacity-50 */
  cursor: default;
  transform: none; /* inferred from extracted disabled:transform-none */
}
```

#### Secondary Button
A light button with dark text and a subtle border, used for secondary actions or less emphasized CTAs. On hover, its background lightens slightly.

```css
.button-secondary {
  background-color: var(--colors-background, #ffffff);
  color: var(--colors-text-primary, #111827);
  font-family: var(--typography-body-family, 'ABCDiatype'), sans-serif;
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  padding: 12px 24px;
  border: 1px solid var(--colors-border, #e2dfda);
  border-radius: var(--radius-md, 4px);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, cubic-bezier(0.22,1,0.36,1)),
              border-color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, cubic-bezier(0.22,1,0.36,1));
}

.button-secondary:hover {
  background-color: var(--colors-background-tint, #f2f1f0); /* inferred from screenshot */
  border-color: var(--colors-background-tint, #f2f1f0); /* inferred from screenshot */
}

.button-secondary:active {
  transform: translateY(1px); /* inferred from screenshot */
}

.button-secondary:disabled {
  opacity: 0.5; /* inferred from extracted disabled:opacity-50 */
  cursor: default;
}
```

#### Ghost Button
A text-only button, often used within navigation or for less critical actions, with a color change on hover.

```css
.button-ghost {
  background-color: transparent;
  color: var(--colors-text-primary, #111827);
  font-family: var(--typography-body-family, 'ABCDiatype'), sans-serif;
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  padding: 8px 12px;
  border: none;
  border-radius: var(--radius-md, 4px);
  cursor: pointer;
  transition: color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, cubic-bezier(0.22,1,0.36,1));
}

.button-ghost:hover {
  color: var(--colors-primary, #1f40ed); /* inferred from screenshot */
}

.button-ghost:active {
  color: var(--colors-primary-dark, #0035d0); /* inferred from screenshot */
}

.button-ghost:disabled {
  opacity: 0.3; /* inferred from extracted disabled:opacity-30 */
  cursor: default;
}
```

### Cards & Containers

#### Standard Card
Cards are used to group related content, featuring a subtle shadow for depth and a slightly rounded border. On hover, the shadow subtly expands and darkens.

```css
.card {
  background-color: var(--colors-surface, #faf9f7);
  border: 1px solid var(--colors-border, #e2dfda);
  border-radius: var(--radius-md, 4px);
  box-shadow: var(--elevation-card, 0 1px 2px 0 rgba(0, 0, 0, 0.05));
  padding: 24px;
  transition: box-shadow var(--motion-duration-fast, 150ms) var(--motion-easing-standard, cubic-bezier(0.22,1,0.36,1)),
              border-color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, cubic-bezier(0.22,1,0.36,1));
}

.card:hover {
  box-shadow: var(--elevation-hover, 0 1px 2px 0 rgba(0, 0, 0, 0.08), 0 4px 12px 0 rgba(0, 0, 0, 0.06));
  border-color: var(--colors-primary, #1f40ed); /* inferred from screenshot */
}
```

### Inputs & Forms

#### Text Input
Standard text input fields have a light background, subtle border, and a clear focus ring for accessibility.

```css
.input-text {
  background-color: var(--colors-background, #ffffff);
  color: var(--colors-text-primary, #111827);
  font-family: var(--typography-body-family, 'ABCDiatype'), sans-serif;
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  padding: 8px 12px;
  border: 1px solid var(--colors-border, #e2dfda);
  border-radius: var(--radius-md, 4px);
  transition: border-color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, cubic-bezier(0.22,1,0.36,1)),
              box-shadow var(--motion-duration-fast, 150ms) var(--motion-easing-standard, cubic-bezier(0.22,1,0.36,1));
}

.input-text:focus {
  outline: 2px solid transparent; /* inferred from focus-visible:outline-2 and focus:outline-none */
  outline-offset: 2px; /* inferred from focus:outline-none */
  border-color: var(--colors-primary, #1f40ed); /* inferred from screenshot */
  box-shadow: 0 0 0 2px var(--colors-focus-ring, rgb(59 130 246 / 0.5)); /* inferred from focus-visible:ring-2 and --tw-ring-color */
}

.input-text:disabled {
  background-color: var(--colors-background-tint, #f2f1f0); /* inferred from screenshot */
  color: var(--colors-text-muted, #787572);
  cursor: default;
  opacity: 0.6; /* inferred from extracted disabled:opacity-60 */
}
```

#### Form Label
Labels are simple, clear, and visually connected to their input fields.

```css
.form-label {
  color: var(--colors-text-primary, #111827);
  font-family: var(--typography-small-family, 'ABCDiatype'), sans-serif;
  font-size: var(--typography-small-size, 13px);
  font-weight: var(--typography-small-weight, 400);
  margin-bottom: var(--spacing-4, 4px);
  display: block;
}
```

#### Checkbox/Radio
Custom styled checkboxes and radio buttons ensure brand consistency and clear interaction feedback.

```css
.checkbox, .radio {
  appearance: none;
  width: 16px; /* inferred from screenshot */
  height: 16px; /* inferred from screenshot */
  border: 1px solid var(--colors-border, #e2dfda);
  border-radius: var(--radius-sm, 2px); /* radio uses full */
  background-color: var(--colors-background, #ffffff);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, cubic-bezier(0.22,1,0.36,1)),
              border-color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, cubic-bezier(0.22,1,0.36,1));
}

.radio {
  border-radius: var(--radius-full, 50px);
}

.checkbox:checked, .radio:checked {
  background-color: var(--colors-primary, #1f40ed);
  border-color: var(--colors-primary, #1f40ed);
}

.checkbox:focus, .radio:focus {
  outline: 2px solid transparent;
  outline-offset: 2px;
  box-shadow: 0 0 0 2px var(--colors-focus-ring, rgb(59 130 246 / 0.5));
}

.checkbox:disabled, .radio:disabled {
  background-color: var(--colors-background-tint, #f2f1f0);
  border-color: var(--colors-border, #e2dfda);
  opacity: 0.6;
  cursor: default;
}
```

### Navigation

#### Top Navigation Bar
The main navigation bar is clean and functional, providing access to key sections of the site.

```css
.top-nav-bar {
  background-color: var(--colors-background, #ffffff);
  border-bottom: 1px solid var(--colors-border, #e2dfda);
  padding: var(--spacing-16, 16px) var(--spacing-32, 32px);
  display: flex;
  justify-content: space-between;
  align-items: center;
  height: 64px; /* inferred from screenshot */
}
```

#### Navigation Link
Navigation links are subtle text links that highlight with the primary blue on hover and indicate the active page.

```css
.nav-link {
  color: var(--colors-text-primary, #111827);
  font-family: var(--typography-body-family, 'ABCDiatype'), sans-serif;
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  text-decoration: none;
  padding: var(--spacing-8, 8px) var(--spacing-12, 12px);
  transition: color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, cubic-bezier(0.22,1,0.36,1));
}

.nav-link:hover {
  color: var(--colors-primary, #1f40ed);
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--colors-primary, #1f40ed);
  font-weight: var(--typography-body-weight, 500); /* inferred from screenshot */
}
```

#### Dropdown Menu
Dropdown menus provide structured navigation or options, appearing with a subtle shadow.

```css
.dropdown-menu {
  background-color: var(--colors-background, #ffffff);
  border: 1px solid var(--colors-border, #e2dfda);
  border-radius: var(--radius-md, 4px);
  box-shadow: var(--elevation-popover, 0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -4px rgba(0, 0, 0, 0.1));
  padding: var(--spacing-8, 8px) 0;
  min-width: 180px; /* inferred from screenshot */
  z-index: 50; /* inferred from elevation.zIndexValues */
  opacity: 0; /* inferred for initial hidden state */
  transform: translateY(4px); /* inferred for initial hidden state */
  transition: opacity var(--motion-duration-fast, 150ms) var(--motion-easing-standard, cubic-bezier(0.22,1,0.36,1)),
              transform var(--motion-duration-fast, 150ms) var(--motion-easing-standard, cubic-bezier(0.22,1,0.36,1));
}

.dropdown-menu.open {
  opacity: 1;
  transform: translateY(0);
}

.dropdown-menu-item {
  color: var(--colors-text-primary, #111827);
  font-family: var(--typography-body-family, 'ABCDiatype'), sans-serif;
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  padding: var(--spacing-8, 8px) var(--spacing-16, 16px);
  text-decoration: none;
  display: block;
  transition: background-color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, cubic-bezier(0.22,1,0.36,1)),
              color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, cubic-bezier(0.22,1,0.36,1));
}

.dropdown-menu-item:hover {
  background-color: var(--colors-background-tint, #f2f1f0); /* inferred from extracted hover:bg-gray-50 */
  color: var(--colors-text-primary, #111827);
}

.dropdown-menu-item.active {
  background-color: var(--colors-background-tint, #f2f1f0); /* inferred from screenshot */
  color: var(--colors-primary, #1f40ed);
}
```

### Links

#### Standard Link
Inline text links are styled with the primary blue color and a subtle underline on hover.

```css
.link-standard {
  color: var(--colors-primary, #1f40ed);
  text-decoration: none;
  transition: text-decoration var(--motion-duration-fast, 150ms) var(--motion-easing-standard, cubic-bezier(0.22,1,0.36,1));
}

.link-standard:hover {
  text-decoration: underline;
}

.link-standard:visited {
  color: var(--colors-primary-dark, #0035d0); /* inferred from common visited link behavior */
}
```

#### Secondary Link
Links used in less prominent contexts, often in dark sections, with a subtle color change on hover.

```css
.link-secondary {
  color: var(--colors-text-muted, #787572);
  text-decoration: none;
  transition: color var(--motion-duration-fast, 150ms) var(--motion-easing-standard, cubic-bezier(0.22,1,0.36,1));
}

.link-secondary:hover {
  color: var(--colors-text-primary, #111827); /* inferred from screenshot */
}

.link-secondary:visited {
  color: var(--colors-text-muted, #787572); /* inferred from screenshot */
}
```

### Badges
(none observed in source)

## 5. Layout Principles

-   **Spacing System**: Base unit `4px` → `0, 4, 8, 12, 16, 20, 24, 32`.
    -   `0px`: No spacing, for tight alignments or overrides.
    -   `4px`: Smallest increment, for spacing between icon and text, or very tight internal component padding.
    -   `8px`: Standard small spacing, for internal component elements, list item spacing.
    -   `12px`: Moderate spacing, for button padding or form field internal spacing.
    -   `16px`: Base padding for sections, card content, or spacing between minor elements.
    -   `20px`: Slightly larger content spacing.
    -   `24px`: Generous spacing, for vertical separation of cards or major content blocks.
    -   `32px`: Large spacing, for section padding, or significant vertical separation between major components.

-   **Grid & Container**:
    _Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
    -   Max width: `1280px` (inferred from screenshot)
    -   Columns: `12`
    -   Gutter: `24px`
    -   Section padding: `64px 32px` (vertical `64px` inferred, horizontal `32px` from nav bar)

-   **Whitespace Philosophy**: Exa employs a generous whitespace philosophy, particularly `32px` vertical spacing between content blocks and `24px` padding within cards, to create an airy, uncluttered feel. This ample use of negative space ensures that complex data and technical information are digestible, allowing key elements like headlines and calls to action to stand out without visual competition. It reinforces the brand's commitment to clarity and precision.

-   **Border Radius Scale**:
    -   `sm`: `2px` — Minimal rounding for subtle elements.
    -   `md`: `4px` — Standard rounding for buttons, cards, and input fields.
    -   `lg`: `8px` — More pronounced rounding for larger containers or distinct UI elements.
    -   `full`: `50px` — Used for circular elements like avatars or radio buttons.

## 6. Depth & Elevation

-   **Flat (z-0)**: `none` — Default state for most background elements and static content.
-   **Inset (z-minus-1)**: `0 0 0 1px rgba(0, 0, 0, 0.04) inset` — Subtle inner border for input fields or contained elements.
-   **Card (z-1)**: `0 1px 2px 0 rgba(0, 0, 0, 0.05)` — Standard elevation for cards and content containers, providing a slight lift.
-   **Hover (z-2)**: `0 1px 2px 0 rgba(0, 0, 0, 0.08), 0 4px 12px 0 rgba(0, 0, 0, 0.06)` — Enhanced shadow for interactive elements on hover, indicating responsiveness.
-   **Popover (z-50)**: `0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -4px rgba(0, 0, 0, 0.1)` — Elevated shadow for dropdowns, tooltips, and other transient UI elements.

**Shadow Philosophy**: Exa uses shadows sparingly and purposefully to establish hierarchy and provide subtle interactive feedback. The default `card` shadow is minimal, ensuring content remains the primary focus. On hover, shadows become more pronounced, guiding user interaction without being distracting. Deeper `popover` shadows are reserved for transient UI elements, clearly separating them from the main content flow.

## 7. Do's and Don'ts

### Do's
-   **Do** use `{colors.primary}` (`#1f40ed`) for all primary interactive elements like the "Try API for free" button and standard links.
-   **Do** pair `Arizona` `50px` `400` for display headlines with `ABCDiatype` `16px` `400` for body text to maintain clear hierarchy.
-   **Do** ensure body text (`#111827`) on `background` (`#ffffff`) maintains a contrast ratio of `17.74:1`, passing AAA.
-   **Do** apply `border-radius: {radius.md}` (`4px`) consistently to all buttons, input fields, and cards.
-   **Do** use `padding: 12px 24px` for `button-primary` and `button-secondary` components to ensure adequate touch targets.
-   **Do** maintain `32px` vertical spacing between major content sections to ensure visual breathing room.
-   **Do** use `{colors.dark-surface}` (`#181815`) for dark background sections, ensuring `dark-text` (`#ffffff`) is used on top for `17.79:1` contrast (AAA).
-   **Do** use `GeistMono` `12px` for all code snippets and technical terms to distinguish them from prose.
-   **Do** apply `0 0 0 2px {colors.focus-ring}` (`rgb(59 130 246 / 0.5)`) for focus rings on all interactive elements.

### Don'ts
-   **Don't** use `text-muted` (`#787572`) text on `background-tint` (`#f2f1f0`); this combination results in a low contrast ratio (inferred, likely fails AA).
-   **Don't** introduce custom spacing values outside the `0, 4, 8, 12, 16, 20, 24, 32px` scale.
-   **Don't** use `Arizona` for body text; reserve it exclusively for headings to preserve typographic distinction.
-   **Don't** use `border-radius: 0` on cards or buttons; always apply at least `{radius.md}` (`4px`).
-   **Don't** use `text-secondary` (`#444444`) on `surface` (`#faf9f7`) for critical information; while `9.26:1` (AAA) it's not the primary text color.
-   **Don't** omit the `transition-colors` property on interactive elements; ensure `150ms cubic-bezier(0.22,1,0.36,1)` for smooth feedback.
-   **Don't** use a `font-weight` other than `400` or `500` for body text; `700` is too heavy for extended reading.
-   **Don't** place `button-primary` on a `dark-surface` without ensuring the text color is `text-inverse` (`#ffffff`).

## 8. Responsive Behavior

-   **Breakpoints**:
    -   **Mobile Small** (~600px): Primary navigation collapses to a hamburger menu; horizontal padding reduces to `16px`.
    -   **Mobile Large** (~767px): Card layouts may stack vertically; `body` font size remains `16px`.
    -   **Tablet** (~768px): Two-column layouts become common; `h1` font size scales down to `37px`.
    -   **Desktop** (~1024px): Full desktop navigation is visible; wider multi-column layouts appear.
    -   **Desktop Large** (~1280px): Maximum content width is applied; larger media elements are displayed.

-   **Touch Targets**:
    -   Ensure all interactive elements, especially `button-primary` and `nav-link`, have a minimum tap area of `44px` by `44px` (inferred from common accessibility standards).
    -   Maintain at least `8px` of clear space between adjacent touch targets to prevent accidental activation.

-   **Collapsing Strategy**:
    -   **Navigation**: The main navigation bar collapses into a hamburger menu below `768px`, with `contact sales` and `sign up` buttons remaining visible.
    -   **Cards**: Multi-column `card` layouts stack vertically on screens smaller than `768px`, maintaining `24px` vertical spacing.
    -   **Typography**: `Display` and `H1` font sizes scale down responsively on smaller viewports to prevent overflow, while `body` text maintains `16px` for readability.
    -   **Padding**: Horizontal section padding reduces from `32px` to `16px` on mobile, while vertical padding remains generous at `32px` or `24px`.
    -   **Forms**: Input fields and form elements maintain their full width but may stack vertically below `768px`.
    -   **Spacing**: The `spacing-24` and `spacing-32` values are prioritized for vertical rhythm on all screen sizes to ensure consistent content flow.

## 9. Agent Prompt Guide

-   **Quick Color Reference**
    -   primary: `#1f40ed`
    -   primary-dark: `#0035d0`
    -   background: `#ffffff`
    -   background-tint: `#f2f1f0`
    -   surface: `#faf9f7`
    -   text-primary: `#111827`
    -   text-secondary: `#444444`
    -   text-muted: `#787572`
    -   text-inverse: `#ffffff`
    -   border: `#e2dfda`
    -   dark-surface: `#181815`
    -   dark-background: `#000000`
    -   dark-text: `#ffffff`
    -   dark-text-muted: `#9ca3af`
    -   focus-ring: `rgb(59 130 246 / 0.5)`

-   **Iteration Guide**
    1.  Always use `{colors.primary}` (`#1f40ed`) for all call-to-action buttons and primary links.
    2.  Ensure `Display` text is `Arizona` `50px` `400` and `Body` text is `ABCDiatype` `16px` `400`.
    3.  Apply `border-radius: {radius.md}` (`4px`) to all interactive elements and `card` components.
    4.  Use the `spacing` scale `[0, 4, 8, 12, 16, 20, 24, 32]` for all layout and component spacing.
    5.  All buttons must include `:hover`, `:active`, and `:disabled` states with `150ms cubic-bezier(0.22,1,0.36,1)` transitions.
    6.  Input fields require a `2px` `focus-ring` (`rgb(59 130 246 / 0.5)`) and a `disabled` state with `opacity: 0.6`.
    7.  Navigation links should transition `color` to `{colors.primary}` (`#1f40ed`) on hover and use `font-weight: 500` for the active state.
    8.  Cards should feature `elevation.card` shadow and transition to `elevation.hover` on interaction.
    9.  Ensure `text-primary` (`#111827`) on `background` (`#ffffff`) always passes AAA contrast (`17.74:1`).
    10. Implement responsive layouts using the defined breakpoints: `600px`, `767px`, `768px`, `1024px`, `1280px`.
    11. Use `dark-background` (`#000000`) for primary buttons and `dark-surface` (`#181815`) for prominent dark sections.
    12. Maintain `32px` vertical padding for major content sections across all breakpoints.