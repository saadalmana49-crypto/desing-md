---
name: Rask.ai
url: https://www.rask.ai
colors:
  primary: '#0000ff'
  background: '#ffffff'
  text-primary: '#000000'
  text-secondary: '#222222'
  text-inverse: '#ffffff'
  text-muted: '#737373'
  surface: '#f9fafb'
  border: '#dddddd'
  border-subtle: '#eaecf0'
  primary-disabled-bg: '#d1d1fa'
  secondary-hover-bg: '#f2f2f2'
  gradient-soc-start: '#6437c98f'
  gradient-soc-end: '#a5b4ff'
  input-disabled-bg: '#eeeeee'
elevation:
  button-hover: '0px 0px 40px rgba(113, 68, 216, 0.8)'
  button-active: '0px 0px 40px rgba(113, 68, 216, 0.5)'
  card-hover: '0px 4px 12px rgba(0,0,0,0.08)'
typography:
  display:
    family: 'Suisseintl'
    size: 56px
    weight: 700
    line-height: 1.2
  heading-1:
    family: 'Suisseintl'
    size: 48px
    weight: 700
    line-height: 1.2
  heading-2:
    family: 'Suisseintl'
    size: 28px
    weight: 700
    line-height: 1.2
  heading-3:
    family: 'Suisseintl'
    size: 20px
    weight: 400
    line-height: 1.5
  body:
    family: 'Suisseintl'
    size: 18px
    weight: 400
    line-height: 1.5
  caption:
    family: 'Suisseintl'
    size: 14px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 128]
radius:
  sm: 6px
  md: 8px
  lg: 12px
  xl: 16px
  xxl: 24px
  full: 100px
motion:
  duration-fast: '0.1s'
  duration-base: '0.2s'
  duration-card: '0.15s'
  easing-standard: 'ease'
layout:
  breakpoints:
    mobile-small: 400px
    mobile-large: 479px
    tablet: 767px
    desktop-small: 991px
    desktop: 992px
    desktop-large: 1300px
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.text-inverse}'
    radius: '{radius.lg}'
    padding: '9px 16px'
  button-secondary:
    bg: '{colors.background}'
    text: '{colors.text-primary}'
    border: '1px solid {colors.primary}'
    radius: '{radius.lg}'
    padding: '9px 15px'
  card:
    bg: '{colors.surface}'
    radius: '{radius.xxl}'
    border: '1px solid {colors.border-subtle}'
    shadow: 'none'
  input:
    bg: '{colors.background}'
    text: '{colors.text-primary}'
    border: '1px solid {colors.border}'
    radius: '{radius.lg}'
    padding: '10px 12px'
  link:
    color: '{colors.primary}'
    text-decoration: 'none'
---

# Design System Inspired by Rask.ai

## 1. Visual Theme & Atmosphere
Rask.ai presents a modern and high-tech aesthetic, characterized by a dominant vibrant blue (`#0000ff`) that serves as the primary brand accent and call-to-action color. The visual experience is anchored by the `Suisseintl` typeface, providing a clean and professional tone across all text elements. Ample whitespace, with consistent spacing values like `64px` for section padding, creates a breathable and focused content hierarchy.

The design leverages structured content cards, often with `24px` border radii and subtle `#eaecf0` borders, to organize information effectively on a pristine `#ffffff` background. Interaction is subtle but present, with buttons and links employing `0.2s` CSS transitions for hover and active states, alongside a notable presence of autoplaying video content, indicating a dynamic and engaging user experience.

**Key Characteristics**
- Vibrant `#0000ff` accent for CTAs and highlights.
- `Suisseintl` typeface for all textual content.
- Generous `24px` to `64px` spacing for clear content separation.
- Soft `12px` to `24px` border radii on interactive elements and cards.
- Interactive elements use `0.2s` `ease` transitions for feedback.
- Clean `#ffffff` backgrounds with structured content cards.
- Extensive use of embedded video content with autoplay.

