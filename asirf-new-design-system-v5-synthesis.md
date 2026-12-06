---
title: Asirf — New Website Design System — Version 5 — Synthesis
version: 5.1
status: Complete design specification; not an implemented redesign
language: English
created: 2026-11-06
updated: 2026-11-06
scope: Public website, shared identity, and workspace application guidance
---

# Asirf — New Website Design System — Version 5 — Synthesis

## 1. Purpose and authority

This standalone Version 5.1 combines the strongest layout, typography, component, and interaction decisions from the four preceding directions. It uses one aubergine brand family across controls and artwork. The merge preserves design principles rather than accumulating every edition's palette. Existing earlier edition files remain unchanged.

It is a design specification, not evidence of a deployed website, an approved asset library, or newly available product functionality. It does not modify the current implementation. When implementing this direction, update the public design documentation and public tokens together; do not silently combine this proposal with an older identity.

The owner's latest constraints govern this specification:

- Study dimensions, proportions, spacing, text length, and media size together. Neither crowding nor excessive empty space is a design goal.
- Describe the work using direct product language: posts, videos, app screenshots, scheduling, and publishing where supported.
- Use no invented place, character, production-world metaphor, or narrative concept to explain the brand.
- Customize every graphic and visual example for Asirf.
- Distinguish interactive controls from static information.
- Avoid generic AI website patterns through actual composition and execution, not merely a font or color change.

Product behavior remains governed by the current product specification and implemented eligibility rules. Prices and allowances come from the active catalog. A visual example never establishes product availability.

### Design read

A public website for app owners evaluating software that creates social posts and supports publishing, with precise spacing, direct language, strong output examples, and restrained interaction. The visual language is a disciplined modular grid with media-led composition, not a fictional environment.

### Calibration

| Dimension | Decision | Meaning |
|---|---|---|
| Design variance | 6/10 | Unequal, purposeful proportions within a consistent grid |
| Motion intensity | 3/10 | Playback and useful state changes; no ambient movement system |
| Visual density | 3/10 | Comfortable reading and clear grouping; complexity disclosed when needed |
| Brand expression | Concentrated | Output presentation and typography carry identity; chrome stays quiet |

These are design intentions, not numeric quality scores.

## 2. What the visitor should understand

Within the opening view, a visitor should understand what Asirf does, recognize the relevance to their app, see a representative output, and find the next action.

The rest of the homepage answers practical questions:

1. What does the output look like?
2. What app information is needed?
3. What can I review, schedule, or publish?
4. What does a plan include?
5. What limitations should I know before signing up?

This is an information hierarchy, not a narrative device. Sections can be understood independently. No essential explanation should depend on watching an animation or reaching the bottom of the page.

### Audience

App owners and developers who want useful social content without managing every production step. They are evaluating output quality, app accuracy, control, pricing, and channel eligibility. The website should respect their time and let them inspect the work.

### Desired character

Specific, capable, visually considered, and easy to use. Confidence comes from clear examples and legible decisions. Avoid exaggerated promises, novelty for its own sake, and technical theater.

## 3. Reference synthesis

Reference documents are source material, not cumulative instructions. The following decisions form one system. The website must not look like a collection of reference pages attached to each other.

| Reference | Adopt | Adapt for Asirf | Exclude |
|---|---|---|---|
| Base44 | Strong hierarchy, generous section rhythm, simple containers | Media proportions and action hierarchy | Its original orange, dotted background, oversized type used without checking fit |
| Notion | Clear grouping, low visual noise, approachable graphics | Illustration style and progressive disclosure | Mandatory hover movement on every card; arbitrary limits on repeated CTAs |
| Apollo | Real output beside an explanation; clear capability categories | Categories follow actual Asirf functions | Mandatory four-color pillars, taupe page frame, unsupported social proof |
| Creatify | Immediate visibility of representative output; useful playback | One prominent preview rather than many autoplay videos | Gradient-led identity, pervasive motion, duplicated fast transition rules |
| Fireworks | Legible hierarchy and explicit interaction states | Technical evidence only where useful to buyers | Benchmark styling without real data; heavy heading weights everywhere |
| PostHog | Distinctive supporting illustration and clear controls | Controlled personality in composition | Mascot-driven identity, constant bounce, excessive surface decoration |
| Convex | Careful surface separation and readable technical material | Help pages and relevant technical details | Code-editor palette as brand identity; dark-only presentation |
| Craigslist | Direct labels, fast access, low overhead | Utility pages and resource lists | Dense small links, browser-default appearance, blanket rejection of visual media |
| Exa, supplied earlier | Limited accent use, readable neutrals, restrained elevation | One semantic action system | Conflicting primary button rules; automatic serif pairing |

### Four-edition synthesis and source boundaries

| Edition | Contribution retained | How it appears here | Deliberately not inherited |
|---|---|---|---|
| 1: initial neutral/action proposal | Clear output-first hierarchy, readable sans typography, comfortable layout | Opening view, main container system, text measure, direct labels | Its original blue action color, which the owner subsequently rejected |
| 2 | More exact geometry, complete states, stronger token ownership | Component contracts and spatial arithmetic | Its separate accent palette |
| 3 | Quiet surfaces and restrained supporting illustration | Calm grouping and low-chroma drawing treatment | Its separate accent palette |
| 4 | Aubergine functional identity and controlled contrast | One brand ramp for actions, focus, and restrained artwork | Its second supporting accent |

Edition 1 is the initial direction recorded in the design conversation; its original standalone file was revised into Edition 2 earlier. This synthesis does not claim that four separate source files currently exist. Editions 2, 3, and 4 are preserved exactly as found. No historical file is recreated, renamed, or changed by this document.

The merger is selective: every retained rule must agree with the final semantic roles below. Dimensions and behavior are shared foundations, not four competing alternatives. The document does not ask an implementer to choose an edition separately for each section.

### One governing visual decision

The recognizable Asirf composition is a clearly presented social post beside its real app material, with precisely aligned controls and plain explanatory text. The media is the visual anchor. The surrounding interface is deliberately quieter.

Use this relationship in the homepage preview, examples, capability view, and workspace library. Do not reproduce the same layout in every section.

## 4. Color system

### Committed direction

**One aubergine family, neutral surfaces, and the original colors of real media.** The primary action is deep aubergine in light mode and pale orchid in dark mode. Supporting artwork uses quieter stops from the same family, with neutral shapes carrying most of the illustration.

### Why the previous blend was simplified

Assigning a different color to every reference still leaves several visual identities on one page. This revision removes the additional artwork palettes from the specification and from the token contract. The four-edition synthesis now concerns proportions, clarity, typography, and interaction quality.

Aubergine owns action and selection. Artwork shares its hue but has lower visual weight. Layout, scale, negative space, and actual output provide variety. A new section never receives a new accent merely to look different.

The earlier request to replace blue remains in force. Real screenshots, social output, and third-party marks retain their genuine colors; they do not become brand tokens.

Success, warning, and error keep dedicated semantic colors. These appear only for an actual status and always include explicit text. They are not decorative colors or alternative CTA families.

### Reference ramp

The aubergine ramp is ordered by perceptual lightness and checked in OKLCH. Hex values are the canonical sRGB delivery values. Do not interpolate the ramp in HSL or create unrelated hover colors. If new stops are needed, interpolate in OKLCH, check gamut, and rerun contrast checks.

| Reference token | sRGB value | Use |
|---|---|---|
| `aubergine-50` | `#F8F2FC` | Very light artwork ground |
| `aubergine-100` | `#EDE5F5` | Light selected surface |
| `aubergine-200` | `#E4CDF7` | Supporting illustration fill |
| `aubergine-300` | `#D4B5EF` | Dark-mode primary action |
| `aubergine-400` | `#B58CD7` | Illustration detail; not normal text |
| `aubergine-500` | `#8A62AE` | Illustration detail; not default UI text |
| `aubergine-600` | `#603F83` | Light-mode primary action |
| `aubergine-700` | `#50316F` | Light hover and focus |
| `aubergine-800` | `#412459` | Light pressed and selected text |
| `aubergine-900` | `#361D4A` | Deep artwork detail |
| `aubergine-950` | `#301341` | Dark action label |

### Light theme

| Semantic token | Value | Role |
|---|---|---|
| `canvas` | `#FBFAFD` | Page ground |
| `surface-subtle` | `#F0EDF5` | Grouped material and quiet bands |
| `surface-raised` | `#FEFDFF` | Menus, dialogs, inset panels |
| `text-primary` | `#27212E` | Headings, body, important labels |
| `text-secondary` | `#574F61` | Supporting descriptions |
| `text-muted` | `#685F73` | Metadata and helper text |
| `border-subtle` | `#DFD8E6` | Decorative edges only |
| `border-control` | `#8A7B97` | Required control boundary |
| `action` | `#603F83` | Primary action and inline links |
| `action-hover` | `#50316F` | Primary hover fill |
| `action-pressed` | `#412459` | Primary pressed fill |
| `action-soft` | `#EDE5F5` | Selection and compact information background |
| `on-action` | `#FFFBFF` | Label on every primary action fill |
| `focus` | `#50316F` | Opaque keyboard focus ring |
| `selected-text` | `#412459` | Text and icons inside action-soft |
| `disabled-bg` | `#E6DFED` | Unavailable control fill |
| `disabled-text` | `#685F73` | Unavailable control label |

