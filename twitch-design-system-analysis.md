# Twitch Design System Analysis

> Source: https://www.twitch.tv/  
> Measured: May 16, 2026  
> Analysis by DesignMD

---

## 1. Visual Theme & Atmosphere
Twitch's design system is a high-energy, content-first framework engineered for information density and user engagement. The aesthetic is utilitarian and functional, employing a neutral palette of light grays (`#f7f7f8`) and near-blacks (`#0e0e10`) to create a clean canvas. This allows the vibrant, signature "Twitch Purple" (`#9147ff`) to drive all primary interactions, from sign-up buttons to interactive links, creating a powerful and consistent brand presence. The layout is unapologetically dense, optimized to present a vast amount of live content, metadata, and community information without feeling overwhelming.

The system's personality is direct and dynamic. It achieves this through a combination of sharp, legible typography using `Inter` for UI clarity and `Roobert` for bolder headings, and a strict adherence to a functional component language. Pill-shaped buttons with a `9000px` border-radius stand out as the primary interactive element, while cards and containers use subtle radii (`4px`, `6px`) and soft shadows to establish a clear, navigable hierarchy. Subtle SVG animations and CSS transitions on interactive elements provide feedback without distracting from the core video content, reinforcing the platform's focus on live, fluid experiences.

### Key Characteristics
*   **Signature Color:** The brand is anchored by Twitch Purple (`#9147ff`), used exclusively for primary call-to-actions and key interactive elements.
*   **Functional Typography:** A dual-font system with `Roobert` for impactful headings and `Inter` for highly legible UI text, with a base size of `14px` ensuring information density.
*   **Pill & Soft-Edge Shapes:** A clear shape language distinguishes interactive elements like buttons (`border-radius: 9000px`) from content containers like video cards (`border-radius: 4px`).
*   **High-Density Layout:** The design prioritizes showing more content, using a compact spacing scale (base 4px) and a multi-column grid to maximize information on screen.
*   **Subtle Interactivity:** Motion is present through targeted SVG animations and CSS transitions on hover and focus states, providing user feedback without overwhelming the visual field.
*   **Content-First Framing:** The UI acts as a neutral frame. Light backgrounds (`#f7f7f8`, `#ffffff`) and dark text (`#0e0e10`) ensure that colorful video thumbnails and user content are the main focus.
*   **Status-Driven Accents:** Color is used purposefully for status. The bright red `#eb0400` is reserved for "LIVE" indicators, creating an immediate visual cue for active content.

## 2. Color Palette & Roles
The palette is built on a high-contrast foundation of neutrals, punctuated by a powerful brand purple and functional accents.

### Primary
-   **Twitch Purple (`#9147ff`)**: The primary brand color. Used for the main "Sign Up" CTA and other key interactive elements that drive user acquisition and engagement.
-   **Deep Purple (`#5c16c5`)**: A darker, more saturated purple used for primary text links and secondary accents, providing excellent contrast on light backgrounds.

### Accent Colors
-   **Live Red (`#eb0400`)**: A vibrant red used exclusively for the "LIVE" status badge, providing a critical, high-visibility indicator.
-   **Interactive Blue (`#1f69ff`)**: A secondary accent used for specific interactive states or highlighted information.
-   **Brand Gradients**: The system contains variables for gradients like `linear-gradient(#fa1ed2 0%, #9147ff 100%)`, reserved for special events or promotional content.

### Neutral Scale
-   **Near Black (`#0e0e10`)**: The primary color for all body copy, headings, and UI text, ensuring maximum readability.
-   **Medium Gray (`#3b3b44`)**: Used for secondary text, metadata, and less prominent information to create a clear typographic hierarchy.
-   **White (`#ffffff`)**: Used for text on dark/purple backgrounds and as a surface color for primary containers like the top navigation bar.

### Surface & Borders
-   **Light Gray (`#f7f7f8`)**: The default background color for the main content body of the site.
-   **Border Gray (`#adadb8`)**: Used for input borders, dividers, and the background of secondary UI elements like tags.
-   **Off-White (`#efeff1`)**: A subtle off-white surface color used in various UI components.

## 3. Typography Rules

### Font Family
-   **Primary (UI & Body)**: `Inter`, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif
-   **Headings**: `Roobert`, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif
-   **Monospace**: `monospace`

