---
name: Base44
url: https://base44.com
colors:
  primary: '#3950e6'
  primary-orange: '#ff773c'
  primary-orange-hover: '#ff6a00'
  background-light: '#f9f7f4'
  background-card: '#eeeceb'
  background-dark-section: '#1e1e24'
  background-dark-secondary: '#252525'
  background-dark-tertiary: '#312f2f'
  text-primary: '#1e1e24'
  text-secondary: '#0f0f0f'
  text-inverse: '#ffffff'
  text-muted: '#6d6a67'
  border-light: '#d9d5ce'
typography:
  display:
    family: 'Dazzed'
    size: 94px
    weight: 600
    line-height: 1.2
  h1:
    family: 'Dazzed'
    size: 58px
    weight: 600
    line-height: 1.2
  h2:
    family: 'Dazzed'
    size: 36px
    weight: 600
    line-height: 1.2
  h3:
    family: 'Dazzed'
    size: 24px
    weight: 600
    line-height: 1.2
  body-lg:
    family: 'Dazzed'
    size: 18px
    weight: 400
    line-height: 1.5
  body:
    family: 'Dazzed'
    size: 16px
    weight: 400
    line-height: 1.5
  body-sm:
    family: 'Dazzed'
    size: 15px
    weight: 400
    line-height: 1.5
  caption:
    family: 'Dazzed'
    size: 14px
    weight: 400
    line-height: 1.5
  code:
    family: 'Geist'
    size: 15px
    weight: 400
    line-height: 1.5
spacing:
  base: 4px
  scale: [4, 8, 12, 16, 20, 24, 32]
radius:
  sm: 2px
  md: 8px
  lg: 10px
  full: 9999px
motion:
  duration-base: '200ms'
  easing-standard: 'cubic-bezier(0.25, 1, 0.5, 1)'
  easing-accordion: 'cubic-bezier(0.22,1,0.36,1)'
components:
  button-primary:
    bg: '{colors.primary-orange}'
    text: '{colors.text-secondary}'
    radius: '{radius.md}'
    padding: '12px 24px'
  button-secondary:
    bg: '{colors.background-light}'
    text: '{colors.text-secondary}'
    border: '1px solid {colors.border-light}'
    radius: '{radius.md}'
    padding: '12px 24px'
  card:
    bg: '{colors.background-card}'
    radius: '{radius.md}'
---

# Design System Inspired by Base44

## 1. Visual Theme & Atmosphere
Base44 employs a modern and robust aesthetic, characterized by a light background of `#f9f7f4` subtly textured with a fine dotted grid, providing a sense of structure without being intrusive. Prominent display typography set in 'Dazzed' at 94px with a 600 weight establishes a bold, confident tone. The design leverages generous whitespace, particularly 64px vertical section padding (inferred from screenshot), to create a clean and breathable layout that highlights content. Interactive elements and key calls-to-action are punctuated by vibrant accent colors: a deep blue (`#3950e6`) for links and a striking orange (`#ff773c`) for primary buttons, guiding user attention effectively.

The visual language balances abstract geometric illustrations, such as the blue gear and orange blob, with authentic photography of people, lending both a high-tech and human feel. Navigation and interactive components feature subtle CSS transitions with a `200ms` duration and `cubic-bezier(0.25, 1, 0.5, 1)` easing, enhancing user feedback. The overall impression is one of a sophisticated, high-performance platform that is both powerful and user-friendly, reinforced by a clear information hierarchy and consistent application of an 8px border radius on interactive elements and cards.

**Key Characteristics**
- **Background**: `#f9f7f4` with subtle dotted grid overlay.
- **Typography**: 'Dazzed' font family for all text, 600 weight for headings.
- **Accent Colors**: `#3950e6` (blue) and `#ff773c` (orange) for interaction.
- **Spacing**: Ample whitespace, driven by a 4px base unit.
- **Corners**: Consistent 8px border radius on interactive elements.
- **Motion**: CSS transitions (`200ms` duration) for interactive feedback.
- **Iconography**: Minimalist line icons, often in circular backgrounds.

