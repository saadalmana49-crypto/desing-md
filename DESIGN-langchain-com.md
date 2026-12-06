---
name: LangChain
url: https://www.langchain.com
colors:
  background-dark: '#030710'
  background-light: '#f2faff'
  surface-dark: '#0b1018'
  surface-light: '#e5f4ff'
  text-on-dark: '#cce9ff'
  text-on-light: '#030710'
  text-muted: '#8b96a8'
  text-inverse: '#ffffff'
  primary-blue: '#006ddd'
  accent-blue-light: '#7fc8ff'
  border-dark: '#2f4b68'
  border-light: '#e5f4ff'
  focus-ring: 'rgb(255, 255, 255)'
  primary-button-bg: '#e5f4ff'
  primary-button-text: '#030710'
  secondary-button-border: '#2f4b68'
  secondary-button-text: '#cce9ff'
  ghost-button-text: '#cce9ff'
typography:
  display:
    family: 'Twklausanne'
    size: 80px
    weight: 400
    line-height: 1.2
  heading1:
    family: 'Twklausanne'
    size: 64px
    weight: 400
    line-height: 1.2
  heading2:
    family: 'Twklausanne'
    size: 48px
    weight: 400
    line-height: 1.2
  heading3:
    family: 'Twklausanne'
    size: 32px
    weight: 400
    line-height: 1.2
  body:
    family: 'Aeonik'
    size: 16px
    weight: 400
    line-height: 1.5
  small:
    family: 'Aeonik'
    size: 14px
    weight: 400
    line-height: 1.5
  caption:
    family: 'Aeonik'
    size: 13px
    weight: 400
    line-height: 1.5
  code:
    family: 'Aeonik'
    size: 14px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 80]
radius:
  sm: 6px
  md: 16px
  lg: 50px
  full: 999px
elevation:
  card: 'rgba(90, 150, 240, 0.28) 0px 34.1682px 90.4453px -34.1682px'
  card-hover: 'rgba(127, 200, 255, 0.4) 0px 0px 20px 4px'
motion:
  duration-fast: '0.1s'
  duration-base: '0.2s'
  duration-link: '0.3s'
  easing-standard: 'ease-in-out'
components:
  button-primary:
    bg: '{colors.primary-button-bg}'
    text: '{colors.primary-button-text}'
    radius: '{radius.sm}'
    padding: '12px 24px'
  button-secondary:
    bg: 'transparent'
    text: '{colors.secondary-button-text}'
    border: '1px solid {colors.secondary-button-border}'
    radius: '{radius.sm}'
    padding: '12px 24px'
  button-ghost:
    bg: 'transparent'
    text: '{colors.ghost-button-text}'
    padding: '10px 16px'
  card:
    bg: '{colors.surface-dark}'
    radius: '{radius.sm}'
    shadow: '{elevation.card}'
---

# Design System Inspired by LangChain

## 1. Visual Theme & Atmosphere
LangChain presents a sophisticated, dark-mode aesthetic dominated by a deep `#030710` background, creating a sense of technical depth. Bright accents of `#cce9ff` and `#7fc8ff` provide visual contrast, particularly for primary text and interactive elements. The layout features generous use of negative space, allowing the `Twklausanne` display typography to stand out with its wide, modern letterforms for headlines, while the `Aeonik` sans-serif offers readability for body content. Subtle glowing shadows and a sparse, animated dot pattern provide visual interest without distracting from the content.

The brand's atmosphere is one of cutting-edge technology and intelligence, reinforced by abstract, glowing illustrations and diagrams that depict complex AI agent workflows. Motion, driven by GSAP and Lottie, introduces dynamic transitions and subtle animations, such as the `glowIn` keyframe animation and `0.3s` link transitions, enhancing interactivity and giving the interface a responsive, fluid feel. The overall impression is professional, forward-thinking, and deeply technical, leveraging a dark canvas to highlight key information and interactive elements.

