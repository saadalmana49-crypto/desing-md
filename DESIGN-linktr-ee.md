---
name: Linktree
url: https://linktr.ee
colors:
  primary: '#d2e823' # Accent lime, used for primary CTAs
  primary-text: '#1e2330' # Dark text on primary
  primary-hover: '#b8cc1f' # Inferred slightly darker lime for hover
  secondary: '#254f1a' # Accent forest, used for secondary CTAs
  secondary-text: '#f3f3f1' # Light text on secondary
  secondary-hover: '#1e3f15' # Inferred slightly darker forest for hover
  ghost: '#1e2330' # Text and border for ghost buttons
  ghost-hover: '#676b5f' # Inferred muted text for ghost hover
  background: '#ffffff' # Main page background
  background-light: '#f3f3f1' # Light grey background for sections
  background-dark: '#1e2330' # Dark background for certain sections/text
  background-maroon: '#780016' # Deep maroon background for specific sections
  background-indigo: '#061492' # Deep indigo background for specific sections
  text-primary: '#1e2330' # Default dark text
  text-muted: '#676b5f' # Muted grey text
  text-inverse: '#f3f3f1' # Light text on dark backgrounds
  text-inverse-white: '#ffffff' # Pure white text on dark backgrounds
  text-placeholder: '#757575' # Placeholder text color
  accent-lavender: '#e9c0e9' # Light purple accent
  accent-lime: '#d2e823' # Bright lime accent
  accent-maroon: '#780016' # Dark maroon accent
  accent-forest: '#254f1a' # Dark forest green accent
  accent-indigo: '#061492' # Deep indigo accent
  accent-orchid: '#cc01dd' # Bright orchid purple accent
  border: '#1e2330' # Default dark border
  border-light: 'rgba(0,0,0,0.1)' # Light border for subtle elements (inferred from screenshot)
typography:
  display:
    family: 'Linksans'
    size: 80px
    weight: 700
    line-height: 1
  heading-xl:
    family: 'Linksans'
    size: 56px
    weight: 700
    line-height: 1.2
  heading-lg:
    family: 'Linksans'
    size: 28px
    weight: 700
    line-height: 1.2
  heading-md:
    family: 'Linksans'
    size: 24px
    weight: 700
    line-height: 1.2
  body-lg:
    family: 'Linksans'
    size: 18px
    weight: 400
    line-height: 1.5
  body:
    family: 'Linksans'
    size: 16px
    weight: 400
    line-height: 1.5
  body-sm:
    family: 'Linksans'
    size: 14px
    weight: 400
    line-height: 1.5
  caption:
    family: 'Linksans'
    size: 12px
    weight: 400
    line-height: 1.2
  code:
    family: 'ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace'
    size: 16px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [4, 8, 12, 16, 20, 24, 32, 40]
radius:
  xs: 8px
  sm: 16px
  md: 32px
  lg: 42px
  xl: 64px
  full: 9999px
elevation:
  card: 'rgba(1, 1, 63, 0.1) 0px 2px 19px -4px'
  hover: 'rgba(1, 1, 63, 0.15) 0px 4px 24px -6px' # Inferred slightly stronger shadow for hover
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.primary-text}'
    radius: '{radius.full}'
    padding: '16px 36px'
  button-secondary:
    bg: '{colors.secondary}'
    text: '{colors.secondary-text}'
    radius: '{radius.full}'
    padding: '16px 36px'
  button-ghost:
    bg: 'transparent'
    text: '{colors.ghost}'
    border: '1px solid {colors.ghost}'
    radius: '{radius.full}'
    padding: '16px 36px'
  card:
    bg: '{colors.background}'
    radius: '{radius.xl}'
    shadow: '{elevation.card}'
motion:
  duration-base: '0.25s'
  easing-standard: 'ease-out'
layout:
  max-width: '1440px' # Inferred from breakpoint-2xl
  container-md: '28rem' # From cssVariables
  columns: 12 # Inferred from typical grid systems
  gutter: 24px # Inferred from visual spacing
breakpoints:
  mobile-sm: 479px
  mobile-lg: 991px
  desktop: 1280px
  desktop-lg: 1440px
  desktop-xl: 1920px
---

# Design System Inspired by Linktree

