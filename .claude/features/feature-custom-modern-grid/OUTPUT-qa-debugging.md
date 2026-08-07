# QA: Custom Modern Grid

Feature spec: `.claude/features/feature-custom-modern-grid/feature.md`
Implementation plan: `.claude/features/feature-custom-modern-grid/OUTPUT-implementation-plan.md`

Test on the **unpublished dev theme #154833191106** — never the live theme (#154044203202).
Reference screenshots for visual comparison live in `.claude/features/feature-custom-modern-grid/reference/`.

## How to Use This File

1. Run through the checklist after implementation — check items that pass, add notes on items that fail
2. Tell AI to read this file — it will fix the issues and reset the checklist for another round
3. Repeat until everything passes
4. Previous rounds are kept as a log below the current round

## Current Round (Round 1)

Status: Testing

### Setup
- [ ] The helmets collection is assigned to the **collection.modern-grid** template and renders the new grid
- [ ] `templates/collection.json` is untouched — another collection still shows the stock Dawn grid
- [ ] The section appears in the theme customizer when editing the new collection template
- [ ] Browser console is clean on page load — no errors, no missing-asset 404s

### Core behavior — layout
- [ ] Desktop shows 4 columns; compare against `reference/Desktop 1 - Grid.jpg`
- [ ] Mobile (below 750px) shows 2 columns; compare against `reference/Mobile 1 - Two Column Layout .jpg`
- [ ] Columns 2 and 4 are offset downward by roughly a third of a card on desktop
- [ ] Mobile columns are perfectly aligned — no offset at all
- [ ] Cards are near-square and all the same size
- [ ] Pagination is not overlapped or crowded by the offset columns

### Core behavior — card outline
- [ ] The outline is a rounded rectangle with a carved-out notch in the bottom-right; compare against `reference/Desktop 5 - Border Closeup.jpg`
- [ ] Corner radii look like circles, not stretched ellipses
- [ ] Stroke weight is even all the way around the shape
- [ ] At rest the outline is faint; on hover it lights to the neon accent — compare against `reference/Desktop 2 - Outline Accent Color.jpg`
- [ ] The media is clipped to the same notched silhouette — it does not spill past the outline

### Core behavior — title in the notch
- [ ] The product title sits in the bottom-right notch and never overlaps the outline stroke
- [ ] A title ending in a 4-digit year renders the year in the neon accent and the rest in white (e.g. "Dark Glitter **2025**")
- [ ] A title with **no** trailing year renders entirely in white, with no leftover gap or stray space
- [ ] **Assess truncation with the real helmet product titles** — note here how badly they clip, since this drives the deferred decision on whether to widen the notch

### Core behavior — hover reveal
- [ ] Hovering a card sweeps in the second product image from the top behind a curved edge; compare mid-transition against `reference/Desktop 4 - Elliptical reveal.jpg`
- [ ] The completed reveal fills the whole card shape edge-to-edge; compare against the hovered card in `reference/Desktop 3 - Secondary Lifestyle Image .jpg`
- [ ] Moving the cursor away reverses the transition at the same pace
- [ ] The transition feels premium and unhurried, not snappy
- [ ] Rapidly hovering on and off several cards leaves no card stuck mid-transition

### Core behavior — links
- [ ] Clicking anywhere on a card opens the correct product page
- [ ] Tapping anywhere on a card on mobile opens the correct product page

### Filtering, sorting, pagination
- [ ] The filter drawer opens and lists the expected filters
- [ ] Applying a filter re-renders the grid in place with no full page reload and a clean console
- [ ] The product count updates after filtering
- [ ] The stagger re-applies correctly to the newly rendered product set
- [ ] Hover reveal still works on cards rendered after filtering
- [ ] Sorting changes the product order and the grid re-renders correctly
- [ ] Clearing all filters restores the full grid
- [ ] A filter combination returning **zero results** shows the empty state — and does **not** throw a console error
- [ ] Setting products per page below the collection size renders pagination
- [ ] Page 2 renders correctly with the stagger and hover intact
- [ ] Filtering while on page 2 behaves sensibly
- [ ] Browser back/forward after filtering restores the expected grid state

### Edge cases
- [ ] A product with **no second image** shows no hover reveal, no layout shift, no console error
- [ ] A product with **no image at all** shows the placeholder, clipped to the same notched silhouette
- [ ] A very long product title clamps to one line with an ellipsis — it does not wrap or overflow the notch
- [ ] An empty collection (or one filtered to zero) shows Dawn's empty-state message with a working "use fewer filters" link
- [ ] A collection with fewer than 4 products renders without breaking (a ragged partial row is acceptable)
- [ ] The loading state is visible while filters are being applied

### Mobile / responsive
- [ ] No horizontal scrolling at 375px width
- [ ] No horizontal scrolling at 750px, the breakpoint boundary
- [ ] Layout transitions cleanly across 749px → 750px with no jump or overlap
- [ ] The notch and title remain legible at the smaller mobile card size
- [ ] Section padding is visibly tighter on mobile (the 0.75 multiplier)
- [ ] On a real touch device, no hover state fires on tap

### Performance
- [ ] In DevTools Network, on a mobile viewport, confirm the **second images are not being downloaded** (filter by Img, reload, check)
- [ ] Images below the fold are lazy-loaded
- [ ] Hovering multiple cards in sequence stays smooth — no jank or dropped frames

### Accessibility
- [ ] Tabbing moves through the cards in visual reading order
- [ ] A focused card shows a clearly visible accent outline — obvious enough to locate at a glance
- [ ] Enter on a focused card opens the product page
- [ ] Each card announces one clear accessible name — not a duplicated image alt plus title
- [ ] With `prefers-reduced-motion: reduce` enabled in the OS, there is no clip-path animation and nothing is broken
- [ ] The focus outline is visible against the dark background at normal zoom

### Theme customizer
- [ ] Changing **products per page** updates the grid and pagination in the preview
- [ ] The range is 4–24 in steps of 4, defaulting to 12
- [ ] Changing the **colour scheme** updates background, outline and accent consistently
- [ ] Toggling **enable filtering** off hides the filters without breaking sorting
- [ ] Toggling **enable sorting** off hides sorting without breaking filters
- [ ] Toggling **both** off removes the facets area with no console error
- [ ] Padding top/bottom sliders visibly change section spacing
- [ ] All setting labels render as real text — no raw `t:sections.modern-grid...` keys visible
- [ ] The section can be removed and re-added from the customizer

## Previous Rounds

_Empty — no rounds completed yet._

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# OUTPUT-qa-debugging.md — v1.0

# AI Shopify Developer Bootcamp

# by Coding with Jan

# https://codingwithjan.com

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
