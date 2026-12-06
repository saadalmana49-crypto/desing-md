---
name: Town
url: https://www.town.com
colors:
  primary: '#1c1b1b'
  primary-hover: '#333333' # inferred from screenshot
  primary-active: '#000000' # inferred from screenshot
  background: '#ffffff'
  background-dark: '#1c1b1b'
  background-subtle: '#fdfdfc' # from contrastPairs
  text-primary: '#1c1b1b'
  text-inverse: '#ffffff'
  text-muted: '#a5a5a5' # inferred from disabled button text
  neutral-light: '#f7f8f4'
  accent-blue-light: '#c4e2fb'
  accent-pink-light: '#fcc6f5'
  accent-grey-light: '#dde8f1'
  accent-orange-dark: '#eb4819'
  text-accent-brown: '#a5380b'
  text-accent-pink: '#bc28a4'
  text-accent-dark-red: '#50110c'
  text-accent-red: '#b1120b'
  text-accent-blue: '#2322b8'
  text-accent-darker-blue: '#1335b1'
  text-accent-berry: '#b14a76'
  border-light: '#ecece9'
  focus-ring: 'rgb(253, 253, 252)'
typography:
  display:
    family: 'sans'
    size: 80px
    weight: 700
    line-height: 1.2
  h1:
    family: 'sans'
    size: 40px
    weight: 700
    line-height: 1.2
  h2:
    family: 'sans'
    size: 32px
    weight: 700
    line-height: 1.2
  h3:
    family: 'sans'
    size: 20px
    weight: 405
    line-height: 1.5
  body-large:
    family: 'sans'
    size: 18px
    weight: 405
    line-height: 1.5
  body:
    family: 'sans'
    size: 16px
    weight: 405
    line-height: 1.5
  caption:
    family: 'sans'
    size: 14px
    weight: 405
    line-height: 1.5
  code:
    family: 'ui-monospace'
    size: 16px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [0, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80]
radius:
  sm: 6px
  md: 8px
  lg: 10px
  full: 9999px
elevation:
  inset-default: 'color(srgb 0.109804 0.105882 0.105882 / 0.2) 0px 0px 0px 1px inset'
  card-outline: 'rgba(26, 25, 26, 0.05) 0px 0px 0px 1px'
  card-default: 'rgba(26, 25, 26, 0.05) 0px 0px 0px 0px, rgba(0, 0, 0, 0.04) 0px 0px 1px 0px, rgba(0, 0, 0, 0.04) 0px 1px 3px 0px'
  inset-dark: 'rgba(28, 27, 27, 0.1) 0px 0px 0px 1px inset'
  focus-ring: 'rgb(253, 253, 252) 0px 0px 0px 2px'
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.text-inverse}'
    radius: '{radius.sm}'
    padding: '10px 10px'
    font-weight: 450
  button-secondary:
    bg: '{colors.background}'
    text: '{colors.text-primary}'
    border: '1px solid {colors.border-light}'
    radius: '{radius.sm}'
    padding: '10px 10px'
    font-weight: 450
  card:
    bg: '{colors.background}'
    radius: '{radius.sm}'
    shadow: '{elevation.card-default}'
motion:
  duration-base: '.15s'
  easing-standard: 'cubic-bezier(.4,0,.2,1)'
  easing-in: 'cubic-bezier(.4,0,1,1)'
  animation-hero-rise: '0.8s'
  animation-shimmer-text: '3s'
  animation-deck-thumb-sweep: '2.2s'
  animation-assignee-bounce: '0.5s'
layout:
  max-width: 1280px # inferred from screenshot
  columns: 12 # inferred from screenshot
  gutter: 24px # inferred from screenshot
breakpoints:
  mobile-small: 400px
  mobile-large: 768px
  tablet: 992px
  desktop: 1023px
  desktop-large: 1280px
  desktop-xl: 1920px
---

# Design System Inspired by Town

