---
name: Fireworks.ai
url: https://fireworks.ai
colors:
  primary: '#280016' # Deep plum, used for main CTAs and dark sections
  primary-hover: '#574950' # Darker plum for button hover (inferred from --color-button-default-bg-hover)
  background: '#f9f7f5' # Light neutral background
  background-tint: '#f4f0ec' # Slightly darker neutral background for cards/surfaces
  text-primary: '#000000' # Main body text on light backgrounds
  text-secondary: '#706666' # Muted text, captions, attribution
  text-inverse: '#f9f7f5' # Text on dark backgrounds
  text-inverse-muted: '#c9c2c2' # Muted text on dark backgrounds
  accent-green: '#36f237' # Bright green for highlights and status
  accent-orange: '#f98461' # Orange accent, e.g., announcement bar
  accent-pink: '#ffc0e7' # Light pink accent
  border: '#e2ddd8' # Light grey border (from --color-gray-2)
  button-disabled-bg: '#330b1e' # Dark background for disabled buttons (from pseudoStates)
  button-disabled-text: '#9f5f7f' # Muted text for disabled buttons (from pseudoStates)
  focus-ring: '#7a155c' # Brand bloom 600, used for focus rings (from --color-brand-bloom-100 and pseudoStates)
dark-mode:
  surface: '#1a000e' # Dark background for sections (from .platformDiagramHero_stage__GBr5_[data-mode="dark"] --h-bg)
  text: '#f9f7f5' # Text on dark surfaces
  text-muted: '#c9c2c2' # Muted text on dark surfaces
typography:
  display:
    family: 'monumentGrotesk'
    size: 48px
    weight: 700
    line-height: 1.2
  heading-1:
    family: 'monumentGrotesk'
    size: 40px
    weight: 700
    line-height: 1.2
  heading-2:
    family: 'monumentGrotesk'
    size: 28px
    weight: 700
    line-height: 1.2
  body-lg:
    family: 'monumentGrotesk'
    size: 18px
    weight: 400
    line-height: 1.5
  body:
    family: 'monumentGrotesk'
    size: 16px
    weight: 400
    line-height: 1.5
  caption:
    family: 'monumentGrotesk'
    size: 14px
    weight: 400
    line-height: 1.4 # inferred
  code:
    family: 'monumentGroteskMono'
    size: 14px
    weight: 400
    line-height: 1.4
spacing:
  base: 4px
  scale: [0, 4, 8, 12, 16, 20, 24, 32, 40, 48]
radius:
  sm: 2px
  md: 6px
  lg: 12px
  full: 96px
elevation:
  card: '0px -1px 10px 0px rgba(172, 171, 171, 0.3)' # From extracted shadows
  z-negative: -10
  z-base: 1
  z-interactive: 10
  z-dropdown: 50
  z-modal: 100
motion:
  duration-fast: '0.2s' # For button background/color/border transitions
  duration-base: '0.3s' # For opacity transitions
  duration-long: '8s' # For button-glow-shift animation
  easing-linear: 'linear'
  easing-ease-out: 'ease-out'
  easing-horizon: 'cubic-bezier(0.16, 1, 0.3, 1)' # From --ease-horizon
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.text-inverse}'
    border: '{colors.primary}'
    radius: '{radius.full}'
    padding: '16px 16px'
    font-size: '16px'
    font-weight: 400
  button-secondary:
    bg: 'transparent'
    text: '{colors.primary}'
    border: '{colors.primary}'
    radius: '{radius.sm}'
    padding: '8px 8px'
    font-size: '14px'
    font-weight: 500
  button-ghost:
    bg: 'transparent'
    text: '{colors.primary}'
    border: 'none'
    radius: '{radius.sm}'
    padding: '8px 10px'
    font-size: '14px'
    font-weight: 400
  card:
    bg: '{colors.background-tint}'
    radius: '{radius.md}'
    shadow: '{elevation.card}'
---

# Design System Inspired by Fireworks.ai

## 1. Visual Theme & Atmosphere