## 2. Color Palette & Roles
- **Primary**
  - **Rask Blue** (`#0000ff`) — The core brand color, used extensively for primary call-to-action buttons, interactive elements, and key brand highlights.
- **Neutral Scale**
  - **Pure White** (`#ffffff`) — The main background color for the entire site, providing a clean and expansive canvas. Also used for inverse text on primary buttons.
  - **Deep Black** (`#000000`) — Employed for primary headings and main body text, ensuring high readability.
  - **Dark Gray** (`#222222`) — Used for secondary text, navigation links, and less prominent textual content.
  - **Medium Gray** (`#737373`) — Utilized for muted text, helper text, and subtle descriptions, often found in footers or small print.
  - **Light Gray Background** (`#f9fafb`) — Serves as the background for content cards and subtle section distinctions.
- **Surface & Borders**
  - **Light Gray** (`#dddddd`) — Used for input field borders and subtle structural dividers.
  - **Very Light Gray** (`#eaecf0`) — Applied for subtle card borders, inactive states, and very light separators.
- **Interactive**
  - **Primary Disabled Background** (`#d1d1fa`) — The background color for disabled primary buttons (inferred from screenshot, using `--light-blue-3`).
  - **Secondary Hover Background** (`#f2f2f2`) — A subtle background shift for secondary buttons on hover (inferred from screenshot, using `--gray-5`).
  - **Button Hover Shadow** (`rgba(113, 68, 216, 0.8)`) — The vibrant violet-blue shadow applied to buttons on hover, indicating interactivity.
  - **Button Active Shadow** (`rgba(113, 68, 216, 0.5)`) — A slightly less opaque violet-blue shadow for buttons in their active state.
  - **Input Disabled Background** (`#eeeeee`) — The background color for disabled input fields.
- **Accent Colors**
  - **SOC Gradient Start** (`#6437c98f`) — The starting color for the gradient background seen on the "SOC 2 Type II Certified" card.
  - **SOC Gradient End** (`#a5b4ff`) — The ending color for the gradient background on the "SOC 2 Type II Certified" card.

## 3. Typography Rules
- **Font Family**: `Suisseintl`, `Suisseworks` (for specific stylistic headings), `sans-serif` (system fallback), `monospace` (code fallback).
- **Hierarchy**:
  - **Display/H1**: `Suisseintl` `56px` `700` · line-height `1.2` · tracking `none` · Used for the main hero headline.
  - **H1**: `Suisseintl` `48px` `700` · line-height `1.2` · tracking `none` · Applied to prominent section titles.
  - **H2**: `Suisseintl` `28px` `700` · line-height `1.2` · tracking `none` · Used for sub-section titles and key feature headings.
  - **H3**: `Suisseintl` `20px` `400` · line-height `1.5` · tracking `none` · Applied to card titles and descriptive headings.
  - **Body**: `Suisseintl` `18px` `400` · line-height `1.5` · tracking `none` · The standard typeface for all main paragraph content.
  - **Caption**: `Suisseintl` `14px` `400` · line-height `1.5` · tracking `none` · Used for small text, metadata, and navigation links.
  - **Code/Mono**: `monospace` `14px` `400` · line-height `1.5` · tracking `none` · Reserved for code snippets and technical text (inferred fallback).
- **Principles**
  - Employ `Suisseintl` as the primary typeface across all text elements to maintain a consistent, modern, and professional brand voice.
  - Utilize `Suisseworks` sparingly for specific stylistic emphasis, such as the "Enterprise-ready solution" heading, to add a distinct, refined touch.
  - Establish a clear visual hierarchy by varying font sizes from `56px` for display to `14px` for captions, with `700` weight for prominent headings and `400` for body text.
  - Ensure generous line heights of `1.2` to `1.5` are applied to all text sizes to enhance readability and visual comfort.
  - Prioritize `400` (Regular) and `700` (Bold) weights to define hierarchy, using `700` for primary headings and `400` for most body and descriptive text.

## 4. Component Stylings