## 1. Visual Theme & Atmosphere
Town's design system presents a clean, professional interface grounded in a high-contrast palette of `#ffffff` backgrounds and `#1c1b1b` text. Large, bold `sans` typography, particularly the 80px `Display` size, commands attention in hero sections, balanced by generous 64px vertical spacing. Playful, hand-drawn illustrations featuring characters like "Bud" and "Bo" introduce a friendly, approachable counterpoint, often highlighted with subtle accent colors such as `#c4e2fb` and `#fcc6f5`. The overall aesthetic is one of modern utility with a distinct, warm personality.

Interactive elements are subtly animated with `0.15s cubic-bezier(.4,0,.2,1)` transitions, ensuring a responsive feel. Key sections feature `hero-rise` and `shimmer-text` animations, adding dynamic engagement without overwhelming the user. The interplay of crisp typography and whimsical graphics creates an inviting yet highly functional user experience, reinforcing the brand's identity as an "unusually helpful AI work assistant."

**Key Characteristics**
- **High Contrast**: `#1c1b1b` text on `#ffffff` background.
- **Bold Typography**: `sans` family, 80px `Display` headings.
- **Playful Illustrations**: Hand-drawn characters with accent colors.
- **Subtle Interactions**: `0.15s` transitions for interactive elements.
- **Generous Whitespace**: Ample 64px section padding.
- **Rounded Corners**: `6px` border-radius on buttons and cards.
- **Dynamic Animations**: `hero-rise` and `shimmer-text` keyframes.

## 2. Color Palette & Roles
Town's color palette is built on a foundation of strong neutrals, complemented by a range of vibrant accents used sparingly for emphasis and visual interest, especially within illustrations.

-   **Primary**: `#1c1b1b` – The dominant dark color, used for main calls-to-action, primary text, and as a dark background for footer sections.
-   **Primary Hover**: `#333333` – A slightly lighter shade of black, used for hover states on primary interactive elements (inferred from screenshot).
-   **Primary Active**: `#000000` – Pure black, for active states on primary interactive elements (inferred from screenshot).
-   **Background**: `#ffffff` – The main canvas color for most content areas, providing a clean and bright foundation.
-   **Background Dark**: `#1c1b1b` – Used for dark sections and footers, creating strong visual separation.
-   **Background Subtle**: `#fdfdfc` – A very light off-white, found in contrast pair analysis, likely used for subtle background variations or tinted surfaces.
-   **Text Primary**: `#1c1b1b` – The default color for body text, headings, and most content, ensuring high readability.
-   **Text Inverse**: `#ffffff` – Used for text placed on dark backgrounds or primary buttons, ensuring legibility.
-   **Text Muted**: `#a5a5a5` – A light grey for disabled states or secondary, less emphasized text (inferred from screenshot).
-   **Neutral Light**: `#f7f8f4` – A subtle, warm off-white, often used for secondary backgrounds or subtle containers.
-   **Accent Blue Light**: `#c4e2fb` – A soft, light blue, frequently seen in illustrations and as a background highlight.
-   **Accent Pink Light**: `#fcc6f5` – A gentle, light pink, adding warmth and playfulness to graphical elements.
-   **Accent Grey Light**: `#dde8f1` – A cool, light grey-blue, used for subtle visual differentiation in illustrations.
-   **Accent Orange Dark**: `#eb4819` – A vibrant, deep orange, used for specific highlights or warnings within illustrations.
-   **Text Accent Brown**: `#a5380b` – A rich brown, used for specific highlighted text elements.
-   **Text Accent Pink**: `#bc28a4` – A bright pink, used for distinct text accents.
-   **Text Accent Dark Red**: `#50110c` – A deep, muted red, for specific text highlights.
-   **Text Accent Red**: `#b1120b` – A vibrant red, for specific text highlights.
-   **Text Accent Blue**: `#2322b8` – A strong, classic blue, used for standard links and interactive text.
-   **Text Accent Darker Blue**: `#1335b1` – A deeper blue, used for hover states on `Text Accent Blue` links.
-   **Text Accent Berry**: `#b14a76` – A muted berry tone, used for visited link states or specific text accents.
-   **Border Light**: `#ecece9` – A very light grey, used for subtle borders on buttons, cards, and input fields.
-   **Focus Ring**: `rgb(253, 253, 252)` – A bright, almost white color, providing a clear visual indicator for focused elements.

