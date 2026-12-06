# Asirf Visual Identity: Woven Light

Proposal written 25 October 2026.
Status: **waiting for the founder's approval. Nothing in this document has been built.**
Scope: the marketing site first, then the product app.
Once approved, this replaces the historical directions in `DESIGN.md` and `docs/ASIRF-VISUAL-SYSTEM.md`.

---

## 0. How to read this document

- Section 1 is the whole identity on one page.
- Sections 2 to 9 are the system in detail: what the references taught, color, art and material, type, layout, shape, components, motion.
- Section 10 shows how everything works together on a real visit.
- Sections 11 to 14 explain each decision and its source, what was left out on purpose, a critical review, and the points where this proposal goes against earlier notes.
- Section 15 is for the build phase only, after approval.

Colors are given in OKLCH (the space they were designed in) and in sRGB hex. All sizes are CSS pixels. Contrast ratios were computed, not estimated.

---

## 1. The identity on one page

**Woven Light** is a calm, bright identity built from two hues, one texture and one line.

**Two hues.** Every color in the system, including the white and the black, belongs to one of two hue families that sit almost opposite each other on the color wheel (166 degrees apart):

- a **yellow-green family** (hue 106 to 118): the page white, an olive for fine lines, and a vivid citron spark;
- a **violet family** (hue 312): the plum-black ink, a dusty heather, and a pale heather wash.

The white is not neutral. It is citron diluted to a whisper. The black is not neutral. It is heather pushed to the edge of night. Nothing on the page is gray. That is why the palette feels unified before the eye can say why, and why it cannot be mistaken for a default.

**One texture.** Atmosphere comes from painted landscapes that are recolored into the palette and woven, so they look printed on ribbed cloth. The weave is a surface that catches light, and that light follows the pointer.

**Exact instruments on soft ground.** On top of the woven paintings sit crisp, square, slightly translucent paper panels with hairline rules and monospaced data. Soft matter underneath, precise tools on top. That contrast is the core of the look.

**One line.** Everything that is drawn is drawn with the same 1 px ink line: table rules, rings, tick rulers, a hand-drawn pen line that connects ideas, and small monoline drawings that end in open rings.

### The seven rules

1. **Two hues only.** No gray, no third interface hue.
2. **Citron is a spark, never a surface.** At most half a percent of any screen. It always touches ink, aubergine or a painting, and never sits as thin lines or text on the white.
3. **Paper is square, controls are round, screens follow the device.** Radius 0 for surfaces, full pill for anything you press, 20 px for video frames.
4. **Headlines are Regular weight and modest in size.** Hierarchy comes from space and placement, not from shouting.
5. **One texture per surface.** Paintings are woven, paper is grained, heather fields are dotted. Never two on one surface.
6. **Motion answers or reveals.** Every animation responds to the user or shows structure. At most one ambient motion per screen. No entrance choreography on load.
7. **Nothing illustrates the product literally.** No studios, factories, cameras, film reels, robots, glowing orbs or scenes. Beauty comes from color, line, space, texture and motion.

---

## 2. What the references taught

### 2.1 Reference index

23 references: 20 images and 3 videos. Each was studied for its aesthetic properties only, separated from its subject and its message.

| # | Reference | What it contributes aesthetically |
|---|---|---|
| 1 | Relace, run table on a painting | Classical landscape printed through a ribbed weave; a translucent ivory panel floating on it; monospaced data; a crisp full black grid; one fully filled black status cell; a single marigold button |
| 2 | Relace, evaluation chart | The panel lets the painting ghost through; three line voices (thick powder blue, dashed olive, thin black); vertical hairline grid only; wide-tracked mono axis labels |
| 3 | Relace, "Everything you need" | Concentric rings (dashed, solid with pale fill, grainy dark disc); vertical step rail with one active segment; one word in the headline broken into scan lines |
| 4 | Bloom can | Dusty lilac set against hot pink: same family of feeling, opposite intensity; forest green ink; one red pop |
| 5 | Pencil landscape strip | Colored-pencil hatching on toned paper; lilac gray sky, olive hill, mauve water; very low contrast, very tactile |
| 6 | Bloom tub | Lavender with mustard and deep green; big flat rings and thin white spirals as graphic shapes |
| 7 | Granola, light | Warm light gray app; hairline pills; soft raised round buttons; a lime recording bar as the only bright thing |
| 8 | Granola, dark | A real charcoal mode where the same lime still holds; proves a spark color can survive both grounds |
| 9 | Granola, marketing card | Violet card with a dot grid and paper grain; neighbors in pink and yellow; large radius cards; product shown as real screens |
| 10 | Crescendo, Agent Assist | Deep plum section with mauve panels; a chartreuse number tag on pale blue gray; violet and yellow-green meeting again |
| 11 | BAIR logo | A figure drawn with one continuous line made of right angles and arcs, every line ending in a small node; narrow bold capitals |
| 12 | Seedream fashion frame | Teal and mint grading with black rock; a single pink bubble as the one warm point in a cool field; heavy narrow italic |
| 13 | Crescendo, Applied Insights | Diagonal oil brush strokes as ground; frosted panel with white bars; monospaced message text |
| 14 | Relace, code window | Thin ochre arcs of huge circles crossing a painting; small dots on the edge; a square dark code window with ochre and cream syntax |
| 15 | Relace, evaluation chart (second copy) | Same as 2. Sent twice, so read as emphasis on the panel-over-painting relation |
| 16 | Apple, stairwell | Sage tile, red rail, chartreuse shirt; strong side light with deep shadow |
| 17 | Perplexity Computer | Flat mid gray sky over a meadow of white flowers; a glass sphere bending light; thin white lettering; stillness |
| 18 | Voice agent, gradient | Blurred periwinkle and lilac field; frosted cards; waveform; monospaced timestamps |
| 19 | Adobe, train frame | Dark warm cinematic frame with flat line-drawn hands on a product; a lavender pill button |
| 20 | Apollo banner | Grainy gradient of pale yellow green, pink and bright yellow with a halftone; soft serif headline |
| V1 | Relace on a phone (WhatsApp video, 384 px wide, 27 s) | Single column that stays calm on a narrow screen; a horizontal tick ruler with mono end labels; diagrams that change as you scroll; feature tiles with mono labels; plus-sign accordions; a painting strip at the end |
| V2 | Relace desktop recording (3 s) | A pinned section: the step rail on the left advances while the diagram on the right morphs from rings to a scatter chart to an area curve; slow crossfades, nothing bounces |
| V3 | Microsoft AI "Our Values" recording (7 s) | A list where the active word darkens and a single hand-drawn pen line loops from it to its paragraph, redrawing itself for each item, ending in a drawn check mark |

### 2.2 Patterns across the set

1. **Every surface has matter.** Weave (1, 2, 14, 15), pencil (5), brush (13), paper grain and dot grid (9), film grain and halftone (12, 20), grainy disc (3). Almost nothing is a flat digital fill. This is the strongest shared property.
2. **Soft ground, exact instrument.** A soft, hand-made field with a crisp, precise panel floating on it: 1, 2, 13, 14, 15, 17, 18, V2. The panel is translucent, square or softly rounded, ruled with hairlines, labeled in mono.
3. **The violet and yellow-green axis.** Lilac, lavender, mauve or plum meets lime, chartreuse or olive in 4, 5, 6, 7, 8, 9, 10 and 16. Five independent sources (Bloom, the pencil strip, Granola, Crescendo, Apple) keep landing on the same pair of opposite hues.
4. **One small vivid point in a soft field.** Pink gum in teal (12), red apple on lilac (4), marigold button on ivory (1), lime bar on gray (7, 8), glass sphere on gray (17). A single spark carries the whole composition.
5. **Circles and fine lines.** Rings (3, 6, V2), huge arcs (14), node terminals (11), spirals (6), hotspots (12), a sphere (17), a pen line (V3), chart lines (2, 15).
6. **Calm type.** Grotesk headlines at moderate size and Regular weight (3, 10, 13, 17, V1, V2). Small mono with wide tracking for data (1, 2, 13, 14, 18). Texture inside one word (3).
7. **Motion that explains.** Nothing in the videos moves for decoration. Diagrams change because the topic changed (V2), a line draws because a relation appeared (V3), a ruler fills because you progressed (V1).
8. **Translucency, not gloss.** Panels are frosted or semi-opaque (1, 2, 13, 18). No glossy highlights, no glows, no heavy shadows.

### 2.3 How the references were weighed

Relace appears 7 times (5 images and 2 videos) and Granola 3 times. Counting images would let Relace dominate the result. Instead each property was weighed by how many **independent sources** show it. Properties only Relace shows (marigold accent, numbered tiles, "FIG." captions, square-bullet eyebrows) were not taken. Properties that several unrelated sources share (material surfaces, soft ground under a precise panel, violet against yellow-green, the single spark, fine circles) form the backbone.