**Key Characteristics**
*   Deep dark background `#030710` with light blue accents.
*   Two distinct sans-serif font families: `Twklausanne` for display, `Aeonik` for body.
*   Subtle glowing `box-shadow` effects and inset shadows.
*   Generous `80px` vertical spacing between major sections.
*   Animated background patterns and `GSAP`/`Lottie`-driven illustrations.
*   Interactive elements feature `0.2s` transitions for hover states.
*   Rounded corners with `6px` radius on buttons and cards.

## 2. Color Palette & Roles
LangChain's color palette is primarily dark-themed with strategic use of light blues for emphasis and readability.

*   **Background Dark** (`#030710`) — The dominant background color for the entire website, providing a deep, immersive canvas.
*   **Background Light** (`#f2faff`) — Used for sections that require a lighter contrast, such as customer testimonials or specific content blocks.
*   **Surface Dark** (`#0b1018`) — A slightly lighter shade than the main background, used for cards, containers, and deeper interactive elements on the dark theme.
*   **Surface Light** (`#e5f4ff`) — A very light blue, primarily used as the background for primary call-to-action buttons and light-themed cards.
*   **Text on Dark** (`#cce9ff`) — The primary text color used on dark backgrounds, offering excellent readability with a soft blue tint.
*   **Text on Light** (`#030710`) — The primary text color used on light backgrounds, matching the main dark background for brand consistency.
*   **Text Muted** (`#8b96a8`) — Used for secondary information, captions, and less prominent text, providing subtle contrast on dark surfaces.
*   **Text Inverse** (`#ffffff`) — Pure white, reserved for specific elements like the logo, or text within very dark, high-contrast components.
*   **Primary Blue** (`#006ddd`) — A strong, vibrant blue used for key accents, links, and interactive elements requiring high visibility.
*   **Accent Blue Light** (`#7fc8ff`) — A lighter, brighter blue used for hover states, subtle highlights, and secondary interactive elements.
*   **Border Dark** (`#2f4b68`) — A dark, muted blue used for borders on secondary buttons and structural outlines on dark backgrounds.
*   **Border Light** (`#e5f4ff`) — A light blue border, matching the primary button background, for subtle separation on light surfaces.
*   **Focus Ring** (`rgb(255, 255, 255)`) — A white focus ring for accessibility, ensuring interactive elements are clearly visible when navigated via keyboard.

## 3. Typography Rules
- **Font Family**:
  - Primary Display: 'Twklausanne', sans-serif
  - Primary Body: 'Aeonik', sans-serif
  - Monospace/Code: 'Aeonik', Tahoma, sans-serif

- **Hierarchy**:
  - **Display**: 'Twklausanne' 80px 400 · line-height 1.2 · tracking normal · Used for hero headlines.
  - **H1**: 'Twklausanne' 64px 400 · line-height 1.2 · tracking normal · Main section titles.
  - **H2**: 'Twklausanne' 48px 400 · line-height 1.2 · tracking normal · Sub-section titles.
  - **H3**: 'Twklausanne' 32px 400 · line-height 1.2 · tracking normal · Card titles or prominent subheadings.
  - **Body**: 'Aeonik' 16px 400 · line-height 1.5 · tracking normal · Standard paragraph text.
  - **Small**: 'Aeonik' 14px 400 · line-height 1.5 · tracking normal · Secondary text, descriptions.
  - **Caption**: 'Aeonik' 13px 400 · line-height 1.5 · tracking normal · Fine print, metadata.
  - **Code/Mono**: 'Aeonik' 14px 400 · line-height 1.5 · tracking normal · Code snippets and technical terms.

- **Principles**
  - **Clear Distinction**: 'Twklausanne' is reserved for prominent headings, establishing a strong, modern visual identity.
  - **Readability**: 'Aeonik' ensures high readability for all body and descriptive text across dark and light backgrounds.
  - **Generous Line Height**: A consistent line-height of 1.5 for body text improves legibility, especially on the dark background.
  - **Minimal Weights**: The system primarily uses a 400 (Regular) font weight, relying on size and color for hierarchy rather than varied weights.
  - **Semantic Use**: Code blocks and technical terms consistently use the 'Aeonik' monospace fallback, ensuring technical content is distinct.