## 3. Typography Rules
-   **Font Family**: The primary font family is `sans` (likely a system font or a custom sans-serif), with `system-ui, arial, sans-serif` as fallbacks. `slab` (Georgia, serif) is used for specific textual accents, and `handwriting` and `diatype` for unique illustrative text. Code snippets utilize `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace`.
-   **Hierarchy**:
    -   **Display**: `sans` `80px` `700` · line-height `1.2` · tracking `none` · Used for prominent hero section headings.
    -   **H1**: `sans` `40px` `700` · line-height `1.2` · tracking `none` · Major section titles.
    -   **H2**: `sans` `32px` `700` · line-height `1.2` · tracking `none` · Secondary section headings.
    -   **H3**: `sans` `20px` `405` · line-height `1.5` · tracking `none` · Subheadings and feature titles.
    -   **Body Large**: `sans` `18px` `405` · line-height `1.5` · tracking `none` · Enhanced body copy for emphasis.
    -   **Body**: `sans` `16px` `405` · line-height `1.5` · tracking `none` · Standard paragraph text.
    -   **Caption**: `sans` `14px` `405` · line-height `1.5` · tracking `none` · Small text, labels, and metadata.
    -   **Code/Mono**: `ui-monospace` `16px` `400` · line-height `1.5` · tracking `normal` · For code blocks and technical content.
-   **Principles**:
    -   **Clarity and Readability**: Prioritize the `sans` family with `405` weight for body text to ensure optimal readability on `#ffffff` backgrounds.
    -   **Strong Hierarchy**: Utilize `700` weight for all heading levels (Display, H1, H2) to establish a clear visual hierarchy and guide user attention.
    -   **Expressive Accents**: Employ the `slab` and `handwriting` families sparingly for decorative text or brand-specific elements to add personality.
    -   **Consistent Line Height**: Maintain a `1.5` line height for body and caption text to improve legibility and visual flow.
    -   **Purposeful Contrast**: Ensure sufficient contrast between text and background colors, especially for interactive elements and critical information, adhering to AAA standards where possible.

## 4. Component Stylings

### Buttons
Town's buttons are designed for clarity and a consistent interactive experience, featuring subtle transitions and clear state changes.

#### Primary Button
A solid, dark button for key actions, with white text. It subtly darkens on hover and becomes pure black when active.
```css
.button-primary {
  background-color: var(--color-primary, #1c1b1b);
  color: var(--color-text-inverse, #ffffff);
  font-family: var(--typography-body-family, sans);
  font-size: var(--typography-caption-size, 14px); /* inferred from buttons array */
  font-weight: var(--typography-h3-weight, 450);
  padding: 10px 10px;
  border: none;
  border-radius: var(--radius-sm, 6px);
  transition: background-color var(--motion-duration-base, .15s) var(--motion-easing-standard, cubic-bezier(.4,0,.2,1)),
              color var(--motion-duration-base, .15s) var(--motion-easing-standard, cubic-bezier(.4,0,.2,1));
}

.button-primary:hover {
  background-color: var(--color-primary-hover, #333333); /* inferred from screenshot */
}

.button-primary:active {
  background-color: var(--color-primary-active, #000000); /* inferred from screenshot */
}

.button-primary:disabled {
  background-color: var(--color-neutral-light, #f7f8f4);
  color: var(--color-text-muted, #a5a5a5); /* inferred from screenshot */
  cursor: not-allowed;
}
```


<details>
<summary>Secondary Button</summary>

