# Implementation Plan: Custom Modern Grid

Generated: 2026-08-07
Feature spec: `.claude/features/feature-custom-modern-grid/feature.md`

## Summary

A custom collection product grid modelled on landonorris.com, built as `sections/section-modern-grid.liquid` and rendered by a new dedicated template `templates/collection.modern-grid.json`. Cards use a notched SVG silhouette (rounded rect with a carved bottom-right corner holding the product title), 4 columns on desktop with columns 2 and 4 offset downward, 2 aligned columns on mobile, and a hover state that lights the outline in the theme accent while sweeping in the product's second image behind a growing ellipse. Dawn's faceted filtering, sorting and pagination are retained by reproducing three DOM hooks — no base theme file is modified.

## Human-First Breakdown

### Admin Setup (human tasks in Shopify admin)

#### Assign the helmets collection to the new template
The section only renders where the new template is applied. This assignment is the switch that turns the feature on, and unassigning it is the complete revert — no code changes needed either way.

- [ ] Push the `feature/custom-modern-grid` branch to the **unpublished dev theme #154833191106** (`shopify theme push --theme 154833191106 --store bike-shack-ai-9qf5lgbt.myshopify.com`). Never the live theme #154044203202.
- [ ] Go to Products → Collections → helmets
- [ ] In the sidebar under "Theme template", select **collection.modern-grid**
- [ ] Save

#### Get the product images into the right order
There is no metafield for the lifestyle shot — **image order is the configuration**. Image 1 drives the resting card and is the only image mobile users ever see; image 2 drives the desktop hover reveal.

- [ ] For each helmet, confirm image 1 is the product shot on a transparent or plain background
- [ ] Confirm image 2 is the lifestyle / action shot
- [ ] Reorder images by dragging in the product's Media section where needed
- [ ] Products with no image 2 are fine — they simply have no hover reveal, nothing breaks

#### Optional — match the reference's year accent
Titles ending in a 4-digit year (e.g. `Dark Glitter 2025`) get the year automatically rendered in the neon accent colour, exactly as the reference screenshots show. This is optional styling, not a requirement.

- [ ] If the client wants the reference look, append the model year to product titles
- [ ] Titles without a trailing year render entirely in the foreground colour — no breakage, no gap artefacts

### Code Preparation (before any visitor touches the page)

1. A new collection template exists containing the collection banner plus our grid section
2. The section reads the current `collection` object and paginates it by the `products_per_page` setting
3. Each product renders as one card: a single link wrapping a media area and a title
4. The notched outline shape is defined **once per section** as an SVG `<symbol>`, and the matching silhouette **once** as a `<clipPath>` — every card references them rather than carrying its own copy
5. Each card's media area is clipped to that notched silhouette
6. Image 1 renders contained with padding; image 2 sits behind it, `object-fit: cover`, hidden behind an ellipse collapsed to zero height at the top edge
7. The product title sits in the carved-out bottom-right band, right-aligned, clamped to one line
8. The outline renders faint (low-opacity foreground) at rest
9. Filter, sort and pagination markup reproduce Dawn's DOM hooks so `facets.js` works unmodified

### Live Behavior (when a user interacts)

1. Page loads — a 4-column grid on desktop, 2 columns below 750px
2. Columns 2 and 4 sit roughly 36% of a card height lower than columns 1 and 3 — desktop only
3. Customer hovers a card — the outline lights to the neon accent
4. Simultaneously the ellipse masking image 2 grows downward from the top, sweeping the lifestyle image in behind a curved leading edge
5. Customer moves the cursor away — outline and ellipse both reverse at the same pace
6. Customer tabs to a card instead — the same neon outline appears as a focus ring; no image reveal
7. Customer clicks or taps anywhere on the card — the product page opens
8. Customer opens the filter drawer and applies a filter — `facets.js` replaces the grid contents in place; the stagger re-applies automatically because it is pure `nth-child`
9. If the collection has more products than the per-page setting — Dawn's pagination renders below the grid
10. On touch devices no hover state exists, so image 1 is the only image shown

## Files

### New Files
- `templates/collection.modern-grid.json` — renders `main-collection-banner` + our section
- `sections/section-modern-grid.liquid` — markup, schema, asset loading, single-instance SVG defs
- `assets/section-modern-grid.css` — all component styles

