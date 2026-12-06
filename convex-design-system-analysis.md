# Convex Design System Analysis

> Source: https://www.convex.dev/  
> Measured: May 16, 2026  
> Analysis by DesignMD

---

## 1. Visual Theme & Atmosphere
Convex's design system projects a developer-first ethos, blending a dark, focused environment with vibrant, colorful accents reminiscent of modern code editors. The aesthetic is technical and precise, built on a foundation of deep charcoals (`#1e1c1a`, `#292929`) and crisp, off-white text (`#f7f1ff`). This core is punctuated by energetic splashes of pink (`#fc618d`), purple (`#948ae3`), and green (`#7bd88f`), used primarily for syntax highlighting and subtle UI cues. The typography, led by the geometric sans-serif `gtAmerica`, is clean and highly legible, with a strict hierarchy that prioritizes clarity for complex technical content.

The brand's signature is a unique juxtaposition of high-fidelity 3D illustrations against low-fi pixel art grids. This creates a nostalgic yet forward-looking feel, grounding the advanced, abstract concepts of backend development in a visual language that is both playful and familiar to its technical audience. Components are well-defined with generous corner radii (`12px` to `16px`) and subtle, multi-layered shadows, giving the UI a tangible depth. The presence of CSS keyframe animations (`slideDown`, `spin`) suggests that interactive elements are designed to be responsive and fluid, enhancing the user experience without being distracting.

### Key Characteristics
*   **Dark Mode Native:** The primary theme uses dark, low-contrast backgrounds like `#1e1c1a` with light text (`#f7f1ff`) for comfortable, long-form reading and coding sessions.
*   **Syntax-Highlighting Accents:** A vibrant palette of pink (`#fc618d`), purple (`#948ae3`), and green (`#7bd88f`) is used functionally to bring code snippets to life and as accents in the UI.
*   **Geometric & Monospace Typography:** `gtAmerica` provides a clean, technical voice for headings and body copy, while `ui-monospace` is used extensively for all code examples, reinforcing the developer focus.
*   **Pixel Art & 3D Renderings:** A distinctive combination of retro pixel-art motifs and polished 3D illustrations of UI components creates a unique visual identity.
*   **Generous Radii & Spacing:** A consistent 4px-based spacing scale and large border radii (`12px`, `16px`) on cards and containers create a soft, organized, and breathable layout.
*   **Subtle, Complex Shadows:** Elevation is achieved through multi-layered, realistic shadows, giving components like cards and modals a sense of depth and separation from the background.
*   **Functional Animation:** The use of CSS animations for actions like accordions (`slideDown`/`slideUp`) indicates a focus on smooth, meaningful micro-interactions.

## 2. Color Palette & Roles
The palette is built for a dark UI, with a clear separation between neutral backgrounds, high-contrast text, and vibrant accents for code and interactive elements.

### Primary
*   **Off-White (`#f7f1ff`)**: The primary text color on dark backgrounds, chosen for its high contrast and slightly softer feel than pure white.
*   **Nearly Black (`#141414`)**: The primary text color on light backgrounds and a common choice for dark UI surface colors.

### Accent Colors
*   **Pink (`#fc618d`)**: A bright, energetic pink used for syntax highlighting and occasional UI accents.
*   **Purple (`#948ae3`)**: A medium purple, used for syntax highlighting and to draw attention to specific keywords or links.
*   **Green (`#7bd88f`)**: A clear, friendly green used for success states and syntax highlighting.
*   **Orange (inferred from CTA, similar to `--color-congoPink: #ff867e`)**: A warm, high-visibility color reserved for the most important calls-to-action.

### Neutral Scale
*   **Deep Charcoal (`#1e1c1a`)**: The foundational dark background color for many sections.
*   **Dark Grey (`#292929`)**: A slightly lighter dark background, used for cards and secondary surfaces to create subtle depth.
*   **Mid Grey (`#525053`)**: A low-contrast text color for secondary information or disabled states on dark backgrounds.
*   **Light Grey (`#bab6c0`)**: A high-contrast light grey for secondary text on dark backgrounds.
*   **Off-White (`#ffffff`)**: Used for light-themed sections and primary light buttons.

### Surface & Borders
*   **Subtle Border (`#38383a`)**: A very subtle border color for separating elements on dark backgrounds.

## 3. Typography Rules

### Font Family
*   **Primary**: `gtAmerica`, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol"
*   **Monospace**: `ui-monospace`, `monospace`

