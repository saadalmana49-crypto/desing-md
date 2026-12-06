---
name: AthenaHQ
url: https://athenahq.ai
colors:
  primary: '#4f39f6'
  primary-hover: '#072996'
  background: '#ffffff'
  text-primary: '#080808'
  text-secondary: '#464646'
  text-muted: '#5f5b56'
  text-inverse: '#f8f8f8'
  surface: '#fbfbfb'
  border: '#464646'
  border-subtle: '#ebebeb'
  accent-teal: '#0096a3'
  accent-gold: '#d4af37'
  accent-dark-blue: '#072996'
  dark-surface: '#1a1a1a'
  link: '#4f39f6'
  link-hover: '#072996'
typography:
  display:
    family: 'Space Grotesk'
    size: 72px
    weight: 300
    line-height: 1.2
  heading-xl:
    family: 'Space Grotesk'
    size: 65px
    weight: 300
    line-height: 1.2
  heading-lg:
    family: 'Space Grotesk'
    size: 48px
    weight: 300
    line-height: 1.2
  heading-md:
    family: 'Space Grotesk'
    size: 36px
    weight: 300
    line-height: 1.2
  body:
    family: 'Open Sans'
    size: 14px
    weight: 300
    line-height: 1.5
  body-strong:
    family: 'Open Sans'
    size: 14px
    weight: 500
    line-height: 1.5
  caption:
    family: 'Open Sans'
    size: 12px
    weight: 300
    line-height: 1.5
  caption-sm:
    family: 'Open Sans'
    size: 10px
    weight: 300
    line-height: 1.5
spacing:
  base: 4px
  scale: [0, 4, 8, 12, 16, 20, 24, 32, 48]
radius:
  sm: 8px
  md: 10px
  lg: 20px
  xl: 40px
  pill: 50px
  full: 999px
elevation:
  card: 'rgba(0, 0, 0, 0.04) 0px 1px 3px 0px'
  overlay: 'rgba(120, 120, 120, 0.1) 0px 1px 0px 0px inset, rgba(42, 42, 42, 0.09) 0px 0px 30px 0px, rgba(79, 57, 246, 0.03) 0px 0px 40px 20px, rgba(255, 255, 255, 0.3) 0px 0px 0px 1px inset'
  focus-primary: 'rgba(79, 57, 246, 0.4) 0px 0px 24px 0px'
  focus-secondary: 'rgba(79, 57, 246, 0.4) 0px 0px 8px 0px'
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.text-inverse}'
    radius: '{radius.sm}'
    padding: '12px 24px'
  button-secondary:
    bg: 'transparent'
    text: '{colors.text-secondary}'
    border: '1px solid {colors.text-secondary}'
    radius: '{radius.sm}'
    padding: '16px 16px'
  input:
    bg: '{colors.background}'
    text: '{colors.text-primary}'
    border: '1px solid {colors.border-subtle}'
    radius: '{radius.sm}'
    padding: '12px 16px'
motion:
  duration-fast: '0.15s'
  duration-base: '0.3s'
  duration-slow: '0.6s'
  easing-standard: 'cubic-bezier(0.4, 0, 0.2, 1)'
  easing-ease-in-out: 'ease-in-out'
layout:
  max-width: 1200px
  columns: 12
  gutter: 24px
  section-padding: 64px
---

# Design System Inspired by AthenaHQ

## 1. Visual Theme & Atmosphere

AthenaHQ presents a sophisticated and AI-centric aesthetic, characterized by its primary brand blue, `#4f39f6`, which highlights calls to action and key interactive elements. The visual experience is anchored by a clean `#ffffff` background, often subtly textured with a light grey pattern and overlaid with soft, blurred gradient blobs in purple (`#4f39f6`), teal (`#0096a3`), and gold (`#d4af37`). Typography leverages `Space Grotesk` for impactful headlines in light weights like `300`, paired with `Open Sans` at `14px` for highly readable body text. The site incorporates subtle motion through CSS keyframe animations and canvas elements, adding a dynamic yet understated feel to the background.

