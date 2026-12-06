# Design Document: semrush.com

**Subject:** Visual design system of the Semrush marketing website
**Scope:** Homepage and core marketing surface (semrush.com)
**Method:** Colors and layout below are sampled directly from current screenshots of the live site, not from third-party brand-color databases.

**Note:** This document is a Semrush reference only — it stays as-is below (with two factual corrections: the nav banner color, and one unverified detail flagged). It is not applied directly to Weaving. The take/leave analysis and the actual homepage plan tailored to Weaving live in the project repo at `docs/superpowers/specs/2026-08-25-marketing-homepage-redesign-design.md`.

---

## 1. Overview

Semrush's site now carries an **"An Adobe Company"** sub-lockup beneath the wordmark, reflecting the 2025 acquisition. The homepage leans on a headline claim — "Be found everywhere search happens" — for an audience of SEO specialists and marketers, and builds its visual system around flat, confidently-colored panels and real product UI rather than photography or illustration.

---

## 2. Visual Presentation

### Page structure
- **Hero** — a soft, pale mint-toned surface holding a large bold black headline, a subhead, and a pill-shaped search input with a lavender "Get insights" button. Below it, a rounded-corner card previews an actual product screenshot (an "AI Visibility" dashboard).
- **Color-block panel pairs** — rather than a single continuous scroll, sections are built as large, rounded-corner rectangles ("bento" panels) filled with one flat, saturated color sitting directly beside a neutral off-white panel. Example: a solid-lavender panel ("Get found in search and AI answers") next to an off-white panel ("Ask AI. Get Semrush data."). *Unverified: a chat-bubble mockup ("Hi there!") was noted on the neutral panel in an earlier pass but isn't visible in the screenshot crop reviewed — flag as unconfirmed rather than fact until seen directly.*
- **Graphic texture accents** — two distinct decorative devices recur: (1) a diagonal white hatch/stripe pattern fading in from the top-right corner of solid-color panels, and (2) a subtle vertical bar/waveform-style line pattern (fading from lavender to transparent) used as a backdrop beneath product-screenshot cards.
- **Dark section further down** — at least one full-bleed pure-black section (holding a data-visualization or video module) appears lower on the page. Dark mode is used as a section-level accent, not as the page's dominant register — the hero and upper panels are light.
- **Navigation** — a white bar with black text links, a black wordmark logo, a black filled pill for the primary CTA ("Start for free"), and a white outlined pill for the secondary action ("Log In"). The announcement banner above the nav is **lavender**, not green — it matches the page's one accent color rather than introducing a second one (see correction below).

### Typography
Headlines are set in a heavy, geometric sans-serif with rounded terminals — bold enough to function as a graphic element on its own, consistent with Semrush's proprietary display face (reported elsewhere as "Factor A"). Body and UI copy uses a plain, highly legible grotesk. I haven't independently confirmed the exact font files from these screenshots, so treat the specific typeface name as a secondary source rather than a pixel-verified fact.

### Shape language
Rounded corners and pill shapes are used consistently — buttons, input fields, and panel corners all share the same soft-radius treatment, giving the page a unified, friendly geometry.

---

## 3. Color Palette

Sampled directly from the screenshots (average pixel values from clean, text-free areas):

| Role | Color | Hex (sampled) | Where it appears |
|---|---|---|---|
| Primary accent | Lavender / light purple | `#B890F8` | "Get insights" hero button; full-panel fill ("Get found in search and AI answers"); recurs as the single saturated brand color across the page |
| Primary CTA (dark) | Near-black | `#181810` | "Start for free" pill button, bold headline text |
| Section black | Pure black | `#000000` | Full-bleed dark section further down the page |
| Hero surface | Pale mint / seafoam | `#E0E8E8` | Hero background |
| Secondary surface | Pale lavender-white | `#E0E0F8` | Background around the color-block panel pair |
| Neutral card fill | Off-white / light gray | `#F0F0F0` | The non-purple panel, secondary button fills |
| Button fill (light) | Near-white | `#F8F8F8` | White pill buttons on the purple panel |

**Correction from the previous version of this document:** I'd sourced the palette from third-party brand-color sites and reported a signature **orange** (`#FF642D`) as the dominant accent, with a near-black (`#111317`) dark theme throughout. Neither shows up in these screenshots — the accent in current use is **lavender/purple**, and the page is predominantly light, with black reserved for a specific section and for CTA/text contrast. That earlier section was wrong and is replaced by the table above.

---

## 4. Avoiding the "AI Slop" Look

- **Real product UI, not decoration.** The hero's supporting visual is an actual dashboard screenshot (an "AI Visibility" panel with live-looking chart data and navigation), not a generic isometric illustration or abstract 3D render.
- **Flat, confident color blocking instead of a gradient mesh.** The lavender panel is a single flat fill, not a glow, blur, or multi-stop gradient — the look that most templated or AI-assisted landing pages default to as shorthand for "tech."
- **Purposeful, restrained texture.** The diagonal hatch and the vertical bar/waveform pattern are small, specific graphic devices placed in fixed spots (a panel corner, behind a screenshot) — not a generative noise texture or an all-over decorative pattern.
- **Specific, named product moments.** Copy points to concrete features ("AI Visibility," "Visibility Overview," a named example site in the screenshot) rather than vague claims, and the chat mockup ("Hi there!") demonstrates an actual interaction rather than an abstract "AI-powered" badge.
- **Consistent, disciplined shape system.** Every button and panel shares the same corner radius and pill logic — a level of consistency that's easy to state but that generic or rushed builds often skip.

---

## 5. Why It Reads as Modern and Unique, Not Derivative

- **A single, deliberate accent color.** Committing to one saturated lavender rather than a rainbow of gradient stops makes the page identifiable at a glance and easy to reuse consistently across buttons, panels, and highlights.
- **Bento-panel layout.** Pairing a bold color-block panel directly against a neutral one, side by side, is a more considered compositional choice than a uniform single-column stack of sections — it creates contrast and rhythm without needing photography.
- **Texture as signature, not noise.** The diagonal hatch and waveform-line motifs are distinct enough to be recognizable as "Semrush's" if seen out of context, while staying subtle enough not to compete with the product screenshots they frame.
- **Selective darkness.** Saving pure black for a specific, later section (rather than making it the whole site's theme) lets that section register as a deliberate tonal shift — a pacing device — instead of a blanket dark-mode default.
- **Product-forward proof.** Leading with a real, working dashboard screenshot rather than an abstract hero graphic ties the marketing site's visual identity directly to the tool people actually use.

---

## 6. Summary

The corrected picture: Semrush's current homepage is a light, panel-based layout built around one confident lavender accent, near-black CTAs and text, and two restrained graphic textures (diagonal hatch, waveform lines), with a single dark section used sparingly further down the page. The earlier orange/dark-theme description in this document was based on secondhand brand-color sources rather than the actual site and has been replaced with values sampled directly from the screenshots provided.
