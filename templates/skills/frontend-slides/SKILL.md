---
name: frontend-slides
description: Create stunning, animation-rich HTML presentations from scratch or by converting PowerPoint files. Use when the user wants to build a presentation, convert a PPT/PPTX to web, or create slides for a talk/pitch. Helps non-designers discover their aesthetic through visual exploration rather than abstract choices.
---

# Frontend Slides

Create zero-dependency, animation-rich HTML presentations that run entirely in the browser.

## Core Principles

1. **Zero Dependencies** -- Single HTML files with inline CSS/JS. No npm, no build tools.
2. **Show, Don't Tell** -- Generate visual previews, not abstract choices. People discover what they want by seeing it.
3. **Distinctive Design** -- No generic "AI slop." Every presentation must feel custom-crafted.
4. **Viewport Fitting (NON-NEGOTIABLE)** -- Every slide MUST fit exactly within 100vh. No scrolling within slides, ever. Content overflows? Split into multiple slides.
5. **Mobile-First Design (NON-NEGOTIABLE)** -- Presentations are frequently viewed on phones. Every layout, font size, grid, and decorative element MUST work on a 375px-wide screen. If it breaks on mobile, it's broken. Period.

## Design Aesthetics

You tend to converge toward generic, "on distribution" outputs. In frontend design, this creates what users call the "AI slop" aesthetic. Avoid this: make creative, distinctive frontends that surprise and delight.

Focus on:
- Typography: Choose fonts that are beautiful, unique, and interesting. Avoid generic fonts like Arial and Inter; opt instead for distinctive choices that elevate the frontend's aesthetics.
- Color & Theme: Commit to a cohesive aesthetic. Use CSS variables for consistency. Dominant colors with sharp accents outperform timid, evenly-distributed palettes. Draw from IDE themes and cultural aesthetics for inspiration.
- Motion: Use animations for effects and micro-interactions. Prioritize CSS-only solutions for HTML. Use Motion library for React when available. Focus on high-impact moments: one well-orchestrated page load with staggered reveals (animation-delay) creates more delight than scattered micro-interactions.
- Backgrounds: Create atmosphere and depth rather than defaulting to solid colors. Layer CSS gradients, use geometric patterns, or add contextual effects that match the overall aesthetic.

Avoid generic AI-generated aesthetics:
- Overused font families (Inter, Roboto, Arial, system fonts)
- Cliched color schemes (particularly purple gradients on white backgrounds)
- Predictable layouts and component patterns
- Cookie-cutter design that lacks context-specific character

Interpret creatively and make unexpected choices that feel genuinely designed for the context. Vary between light and dark themes, different fonts, different aesthetics. You still tend to converge on common choices (Space Grotesk, for example) across generations. Avoid this: it is critical that you think outside the box!

## Viewport Fitting Rules

These invariants apply to EVERY slide in EVERY presentation:

- Every `.slide` must have `height: 100vh; height: 100dvh; overflow: hidden;`
- ALL font sizes and spacing must use `clamp(min, preferred, max)` — never fixed px/rem
- Content containers need `max-height` constraints
- Images: `max-height: min(50vh, 400px)`
- Breakpoints required for heights: 700px, 600px, 500px
- Include `prefers-reduced-motion` support
- Never negate CSS functions directly (`-clamp()`, `-min()`, `-max()` are silently ignored) — use `calc(-1 * clamp(...))` instead

**When generating, read `viewport-base.css` and include its full contents in every presentation.**

### Content Density Limits Per Slide

| Slide Type | Maximum Content |
|------------|-----------------|
| Title slide | 1 heading + 1 subtitle + optional tagline |
| Content slide | 1 heading + 4-6 bullet points OR 1 heading + 2 paragraphs |
| Feature grid | 1 heading + 6 cards maximum (2x3 or 3x2) |
| Code slide | 1 heading + 8-10 lines of code |
| Quote slide | 1 quote (max 3 lines) + attribution |
| Image slide | 1 heading + 1 image (max 60vh height) |

**Content exceeds limits? Split into multiple slides. Never cram, never scroll.**