Fireworks.ai employs a sophisticated and modern aesthetic, blending deep plum (`#280016`) and vibrant accents like bright green (`#36f237`) and orange (`#f98461`) against a clean, light neutral background (`#f9f7f5`). The typography, primarily set in the `monumentGrotesk` family, features bold, tightly tracked display headings at 48px/700 weight, conveying a high-tech and authoritative presence. Layouts leverage generous whitespace with a base spacing of 4px, creating a sense of clarity and focus, particularly around key information and interactive elements like the pill-shaped primary button with a 96px border-radius.

The brand's visual identity is further defined by subtle gradients transitioning from deep plum to softer pinks and oranges, often seen in background sections and interactive elements. Geometric line art and 3D diagrammatic illustrations, combined with `canvas` and `cssAnimations` for visual storytelling, reinforce the AI and data-driven nature of the platform. The overall atmosphere is one of precision, innovation, and specialized intelligence, with a clear hierarchy established through bold typography and strategic use of accent colors.

**Key Characteristics**
*   **Primary Color**: Deep plum (`#280016`) for brand identity.
*   **Typography**: `monumentGrotesk` (48px/700 display) for impact.
*   **Layout**: Ample whitespace with 4px base spacing scale.
*   **Interaction**: Pill-shaped buttons (`96px` radius) with subtle hover effects.
*   **Accents**: Bright green (`#36f237`) and orange (`#f98461`) for highlights.
*   **Motion**: CSS keyframe animations and canvas-driven diagrams.
*   **Depth**: Subtle card shadows (`0px -1px 10px 0px rgba(172, 171, 171, 0.3)`).

## 2. Color Palette & Roles

Fireworks.ai utilizes a focused color palette to establish its brand identity and guide user interaction, emphasizing a balance between deep, rich tones and bright, functional accents.

-   **Primary**: `#280016` (Deep Plum) — The core brand color, used for primary call-to-action buttons, prominent navigation elements, and as a background for dark sections. It conveys sophistication and depth.
-   **Primary Hover**: `#574950` (Darker Plum) — A slightly desaturated and lighter shade of the primary color, applied to primary buttons and interactive elements on hover to provide visual feedback.
-   **Background**: `#f9f7f5` (Light Neutral) — The predominant background color for most page sections, offering a clean and airy canvas for content.
-   **Background Tint**: `#f4f0ec` (Off-White Surface) — A subtle off-white used for cards, containers, and secondary background elements to provide slight visual separation without harsh contrast.
-   **Text Primary**: `#000000` (Black) — The main color for body text, headings, and critical information on light backgrounds, ensuring maximum readability.
-   **Text Secondary**: `#706666` (Muted Grey) — Used for secondary text, captions, metadata, and less emphasized content, providing a softer contrast.
-   **Text Inverse**: `#f9f7f5` (Light Neutral) — Employed for text that appears on dark backgrounds, such as the primary plum, ensuring legibility.
-   **Text Inverse Muted**: `#c9c2c2` (Light Grey) — A muted text color for secondary information or less prominent elements when placed on dark backgrounds.
-   **Accent Green**: `#36f237` (Bright Green) — A vibrant accent color used for success indicators, "New" badges, or specific highlights that demand attention.
-   **Accent Orange**: `#f98461` (Orange) — Utilized for the announcement bar and other call-out elements, providing a warm and inviting highlight.
-   **Accent Pink**: `#ffc0e7` (Light Pink) — A soft, supporting accent color that appears in subtle gradients and interactive states, adding a touch of vibrancy.
-   **Border**: `#e2ddd8` (Light Grey) — Used for subtle borders on inputs, cards, and dividers to define structure without being intrusive.
-   **Button Disabled Background**: `#330b1e` (Dark Brown-Purple) — The background color for disabled interactive elements, indicating an unavailable state.
-   **Button Disabled Text**: `#9f5f7f` (Muted Purple) — The text color for disabled interactive elements, paired with the disabled background.
-   **Focus Ring**: `#7a155c` (Brand Bloom 600) — A distinct color for focus outlines, ensuring accessibility and clear interactive states.