The overall atmosphere is professional and forward-thinking, emphasizing clarity and innovation. Rounded corners, typically `8px` for interactive components and `20px` for pill-shaped elements, soften the interface. Ample whitespace, frequently seen with `32px` and `48px` vertical spacing, ensures content breathability and a focused user experience. The design system effectively balances a high-tech feel with user-friendliness, guiding attention with strategic color accents and a well-defined typographic hierarchy.

**Key Characteristics**
*   Primary brand blue `#4f39f6` for CTAs and highlights.
*   Soft, blurred background gradients in purple, teal, and gold.
*   `Space Grotesk` `300` for display typography.
*   Subtle background animations using canvas and CSS keyframes.
*   Consistent `8px` and `20px` border radii for components.
*   Generous `32px` and `48px` vertical spacing.
*   Minimalist line iconography for feature representation.

## 2. Color Palette & Roles

-   **Primary**
    -   `primary: #4f39f6` — The core brand blue, used for primary calls to action, active states, and key interactive elements.
    -   `primary-hover: #072996` — A darker shade of blue, used for hover states on primary interactive elements, providing a clear visual feedback.
-   **Accent Colors**
    -   `accent-teal: #0096a3` — Used for subtle background gradients and occasional highlights.
    -   `accent-gold: #d4af37` — Employed in background gradients to add visual interest and depth.
    -   `accent-dark-blue: #072996` — A deep blue, seen in background elements and as a darker interactive state.
-   **Interactive**
    -   `link: #4f39f6` — Standard color for inline text links, drawing attention to clickable content.
    -   `link-hover: #072996` — Darker blue for text link hover states, indicating interactivity.
-   **Neutral Scale**
    -   `background: #ffffff` — The dominant background color for the entire page, providing a clean canvas.
    -   `surface: #fbfbfb` — A very light grey used for card backgrounds and secondary content areas, offering subtle distinction from the main background.
    -   `text-primary: #080808` — The main color for body text and primary headings, ensuring excellent readability.
    -   `text-secondary: #464646` — Used for secondary text, subheadings, and less prominent information.
    -   `text-muted: #5f5b56` — A soft grey for captions, meta-information, and disabled text, providing a subtle presence.
    -   `text-inverse: #f8f8f8` — Used for text that appears on dark or primary-colored backgrounds, ensuring contrast.
    -   `border: #464646` — Used for button borders and other structural outlines.
    -   `border-subtle: #ebebeb` — A light grey used for subtle borders, such as input fields and dividers.
    -   `dark-surface: #1a1a1a` — A dark grey, inferred from the extracted `all` colors, potentially for dark mode elements or specific sections.

## 3. Typography Rules

-   **Font Family**: 'Space Grotesk', 'Open Sans', system-ui, 'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, Courier, monospace
-   **Hierarchy**:
    -   **Display**: `Space Grotesk` `72px` `300` · line-height `1.2` · tracking `none` · Used for the main hero headline.
    -   **H1**: `Space Grotesk` `65px` `300` · line-height `1.2` · tracking `none` · Primary section titles.
    -   **H2**: `Space Grotesk` `48px` `300` · line-height `1.2` · tracking `none` · Major sub-section titles.
    -   **H3**: `Space Grotesk` `36px` `300` · line-height `1.2` · tracking `none` · Feature headings and card titles.
    -   **Body**: `Open Sans` `14px` `300` · line-height `1.5` · tracking `none` · Standard paragraph text and general content.
    -   **Body Strong**: `Open Sans` `14px` `500` · line-height `1.5` · tracking `none` · Button text and emphasized content within paragraphs.
    -   **Caption**: `Open Sans` `12px` `300` · line-height `1.5` · tracking `none` · Secondary descriptive text, labels, and metadata.
    -   **Caption Small**: `Open Sans` `10px` `300` · line-height `1.5` · tracking `none` · Very small labels or legal text.
    -   **Code/Mono**: `'SFMono-Regular', Consolas, 'Liberation Mono', Menlo, Courier, monospace` `14px` `400` · line-height `1.5` · tracking `none` · For displaying code snippets or technical terms.