### Buttons
Buttons feature crisp typography and clear visual feedback, with a consistent `0.2s` `ease` transition for interactive states.

#### Primary Button
A prominent call-to-action button with a solid blue background and white text.
```css
.button-primary {
  background-color: var(--colors-primary, #0000ff);
  color: var(--colors-text-inverse, #ffffff);
  font-family: var(--typography-body-family, 'Suisseintl');
  font-size: 14px;
  font-weight: 400;
  padding: 9px 16px;
  border: none;
  border-radius: var(--radius-lg, 12px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease),
              box-shadow var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease);
}

.button-primary:hover {
  box-shadow: var(--elevation-button-hover, 0px 0px 40px rgba(113, 68, 216, 0.8));
}

.button-primary:active {
  transform: scale(0.98);
  box-shadow: var(--elevation-button-active, 0px 0px 40px rgba(113, 68, 216, 0.5));
}

.button-primary:disabled {
  background-color: var(--colors-primary-disabled-bg, #d1d1fa); /* inferred from screenshot */
  color: var(--colors-text-inverse, #ffffff); /* inferred from screenshot */
  cursor: not-allowed;
  box-shadow: none;
}
```

#### Secondary Button
A outlined button used for secondary actions, featuring a white background and blue border.
```css
.button-secondary {
  background-color: var(--colors-background, #ffffff);
  color: var(--colors-text-primary, #000000);
  font-family: var(--typography-body-family, 'Suisseintl');
  font-size: 14px;
  font-weight: 400;
  padding: 9px 15px;
  border: 1px solid var(--colors-primary, #0000ff);
  border-radius: var(--radius-lg, 12px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease),
              border-color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease),
              transform var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease);
}

.button-secondary:hover {
  background-color: var(--colors-secondary-hover-bg, #f2f2f2); /* inferred from screenshot */
  border-color: var(--colors-primary, #0000ff); /* inferred from screenshot */
}

.button-secondary:active {
  transform: scale(0.98); /* inferred from screenshot */
}

.button-secondary:disabled {
  background-color: var(--colors-border-subtle, #eaecf0); /* inferred from screenshot */
  border-color: var(--colors-border-subtle, #eaecf0); /* inferred from screenshot */
  color: var(--colors-text-muted, #737373); /* inferred from screenshot */
  cursor: not-allowed;
}
```

#### Ghost Button
A text-only button for tertiary actions or navigation, with no background or border.
```css
.button-ghost {
  background-color: transparent;
  color: var(--colors-text-secondary, #222222);
  font-family: var(--typography-body-family, 'Suisseintl');
  font-size: 14px;
  font-weight: 400;
  padding: 7px 0px;
  border: none;
  border-radius: 0;
  cursor: pointer;
  transition: color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease),
              text-decoration-color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease);
}

.button-ghost:hover {
  color: var(--colors-primary, #0000ff); /* inferred from screenshot */
  text-decoration: none; /* from pseudoStates */
}

.button-ghost:active {
  color: var(--colors-primary, #0000ff); /* inferred from screenshot */
  transform: scale(0.98); /* inferred from pseudoStates */
}

.button-ghost:disabled {
  color: var(--colors-border, #dddddd); /* inferred from screenshot */
  cursor: default;
}
```

### Cards & Containers
Cards are used to segment content, featuring soft rounded corners and subtle borders.

#### Standard Card
A clean container for content, typically with a light background and rounded corners.
```css
.card {
  background-color: var(--colors-surface, #f9fafb);
  color: var(--colors-text-primary, #000000);
  border: 1px solid var(--colors-border-subtle, #eaecf0);
  border-radius: var(--radius-xxl, 24px);
  padding: 32px; /* inferred from screenshot */
  box-shadow: none;
  transition: box-shadow var(--motion-duration-card, 0.15s) var(--motion-easing-standard, ease);
}

.card:hover {
  box-shadow: var(--elevation-card-hover, 0px 4px 12px rgba(0,0,0,0.08)); /* inferred from screenshot */
}
```