A transparent button with a light border and dark text, used for less prominent actions. It gains a subtle background on hover.
```css
.button-secondary {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #1c1b1b);
  font-family: var(--typography-body-family, sans);
  font-size: var(--typography-caption-size, 14px); /* inferred from buttons array */
  font-weight: var(--typography-h3-weight, 450);
  padding: 10px 10px;
  border: 1px solid var(--color-border-light, #ecece9);
  border-radius: var(--radius-sm, 6px);
  transition: background-color var(--motion-duration-base, .15s) var(--motion-easing-standard, cubic-bezier(.4,0,.2,1)),
              border-color var(--motion-duration-base, .15s) var(--motion-easing-standard, cubic-bezier(.4,0,.2,1)),
              color var(--motion-duration-base, .15s) var(--motion-easing-standard, cubic-bezier(.4,0,.2,1));
}

.button-secondary:hover {
  background-color: var(--color-neutral-light, #f7f8f4); /* inferred from screenshot */
}

.button-secondary:active {
  background-color: var(--color-accent-grey-light, #dde8f1); /* inferred from screenshot */
}

.button-secondary:disabled {
  opacity: 0.5; /* inferred from screenshot */
  cursor: not-allowed;
}
```

</details>

<details>
<summary>Ghost Button</summary>

A text-only button for tertiary actions, typically within content. It underlines on hover for clear interaction.
```css
.button-ghost {
  background-color: transparent;
  color: var(--color-text-primary, #1c1b1b);
  font-family: var(--typography-body-family, sans);
  font-size: var(--typography-caption-size, 14px); /* inferred from buttons array */
  font-weight: var(--typography-body-weight, 405);
  padding: 0;
  border: none;
  border-radius: 0;
  transition: text-decoration var(--motion-duration-base, .15s) var(--motion-easing-standard, cubic-bezier(.4,0,.2,1));
}

.button-ghost:hover {
  text-decoration: underline; /* inferred from screenshot */
}

.button-ghost:active {
  color: var(--color-primary-active, #000000); /* inferred from screenshot */
}

.button-ghost:disabled {
  color: var(--color-text-muted, #a5a5a5); /* inferred from screenshot */
  cursor: not-allowed;
}
```

</details>
### Cards & Containers
Cards are used to group related content, featuring a subtle border and shadow for depth. They lift slightly on hover.

#### Standard Card
A clean, white card with a subtle outline and shadow, used for content blocks and feature displays.
```css
.card-standard {
  background-color: var(--color-background, #ffffff);
  border: 1px solid var(--color-border-light, #ecece9); /* inferred from screenshot */
  border-radius: var(--radius-sm, 6px);
  box-shadow: var(--elevation-card-default, rgba(26, 25, 26, 0.05) 0px 0px 0px 0px, rgba(0, 0, 0, 0.04) 0px 0px 1px 0px, rgba(0, 0, 0, 0.04) 0px 1px 3px 0px);
  transition: box-shadow var(--motion-duration-base, .15s) var(--motion-easing-standard, cubic-bezier(.4,0,.2,1)),
              transform var(--motion-duration-base, .15s) var(--motion-easing-standard, cubic-bezier(.4,0,.2,1));
}

.card-standard:hover {
  box-shadow: 0px 2px 8px rgba(0, 0, 0, 0.1); /* inferred from screenshot */
  transform: translateY(-2px); /* inferred from screenshot */
}
```

### Inputs & Forms
Form elements are designed for clarity and ease of use, with clear focus states and disabled styling.

#### Text Input
A standard text input field with a light border and a distinct focus ring.
```css
.input-text {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #1c1b1b);
  font-family: var(--typography-body-family, sans);
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 405);
  padding: 10px 12px; /* inferred from screenshot */
  border: 1px solid var(--color-border-light, #ecece9);
  border-radius: var(--radius-sm, 6px);
  transition: border-color var(--motion-duration-base, .15s) var(--motion-easing-standard, cubic-bezier(.4,0,.2,1)),
              box-shadow var(--motion-duration-base, .15s) var(--motion-easing-standard, cubic-bezier(.4,0,.2,1));
}

.input-text:focus {
  outline: 2px solid var(--color-focus-ring, rgb(253, 253, 252));
  outline-offset: 1px; /* inferred from screenshot */
  border-color: transparent; /* inferred from screenshot */
}

.input-text:disabled {
  background-color: var(--color-neutral-light, #f7f8f4);
  color: var(--color-text-muted, #a5a5a5); /* inferred from screenshot */
  cursor: not-allowed;
  opacity: 0.8; /* inferred from screenshot */
}
```


