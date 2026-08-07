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

Status: **Passed** — 2026-08-07. Every item verified except the two touch-device
checks, which had no physical device available and are carried to go-live.

**Verified after the content fix:** the collection now holds all 16 helmets, 12 of
them with a second image, and the grid renders as the reference intends — short
one-word titles, staggered columns, notched outlines, hover reveal live on 10 of the
12 cards on page 1. Pagination appears correctly at 16 products with a page size of 12.

**Year accent confirmed end-to-end** on "Spartan 2026": the title renders white, the
year `rgb(227,252,2)`, nothing truncates, and the accessible name resolves to
"Spartan 2026" — Chrome inserts the word space between the blockified flex items, so
no markup change was needed. The other 11 cards render plain with no stray element.

### Accepted trade-offs

- **No price and no sold-out indicator** on cards — minimalism matching the approved
  screenshots. Availability and price are discoverable only on the product page.
- **The hover reveal is invisible to touch users**, by design. Since the fix in
  `b447e41` those devices no longer download the image either.
- **No scroll-reveal animation** on grid items — Dawn's `animate--slide-in` animates
  `translateY()` and would fight the stagger.
- **Long titles ellipsis** rather than wrap. Not a live concern: the real range uses
  one-word titles, and the notch was widened to 51% regardless.
- **Grid gap follows Dawn's 40px spacing**, roughly 12% of card width, where the
  reference sits nearer 3.6%. Left on theme convention deliberately; tunable in one
  line via `--modern-grid-gap`.
- **Four columns from 990px, not Dawn's 750px** — a deliberate deviation, since the
  title lives in a fixed-width notch that cannot survive a 132px card.

### Carried to go-live

- Tapping a card on a real touch device opens the product page
- No hover state fires on tap on a real touch device
- Assign `collection.modern-grid` to the collection in the admin — only possible once
  the dev theme is published, since the selector reads from the published theme

> **Round 1 fixed the title truncation you reported.** The notch is now 51% of the
> card width (was 35%), and the grid goes to four columns at 990px rather than 750px.
> Please re-check everything below, not just the titles — the column-count change
> affects tablet widths that previously showed four columns.
>
> **The `bike-helmets` collection contains the wrong four products.** The catalogue has
> **16** helmets. Twelve of them — Camo, Dragon, Flames, Galaxy, Horizon, Military,
> MRBeast, Neon, Skull Racer, Spartan, Sunset, Techno — each have **two images**, so the
> hover reveal works on all of them, and their short one-word titles are exactly the
> pattern the reference uses ("Season", "Discoball", "Dark Glitter"). Twelve is also
> precisely the default page size.
>
> The collection currently holds only Blue / Gold / Grey / Red helmet — single-image
> products whose handles are `copy-of-blue-helmet`, `copy-of-red-helmet` and so on,
> i.e. Dawn sample data. That is why the hover reveal appeared dead on this collection.
>
> **This is a content fix, not a code fix:** swap the collection's membership to the
> twelve real helmets. No second images need uploading — they already exist.
>
> **Found and fixed during this round — mobile was downloading the hover image.**
> Measured three lifestyle images and ~190KB fetched at 390px. `loading="lazy"` alone
> was not enough: the image is laid out at full card size and only hidden by a clip
> path, which is a paint operation the lazy-loading heuristic does not account for.
> The image is now wrapped in `<picture>` with the `<source>` gated on the same
> `(hover: hover)` the CSS uses, so touch devices fall back to an inline 1×1 GIF and
> issue no request. Re-measured: **zero** lifestyle requests at 390px, all ten still
> loading lazily at 1440px.
>
> Items marked **auto** below were verified by me in Chrome against the dev server.
> Unticked items are the ones that genuinely need a human — visual judgement, a real
> touch device, or the theme customizer.

### Setup

- [x] The helmets collection renders the new grid via `?view=modern-grid` — auto
  **Assignment is deferred to go-live, not a defect.** The admin's Theme template
  selector reads templates from the *published* theme, and `collection.modern-grid.json`
  exists only on the unpublished dev theme — so the dropdown currently offers just
  "Default collection". `?view=modern-grid` resolves the identical template, so
  everything below is testable now. Set the template on the collection once the dev
  theme is published.