#### SOC 2 Certified Card
A distinct card variant with a gradient background, used for highlighting certifications.
```css
.card-soc-certified {
  background: linear-gradient(135deg, var(--colors-gradient-soc-start, #6437c98f), var(--colors-gradient-soc-end, #a5b4ff)); /* inferred from screenshot */
  color: var(--colors-text-inverse, #ffffff);
  border: none;
  border-radius: var(--radius-xl, 16px);
  padding: 32px; /* inferred from screenshot */
  box-shadow: none;
  transition: transform var(--motion-duration-card, 0.15s) var(--motion-easing-standard, ease);
}

.card-soc-certified:hover {
  transform: translateY(-2px); /* inferred from screenshot */
}
```

### Inputs & Forms
Form elements are clean and functional, with clear states for focus and disability.

#### Text Input
A standard text input field with a subtle border and rounded corners.
```css
.input-text {
  background-color: var(--colors-background, #ffffff);
  color: var(--colors-text-primary, #000000);
  font-family: var(--typography-body-family, 'Suisseintl');
  font-size: 16px; /* inferred from screenshot */
  font-weight: 400;
  padding: 10px 12px;
  border: 1px solid var(--colors-border, #dddddd);
  border-radius: var(--radius-lg, 12px);
  transition: border-color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease),
              box-shadow var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease);
}

.input-text:focus {
  border-color: var(--colors-primary, #0000ff);
  outline: none;
  box-shadow: 0 0 0 2px rgba(0, 0, 255, 0.2); /* inferred from screenshot */
}

.input-text:disabled {
  background-color: var(--colors-input-disabled-bg, #eeeeee);
  color: var(--colors-text-muted, #737373); /* inferred from screenshot */
  cursor: not-allowed;
  border-color: var(--colors-border, #dddddd);
}
```

#### Form Label
Standard label for form fields.
```css
.form-label {
  color: var(--colors-text-primary, #000000);
  font-family: var(--typography-body-family, 'Suisseintl');
  font-size: 14px;
  font-weight: 500; /* inferred from screenshot */
  line-height: 1.5;
  margin-bottom: 8px; /* inferred from screenshot */
}
```

#### Checkbox/Radio
Standard checkbox/radio styling (not observed in source, using inferred defaults).
```css
.checkbox, .radio {
  appearance: none;
  width: 18px; /* inferred from screenshot */
  height: 18px; /* inferred from screenshot */
  border: 1px solid var(--colors-border, #dddddd);
  border-radius: var(--radius-sm, 6px); /* 50% for radio */
  background-color: var(--colors-background, #ffffff);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 0.1s) var(--motion-easing-standard, ease),
              border-color var(--motion-duration-fast, 0.1s) var(--motion-easing-standard, ease);
}

.checkbox:checked, .radio:checked {
  background-color: var(--colors-primary, #0000ff);
  border-color: var(--colors-primary, #0000ff);
}

.checkbox:focus, .radio:focus {
  outline: 2px solid rgba(0, 0, 255, 0.3); /* inferred from screenshot */
  outline-offset: 2px;
}

.checkbox:disabled, .radio:disabled {
  background-color: var(--colors-input-disabled-bg, #eeeeee);
  border-color: var(--colors-border, #dddddd);
  cursor: not-allowed;
}
```

### Navigation
The navigation system is clean and uses subtle interactions.

#### Top Navigation Bar
The main header bar for site navigation.
```css
.nav-bar {
  background-color: var(--colors-background, #ffffff);
  border-bottom: 1px solid var(--colors-border-subtle, #eaecf0); /* inferred from screenshot */
  padding: 16px 64px; /* inferred from screenshot */
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: sticky;
  top: 0;
  z-index: 100; /* inferred from screenshot */
}
```

