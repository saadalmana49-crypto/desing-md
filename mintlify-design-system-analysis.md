# Mintlify Design System Analysis

> Source: https://mintlify.com/  
> Measured: May 16, 2026  
> Analysis by DesignMD

---

## 1. Visual Theme & Atmosphere
Mintlify's design system is characterized by its expansive use of whitespace and a focus on high-readability typography, creating an atmosphere that is both professional and serene. The aesthetic is driven by a strict, high-contrast palette of black and white, punctuated by a vibrant mint green accent (`--color-brand`). This gives the interface a sharp, technical feel, which is softened by universally rounded corners, with primary calls-to-action and inputs taking on a full "pill" shape using a `9999px` border radius. The layout feels exceptionally open and structured, using a consistent 4px-based spacing scale to ensure rhythm and balance.

The visual identity is further defined by its unique illustrative style. The hero section features a painterly, almost Ghibli-esque cloudscape, eschewing typical corporate vector graphics for something more artistic and aspirational. This softness is contrasted with sharp, geometric, line-based iconography used throughout the UI. Subtle motion is present through CSS transitions and keyframe animations like `scaleIn` and `enter`, providing gentle feedback on interaction without being distracting. The signature element is the combination of the bold, 58px `Inter` display headings, the pill-shaped buttons, and the vast negative space, which together project confidence and clarity.

### Key Characteristics
*   **Typography-centric:** A clear hierarchy led by large `Inter` headings (up to 58px at 600 weight) establishes a strong, readable structure.
*   **High Contrast & Minimal Palette:** Primarily uses `#000000` text on `#ffffff` backgrounds (and the inverse for dark mode), with a single, vibrant mint green (`#18e299` in dark mode) for all interactive accents.
*   **Pill-Shaped Elements:** Key interactive elements like buttons and form inputs are distinguished by a fully rounded `9999px` border-radius.
*   **Expansive Whitespace:** A generous spacing system based on a 4px grid (`16px`, `24px`, `64px`, `96px`) is used to de-clutter the interface and focus attention.
*   **Painterly Illustrations:** Unique, stylized illustrations provide a soft, creative counterpoint to the otherwise sharp and technical UI.
*   **Geometric Line Icons:** Iconography is consistently monochrome, geometric, and uses a light, uniform stroke weight.
*   **Subtle Animation:** Uses simple CSS transitions (`0.2s` - `0.3s`) and keyframe animations for non-intrusive feedback on hover and focus states.

## 2. Color Palette & Roles
The color system is built around CSS variables, enabling distinct light and dark themes. The core is a high-contrast monochrome scale accented by a single brand color.

### Primary
*   **Brand Green (`var(--color-brand)`)** — Used for interactive elements like link hovers, focus rings, and key accents. It's a vibrant mint green (`#18e299`) in dark mode and a more subdued green (inferred as `#1ba673`) in light mode.
*   **Primary UI (`#000000`)** — The primary color for text and the background of primary buttons in the light theme.

### Neutral Scale
*   **Text Main (`var(--color-text-main)`)** — `#000000` in light mode, `#ffffff` in dark mode. Used for all primary body copy and headings.
*   **Text Inverse (`var(--color-text-invert)`)** — `#ffffff` in light mode, `#08090a` in dark mode. Used for text on dark/light backgrounds, respectively.
*   **Text Soft (`var(--color-text-soft)`)** — `rgba(255,255,255,.7)` in dark mode. A slightly muted text color for secondary information or descriptions.
*   **Text Muted (`var(--color-muted)`)** — `rgba(255,255,255,.5)` in dark mode. Used for tertiary text, placeholders, and disabled states.

### Surface & Borders
*   **Background Main (`var(--color-background-main)`)** — The primary page background. `#ffffff` in light mode, `#08090a` in dark mode.
*   **Background Soft (`var(--color-background-soft)`)** — `rgba(255,255,255,.05)` in dark mode. A very subtle fill for hover states on transparent elements.
*   **Border Solid (`var(--color-border-solid)`)** — The primary border color. `#000000` in light mode, `#ffffff` in dark mode.
*   **Border Soft (`var(--color-border-soft)`)** — `rgba(255,255,255,.15)` in dark mode. A lighter border for secondary containers.

## 3. Typography Rules
The typographic system is built exclusively on the `Inter` font family, creating a consistent and highly legible user experience. `Geist Mono` is used for code snippets.

*   **Font Family**:
    *   **Primary**: `Inter`, `ui-sans-serif`, `system-ui`, `-apple-system`, `BlinkMacSystemFont`, `"Segoe UI"`, `Roboto`, `"Helvetica Neue"`, `Arial`, `"Noto Sans"`, `sans-serif`
    *   **Monospace**: `Geist Mono`, `ui-monospace`, `SFMono-Regular`, `Menlo`, `Monaco`, `Consolas`, `"Liberation Mono"`, `"Courier New"`, `monospace`

