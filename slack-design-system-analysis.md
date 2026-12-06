# Slack Design System Analysis

> Source: https://slack.com/  
> Measured: May 16, 2026  
> Analysis by DesignMD

---

## 1. Visual Theme & Atmosphere
Slack's design system is confident, vibrant, and meticulously organized, reflecting its product's core function of structuring communication. The aesthetic is anchored by a deep, aubergine purple (`#4a154b`) which is used for both commanding background sections and primary calls-to-action, creating a strong brand presence. This is balanced with generous white space and a light lavender (`#f9edff`) for softer, secondary content areas. The typography is a key differentiator, employing the distinct, wide-set `Salesforce-Avant-Garde` for impactful headings up to 96px, paired with the highly legible `Salesforce-Sans` for all body and UI text.

The overall atmosphere is one of productive energy. This is achieved through the use of autoplaying videos that demonstrate the product in motion, alongside crisp, detailed UI mockups that serve as the primary illustrative content. Subtle animations on interactive elements, like the `scale(1.05)` transform on card hover, add a layer of dynamic feedback without being distracting. The layout's signature element is its use of broad, sweeping curves as section dividers, which guide the user's eye down the page and soften the otherwise structured, grid-based content blocks.

### Key Characteristics
- **Signature Purple:** The brand is built on a foundation of deep purples like `#4a154b` and `#611f69`, used for backgrounds, buttons, and focus states.
- **Dual Font System:** A clear separation of concerns with `Salesforce-Avant-Garde` for bold, expressive headings and `Salesforce-Sans` for clean, functional body copy.
- **Product-as-Hero:** The primary visuals are clean, vector-based mockups and autoplaying videos of the Slack application itself, emphasizing functionality.
- **Sweeping Curves:** Large, curved section dividers create a fluid, organic flow between content blocks, breaking the rigidity of the grid.
- **Dynamic Feedback:** Interactive elements provide clear feedback through transforms, shadows, and color changes, governed by a consistent `0.42s` transition timing.
- **Accessibility-Forward:** A highly visible `2px` purple outline on focusable elements ensures keyboard navigation is clear and intuitive.
- **Soft Accents:** Abstract, soft-focus color blurs are used in the background of some sections to add depth and visual interest without competing with the content.

## 2. Color Palette & Roles
The palette is concise and purposeful, centered around a dominant purple and supported by a functional set of neutrals and a single blue accent.

### Primary
- **Deep Purple (`#4a154b`):** The primary brand color, used for large background sections and the active state of primary buttons.
- **Bright Purple (`#611f69`):** The main call-to-action color for primary buttons and interactive highlights.

### Accent Colors
- **Lavender (`#f9edff`):** A light, airy purple used for accent backgrounds and highlighting content areas.
- **Link Blue (`#1264a3`):** Reserved specifically for inline text links to ensure they are clearly identifiable.

### Interactive
- **Focus Purple (`#611f69`):** Used as the `outline-color` for focused elements, providing a clear, brand-aligned accessibility state.
- **Active Purple (`#4a154b`):** The background color for primary buttons in their `:active` state.

### Neutral Scale
- **White (`#ffffff`):** The primary background for main content areas, providing maximum contrast and readability.
- **Near Black (`#1d1c1d`):** The default color for all headings and primary body text.
- **Black (`#000000`):** Used interchangeably with Near Black for text.
- **Medium Gray (`#696969`):** Used for secondary or de-emphasized body text, such as subheadings and captions.
- **Light Gray (`#757575`):** A slightly lighter gray for tertiary text elements.

### Surface & Borders
- **White (`#ffffff`):** Used for card backgrounds and form inputs.
- **Purple Border (`#611f69`):** The border color for secondary buttons.

## 3. Typography Rules

### Font Family
- **Headings:** `var(--font-family-heading)`, which is `"Salesforce-Avant-Garde", system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans", sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji"`.
- **Body:** `var(--font-family-body)`, which is `"Salesforce-Sans", system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, "Noto Sans", sans-serif, "Apple Color Emoji", "Segoe UI Emoji", "Segoe UI Symbol", "Noto Color Emoji"`.
- **Monospace:** `var(--font-family-monospace)`, which is `"Monaco", "Menlo", "Consolas", "Courier New", monospace`.