### Hierarchy
| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Display | `gtAmerica` | 40px | 700 | 1.2 | -0.02em | Main page titles (H1). |
| H2 | `gtAmerica` | 28px | 700 | 1.25 | -0.01em | Major section headings. |
| H3 | `gtAmerica` | 20px | 400 | 1.4 | normal | Sub-section headings. |
| H4 | `gtAmerica` | 18px | 500 | 1.5 | normal | Minor headings or emphasized text. |
| Body | `gtAmerica` | 16px | 400 | 1.6 | normal | Default text for paragraphs. |
| Caption | `gtAmerica` | 13px | 400 | 1.5 | normal | Helper text, metadata, small labels. |
| Code/Mono | `ui-monospace` | 13px | 400 | 1.5 | normal | Used for all code blocks and inline code. |

### Principles
*   **Clarity First**: The primary goal is legibility of technical content. The type scale has clear distinctions between levels.
*   **Conservative Weighting**: Bold (`700`) is used sparingly for top-level headings only, creating significant impact. Most other text uses `400` or `500`, preventing visual clutter.
*   **Code as a First-Class Citizen**: Monospaced fonts are used extensively and styled with the same care as prose, reflecting the product's nature.
*   **Generous Line Height**: Line heights are generally `1.5` or higher for body copy, ensuring comfortable reading of dense paragraphs.

## 4. Component Stylings

### Buttons

#### Primary Button (Light)
The default high-contrast button for dark backgrounds, used for primary actions like "Start building".

```css
.btn-primary-light {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 12px 24px;
  background-color: #ffffff;
  color: #141414;
  font-family: 'gtAmerica', sans-serif;
  font-size: 16px;
  font-weight: 500;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: transform 0.15s ease-out, background-color 0.15s ease-out;
}

.btn-primary-light:hover {
  transform: translateY(-2px);
  background-color: #f1f1f1; /* Inferred from standard practice */
}

.btn-primary-light:active {
  transform: translateY(0);
}
```


<details>
<summary>Primary Button (Dark)</summary>

Used on lighter backgrounds or as a secondary action in dark sections.

```css
.btn-primary-dark {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 12px 24px;
  background-color: #1e1c1a;
  color: #f7f1ff;
  font-family: 'gtAmerica', sans-serif;
  font-size: 16px;
  font-weight: 500;
  border: 1px solid #38383a;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.15s ease-out;
}

.btn-primary-dark:hover {
  background-color: #292929;
}
```

</details>

<details>
<summary>Accent Button</summary>

Reserved for the most important conversion actions on the page.

```css
.btn-accent {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 16px 32px;
  background-color: #ff867e; /* Using --color-congoPink from vars */
  color: #141414;
  font-family: 'gtAmerica', sans-serif;
  font-size: 16px;
  font-weight: 500;
  border: none;
  border-radius: 33554400px; /* Pill shape */
  cursor: pointer;
  transition: transform 0.15s ease-out, box-shadow 0.15s ease-out;
}

.btn-accent:hover {
  transform: translateY(-2px);
  box-shadow: 0 4px 12px rgba(255, 134, 126, 0.3);
}
```

</details>
### Cards & Containers

#### Standard Card (Dark)
Used for testimonials, feature callouts, and grouping related content.

```css
.card-dark {
  background-color: #292929;
  border: 1px solid #38383a;
  border-radius: 16px;
  padding: 24px;
  box-shadow: rgba(0, 0, 0, 0.1) 0px 4px 6px -1px, rgba(0, 0, 0, 0.1) 0px 2px 4px -2px;
}
```


<details>
<summary>Code Block Container</summary>

A signature component used to display code snippets with syntax highlighting.

```css
.code-container {
  background-color: #1e1c1a;
  border-radius: 12px;
  padding: 16px;
  overflow: hidden;
  box-shadow: rgba(255, 255, 255, 0.2) 0px 0px 30px 0px inset;
  border: 1px solid #38383a;
}

.code-container pre {
  font-family: 'ui-monospace', monospace;
  font-size: 13px;
  line-height: 1.6;
  color: #bab6c0;
}
```

</details>
### Inputs & Forms

#### Text Input
Standard input field for forms.

```css
.form-input {
  width: 100%;
  padding: 10px 16px;
  background-color: #292929;
  color: #f7f1ff;
  font-family: 'gtAmerica', sans-serif;
  font-size: 16px;
  border: 1px solid #38383a;
  border-radius: 8px;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.form-input::placeholder {
  color: #a9a9ac;
}

.form-input:focus {
  outline: none;
  border-color: #948ae3;
  box-shadow: 0 0 0 3px rgba(148, 138, 227, 0.3);
}
```