*   **Hierarchy**:

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Display | Inter | 58px | 600 | 1.2 | -0.02em | Main hero heading. |
| H1 | Inter | 40px | 600 | 1.2 | -0.01em | Primary section titles. |
| H2 | Inter | 24px | 600 | 1.3 | normal | Secondary section titles. |
| H3 | Inter | 20px | 500 | 1.4 | normal | Subsection titles, large card titles. |
| Body Large | Inter | 18px | 400 | 1.5 | normal | Introductory paragraphs. |
| Body | Inter | 16px | 400 | 1.5 | normal | Default text for all paragraphs. |
| Button | Inter | 15px | 500 | 1.0 | normal | Used for all button text. |
| Caption | Inter | 14px | 400 | 1.4 | normal | Helper text, small labels. |
| Badge | Inter | 13px | 500 | 1.2 | 0.01em | Text inside status badges. |
| Code/Mono | Geist Mono | 14px | 400 | 1.5 | normal | Used for all code blocks and inline code. |

*   **Principles**:
    *   **Single Family Focus:** `Inter` is used for everything from massive display titles to tiny captions, creating a unified voice. Weight and size are the sole differentiators.
    *   **High Contrast:** All body text is pure `#000000` on `#ffffff` (or vice-versa), ensuring maximum readability compliant with WCAG AAA standards.
    *   **Generous Line Height:** A line height of 1.5 is standard for body copy, enhancing readability in long-form content.
    *   **Medium Weight for UI:** Interactive elements and UI labels consistently use a `500` font-weight to differentiate them from `400`-weight body content.

## 4. Component Stylings

### Buttons
Buttons are a signature element, defined by their pill shape and clean, high-contrast appearance.

#### Primary Button
Used for the most important calls to action.
```css
.btn-primary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 7px 24px;
  border-radius: 9999px;
  background-color: #000000;
  color: #ffffff;
  font-family: 'Inter', sans-serif;
  font-size: 15px;
  font-weight: 500;
  line-height: 1;
  border: 1px solid transparent;
  cursor: pointer;
  transition: opacity 0.2s ease;
}

.btn-primary:hover {
  opacity: 0.8;
}

.btn-primary:focus-visible {
  outline: 2px solid var(--color-brand);
  outline-offset: 2px;
}
```


<details>
<summary>Secondary Button</summary>

Used for secondary actions, often alongside a primary button.
```css
.btn-secondary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 7px 24px;
  border-radius: 9999px;
  background-color: #ffffff;
  color: #000000;
  font-family: 'Inter', sans-serif;
  font-size: 15px;
  font-weight: 500;
  line-height: 1;
  border: 1px solid #000000;
  cursor: pointer;
  transition: background-color 0.2s ease, color 0.2s ease;
}

.btn-secondary:hover {
  background-color: #f0f0f0; /* A reasonable inference */
}

.btn-secondary:focus-visible {
  outline: 2px solid var(--color-brand);
  outline-offset: 2px;
}
```

</details>

<details>
<summary>Ghost Button</summary>

Used for tertiary actions or navigation links styled as buttons.
```css
.btn-ghost {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 4px 12px;
  border-radius: 9999px;
  background-color: transparent;
  color: #000000;
  font-family: 'Inter', sans-serif;
  font-size: 15px;
  font-weight: 500;
  line-height: 1;
  border: 1px solid transparent;
  cursor: pointer;
  transition: background-color 0.2s ease, color 0.2s ease;
}

.btn-ghost:hover {
  background-color: rgba(0, 0, 0, 0.05);
  color: #000000;
}
```

</details>
### Cards & Containers
Cards are clean and minimal, relying on shadows, borders, and padding for definition.
```css
.card {
  background-color: #ffffff;
  border-radius: 16px;
  padding: 24px;
  border: 1px solid rgba(0, 0, 0, 0.07);
  box-shadow: 0px 2px 4px 0px rgba(0, 0, 0, 0.03);
  transition: box-shadow 0.2s ease, transform 0.2s ease;
}

.card:hover {
  transform: translateY(-2px);
  box-shadow: 0px 4px 8px 0px rgba(0, 0, 0, 0.04);
}
```

### Inputs & Forms
Form inputs follow the same pill-shaped design language as buttons.
```css
.form-label {
  display: block;
  font-family: 'Inter', sans-serif;
  font-size: 14px;
  font-weight: 500;
  margin-bottom: 8px;
  color: #000000;
}

.text-input {
  width: 100%;
  padding: 12px 20px;
  font-family: 'Inter', sans-serif;
  font-size: 16px;
  color: #000000;
  background-color: #ffffff;
  border: 1px solid rgba(0, 0, 0, 0.1);
  border-radius: 9999px;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.text-input::placeholder {
  color: rgba(0, 0, 0, 0.4);
}

.text-input:focus {
  outline: none;
  border-color: var(--color-brand);
  box-shadow: 0 0 0 2px rgba(27, 163, 115, 0.2); /* Inferred focus ring color */
}
```