### Hierarchy
| Role | Font | Size | Weight | Line Height | Letter Spacing | Notes |
|---|---|---|---|---|---|---|
| Display 1 | Salesforce-Avant-Garde | 96px | 400 | 1.1 | -1.5px | Hero headings. |
| Display 2 | Salesforce-Avant-Garde | 58px | 400 | 1.2 | -1px | Major section titles. |
| Display 3 | Salesforce-Avant-Garde | 50px | 400 | 1.2 | -0.5px | Impactful stats or sub-sections. |
| H1 / H2 | Salesforce-Avant-Garde | 32px | 700 | 1.25 | Normal | Standard page and section titles. |
| H3 | Salesforce-Sans | 24px | 700 | 1.3 | Normal | Sub-section headings. |
| H4 | Salesforce-Sans | 22px | 700 | 1.4 | Normal | Card titles, smaller headings. |
| Body | Salesforce-Sans | 18px | 400 | 1.5 | Normal | Primary paragraph text. |
| Body Small | Salesforce-Sans | 16px | 400 | 1.5 | Normal | Secondary paragraph text. |
| UI Text | Salesforce-Sans | 14px | 400 | 1.5 | Normal | Buttons, inputs, and nav links. |
| Caption | Salesforce-Sans | 12px | 400 | 1.5 | Normal | Legal text, footnotes, labels. |

### Principles
- **Distinct Roles:** A strict separation between the wide, expressive `Salesforce-Avant-Garde` for headings and the neutral, hardworking `Salesforce-Sans` for everything else. This creates an immediate and clear hierarchy.
- **Large and Light Headings:** Display headings use a lighter weight (`400`) at very large sizes (`50px` to `96px`) to feel impactful yet approachable, never heavy.
- **Readability First:** Body copy prioritizes readability with a generous line height of `1.5` and a standard `400` weight.
- **Weight for Emphasis:** Bolder weights (`700`) are used sparingly for emphasis in sub-headings and button text, creating clear focal points.

## 4. Component Stylings

### Buttons

Primary buttons are solid purple, while secondary buttons are outlines. Both use a `4px` border radius and a `700` font weight.

```css
/* Base Button Style */
.c-button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 12px 16px;
  font-family: var(--font-family-body);
  font-size: 14px;
  font-weight: 700;
  border-radius: 4px;
  border: 1px solid transparent;
  cursor: pointer;
  text-decoration: none;
  transition: box-shadow 0.42s cubic-bezier(0.165, 0.84, 0.44, 1),
              background-color 0.42s cubic-bezier(0.165, 0.84, 0.44, 1),
              color 0.42s cubic-bezier(0.165, 0.84, 0.44, 1);
}

/* Primary Button */
.c-button--primary {
  background-color: #611f69;
  color: #ffffff;
  border-color: #ffffff; /* Based on token, might be specific to context */
}

.c-button--primary:hover {
  background-color: #4a154b; /* Darker purple on hover */
  box-shadow: 0 4px 12px rgba(0,0,0,0.15);
}

/* Secondary Button */
.c-button--secondary {
  background-color: transparent;
  color: #611f69;
  border: 1px solid #611f69;
}

.c-button--secondary:hover {
  background-color: #f9edff; /* Light lavender fill on hover */
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

/* Large Button Variant */
.c-button--large {
  padding: 19px 40px 20px 40px;
  font-size: 14px; /* Size can vary */
}

/* Disabled State */
.c-button:disabled {
  background-color: #dddddd; /* Inferred disabled color */
  color: #808080;
  border-color: #dddddd;
  cursor: not-allowed;
}
```

### Cards & Containers

Cards are used to feature content, customers, or links. They have generous padding, rounded corners, and lift off the page on hover.

```css
.c-card {
  background-color: #ffffff;
  border-radius: 16px;
  padding: 24px;
  box-shadow: rgba(0, 0, 0, 0.1) 0px 5px 20px 0px;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

.c-card:hover {
  transform: scale(1.05);
  box-shadow: rgba(0, 0, 0, 0.1) 0px 1rem 2rem;
}

.c-card:active {
  transform: scale(1.02);
  box-shadow: rgba(0, 0, 0, 0.2) 0px 4px 8px -3px;
}

/* Purple Section Container */
.section-container--purple {
  background-color: #4a154b;
  color: #ffffff;
  padding: 60px 24px;
  /* Often paired with a curved divider */
}
```

### Inputs & Forms

Form elements prioritize clarity and accessibility, with a very prominent focus state.