#### Navigation Link
Individual links within the navigation bar.
```css
.nav-link {
  color: var(--colors-text-secondary, #222222);
  font-family: var(--typography-caption-family, 'Suisseintl');
  font-size: 14px;
  font-weight: 400;
  padding: 7px 12px; /* inferred from screenshot */
  text-decoration: none;
  transition: color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease);
}

.nav-link:hover {
  color: var(--colors-primary, #0000ff); /* inferred from screenshot */
  text-decoration: none; /* from pseudoStates */
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--colors-primary, #0000ff);
  border-bottom: 2px solid var(--colors-primary, #0000ff); /* inferred from screenshot */
  padding-bottom: 5px; /* inferred from screenshot */
}
```

#### Dropdown Menu
Menu for nested navigation items (e.g., under "Platform").
```css
.dropdown-menu {
  background-color: var(--colors-background, #ffffff);
  border-radius: var(--radius-lg, 12px);
  box-shadow: 0px 4px 20px rgba(0,0,0,0.08); /* inferred from screenshot */
  padding: 12px 0;
  z-index: 10; /* inferred from z-index-cookie above dropdowns */
  min-width: 200px; /* inferred from screenshot */
}

.dropdown-menu .n-nav-dd-link { /* using class from componentFamilies */
  color: var(--colors-text-secondary, #222222);
  font-family: var(--typography-caption-family, 'Suisseintl');
  font-size: 14px;
  font-weight: 400;
  padding: 8px 16px;
  text-decoration: none;
  display: block;
  transition: background-color var(--motion-duration-fast, 0.1s) var(--motion-easing-standard, ease),
              color var(--motion-duration-fast, 0.1s) var(--motion-easing-standard, ease);
}

.dropdown-menu .n-nav-dd-link:hover {
  background-color: var(--colors-surface, #f9fafb); /* inferred from screenshot */
  color: var(--colors-primary, #0000ff); /* inferred from screenshot */
}
```

### Links
Standard text links used throughout the content.

#### Standard Link
Default text link, typically blue.
```css
.link-standard {
  color: var(--colors-primary, #0000ff);
  font-family: var(--typography-body-family, 'Suisseintl');
  font-size: 18px; /* inferred from screenshot */
  font-weight: 400;
  text-decoration: none;
  transition: opacity var(--motion-duration-card, 0.15s) var(--motion-easing-standard, ease); /* from .r-link */
}

.link-standard:hover {
  text-decoration: underline; /* inferred from screenshot */
  opacity: 0.8; /* from .r-link:hover */
}

.link-standard:visited {
  color: var(--colors-primary, #0000ff); /* inferred from screenshot */
}
```

#### Secondary Link
A less prominent link, often in darker text.
```css
.link-secondary {
  color: var(--colors-text-secondary, #222222);
  font-family: var(--typography-body-family, 'Suisseintl');
  font-size: 14px; /* inferred from screenshot */
  font-weight: 400;
  text-decoration: none;
  transition: color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease);
}

.link-secondary:hover {
  color: var(--colors-primary, #0000ff); /* inferred from screenshot */
  text-decoration: underline; /* inferred from screenshot */
}

.link-secondary:visited {
  color: var(--colors-text-secondary, #222222); /* inferred from screenshot */
}
```

### Badges
(none observed in source)

## 5. Layout Principles
- **Spacing System**: The design system uses a `4px` base unit for spacing, establishing a consistent rhythm. The scale includes: `[4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 128]`.
  - **Usage Context**:
    - `4px, 8px`: Smallest gaps, inline element spacing, icons to text.
    - `12px, 16px`: Component internal padding, spacing between small elements.
    - `20px, 24px`: Padding within cards, spacing between form elements.
    - `32px, 40px`: Vertical spacing between content blocks, larger component padding.
    - `48px, 64px`: Section padding, major vertical content separation.
    - `128px`: Hero section padding, large structural gaps.
- **Grid & Container**:
  - Max width: `1280px` (inferred from screenshot)
  - Columns: `12` (inferred from screenshot)
  - Gutter: `24px` (inferred from screenshot)
  - Section Padding: `64px` horizontal, `64px` vertical (inferred from screenshot)