<details>
<summary>Form Label</summary>

Standard label styling for form fields.
```css
.form-label {
  color: var(--color-text-primary, #1c1b1b);
  font-family: var(--typography-body-family, sans);
  font-size: var(--typography-caption-size, 14px);
  font-weight: var(--typography-body-weight, 405);
  line-height: 1.5;
}
```

</details>

<details>
<summary>Checkbox/Radio</summary>

A custom checkbox/radio input with a distinct checked state.
```css
.input-checkbox-radio {
  appearance: none;
  display: inline-block;
  width: 16px; /* inferred from screenshot */
  height: 16px; /* inferred from screenshot */
  border: 1px solid var(--color-border-light, #ecece9);
  border-radius: var(--radius-sm, 6px); /* inferred for checkbox, full for radio */
  background-color: var(--color-background, #ffffff);
  vertical-align: middle;
  cursor: pointer;
  transition: background-color var(--motion-duration-base, .15s) var(--motion-easing-standard, cubic-bezier(.4,0,.2,1)),
              border-color var(--motion-duration-base, .15s) var(--motion-easing-standard, cubic-bezier(.4,0,.2,1));
}

.input-checkbox-radio:checked {
  background-color: var(--color-primary, #1c1b1b); /* inferred from screenshot */
  border-color: var(--color-primary, #1c1b1b); /* inferred from screenshot */
  /* For checkbox, add checkmark icon via background-image */
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='%23ffffff' stroke-width='3' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpolyline points='20 6 9 17 4 12'%3E%3C/polyline%3E%3C/svg%3E"); /* inferred from common practice */
  background-size: 100% 100%; /* inferred */
  background-position: center; /* inferred */
  background-repeat: no-repeat; /* inferred */
}

.input-checkbox-radio[type="radio"] {
  border-radius: var(--radius-full, 9999px);
}
```

</details>
### Navigation

#### Top Navigation Bar
The main header navigation bar, providing consistent branding and access to key sections.
```css
.nav-bar-top {
  background-color: var(--color-background, #ffffff);
  height: 64px; /* inferred from screenshot */
  padding: 0 var(--spacing-6, 24px); /* inferred from screenshot */
  display: flex;
  align-items: center;
  justify-content: space-between;
  border-bottom: 1px solid var(--color-border-light, #ecece9); /* inferred from screenshot */
}
```


<details>
<summary>Navigation Link</summary>

Individual links within the navigation, with a subtle color change on hover and a clear active state.
```css
.nav-link {
  color: var(--color-text-primary, #1c1b1b);
  font-family: var(--typography-body-family, sans);
  font-size: var(--typography-caption-size, 14px);
  font-weight: var(--typography-h3-weight, 450);
  padding: var(--spacing-2, 8px) var(--spacing-3, 12px); /* inferred from screenshot */
  text-decoration: none;
  transition: color var(--motion-duration-base, .15s) var(--motion-easing-standard, cubic-bezier(.4,0,.2,1)),
              border-color var(--motion-duration-base, .15s) var(--motion-easing-standard, cubic-bezier(.4,0,.2,1));
}

.nav-link:hover {
  color: var(--color-text-accent-brown, #a5380b); /* inferred from screenshot */
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--color-primary, #1c1b1b);
  border-bottom: 2px solid var(--color-primary, #1c1b1b); /* inferred from screenshot */
}
```

</details>

<details>
<summary>Dropdown Menu</summary>

(No specific dropdown menu observed in source screenshots. Omitting CSS block.)

</details>
### Links

#### Standard Link
A typical inline text link, using the brand's accent blue and underlining on hover.
```css
.link-standard {
  color: var(--color-text-accent-blue, #2322b8);
  text-decoration: underline;
  transition: color var(--motion-duration-base, .15s) var(--motion-easing-standard, cubic-bezier(.4,0,.2,1)),
              text-decoration var(--motion-duration-base, .15s) var(--motion-easing-standard, cubic-bezier(.4,0,.2,1));
}

.link-standard:hover {
  color: var(--color-text-accent-darker-blue, #1335b1);
  text-decoration: none;
}

.link-standard:visited {
  color: var(--color-text-accent-berry, #b14a76); /* inferred from common practice */
}
```


