---
name: Creatify
url: https://creatify.ai
colors:
  primary: '#573cff'
  primary-hover: '#4b33e6' # (inferred, slightly darker shade of primary)
  background: '#ffffff'
  background-light: '#f5f5f5'
  text-primary: '#131415'
  text-secondary: '#000000'
  text-muted: '#6b6b6b' # (inferred from screenshot, common muted text color)
  text-inverse: '#ffffff'
  accent-blue: '#4285f4'
  accent-orange: '#f4b860'
  border: '#e8e8e8'
  dark-surface: '#131415'
  dark-surface-alt: '#202122'
  dark-text: '#ffffff'
  dark-border: '#f0f0f0'
typography:
  display:
    family: 'General Sans'
    size: 48px
    weight: 600
    line-height: 1.2
  h2:
    family: 'General Sans'
    size: 24px
    weight: 600
    line-height: 1.2
  h3:
    family: 'General Sans'
    size: 22px
    weight: 500
    line-height: 1.5
  h4:
    family: 'General Sans'
    size: 20px
    weight: 500
    line-height: 1.5
  body:
    family: 'General Sans'
    size: 16px
    weight: 500
    line-height: 1.5
  caption:
    family: 'General Sans'
    size: 13px
    weight: 500
    line-height: 1.5
  code:
    family: 'IBM Plex Mono'
    size: 14px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [0, 4, 8, 12, 16, 20, 24, 32, 40, 48]
radius:
  sm: 4px
  md: 8px
  lg: 12px
  xl: 20px
  xxl: 32px
  full: 9999px
elevation:
  card: 'rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.1) 0px 1px 40px 0px'
  card-hover: 'rgb(255, 255, 255) 0px 0px 0px 0px, rgba(0, 0, 0, 0.05) 0px 0px 0px 1px, rgba(0, 0, 0, 0.1) 0px 1px 40px 0px'
  modal: 'rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.25) 0px 3px 50px 0px'
  deep-shadow: 'rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.09) 0px 42px 42px 0px, rgba(0, 0, 0, 0.1) 0px 11px 23px 0px'
motion:
  duration-fast: '75ms'
  duration-base: '200ms' # (inferred)
  easing-standard: 'cubic-bezier(0.4, 0, 0.2, 1)' # (inferred)
  easing-decelerate: 'ease-out' # (inferred)
  keyframes: ['appear', 'enter', 'exit', 'marquee', 'mk-leave', 'mk-reveal', 'mk-slot', 'pulse', 'spin', 'spin-turn']
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.text-inverse}'
    radius: '{radius.full}'
    padding: '12px 24px'
  card:
    bg: '{colors.background-light}'
    radius: '{radius.lg}'
    shadow: '{elevation.card}'
  input:
    bg: '{colors.background}'
    border: '{colors.border}'
    radius: '{radius.md}'
---

# Design System Inspired by Creatify

## 1. Visual Theme & Atmosphere
Creatify's design is characterized by a vibrant yet clean aesthetic, centered around a soft, evolving gradient background on its hero section, transitioning from a rich purple (`#573cff`) to a subtle pinkish-orange (`#f4b860` inferred). This gradient provides a dynamic backdrop for the prominent display typography set in `General Sans` 48px, 600 weight. The user interface elements, such as the AI chat input and navigation, feature crisp white or dark backgrounds, utilizing `General Sans` for readability and `IBM Plex Mono` for code snippets. The overall presentation balances a high-tech feel with user-friendliness, employing ample `24px` to `48px` spacing to ensure clarity and visual breathing room.

The site incorporates meaningful motion, with `11` autoplaying videos and `24` CSS animations detected, suggesting dynamic content and micro-interactions. Subtle `75ms` transform transitions are applied to interactive elements like cards and buttons, enhancing the responsiveness of the interface. The AI chat interface, presented as a dark `131415` card with `12px` rounded corners and a `0px 3px 50px` shadow, serves as a signature element, embodying the core functionality of the platform.