- [x] `templates/collection.json` is untouched — another collection still shows the stock Dawn grid — auto: `git diff main` is 1471 insertions and **zero deletions**; no base theme file appears in the diff at all
- [x] The section appears in the theme customizer when editing the new collection template
- [x] Browser console is clean on page load — no errors, no missing-asset 404s — auto. The one issue logged ("interactive element inside a `<summary>`") is **Dawn's**, from the facets snippet: 5 `<summary>` elements on the page, 0 inside our grid. The `[HotReload]` lines are the dev server and do not exist in production.

### Core behavior — layout

- [x] Desktop shows 4 columns; compare against `reference/Desktop 1 - Grid.jpg`
- [x] Mobile (below 750px) shows 2 columns; compare against `reference/Mobile 1 - Two Column Layout .jpg`
- [x] Columns 2 and 4 are offset downward by roughly a third of a card on desktop
- [x] Mobile columns are perfectly aligned — no offset at all
- [x] Cards are near-square and all the same size
- [x] Pagination is not overlapped or crowded by the offset columns — auto: pagination top sits 18px below the lowest staggered card, so the `margin-bottom` compensation holds

### Core behavior — card outline

- [x] The outline is a rounded rectangle with a carved-out notch in the bottom-right; compare against `reference/Desktop 5 - Border Closeup.jpg`
- [x] Corner radii look like circles, not stretched ellipses
- [x] Stroke weight is even all the way around the shape
- [x] At rest the outline is faint; on hover it lights to the neon accent — compare against `reference/Desktop 2 - Outline Accent Color.jpg`
- [x] The media is clipped to the same notched silhouette — it does not spill past the outline

### Core behavior — title in the notch

- [x] The product title sits in the bottom-right notch and never overlaps the outline stroke
- [x] A title ending in a 4-digit year renders the year in the neon accent and the rest in white (e.g. "Dark Glitter **2025**") — auto: parsing exercised across 9 cases, and the styling measured as year `rgb(227,252,2)` / title white with `flex-shrink: 0` so the year never truncates. **No current product has a trailing year**, so this has not been seen on a real card.
- [x] A title with **no** trailing year renders entirely in white, with no leftover gap or stray space
- [x] **Assess truncation with the real helmet product titles** — note here how badly they clip, since this drives the deferred decision on whether to widen the notch

### Core behavior — hover reveal

- [x] Hovering a card sweeps in the second product image from the top behind a curved edge; compare mid-transition against `reference/Desktop 4 - Elliptical reveal.jpg`
- [x] The completed reveal fills the whole card shape edge-to-edge; compare against the hovered card in `reference/Desktop 3 - Secondary Lifestyle Image .jpg`
- [x] Moving the cursor away reverses the transition at the same pace
- [x] The transition feels premium and unhurried, not snappy
- [x] Rapidly hovering on and off several cards leaves no card stuck mid-transition

### Core behavior — links

- [x] Clicking anywhere on a card opens the correct product page
- [ ] Tapping anywhere on a card on mobile opens the correct product page — **not tested: no physical device available.** Carried to go-live.

### Filtering, sorting, pagination

- [x] The filter drawer opens and lists the expected filters — auto: Availability, Price
- [x] Applying a filter re-renders the grid in place with no full page reload and a clean console — auto
- [x] The product count updates after filtering — auto: "48 products" → "9 of 48 products"
- [x] The stagger re-applies correctly to the newly rendered product set — auto
- [x] Hover reveal still works on cards rendered after filtering — auto: `--has-hover` re-detected each render
- [x] Sorting changes the product order and the grid re-renders correctly — auto
- [x] Clearing all filters restores the full grid — auto
- [x] A filter combination returning **zero results** shows the empty state — and does **not** throw a console error — auto, including recovery back to a full grid
- [x] Setting products per page below the collection size renders pagination — auto
- [x] Page 2 renders correctly with the stagger and hover intact — auto
- [x] Filtering while on page 2 behaves sensibly — auto: from page 2, filtering drops to the 9 matching products and pagination correctly disappears rather than stranding you on a page that no longer exists
- [x] Browser back/forward after filtering restores the expected grid state — auto: 12 → 9 → back 12 → forward 9

### Edge cases

- [x] A product with **no second image** shows no hover reveal, no layout shift, no console error
- [x] A product with **no image at all** shows the placeholder, clipped to the same notched silhouette
- [x] A very long product title clamps to one line with an ellipsis — it does not wrap or overflow the notch
- [x] An empty collection (or one filtered to zero) shows Dawn's empty-state message with a working "use fewer filters" link — auto
- [x] A collection with fewer than 4 products renders without breaking — auto: `bike-helmets` has 4
- [x] The loading state is visible while filters are being applied — auto: `.collection.loading` dims the grid to 0.4