## Mobile-First Rules

These rules exist because presentations routinely break on mobile. Every rule here addresses a real, recurring failure.

### Layout Rules

- **No fixed-width containers.** Never use `width: 600px`, `min-width: 500px`, or any pixel-based width that exceeds 100vw. Use `max-width` with viewport-relative or percentage values.
- **All multi-column layouts must collapse to single-column at 600px width.** This means every `display: grid` with 2+ columns and every `display: flex` row layout needs a `@media (max-width: 600px)` rule that stacks vertically. No exceptions.
- **Feature grids:** Max 2 columns on tablet (600-900px), single column on mobile (<600px). The `auto-fit` minmax pattern alone is not enough; explicitly set `grid-template-columns: 1fr` at the mobile breakpoint.
- **Side-by-side content** (text + image, two-column comparisons, stat rows): Must stack vertically on mobile. Order matters: headline first, then visual, then supporting text.

### Typography Rules

- **Never use `vw`-only font sizes.** Always wrap in `clamp()` with a `rem` minimum. Example: `clamp(1rem, 5vw, 3rem)`, never `5vw` alone. On a 375px screen, `5vw` = 18.75px which might be fine for a title but `2vw` = 7.5px which is unreadable for body text.
- **Minimum readable body text: 14px equivalent.** The `--body-size` clamp minimum must never go below `0.875rem`.
- **Line lengths:** On mobile, text spanning the full viewport width is fine. Do not constrain `max-width` on text blocks below 600px viewport, it wastes precious screen real estate.

### Decorative Element Rules

- **Absolute-positioned decorative elements** (floating shapes, background orbs, accent lines) are the #1 cause of mobile breakage. Every decorative element with `position: absolute` MUST have `overflow: hidden` on its containing parent AND must not exceed the viewport bounds.
- **Hide non-essential decorative elements below 600px width.** Use `.decorative { display: none; }` inside the mobile media query. Visual flair is worthless if it causes horizontal scroll.
- **Background effects** (gradients, patterns, animated canvases) are safe because they don't affect layout. Prefer these over positioned decorative elements.

### Touch & Interaction Rules

- **Minimum touch target: 44x44px.** Navigation dots, buttons, and interactive elements must meet this minimum on mobile.
- **No hover-dependent interactions on mobile.** If something only appears on hover (tooltips, expanded cards), it must have a tap equivalent or be visible by default on touch devices.
- **Horizontal swipe must not conflict with browser back/forward gestures.** Use vertical scroll/snap for slide navigation (already the default), not horizontal swipe.

### Mobile Animation Kill Switch (CRITICAL)

**The `.reveal` pattern (opacity: 0 until IntersectionObserver adds `.visible`) is the #1 cause of blank slides on mobile.** Mobile Safari's IntersectionObserver frequently fails to fire with scroll-snap, leaving all content at `opacity: 0` -- completely invisible.

**Mandatory in every presentation:**

```css
/* Mobile: disable reveal animations entirely, show all content immediately */
@media (max-width: 768px) {
    .reveal, .reveal-left, .reveal-scale, .reveal-blur {
        opacity: 1 !important;
        transform: none !important;
        transition: none !important;
    }
}
```

Additionally, add a JS timeout fallback for any device where the observer fails:

```javascript
// Fallback: force all content visible after 1.5s if observer hasn't fired
setTimeout(() => { document.body.classList.add('loaded'); }, 1500);
```

With corresponding CSS:
```css
.loaded .reveal, .loaded .reveal-left { opacity: 1; transform: none; }
```

**This is non-negotiable.** A presentation with beautiful animations that shows blank slides on mobile is broken. Content visibility always wins over animation.

### Mobile Content Overflow (CRITICAL)

**`justify-content: center` + `overflow: hidden` on a flex container causes content to vanish on mobile.** When content exceeds the viewport height, flex centering clips content symmetrically from top and bottom, making it disappear entirely.

**Mandatory pattern for `.slide-content`:**

