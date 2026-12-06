---
name: Logical Intelligence
url: https://logicalintelligence.com
colors:
  primary: '#0454ff'
  background: '#ffffff'
  text-primary: '#000000'
  text-muted: '#666666'
  text-inverse: '#ffffff'
typography:
  display:
    family: 'Saans VF Variable Regular'
    size: 90px
    weight: 400
    line-height: 1.2
  heading1:
    family: 'Saans VF Variable Regular'
    size: 36px
    weight: 400
    line-height: 1.2
  heading2:
    family: 'Saans VF Variable Regular'
    size: 28px
    weight: 400
    line-height: 1.2
  body:
    family: 'sans-serif'
    size: 16px
    weight: 400
    line-height: 1.5
  caption:
    family: 'sans-serif'
    size: 12px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [0, 4, 8, 12, 16, 32, 48, 64, 128]
radius:
  md: 18px
elevation:
  z-index-base: 1
  z-index-overlay: 3
motion:
  duration-base: '0.4s'
  duration-fast: '0.2s' # inferred from common practice
  easing-standard: 'ease-out'
layout:
  breakpoints:
    mobile-max: 809px
    tablet-min: 810px
    tablet-max: 1193px
    desktop-min: 1194px
    desktop-max: 1439px
    desktop-large-min: 1440px
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.text-inverse}'
    radius: '{radius.md}'
    padding: '12px 24px'
  card:
    bg: '{colors.background}'
    radius: '{radius.md}'
    shadow: 'none'
---

# Design System Inspired by Logical Intelligence

## 1. Visual Theme & Atmosphere

The Logical Intelligence brand presents a clean, minimalist aesthetic characterized by expansive white space and a striking electric blue accent. The primary palette consists of pure black text (`#000000`) on a stark white background (`#ffffff`), punctuated by interactive elements and key headlines in a vibrant blue (`#0454ff`). Typography employs a sophisticated `Saans VF Variable Regular` for display and headings, paired with a clear `sans-serif` for body text, maintaining a professional and legible presence.

A signature visual element is the dark, organic, liquid-like blob graphic, which introduces a subtle depth and scientific intrigue against the otherwise flat, high-contrast layout. The site incorporates an autoplay video hero, adding dynamic visual interest and reinforcing the theme of scientific discovery and innovation. The overall atmosphere is one of precision, intelligence, and forward-thinking research, achieved through a disciplined use of color, hierarchy, and ample negative space.

**Key Characteristics**:
*   Dominant high-contrast palette: `#000000` on `#ffffff`.
*   Primary accent color: Electric blue `#0454ff`.
*   Display typography in `Saans VF Variable Regular` 90px.
*   Ample white space with 64px+ section padding.
*   Organic, liquid-like graphic as a distinct visual motif.
*   Rounded corners with 18px radius on visual containers.
*   Autoplay video hero for dynamic engagement.

## 2. Color Palette & Roles

Logical Intelligence utilizes a focused color palette to establish clear hierarchy and brand identity, emphasizing high contrast and a single, strong accent.

-   **Primary**
    -   **Primary Blue** (`#0454ff`) — The core brand accent color, used for interactive elements like links, and to highlight key information or calls to action. It provides a vibrant contrast against the neutral background.
-   **Neutral Scale**
    -   **Background White** (`#ffffff`) — The predominant background color, providing a clean, expansive canvas for content.
    -   **Text Primary Black** (`#000000`) — The main color for all primary text content, ensuring maximum readability and a bold, authoritative presence.
    -   **Text Muted Grey** (`#666666`) — Used for secondary information, captions, and less prominent text, offering a softer contrast while maintaining readability.
    -   **Text Inverse White** (`#ffffff`) — Intended for text displayed on dark backgrounds or primary brand color elements, ensuring visibility against darker hues.

## 3. Typography Rules

The typography system for Logical Intelligence balances a distinctive display font with a highly legible body font, creating a clear content hierarchy.

-   **Font Family**:
    -   Primary: `'Saans VF Variable Regular'`, `sans-serif`
    -   Body: `'sans-serif'` (system default for broader compatibility)
    -   Monospace: `'SFMono-Regular'`, `'Menlo'`, `'Consolas'`, `'Liberation Mono'`, `'monospace'` (inferred from common practice)