- **Whitespace Philosophy**: Rask.ai employs a generous whitespace philosophy, particularly for vertical separation, to create a sense of openness and highlight content blocks. This ample breathing room ensures content is not overwhelming and guides the user's eye through the page.
- **Border Radius Scale**:
  - `sm`: `6px` — Used for small interactive elements, input fields.
  - `md`: `8px` — (Not explicitly used, but available in scale)
  - `lg`: `12px` — Applied to buttons, dropdown menus, and smaller cards.
  - `xl`: `16px` — Used for feature highlight cards, such as the SOC 2 Certified card.
  - `xxl`: `24px` — The dominant radius for main content cards and video players, providing a soft, modern feel.
  - `full`: `100px` — Reserved for pill-shaped elements or avatars.

## 6. Depth & Elevation
The elevation system is subtle, primarily indicating interactivity and layering of content.
- **Flat (z-0)**: `none` — Default state for background elements and static content cards.
- **Popup Background (z-1)**: `none` — Used for overlay backgrounds that appear beneath popups, like `div.n-popup-bg`.
- **Content Container (z-2)**: `none` — For content layers within specific components, like `div.r-container`.
- **Video Player (z-3)**: `none` — For elements like `div.plyr_component`.
- **Hero Video (z-4)**: `none` — For the main hero video wrapper, `div.r-new-hero-video-w`.
- **Interactive (z-10)**: `0px 0px 40px rgba(113, 68, 216, 0.8)` (on hover) — Applied to buttons on hover, creating a glowing effect. Also used for cookie banners, like `div.CybotCookiebotFader`.
- **Navigation Dropdown (z-11)**: `0px 4px 20px rgba(0,0,0,0.08)` (inferred) — Used for navigation dropdowns and similar layered interactive elements.
- **Modal Close Button (z-20)**: `0px 8px 30px rgba(0,0,0,0.15)` (inferred) — For critical interactive elements that sit above most other content, like `div.n-popup-close-btn`.

**Shadow Philosophy**: Shadows are used sparingly, primarily to provide clear visual feedback on interactive elements like buttons and cards on hover. They also define the stacking order of overlays and modals, ensuring that focused content is clearly elevated above the background without introducing heavy, distracting depth.

## 7. Do's and Don'ts

### Do's
- Use `colors.primary` (`#0000ff`) consistently for all primary call-to-action buttons.
- Ensure body text uses `colors.text-primary` (`#000000`) on `colors.background` (`#ffffff`); measured ratio 21, passes AAA.
- Apply `radius.xxl` (`24px`) to main content cards for a soft, approachable aesthetic.
- Maintain `spacing.scale` values, especially `32px` for vertical separation between sections.
- Use `typography.heading-1` (`Suisseintl 48px 700`) for major section titles.
- Pair `colors.text-inverse` (`#ffffff`) with `colors.primary` (`#0000ff`) for all primary button text; measured ratio 8.59, passes AAA.
- Implement `motion.duration-base` (`0.2s`) for all button and link transitions.
- Use `colors.border-subtle` (`#eaecf0`) for subtle card borders, not `colors.border` (`#dddddd`).
- Apply `elevation.button-hover` (`0px 0px 40px rgba(113, 68, 216, 0.8)`) to primary buttons on hover.
- Use `typography.caption` (`14px`) for navigation links, ensuring `colors.text-secondary` (`#222222`) is used.

### Don'ts
- Avoid using `colors.text-muted` (`#737373`) on `colors.surface` (`#f9fafb`) for small text; measured ratio ~4.04 (inferred), fails AA for small text.
- Do not introduce custom spacing values outside the `spacing.scale` `[4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 128]`.
- Refrain from using `Suisseworks` for general body text; reserve it for specific stylistic headings like "Enterprise-ready solution".
- Do not apply `box-shadow` to static cards; reserve `elevation.card-hover` for `:hover` states to indicate interactivity.
- Avoid using text sizes smaller than `typography.caption` (`14px`) for any content.
- Never use `colors.primary` (`#0000ff`) as background for large text blocks due to high saturation.
- Do not use `colors.border` (`#dddddd`) for primary button borders; use `colors.primary` (`#0000ff`) or `none`.
- Avoid `text-decoration: underline` on navigation links by default; apply it only on `:hover` if desired.
- Do not use `colors.input-disabled-bg` (`#eeeeee`) for active input backgrounds.
- Do not use `font-weight: 700` on body text (`18px`); reserve it for `typography.heading-2` and above.

