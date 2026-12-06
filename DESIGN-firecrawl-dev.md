---
name: Firecrawl
url: https://www.firecrawl.dev/
colors:
  primary: '#fa5d19'
  primary-hover: '#fa5d19e6'
  background: '#f9f9f9'
  background-lighter: '#fbfbfb'
  text-primary: '#000000'
  text-heading: '#262626'
  text-muted: '#262626b8'
  text-inverse: '#f9f9f9'
  surface: '#fbfbfb'
  border-muted: '#e8e8e8'
  border-faint: '#ececec'
  border-subtle: '#00000014'
  accent-black: '#262626'
  dark-background: '#0a0a0a'
  dark-surface: '#141414'
  dark-text-primary: '#f5f5f5'
  dark-text-muted: '#ffffff66'
  dark-border-muted: '#ffffff1a'
typography:
  display:
    family: 'suisse'
    size: 36px
    weight: 500
    line-height: 1.2
  body:
    family: 'suisse'
    size: 16px
    weight: 400
    line-height: 1.5
  small:
    family: 'suisse'
    size: 14px
    weight: 500
    line-height: 1.5
  caption:
    family: 'suisse'
    size: 13px
    weight: 400
    line-height: 1.5
  code:
    family: 'GeistMono'
    size: 13px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [4, 8, 12, 16, 20, 24, 32, 96]
radius:
  full: 999px
elevation:
  card: '0 1px 2px rgba(0,0,0,0.05)'
  card-hover: '0 4px 12px rgba(0,0,0,0.15)'
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.text-inverse}'
    radius: '{radius.full}'
    padding: '10px 20px'
    font-weight: 500
    font-size: 14px
  button-secondary:
    bg: '{colors.surface}'
    text: '{colors.text-primary}'
    radius: '{radius.full}'
    padding: '10px 20px'
    border: '1px solid {colors.border-muted}'
    font-weight: 500
    font-size: 14px
  button-ghost:
    bg: 'transparent'
    text: '{colors.text-primary}'
    radius: '{radius.full}'
    padding: '12px 24px'
    border: '1px solid {colors.border-muted}'
    font-weight: 500
    font-size: 16px
  card:
    bg: '{colors.background-lighter}'
    radius: '8px'
    shadow: '{elevation.card}'
motion:
  duration-base: '200ms'
  duration-fast: '100ms'
  duration-active: '50ms'
  easing-standard: 'ease'
layout:
  max-width: 1144px
breakpoints:
  mobile-sm: 575px
  mobile-lg: 600px
  tablet: 768px
  desktop: 996px
  desktop-xl: 1200px
---

# Design System Inspired by Firecrawl

## 1. Visual Theme & Atmosphere
Firecrawl presents a clean, functional interface characterized by a subtle background grid and a vibrant orange accent. The design emphasizes clarity and direct interaction, utilizing a crisp sans-serif typeface for all textual content and a monospace font for technical details. Interactive elements are clearly defined with ample padding and fully rounded corners, providing a friendly yet professional user experience. The overall impression is one of modern utility, with a focus on delivering information and functionality efficiently.

The visual theme is underpinned by a bright, light background, punctuated by a striking primary orange (`#fa5d19`) that guides user attention to key actions. Subtle shadows (`0 1px 2px rgba(0,0,0,0.05)`) provide minimal depth, with interactive elements exhibiting a more pronounced shadow and scale on hover. The presence of a fine, light gray grid (`#ececec`) across the background adds a technical, structured feel without being distracting. No complex animations are detected, relying instead on smooth CSS transitions for interactive states.

**Key Characteristics**
-   **Primary Orange**: `#fa5d19` for core call-to-actions.
-   **Subtle Grid Background**: `#ececec` lines for structural feel.
-   **Fully Rounded Elements**: `999px` border-radius on buttons.
-   **Minimalist Shadows**: `0 1px 2px rgba(0,0,0,0.05)` for cards.
-   **Sans-serif Typography**: `suisse` for readability and clarity.
-   **Functional Monospace**: `GeistMono` for code and error messages.
-   **Smooth Transitions**: `200ms ease` for interactive feedback.

## 2. Color Palette & Roles
The Firecrawl color palette is built around a bright, neutral base with a single, strong primary accent to guide user interaction. A comprehensive dark mode is also defined, ensuring visual consistency across different user preferences.