```css
.slide-content {
    justify-content: safe center; /* 'safe' prevents top-clipping */
    overflow-y: auto;             /* allow scroll within slide on mobile */
    overflow-x: hidden;
    -webkit-overflow-scrolling: touch;
    scrollbar-width: none;        /* hide scrollbar */
}
.slide-content::-webkit-scrollbar { display: none; }

@media (max-width: 768px) {
    .slide-content {
        justify-content: flex-start; /* start from top on mobile */
        padding-top: clamp(1.5rem, 4vh, 3rem);
    }
}
```

**Never use `overflow: hidden` on `.slide-content`.** Use it on `.slide` (the outer container) to prevent page-level bleed, but the inner content area must be scrollable when content exceeds the viewport -- which it will on mobile for any data-heavy slide.

### CSS-Only Interactive Components (CRITICAL)

**JavaScript event listeners (`addEventListener('click', ...)`) frequently fail on mobile Safari inside scroll-snap containers.** Touch events get swallowed by the scroll/snap behavior before reaching the element.

**For tabs, toggles, and similar interactive components, use native HTML inputs + CSS selectors instead of JavaScript:**

```html
<!-- CSS-only tabs using radio inputs -->
<div class="tabs-container">
    <input type="radio" name="tabs" id="tab1" checked>
    <input type="radio" name="tabs" id="tab2">
    <div class="tab-bar">
        <label for="tab1">Tab One</label>
        <label for="tab2">Tab Two</label>
    </div>
    <div class="tab-panel" id="panel1">...</div>
    <div class="tab-panel" id="panel2">...</div>
</div>
```

```css
.tabs-container input[type="radio"] { position: absolute; opacity: 0; pointer-events: none; }
#tab1:checked ~ .tab-bar label[for="tab1"] { /* active style */ }
#tab1:checked ~ #panel1 { display: block; }
#tab2:checked ~ .tab-bar label[for="tab2"] { /* active style */ }
#tab2:checked ~ #panel2 { display: block; }
.tab-panel { display: none; }
```

**Why this works when JS doesn't:** The `<label for="id">` tap behavior is native to HTML -- the browser handles it at the engine level, not through JavaScript events. It cannot be intercepted by scroll-snap, overflow containers, or touch gesture handlers. It works on every mobile browser without exception.

**Apply this pattern to:** tabs, toggles, accordion panels, content switchers, and any component where the user taps to show/hide content. Reserve JavaScript for components that genuinely require it (animated counters, progress bars, keyboard navigation).

### Charts, Graphs & Data Visualizations

- **SVG charts must use `viewBox` and `width="100%"`.** Never use fixed pixel widths on SVGs. A `viewBox="0 0 600 400"` with `width="100%"` scales perfectly; `width="600"` overflows on mobile.
- **Horizontal bar charts > vertical bar charts on mobile.** Vertical bar charts with 5+ bars get crushed on narrow screens. Prefer horizontal bars, or switch orientation at the mobile breakpoint.
- **Pie/donut charts:** Set `max-width: min(80vw, 400px)` and center them. Labels that sit beside the chart on desktop must move below the chart on mobile.
- **Data tables:** Tables wider than 3 columns will overflow on mobile. Options: (1) convert to stacked card layout below 600px, (2) use horizontal scroll on the table container only (`overflow-x: auto` on wrapper, not on the slide), (3) split into multiple slides. Never let a table force horizontal page scroll.
- **Chart legends:** Move from side position to below the chart on mobile. Use `flex-wrap: wrap` on legend containers.
- **Animated counters/numbers:** These are safe on mobile, but ensure the container doesn't have a fixed width. Use `display: inline-block` or `width: fit-content`.

### Interactive Components

