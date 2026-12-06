# Craigslist Design System Analysis

> Source: https://craigslist.org/  
> Measured: May 16, 2026  
> Analysis by DesignMD

---

## 1. Visual Theme & Atmosphere
The Craigslist design system is a masterclass in brutalist, utilitarian web design. It deliberately eschews modern aesthetic conventions in favor of raw information density and speed. The atmosphere is one of pure function-over-form, reminiscent of the early web, where content is paramount and the interface is merely a direct, unadorned conduit to that content. This approach results in a design that is instantly recognizable, extremely fast-loading, and accessible on any device, regardless of its capabilities. The aesthetic is defined by what is absent: there are no gradients, no shadows, no rounded corners, and no decorative imagery.

The system's visual identity is built on a stark, high-contrast palette of `#222222` text on a `#ffffff` background, using the browser's default blue for hyperlinks. Typography is handled by `Open Sans` at a small but legible `13px` base size, ensuring readability without sacrificing the ability to display vast amounts of information in a compact space. The layout is a rigid, multi-column grid of text links, a signature element that has remained unchanged for decades. No animation is detected; the user experience is static and instantaneous, reinforcing the site's core purpose as a straightforward utility.

### Key Characteristics
*   **Brutalist & Utilitarian:** The design prioritizes function, speed, and information density above all else. It actively rejects decorative CSS.
*   **Text-Centric Grid:** The core layout is a multi-column grid composed entirely of text links, organized by category.
*   **Zero Elevation or Radius:** All elements are flat, with no `box-shadow` properties. All corners are sharp, with a `border-radius` of `0px`.
*   **High-Contrast Palette:** The color scheme is almost entirely black (`#222222`) text on a white (`#ffffff`) background, with standard browser-default link colors providing the only chromatic relief.
*   **System & Sans-Serif Typography:** The primary font is `Open Sans` at a `13px` base, optimized for scannability. There is a notable lack of large, expressive display typography.
*   **No Animation:** The user experience is completely static. The `motion` tokens confirm zero CSS animations, JS-driven motion, or video, ensuring maximum performance.
*   **Reliance on Browser Defaults:** The system leans heavily on unstyled HTML elements and browser-default behaviors, particularly for hyperlinks and form controls.

## 2. Color Palette & Roles
The palette is minimal and functional, focusing on maximum contrast and readability. It relies on browser defaults for key interactive states.

### Primary
*   **Browser Link Blue (`#0000EE` - Inferred)** — Used for all primary interactive elements, which are standard hyperlinks. This color is not in the extracted tokens as it's a browser default, not a CSS-defined value.
*   **Browser Visited Purple (`#551A8B` - Inferred)** — Used for hyperlinks that the user has previously visited, providing essential navigational context. This is also a browser default.

### Accent Colors
*   **Highlight Yellow (`#ffffcc`)** — A pale yellow used for subtle backgrounds, possibly to highlight new or featured posts in a list.
*   **Success Green (`#009900`)** — A bright green text color, likely used to indicate success messages or positive statuses.

### Neutral Scale
*   **Text (`#222222`)** — The primary color for all body copy, headings, and non-interactive text.
*   **Text (Pure Black) (`#000000`)** — Used sparingly, often for headers or titles where maximum emphasis is needed.
*   **Text Muted (`#767676`)** — A light gray used for secondary information, such as dates or locations next to post titles.

### Surface & Borders
*   **Background (`#ffffff`)** — The primary background color for the entire site.
*   **Surface Light (`#eeeeee`)** — A light gray used for structural elements like footers or headers to separate them from the main content area.
*   **Surface Subtle (`#f4f4f4`)** — A very light gray, likely used for subtle row highlights or section backgrounds.
*   **Border (`#cccccc`)** — The primary border color, used for separating columns or defining structural boundaries.

## 3. Typography Rules
The typographic system is designed for clarity and information density. It uses a single, highly-legible sans-serif font, `Open Sans`, for nearly all text.

*   **Font Family**: `Open Sans, "Times New Roman", sans-serif`
*   **Monospace Fallback**: `monospace`

### Hierarchy

| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Display | Open Sans | 31px | 700 | 1.2 | normal | Used for the main site title on the homepage. |
| H2 | Open Sans | 24px | 700 | 1.2 | normal | Section headers for major categories like "for sale". |
| H3 | Open Sans | 16px | 700 | 1.5 | normal | Sub-category headers. |
| Body | Open Sans | 16px | 400 | 1.5 | normal | Main paragraph text within postings. |
| List Link | Open Sans | 13px | 400 | 1.5 | normal | The default size for the vast majority of links. |
| Caption | Open Sans | 12px | 400 | 1.5 | normal | Secondary information like dates, locations, or footer links. |
| Small | Open Sans | 11px | 400 | 1.5 | normal | The smallest text size, used for tertiary metadata. |