## 2. Color Palette & Roles
The Base44 color palette is built around a strong contrast between dark text and light backgrounds, punctuated by two vibrant brand accent colors.

- **Primary**
  - **`primary`** (`#3950e6`) — The main brand blue, used for key interactive elements like links, secondary buttons, and subtle highlights.
  - **`primary-orange`** (`#ff773c`) — The primary call-to-action color, applied to prominent buttons and highlighted sections.
  - **`primary-orange-hover`** (`#ff6a00`) — A slightly darker shade of orange, used for the hover state of primary interactive elements.

- **Neutral Scale**
  - **`background-light`** (`#f9f7f4`) — The dominant light background color for the main page content areas.
  - **`background-card`** (`#eeeceb`) — A slightly darker off-white, used for card backgrounds and secondary content blocks.
  - **`background-dark-section`** (`#1e1e24`) — A deep charcoal, serving as a dark background for hero sections or prominent content blocks.
  - **`background-dark-secondary`** (`#252525`) — A slightly lighter dark gray, used for alternative dark background elements.
  - **`background-dark-tertiary`** (`#312f2f`) — A mid-dark gray, used for specific background elements within dark sections.

- **Text Colors**
  - **`text-primary`** (`#1e1e24`) — The primary dark text color, used for most body copy and headings on light backgrounds.
  - **`text-secondary`** (`#0f0f0f`) — A slightly darker black, often used for more prominent text, such as button labels and some headings.
  - **`text-inverse`** (`#ffffff`) — Pure white, used for text displayed on dark backgrounds to ensure high contrast.
  - **`text-muted`** (`#6d6a67`) — A mid-gray, used for secondary information, captions, and muted text elements.

- **Surface & Borders**
  - **`border-light`** (`#d9d5ce`) — A subtle light gray-beige, used for borders on form fields, cards, and secondary buttons.

## 3. Typography Rules
- **Font Family**: The primary typeface across Base44 is 'Dazzed', providing a consistent and modern aesthetic. For code snippets and monospaced content, 'Geist' is utilized to maintain clarity and distinction.
  - Primary: 'Dazzed', system-ui, sans-serif
  - Monospace: 'Geist', monospace

- **Hierarchy**:
  - **Display**: `Dazzed` `94px` `600` · line-height `1.2` · tracking `none` · Used for prominent hero headlines.
  - **H1**: `Dazzed` `58px` `600` · line-height `1.2` · tracking `none` · Main section titles.
  - **H2**: `Dazzed` `36px` `600` · line-height `1.2` · tracking `none` · Sub-section titles and prominent feature headings.
  - **H3**: `Dazzed` `24px` `600` · line-height `1.2` · tracking `none` · Card titles and smaller content headings.
  - **Body Large**: `Dazzed` `18px` `400` · line-height `1.5` · tracking `none` · Used for emphasized body text or lead paragraphs.
  - **Body**: `Dazzed` `16px` `400` · line-height `1.5` · tracking `none` · Standard paragraph text and general content.
  - **Body Small**: `Dazzed` `15px` `400` · line-height `1.5` · tracking `none` · Used for denser body text or specific list items.
  - **Caption**: `Dazzed` `14px` `400` · line-height `1.5` · tracking `none` · Small print, metadata, and secondary notes.
  - **Code/Mono**: `Geist` `15px` `400` · line-height `1.5` · tracking `none` · For code blocks and technical snippets.

- **Principles**
  - **Clarity through Contrast**: Headings use a bold 600 weight against light backgrounds, ensuring immediate readability.
  - **Consistent Line Height**: A tight 1.2 line height for headings and a more generous 1.5 for body text optimizes readability across different text scales.
  - **Hierarchy with Scale**: A clear progression of font sizes from 94px display to 14px captions establishes a strong visual hierarchy.
  - **Monospace for Distinction**: 'Geist' is reserved for code, providing a clear visual cue for technical content.

## 4. Component Stylings

### Buttons
Base44 buttons are designed for clear action and visual feedback, featuring consistent 8px rounded corners and smooth `200ms` transitions.

