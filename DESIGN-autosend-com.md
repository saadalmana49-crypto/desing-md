---
name: AutoSend
url: https://autosend.com
colors:
  primary: '#d97757'
  background: '#ffffff'
  text-primary: '#000000'
  text-muted: '#4a5568'
  surface: '#f8fafc'
  border: '#e2e8f0'
  accent: '#22b8cd'
  text-inverse: '#ffffff'
  dark-surface: '#09090b'
  dark-text: '#f4f4f5'
  dark-border: '#27272a'
typography:
  display:
    family: 'Geist, sans-serif'
    size: 80
    weight: 600
    line-height: 1.2
  heading:
    family: 'Geist, sans-serif'
    size: 40
    weight: 600
    line-height: 1.2
  body:
    family: 'Geist, sans-serif'
    size: 16
    weight: 400
    line-height: 1.5
  code:
    family: 'Geist Mono, monospace'
    size: 14
    weight: 400
    line-height: 1.4
spacing:
  base: 4px
  scale: [0, 4, 8, 12, 16, 24, 32, 40, 64, 80, 128]
radius:
  sm: 8px
  md: 12px
  lg: 16px
  full: 9999px
elevation:
  card: '0 8px 16px 0 rgba(33, 33, 33, 0.05)'
  modal: '0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 8px 10px -6px rgba(0, 0, 0, 0.1)'
components:
  button-primary:
    bg: '{colors.primary}'
    text: '{colors.text-inverse}'
    radius: '{radius.md}'
    padding: '6px 0px 6px 0px'
    font-size: '14px'
    font-weight: '600'
  card:
    bg: '{colors.background}'
    radius: '{radius.md}'
    border: '1px solid {colors.border}'
    shadow: '{elevation.card}'
  input:
    bg: '{colors.background}'
    border: '1px solid {colors.border}'
    radius: '{radius.sm}'
    padding: '8px 12px'
    text: '{colors.text-primary}'
motion:
  duration-fast: '100ms'
  duration-base: '200ms'
  easing-standard: 'cubic-bezier(.4,0,1,1)'
---

# Design System Inspired by AutoSend

## 1. Visual Theme & Atmosphere
AutoSend's digital atmosphere is anchored by high-contrast typography set in Geist 600, scaling up to an 80px display weight against crisp `#ffffff` canvas surfaces. Structural sections are divided by fine 1px `#e2e8f0` borders and accented with a signature warm terracotta shade (`#d97757`) for primary callouts, complemented by technical monospace labels in 12px font size.

The visual identity bridges developer-tool utility with pixel-detailed craft through retro pixel-art illustrations, deep dark code panes, and structured tabular grids. Interactive items rely on understated border contrast and smooth color shifts (`100ms` duration-fast), eschewing heavy gradients in favor of structural clarity, flat monochrome surfaces, and unmistakable monospace metadata.

- **Warm Terracotta Primary**: Terracotta `#d97757` commands key actions and focal points across the landing flow.
- **Geist Dual-Type Hierarchy**: Geist sans-serif pairs directly with Geist Mono for developer-centric code contexts.
- **High-Density Grid Dividers**: Clean 1px `#e2e8f0` gridlines organize feature sets into structured modular blocks.
- **Monospace Metadata Tags**: All category tags and section headers utilize uppercase 12px Geist Mono typography.
- **Subtle Elevation Shadows**: Clean multi-layer drop shadows (`0 8px 16px rgba(33,33,33,0.05)`) provide tactile separation.
- **Pixel Art Visuals**: Detailed pixel-art scene banners establish a distinctive, playful developer-first brand signature.

## 2. Color Palette & Roles

### Primary
- **Accent** (`#d97757`) — Drives primary conversion buttons, highlights, and active state indicators.
- **Text Accent Red** (`#ff0000`) — Applied to critical inline highlights and alert text accents.
- **Text Accent Teal** (`#22b8cd`) — Used for secondary software telemetry and highlight tokens.
- **Text Accent Blue** (`#007ebb`) — Highlights auxiliary brand links and integration labels.

### Neutral Scale
- **Text Primary** (`#000000`) — Renders all primary body copy, headlines, and heavy structural elements.
- **Text Inverse** (`#ffffff`) — Provides high contrast text on solid primary and dark component backgrounds.
- **Text Muted** (`#4a5568` — inferred from screenshot) — Applied to secondary descriptions, subtitles, and captions.