## 8. Responsive Behavior
- **Suggested Breakpoints**:
  - **Mobile Small** (~400px): Hero text `56px` reduces to `28px`; single-column layout for main content.
  - **Mobile Large** (~479px): Stack multi-column card layouts vertically; adjust horizontal padding to `24px`.
  - **Tablet** (~767px): Main navigation collapses into a hamburger menu; image and text blocks may stack.
  - **Desktop Small** (~991px): Restore full navigation; allow 2-column card layouts; adjust section padding to `48px`.
  - **Desktop** (~992px): Enable multi-column layouts; content width expands to `100%` up to `1280px` max.
  - **Desktop Large** (~1300px): Maximize content width to `1280px` with `64px` section padding.
- **Touch Targets**:
  - Minimum touch target size for interactive elements is `44px` by `44px` (inferred).
  - Maintain at least `8px` of clear space between touch targets to prevent accidental taps (inferred).
- **Collapsing Strategy**:
  - Navigation: The top navigation bar's links collapse into a hamburger menu icon on screens smaller than `767px`.
  - Cards: Multi-column card grids, such as feature lists, transition to a single-column stack below `767px`.
  - Typography: Display and heading font sizes scale down significantly on mobile, with `typography.display` (`56px`) reducing to `28px` on `400px` screens.
  - Padding: Horizontal section padding reduces from `64px` to `24px` on mobile, maintaining content readability.
  - Forms: Input fields maintain full width but may reduce vertical padding to `8px 10px` on smaller viewports.
  - Spacing: Larger spacing values like `64px` for section breaks reduce to `32px` or `24px` on mobile to optimize vertical density.

## 9. Agent Prompt Guide
- **Quick Color Reference**
  - `primary`: `#0000ff`
  - `background`: `#ffffff`
  - `text-primary`: `#000000`
  - `text-secondary`: `#222222`
  - `text-inverse`: `#ffffff`
  - `text-muted`: `#737373`
  - `surface`: `#f9fafb`
  - `border`: `#dddddd`
  - `border-subtle`: `#eaecf0`
- **Iteration Guide**
  1. Always use `colors.primary` (`#0000ff`) for all main call-to-action buttons.
  2. Ensure all text uses `Suisseintl` font family, with `Suisseworks` reserved for specific styled headings.
  3. Apply `radius.xxl` (`24px`) to primary content cards and `radius.lg` (`12px`) to buttons.
  4. Maintain a `4px` base spacing scale, using `32px` for vertical content separation and `64px` for section padding.
  5. Primary buttons (`.button-primary`) should have `9px 16px` padding and `font-weight: 400`.
  6. Input fields (`.input-text`) must include a `1px solid colors.border` (`#dddddd`) and `radius.lg` (`12px`).
  7. Implement `0.2s ease` transitions for all interactive elements, including buttons and links.
  8. Ensure `colors.text-primary` (`#000000`) on `colors.background` (`#ffffff`) passes AAA contrast (ratio 21).
  9. Navigation links (`.nav-link`) should be `14px` `400` weight, using `colors.text-secondary` (`#222222`).
  10. Cards should use `colors.surface` (`#f9fafb`) background and `border-subtle` (`#eaecf0`) border.
  11. Implement `elevation.button-hover` (`0px 0px 40px rgba(113, 68, 216, 0.8)`) for button hover states.
  12. On mobile screens (`max-width: 767px`), collapse the main navigation into a hamburger menu.