The photographs (12, 16, 19) contributed only their light and grading: deep side shadow, grain, one warm point in a cool field. Their subjects (people, products, places) were not taken.

---

## 3. Color

### 3.1 The idea: two hues, six voices

Each hue speaks at three intensities. The whole interface is built from these six voices.

| | Whisper | Middle | Strong |
|---|---|---|---|
| **Yellow-green** (106 to 118) | Paper `#F5F5EB` | Olive `#677329` | Citron `#D1EA4B` |
| **Violet** (312) | Heather wash `#E8DFEE` | Heather `#B29AC1` | Ink `#1E1623` |

Light lives in the yellow-green family and shadow lives in the violet family. The page reads like a field in late sun: the lit side warm and green-gold, the shaded side cool and plum. The paintings follow exactly the same law (3.7), which is what ties art and interface into one language.

### 3.2 Core palette

| Token | Role | OKLCH | Hex |
|---|---|---|---|
| `paper` | Page ground, highlights, text on ink | `oklch(0.968 0.014 106)` | `#F5F5EB` |
| `paper-sunk` | Tiles, input wells, slabs, one step below paper | `oklch(0.935 0.018 106)` | `#EBEADD` |
| `olive` | Line work that would be citron, on paper (progress, chart series, active rail) | `oklch(0.53 0.10 118)` | `#677329` |
| `citron` | The spark: primary button label, live state, selected state, the light in each painting | `oklch(0.89 0.18 118)` | `#D1EA4B` |
| `ink` | Text, rules, primary button fill | `oklch(0.215 0.028 312)` | `#1E1623` |
| `ink-soft` | Secondary text, placeholders, inactive labels | `oklch(0.45 0.03 312)` | `#5B5162` |
| `ink-faint` | Disabled text, minor ticks (never for readable content) | `oklch(0.60 0.022 312)` | `#857D8A` |
| `heather` | Fields, thick chart series, chip fills on dark | `oklch(0.72 0.062 312)` | `#B29AC1` |
| `heather-wash` | Hover fields, info notices, dotted fields, area fills | `oklch(0.915 0.022 312)` | `#E8DFEE` |
| `aubergine` | The dark disc in ring diagrams, deep areas inside light pages | `oklch(0.36 0.05 312)` | `#463550` |

Supporting colors that live **only** inside paintings and a few semantic uses:

| Token | Use | OKLCH | Hex |
|---|---|---|---|
| `ochre` | Paintings (sunlit land and clouds), warning state, numbers in code | `oklch(0.74 0.11 78)` | `#D1A255` |
| `slate` | Paintings (distance, cool key) | `oklch(0.62 0.035 250)` | `#77889B` |
| `loam` | Paintings (foliage and shadowed ground) | `oklch(0.45 0.05 125)` | `#4F5A3B` |
| `madder` | Error text and error edges, never a fill | `oklch(0.52 0.14 25)` | `#AB413E` |

### 3.3 Why these relations work

- **A near complement with inverted intensity.** Heather (dusty, mid-light, chroma 0.062) and citron (vivid, light, chroma 0.18) sit 166 degrees apart. Two complements at full strength vibrate and fight. Here one side is dusty and wide, the other vivid and tiny, so the dusty side lets the spark glow instead of competing with it. This is the exact relation the references kept returning to: Bloom's lilac can and forest green, Granola's violet card holding a lime watch, Crescendo's plum with a chartreuse tag.
- **Tinted neutrals.** The white carries a trace of the citron hue and the black carries the heather hue. The eye senses that ground and ink are related to the accent and the field. Nothing reads as default gray or default black.
- **Light and shadow are hue, not just brightness.** Moving from light to dark crosses from the yellow-green family to the violet family. Every gradient that exists (inside paintings only) therefore passes through warm light into cool shadow, the way real dusk light does. That gives depth without any glow or shadow effects.
- **The middle voices are the working tools.** Olive does the citron's job wherever citron would be illegible on paper. Heather does the field work. The strong voices stay rare.
- **It is not the warm beige family.** The paper sits at hue 106 with chroma 0.014: a cool, faintly green-gold white. It is not the pinkish cream (hue 70 to 85) that most premium sites use, and it carries no brass, clay or espresso.

### 3.4 Area budget, per screen

| Voice | Share of the screen |
|---|---|
| Paper and paper-sunk | about 65 to 75 percent |
| Paintings (plates) | 15 to 25 percent on marketing pages, 0 to 5 percent in the app |
| Ink (type, rules, primary buttons) | 6 to 9 percent |
| Heather and heather wash (fields, chips, data) | 2 to 4 percent |
| Citron | at most 0.5 percent, usually 0.1 to 0.3 percent |

For scale: half a percent of a 1440 by 900 screen is about 6,500 pixels, roughly one button label plus one status cell. That is the whole citron allowance.

### 3.5 Placement rules

1. **Citron touches only ink, aubergine, night or a painting.** On paper or heather it may appear only with an ink edge (for example, a citron fill inside an ink ring), because it is too close in lightness to both (1.23 to 1 on paper, 1.83 to 1 on heather). Never citron text, icons or thin lines on paper.
2. **On paper, olive replaces citron for line work.** Progress ticks, the active rail segment, a dashed chart series. Olive on paper is 4.71 to 1.
3. **Heather is never text on paper** (2.32 to 1). It is a fill, a thick chart series, or a field that carries ink text (6.95 to 1).
4. **No pure black and no pure white anywhere,** including image highlights. The gradient map in 3.7 tops out at `paper` and bottoms out at `night`.
5. **Ochre, slate and loam stay inside paintings.** Ochre has two small exceptions: the warning state and numbers in code blocks.
6. **One spark per composition.** If a screen already has a primary button, the painting's citron light and a live status cell are enough. Nothing else turns citron.

### 3.6 Measured contrast

| Pair | Ratio | Allowed use |
|---|---|---|
| ink on paper | 16.10 | All text |
| ink on paper-sunk | 14.60 | All text |
| ink-soft on paper | 6.88 | Secondary text, placeholders |
| ink-soft on paper-sunk | 6.24 | Secondary text |
| olive on paper | 4.71 | Lines, small text if ever needed |
| ink-faint on paper | 3.64 | Disabled text and minor ticks only |
| madder on paper | 5.40 | Error text |
| ink on heather | 6.95 | Text on heather fields |
| ink on heather-wash | 13.62 | Text on washes |
| citron on ink | 13.07 | Primary button label, selected chip label |
| ink on ochre | 7.56 | Warning notice text |
| paper on aubergine | 10.13 | Mark and labels on the dark disc |
| citron on aubergine | 8.22 | Spark on deep fields |
| heather on paper | 2.32 | Never text, fill only |
| citron on paper | 1.23 | Never, unless edged in ink |

### 3.7 Painting palette and gradient map

Every painting is recolored by a gradient map: the painting's own light and dark values are kept, and each brightness level is assigned a color from the palette. Two keys keep the plates varied without leaving the system.

**Warm key** (default)

| Brightness | Color |
|---|---|
| 0 percent | night `#140E18` |
| 20 percent | aubergine `#463550` |
| 38 percent | loam `#4F5A3B` |
| 58 percent | heather `#B29AC1` |
| 76 percent | ochre `#D1A255` |
| 100 percent | paper `#F5F5EB` |

**Cool key** (for variety, at most one cool plate per page)

| Brightness | Color |
|---|---|
| 0 percent | night `#140E18` |
| 24 percent | aubergine `#463550` |
| 46 percent | slate `#77889B` |
| 68 percent | heather `#B29AC1` |
| 100 percent | paper `#F5F5EB` |

Apply the map at 85 percent strength so 15 percent of the original color variation survives inside the strokes. Then paint in the single citron light by hand (4.1).

Read in brightness order, the warm key moves from plum shadows through olive foliage into lilac midtones, golden light and pale highlights: exactly the relations of the pencil strip (5) and the warm Relace plates (2, 14), translated into the two-hue system.

### 3.8 Semantic states

No green success and no blue info. States use the existing voices.

| State | Treatment |
|---|---|
| Done, ready, succeeded | Ink fill, paper text, check icon (the full black cell of reference 1) |
| Live, generating, recording, selected | Citron fill, ink text (the lime bar of references 7 and 8) |
| Pending, queued | No fill, ink ring spinner, ink-soft text |
| Failed, error | Madder text with a 1 px madder edge, never a red fill |
| Warning | Ochre fill, ink text |
| Info, notice | Heather-wash field, ink text |

### 3.9 Night (product app only)

