# Datadog Design System Analysis

> Source: https://www.datadoghq.com/  
> Measured: May 16, 2026  
> Analysis by DesignMD

---

## 1. Visual Theme & Atmosphere
Datadog's visual theme is a confident blend of technical precision and energetic branding. The design is anchored by a high-contrast palette, where deep purples and blacks serve as a backdrop for vibrant, data-centric content. This creates an atmosphere of a powerful, sophisticated tool that is both serious about data and bold in its presentation. The typography, using the `NationalWeb` font, feels modern and readable, with a notable weight contrast: strong `700` weight for headlines establishes clear hierarchy, while a lighter `300` weight for body text keeps content scannable and less dense.

The brand's signature is its use of dramatic, large-scale gradients, particularly the purple-to-blue sweeps that define section backgrounds and call-to-actions. These are not subtle fades but bold, geometric statements. This is complemented by the frequent use of product UI screenshots, which act as both illustration and proof of capability. The presence of autoplaying background videos and subtle SVG animations adds a layer of dynamic energy, reinforcing the idea of a live, real-time platform. The overall feeling is professional and trustworthy, but with a distinct, memorable purple glow that sets it apart from more conventional enterprise software brands.

### Key Characteristics
*   **Signature Color:** A dominant, vibrant purple (`#632ca6`) is used for all primary calls-to-action, links, and as the core of brand gradients.
*   **High-Contrast Typography:** Headings are set in `NationalWeb` at a bold `700` weight, while body copy uses a much lighter `300` weight, creating a strong visual distinction.
*   **Dramatic Gradients:** Backgrounds frequently use large, angular gradients, often transitioning from deep purple (`#110617`) to brighter purples and blues, as seen in the `--callout-bg-gradient` variable.
*   **Data Visualization as Imagery:** The primary visual content consists of stylized screenshots of the Datadog product, emphasizing its data-rich interface and capabilities.
*   **Minimalist Iconography:** Icons are simple, monochrome, and line-based, serving functional rather than decorative purposes.
*   **Subtle, Sharp Radii:** A tight border-radius scale (`3px`, `4px`, `6px`) is applied consistently to buttons and containers, maintaining a sharp, technical feel.
*   **Dynamic Content:** The use of autoplaying videos (`videoAutoplay: 1`) for backgrounds and subtle CSS transitions on interactive elements creates a sense of a live, responsive system.

## 2. Color Palette & Roles
The palette is built on a foundation of high-contrast neutrals, punctuated by a powerful and singular brand purple.

### Primary
*   **Datadog Purple (`#632ca6`)**: The core brand color. Used for primary buttons, links, and as the main hue in gradients. It drives all user action.

### Accent Colors
*   **Deep Purple (`#110617`)**: A near-black purple used as the dark base for gradients and in dark-themed sections like the footer.
*   **Medium Gray (`#555555`)**: Used for secondary text and outlined button borders, providing a softer alternative to pure black.

### Interactive
*   **Hover/Focus States**: Interactive states are handled by subtle shifts in color or the addition of box-shadows. The `pseudoStates` tokens indicate Bootstrap variables like `--bs-btn-hover-bg` are used, suggesting a slightly darkened or lightened version of the base color.

### Neutral Scale
*   **Primary Text (`#212529`)**: A near-black used for all primary headings and body copy on light backgrounds, ensuring excellent readability (WCAG ratio of 15.43 on white).
*   **White (`#ffffff`)**: Used for all text on dark/purple backgrounds and as the primary background color for main content areas.
*   **Black (`#000000`)**: Used for some text and as a background for specific sections, providing the highest possible contrast.

### Surface & Borders
*   **Light Gray (`#f6f6f6`)**: A very light gray used for subtle background differentiation.
*   **Border Gray (`#eeeeee`)**: Used for subtle borders and dividers.

## 3. Typography Rules

### Font Family
The design exclusively uses `NationalWeb` for both headings and body text, creating a unified typographic voice.

*   **Primary Font**: `NationalWeb`, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans", sans-serif
*   **Monospace Fallback**: `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace`