### Hierarchy
| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **H1/Display** | Roobert | 24px+ | 600 | 1.2 | -0.5px | Large, impactful section titles. (Size inferred) |
| **H2** | Roobert | 18px | 600 | 1.3 | -0.25px | Section titles like "Live on Twitch". |
| **H3/Stream Title** | Inter | 14px | 600 | 1.4 | normal | Titles of individual streams or cards. |
| **H4/Metadata** | Inter | 14px | 400 | 1.4 | normal | Secondary information like game titles. |
| **Body** | Inter | 14px | 400 | 1.5 | normal | Main paragraph and component text. |
| **Caption** | Inter | 12px | 400 | 1.5 | normal | Smallest UI text for tertiary info like viewer counts. |
| **Code/Mono** | monospace | 13px | 400 | 1.5 | normal | Used for any code snippets or developer text. |

### Principles
*   **Clarity at a Glance**: `Inter` is used for the majority of the UI for its high x-height and excellent legibility at small sizes (`12px`, `14px`), crucial for a dense interface.
*   **Impactful Headings**: `Roobert` is used sparingly for major section headings to provide a touch of brand personality and create clear structural breaks.
*   **Weight for Emphasis**: Font weight is a key differentiator. `600` (Semi-bold) is used to draw attention to clickable titles and primary actions, while `400` (Regular) is used for descriptive text.
*   **Tight Line Height**: Line heights are kept tight (1.2-1.5) to support the high-density layout, allowing more information to fit vertically on the screen.

## 4. Component Stylings

### Buttons

#### Primary Button
The main call-to-action, using the signature brand purple. It's always pill-shaped.

```css
.button-primary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 8px 16px;
  background-color: #9147ff;
  color: #ffffff;
  font-family: 'Inter', sans-serif;
  font-size: 14px;
  font-weight: 600;
  border: none;
  border-radius: 9000px; /* --border-radius-rounded */
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.button-primary:hover {
  background-color: #772ce8; /* Inferred lighter purple */
}

.button-primary:active {
  box-shadow: var(--shadow-button-active); /* 0 0 6px 0 #772ce8 */
}

.button-primary:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}
```


<details>
<summary>Secondary Button</summary>

Used for less critical actions, like "Log In". It uses a neutral background.

```css
.button-secondary {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 8px 16px;
  background-color: #adadb8;
  color: #0e0e10;
  font-family: 'Inter', sans-serif;
  font-size: 14px;
  font-weight: 600;
  border: none;
  border-radius: 9000px;
  cursor: pointer;
  transition: background-color 0.2s ease;
}

.button-secondary:hover {
  background-color: var(--color-background-button-secondary-hover);
}

.button-secondary:active {
  background-color: var(--color-background-button-secondary-active);
}
```

</details>
### Cards & Containers

#### Stream Card
The fundamental component for displaying a live stream or video. It combines a thumbnail, avatar, and metadata.

```css
.stream-card {
  display: flex;
  flex-direction: column;
  background-color: transparent;
  border-radius: 4px;
  overflow: hidden;
  position: relative;
}

.stream-card-thumbnail {
  width: 100%;
  aspect-ratio: 16 / 9;
  background-color: #adadb8; /* Placeholder color */
}

.stream-card-metadata {
  display: flex;
  gap: 12px;
  padding-top: 8px;
}

.stream-card-title {
  font-family: 'Inter', sans-serif;
  font-size: 14px;
  font-weight: 600;
  color: #0e0e10;
}

.stream-card-details {
  font-family: 'Inter', sans-serif;
  font-size: 14px;
  font-weight: 400;
  color: #3b3b44;
}
```

### Inputs & Forms

#### Text Input (Search)
The primary text input style, seen in the top navigation search bar.

```css
.text-input {
  height: 36px;
  padding: 0 12px;
  background-color: #ffffff;
  color: #0e0e10;
  font-family: 'Inter', sans-serif;
  font-size: 14px;
  border: 1px solid #adadb8;
  border-radius: 6px;
  transition: border var(--timing-short) ease-in, background-color var(--timing-short) ease-in;
}

.text-input::placeholder {
  color: #3b3b44;
}

.text-input:hover {
  border-color: var(--color-border-input-hover); /* rgba(50, 50, 57, 0.62) */
}

.text-input:focus {
  outline: none;
  border-color: transparent;
  background-color: var(--color-background-input-focus);
  box-shadow: 0 0 0 2px #9147ff, inset 0 0 0 1px #9147ff;
}
```

### Navigation

#### Top Navigation Bar
The main header container, holding navigation, search, and user actions.

```css
.top-nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 12px 24px;
  background-color: #ffffff;
  border-bottom: 1px solid #dedee3; /* var(--color-border-region) */
  width: 100%;
  height: 56px; /* Inferred */
  position: sticky;
  top: 0;
  z-index: 1000;
}

.nav-link {
  font-family: 'Inter', sans-serif;
  font-size: 18px;
  font-weight: 600;
  color: #0e0e10;
  text-decoration: none;
  padding: 8px;
}

.nav-link:hover {
  color: #5c16c5; /* var(--color-text-link-hover) */
}
```