-   **Principles**
    -   **Lightweight Impact**: Headlines primarily use `Space Grotesk` at `font-weight: 300` to convey a modern, sophisticated, and impactful presence without being overly bold.
    -   **Readability for Body**: `Open Sans` with `font-weight: 300` and `line-height: 1.5` ensures optimal readability for all long-form content.
    -   **Clear Hierarchy**: A distinct size and weight progression from Display to Caption Small is maintained, guiding the user's eye through the content.
    -   **Functional Emphasis**: `font-weight: 500` in `Open Sans` is reserved for interactive elements like buttons and for subtle emphasis within body text.

## 4. Component Stylings

### Buttons

AthenaHQ buttons are designed for clear interaction, featuring distinct primary, secondary, and ghost variants. Each button incorporates a subtle `transform` on hover for a tactile feel and smooth transitions for state changes.

#### Primary Button

A prominent call to action button with a solid brand blue background and inverse text.

```css
.button-primary {
  background-color: var(--color-primary, #4f39f6);
  color: var(--color-text-inverse, #f8f8f8);
  font-family: var(--typography-body-strong-family, 'Open Sans');
  font-size: var(--typography-body-strong-size, 14px);
  font-weight: var(--typography-body-strong-weight, 500);
  padding: 12px 24px;
  border: none;
  border-radius: var(--radius-sm, 8px);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-in-out, ease-in-out),
              transform var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-in-out, ease-in-out),
              box-shadow var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-in-out, ease-in-out);
}

.button-primary:hover {
  background-color: var(--color-primary-hover, #072996); /* inferred from screenshot */
  transform: translateY(-1px);
}

.button-primary:active {
  transform: translateY(0px);
  box-shadow: rgba(79, 57, 246, 0.3) 0px 2px 8px; /* extracted from pseudoStates */
}

.button-primary:disabled {
  opacity: 0.5; /* extracted from pseudoStates */
  cursor: not-allowed;
}
```

#### Secondary Button

A more subdued button, often used for secondary actions, with a border matching its text color.

```css
.button-secondary {
  background-color: transparent;
  color: var(--color-text-secondary, #464646);
  font-family: var(--typography-body-strong-family, 'Open Sans');
  font-size: var(--typography-body-strong-size, 14px);
  font-weight: var(--typography-body-strong-weight, 500);
  padding: 16px 16px;
  border: 1px solid var(--color-border, #464646);
  border-radius: var(--radius-sm, 8px); /* inferred from screenshot, 0px in tokens for "Resources" but 8px is common */
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-in-out, ease-in-out),
              color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-in-out, ease-in-out),
              border-color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-in-out, ease-in-out);
}

.button-secondary:hover {
  background-color: rgba(0, 0, 0, 0.05); /* inferred from screenshot */
  color: var(--color-text-primary, #080808); /* inferred from screenshot */
  border-color: var(--color-text-primary, #080808); /* inferred from screenshot */
}

.button-secondary:active {
  transform: translateY(0px); /* inferred from screenshot */
  box-shadow: none; /* inferred from screenshot */
}

.button-secondary:disabled {
  opacity: 0.5; /* extracted from pseudoStates */
  cursor: not-allowed;
}
```

#### Ghost Button

A transparent button with a colored border and text, often used for filtering or category selection. These buttons have a larger padding and `20px` radius, giving them a pill-like shape.

```css
.button-ghost {
  background-color: transparent;
  color: var(--color-primary, #4f39f6);
  font-family: var(--typography-caption-family, 'Open Sans');
  font-size: var(--typography-caption-size, 12px);
  font-weight: var(--typography-body-strong-weight, 700);
  padding: 32px 24px;
  border: 1px solid var(--color-primary, #4f39f6);
  border-radius: var(--radius-lg, 20px);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-in-out, ease-in-out),
              color var(--motion-duration-fast, 0.15s) var(--motion-easing-ease-in-out, ease-in-out);
}

.button-ghost:hover {
  background-color: rgba(79, 57, 246, 0.05); /* inferred from screenshot */
  color: var(--color-primary, #4f39f6);
}

.button-ghost:active {
  transform: translateY(0px); /* inferred from screenshot */
  box-shadow: none; /* inferred from screenshot */
}

.button-ghost:disabled {
  opacity: 0.5; /* extracted from pseudoStates */
  cursor: not-allowed;
  border-color: var(--color-text-muted, #5f5b56); /* inferred from screenshot */
  color: var(--color-text-muted, #5f5b56); /* inferred from screenshot */
}
```

