# [Feature Name]

## Brief

Hey Claude! Our client has a new collection of full face mountain bike helmets. On a competitor website they saw very nice product grid that they kind of want to recreate on their own website This should be built as a section that can be included on collection templates

Please also take a look at the reference folder because we've uploaded four different screenshots that show you how the grid looks on desktop. What happens in terms of the outline color if one of the elements gets into focus? Also, if we hover over one of these elements, a secondary lifestyle image is revealed. The last screenshot shows the mobile layout. Please make sure to study these carefully.

Now, in terms of the columns and grid layout on desktop, we want four columns, and on mobile, just two. You can also reference this or infer this from screenshots. Additionally, make sure that on desktop, the second and fourth rows have a small offset by about half a card. This offset ensures that not all cards are on the same height, creating a premium look.

For section settings, I think it would be nice if we could control how many products are visible per page. If there are too many, we obviously want pagination. So, as a meaningful step size, I think it makes sense to have a multiple of four. So four products per page, eight products per page, or twelve products. I don't think we need a setting to select this for specific collections because that can be inferred by looking at the collection template or the collection we're currently viewing.

Now, if you take a close look at the screenshots, you can see that the outline for all our grid elements is not a perfect rectangle. It's also not a perfect square because it has a small notch in the lower right corner. This is where the product title sits. Please make sure that the product title doesn't overlap the outline; there should be space reserved for it.

In terms of colors, we want to follow the current theme conventions. Take a look at the settings and the colors that are currently configured. Alternatively, use the theme's color schemas to maintain consistency with how the store currently feels and looks.

If you hover over one of the grid elements, there is a swipe transition from the top. It's not too fast and looks very premium; I would even say there's a small elliptical curve to it. This reveals a secondary image, which is a lifestyle image where the product is being used. We can just use the secondary product image for now, as we've already uploaded these images. Once you hover away from the element, the product image is revealed again. The transition happens in reverse, and the lifestyle image becomes hidden once more.

Here's the client's reference: https://landonorris.com/ 

Reference image files are included in the reference folder. 

Additional reference (grid-element outline - direct SVG path): 
<svg width="100%" height="100%" viewBox="0 0 407 411" fill="none" xmlns="http://www.w3.org/2000/svg"> <path d="M8 .5h390.89a7.5 7.5 0 0 1 7.5 7.5v356.983a7.5 7.5 0 0 1-7.5 7.5H263.329a23.502 23.502 0 0 0-18.375 8.849l-16.499 20.695a22.502 22.502 0 0 1-17.593 8.473H8A7.5 7.5 0 0 1 .5 403V8A7.5 7.5 0 0 1 8 .5Z" stroke="currentColor" stroke-width="2" vector-effect="non-scaling-stroke"></path></svg>

---
## Scoping Questions

Generated: 2026-08-06
Chosen approach: **Approach 1 — Custom section + dedicated collection template.** New `sections/section-modern-grid.liquid` + `assets/section-modern-grid.css` + `assets/modern-grid.js`, rendered by a new `templates/collection.modern-grid.json`. Dawn's `main-collection-product-grid.liquid` and `card-product.liquid` stay untouched.

**How to answer:** check one box per question with `[x]`. Add anything else under **Notes:**. If you need to ask the client first, write `needs client clarification` in the notes.

---

### Already settled by your brief — nothing to answer here

Your expanded brief resolved five of my nine original questions. Logging them so the decisions are on record, then only the genuinely open ones follow.

| Decision | Settled as |
|---|---|
| Grid columns | 4 on desktop, 2 on mobile |
| Stagger | Columns 2 and 4 offset downward by ~half a card, desktop only |
| Hover image source | The product's second image (`product.media[1]`) — no metafield needed |
| Hover transition | Elliptical swipe from the top, reversing on hover-out, deliberately unhurried |
| Accent colour | Theme colour schemes only — no raw colour picker |
| Collection targeting | Inferred from the template / current collection — no collection picker setting |
| Notch content | Product title, with space reserved so it never overlaps the outline |
| Settings vs hardcoding | Settings-driven from the start (implied by your `products_per_page` request) |

**A lucky finding on colour.** I checked `config/settings_data.json`: your `scheme-1` is background `#1f1f21` with button colour `#e3fc02` — a neon lime effectively identical to the reference site's accent. Dawn exposes these as RGB triplets, so the accent outline becomes `rgb(var(--color-button))`. You get the reference look with **zero** deviation from theme convention. That's why I dropped the accent-colour question entirely.

**One wording check.** Your brief says "the second and fourth **rows** have a small offset." The screenshots show the second and fourth **columns** offset downward — cards 2 and 4 sit lower than 1 and 3, which is what creates the alternating rhythm. I've recorded it as columns. Say so if you actually meant rows.