#### Primary Button
A prominent call-to-action button with a vibrant orange background and dark text. On hover, the background subtly darkens, and when active, it provides a slight visual press effect.

```css
.button-primary {
  background-color: var(--color-primary-orange, #ff773c);
  color: var(--color-text-secondary, #0f0f0f);
  font-family: 'Dazzed', system-ui, sans-serif;
  font-size: 16px;
  font-weight: 500;
  padding: 12px 24px; /* inferred from screenshot */
  border: none;
  border-radius: var(--radius-md, 8px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.25, 1, 0.5, 1));
}

.button-primary:hover {
  background-color: var(--color-primary-orange-hover, #ff6a00);
}

.button-primary:active {
  background-color: var(--color-primary-orange-hover, #ff6a00); /* inferred from screenshot */
  transform: translateY(1px); /* inferred from screenshot */
}

.button-primary:disabled {
  opacity: 0.5; /* extracted from pseudoStates.disabled */
  cursor: not-allowed; /* extracted from pseudoStates.disabled */
}
```

#### Secondary Button
A lighter button for less emphasized actions, featuring a light background, dark text, and a subtle border.

```css
.button-secondary {
  background-color: var(--color-background-light, #f9f7f4);
  color: var(--color-text-secondary, #0f0f0f);
  font-family: 'Dazzed', system-ui, sans-serif;
  font-size: 16px;
  font-weight: 500;
  padding: 12px 24px; /* inferred from screenshot */
  border: 1px solid var(--color-border-light, #d9d5ce);
  border-radius: var(--radius-md, 8px);
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.25, 1, 0.5, 1)), border-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.25, 1, 0.5, 1));
}

.button-secondary:hover {
  background-color: var(--color-background-card, #eeeceb); /* inferred from screenshot */
  border-color: var(--color-text-muted, #6d6a67); /* inferred from screenshot */
}

.button-secondary:active {
  background-color: var(--color-background-card, #eeeceb); /* inferred from screenshot */
  transform: translateY(1px); /* inferred from screenshot */
}

.button-secondary:disabled {
  opacity: 0.5; /* extracted from pseudoStates.disabled */
  cursor: not-allowed; /* extracted from pseudoStates.disabled */
}
```

#### Ghost Button
A text-only button used for tertiary actions or navigation, with transparent background.

```css
.button-ghost {
  background-color: transparent;
  color: var(--color-text-primary, #1e1e24);
  font-family: 'Dazzed', system-ui, sans-serif;
  font-size: 16px;
  font-weight: 500;
  padding: 8px 16px; /* inferred from screenshot */
  border: none;
  border-radius: var(--radius-md, 8px);
  cursor: pointer;
  transition: color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.25, 1, 0.5, 1));
}

.button-ghost:hover {
  color: var(--color-primary, #3950e6); /* inferred from screenshot */
  text-decoration: underline; /* inferred from screenshot */
}

.button-ghost:active {
  color: var(--color-primary, #3950e6); /* inferred from screenshot */
  transform: translateY(1px); /* inferred from screenshot */
}

.button-ghost:disabled {
  opacity: 0.5; /* extracted from pseudoStates.disabled */
  cursor: not-allowed; /* extracted from pseudoStates.disabled */
}
```

### Cards & Containers
Cards on Base44 provide structured content blocks with a subtle background and rounded corners, offering a clean separation of information.

#### Standard Card
A light background card used for features, testimonials, or content grouping, featuring 8px rounded corners.

```css
.card-standard {
  background-color: var(--color-background-card, #eeeceb);
  color: var(--color-text-primary, #1e1e24);
  padding: 32px; /* inferred from screenshot */
  border: none;
  border-radius: var(--radius-md, 8px);
  transition: transform var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.25, 1, 0.5, 1));
}

.card-standard:hover {
  transform: translateY(-2px); /* inferred from screenshot */
}
```

#### Dark Card
A card variant with a dark background, typically used within dark sections to maintain visual consistency.