### Cards & Containers

Cards are used to group related content, featuring a subtle background and shadow for depth.

#### Standard Card

A basic card for content grouping, with a light background and a soft shadow. On hover, the background subtly changes.

```css
.card-standard {
  background-color: var(--color-surface, #fbfbfb);
  border-radius: var(--radius-sm, 8px);
  box-shadow: var(--elevation-card, rgba(0, 0, 0, 0.04) 0px 1px 3px 0px);
  padding: var(--spacing-48, 48px); /* inferred from screenshot */
  transition: background-color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.card-standard:hover {
  background-color: rgb(250, 251, 252); /* extracted from pseudoStates */
}
```

#### Pricing Card

A card specifically for pricing plans, featuring a clean white background and a subtle shadow.

```css
.card-pricing {
  background-color: var(--color-background, #ffffff);
  border-radius: var(--radius-sm, 8px);
  box-shadow: var(--elevation-card, rgba(0, 0, 0, 0.04) 0px 1px 3px 0px);
  padding: var(--spacing-32, 32px); /* inferred from screenshot */
  border: none;
  transition: box-shadow var(--motion-duration-base, 0.3s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.card-pricing:hover {
  box-shadow: rgba(0, 0, 0, 0.08) 0px 4px 12px; /* inferred from screenshot */
}
```

### Inputs & Forms

Form elements are clean and functional, with clear focus states.

#### Text Input

A standard text input field, with a light border and a clear focus ring.

```css
.input-text {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #080808);
  font-family: var(--typography-body-family, 'Open Sans');
  font-size: var(--typography-body-size, 14px);
  font-weight: var(--typography-body-weight, 300);
  padding: 12px 16px;
  border: 1px solid var(--color-border-subtle, #ebebeb);
  border-radius: var(--radius-sm, 8px);
  transition: border-color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)),
              box-shadow var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.input-text:focus {
  outline: 2px solid var(--color-primary, #4f39f6); /* inferred from screenshot */
  outline-offset: 2px; /* extracted from pseudoStates */
  border-color: var(--color-primary, #4f39f6); /* inferred from screenshot */
  box-shadow: var(--elevation-focus-secondary, rgba(79, 57, 246, 0.4) 0px 0px 8px 0px); /* inferred from screenshot */
}

.input-text:disabled {
  opacity: 0.5; /* extracted from pseudoStates */
  cursor: not-allowed;
  background-color: var(--color-surface, #fbfbfb); /* inferred from screenshot */
}
```

#### Form Label

Text label for form fields, providing clear context.

```css
.form-label {
  color: var(--color-text-primary, #080808);
  font-family: var(--typography-body-strong-family, 'Open Sans');
  font-size: var(--typography-body-size, 14px);
  font-weight: var(--typography-body-strong-weight, 500); /* inferred from screenshot */
  margin-bottom: var(--spacing-8, 8px); /* inferred from screenshot */
  display: block;
}
```

### Navigation

Navigation elements are clean and provide clear feedback on hover and active states.

#### Top Navigation Bar

The main navigation bar at the top of the page, with a clean background and subtle border.

```css
.nav-bar {
  background-color: var(--color-background, #ffffff);
  padding: 16px 48px; /* inferred from screenshot */
  border-bottom: 1px solid var(--color-border-subtle, #ebebeb); /* inferred from screenshot */
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: sticky;
  top: 0;
  width: 100%;
  z-index: 1; /* extracted from zIndexValues */
}
```

#### Navigation Link

Individual links within the navigation, changing color on hover to indicate interactivity.

