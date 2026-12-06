# Dub.co Design System Analysis

> Source: https://dub.co/  
> Measured: May 16, 2026  
> Analysis by DesignMD

---

## 1. Visual Theme & Atmosphere
Dub.co's design system projects an atmosphere of clean, technical precision blended with modern user-centric softness. The aesthetic is rooted in a B2B SaaS context, but it avoids feeling sterile or corporate. This is achieved through a thoughtful combination of a geometric sans-serif, `Inter`, for UI and body copy, and a more characterful geometric font, `satoshi`, for display headings. The interface is exceptionally spacious, utilizing a consistent 4px-based spacing scale and a limited palette of neutral grays on a bright `#ffffff` canvas. The entire system feels intentional and developer-aware, prioritizing clarity and performance.

The brand's signature is its pervasive use of soft, rounded corners, with `8px` and `12px` radii applied consistently to buttons, inputs, and cards. This creates a friendly, approachable feel that counterbalances the technical nature of the product. Depth is applied sparingly with a single, subtle shadow style (`0px 1px 2px rgba(0,0,0,0.05)`), keeping the UI feeling light and grounded. Subtle CSS keyframe animations like `fade-in` and `accordion-down` provide smooth feedback for user interactions without being distracting, reinforcing the sense of a polished, responsive tool.

### Key Characteristics
*   **Dual Font System:** Headings are set in the `satoshi` typeface for a touch of personality, while all body and UI text uses the highly-legible `Inter`.
*   **Soft Geometry:** A consistent application of `8px` and `12px` border radii on all containers, cards, and buttons defines the friendly, modern aesthetic.
*   **Subtle Depth:** Elevation is minimal, relying on a single, soft box-shadow and thin, light-gray borders (`#e5e5e5`) to define component boundaries.
*   **Neutral-Dominant Palette:** The color scheme is overwhelmingly neutral, using shades of gray from `#0a0a0a` to `#fafafa`. Small, vibrant accents (`#3b82f6`, `#16a34a`) are reserved for status indicators and icons.
*   **Product-as-Hero:** Visuals consist almost exclusively of clean, well-composed screenshots of the application's UI, emphasizing the product's capabilities directly.
*   **Functional Animation:** Motion is present through CSS keyframe animations (`fade-in`, `popover-in`) that enhance usability by providing clear feedback on interactions. No decorative or large-scale animations are used.
*   **Iconography:** Icons are monochrome, geometric, and line-based with a consistent stroke weight, used to clarify actions and features.

## 2. Color Palette & Roles
The palette is built on a foundation of black, white, and a comprehensive neutral gray scale. Color is used sparingly and with purpose, primarily for status indicators and interactive elements.