## 4. Component Stylings

### Buttons
LangChain buttons feature distinct styles for primary, secondary, and ghost actions, all with subtle transitions and clear interactive states.

#### Primary Button
A prominent call-to-action button with a light blue background and dark text. On hover, it emits a soft blue glow.

```css
.button-primary {
  background-color: var(--color-primary-button-bg, #e5f4ff);
  color: var(--color-primary-button-text, #030710);
  font-family: var(--typography-small-family, 'Aeonik'), sans-serif;
  font-size: 14px;
  font-weight: 400;
  padding: 12px 24px;
  border: 1px solid var(--color-border-light, #e5f4ff);
  border-radius: var(--radius-sm, 6px);
  transition: background-color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease-in-out),
              box-shadow var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease-in-out);
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
}

.button-primary:hover {
  background-color: var(--color-surface-light, #e5f4ff); /* (inferred from screenshot) */
  box-shadow: var(--elevation-card-hover, rgba(127, 200, 255, 0.4) 0px 0px 20px 4px);
}

.button-primary:active {
  background-color: var(--color-surface-light, #e5f4ff); /* (inferred from screenshot) */
  box-shadow: none; /* (inferred from screenshot) */
  transform: translateY(1px); /* (inferred from screenshot) */
}

.button-primary:disabled {
  background-color: var(--color-surface-light, #e5f4ff); /* (inferred from screenshot) */
  color: var(--color-text-muted, #8b96a8); /* (inferred from screenshot) */
  border-color: var(--color-text-muted, #8b96a8); /* (inferred from screenshot) */
  cursor: not-allowed;
  opacity: 0.6; /* (inferred from screenshot) */
}
```

#### Secondary Button
An outlined button with dark blue border and light blue text, used for secondary actions.

```css
.button-secondary {
  background-color: transparent;
  color: var(--color-secondary-button-text, #cce9ff);
  font-family: var(--typography-small-family, 'Aeonik'), sans-serif;
  font-size: 14px;
  font-weight: 400;
  padding: 12px 24px;
  border: 1px solid var(--color-secondary-button-border, #2f4b68);
  border-radius: var(--radius-sm, 6px);
  transition: background-color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease-in-out),
              border-color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease-in-out),
              color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease-in-out);
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
}

.button-secondary:hover {
  background-color: var(--color-border-dark, #2f4b68); /* (inferred from screenshot) */
  border-color: var(--color-accent-blue-light, #7fc8ff); /* (inferred from screenshot) */
  color: var(--color-accent-blue-light, #7fc8ff); /* (inferred from screenshot) */
}

.button-secondary:active {
  background-color: var(--color-border-dark, #2f4b68); /* (inferred from screenshot) */
  border-color: var(--color-accent-blue-light, #7fc8ff); /* (inferred from screenshot) */
  color: var(--color-accent-blue-light, #7fc8ff); /* (inferred from screenshot) */
  transform: translateY(1px); /* (inferred from screenshot) */
}

.button-secondary:disabled {
  background-color: transparent;
  color: var(--color-text-muted, #8b96a8); /* (inferred from screenshot) */
  border-color: var(--color-text-muted, #8b96a8); /* (inferred from screenshot) */
  cursor: not-allowed;
  opacity: 0.6; /* (inferred from screenshot) */
}
```

#### Ghost Button
A text-only button with light blue text, often used within navigation or for less prominent actions.