## 3. Typography Rules

-   **Font Family**:
    -   Primary UI and Display: `'monumentGrotesk', sans-serif`
    -   Monospace/Code: `'monumentGroteskMono', monospace`
    -   Serif (limited use): `'sharpSerifText', serif`

-   **Hierarchy**:
    -   **Display**: `monumentGrotesk` `48px` `700` · line-height `1.2` · tracking `-0.03em` · Used for main hero headlines, commanding immediate attention.
    -   **Heading 1**: `monumentGrotesk` `40px` `700` · line-height `1.2` · tracking `-0.03em` · Key section titles, establishing primary content hierarchy.
    -   **Heading 2**: `monumentGrotesk` `28px` `700` · line-height `1.2` · tracking `-0.03em` · Sub-sections and feature titles, providing clear content breaks.
    -   **Body Large**: `monumentGrotesk` `18px` `400` · line-height `1.5` · tracking `normal` · Enhanced readability for important paragraphs and intros.
    -   **Body**: `monumentGrotesk` `16px` `400` · line-height `1.5` · tracking `normal` · Standard paragraph text, ensuring comfortable reading.
    -   **Caption**: `monumentGrotesk` `14px` `400` · line-height `1.4` · tracking `normal` · Small print, metadata, and secondary annotations.
    -   **Code/Mono**: `monumentGroteskMono` `14px` `400` · line-height `1.4` · tracking `normal` · For code snippets, technical terms, and structured data.

-   **Principles**:
    -   **Impactful Headlines**: Utilize the `monumentGrotesk` family with bold weights and tight letter spacing (e.g., `-0.03em` for 32px and 40px sizes) to create strong, modern headlines.
    -   **Clear Readability**: Maintain a `1.5` line-height for body text at 16px and 18px to ensure comfortable reading on all backgrounds.
    -   **Functional Monospace**: Reserve `monumentGroteskMono` for technical details, code examples, and specific data points to clearly differentiate them from standard prose.
    -   **Consistent Weighting**: Primarily use `400` (Regular) for body text and `700` (Bold) for all headings to establish a clear visual hierarchy.

## 4. Component Stylings

### Buttons

Buttons feature a distinct pill-shaped primary style and more traditional secondary and ghost variants, all with clear hover, active, and disabled states.

#### Primary Button

The primary call-to-action button is a pill-shaped element with a solid deep plum background, white text, and a subtle glow on hover.

```css
.button-primary {
  background-color: var(--colors-primary, #280016);
  color: var(--colors-text-inverse, #f9f7f5);
  border: 1px solid var(--colors-primary, #280016);
  border-radius: var(--radius-full, 96px);
  padding: 16px 16px; /* From extracted buttons */
  font-family: var(--typography-body-family, 'monumentGrotesk');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 0.2s) var(--motion-easing-linear, linear),
              color var(--motion-duration-fast, 0.2s) var(--motion-easing-linear, linear),
              border-color var(--motion-duration-fast, 0.2s) var(--motion-easing-linear, linear),
              box-shadow var(--motion-duration-fast, 0.2s) var(--motion-easing-linear, linear);
}

.button-primary:hover {
  background-color: var(--colors-primary-hover, #574950); /* inferred from --color-button-default-bg-hover */
  border-color: var(--colors-primary-hover, #574950); /* inferred */
}

.button-primary:active {
  background-color: var(--colors-primary, #280016); /* inferred to return to base */
  border-color: var(--colors-primary, #280016); /* inferred */
  transform: translateY(1px); /* inferred from screenshot */
}

.button-primary:disabled {
  background-color: var(--colors-button-disabled-bg, #330b1e);
  color: var(--colors-button-disabled-text, #9f5f7f);
  border-color: var(--colors-button-disabled-bg, #330b1e);
  box-shadow: none;
  cursor: not-allowed;
}
```

#### Secondary Button

Secondary buttons feature an outline style with deep plum text and border, used for less prominent actions.