### Surface & Borders
- **Surface** (`#f8fafc`) — Light neutral background fill for alternating rows and feature cards.
- **Border** (`#e2e8f0` — inferred from screenshot) — Structural divider line color separating layout containers and cards.
- **Dark Surface** (`#09090b`) — Deep charcoal canvas for code blocks, terminal frames, and dark mode containers.

## 3. Typography Rules
- **Font Family**: Geist, system-ui, -apple-system, sans-serif; Monospace fallback: Geist Mono, ui-monospace, monospace.
- **Hierarchy**:
  - **Display**: `Geist` `80px` `600` · line-height `1.2` · tracking `none` · Hero anchor title.
  - **H1**: `Geist` `40px` `600` · line-height `1.2` · tracking `none` · Primary section title.
  - **H2**: `Geist` `24px` `600` · line-height `1.2` · tracking `none` · Sub-feature section header.
  - **H3**: `Geist` `20px` `400` · line-height `1.5` · tracking `none` · Card and module title.
  - **Body**: `Geist` `16px` `400` · line-height `1.5` · tracking `none` · Standard paragraph copy.
  - **Caption**: `Geist` `14px` `400` · line-height `1.5` · tracking `none` · Secondary descriptions and table metadata.
  - **Code/Mono**: `Geist Mono` `14px` `400` · line-height `1.4` · tracking `wider` (`.05em`) · Technical inline code and tags.

- **Principles**:
  - Scale headers aggressively from 80px down to 16px to create immediate visual dominance.
  - Pair heavy 600-weight sans-serif titles with generous 1.2 line heights for clarity.
  - Utilize uppercase 12px Geist Mono for all category prefixes and metadata labels.
  - Keep body copy strictly at 400-weight to ensure readability against dense technical data grids.

## 4. Component Stylings

### Buttons
Primary action buttons feature a solid terracotta background (`#d97757`), rounded corners (`12px`), and bold 600-weight typography. They scale smoothly on hover with a 100ms transition.

```css
.btn-primary {
  background-color: #d97757;
  color: #ffffff;
  font-family: 'Geist', sans-serif;
  font-size: 14px;
  font-weight: 600;
  padding: 6px 16px;
  border: 1px solid #d97757;
  border-radius: 12px;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: background-color 100ms cubic-bezier(.4,0,1,1), opacity 100ms cubic-bezier(.4,0,1,1);
}

.btn-primary:hover {
  background-color: #c06345; /* inferred from screenshot */
  opacity: 0.95;
}

.btn-primary:active {
  transform: translateY(1px);
}

.btn-primary:disabled {
  background-color: #e2e8f0; /* inferred from screenshot */
  border-color: #e2e8f0;
  color: #94a3b8; /* inferred from screenshot */
  cursor: not-allowed;
}

.btn-secondary {
  background-color: #ffffff;
  color: #000000;
  font-family: 'Geist', sans-serif;
  font-size: 14px;
  font-weight: 600;
  padding: 6px 16px;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  cursor: pointer;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  transition: background-color 100ms cubic-bezier(.4,0,1,1);
}

.btn-secondary:hover {
  background-color: #f8fafc;
}

.btn-secondary:active {
  transform: translateY(1px);
}

.btn-secondary:disabled {
  background-color: #f8fafc;
  color: #94a3b8; /* inferred from screenshot */
  cursor: not-allowed;
}

.btn-ghost {
  background-color: transparent;
  color: #000000;
  font-family: 'Geist', sans-serif;
  font-size: 14px;
  font-weight: 600;
  padding: 6px 12px;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  transition: background-color 100ms cubic-bezier(.4,0,1,1);
}

.btn-ghost:hover {
  background-color: #f8fafc;
}

.btn-ghost:active {
  transform: translateY(1px);
}

.btn-ghost:disabled {
  color: #94a3b8; /* inferred from screenshot */
  cursor: not-allowed;
}
```

### Cards & Containers
Standard feature containers are rendered with clean white backgrounds, subtle multi-layered soft drop shadows, and 1px structural borders.

```css
.card {
  background-color: #ffffff;
  color: #000000;
  font-family: 'Geist', sans-serif;
  font-size: 16px;
  font-weight: 400;
  padding: 24px;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  box-shadow: 0 8px 16px 0 rgba(33, 33, 33, 0.05);
  transition: box-shadow 200ms cubic-bezier(.4,0,1,1), border-color 200ms cubic-bezier(.4,0,1,1);
}

.card:hover {
  border-color: #cbd5e1; /* inferred from screenshot */
  box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 8px 10px -6px rgba(0, 0, 0, 0.1);
}
```