```css
.button-ghost {
  background-color: transparent;
  color: var(--color-ghost-button-text, #cce9ff);
  font-family: var(--typography-small-family, 'Aeonik'), sans-serif;
  font-size: 14px;
  font-weight: 400;
  padding: 10px 16px;
  border: none;
  border-radius: var(--radius-sm, 6px); /* (inferred from screenshot) */
  transition: color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease-in-out),
              background-color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease-in-out);
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  text-decoration: none;
}

.button-ghost:hover {
  color: var(--color-accent-blue-light, #7fc8ff);
  background-color: rgba(47, 75, 104, 0.2); /* (inferred from screenshot) */
}

.button-ghost:active {
  color: var(--color-accent-blue-light, #7fc8ff);
  background-color: rgba(47, 75, 104, 0.3); /* (inferred from screenshot) */
  transform: translateY(1px); /* (inferred from screenshot) */
}

.button-ghost:disabled {
  color: var(--color-text-muted, #8b96a8); /* (inferred from screenshot) */
  cursor: not-allowed;
  opacity: 0.6; /* (inferred from screenshot) */
}
```

### Cards & Containers
Cards are dark surfaced with a subtle glowing shadow, providing a contained context for content.

#### Standard Card
A dark-themed card with rounded corners and a soft, expansive shadow, often containing illustrations or text blocks. On hover, the shadow intensifies.

```css
.card {
  background-color: var(--color-surface-dark, #0b1018);
  color: var(--color-text-on-dark, #cce9ff);
  border-radius: var(--radius-sm, 6px);
  padding: var(--spacing-40, 40px); /* (inferred from screenshot) */
  box-shadow: var(--elevation-card, rgba(90, 150, 240, 0.28) 0px 34.1682px 90.4453px -34.1682px);
  transition: box-shadow var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease-in-out);
}

.card:hover {
  box-shadow: var(--elevation-card-hover, rgba(127, 200, 255, 0.4) 0px 0px 20px 4px);
}
```

### Inputs & Forms
Form elements are designed for clarity on dark backgrounds, with distinct focus states.

#### Text Input
A dark text input field with light text, featuring a clear white focus ring for accessibility.

```css
.text-input {
  background-color: var(--color-surface-dark, #0b1018); /* (inferred from screenshot) */
  color: var(--color-text-on-dark, #cce9ff);
  font-family: var(--typography-body-family, 'Aeonik'), sans-serif;
  font-size: 16px;
  font-weight: 400;
  padding: 12px 16px; /* (inferred from screenshot) */
  border: 1px solid var(--color-border-dark, #2f4b68); /* (inferred from screenshot) */
  border-radius: var(--radius-sm, 6px);
  transition: border-color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease-in-out),
              box-shadow var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease-in-out);
}

.text-input:focus {
  border-color: var(--color-accent-blue-light, #7fc8ff); /* (inferred from screenshot) */
  outline: 2px solid var(--color-focus-ring, rgb(255, 255, 255));
  outline-offset: 2px;
  box-shadow: 0 0 0 2px var(--color-focus-ring, rgb(255, 255, 255)); /* (inferred from screenshot) */
}

.text-input:disabled {
  background-color: var(--color-surface-dark, #0b1018); /* (inferred from screenshot) */
  color: var(--color-text-muted, #8b96a8);
  border-color: var(--color-text-muted, #8b96a8); /* (inferred from screenshot) */
  cursor: not-allowed;
  opacity: 0.6; /* (inferred from screenshot) */
}
```

#### Form Label
Light blue text for form labels, providing clear context for input fields.

```css
.form-label {
  color: var(--color-text-on-dark, #cce9ff);
  font-family: var(--typography-small-family, 'Aeonik'), sans-serif;
  font-size: 14px;
  font-weight: 400;
  margin-bottom: var(--spacing-8, 8px); /* (inferred from screenshot) */
  display: block;
}
```

#### Checkbox/Radio
A custom checkbox with a subtle transition for its checked state.

