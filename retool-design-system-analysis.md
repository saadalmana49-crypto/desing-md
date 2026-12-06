# Retool Design System Analysis

> Source: https://retool.com/  
> Measured: May 16, 2026  
> Analysis by DesignMD

---

## 1. Visual Theme & Atmosphere
Retool's design system projects a confident, developer-first aesthetic built on a high-contrast dark theme. The foundation is not pure black, but a deep charcoal (`#151515`), which reduces eye strain while maintaining a serious, focused atmosphere. This is paired with a warm, parchment-like off-white (`#e9ebdf`) for all text and primary calls-to-action, creating a signature look that is both technical and surprisingly approachable. The typography is sharp and hierarchical, using distinct fonts for headings (`saansFont`) and body (`ui-sans-serif`) to ensure clarity and structure. The overall feeling is that of a powerful, precise, and reliable tool built for professionals.

The system eschews decorative flair like gradients or shadows in favor of functional clarity. Depth is communicated through explicit z-index layering for UI elements like the navigation bar, rather than simulated elevation. Interactivity is conveyed through subtle opacity shifts and transform effects on hover and active states. The presence of autoplaying video in the hero and numerous CSS keyframe animations (e.g., `shimmer-text`, `slide-out-in`) indicates that motion is used thoughtfully to guide attention and add a layer of polish without being distracting. The signature visual element is the combination of the charcoal-and-parchment color scheme with the ubiquitous, fully-rounded "pill" shape (`border-radius: 9999px`) for all primary and secondary buttons.

### Key Characteristics
*   **High-Contrast Dark Mode:** A base of deep charcoal (`#151515`) with warm off-white text (`#e9ebdf`) for excellent readability and a distinct brand feel.
*   **Flat, Shadowless UI:** The design is strictly flat. Depth is achieved through color and z-index stacking, not box-shadows, creating a clean, digital-native look.
*   **Pill-Shaped CTAs:** Primary and secondary buttons are consistently styled with a `border-radius: 9999px`, making them a recognizable and recurring interactive element.
*   **Dual-Font Typography:** A clear separation between headings (`saansFont`) and body copy (`ui-sans-serif`) establishes a strong, easy-to-follow hierarchy.
*   **Systematic Spacing:** A strict 4px-based scale (`4, 8, 12, 16, 24, 32px...`) is used for all layout and component spacing, ensuring rhythmic consistency.
*   **Subtle, Purposeful Motion:** Autoplaying videos and CSS keyframe animations are used to enhance user experience and highlight key features without overwhelming the user.
*   **Minimalist Iconography:** Icons are simple, monochrome (`#e9ebdf`), and line-based, serving a purely functional purpose.

## 2. Color Palette & Roles
The palette is concise and built for clarity in a dark UI. A warm off-white serves as the primary "light" color, used for text and inverted CTAs against a deep charcoal background.

### Primary
*   **Parchment (`#e9ebdf`)**: The primary color for all text and the background of main call-to-action buttons. It provides a warm, high-contrast alternative to pure white.
*   **Charcoal (`#151515`)**: The primary background color for the entire application and the text color on primary buttons.

### Accent Colors
*   **Deep Teal (`#0e352c`)**: A dark, subtle accent color used for container backgrounds to differentiate special content sections.
*   **Muted Teal (`#185849`)**: A slightly lighter accent, used sparingly for highlights or secondary content areas.

### Interactive
*   **White Hover (`#ffffff`)**: Used as the hover state background for primary buttons, providing a clear, bright feedback mechanism.
*   **Hover Opacity (`opacity: 0.7`)**: A common hover state for links and secondary elements, creating a subtle dimming effect.

### Neutral Scale
*   **Near Black (`#0e0e0e`)**: The darkest background color, used for subtle depth or in the footer.
*   **Charcoal (`#151515`)**: The main background color of the UI.
*   **Dark Gray (`#242424`)**: A secondary background color, used for cards or contained sections to lift them off the primary background.
*   **Parchment (`#e9ebdf`)**: The primary text color.
*   **Light Gray (`#cbccc4`)**: Secondary text color for less important information or subheadings.
*   **Muted Gray (`#b6b8af`)**: Tertiary text color.
*   **Border Gray (`#8b867f`)**: Used for borders on secondary buttons and other subtle dividers.

## 3. Typography Rules

