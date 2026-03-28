# Brand Intelligence — Website Scrape Guide

When a user provides a brand or company URL, scrape the website to extract a design style guide. This guide becomes the source of truth for the presentation's visual identity — fonts, colors, spacing, and aesthetic all come from the actual brand, not from presets.

## What to Extract

### Colors
- Primary brand colors (exact hex values from CSS/HTML)
- Background colors and text colors
- Accent and hover-state colors
- CSS custom properties / design tokens if present

### Typography
- Font families (check CSS, Google Fonts links, @font-face declarations)
- Font weights for headings, body, captions
- Letter-spacing and line-height patterns
- Any signature typographic choices (e.g., wide letter-spacing, light weights)

### Visual Patterns
- Border-radius conventions (sharp corners vs. rounded)
- Shadow usage (flat design vs. elevated)
- Layout patterns (grid, whitespace, edge-to-edge)
- Image treatment (filters, overlays, borders)
- Overall aesthetic classification (editorial, minimal, bold, playful, etc.)

### Brand Voice
- Taglines, hero text, mission statements
- Tone descriptors (aspirational, warm, bold, etc.)
- Key phrases and recurring language
- How they describe their product/service

## Method

Use the best available tool for scraping:

1. **Tavily crawl/extract** (preferred) — Crawl the homepage and 3-4 key pages (About, Shop/Products, any brand story page). Good for content and structure.

2. **Playwright** (for CSS extraction) — Navigate to pages and run JavaScript to extract computed styles, CSS custom properties, font-face declarations, and color values from the DOM. More reliable for design tokens.

3. **Combination** — Use Tavily for content/structure, Playwright for precise CSS values. This gives the most complete picture.

### Key Pages to Target
- Homepage (always)
- About / Story page
- Product or service page
- Any page that shows the brand at its most "designed"

### Extracting Colors via Playwright

Run JavaScript on the page to collect unique colors from computed styles:

```javascript
// Collect all unique colors from computed styles
const elements = document.querySelectorAll('*');
const colors = new Set();
elements.forEach(el => {
    const style = getComputedStyle(el);
    ['color', 'backgroundColor', 'borderColor'].forEach(prop => {
        const val = style[prop];
        if (val && val !== 'rgba(0, 0, 0, 0)' && val !== 'transparent') {
            colors.add(val);
        }
    });
});
```

### Extracting Fonts

Look for:
- `<link>` tags pointing to Google Fonts or Fontshare
- `@font-face` declarations in `<style>` blocks
- `font-family` values on key elements (body, h1-h6, nav)

## Output Format

Save the style guide to the same directory as the presentation:

```markdown
# [BRAND NAME] — Brand Style Guide
## Extracted from: [url]
## Date: [date]

### Colors
(hex values with usage context)

### Typography
(font families, weights, sizes with context)

### Visual Language
(photography style, layout patterns, whitespace, corner radius, shadows)

### Brand Voice
(key phrases, tone, recurring language)

### Design Tokens for Presentation
(Actionable section: specific hex values, font stacks, spacing)
```

The **Design Tokens for Presentation** section is the most important — it translates the raw extraction into specific CSS variable values, font imports, and component styling recommendations that the HTML generation phase can use directly.

## How This Feeds Into Style Discovery

When a brand guide exists:
- **Style previews** should use the brand's actual colors, fonts, and aesthetic — not generic presets
- **3 preview variations** should differ in mood/layout while staying true to the brand identity (e.g., light vs. dark vs. accent-dominant, all using brand colors)
- The guide takes precedence over STYLE_PRESETS.md — presets are fallbacks when no brand context exists
