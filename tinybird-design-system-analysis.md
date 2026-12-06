# Tinybird Design System Analysis

> Source: https://www.tinybird.co/  
> Measured: May 16, 2026  
> Analysis by DesignMD

---

## 1. Visual Theme & Atmosphere
Tinybird's design system is a developer-first, high-contrast dark theme that feels like a modern, supercharged command-line interface. The aesthetic is stark, functional, and confident, eschewing ornamentation like gradients or shadows in favor of typographic clarity and a single, electrifying accent color. The atmosphere is one of precision, speed, and technical prowess, achieved through the disciplined use of `Roboto` and `Roboto Mono`, generous whitespace on near-black `#0a0a0a` backgrounds, and sharp, geometric lines.

The brand's signature is the unapologetic "dark mode native" approach, punctuated by the vibrant, neon-like `#27f795` green. This isn't just an accent; it's the system's lifeblood, used for all primary calls-to-action, interactive highlights, and positive signifiers. This creates an immediate and unambiguous visual language for the user. The design is flat and direct, relying on typography scale (from `12px` captions to `64px` display headings) and layout structure for hierarchy, rather than layers or elevation. Subtle `0.3s ease-in-out` CSS transitions on interactive elements provide feedback without being distracting, reinforcing the theme of fluid performance.

### Key Characteristics
*   **Dark Terminal Aesthetic:** The core theme is built on deep blacks (`#0a0a0a`, `#151515`) and grays, creating a focused, low-fatigue environment for technical content.
*   **High-Energy Accent:** A single, vibrant green (`#27f795`) is used for all primary actions, links, and highlights, ensuring exceptional clarity and a strong brand identity.
*   **Monospaced Typography:** `Roboto Mono` is used extensively for code examples, terminal commands, and UI data, reinforcing the developer-centric nature of the product.
*   **Flat & Sharp:** The UI is strictly two-dimensional. No box-shadows are used. Border-radii are minimal (`0px`, `4px`, `8px`), creating a crisp, geometric, and precise feel.
*   **Minimalist Line Icons:** Where icons are used, they are simple, single-weight, monochrome line icons that communicate concepts without adding visual noise.
*   **Subtle Motion:** Interaction is guided by subtle, non-intrusive CSS transitions (`transition: 0.3s ease-in-out`) on interactive elements, providing smooth feedback on hover and focus states.
*   **Diagrammatic Visuals:** Complex ideas are communicated through functional, node-and-line diagrams rather than decorative illustrations, prioritizing clarity over artistry.

## 2. Color Palette & Roles
The palette is minimal and high-contrast, designed for clarity in a dark UI.

### Primary
*   **Neon Green (`#27f795`)**: The sole primary color. Used for all primary buttons, important links, and active state indicators. It provides a powerful, energetic contrast against the dark backgrounds.

### Semantic & Accent Colors
*   **Error Red (`#ec6d62`)**: Used in code diffs and visual comparisons to indicate removal or negative status.
*   **Success Green (`#61c454`)**: A secondary green used in code diffs to indicate addition or positive status.
*   **Warning Yellow (`#f5c451`)**: Used sparingly for cautionary notes or highlighting in technical diagrams.

### Neutral Scale
*   **True Black (`#000000` / `#0a0a0a`)**: The base background color for the entire page, providing maximum contrast. Represented by the CSS variable `--gray-950`.
*   **Near Black (`#151515`)**: A slightly lighter black used for the surface of some secondary containers and cards to create subtle separation.
*   **Bright White (`#ffffff`)**: The primary color for all heading and body text, ensuring maximum readability.
*   **Mid Gray (`#8d8d8d`)**: Used for secondary or descriptive text, providing a clear step down in the typographic hierarchy.
*   **Light Gray (`#999999`)**: Used for tertiary information, captions, or disabled states.

### Surface & Borders
*   **Dark Gray (`#262626`)**: The primary surface color for cards and distinct content modules.
*   **Border Gray (`#353535`)**: A subtle, low-contrast border color for cards and containers. Represented by the CSS variable `--gray-700`.

## 3. Typography Rules

### Font Family
*   **Primary:** `Roboto`, with a standard fallback stack. Used for all UI text, from headings to body copy.
    *   CSS: `font-family: "Roboto", "Roboto Fallback", -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji";`