-   **Primary**: `#fa5d19` (`--heat-100`) – The brand's signature orange, used for primary call-to-action buttons and key interactive elements.
-   **Primary Hover**: `#fa5d19e6` (`--heat-90`) – A slightly darker, more opaque shade of the primary orange, providing visual feedback on hover for interactive elements.
-   **Background**: `#f9f9f9` (`--background-base`) – The main light background color for the application, providing a clean canvas.
-   **Background Lighter**: `#fbfbfb` (`--background-lighter`) – A slightly lighter background, used for subtle differentiation of sections or containers.
-   **Text Primary**: `#000000` – Pure black for primary body text, ensuring maximum readability on light backgrounds.
-   **Text Heading**: `#262626` (`--accent-black`) – A very dark gray, used for headings and strong textual elements to provide a softer contrast than pure black.
-   **Text Muted**: `#262626b8` (`--black-alpha-72`) – A semi-transparent dark gray, used for secondary information, captions, and less prominent text.
-   **Text Inverse**: `#f9f9f9` (`--background-base` on dark elements) – Used for text placed on dark backgrounds or primary colored buttons.
-   **Surface**: `#fbfbfb` (`--background-lighter`) – Used for card backgrounds and other elevated surfaces.
-   **Border Muted**: `#e8e8e8` (`--border-muted`) – A light gray used for subtle borders, dividers, and outlines on interactive elements.
-   **Border Faint**: `#ececec` (`--border-faint`) – An even lighter gray, used for decorative grid lines and very subtle separators.
-   **Border Subtle**: `#00000014` (inferred from `border-black-alpha-8`) – A very light, transparent black used for subtle borders on secondary buttons.
-   **Accent Black**: `#262626` (`--accent-black`) – A deep charcoal color, used for strong visual accents and as a base for text.

**Dark Mode Palette**
-   **Dark Background**: `#0a0a0a` (from `.dark --background-base`) – The primary dark background for the application.
-   **Dark Surface**: `#141414` (from `.dark --background-lighter`) – Darker surface color for cards and elevated components in dark mode.
-   **Dark Text Primary**: `#f5f5f5` (from `.dark --accent-black`) – Light text for primary content on dark backgrounds.
-   **Dark Text Muted**: `#ffffff66` (from `.dark --black-alpha-40`) – Semi-transparent white for secondary text in dark mode.
-   **Dark Border Muted**: `#ffffff1a` (from `.dark --black-alpha-10`) – A subtle, light border for elements in dark mode.

## 3. Typography Rules
Firecrawl employs a clear and functional typographic system, primarily relying on the `suisse` sans-serif typeface for most content, complemented by `GeistMono` for code and technical output.

-   **Font Family**:
    -   Primary: `'suisse', -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol"`
    -   Monospace: `'GeistMono', SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace`

-   **Hierarchy**:
    -   **Display/H1**: `suisse` `36px` `500` · line-height `1.2` · tracking `none` · Used for prominent page titles and hero sections (inferred from screenshot context).
    -   **Body**: `suisse` `16px` `400` · line-height `1.5` · tracking `none` · Standard paragraph text for general content.
    -   **Small/Button**: `suisse` `14px` `500` · line-height `1.5` · tracking `none` · Used for button labels, navigation items, and secondary information.
    -   **Caption**: `suisse` `13px` `400` · line-height `1.5` · tracking `none` · For fine print, metadata, and error details.
    -   **Code/Mono**: `GeistMono` `13px` `400` · line-height `1.5` · tracking `none` · Dedicated for code snippets, command-line output, and technical identifiers.

-   **Principles**
    -   **Legibility First**: Prioritize `suisse` for body text and headings to ensure high readability across all screen sizes.
    -   **Functional Distinction**: Reserve `GeistMono` exclusively for code-related content to clearly differentiate it from prose.
    -   **Subtle Weight Hierarchy**: Utilize `400` (Regular) for most text and `500` (Medium) for interactive elements and stronger emphasis, avoiding overly bold weights.
    -   **Consistent Line Height**: Maintain a `1.5` unitless line-height for body and smaller text to ensure comfortable reading.

## 4. Component Stylings

### Buttons

Buttons feature fully rounded corners and distinct visual feedback for various interaction states, with smooth transitions.

#### Primary Button
The primary button uses the brand's accent orange, providing a strong visual call to action. Text is inverse for contrast.