## 1. Visual Theme & Atmosphere
Linktree's design system is characterized by a vibrant and playful aesthetic, driven by a bold color palette of `accent-lime` (`#d2e823`), `accent-lavender` (`#e9c0e9`), and rich `accent-maroon` (`#780016`) and `accent-indigo` (`#061492`) backgrounds. These energetic hues are balanced by a clean `background-white` (`#ffffff`) and `background-light` (`#f3f3f1`) neutral scale, creating distinct, engaging sections. Typography relies heavily on the `Linksans` font, presented in bold weights and large sizes for display text, ensuring strong brand presence and readability.

The visual experience is further defined by soft, organic shapes, prominently featuring `border-radius: 9999px` for buttons and `64px` for many card-like containers, contributing to an approachable and friendly feel. Subtle shadows, like `rgba(1, 1, 63, 0.1) 0px 2px 19px -4px`, add a touch of depth without being overly dramatic. The site also incorporates dynamic photography and video elements, such as the detected `video` autoplay, to enhance engagement and storytelling, all contributing to a modern and inviting digital presence.

Key Characteristics:
-   Vibrant color blocking with `accent-lime` and `accent-lavender`.
-   Bold `Linksans` typography for headlines and body text.
-   Extensive use of soft `border-radius: 9999px` for interactive elements.
-   Subtle `rgba(1, 1, 63, 0.1) 0px 2px 19px -4px` shadows for depth.
-   Dynamic imagery and video content for engaging visuals.
-   Generous `40px` section padding and `24px` component spacing.

## 2. Color Palette & Roles

-   **Primary**
    -   `primary` (`#d2e823`) — The bright lime green used for primary call-to-action buttons like "Claim your Linktree" and as a prominent background accent.
    -   `primary-text` (`#1e2330`) — The dark grey text color used on the `primary` button background for optimal contrast.
    -   `secondary` (`#254f1a`) — A deep forest green used for secondary call-to-action buttons such as "Get started for free".
    -   `secondary-text` (`#f3f3f1`) — The light off-white text color used on the `secondary` button background.
    -   `accent-lavender` (`#e9c0e9`) — A light purple hue used as a background for informational cards and text accents.
    -   `accent-maroon` (`#780016`) — A deep, rich maroon used as a background for key sections and FAQ accordions.
    -   `accent-indigo` (`#061492`) — A vibrant indigo blue used for background sections and data visualization elements.
    -   `accent-orchid` (`#cc01dd`) — A bright, striking purple used for highlights and specific interactive elements.

-   **Interactive**
    -   `primary-hover` (`#b8cc1f`) — A slightly darker shade of lime, inferred for the hover state of primary buttons.
    -   `secondary-hover` (`#1e3f15`) — A slightly darker shade of forest green, inferred for the hover state of secondary buttons.
    -   `ghost-hover` (`#676b5f`) — Muted grey, inferred for the hover state of ghost buttons and links.

-   **Neutral Scale**
    -   `background` (`#ffffff`) — The clean white base background for the overall page and many content cards.
    -   `background-light` (`#f3f3f1`) — A very light, almost off-white grey used for subtle section backgrounds and muted surfaces.
    -   `background-dark` (`#1e2330`) — A dark grey used for text and occasionally as a background for high-contrast sections.
    -   `text-primary` (`#1e2330`) — The default dark grey color for most body text and headings.
    -   `text-muted` (`#676b5f`) — A medium grey used for secondary information, captions, and less prominent text.
    -   `text-inverse` (`#f3f3f1`) — A light off-white used for text on dark backgrounds.
    -   `text-inverse-white` (`#ffffff`) — Pure white text, used on very dark backgrounds for maximum contrast.
    -   `text-placeholder` (`#757575`) — A medium grey for input field placeholders.

-   **Surface & Borders**
    -   `border` (`#1e2330`) — A dark grey used for outlines, particularly on ghost buttons.
    -   `border-light` (`rgba(0,0,0,0.1)`) — A subtle, semi-transparent black used for light borders on cards and inputs.

## 3. Typography Rules

-   **Font Family**: `Linksans`, `ui-sans-serif`, `Helvetica`, `sans-serif` (system fallback). Monospace is `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace`.