### Dark theme

| Semantic token | Value | Role |
|---|---|---|
| `canvas` | `#1C1921` | Page ground |
| `surface-subtle` | `#27222F` | Grouped material and quiet bands |
| `surface-raised` | `#332C3C` | Menus, dialogs, inset panels |
| `text-primary` | `#F8F2FC` | Headings, body, important labels |
| `text-secondary` | `#D4C7DF` | Supporting descriptions |
| `text-muted` | `#B7A6C5` | Metadata and helper text |
| `border-subtle` | `#4C4057` | Decorative edges only |
| `border-control` | `#9C88AE` | Required control boundary |
| `action` | `#D4B5EF` | Primary action and inline links |
| `action-hover` | `#E4CDF7` | Primary hover fill |
| `action-pressed` | `#C59DE7` | Primary pressed fill |
| `action-soft` | `#412E53` | Selection and compact information background |
| `on-action` | `#301341` | Label on every primary action fill |
| `focus` | `#E4CDF7` | Opaque keyboard focus ring |
| `selected-text` | `#E4CDF7` | Text and icons inside action-soft |
| `disabled-bg` | `#3D3246` | Unavailable control fill |
| `disabled-text` | `#B7A6C5` | Unavailable control label |

### Status colors

Status colors are role-specific. They never replace the primary action simply because a button concerns a successful state.

| Role | Light foreground / background | Dark foreground / background |
|---|---|---|
| Success | `#235B48` / `#EBF5EF` | `#9ED8BC` / `#20372B` |
| Warning | `#775016` / `#FBF1DC` | `#EDD196` / `#3D301C` |
| Error | `#AD302B` / `#FCEEEA` | `#FFB8AA` / `#452820` |
| Information | `selected-text` / `action-soft` | `selected-text` / `action-soft` |

Every status includes words. Add a distinct icon for errors and warnings; never use the primary action color as the only way to distinguish an error. A selected tab is not a published post.

### Color distribution and placement

Neutral surfaces dominate. Strong aubergine is concentrated around action and selection; illustrations use neutral structure and small, quieter details from the same hue family.

| Element | Color behavior |
|---|---|
| Primary action | Solid action fill and on-action label; same label color across its three fill states |
| Secondary action | Raised surface, control boundary, primary text; subtle fill change on hover |
| Inline link | Action foreground with a persistent underline |
| Selected tab | Action-soft fill and selected-text; explicit selected semantics |
| Focus | Opaque focus ring separated from the component by the canvas or parent surface |
| Static heading | Primary text; no accent word added merely for decoration |
| Illustration | Neutral shapes with low-chroma aubergine detail; no additional accent family |
| Screenshot and output | Original colors; no global brand-color filter |
| Status | Dedicated status foreground/background pair plus explicit label |

### Quiet artwork roles

| Semantic role | Light theme | Dark theme | Use |
|---|---|---|---|
| `art-fill` | `#EDE5F5` | `#332C3C` | Small, quiet illustration surface |
| `art-ink` | `#412459` | `#D4B5EF` | Necessary outline or label against art-fill |

These are aliases into the existing aubergine and surface tokens, not a second palette. Artwork text stays accessible HTML. Use the art-ink/art-fill pair only as specified; do not assume an arbitrary ramp stop is readable against every background.

### Visual hierarchy and accent limits

- Neutral surfaces and text carry roughly 90–95% of website chrome, excluding real media.
- Aubergine controls, selection, and artwork collectively occupy roughly 5–10%. These are review guides, not fill quotas.
- One dominant filled action per local decision group. Secondary actions use neutral surfaces or links.
- An illustration is predominantly neutral; start with no more than 15% of its area in pale aubergine and one small darker detail if necessary.
- On a view containing a strong CTA and colorful output, reduce decorative accent first.
- Do not use saturated illustration fills, full-section brand washes, or several equally prominent purple panels.
- Retain the same action treatment across the site. Never change button hue by section or platform.

### Section color assignment

| Area | Surface | Accent use |
|---|---|---|
| Navigation | Canvas | Signup action, current state, focus |
| Hero | Canvas | Primary action; quiet same-family illustration detail if needed |
| Output gallery | Neutral subtle surface | Playback and gallery controls; media remains original |
| App material and controls | Canvas / raised surface | Selected tab and real actions; restrained same-family drawing |
| Pricing | Canvas | Plan actions; no separate plan colors |
| FAQ and forms | Canvas | Links and focus; error only when a real error exists |
| Final action and footer | Neutral subtle / canvas | Final action and links |
| Workspace | Semantic surfaces | Controls and actual status; no decorative status colors |

Static content has no saturated badge, hover lift, or status-colored border. If a screen feels busy, remove unnecessary colored surfaces and duplicate emphasis before reducing text size or spacing.

### Pairing and theme rules

- Normal text is at least 4.5:1. Aim higher for body copy and metadata when practical.
- Meaningful non-text boundaries and focus indicators are at least 3:1 against their immediate surroundings where required.
- Decorative borders may be quieter; they must not be the sole cue that an input exists.
- Use selected-text inside action-soft. Use on-action only inside action, action-hover, or action-pressed.
- Never use a mid-ramp illustration color as text without calculating its exact background pairing.
- Disabled controls keep readable labels; unavailable does not mean invisible. Explain an important unavailable action nearby.
- On image backgrounds, put player controls on an opaque theme surface. Do not depend on a photograph being dark enough.
- One page uses one theme. Theme preference persists, supports the system setting, and is applied before first paint where the architecture permits.
- Theme switching changes chrome and interface artwork, not customer media or brand marks from other services.
- No tinted full-page glow, mesh, grain, dot grid, gradient text, or accent shadow.
- Status information remains understandable in grayscale and without color discrimination.

The opaque token matrix is calculated in Section 26. Browser review remains necessary for composites, image backgrounds, anti-aliasing, focus geometry, and actual control boundaries.

## 5. Typography

### Typeface decisions

Use **Manrope** for Latin headings, body text, navigation, and controls. Its open shapes and restrained geometric character fit short product copy and compact labels. Identity comes from its measured use, not from mixing decorative families.

Use **IBM Plex Sans Arabic** for Arabic content. Keep one Arabic family across headings and body. Match optical size and weight to the Latin system, rather than forcing identical numerical metrics.

These are proposed typefaces. Acquire the correct font files, confirm the applicable redistribution terms, verify language coverage, and include notices before shipping. No font file is supplied by this document.

| Role | Latin family | Arabic family | Weight |
|---|---|---|---|
| Display and section titles | Manrope | IBM Plex Sans Arabic | 650 for hero, 600 for other titles; 600 Arabic |
| Body | Manrope | IBM Plex Sans Arabic | 400 |
| Navigation and buttons | Manrope | IBM Plex Sans Arabic | 600 Latin; 500 Arabic |
| Metadata | Manrope | IBM Plex Sans Arabic | 400 |

No serif accent words, script headings, faux handwriting text, or decorative monospace labels. Code examples, if genuinely needed in documentation, may use the platform monospace stack. Prices and changing counts use tabular numerals without changing family.

### Type scale

All sizes are design targets in CSS pixels at the browser's default root size. Implement text sizes in rem, and allow browser text enlargement.

| Role | Wide desktop | Tablet | Mobile | Latin line height | Arabic line height |
|---|---:|---:|---:|---:|---:|
| Hero display | 64 | 52 | 36 | 1.10 | 1.30 |
| Page title | 48 | 40 | 32 | 1.15 | 1.35 |
| Section title | 40 | 34 | 28 | 1.20 | 1.40 |
| Subsection title | 28 | 26 | 24 | 1.25 | 1.45 |
| Component title | 20 | 20 | 20 | 1.40 | 1.50 |
| Lead paragraph | 20 | 18 | 18 | 1.55 | 1.70 |
| Body | 16 | 16 | 16 | 1.60 | 1.75 |
| Control label | 15 | 15 | 16 | 1.40 | 1.50 |
| Caption / metadata | 13 | 13 | 14 | 1.50 | 1.65 |

These are role sizes, not a requirement to use every size on every page. A three-line mobile display may retain its role-specific line height if glyph clearance and readability pass visual review. Longer headings should be rewritten or recomposed; paragraph-like text always uses body leading. Never compress Arabic to fit a Latin height budget.

### Typesetting rules