```css
.card-dark {
  background-color: var(--color-background-dark-section, #1e1e24);
  color: var(--color-text-inverse, #ffffff);
  padding: 32px; /* inferred from screenshot */
  border: none;
  border-radius: var(--radius-md, 8px);
  transition: transform var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.25, 1, 0.5, 1));
}

.card-dark:hover {
  transform: translateY(-2px); /* inferred from screenshot */
}
```

### Inputs & Forms
Form elements are clean and functional, with clear states for focus and disability.

#### Text Input
A standard text input field with a light background, subtle border, and 8px rounded corners.

```css
.input-text {
  background-color: var(--color-background-light, #f9f7f4);
  color: var(--color-text-primary, #1e1e24);
  font-family: 'Dazzed', system-ui, sans-serif;
  font-size: 16px;
  font-weight: 400;
  padding: 12px 16px; /* inferred from screenshot */
  border: 1px solid var(--color-border-light, #d9d5ce);
  border-radius: var(--radius-md, 8px);
  transition: border-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.25, 1, 0.5, 1));
}

.input-text:focus {
  outline: 2px solid var(--color-primary, #3950e6); /* inferred from screenshot */
  outline-offset: 2px; /* extracted from pseudoStates.focus */
  border-color: var(--color-primary, #3950e6); /* inferred from screenshot */
}

.input-text:disabled {
  opacity: 0.5; /* extracted from pseudoStates.disabled */
  cursor: not-allowed; /* extracted from pseudoStates.disabled */
  background-color: var(--color-background-card, #eeeceb); /* inferred from screenshot */
}
```

#### Form Label
Labels for form fields, using the primary text color.

```css
.form-label {
  color: var(--color-text-primary, #1e1e24);
  font-family: 'Dazzed', system-ui, sans-serif;
  font-size: 16px;
  font-weight: 500;
  margin-bottom: var(--spacing-8, 8px); /* inferred from screenshot */
}
```

#### Checkbox/Radio
Basic checkbox/radio styling (not explicitly visible in screenshots, inferred basic).

```css
.input-checkbox,
.input-radio {
  appearance: none;
  width: 20px; /* inferred from screenshot */
  height: 20px; /* inferred from screenshot */
  border: 1px solid var(--color-border-light, #d9d5ce);
  border-radius: var(--radius-sm, 2px);
  background-color: var(--color-background-light, #f9f7f4);
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.25, 1, 0.5, 1)), border-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.25, 1, 0.5, 1));
}

.input-radio {
  border-radius: var(--radius-full, 9999px);
}

.input-checkbox:checked,
.input-radio:checked {
  background-color: var(--color-primary, #3950e6); /* inferred from screenshot */
  border-color: var(--color-primary, #3950e6); /* inferred from screenshot */
}

.input-checkbox:focus,
.input-radio:focus {
  outline: 2px solid var(--color-primary, #3950e6); /* inferred from screenshot */
  outline-offset: 2px; /* inferred from screenshot */
}

.input-checkbox:disabled,
.input-radio:disabled {
  opacity: 0.5; /* extracted from pseudoStates.disabled */
  cursor: not-allowed; /* extracted from pseudoStates.disabled */
}
```

### Navigation
The navigation system is clear and functional, facilitating easy site exploration.

#### Top Navigation Bar
The main header bar, fixed at the top, provides global navigation and branding.

```css
.nav-top-bar {
  background-color: var(--color-background-light, #f9f7f4);
  color: var(--color-text-primary, #1e1e24);
  padding: 16px 32px; /* inferred from screenshot */
  border-bottom: 1px solid var(--color-border-light, #d9d5ce); /* inferred from screenshot */
  display: flex;
  align-items: center;
  justify-content: space-between;
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 50; /* extracted from elevation.zIndexValues */
}
```

#### Navigation Link
Individual links within the navigation, offering clear hover states.