**No JavaScript file.** Scoping provisionally listed `assets/modern-grid.js`. Every behaviour resolves without it: the hover reveal is CSS `:hover`, the focus ring is CSS `:focus-visible`, the stagger is CSS `nth-child`, filtering is Dawn's existing `facets.js`, and the year accent is Liquid string parsing. An empty web component would be pure overhead.

### Modified Files
- `locales/en.default.schema.json` — new `sections.modern-grid.*` keys for every schema label and the preset name (project rule: no hardcoded schema text)

### Theme Components Reused
- `snippets/facets.liquid` + `assets/component-facets.css` + `assets/facets.js` — filtering and sorting, consumed as-is
- `snippets/pagination.liquid` — rendered when `paginate.pages > 1`
- `assets/mask-arch.svg` — the precedent for the clip path: `clipPathUnits="objectBoundingBox"` plus a `scale()` transform normalising user units. Ours uses `scale(0.002457, 0.002433)` (1/407, 1/411) against the supplied 407×411 path
- `assets/component-card.css` lines 553–562 — the precedent for animating `clip-path` to an `ellipse()` inside a `prefers-reduced-motion: no-preference` guard
- `rgb(var(--color-button))` — the accent. `scheme-1` is already `#1f1f21` / `#e3fc02`, so no colour picker is needed anywhere
- Dawn's `--grid-desktop-horizontal-spacing` / `--grid-mobile-horizontal-spacing` for gaps
- Section padding at the theme's **0.75** mobile multiplier (not 0.5)
- `placeholder_svg_tag` for products with no image

### DOM hooks `facets.js` requires

All three were verified as **unguarded** — a missing hook throws rather than degrading, so each must exist in the empty state too, exactly as Dawn does it:

| Hook | Required by |
|---|---|
| `#ProductGridContainer` | `assets/facets.js:83` (`renderProductGridContainer`) |
| a `.collection` element inside it | `assets/facets.js:41` (`renderPage`) |
| `#product-grid[data-id="{{ section.id }}"]` | `assets/facets.js:248` (`getSections`) |
| `#ProductCount` | `assets/facets.js:95` — supplied by the `facets` snippet when `filter_type` is `drawer` |

## Build Steps

### Step 1: Template + section skeleton

**Do:** Create the template and the section shell. Full schema with all settings; markup left empty.
**Files:** `templates/collection.modern-grid.json`, `sections/section-modern-grid.liquid`, `locales/en.default.schema.json`

**Details:**
- Template JSON mirrors `templates/collection.json`: a `main-collection-banner` entry plus a `modern-grid` entry, with `"order": ["banner", "product-grid"]`
- Schema: `"name"`, `"class": "section"`, `"enabled_on": {"templates": ["collection"]}`, `"presets": [{"name": "..."}]`
- `enabled_on` and `presets` **do coexist** — verified at `sections/email-signup-banner.liquid:392`, which pairs `presets` with `"enabled_on": {"templates": ["password"]}`
- Settings, grouped with `header` dividers per theme convention: `products_per_page` (range 4–24, step 4, default 12) · `color_scheme` (default `scheme-1`) · Filtering header → `enable_filtering` (default true), `filter_type` (default `drawer`), `enable_sorting` (default true) · Padding header → `padding_top` / `padding_bottom` (range 0–100, step 4, px)
- Load `section-modern-grid.css` via `stylesheet_tag` first, then the `{% style %}` block for section-id-scoped padding at the 0.75 mobile multiplier
- Guard for the section being previewed outside a collection: `{%- unless collection -%}` render nothing (or an editor-only note)

**Verify:** The section appears in the theme customizer for the new template, and the helmets collection renders it once assigned. **This step specifically proves that `enabled_on.templates: ["collection"]` matches a suffixed template** — if the section doesn't appear, drop `enabled_on` entirely and rely on the preset alone.

### Step 2: Structural markup and facets integration — unstyled

**Do:** Build the complete DOM: pagination wrapper, the three facets hooks, the facets snippet, the product loop, the empty state, and pagination. No CSS yet.
**Files:** `sections/section-modern-grid.liquid`