**Key Characteristics**
*   **Hero Gradient**: Purple to pinkish-orange background.
*   **Typography**: `General Sans` (sans-serif), `IBM Plex Mono` (monospace).
*   **Primary Color**: Creatify Purple (`#573cff`) for CTAs.
*   **Interactive Elements**: `75ms` transform transitions on hover.
*   **AI Interface**: Dark `131415` card with `12px` radius and deep shadow.
*   **Whitespace**: Generous `24px` to `48px` padding for content sections.
*   **Motion**: `videoAutoplay` and `cssAnimations` for dynamic engagement.

## 2. Color Palette & Roles
Creatify employs a focused color palette that combines a distinct brand purple with a clean neutral scale and subtle accents, ensuring high contrast and clarity across its interface.

-   **Primary**
    -   **Creatify Purple** (`#573cff`) — The core brand color, used for primary call-to-action buttons, interactive elements, and key highlights.
    -   **Creatify Purple Hover** (`#4b33e6`) — A slightly darker shade of Creatify Purple, used for the hover state of primary interactive elements (inferred from common practice).
-   **Accent Colors**
    -   **Google Blue** (`#4285f4`) — A secondary accent color, notably used for integration icons or specific interactive elements, evoking a sense of familiarity and trust.
    -   **Amber Orange** (`#f4b860`) — A warm accent color, visible in the hero gradient and potentially for secondary highlights or visual interest (inferred from screenshot).
-   **Interactive**
    -   **Primary Hover Background** (`rgba(87, 60, 255, 0.1)`) — A semi-transparent overlay of the primary color, used for hover states on secondary or ghost buttons and interactive cards.
-   **Neutral Scale**
    -   **White** (`#ffffff`) — The predominant background color for the main page content, ensuring maximum readability for dark text.
    -   **Light Gray** (`#f5f5f5`) — A subtle background color used for cards, sections, and other content containers, providing soft visual separation.
    -   **Border Gray** (`#e8e8e8`) — A light gray used for borders on inputs and other UI elements, offering subtle definition without harsh lines.
-   **Text Colors**
    -   **Dark Ink** (`#131415`) — The primary text color for headings and body content on light backgrounds, offering excellent contrast.
    -   **Black** (`#000000`) — Used for some prominent text elements and icons, providing maximum visual impact.
    -   **Inverse White** (`#ffffff`) — The standard text color used on dark backgrounds, such as the navigation bar or dark UI cards.
    -   **Muted Gray** (`#6b6b6b`) — A lighter gray for secondary or less prominent text, such as captions or helper text (inferred from screenshot).
-   **Dark Surfaces & Borders**
    -   **Dark Surface** (`#131415`) — A deep charcoal background used for prominent UI elements like the AI chat interface.
    -   **Dark Surface Alt** (`#202122`) — A slightly lighter dark background, used for subtle variations within dark UI components.
    -   **Dark Border** (`#f0f0f0`) — A very light gray border used on dark UI elements, providing subtle structure and definition.

## 3. Typography Rules
Creatify's typography emphasizes clarity and a modern aesthetic, primarily using a single sans-serif typeface for most content, complemented by a monospace font for technical elements.

-   **Font Family**:
    -   **Primary**: 'General Sans', system-ui, sans-serif
    -   **Monospace**: 'IBM Plex Mono', monospace
-   **Hierarchy**:
    -   **Display/H1**: 'General Sans' `48px` `600` · line-height `1.2` · tracking `none` · Used for the main hero headline.
    -   **H2**: 'General Sans' `24px` `600` · line-height `1.2` · tracking `none` · Used for major section titles.
    -   **H3**: 'General Sans' `22px` `500` · line-height `1.5` · tracking `none` · Used for sub-section headings and prominent text.
    -   **H4**: 'General Sans' `20px` `500` · line-height `1.5` · tracking `none` · Used for card titles and feature descriptions.
    -   **Body**: 'General Sans' `16px` `500` · line-height `1.5` · tracking `none` · The default text size for paragraphs and general content.
    -   **Caption**: 'General Sans' `13px` `500` · line-height `1.5` · tracking `none` · Used for small helper text, labels, and meta information.
    -   **Code/Mono**: 'IBM Plex Mono' `14px` `400` · line-height `1.5` · tracking `none` · Specifically for code examples, URLs, or technical identifiers.