*   **Monospace:** `Roboto Mono`, with a standard fallback stack. Used for all code blocks, terminal examples, and data-heavy UI elements.
    *   CSS: `font-family: "Roboto Mono", "Roboto Mono Fallback", ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;`

### Hierarchy
| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Display | Roboto | 64px | 600 | 1.1 | -0.08rem | Main hero headline. |
| H1 | Roboto | 40px | 600 | 1.2 | -0.0625rem | Major section headings. |
| H2 | Roboto | 32px | 600 | 1.2 | -0.02rem | Subsection headings. |
| H3 | Roboto | 24px | 600 | 1.3 | -0.02rem | Card titles, smaller headers. |
| H4 | Roboto | 18px | 400 | 1.4 | normal | Tertiary headers, emphasis text. |
| Body | Roboto | 16px | 400 | 1.5 | normal | Main paragraph and component text. |
| Caption | Roboto | 14px | 400 | 1.4 | normal | Helper text, labels, metadata. |
| Code/Mono | Roboto Mono | 14px | 400 | 1.5 | normal | All code blocks and terminal examples. |

### Principles
*   **Clarity First:** The primary goal of the typography is readability and scannability in a dark environment. Generous line-height (`1.5`) is used for body copy.
*   **Dual-Family System:** A strict separation is maintained between `Roboto` for prose/UI and `Roboto Mono` for code, creating a clear visual distinction between human-readable content and machine-readable content.
*   **High-Contrast Weights:** Headings use a semi-bold weight (`600`) to create strong contrast with the regular weight (`400`) body text, establishing hierarchy without relying on color.
*   **Generous Scaling:** The type scale is wide, ranging from `12px` to `64px`, allowing for dramatic and clear sectioning of the page.

## 4. Component Stylings

### Buttons

#### Primary Button
The main call-to-action. A solid, high-contrast button with sharp corners.

```css
.button-primary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 16px 24px;
  background-color: #27f795;
  color: #0a0a0a;
  font-family: "Roboto", sans-serif;
  font-size: 16px;
  font-weight: 400;
  border: 1px solid #27f795;
  border-radius: 0;
  cursor: pointer;
  transition: opacity 0.2s ease;
}

.button-primary:hover {
  opacity: 0.85;
}
```


<details>
<summary>Secondary Button (Ghost)</summary>

Used for secondary actions. An outlined button that fills on hover.

```css
.button-secondary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 16px 24px;
  background-color: transparent;
  color: #27f795;
  font-family: "Roboto", sans-serif;
  font-size: 16px;
  font-weight: 400;
  border: 1px solid #27f795;
  border-radius: 0;
  cursor: pointer;
  transition: background-color 0.3s ease-in-out, color 0.3s ease-in-out;
}

.button-secondary:hover {
  background-color: #27f795;
  color: #0a0a0a;
}
```

</details>

<details>
<summary>Text Link Button</summary>

Used for tertiary actions or navigation links that need to look like buttons.

```css
.button-text {
  display: inline-flex;
  align-items: center;
  background-color: transparent;
  color: #27f795;
  font-family: "Roboto", sans-serif;
  font-size: 16px;
  font-weight: 400;
  border: none;
  padding: 0;
  cursor: pointer;
  text-decoration: none;
  transition: color 0.2s ease;
}

.button-text:hover {
  color: #ffffff;
}
```

</details>
### Cards & Containers

#### Standard Card
Used for feature highlights, testimonials, and content modules.

```css
.card {
  background-color: #151515;
  border: 1px solid #353535;
  border-radius: 8px;
  padding: 24px;
  color: #ffffff;
}
```


<details>
<summary>Code Container</summary>

A specialized container for displaying code snippets or terminal output.

```css
.code-container {
  background-color: #0a0a0a;
  border: 1px solid #353535;
  border-radius: 8px;
  padding: 16px;
  overflow-x: auto;
  font-family: "Roboto Mono", monospace;
  font-size: 14px;
  color: #ffffff;
}
```

</details>
### Inputs & Forms
*Note: No forms were visible. The following are inferred based on the existing system.*

#### Text Input
Standard text input field.

```css
.form-input {
  width: 100%;
  padding: 12px 16px;
  background-color: #151515;
  border: 1px solid #353535;
  border-radius: 4px;
  font-family: "Roboto", sans-serif;
  font-size: 16px;
  color: #ffffff;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.form-input::placeholder {
  color: #8d8d8d;
}

.form-input:focus {
  outline: none;
  border-color: #27f795;
  box-shadow: 0 0 0 2px rgba(39, 247, 149, 0.5);
}
```