-   **Hierarchy**:
    -   **Display**: `'Saans VF Variable Regular'` `90px` `400` · line-height `1.2` · tracking `normal` · Used for prominent hero headlines and brand statements.
    -   **H1**: `'Saans VF Variable Regular'` `36px` `400` · line-height `1.2` · tracking `normal` · Employed for main section titles and significant content headings.
    -   **H2**: `'Saans VF Variable Regular'` `28px` `400` · line-height `1.2` · tracking `normal` · For sub-sections and prominent article titles.
    -   **Body**: `'sans-serif'` `16px` `400` · line-height `1.5` · tracking `normal` · Standard text for paragraphs, descriptions, and general content.
    -   **Small**: `'sans-serif'` `14px` `400` · line-height `1.5` · tracking `normal` · For supporting text, minor details, and author names. (inferred from `_shape.typography`)
    -   **Caption**: `'sans-serif'` `12px` `400` · line-height `1.5` · tracking `normal` · Used for metadata, legal text, and image captions.

-   **Principles**:
    -   Maintain a strong visual hierarchy using distinct font sizes and the `Saans VF Variable Regular` for headings, reserving `sans-serif` for body copy.
    -   Prioritize readability with a generous line-height of `1.5` for body and caption text.
    -   Utilize the `400` weight consistently across all text roles to maintain a light and airy feel, avoiding heavy or bold typography.
    -   Ensure high contrast for all text elements, primarily using `#000000` on `#ffffff` for optimal legibility.
    -   Reserve the electric blue (`#0454ff`) exclusively for interactive text elements or critical calls to attention.

## 4. Component Stylings

### Buttons

Buttons are designed with a clean, understated aesthetic, relying on the brand's primary blue for calls to action and maintaining a consistent 18px border-radius. Transitions are subtle, providing feedback without distraction.

#### Primary Button

A prominent call-to-action button with a solid blue background and inverse white text.
```css
.button-primary {
  background-color: var(--color-primary, #0454ff);
  color: var(--color-text-inverse, #ffffff);
  font-family: var(--typography-body-family, sans-serif);
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  padding: 12px 24px; /* inferred from common practice */
  border: none;
  border-radius: var(--radius-md, 18px);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease-out),
              transform var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease-out);
}

.button-primary:hover {
  background-color: #0044cc; /* inferred from screenshot */
  transform: translateY(-1px); /* inferred from screenshot */
}

.button-primary:active {
  background-color: #003399; /* inferred from screenshot */
  transform: translateY(0); /* inferred from screenshot */
}

.button-primary:disabled {
  background-color: var(--color-text-muted, #666666);
  cursor: not-allowed;
  opacity: 0.6; /* inferred from common practice */
}
```

#### Secondary Button

A button with a transparent background and a dark border, suitable for secondary actions.
```css
.button-secondary {
  background-color: transparent;
  color: var(--color-text-primary, #000000);
  font-family: var(--typography-body-family, sans-serif);
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  padding: 12px 24px; /* inferred from common practice */
  border: 1px solid var(--color-text-primary, #000000);
  border-radius: var(--radius-md, 18px);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease-out),
              color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease-out),
              border-color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease-out);
}

.button-secondary:hover {
  background-color: var(--color-text-primary, #000000);
  color: var(--color-text-inverse, #ffffff);
}

.button-secondary:active {
  background-color: var(--color-text-muted, #666666);
  border-color: var(--color-text-muted, #666666);
  color: var(--color-text-inverse, #ffffff);
}

.button-secondary:disabled {
  border-color: var(--color-text-muted, #666666);
  color: var(--color-text-muted, #666666);
  cursor: not-allowed;
  opacity: 0.6; /* inferred from common practice */
}
```

#### Ghost Button

A text-only button for tertiary actions, often used within content.
```css
.button-ghost {
  background-color: transparent;
  color: var(--color-text-primary, #000000);
  font-family: var(--typography-body-family, sans-serif);
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  padding: 8px 16px; /* inferred from common practice */
  border: none;
  border-radius: var(--radius-md, 18px);
  cursor: pointer;
  transition: background-color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease-out),
              color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease-out);
}

.button-ghost:hover {
  background-color: rgba(0, 0, 0, 0.05); /* inferred from common practice */
  color: var(--color-primary, #0454ff);
}

.button-ghost:active {
  background-color: rgba(0, 0, 0, 0.1); /* inferred from common practice */
  color: var(--color-primary, #0454ff);
}

.button-ghost:disabled {
  color: var(--color-text-muted, #666666);
  cursor: not-allowed;
  opacity: 0.6; /* inferred from common practice */
}
```