-   **Principles**
    -   Prioritize `General Sans` with `500` and `600` weights for optimal readability and a modern feel.
    -   Maintain generous line-heights of `1.2` to `1.5` to ensure comfortable reading of both headlines and body text.
    -   Utilize `IBM Plex Mono` exclusively for code or data-specific elements to clearly distinguish them from prose.
    -   Employ larger `48px` display text for maximum impact on hero sections, paired with ample whitespace.
    -   Ensure a clear visual hierarchy by consistently applying distinct font sizes and weights for headings and body text.

## 4. Component Stylings

### Buttons
Creatify's buttons are designed for clear interaction, featuring distinct visual cues for different states and a consistent `75ms` transform transition for a snappy feel.

#### Primary Button
A prominent, full-rounded button in Creatify Purple, used for key calls to action. It subtly shifts on hover and scales down on active press.

```css
.button-primary {
  background-color: var(--color-primary, #573cff);
  color: var(--color-text-inverse, #ffffff);
  font-family: 'General Sans', system-ui, sans-serif;
  font-size: 16px; /* (inferred from screenshot) */
  font-weight: 500;
  padding: 12px 24px; /* (inferred from screenshot) */
  border: none;
  border-radius: var(--radius-full, 9999px);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 75ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)), transform var(--motion-duration-fast, 75ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.button-primary:hover {
  background-color: var(--color-primary-hover, #4b33e6); /* inferred from screenshot */
  transform: translateY(-1px); /* inferred from screenshot */
}

.button-primary:active {
  transform: scale(0.95); /* from pseudoStates.active:scale-95 */
}

.button-primary:disabled {
  opacity: 0.4; /* from pseudoStates.disabled:opacity-40 */
  cursor: not-allowed;
}
```

#### Secondary Button
A subtle button with a light border and dark text, often used for secondary actions or navigation. It gains a light purple background on hover.

```css
.button-secondary {
  background-color: transparent;
  color: var(--color-text-primary, #131415);
  font-family: 'General Sans', system-ui, sans-serif;
  font-size: 16px; /* (inferred from screenshot) */
  font-weight: 500;
  padding: 10px 18px; /* (inferred from screenshot) */
  border: 1px solid var(--color-border, #e8e8e8);
  border-radius: var(--radius-md, 8px);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 75ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)), border-color var(--motion-duration-fast, 75ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.button-secondary:hover {
  background-color: rgba(87, 60, 255, 0.1); /* from pseudoStates.hover:bg-mk/10 */
  border-color: var(--color-primary, #573cff); /* inferred from screenshot */
}

.button-secondary:active {
  transform: scale(0.98); /* inferred from screenshot */
}

.button-secondary:disabled {
  opacity: 0.3; /* from pseudoStates.disabled:opacity-30 */
  cursor: not-allowed;
}
```

#### Ghost Button
A text-only button, typically used within navigation or for less prominent actions. Its text color changes on hover.

```css
.button-ghost {
  background-color: transparent;
  color: var(--color-text-primary, #131415);
  font-family: 'General Sans', system-ui, sans-serif;
  font-size: 16px; /* (inferred from screenshot) */
  font-weight: 500;
  padding: 8px 12px;
  border: none;
  border-radius: var(--radius-sm, 4px);
  cursor: pointer;
  transition: color var(--motion-duration-fast, 75ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.button-ghost:hover {
  color: var(--color-primary, #573cff); /* from pseudoStates.hover:text-mk */
}

.button-ghost:active {
  color: var(--color-primary-hover, #4b33e6); /* inferred from screenshot */
}

.button-ghost:disabled {
  opacity: 0.6; /* from pseudoStates.disabled:opacity-60 */
  cursor: not-allowed;
}
```

### Cards & Containers
Creatify uses cards to group content, featuring soft shadows and rounded corners. Interactive cards exhibit a subtle lift and shadow change on hover.