```css
.nav-link {
  color: var(--color-text-secondary, #464646);
  font-family: var(--typography-body-strong-family, 'Open Sans');
  font-size: var(--typography-body-size, 14px);
  font-weight: var(--typography-body-strong-weight, 500);
  text-decoration: none;
  padding: 8px 0; /* inferred from screenshot */
  transition: color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.nav-link:hover {
  color: var(--color-primary, #4f39f6); /* extracted from pseudoStates */
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--color-primary, #4f39f6);
  border-bottom: 2px solid var(--color-primary, #4f39f6); /* inferred from screenshot */
}
```

#### Dropdown Menu

A menu that appears on hover, typically for navigation categories, with a subtle shadow.

```css
.dropdown-menu {
  background-color: var(--color-background, #ffffff);
  border-radius: var(--radius-sm, 8px);
  box-shadow: rgba(0, 0, 0, 0.1) 0px 4px 12px; /* inferred from screenshot */
  padding: var(--spacing-16, 16px);
  position: absolute;
  z-index: 10; /* extracted from zIndexValues */
  opacity: 0;
  visibility: hidden;
  transform: translateY(10px);
  transition: opacity var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)),
              transform var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.dropdown-menu.visible {
  opacity: 1;
  visibility: visible;
  transform: translateY(0);
}
```

### Links

Links are clearly identifiable and provide visual feedback on interaction.

#### Standard Link

A default text link, typically underlined and in the brand's primary color.

```css
.link-standard {
  color: var(--color-link, #4f39f6);
  text-decoration: underline;
  transition: color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)),
              text-decoration-color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.link-standard:hover {
  color: var(--color-link-hover, #072996); /* inferred from screenshot */
  text-decoration-color: transparent; /* inferred from screenshot */
}

.link-standard:visited {
  color: var(--color-link-hover, #072996); /* inferred from screenshot */
}
```

#### Secondary Link

A less prominent link, often used for supplementary information, without an initial underline.

```css
.link-secondary {
  color: var(--color-text-secondary, #464646);
  text-decoration: none;
  transition: color var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)),
              text-decoration var(--motion-duration-fast, 0.15s) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.link-secondary:hover {
  color: var(--color-text-primary, #080808); /* inferred from screenshot */
  text-decoration: underline; /* inferred from screenshot */
}

.link-secondary:visited {
  color: var(--color-text-secondary, #464646); /* inferred from screenshot */
}
```

### Badges

(none observed in source)

## 5. Layout Principles

-   **Spacing System**: AthenaHQ utilizes a `4px` base unit for its spacing system, creating a consistent rhythm across the interface. The derived scale ensures harmonious visual relationships between elements.
    -   Base: `4px`
    -   Scale: `[0, 4, 8, 12, 16, 20, 24, 32, 48]`
    -   **Usage Context**:
        -   `0px`: No spacing, for tight alignments.
        -   `4px`: Smallest increment, for icon-text separation.
        -   `8px`: Default for inline elements, button internal padding.
        -   `12px`: Input vertical padding, small gaps.
        -   `16px`: Component internal padding, list item spacing.
        -   `20px`: Medium gaps, between related content blocks.
        -   `24px`: Section sub-element spacing, card internal padding.
        -   `32px`: Standard vertical spacing between major content blocks.
        -   `48px`: Large vertical spacing for section breaks, hero element padding.

-   **Grid & Container** *(Suggested — not measured)*: _Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
    -   **Max Width**: `1200px` — Content is constrained to a comfortable reading width, centered on larger screens.
    -   **Columns**: `12` — A flexible 12-column grid system allows for versatile content arrangements.
    -   **Gutter**: `24px` — Consistent spacing between grid columns.
    -   **Section Padding**: `64px` (from `--gap-mid` CSS variable) — Generous vertical padding for main sections, creating visual breathing room.

-   **Whitespace Philosophy**: AthenaHQ embraces a philosophy of generous whitespace to enhance clarity and focus. Ample negative space around key content and interactive elements prevents visual clutter, allowing the user to easily digest information and identify calls to action. This approach contributes to the professional and clean aesthetic, reinforcing the brand's commitment to precision and ease of use.