### Links

#### Standard Link
The default text link style used within content and descriptions.

```css
.link {
  color: #5c16c5;
  font-family: 'Inter', sans-serif;
  font-weight: 400;
  text-decoration: none;
  cursor: pointer;
}

.link:hover {
  text-decoration: underline;
  color: var(--color-text-link-hover);
}

.link:active {
  color: var(--color-text-link-active);
}
```

### Badges

#### Live Status Badge
A high-visibility badge to indicate a channel is currently live.

```css
.badge-live {
  display: inline-block;
  padding: 2px 6px;
  background-color: #eb0400;
  color: #ffffff;
  font-family: 'Inter', sans-serif;
  font-size: 12px;
  font-weight: 600;
  text-transform: uppercase;
  border-radius: 4px;
  line-height: 1.4;
}
```


<details>
<summary>Category Tag</summary>

Used for categories, game titles, or other metadata tags.

```css
.badge-tag {
  display: inline-block;
  padding: 2px 12px;
  background-color: #adadb8;
  color: #0e0e10;
  font-family: 'Inter', sans-serif;
  font-size: 12px;
  font-weight: 500;
  border-radius: 9000px;
  line-height: 1.5;
}
```

</details>
## 5. Layout Principles

### Spacing System
The system uses a 4px base unit. All padding, margins, and gaps should use multiples of this base.
-   **Scale**: `4px`, `8px`, `12px`, `16px`, `20px`, `24px`.
-   **Usage Context**:
    -   `4px`: Gaps between small elements, icon padding.
    -   `8px`: Padding within components (buttons, inputs), gaps between metadata items.
    -   `12px`: Gaps between card metadata and thumbnails.
    -   `16px`: Standard component padding, gaps between cards in a grid.
    -   `24px`: Padding for page sections and containers.

### Grid & Container
_Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
-   **Max Width**: The main content area appears to have a flexible width, often expanding to fill the viewport, with a likely max-width around `1800px` on large desktops.
-   **Columns**: A 12-column grid is recommended for flexible layouts. The main content area often uses a 4, 5, or 6-column layout for video cards.
-   **Gutters**: `16px` or `24px` between columns.
-   **Section Padding**: `24px` vertically and horizontally for main content sections.

### Whitespace Philosophy
Whitespace is used pragmatically. The primary goal is to clearly separate components and establish hierarchy, not to create a spacious, airy feel. The density of the layout is a deliberate choice to maximize content visibility, particularly on desktop. Gaps are consistent but minimal.

### Border Radius Scale
-   **2px, 4px (`--border-radius-small`, `--border-radius-medium`)**: Used for cards, thumbnails, and less interactive containers.
-   **6px, 8px (`--border-radius-large`)**: Used for inputs and pop-up containers.
-   **9000px (`--border-radius-rounded`)**: Reserved for highly interactive, "clickable" elements like buttons and tags to give them a distinct pill shape.

## 6. Depth & Elevation
Depth is used sparingly to lift interactive elements and temporary views (like carousels and modals) above the main content plane. The `z-index` values are highly structured.

| Level | `z-index` | Treatment | Use |
| :--- | :--- | :--- | :--- |
| **Level -1** | -1 | `z-index: -1;` | Background elements, decorative layers. |
| **Level 0 (Flat)** | 0 / auto | `box-shadow: none;` | Default page background, flat text. |
| **Level 1** | 1, 2, 3 | `rgba(0, 0, 0, 0.13) 0px 1px 2px 0px, ...` | Cards, inputs, interactive base components. |
| **Level 2** | 10, 11 | `rgba(0, 0, 0, 0.22) 0px 6px 16px 0px, ...` | Dropdown menus, popovers, active carousels. |
| **Level 3** | 1000 | `border-bottom: 1px solid #dedee3;` | Sticky navigation and headers. |
| **Level 4 (Modal)** | 5010 | `background-color: rgba(222, 222, 227, 0.95);` | Modal dialogs and full-screen overlays. |

### Shadow Philosophy
Shadows are subtle and functional. A smaller, tighter shadow (`rgba(0, 0, 0, 0.13) 0px 1px 2px 0px...`) is used on Level 1 components to provide slight separation. A larger, more diffuse shadow (`rgba(0, 0, 0, 0.22) 0px 6px 16px 0px...`) is reserved for temporary, overlapping UI like menus and carousels to communicate that they are on a separate plane above the main content. Shadows are never used for pure decoration.

## 7. Do's and Don'ts