### Hierarchy
The system relies on a significant weight difference between headings and body text to establish hierarchy.

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Display | `NationalWeb` | 68px | 700 | 1.1 | -0.02em | For primary hero headlines. |
| H1 | `NationalWeb` | 36px | 700 | 1.2 | -0.01em | Main page and section titles. |
| H2 | `NationalWeb` | 32px | 700 | 1.2 | -0.01em | Sub-section titles. |
| H3 | `NationalWeb` | 22px | 300 | 1.4 | normal | Body content subheadings. |
| H4 | `NationalWeb` | 20px | 600 | 1.4 | normal | Used for card titles and emphasis. |
| Body | `NationalWeb` | 18px | 300 | 1.5 | normal | Primary paragraph text. |
| Caption | `NationalWeb` | 12px | 300 | 1.4 | normal | Legal text, small annotations. |

### Principles
*   **High Contrast Weighting**: A clear distinction is made between bold (`700`) headlines and light (`300`) body copy. This is a core principle of the typographic system.
*   **Generous Line Height**: Body text uses a `1.5` line height, ensuring long-form content is easy to read and doesn't feel cramped.
*   **Readability First**: The combination of the `NationalWeb` typeface, high-contrast colors, and ample spacing prioritizes readability for a technical audience.
*   **Unified Typeface**: Using `NationalWeb` for all roles creates a consistent and branded typographic texture throughout the experience.

## 4. Component Stylings

### Buttons
Buttons are clean, sharp, and clearly communicate their function through three distinct variants.

#### Primary Button
The main call-to-action, using the brand's signature purple.

```css
.btn-primary {
  background-color: #632ca6; /* var(--bs-purple) */
  color: #ffffff;
  font-family: "NationalWeb", sans-serif;
  font-size: 18px;
  font-weight: 700;
  padding: 16px 24px;
  border: 1px solid transparent;
  border-radius: 4px;
  text-align: center;
  text-transform: uppercase;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.btn-primary:hover {
  background-color: #502385; /* A slightly darker purple */
}
```


<details>
<summary>Secondary Button (Outline)</summary>

Used for secondary actions, maintaining a lower visual weight.

```css
.btn-secondary {
  background-color: transparent;
  color: #632ca6;
  font-family: "NationalWeb", sans-serif;
  font-size: 18px;
  font-weight: 700;
  padding: 14px 24px;
  border: 1px solid #632ca6;
  border-radius: 4px;
  text-align: center;
  text-transform: uppercase;
  cursor: pointer;
  transition: background-color 0.2s ease, color 0.2s ease;
}

.btn-secondary:hover {
  background-color: #f6f6f6;
}
```

</details>

<details>
<summary>Tertiary Button (Inverse Outline)</summary>

Designed for use on dark or gradient backgrounds.

```css
.btn-tertiary-inverse {
  background-color: transparent;
  color: #ffffff;
  font-family: "NationalWeb", sans-serif;
  font-size: 18px;
  font-weight: 600;
  padding: 11px 24px;
  border: 1px solid #ffffff;
  border-radius: 4px;
  text-align: center;
  text-transform: uppercase;
  cursor: pointer;
  transition: background-color 0.2s ease, color 0.2s ease;
}

.btn-tertiary-inverse:hover {
  background-color: rgba(255, 255, 255, 0.1);
}
```

</details>
### Cards & Containers
Containers are simple and functional, prioritizing content over decoration.

```css
.card {
  background-color: #ffffff;
  border: 1px solid #eeeeee;
  border-radius: 6px;
  padding: 24px;
  box-shadow: none;
  transition: box-shadow 0.2s ease;
}

.card:hover {
  box-shadow: rgba(0, 0, 0, 0.07) 0px 0px 8px 8px;
}

.dark-container {
  background-color: #110617;
  color: #ffffff;
  padding: 48px 24px;
}
```

### Inputs & Forms
Form elements are minimal and clean, with a clear focus state.

```css
.form-label {
  display: block;
  font-family: "NationalWeb", sans-serif;
  font-size: 16px;
  font-weight: 600;
  color: #212529;
  margin-bottom: 8px;
}

.text-input {
  width: 100%;
  padding: 12px 16px;
  font-family: "NationalWeb", sans-serif;
  font-size: 16px;
  font-weight: 300;
  color: #212529;
  background-color: #ffffff;
  border: 1px solid #adb5bd; /* var(--bs-gray-500) */
  border-radius: 4px;
  transition: border-color 0.15s ease-in-out, box-shadow 0.15s ease-in-out;
}

.text-input:focus {
  outline: none;
  border-color: #632ca6;
  box-shadow: 0 0 0 0.25rem rgba(99, 44, 166, 0.25);
}

.form-check-input:checked {
  background-color: #632ca6;
  border-color: #632ca6;
}
```