- Hero title: normally 5–10 English words, up to two lines on wide desktop and three on narrow screens. Rewrite or reduce fluid size before forcing awkward breaks.
- Latin display tracking: approximately `-0.025em`; section titles `-0.015em`; body and controls normal.
- Arabic tracking: normal. Never add Latin-style negative tracking to connected Arabic letters.
- Hero title measure: approximately `15–19ch`, adjusted for actual font and copy.
- Supporting hero copy: normally 18–30 words, one compact paragraph. Essential eligibility clarification may sit in a separate, restrained note.
- Body measure: 55–70 Latin characters per line in reading sections; visually inspect Arabic measure rather than using Latin character counts.
- Text is aligned to the leading edge. Do not justify interface text.
- Use `text-wrap: balance` for short headings and `text-wrap: pretty` for short descriptions. Keep long-form reading conventional.
- Never truncate pricing conditions, errors, essential button labels, or primary descriptions.
- Inputs stay at least 16px on mobile. Do not shrink them with transforms.
- Load actual weights. Do not rely on synthetic bold or italic. Self-host WOFF2 with a considered fallback and `font-display: swap`.
- Keep meaningful text selectable. Text inside screenshots does not replace the page's accessible explanation.

### Optical proof and font loading

Prepare a type specimen with the real headline, two-line section title, 60-word paragraph, longest navigation label, a currency amount, an Arabic paragraph, and a mixed-script app name. Review it at 390px and 1440px before freezing the face or metric overrides.

Use a Manrope variable font file only if it genuinely supplies weight 650. Load actual IBM Plex Sans Arabic weights 400, 500, and 600. If a requested weight is unavailable, use a supplied weight and recheck wrapping rather than allowing synthetic bold. Do not add a second Latin sans to create artificial distinction.

Tune fallback metrics after measuring the chosen files. Preload only the font resource needed for the initial locale and first view. Do not preload both locale stacks and every weight on every page.

### Text hierarchy in one component

A preview caption uses a 16px/600 app name, 14px/400 description, and 13px/400 metadata on desktop. These form three levels through weight, spacing, and semantic text color, not three unrelated fonts. Arabic metadata may use 14px for legibility. A label stays with the media it names.

## 6. Layout geometry and spatial study

### Core widths

| Layout role | Maximum width | Use |
|---|---:|---|
| Main content | 1200px | Navigation, hero, normal page sections |
| Media showcase | 1360px | Selected output display on wide screens |
| Reading | 720px | Help, policy, FAQ answers, longer explanation |
| Form | 560px | Contact and account forms |
| Compact confirmation | 440px | Short dialogs and narrow tasks |

At 1440px, a 1200px section has 120px outer margins. At 1280px, the 1200px maximum leaves 40px margins; smaller widths follow the minimum-margin table. At 390px, 20px margins leave 350px of usable content. Do not expand text just because media can use a wider container.

### Grid and proportion arithmetic

- Wide desktop: 12 columns, 24px gutters. At 1200px content width, each column is 78px: `(1200 - 11 × 24) / 12`.
- Tablet: 8 conceptual columns, 24px gutters where space allows.
- Mobile: 4 conceptual columns, 16px gutters; most content spans the full available width.
- At 1440px, the hero uses a five-column copy region (486px), a 126px separation region, and a six-column media region (588px). Those regions total 1200px. The separation comprises one unused column and its two adjacent gutters.
- At 1280px, use a 1200px container when its 40px outer margins fit; otherwise follow the margin table. Recheck text/media minima rather than preserving desktop proportions mechanically.
- Below the point where copy is less than 360px or the media region is less than 400px, stack the hero. Arabic or longer labels may trigger stacking earlier.
- Explanatory sections may use a 384px copy area, a 48px gap, and a 768px visual area at 1200px total. This is a separate named composition, not a forced copy of the hero.
- Align text, media captions, and controls to shared leading edges.
- Use CSS Grid tracks and intrinsic sizing. Avoid accumulated percentage calculations and absolutely positioned content layout.

### Horizontal page margins

| Viewport width | Minimum inline margin |
|---|---:|
| 320–374px | 16px |
| 375–639px | 20px |
| 640–959px | 24px |
| 960–1279px | 32px |
| 1280px and above | 40px, with centered maximum-width containers |

Safe-area insets supplement these margins where needed. Content backgrounds may bleed; text and controls remain inside usable margins.

### Spacing scale

Use a 4px base with tokens: `4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80, 96, 120, 144`.

| Relationship | Typical gap |
|---|---:|
| Icon to short label | 8px |
| Label to input | 8px |
| Input to helper or error | 8px |
| Title to short description | 12–16px |
| Description to action group | 24px |
| Adjacent filled or bordered controls | 12px |
| Distinct control groups | 24–32px |
| Related content blocks | 24–32px |
| Independent groups inside a section | 48–64px |
| Major section padding, desktop | 80–96px per vertical edge |
| Major section padding, mobile | 48–64px per vertical edge |

Group spacing is at least twice the spacing within that group. Use the small values inside a component and the large values between topics. Do not distribute every element at the same gap.

Adjacent plain sections share one separation budget: use a parent gap of 96–120px, or coordinated padding, rather than accidentally adding 96px bottom padding to another 96px top padding. A separately tinted section can carry its own padding, but its boundary must still be reviewed in the full page.

### Density rules

- One main heading and one dominant visual per major section.
- Default section copy: one short introduction and, only if needed, up to four concise points.
- Avoid more than two simultaneous focal elements in a viewport.
- Do not shrink type or gaps to make all information visible at once.
- Do not enlarge padding to disguise missing content.
- Keep labels and captions close to the material they explain.
- Use disclosure for optional detail, never for the main offer or material conditions.
- Group with spacing first, surface tone second, and lines only where needed.

### Information and action placement

A section gets one dominant action only when that action is useful there. Reading-only sections do not need a CTA. Repeated signup actions are allowed in navigation, hero, pricing, and the final action because these are distinct decision points. Do not add one to every visual group.

Distinguish three information levels: essential visible information, optional in-place detail, and specialist detail on a separate route. Prices and material conditions stay visible at the decision; extra specifications can be disclosed. No accordion is used merely to hide excessive copy that should be edited.

### Height rules

Text sections have content-driven height. No fixed-height text cards, clipped Arabic headings, or full-viewport blank separators. Aspect ratios belong to media, not whole sections.

The opening view should expose the main action at common laptop sizes. This is a composition goal, not permission to crop the preview or suppress copy. On short screens and at increased text size, natural scrolling takes priority over fitting the fold.

## 7. Homepage structure and total length

### Default section order

1. Navigation.
2. Offer and primary output preview.
3. Selected output examples.
4. App material and supported controls.
5. Pricing summary.
6. Practical questions.
7. Final action and footer.

This is the default complete homepage. Do not add separate sections for every product fact. The capabilities section may contain a focused switcher rather than multiple repeated feature rows.

### Page length budget

At **1440 × 900**, with English copy, three examples, three visible plans, collapsed questions, and default text scaling:

| Area | Approximate vertical allocation |
|---|---:|
| Navigation | 72px |
| Hero | 640–740px |
| Examples, including section spacing | 760–900px |
| App material and controls, including spacing | 720–860px |
| Pricing summary, including spacing | 640–760px |
| Collapsed FAQ, including spacing | 520–640px |
| Final action and footer | 360–440px |
| Total design target | About 3710–4410px |

At **390 × 844**, expect roughly **5300–6800px**, depending on copy, plan wrapping, selected media dimensions, and disclosure state. This is a planning envelope, not a fixed page-height requirement. Arabic, zoom, localization, and real content may require more space.

Measure actual length in the browser after assets and fonts load. If the page becomes substantially longer, remove duplicated explanations, reduce unnecessary media repetition, or move detail to a dedicated page. Do not solve length by making the interface crowded.

### Layout rhythm

Use at least four distinct functional compositions: asymmetric hero, output gallery, focused capability panel, pricing comparison, and narrow FAQ. They share edges and tokens without repeating the same boxes.

No identical icon-card grid repeated down the page. No more than two consecutive split copy/media sections. Empty tiles are never added to complete a grid.

### Section-by-section composition plan

| Area | Ground | Layout and focal item | Strong accent placement |
|---|---|---|---|
| Navigation | Canvas / opaque raised when sticky | Single baseline, wordmark at leading edge | Signup action only |
| Hero | Canvas | Five-column copy, six-column output region | Aubergine action; low-chroma same-family illustration detail |
| Examples | Surface-subtle | Wide media arrangement with captions | Active play or gallery control |
| App material and controls | Canvas | One functional panel with readable explanation | Aubergine selection; neutral and pale same-family artwork |
| Pricing | Canvas | Comparable plan content aligned to shared edges | Plan selection buttons |
| FAQ | Canvas | Narrow question column, no ornamental cards | Focus and inline links |
| Final action / footer | Surface-subtle / canvas | Compact action, then real navigation groups | Final primary action |

The tint changes only when it helps grouping. No section introduces a new accent or an inverted theme. A selected tab, a primary button, and a status label remain distinct even when they appear in the same viewport.

## 8. Navigation