```css
.button-secondary {
  background-color: transparent;
  color: var(--colors-primary, #280016);
  border: 1px solid var(--colors-primary, #280016);
  border-radius: var(--radius-sm, 2px);
  padding: 8px 8px; /* From extracted buttons */
  font-family: var(--typography-body-family, 'monumentGrotesk');
  font-size: var(--typography-caption-size, 14px);
  font-weight: 500; /* From extracted buttons */
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 0.2s) var(--motion-easing-linear, linear),
              color var(--motion-duration-fast, 0.2s) var(--motion-easing-linear, linear),
              border-color var(--motion-duration-fast, 0.2s) var(--motion-easing-linear, linear);
}

.button-secondary:hover {
  background-color: var(--colors-primary, #280016); /* inferred */
  color: var(--colors-text-inverse, #f9f7f5); /* inferred */
}

.button-secondary:active {
  background-color: var(--colors-primary-hover, #574950); /* inferred */
  color: var(--colors-text-inverse, #f9f7f5); /* inferred */
  transform: translateY(1px); /* inferred from screenshot */
}

.button-secondary:disabled {
  background-color: transparent;
  color: var(--colors-button-disabled-text, #9f5f7f);
  border-color: var(--colors-button-disabled-text, #9f5f7f); /* inferred */
  cursor: not-allowed;
}
```

#### Ghost Button

Ghost buttons are text-only, used for tertiary actions or navigation within components, with a subtle hover effect.

```css
.button-ghost {
  background-color: transparent;
  color: var(--colors-primary, #280016);
  border: none;
  border-radius: var(--radius-sm, 2px);
  padding: 8px 10px; /* From extracted buttons */
  font-family: var(--typography-body-family, 'monumentGrotesk');
  font-size: var(--typography-caption-size, 14px);
  font-weight: var(--typography-body-weight, 400); /* From extracted buttons */
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 0.2s) var(--motion-easing-linear, linear),
              color var(--motion-duration-fast, 0.2s) var(--motion-easing-linear, linear);
}

.button-ghost:hover {
  background-color: var(--colors-background-tint, #f4f0ec); /* inferred */
  color: var(--colors-primary, #280016); /* inferred */
}

.button-ghost:active {
  background-color: var(--colors-background, #f9f7f5); /* inferred */
  color: var(--colors-primary, #280016); /* inferred */
  transform: translateY(1px); /* inferred from screenshot */
}

.button-ghost:disabled {
  background-color: transparent;
  color: var(--colors-button-disabled-text, #9f5f7f);
  cursor: not-allowed;
}
```

### Cards & Containers

Cards are subtle containers with a light background and a soft shadow, providing visual grouping for content.

#### Standard Card

Standard cards feature a `background-tint` surface and a soft shadow, lifting them slightly from the page. On hover, the shadow subtly darkens.

```css
.card {
  background-color: var(--colors-background-tint, #f4f0ec);
  border-radius: var(--radius-md, 6px);
  box-shadow: var(--elevation-card, 0px -1px 10px 0px rgba(172, 171, 171, 0.3));
  padding: var(--spacing-40, 40px); /* inferred from screenshot */
  transition: box-shadow var(--motion-duration-fast, 0.2s) var(--motion-easing-linear, linear);
}

.card:hover {
  box-shadow: 0px -1px 15px 0px rgba(172, 171, 171, 0.4); /* inferred from screenshot */
}
```

### Inputs & Forms

Form elements are clean and minimal, focusing on functionality with clear focus states.

#### Text Input

Text inputs have a light background, subtle border, and a distinct focus ring for accessibility.