### Navigation
The main navigation is clean and straightforward, with clear hover states.

```css
.main-nav {
  display: flex;
  align-items: center;
  padding: 16px 0;
  background-color: #ffffff;
  border-bottom: 1px solid #eeeeee;
}

.nav-link {
  font-family: "NationalWeb", sans-serif;
  font-size: 18px;
  font-weight: 600;
  color: #555555;
  text-decoration: none;
  padding: 8px 16px;
  transition: color 0.2s ease;
}

.nav-link:hover,
.nav-link.active {
  color: #632ca6;
}
```

### Links
Standard text links are colored with the primary brand purple for immediate recognition.

```css
a {
  color: #632ca6;
  text-decoration: none;
  transition: color 0.2s ease;
}

a:hover {
  color: #502385; /* Darker purple */
  text-decoration: underline;
}
```

## 5. Layout Principles

### Spacing System
The layout uses a 4px base unit, providing a flexible and consistent scale for margins, padding, and gaps.
**Scale**: `4px`, `8px`, `12px`, `16px`, `20px`, `24px`, `32px`, `40px`, `48px`, `64px`, `80px`

#### Usage Context
*   **4px**: Micro-spacing within components.
*   **8px**: Gaps between icons and text, small component padding.
*   **16px**: Standard padding for buttons and inputs, gaps between related items.
*   **24px**: Standard padding for cards, gaps between distinct components.
*   **32px**: Larger gaps between components or small content sections.
*   **48px-64px**: Vertical spacing between major layout sections.
*   **80px**: Padding for hero sections.

### Grid & Container
The layout is built on a standard container system to maintain consistency across wide viewports.

*   **Max Width**: `1200px`
*   **Columns**: 12
*   **Gutter**: `24px`
*   **Section Padding**: `64px` vertical, `24px` horizontal.

### Whitespace Philosophy
Whitespace is used generously to create a clean, uncluttered reading experience. Despite the technical nature of the content, ample space around typography and between sections prevents the layout from feeling dense. This allows the data visualizations and key headlines to stand out.

### Border Radius Scale
A minimal set of radii keeps the design feeling sharp and modern.
*   **3px**: Used on small, incidental elements.
*   **4px**: The default radius for buttons, inputs, and smaller containers.
*   **6px**: Used for larger cards and media containers.

## 6. Depth & Elevation
Depth is used sparingly, primarily for interactive elements like dropdowns and navigation. The primary shadow is a soft, diffuse glow rather than a hard, directional shadow.

| Level | Treatment | Use |
| :--- | :--- | :--- |
| z-0 (Flat) | `box-shadow: none;` | Default page background and base components. |
| z-1 (Hover) | `box-shadow: rgba(0, 0, 0, 0.07) 0px 0px 8px 8px;` | Hover state for interactive cards. |
| z-2 (Dropdown) | `z-index: 2;` `box-shadow: 0 0.5rem 1rem rgba(0, 0, 0, 0.15);` | Dropdown menus. |
| z-3 (Mobile Nav) | `z-index: 99;` | Mobile navigation menu. |
| z-4 (Header) | `z-index: 100;` | Sticky main navigation header. |
| z-5 (Banner) | `z-index: 101;` | Site-wide announcement banners. |

### Shadow Philosophy
The shadow system is minimal. A single, soft glow effect (`rgba(0, 0, 0, 0.07) 0px 0px 8px 8px`) is reserved for hover states on cards to provide subtle feedback. More significant elevation, like for dropdowns, uses a more standard, faint drop shadow. The overall aesthetic is largely flat, relying on color and spacing rather than heavy shadows for separation.

## 7. Do's and Don'ts

### Do's
*   Use the Primary Button with color `#632ca6` for the single most important action on a page.
*   Always use `NationalWeb` with `700` weight for H1/H2 and `300` weight for Body text.
*   Apply the `4px` border-radius to all Buttons and Inputs for consistency.
*   Use `#212529` for body text on `#ffffff` backgrounds to ensure AAA contrast.
*   Reserve the purple-to-blue gradient for major section backgrounds and hero areas.
*   Maintain at least `48px` of vertical space between content sections.
*   Use the outlined Secondary Button for less critical, non-primary actions.
*   Ensure all interactive elements have a clear `:hover` and `:focus` state.
*   Use the full `18px` font size for primary body copy.