- **Tabs/toggles:** Use CSS-only radio input + label pattern (see "CSS-Only Interactive Components" section below). Do NOT use JavaScript `addEventListener('click', ...)` for tabs -- it fails on mobile Safari inside scroll-snap containers. Must be tappable (44px min height). Tab labels must wrap or scroll horizontally within their container (not the page). Use `overflow-x: auto` on the tab bar with `-webkit-overflow-scrolling: touch`.
- **Accordions/expandable sections:** Use CSS-only `<details>/<summary>` or checkbox + label pattern. The expanded content must not break the slide's `overflow: hidden`. If using expandable content, place it in a scrollable inner container (`max-height` + `overflow-y: auto` on the content panel only).
- **Interactive timelines:** Horizontal timelines break on mobile. Convert to vertical layout below 600px, or use a scrollable horizontal container.
- **Hover-activated elements** (tooltips, info popups, card flips): Must have tap equivalents. Use `@media (hover: none)` to detect touch devices and show content by default or on tap.
- **Canvas-based animations** (particle systems, animated backgrounds): Set canvas `width` and `height` from JS using `window.innerWidth` / `window.innerHeight`, not fixed values. Add a resize listener. Canvas elements with fixed dimensions are a guaranteed mobile break.

### Overflow Prevention

- **Every `.slide` already has `overflow: hidden`.** But custom preset styles frequently add child elements that break out. After generating, mentally trace every element with `position: absolute`, `transform: translateX`, negative margins, or widths > 100% to confirm none escape the slide boundary.
- **Add to every presentation's base styles:**
  ```css
  html { overflow-x: hidden; }
  body { overflow-x: hidden; max-width: 100vw; }
  ```

### Mobile Content Density Overrides

On screens below 600px width, reduce the density limits:

| Slide Type | Mobile Maximum |
|------------|---------------|
| Content slide | 1 heading + 3-4 bullet points (not 6) |
| Feature grid | 3 cards stacked vertically (not 6 in a grid) |
| Code slide | 6-8 lines max, reduce font size |
| Stats row | Stack vertically, 1 stat per row |

---

## Phase 0: Detect Mode

Determine what the user wants:

- **Mode A: New Presentation** — Create from scratch. Go to Phase 1.
- **Mode B: PPT Conversion** — Convert a .pptx file. Go to Phase 4.
- **Mode C: Enhancement** — Improve an existing HTML presentation. Read it, understand it, enhance. **Follow Mode C modification rules below.**

### Mode C: Modification Rules

When enhancing existing presentations, viewport fitting is the biggest risk:

1. **Before adding content:** Count existing elements, check against density limits
2. **Adding images:** Must have `max-height: min(50vh, 400px)`. If slide already has max content, split into two slides
3. **Adding text:** Max 4-6 bullets per slide. Exceeds limits? Split into continuation slides
4. **After ANY modification, verify:** `.slide` has `overflow: hidden`, new elements use `clamp()`, images have viewport-relative max-height, content fits at 1280x720
5. **Proactively reorganize:** If modifications will cause overflow, automatically split content and inform the user. Don't wait to be asked

**When adding images to existing slides:** Move image to new slide or reduce other content first. Never add images without checking if existing content already fills the viewport.

---

## Phase 1: Content Discovery (New Presentations)

**Ask ALL questions in a single AskUserQuestion call** so the user fills everything out at once:

**Question 1 — Purpose** (header: "Purpose"):
What is this presentation for? Options: Pitch deck / Teaching-Tutorial / Conference talk / Internal presentation

**Question 2 — Length** (header: "Length"):
Approximately how many slides? Options: Short 5-10 / Medium 10-20 / Long 20+

**Question 3 — Content** (header: "Content"):
Do you have content ready? Options: All content ready / Rough notes / Topic only

**Question 4 — Inline Editing** (header: "Editing"):
Do you need to edit text directly in the browser after generation? Options:
- "Yes (Recommended)" — Can edit text in-browser, auto-save to localStorage, export file
- "No" — Presentation only, keeps file smaller

**Question 5 — Brand** (header: "Brand"):
Is this for a specific brand or company with a website? Options:
- "Yes — I'll provide the URL" — Scrapes the site to build a style guide so the presentation matches their actual brand identity
- "No — use a general style" — Pick from preset aesthetics in Phase 2

**Remember the user's editing choice — it determines whether edit-related code is included in Phase 3.**
**Remember the brand choice — it determines whether Phase 1B runs.**

If user has content, ask them to share it. If they chose "Yes" for brand, ask for the website URL.

### Step 1.2: Image Evaluation (if images provided)