### Principles
*   **Density First:** The typography is intentionally compact, with `13px` being the most common font size. This allows hundreds of links to be displayed on a single screen.
*   **No Frills:** All text is rendered with default `letter-spacing` and functional `line-height`. There are no stylistic flourishes.
*   **Weight for Emphasis:** `font-weight: 700` is used exclusively for headings to establish a clear hierarchy, while all other text remains at a standard `400` weight.
*   **Legibility over Style:** `Open Sans` was chosen for its excellent screen legibility at small sizes, ensuring that even dense lists are easy to scan.

## 4. Component Stylings
Craigslist's components are essentially native HTML elements with minimal to no custom styling, reflecting its utilitarian philosophy.

### Links
The hyperlink is the primary interactive component. It relies on browser-native styling for states.

```css
/* Standard Link */
a, a:link {
  color: #0000EE; /* Inferred browser default */
  text-decoration: underline;
  font-family: "Open Sans", sans-serif;
  font-size: 13px;
}

a:visited {
  color: #551A8B; /* Inferred browser default */
}

a:hover, a:active {
  text-decoration: none;
}
```

### Buttons
There are no custom-styled buttons. Interactions are handled by standard links or unstyled `<button>` and `<input type="submit">` elements which adopt the browser's default appearance. A hypothetical button would follow this brutalist pattern.

```css
/* Hypothetical Button (if needed) */
.btn {
  font-family: "Open Sans", sans-serif;
  font-size: 13px;
  padding: 4px 8px;
  border: 1px solid #767676;
  background-color: #eeeeee;
  color: #222222;
  border-radius: 0;
  cursor: pointer;
}

.btn:hover {
  background-color: #dddddd;
}
```

### Cards & Containers
The primary "container" is the column that holds lists of links. It is defined by simple borders and padding. There are no "cards" in the modern sense.

```css
/* Main Content Container */
.content-container {
  background-color: #ffffff;
  padding: 12px;
}

/* Category Column */
.category-column {
  display: block; /* Or float: left in classic implementation */
  width: 33.333%;
  padding: 0 8px;
  border-right: 1px solid #cccccc;
}

.category-column:last-child {
  border-right: none;
}
```

### Inputs & Forms
Form elements are typically unstyled, inheriting the browser's native rendering. This ensures maximum compatibility and predictability for users.

```css
/* Form Label */
label {
  font-family: "Open Sans", sans-serif;
  font-size: 13px;
  font-weight: 700;
  color: #222222;
  display: block;
  margin-bottom: 4px;
}

/* Text Input */
input[type="text"],
textarea {
  font-family: "Open Sans", sans-serif;
  font-size: 13px;
  padding: 4px;
  border: 1px solid #cccccc;
  background-color: #ffffff;
  border-radius: 0;
}

input[type="text"]:focus {
  outline: 1px solid #0000EE; /* Inferred focus style */
  border-color: #767676;
}
```

### Navigation
Navigation is primarily text-based link lists. The main footer is a simple horizontal list of links on a light gray background.

```css
/* Footer Navigation */
.footer {
  background-color: #eeeeee;
  padding: 8px 12px;
  text-align: center;
  border-top: 1px solid #cccccc;
}

.footer-link {
  font-family: "Open Sans", sans-serif;
  font-size: 12px;
  color: #0000EE; /* Inferred browser default */
  text-decoration: underline;
  margin: 0 8px;
}

.footer-link:visited {
  color: #551A8B; /* Inferred browser default */
}
```

### Badges
While not prominent, the color tokens suggest a system for highlighting certain posts.

```css
/* Highlight Badge/Row */
.highlighted-post {
  background-color: #ffffcc;
}

/* Success Text */
.status-success {
  color: #009900;
  font-weight: 700;
}
```

## 5. Layout Principles
The layout is rigid, predictable, and optimized for displaying dense information.

*   **Spacing System**: Base unit 4px. Scale: `4, 8, 12, 16, 20, 48, 64`.
*   **Usage Context**:
    *   `4px`: Padding within small inputs.
    *   `8px`: Gutter between columns, margin between footer links.
    *   `12px`: Padding within main content containers.
    *   `16px`: Vertical space between category sections.
    *   `20px`: Larger vertical separation.
    *   `48px`, `64px`: Used for major page divisions, though rare.

*   **Grid & Container** _(Suggested — not measured)_
    *   **Max Width**: `1000px`
    *   **Columns**: 3-4 main content columns for categories.
    *   **Gutter**: `8px`
    *   **Section Padding**: `12px` top and bottom.

*   **Whitespace Philosophy**: Whitespace is purely functional, used to create basic separation and define content groupings. There is no concept of "breathing room"; every pixel is used to serve content. The density is a feature, not a bug.

*   **Border Radius Scale**:
    *   `0px`: Used for all elements. There are no rounded corners in this system.

## 6. Depth & Elevation
The Craigslist design system is completely flat. There is no concept of z-axis elevation, shadows, or layers. This enhances performance and reinforces the utilitarian aesthetic. The `shadows` token array is empty, confirming this.