<details>
<summary>Form Label</summary>

```css
.form-label {
  display: block;
  margin-bottom: 8px;
  font-family: "Roboto", sans-serif;
  font-size: 14px;
  font-weight: 400;
  color: #999999;
}
```

</details>
### Navigation

#### Top Navigation Bar
The main site header.

```css
.nav-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 24px 40px;
  background-color: #0a0a0a;
  border-bottom: 1px solid #353535;
}
```


<details>
<summary>Navigation Link</summary>

```css
.nav-link {
  color: #ffffff;
  font-family: "Roboto", sans-serif;
  font-size: 16px;
  font-weight: 400;
  text-decoration: none;
  padding: 8px 12px;
  transition: color 0.2s ease;
}

.nav-link:hover {
  color: #27f795;
}
```

</details>
### Links

#### Standard Link
A standard text link used within body copy.

```css
a.link-standard {
  color: #27f795;
  text-decoration: none;
  transition: opacity 0.2s ease;
}

a.link-standard:hover {
  opacity: 0.8;
  text-decoration: underline;
}
```

### Badges

#### Tag Badge
Used for categorizing content, like use cases.

```css
.badge-tag {
  display: inline-block;
  padding: 2px 8px;
  border: 1px solid #353535;
  border-radius: 4px;
  font-family: "Roboto Mono", monospace;
  font-size: 14px;
  color: #ffffff;
  background-color: transparent;
}
```

## 5. Layout Principles

### Spacing System
The system is based on a **4px** base unit. All padding, margins, and gaps should use multiples of this unit.
*   **Scale:** `4px`, `8px`, `12px`, `16px`, `20px`, `24px`, `32px`, `40px`, `48px`, `64px`, `128px`

#### Usage Context
*   **4px:** Micro-spacing, inside small components.
*   **8px:** Gaps between icons and text, form label margins.
*   **16px:** Standard padding within components like code blocks.
*   **24px:** Padding inside larger components like Cards; gap between grid items.
*   **32px:** Gap between related components or small content sections.
*   **64px:** Vertical padding for major content sections.
*   **128px:** Vertical padding for hero sections or to create significant separation.

### Grid & Container
_Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
*   **Max Width:** `1280px` for the main content container.
*   **Columns:** A standard 12-column grid.
*   **Gutter:** `24px` between columns.
*   **Section Padding:** `64px` top and bottom, `40px` left and right on desktop.

### Whitespace Philosophy
Whitespace is a primary design tool. Generous vertical spacing is used to segment content into digestible blocks, creating a calm, focused reading experience. The dark background enhances the effect of negative space, allowing key elements like headlines and CTAs to command attention.

### Border Radius Scale
*   **0px:** Buttons, to maintain a sharp, technical look.
*   **4px:** Small components like badges and inputs.
*   **8px:** Larger containers like cards and code blocks.

## 6. Depth & Stacking Order
The design system is intentionally flat, with no `box-shadow` properties. Depth is managed exclusively through `z-index` for overlapping elements like navigation and modals.

| Level | Treatment | Use |
| :--- | :--- | :--- |
| z-0 | `z-index: 0;` `box-shadow: none;` | Default for all page content and cards. |
| z-1 | `z-index: 10;` `box-shadow: none;` | Active content, dropdown triggers. |
| z-2 | `z-index: 20;` `box-shadow: none;` | Open dropdown menus. |
| z-3 | `z-index: 1000;` `box-shadow: none;` | Sticky navigation bar. |
| z-4 | `z-index: 1100;` `box-shadow: none;` | Modals, overlays, cookie banners. |

### Shadow Philosophy
There are no shadows. The system's aesthetic is rooted in a flat, digital, "on-screen" feel. Hierarchy and separation are achieved through color, typography, and defined borders, not through simulated depth. This reinforces the clean, functional, and unambiguous nature of the UI.

## 7. Do's and Don'ts