If user selected "No images" → skip to Phase 2.

If user provides an image folder:
1. **Scan** — List all image files (.png, .jpg, .svg, .webp, etc.)
2. **View each image** — Use the Read tool (Claude is multimodal)
3. **Evaluate** — For each: what it shows, USABLE or NOT USABLE (with reason), what concept it represents, dominant colors
4. **Co-design the outline** — Curated images inform slide structure alongside text. This is NOT "plan slides then add images" — design around both from the start (e.g., 3 screenshots → 3 feature slides, 1 logo → title/closing slide)
5. **Confirm via AskUserQuestion** (header: "Outline"): "Does this slide outline and image selection look right?" Options: Looks good / Adjust images / Adjust outline

**Logo in previews:** If a usable logo was identified, embed it (base64) into each style preview in Phase 2 — the user sees their brand styled three different ways.

---

## Phase 1B: Brand Intelligence (Optional)

**Skip this phase if the user chose "No — use a general style" in Phase 1.**

When the user provides a brand URL, scrape the website to extract a design style guide before any visual decisions are made. This ensures the presentation matches the actual brand identity — not a generic preset.

**Read [references/brand-intelligence.md](references/brand-intelligence.md) for detailed scraping instructions.** The short version:

1. **Scrape the site** — Use Tavily crawl/extract for content, Playwright for CSS extraction (colors, fonts, design tokens). Hit the homepage + 3-4 key pages (About, Shop, brand story).
2. **Extract** — Colors (hex values), typography (font families, weights, letter-spacing), visual patterns (border-radius, shadows, layout), brand voice (taglines, tone, key phrases).
3. **Output** — Save a `brand-style-guide.md` file in the same directory as the presentation. The file must include a **Design Tokens for Presentation** section with ready-to-use CSS values.

This guide becomes the source of truth for Phase 2 (style previews use brand colors/fonts instead of presets) and Phase 3 (the HTML matches the actual brand).

**Use a subagent for this step** — it runs independently from the content work and can be parallelized with Phase 1C if the content is already prepared.

---

## Phase 1C: Wireframe Review (PAUSE POINT)

**This is the cheapest place to catch problems.** Before any HTML generation, output the full presentation as ASCII wireframes — one per slide, directly in the terminal.

Each wireframe shows:
- **Layout structure** — Where headline, numbers, body text, and visual elements go
- **Exact copy** — Every word that will appear on the slide, written out in full
- **Data points** — Any numbers, metrics, or statistics with their plain-English translations
- **Visual element descriptions** — Charts, icons, diagrams described in brackets (e.g., `[horizontal bar chart comparing 4 values]`)
- **Slide type note** — Which background treatment this slide uses (white, accent, dark, etc.)

```
┌─────────────────────────────────────────────────────┐
│  [SECTION LABEL in small caps]                      │
│                                                     │
│  Headline Text Goes Here                            │
│  ─────────────────────                              │
│                                                     │
│  Body copy with exact wording...                    │
│                                                     │
│  ┌─────────────┐  ┌─────────────┐                  │
│  │  [metric]   │  │  [metric]   │                  │
│  │  [explain]  │  │  [explain]  │                  │
│  └─────────────┘  └─────────────┘                  │
│                                                     │
└─────────────────────────────────────────────────────┘
```

After presenting all wireframes, **ask the user for approval before proceeding.** Pose specific review questions:
- Is the copy/framing right?
- Any data points missing or wrong?
- Is the slide order and pacing working?
- Anything to add, cut, or restructure?

**Do not generate HTML until the user approves the wireframes.** This is where framing issues, missing context, tone problems, and structural changes get caught — before they cost time to fix in code.

---

## Phase 1D: Data Validation (Optional)

After wireframes are approved, scan them for data-driven claims — benchmarks, statistics, industry comparisons, performance metrics. If the presentation contains 3+ verifiable data claims, offer validation:

"This presentation makes several data claims (e.g., [example from wireframe]). Want me to run a quick validation to source and verify them before we build?"