Desktop navigation is 72px high; mobile navigation is 64px high. Use a solid theme surface and a subtle bottom separator when needed. Avoid a large floating capsule or glass effect as default.

Desktop content: Asirf identity, How it works, Pricing, Examples when that destination exists, Sign in, and Create free account. Contact and legal links can live in the footer.

Keep navigation on one line. Start with collapse below 960px, then test the actual localized labels; collapse earlier if they stop fitting. Do not hide individual links unpredictably to preserve a fragile layout.

Mobile menu requirements:

- Menu button has an accessible name and an expanded state.
- Opening exposes links in a stable vertical list; it does not move the underlying page sideways.
- Escape closes the menu, and focus returns to the trigger.
- A modal menu traps focus and prevents background interaction; a nonmodal disclosure follows normal page focus order.
- Selecting a destination closes the menu.
- Sticky navigation must not cover anchor targets or focused controls.

## 9. Hero composition

### Content

Use a direct, single idea. Example design copy:

> **Posts made for your app.**
>
> Bring your app details and screenshots. Asirf creates social content, with publishing to connected accounts when enabled.

Primary action: **Create free account**. Secondary action: **View examples**. A short note can clarify that an account does not include free generation. Final production copy must match the available product scope.

Do not promise virality, guaranteed reach, every platform, or immediate publication. Avoid making the headline a list of social networks.

### Geometry

- At 1440px: 1200px content width, 64px top spacing below navigation, the 126px grid separation specified in Section 6; supporting elements stay inside the media region.
- Copy region: 486px at the 1200px container. Let the paragraph use up to 44ch inside it.
- Main preview: 244–280px wide at 9:16, approximately 434–498px high.
- One supporting item may sit beside it: an app screenshot or a second still. Keep it smaller and aligned; no pile of tilted devices.
- The entire media composition remains inside its grid region. It may not overlap the headline, CTA, or navigation.
- Do not force media to grow until it pushes the action below the first common laptop view.

### Mobile

Order: headline, description, actions, preview. The preview is 224–264px wide on a 390px viewport, centered within the content column. It may appear partly below the fold. Its controls must stay visible and usable.

No adjacent mini-previews on mobile. A smaller viewport gets fewer simultaneous elements, not smaller text.

### Hero behavior

The first meaningful render includes a real poster and accessible text. A verified representative video may play muted and inline when browser policy, user preference, and network conditions permit. Playback is an enhancement. Show a play control when autoplay is unavailable.

Only one video plays automatically. Pause it when out of view, when the page is hidden, or when another item starts. Respect reduced motion and data-saving preferences where detectable. No audio starts without user action.

## 10. Output examples

Show up to three carefully selected examples on the homepage. A separate examples page can show more. Quantity does not substitute for quality.

### Presentation

- Prefer real, approved output. Label illustrative material as **Illustrative example** and generated demonstration output as **Sample output**, as appropriate.
- Include the app name, content type, language, and relevant context only when known and useful.
- A platform label describes format or a verified destination, not a successful publication unless that is established.
- Use actual aspect ratios: 9:16 for vertical video, 4:5 or 1:1 for supported image content, and natural text layout for supported text posts.
- Do not stretch or crop important output simply to make every thumbnail the same height.
- No fake views, likes, follower counts, testimonials, customers, or success badges.

### Desktop geometry

Use a wide showcase container with three vertical items around 240–264px wide, separated by 32–40px. Align captions below each item. Give the selected item an explicit play affordance, not a dramatic scale increase.

If the selected outputs have different formats, use an intentional mixed-format composition. Do not put a text post inside a fake phone to force uniformity.

### Mobile geometry

Use a manually controlled horizontal gallery with one 240–264px preview visible and a clear peek of the next item. At 390px, start with a 264px item, 24px gap, and 20px page inset; the exact visible portion of the next item follows that geometry rather than an incompatible fixed peek target. Provide labelled previous/next controls and an item count. Native horizontal scrolling is allowed; page-wide horizontal overflow is not.

No automatic carousel advance. No essential explanation hidden in later slides. Provide a full examples destination if there is more material.

### Expanded media

Opening an example reveals a labelled dialog with player controls and relevant context. Include pause/play, mute/unmute, progress, close, and captions or a transcript for meaningful speech. Preserve focus, close with Escape, and restore focus to the triggering item. Opening an example never starts a purchase or publishing action.

## 11. App material and capability panel

This section explains what the customer supplies and what they can control. Use one visual panel with a short explanatory area, not separate decorative cards for every field.

Suggested categories, subject to actual availability:

- **App details:** name, description, audience, and objective.
- **Screenshots:** genuine app screens and their use in content.
- **Review and publishing:** available videos, connected accounts, publishing permission, and status.

Categories should follow actual product scope. Do not force exactly four categories to imitate Apollo.

### Visual content

Use real screenshots or live components representing working UI. Crop irrelevant browser chrome while keeping enough context to understand the screen. Never draw a fake dashboard with arbitrary rectangles, invented metrics, or nonexistent controls.

If a proposed control is not implemented, show explanatory static material or omit it. Do not create a demonstration that suggests the customer already has that control.

### Interaction

Use labelled tabs only if content changes substantially. Tabs have selected states, keyboard navigation, correctly associated panels, and persistent focus. On mobile, the short tab list may scroll horizontally with visible overflow cues.

A tab changes the explanation and visual together. It does not auto-rotate. A screenshot can stay static; clicking it only opens a larger view if an explicit enlargement affordance exists.

Do not place real customer inputs into a public demo. An app URL field belongs here only when a functioning, clearly explained flow exists; a decorative input that does nothing is prohibited.

## 12. Illustration and drawing style

### Role

Illustration explains a specific function or supports a useful empty state. It is secondary to representative output and real app material. It must not introduce an imaginary Asirf location or mascot world.

### Style specification

- Flat, vector-oriented geometric drawing with a slightly human finish.
- Simple silhouettes, clear negative space, and consistent stroke weight.
- At a 320px-wide illustration, use approximately 2px strokes; at 640px, approximately 3px. Check optical weight rather than scaling blindly.
- Use neutral surfaces and the single aubergine family. Keep the drawing quieter than nearby controls and media. Mid-ramp colors belong to artwork; text and controls use semantic tokens. Avoid a separate rainbow palette.
- Rounded joins and restrained corner curvature. No exaggerated rubber objects or glossy inflated forms.
- One subject per illustration, normally no more than five meaningful objects.
- Keep at least 12% of the illustration canvas clear around the subject.
- No text baked into artwork. Labels remain accessible HTML.
- No heavy outlines on every internal detail, artificial paper texture, 3D clay blobs, or decorative sparkle clusters.

### Appropriate subjects

A group of genuine app screenshots, an upload selection, a post preview, a connected account control, or an empty schedule. Draw the relevant object directly. Do not add arrows or process steps unless they clarify a real relationship.

### People and photography

People may appear inside actual output examples. The website does not require unrelated stock portraits, anonymous customer faces, or decorative founder photography. If a supporting photograph is used, it needs a clear informational role and appropriate rights.

### Illustration brief template

> Create a flat vector-style illustration for Asirf explaining [specific function]. Use clear geometric forms, generous internal negative space, consistent rounded strokes, and a restricted neutral-and-aubergine palette with low-chroma fills and no secondary accent. Show [necessary objects] only. Keep the background plain or transparent. Include no typography, statistics, logos, interface claims, mascots, environmental metaphor, gradients, or decorative sparkle effects. The composition must remain legible at 240px wide.

Generated artwork is reviewed for geometry, extra details, accidental text, and resemblance to third-party identities. AI-generated UI imagery is not evidence of a real interface.

### Drawing assignment for this synthesis

- App screenshot grouping: neutral frames, one quiet art-fill shape, and a necessary outline.
- Upload or app-input explanation: neutral objects differentiated by size, spacing, and silhouette.
- Empty-state artwork: the same neutral and aubergine treatment used elsewhere on that page.
- Output gallery: actual output without brand-colored stickers or filters.
- Theme variants retain object roles. Objects never change color family on hover or theme change.

The distinguishing feature remains the relationship between real app material and a clearly presented post. Supporting drawing clarifies that relationship without introducing another color identity.

### Asset construction and export

Use a 640 × 480 source artboard for supporting illustrations, with a 48px internal safe region. A square empty-state illustration may use a 320 × 320 artboard with 32px safe padding. Avoid distorting artwork to fit a different ratio; create an alternate composition instead.

For a 640px supporting asset, use a 3px primary outline and 2px internal detail; details that disappear at 240px are removed. Use opaque neutral surfaces and the art-fill/art-ink pair. Darker brand stops are limited to small necessary details. Do not encode a UI control boundary in a pale illustration stroke.

Deliver an editable vector master and an optimized SVG with a correct viewBox, no embedded fonts, no scripts, and no unnecessary editor metadata. If a raster asset is appropriate, deliver 1× and 2× variants. Provide light and dark variants only when changing the surrounding semantic tokens cannot preserve the drawing's clarity.