```css
.checkbox-field {
  display: inline-flex;
  align-items: center;
  cursor: pointer;
}

.checkbox-input {
  position: absolute;
  opacity: 0;
  width: 0;
  height: 0;
}

.checkbox-custom {
  width: 18px; /* (inferred from screenshot) */
  height: 18px; /* (inferred from screenshot) */
  border: 1px solid var(--color-border-dark, #2f4b68); /* (inferred from screenshot) */
  border-radius: var(--radius-sm, 6px); /* (inferred from screenshot) */
  background-color: var(--color-surface-dark, #0b1018); /* (inferred from screenshot) */
  display: flex;
  align-items: center;
  justify-content: center;
  transition: background-color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease-in-out),
              border-color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease-in-out);
}

.checkbox-input:checked + .checkbox-custom {
  background-color: var(--color-primary-blue, #006ddd); /* (inferred from screenshot) */
  border-color: var(--color-primary-blue, #006ddd); /* (inferred from screenshot) */
}

.checkbox-input:focus + .checkbox-custom {
  outline: 2px solid var(--color-focus-ring, rgb(255, 255, 255));
  outline-offset: 2px;
}

.checkbox-label {
  color: var(--color-text-on-dark, #cce9ff);
  font-family: var(--typography-small-family, 'Aeonik'), sans-serif;
  font-size: 14px;
  font-weight: 400;
  margin-left: var(--spacing-8, 8px); /* (inferred from screenshot) */
}
```

### Navigation
The navigation bar is dark and sleek, with interactive links and a dropdown menu.

#### Top Navigation Bar
A fixed dark navigation bar at the top, providing global access to key sections.

```css
.navbar {
  background-color: var(--color-background-dark, #030710);
  padding: var(--spacing-20, 20px) var(--spacing-40, 40px); /* (inferred from screenshot) */
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: sticky;
  top: 0;
  width: 100%;
  z-index: 6; /* From elevation.zIndexValues */
}
```

#### Navigation Link
Light blue navigation links with a subtle color change on hover.

```css
.nav-link {
  color: var(--color-text-on-dark, #cce9ff);
  font-family: var(--typography-body-family, 'Aeonik'), sans-serif;
  font-size: 16px;
  font-weight: 400;
  text-decoration: none;
  padding: var(--spacing-8, 8px) var(--spacing-12, 12px); /* (inferred from screenshot) */
  transition: color var(--motion-duration-base, 0.2s) var(--motion-easing-standard, ease-in-out);
}

.nav-link:hover {
  color: var(--color-accent-blue-light, #7fc8ff);
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--color-accent-blue-light, #7fc8ff); /* (inferred from screenshot) */
  border-bottom: 2px solid var(--color-accent-blue-light, #7fc8ff); /* (inferred from screenshot) */
}
```

#### Dropdown Menu
A dark-themed dropdown menu with light text, appearing on hover or click.

```css
.dropdown-menu {
  background-color: var(--color-surface-dark, #0b1018);
  border-radius: var(--radius-sm, 6px);
  padding: var(--spacing-16, 16px); /* (inferred from screenshot) */
  box-shadow: var(--elevation-card, rgba(90, 150, 240, 0.28) 0px 34.1682px 90.4453px -34.1682px); /* (inferred from screenshot) */
  position: absolute;
  top: 100%;
  left: 0;
  min-width: 200px; /* (inferred from screenshot) */
  display: none; /* Controlled by JS for interaction */
  z-index: 10; /* (inferred from screenshot) */
}

.dropdown-menu.open {
  display: block;
}

.dropdown-item {
  color: var(--color-text-on-dark, #cce9ff);
  font-family: var(--typography-small-family, 'Aeonik'), sans-serif;
  font-size: 14px;
  font-weight: 400;
  padding: var(--spacing-8, 8px) var(--spacing-12, 12px); /* (inferred from screenshot) */
  text-decoration: none;
  display: block;
  transition: background-color var(--motion-duration-fast, 0.1s) var(--motion-easing-standard, ease-in-out),
              color var(--motion-duration-fast, 0.1s) var(--motion-easing-standard, ease-in-out);
  border-radius: var(--radius-sm, 6px); /* (inferred from screenshot) */
}

.dropdown-item:hover {
  background-color: var(--color-border-dark, #2f4b68); /* (inferred from screenshot) */
  color: var(--color-accent-blue-light, #7fc8ff); /* (inferred from screenshot) */
}
```