### Font Family
*   **Headings**: `saansFont`, with a fallback to a standard system sans-serif stack.
*   **Body**: `ui-sans-serif`, a system font stack that ensures optimal rendering on any device.
*   **Monospace**: `ui-monospace`, `Menlo`, `Monaco`, `"Cascadia Mono"`, `"Segoe UI Mono"`, `"Roboto Mono"`, `"Oxygen Mono"`, `"Ubuntu Monospace"`, `"Source Code Pro"`, `"Fira Mono"`, `"Droid Sans Mono"`, `"Courier New"`, monospace.

### Hierarchy
| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Display | `saansFont` | 72px | 380 | 1.1 | -0.022em | For primary hero headlines. |
| H1 | `saansFont` | 48px | 380 | 1.2 | -0.02em | Main page and section titles. |
| H2 | `saansFont` | 36px | 400 | 1.25 | -0.01em | Major section headings. |
| H3 | `saansFont` | 24px | 400 | 1.3 | Normal | Sub-section headings. |
| H4 | `ui-sans-serif` | 18px | 400 | 1.4 | Normal | Minor headings or emphasis text. |
| Body | `ui-sans-serif` | 16px | 400 | 1.5 | Normal | Default text for all paragraphs. |
| Caption | `ui-sans-serif` | 14px | 400 | 1.5 | Normal | Helper text, labels, metadata. |
| Small | `ui-sans-serif` | 12px | 400 | 1.5 | Normal | Legal text, fine print. |

### Principles
*   **Clear Role Distinction**: Headings use the `saansFont` for a strong, architectural feel, while all body and functional text use the highly-legible `ui-sans-serif` system font. This creates an immediate and effortless sense of hierarchy.
*   **Optimized for Dark UI**: Text is never pure white, using the warmer `#e9ebdf` to reduce harsh contrast. Generous line height (1.5 for body) ensures paragraphs are easy to read.
*   **Negative Letter Spacing on Display**: Large display sizes (`> 48px`) use negative letter spacing for tighter, more impactful headlines.

## 4. Component Stylings

### Buttons
Buttons are a core component, defined by their pill shape and high-contrast color schemes.

#### Primary Button
The main call-to-action. A light button on a dark background.

```css
.btn-primary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 40px; /* Inferred from visual hierarchy */
  padding: 0 20px;
  background-color: var(--btn-primary-default-background, #e9ebdf);
  color: var(--btn-primary-default-text, #151515);
  font-family: ui-sans-serif, system-ui, sans-serif;
  font-size: 14px;
  font-weight: 400;
  border: 1px solid #151515;
  border-radius: 9999px;
  cursor: pointer;
  text-decoration: none;
  transition: background-color 0.2s ease-in-out;
}

.btn-primary:hover {
  background-color: var(--btn-primary-hover-background, #ffffff);
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
```


<details>
<summary>Secondary Button</summary>

Used for secondary actions, with a transparent background and a subtle border.

```css
.btn-secondary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  height: 40px; /* Inferred from visual hierarchy */
  padding: 0 20px;
  background-color: transparent;
  color: #e9ebdf;
  font-family: ui-sans-serif, system-ui, sans-serif;
  font-size: 14px;
  font-weight: 400;
  border: 1px solid #8b867f;
  border-radius: 9999px;
  cursor: pointer;
  text-decoration: none;
  transition: border-color 0.2s ease-in-out, color 0.2s ease-in-out;
}

.btn-secondary:hover {
  border-color: #cbccc4;
  color: #cbccc4;
}

.btn-secondary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
```

</details>
### Cards & Containers
Cards are defined by a subtle change in background color and a soft border radius.

```css
.card {
  background-color: #242424;
  border-radius: 12px;
  padding: 24px;
  border: 1px solid transparent; /* No visible border by default */
}

.card-highlight {
  background-color: #0e352c; /* Accent background */
  border-radius: 12px;
  padding: 32px;
}
```

### Inputs & Forms
Inputs follow the pill-shaped motif for search and other standalone actions.

```css
.form-label {
  display: block;
  font-family: ui-sans-serif, system-ui, sans-serif;
  font-size: 14px;
  font-weight: 400;
  color: #cbccc4;
  margin-bottom: 8px;
}

.text-input {
  width: 100%;
  height: 40px;
  padding: 0 16px;
  background-color: #242424;
  color: #e9ebdf;
  font-family: ui-sans-serif, system-ui, sans-serif;
  font-size: 14px;
  border: 1px solid #433e38;
  border-radius: 8px;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.text-input::placeholder {
  color: #8b867f;
}

.text-input:focus {
  outline: none;
  border-color: #518dd2; /* Inferred focus color */
  box-shadow: 0 0 0 2px rgba(59, 130, 246, 0.5); /* Corresponds to focus:ring-2 */
}
```