---

### Q1: Keep filters and sorting on the new grid?

Your live collection page has filtering **on** (drawer) and sorting **on** (`templates/collection.json`). I read `assets/facets.js` — it needs only three DOM hooks (`#ProductGridContainer`, an inner `.collection` wrapper, and `#product-grid` with `data-id`). Our custom section can reproduce those, so filters keep working with **no edits to any base theme JS**.

My recommendation: **(a)**. Helmets vary by size and price — losing filters would be a real usability downgrade, and it's now cheap to keep.

- [x] a) Keep both filters and sorting (recommended)
- [ ] b) Keep sorting only — drop filters
- [ ] c) Drop both — treat this as a curated lookbook page

**Notes:**


### Q2: Does anything sit alongside the product title in the notch?

Your brief confirms the product title goes in the notch. The reference pairs its title with a year in the accent colour ("Season **2025**"), so there's a natural second slot. Your client is selling helmets, though, and the reference isn't selling anything.

My recommendation: **(a)**. Price lands exactly where the reference puts the year, so we keep the composition while making it a real commerce page. A grid with no prices measurably hurts conversion — shoppers filter on price before they click.

- [ ] a) Price, styled in the accent colour where the reference's year sits (recommended)
- [ ] b) A model-year metafield we define (e.g. `custom.model_year`) — closest to the reference, but someone must maintain it per product
- [ ] c) Product vendor / brand
- [x] d) Nothing — title alone in the notch

**Notes:** **Revised 2026-08-06 — supersedes the initial (a) answer.** Price is out of the notch entirely. Minimalism matching the client-approved screenshots takes priority over showing price at grid level. The year is already part of the product title string, so no second field is needed — a trailing 4-digit year is auto-accented in the neon colour so the composition still matches the screenshots. Accepted trade-off: shoppers see no price until they reach the product page.


### Q3: Add to cart from the grid, or click through to the product page?

The reference has no buy button at all. Full-face helmets need a size selection, so a one-click add isn't really possible without a variant picker.

My recommendation: **(b)**. A quick-add button fights this design's minimalism, and because size is mandatory it would just open a drawer anyway — the product page does that job better. Dawn's `quick_add` is already off on your current collection page, so this is also the status quo.

- [ ] a) Show a quick-add button on hover
- [x] b) No buy button — the whole card links to the product page (recommended)

**Notes:**


### Q4: Is 12 products per page really the ceiling?

You suggested steps of four — 4, 8, or 12. Multiples of four are exactly right for a 4-column grid, since they fill complete rows. My only worry is the ceiling: if the helmet range grows past a dozen, shoppers hit pagination fast, and paging through a collection converts worse than scrolling one page.

My recommendation: **(b)**. Same step of four you asked for, just more headroom, defaulting to 12 so it behaves as you described out of the box.

- [ ] a) 4–12 in steps of 4, exactly as briefed
- [x] b) 4–24 in steps of 4, default 12 (recommended)
- [ ] c) Something else — note it below

**Notes:**


---

### Recommendations

**Verified in the codebase — not assumptions:**

- `templates/collection.json` currently runs `main-collection-product-grid` at 4 columns desktop / **1 column mobile**, 16 per page, filters on (drawer), sorting on, secondary image on, quick-add off. Your reference wants **2 on mobile**, so that's a deliberate change from today's behaviour.
- **No alternate collection templates exist yet** (`templates/` holds only `collection.json` and `list-collections.json`), so `collection.modern-grid.json` is a clean addition with nothing to reconcile.
- `assets/mask-arch.svg` is the precedent for your notched outline: an inline `<svg width="0" height="0">` holding a `<clipPath clipPathUnits="objectBoundingBox" transform="scale(0.01, 0.01)">`. I'll normalise your 407×411 path into that form so it scales with the card at any size, defined once and reused by every card rather than one SVG per product.
- `assets/component-card.css` (lines 555–562) already transitions `clip-path` to an `ellipse()` on card hover, inside `@media (prefers-reduced-motion: no-preference)`. Your elliptical swipe extends an existing theme pattern instead of inventing one.

**Technical notes for the build:**