### Navigation
The main navigation is minimal and sits atop the hero section.
```css
.nav-bar {
  position: sticky;
  top: 0;
  z-index: 50;
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 32px;
  /* Background is often transparent or semi-transparent */
}

.nav-link {
  font-family: 'Inter', sans-serif;
  font-size: 15px;
  font-weight: 500;
  color: #ffffff; /* Typically on a dark hero */
  text-decoration: none;
  padding: 8px 12px;
  border-radius: 9999px;
  transition: background-color 0.2s ease;
}

.nav-link:hover {
  background-color: rgba(255, 255, 255, 0.1);
}
```

### Links
Standard links are unstyled by default, changing color on hover.
```css
a.link {
  color: inherit;
  text-decoration: none;
  border-bottom: 1px solid rgba(0, 0, 0, 0.2);
  transition: color 0.2s ease, border-color 0.2s ease;
}

a.link:hover {
  color: var(--color-brand);
  border-color: var(--color-brand);
}

a.link:focus-visible {
  outline: 2px solid var(--color-brand);
  outline-offset: 2px;
  border-bottom-color: transparent;
}
```

### Badges
Small, pill-shaped elements used for status or categorization.
```css
.badge {
  display: inline-flex;
  align-items: center;
  padding: 2px 10px;
  border-radius: 9999px;
  font-family: 'Inter', sans-serif;
  font-size: 13px;
  font-weight: 500;
  text-transform: uppercase;
  letter-spacing: 0.02em;
}

.badge-info {
  background-color: rgba(27, 163, 115, 0.1); /* Inferred from brand color */
  color: #1ba673;
}
```

## 5. Layout Principles

*   **Spacing System**: The system is based on a 4px base unit. The extracted scale is `0, 4, 8, 12, 16, 24, 32, 48, 64, 96`.
    *   **Usage Context**:
        *   `4px`: Micro-spacing, inside small components.
        *   `8px`: Gaps between text and icons, form label margins.
        *   `12px`: Padding for smaller buttons and badges.
        *   `16px`: Standard paragraph margins, medium component padding.
        *   `24px`: Padding for cards, gaps between feature items.
        *   `32px`: Gaps between major layout sections (e.g. card grid and next heading).
        *   `48px`: Larger gaps for visual separation.
        *   `64px`, `96px`: Vertical spacing between major page sections.

*   **Grid & Container**
    _Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
    *   **Max Width**: 1280px
    *   **Columns**: 12
    *   **Gutter**: 24px
    *   **Section Padding**: 64px vertical, 32px horizontal.

*   **Whitespace Philosophy**: Whitespace is a core design tool, used generously to create focus, improve legibility, and impart a sense of calm and order. Large margins between sections and ample padding within components prevent a cluttered feel, guiding the user's eye naturally through the content hierarchy.

*   **Border Radius Scale**:
    *   `4px`: Used for subtle rounding on elements like image containers inside cards.
    *   `14px`, `16px`, `24px`: Standard radii for cards and larger containers. `16px` is the most common.
    *   `60px`, `33554400` (`9999px`): Used for "pill" or "stadium" shaped elements like buttons, badges, and inputs.

## 6. Depth & Elevation
Elevation is used sparingly and subtly. Shadows are soft and diffuse, creating a gentle sense of layering rather than a heavy, stacked interface. The z-index values are well-defined for specific layering needs.

| Level | Treatment | z-index | Use |
| :--- | :--- | :--- | :--- |
| Flat | `box-shadow: none;` | `auto` | Default state for most elements, body background. |
| Background | `none` | `-1` | Decorative background images or patterns. |
| Card | `box-shadow: 0px 2px 4px 0px rgba(0,0,0,0.03);` | `10` | Default card, interactive panels. |
| Card (Hover) | `box-shadow: 0px 4px 8px 0px rgba(0,0,0,0.04);` | `10` | Hover state for cards to indicate interactivity. |
| Navigation | `none` | `50` | Sticky header to remain above page content. |
| Modal/Dropdown | `box-shadow: 0px 8px 24px rgba(0,0,0,0.1);` | `100` | Modals, dropdown menus, popovers. |

*   **Shadow Philosophy**: The shadow system is designed for subtlety. The default shadow (`0px 2px 4px 0px rgba(0,0,0,0.03)`) is barely perceptible, providing just enough lift to distinguish a card from its background. Shadows become slightly more pronounced on hover to provide clear visual feedback. Heavier shadows are reserved for transient elements like modals that must appear distinctly above all other content.