### Primary
*   **Black (#0a0a0a)** — The primary text color and the background for primary call-to-action buttons. Provides the highest contrast.
*   **White (#ffffff)** — The primary background color for the entire application and the text color on dark backgrounds.

### Accent Colors
*   **Blue (#3b82f6)** — Used for informational status badges, links, and focus rings.
*   **Green (#16a34a)** — Used for success states, such as "Verified" badges or success notifications.
*   **Orange (#fb923c)** — A warm accent used for small icons or secondary feature highlights.
*   **Purple (#a855f7)** — A secondary accent used for icons and feature differentiation.

### Neutral Scale
*   **Near Black (#171717)** — A slightly softer black for secondary headings and important text.
*   **Text Gray (#262626)** — Standard high-emphasis body text.
*   **Medium Gray (#525252)** — Used for secondary body text, descriptions, and captions.
*   **Light Gray (#737373)** — Used for placeholder text and disabled or tertiary information.
*   **Muted Gray (#a3a3a3)** — Used for subtle text and non-interactive icons.

### Surface & Borders
*   **Border Gray (#e5e5e5)** — The default border color for cards, inputs, and secondary buttons.
*   **Subtle Fill (#f5f5f5)** — A very light gray background used for secondary content areas or selected states.
*   **Muted Fill (#fafafa)** — An alternative light background, often used for hover states on list items.

## 3. Typography Rules

### Font Family
*   **Headings**: `satoshi`, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif
*   **Body & UI**: `Inter`, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif
*   **Monospace**: `ui-monospace`, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace

### Hierarchy
| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Display** | `satoshi` | 48px | 400 | 1.2 | -0.5px | Primary page titles (H1). |
| **H2** | `satoshi` | 30px | 400 | 1.3 | -0.3px | Section headings. |
| **H3** | `satoshi` | 20px | 500 | 1.4 | normal | Sub-section headings. |
| **H4** | `Inter` | 18px | 500 | 1.5 | normal | Card titles, important labels. |
| **Body Large** | `Inter` | 18px | 400 | 1.6 | normal | Hero section descriptions. |
| **Body** | `Inter` | 16px | 400 | 1.6 | normal | Default text for paragraphs. |
| **Small/UI** | `Inter` | 14px | 500 | 1.5 | normal | Button text, navigation links, labels. |
| **Caption** | `Inter` | 12px | 400 | 1.5 | normal | Helper text, metadata, tooltips. |

### Principles
*   **Clear Separation of Roles:** `satoshi` is strictly for headings to establish a unique brand voice. `Inter` is used everywhere else for its superior legibility at all sizes.
*   **Light Weights:** The system favors regular (400) and medium (500) weights. Bolder weights are avoided, contributing to the open, airy feel.
*   **Generous Line Height:** Line heights are consistently generous (1.5-1.6), ensuring excellent readability in long-form text and spaciousness in UI components.
*   **Responsive Sizing:** While the base sizes are generous, the system scales them down gracefully on smaller viewports to maintain a comfortable reading experience.

## 4. Component Stylings

### Buttons

#### Primary Button
The primary CTA is high-contrast black. It's used for the most important actions like "Start for free" or "Sign up".

```css
.btn-primary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 10px 20px;
  font-family: "Inter", sans-serif;
  font-size: 14px;
  font-weight: 500;
  color: #ffffff;
  background-color: #0a0a0a;
  border: 1px solid #0a0a0a;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.btn-primary:hover {
  background-color: #262626;
}

.btn-primary:focus-visible {
  outline: 2px solid transparent;
  outline-offset: 2px;
  box-shadow: 0 0 0 4px rgba(59, 130, 246, 0.5); /* Simulates focus ring */
}

.btn-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
```


<details>
<summary>Secondary Button</summary>

Used for secondary actions, this button has a white background and a subtle border.

```css
.btn-secondary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 10px 20px;
  font-family: "Inter", sans-serif;
  font-size: 14px;
  font-weight: 500;
  color: #262626;
  background-color: #ffffff;
  border: 1px solid #e5e5e5;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 0.2s ease, border-color 0.2s ease;
}

.btn-secondary:hover {
  background-color: #fafafa;
}

.btn-secondary:focus-visible {
  outline: 2px solid transparent;
  outline-offset: 2px;
  border-color: #3b82f6;
  box-shadow: 0 0 0 4px rgba(59, 130, 246, 0.5);
}

.btn-secondary:disabled {
  opacity: 0.5;
  background-color: #fafafa;
  cursor: not-allowed;
}
```

</details>
### Cards & Containers
Cards are the primary way to group related content. They feature soft corners, a thin border, and a very subtle shadow.

```css
.card {
  background-color: var(--bg-default, #ffffff);
  border: 1px solid var(--border-subtle, #e5e5e5);
  border-radius: 12px;
  padding: 24px;
  box-shadow: 0px 1px 2px 0px rgba(0, 0, 0, 0.05);
  transition: box-shadow 0.2s ease, transform 0.2s ease;
}

.card:hover {
  /* A subtle lift effect can be added */
  transform: translateY(-2px);
  box-shadow: 0px 4px 8px 0px rgba(0, 0, 0, 0.05);
}
```

### Inputs & Forms

```css
.form-label {
  display: block;
  font-family: "Inter", sans-serif;
  font-size: 14px;
  font-weight: 500;
  color: #262626;
  margin-bottom: 8px;
}

.text-input {
  width: 100%;
  padding: 10px 12px;
  font-family: "Inter", sans-serif;
  font-size: 16px;
  color: #0a0a0a;
  background-color: #ffffff;
  border: 1px solid #d4d4d4;
  border-radius: 8px;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.text-input::placeholder {
  color: #a3a3a3;
}

.text-input:focus {
  outline: none;
  border-color: #3b82f6;
  box-shadow: 0 0 0 4px rgba(59, 130, 246, 0.2);
}

.text-input:disabled {
  background-color: #f5f5f5;
  opacity: 0.7;
  cursor: not-allowed;
}
```

### Navigation

#### Top Navigation Bar
The main navigation bar is clean and simple, sitting on a white background.

```css
.nav-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 16px 32px;
  background-color: #ffffff;
  border-bottom: 1px solid #e5e5e5;
}

.nav-link {
  font-family: "Inter", sans-serif;
  font-size: 14px;
  font-weight: 500;
  color: #404040;
  text-decoration: none;
  padding: 8px 12px;
  border-radius: 6px;
  transition: color 0.2s ease, background-color 0.2s ease;
}

.nav-link:hover {
  color: #0a0a0a;
  background-color: #fafafa;
}

.nav-link.active {
  color: #0a0a0a;
}
```

### Links

```css
.link {
  color: #3b82f6;
  text-decoration: none;
  font-weight: 500;
  transition: color 0.2s ease;
}

.link:hover {
  text-decoration: underline;
  color: #171717;
}
```

### Badges
Used to convey status. They are pill-shaped and use color to indicate meaning.

```css
.badge {
  display: inline-flex;
  align-items: center;
  gap: 4px;
  padding: 4px 10px;
  font-family: "Inter", sans-serif;
  font-size: 12px;
  font-weight: 500;
  border-radius: 9999px; /* Pill shape */
  line-height: 1.4;
}

.badge-success {
  color: #166534; /* From contrast pairs */
  background-color: #dcfce7; /* From contrast pairs */
}

.badge-info {
  color: var(--content-info, #1d4ed8);
  background-color: var(--bg-info, #bfdbfe);
}

.badge-alert {
  color: var(--content-error, #b91c1c);
  background-color: var(--bg-error, #fee2e2);
}
```

## 5. Layout Principles

### Spacing System
The system is based on a **4px** unit. All padding, margins, and gaps should use multiples of this base unit.
*   **Scale**: 4, 8, 12, 16, 20, 24, 32, 40, 48, 80, 128 (all values in px).
*   **Usage Context**:
    *   `4px`: Gaps between icons and text, fine-tuning alignment.
    *   `8px`: Gaps between small UI elements, small padding inside buttons.
    *   `12px`: Padding inside inputs and smaller cards.
    *   `16px`: Standard gap between elements, medium component padding.
    *   `24px`: Padding inside larger cards and containers.
    *   `32px`: Gaps between distinct content sections on a page.
    *   `48px`: Larger vertical spacing between major page sections.
    *   `80px`, `128px`: Hero section padding and major page divisions.

### Grid & Container
_Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
*   **Max Width**: 1280px for the main content container.
*   **Columns**: A standard 12-column grid is recommended for complex layouts.
*   **Gutter**: 24px between columns.
*   **Section Padding**: `32px` on mobile, `48px` on tablet, `80px` on desktop.

### Whitespace Philosophy
Whitespace is a primary design tool. It is used generously to create a sense of calm, focus, and order. Ample padding within components and significant margins between them prevent the interface from feeling cluttered, guiding the user's eye naturally through the content hierarchy.

### Border Radius Scale
*   `4px`, `6px`: Used for smaller elements like tags or secondary UI controls.
*   `8px`: The default radius for buttons and form inputs.
*   `12px`: The standard radius for cards and larger containers.
*   `9999px`: Used to create fully-rounded "pill" shapes for badges and toggles.

## 6. Depth & Elevation
Depth is used sparingly to lift interactive elements and modals from the page. The primary method is a soft, diffuse box-shadow.

| Level | Treatment | Use |
| :--- | :--- | :--- |
| **z-0 (Flat)** | `box-shadow: none; border: 1px solid #e5e5e5;` | Default page background, bordered containers. |
| **z-1 (Card)** | `box-shadow: 0px 1px 2px rgba(0,0,0,0.05);` | Standard cards, inputs, buttons. |
| **z-10 (Nav)** | `box-shadow: 0px 1px 2px rgba(0,0,0,0.05);` | Sticky navigation bars. |
| **z-20 (Dropdown)** | `box-shadow: 0px 4px 12px rgba(0,0,0,0.1);` | Dropdown menus, popovers. |
| **z-30 (Dialog)** | `box-shadow: 0px 8px 24px rgba(0,0,0,0.12);` | Modals, dialogs. |
| **z-40 (Overlay)** | `box-shadow: 0px 8px 24px rgba(0,0,0,0.12);` | Highest-level interactive elements. |

### Shadow Philosophy
Shadows are subtle and realistic, suggesting a single light source from above. They are used to indicate that an element is interactive or sits on a layer above the main content. The softness of the shadow complements the rounded corners of the components. There are no hard, dark, or colored shadows.

## 7. Do's and Don'ts

### Do
*   Use `satoshi` 400-weight for headings and `Inter` 400/500-weight for all other text.
*   Apply an `8px` border-radius to all Buttons and Inputs.
*   Use a `12px` border-radius for all primary Cards.
*   Use `#0a0a0a` on `#ffffff` for primary CTAs to ensure maximum contrast.
*   Stick to the 4px-based spacing scale: `8`, `16`, `24`, `32`, `48` px.
*   Use the `Badge — Success` component with color `#166534` for positive status updates.
*   Ensure body text is `#525252` or darker on a `#ffffff` background.
*   Use the subtle `0px 1px 2px rgba(0,0,0,0.05)` shadow for standard Cards.
*   Use `#3b82f6` for focus rings and interactive link states.
*   Keep form inputs at a minimum font size of `16px` for accessibility.

### Don't
*   Don't use `satoshi` for body copy or UI elements smaller than `20px`.
*   Don't use border-radius values outside the `6`, `8`, `12`, `9999` px scale.
*   Don't create buttons with sharp `0px` corners.
*   Don't use colors like `#737373` for body text on `#ffffff` backgrounds.
*   Don't use arbitrary spacing like `10px`, `18px`, or `30px`.
*   Don't use heavy font weights like `700` or `800`.
*   Don't apply multiple, stacked box-shadows to create heavy depth.
*   Don't use bright accent colors for large background areas.
*   Don't shrink body text below `16px` on desktop.
*   Don't forget to apply the standard focus ring style to all interactive elements.

## 8. Responsive Behavior
*Note: breakpoints below are based on measurements from the source CSS. Adjust as needed.*

### Measured Breakpoints
| Breakpoint Name | Width | Key Changes |
| :--- | :--- | :--- |
| **Mobile Small** | < 640px | Single-column layout. Typography scales down. Nav collapses to hamburger menu. |
| **Mobile Large** | 640px+ | Grids may become 2-column. Spacing increases slightly. |
| **Tablet** | 768px+ | Main navigation may become visible. Card layouts expand. |
| **Desktop** | 1024px+ | Full desktop experience. Max container width is respected. |
| **Desktop Large** | 1280px+ | No major layout changes, but whitespace and margins may increase. |

### Touch Targets
*   Ensure all buttons and interactive elements have a minimum size of `44px` by `44px`.
*   Maintain at least `8px` of space between tappable elements.
*   Labels should be associated with their form controls to increase the tappable area.

### Collapsing Strategy
*   **Navigation**: The top navigation links collapse into a hamburger menu on mobile. The primary "Sign up" CTA remains visible.
*   **Cards**: Card grids stack vertically into a single column on mobile.
*   **Typography**: The `48px` Display font scales down to ~`36px` on mobile. Body text remains at `16px`.
*   **Padding**: Section padding reduces from `80px` on desktop to `32px` on mobile.
*   **Forms**: Inputs take up the full width of the screen for easier interaction.

## 9. Agent Prompt Guide
Use this guide to generate components and layouts that adhere to the Dub.co design system.

### Quick Color Reference
*   **Background**: `--bg-default` (`#ffffff`)
*   **Text**: `--content-default` (`#262626` or `#0a0a0a`)
*   **Secondary Text**: `--content-muted` (`#525252`)
*   **Primary Button BG**: `#0a0a0a`
*   **Primary Button Text**: `#ffffff`
*   **Border**: `--border-default` (`#e5e5e5`)
*   **Interactive/Link**: `#3b82f6`
*   **Success**: `--bg-success` (`#dcfce7`) & `--content-success` (`#16a34a`)

### Iteration Guide
1.  **Always** use `satoshi` for headings (H1-H3) and `Inter` for everything else.
2.  **Always** use `8px` border-radius for buttons/inputs and `12px` for cards.
3.  **Always** use the spacing scale: `4, 8, 12, 16, 24, 32, 48` px.
4.  **Always** make the primary CTA a black button (`#0a0a0a`) with white text.
5.  **Always** make secondary buttons white with an `#e5e5e5` border.
6.  **Always** use the default card shadow: `0px 1px 2px rgba(0,0,0,0.05)`.
7.  **Always** use `#3b82f6` for focus rings and link colors.
8.  **Always** ensure body text is `16px` or `18px` with a line-height of `1.6`.
9.  **Always** make sure text is at least `#525252` on a white background for AA contrast.
10. **Always** collapse layouts to a single column below the `640px` breakpoint.
11. **Always** use `font-weight: 400` for body and `500` for UI controls/headings. Avoid bold.