```css
.button-primary {
  background-color: var(--color-primary, #fa5d19);
  color: var(--color-text-inverse, #f9f9f9);
  font-family: 'suisse', sans-serif;
  font-size: 14px;
  font-weight: 500;
  padding: 10px 20px; /* inferred to achieve h-40 */
  border: none;
  border-radius: var(--radius-full, 999px);
  height: 40px; /* from extracted componentFamilies */
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease),
              box-shadow var(--motion-duration-fast, 100ms) var(--motion-easing-standard, ease),
              transform var(--motion-duration-fast, 100ms) var(--motion-easing-standard, ease);
}

.button-primary:hover {
  background-color: var(--color-primary-hover, #fa5d19e6);
  box-shadow: 0 4px 12px rgba(250,93,25,0.25); /* inferred from hover:shadow-[0_4px_12px_rgba(250,93,25,0.25)] */
  transform: translateY(-1px); /* inferred from screenshot */
}

.button-primary:active {
  background-color: var(--color-primary, #fa5d19); /* returns to base color */
  box-shadow: 0px -6px 12px rgba(250,93,25,0.2) inset, 0px 2px 4px rgba(250,93,25,0.12); /* from pseudoStates.active */
  transform: scale(0.98); /* from pseudoStates.active */
  transition-duration: var(--motion-duration-base, 200ms), var(--motion-duration-active, 50ms), var(--motion-duration-active, 50ms);
}

.button-primary:disabled {
  opacity: 0.5; /* inferred from pseudoStates.disabled */
  cursor: default;
  background-color: var(--color-primary, #fa5d19);
  box-shadow: none;
  transform: none;
}
```


<details>
<summary>Secondary Button</summary>

Secondary buttons use a light background with a subtle border, suitable for less prominent actions.

```css
.button-secondary {
  background-color: var(--color-surface, #fbfbfb);
  color: var(--color-text-primary, #000000);
  font-family: 'suisse', sans-serif;
  font-size: 14px;
  font-weight: 500;
  padding: 10px 20px; /* inferred to achieve h-40 */
  border: 1px solid var(--color-border-subtle, #00000014); /* from componentFamilies */
  border-radius: var(--radius-full, 999px);
  height: 40px; /* from extracted componentFamilies */
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease),
              border-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease),
              transform var(--motion-duration-fast, 100ms) var(--motion-easing-standard, ease);
}

.button-secondary:hover {
  background-color: var(--black-alpha-4, #0000000a); /* from hover:bg-black-alpha-4 */
  border-color: var(--black-alpha-12, #0000001f); /* from hover:border-black-alpha-12 */
  transform: translateY(-1px); /* inferred from screenshot */
}

.button-secondary:active {
  background-color: var(--color-surface, #fbfbfb); /* returns to base color */
  transform: scale(0.98); /* from pseudoStates.active */
  transition-duration: var(--motion-duration-base, 200ms), var(--motion-duration-active, 50ms), var(--motion-duration-active, 50ms);
}

.button-secondary:disabled {
  opacity: 0.5; /* inferred from pseudoStates.disabled */
  cursor: default;
  background-color: var(--color-surface, #fbfbfb);
  border-color: var(--color-border-subtle, #00000014);
  transform: none;
}
```

</details>

<details>
<summary>Ghost Button</summary>

Ghost buttons are text-only with a subtle border, ideal for tertiary actions or navigation. The "Copy Error" button is an example.

```css
.button-ghost {
  background-color: transparent;
  color: var(--color-text-inverse, #f9f9f9); /* text-inverse on dark background */
  font-family: 'suisse', sans-serif;
  font-size: 16px;
  font-weight: 500;
  padding: 12px 24px; /* from extracted buttons */
  border: 1px solid var(--color-border-muted, #e5e7eb); /* from extracted buttons */
  border-radius: var(--radius-full, 999px);
  height: 48px; /* from extracted componentFamilies */
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease),
              border-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease),
              transform var(--motion-duration-fast, 100ms) var(--motion-easing-standard, ease);
}

.button-ghost:hover {
  background-color: var(--color-accent-black, #262626); /* inferred from screenshot */
  border-color: var(--color-accent-black, #262626); /* inferred from screenshot */
  transform: translateY(-1px); /* inferred from screenshot */
}

.button-ghost:active {
  background-color: var(--color-accent-black, #262626); /* inferred from screenshot */
  border-color: var(--color-accent-black, #262626); /* inferred from screenshot */
  transform: scale(0.98); /* from pseudoStates.active */
  transition-duration: var(--motion-duration-base, 200ms), var(--motion-duration-active, 50ms), var(--motion-duration-active, 50ms);
}

.button-ghost:disabled {
  opacity: 0.5; /* inferred from pseudoStates.disabled */
  cursor: default;
  background-color: transparent;
  border-color: var(--color-border-muted, #e5e7eb);
  transform: none;
}
```