-   **Border Radius Scale**:
    -   `sm: 8px` — Standard for buttons, input fields, and smaller interactive elements.
    -   `md: 10px` — Used for cards and larger containers, providing a soft, friendly edge.
    -   `lg: 20px` — Applied to pill-shaped elements like category filters and specific badges.
    -   `xl: 40px` — For larger, more distinct pill-like shapes or unique elements.
    -   `pill: 50px` — Creates fully rounded ends for very wide, short elements.
    -   `full: 999px` — For perfectly circular elements, such as avatars or small icons.

## 6. Depth & Elevation

-   **Flat (z-0)**: `none` — Default stacking context for most page elements, such as background content and static text.
-   **Raised (z-1)**: `rgba(0, 0, 0, 0.04) 0px 1px 3px 0px` — Applied to standard cards and the header content, providing a subtle lift from the background.
-   **Announcement (z-2)**: `none` — Used for the announcement banner, placing it above general content but below interactive overlays.
-   **Header (z-4)**: `none` — The sticky header element, ensuring it remains visible over scrolling content.
-   **Dropdown (z-10)**: `rgba(0, 0, 0, 0.1) 0px 4px 12px` (inferred) — Used for dropdown menus, ensuring they appear above most page content.
-   **Overlay (z-9999)**: `rgba(120, 120, 120, 0.1) 0px 1px 0px 0px inset, rgba(42, 42, 42, 0.09) 0px 0px 30px 0px, rgba(79, 57, 246, 0.03) 0px 0px 40px 20px, rgba(255, 255, 255, 0.3) 0px 0px 0px 1px inset` — Reserved for modals, toasts, and full-screen overlays, guaranteeing they are the topmost elements.

**Shadow Philosophy**: AthenaHQ uses shadows sparingly and subtly to create a sense of hierarchy and interaction. Light, diffused shadows (`rgba(0, 0, 0, 0.04) 0px 1px 3px 0px`) are applied to cards to denote clickable or grouped content. More pronounced, colored shadows (`rgba(79, 57, 246, 0.4) 0px 0px 24px 0px`) are reserved for active or focused interactive elements, drawing immediate attention. Overlays and modals utilize a multi-layered shadow for a distinct, elevated appearance.

## 7. Do's and Don'ts

### Do's

*   Use `Space Grotesk` `300` for all headlines larger than `36px` to maintain a modern, lightweight aesthetic.
*   Apply `border-radius: 8px` to all interactive elements like buttons and inputs for a consistent, soft appearance.
*   Ensure primary text `#080808` is always used on `#ffffff` backgrounds, achieving an AAA contrast ratio of `20.03`.
*   Maintain `12px 24px` padding for the Primary Button using `{colors.primary}` for optimal clickability and visual balance.
*   Apply `rgba(0,0,0,0.04) 0px 1px 3px 0px` for standard card elevation to provide subtle depth without distraction.
*   Pair `Open Sans` `14px` `300` for body text on `#ffffff` backgrounds to ensure high readability.
*   Utilize `48px` vertical spacing to clearly separate major content sections across the page.
*   Make sure text links use `{colors.link}` (`#4f39f6`) and darken to `{colors.link-hover}` (`#072996`) on hover for clear feedback.
*   Apply `outline-offset: 2px` for `:focus-visible` states on interactive elements to provide clear keyboard navigation cues.
*   Use `transform: translateY(-1px)` on button hovers to introduce a subtle, engaging micro-interaction.

### Don'ts

*   Avoid using `{colors.text-inverse}` (`#f8f8f8`) text on `{colors.surface}` (`#fbfbfb`) backgrounds; their ratio of `1.03` fails AA.
*   Do not use `Space Grotesk` for body text; reserve it exclusively for headings and display purposes.
*   Do not introduce custom spacing values outside of the `[4, 8, 12, 16, 20, 24, 32, 48]px` scale.
*   Never use `font-weight: 700` for body text; `font-weight: 500` is the maximum for emphasis.
*   Do not apply shadows to basic text links; reserve them for cards or interactive components that require elevation.
*   Avoid using `{colors.text-secondary}` (`#464646`) on `{colors.surface}` (`#fbfbfb`) for critical information; while `9.09` passes AAA, it's less impactful than `#080808`.
*   Do not use `border-radius: 0px` for primary interactive elements; prefer `8px` or `20px` for a softer, modern feel.
*   Do not use `opacity: 0.8` for button disabled states; consistently use `opacity: 0.5` as per extracted pseudo-states.