-   **Hierarchy**:
    -   **Display**: `Linksans` `80px` `700` · line-height `1` · tracking `-.02em` (inferred from `--tracking-display`) · Used for hero section headlines.
    -   **Heading XL**: `Linksans` `56px` `700` · line-height `1.2` · tracking `none` · Primary section titles.
    -   **Heading LG**: `Linksans` `28px` `700` · line-height `1.2` · tracking `none` · Secondary section titles.
    -   **Heading MD**: `Linksans` `24px` `700` · line-height `1.2` · tracking `none` · Sub-headings and prominent feature titles.
    -   **Body LG**: `Linksans` `18px` `400` · line-height `1.5` · tracking `none` · Main body text for enhanced readability.
    -   **Body**: `Linksans` `16px` `400` · line-height `1.5` · tracking `none` · Standard body text and paragraph content.
    -   **Body SM**: `Linksans` `14px` `400` · line-height `1.5` · tracking `none` · Smaller descriptive text.
    -   **Caption**: `Linksans` `12px` `400` · line-height `1.2` · tracking `none` · Metadata, legal text, and subtle annotations.
    -   **Code/Mono**: `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace` `16px` `400` · line-height `1.5` · tracking `none` · For code snippets and technical content.

-   **Principles**
    -   **Impactful Headlines**: Utilize `Linksans` with `700` weight and large `56px` or `80px` sizes for all primary headings to create immediate visual impact.
    -   **Clear Readability**: Body text is set in `Linksans` `400` weight at `16px` or `18px` with a `1.5` line-height, ensuring comfortable reading across devices.
    -   **Consistent Weighting**: Maintain `400` weight for all standard body and caption text, reserving `500` and `700` for interactive elements and headings respectively.
    -   **Tracking for Display**: Apply `-.02em` tracking to `display` typography to optimize large headlines for visual appeal and legibility.

## 4. Component Stylings

### Buttons

Linktree buttons are characterized by their pill-shaped `border-radius: 9999px` and clear, high-contrast text. They feature a `0.25s ease-out` transition for smooth feedback on interaction.

#### Primary Button
A vibrant lime button for primary calls to action, with dark text.
```css
.button-primary {
  background-color: var(--color-primary, #d2e823);
  color: var(--color-primary-text, #1e2330);
  font-family: var(--typography-body-family, 'Linksans');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-lg-weight, 500); /* Inferred from extracted buttons */
  padding: 16px 36px; /* Inferred from extracted buttons */
  border: none;
  border-radius: var(--radius-full, 9999px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.25s) var(--motion-easing-standard, ease-out);
}

.button-primary:hover {
  background-color: var(--color-primary-hover, #b8cc1f); /* Inferred from screenshot */
}

.button-primary:active {
  background-color: var(--color-primary-hover, #b8cc1f); /* Inferred from screenshot */
  transform: translateY(1px); /* Inferred from screenshot */
}

.button-primary:disabled {
  background-color: var(--color-background-light, #f3f3f1); /* Inferred from screenshot */
  color: var(--color-text-muted, #676b5f); /* Inferred from screenshot */
  cursor: not-allowed;
}
```

#### Secondary Button
A deep forest green button for secondary calls to action, with light text.
```css
.button-secondary {
  background-color: var(--color-secondary, #254f1a);
  color: var(--color-secondary-text, #f3f3f1);
  font-family: var(--typography-body-family, 'Linksans');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-lg-weight, 500); /* Inferred from extracted buttons */
  padding: 16px 36px; /* Inferred from extracted buttons */
  border: none;
  border-radius: var(--radius-full, 9999px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.25s) var(--motion-easing-standard, ease-out);
}

.button-secondary:hover {
  background-color: var(--color-secondary-hover, #1e3f15); /* Inferred from screenshot */
}

.button-secondary:active {
  background-color: var(--color-secondary-hover, #1e3f15); /* Inferred from screenshot */
  transform: translateY(1px); /* Inferred from screenshot */
}

.button-secondary:disabled {
  background-color: var(--color-background-light, #f3f3f1); /* Inferred from screenshot */
  color: var(--color-text-muted, #676b5f); /* Inferred from screenshot */
  cursor: not-allowed;
}
```

