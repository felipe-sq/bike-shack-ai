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

## Current Round (Round 2)

Status: Testing

> **Round 1 fixed the title truncation you reported.** The notch is now 51% of the
> card width (was 35%), and the grid goes to four columns at 990px rather than 750px.
> Please re-check everything below, not just the titles — the column-count change
> affects tablet widths that previously showed four columns.
>
> **Blocked, needs you:** none of the four products in `bike-helmets` has a second
> image, so the hover reveal cannot fire on that collection at all. The hover items
> below were verified on `/collections/all` instead. To test on the real collection,
> upload a lifestyle shot as image 2 on each helmet.

### Setup

- [ ] The helmets collection is assigned to the **collection.modern-grid** template and renders the new grid
- [ ] `templates/collection.json` is untouched — another collection still shows the stock Dawn grid
- [ ] The section appears in the theme customizer when editing the new collection template
- [ ] Browser console is clean on page load — no errors, no missing-asset 404s

### Core behavior — layout

- [x] Desktop shows 4 columns; compare against `reference/Desktop 1 - Grid.jpg`
- [x] Mobile (below 750px) shows 2 columns; compare against `reference/Mobile 1 - Two Column Layout .jpg`
- [x] Columns 2 and 4 are offset downward by roughly a third of a card on desktop
- [x] Mobile columns are perfectly aligned — no offset at all
- [x] Cards are near-square and all the same size
- [ ] Pagination is not overlapped or crowded by the offset columns

### Core behavior — card outline

- [x] The outline is a rounded rectangle with a carved-out notch in the bottom-right; compare against `reference/Desktop 5 - Border Closeup.jpg`
- [x] Corner radii look like circles, not stretched ellipses
- [x] Stroke weight is even all the way around the shape
- [x] At rest the outline is faint; on hover it lights to the neon accent — compare against `reference/Desktop 2 - Outline Accent Color.jpg`
- [x] The media is clipped to the same notched silhouette — it does not spill past the outline

### Core behavior — title in the notch

- [x] The product title sits in the bottom-right notch and never overlaps the outline stroke
- [ ] A title ending in a 4-digit year renders the year in the neon accent and the rest in white (e.g. "Dark Glitter **2025**")
- [x] A title with **no** trailing year renders entirely in white, with no leftover gap or stray space
- [x] **Assess truncation with the real helmet product titles** — note here how badly they clip, since this drives the deferred decision on whether to widen the notch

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

### Round 1

Status: Failed on one item, fixed. Most items were verified by me in Chrome via the
CLI preview server rather than by the user; those are marked `[PASS·auto]` to
distinguish them from human visual sign-off, which is still outstanding.

#### [FAIL] The product title sits in the bottom-right notch and never overlaps the outline stroke
**User feedback:** "The titles read fine on most browser widths, but I see that they get cut-off (showing '...') at specific widths. On mobile view, titles are fine. On wide desktop view, too."

**Fix:** Measured the actual failure zone in Chrome rather than guessing: the title
clipped at **every four-column viewport below ~1250px**, because the notch is a
percentage of the card while the type is a fixed size. Two changes:

1. **Widened the notch from 35% to 51% of card width.** Every segment after the
   absolute `H` in the outline path is a relative arc or line, so the whole change
   is one number — `H263.329` → `H197.329`. Corner radii and the diagonal angle are
   untouched, so the silhouette language is preserved.
2. **Four columns now start at 990px, not 750px.** Dawn switches at 750 because its
   card titles wrap *below* the card, so a cramped column costs it nothing. Ours
   lives inside a fixed-width notch, and between 750 and 990 the cards are only
   132–193px wide — too narrow for even two-word titles. Two larger cards read
   better there than four cramped ones. 990 is already one of the theme's two
   breakpoints, so no new breakpoint was introduced. The stagger moved with it,
   since `nth-child(4n)` only means "columns 2 and 4" when there are four columns.

Re-measured after the fix: the label is a steady 50% of card width at every size,
and nothing clips at 375, 990, 1280 or 1440.

#### [PASS] The helmets collection is assigned to the collection.modern-grid template and renders the new grid

#### [PASS·auto] Desktop shows 4 columns / mobile shows 2 / mobile columns aligned / cards near-square
Verified at 375 (emulated mobile), 990 and 1440: 2 columns below 990 with no
stagger, 4 above, card ratio 0.99 throughout, no horizontal scroll at any width.

#### [PASS·auto] The outline is a rounded rectangle with a carved notch; corner radii look circular; media clipped to the silhouette
Confirmed at a 1200px card render where the radius is ~22px — the image corners
follow the outline exactly. An earlier apparent square corner was a
screenshot-resolution artifact, not a real defect.

#### [PASS·auto] At rest the outline is faint; on hover it lights to the neon accent
Resting `rgba(255,255,255,0.2)`; hover and focus both resolve to `rgb(227,252,2)`,
which is the `#e3fc02` already in `scheme-1`.

#### [PASS·auto] Hover sweeps the second image in behind a curved edge
Mid-sweep render matches `Desktop 4 - Elliptical reveal.jpg`. Transition is
`clip-path 0.65s cubic-bezier(0.33,0,0.2,1)`. Verified on `/collections/all`.

#### [PASS·auto] Filtering, empty state, and recovery from it
12 → 1 card on a price filter, product count updates, no console errors. A
zero-result filter renders Dawn's empty state and **recovers** back to a full grid —
the specific case that would have thrown had the facets hooks been missing from the
empty branch. The clip path survives `facets.js` replacing `#ProductGridContainer`.

#### [PASS·auto] Pagination pages correctly
12 per page across two pages, correct current-page marker.

#### [PASS·auto] A title with no trailing year renders plain; year accent works
Nine cases exercised directly, including a bare year, a two-digit number, years
outside 1900–2200, and a year that is not the last word — all fall through to a
plain title.

#### [PASS·auto] A product with no second image shows no hover reveal
Two of twelve products on `/collections/all` have no second image; they render with
no hover behaviour and no layout shift. The primary-image fade is gated behind
`--has-hover` so those cards cannot fade to an empty card.

#### [PASS·auto] Accessibility — accessible name, focus ring, tab order
Accessible name is exactly the product title (image `alt` is empty, decorative SVG
is `aria-hidden`). Focus suppresses the browser outline and shows the accent
outline instead. DOM order matches visual order.

#### [PASS·auto] The loading state is visible while filters are applied
`.collection.loading` dims the grid to 0.4. Styled locally rather than by importing
`template-collection.css`.

#### [SKIPPED] Hover reveal on the real helmets collection
None of the four `bike-helmets` products has a second image, so this cannot be
tested there until lifestyle images are uploaded.

#### [SKIPPED] Real touch-device behaviour, theme customizer items, browser back/forward
Not reachable from the automated harness; carried into Round 2 for manual checking.

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# OUTPUT-qa-debugging.md — v1.0

# AI Shopify Developer Bootcamp

# by Coding with Jan

# https://codingwithjan.com

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