**Details:**
- `{%- paginate collection.products by section.settings.products_per_page -%}`
- Load `component-facets.css` and `facets.js` inside the section, exactly as `main-collection-product-grid.liquid:101-102` does
- Render `{% render 'facets', results: collection, enable_filtering: ..., enable_sorting: ..., filter_type: ..., paginate: paginate %}` inside an `<aside id="main-collection-filters" data-id="{{ section.id }}">`, wrapped in `page-width`
- `<div id="ProductGridContainer">` → `<div class="collection page-width">` → `<ul id="product-grid" data-id="{{ section.id }}" class="modern-grid">`
- **Empty state must also carry `class="collection ... " id="product-grid" data-id="{{ section.id }}"`** on the same element, mirroring `main-collection-product-grid.liquid:128` — otherwise `facets.js` throws when filters return zero results
- Reuse Dawn's existing empty-state translation keys (`sections.collection_template.empty`, `sections.collection_template.use_fewer_filters_html`)
- `{%- if paginate.pages > 1 -%}{% render 'pagination', paginate: paginate, anchor: '' %}{%- endif -%}`
- Do **not** add `scroll-trigger animate--slide-in` to grid items — it animates `translateY()` and would fight the stagger

**Verify:** Filters, sorting and pagination all work, with a clean console, before any CSS exists. This is the riskiest integration in the feature, so it is proven first.

### Step 3: Grid and card layout CSS

**Do:** Lay out the grid and the card box.
**Files:** `assets/section-modern-grid.css`

**Details:**
- CSS Grid: `grid-template-columns: repeat(2, 1fr)` by default, `repeat(4, 1fr)` at `min-width: 750px`
- Gaps from Dawn's `--grid-mobile-horizontal-spacing` / `--grid-desktop-horizontal-spacing`
- Card pinned to `aspect-ratio: 407 / 411` — **this is load-bearing**, see Step 4
- Whole card is a single `<a href="{{ product.url }}">`; reset link styling
- Image 1: `object-fit: contain` with generous padding (reference shows the product shot floating with a lot of dark space around it)
- BEM-flavoured naming per theme convention: `.modern-grid`, `.modern-grid__item`, `.modern-grid-card`, `.modern-grid-card__media`, `.modern-grid-card__title`

**Verify:** Matches `reference/Desktop 1 - Grid.jpg` apart from the outline and the stagger. Mobile matches `reference/Mobile 1 - Two Column Layout .jpg` apart from the outline.

### Step 4: The notched outline and clip path

**Do:** Emit the SVG defs once per section and reference them from every card.
**Files:** `sections/section-modern-grid.liquid`, `assets/section-modern-grid.css`

**Details:**
- One inline `<svg width="0" height="0" aria-hidden="true">` at section level containing both a `<symbol id="modern-grid-outline" viewBox="0 0 407 411">` (the stroked path) and a `<clipPath id="modern-grid-shape" clipPathUnits="objectBoundingBox" transform="scale(0.002457, 0.002433)">` (the same path, filled)
- Path, unchanged from the brief:
  `M8 .5h390.89a7.5 7.5 0 0 1 7.5 7.5v356.983a7.5 7.5 0 0 1-7.5 7.5H263.329a23.502 23.502 0 0 0-18.375 8.849l-16.499 20.695a22.502 22.502 0 0 1-17.593 8.473H8A7.5 7.5 0 0 1 .5 403V8A7.5 7.5 0 0 1 8 .5Z`
- Per card: `<svg class="modern-grid-card__outline" preserveAspectRatio="none" aria-hidden="true"><use href="#modern-grid-outline"/></svg>`, absolutely positioned at 100%/100%
- Path uses `stroke="currentColor"` and `vector-effect="non-scaling-stroke"` so stroke width stays constant and colour is driven by CSS `color:` on the card
- Rest: `color: rgba(var(--color-foreground), 0.2)`. Hover and `:focus-visible`: `color: rgb(var(--color-button))`. Transition on `color`
- Media wrapper gets `clip-path: url(#modern-grid-shape)`