```css
.nav-link {
  color: var(--color-text-primary, #1e1e24);
  font-family: 'Dazzed', system-ui, sans-serif;
  font-size: 16px;
  font-weight: 500;
  text-decoration: none;
  padding: 8px 12px; /* inferred from screenshot */
  border-radius: var(--radius-md, 8px); /* inferred from screenshot */
  transition: color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.25, 1, 0.5, 1)), background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.25, 1, 0.5, 1));
}

.nav-link:hover {
  color: var(--color-primary, #3950e6); /* inferred from screenshot */
  background-color: var(--color-background-card, #eeeceb); /* inferred from screenshot */
}

.nav-link.active,
.nav-link[aria-current="page"] {
  color: var(--color-primary, #3950e6); /* inferred from screenshot */
  font-weight: 600; /* inferred from screenshot */
}

.nav-link:visited {
  color: var(--color-text-primary, #1e1e24); /* inferred from screenshot */
}
```

#### Dropdown Menu
(None explicitly observed in source, providing a basic inferred structure)

```css
.dropdown-menu {
  background-color: var(--color-background-light, #f9f7f4);
  border: 1px solid var(--color-border-light, #d9d5ce);
  border-radius: var(--radius-md, 8px);
  padding: 8px 0;
  box-shadow: 0px 4px 8px rgba(0, 0, 0, 0.1); /* inferred from screenshot */
  position: absolute;
  z-index: 40; /* extracted from elevation.zIndexValues */
  min-width: 180px; /* inferred from screenshot */
  transition: opacity var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.25, 1, 0.5, 1)), transform var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.25, 1, 0.5, 1));
}

.dropdown-menu-item {
  color: var(--color-text-primary, #1e1e24);
  font-family: 'Dazzed', system-ui, sans-serif;
  font-size: 16px;
  font-weight: 400;
  padding: 10px 16px;
  text-decoration: none;
  display: block;
  cursor: pointer;
  transition: background-color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.25, 1, 0.5, 1));
}

.dropdown-menu-item:hover {
  background-color: var(--color-background-card, #eeeceb);
  color: var(--color-primary, #3950e6); /* inferred from screenshot */
}
```

### Links
Links are clearly distinguishable and provide visual feedback on interaction.

#### Standard Link
A default link style for inline text, using the brand blue and an underline.

```css
.link-standard {
  color: var(--color-primary, #3950e6);
  text-decoration: underline;
  font-family: 'Dazzed', system-ui, sans-serif;
  font-size: 16px;
  font-weight: 400;
  transition: color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.25, 1, 0.5, 1));
}

.link-standard:hover {
  color: var(--color-text-muted, #6d6a67); /* extracted from pseudoStates.hover */
}

.link-standard:visited {
  color: var(--color-primary, #3950e6); /* inferred from screenshot */
}
```

#### Secondary Link
A link style for less emphasized actions, typically dark text with a subtle underline.

```css
.link-secondary {
  color: var(--color-text-primary, #1e1e24);
  text-decoration: underline;
  font-family: 'Dazzed', system-ui, sans-serif;
  font-size: 16px;
  font-weight: 400;
  transition: color var(--motion-duration-base, 200ms) var(--motion-easing-standard, cubic-bezier(0.25, 1, 0.5, 1));
}

.link-secondary:hover {
  color: var(--color-primary-orange, #ff773c); /* inferred from screenshot */
}

.link-secondary:visited {
  color: var(--color-text-primary, #1e1e24); /* inferred from screenshot */
}
```

### Badges
(none observed in source)

## 5. Layout Principles
Base44 uses a structured and spacious layout to enhance readability and user experience.

- **Spacing System**: The design system is built on a `4px` base unit, creating a consistent and harmonious rhythm across the interface.
  - Scale: `[4, 8, 12, 16, 20, 24, 32]`
  - Usage Context:
    - `4px`: Smallest inline element spacing, icon-to-text.
    - `8px`: Default padding for small components, list item spacing.
    - `12px`: Padding for buttons, input field inner spacing.
    - `16px`: Component-to-component spacing, card inner padding.
    - `20px`: Vertical spacing between form elements.
    - `24px`: Horizontal spacing between major grid items, section internal padding.
    - `32px`: Larger component spacing, card outer margins, section vertical padding.

- **Grid & Container**:
  The layout is designed for wide screens, providing ample space for content.
  - Max Width: `1440px` (inferred from viewport)
  - Columns: `12` (inferred from screenshot)
  - Gutter: `24px` (inferred from screenshot)
  - Section Padding: `64px` vertical, `32px` horizontal (inferred from screenshot)