The marketing site is day only (see 7 and 14). The app gets a full night mode because people work in it for long sessions and video previews read better on a dark ground.

| Token | Role | OKLCH | Hex |
|---|---|---|---|
| `night` | App ground | `oklch(0.175 0.022 312)` | `#140E18` |
| `night-raised` | Panels, code blocks, menus | `oklch(0.225 0.026 312)` | `#201825` |
| `night-line` | Hairlines (decorative only) | `oklch(0.32 0.028 312)` | `#382F3D` |
| `paper-night` | Primary text | `oklch(0.95 0.012 106)` | `#EFEFE6` |
| `heather-night` | Secondary text | `oklch(0.80 0.035 312)` | `#C5B8CE` |
| `madder-night` | Error text | `oklch(0.70 0.13 25)` | `#E47C75` |
| `citron` | Unchanged | | `#D1EA4B` |

What changes at night:

- Citron may draw thin lines directly (14.11 to 1 on night), so olive is not needed.
- The primary button inverts: citron fill, night label.
- Ledger grids become paper-night at 20 percent.
- Plates switch to a dusk variant of the warm key whose brightest stop is heather-night, not paper, so paintings never glare.
- Grain rises from 3 to 4 percent, and the raking light on woven surfaces rises from 7 to 10 percent.

Night contrast: paper-night on night 16.48, heather-night on night 10.07, citron on night 14.11, citron on night-raised 12.76, madder-night on night 6.73.

### 3.10 Never

- Pure `#000000` or `#FFFFFF`.
- Any gray that does not belong to one of the two hues.
- Blue links. Links are ink with an underline.
- Gradients as interface fills. Gradients exist only inside paintings.
- Glows, neon, gradient text, colored shadows.
- Citron areas larger than a button.
- Pink, orange or red fills. Blue-violet "AI" gradients (reference 18 is the cautionary example).

---

## 4. Art and material

### 4.1 Plates: the woven paintings

**What they show.** Landscapes abstracted toward bands of color: sky, ridge, field, water. The horizon sits low or high, rarely in the middle. No people, animals, buildings, vehicles or objects. No symbolic things such as spheres, screens or tools. A plate is not a place to recognize. It is weather to feel.

**Where they come from.** Preferred source: public-domain 19th-century landscape oil studies and pastel or colored-pencil studies from museum open-access collections (for example the Metropolitan Museum Open Access, the Rijksmuseum, the National Gallery of Art in Washington, and the Art Institute of Chicago). Real brushwork carries irregularity that generated images tend to smooth away. Alternative source: generated images using the recipe in 15.4, given the same treatment. Generation needs the founder's approval first because it costs money.

**Crop.** Crop until the subject dissolves: keep 30 to 60 percent of the original. A good crop reads as color fields first and landscape second.

**Recolor.** Apply the gradient map from 3.7. Each page uses the warm key, plus at most one cool plate.

**Weave.** Every plate carries a woven relief, as if printed on ribbed cloth (references 1, 2, 14, 15):

- Upper half (sky): horizontal ribs at a 3 px pitch.
- Lower half (land): a 45 degree twill at a 4 px pitch.
- Across the horizon: a soft blend band 15 percent of the plate height.
- Relief depth: 18 percent luminance modulation by day, 22 percent at night.

The weave is built as a lighting surface (a normal map), not a pattern drawn on top. That is what lets light move across it (9.4 and 9.5).

**The citron light.** Every plate contains exactly one citron point: a glint on water, a lit cloud edge, a patch of sun on a ridge. It takes at most 0.3 percent of the plate, sits on a third of the frame, and is the only place the palette's spark appears inside art.

**Orbit arcs.** Some plates carry one or two arcs of very large circles whose centers lie outside the frame, drawn in 1 px paper at 55 percent (reference 14). They frame the instrument and give the soft painting a single precise geometry.

**Aspect ratios.** 16:9 for desktop plates, 4:5 for narrow screens, 21:9 for the closing strip, 1:4 for vertical slips (reference 5) used in empty states and narrow-screen asides.

### 4.2 Texture system

| Texture | Where it lives | Specification |
|---|---|---|
| Weave | Plates only | See 4.1 |
| Grain | The page itself (paper and night) | Monochrome noise, 160 px tile, 3 percent by day and 4 percent at night, soft-light blend, on one fixed layer that ignores the pointer |
| Dot grid | Heather-wash fields only | 1.2 px dots at a 20 px pitch, ink at 7 percent (reference 9) |
| Pencil hatch | Spot drawings and vertical slips | 1 px lines at 30 degrees, 3 px apart, irregular lengths (reference 5) |

**Rule:** one texture per surface. A dotted field has no grain on top; a plate has no dot grid; a tile is plain paper-sunk.

### 4.3 Paper glass: the instrument surface

The panel that floats on a plate (references 1, 2, 13):

- Fill: paper at 88 percent opacity, with an 8 px backdrop blur and saturation reduced to 0.85, so the painting ghosts through without competing.
- No outline. The edge is defined by the change in opacity.
- One inner highlight: a 1 px line of paper at 70 percent along the top edge only.
- The system's only shadow: `0 30px 60px -30px` in ink at 22 percent opacity.
- Square corners. Padding 28 px on desktop, 20 px on narrow screens.
- At night: night-raised at 86 percent, same blur.
- Fallback when transparency is reduced or blur is unsupported: solid paper.

### 4.4 The line language

Everything drawn shares one hand.

- **Weights.** 1 px is the line. 1.5 px for an emphasized ring or hovered element. 2 px only for progress heads and active rail segments. Thick chart series are the single exception (2.5 px, heather).
- **Hairline opacities.** Dividers: ink at 12 percent. Control outlines: ink at 24 percent. Ledger grids and rings: ink at 90 percent.
- **Rings.** Concentric circles are the system's diagram shape (references 3, 6, V2). Outer ring dashed (3 px dash, 5 px gap) at ink 40 percent; middle ring solid ink; inner disc aubergine.
- **Ring terminals.** Monoline drawings end in 5 px open rings, never filled dots (reference 11, adapted).
- **Tick rulers.** Rows of fine vertical ticks with mono labels at the ends (V1, V2). Used for progress, timelines and scrubbing. Specified in 8.11.
- **The pen line.** One hand-drawn line per section where used, slightly uneven width between 1.1 and 1.4 px (it looks pressure-drawn), round caps, one or two loops, always connecting two pieces of content (V3). Never decoration on its own.
- **Corners in drawings.** Arcs or clean right angles. Never zigzags or sharp spikes.

### 4.5 Spot drawings

For explanatory moments (what goes into a video, how a schedule works), use monoline ink drawings in the manner of reference 11: continuous lines, right angles and arcs, open ring terminals. Fills only in heather wash, plus at most one citron fill inside an ink ring. No mascots, no characters, no literal objects such as cameras, film strips, clapperboards or robots. A phone outline appears only when the content literally is a phone screen.

### 4.6 Icons

- Library: Phosphor, **Light** weight. Its stroke matches the 1 px line language at 20 px.
- Sizes: 16, 20, 24.
- Color: ink or ink-soft. Never citron icons on paper. At night, paper-night or heather-night, and citron only in the selected state.
- This replaces `lucide-react` in the build phase.

### 4.7 Never in imagery

- Photography of any kind, including stock.
- 3D renders, glass spheres, glossy objects.
- Blurred mesh gradients.
- Mascots or characters.
- Product metaphors or scenes of production.
- Screenshots stuffed into decorative boxes.

The product's own output, the ad videos, is shown as itself inside video frames (8.13). That is content, not decoration.

---

## 5. Typography

### 5.1 Families

| Role | Family | Source and license | Why |
|---|---|---|---|
| Display, headings, text, interface | **Switzer** (variable, 100 to 900, with italics) | Fontshare, free for commercial use (confirm the license file at download), self-hosted | A calm neo-grotesk with open shapes and an even color on the page. At Regular weight and moderate size it gives the quiet authority of references 3, 10, 13 and 17 without the coldness of Helvetica or the over-familiarity of Inter and Geist |
| Data, labels, status, code | **DM Mono** (300, 400, 500, with italics) | Google Fonts, Open Font License | Soft, slightly typewriter-like forms that sit well on paper and weave. Wide tracking reads like the labels in references 1, 2, 13 and 18 without the hacker look of most code fonts |
| Arabic, if Arabic pages are added | **IBM Plex Sans Arabic** (400, 500) | Open Font License | Built to pair with neutral grotesks; even stroke matches Switzer's color |

**Considered and declined:**