```css
.input-text {
  background-color: var(--colors-background, #f9f7f5);
  color: var(--colors-text-primary, #000000);
  border: 1px solid var(--colors-border, #e2ddd8);
  border-radius: var(--radius-sm, 2px);
  padding: var(--spacing-12, 12px) var(--spacing-16, 16px); /* inferred from screenshot */
  font-family: var(--typography-body-family, 'monumentGrotesk');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  transition: border-color var(--motion-duration-fast, 0.2s) var(--motion-easing-linear, linear),
              box-shadow var(--motion-duration-fast, 0.2s) var(--motion-easing-linear, linear);
}

.input-text:focus {
  outline: none;
  border-color: var(--colors-primary, #280016); /* inferred */
  box-shadow: 0 0 0 4px var(--colors-focus-ring, #7a155c);
}

.input-text:disabled {
  background-color: var(--colors-background-tint, #f4f0ec);
  color: var(--colors-text-secondary, #706666);
  border-color: var(--colors-border, #e2ddd8);
  cursor: not-allowed;
}
```

#### Form Label

Form labels are simple, black text above their associated input fields.

```css
.form-label {
  display: block;
  color: var(--colors-text-primary, #000000);
  font-family: var(--typography-body-family, 'monumentGrotesk');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  margin-bottom: var(--spacing-8, 8px); /* inferred from screenshot */
}
```

#### Checkbox/Radio

Checkbox and radio buttons are not explicitly visible in the provided screenshots or tokens, but their styling would typically align with the brand's minimal aesthetic.

```css
/* No specific checkbox/radio observed in source. */
```

### Navigation

The navigation system is clean and functional, with clear active states and hover effects.

#### Top Navigation Bar

The header navigation bar is a fixed element with a light background, containing the logo, primary links, and action buttons.

```css
.nav-bar {
  background-color: var(--colors-background, #f9f7f5);
  color: var(--colors-text-primary, #000000);
  padding: var(--spacing-20, 20px) var(--spacing-40, 40px); /* inferred from screenshot */
  border-bottom: 1px solid var(--colors-border, #e2ddd8); /* inferred from screenshot */
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: sticky;
  top: 0;
  z-index: var(--elevation-z-modal, 100);
}
```

#### Navigation Link

Individual navigation links are simple text, turning a darker shade on hover. The active state is indicated by a subtle gradient underline (from `pseudoStates.hover` `var(--gradient-nav-model-stroke)`).

```css
.nav-link {
  color: var(--colors-text-primary, #000000);
  font-family: var(--typography-caption-family, 'monumentGrotesk');
  font-size: var(--typography-caption-size, 14px);
  font-weight: var(--typography-caption-weight, 400);
  text-decoration: none;
  padding: var(--spacing-8, 8px) var(--spacing-12, 12px); /* inferred from screenshot */
  position: relative;
  transition: color var(--motion-duration-fast, 0.2s) var(--motion-easing-linear, linear);
}

.nav-link:hover {
  color: var(--colors-primary, #280016); /* inferred from screenshot */
}

/* Specific nav-model-link uses a gradient underline on hover/focus/active */
.nav-model-link:is(:hover, :focus-visible, :active)::before {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  height: 2px; /* inferred */
  background-image: var(--gradient-nav-model-stroke); /* from pseudoStates */
  background-color: rgba(0, 0, 0, 0); /* from pseudoStates */
  transition: background-image var(--motion-duration-fast, 0.2s) var(--motion-easing-linear, linear); /* inferred */
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--colors-primary, #280016); /* inferred */
  font-weight: 500; /* inferred */
  /* For nav-model-link, the gradient underline would be persistent */
}
```

#### Dropdown Menu

Dropdown menus are not explicitly shown or detailed in the extracted tokens, but would typically follow the card styling.

```css
/* No specific dropdown menu observed in source. */
```

### Links

Links are clearly identifiable with distinct hover and visited states.

#### Standard Link

Standard inline links are black text, turning deep plum on hover.

```css
.link-standard {
  color: var(--colors-text-primary, #000000);
  text-decoration: underline;
  text-decoration-color: var(--colors-text-primary, #000000); /* inferred */
  transition: color var(--motion-duration-fast, 0.2s) var(--motion-easing-linear, linear),
              text-decoration-color var(--motion-duration-fast, 0.2s) var(--motion-easing-linear, linear);
}

.link-standard:hover {
  color: var(--colors-primary, #280016);
  text-decoration-color: var(--colors-primary, #280016);
}

.link-standard:visited {
  color: var(--colors-text-secondary, #706666); /* inferred from screenshot */
  text-decoration-color: var(--colors-text-secondary, #706666); /* inferred */
}
```