### Cards & Containers

Cards are minimal, leveraging the background color and a subtle border radius. The image card in the hero section features a distinct 18px border-radius.

#### Standard Card

A basic container for content, featuring a white background and rounded corners. No explicit shadow is observed in the source.
```css
.card {
  background-color: var(--color-background, #ffffff);
  border-radius: var(--radius-md, 18px);
  padding: var(--spacing-48, 48px); /* inferred from screenshot */
  border: 1px solid transparent; /* inferred, no visible border but good practice */
  transition: border-color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease-out);
}

.card:hover {
  border-color: rgba(0, 0, 0, 0.05); /* inferred from screenshot */
}
```

#### Image Card

A container specifically for images, maintaining the brand's rounded corners. The example shows a video with a `Building Workbench` label.
```css
.image-card {
  background-color: var(--color-background, #ffffff); /* Placeholder if image fails to load */
  border-radius: var(--radius-md, 18px);
  overflow: hidden; /* Ensures image/video respects border-radius */
  position: relative;
  transition: transform var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease-out);
}

.image-card img,
.image-card video {
  display: block;
  width: 100%;
  height: auto;
  object-fit: cover;
}

.image-card:hover {
  transform: translateY(-2px); /* inferred from screenshot */
}
```

### Inputs & Forms

Input fields are clean and simple, blending into the minimalist aesthetic. No input fields are directly visible in the screenshot, so these are inferred based on the overall design language.

#### Text Input

A standard text input field with a subtle border and generous padding.
```css
.input-text {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #000000);
  font-family: var(--typography-body-family, sans-serif);
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  padding: 12px 16px; /* inferred from common practice */
  border: 1px solid var(--color-text-muted, #666666);
  border-radius: var(--radius-md, 18px);
  width: 100%;
  box-sizing: border-box;
  transition: border-color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease-out),
              box-shadow var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease-out);
}

.input-text::placeholder {
  color: var(--color-text-muted, #666666);
  opacity: 0.7; /* inferred from common practice */
}

.input-text:focus {
  outline: none;
  border-color: var(--color-primary, #0454ff);
  box-shadow: 0 0 0 2px rgba(4, 84, 255, 0.2); /* inferred from common practice */
}

.input-text:disabled {
  background-color: #f0f0f0; /* inferred from common practice */
  color: var(--color-text-muted, #666666);
  border-color: #cccccc; /* inferred from common practice */
  cursor: not-allowed;
}
```

#### Form Label

Labels for form fields, using the primary text color.
```css
.form-label {
  color: var(--color-text-primary, #000000);
  font-family: var(--typography-body-family, sans-serif);
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  margin-bottom: var(--spacing-8, 8px); /* inferred from common practice */
  display: block;
}
```

### Navigation

The site features a footer navigation with standard text links. No complex top navigation or dropdowns are observed.

#### Navigation Link

Standard navigation links, typically found in the footer, using primary text color.
```css
.nav-link {
  color: var(--color-text-primary, #000000);
  font-family: var(--typography-body-family, sans-serif);
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  text-decoration: none;
  padding: var(--spacing-4, 4px) var(--spacing-8, 8px); /* inferred from common practice */
  transition: color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease-out);
}

.nav-link:hover {
  color: var(--color-primary, #0454ff);
  text-decoration: underline; /* inferred from pseudoStates.hover */
  text-decoration-color: var(--color-primary, #0454ff); /* inferred from pseudoStates.hover */
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--color-primary, #0454ff);
  font-weight: 500; /* inferred from common practice */
  text-decoration: underline; /* inferred from pseudoStates.hover */
  text-decoration-color: var(--color-primary, #0454ff); /* inferred from pseudoStates.hover */
}
```

### Links

Links within content are distinctively colored in the brand's primary blue.

#### Standard Link