- **The title sits inside the card box but outside the clipped shape.** Your path's bottom edge is high on the right (372/411) and low on the left (410/411). The media clips to that silhouette and the title occupies the carved-out bottom-right corner — so the space you asked to reserve is created by the clip itself, not by padding. The card's bounding box never changes; the notch is negative space, not an overhang. This is what makes the label read as nested rather than bolted on.
- **Keep the card near square.** `objectBoundingBox` clip paths stretch with their box, so the 7.5px corner radii would distort into visible ellipses at extreme aspect ratios. Your reference is 407:411 — essentially 1:1 — so pinning that ratio keeps the distortion invisible.
- **Stagger with `transform: translateY()` on `nth-child` columns**, not a masonry library and no JavaScript. DOM order stays intact, which keeps keyboard tab order and screen-reader sequence correct. Cost is extra bottom padding on the section to absorb the offset.
- **The stagger must switch off below 750px.** Your mobile screenshot shows both columns aligned, and offsetting a 2-column grid would just look broken.
- **Stagger plus filtering is a QA item.** When `facets.js` replaces the grid's innerHTML, the offset has to re-apply to the new product set. Pure CSS `nth-child` handles this automatically, so I expect it to work — but it needs verifying rather than assuming.

**Risks I want on record:**

- **This layout suits a curated range, not a big catalogue.** It shines at 8–16 helmets. At 60 products across several pages, the ragged stagger and near-square cards start working against the client. Worth asking how large the helmet range is expected to get.
- **Every hover effect is invisible on touch.** The lifestyle image and the accent outline are both hover states, so mobile and tablet users see neither — and your mobile screenshot suggests the reference site accepts that too. Fine, since both are enhancements rather than information. But if the lifestyle photography is a selling point, roughly half the audience never sees it, and we should discuss a mobile equivalent.
- **The resting outline is very low contrast.** The reference's faint border is close to invisible against the dark background. I'll add a clearly visible keyboard focus state using the same accent, because hover styling alone leaves keyboard users with no idea where they are on the page.

## Extended Brief

Generated: 2026-08-06

### Chosen Approach

**Approach 1 — custom section on a dedicated collection template.** A new `sections/section-modern-grid.liquid` (+ `assets/section-modern-grid.css` + `assets/modern-grid.js`) rendered by a new `templates/collection.modern-grid.json`, assigned to the helmets collection only. Chosen because it gives full control over the notched silhouette and staggered layout without touching Dawn's `main-collection-product-grid.liquid`, `card-product.liquid`, `facets.js` or `global.js` — so every other collection keeps stock behaviour and the whole feature reverts by unassigning one template.

### Requirements

- 4-column grid on desktop, 2 columns on mobile (theme breakpoint: 750px)
- Columns 2 and 4 offset downward by roughly half a card height — **desktop only**, switched off below 750px
- Notched card outline built from the supplied 407×411 SVG path, normalised into a single reusable `objectBoundingBox` clip path
- **Product title only** in the bottom-right notch, in space carved out by the clip so it never overlaps the outline
- A **trailing 4-digit year in the title is auto-accented** in the neon colour (`Season 2025` → "Season" in foreground, "2025" in accent). Titles without a trailing year render entirely in the foreground colour — no breakage
- Faint resting outline; accent outline on **both hover and keyboard focus**
- Hover: elliptical swipe from the top revealing the product's second image, reversing on hover-out, deliberately unhurried
- The entire card is one link to the product page — no add-to-cart, no quick-add
- Faceted filtering (drawer) and sorting retained
- Pagination driven by a `products_per_page` setting: 4–24, step 4, default 12
- All colour sourced from theme colour schemes — no raw colour pickers anywhere

### Where It Lives

New `templates/collection.modern-grid.json`, containing `main-collection-banner` plus our section. `templates/collection.json` is left untouched, so all other collections keep the stock Dawn grid.

Assigning the helmets collection to the new template is a **Shopify admin step** (Products → Collections → helmets → Theme template), not a code change.

### Data Sources

Entirely the current `collection` object — no metafields, no hardcoded content:

| Element | Source |
|---|---|
| Card link | `product.url` |
| Notch label | `product.title` (year parsed from the trailing token) |
| Resting image | `product.featured_image` (image 1) |
| Hover image | `product.media[1]` (image 2) |
| Filters / sorting | `collection.filters`, `collection.sort_options` |

**Content requirement for the client:** image 1 must be the helmet product shot, image 2 the lifestyle/action shot. This ordering is what drives the hover reveal, and image 1 is what mobile users see.

### User Interaction

- **Desktop hover** — lifestyle image swipes in from the top behind an elliptical mask; outline lights to the accent colour. Hover-out reverses both.
- **Keyboard focus** — produces the same accent outline, so keyboard users get an equivalent position cue.
- **Click / tap** — anywhere on the card opens the product page.
- **Filter / sort** — re-renders the grid in place via Dawn's existing facets behaviour.
- **Mobile / touch** — no hover state exists, so the helmet product image is the default and only image shown. The lifestyle image is not displayed at all.

### Customizer Settings

**Exposed:** products per page (4–24, step 4, default 12) · colour scheme (default `scheme-1`) · enable filtering · filter type · enable sorting · padding top / bottom (0–100, step 4).