#### Secondary Link

Secondary links are often accompanied by an arrow icon, used for "Learn More" or "Explore" actions.

```css
.link-secondary {
  color: var(--colors-primary, #280016);
  font-family: var(--typography-body-family, 'monumentGrotesk');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  text-decoration: none;
  display: inline-flex;
  align-items: center;
  gap: var(--spacing-8, 8px); /* inferred from screenshot */
  transition: color var(--motion-duration-fast, 0.2s) var(--motion-easing-linear, linear);
}

.link-secondary::after {
  content: '→'; /* inferred from screenshot */
  display: inline-block;
  transform: translateX(0);
  transition: transform var(--motion-duration-fast, 0.2s) var(--motion-easing-linear, linear);
}

.link-secondary:hover {
  color: var(--colors-primary-hover, #574950); /* inferred */
}

.link-secondary:hover::after {
  transform: translateX(4px);
}

.link-secondary:visited {
  color: var(--colors-text-secondary, #706666); /* inferred from screenshot */
}
```

### Badges

#### Status Badge - New

A small badge indicating new features or content, using the bright green accent color.

```css
.badge-new {
  background-color: var(--colors-accent-green, #36f237);
  color: var(--colors-primary, #280016); /* inferred for contrast */
  border-radius: var(--radius-sm, 2px);
  padding: var(--spacing-4, 4px) var(--spacing-8, 8px);
  font-family: var(--typography-caption-family, 'monumentGrotesk');
  font-size: var(--typography-caption-size, 14px);
  font-weight: 500; /* inferred from screenshot */
  text-transform: uppercase;
  letter-spacing: 0.05em; /* inferred */
  display: inline-flex;
  align-items: center;
  justify-content: center;
}
```

## 5. Layout Principles

-   **Spacing System**:
    Base unit `4px` → Scale: `0, 4, 8, 12, 16, 20, 24, 32, 40, 48`
    -   `0px`: Reset or tight alignments.
    -   `4px`: Micro-spacing, icon-text separation.
    -   `8px`: Small element spacing, button padding (vertical).
    -   `12px`: Input vertical padding, list item spacing.
    -   `16px`: Component internal padding, button padding (horizontal).
    -   `20px`: Moderate spacing between related elements.
    -   `24px`: Vertical rhythm, spacing between form fields.
    -   `32px`: Section sub-component spacing.
    -   `40px`: Card internal padding, significant content blocks.
    -   `48px`: Large section spacing, hero element padding.

-   **Grid & Container** *(Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density.)*
    -   **Max Width**: `1440px` (inferred from screenshot) for main content areas.
    -   **Columns**: `12` columns (inferred) for flexible content arrangement.
    -   **Gutter**: `24px` (inferred) between grid columns.
    -   **Section Padding**: `48px` vertical, `40px` horizontal (inferred) for main content sections.

-   **Whitespace Philosophy**:
    Fireworks.ai embraces a generous whitespace philosophy, using ample negative space to create a clean, uncluttered, and premium feel. Large vertical and horizontal padding values (e.g., `40px` and `48px`) are consistently applied to separate sections and content blocks, guiding the user's eye and enhancing readability. This deliberate use of space emphasizes key information and interactive elements, preventing visual overload and fostering a sense of clarity and focus on the specialized intelligence platform.

-   **Border Radius Scale**:
    -   `sm` (`2px`): Minimal rounding for inputs, cookie buttons, and subtle structural elements.
    -   `md` (`6px`): Standard rounding for cards and larger containers, providing a soft edge.
    -   `lg` (`12px`): Used for more pronounced rounded corners on specific feature blocks or larger interactive areas.
    -   `full` (`96px`): Distinctive pill shape for primary call-to-action buttons, creating a friendly yet modern interactive target.

## 6. Depth & Elevation

Fireworks.ai uses a subtle elevation scale, primarily for cards and interactive elements, with a clear z-index hierarchy for stacking contexts.