Primary links within body text, using the accent blue color.
```css
.link-standard {
  color: var(--color-primary, #0454ff);
  text-decoration: none;
  transition: color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease-out),
              text-decoration-color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease-out);
}

.link-standard:hover {
  color: #0044cc; /* inferred from screenshot */
  text-decoration: underline; /* inferred from pseudoStates.hover */
  text-decoration-color: #0044cc; /* inferred from pseudoStates.hover */
}

.link-standard:visited {
  color: var(--color-primary, #0454ff); /* Visited links retain primary color (inferred) */
}
```

#### Secondary Link

Links for less emphasized content, using the muted grey color.
```css
.link-secondary {
  color: var(--color-text-muted, #666666);
  text-decoration: none;
  transition: color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease-out),
              text-decoration-color var(--motion-duration-fast, 0.2s) var(--motion-easing-standard, ease-out);
}

.link-secondary:hover {
  color: var(--color-primary, #0454ff);
  text-decoration: underline; /* inferred from screenshot */
  text-decoration-color: var(--color-primary, #0454ff); /* inferred from screenshot */
}

.link-secondary:visited {
  color: var(--color-text-muted, #666666); /* Visited links retain muted color (inferred) */
}
```

### Badges

(none observed in source)

## 5. Layout Principles

Logical Intelligence employs a minimalist layout strategy, prioritizing ample whitespace and a clear content flow.

-   **Spacing System**:
    -   Base unit: `4px`
    -   Scale: `[0, 4, 8, 12, 16, 32, 48, 64, 128]`
    -   Usage Context:
        -   `4px`: Smallest inline spacing, e.g., between icons and text.
        -   `8px`: Standard spacing for form elements, small vertical gaps.
        -   `12px`: Padding inside smaller components like buttons.
        -   `16px`: Paragraph spacing, list item margins.
        -   `32px`: Vertical separation between content blocks or sections.
        -   `48px`: Padding within cards or larger components.
        -   `64px`: Significant vertical and horizontal section padding, creating generous breathing room.
        -   `128px`: Extra large section padding for hero elements or major content divisions.

-   **Grid & Container** _Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._:
    -   Max width: `1280px` (inferred from screenshot)
    -   Columns: `12` (inferred from common practice)
    -   Gutter: `32px` (inferred from screenshot)
    -   Section Padding: `64px` horizontal, `128px` vertical (inferred from screenshot)

-   **Whitespace Philosophy**:
    Logical Intelligence leverages generous whitespace as a primary design element, creating a sense of calm, focus, and sophistication. Large margins and paddings, particularly `64px` and `128px`, frame content, allowing elements to stand out without feeling crowded. This approach enhances readability and directs the user's eye to key information and interactive components.

-   **Border Radius Scale**:
    -   `md: 18px` — Applied consistently to all interactive elements, image containers, and cards, providing a soft, modern touch without being overly rounded.

## 6. Depth & Elevation

The design system for Logical Intelligence maintains a largely flat aesthetic, with minimal use of shadows. Elevation is primarily managed through z-index for stacking context.

-   **Base (z-1)**: `none` — Used for standard content layers such as text, images, and static cards.
-   **Overlay (z-3)**: `none` — Reserved for elements that need to appear above the base content, such as modals or tooltips (none observed in screenshot, but z-index `3` is present in tokens).

**Shadow Philosophy**:
Logical Intelligence does not utilize explicit box-shadows to convey depth, as indicated by the empty `shadows` array in the extracted tokens and the flat appearance in the screenshot. The design relies on high-contrast color pairings and ample whitespace to define hierarchy and separation. Any perceived "depth" is achieved through content stacking via z-index or the visual weight of the organic graphic.

## 7. Do's and Don'ts

### Do's

*   **Do** use `Saans VF Variable Regular` `90px` `400` for hero headlines like "Breaking the discovery barrier."
*   **Do** ensure all body text in `#000000` on `#ffffff` maintains a WCAG AAA contrast ratio of 21:1.
*   **Do** apply the `18px` border-radius (`{radius.md}`) consistently to all image cards and interactive elements.
*   **Do** use the `{colors.primary}` (`#0454ff`) for all standard links and interactive elements to indicate clickability.
*   **Do** maintain a `1.5` line-height for body text (`16px`) to ensure optimal readability.
*   **Do** separate major content sections with at least `64px` of vertical spacing.
*   **Do** use `{colors.text-muted}` (`#666666`) for secondary information, such as author names or captions.
*   **Do** incorporate subtle `transform: translateY(-1px)` on hover for interactive elements like the Primary Button.