Each asset entry records: purpose, placement, intrinsic ratio, light/dark treatment, accessible description or decorative status, and whether it represents real output, a UI capture, or an explanatory drawing. That classification must survive implementation.

## 13. Icons, shapes, and depth

### Icons

Use one existing maintained icon family throughout the implementation. If choosing a new family, prefer a restrained line set such as Phosphor Regular. Do not add a second library merely for one decorative glyph.

- Standard icon sizes: 16px inline, 20px in controls, 24px for prominent navigation.
- Use consistent optical weight. Icons do not automatically get colored rounded-square backgrounds.
- An icon accompanies a meaning or action. Remove decorative icons that repeat the heading.
- Social platform marks use accurate official assets and retain their required geometry.
- A familiar platform logo does not imply a supported or connected account.

### Radius scale

| Role | Radius |
|---|---:|
| Small badge or inline selection | 4px |
| Button and input | 8px |
| Small media item or ordinary container | 12px |
| Main preview, large panel, dialog | 16px |
| Circular icon button or avatar | 9999px |

Nested containers use geometrically consistent corners. Where an inner rounded panel is inset by 8px inside a 16px outer panel, start with an 8px inner radius and inspect the result.

### Elevation

Static content normally has no shadow. Surface differences and spacing establish grouping. Shadow is reserved for a real floating layer, an actionable raised control, or a media preview that needs separation.

| Level | Light treatment | Dark treatment |
|---|---|---|
| Static | None | None |
| Control | Small inset highlight and `0 1px 2px rgb(39 33 46 / 0.08)` | Subtle border and inset highlight |
| Popover | `0 8px 24px rgb(39 33 46 / 0.12)` with a subtle edge | Raised surface with a clear edge |
| Dialog | `0 20px 64px rgb(39 33 46 / 0.18)` | Raised surface and distinct scrim |

No colored glow shadows. No modal shadow on a hovered static card. Avoid using elevation as a universal decoration.

## 14. Interactive versus noninteractive elements

| Element | Interactive? | Required affordance and behavior |
|---|---|---|
| Primary or secondary button | Yes | Distinct control shape, keyboard focus, named action |
| Navigation and text link | Yes | Predictable placement, visible link treatment, real destination |
| Playable output preview | Yes | Visible play control and accessible player |
| Gallery navigation | Yes | Labelled controls, manual change, current item indication |
| Capability tab | Yes | Selected state, keyboard operation, associated panel |
| FAQ question | Yes | Full-row button, expand icon, expanded state |
| Theme and language control | Yes | Current state and explicit options |
| Pricing cycle control | Yes, if applicable | Changes actual displayed terms consistently |
| App screenshot | No by default | No pointer cursor or hover lift |
| Explanatory illustration | No | No focus stop or click treatment |
| Static feature group | No | Stable surface; no press or hover simulation |
| Status label | No by default | State text; no button styling |
| Price or allowance value | No | Readable static value; no fake counter animation |
| Platform mark | No by default | A label; interactive only with a real action |

A whole-card link is allowed only when the card has one unambiguous destination. Do not nest competing controls inside it. If a card contains several actions, give those actions separate controls and leave the container static.

Cursor changes are consequences of interaction, not decoration. A static image never uses `cursor: pointer` just because an enlargement might be added later.

## 15. Component specifications

### Buttons

| Variant | Minimum height | Inline padding | Appearance |
|---|---:|---:|---|
| Primary | 48px | 20px | Action fill, on-action label, restrained edge depth |
| Secondary | 48px | 20px | Theme surface, control boundary, primary text |
| Compact | 44px | 16px | Same hierarchy at smaller scale |
| Icon-only | 44 × 44px minimum | Optical centering | Clear boundary or stable control zone |

Use minimum height, not a hard height that clips translated labels. Standard gaps between adjacent buttons are 12px. On mobile, actions may stack within the page margins.

Required states: default, hover, pressed, focus-visible, disabled, and loading where applicable. Hover may darken the fill and adjust edge depth. Press may translate by 1px. Focus uses a 2px opaque ring with 3px separation. A loading button retains its width, states what is happening, and prevents duplicate submission.

Do not append arrows to every label. Use an icon only when it adds direction or meaning.

### Links

Inline links are identifiable without hover, normally through an underline. Navigation links may rely on their consistent navigation placement. Hover does not change word width or move the text. Visited styling is optional for marketing navigation; resource collections may use it to aid orientation.

### Inputs

- Minimum height 48px; 16px text on mobile.
- Label above the field; 8px gap.
- Helper or error text below; 8px gap.
- Placeholder illustrates an example, never replaces the label.
- Use a necessary control boundary, not the decorative border token.
- Focus, invalid, disabled, loading, filled, and valid states are specified.
- Error messages explain the issue and correction without guessing the cause.
- Preserve typed values after failure. Validation must not repeatedly move keyboard focus.

### Checkboxes and switches

Visible checkbox approximately 20px, with a nonoverlapping 44px target including its label. The checked state includes a mark, not fill alone. A switch is reserved for an immediately applicable on/off state; pending changes use a checkbox or explicit save action.

Publishing controls must state the consequence and scope. Connecting an account is separate from enabling publishing. A public preview cannot change either.

### Containers

Use a container only when a boundary helps. Internal padding: 24px mobile, 32px desktop; a large showcase may use 40–48px desktop. No global rule forces all cards to equal height. Equalize genuine comparison items only where it improves scanning.

### Dialogs and drawers

Compact task dialogs use a maximum width of 440–560px. Media dialogs size to the content without exceeding the viewport. Content can scroll; essential actions and close controls remain reachable. Support keyboard focus management, Escape, safe areas, and text enlargement. Do not place dismiss controls over unreadable imagery.

### Feedback

Use inline feedback near the cause. A toast may confirm a transient success, but persistent errors remain visible in context. Never show a completed state before the server confirms it. A completed video is distinct from a published post.

### Component state matrix

| Component | Hover / pointer | Keyboard focus | Pending | Unavailable / failure |
|---|---|---|---|---|
| Primary action | action-hover; pressed uses action-pressed | Opaque focus ring, never color alone | Preserve label area, show a specific progress label | Disabled tokens and nearby reason where needed |
| Secondary action | Subtle surface change; no global lift | Same focus geometry as primary | Preserve control dimensions | Clear unavailable state; no silent dead click |
| Inline link | Underline remains; color may use hover token | Ring or clearly visible outline around link | Navigation does not fake a successful destination | Real error destination or retry, not a dead anchor |
| Tab | Quiet surface feedback | Focus separate from selected state | Panel loading state preserves its main geometry | Error inside the panel, with retry |
| Player | Controls visible on intent and focus | Every playback control is named | Poster and load state remain visible | Error text and retry without collapsing the frame |
| Input | Stable boundary | Focus ring and current value visible | Keep text editable unless submission requires otherwise | Field-level invalid state and actionable explanation |
| Static group | No change | No focus stop | Not applicable | Missing information stays explicit |

Selected, focused, pressed, pending, and successful are separate states. A component can be selected and keyboard-focused at once. Never reuse a success badge to represent selection.

## 16. Motion and media behavior

| Token | Duration | Role |
|---|---:|---|
| Press | 100ms | Immediate tactile feedback |
| State | 160ms | Color and border changes |
| Disclosure | 200ms | Menu, popover, panel state |
| Dialog | 240ms | Enter or exit a temporary layer |
| Media crossfade | 180ms | User-selected preview replacement |

Use `cubic-bezier(0.22, 1, 0.36, 1)` for arrivals and `cubic-bezier(0.4, 0, 0.2, 1)` for a contained change. Exit may be faster than entry.

### Rules

- Motion explains a user's action or real state change.
- No parallax, scroll hijacking, pinned multi-screen sequences, magnetic cursor, typewriter heading, or continuously floating objects.
- No repeated fade-up entrance on every section. Content is readable immediately; navigation never waits for an introduction animation.
- Animate opacity and transform for movement. Short explicit color and border transitions are allowed. Never use `transition: all`.
- Avoid layout-shifting expansion. FAQ expansion may change document flow because that is its purpose, but it must not move focus or hide the answer.
- User-selected media transitions do not delay access to the content.
- Reduced motion removes movement and automatic preview playback; manual playback remains available.
- Videos pause offscreen. No more than one video plays at a time.
- Speech is accessible through captions or an available transcript. Media controls remain legible against variable imagery.
- No hover-only playback requirement: touch and keyboard users receive an equivalent control.

## 17. Copy and content system

### Voice

Direct, specific, concise, and comfortable to read aloud. Speak about what the customer supplies, receives, or controls. The user is evaluating software, not entering a fictional brand environment.

### Vocabulary

| Use | Context |
|---|---|
| Post | A social content item, when the format is not the point |
| Video | A video output or video-specific allowance |
| App screenshots | Real app material |
| Create | Initiating an available creation action |
| Review | Inspecting available output |
| Schedule | A real scheduled state or supported scheduling action |
| Publish | A confirmed publishing action or capability with eligibility stated |
| Connected account | A real authorized social account |