- **Whitespace Philosophy**: Base44 embraces a generous whitespace philosophy, particularly around major content blocks and headings. This approach creates a sense of calm and focus, allowing the user to easily digest information without feeling overwhelmed. Large margins and padding values, often multiples of `32px` or `64px` (inferred from screenshot), are strategically used to delineate sections and emphasize key messages.

- **Border Radius Scale**: A small, consistent set of border radii is applied across interactive elements and containers.
  - `sm`: `2px` — Minimal rounding for subtle details.
  - `md`: `8px` — Standard rounded corners for buttons, inputs, and cards.
  - `lg`: `10px` — Slightly more pronounced rounding for specific containers.
  - `full`: `9999px` — Used for fully circular elements like avatars or certain icons.

## 6. Depth & Elevation
Base44 primarily relies on flat design principles with minimal use of shadows. Elevation is primarily managed through z-index values to control stacking order for interactive and overlay elements.

- **Flat (z-0)**: No explicit shadow — Default state for most static content, cards, and backgrounds.
- **Interactive (z-10)**: `z-index: 10` — Used for elements that layer slightly above the main content, such as certain interactive components or dropdown triggers.
- **Tooltip/Dropdown (z-20)**: `z-index: 20` — For small overlays like tooltips or simple dropdown menus that need to appear above interactive elements.
- **Overlay (z-40)**: `z-index: 40` — Utilized for more significant overlays, such as complex dropdowns or small modals.
- **Header/Modal (z-50)**: `z-index: 50` — Reserved for fixed headers and full-screen modal dialogs, ensuring they are always on top.

**Shadow Philosophy**: The design system avoids heavy, distracting shadows, opting for a clean, almost flat aesthetic. When depth is required, it is subtly implied through border changes or slight `transform` effects on hover, rather than explicit `box-shadow` properties (no shadows were extracted from the source). The primary method for establishing visual hierarchy in the Z-axis is through explicit `z-index` values for stacking contexts.

## 7. Do's and Don'ts

### Do's
- **Do** use `Dazzed` `94px` `600` with `1.2` line height for main hero headlines.
- **Do** ensure primary body text (`#1e1e24`) on `#ffffff` backgrounds maintains a 16.58 contrast ratio, passing AAA.
- **Do** apply `8px` border radius (`{radius.md}`) consistently to all buttons, input fields, and standard cards.
- **Do** use `12px` vertical and `24px` horizontal padding for primary and secondary buttons.
- **Do** use `primary-orange` (`#ff773c`) exclusively for primary calls-to-action to maintain focus.
- **Do** use `primary` (`#3950e6`) for standard links and secondary interactive elements.
- **Do** ensure `text-muted` (`#6d6a67`) on `background-card` (`#eeeceb`) achieves a 4.56 contrast ratio, passing AA.
- **Do** use `200ms` `cubic-bezier(0.25, 1, 0.5, 1)` transitions for all interactive element state changes.
- **Do** provide at least `32px` of vertical spacing between major content blocks on `background-light` (`#f9f7f4`).
- **Do** use `text-secondary` (`#0f0f0f`) for button labels on `primary-orange` (`#ff773c`) buttons.

### Don'ts
- **Don't** use `text-muted` (`#6d6a67`) for critical information on `background-card` (`#eeeceb`) as it only passes AA contrast.
- **Don't** introduce new font families; stick to 'Dazzed' for text and 'Geist' for code.
- **Don't** use `primary-orange` (`#ff773c`) for regular body text; it is reserved for high-impact CTAs.
- **Don't** vary button heights; maintain consistent `12px` vertical padding for primary and secondary buttons.
- **Don't** use `text-inverse` (`#ffffff`) on `background-light` (`#f9f7f4`); it will have insufficient contrast.
- **Don't** apply `border-radius: 2px` (`{radius.sm}`) to large cards; reserve it for subtle details.
- **Don't** use `15px` (`{typography.body-sm.size}`) for primary body text; use `16px` (`{typography.body.size}`).
- **Don't** use arbitrary spacing values; adhere strictly to the `4px` base spacing scale.
- **Don't** use `transform: translateY(-1px)` on `card-standard` hover if it conflicts with other motion principles.
- **Don't** use `background-dark-section` (`#1e1e24`) for text on `primary-orange-hover` (`#ff6a00`); the 5.78 ratio passes AA but is less vibrant.