### Links
Standard and secondary links with clear hover states.

#### Standard Link
Default text links, typically light blue, with a subtle color change on hover.

```css
.link {
  color: var(--color-accent-blue-light, #7fc8ff);
  text-decoration: none;
  transition: color var(--motion-duration-link, 0.3s) var(--motion-easing-standard, ease-in-out);
}

.link:hover {
  color: var(--color-primary-blue, #006ddd); /* (inferred from screenshot) */
  text-decoration: underline; /* (inferred from screenshot) */
}

.link:visited {
  color: var(--color-accent-blue-light, #7fc8ff); /* (inferred from screenshot) */
}
```

#### Secondary Link
Muted text links, often used for "Read more" or supporting content, with a subtle hover effect.

```css
.link-secondary {
  color: var(--color-text-muted, #8b96a8);
  text-decoration: none;
  font-family: var(--typography-small-family, 'Aeonik'), sans-serif;
  font-size: 14px;
  font-weight: 400;
  transition: color var(--motion-duration-link, 0.3s) var(--motion-easing-standard, ease-in-out);
}

.link-secondary:hover {
  color: var(--color-accent-blue-light, #7fc8ff); /* (inferred from screenshot) */
  text-decoration: underline; /* (inferred from screenshot) */
}

.link-secondary:visited {
  color: var(--color-text-muted, #8b96a8); /* (inferred from screenshot) */
}
```

### Badges
(none observed in source)

## 5. Layout Principles
- **Spacing System**: LangChain utilizes a modular spacing system based on a 4px base unit, providing a consistent rhythm throughout the interface.
  - Base 4px → `[0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 80]`
  - Usage Context:
    - `4px`: Smallest inline element spacing, icon-to-text.
    - `8px`: Small component internal padding, list item spacing.
    - `12px`: Button padding, input vertical padding.
    - `16px`: Input horizontal padding, card internal spacing.
    - `20px`: Navbar vertical padding, small section gaps.
    - `24px`: Component-to-component spacing, larger button padding.
    - `32px`: Card-to-card spacing, minor section breaks.
    - `40px`: Major component padding, medium section breaks.
    - `48px`: Large section padding, prominent vertical spacing.
    - `80px`: Hero section padding, significant content separation.

- **Grid & Container**:
  - Max Width: 1280px (inferred from screenshot)
  - Columns: 12 (inferred from screenshot)
  - Gutter: 24px (inferred from screenshot)
  - Section Padding: 80px vertical, 40px horizontal (inferred from screenshot)

- **Whitespace Philosophy**: LangChain employs generous dark whitespace to create a sense of spaciousness and focus. Content blocks are often isolated by significant padding, especially `80px` vertical spacing, which allows key information and illustrations to breathe and stand out against the deep background. This minimal density enhances the perception of a premium, high-tech product.

- **Border Radius Scale**:
  - `sm`: 6px — Used for buttons, input fields, and smaller interactive elements.
  - `md`: 16px — Applied to cards and larger containers for a softer, modern edge.
  - `lg`: 50px — Used for more prominent, rounded elements or specific design accents.
  - `full`: 999px — For perfectly circular or pill-shaped components.

## 6. Depth & Elevation
LangChain uses subtle shadow effects and a defined z-index hierarchy to create a sense of depth, with interactive elements appearing to float above the dark background.