Do not use specialist production terminology as product positioning. Do not rename normal controls to fit a metaphor. Avoid pipeline stages, provider names, model counts, and backend architecture in public marketing copy unless a specific technical page requires them.

### Writing rules

- Sentence case for headings, buttons, and labels.
- Headings generally 3–8 words; component labels 1–4 words.
- Section descriptions normally 20–40 words. Put necessary detail in a linked page or appropriate disclosure.
- One paragraph does one job. Do not restate the heading in its first sentence.
- Avoid rhetorical sales questions, false urgency, inflated superlatives, and generic AI slogans.
- No promise of virality, guaranteed results, automatic improvement, or universal platform support.
- No unsupported free trial or free-generation claim.
- Show limitations at the relevant decision, without repeating cautionary text in every section.
- Use actual dates, quantities, and status values. Unknown values remain unknown.

### Example microcopy

| Situation | Preferred copy |
|---|---|
| Signup | Create free account |
| Pricing navigation | Compare plans |
| Media preview | Play sample |
| Missing video | No video available yet. |
| Gallery media failure | This preview could not load. Try again. |
| Publishing not enabled | Publishing is off. |
| Connected account missing | Connect an account to enable publishing. |
| Illustration | Illustrative example |
| Pricing load failure | Plans could not load. Try again. |

These are design examples. A real action must use text that accurately matches its current behavior.

### Content availability

Design the post presentation to accommodate supported formats. Publicly expose only formats currently enabled and commercially available. Local documents contain differing descriptions of format scope; do not resolve that inconsistency by making a marketing promise. Confirm runtime and catalog availability during implementation.

Likewise, support the visual geometry of TikTok, Instagram, Facebook, Reels, or other destinations without treating those names as a launch checklist. Only advertise destinations whose current availability is verified.

### Homepage copy map

| Area | Heading direction | Supporting content | Action |
|---|---|---|---|
| Hero | Posts made for your app. | Name the actual input and enabled output in one paragraph | Create free account |
| Examples | See the output. | Explain sample context only when useful | Play sample / View all examples |
| Inputs and control | Start with your app. | App details, screenshots, and the controls genuinely available | Switch a capability tab or read How it works |
| Pricing | Choose a plan. | Current allowance and billing terms | Choose the actual plan |
| Questions | Before you start. | Answers to practical purchase and setup questions | Expand a question |
| Final action | Create your Asirf account. | Clarify the account-versus-paid-generation distinction once | Create free account |

These lines establish register and length, not a script to repeat mechanically. The primary action keeps the same label wherever it has the same consequence. Replace a line when runtime scope makes it inaccurate.

## 18. Pricing

Render the number of plans in the actual catalog. No invented middle-plan recommendation, popularity badge, discount, or allowance.

### Homepage summary

- Plan name, price and currency, billing interval, main allowance, and meaningful differences.
- Three plans, if present, may use a three-column comparison because the content warrants comparison. This is not a license to repeat three-column feature cards elsewhere.
- Minimum useful plan width: approximately 280px. Stack before columns become cramped.
- Cards align price and action regions where possible; descriptions grow naturally.
- A billing-cycle control appears only if both choices are genuinely available. Update billed total, effective amount, period, and conditions together.
- Do not hardcode prices in design copy or visuals.
- Read current catalog data. On failure, show an honest retry state instead of a fallback price.

The dedicated pricing page carries detailed allowances, conditions, taxes where applicable, and account/billing explanations. Keep the homepage summary selective without hiding material terms.

## 19. FAQ, final action, and footer

### FAQ

Use five to seven practical questions on the homepage, with concise answers. Appropriate topics include required app material, real screenshots, review, publishing permission, plan allowances, and account creation. More detail belongs on How it works or Pricing.

Question rows are at least 56px high and grow with text. The entire question row is a button, with a 20px expansion icon and visible keyboard focus. Multiple answers may stay open. A collapsed answer is not loaded behind an animation delay.

### Final action

A short heading, one relevant clarification if needed, and the primary action. Do not repeat the entire hero. Use the page's existing theme and width system; no new gradient banner or unrelated accent color.

### Footer

Build from real destinations. Group product links and policy/contact links; do not force four equal columns. Include theme and language controls if those features are implemented. No newsletter form without a functioning subscription service, no invented social profiles, and no oversized decorative slogan.

## 20. Secondary page templates

| Page | Composition | Approximate desktop length target |
|---|---|---:|
| How it works | Clear title, required inputs, real UI examples, control and eligibility detail | 2200–3400px |
| Examples | Filter only when enough real content exists; media gallery and expanded player | Content-driven; paginate or load more deliberately |
| Pricing | Plan comparison, terms, billing explanation, relevant questions | 1800–2800px |
| Compare | Dated and sourced factual comparison, readable table, qualifications | Content-driven |
| Contact | Short introduction and working contact route or concise form | Usually within 1–2 desktop views |
| Privacy / Terms | Narrow reading measure, contents navigation for long documents | Content-driven; no artificial shortening |
| Account screens | Focused task, clear field labels, minimal navigation | Content-driven |

Length targets are planning aids, not page-height CSS. All public pages share navigation, footer, typography, theme, focus behavior, and component tokens.

## 21. Workspace application guidance

The public website is the primary scope. This section defines how the new identity can extend to signed-in surfaces without applying marketing dimensions to daily work.

- Reuse semantic colors, locale typography, radius rules, and interaction feedback.
- Use smaller headings, normally 24–32px, and 16–24px group spacing.
- Let the current task determine density. Do not force a spacious marketing hero into a library, schedule, or settings page.
- Keep library previews accurately proportioned; show app identity and real status nearby.
- Distinguish scheduled, processing, ready, published, failed, and unknown only when those states exist in the product.
- A schedule is not proof of publication. A ready preview is not a live post.
- Expose real permission and publishing controls without inventing a drag-and-drop calendar or exact-time editor.
- Errors stay contextual. Empty states explain what is missing and the available next action.
- Preserve the existing scope boundary between public and workspace tokens. Sharing an identity does not require accidental cross-surface CSS dependencies.

A workspace redesign requires its own screen-level specifications before implementation. This document does not claim to design every workflow.

## 22. Responsive behavior, Arabic, and zoom

### Starting adaptation thresholds

| Available width | Behavior |
|---|---|
| Below 640px | Single-column copy, stacked actions when needed, one main media preview |
| 640–959px | Wider single-column or tested two-column components; collapsed navigation |
| 960–1279px | Split hero if text and media minimum widths fit; desktop navigation only if labels fit |
| 1280px and above | Full grid and maximum-width containers |

These thresholds are initial composition values. Move a component threshold when actual content fails; do not squeeze it to preserve a nominal device category. Prefer container queries for reusable galleries and comparison groups.

### Arabic and RTL

- Set language and direction at the appropriate content boundary.
- Use logical inline properties. Reading order mirrors; media content itself does not.
- Mirror directional navigation arrows where meaningful. Do not mirror playback icons, numerals, screenshots, or platform logos.
- Keep prices, URLs, account handles, and mixed-script names in isolated directional spans such as `bdi` where appropriate.
- Use actual Arabic copy, not reversed English or literal line-by-line translation.
- Arabic line height is larger by design. Never cap its text box to English height.
- Test full Arabic labels in navigation, buttons, pricing, and errors before freezing geometry.

### Required review widths

320, 390, 768, 960, 1280, 1440, and 1920px, plus a short laptop viewport around 1280 × 720. Review both locales at 200% zoom and reflow at the equivalent of 320 CSS pixels, including 400% zoom on an appropriate desktop viewport.

No page-wide horizontal scroll. A deliberate gallery or comparison table may scroll inside its clearly labelled region, with visible cues and keyboard access.

## 23. Accessibility and practical quality

- Use semantic landmarks and correctly ordered heading levels.
- Native links navigate; buttons perform actions. Do not simulate either with clickable generic containers.
- Every icon-only control has an accessible name.
- Focus is visible, follows reading order, and is not covered by sticky elements.
- Interactive targets are at least 44 × 44px as an Asirf usability target; smaller visual marks can sit inside larger nonoverlapping targets.
- Text alternatives describe meaningful images. Decorative artwork is ignored by assistive technology.
- Status updates announce meaningful changes without repeating entire sections.
- Menus, tabs, disclosures, dialogs, and galleries work with keyboard and touch.
- No flashing, automatic sound, forced motion, or disappearing essential messages.
- Test real text selection, browser zoom, increased text spacing, and fallback fonts.
- Never label an untested implementation accessible because a component library was used.

## 24. Asset and performance plan

### Initial asset inventory