```css
.c-form__label {
  display: block;
  font-family: var(--font-family-body);
  font-size: 14px;
  font-weight: 700;
  margin-bottom: 8px;
  color: #1d1c1d;
}

.c-form__input {
  width: 100%;
  padding: 12px 16px;
  font-size: 16px;
  font-family: var(--font-family-body);
  border: 1px solid #808080;
  border-radius: 8px; /* Inferred from visual style */
  background-color: #ffffff;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.c-form__input::placeholder {
  color: #696969;
}

.c-form__input:focus {
  outline: 2px solid #611f69;
  outline-offset: 5px;
  border-color: #611f69;
}
```

### Navigation

The primary navigation is clean and functional, using body text styles for links.

```css
.c-nav--primary {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px 0;
  background-color: #ffffff;
}

.c-nav__link {
  font-family: var(--font-family-body);
  font-size: 15px;
  font-weight: 400;
  color: #000000;
  text-decoration: none;
  padding: 8px 12px;
  border-radius: 4px;
}

.c-nav__link:hover {
  color: #611f69;
  background-color: #f9edff;
}
```

### Links

Standard text links are colored blue to stand out from body copy.

```css
a {
  color: #1264a3;
  text-decoration: none;
  font-weight: 400;
  transition: color 0.2s ease;
}

a:hover {
  color: #1264a3;
  text-decoration: underline;
}
```

### Badges

Pill-shaped badges are used for categorization or tags.

```css
.c-badge {
  display: inline-block;
  padding: 8px 16px;
  font-size: 14px;
  font-weight: 600;
  border-radius: 48px;
  background-color: #f9edff;
  color: #1d1c1d;
}
```

## 5. Layout Principles

### Spacing System
The system is based on a **4px** base unit. All padding, margins, and layout gaps should use multiples of this unit.
- **Scale:** `4px`, `8px`, `12px`, `16px`, `20px`, `24px`, `32px`, `40px`, `48px`
- **Usage Context:**
    - `4px`: Micro-spacing within components.
    - `8px`: Gaps between icons and text, small component padding.
    - `12px`: Standard component padding (e.g., buttons).
    - `16px`: Medium component padding, gaps between related elements.
    - `24px`: Padding within cards, space between stacked form fields.
    - `32px`: Gaps between cards in a grid.
    - `40px`: Padding for smaller page sections.
    - `48px`: Padding for major page sections.

### Grid & Container
_Note: container widths and column counts are not extracted from the source. The values below are reasonable defaults inferred from the visible layout density._
- **Max Width:** `1280px` for the main content container.
- **Columns:** A standard 12-column grid.
- **Gutter:** `24px` or `32px` between columns.
- **Section Padding:** Major sections typically use `48px` or more of vertical padding.

### Whitespace Philosophy
Whitespace is used generously to create a sense of calm and focus. Large, open areas of white or purple serve to separate distinct ideas and guide the user's attention. The space within components is equally considered, ensuring that text is always highly readable and interactive elements have ample room to breathe.

### Border Radius Scale
- **4px:** Buttons, small UI elements.
- **8px:** Form inputs, smaller containers.
- **16px:** Standard cards, content containers.
- **48px, 50px, 90px:** Pills, badges, and fully rounded/circular elements.

## 6. Depth & Elevation
Depth is used sparingly, primarily to lift interactive cards and navigation elements off the page. The `z-index` values are well-structured for complex UI like dropdowns and modals.

| Level | Treatment | Use |
|---|---|---|
| z-1 | `z-index: -1;` | Decorative background elements. |
| z-0 (Flat) | `box-shadow: none;` | Default state for all base content and backgrounds. |
| z-1 (Interactive) | `box-shadow: rgba(0, 0, 0, 0.1) 0px 5px 20px 0px;` | Default state for cards and interactive panels. |
| z-2 (Hover) | `box-shadow: rgba(0, 0, 0, 0.1) 0px 1rem 2rem;` | Hover state for cards to indicate elevation. |
| z-3 (Dropdowns) | `z-index: 6;` `box-shadow: rgba(0, 0, 0, 0.1) 0px 0px 32px 0px;` | Navigation dropdowns and popovers. |
| z-4 (Sticky UI) | `z-index: 100;` | Sticky navigation bars or table of contents. |
| z-5 (Overlay) | `z-index: 1000;` | Expanded navigation menu, modals. |

### Shadow Philosophy
Shadows are soft and diffuse, used to create a subtle sense of depth rather than a hard separation. The default shadow is `rgba(0, 0, 0, 0.1) 0px 5px 20px 0px`, providing a gentle lift. On hover, the shadow expands and softens further to `rgba(0, 0, 0, 0.1) 0px 1rem 2rem`, enhancing the feeling of the element floating closer to the user.