## 8. Responsive Behavior
Note: breakpoints below are extracted from the source CSS.

- **Suggested Breakpoints**:
  - **Mobile Small** (~639px): Content stacks vertically, typography scales down, navigation collapses to hamburger.
  - **Mobile Large** (~767px): Minor layout adjustments, increased padding, some elements may begin to align side-by-side.
  - **Tablet** (~1023px): Two-column layouts become common, navigation may expand to show more links.
  - **Desktop** (~1440px): Full desktop layout, multi-column grids, expanded navigation.
  - **Desktop Large** (~1919px): Optimized for large monitors, wider content areas, increased whitespace.
  - **Desktop XL** (1920px+): Max content width applied, further whitespace for ultra-wide displays.

- **Touch Targets**:
  - Minimum touch target size for interactive elements is `44px` by `44px` (inferred from screenshot).
  - Maintain a minimum of `8px` (`{spacing.8}`) clear space around all touch targets.

- **Collapsing Strategy**:
  - **Navigation**: Top navigation links collapse into a hamburger menu at `max-width: 767px`.
  - **Cards**: Multi-column card layouts stack vertically on `max-width: 767px` to optimize for smaller screens.
  - **Typography**: Display and heading font sizes scale down significantly on `max-width: 767px` to fit screen width.
  - **Padding**: Horizontal section padding reduces from `32px` to `16px` on `max-width: 767px`.
  - **Forms**: Form inputs maintain full width on mobile, with labels stacked above fields.
  - **Spacing**: Vertical spacing between sections may be slightly reduced on `max-width: 767px` to conserve screen real estate.

## 9. Agent Prompt Guide
- **Quick Color Reference**
  - `primary`: `#3950e6`
  - `primary-orange`: `#ff773c`
  - `primary-orange-hover`: `#ff6a00`
  - `background-light`: `#f9f7f4`
  - `background-card`: `#eeeceb`
  - `background-dark-section`: `#1e1e24`
  - `background-dark-secondary`: `#252525`
  - `background-dark-tertiary`: `#312f2f`
  - `text-primary`: `#1e1e24`
  - `text-secondary`: `#0f0f0f`
  - `text-inverse`: `#ffffff`
  - `text-muted`: `#6d6a67`
  - `border-light`: `#d9d5ce`

- **Iteration Guide**:
  1. Always use `primary-orange` (`#ff773c`) for main calls-to-action, with `text-secondary` (`#0f0f0f`) text.
  2. Ensure all buttons and inputs have `8px` (`{radius.md}`) border radius.
  3. Apply `12px` vertical and `24px` horizontal padding to primary and secondary buttons.
  4. Use `Dazzed` `94px` `600` for display headlines and `Dazzed` `16px` `400` for body text.
  5. Implement a `4px` base spacing system, using values from the `[4, 8, 12, 16, 20, 24, 32]` scale.
  6. All interactive elements must include a `200ms` `cubic-bezier(0.25, 1, 0.5, 1)` transition for hover/focus states.
  7. Text inputs should have a `1px` solid `border-light` (`#d9d5ce`) border and a `primary` (`#3950e6`) focus ring with `2px` offset.
  8. Navigation links should change `color` to `primary` (`#3950e6`) on hover and have an `active` state with `font-weight: 600`.
  9. Cards should use `background-card` (`#eeeceb`) and `8px` (`{radius.md}`) border radius, with a subtle `translateY(-2px)` on hover.
  10. Ensure text `text-primary` (`#1e1e24`) on `background-light` (`#f9f7f4`) always passes AAA contrast.
  11. Implement responsive stacking for multi-column layouts and navigation collapse at `max-width: 767px`.
  12. Use `z-index: 50` for fixed headers and full-screen modals to ensure top-level visibility.