| Asset | Quantity / role | Delivery |
|---|---|---|
| Asirf identity | Approved wordmark and mark, theme variants if required | Vector |
| Hero poster | One real representative output frame | Responsive AVIF/WebP where suitable |
| Hero video | One approved preview, optional playback enhancement | Efficient web video plus poster |
| Example previews | Up to three initially | Posters first; videos loaded on demand |
| App screenshots | Only those needed to explain the example | Responsive raster at legible resolution |
| Functional illustrations | Usually two or three across the public site | Reviewed vector assets |
| Interface icons | One family | Optimized vectors |
| Fonts | Required locale and weight files only | Self-hosted WOFF2 |

### Loading policy

- Prioritize the actual above-the-fold poster, not every image.
- Give all media intrinsic dimensions or aspect ratios to prevent layout shift.
- Lazy-load below-fold visuals. Do not preload the whole gallery.
- Video sources attach on demand or when the single permitted preview is eligible to play.
- Media failure leaves useful copy, a poster or neutral fallback, and a clear retry route.
- No blank white rectangle while a preview loads.
- Use actual HTML text for captions and labels.
- Do not add an animation framework for simple CSS state changes.

Engineering targets for representative production testing: LCP within 2.5 seconds, INP within 200ms, and CLS at most 0.1 under the agreed test conditions. These are targets, not measured results. Verify lab behavior and field data when available.

## 25. Implementation token contract

### Ownership and mapping

Use a three-layer graph: reference palette → semantic role → component style. Reference values are defined once; components consume semantic roles. The public site owns its scoped tokens and does not reach into private workspace styles.

The following contract defines both themes, all foreground/background roles, disabled states, spacing, typography, and the primary control. It is implementation guidance for the proposed redesign, not a patch to the running application.

```css
:root {
  --asirf-ref-aubergine-50: #f8f2fc;
  --asirf-ref-aubergine-100: #ede5f5;
  --asirf-ref-aubergine-200: #e4cdf7;
  --asirf-ref-aubergine-300: #d4b5ef;
  --asirf-ref-aubergine-400: #b58cd7;
  --asirf-ref-aubergine-500: #8a62ae;
  --asirf-ref-aubergine-600: #603f83;
  --asirf-ref-aubergine-700: #50316F;
  --asirf-ref-aubergine-800: #412459;
  --asirf-ref-aubergine-900: #361d4a;
  --asirf-ref-aubergine-950: #301341;
  --asirf-ref-light-canvas: #fbfafd;
  --asirf-ref-light-surface-subtle: #f0edf5;
  --asirf-ref-light-surface-raised: #fefdff;
  --asirf-ref-light-text-primary: #27212e;
  --asirf-ref-light-text-secondary: #574f61;
  --asirf-ref-light-text-muted: #685f73;
  --asirf-ref-light-border-subtle: #dfd8e6;
  --asirf-ref-light-border-control: #8a7b97;
  --asirf-ref-light-on-action: #fffbff;
  --asirf-ref-light-disabled-bg: #e6dfed;
  --asirf-ref-light-disabled-text: #685f73;
  --asirf-ref-light-success-text: #235b48;
  --asirf-ref-light-success-bg: #ebf5ef;
  --asirf-ref-light-warning-text: #775016;
  --asirf-ref-light-warning-bg: #fbf1dc;
  --asirf-ref-light-error-text: #ad302b;
  --asirf-ref-light-error-bg: #fceeea;
  --asirf-ref-dark-canvas: #1c1921;
  --asirf-ref-dark-surface-subtle: #27222F;
  --asirf-ref-dark-surface-raised: #332c3c;
  --asirf-ref-dark-text-primary: #f8f2fc;
  --asirf-ref-dark-text-secondary: #d4c7df;
  --asirf-ref-dark-text-muted: #b7a6c5;
  --asirf-ref-dark-border-subtle: #4c4057;
  --asirf-ref-dark-border-control: #9c88ae;
  --asirf-ref-dark-action-hover: #e4cdf7;
  --asirf-ref-dark-action-pressed: #c59de7;
  --asirf-ref-dark-action-soft: #412E53;
  --asirf-ref-dark-focus: #e4cdf7;
  --asirf-ref-dark-selected-text: #e4cdf7;
  --asirf-ref-dark-disabled-bg: #3d3246;
  --asirf-ref-dark-disabled-text: #b7a6c5;
  --asirf-ref-dark-success-text: #9ed8bc;
  --asirf-ref-dark-success-bg: #20372b;
  --asirf-ref-dark-warning-text: #edd196;
  --asirf-ref-dark-warning-bg: #3d301c;
  --asirf-ref-dark-error-text: #ffb8aa;
  --asirf-ref-dark-error-bg: #452820;
}

.asirf-site {
  color-scheme: light;
  --asirf-art-fill: var(--asirf-action-soft);
  --asirf-art-ink: var(--asirf-selected-text);
  --asirf-canvas: var(--asirf-ref-light-canvas);
  --asirf-surface-subtle: var(--asirf-ref-light-surface-subtle);
  --asirf-surface-raised: var(--asirf-ref-light-surface-raised);
  --asirf-text-primary: var(--asirf-ref-light-text-primary);
  --asirf-text-secondary: var(--asirf-ref-light-text-secondary);
  --asirf-text-muted: var(--asirf-ref-light-text-muted);
  --asirf-border-subtle: var(--asirf-ref-light-border-subtle);
  --asirf-border-control: var(--asirf-ref-light-border-control);
  --asirf-action: var(--asirf-ref-aubergine-600);
  --asirf-action-hover: var(--asirf-ref-aubergine-700);
  --asirf-action-pressed: var(--asirf-ref-aubergine-800);
  --asirf-action-soft: var(--asirf-ref-aubergine-100);
  --asirf-on-action: var(--asirf-ref-light-on-action);
  --asirf-focus: var(--asirf-ref-aubergine-700);
  --asirf-selected-text: var(--asirf-ref-aubergine-800);
  --asirf-disabled-bg: var(--asirf-ref-light-disabled-bg);
  --asirf-disabled-text: var(--asirf-ref-light-text-muted);
  --asirf-success-text: var(--asirf-ref-light-success-text);
  --asirf-success-bg: var(--asirf-ref-light-success-bg);
  --asirf-warning-text: var(--asirf-ref-light-warning-text);
  --asirf-warning-bg: var(--asirf-ref-light-warning-bg);
  --asirf-error-text: var(--asirf-ref-light-error-text);
  --asirf-error-bg: var(--asirf-ref-light-error-bg);
  --asirf-content-max: 75rem;
  --asirf-media-max: 85rem;
  --asirf-reading-max: 45rem;
  --asirf-form-max: 35rem;
  --asirf-radius-control: 0.5rem;
  --asirf-radius-container: 0.75rem;
  --asirf-radius-panel: 1rem;
  --asirf-font-latin: "Manrope", system-ui, sans-serif;
  --asirf-font-arabic: "IBM Plex Sans Arabic", sans-serif;
  --asirf-font-body: var(--asirf-font-latin);
  --asirf-body-leading: 1.6;
  --asirf-display-leading: 1.1;
  --asirf-display-tracking: -0.025em;
  --asirf-type-display: clamp(2.25rem, 1.25rem + 3.2vw, 4rem);
  --asirf-type-section: clamp(1.75rem, 1.25rem + 1.6vw, 2.5rem);
  --asirf-type-body: 1rem;
  --asirf-duration-press: 100ms;
  --asirf-duration-state: 160ms;
  --asirf-duration-disclosure: 200ms;
  --asirf-duration-dialog: 240ms;
  --asirf-duration-media: 180ms;
  --asirf-ease-enter: cubic-bezier(0.22, 1, 0.36, 1);
  font-family: var(--asirf-font-body);
  line-height: var(--asirf-body-leading);
  background: var(--asirf-canvas);
  color: var(--asirf-text-primary);
  --asirf-space-4: 0.25rem;
  --asirf-space-8: 0.5rem;
  --asirf-space-12: 0.75rem;
  --asirf-space-16: 1rem;
  --asirf-space-20: 1.25rem;
  --asirf-space-24: 1.5rem;
  --asirf-space-32: 2rem;
  --asirf-space-40: 2.5rem;
  --asirf-space-48: 3rem;
  --asirf-space-64: 4rem;
  --asirf-space-80: 5rem;
  --asirf-space-96: 6rem;
  --asirf-space-120: 7.5rem;
  --asirf-space-144: 9rem;
}

/* Resolve system preference to this attribute before first paint. */
.asirf-site[data-theme="dark"] {
  color-scheme: dark;
  --asirf-art-fill: var(--asirf-surface-raised);
  --asirf-art-ink: var(--asirf-action);
  --asirf-canvas: var(--asirf-ref-dark-canvas);
  --asirf-surface-subtle: var(--asirf-ref-dark-surface-subtle);
  --asirf-surface-raised: var(--asirf-ref-dark-surface-raised);
  --asirf-text-primary: var(--asirf-ref-aubergine-50);
  --asirf-text-secondary: var(--asirf-ref-dark-text-secondary);
  --asirf-text-muted: var(--asirf-ref-dark-text-muted);
  --asirf-border-subtle: var(--asirf-ref-dark-border-subtle);
  --asirf-border-control: var(--asirf-ref-dark-border-control);
  --asirf-action: var(--asirf-ref-aubergine-300);
  --asirf-action-hover: var(--asirf-ref-aubergine-200);
  --asirf-action-pressed: var(--asirf-ref-dark-action-pressed);
  --asirf-action-soft: var(--asirf-ref-dark-action-soft);
  --asirf-on-action: var(--asirf-ref-aubergine-950);
  --asirf-focus: var(--asirf-ref-aubergine-200);
  --asirf-selected-text: var(--asirf-ref-aubergine-200);
  --asirf-disabled-bg: var(--asirf-ref-dark-disabled-bg);
  --asirf-disabled-text: var(--asirf-ref-dark-text-muted);
  --asirf-success-text: var(--asirf-ref-dark-success-text);
  --asirf-success-bg: var(--asirf-ref-dark-success-bg);
  --asirf-warning-text: var(--asirf-ref-dark-warning-text);
  --asirf-warning-bg: var(--asirf-ref-dark-warning-bg);
  --asirf-error-text: var(--asirf-ref-dark-error-text);
  --asirf-error-bg: var(--asirf-ref-dark-error-bg);
}

.asirf-site:lang(ar) {
  --asirf-font-body: var(--asirf-font-arabic);
  --asirf-body-leading: 1.75;
  --asirf-display-leading: 1.3;
  --asirf-display-tracking: normal;
}

.asirf-site .asirf-button-primary {
  min-block-size: 3rem;
  padding-inline: var(--asirf-space-20);
  padding-block: var(--asirf-space-12);
  border: 1px solid transparent;
  border-radius: var(--asirf-radius-control);
  background: var(--asirf-action);
  color: var(--asirf-on-action);
  font: inherit;
  font-weight: 600;
  line-height: 1.5;
  cursor: pointer;
  transition: background-color var(--asirf-duration-state),
              transform var(--asirf-duration-press);
}

@media (hover: hover) {
  .asirf-site .asirf-button-primary:hover:not(:disabled) {
    background: var(--asirf-action-hover);
  }
}

.asirf-site .asirf-button-primary:active:not(:disabled) {
  background: var(--asirf-action-pressed);
  transform: translateY(1px);
}

.asirf-site .asirf-button-primary:focus-visible {
  outline: 2px solid var(--asirf-focus);
  outline-offset: 3px;
}

.asirf-site .asirf-button-primary:disabled {
  background: var(--asirf-disabled-bg);
  color: var(--asirf-disabled-text);
  cursor: default;
}

@media (prefers-reduced-motion: reduce) {
  .asirf-site .asirf-button-primary { transition: none; }
  .asirf-site .asirf-button-primary:active:not(:disabled) { transform: none; }
}
```