#### Ghost Button
A transparent button with a dark border and text, used for less prominent actions like "Log in".
```css
.button-ghost {
  background-color: transparent;
  color: var(--color-ghost, #1e2330);
  font-family: var(--typography-body-family, 'Linksans');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400); /* Inferred from extracted buttons */
  padding: 16px 36px; /* Inferred from screenshot */
  border: 1px solid var(--color-ghost, #1e2330);
  border-radius: var(--radius-full, 9999px);
  cursor: pointer;
  transition: color var(--motion-duration-base, 0.25s) var(--motion-easing-standard, ease-out),
              border-color var(--motion-duration-base, 0.25s) var(--motion-easing-standard, ease-out);
}

.button-ghost:hover {
  color: var(--color-ghost-hover, #676b5f); /* Inferred from screenshot */
  border-color: var(--color-ghost-hover, #676b5f); /* Inferred from screenshot */
}

.button-ghost:active {
  color: var(--color-ghost-hover, #676b5f); /* Inferred from screenshot */
  border-color: var(--color-ghost-hover, #676b5f); /* Inferred from screenshot */
  transform: translateY(1px); /* Inferred from screenshot */
}

.button-ghost:disabled {
  color: var(--color-text-placeholder, #757575); /* Inferred from screenshot */
  border-color: var(--color-text-placeholder, #757575); /* Inferred from screenshot */
  cursor: not-allowed;
}
```

### Cards & Containers

#### Standard Card
Cards feature generous `border-radius: 64px` and a subtle shadow, providing a soft, elevated appearance. Used for content blocks like "Analyze your audience".
```css
.card {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #1e2330);
  padding: 32px; /* Inferred from screenshot */
  border: none;
  border-radius: var(--radius-xl, 64px);
  box-shadow: var(--elevation-card, rgba(1, 1, 63, 0.1) 0px 2px 19px -4px);
  transition: box-shadow var(--motion-duration-base, 0.25s) var(--motion-easing-standard, ease-out);
}

.card:hover {
  box-shadow: var(--elevation-hover, rgba(1, 1, 63, 0.15) 0px 4px 24px -6px); /* Inferred from screenshot */
}
```

#### FAQ Accordion Item
Accordion items in the FAQ section use a distinct maroon background with rounded corners and light text.
```css
.accordion-item {
  background-color: var(--color-background-maroon, #780016);
  color: var(--color-text-inverse-white, #ffffff);
  font-family: var(--typography-body-lg-family, 'Linksans');
  font-size: var(--typography-body-lg-size, 18px);
  font-weight: var(--typography-body-lg-weight, 400);
  padding: 24px 32px; /* Inferred from screenshot */
  border: none;
  border-radius: var(--radius-md, 32px);
  margin-bottom: var(--spacing-4, 16px); /* Inferred from screenshot */
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.25s) var(--motion-easing-standard, ease-out);
}

.accordion-item:hover {
  background-color: #8c001a; /* Inferred slightly darker maroon */
}
```

### Inputs & Forms

#### Text Input
Standard text input with a light background and subtle border. Features a clear focus ring.
```css
.input-text {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #1e2330);
  font-family: var(--typography-body-family, 'Linksans');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  padding: 12px 16px; /* Inferred from screenshot */
  border: 1px solid var(--color-border-light, rgba(0,0,0,0.1)); /* Inferred from screenshot */
  border-radius: var(--radius-full, 9999px); /* Inferred from screenshot */
  transition: border-color var(--motion-duration-base, 0.25s) var(--motion-easing-standard, ease-out),
              box-shadow var(--motion-duration-base, 0.25s) var(--motion-easing-standard, ease-out);
}

.input-text::placeholder {
  color: var(--color-text-placeholder, #757575);
}

.input-text:focus {
  border-color: var(--color-primary, #d2e823); /* Inferred from screenshot */
  outline: none;
  box-shadow: 0 0 0 3px var(--color-primary, #d2e823); /* Inferred from screenshot */
}

.input-text:disabled {
  background-color: var(--color-background-light, #f3f3f1);
  color: var(--color-text-muted, #676b5f);
  cursor: not-allowed;
  border-color: var(--color-border-light, rgba(0,0,0,0.1));
}
```

#### Form Label
Labels for form fields use the muted text color for a softer appearance.
```css
.form-label {
  color: var(--color-text-muted, #676b5f);
  font-family: var(--typography-body-sm-family, 'Linksans');
  font-size: var(--typography-body-sm-size, 14px);
  font-weight: var(--typography-body-sm-weight, 400);
  margin-bottom: var(--spacing-base, 4px); /* Inferred from screenshot */
  display: block;
}
```