## 7. Do's and Don'ts

### Do
*   Use `Inter` for all UI and content text.
*   Apply a `9999px` border-radius to all primary and secondary Buttons.
*   Use `var(--color-brand)` exclusively for link hovers and focus outlines.
*   Maintain a minimum of `64px` vertical space between content sections.
*   Use `#000000` for body text on light backgrounds for AAA contrast.
*   Ensure all interactive elements have a visible focus state with a `2px` outline.
*   Use the `16px` border-radius for standard Cards.
*   Keep body text at `16px` with a `1.5` line-height for optimal readability.
*   Use the `500` font-weight for UI text like button labels.
*   Apply the subtle `0px 2px 4px 0px rgba(0,0,0,0.03)` shadow to Cards.

### Don't
*   Introduce new colors to the palette; rely on the established variables.
*   Use sharp `0px` corners on interactive components like Buttons or Inputs.
*   Use custom spacing values; adhere to the `4px` scale (4, 8, 12, 16, etc.).
*   Set body text smaller than `16px` for long-form content.
*   Apply heavy, dark shadows to static elements like Cards.
*   Use brand colors for static headlines or body text.
*   Exceed a `600` font-weight; the system relies on a lighter touch.
*   Place text on the illustrative hero background without a scrim.
*   Forget to provide an accessible label for icon-only buttons.
*   Create buttons with less than `7px` of vertical padding.

## 8. Responsive Behavior
The design's reliance on whitespace and a strong typographic scale allows it to adapt gracefully to smaller viewports.

_Note: The `768px` breakpoint is measured from the source. Others are industry-standard recommendations. Adjust to the brand's actual media queries when implementing._

*   **Breakpoints**:

| Breakpoint Name | Width | Key Changes |
| :--- | :--- | :--- |
| Mobile Small | < 375px | Typography scales down slightly. Horizontal padding reduced to `16px`. |
| Mobile Large | 375px - 767px | Single-column layout. Cards stack vertically. Nav collapses to a hamburger menu. |
| Tablet | 768px - 1023px | Two-column layouts for feature grids. Full navigation bar is visible. |
| Desktop | 1024px - 1279px | Full experience. Max container width may be engaged. |
| Desktop Large | > 1280px | Layout remains centered. Margins and whitespace expand to fill the space. |

*   **Touch Targets**:
    *   Buttons and interactive elements should have a minimum height of 44px.
    *   Ensure at least 8px of space between adjacent touch targets.

*   **Collapsing Strategy**:
    *   **Navigation**: The top navigation links collapse into a hamburger-style menu icon. The primary "Start for free" CTA remains visible.
    *   **Cards**: Multi-column card layouts stack into a single vertical column.
    *   **Typography**: Display (58px) and H1 (40px) font sizes are reduced on mobile to prevent awkward line breaks.
    *   **Padding**: Horizontal section padding is reduced from `32px` to `24px` or `16px` on mobile.
    *   **Forms**: Inputs remain full-width.
    *   **Spacing**: Vertical spacing between sections (`64px`/`96px`) is reduced to `48px` to conserve space.

## 9. Agent Prompt Guide
Use these rules to generate components and layouts that align with the Mintlify design system.

*   **Quick Color Reference**:
    *   `--color-brand`: `#18e299` (dark), `#1ba673` (light) - for interactive states ONLY.
    *   `--color-text-main`: `#000000` (light), `#ffffff` (dark) - for all text.
    *   `--color-background-main`: `#ffffff` (light), `#08090a` (dark) - for page backgrounds.
    *   `--color-border-solid`: `#000000` (light), `#ffffff` (dark) - for secondary button borders.

*   **Iteration Guide**:
    1.  **Always** use the `Inter` font for all text elements.
    2.  **Always** use a `9999px` border-radius for all Buttons and primary Inputs.
    3.  **Always** use the spacing scale: `4, 8, 12, 16, 24, 32, 48, 64, 96` pixels.
    4.  **Always** set body text to `16px` font size with a `1.5` line height.
    5.  **Always** style default Cards with `16px` border-radius and `24px` of padding.
    6.  **Always** use `font-weight: 500` for button text and `600` for major headings.
    7.  **Always** make link hover/focus color `var(--color-brand)`.
    8.  **Always** use the subtle shadow `0px 2px 4px 0px rgba(0,0,0,0.03)` for cards.
    9.  **Always** ensure focus states are `2px` solid `var(--color-brand)` with a `2px` offset.
    10. **Always** stack multi-column layouts into a single column at the `768px` breakpoint.
    11. **Always** use pure black (`#000000`) for text on pure white (`#ffffff`) backgrounds.
    12. **Always** ensure Primary Buttons have a black background and white text.