**Geometry, derived from the path (useful for Step 5):**
- Carved band starts at y = 372.483/411 = **90.6%** of card height — so the band is ~9.4% tall
- The diagonal runs from x = 263.329/407 = **64.7%** down to x = 210.862/407 = **51.8%**
- Corner radii are 7.5 units ≈ 1.8%

**Verify:** Against `reference/Desktop 5 - Border Closeup.jpg` (shape and stroke weight) and `reference/Desktop 2 - Outline Accent Color.jpg` (accent state). Confirm corner radii are not visibly elliptical.

### Step 5: Notch title with year accent

**Do:** Render the title in the carved band, auto-accenting a trailing 4-digit year.
**Files:** `sections/section-modern-grid.liquid`, `assets/section-modern-grid.css`

**Details:**
- Liquid: split the title on spaces, take the last token, test `last_token.size == 4` and `last_token | times: 1 >= 1900` (a non-numeric string coerces to 0, so this is a safe test). If it passes, strip it with `remove_last` and wrap it in `<span class="modern-grid-card__year">`
- Name in `rgb(var(--color-foreground))`, year in `rgb(var(--color-button))`, with a visible gap between them
- Positioned absolutely in the bottom band, right-aligned, one line, `text-overflow: ellipsis`
- Keep the text clear of the diagonal — its left edge should stay right of ~66% of card width

**⚠ Decision deferred to this step — the title width problem.** Staying clear of the diagonal leaves roughly **34% of card width** for the title. The reference gets away with this because its labels are one or two short words ("Season", "Discoball", "Japan"). A real title like "Fox Proframe RS Full Face Helmet" will truncate to almost nothing. Build with the supplied path exactly as given, look at it with real product titles, then decide. **If it reads badly, the clean fix is moving the diagonal further left** — changing `263.329` and `210.862` in the path — which widens the notch while preserving the identical silhouette language, corner radii and diagonal angle. Do not solve it by shrinking the font below the reference's weight.

**Verify:** "Dark Glitter 2025" renders with a white name and neon year. A title with no trailing year renders plain with no leftover gap. Then assess truncation against the real helmet catalogue and report back before proceeding.

### Step 6: Hover reveal

**Do:** Sweep image 2 in behind a growing ellipse.
**Files:** `sections/section-modern-grid.liquid`, `assets/section-modern-grid.css`

**Details:**
- Image 2 (`product.media[1]`) layered behind image 1, `object-fit: cover`, filling the clipped shape edge to edge — unlike image 1, which is contained
- Animate `clip-path` from `ellipse(140% 0% at 50% 0%)` to `ellipse(140% 140% at 50% 0%)`, producing a downward-bulging leading edge
- Duration ~650ms. Dawn's `--duration-long` is 500ms (`base.css:584`); the brief asks for deliberately unhurried, so go slightly slower with a smooth ease
- Wrap in `@media (prefers-reduced-motion: no-preference)` **and** `@media (hover: hover)`, extending the existing pattern at `component-card.css:553-562`
- `loading="lazy"` on image 2
- Fade image 1 out as image 2 comes in, or leave it beneath — check against the reference
- Reuse `card-product.liquid`'s `srcset` / `sizes` approach for responsive images rather than a single fixed width

**Verify:** Mid-transition matches `reference/Desktop 4 - Elliptical reveal.jpg`; the completed state matches the hovered card in `reference/Desktop 3 - Secondary Lifestyle Image .jpg`. Hover-out reverses at the same pace.

### Step 7: Stagger

**Do:** Offset columns 2 and 4 downward on desktop only.
**Files:** `assets/section-modern-grid.css`

**Details:**
- `transform: translateY(36%)` on `.modern-grid__item:nth-child(4n + 2)` and `:nth-child(4n)`, inside `@media (min-width: 750px)` only
- **36%, not 50%** — measured from `reference/Desktop 1 - Grid.jpg`: card height ≈ 471px, offset ≈ 168px. The brief's "about half a card" was an estimate; build to the screenshot
- The transform overflows the grid box, so compensate with `margin-bottom: calc(0.36 * (100% - 3 * var(--gap)) / 4)` on the grid. Percentage margins resolve against the containing block's **width**, and `(100% - 3 × gap) / 4` is exactly one card width — which equals card height, since the card is pinned to ~1:1
- Do not use padding-based offsetting: it would inflate the row pitch to `card + offset + gap`, whereas the reference's row pitch is `card + gap` with the rows genuinely overlapping