#### Checkbox/Radio
(None observed in source, inferring standard styling for completeness)
```css
.checkbox, .radio {
  appearance: none;
  width: 20px; /* Inferred from screenshot */
  height: 20px; /* Inferred from screenshot */
  border: 2px solid var(--color-text-muted, #676b5f);
  border-radius: var(--radius-xs, 8px); /* Checkbox */
  transition: background-color var(--motion-duration-base, 0.25s) var(--motion-easing-standard, ease-out),
              border-color var(--motion-duration-base, 0.25s) var(--motion-easing-standard, ease-out);
  cursor: pointer;
  display: inline-block;
  vertical-align: middle;
}

.radio {
  border-radius: var(--radius-full, 9999px); /* Radio button */
}

.checkbox:checked, .radio:checked {
  background-color: var(--color-primary, #d2e823);
  border-color: var(--color-primary, #d2e823);
}

.checkbox:focus, .radio:focus {
  outline: none;
  box-shadow: 0 0 0 3px var(--color-primary, #d2e823); /* Inferred from screenshot */
}

.checkbox:disabled, .radio:disabled {
  background-color: var(--color-background-light, #f3f3f1);
  border-color: var(--color-text-placeholder, #757575);
  cursor: not-allowed;
}
```

### Navigation

#### Top Navigation Bar
The top navigation bar is a clean, white strip with dark text, providing clear access to main sections.
```css
.nav-bar {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #1e2330);
  padding: 16px 40px; /* Inferred from screenshot */
  border-bottom: 1px solid var(--color-border-light, rgba(0,0,0,0.1)); /* Inferred from screenshot */
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: sticky;
  top: 0;
  z-index: var(--elevation-nav, 999);
}
```

#### Navigation Link
Navigation links are simple text links that subtly change opacity on hover.
```css
.nav-link {
  color: var(--color-text-primary, #1e2330);
  font-family: var(--typography-body-family, 'Linksans');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  text-decoration: none;
  padding: 8px 12px; /* Inferred from screenshot */
  transition: opacity var(--motion-duration-base, 0.25s) var(--motion-easing-standard, ease-out);
}

.nav-link:hover {
  opacity: 0.7; /* Inferred from screenshot */
}

.nav-link.active,
.nav-link[aria-current="page"] {
  font-weight: var(--typography-body-weight, 500); /* Inferred from screenshot */
  opacity: 1;
}
```

#### Dropdown Menu
(None observed in source, inferring standard styling for completeness)
```css
.dropdown-menu {
  background-color: var(--color-background, #ffffff);
  color: var(--color-text-primary, #1e2330);
  padding: 8px 0;
  border: 1px solid var(--color-border-light, rgba(0,0,0,0.1));
  border-radius: var(--radius-xs, 8px);
  box-shadow: var(--elevation-card, rgba(1, 1, 63, 0.1) 0px 2px 19px -4px);
  position: absolute;
  z-index: var(--elevation-overlay, 10);
  min-width: 160px; /* Inferred from screenshot */
}

.dropdown-menu-item {
  font-family: var(--typography-body-family, 'Linksans');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  padding: 8px 16px;
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 0.25s) var(--motion-easing-standard, ease-out);
}

.dropdown-menu-item:hover {
  background-color: var(--color-background-light, #f3f3f1);
}
```

### Links

#### Standard Link
Standard text links are dark grey and become muted on hover.
```css
.link-standard {
  color: var(--color-text-primary, #1e2330);
  font-family: var(--typography-body-family, 'Linksans');
  font-size: var(--typography-body-size, 16px);
  font-weight: var(--typography-body-weight, 400);
  text-decoration: none;
  transition: color var(--motion-duration-base, 0.25s) var(--motion-easing-standard, ease-out);
}

.link-standard:hover {
  color: var(--color-text-muted, #676b5f); /* Inferred from screenshot */
  text-decoration: underline; /* Inferred from screenshot */
}

.link-standard:visited {
  color: var(--color-text-muted, #676b5f); /* Inferred from screenshot */
}
```

#### Secondary Link
Links used in less prominent areas, like the footer, are already muted and become slightly darker on hover.
```css
.link-secondary {
  color: var(--color-text-muted, #676b5f);
  font-family: var(--typography-body-sm-family, 'Linksans');
  font-size: var(--typography-body-sm-size, 14px);
  font-weight: var(--typography-body-sm-weight, 400);
  text-decoration: none;
  transition: color var(--motion-duration-base, 0.25s) var(--motion-easing-standard, ease-out);
}

.link-secondary:hover {
  color: var(--color-text-primary, #1e2330); /* Inferred from screenshot */
  text-decoration: underline; /* Inferred from screenshot */
}

.link-secondary:visited {
  color: var(--color-text-muted, #676b5f); /* Inferred from screenshot */
}
```

### Badges