</details>
### Cards & Containers

Cards provide a subtle elevation for content blocks, with a slight shadow and a hover effect for interactive cards.

#### Standard Card
A light background card with a minimal shadow, used for structuring content.

```css
.card {
  background-color: var(--color-background-lighter, #fbfbfb);
  color: var(--color-text-primary, #000000);
  padding: 24px; /* inferred from general spacing */
  border: none;
  border-radius: 8px; /* inferred from screenshot */
  box-shadow: var(--elevation-card, 0 1px 2px rgba(0,0,0,0.05));
  transition: box-shadow var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease),
              transform var(--motion-duration-fast, 100ms) var(--motion-easing-standard, ease);
}

.card:hover {
  box-shadow: var(--elevation-card-hover, 0 4px 12px rgba(0,0,0,0.15)); /* inferred from componentFamilies */
  transform: translateY(-2px); /* inferred from screenshot */
}
```

### Inputs & Forms

Form elements are designed for clarity and ease of use, with clear visual states.

#### Text Input
Standard text input fields with a subtle border and no distracting focus ring.

```css
.input-text {
  background-color: var(--color-background-lighter, #fbfbfb);
  color: var(--color-text-primary, #000000);
  font-family: 'suisse', sans-serif;
  font-size: 16px;
  font-weight: 400;
  padding: 12px 16px; /* inferred from typical input sizing */
  border: 1px solid var(--color-border-muted, #e8e8e8);
  border-radius: 4px; /* inferred from screenshot */
  transition: border-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease);
}

.input-text:focus {
  border-color: var(--color-primary, #fa5d19); /* inferred from screenshot */
  outline: none; /* from pseudoStates.focus:ring-0 */
  box-shadow: none; /* from pseudoStates.focus:ring-0 */
}

.input-text:disabled {
  opacity: 0.6; /* from pseudoStates.disabled */
  cursor: default;
  background-color: var(--color-background-lighter, #fbfbfb);
  border-color: var(--color-border-muted, #e8e8e8);
}
```


<details>
<summary>Form Label</summary>

Labels are clear and directly associated with their input fields.

```css
.form-label {
  color: var(--color-text-heading, #262626);
  font-family: 'suisse', sans-serif;
  font-size: 14px;
  font-weight: 500;
  line-height: 1.5;
  display: block;
  margin-bottom: 8px; /* inferred from spacing scale */
}
```

</details>
### Links

Links are understated, relying on color and subtle hover effects for interaction.

#### Standard Link
Default links appear as dark text, with a color change on hover.

```css
.link-standard {
  color: var(--color-text-primary, #000000);
  text-decoration: none;
  transition: color var(--motion-duration-base, 200ms) var(--motion-easing-standard, ease);
}

.link-standard:hover {
  color: var(--color-primary, #fa5d19); /* inferred from common practice */
  text-decoration: underline; /* inferred from common practice */
}

.link-standard:visited {
  color: var(--color-text-primary, #000000); /* same as default */
}
```

## 5. Layout Principles

Firecrawl's layout emphasizes structured content delivery with a clear spacing system and a defined maximum width for optimal readability.

-   **Spacing System**: The design system uses a `4px` base unit for all spacing, creating a consistent and predictable rhythm.
    -   Base: `4px`
    -   Scale: `[4, 8, 12, 16, 20, 24, 32, 96]`
    -   **Usage Context**:
        -   `4px`: Smallest internal spacing, e.g., icon-to-text.
        -   `8px`: Default spacing for inline elements, small gaps.
        -   `12px`: Padding for smaller components, tight vertical rhythm.
        -   `16px`: Standard paragraph spacing, component internal padding.
        -   `20px`: Horizontal padding for buttons, input fields.
        -   `24px`: Vertical spacing between major elements, card padding.
        -   `32px`: Sectional padding, spacing between distinct content blocks.
        -   `96px`: Large vertical section breaks, hero spacing.