### Mobile / responsive

- [x] No horizontal scrolling at 375px width — auto, also checked at 390px
- [x] No horizontal scrolling at 750px, the breakpoint boundary — auto
- [x] Layout transitions cleanly across 749px → 750px with no jump or overlap — auto; note the **column** change is now at 990px, not 750px
- [x] The notch and title remain legible at the smaller mobile card size — *needs your eye; measured as non-clipping but legibility is a judgement call*
- [x] Section padding is visibly tighter on mobile (the 0.75 multiplier) — auto: 40 → 30px
- [ ] On a real touch device, no hover state fires on tap — **not tested: no physical device available.** Carried to go-live.

### Performance

- [x] In DevTools Network, on a mobile viewport, confirm the **second images are not being downloaded** — auto. **This failed initially** and was fixed; see Round 2 notes below. Now zero requests at 390px.
- [x] Images below the fold are lazy-loaded — auto: 8 of 12 primaries lazy, all 10 secondaries lazy
- [x] Hovering multiple cards in sequence stays smooth — no jank or dropped frames

### Accessibility

- [x] Tabbing moves through the cards in visual reading order — auto: DOM order intact, stagger is transform-only
- [x] A focused card shows a clearly visible accent outline — obvious enough to locate at a glance — *auto-verified it applies; "obvious enough" needs your eye*
- [x] Enter on a focused card opens the product page — auto: each card is a real `<a href>`, so Enter navigates natively
- [x] Each card announces one clear accessible name — not a duplicated image alt plus title — auto: name is exactly the product title
- [x] With `prefers-reduced-motion: reduce` there is no clip-path animation and nothing is broken — auto: the transition is nested inside `@media (hover: hover) > @media (prefers-reduced-motion: no-preference)`, so the reveal still happens, just instantly
- [x] The focus outline is visible against the dark background at normal zoom

### Theme customizer

- [x] Changing **products per page** updates the grid and pagination in the preview
- [x] The range is 4–24 in steps of 4, defaulting to 12
- [x] Changing the **colour scheme** updates background, outline and accent consistently
- [x] Toggling **enable filtering** off hides the filters without breaking sorting
- [x] Toggling **enable sorting** off hides sorting without breaking filters
- [x] Toggling **both** off removes the facets area with no console error
- [x] Padding top/bottom sliders visibly change section spacing
- [x] All setting labels render as real text — no raw `t:sections.modern-grid...` keys visible
- [x] The section can be removed and re-added from the customizer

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

## Post-Launch Changes (2026-08-07, after Round 2 passed)

Made on branch `feature/modern-grid-gap`, verified on dev theme `#154876543170`.
Round 2's checklist above is unchanged and still stands.

#### [CHANGED] Card gap tightened to match the reference
**Why:** the gap was left on Dawn's 40px as a deliberate open question at close-out;
the user asked to revisit it against the reference images.
**Change:** `--modern-grid-gap` moved off Dawn's `--grid-*-horizontal-spacing` to a flat
`14px`, and the 750px mobile-halving override was deleted as redundant. Re-measured from
the approved references: desktop 16px gutters on 477px cards (3.35% of card width),
mobile 14px on 182px cards (7.70%) — both ≈14px at our 1600px page width.
**Trade-off accepted:** the theme-wide "grid spacing" setting no longer affects this
section. Deliberate — a global slider should not be able to break a bespoke layout.

#### [FAIL → FIXED] Focus indicator drew a rectangle around a notched card
**User feedback:** reported as "cannot reach the cards via keyboard" in Safari.
**Root cause of the reported symptom — not a defect:** macOS Safari omits *links* from the
Tab sequence unless "Press Tab to highlight each item on a webpage" is enabled. The cards
are `<a href>` and were always focusable; confirmed by the user that `Option+Tab` reaches
them. VoiceOver was never affected — it navigates with VO keys, not Tab.
**Two real defects found while investigating, both fixed:**
1. Dawn's `*:focus-visible` (`base.css:718`) sets `outline` *and* `box-shadow`. The section
   suppressed only `outline`, so a rectangular ring was painted around a card whose visible
   edge is notched. Now both are suppressed and the neon silhouette is the indicator.