-   **Flat (z--10)**: `none` — Used for background layers or elements that should be visually behind the main content, such as `span.hover-rise-layer`.
-   **Base (z-1)**: `none` — Default stacking context for most content, like `div.platformDiagramHero_grid__V3cYd`.
-   **Interactive (z-10)**: `0px -1px 10px 0px rgba(172, 171, 171, 0.3)` — Applied to standard cards and interactive components to provide a subtle lift, like `div.relative.z-10`.
-   **Component Overlay (z-20)**: `none` — For elements that need to appear above interactive components but below dropdowns, such as `button#_R_55lfivdb_-tab-1`.
-   **Dropdown (z-50)**: `0px 4px 12px rgba(0,0,0,0.15)` (inferred from screenshot) — Used for dropdown menus or tooltips, ensuring they overlay most content, like `div.absolute.top-full`.
-   **Tooltip/Modal (z-80)**: `0px 8px 20px rgba(0,0,0,0.2)` (inferred from screenshot) — For transient UI elements like tooltips, positioned above most overlays, like `div.absolute.top-1/2`.
-   **Modal (z-100)**: `0px 10px 25px rgba(0,0,0,0.25)` (inferred from screenshot) — The highest layer for full-screen modals or fixed headers, ensuring they are always visible, like `header#header`.

**Shadow Philosophy**:
Shadows are used sparingly and subtly, primarily to give cards and interactive components a gentle lift from the background without creating heavy or distracting visual noise. The single extracted shadow, `0px -1px 10px 0px rgba(172, 171, 171, 0.3)`, suggests a preference for soft, diffused shadows that provide depth rather than stark separation. Higher z-index elements use progressively more pronounced, but still soft, shadows to indicate their hierarchical position.

## 7. Do's and Don'ts

### Do's
-   **Do** use `#280016` for primary button backgrounds and key interactive text to maintain brand consistency.
-   **Do** ensure body text (`monumentGrotesk` 16px/400) on `#f9f7f5` backgrounds achieves an AAA contrast ratio of 19.65:1.
-   **Do** apply `96px` border-radius to primary buttons like "Get started" for a distinctive pill shape.
-   **Do** separate major sections with at least `48px` of vertical spacing to enhance readability and visual breathing room.
-   **Do** use `monumentGroteskMono` 14px/400 for all code snippets and technical references.
-   **Do** highlight new features with the `#36f237` accent green, as seen in the "New" badge example.
-   **Do** use `#f4f0ec` as the background for cards and containers, differentiating them subtly from the main `#f9f7f5` background.
-   **Do** ensure interactive elements like `button.cky-btn` apply `filter: brightness(0.9)` on hover for clear feedback.
-   **Do** use `0 0 0 4px var(--colors-focus-ring, #7a155c)` for focus rings on inputs and buttons for accessibility.
-   **Do** use `#f98461` for announcement bars, like the one at the top of the page, to capture attention.

### Don'ts
-   **Don't** use `#706666` text on `#f4f0ec` backgrounds; its 4.9:1 ratio only passes AA, consider darker text like `#000000` for better legibility.
-   **Don't** introduce custom spacing values; adhere strictly to the `0, 4, 8, 12, 16, 20, 24, 32, 40, 48` px scale.
-   **Don't** apply `700` weight to body text (e.g., `monumentGrotesk` 16px); reserve it for display and heading elements to maintain hierarchy.
-   **Don't** use border-radius values other than `2px`, `6px`, `12px`, or `96px` to ensure visual consistency.
-   **Don't** place `#c9c2c2` text on light backgrounds; it is intended for dark surfaces like `#280016` where it achieves an AAA ratio of 10.87:1.
-   **Don't** use multiple font families within a single heading; maintain `monumentGrotesk` for all primary titles.
-   **Don't** omit `transition` properties on interactive elements; ensure `background-color 0.2s linear` is present for smooth state changes.
-   **Don't** use `box-shadow: none` on disabled buttons unless explicitly overriding a default shadow, as seen in `button-primary:disabled`.
-   **Don't** use generic blue for links; ensure standard links are `#000000` and turn `#280016` on hover.
-   **Don't** create new badge colors; only use the `#36f237` accent green for "New" status badges if needed.