- **Background Elements (z--2)**: `none` — Used for large, static background images or decorative patterns that sit far behind content.
- **Subtle Background (z--1)**: `none` — For background images or elements that are slightly behind the main content flow, like the Newton image.
- **Base Content (z-1)**: `none` — Standard content layers, such as hero linear gradients.
- **Layered Content (z-2)**: `none` — Elements that sit slightly above the base, like logo lists.
- **Card (z-3)**: `rgba(90, 150, 240, 0.28) 0px 34.1682px 90.4453px -34.1682px` — Standard cards and containers, providing a soft glow.
- **Header (z-6)**: `none` — The main navigation header, ensuring it's always visible above page content.
- **Swiper/Carousel (z-7)**: `none` — Interactive carousels or swiper components.
- **Mobile Pillbar (z-20)**: `none` — High-priority mobile navigation elements that need to be on top.

**Shadow Philosophy**: Shadows are primarily used to create a glowing, ethereal effect rather than a harsh, distinct separation. The `rgba(90, 150, 240, 0.28)` shadow on cards suggests a light source from above, while the `rgba(127, 200, 255, 0.4) 0px 0px 20px 4px` hover state on buttons creates an outward glow, reinforcing the high-tech, interactive feel. Inset shadows `rgba(70, 125, 235, 0.1) 0px 0px 90.4453px 0px inset` are used for subtle internal depth on specific components.

## 7. Do's and Don'ts

### Do's
*   **Prioritize Contrast**: Always ensure `#cce9ff` text on `#030710` backgrounds for main content, which achieves a 16.0 ratio and passes AAA.
*   **Use Display Font for Impact**: Reserve 'Twklausanne' for headings (e.g., H1 64px 400) to maintain a strong brand presence.
*   **Maintain Spacing**: Apply `80px` vertical spacing between major sections and `40px` for internal card padding to ensure visual breathing room.
*   **Consistent Button Radius**: Use `6px` border-radius for all Primary and Secondary Buttons to ensure a cohesive interactive element style.
*   **Highlight Interactive Elements**: Apply the `rgba(127, 200, 255, 0.4) 0px 0px 20px 4px` box-shadow on Primary Button `:hover` for clear feedback.
*   **Accessible Focus Rings**: Ensure all interactive inputs and buttons use the `rgb(255, 255, 255)` focus ring for keyboard navigation.
*   **Mute Secondary Text**: Use `#8b96a8` for secondary links or captions to differentiate them from primary content.
*   **Clear Link States**: Implement a `0.3s` color transition for all `.link` elements, changing to `#006ddd` on hover.
*   **Dark Surface Consistency**: Apply `#0b1018` as the background for all `.card` components to maintain the dark theme.
*   **Code Readability**: Use 'Aeonik' 14px 400 with `line-height 1.5` for all code snippets.

### Don'ts
*   **Avoid Low Contrast**: Never use `#8b96a8` text on `#0b1018` surfaces for critical information; their ratio is 3.1 and fails AA.
*   **Mix Font Families in Body**: Do not use 'Twklausanne' for body text; it is reserved for display headings like H1.
*   **Inconsistent Spacing**: Avoid introducing arbitrary spacing values like `10px` or `28px`; stick to the `4px` base scale.
*   **Vary Button Heights**: Do not use custom padding values for buttons; maintain `12px 24px` for Primary and Secondary Buttons.
*   **Omit Hover States**: Do not create buttons or links without a distinct `:hover` style, as this diminishes interactivity.
*   **Unmarked Inferred Colors**: Do not use hex values in component CSS that are not defined in the frontmatter or explicitly marked as `(inferred from screenshot)`.
*   **Flat Cards**: Do not use cards without the `rgba(90, 150, 240, 0.28) 0px 34.1682px 90.4453px -34.1682px` shadow, as it removes the intended depth.
*   **Generic Link Styling**: Do not style standard links with `text-decoration: none` on hover; always add `underline` for clarity.
*   **White on White**: Do not place `#ffffff` text on `#f2faff` backgrounds; their contrast ratio (1.0) is unreadable.
*   **Disrupt Motion**: Avoid overriding the `0.2s` `ease-in-out` transition duration for interactive elements unless a specific, faster interaction is required.