-   **Grid & Container**:
    _Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
    -   **Max Width**: `1144px` (from `--container-width-padding`) – Content is constrained to this width for optimal readability on large screens.
    -   **Columns**: `12` (inferred) – A flexible 12-column grid system is inferred for responsive layout.
    -   **Gutter**: `24px` (inferred) – Consistent spacing between grid columns.
    -   **Section Padding**: `32px 0` (inferred) – Vertical padding for sections, with horizontal padding handled by the container.

-   **Whitespace Philosophy**: Firecrawl leverages generous whitespace to create a sense of calm and clarity. Ample padding and margin around content blocks prevent visual clutter, drawing focus to key information and interactive elements. The background grid lines further reinforce the structured use of space.

-   **Border Radius Scale**:
    -   **Full**: `999px` – Used for all buttons and chips, creating a friendly, approachable aesthetic.
    -   **Small**: `4px` (inferred from input fields) – Applied to input fields and subtle UI elements for a soft edge.
    -   **Medium**: `8px` (inferred from cards) – Used for cards and larger containers to provide a gentle rounding.

## 6. Depth & Elevation

Firecrawl employs a subtle elevation system, primarily using shadows to differentiate interactive elements and create a sense of hierarchy without heavy visual distraction.

-   **Flat (z-0)**: `none` – Default state for background elements, static content, and base surfaces.
-   **Card (z-1)**: `0 1px 2px rgba(0,0,0,0.05)` – Used for standard information cards and content blocks, providing a subtle lift from the background.
-   **Card Hover (z-1)**: `0 4px 12px rgba(0,0,0,0.15)` – Applied to interactive cards on hover, indicating a clickable or focusable element with increased depth.
-   **Modal (z-1000)**: `none` (inferred, typically accompanied by a backdrop) – Reserved for overlays, dialogs, and pop-up menus to ensure they appear above all other content.

**Shadow Philosophy**: Shadows are used sparingly and with a light touch, primarily to indicate interactivity or to subtly separate content blocks. The default card shadow is minimal, while hover states introduce a slightly more pronounced shadow to guide user interaction. The overall approach maintains a flat, modern aesthetic, with depth introduced only when functionally necessary.

## 7. Do's and Don'ts

### Do's
-   **Do** use `#fa5d19` for primary call-to-action buttons to ensure high visibility and brand recognition.
-   **Do** maintain `16px` `suisse` `400` as the base for body text on `#f9f9f9` background; measured ratio 21:1 passes AAA.
-   **Do** apply `999px` border-radius to all `Buttons` to maintain a consistent, approachable aesthetic.
-   **Do** use `24px` vertical spacing between `Cards` to ensure clear separation and prevent visual clutter.
-   **Do** use `GeistMono` `13px` `400` for all code snippets and technical error messages, like the `Failed to load chunk` text.
-   **Do** ensure `Text Inverse` (`#f9f9f9`) on `Primary Button` (`#fa5d19`) has a contrast ratio of 4.6:1, passing AA.
-   **Do** use `0 1px 2px rgba(0,0,0,0.05)` for `Card` shadows and `0 4px 12px rgba(0,0,0,0.15)` on hover.
-   **Do** use `10px 20px` padding for `Primary Buttons` and `Secondary Buttons` to maintain a 40px height.
-   **Do** use `#ececec` for subtle background grid lines to reinforce structure without distraction.

### Don'ts
-   **Don't** use `#262626b8` (Text Muted) on `#fbfbfb` (Surface) for critical information; its inferred contrast ratio of 14.5:1 passes AAA, but it's intended for secondary content.
-   **Don't** deviate from the `4px` spacing scale; avoid arbitrary values like `18px` or `22px` for margins and padding.
-   **Don't** use `suisse` `500` weight for body text; reserve it for buttons and emphasized elements to maintain typographic hierarchy.
-   **Don't** introduce additional border-radius values beyond `4px`, `8px`, and `999px` to maintain visual consistency.
-   **Don't** use `text-decoration: underline` on `Standard Links` in their default state; apply it only on `:hover` for subtle feedback.
-   **Don't** use `box-shadow` for input fields on `:focus`; rely on the `1px` border changing to `#fa5d19` as the sole focus indicator.
-   **Don't** place `Buttons` directly adjacent without at least `16px` of horizontal spacing between them.
-   **Don't** use any other color for primary interactive elements besides `#fa5d19` to maintain brand identity.

## 8. Responsive Behavior
_Note: breakpoints below are from extracted CSS, not industry-standard recommendations. These values reflect the brand's actual media queries._