### Navigation

#### Top Navigation Bar
The main site header, sticky to the top of the viewport.

```css
.nav-header {
  position: sticky;
  top: 0;
  z-index: 50;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 32px;
  background-color: rgba(20, 20, 20, 0.8); /* Semi-transparent background */
  backdrop-filter: blur(8px);
  border-bottom: 1px solid #38383a;
}
```


<details>
<summary>Navigation Link</summary>

```css
.nav-link {
  padding: 8px 12px;
  color: #f7f1ff;
  font-family: 'gtAmerica', sans-serif;
  font-size: 16px;
  font-weight: 500;
  text-decoration: none;
  border-radius: 8px;
  transition: color 0.2s ease, background-color 0.2s ease;
}

.nav-link:hover {
  color: #ffffff;
  background-color: #292929;
}
```

</details>
### Links

#### Standard Link
Inline text links within body copy.

```css
a.link-standard {
  color: #948ae3;
  text-decoration: none;
  border-bottom: 1px solid transparent;
  transition: border-color 0.2s ease;
}

a.link-standard:hover {
  border-bottom-color: #948ae3;
}
```

### Badges

#### Status Badge
Small, pill-shaped tags for categorization.

```css
.badge {
  display: inline-block;
  padding: 4px 10px;
  font-family: 'gtAmerica', sans-serif;
  font-size: 12px;
  font-weight: 500;
  line-height: 1.4;
  border-radius: 4px;
  border: 1px solid #848185;
  background-color: #ffffff;
  color: #141414;
}
```

## 5. Layout Principles

### Spacing System
The system is based on a 4px unit. All padding, margins, and gaps should use multiples of this base unit.
*   **Scale**: `4px`, `8px`, `12px`, `16px`, `20px`, `24px`, `32px`, `40px`, `48px`, `64px`

#### Usage Context
*   **4px**: Gaps between icons and text, fine-tuning alignment.
*   **8px**: Gaps between small elements, padding within small buttons.
*   **12px, 16px**: Component-internal padding (e.g., inputs, cards), gaps between list items.
*   **24px**: Standard padding within larger cards, gap between related components.
*   **32px, 40px**: Gaps between distinct components or small sections.
*   **48px, 64px**: Vertical spacing between major content sections.

### Grid & Container
_Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
*   **Max Width**: `1280px`
*   **Columns**: 12-column grid for primary content areas.
*   **Gutter**: `24px`
*   **Section Padding**: `64px` vertical padding for most sections, with horizontal padding of `32px` on smaller screens.

### Whitespace Philosophy
Whitespace is used generously to create a calm, focused reading experience. Large vertical gaps between sections guide the user's eye down the page, while consistent internal padding within components maintains a sense of order and structure. The layout avoids feeling cramped, even when displaying dense information like code blocks.

### Border Radius Scale
*   **3px, 4px**: Used for small, tight elements like badges or tags.
*   **8px**: The standard radius for interactive elements like buttons and inputs.
*   **12px**: For medium-sized containers like code blocks.
*   **16px**: For large containers and cards, such as testimonials.
*   **33554400px (Pill)**: Reserved for prominent, standalone call-to-action buttons.

## 6. Depth & Elevation
Depth is created with a sophisticated, multi-layered shadow system and a well-defined z-index scale.

| Level | Treatment | Use |
| :--- | :--- | :--- |
| z-10 | `box-shadow: rgba(0, 0, 0, 0.1) 0px 4px 6px -1px, rgba(0, 0, 0, 0.1) 0px 2px 4px -2px;` | Default interactive elements, standard cards. |
| z-20 | `box-shadow: rgba(0, 0, 0, 0.07) 0px 8px 8px 0px, rgba(0, 0, 0, 0.1) 0px 3.2px 3.4px 0px;` | Hovered cards, elements needing more prominence. |
| z-50 | `border-bottom: 1px solid #38383a;` | Sticky navigation header. |
| z-200 | `box-shadow: rgba(0, 0, 0, 0.19) 0px 16px 17px 0px, rgba(0, 0, 0, 0.16) 0px 8px 8px 0px;` | Dropdown menus, tooltips, modals. |

### Shadow Philosophy
Shadows are subtle and complex, often composed of multiple layers to create a realistic sense of depth. They are used to lift interactive elements and cards off the dark backgrounds, providing separation and indicating interactivity. The complexity of the shadow strings suggests a "less is more" approach, where shadows are applied thoughtfully rather than universally. An inset shadow (`rgba(255, 255, 255, 0.2) 0px 0px 30px 0px inset`) is a signature effect for code containers, giving them an inner glow.