### Don'ts

*   **Don't** introduce any new accent colors beyond the `{colors.primary}` (`#0454ff`).
*   **Don't** use a font weight other than `400` for any text element, as this brand emphasizes a light typographic style.
*   **Don't** use any box-shadows on cards or containers, as the design system relies on a flat aesthetic.
*   **Don't** use `{colors.text-muted}` (`#666666`) for primary body text on `#ffffff`; its 5.74:1 ratio only passes AA, not AAA.
*   **Don't** use less than `16px` of horizontal padding within buttons.
*   **Don't** place any text in `#0454ff` on a background other than `#ffffff`, as its 5.65:1 ratio may fail AA on darker surfaces.
*   **Don't** use a border-radius value other than `18px` for components; avoid arbitrary rounding.
*   **Don't** overcrowd content; ensure at least `32px` of spacing between distinct content blocks.

## 8. Responsive Behavior

_Note: breakpoints below are measured from the source CSS. Adjust to the brand's actual media queries when implementing._

-   **Measured Breakpoints**:
    -   **Mobile Max** (~809px): Layouts stack vertically; typography scales down.
    -   **Tablet Min** (~810px): Two-column layouts may appear; navigation adapts.
    -   **Tablet Max** (~1193px): Content containers adjust width; spacing remains generous.
    -   **Desktop Min** (~1194px): Full desktop layout; larger typography sizes become active.
    -   **Desktop Large Min** (~1440px): Maximum content width; ample whitespace is maintained.

-   **Touch Targets**:
    -   All interactive elements, such as buttons and links, should have a minimum tap area of `44px` by `44px` (inferred from common practice).
    -   Ensure a minimum of `8px` spacing between adjacent touch targets to prevent accidental taps (inferred from common practice).

-   **Collapsing Strategy**:
    -   **Navigation**: Footer links will likely stack vertically or consolidate into a single row on mobile devices.
    -   **Cards**: Image cards and content blocks will stack to a single column on screens narrower than `810px`.
    -   **Typography**: Display headlines (`90px`) will scale down to `36px` or `28px` on mobile to fit screen width.
    -   **Padding**: Horizontal section padding will reduce from `64px` to `32px` or `16px` on mobile to optimize screen real estate.
    -   **Forms**: Input fields will maintain `100%` width, but padding may be adjusted for smaller screens.
    -   **Spacing**: Vertical spacing between sections may be slightly reduced on mobile, but `32px` remains a minimum for content separation.

## 9. Agent Prompt Guide

-   **Quick Color Reference**
    -   `primary`: `#0454ff`
    -   `background`: `#ffffff`
    -   `text-primary`: `#000000`
    -   `text-muted`: `#666666`
    -   `text-inverse`: `#ffffff`
-   **Iteration Guide**
    1.  Always use `{colors.primary}` (`#0454ff`) for all interactive text and button backgrounds.
    2.  Ensure body text is always `{colors.text-primary}` (`#000000`) on `{colors.background}` (`#ffffff`).
    3.  Apply `{radius.md}` (`18px`) to all rounded corners on components and image containers.
    4.  Utilize the spacing scale, prioritizing `32px`, `48px`, and `64px` for vertical and horizontal separation.
    5.  Set all font weights to `400` across the entire design system.
    6.  Primary buttons should have `12px 24px` padding and `{colors.text-inverse}` text.
    7.  Input fields require a `1px solid {colors.text-muted}` border in their default state and a `{colors.primary}` focus ring.
    8.  Navigation links should transition `color` over `0.2s ease-out` on hover.
    9.  Do not apply any box-shadows to elements; rely on flat design and z-index for layering.
    10. Ensure all text on `{colors.primary}` (`#0454ff`) uses `{colors.text-inverse}` (`#ffffff`) for WCAG AA contrast.
    11. Implement responsive layouts using the measured breakpoints: `809px`, `1193px`, `1439px`.
    12. Maintain a minimum `44px` touch target size for all interactive elements.