| Level | Treatment | Use |
| :--- | :--- | :--- |
| z-0 (Default) | `box-shadow: none;` | All elements, including body, containers, links, and text. |
| z-1 (Hover) | `box-shadow: none;` | Interactive elements do not gain elevation on hover. |
| z-2 (Active) | `box-shadow: none;` | Interactive elements do not gain elevation on click/tap. |
| z-3 (Overlay) | `box-shadow: none;` | The system avoids overlays and modals. |
| z-4 (Modal) | `box-shadow: none;` | The system avoids overlays and modals. |

### Shadow Philosophy
The shadow philosophy is one of complete absence. Depth is communicated through typography and simple `1px` borders using `#cccccc`, not through shadows. This creates a stark, graphic quality and ensures the interface remains lightweight and renders instantly.

## 7. Do's and Don'ts

### Do
*   Do use `Open Sans` at `13px` for all primary list links.
*   Do use `#222222` text on a `#ffffff` background for all body content.
*   Do use standard underlined links for all navigation and actions.
*   Do ensure all elements have a `border-radius` of `0px`.
*   Do use `1px solid #cccccc` for all structural borders.
*   Do use `font-weight: 700` only for headings, never for body text.
*   Do use the spacing scale, primarily `8px` and `12px` values.
*   Do use the `#ffffcc` background for highlighting important list items.
*   Do rely on browser-default form styling for inputs and textareas.
*   Do use a flat design with no `box-shadow` on any element.

### Don't
*   Don't use rounded corners; `border-radius` must always be `0px`.
*   Don't apply custom styles to buttons; use standard links instead.
*   Don't use colors other than `#222222` for body text.
*   Don't use font sizes larger than `31px`, even for main titles.
*   Don't introduce any `box-shadow` to create elevation.
*   Don't use any animation or transition effects.
*   Don't use background images or decorative icons.
*   Don't use custom fonts other than `Open Sans`.
*   Don't create "Card" components with padding and shadows.
*   Don't use less than `11px` for any text on the page.

## 8. Responsive Behavior *(Suggested — not measured)*
_Note: breakpoints below are industry-standard recommendations, not measurements from the source. Adjust to the brand's actual media queries when implementing._

The site's simplicity makes it highly adaptable. The primary change is the collapse of multi-column layouts into a single column.

*   **Suggested Breakpoints**:

| Breakpoint Name | Width | Key Changes |
| :--- | :--- | :--- |
| Mobile Small | < 480px | Single-column layout. Font sizes remain consistent. |
| Mobile Large | 480px - 768px | Single-column layout. Increased horizontal padding. |
| Tablet | 768px - 1024px | Transition to a two-column layout for main categories. |
| Desktop | > 1024px | Full three or four-column layout is enabled. |
| Desktop Large | > 1440px | Max-width container (`1000px`) centers the layout. |

*   **Touch Targets**:
    *   While font sizes are small, the `line-height` of `1.5` provides adequate vertical space.
    *   Minimum touch target for links should be respected by ensuring sufficient line height.

*   **Collapsing Strategy**:
    *   **Navigation**: Footer links may wrap to a second line.
    *   **Columns**: The primary change is collapsing the floated columns (`width: 33%`) into full-width blocks (`width: 100%`) on screens below `768px`.
    *   **Typography**: Font sizes do not change across breakpoints. The hierarchy is maintained.
    *   **Padding**: Horizontal padding should be maintained at `12px` to prevent text from touching screen edges.
    *   **Forms**: Forms with side-by-side elements should stack vertically.
    *   **Spacing**: Vertical spacing rhythm remains consistent.

## 9. Agent Prompt Guide
Use this guide to generate components and layouts that are faithful to the Craigslist design system.

*   **Quick Color Reference**:
    *   Background: `#ffffff`
    *   Text: `#222222`
    *   Borders: `#cccccc`
    *   Surface/Footer: `#eeeeee`
    *   Link (Default): `#0000EE` (browser default)
    *   Link (Visited): `#551A8B` (browser default)
    *   Highlight BG: `#ffffcc`
    *   Success Text: `#009900`

*   **Iteration Guide**:
    1.  **Always use `Open Sans`**. The primary font size for links and lists is `13px`.
    2.  **Never use `border-radius`**. All corners are `0px`.
    3.  **Never use `box-shadow`**. The entire system is flat.
    4.  **All actions are underlined links**. Do not create custom button components.
    5.  **Use the spacing scale**: `4, 8, 12, 16px`. Default gutter/margin is `8px`.
    6.  **Use `#cccccc` for all borders**. Borders should be `1px` solid.
    7.  **Text on a white background is always `#222222` on `#ffffff`**.
    8.  **Layouts are multi-column grids** that collapse to a single column on mobile (`<768px`).
    9.  **No animations or transitions**. All state changes are instant.
    10. **Rely on browser defaults** for form elements and link colors.
    11. **Headings use `font-weight: 700`**. All other text is `font-weight: 400`.
    12. **The largest font size is `31px`** and is used only for the main site title.