### Do's
*   Use `#27f795` exclusively for primary CTAs and interactive highlights.
*   Set all body text in `Roboto` at `16px` with a `400` font-weight.
*   Use `Roboto Mono` for all code snippets and terminal examples.
*   Apply an `8px` border-radius to all primary content Cards.
*   Use `#8d8d8d` for secondary text on `#0a0a0a` backgrounds.
*   Ensure Primary Buttons have `0px` border-radius for a sharp look.
*   Maintain at least `64px` of vertical padding between page sections.
*   Use the `#27f795` on `#0a0a0a` combination for maximum contrast (13.98:1).
*   Use `#353535` for all borders on Cards and Containers.

### Don'ts
*   Do not use shadows on any component; the design is completely flat.
*   Never use a font-weight other than `400` for body text.
*   Avoid using colors other than `#27f795` or `#ffffff` for interactive text.
*   Do not apply a border-radius greater than `8px` to any container.
*   Never use `#27f795` as a background for large text blocks.
*   Avoid using spacing values outside the `4px` scale (e.g., `10px`, `15px`).
*   Do not use `Roboto` font for code blocks; always use `Roboto Mono`.
*   Never use a font-size smaller than `14px` for any readable text.

## 8. Responsive Behavior
*Note: The breakpoints below are measured directly from the site's CSS. Additional standard breakpoints are included for a complete mobile-first strategy.*

### Measured & Breakpoints
| Breakpoint Name | Width | Key Changes |
| :--- | :--- | :--- |
| Mobile Small | < 480px | Single-column layout. Typography scales down. Icon-only navigation. |
| Mobile Large | 480px - 767px | Continued single-column layout. Increased padding. Full-text labels appear. |
| Tablet | 768px - 989px | Two-column layouts for cards. Navigation collapses to a hamburger menu. |
| Desktop | 990px - 1280px | Full navigation is visible. Multi-column layouts are standard. |
| Desktop Large | > 1280px | Max container width (`1280px`) is enforced. Margins increase. |

### Touch Targets
*   All interactive elements (buttons, links) must have a minimum tap area of `44px` by `44px`.
*   Ensure at least `8px` of space between adjacent tap targets.

### Collapsing Strategy
*   **Navigation:** The main navigation links collapse into a hamburger menu at `989px`. The "Sign up" Primary Button remains visible.
*   **Cards:** Card grids (`2-3` columns on desktop) stack into a single vertical column on screens below `768px`.
*   **Typography:** Heading sizes are reduced on mobile. For example, H1 (`64px`) becomes `40px`. The CSS variables `--text-h1-mobile` etc. should be used.
*   **Padding:** Section padding is reduced from `64px` on desktop to `32px` on mobile.
*   **Buttons:** Button padding may be slightly reduced on the smallest screens to prevent awkward wrapping.

## 9. Agent Prompt Guide

### Quick Color Reference
*   **Primary Action/CTA:** `#27f795`
*   **Page Background:** `#0a0a0a`
*   **Card/Container Background:** `#151515` or `#262626`
*   **Container Border:** `#353535`
*   **Primary Text:** `#ffffff`
*   **Secondary Text:** `#8d8d8d`
*   **Text on Primary CTA:** `#0a0a0a`

### Iteration Guide
1.  **CTAs:** Always use the Primary Button style (`#27f795` background, `#0a0a0a` text, `0px` radius) for the main action.
2.  **Typography:** Use `Roboto` for all UI text and `Roboto Mono` for all code. Body text is `16px`, `400` weight.
3.  **Spacing:** Use the `4px` scale for all margins and padding: `4, 8, 16, 24, 32, 64px`.
4.  **Borders:** Use `0px` radius for buttons, `8px` for cards. All borders are `1px solid #353535`.
5.  **Elevation:** The design is flat. Always use `box-shadow: none`.
6.  **Color:** Stick to the core palette. Text on dark backgrounds must be `#ffffff` or `#8d8d8d`.
7.  **Inputs:** Default inputs have a `#151515` background and a `#27f795` focus ring.
8.  **Hierarchy:** Create hierarchy with font size (`64px`, `40px`, `32px`, `24px`) and color (`#ffffff` > `#8d8d8d`), not shadows or complex layouts.
9.  **Mobile:** Below `768px`, switch to a single-column layout and use smaller, mobile-specific heading sizes.
10. **Contrast:** Ensure all text passes WCAG AA. The primary pair `#27f795` on `#0a0a0a` is AAA. The secondary text `#8d8d8d` on `#0a0a0a` is AA.