<details>
<summary>Secondary Link</summary>

A less prominent link, often used for supplementary information, with a distinct accent color and no underline by default.
```css
.link-secondary {
  color: var(--color-text-accent-brown, #a5380b);
  text-decoration: none;
  transition: color var(--motion-duration-base, .15s) var(--motion-easing-standard, cubic-bezier(.4,0,.2,1)),
              text-decoration var(--motion-duration-base, .15s) var(--motion-easing-standard, cubic-bezier(.4,0,.2,1));
}

.link-secondary:hover {
  text-decoration: underline;
  color: var(--color-text-accent-brown, #a5380b); /* color remains */
}

.link-secondary:visited {
  color: var(--color-text-accent-berry, #b14a76); /* inferred from common practice */
}
```

</details>
### Badges
(No badges observed in source.)

## 5. Layout Principles
-   **Spacing System**: Town utilizes a `4px` base spacing unit, creating a flexible and consistent scale for all layout and component spacing.
    -   `0px`: No spacing, for tight alignments.
    -   `4px`: Smallest unit, for tight internal component spacing (e.g., icon-text).
    -   `8px`: Default small spacing, for list items, minor element separation.
    -   `12px`: Medium-small spacing, for input field padding, button groups.
    -   `16px`: Base unit, for paragraph margins, card content padding.
    -   `24px`: Standard spacing, for section sub-elements, card-to-card separation.
    -   `32px`: Larger spacing, for major content blocks, vertical rhythm.
    -   `40px`: Significant spacing, for hero element margins, distinct sections.
    -   `48px`: Large spacing, for prominent section breaks.
    -   `64px`: Generous spacing, for main section padding, hero element separation.
    -   `80px`: Extra-large spacing, for major page divisions and full-width content breaks.
-   **Grid & Container** *(Suggested — not measured)*: _Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
    The layout is based on a `1280px` maximum content width, utilizing a `12-column` grid structure with a `24px` gutter. This provides ample flexibility for content arrangement while maintaining a clear visual structure. Major sections typically employ `64px` of vertical padding.
-   **Whitespace Philosophy**: Town embraces a philosophy of generous whitespace, particularly around major content blocks and between sections. This approach enhances readability, reduces cognitive load, and highlights key information. Ample negative space around headings and images allows elements to breathe, contributing to a clean and uncluttered aesthetic.
-   **Border Radius Scale**:
    -   `sm: 6px` – Applied to most interactive elements like `Buttons`, `Input` fields, and `Cards` for a soft, friendly touch.
    -   `md: 8px` – Used for slightly larger containers or specific UI elements requiring a more pronounced curve.
    -   `lg: 10px` – Reserved for larger components or sections where a softer, more rounded appearance is desired.
    -   `full: 9999px` – For pill-shaped elements, avatars, or other perfectly circular/oval components.

## 6. Depth & Elevation
Town utilizes a subtle elevation system, primarily through shadows and z-index values, to create visual hierarchy and indicate interactivity.

-   **Flat (z-0)**: `none` — Default state for most static content and background elements.
-   **Layer 1 (z-1)**: `color(srgb 0.109804 0.105882 0.105882 / 0.2) 0px 0px 0px 1px inset` — For fixed elements like banners that appear above the main flow but below interactive components.
-   **Layer 2 (z-2)**: `rgba(26, 25, 26, 0.05) 0px 0px 0px 1px` — Used for interactive elements or cards that need to subtly stand out from the background.
-   **Layer 3 (z-5)**: `rgba(26, 25, 26, 0.05) 0px 0px 0px 0px, rgba(0, 0, 0, 0.04) 0px 0px 1px 0px, rgba(0, 0, 0, 0.04) 0px 1px 3px 0px` — For sticky headers or elements that need to maintain visibility during scroll.
-   **Layer 4 (z-10)**: `rgba(28, 27, 27, 0.1) 0px 0px 0px 1px inset` — For sticky sections that overlay content below them.
-   **Modal (z-50)**: `rgb(253, 253, 252) 0px 0px 0px 2px` — Reserved for modals, dialogs, or consent banners that require the highest stacking order to ensure user focus.