Linktree uses distinct, rounded badges to display metrics and categories, each with a unique background color and dark text.
#### Status Badge - Clicks
```css
.badge-clicks {
  background-color: var(--color-accent-forest, #254f1a); /* Inferred from screenshot */
  color: var(--color-text-inverse, #f3f3f1); /* Inferred from screenshot */
  font-family: var(--typography-caption-family, 'Linksans');
  font-size: var(--typography-caption-size, 12px);
  font-weight: var(--typography-caption-weight, 400);
  padding: 4px 8px; /* Inferred from screenshot */
  border: none;
  border-radius: var(--radius-full, 9999px);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  line-height: 1;
  transition: background-color var(--motion-duration-base, 0.25s) var(--motion-easing-standard, ease-out);
}
```

#### Status Badge - Track Plays
```css
.badge-track-plays {
  background-color: var(--color-accent-lavender, #e9c0e9);
  color: var(--color-text-primary, #1e2330);
  font-family: var(--typography-caption-family, 'Linksans');
  font-size: var(--typography-caption-size, 12px);
  font-weight: var(--typography-caption-weight, 400);
  padding: 4px 8px; /* Inferred from screenshot */
  border: none;
  border-radius: var(--radius-full, 9999px);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  line-height: 1;
  transition: background-color var(--motion-duration-base, 0.25s) var(--motion-easing-standard, ease-out);
}
```

#### Status Badge - Sales
```css
.badge-sales {
  background-color: var(--color-accent-orchid, #cc01dd); /* Inferred from screenshot */
  color: var(--color-text-inverse-white, #ffffff); /* Inferred from screenshot */
  font-family: var(--typography-caption-family, 'Linksans');
  font-size: var(--typography-caption-size, 12px);
  font-weight: var(--typography-caption-weight, 400);
  padding: 4px 8px; /* Inferred from screenshot */
  border: none;
  border-radius: var(--radius-full, 9999px);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  line-height: 1;
  transition: background-color var(--motion-duration-base, 0.25s) var(--motion-easing-standard, ease-out);
}
```

#### Status Badge - Visits
```css
.badge-visits {
  background-color: var(--color-accent-indigo, #061492);
  color: var(--color-text-inverse-white, #ffffff);
  font-family: var(--typography-caption-family, 'Linksans');
  font-size: var(--typography-caption-size, 12px);
  font-weight: var(--typography-caption-weight, 400);
  padding: 4px 8px; /* Inferred from screenshot */
  border: none;
  border-radius: var(--radius-full, 9999px);
  display: inline-flex;
  align-items: center;
  justify-content: center;
  line-height: 1;
  transition: background-color var(--motion-duration-base, 0.25s) var(--motion-easing-standard, ease-out);
}
```

## 5. Layout Principles

-   **Spacing System**: Linktree employs a `4px` base unit, creating a consistent and ample spacing scale.
    -   Base `4px` → `4, 8, 12, 16, 20, 24, 32, 40`
    -   `4px`: Smallest internal spacing, e.g., icon-to-text.
    -   `8px`: Inline element spacing, button icon gaps.
    -   `12px`: Minor vertical spacing, list item padding.
    -   `16px`: Standard component internal padding, small element margins.
    -   `20px`: Medium gaps between related elements.
    -   `24px`: Standard vertical spacing between components, card padding.
    -   `32px`: Section internal padding, larger component margins.
    -   `40px`: Major vertical separation between distinct content blocks.

-   **Grid & Container** _Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
    -   **Max Width**: `1440px` for main content areas on large desktops.
    -   **Container MD**: `28rem` (448px) for specific content blocks, as defined by `--container-md`.
    -   **Columns**: A `12-column` grid system is inferred, allowing flexible content distribution.
    -   **Gutter**: `24px` between grid columns.
    -   **Section Padding**: `40px` vertical padding for major content sections, `32px` horizontal padding on desktop.

-   **Whitespace Philosophy**: Linktree utilizes generous whitespace to create a clean, uncluttered interface that allows content and vibrant color blocks to breathe. Ample padding around components and sections enhances readability and visual hierarchy, preventing cognitive overload and drawing attention to key interactive elements.

-   **Border Radius Scale**:
    -   `xs`: `8px` — Subtle rounding for smaller elements or internal components.
    -   `sm`: `16px` — Standard rounding for inputs and minor cards (inferred from screenshot).
    -   `md`: `32px` — Prominent rounding for accordion items and larger content blocks.
    -   `lg`: `42px` — Distinct rounding for unique containers (e.g., cookie banner).
    -   `xl`: `64px` — Significant rounding for main content cards and featured blocks.
    -   `full`: `9999px` — Pill shape for all primary and secondary buttons.