**Verify:** Matches Desktop 1. Pagination is not overlapped by the offset columns. Mobile is perfectly aligned with no offset. Apply a filter and confirm the stagger re-applies correctly to the new product set.

### Step 8: Edge cases and accessibility

**Do:** Handle every edge case from the spec and polish a11y.
**Files:** `sections/section-modern-grid.liquid`, `assets/section-modern-grid.css`

**Details:**
- No image 2 → no hover reveal, static image 1, no layout shift
- No image at all → `placeholder_svg_tag`, clipped to the same silhouette
- Empty collection / zero filter results → Dawn's empty-state keys, with the facets hooks intact
- Loading state → style `.collection.loading .modern-grid` ourselves (dim / reduced opacity) rather than pulling in `template-collection.css`. `loading__spinner` is already styled by `base.css` and `component-facets.css`, both of which are loaded
- `prefers-reduced-motion` → no clip-path animation; plain image swap or no swap
- `@media (hover: none)` → image 2 not rendered visible; verify in QA that it is also not downloaded
- One accessible name per card — no duplicate link text from the image alt plus the title
- `:focus-visible` ring must be clearly visible; the resting outline is deliberately very low contrast, so keyboard users need the accent state to orient

**Verify:** Work through the QA checklist edge-case section.

### Step 9: Schema and locale finalization

**Do:** Move every string into locales and confirm the customizer UX.
**Files:** `sections/section-modern-grid.liquid`, `locales/en.default.schema.json`

**Details:**
- Every `label`, `info`, `content` and the preset name becomes a `t:sections.modern-grid.*` key
- Reuse existing shared keys where they exist (`t:sections.all.colors.label`, `t:sections.all.padding.*`)
- Settings grouped with `header` dividers in the theme's conventional order: content → colours → filtering → padding

**Verify:** No raw strings anywhere in the schema block. The customizer renders all labels correctly with no missing-translation warnings.

## Risks & Considerations

- **`enabled_on.templates: ["collection"]` matching a suffixed template.** Expected to work — `enabled_on` matches template *type*, and `collection.modern-grid.json` is of type `collection` — but this has not been confirmed against Shopify docs. Step 1's verify exists to catch it. Fallback: drop `enabled_on` and rely on the preset alone.
- **`facets.js` has no null guards** on `#ProductGridContainer`, `.collection` or `#product-grid`. One wrong class name means filtering throws a console error rather than degrading gracefully. Step 2 front-loads this deliberately.
- **`preserveAspectRatio="none"` will distort the 7.5-unit corner radii** into visible ellipses if the card ever departs from ~1:1. The pinned `aspect-ratio: 407 / 411` is what keeps this invisible — do not remove it, and do not expose it as a setting.
- **Touch devices may still download image 2.** `loading="lazy"` combined with `@media (hover: none)` should prevent it, but this is a QA measurement, not a guarantee. If it does download, the fallback is a `srcset` that resolves to a tiny image below 750px.
- **Layout degrades past roughly 24 products.** The ragged stagger and near-square cards suit a curated 8–16 product range. Inherited from scoping, unchanged.
- **The resting outline is deliberately very low contrast**, close to invisible against `#1f1f21`. This is faithful to the reference but makes the `:focus-visible` state genuinely important rather than a nicety.
- **Accepted trade-offs carried from scoping:** no price and no sold-out indicator on cards; no scroll-reveal animation on this grid; hover-only lifestyle imagery invisible to touch users.

## Open Questions

- **Title truncation in the notch** — deferred to Step 5 by agreement. Build with the supplied path, assess against real product titles, then decide whether to widen the notch.
- **How large is the helmet range expected to grow?** Non-blocking, carried from scoping. Past ~24 products the stagger should be revisited.
- **Are the lifestyle photos a key selling point?** Non-blocking, carried from scoping. If so, touch users never see them and a mobile alternative needs separate scoping.

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# OUTPUT-Implementation.md — v1.0

# AI Shopify Developer Bootcamp

# by Coding with Jan

# https://codingwithjan.com

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