**Shadow Philosophy**: Shadows are used sparingly and subtly to provide a sense of depth and interaction without appearing heavy. The primary shadow `rgba(0, 0, 0, 0.04) 0px 1px 3px 0px` is light, giving elements a slight lift. A distinct `2px` `rgb(253, 253, 252)` focus ring ensures accessibility for interactive components. Inset shadows are used for subtle internal separation or active states.

## 7. Do's and Don'ts

### Do's
-   Use `Display` (`80px`, `700`) for hero headings on `background` (`#ffffff`) to maximize impact.
-   Pair `Primary Button` (`#1c1b1b` background) with `text-inverse` (`#ffffff`) for high-contrast calls to action.
-   Apply `border-radius: 6px` to all `Buttons`, `Input` fields, and `Cards` for a consistent, soft aesthetic.
-   Maintain `16px` vertical spacing between `Body` text paragraphs for optimal readability.
-   Use `Text Accent Blue` (`#2322b8`) for standard `Links` to denote interactivity.
-   Ensure `Text Primary` (`#1c1b1b`) on `Background` (`#ffffff`) for body text passes AAA contrast (17.19:1).
-   Utilize the `4px` base spacing scale for all granular layout adjustments.
-   Incorporate playful illustrations with accent colors like `#c4e2fb` to add character and warmth.
-   Use `h3` (`20px`, `405`) for feature titles to maintain a clear content hierarchy.
-   Apply `Text Accent Brown` (`#a5380b`) for specific emphasized text, such as within feature descriptions.

### Don'ts
-   Avoid using `Text Accent Dark Red` (`#50110c`) for large blocks of text due to potential readability issues.
-   Do not apply `text-decoration: underline` to `Secondary Links` in their default state.
-   Refrain from using `Display` (`80px`) on any background other than `background` (`#ffffff`) or `background-dark` (`#1c1b1b`).
-   Do not introduce custom spacing values outside the `[0, 4, ..., 80]px` scale.
-   Avoid using `border-radius: 0` on interactive elements; prefer `6px` for a softer touch.
-   Never use `Text Accent Brown` (`#a5380b`) on `Background Subtle` (`#fdfdfc`); measured ratio 6.51:1 passes AA but is less vibrant.
-   Do not use `Text Primary` (`#1c1b1b`) as a background color for `Primary Buttons`.
-   Avoid mixing `slab` and `sans` font families within a single sentence for emphasis.
-   Never use `background-dark` (`#1c1b1b`) with `text-primary` (`#1c1b1b`); measured ratio 1.02:1 fails AA.
-   Do not use `Text Accent Blue` (`#2322b8`) on `Accent Blue Light` (`#c4e2fb`) as it would result in insufficient contrast.

## 8. Responsive Behavior
-   **Breakpoints**:
    -   **Mobile Small** (~400px): `min-width: 400px` · Stack content, simplify navigation, scale typography.
    -   **Mobile Large** (~768px): `min-width: 768px` · Adjust column layouts, expand typography, show more navigation.
    -   **Tablet** (~992px): `min-width: 992px` · Introduce multi-column layouts, full navigation menu.
    -   **Desktop** (~1023px): `min-width: 1023px` · Optimize for standard desktop views, subtle layout shifts.
    -   **Desktop Large** (~1280px): `min-width: 1280px` · Maximize content width, adjust grid for larger screens.
    -   **Desktop XL** (~1920px): `min-width: 1920px` · Accommodate ultra-wide displays, additional content columns.
-   **Touch Targets**:
    -   Ensure all interactive elements, like `Buttons` and `Links`, have a minimum tap area of `44px` by `44px`.
    -   Maintain at least `8px` of clear space between adjacent touch targets to prevent accidental activation.