#### Standard Card
A light gray container with a soft shadow and `12px` rounded corners, used for displaying features or content blocks. On hover, it lifts slightly and gains a more prominent shadow.

```css
.card-standard {
  background-color: var(--color-background-light, #f5f5f5);
  color: var(--color-text-primary, #131415);
  padding: 24px; /* (inferred from screenshot) */
  border: none;
  border-radius: var(--radius-lg, 12px);
  box-shadow: var(--elevation-card, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.1) 0px 1px 40px 0px);
  transition: transform var(--motion-duration-fast, 75ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)), box-shadow var(--motion-duration-fast, 75ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.card-standard:hover {
  transform: translateY(-1px); /* from componentFamilies.topClassStrings.hover:-translate-y-1 */
  box-shadow: var(--elevation-card-hover, rgb(255, 255, 255) 0px 0px 0px 0px, rgba(0, 0, 0, 0.05) 0px 0px 0px 1px, rgba(0, 0, 0, 0.1) 0px 1px 40px 0px);
}
```

#### Dark UI Card (AI Agent Interface)
A prominent dark card with `12px` rounded corners and a deeper shadow, used for the main AI interaction area. It maintains its static appearance.

```css
.card-dark-ui {
  background-color: var(--color-dark-surface, #131415);
  color: var(--color-dark-text, #ffffff);
  padding: 32px; /* (inferred from screenshot) */
  border: none;
  border-radius: var(--radius-lg, 12px);
  box-shadow: var(--elevation-modal, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.25) 0px 3px 50px 0px);
  transition: none; /* (static component) */
}
```

### Inputs & Forms
Form elements are clean and functional, with clear focus indicators and disabled states.

#### Text Input
A standard text input with a light border and `8px` rounded corners. On focus, it displays a subtle blue ring.

```css
.input-text {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #131415);
  font-family: 'General Sans', system-ui, sans-serif;
  font-size: 16px;
  font-weight: 500;
  padding: 10px 14px; /* (inferred from screenshot) */
  border: 1px solid var(--color-border, #e8e8e8);
  border-radius: var(--radius-md, 8px);
  transition: border-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)), box-shadow var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.input-text::placeholder {
  color: var(--color-text-muted, #6b6b6b); /* inferred from screenshot */
}

.input-text:focus {
  border-color: var(--color-accent-blue, #4285f4); /* inferred from screenshot */
  outline: 2px solid var(--color-accent-blue, #4285f4); /* from pseudoStates.focus-within:outline-2 */
  outline-offset: 2px; /* inferred from screenshot */
  box-shadow: 0 0 0 2px rgba(66, 133, 244, 0.2); /* inferred from screenshot */
}

.input-text:disabled {
  background-color: var(--color-background-light, #f5f5f5);
  color: var(--color-text-muted, #6b6b6b); /* inferred from screenshot */
  cursor: not-allowed;
  opacity: 0.6; /* from pseudoStates.disabled:opacity-60 */
}
```

#### Form Label
Standard label styling for form fields, using the primary text color and body font size.

```css
.form-label {
  color: var(--color-text-primary, #131415);
  font-family: 'General Sans', system-ui, sans-serif;
  font-size: 16px;
  font-weight: 500;
  display: block;
  margin-bottom: var(--spacing-4, 4px);
}
```

#### Checkbox/Radio
(none observed in source)

### Navigation
The navigation bar is clean and minimalist, adapting its text color based on the background. Links are interactive with hover states.

#### Top Navigation Bar
The top navigation bar appears transparent over the hero gradient and becomes solid white on scroll (inferred). It features inverse text on the hero.

```css
.nav-bar {
  background-color: transparent; /* Default on hero, inferred */
  color: var(--color-text-inverse, #ffffff);
  padding: var(--spacing-20, 20px) var(--spacing-40, 40px); /* (inferred from screenshot) */
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  z-index: 40; /* from elevation.zIndexValues */
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1)), color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

/* Example scrolled state (inferred) */
.nav-bar.scrolled {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #131415);
  box-shadow: 0 2px 4px rgba(0,0,0,0.05); /* inferred from screenshot */
}
```