**Deliberately not exposed:** column counts, stagger offset, card silhouette geometry, transition timing, title visibility. These constitute the design — making them adjustable only creates ways to break it. This follows the project's "CMS, not Webflow" settings philosophy.

### Decisions Made

| Decision | Reasoning |
|---|---|
| Custom section + dedicated template, not editing Dawn's grid | Zero risk to other collections, search, or homepage; fully reversible |
| Keep filters **and** sorting | `facets.js` needs only three DOM hooks (`#ProductGridContainer`, an inner `.collection`, `#product-grid[data-id]`), so retention costs no base-JS edits. Helmets vary by size and price — losing filters would be a real usability downgrade |
| **Title only** in the notch — no price, no separate year field | Minimalism matching the client-approved screenshots. The year already lives in the title string. Accepted trade-off: no price visible until the product page |
| Trailing year auto-accented, with a guarded fallback | Matches the screenshots without forcing a metafield anyone has to maintain; degrades to a plain title when no year is present |
| No quick-add | Full-face helmets require a size choice, so a quick-add would only open a drawer — the product page does that better. Also matches Dawn's current `quick_add: none` |
| Accent colour via `rgb(var(--color-button))` | `scheme-1` is already `#1f1f21` / `#e3fc02` — a neon lime effectively identical to the reference. No convention deviation needed |
| Products per page 4–24 (not 4–12 as briefed) | Same step of 4 requested, with headroom; scrolling one page converts better than paging |
| No collection picker setting | Per brief — the collection is inferred from the template being viewed |
| Stagger via CSS `transform: translateY()` on `nth-child` columns | Keeps DOM order intact for tab order and screen readers; needs no JavaScript |
| **Dawn's scroll-reveal animation not applied to grid items** | `animate--slide-in` also animates `translateY()`, so it would overwrite the stagger offset. Trade-off: no scroll-in animation on this grid — acceptable, since the hover reveal is the intended focal point |

### Edge Cases to Handle

- **No second image** → no hover reveal; static image, nothing broken
- **No image at all** → Dawn's placeholder SVG
- **Long product titles** → clamped to one line with ellipsis (much less pressure now that price is gone)
- **Title with no trailing year** → renders plain, no accent applied
- **Sold-out products** → **no indicator on the card.** With price removed there is no natural slot, and a badge would break the minimalism. Accepted trade-off: shoppers discover availability on the product page
- **Empty collection / zero filter results** → reuse Dawn's existing empty-state translation keys
- **Fewer than 4 products** → stagger reads oddly with a partial row; acceptable
- **`prefers-reduced-motion`** → no clip-path animation; plain image swap
- **Touch devices** → hover image hidden via `@media (hover: none)`. Combined with `loading="lazy"` this should also prevent the download; to be verified in QA rather than assumed
- **Stagger after filtering** → CSS `nth-child` should re-apply automatically to the re-rendered grid; QA item

### Out of Scope

- Add-to-cart or quick-add from the grid
- Price display anywhere on the card
- Model-year metafield
- Any change to `templates/collection.json` or other collections
- Edits to `card-product.liquid`, `main-collection-product-grid.liquid`, `facets.js`, `global.js`
- A mobile equivalent of the hover reveal
- Vendor, rating, or badge display
- Dawn's scroll-reveal animation on grid items (conflicts with the stagger)

### Dependencies

- Dawn's `facets.js` + `component-facets.css` (consumed, not modified)
- Dawn's `pagination.liquid` snippet
- Dawn's placeholder SVG for products without images
- Theme colour schemes, particularly `scheme-1`
- Work targets the unpublished dev theme **#154833191106** — never the live theme (#154044203202)

Note: `component-price.css` is *not* needed, since no price is rendered.

### Notes

- **To validate during planning:** whether `"enabled_on": {"templates": ["collection"]}` coexists cleanly with `presets` in section schema. Without a collection picker the section can't function outside a collection template, so restricting it is honest — but this is a deliberate deviation from the project default that sections be usable everywhere, and I want it confirmed against Shopify docs rather than assumed.
- The client's own wording said "second and fourth **rows**"; the screenshots clearly show second and fourth **columns** offset. Recorded and confirmed as columns.
- This will be the theme's first custom section — the first real test of the `section-[name].liquid` / CSS / JS pattern against a stock Dawn baseline.

### Needs Client Clarification

- **How large is the helmet range expected to grow?** Non-blocking. This layout shines at 8–16 products. Past roughly 24, the ragged stagger and near-square cards begin working against the client and the stagger should be revisited.
- **Are the lifestyle photos considered a key selling point?** Non-blocking. If so, note that touch users never see them, and a mobile alternative would need separate scoping.

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# feature.md — v1.0

# AI Shopify Developer Bootcamp

# by Coding with Jan

# https://codingwithjan.com

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