## 6. Depth & Elevation

Linktree uses subtle shadows to create a sense of depth and hierarchy, with distinct z-index values for overlays and navigation.

-   **Flat (z-0)**: `none` — Default state for most background elements and static content.
-   **Card (z-1)**: `rgba(1, 1, 63, 0.1) 0px 2px 19px -4px` — Used for standard content cards and elevated blocks like the cookie banner.
-   **Overlay (z-2)**: `rgba(1, 1, 63, 0.1) 0px 4px 24px -6px` (inferred from screenshot) — Used for temporary overlays or elements that should appear slightly above cards.
-   **Dropdown (z-10)**: `rgba(1, 1, 63, 0.1) 0px 4px 24px -6px` (inferred from screenshot) — Used for dropdown menus or tooltips.
-   **Sticky Nav (z-999)**: `rgba(1, 1, 63, 0.15) 0px 2px 10px -2px` (inferred from screenshot) — Applied to the sticky navigation bar to ensure it always remains on top of scrolling content.
-   **Modal (z-9999)**: `rgba(0, 0, 0, 0.25) 0px 8px 30px -8px` (inferred from screenshot) — Reserved for full-screen modals or critical alerts.

**Shadow Philosophy**: Shadows are used sparingly and softly to provide a gentle lift to interactive elements and content containers, enhancing their perceived depth without introducing harshness. The primary `card` shadow is a subtle `rgba(1, 1, 63, 0.1) 0px 2px 19px -4px`, contributing to the approachable and modern aesthetic.

## 7. Do's and Don'ts

### Do's
-   **Do** use `Linksans` `80px` `700` for hero headlines on `primary` (`#d2e823`) or `background-lime` (`#d2e823`) sections.
-   **Do** apply `border-radius: 9999px` to all `Primary Button` and `Secondary Button` variants for a consistent pill shape.
-   **Do** use `text-primary` (`#1e2330`) on `background` (`#ffffff`) for body text; it achieves a `15.69:1` contrast ratio (AAA).
-   **Do** ensure `Primary Button` text (`#1e2330`) on `primary` (`#d2e823`) background has a `11.44:1` contrast ratio (AAA).
-   **Do** maintain a `24px` vertical spacing between `Card` components to ensure visual separation.
-   **Do** use `accent-lavender` (`#e9c0e9`) as a background for informational `Card` elements to add visual interest.
-   **Do** utilize `background-maroon` (`#780016`) for `Accordion Item` backgrounds, paired with `text-inverse-white` (`#ffffff`) for a `7.28:1` contrast (AAA).
-   **Do** use `accent-lime` (`#d2e823`) as the primary brand highlight color for interactive elements and key visuals.
-   **Do** apply `border-radius: 64px` to `Standard Card` components for a soft, approachable aesthetic.
-   **Do** use the `0.25s ease-out` transition for all interactive element state changes.

### Don'ts
-   **Don't** use `text-muted` (`#676b5f`) on `background-light` (`#f3f3f1`) for critical information; it only achieves a `4.92:1` contrast ratio (AA).
-   **Don't** introduce new spacing values outside the `4, 8, 12, 16, 20, 24, 32, 40` scale.
-   **Don't** use `text-muted` (`#676b5f`) for `Standard Link` hover states if the background is `background-light` (`#f3f3f1`), as this combination may reduce visibility.
-   **Don't** use `Linksans` `400` for headings; reserve `700` weight for `Heading MD` and above.
-   **Don't** apply `box-shadow` to elements other than `Card` components or specific interactive states.
-   **Don't** use `accent-lavender` (`#e9c0e9`) for body text on `background-dark` (`#1e2330`) unless it's a decorative element, as its `9.85:1` ratio is lower than `text-inverse`.
-   **Don't** use `border-radius: 8px` on `Primary Button` components; always use `9999px`.
-   **Don't** introduce additional accent colors beyond `accent-lavender`, `accent-lime`, `accent-maroon`, `accent-forest`, `accent-indigo`, and `accent-orchid`.
-   **Don't** use `text-primary` (`#1e2330`) on `accent-lavender` (`#e9c0e9`) for large blocks of text; its `9.85:1` contrast is sufficient for headings but not ideal for long-form content.
-   **Don't** use `text-inverse` (`#f3f3f1`) on `background-dark` (`#1e2330`) for primary navigation links; use `text-inverse-white` (`#ffffff`) for better contrast.