## 8. Responsive Behavior *(Suggested — not measured)*

_Note: breakpoints below are industry-standard recommendations, not measurements from the source. Adjust to the brand's actual media queries when implementing._

-   **Suggested Breakpoints**:
    -   **Mobile Small** (~480px): Typography scales down, single column layouts become dominant.
    -   **Mobile Large** (~600px): Navigation collapses to a hamburger menu, cards reflow vertically.
    -   **Tablet** (~768px): Content adapts to two-column layouts, larger touch targets are ensured.
    -   **Desktop** (~1024px): Standard desktop layout is presented, full navigation visible.
    -   **Desktop Large** (~1440px): Wider containers are utilized, increasing section padding.
-   **Touch Targets**:
    -   Ensure a minimum touch target size of `44px` for all interactive elements.
    -   Maintain at least `8px` of clear space between touch targets to prevent accidental taps.
-   **Collapsing Strategy**:
    -   **Navigation**: Top navigation links collapse into a hamburger menu icon at `767px` max-width.
    -   **Cards**: Multiple column card layouts stack vertically on screens smaller than `768px`.
    -   **Typography**: Display and heading font sizes scale down by `20-30%` on mobile devices.
    -   **Padding**: Horizontal section padding reduces from `64px` to `24px` on mobile.
    -   **Forms**: Multi-column form layouts reflow to a single column on mobile screens.
    -   **Spacing**: Vertical spacing between major blocks may reduce from `48px` to `32px` on smaller viewports.

## 9. Agent Prompt Guide

-   **Quick Color Reference**
    -   `primary`: `#4f39f6`
    -   `primary-hover`: `#072996`
    -   `background`: `#ffffff`
    -   `text-primary`: `#080808`
    -   `text-secondary`: `#464646`
    -   `text-muted`: `#5f5b56`
    -   `text-inverse`: `#f8f8f8`
    -   `surface`: `#fbfbfb`
    -   `border`: `#464646`
    -   `border-subtle`: `#ebebeb`
    -   `accent-teal`: `#0096a3`
    -   `accent-gold`: `#d4af37`
    -   `accent-dark-blue`: `#072996`
    -   `dark-surface`: `#1a1a1a`
    -   `link`: `#4f39f6`
    -   `link-hover`: `#072996`

-   **Iteration Guide**
    1.  Always use `{colors.primary}` (`#4f39f6`) for primary calls to action, with `{colors.text-inverse}` (`#f8f8f8`) text.
    2.  Ensure all headlines use `Space Grotesk` `300` and body text uses `Open Sans` `300` or `500`.
    3.  Apply spacing values from the `[0, 4, 8, 12, 16, 20, 24, 32, 48]px` scale consistently.
    4.  Utilize `border-radius: 8px` for buttons and inputs, and `10px` for standard cards.
    5.  Default cards should have `background-color: {colors.surface}` (`#fbfbfb`) and `box-shadow: {elevation.card}`.
    6.  Primary buttons must have `padding: 12px 24px` and a `transform: translateY(-1px)` on hover.
    7.  Input fields require a `1px solid {colors.border-subtle}` (`#ebebeb`) border and `2px solid {colors.primary}` (`#4f39f6`) outline on `:focus`.
    8.  Navigation links (`.nav-link`) should transition `color` to `{colors.primary}` (`#4f39f6`) on hover.
    9.  Use `{elevation.card}` for standard elements and `{elevation.overlay}` for modals, leveraging `z-index: 9999`.
    10. Ensure text links (`.link-standard`) use `{colors.link}` (`#4f39f6`) and darken to `{colors.link-hover}` (`#072996`) on hover.
    11. Implement responsive layouts by collapsing navigation and stacking cards at `767px` max-width.
    12. Verify all primary text on white backgrounds passes AAA contrast (`#080808` on `#ffffff` is `20.03`).