#### Navigation Link
Navigation links are simple text, changing color on hover to the primary brand purple.

```css
.nav-link {
  color: inherit; /* Inherits from parent nav-bar */
  font-family: 'General Sans', system-ui, sans-serif;
  font-size: 15px; /* (from buttons) */
  font-weight: 500;
  text-decoration: none;
  padding: var(--spacing-8, 8px) var(--spacing-12, 12px); /* (inferred from screenshot) */
  border-radius: var(--radius-sm, 4px);
  transition: color var(--motion-duration-fast, 75ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.nav-link:hover {
  color: var(--color-primary, #573cff); /* from pseudoStates.hover:text-mk */
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--color-primary, #573cff);
  font-weight: 600; /* inferred from screenshot */
}
```

#### Dropdown Menu
(none observed in source)

### Links
Creatify uses distinct styles for standard and secondary links, with clear hover states.

#### Standard Link
Used for primary interactive text links, typically in the brand purple.

```css
.link-standard {
  color: var(--color-primary, #573cff);
  font-family: 'General Sans', system-ui, sans-serif;
  font-size: 16px;
  font-weight: 500;
  text-decoration: none;
  transition: text-decoration var(--motion-duration-fast, 75ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.link-standard:hover {
  text-decoration: underline;
}

.link-standard:visited {
  color: var(--color-primary, #573cff); /* (inferred: no distinct visited state) */
}
```

#### Secondary Link
Used for less prominent links, often in a muted text color, gaining primary color on hover.

```css
.link-secondary {
  color: var(--color-text-muted, #6b6b6b); /* inferred from screenshot */
  font-family: 'General Sans', system-ui, sans-serif;
  font-size: 14px; /* (inferred from screenshot) */
  font-weight: 400;
  text-decoration: none;
  transition: color var(--motion-duration-fast, 75ms) var(--motion-easing-standard, cubic-bezier(0.4, 0, 0.2, 1));
}

.link-secondary:hover {
  color: var(--color-primary, #573cff);
}

.link-secondary:visited {
  color: var(--color-text-muted, #6b6b6b); /* (inferred: no distinct visited state) */
}
```

### Badges
(none observed in source)

## 5. Layout Principles
Creatify's layout is clean and spacious, emphasizing content hierarchy and readability through a consistent spacing system and a fluid grid.

-   **Spacing System**:
    Base unit `4px` → `0, 4, 8, 12, 16, 20, 24, 32, 40, 48`.
    -   `0px`: Used for no spacing, e.g., adjacent elements or tight layouts.
    -   `4px`: Smallest increment, for tight element spacing like icon-text pairs.
    -   `8px`: Standard small spacing, for internal padding within components or between minor elements.
    -   `12px`: Moderate spacing, for button padding or list item separation.
    -   `16px`: Common vertical rhythm unit, for paragraph spacing or small component margins.
    -   `20px`: Slightly larger spacing, for navigation bar padding or input fields.
    -   `24px`: Standard component separation, for vertical margins between cards or sections.
    -   `32px`: Significant spacing, for larger component margins or content block separation.
    -   `40px`: Large spacing, often for horizontal padding of main containers or between major sections.
    -   `48px`: Extra large spacing, for hero section padding or significant vertical breaks.
-   **Grid & Container** *(Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density.)*
    -   **Max Width**: `1280px` (inferred from screenshot)
    -   **Columns**: `12` (inferred from screenshot)
    -   **Gutter**: `24px` (inferred from screenshot)
    -   **Section Padding**: `48px` vertical, `40px` horizontal (inferred from screenshot)