## 7. Do's and Don'ts

### Do
- Use `#611f69` for all primary call-to-action Button backgrounds.
- Set all heading text with the `Salesforce-Avant-Garde` font family.
- Apply a `16px` border-radius to all primary content Cards.
- Use `#1264a3` for all inline text links and provide a hover underline.
- Ensure all focusable elements use the `2px` solid `#611f69` outline with a `5px` offset.
- Use the `4px` base spacing unit for all margins and padding (e.g., `16px`, `24px`).
- Reserve `#f9edff` for subtle background highlights or Badge backgrounds.
- Pair large `96px` Display headings with `18px` Body text for clear hierarchy.
- Use a `4px` border-radius for all Buttons.

### Don't
- Use `Salesforce-Avant-Garde` for any paragraph or body text.
- Apply a border-radius other than `4px`, `8px`, `16px`, or `48px+` to elements.
- Use colors other than `#1264a3` for standard text links.
- Place body text (`#1d1c1d`) on a dark purple (`#4a154b`) background without sufficient contrast.
- Forget to implement the `scale(1.05)` transform on Card hovers.
- Use a font weight other than `700` for Button text.
- Create shadows with hard edges; use the soft, diffuse values like `rgba(0, 0, 0, 0.1) 0px 5px 20px 0px`.
- Use any spacing value that is not a multiple of `4px`.
- Apply a background color to the Secondary Button; it must be an outline.

## 8. Responsive Behavior
- **Breakpoints:**
| Breakpoint Name | Width | Key Changes |
|---|---|---|
| Mobile | `< 768px` | Single-column layout. Navigation collapses to a hamburger menu. Typography scales down. Padding is reduced. |
| Tablet | `≥ 768px` | Two or three-column grids become possible. Full navigation may appear. Font sizes increase slightly. |
| Desktop | `≥ 1024px` | Full multi-column layouts. Max container width is enforced. Hover effects are primary. |
| Desktop Large | `≥ 1280px` | Increased whitespace and padding around the main container. Larger visuals may be used. |

- **Touch Targets:**
    - All buttons and interactive links should have a minimum tap area of `44px` by `44px`.
    - Maintain at least `8px` of space between tappable elements.

- **Collapsing Strategy:**
    - **Navigation:** The primary navigation bar collapses into a hamburger icon, which opens a full-screen overlay menu.
    - **Cards:** Card grids stack vertically into a single column on mobile.
    - **Typography:** Display headings (`96px`, `58px`) will scale down significantly on mobile to prevent overflow.
    - **Padding:** Section padding is reduced from `48px+` to `24px` or `32px` on mobile.
    - **Forms:** Inputs remain full-width to be easily tappable.
    - **Spacing:** Gaps between elements in a grid are reduced.

## 9. Agent Prompt Guide

### Quick Color Reference
- **Primary CTA:** `#611f69` (background), `#ffffff` (text)
- **Primary Background:** `#ffffff`
- **Dark Section Background:** `#4a154b`
- **Text (Headings & Body):** `#1d1c1d`
- **Text (Secondary):** `#696969`
- **Text Link:** `#1264a3`
- **Focus Outline:** `#611f69`
- **Accent Background:** `#f9edff`

### Iteration Guide
1. **Always** use `#611f69` for primary buttons and `#611f69` border for secondary buttons.
2. **Always** use `Salesforce-Avant-Garde` for headings (H1, H2, Display) and `Salesforce-Sans` for body text.
3. **Always** use the 4px-based spacing scale: `4, 8, 12, 16, 20, 24, 32, 40, 48`.
4. **Always** use these border radii: `4px` (buttons), `8px` (inputs), `16px` (cards), `48px+` (pills).
5. **Always** build cards with a `16px` radius and a `rgba(0, 0, 0, 0.1) 0px 5px 20px 0px` box-shadow.
6. **Always** give buttons `700` font-weight and a `4px` radius.
7. **Always** style form input focus states with a `2px` solid `#611f69` outline at a `5px` offset.
8. **Always** collapse the main navigation to a hamburger menu on screens smaller than `768px`.
9. **Always** animate card hovers with `transform: scale(1.05)` and an expanded shadow.
10. **Always** ensure text contrast meets WCAG AA; `#1d1c1d` on `#ffffff` is the primary high-contrast pair.