-   **Collapsing Strategy**:
    -   **Navigation**: Collapse top-level navigation links into a hamburger menu below `992px`; the `Primary Button` (`Sign up`) remains visible.
    -   **Cards**: Stack `Cards` vertically on mobile (`<768px`), transitioning to `2-column` or `3-column` grids on larger viewports.
    -   **Typography**: Scale `Display` and `H1` font sizes down by `30-50%` on mobile (`<768px`) to fit screen width.
    -   **Padding**: Reduce horizontal section padding from `64px` to `24px` on mobile (`<768px`) for better content utilization.
    -   **Forms**: Stack form `Input` fields and `Labels` vertically on mobile (`<768px`), ensuring full width.
    -   **Spacing**: Adapt vertical spacing values, using `24px` for major section breaks on mobile, and `48px` on desktop.

## 9. Agent Prompt Guide
-   **Quick Color Reference**:
    -   `primary`: `#1c1b1b`
    -   `primary-hover`: `#333333`
    -   `primary-active`: `#000000`
    -   `background`: `#ffffff`
    -   `background-dark`: `#1c1b1b`
    -   `background-subtle`: `#fdfdfc`
    -   `text-primary`: `#1c1b1b`
    -   `text-inverse`: `#ffffff`
    -   `text-muted`: `#a5a5a5`
    -   `neutral-light`: `#f7f8f4`
    -   `accent-blue-light`: `#c4e2fb`
    -   `accent-pink-light`: `#fcc6f5`
    -   `accent-grey-light`: `#dde8f1`
    -   `accent-orange-dark`: `#eb4819`
    -   `text-accent-brown`: `#a5380b`
    -   `text-accent-pink`: `#bc28a4`
    -   `text-accent-dark-red`: `#50110c`
    -   `text-accent-red`: `#b1120b`
    -   `text-accent-blue`: `#2322b8`
    -   `text-accent-darker-blue`: `#1335b1`
    -   `text-accent-berry`: `#b14a76`
    -   `border-light`: `#ecece9`
    -   `focus-ring`: `rgb(253, 253, 252)`
-   **Iteration Guide**:
    1.  Always use `Primary Button` with `background-color: #1c1b1b` and `color: #ffffff`.
    2.  Ensure all interactive elements have a `transition` of `0.15s cubic-bezier(.4,0,.2,1)`.
    3.  Apply `border-radius: 6px` consistently to `Buttons`, `Cards`, and `Input` fields.
    4.  Use `Display` (`80px`, `700`) for main hero headings, scaling down for mobile.
    5.  Strictly adhere to the `4px` base spacing scale: `[0, 4, 8, 12, 16, 24, 32, 40, 48, 64, 80]px`.
    6.  Default `Cards` should have `background-color: #ffffff` and `box-shadow: rgba(0, 0, 0, 0.04) 0px 1px 3px 0px`.
    7.  All `Input` fields must include a `2px` `rgb(253, 253, 252)` `outline` on `:focus`.
    8.  Navigation on mobile (`<992px`) must collapse into a hamburger menu, keeping the `Primary Button` visible.
    9.  `Standard Links` should use `color: #2322b8` and underline on hover.
    10. Ensure `Text Primary` (`#1c1b1b`) on `Background` (`#ffffff`) always passes AAA contrast (17.19:1).
    11. Avoid using `background-dark` (`#1c1b1b`) for text, as `text-primary` (`#1c1b1b`) on it fails contrast.
    12. Utilize the `hero-rise` animation for prominent page sections to add dynamic entrance.

<!-- DESIGNMD_VALIDATOR_WARNINGS
{
  "version": 1,
  "generatedAt": "2026-10-22T08:41:02.055Z",
  "summary": {
    "unpairedBanned": 1,
    "bannedPhrase": 0,
    "total": 1
  },
  "warnings": [
    {
      "kind": "unpaired-banned-word",
      "term": "modern",
      "sentence": "The overall aesthetic is one of modern utility with a distinct, warm personality."
    }
  ]
}
-->