### Inputs & Forms
Form controls feature clean typography, crisp borders, and subtle focus rings for accessibility compliance.

```css
.input-text {
  background-color: #ffffff;
  color: #000000;
  font-family: 'Geist', sans-serif;
  font-size: 16px;
  font-weight: 400;
  padding: 8px 12px;
  border: 1px solid #e2e8f0;
  border-radius: 8px;
  width: 100%;
  transition: border-color 100ms cubic-bezier(.4,0,1,1), box-shadow 100ms cubic-bezier(.4,0,1,1);
}

.input-text:focus {
  outline: none;
  border-color: #22b8cd;
  box-shadow: 0 0 0 2px rgba(34, 184, 205, 0.2);
}

.input-text:disabled {
  background-color: #f8fafc;
  color: #94a3b8; /* inferred from screenshot */
  cursor: not-allowed;
}

.form-label {
  display: block;
  font-family: 'Geist', sans-serif;
  font-size: 14px;
  font-weight: 600;
  color: #000000;
  margin-bottom: 6px;
}
```

### Navigation
Top navigation bars are sticky, utilizing a minimalist border-b layout with high-contrast text and smooth hover transitions.

```css
.nav-bar {
  position: sticky;
  top: 0;
  z-index: 50;
  background-color: rgba(255, 255, 255, 0.9);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid #e2e8f0;
  padding: 12px 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.nav-link {
  font-family: 'Geist', sans-serif;
  font-size: 14px;
  font-weight: 500;
  color: #4a5568; /* inferred from screenshot */
  text-decoration: none;
  padding: 4px 12px;
  border-radius: 8px;
  transition: color 100ms cubic-bezier(.4,0,1,1), background-color 100ms cubic-bezier(.4,0,1,1);
}

.nav-link:hover,
.nav-link.active {
  color: #000000;
  background-color: #f8fafc;
}
```

### Links
Standard hyperlinks feature clean underlines or color transitions, supporting standard interactive pseudo-states.

```css
.link-standard {
  color: #000000;
  font-family: 'Geist', sans-serif;
  font-size: 16px;
  text-decoration: underline;
  text-underline-offset: 4px;
  transition: color 100ms cubic-bezier(.4,0,1,1);
}

.link-standard:hover {
  color: #d97757;
}

.link-standard:visited {
  color: #000000;
}
```

### Badges
*(none observed in source)*

## 5. Layout Principles
- **Spacing System**: Base unit 4px with a clean sequence: `[0, 4, 8, 12, 16, 24, 32, 40, 64, 80, 128]`.
  - **Usage Context**:
    - `4px` / `8px`: Tight inline gap for badge elements, icons, and micro-padding.
    - `12px` / `16px`: Standard button padding and card interior spacing.
    - `24px` / `32px`: Section component padding and container gaps.
    - `64px` / `80px` / `128px`: Major vertical spacing partitions between landing page feature blocks.

- **Grid & Container** *(Suggested — not measured)*: _Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
  - Max Width: `1200px` for standard centered content containers.
  - Columns: 12-column fluid grid system with `24px` gutters.
  - Section Padding: `80px` vertical padding on desktop viewports.

- **Whitespace Philosophy**: Generous whitespace partitions dense developer data points, allowing high-contrast code snippets and pixel art illustrations to breathe without visual clutter.

- **Border Radius Scale**:
  - `8px`: Small components, tags, and inputs.
  - `12px`: Primary cards, buttons, and container wrappers.
  - `16px`: Large feature modals and hero frames.
  - `9999px`: Fully rounded pill badges and avatar containers.

## 6. Depth & Elevation
- **Flat (z-0)**: `none` — Base background canvas and structural grid containers.
- **Card (z-10)**: `0 8px 16px 0 rgba(33, 33, 33, 0.05)` — Floating feature cards, content blocks, and interactive item rows.
- **Sticky Header (z-50)**: `0 1px 2px 0 rgba(0, 0, 0, 0.05)` — Sticky top navigation bar and floating alert banners.
- **Modal (z-100)**: `0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 8px 10px -6px rgba(0, 0, 0, 0.1)` — Overlay dialogs, dropdown menus, and command palettes.

Shadows are applied sparingly to create clear z-axis hierarchy, lifting interactive feature elements and overlays above the `#ffffff` canvas while keeping standard content flat.