### Do
*   Use `#9147ff` for the primary Sign Up button.
*   Use `Inter` at `14px` and `400` weight for all standard body text.
*   Apply a `border-radius: 9000px` to all pill-shaped buttons and tags.
*   Use the red `#eb0400` color only for the "LIVE" Status Badge.
*   Ensure primary text (`#0e0e10`) is on a light background like `#f7f7f8`.
*   Use `600` font-weight for clickable card titles and interactive text.
*   Keep gaps between grid cards consistent at `16px` or `24px`.
*   Use the `#5c16c5` purple for all standard text links.
*   Apply the Level 2 shadow to all dropdown menus and popovers.
*   Set the `border-radius` of video thumbnails and cards to `4px`.

### Don't
*   Don't use `#9147ff` for anything other than primary CTAs.
*   Never use `Roobert` for body copy; it is for headings only.
*   Avoid using text sizes smaller than `12px` for any UI element.
*   Don't apply shadows to static, non-interactive containers.
*   Never use custom spacing values; stick to the `4px` scale.
*   Don't use any border-radius between `8px` and `9000px`.
*   Avoid using red `#eb0400` for error messages; it means "LIVE".
*   Don't make the secondary button pill-shaped if the primary is not.
*   Never put `#adadb8` text on a `#f7f7f8` background.
*   Don't use gradients in day-to-day component UI.

## 8. Responsive Behavior
The breakpoints below are measured directly from the site's CSS.

### Breakpoints
| Breakpoint Name | Width | Key Changes |
| :--- | :--- | :--- |
| **Mobile** | < 480px | Single-column layout for content. Left sidebar is hidden behind a hamburger icon. Typography sizes remain largely the same. |
| **Tablet** | 481px - 919px | Two-column grid for content. Left sidebar remains collapsed. Top navigation bar simplifies, hiding search in an icon. |
| **Desktop** | 920px - 1439px | The full experience. The left sidebar is visible by default. Content grid expands to 4-5 columns. |
| **Desktop Large** | > 1440px | Layout width increases to show more content columns. Spacing and padding may increase slightly. |

### Touch Targets
*   All buttons and interactive elements should have a minimum height of `36px`.
*   Ensure at least `8px` of space between tappable elements like tags or links.
*   Avatars and icons used as links should have a tappable area of at least `24px` by `24px`.

### Collapsing Strategy
*   **Navigation**: The extensive left sidebar collapses into a hamburger menu icon on screens narrower than `920px`. The top navigation bar remains, but secondary items may be collapsed.
*   **Cards**: Video card grids reflow from 5-6 columns on desktop to 2 on tablet and 1 on mobile.
*   **Typography**: Font sizes remain consistent across breakpoints to maintain information density. There is no significant scaling down of text on mobile.
*   **Padding**: Section padding is reduced from `24px` on desktop to `16px` on mobile.
*   **Forms**: The search bar in the header may collapse into a search icon on smaller screens.

## 9. Agent Prompt Guide

### Quick Color Reference
*   **Primary Action Background**: `#9147ff` (Twitch Purple)
*   **Primary Text**: `#0e0e10` (Near Black)
*   **Secondary Text**: `#3b3b44` (Medium Gray)
*   **Text Link**: `#5c16c5` (Deep Purple)
*   **Page Background**: `#f7f7f8` (Light Gray)
*   **Container Background**: `#ffffff` (White)
*   **Border**: `#adadb8` (Border Gray)
*   **Live Indicator**: `#eb0400` (Live Red)

### Iteration Guide
1.  **Primary CTAs**: Always use a `#9147ff` background, `#ffffff` text, `14px` `600` weight `Inter` font, and `border-radius: 9000px`.
2.  **Typography**: Headings use `Roobert` `600`. All other UI text uses `Inter`. Body text is `14px` `400`. Metadata is `12px` `400`.
3.  **Spacing**: Use only multiples of `4px` for all margins and padding: `4, 8, 12, 16, 24px`.
4.  **Border Radius**: Use `4px` for cards/thumbnails, `6px` for inputs, and `9000px` for buttons/tags.
5.  **Cards**: Stream cards have a `16:9` thumbnail, a title in `14px` `600` `Inter`, and details in `14px` `400` `Inter`.
6.  **Inputs**: Default text inputs are `36px` tall with a `1px` `#adadb8` border and a `6px` radius.
7.  **Navigation**: The main top navigation has a `#ffffff` background and a `1px` bottom border.
8.  **Shadows**: Apply `rgba(0, 0, 0, 0.13) 0px 1px 2px 0px...` to cards. Use `rgba(0, 0, 0, 0.22) 0px 6px 16px 0px...` for dropdowns.
9.  **Mobile Layout**: Below `920px`, collapse the left sidebar into an icon. Reflow content grids to 2 columns, then 1 column below `480px`.
10. **Contrast**: All body text (`#0e0e10` or `#3b3b44`) must be on a light background (`#f7f7f8` or `#ffffff`).