## 8. Responsive Behavior
- **Breakpoints**:
  - **Mobile Small** (~479px): Navigation collapses to a hamburger menu; body text scales down to 14px.
  - **Mobile Large** (~767px): Cards stack vertically; horizontal padding reduces to 24px.
  - **Tablet** (~991px): Grid columns may shift from 3 to 2; display typography scales down.
  - **Desktop** (~992px): Standard desktop layout with 12-column grid and full navigation.
  - **Desktop Large** (~1280px): Content expands to max width, maintaining generous side padding.
  - **Desktop X-Large** (~1440px): Further content expansion with increased whitespace.
  - **Desktop XX-Large** (~1920px): Maximum content width for ultra-wide displays.

- **Touch Targets**:
  - Minimum touch target size for interactive elements (buttons, links) is 44px by 44px (inferred from screenshot).
  - Ensure at least 8px of clear space between adjacent touch targets.

- **Collapsing Strategy**:
  - **Navigation**: The top navigation bar collapses into a hamburger icon at `max-width: 991px`. Primary CTAs may remain visible or shift.
  - **Cards**: Multi-column card layouts transition to a single-column stack on `max-width: 767px` for mobile readability.
  - **Typography**: Display and H1 font sizes scale down progressively on smaller viewports (e.g., H1 64px on desktop to 48px on tablet).
  - **Padding**: Section padding reduces from `80px` vertical to `40px` and horizontal `40px` to `24px` on mobile.
  - **Forms**: Input fields maintain their height but may expand to 100% width on mobile.
  - **Spacing**: Larger spacing values (e.g., `80px`) condense to smaller ones (e.g., `40px`) on mobile to optimize screen real estate.

## 9. Agent Prompt Guide
- **Quick Color Reference**
  - background-dark: `#030710`
  - background-light: `#f2faff`
  - surface-dark: `#0b1018`
  - surface-light: `#e5f4ff`
  - text-on-dark: `#cce9ff`
  - text-on-light: `#030710`
  - text-muted: `#8b96a8`
  - text-inverse: `#ffffff`
  - primary-blue: `#006ddd`
  - accent-blue-light: `#7fc8ff`
  - border-dark: `#2f4b68`
  - border-light: `#e5f4ff`
  - focus-ring: `rgb(255, 255, 255)`
  - primary-button-bg: `#e5f4ff`
  - primary-button-text: `#030710`
  - secondary-button-border: `#2f4b68`
  - secondary-button-text: `#cce9ff`
  - ghost-button-text: `#cce9ff`

- **Iteration Guide**:
  1.  Always use `#e5f4ff` background and `#030710` text for Primary Buttons with `12px 24px` padding.
  2.  Ensure all display-level typography uses the 'Twklausanne' font family at 400 weight.
  3.  Utilize the `4px` spacing base for all layout and component spacing, selecting values from `[0, 4, 8, 12, 16, 20, 24, 32, 40, 48, 80]`.
  4.  Apply a `6px` border-radius to all buttons, input fields, and standard cards.
  5.  Default cards should use `#0b1018` as background and `rgba(90, 150, 240, 0.28) 0px 34.1682px 90.4453px -34.1682px` as shadow.
  6.  All input fields must include a `2px` `rgb(255, 255, 255)` focus ring for accessibility.
  7.  Interactive elements (buttons, links) must have a `0.2s` `ease-in-out` transition for hover states.
  8.  Navigation links should display `#cce9ff` and change to `#7fc8ff` on hover.
  9.  Maintain z-index `6` for the main navigation header to ensure it's always on top.
  10. Implement mobile-first design, collapsing navigation at `max-width: 991px` and stacking cards at `max-width: 767px`.
  11. Ensure `#cce9ff` text on `#030710` background (16.0 ratio) for all primary body text.
  12. Card hover states should apply `rgba(127, 200, 255, 0.4) 0px 0px 20px 4px` for a glowing effect.