## 7. Do's and Don'ts

### Do
*   Use `#f7f1ff` text on `#1e1c1a` backgrounds for primary body copy.
*   Apply a `16px` border-radius to all major content cards.
*   Use the `4px` base spacing scale for all margins and paddings.
*   Reserve the `700` font weight for `40px` and `28px` headings only.
*   Use `ui-monospace` at `13px` for all code snippets.
*   Apply the inset `rgba(255, 255, 255, 0.2) 0px 0px 30px 0px inset` shadow to Code Block Containers.
*   Use `#948ae3` for standard inline links.
*   Ensure Primary Buttons have `12px` vertical and `24px` horizontal padding.
*   Use `z-index: 50` for the sticky navigation header.
*   Use the pill-shaped radius (`33554400px`) only for high-priority accent CTAs.

### Don't
*   Use `#525053` for body text on dark backgrounds; it fails contrast checks.
*   Introduce arbitrary spacing values like `10px` or `18px`.
*   Apply border radii other than `4px`, `8px`, `12px`, `16px`, or pill.
*   Use `gtAmerica` font for code blocks.
*   Use the accent pink (`#fc618d`) for body text links.
*   Create cards with less than `24px` of internal padding.
*   Use shadows on flat, static text content.
*   Make buttons smaller than `8px` corner radius.
*   Use pure `#000000` for large background areas; prefer `#1e1c1a`.
*   Forget to apply a `:focus` style with a `#948ae3` outline to form inputs.

## 8. Responsive Behavior
### Breakpoints
| Breakpoint Name | Width | Key Changes |
| :--- | :--- | :--- |
| Mobile Small | < 375px | Reduce typography scale, use full-width buttons. |
| Mobile Large | 375px - 767px | Stack multi-column layouts, collapse nav to hamburger menu. Reduce section padding to `32px`. |
| Tablet | 768px - 1023px | Re-introduce 2-column layouts. Nav may remain collapsed. Increase horizontal padding. |
| Desktop | 1024px - 1439px | Full desktop experience. Expanded navigation. Max container width (`1280px`) takes effect. |
| Desktop Large | ≥ 1440px | Increase horizontal margins around the main container. No major layout changes. |

### Touch Targets
*   Minimum touch target size for all interactive elements (buttons, links) should be `44px` by `44px`.
*   Ensure at least `8px` of space between adjacent touch targets.

### Collapsing Strategy
*   **Navigation**: The top-level links collapse into a hamburger menu icon on mobile. The "Log in" button may remain visible.
*   **Cards**: Multi-column card grids stack into a single vertical column on mobile.
*   **Typography**: The base font size may reduce to `15px` on mobile. Heading sizes should be scaled down proportionally.
*   **Padding**: Reduce section padding from `64px` to `32px` on mobile. Reduce card padding from `24px` to `16px`.
*   **Forms**: Inputs and buttons in forms should be full-width on mobile for easier interaction.

## 9. Agent Prompt Guide

### Quick Color Reference
*   **Dark Background**: `#1e1c1a`
*   **Card Background**: `#292929`
*   **Primary Text (on dark)**: `#f7f1ff`
*   **Primary Text (on light)**: `#141414`
*   **Accent Pink**: `#fc618d`
*   **Accent Purple / Link**: `#948ae3`
*   **Accent Green**: `#7bd88f`
*   **Primary CTA Background**: `#ff867e` (inferred)

### Iteration Guide
1.  **Always** use a dark background (`#1e1c1a` or `#292929`) with light text (`#f7f1ff`).
2.  **Always** set body text in `gtAmerica` at `16px` with `400` weight.
3.  **Always** use `ui-monospace` at `13px` for any code.
4.  **Always** use the spacing scale: `4, 8, 12, 16, 24, 32, 64px`.
5.  **Always** use one of four border radii: `4px` (badges), `8px` (buttons/inputs), `16px` (cards), or pill.
6.  **Always** give standard cards a `16px` radius, `24px` padding, and background of `#292929`.
7.  **Always** style primary buttons with an `8px` radius and `12px 24px` padding.
8.  **Always** use `#948ae3` for inline text links.
9.  **Always** apply a subtle, multi-layered shadow to elevated cards.
10. **Always** stack two-column layouts into a single column on screens narrower than `768px`.
11. **Always** check text contrast; `#f7f1ff` on `#1e1c1a` is the primary high-contrast pair.
12. **Always** give code blocks a `12px` radius and the signature inset shadow.