- **A serif.** References 7, 9, 20 and V3 use soft serifs for warmth. Here warmth comes from the paper tint, the weave and the plum ink instead. Two families keep the identity quieter, and the stitched word (5.4) gives headlines their character.
- **Geist.** The current site font. Clean, but it is the default of a whole generation of developer sites.
- **Inter.** Same problem, more so.
- **Funnel Display.** Rejected by the founder on 22 October.

### 5.2 Scale

The ratio between steps is about 1.25 on desktop and tighter on narrow screens. Sizes are deliberately modest: the references' headlines are calm (Relace's desktop section headlines measure about 28 to 32 px).

| Token | Desktop (size / line height) | Narrow (size / line height) | Tracking | Weight | Family |
|---|---|---|---|---|---|
| `display` | 40 / 44 | 30 / 34 | -0.022em | 400 | Switzer |
| `h2` | 30 / 34 | 24 / 29 | -0.018em | 400 | Switzer |
| `h3` | 20 / 26 | 18 / 24 | -0.01em | 450 | Switzer |
| `lead` | 18 / 28 | 17 / 26 | -0.005em | 400, ink-soft | Switzer |
| `body` | 16 / 26 | 16 / 26 | 0 | 400 | Switzer |
| `small` | 14 / 21 | 14 / 21 | 0 | 400 | Switzer |
| `ui` | 15 / 20 | 15 / 20 | -0.005em | 500 | Switzer |
| `mono-data` | 13 / 19 | 13 / 19 | +0.03em | 400 | DM Mono |
| `mono-label` | 12 / 16 | 12 / 16 | +0.07em | 400, mixed case | DM Mono |
| `mono-status` | 11 / 14 | 11 / 14 | +0.14em | 500, uppercase | DM Mono |

### 5.3 Rules

- **Headlines are always weight 400.** Never bold. Weight 450 for h3, 500 for interface labels only.
- **Hero headline:** at most 2 lines, at most about 12 words, measure capped at 20 characters per line.
- **Measures:** body text at most 62 characters per line, lead text at most 52.
- **Sentence case everywhere.** Uppercase only for `mono-status`.
- **Numbers:** tabular figures in data and tables, proportional figures in prose.
- **Wrapping:** balanced wrapping on headlines, "pretty" wrapping on paragraphs so no line ends on a single word.
- **Italic** Switzer only for the title of a work or a term being defined. Never for decoration.
- **Section labels:** at most one per three sections, set as `mono-label` in ink-soft. No colored squares, no numbers, no "01 /" counters.
- **No em dashes** in interface copy. Use a period, a comma, a colon or parentheses.

### 5.4 The stitched word

The identity's typographic signature, derived from reference 3 and V1, where one word in a headline is broken into scan lines.

- **One word per page,** inside one headline, chosen because it carries the meaning of that headline.
- Same family, same weight, same ink color. Never citron, never a different font.
- The word is crossed by horizontal gaps: 1 px open every 3 px, so the letters look woven like the plates.
- It is real text with a mask applied, so it stays selectable, translatable and readable by screen readers.
- Only at 24 px and above. Below that the gaps hurt legibility.
- Interaction closes the stitches (9.5). At rest the word is woven; when you reach it, it becomes solid.

### 5.5 Numbers and data

Prices, durations, counts and statistics are set in Switzer at the size of their context with tabular figures, unless they sit in a table or instrument, where they use `mono-data`. Large stand-alone numbers use the `h2` size at weight 400. Every number shown must be real or clearly labeled as an example.

---

## 6. Layout and space

### 6.1 Grid