**If the user accepts**, read [references/data-validation.md](references/data-validation.md) and run the two-step process:
1. **Identify all claims** and search for external sources (2-3 queries per claim)
2. **Evaluate each claim** — verdict (CONFIRMED/PARTIALLY-CONFIRMED/UNCONFIRMED/CONTRADICTED), confidence level, recommended action

Save the verification to `[presentation-name]-verification.md` in the same directory.

**Apply corrections to the wireframes** before proceeding to HTML. If any claims were CONTRADICTED or PARTIALLY-CONFIRMED, update the language and re-confirm with the user.

**If the user declines**, proceed directly to Phase 2. Not every presentation needs sourcing — this is most valuable for client-facing reports, investor decks, and anything where credibility is at stake.

**Use a subagent for this step** — it involves extensive web research and runs independently from the design work.

---

## Phase 2: Style Discovery

**This is the "show, don't tell" phase.** Most people can't articulate design preferences in words.

### When Brand Guide Exists (Phase 1B completed)

If a brand style guide was generated, **skip the mood selection and preset matching.** Instead:
- Generate 3 preview variations that all use the brand's actual colors, fonts, and aesthetic
- Vary the mood/layout between previews (e.g., light vs. dark vs. accent-dominant) while staying true to the brand identity
- The brand guide's Design Tokens section provides the exact CSS values to use
- Presets from STYLE_PRESETS.md become fallback inspiration for layout patterns, not color/font choices

### When No Brand Guide Exists (default path)

### Step 2.0: Style Path

Ask how they want to choose (header: "Style"):
- "Show me options" (recommended) — Generate 3 previews based on mood
- "I know what I want" — Pick from preset list directly

**If direct selection:** Show preset picker and skip to Phase 3. Available presets are defined in [STYLE_PRESETS.md](STYLE_PRESETS.md).

### Step 2.1: Mood Selection (Guided Discovery)

Ask (header: "Vibe", multiSelect: true, max 2):
What feeling should the audience have? Options:
- Impressed/Confident — Professional, trustworthy
- Excited/Energized — Innovative, bold
- Calm/Focused — Clear, thoughtful
- Inspired/Moved — Emotional, memorable

### Step 2.2: Generate 3 Style Previews

Based on mood (or brand guide), generate 3 distinct single-slide HTML previews showing typography, colors, animation, and overall aesthetic. Read [STYLE_PRESETS.md](STYLE_PRESETS.md) for available presets and their specifications.

| Mood | Suggested Presets |
|------|-------------------|
| Impressed/Confident | Bold Signal, Electric Studio, Dark Botanical |
| Excited/Energized | Creative Voltage, Neon Cyber, Split Pastel |
| Calm/Focused | Notebook Tabs, Paper & Ink, Swiss Modern |
| Inspired/Moved | Dark Botanical, Vintage Editorial, Pastel Geometry |

Save previews to `.claude-design/slide-previews/` (style-a.html, style-b.html, style-c.html). Each should be self-contained, ~50-100 lines, showing one animated title slide.

Open each preview automatically for the user.

### Step 2.3: User Picks

Ask (header: "Style"):
Which style preview do you prefer? Options: Style A: [Name] / Style B: [Name] / Style C: [Name] / Mix elements

If "Mix elements", ask for specifics.

---

## Phase 3: Generate Presentation

Generate the full presentation using content from Phase 1 (text, or text + curated images) and style from Phase 2.

If images were provided, the slide outline already incorporates them from Step 1.2. If not, CSS-generated visuals (gradients, shapes, patterns) provide visual interest — this is a fully supported first-class path.

**Before generating, read these supporting files:**
- [html-template.md](html-template.md) — HTML architecture and JS features
- [viewport-base.css](viewport-base.css) — Mandatory CSS (include in full)
- [animation-patterns.md](animation-patterns.md) — Animation reference for the chosen feeling

**Key requirements:**
- Single self-contained HTML file, all CSS/JS inline
- Include the FULL contents of viewport-base.css in the `<style>` block
- Use fonts from Fontshare or Google Fonts — never system fonts
- Add detailed comments explaining each section
- Every section needs a clear `/* === SECTION NAME === */` comment block

---