## 8. Responsive Behavior *(Note: breakpoints below are industry-standard recommendations, not measurements from the source. Adjust to the brand's actual media queries when implementing.)*

-   **Measured Breakpoints**:
    -   **Mobile Small** (~352px): Adjust typography to smaller sizes, stack navigation, simplify complex layouts.
    -   **Mobile Large** (~425px): Optimize interactive elements for touch, ensure sufficient padding for content.
    -   **Mobile Max** (~480px): Collapse multi-column layouts into single columns, expand touch targets.
    -   **Tablet** (~576px): Adjust grid columns (e.g., 2-column layouts), refine image scaling.
    -   **Desktop** (~768px): Introduce multi-column layouts, expand navigation to full menu.
    -   **Desktop Large** (~1440px): Maximize content width, optimize for high-resolution displays.

-   **Touch Targets**:
    -   Ensure all interactive elements, especially buttons and links, have a minimum touch target size of `44px` by `44px` (inferred).
    -   Maintain at least `8px` of clear space between adjacent touch targets to prevent accidental taps.

-   **Collapsing Strategy**:
    -   **Navigation**: At `768px` and below, the main navigation links collapse into a hamburger menu icon; the "Get started" primary button remains visible.
    -   **Cards**: Multi-column card layouts (e.g., 3-column feature sections) collapse to single columns on screens below `768px`.
    -   **Typography**: Display headlines (48px) scale down to `32px` or `28px` on mobile (`480px` and below) to prevent overflow.
    -   **Padding**: Horizontal section padding reduces from `40px` to `20px` or `16px` on mobile to maximize content area.
    -   **Forms**: Multi-field form layouts stack vertically on screens below `768px`, ensuring inputs are full width.
    -   **Spacing**: Large vertical spacing values (e.g., `48px`) may be reduced to `32px` or `24px` on mobile to optimize screen real estate.

## 9. Agent Prompt Guide

-   **Quick Color Reference**:
    -   primary: `#280016`
    -   primary-hover: `#574950`
    -   background: `#f9f7f5`
    -   background-tint: `#f4f0ec`
    -   text-primary: `#000000`
    -   text-secondary: `#706666`
    -   text-inverse: `#f9f7f5`
    -   text-inverse-muted: `#c9c2c2`
    -   accent-green: `#36f237`
    -   accent-orange: `#f98461`
    -   accent-pink: `#ffc0e7`
    -   border: `#e2ddd8`
    -   button-disabled-bg: `#330b1e`
    -   button-disabled-text: `#9f5f7f`
    -   focus-ring: `#7a155c`

-   **Iteration Guide**:
    1.  Always use `monumentGrotesk` for all headings and body text, and `monumentGroteskMono` for code.
    2.  Ensure primary CTAs are pill-shaped with `border-radius: 96px` and use `background-color: #280016`.
    3.  Apply `padding: 16px 16px` for primary buttons and `8px 8px` for secondary buttons.
    4.  Maintain a base spacing unit of `4px` and use values only from the `[0, 4, 8, 12, 16, 20, 24, 32, 40, 48]` scale.
    5.  All cards should have `background-color: #f4f0ec` and `border-radius: 6px`.
    6.  Text inputs must include a `box-shadow: 0 0 0 4px #7a155c` focus ring.
    7.  Navigation links should be `font-size: 14px` and turn `#280016` on hover.
    8.  Use `0px -1px 10px 0px rgba(172, 171, 171, 0.3)` for standard card shadows.
    9.  Ensure `background-color 0.2s linear` transitions for all button states.
    10. For mobile layouts, collapse multi-column sections to single columns at `768px` and below.
    11. Verify `#000000` text on `#f9f7f5` background passes AAA contrast.
    12. Implement `filter: brightness(0.9)` on hover for `cky-btn` class buttons.