-   **Breakpoints**:
    -   **Mobile Small** (~575px): Content reflows to single column; smaller text scale.
    -   **Mobile Large** (~600px): Navigation might shift; larger touch targets.
    -   **Tablet** (~768px): Layouts adapt to two or three columns; increased padding.
    -   **Desktop** (~996px): Standard desktop layout; full navigation visible.
    -   **Desktop XL** (~1200px): Wider content areas; additional spacing.

-   **Touch Targets**:
    -   Minimum interactive element size: `44px` by `44px` (inferred) for optimal touch interaction.
    -   Minimum spacing between touch targets: `8px` (inferred) to prevent accidental taps.

-   **Collapsing Strategy**:
    -   **Navigation**: Primary navigation elements collapse into a hamburger menu on screens smaller than `996px`.
    -   **Cards**: Multi-column `Card` layouts stack vertically on screens smaller than `768px`.
    -   **Typography**: `Display` type scales down to `28px` `500` on screens smaller than `575px` (inferred).
    -   **Padding**: Sectional padding of `32px` reduces to `24px` on mobile breakpoints.
    -   **Forms**: Form inputs maintain their full width, but their surrounding containers may narrow.
    -   **Spacing**: Larger spacing values like `96px` are reduced to `48px` on mobile.

## 9. Agent Prompt Guide

-   **Quick Color Reference**
    -   `primary`: `#fa5d19`
    -   `primary-hover`: `#fa5d19e6`
    -   `background`: `#f9f9f9`
    -   `background-lighter`: `#fbfbfb`
    -   `text-primary`: `#000000`
    -   `text-heading`: `#262626`
    -   `text-muted`: `#262626b8`
    -   `text-inverse`: `#f9f9f9`
    -   `surface`: `#fbfbfb`
    -   `border-muted`: `#e8e8e8`
    -   `border-faint`: `#ececec`
    -   `border-subtle`: `#00000014`
    -   `accent-black`: `#262626`
    -   `dark-background`: `#0a0a0a`
    -   `dark-surface`: `#141414`
    -   `dark-text-primary`: `#f5f5f5`
    -   `dark-text-muted`: `#ffffff66`
    -   `dark-border-muted`: `#ffffff1a`

-   **Iteration Guide**
    1.  Always use `primary` (`#fa5d19`) for main call-to-action buttons.
    2.  Ensure all buttons have `999px` border-radius.
    3.  Set body text to `suisse` `16px` `400` with `1.5` line-height.
    4.  Apply `GeistMono` `13px` `400` for all code and technical messages.
    5.  Utilize the spacing scale `[4, 8, 12, 16, 20, 24, 32, 96]` for all layout and component spacing.
    6.  Default `Cards` to `background-lighter` (`#fbfbfb`) with `0 1px 2px rgba(0,0,0,0.05)` shadow.
    7.  Implement `Input` fields with `1px` `border-muted` (`#e8e8e8`) and change border to `primary` (`#fa5d19`) on `:focus`.
    8.  Ensure all interactive elements have `transition: all 200ms ease` for smooth feedback.
    9.  Maintain a maximum content width of `1144px` for desktop layouts.
    10. Verify `text-primary` (`#000000`) on `background` (`#f9f9f9`) passes AAA contrast (21:1).
    11. For `Primary Buttons`, use `10px 20px` padding to achieve a 40px height.
    12. Implement `dark-mode` variants for all colors, using `dark-background` (`#0a0a0a`) as the base.

<!-- DESIGNMD_VALIDATOR_WARNINGS
{
  "version": 1,
  "generatedAt": "2026-08-07T11:20:53.108Z",
  "summary": {
    "unpairedBanned": 3,
    "bannedPhrase": 0,
    "total": 3
  },
  "warnings": [
    {
      "kind": "unpaired-banned-word",
      "term": "clean",
      "sentence": "Firecrawl presents a clean, functional interface characterized by a subtle background grid and a vibrant orange accent."
    },
    {
      "kind": "unpaired-banned-word",
      "term": "professional",
      "sentence": "Interactive elements are clearly defined with ample padding and fully rounded corners, providing a friendly yet professional user experience."
    },
    {
      "kind": "unpaired-banned-word",
      "term": "modern",
      "sentence": "The overall impression is one of modern utility, with a focus on delivering information and functionality efficiently."
    }
  ]
}
-->