-   **Whitespace Philosophy**: Creatify employs generous whitespace to create a sense of openness and focus. Ample padding and margins around content blocks prevent visual clutter, allowing key information and interactive elements to stand out. This deliberate use of space contributes to the modern and professional aesthetic, enhancing readability and user comfort.
-   **Border Radius Scale**:
    -   `sm` (`4px`): Subtle rounding for small elements like tags or internal component corners.
    -   `md` (`8px`): Standard rounding for input fields and smaller buttons.
    -   `lg` (`12px`): Prominent rounding for cards, larger containers, and the AI chat interface.
    -   `xl` (`20px`): Used for larger, more distinct UI elements.
    -   `xxl` (`32px`): For very large, soft-edged containers or hero elements.
    -   `full` (`9999px`): For pill-shaped buttons and circular elements.

## 6. Depth & Elevation
Creatify utilizes a subtle yet effective elevation system to create visual hierarchy and guide user attention, primarily through shadows.

-   **Flat (z-0)**: `none` — Used for background elements, plain text, or non-interactive surfaces.
-   **Base (z-1)**: `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.1) 0px 1px 40px 0px` — Standard shadow for cards and default interactive elements.
-   **Hover (z-1)**: `rgb(255, 255, 255) 0px 0px 0px 0px, rgba(0, 0, 0, 0.05) 0px 0px 0px 1px, rgba(0, 0, 0, 0.1) 0px 1px 40px 0px` — Applied to cards on hover, indicating interactivity and slight lift.
-   **UI Element (z-10)**: `none` — Used for specific UI elements that need to appear above the main content flow, like the AI chat sidebar.
-   **Overlay (z-20)**: `none` — For temporary overlays or tooltips, ensuring they appear above most UI elements.
-   **Navigation (z-40)**: `none` — Reserved for fixed navigation bars, ensuring they are always on top.
-   **Modal (z-50)**: `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.25) 0px 3px 50px 0px` — Deepest shadow for modals or prominent, interactive dark UI cards, indicating a distinct layer.
-   **Deep Shadow**: `rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0) 0px 0px 0px 0px, rgba(0, 0, 0, 0.09) 0px 42px 42px 0px, rgba(0, 0, 0, 0.1) 0px 11px 23px 0px` — A multi-layered, pronounced shadow for hero elements or very significant cards.

**Shadow Philosophy**: Creatify uses subtle, multi-layered shadows to provide depth and emphasize interactive elements. Shadows are generally soft and diffused, avoiding harsh lines, to maintain a clean and modern aesthetic. The `75ms` transform transitions on hover states for cards and buttons complement the shadow changes, creating a responsive and engaging user experience.

## 7. Do's and Don'ts

### Do's
*   **Do** use `#573cff` for all primary call-to-action buttons and key interactive links.
*   **Do** ensure body text (`#131415`) on `#ffffff` backgrounds maintains an 18.44:1 contrast ratio, passing AAA.
*   **Do** apply `12px` border-radius to all `card-standard` and `card-dark-ui` components.
*   **Do** maintain `24px` vertical spacing between consecutive `card-standard` components.
*   **Do** set `General Sans` `48px` `600` for hero headlines and `General Sans` `16px` `500` for body text.
*   **Do** use `IBM Plex Mono` `14px` `400` exclusively for code snippets and technical identifiers.
*   **Do** implement a `75ms` `transform` and `box-shadow` transition on `card-standard` for hover states.
*   **Do** use `rgba(87, 60, 255, 0.1)` as the hover background for `button-secondary` elements.
*   **Do** apply `padding: 12px 24px` to `button-primary` elements for consistent sizing.
*   **Do** ensure `input-text` fields display a `2px` `outline` of `#4285f4` on focus.

### Don'ts
*   **Don't** use `#ffffff` text on `#fcfcfc` backgrounds; the 1.03:1 contrast ratio fails WCAG AA.
*   **Don't** introduce spacing values outside the `0, 4, 8, 12, 16, 20, 24, 32, 40, 48` scale.
*   **Don't** apply `font-weight: 600` to `body` text; reserve it for `h1` and `h2` headings.
*   **Don't** use `#131415` as text color on `#131415` or `#202122` dark surfaces; use `#ffffff` instead.
*   **Don't** use hard `0px` border-radius for `card-standard` or `input-text` components.
*   **Don't** use `text-decoration: underline` by default on `link-standard`; apply it only on hover.
*   **Don't** create custom shadow styles; use the defined `elevation.card`, `elevation.modal`, or `elevation.deep-shadow` tokens.
*   **Don't** use `opacity: 1` for `button-primary:disabled` states; it should be `opacity: 0.4`.
*   **Don't** use `General Sans` for code blocks; `IBM Plex Mono` is designated for this purpose.
*   **Don't** deviate from the `1.2` or `1.5` line-height values defined for headings and body text.