### Navigation
The top navigation bar is fixed and uses z-index to remain above content.

```css
.nav-bar {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 32px;
  height: 72px; /* Inferred */
  background-color: rgba(0, 0, 0, 0.75); /* var(--nav-scrolled-background) */
  backdrop-filter: blur(8px);
  z-index: 1500; /* From zIndexValues token */
}

.nav-link {
  font-family: ui-sans-serif, system-ui, sans-serif;
  font-size: 16px;
  font-weight: 400;
  color: #e9ebdf;
  text-decoration: none;
  padding: 8px 12px;
  transition: opacity 0.2s ease;
}

.nav-link:hover {
  opacity: 0.7;
}
```

### Links

```css
.link {
  color: #e9ebdf;
  text-decoration: none;
  border-bottom: 1px solid transparent;
  transition: border-color 0.2s ease;
}

.link:hover {
  border-bottom-color: #e9ebdf;
}

.link-secondary {
  color: #cbccc4;
  text-decoration: underline;
  text-underline-offset: 4px;
  text-decoration-color: #8b867f;
  transition: color 0.2s ease, text-decoration-color 0.2s ease;
}

.link-secondary:hover {
  color: #e9ebdf;
  text-decoration-color: #e9ebdf;
}
```

### Badges

```css
.badge {
  display: inline-flex;
  align-items: center;
  padding: 4px 12px;
  font-size: 12px;
  font-weight: 500; /* Inferred for emphasis */
  line-height: 1;
  border-radius: 9999px;
  background-color: #242424;
  color: #e9ebdf;
  border: 1px solid #433e38;
}

.badge-accent {
  background-color: #0e352c;
  color: #f7f8f4;
  border: none;
}
```

## 5. Layout Principles

### Spacing System
The layout is governed by a 4px base unit. All padding, margins, and gaps should use multiples of this unit.
*   **Scale**: 4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80 (all in px).
*   **Usage Context**:
    *   `4px`: Micro-spacing within components (e.g., between an icon and text).
    *   `8px`: Gaps between related small elements (e.g., form labels and inputs).
    *   `12px`: Padding inside smaller buttons and badges.
    *   `16px`: Standard paragraph margins; padding for navigation links.
    *   `24px`: Standard padding for cards and containers.
    *   `32px`: Gaps between distinct components or items in a grid.
    *   `48px`: Gaps between larger layout sections.
    *   `64px`, `80px`: Vertical spacing for major content sections.

### Grid & Container
_Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
*   **Max Width**: `1440px`. The main content is centered within this container.
*   **Columns**: A 12-column grid is likely used for flexible layouts.
*   **Gutter**: `24px` or `32px` between columns.
*   **Section Padding**: `64px` or `80px` of vertical padding for major page sections.

### Whitespace Philosophy
Whitespace is a primary tool for creating structure and focus. Generous spacing between sections and components prevents the dense, information-rich UI from feeling cluttered. It guides the user's eye and allows headlines and key visuals to have maximum impact.

### Border Radius Scale
*   `4px`, `6px`: Small elements, internal component radii.
*   `8px`: Standard radius for inputs and smaller containers.
*   `12px`: Default radius for cards and larger containers.
*   `36px`: Used for larger, uniquely shaped containers.
*   `9999px`: The "pill" shape, reserved exclusively for buttons and badges.

## 6. Depth & Elevation
Retool employs a flat design system. Elevation is not communicated with shadows but with a strict `z-index` hierarchy for layering interface elements like navigation and modals.

| Level | Treatment | Use |
| :--- | :--- | :--- |
| z-0 | `z-index: 0;` | Default page content, text, and images. |
| z-1 | `z-index: 10;` | Interactive elements or overlays within a component. |
| z-2 | `z-index: 20;` | Active elements or dropdown menus. |
| z-3 | `z-index: 50;` | Special UI elements like floating cursors or toolbars. |
| z-4 | `z-index: 1500;` | Global Navigation Bar. |
| z-5 | `z-index: 2000;` | Modals and full-screen overlays. |
| z-6 | `z-index: 9999;` | Highest level, for debugging tools or special cursor effects. |

### Shadow Philosophy
The philosophy is to completely avoid `box-shadow`. The interface is intentionally flat to feel digital-native and focused. The absence of shadows reinforces the structure provided by color, typography, and spacing. Any sense of depth comes from the layering of elements along the z-axis, which is reserved for critical UI controls.

## 7. Do's and Don'ts