The snippet demonstrates one component, not a universal component implementation. Add the restrained edge treatment from Section 13 in the shared Button component. Reuse the project's accessible primitives. Theme, language, loading labels, and real action wiring still need application logic. A persistent system/light/dark selector resolves to the appropriate theme attribute; do not ship a dark palette that cannot be selected.

## 26. Acceptance criteria

### Composition

- [ ] The opening view explains the product and exposes the primary action without a staged reveal.
- [ ] At a common laptop size, the composition respects both copy and media proportions.
- [ ] Section boundaries are visible through spacing and grouping, not a box around everything.
- [ ] Total page length has been measured after real fonts and assets load.
- [ ] Any departure from the length envelope has a content reason.
- [ ] There are no empty decorative tiles, overlapping controls, or repeated generic feature grids.

### Typography and spacing

- [ ] Heading roles descend consistently and do not clip.
- [ ] English and Arabic have been reviewed with real strings and fallback fonts.
- [ ] Line length, wrapping, and group spacing follow the specified relationships.
- [ ] 200% zoom and narrow reflow preserve all content and actions.
- [ ] Long labels grow naturally; important copy is never truncated.

### Visual assets

- [ ] Every output example is correctly labelled and approved for display.
- [ ] Real screenshots remain accurate, legible, and unaltered in meaning.
- [ ] Illustration follows the defined stroke, palette, and object limits.
- [ ] Every graphic has a clear role; irrelevant decorative assets have been removed.
- [ ] There is no fabricated interface, performance result, customer, or platform status.

### Behavior

- [ ] Every control performs its named action and has complete states.
- [ ] Static elements have no misleading pointer cursor, press feedback, or hover lift.
- [ ] Media has visible controls and respects reduced motion.
- [ ] Only one video plays at a time, and offscreen playback stops.
- [ ] Tabs, gallery, menus, and dialogs work with keyboard and touch.
- [ ] No sample interaction can publish, charge, or connect an account unexpectedly.

### Color competition review

- [ ] Every brand-colored element resolves to the aubergine ramp; no secondary artwork palette remains.
- [ ] The primary action is visually stronger than supporting drawings.
- [ ] Status colors appear only for actual state, with a readable label.
- [ ] Grayscale review preserves action hierarchy and grouping.
- [ ] Real output remains the main source of visual variety.

### Consistency and evidence

- [ ] All public routes use the same identity and token layer.
- [ ] Both themes have measured contrast for actual text, controls, and focus states.
- [ ] Public copy matches current runtime and catalog availability.
- [ ] Pricing displays real catalog terms and an honest failure state.
- [ ] Performance targets have been tested under stated conditions.
- [ ] Rendered visual review is complete at desktop, mobile, Arabic RTL, and zoom sizes.

### Document-level verification

Version 5.1 was checked for consistent section numbering, fenced code blocks, defined CSS references, correspondence between theme tables and semantic CSS mappings, and removal of superseded palette values.

**72 opaque foreground/background pairings passed their assigned thresholds:**

- 18 normal text combinations: three text roles across three surfaces in two themes.
- 6 primary button combinations: label against default, hover, and pressed fills in both themes.
- 6 inline action text combinations across three surfaces in both themes.
- 12 focus and control-boundary combinations across three surfaces in both themes.
- 4 selected and disabled label combinations in both themes.
- 6 status foreground/background pairs.
- 18 status text combinations against the three standard surfaces in both themes.
- 2 artwork ink/fill combinations from the same brand and surface family, one per theme.

The complete aubergine ramp was converted to OKLCH and its lightness decreases monotonically from stop 50 to stop 950. This confirms ordering, not equal perceptual spacing. The stops intentionally allocate more separation around action and illustration roles. Every canonical hex is within sRGB by definition.

| Pair | Calculated contrast | Threshold |
|---|---:|---:|
| Light muted text on subtle surface | 5.22:1 | 4.5:1 |
| Light button, default | 8.08:1 | 4.5:1 |
| Light button, hover | 10.20:1 | 4.5:1 |
| Light button, pressed | 12.64:1 | 4.5:1 |
| Light selected text | 10.56:1 | 4.5:1 |
| Light control boundary on raised surface | 3.86:1 | 3:1 |
| Dark muted text on raised surface | 5.92:1 | 4.5:1 |
| Dark button, default | 9.00:1 | 4.5:1 |
| Dark button, hover | 11.10:1 | 4.5:1 |
| Dark button, pressed | 7.22:1 | 4.5:1 |
| Dark selected text | 8.26:1 | 4.5:1 |
| Dark control boundary on raised surface | 4.18:1 | 3:1 |
| Light artwork ink on artwork fill | 10.56:1 | 4.5:1 |
| Dark artwork ink on artwork fill | 7.44:1 | 4.5:1 |

Ratios use WCAG relative luminance calculated from linearized sRGB. Rounding is for presentation; pass/fail uses unrounded values. This matrix does not include opacity, composited overlays, media pixels, every possible adjacency, or browser-rendered glyphs. Selected and disabled backgrounds are dedicated control surfaces, not general reading surfaces.

Documentation review cannot verify rendered composition. The proposed interface, font files and rendering, assets, actual page length, keyboard behavior, color discrimination in context, and production performance remain **not verified in a browser**. No website implementation was changed as part of this revision. SHA-256 hashes of every existing edition file were compared before and after creation; all matched. The historical initial direction remains documented in the conversation rather than a fabricated source file.

## 27. Implementation brief

Build Asirf from this specification as one consistent system. Use a clean neutral canvas, one aubergine brand family shared by controls and quieter artwork, measured sans-serif typography, accurate output previews, restrained supporting illustration, and spacing that makes grouping immediately clear. Let real media carry visual interest. Keep controls explicit, static elements stable, text direct, and the page comfortable to scan.

Use the reference synthesis to understand why the decisions were made. Use the dimensions, roles, and behavior contracts to implement them. Do not reintroduce the references' original palettes, proprietary brand graphics, conflicting rules, fictional positioning, or unsupported product claims.

The deliverable is a specific Asirf website with reviewed proportions and working interactions, not a collection of reference-site effects.