## 7. Do's and Don'ts

### Do's
- Use `#d97757` exclusively for primary CTAs, active pills, and terracotta highlights.
- Set all hero headers in Geist 600 weight at `40px` or `80px` scale.
- Apply `Geist Mono` in 12px uppercase for all category tags and code markers.
- Wrap feature containers with 1px `#e2e8f0` borders and `12px` border-radius.
- Maintain at least `24px` of vertical space between consecutive `.card` components.
- Apply `0 8px 16px 0 rgba(33, 33, 33, 0.05)` shadow to standard interactive cards.
- Ensure all `.btn-primary` elements have explicit 100ms transition definitions.
- Set standard body copy in 16px Geist 400 with a `1.5` line-height.

### Don'ts
- Never mix custom font families outside of Geist and Geist Mono.
- Do not introduce arbitrary pixel sizes outside the `[0, 4, 8, 12, 16, 24, 32, 40, 64, 80, 128]` spacing scale.
- Never use heavy drop shadows on flat structural table rows.
- Do not apply `#ff0000` text-accents to non-critical metadata or normal body copy.
- Never use border-radius values outside of `8px`, `12px`, `16px`, or `9999px`.
- Do not set button padding lower than 6px vertical and 16px horizontal.
- Never place `#4a5568` body text on dark backgrounds without ensuring adequate contrast.
- Do not omit `:focus` rings on `.input-text` form fields.

## 8. Responsive Behavior *(Suggested — not measured)*
_Note: breakpoints below are industry-standard recommendations, not measurements from the source. Adjust to the brand's actual media queries when implementing._

- **Suggested Breakpoints**:
  - **Mobile Small** (~360px): Stack all grid columns vertically; reduce display type to 40px; hide secondary nav links.
  - **Mobile Large** (~600px): Expand container padding to 16px; enable single-column card layouts with full-width buttons.
  - **Tablet** (~768px): Enable 2-column feature grids; display full top navigation bar with visible action buttons.
  - **Desktop** (~1024px): Activate full 12-column layout; display 80px hero display type and multi-column code panes.
  - **Desktop Large** (~1440px): Cap container width at 1200px centered with generous margins.

- **Touch Targets**:
  - Maintain a minimum touch target height and width of 44px for all mobile interactive buttons.
  - Ensure a minimum spacing of 8px between adjacent interactive buttons on touch viewports.

- **Collapsing Strategy**:
  - Navigation: collapse top navigation links into a mobile hamburger menu while keeping the terracotta CTA visible.
  - Cards: stack multi-column feature cards into a single vertical sequence on viewports under 768px.
  - Typography: scale 80px display down to 40px on mobile screens to prevent wrapping overflow.
  - Padding: reduce outer section padding from 80px down to 32px on mobile viewports.
  - Forms: stack input fields and action buttons vertically with 12px gap spacing on small screens.
  - Spacing: clamp maximum section gaps to 64px on mobile breakpoints.

## 9. Agent Prompt Guide
- **Quick Color Reference**:
  - Primary: `#d97757`
  - Background: `#ffffff`
  - Text Primary: `#000000`
  - Text Muted: `#4a5568`
  - Surface: `#f8fafc`
  - Border: `#e2e8f0`
  - Accent: `#22b8cd`
  - Text Inverse: `#ffffff`
  - Dark Surface: `#09090b`
- **Iteration Guide**:
  - Always use `#d97757` for primary action buttons and terracotta highlights.
  - Set all main headlines in `Geist` font family with 600 font weight.
  - Restrict spacing values strictly to the defined scale: `[0, 4, 8, 12, 16, 24, 32, 40, 64, 80, 128]`.
  - Use border-radius values strictly from the token set: `8px`, `12px`, `16px`, and `9999px`.
  - Apply the standard card shadow `0 8px 16px 0 rgba(33, 33, 33, 0.05)` to all content cards.
  - Keep button heights consistent using `6px` vertical padding and `14px` font size for primary triggers.
  - Ensure all form inputs include a visible `:focus` ring using `#22b8cd` with a 2px offset shadow.
  - Keep navigation sticky at `z-index: 50` with a backdrop blur and 1px bottom border.
  - Utilize `Geist Mono` for all technical metadata, category tags, and code blocks.
  - Ensure all interactive states include 100ms transitions using `cubic-bezier(.4,0,1,1)`.