## Phase 4: PPT Conversion

When converting PowerPoint files:

1. **Extract content** — Run `python scripts/extract-pptx.py <input.pptx> <output_dir>` (install python-pptx if needed: `pip install python-pptx`)
2. **Confirm with user** — Present extracted slide titles, content summaries, and image counts
3. **Style selection** — Proceed to Phase 2 for style discovery
4. **Generate HTML** — Convert to chosen style, preserving all text, images (from assets/), slide order, and speaker notes (as HTML comments)

---

## Phase 5: Mobile Verification (NON-NEGOTIABLE)

Before delivery, run a mobile check on the generated HTML. This catches the failures that keep breaking presentations on phones.

**Scan the generated CSS for these red flags:**
1. Any `width` value in `px` above 375 without being inside `max-width`, `min()`, or `clamp()`
2. Any `position: absolute` element without a parent that has `overflow: hidden`
3. Any `display: grid` or `display: flex` with row direction that lacks a `@media (max-width: 600px)` override
4. Any SVG with fixed `width` attribute (should be `width="100%"` with `viewBox`)
5. Any `canvas` element with hardcoded dimensions instead of JS-driven sizing
6. Any `vw`-only font size not wrapped in `clamp()`
7. Any interactive element (button, link, nav dot) smaller than 44x44px at mobile sizes
8. **Any `.reveal` class without the mobile animation kill switch** (`@media (max-width: 768px)` setting opacity: 1 !important). If missing, content will be invisible on mobile.
9. **Any `justify-content: center` on `.slide-content` without `safe` keyword or mobile override to `flex-start`**. Without this, overflowing content vanishes on mobile.
10. **Any `overflow: hidden` on `.slide-content`**. Must be `overflow-y: auto` so content can scroll within a slide on mobile. Only `.slide` (the outer wrapper) should have `overflow: hidden`.
11. **Any tabs/toggles using JavaScript `addEventListener('click', ...)`** instead of CSS-only radio/checkbox + label pattern. JS click handlers fail inside scroll-snap containers on mobile Safari.
12. **Missing `setTimeout(() => { document.body.classList.add('loaded'); }, 1500)` fallback** in the JS. This is the last line of defense if IntersectionObserver fails.

**If Playwright is available**, resize the browser to 375x812 (iPhone viewport) and take a screenshot to visually verify. If not, at minimum confirm the six checks above pass.

**Fix any issues before delivery.** Do not ship a presentation that fails mobile verification.

---

## Phase 6: Delivery

1. **Clean up** -- Delete `.claude-design/slide-previews/` if it exists
2. **Open** -- Use `open [filename].html` to launch in browser
3. **Summarize** -- Tell the user:
   - File location, style name, slide count
   - Navigation: Arrow keys, Space, scroll/swipe, click nav dots
   - How to customize: `:root` CSS variables for colors, font link for typography, `.reveal` class for animations
   - If inline editing was enabled: Hover top-left corner or press E to enter edit mode, click any text to edit, Ctrl+S to save
   - **Mobile tested**: Confirmed working at 375px width

---

## Supporting Files

| File | Purpose | When to Read |
|------|---------|-------------|
| [STYLE_PRESETS.md](STYLE_PRESETS.md) | 12 curated visual presets with colors, fonts, and signature elements | Phase 2 (style selection) |
| [viewport-base.css](viewport-base.css) | Mandatory responsive CSS — copy into every presentation | Phase 3 (generation) |
| [html-template.md](html-template.md) | HTML structure, JS features, code quality standards | Phase 3 (generation) |
| [animation-patterns.md](animation-patterns.md) | CSS/JS animation snippets and effect-to-feeling guide | Phase 3 (generation) |
| [scripts/extract-pptx.py](scripts/extract-pptx.py) | Python script for PPT content extraction | Phase 4 (conversion) |
| [references/brand-intelligence.md](references/brand-intelligence.md) | Website scraping guide for brand style extraction | Phase 1B (brand intelligence) |
| [references/data-validation.md](references/data-validation.md) | Two-step research verification for data claims | Phase 1D (data validation) |