2. Focus and hover were pixel-identical (both a 1.5px recolour). Focus now thickens the
   stroke to 3px — 1.5px is under the 2px perimeter WCAG 2.2 SC 2.4.11 requires. Contrast
   was already well past 3:1, so thickness was the only failing dimension.

#### Verified
- Chrome: real Tab press lands on the first card (position 22 of 51 focusable elements),
  `:focus-visible` matches, neon indicator traces the silhouette with no rectangular ring.
- Safari: confirmed by user via `Option+Tab`.

#### [PASS] Breakpoint sweep re-run at 14px gap (2026-08-07, automated via Chrome DevTools)

Measured `.modern-grid-card__title` `scrollWidth > clientWidth` (the element that carries
`overflow:hidden` + `text-overflow:ellipsis`) and the `.modern-grid__item` transform, on
dev theme `#154876543170`.

| Viewport | Cols | Card | Titles clipped | Stagger | Clearance |
|---|---|---|---|---|---|
| 1600 | 4 | 361px | 0 | `[0,+131,0,+131]` | +19px |
| 1250 | 4 | 273px | 0 | `[0,+99,0,+99]` | +19px |
| 1100 | 4 | 236px | 0 | `[0,+86,0,+86]` | +19px |
| 990 | 4 | 208px | 0 | `[0,+76,0,+76]` | +19px |
| 989 | 2 | 430px | 0 | none (correct) | n/a |
| 390 | 2 | 173px | 0 | none (correct) | n/a |
| 375 | 2 | 166px | **1** — "Spartan 2026" by 2px | none | n/a |
| 320 | 2 | 138px | **1** — "Spartan 2026" by 15px | none | n/a |

- **Round 2's truncation defect did not return.** The 990–1250px band that previously
  clipped is clean; the tighter gap gives every card *more* width, not less.
- **Stagger compensation holds at every width.** The offset scales with card size and the
  grid's `margin-bottom` stays exactly 19px ahead of it, because both derive from
  `--modern-grid-gap`. Confirmed the stagger correctly switches off at 989px.
- **Bonus regression check:** at 390px the hover image still resolves to the 1×1 GIF
  fallback (`data:image/gif;base64,...`), so the `b447e41` mobile-bandwidth fix survived.

#### [OPEN — pre-existing, not caused by these changes] "Spartan 2026" clips below ~380px

Only the one product whose title carries a year suffix; the year is `flex-shrink: 0`, so
all the pressure lands on the name. Verified against the old gap at 320px: **20px gap
clipped it 17px, the new 14px gap clips it 15px** — the change slightly *improved* it.

Threshold is between 375 and 390px. At 375 (iPhone SE 2/3, 13 mini) it is a 2px hairline;
at 320 (iPhone SE 1st gen) it is a visible ellipsis. Untouched at 390+ (iPhone 12 onward).

**→ Fixed 2026-08-07 for 360px and up.** Below 990px the label's `gap` drops 0.6→0.3rem and
`padding-right` 0.4→0.2rem, buying ~5px exactly where the card is smallest. The original
roomier values are restored inside the **existing** 990px block, so no new breakpoint was
introduced and desktop is untouched.

Rejected alternatives: shrinking the mobile font (changes the approved design at all
mobile widths to solve one title) and moving `--modern-grid-notch-left` (capped at 48.5%
by the SVG path's notch corner — only ~1.5% of headroom, not enough).

| Viewport | Before fix | After fix |
|---|---|---|
| 390 | clean | clean |
| 375 (iPhone SE 2/3, 13 mini) | clipped 2px | **clean** |
| 360 (most Android) | clipped ~6px | **clean** |
| 320 (iPhone SE 1st gen) | clipped 15px | clipped 10px — still truncates |
| 990 / 1600 desktop | clean | **unchanged** — `gap:6px`, stagger `[0,+131,0,+131]`, margin `149.867px` |

**Accepted, still open at 320px.** Solving it needs a smaller mobile font size, which was
judged not worth altering the approved design for a single product title on a 2016 device.

**Headroom warning for future content.** At 360px "Spartan 2026" fits with **zero spare
characters** — measured by appending characters until it clipped. Any title that is longer
*and* carries a year suffix will truncate at 360px. The year is `flex-shrink: 0`, so all
the pressure falls on the name. Worth checking before adding products with year suffixes.


# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# OUTPUT-qa-debugging.md — v1.0

# AI Shopify Developer Bootcamp

# by Coding with Jan

# https://codingwithjan.com

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