| Width | Columns | Gutter | Page margin | Content max |
|---|---|---|---|---|
| 1024 and up | 12 | 24 | at least 40 | 1200 |
| 640 to 1023 | 8 | 20 | 32 | full |
| under 640 (including the founder's 482 px pane) | 4 | 16 | 20 | full |

### 6.2 Spacing scale

4, 8, 12, 16, 20, 24, 32, 40, 56, 72, 96, 128, 160. Everything snaps to a 4 px baseline.

### 6.3 Rhythm and density

- Between sections: 128 px on desktop, 96 on tablet, 72 on narrow screens.
- Inside a section: headline to body 16, body to buttons 32, text block to plate 56.
- Navigation height: 64 on desktop, 56 on narrow screens.
- Design dials: variance 6 (deliberate offsets, not chaos), motion 5 (fluid, restrained), density 3 (calm, gallery-like).

### 6.4 Composition rules

1. **One hang line.** All text in a section hangs from the same vertical line at column 1. Nothing is centered except the closing headline.
2. **Plates span the full container.** On narrow screens they bleed to the screen edges.
3. **Instruments sit at the resting point.** Inside a plate, the instrument spans the middle 8 of 12 columns and its top edge sits at 38 percent of the plate's height, slightly above center, where the eye settles.
4. **Asymmetry by weight.** In split sections, text takes the left two fifths and the visual weight the right three fifths.
5. **Empty space is a component.** Every section keeps one quiet area at least as large as its text block.
6. **Mono labels align** to the cap height of the text beside them, not to its box.

### 6.5 Page anatomy (marketing home)

Each section uses a different layout family, so no two sections look alike.

| # | Section | Layout family | Key components |
|---|---|---|---|
| 1 | Navigation | Bar | Logo, 3 or 4 links, sign-in, primary |
| 2 | Hero | Plate | Display headline, lead, primary and secondary buttons, hero plate with a live instrument |
| 3 | How it works | Rail (pinned) | Step rail, ring diagram that morphs per step, tick ruler |
| 4 | What it makes | Strip | 9:16 video frames on paper-sunk, horizontal scroll with snapping |
| 5 | Capabilities | Tiles | Bento of 5 tiles with varied surfaces |
| 6 | Principles | Connector | A list joined to its explanations by the pen line |
| 7 | Pricing | Ledger | Plans as columns in a hairline ledger, one primary per plan |
| 8 | Questions | List | Accordion |
| 9 | Close | Coda | Headline with the stitched word, one primary, closing plate strip, footer |

A testimonial section is added only when real customer quotes exist. Asirf is pre-launch, so there is none today.

### 6.6 Narrow screens (482 px and below)

The founder reviews in a pane about 482 px wide, so this is the primary check, not an afterthought.

- **Hero:** text stacks first, then the plate bleeds edge to edge at 4:5. The instrument overlaps the plate's bottom edge, half on the painting and half on paper, so its text always sits on a calm ground.
- **Rail:** the pin is released. Each step becomes a block with its diagram state drawn above its text. The tick ruler stays at the top of the group and fills as you scroll.
- **Strip:** frames at 70 percent of the screen width, one and a half visible, so it is obvious there is more.
- **Tiles:** two columns of squares; the large tile spans both columns.
- **Connector:** the pen line runs vertically, from each item down to its paragraph.
- **Ledger:** plans become stacked instruments; row labels repeat inside each.
- **Buttons** grow to 48 px tall for touch. The navigation keeps the logo, a small primary button and a menu button.

### 6.7 Sketches

Hero, desktop:

```
┌──────────────────────────────────────────────────────────────┐
│ ▢ Asirf     Product  Pricing  Docs          Sign in  (Start) │  64
├──────────────────────────────────────────────────────────────┤
│                                                              │  72
│ Display headline that stays                                  │
│ within two calm lines                                        │
│ Lead text, twenty words or fewer, in ink-soft.               │
│                                                              │  32
│ ( Primary )  ( Secondary )                                   │
│                                                              │  56
│ ┌──────────────────────────────────────────────────────────┐ │
│ │░░░░ woven painting, warm key ░░░░░░░░░░░░░░░ orbit arc ░░░│ │
│ │░░░░░░░░┌──────────────────────────────────┐░░░░░░░░░░░░░░│ │  instrument top
│ │░░░░░░░░│ Instrument title        mono meta│░░░░░░░░░░░░░░│ │  at 38 percent
│ │░░░░░░░░│ ledger rows, hairline grid       │░░░░░░░░░░░░░░│ │
│ │░░░░░░░░└──────────────────────────────────┘░░░░░░░░░░░░░░│ │
│ │░░░░░░░░░░░░░░░░░░░░░░░░░░ · citron light ░░░░░░░░░░░░░░░░│ │
│ └──────────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────────┘
```

Hero, narrow (482 px):

```
┌──────────────────────────┐
│ ▢ Asirf      (Start)  ◯  │ 56
│                          │
│ Display headline in      │
│ two lines                │
│ Lead text in ink-soft.   │
│ ( Primary )              │
│ ( Secondary )            │
├──────────────────────────┤ plate bleeds to the edges
│░░░░░░░░░░░░░░░░░░░░░░░░░░│
│░░░░░ woven, 4:5 ░░░░░░░░░│
│░░░░░░░░░░░░░░░░░░░░░░░░░░│
│░░┌────────────────────┐░░│ instrument overlaps
├──┤ title         meta ├──┤ the plate's lower edge
│  │ ledger rows        │  │
│  └────────────────────┘  │
└──────────────────────────┘
```

How it works, desktop (pinned):

```
┌──────────────────────────────────────────────────────────────┐
│ ||||||||||||||||┃·····························  tick ruler    │
│                                                              │
│ h2 section headline                  ┌ - - - - - - - - ┐     │
│                                    ┌ ┌───────────────┐ ┐     │
│ │ Step one (active, ink)           │ │   ●  disc     │ │     │
│ ◯ three lines of description       │ └───────────────┘ │     │
│ │                                  └ - - - - - - - - - ┘     │
│ │ Step two (ink-soft)                ring diagram morphs     │
│ │ Step three (ink-soft)              into a chart per step   │
└──────────────────────────────────────────────────────────────┘
```

---

## 7. Shape and surface

### 7.1 The radius law

| Kind | Radius | Examples |
|---|---|---|
| Paper (things that are printed or written on) | 0 | Plates, instruments, tiles, slabs, tables, inputs, code blocks, menus, dialogs |
| Controls (things you press) | full pill | Buttons, chips, segmented controls, toggles, icon buttons |
| Screens (things that show video) | 20 px | Video frames |

The rule comes straight from the references: Relace's printed panels are square (1, 2, 3, 14), Granola's pressable controls are round (7, 8). Rings in diagrams and pills in controls rhyme with each other, so the round shapes feel related, not mixed.

### 7.2 Borders

- Dividers: 1 px ink at 12 percent, top edge only, used sparingly.
- Control outlines: 1 px ink at 24 percent.
- Ledger grids and rings: 1 px ink at 90 percent.
- No double borders. Never a border on both top and bottom of every row.

### 7.3 Elevation

The system is flat. One shadow token exists, used only by paper glass, menus, popovers and dialogs: `0 30px 60px -30px` in ink at 22 percent. No other shadows, no glows.

### 7.4 Layer order

| Layer | z |
|---|---|
| Plate internals (painting, weave and light, orbit arcs, instrument) | 0 to 3, contained inside the plate |
| Sticky navigation | 40 |
| Menus and popovers | 50 |
| Dialog and scrim | 55 |
| Page grain | 60, fixed, ignores the pointer |

---

## 8. Components

### 8.1 Buttons

| | Primary | Secondary | Quiet | Icon |
|---|---|---|---|---|
| Shape | Pill | Pill | Text | Circle |
| Size | 44 tall (48 on narrow), 22 px side padding, min 120 wide | Same | Text height | 40 by 40 |
| Small size | 36 tall, 16 px padding, label 14 | Same | | 32 by 32 |
| Rest | Ink fill, citron label (`ui`), 1 px ink edge | Transparent, 1 px ink at 24 percent, ink label | Ink label, 1 px underline at ink 30 percent, 4 px offset | Transparent, 1 px ink at 24 percent, ink icon 20 |
| Hover | Citron floods in from the side the pointer entered, 320 ms settle; label turns ink; the ink edge stays so the pill never dissolves into paper | Heather-wash fill; outline at ink 40 percent | Underline turns full ink, drawn left to right in 200 ms | Heather-wash fill |
| Leave | Citron drains toward the side the pointer left, 240 ms | Fill fades, 200 ms | Underline returns, 200 ms | Fill fades |
| Press | Scale 0.98, 120 ms | Same | None | Scale 0.96 |
| Keyboard focus | 2 px ink ring, 3 px offset (citron ring at night) | Same | Same | Same |
| Disabled | Paper-sunk fill, ink-faint label, no hover | Ink at 12 percent outline, ink-faint label | Ink-faint, no underline | Ink-faint icon |
| Loading | Label replaced by a citron ring spinner on ink; width does not change | Ink ring spinner | | Ink ring spinner |

Rules:

- One primary button per screen.
- Labels of at most 3 words, always on one line.
- One label per intent across a page: if the signup action says "Start free", it says "Start free" everywhere.
- An optional trailing icon (Phosphor ArrowUpRight, Light, 16 px, 8 px gap) only for actions that leave the page.
- At night the primary button inverts: citron fill with a night label, and hover darkens to an ink fill with a citron label.
- Buttons never sit directly on a painting. On a plate they live inside the instrument.

### 8.2 Text inputs

- 44 px tall, 14 px side padding, square, 1 px ink at 24 percent, transparent on paper.
- Label above (`small` at weight 500, 8 px gap). Helper text below in ink-soft at 13 px. Error text below in madder at 13 px, with the border turning madder.
- Placeholders in ink-soft (6.88 to 1). A placeholder never replaces a label.
- Focus: the border turns full ink and thickens to 2 px. No glow.
- Text selection color: heather wash.

### 8.3 Chips, segmented controls and toggles

- **Chip:** 28 px tall pill, 12 px padding, heather-wash fill, ink `mono-label`. Selected: ink fill, citron label. Removable chips carry a 12 px close icon.
- **Segmented control:** a 36 px pill with a 1 px ink outline at 24 percent. The selected segment is an ink pill with a citron label that slides between options (280 ms, shared-layout motion).
- **Toggle:** 36 by 20 pill. Off: paper-sunk with an ink outline at 24 percent and an ink knob. On: ink fill with a citron knob. The knob moves with a light spring.

### 8.4 Navigation

- 64 px tall (56 on narrow screens). Paper at 90 percent with an 8 px blur once the page scrolls; a 1 px ink divider at 10 percent appears after 8 px of scroll.
- Logo at the left, 20 px tall. Three or four links in `ui` at 14 px, ink-soft turning ink on hover. The current page is ink with a 1 px underline at a 6 px offset.
- At the right: a quiet "Sign in" and a small primary button.
- Narrow screens: logo, small primary, and an icon button that opens a full-screen paper sheet with links at 24 px, each separated by 24 px of space instead of lines.

### 8.5 Plate

The painted, woven ground that carries atmosphere.

- Layers, bottom to top: the recolored painting; the weave and light surface; orbit arcs; the instrument.
- The hero plate renders weave and light with WebGL. Other plates use layered images and CSS (9.8).
- Image format AVIF with a WebP fallback, at most 180 KB for a 1600 px hero.
- At most two plates per page, plus the closing strip.

### 8.6 Instrument

The precise panel on a plate, made of paper glass (4.3).

- Header row: title in Switzer 16 at 450 on the left, `mono-label` metadata in ink-soft on the right.
- Body: one of a ledger, a chart, a short form, or a code block. Never more than one.
- Padding 28 (20 on narrow screens).
- One instrument per plate.

### 8.7 Ledger

The hairline table from reference 1, the identity's way of showing facts.

- Full grid in 1 px ink at 90 percent: crisp, deliberate, slightly technical.
- Header row in Switzer 14 at 500, no fill.
- Cells 10 px by 14 px padding, rows 44 px tall, values in `mono-data`.
- The status column sits at the right, 148 px wide, and holds a status cell.
- Hovering a row tints it heather wash at 60 percent.
- A new row arrives from 12 px above with a 420 ms settle; the others shift down with it.

### 8.8 Status cell

Fills its whole table cell, like the black "SUCCEEDED" cell in reference 1.

| State | Look | Label |
|---|---|---|
| Ready | Ink fill, check icon 14, paper text | READY |
| Generating | Citron fill, ink text | GENERATING |
| Queued | No fill, ink ring spinner, ink-soft text | QUEUED |
| Failed | No fill, madder text, 1 px madder inner edge | FAILED |
| Warning | Ochre fill, ink text | CHECK |

Labels use `mono-status`. Changing state crossfades in 280 ms; the fill wipes in from the left.

### 8.9 Step rail

The vertical progress rail from reference 3 and V2.

- Track: 1 px ink at 16 percent.
- Active segment: 2 px olive by day, citron at night.
- Position marker: a 9 px open ring (1 px ink with a paper center) that rides the track to the current step with a settle ease.
- Step titles in Switzer 18 at 450: ink-soft when inactive, ink when active.
- The active step's description (body at 15, ink-soft, at most 3 lines) opens beneath it in 320 ms.
- Clicking a step scrolls to it.

### 8.10 Ring diagram

- Three rings with diameters in the ratio 1 : 0.66 : 0.4. At most 440 px on desktop and 280 on narrow screens.
- Outer ring: dashed (3 px dash, 5 px gap), 1 px ink at 40 percent.
- Middle ring: solid 1 px ink, filled with heather wash.
- Inner disc: aubergine with 8 percent grain, holding the Asirf mark in paper.
- Labels in Switzer 13 at 450, set at the top and bottom of each ring.
- Hovering a ring thickens it to 1.5 px and turns its label ink; the other rings fade to 50 percent.

### 8.11 Tick ruler

A horizontal ruler of fine ticks (V1, V2), used for scroll progress, video timelines and scrubbing. Never a filled bar on a gray track.

- 24 px tall.
- Minor ticks: 1 by 8 px, ink at 28 percent, every 6 px.
- Major ticks: every fifth tick, 14 px tall, ink at 45 percent.
- `mono-label` values at both ends in ink-faint.
- Progress: ticks behind the head turn ink at 80 percent. The head is a 2 by 20 px olive tick by day, citron at night.
- Hover (when interactive): the tick under the pointer grows to 14 px and shows its value above it.

### 8.12 Tiles

Feature tiles, arranged as a bento of 5 with rhythm (never three equal cards in a row).

- One 2 by 2 tile: heather wash with the dot grid and a spot drawing.
- One 2 by 1 tile: a small plate crop with weave.
- Three 1 by 1 tiles: plain paper-sunk.
- Square corners, 20 px padding, a 24 px icon at the top left, the title in Switzer 16 at 450 at the bottom left, detail in ink-soft at 14 (at most 2 lines).
- No numbering.
- Hover: the icon's lines redraw themselves (500 ms), nothing else moves.

### 8.13 Video frame

Asirf's output shown as itself.

- 9:16, 20 px radius, 1 px edge in ink at 12 percent, night ground until the poster loads.
- Play button: a 44 px ink circle with a citron play icon.
- Desktop: hovering plays the clip muted inline. Narrow: a tap opens the viewer with sound.
- Caption below: the app name in `ui` at 14 and the duration in `mono-label`, ink-soft.
- In a strip: 220 px wide frames with 24 px gaps, horizontal scroll with snapping.

### 8.14 Charts

- Primary series: heather at 2.5 px. Comparison series: ink at 1 px. Third series: olive at 1.5 px, dashed 4 on 4 (the three voices of reference 2, translated).
- Grid: vertical lines only, ink at 10 percent.
- Axis labels in `mono-label`, ink-soft.
- Area fills in heather wash with a 1 px ink edge (the area curve in V2).
- A highlighted point is a 7 px ink ring with a citron center.
- Lines draw themselves once on first view (9.5).

### 8.15 Code block

- Night-raised ground, square, 24 px padding, DM Mono 13 at a 1.6 line height.
- Text paper-night. Keywords heather-night. Strings citron. Numbers ochre. Comments ink-faint.
- No fake window dots. A copy icon button sits at the top right.

### 8.16 Accordion

- Rows separated by a 1 px top divider in ink at 12 percent.
- Question in Switzer 17 at 450. A 16 px plus icon on the right turns 45 degrees into a cross when open.
- Answer in body text, ink-soft, at most 62 characters per line, opening in 280 ms.

### 8.17 Notices, menus and dialogs

- **Toast:** paper glass, 360 px wide, a status cell at the left, `small` text. It rises 12 px into place in 320 ms and leaves after 5 s (paused while hovered).
- **Menu and popover:** opaque paper, square, the one shadow token, items 36 px tall, hover in heather wash.
- **Dialog:** paper, square, at most 520 px wide, 32 px padding. Scrim of night at 40 percent. It enters from 98 percent scale with a fade in 240 ms.

### 8.18 Loading, empty and error states

- **Skeleton:** paper-sunk blocks shaped like the final layout. One slow raking light passes over them every 1.8 s: the same light that moves across plates, so even waiting feels like the identity.
- **Spinner:** the ring spinner only. A 12 to 20 px ink circle with a 90 degree gap, turning once per 1.1 s. The only linear motion in the system.
- **Empty state:** a 96 px wide vertical slip plate on the left, an `h3` line, one body line, one primary button.
- **Error page:** the closing plate strip, an `h2` line, and a quiet link back.

---

## 9. Motion

### 9.1 Principles

1. **Motion answers or reveals.** It responds to the user (pointer, press, scroll position) or shows structure (a relation, a sequence, a change of state). If its purpose cannot be said in one sentence, it is removed.
2. **Slow outside, quick inside.** Atmosphere moves over tens of seconds; controls answer within 120 to 320 ms.
3. **Nothing bounces.** Settling eases and soft springs. The only linear motion is the spinner.
4. **No entrance choreography.** The page is complete the moment it loads. Nothing rises in on its own when the page opens.
5. **Light is the protagonist.** The signature movement is light traveling across woven surfaces, not objects flying around.

### 9.2 Tokens

| Token | Value | Use |
|---|---|---|
| `ease-settle` | `cubic-bezier(0.22, 1, 0.36, 1)` | Interface responses, reveals |
| `ease-glide` | `cubic-bezier(0.65, 0, 0.35, 1)` | Morphs between diagram states |
| `ease-drift` | `cubic-bezier(0.37, 0, 0.63, 1)` | Ambient movement (sine-like) |
| `t-tap` | 120 ms | Press feedback |
| `t-quick` | 200 ms | Hover fades, underlines |
| `t-base` | 280 ms | State changes, accordions |
| `t-fill` | 320 ms | Button flood, panel opening |
| `t-slow` | 420 ms | Rows arriving, rail marker |
| `t-morph` | 560 ms | Diagram morphs |
| `t-draw` | 640 ms | Pen line drawing |
| `t-chart` | 900 ms | Chart lines drawing |
| `spring-follow` | stiffness 120, damping 22, mass 1 | Light and parallax following the pointer |
| `spring-press` | stiffness 400, damping 30 | Press release |
| `spring-layout` | stiffness 260, damping 30 | Sliding segments, toggles |

### 9.3 Still layer

Plates, spot drawings, icons and diagrams are complete compositions at rest. Every one must look finished as a still image with all motion switched off, and is reviewed as a still first. Motion is a layer added on top, never a way to rescue a weak image.

### 9.4 Ambient motion (runs on its own)

| Motion | Where | Specification | Why it exists |
|---|---|---|---|
| Raking light | Hero plate only | A soft band of light (35 percent of the plate wide) crosses the weave from left to right over 16 s, rests for 6 s, repeats. It brightens the weave's relief by 7 percent (10 at night), drift ease. Starts 1.2 s after the page settles | It makes the woven surface read as a real material and gives the hero life without moving any content |
| Orbit drift | Plates with orbit arcs | Two arcs rotate in opposite directions, one turn every 240 s and every 300 s | Keeps the precise geometry alive at a speed felt more than seen |
| Ledger cycle | The hero instrument | Every 5.5 s the top row advances one state (queued, generating, ready); a new row arrives every third cycle; the spinner turns while a row is queued | Shows the product's real behavior through its own interface, not through a metaphor |

Ambient rules:

- At most one ambient motion visible on a screen at a time.
- Everything pauses when off-screen and when the tab is hidden.
- Everything stops under reduced motion.
- No marquees anywhere.

### 9.5 Interactive motion (responds to the user)

| Interaction | Trigger | Specification | Why it exists |
|---|---|---|---|
| Pointer light | Pointer over any plate | The light's position follows the pointer through `spring-follow`; the weave's relief catches it like a lamp moved over fabric. On touch screens the light follows scroll progress through the plate instead | The signature interaction: the surface answers you directly |
| Depth parallax | Pointer over any plate | The painting shifts up to 8 px away from the pointer, orbit arcs up to 4 px, the instrument up to 2 px toward it | Separates soft ground from exact instrument |
| Thread reveal | A plate scrolls into view | The plate is revealed as 8 horizontal bands laid one after another from top to bottom, each sliding open from left to right. Tied to scroll position (from the plate entering the screen to 60 percent of the way in), reversible, never on page load | Plates arrive as woven cloth is laid, which reveals their material |
| Rail and morph | Scrolling through How it works | The section pins; scroll position advances the step. When the step changes, the diagram morphs in 560 ms (glide): rings resolve into a chart, the chart into a curve. The tick ruler above fills in step with scroll. A step changes only after a small scroll threshold, so it never flickers | The diagram changes because the topic changed (V2) |
| Pen line | An item in the Principles list becomes active (hover, focus or scroll) | The previous line undraws in 240 ms; a new hand-drawn line draws in 640 ms from the item to its paragraph, with one or two loops. The last item ends with a drawn check mark | It makes the relation between a word and its meaning visible (V3) |
| Stitch closing | The stitched word reaches the middle 40 percent of the screen, or is hovered | The gaps close over 700 ms, settle ease, starting from the center of the word. When it leaves, they reopen halfway | The headline's key word becomes solid when you arrive at it |
| Button flood | Pointer enters or leaves a primary button | Citron grows as a circle from the entry point (320 ms) and drains toward the exit point (240 ms) | Feedback that follows the hand exactly |
| Press | Pointer or key down on any control | Scale 0.98 in 120 ms, release on `spring-press` | Physical acknowledgment |
| Ring focus | Hover or focus on a ring in a diagram | Ring thickens to 1.5 px, its label turns ink, other rings fade to 50 percent (200 ms) | Points attention without moving anything |
| Tick scrub | Pointer over an interactive tick ruler | The tick under the pointer grows and shows its value; dragging scrubs the video preview | Precise control in the app's timeline |
| Chart draw | A chart first enters the screen | Lines draw from left to right in 900 ms, once | Reveals the data's shape in reading order |
| Video preview | Hover on a video frame (desktop) | The clip plays muted from its first frame; leaving fades it back to the poster in 200 ms | Shows the actual product output |
| Navigation divider | Page scrolled past 8 px | The divider and blur fade in over 200 ms | Separates the bar from content only when needed |
| Accordion | Click or Enter | Height opens in 280 ms; the plus turns 45 degrees | State change |

### 9.6 Never

- Load-time entrance animations or staggered "fade up" of hero text.
- Scroll hijacking beyond the one pinned section.
- Custom cursors.
- Magnetic buttons.
- Infinite loops on cards, icons or text.
- Marquees.
- Parallax on text.
- Animating layout properties (width, height, top, left). Only transform, opacity, clip and mask.

### 9.7 Reduced motion and performance

**Under reduced motion:**

- All ambient motion stops.
- The pointer light rests at a fixed position (upper left third).
- Thread reveals, chart draws and pen lines appear complete and instantly.
- Diagram morphs become 120 ms crossfades.
- Stitched words show solid.

**Performance:**

- WebGL is used only for the hero plate. The device pixel ratio is capped at 1.5. It pauses off-screen and falls back to a static image plus a CSS light layer.
- Every other plate is built from layered images and CSS variables driven by pointer springs.
- The grain is one fixed layer, never on scrolling containers.
- The hero image is preloaded. Targets: largest paint under 2.5 s, input response under 200 ms, layout shift under 0.1.

### 9.8 Libraries

| Need | Choice | Note |
|---|---|---|
| Interface motion, springs, shared layout, scroll progress | Motion (`motion/react`) | Already installed in `web` (version 14) |
| Scroll-linked reveals | CSS scroll-driven animations, with a Motion `useScroll` fallback | No scroll event listeners |
| Hero weave and light | OGL (a very small WebGL library) with a custom shader | Lazy-loaded, under 30 KB minified, hero only |
| Pinned rail | CSS sticky plus Motion `useScroll` | No GSAP needed, so no mixing of animation engines |
| Icons | Phosphor (`@phosphor-icons/react`), Light weight | Replaces lucide-react |

---

## 10. How it comes together

### 10.1 A first visit, desktop

1. **Arrival.** A pale, faintly green-gold page. Plum-black type in two calm lines at the top left, a short line of gray-plum text, and one ink pill whose label glows citron. Below, a woven painting fills the width: lilac sky, golden field, olive shadows, and somewhere in it one small point of citron light. A paper panel floats on it, showing a few real rows of jobs. Nothing moves for a moment.
2. **The page breathes.** After a second, light slowly crosses the weave. The cloth texture becomes visible as the light passes. In the panel, a row changes from queued to generating; the status cell turns citron for a while, then ink.
3. **The visitor moves the pointer.** The light follows the hand across the painting like a lamp over fabric. The painting slides a few pixels away; the panel leans slightly toward the hand. Hovering the primary button floods it with citron from the side the pointer came in.
4. **Scrolling.** The How it works section pins. The tick ruler fills, the ring marker moves down the rail, and the ring diagram resolves into a chart as the second step arrives. Further down, ad videos stand in a row of frames and play silently when hovered. The capabilities bento holds one dotted heather tile, one woven crop, and three plain paper tiles.
5. **Principles.** Hovering a principle draws a pen line from the word to its sentence, looping once. The next principle undraws it and draws its own.
6. **The close.** One headline with a single stitched word. As it reaches the center of the screen, its stitches close and the word becomes solid. One primary button. The page ends on a wide strip of woven painting.

The same rules hold everywhere: two hues, citron only as a spark, square paper and round controls, one line weight, one ambient motion at a time.

### 10.2 The same visit at 482 px

Everything stacks on one hang line with 20 px margins. The hero plate bleeds to both edges at 4:5, and its panel overlaps the plate's lower edge so its rows sit half on painting and half on paper. Light follows scroll instead of the pointer. The pinned rail becomes stacked steps, each with its diagram drawn above. Video frames show one and a half at a time. Buttons grow to 48 px. Nothing is shrunk to fit: the layout is designed for this width.

### 10.3 Inside the app

- The app follows the system theme, day or night, both fully designed.
- Plates appear only in empty states, onboarding and the sign-in screen. The work surface stays quiet.
- Instruments become the real panels of the product.
- Ledgers list real jobs, and status cells show their real states: queued, generating in citron, ready in ink, failed in madder.
- The tick ruler becomes the video timeline and scrubber.
- At night the identity turns into a deep plum workspace where citron draws thin lines and the primary button turns citron.

The marketing site and the product become one continuous experience because the site's instruments are the product's own components.

---

## 11. Decisions and their sources

| Decision | Drawn from | Reasoning |
|---|---|---|
| Two-hue system, violet against yellow-green | 4, 5, 6, 7, 8, 9, 10, 16 | The most repeated color relation across independent sources |
| Neutrals tinted into the two hues | 1, 2, 3 (ivory ground), 20 (pale yellow green), 8 and 10 (plum and charcoal grounds) | The references' grounds are never true gray; tinting them makes the whole palette one family |
| Citron as a tiny spark | 7, 8, 10, 16, 2 (olive line), 20 | Lime and chartreuse appear repeatedly, always small and always as the brightest point |
| The spark law (one vivid point in a soft field) | 12 (pink gum), 4 (red apple), 1 (marigold button), 17 (sphere) | Recurring compositional device across unrelated sources |
| Heather as the field color | 4, 6, 9, 5, 18, 19, 10 (mauve panels) | Dusty lilac and mauve recur as the soft field |
| Plum-black ink and a plum night | 10, 8, plus the founder's 22 October note on deep muted purple | Gives depth to text and a dark mode with its own character |
| Woven, recolored paintings | 1, 2, 14, 15, 5, 13, 17 | Painted atmosphere with a physical surface; fits the 22 October wish for painterly, non-realistic art felt more than understood |
| One citron light inside every plate | 4 and the spark law | Ties the art to the interface through the same accent |
| Paper glass instruments on plates | 1, 2, 13, 18, 15 | The soft ground and exact instrument relation |
| Full hairline ledger and filled status cells | 1 | The single most precise component in the set |
| Rings as the diagram shape | 3, 6, 12, 17, V2 | Circles recur in five sources |
| Monoline drawing with ring terminals | 11, 19, 6 | One continuous drawn line with nodes |
| Hand-drawn pen line connecting ideas | V3 | Motion that shows a relation |
| Tick ruler for progress and timelines | V1, V2 | Precise, fine, and directly useful as a video timeline |
| Pinned rail with a morphing diagram | 3, V2 | Motion that changes because the topic changes |
| The stitched word | 3, V1 | Texture inside type; ties headlines to the weave |
| Square paper, round controls | 1, 2, 3, 14 (square); 7, 8, 19 (pills) | Both shape families appear; a rule gives each a meaning |
| Dot grid only on heather fields | 9 | A second texture, limited to one surface type |
| Fine grain on the page | 20, 12, 3 | Paper feel without visible pattern |
| Regular-weight grotesk at modest sizes | 3, 10, 13, 17, V1, V2 | Calm authority; the founder's 22 October rejection of huge type |
| Wide-tracked mono for data | 1, 2, 13, 14, 18 | Precise labels |
| Generous calm space | 3, V1, V3, 7 | Every reference that felt high quality left room to think |
| Raking light as the signature motion | 1, 2 and 14 (woven surfaces), 16 (side light) | Light across material, not objects in motion |

---

## 12. Left out on purpose

| What | From | Why it was left out |
|---|---|---|
| Photography | 12, 16, 19 | Only their light and grading were taken. Photos would turn the identity into a lifestyle brand and conflict with the painterly direction |
| Hot pink fields | 4 | Too loud next to citron; the relation it teaches (dusty against vivid) is kept with heather |
| Marigold accent | 1 | Relace's own signature; citron does the same job inside our two-hue system |
| Heavy narrow italic display | 12 | Shouting type; against the calm scale |
| Blurred periwinkle gradient | 18 | Too close to the generic AI look |
| Glass sphere | 17 | A symbolic object, and glossy; only its stillness and flat gray calm were taken |
| Serif headlines | 7, 9, 20, V3 | Warmth comes from texture and color instead; two families stay calmer |
| Soft raised buttons | 7, 8 | Granola's signature; we keep the pill shape but flat |
| Yellow and pink cards | 9 | A third and fourth hue would break the two-hue system |
| Numbered tiles, "FIG." captions, square-bullet section labels | 1, 14, V1 | Decorative labeling that reads as template |
| Fake window dots on code blocks | 14 | Decoration without meaning |
| Line-drawn hands over a product | 19 | Illustrates the product literally; only the monoline style was taken |

---

## 13. Critical review

The questions from the brief, answered honestly.

**Does it have its own personality?**
Mostly yes. The tinted two-hue palette, the citron spark law, the stitched word, the pen line and the raking light together are not found in any single reference. The weakest point is the closest neighbor: the woven painting with a floating panel is Relace's strongest idea. Three things separate us:

- Our paintings are recolored into heather and ochre with plum shadows, where Relace keeps natural museum color.
- Our accent is citron, not marigold.
- The weave reacts to light and pointer, where Relace's texture is static.

To stay safe, the build must never use an untreated landscape and never copy Relace's labels or tile numbering.

**Are the color relations beautiful and new, or only different?**
The relation itself is old and proven: a dusty field with a small vivid complement. What is new is that the neutrals belong to the two hues, so the whole page, down to the white and the black, is one family. The risk is citron looking acidic on very saturated phone screens. The guard is the area budget, and the rule that citron always touches ink or heather.

**Is there harmony between all the elements?**
The same 1 px line runs through rules, rings, ticks, icons and drawings. The same two hues run through art and interface. The same light moves through plates and skeleton loaders. Rings in diagrams rhyme with pills in controls.

**Are the components crafted, or ordinary shapes recolored?**
Each core component carries a specific idea:

- the ledger's full grid with filled status cells;
- the button flood that follows the pointer;
- the rail's riding ring marker;
- the tick ruler that becomes a video scrubber.

The risk is in the details of the build. Every component must be checked against its section 8 specification.

**Are spaces and proportions natural?**
Headlines are 40 px on desktop and 30 on narrow screens. Body text is 16 px. Sections are 128 px apart. The instrument sits at 38 percent of its plate. Nothing is designed oversized, and the 482 px pane is treated as a primary layout.

**Does motion add real value?**
Each motion is tied to a reason in 9.4 and 9.5. Only three run on their own, only one at a time, and none play on page load.

**Does the beauty depend on its elements or on a story?**
On its elements. The paintings are fields of color, not scenes about making ads. No part of the identity explains the product through a metaphor.

**Does it hold from the overall view to the smallest detail?**
The focus ring, the spinner, the selected chip and the error text all use the same voices and the same line as the hero. That holds only if the build follows the tokens strictly.

**Known open risk.** The identity depends on high-quality plates. Weak source paintings or a poor gradient map would make the whole page look cheap. Plates must be approved one by one before the pages are built around them.

---

## 14. Points that go against earlier notes

These need the founder's explicit confirmation.

1. **Green.** Citron is a yellow-green, and plates contain olive and loam foliage. The 22 October note said "all greens out", and on 6 October an electric green was rejected as too technical. Today's references contain lime, chartreuse or olive in five independent sources (Granola, Crescendo, Relace, Apple, Apollo), so this proposal keeps it, but only as a spark (at most 0.5 percent of a screen) and as painted matter, never as a field or a technical neon.
2. **A tinted white ground.** Paper is a cool, faintly green-gold near-white. On 1 October, cream and warm off-white grounds were rejected. Paper is cooler and greener than cream, but it is not pure white, and that should be seen and confirmed.
3. **Day only on the marketing site.** Earlier notes asked for dark and light as equals. Today's brief allows one mode. The site is designed for day, where the paintings and paper are strongest. The app has a full night mode.
4. **Paintings of landscapes.** The 22 October note asked for non-realistic, painterly art. Recolored, woven oil and pencil studies are painterly, not photographic, but they are recognizably landscapes when uncropped. The crop rule (4.1) is what keeps them abstract.
5. **Purple.** Heather and plum are muted violets. They are allowed by the 22 October note, which reversed the earlier ban on purple. They are deliberately dusty and never the default indigo.

---

## 15. Build phase (only after approval)

### 15.1 Reference tokens

```css
:root {
  /* Yellow-green family */
  --paper: oklch(0.968 0.014 106);        /* #F5F5EB */
  --paper-sunk: oklch(0.935 0.018 106);   /* #EBEADD */
  --olive: oklch(0.53 0.10 118);          /* #677329 */
  --citron: oklch(0.89 0.18 118);         /* #D1EA4B */

  /* Violet family */
  --ink: oklch(0.215 0.028 312);          /* #1E1623 */
  --ink-soft: oklch(0.45 0.03 312);       /* #5B5162 */
  --ink-faint: oklch(0.60 0.022 312);     /* #857D8A */
  --heather: oklch(0.72 0.062 312);       /* #B29AC1 */
  --heather-wash: oklch(0.915 0.022 312); /* #E8DFEE */
  --aubergine: oklch(0.36 0.05 312);      /* #463550 */

  /* Paintings and semantics */
  --ochre: oklch(0.74 0.11 78);           /* #D1A255 */
  --slate: oklch(0.62 0.035 250);         /* #77889B */
  --loam: oklch(0.45 0.05 125);           /* #4F5A3B */
  --madder: oklch(0.52 0.14 25);          /* #AB413E */

  /* Lines */
  --line-divider: oklch(0.215 0.028 312 / 0.12);
  --line-control: oklch(0.215 0.028 312 / 0.24);
  --line-rule: oklch(0.215 0.028 312 / 0.90);

  /* Shadow (paper glass, menus, dialogs only) */
  --shadow-lift: 0 30px 60px -30px oklch(0.215 0.028 312 / 0.22);

  /* Motion */
  --ease-settle: cubic-bezier(0.22, 1, 0.36, 1);
  --ease-glide: cubic-bezier(0.65, 0, 0.35, 1);
  --ease-drift: cubic-bezier(0.37, 0, 0.63, 1);
}

[data-theme="night"] {
  --night: oklch(0.175 0.022 312);        /* #140E18 */
  --night-raised: oklch(0.225 0.026 312); /* #201825 */
  --night-line: oklch(0.32 0.028 312);    /* #382F3D */
  --paper-night: oklch(0.95 0.012 106);   /* #EFEFE6 */
  --heather-night: oklch(0.80 0.035 312); /* #C5B8CE */
  --madder-night: oklch(0.70 0.13 25);    /* #E47C75 */
}
```

### 15.2 Dependencies

| Change | Package |
|---|---|
| Add | `@phosphor-icons/react`, `ogl` |
| Add (self-hosted fonts) | Switzer (Fontshare), DM Mono and IBM Plex Sans Arabic (Google Fonts, through `next/font`) |
| Remove later | `lucide-react`, Geist, Newsreader, JetBrains Mono, once nothing uses them |
| Keep | `motion` (already installed) |

### 15.3 Assets needed

| Asset | Count | Notes |
|---|---|---|
| Hero plate | 1 | 16:9 and 4:5 crops, warm key, one citron light |
| Section plate (tile crop) | 1 | 2:1, warm key |
| Closing strip | 1 | 21:9 and 3:2, cool key |
| Vertical slip | 1 | 1:4, pencil study, for empty states |
| Weave normal maps | 2 | Ribs at 3 px pitch, twill at 4 px pitch, tileable |
| Grain tile | 1 | 160 px, monochrome |
| Ring diagram states | 3 | Rings, chart, curve, as morphable vector shapes |
| Pen line paths | 1 per principle | Hand-drawn, then cleaned into vector paths |
| Spot drawings | 2 to 3 | Monoline, ring terminals |

### 15.4 Plate generation recipe (alternative source, needs approval because it costs money)

> Loose oil sketch of a [wide field under a tall sky | low ridge above still water | layered hills at dusk], late afternoon light from one side, broad visible brush strokes, unfinished edges, canvas texture showing through, no people, no animals, no buildings, no objects, muted, quiet, painterly, not photographic.

Then crop to 30 to 60 percent, apply the gradient map (3.7) at 85 percent, add the single citron light by hand, and apply the weave.

### 15.5 Order of work

1. Tokens, fonts and the type scale.
2. The plate pipeline (crop, gradient map, weave, light), with each plate approved by the founder one at a time.
3. Core components: buttons, inputs, chips, ledger, status cell, instrument, tick ruler, rail, ring diagram.
4. Home page sections in the order of 6.5.
5. The motion layer, each item checked against its reason.
6. A full narrow-screen pass at 482 px.
7. The app's night mode.

Each step is shown to the founder before the next begins.