### Don'ts
*   Do not use any color other than `#632ca6` for primary calls-to-action.
*   Never use a font-weight between `300` and `700` for primary text styles.
*   Avoid using border-radius values outside of the `3px`, `4px`, `6px` scale.
*   Do not place text lighter than `#555555` on a `#ffffff` background.
*   Don't apply heavy shadows to static components; reserve elevation for interaction.
*   Avoid using spacing values like `10px` or `18px`; stick to the `4px` scale.
*   Do not use solid-fill buttons for secondary or tertiary actions.
*   Never use a font size smaller than `16px` for important body copy.
*   Don't use gradients on small components like Buttons or Badges.

## 8. Responsive Behavior
_Note: The breakpoints below are measured from the site's CSS and should be considered ground truth._

### Breakpoints

| Breakpoint Name | Width | Key Changes |
| :--- | :--- | :--- |
| Desktop Large | `1400px+` | Layout expands within a max-width container. Font sizes may increase slightly. |
| Desktop | `1200px+` | Standard desktop view with multi-column layouts fully expanded. |
| Laptop | `992px+` | Content reflows to 2-column layouts. Some secondary navigation may be simplified. |
| Tablet | `768px+` | Main navigation collapses to a hamburger menu. Card grids stack to 2 columns. |
| Mobile Large | `576px+` | Layouts are primarily single-column. Spacing and padding are reduced. |
| Mobile Small | `<576px` | All content is in a single column. Font sizes are scaled down. Tap targets are enlarged. |

### Touch Targets
*   Ensure all buttons and interactive links have a minimum tap target size of `44px` by `44px`.
*   Maintain at least `8px` of space between adjacent tap targets to prevent accidental presses.

### Collapsing Strategy
*   **Navigation**: The main navigation bar collapses into a hamburger-style menu icon at the `768px` breakpoint.
*   **Cards**: Grids of 3 or 4 cards per row on desktop collapse to 2 per row on tablet, and a single column on mobile.
*   **Typography**: The `68px` Display heading size is reduced significantly on mobile viewports to prevent awkward line breaks.
*   **Padding**: Section padding is reduced from `64px` to `32px` on mobile to conserve vertical space.
*   **Buttons**: Buttons may expand to full-width on mobile to create easier tap targets.

## 9. Agent Prompt Guide

### Quick Color Reference
*   **Primary Action / Brand**: `#632ca6` (Datadog Purple)
*   **Primary Text**: `#212529` (Near Black)
*   **Secondary Text**: `#555555` (Medium Gray)
*   **Inverse Text**: `#ffffff` (White)
*   **Background**: `#ffffff` (White)
*   **Dark Background / Footer**: `#110617` (Deep Purple)

### Iteration Guide
1.  **CTAs**: All primary buttons must use the solid `#632ca6` background with `#ffffff` text. Secondary buttons are outlines with `#632ca6` text and border.
2.  **Typography**: Headings are `NationalWeb` at `700` weight. Body text is `NationalWeb` at `300` weight. Base body font size is `18px`.
3.  **Spacing**: Use the 4px-based scale: `4, 8, 12, 16, 24, 32, 48, 64px`. Default gap between components is `24px`.
4.  **Borders & Radius**: Use a `4px` border-radius for all buttons and inputs. Use `6px` for larger cards.
5.  **Cards**: Default cards have a `1px` `#eeeeee` border and no initial shadow. A soft glow shadow is added on `:hover`.
6.  **Button Size**: Primary buttons have `16px 24px` padding. Secondary buttons have `14px 24px` padding.
7.  **Input States**: Inputs must have a `:focus` state with a `#632ca6` border and a `0.25rem` `rgba(99, 44, 166, 0.25)` box-shadow.
8.  **Navigation**: The header is sticky with a `z-index` of `100`. It collapses to a hamburger menu below `768px`.
9.  **Shadows**: Avoid shadows on static elements. Use `rgba(0, 0, 0, 0.07) 0px 0px 8px 8px` only for interactive hover states.
10. **Gradients**: Use large, angular purple-to-blue gradients for section backgrounds, never on small components.
11. **Mobile Layout**: Below `768px`, switch to a single-column layout for all content sections.
12. **Contrast**: All body text on a white background must be `#212529` or darker to maintain AAA accessibility.