### Do's
*   Use `#e9ebdf` text on `#151515` backgrounds for all primary content.
*   Apply a `9999px` border-radius to all Primary and Secondary Buttons.
*   Use the `saansFont` exclusively for headings `24px` or larger.
*   Reserve `#0e352c` for background accents on special content Cards.
*   Use only the `4px` base spacing scale for all margins and paddings.
*   Ensure all interactive links have a `:hover` state, like `opacity: 0.7`.
*   Use `16px` `ui-sans-serif` at `400` weight for all body copy.
*   Use `#8b867f` for the border on the Secondary Button.
*   Add `24px` of padding inside standard Cards.
*   Set the global navigation bar to `z-index: 1500`.

### Don'ts
*   Do not apply `box-shadow` to any element; the system is flat.
*   Never use `#8b867f` for body text on a `#151515` background.
*   Avoid inventing spacing values; stick to the `8, 16, 24, 32px` scale.
*   Do not use `pxGroteskFont` or `saansFont` for body copy smaller than `24px`.
*   Never give a Primary Button a `border-radius` less than `9999px`.
*   Do not use pure `#000000` for backgrounds; use `#151515` or `#242424`.
*   Avoid using accent color `#185849` for primary CTA buttons.
*   Don't use a font weight other than `400` for body text.
*   Never use a border on the Primary Button that isn't `#151515`.
*   Do not use a font size larger than `72px` for any heading.

## 8. Responsive Behavior
_Note: breakpoints below are based on measurements from the source CSS and are not suggestions._

### Breakpoints
| Breakpoint Name | Width | Key Changes |
| :--- | :--- | :--- |
| Mobile Small | < 640px | Single-column layout. Typography scales down. Hamburger menu for navigation. |
| Mobile Large | ≥ 640px | Grids may expand to two columns. Spacing remains tight. |
| Tablet | ≥ 768px | Main navigation links might become visible. Grids become more complex. |
| Desktop | ≥ 1024px | Full desktop experience. Max-width container is active. |
| Desktop Large | ≥ 1280px | Increased whitespace and padding around the max-width container. |
| Desktop XL | ≥ 1440px | Layout adjusts for very wide screens, potentially with wider side margins. |

### Touch Targets
*   Buttons and interactive elements should have a minimum height of `40px`.
*   Ensure at least `8px` of space between tappable elements.
*   Links embedded in text should have ample line-height (`1.5`) to be easily tapped.

### Collapsing Strategy
*   **Navigation**: The main navigation links collapse into a hamburger menu on mobile. The "Sign in" and "Start for free" CTAs remain visible in the header.
*   **Cards**: Multi-column card layouts stack vertically into a single column on mobile.
*   **Typography**: Display fonts (`72px`, `48px`) are scaled down significantly on mobile to prevent text overflow.
*   **Padding**: Section padding is reduced from `64px`/`80px` to `32px`/`48px` on mobile.
*   **Forms**: Inputs take up the full width of the screen for easier interaction.
*   **Spacing**: Gaps in grids and layouts are reduced to `16px` or `24px` on mobile.

## 9. Agent Prompt Guide
Use this guide for quick reference when generating components or layouts.

### Quick Color Reference
*   **Primary Background**: `#151515`
*   **Primary Text/CTA Background**: `#e9ebdf`
*   **Primary CTA Text**: `#151515`
*   **Secondary Text**: `#cbccc4`
*   **Secondary Border**: `#8b867f`
*   **Card Background**: `#242424`
*   **Accent Background**: `#0e352c`

### Iteration Guide
1.  **Always use a dark background**: The primary background is `#151515`.
2.  **All primary/secondary buttons are pills**: Use `border-radius: 9999px`.
3.  **Primary CTA is inverted**: Use `#e9ebdf` background with `#151515` text.
4.  **No shadows**: The design is 100% flat. Do not use `box-shadow`.
5.  **Use the 4px spacing scale**: All margins/paddings must be multiples of 4 (e.g., `16px`, `24px`, `32px`).
6.  **Headings use `saansFont`**: For text `24px` and larger.
7.  **Body text uses `ui-sans-serif`**: For text `18px` and smaller, always at `400` weight.
8.  **Default card background is `#242424`**: With a `12px` border-radius.
9.  **Navigation is `z-index: 1500`**: It must float above all page content.
10. **Hover states are subtle**: Use `opacity: 0.7` for links or a brighter color for buttons (`#ffffff` for primary).
11. **Text contrast is critical**: Use `#e9ebdf` on `#151515` for primary text.
12. **Mobile layouts stack**: Convert multi-column grids to single-column layouts below `768px`.