## 8. Responsive Behavior *(Note: breakpoints below are industry-standard recommendations, not measurements from the source. Adjust to the brand's actual media queries when implementing.)*

-   **Suggested Breakpoints**:
    -   **Mobile Small** (~375px): Stacks all columns; adjusts font sizes down.
    -   **Mobile Large** (~575px): Increases padding; optimizes touch targets.
    -   **Tablet** (~768px): Introduces two-column layouts; simplifies navigation.
    -   **Desktop** (~992px): Standard multi-column layouts; full navigation.
    -   **Desktop Large** (~1440px): Expands content width; increases section padding.
-   **Touch Targets**:
    -   Ensure all interactive elements, especially buttons and links, have a minimum size of `44px` by `44px`.
    -   Maintain at least `8px` of clear space between touch targets to prevent accidental taps.
-   **Collapsing Strategy**:
    -   **Navigation**: Collapse main navigation links into a hamburger menu below `992px`; the "Book Demo" button remains visible.
    -   **Cards**: Stack `card-standard` components vertically on mobile, with `24px` vertical spacing.
    -   **Typography**: Scale down `display` and `h2` font sizes by `20-30%` on screens below `768px`.
    -   **Padding**: Reduce horizontal section padding to `20px` on mobile devices.
    -   **Forms**: Stack form labels above input fields on mobile; ensure inputs span `100%` width.
    -   **Spacing**: Adjust larger spacing values (e.g., `40px`, `48px`) to `24px` or `32px` on smaller viewports.

## 9. Agent Prompt Guide

-   **Quick Color Reference**
    -   primary: `#573cff`
    -   primary-hover: `#4b33e6`
    -   background: `#ffffff`
    -   background-light: `#f5f5f5`
    -   text-primary: `#131415`
    -   text-secondary: `#000000`
    -   text-muted: `#6b6b6b`
    -   text-inverse: `#ffffff`
    -   accent-blue: `#4285f4`
    -   accent-orange: `#f4b860`
    -   border: `#e8e8e8`
    -   dark-surface: `#131415`
    -   dark-surface-alt: `#202122`
    -   dark-text: `#ffffff`
    -   dark-border: `#f0f0f0`
-   **Iteration Guide**
    1.  Always use `{colors.primary}` (`#573cff`) for main CTAs and interactive elements.
    2.  Ensure all text on light backgrounds uses `{colors.text-primary}` (`#131415`) or darker for AAA contrast.
    3.  Apply `{typography.display}` for hero headlines and `{typography.body}` for general text.
    4.  Utilize the spacing scale: `[0, 4, 8, 12, 16, 20, 24, 32, 40, 48]px` for all layout and component spacing.
    5.  Set border-radius to `{radius.lg}` (`12px`) for cards and `{radius.md}` (`8px`) for inputs.
    6.  Primary buttons (`.button-primary`) must have `padding: 12px 24px` and `{radius.full}`.
    7.  Inputs must show a `2px` `#4285f4` outline on `:focus` and `opacity: 0.6` when `:disabled`.
    8.  Navigation links should inherit color and change to `{colors.primary}` on `:hover`.
    9.  Implement `{elevation.card}` for default cards and `{elevation.modal}` for prominent dark UI elements.
    10. Apply `transform: translateY(-1px)` and `{elevation.card-hover}` to cards on `:hover`.
    11. Ensure all interactive elements have a `transition` duration of `{motion.duration-fast}` (`75ms`).
    12. On mobile (`max-width: 767px`), collapse the navigation into a hamburger menu and stack card components.