## 8. Responsive Behavior
_Note: breakpoints below are industry-standard recommendations, not measurements from the source. Adjust to the brand's actual media queries when implementing._

-   **Suggested Breakpoints**:
    -   **Mobile Small** (~479px): Single-column layout, reduced typography scale, stacked navigation.
    -   **Mobile Large** (~991px): Navigation may transition to a hamburger menu, cards stack vertically.
    -   **Desktop** (~1280px): Content expands to `1280px` max-width, multi-column layouts.
    -   **Desktop Large** (~1440px): Full `1440px` max-width for main content, more generous spacing.
    -   **Desktop XL** (~1920px): Further content expansion or increased side padding.

-   **Touch Targets**:
    -   Interactive elements like buttons and links should have a minimum tap area of `44px` by `44px`.
    -   Maintain a minimum of `8px` spacing between adjacent touch targets to prevent accidental taps.

-   **Collapsing Strategy**:
    -   **Navigation**: The top navigation bar collapses into a hamburger menu on `mobile-large` (~991px) and below.
    -   **Cards**: Multi-column `Card` layouts transition to a single-column stack on `mobile-large` (~991px) and below.
    -   **Typography**: `Display` and `Heading XL` font sizes scale down on `mobile-small` (~479px) to fit smaller viewports.
    -   **Padding**: Section padding reduces from `40px` to `24px` or `16px` on mobile breakpoints.
    -   **Forms**: Input fields maintain full width on mobile, but padding around input groups may decrease.
    -   **Spacing**: Larger spacing values (e.g., `40px`) may be reduced to `24px` or `32px` on mobile to optimize vertical density.

## 9. Agent Prompt Guide

-   **Quick Color Reference**:
    -   primary: `#d2e823`
    -   primary-text: `#1e2330`
    -   primary-hover: `#b8cc1f`
    -   secondary: `#254f1a`
    -   secondary-text: `#f3f3f1`
    -   secondary-hover: `#1e3f15`
    -   ghost: `#1e2330`
    -   ghost-hover: `#676b5f`
    -   background: `#ffffff`
    -   background-light: `#f3f3f1`
    -   background-dark: `#1e2330`
    -   background-maroon: `#780016`
    -   background-indigo: `#061492`
    -   text-primary: `#1e2330`
    -   text-muted: `#676b5f`
    -   text-inverse: `#f3f3f1`
    -   text-inverse-white: `#ffffff`
    -   text-placeholder: `#757575`
    -   accent-lavender: `#e9c0e9`
    -   accent-lime: `#d2e823`
    -   accent-maroon: `#780016`
    -   accent-forest: `#254f1a`
    -   accent-indigo: `#061492`
    -   accent-orchid: `#cc01dd`
    -   border: `#1e2330`
    -   border-light: `rgba(0,0,0,0.1)`

-   **Iteration Guide**:
    1.  Always use `Linksans` as the primary font family for all text elements.
    2.  Ensure all `Primary Button` and `Secondary Button` components have a `border-radius` of `9999px`.
    3.  Apply `padding: 16px 36px` to all `Button` components.
    4.  Utilize the spacing scale `[4, 8, 12, 16, 20, 24, 32, 40]` for all layout and component spacing.
    5.  Default `Card` components should have `background-color: #ffffff`, `border-radius: 64px`, and `box-shadow: rgba(1, 1, 63, 0.1) 0px 2px 19px -4px`.
    6.  Implement a `0.25s ease-out` transition for all interactive element state changes, including hover and focus.
    7.  Ensure `Input` components have a `border-radius: 9999px` and a `3px` `primary` (`#d2e823`) focus ring.
    8.  The top `Navigation Bar` should be sticky with `z-index: 999` and `background-color: #ffffff`.
    9.  Maintain a minimum `44px` touch target size for all interactive elements on mobile.
    10. Verify `text-primary` (`#1e2330`) on `background` (`#ffffff`) achieves `15.69:1` contrast (AAA).
    11. Use `background-maroon` (`#780016`) backgrounds for `Accordion Item` components, paired with `text-inverse-white` (`#ffffff`).
    12. Scale down `Display` and `Heading XL` typography on screens smaller than `479px`.