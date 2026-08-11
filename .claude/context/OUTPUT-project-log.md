[Do not write this manually. AI maintains this file automatically after every meaningful action.]

This is the project's persistent memory. AI reads it at the start of every session to restore context. It will contain:

- **Timestamped entries** — What was done and when
- **Decisions made** — What was decided and why, including alternatives that were considered
- **Architectural choices** — Technical decisions that affect the project long-term
- **Risks & open questions** — Things to watch out for in future development

## 2026-08-06 — Ran onboard-theme skill

**What happened:** Generated `.claude/context/OUTPUT-initial-theme-analysis.md`. Confirmed the theme is stock **Dawn v15.4.1** (Shopify) — no custom sections/snippets/assets exist yet; all customization to date is content-only (hero copy, branding, images, already committed). Read `base.css`, `layout/theme.liquid`, ~4 section files in depth, and grepped across all 54 sections for common patterns.

**Key findings worth remembering:**
- Breakpoints: `750px` and `990px` only.
- Section padding pattern uses a **`0.75`** mobile multiplier (not the `0.5` shown as an illustrative example in CLAUDE.md) — 32/54 sections follow this exact pattern.
- ~35 existing web components already registered in `global.js` and friends — check this list before building anything new.
- No third-party JS libraries loaded.

**Decision:** No corrective action needed — theme is clean stock Dawn, safe foundation for feature work.

## 2026-08-06 — Verified local repo ↔ dev store connection

**What happened:** Investigated whether this repo was connected to the Shopify dev store (`bike-shack-ai-9qf5lgbt.myshopify.com`). No `.shopify/` link or CLI session existed yet. Walked through `shopify auth login` → store access fix (wrong store name first attempt) → `shopify theme pull --live --nodelete --store bike-shack-ai-9qf5lgbt.myshopify.com`. Pull reported success but produced zero file changes.

**Finding:** Confirmed via grep that the live theme's current content (hero copy, "Bike Shack" branding, testimonials, images) already exists in this repo, committed back in `a4ade61 "initial theme setup"`. So the dev-store edits were already pulled/saved into the repo previously — local and remote are in sync, not broken.

**Decision:** No corrective action needed. Established that `--store` must be passed explicitly on every `theme pull`/`push` until a persistent CLI project link exists (no `.shopify/project.json` currently — pull doesn't appear to create one; only `theme dev` might).

**Risk flagged to user:** The theme being edited directly (`1-bike-shack-ai-theme`) is the store's **live/published** theme. This project's own CLAUDE.md non-negotiables list "Never edit the live/published theme" — recommended workflow going forward is to duplicate it into an unpublished/dev theme for future changes, then push to live deliberately. Low stakes for now (personal dev store, no real customers), but worth adopting before doing real client work.

**Resolved (same day):** User duplicated the live theme into `1-bike-shack-ai-theme-copy` — **since renamed to `1-bike-shack-ai-theme-2026-08-07`** — (`#154833191106`, role `unpublished`). All future feature work (starting with "Formula One Grid") should target this theme via `--theme 154833191106` on `shopify theme push`/`pull`/`dev`, not the live theme (`#154044203202`).

**Identify themes by ID, not name:** the numeric ID is assigned at creation and never changes; the name is only an admin display label, so it can be renamed at any time without breaking CLI flags or preview URLs. Where the two disagree in this log, trust the ID.

## 2026-08-06 — Scoped "custom-modern-grid" feature (Phase 1 complete)

**What happened:** Ran `/start-feature` then `/scope-feature` for a rebuilt collection-page product grid modelled on landonorris.com. Branch `feature/custom-modern-grid`, folder `.claude/features/feature-custom-modern-grid/`. Extended Brief written; not yet planned or built.

**Approach chosen:** New custom section (`section-modern-grid.liquid` + CSS + JS) on a **new dedicated template** `collection.modern-grid.json`, assigned to the helmets collection only. Rejected editing `main-collection-product-grid.liquid` / `card-product.liquid` — ripple risk across search, homepage and related products. Feature reverts by unassigning one template.

**Findings worth remembering beyond this feature:**
- **`scheme-1` already contains the brand neon:** background `#1f1f21`, button `#e3fc02`. Dawn emits colours as RGB triplets, so accents are `rgb(var(--color-button))`. No raw colour pickers were needed anywhere — reuse this before ever adding a colour setting.
- **`facets.js` needs only three DOM hooks** to keep filtering/sorting alive in a *custom* section: `#ProductGridContainer`, an inner `.collection` wrapper, and `#product-grid[data-id]`. Means custom grids don't have to sacrifice facets.
- **`assets/mask-arch.svg` is the theme's precedent for SVG clip-path shapes** (`clipPathUnits="objectBoundingBox"` + `transform="scale(0.01,0.01)"`), and `component-card.css` lines 555–562 already animate `clip-path` to an `ellipse()` behind a `prefers-reduced-motion` guard. Custom masked/animated shapes should extend these, not reinvent them.
- **Conflict to remember:** Dawn's `animate--slide-in` scroll-reveal animates `transform: translateY()`. Any layout that also uses `translateY()` (like a staggered grid) will fight it. Pick one.

**Accepted trade-offs:** No price and no sold-out indicator on the cards (client prioritised minimalism matching approved screenshots) — availability and price are only discoverable on the product page. No scroll-reveal animation on this grid. Hover-only lifestyle imagery is invisible to touch users.

**Open questions (non-blocking):** expected size of the helmet range — layout degrades past ~24 products; whether lifestyle photography is a key selling point, since touch users never see it.

**To validate at planning time:** whether `"enabled_on": {"templates": ["collection"]}` coexists cleanly with `presets` in section schema. This deviates from the project default that sections be usable everywhere — justified here because the section infers its collection and can't work off a collection template. → **Resolved 2026-08-07, see below.**

## 2026-08-07 — Planned "custom-modern-grid" implementation (Phase 2 complete)

**What happened:** Ran `/plan-feature-implemenation`. Wrote `OUTPUT-implementation-plan.md` (9 build steps) and `OUTPUT-qa-debugging.md` (Round 1) in `.claude/features/feature-custom-modern-grid/`. Verified every integration point against the actual code and all six reference screenshots — no code written yet.

**Resolved the open question from scoping:** `enabled_on` and `presets` **do** coexist. `sections/email-signup-banner.liquid:392` pairs `presets` with `"enabled_on": {"templates": ["password"]}`. Still unverified: whether `templates: ["collection"]` matches a *suffixed* template (`collection.modern-grid`). Expected to, since `enabled_on` matches template type — Build Step 1's verify catches it, fallback is dropping `enabled_on`.

**Decisions changed from the scoped spec:**
- **No `assets/modern-grid.js`.** Every behaviour is CSS or Liquid: hover reveal (`:hover`), focus ring (`:focus-visible`), stagger (`nth-child`), filtering (Dawn's `facets.js`), year accent (Liquid `remove_last`). Shipping an empty web component would be pure overhead. Confirmed with the user.
- **Stagger is 36%, not ~50%.** Measured from `Desktop 1 - Grid.jpg` (card ≈471px, offset ≈168px). Brief's "about half a card" was an estimate.
- **Stagger must use `translateY` + a `margin-bottom` compensation on the grid**, not padding offsetting. Reference row pitch is `card + gap` with rows genuinely overlapping; padding would inflate it to `card + offset + gap`.

**Findings worth remembering beyond this feature:**
- **`facets.js` has no null guards** on its three hooks (`#ProductGridContainer` L83, `.collection` L41, `#product-grid[data-id]` L248) — a missing hook *throws*, it does not degrade. Critically, they must exist in the **empty state** too, which is why Dawn puts `id="product-grid" data-id` on the empty-state div. Any future custom grid must replicate this.
- **Dawn's `.grid` is flexbox with percentage widths**, not CSS Grid, despite the name (`base.css:879`). Don't assume grid semantics when reusing its classes.
- `--duration-long` is 500ms (`base.css:584`).
- **The notch in the reference silhouette is bottom-*right***, not bottom-left: the path's right-side bottom edge sits at 90.6% height while the left runs to 99.9%, so a tab extends down on the left and the title occupies the carved space to its right.

**Risk flagged, decision deferred by agreement:** staying clear of the notch diagonal leaves the title only **~34% of card width**. Fine for the reference's one-word labels, bad for real titles like "Fox Proframe RS Full Face Helmet". Build Step 5 with the supplied path as-is, assess against the real catalogue, then decide whether to widen the notch by moving the diagonal (two numbers in the path, preserving the silhouette language).

**Also load-bearing:** the card's `aspect-ratio: 407 / 411` must not be removed or exposed as a setting — `preserveAspectRatio="none"` would distort the 7.5-unit corner radii into visible ellipses at any other ratio.

## 2026-08-07 — Built "custom-modern-grid" (build steps 1–8, QA round 1 done)

**What happened:** Built the feature across four commits (`83c802f`, `f3c05b6`, `d11662f`, `5797475`). New files: `sections/section-modern-grid.liquid`, `assets/section-modern-grid.css`, `templates/collection.modern-grid.json`; `locales/en.default.schema.json` gained two keys. No base theme file was modified. QA round 1 raised one failure (title truncation), now fixed; round 2 is open.

**Resolved from planning:** `enabled_on: {"templates": ["collection"]}` **does** match a suffixed template (`collection.modern-grid`) — verified by rendering, not assumed. Precedent that `enabled_on` and `presets` coexist is `email-signup-banner.liquid:392`.

**Decisions changed during the build:**
- **No `assets/modern-grid.js`.** Every behaviour is CSS or Liquid. An empty web component would be pure overhead.
- **Four columns from 990px, not 750px.** Deliberate deviation from Dawn, which switches at 750. Dawn can afford it because its card titles wrap *below* the card; ours sits in a fixed-width notch, and 750–990 gives 132–193px cards where even two-word titles clip. 990 is already a theme breakpoint, so no new one was added. **The stagger must stay tied to this breakpoint** — `nth-child(4n)` only means "columns 2 and 4" when there are four.
- **Notch widened from 35% to 51% of card width** (`H263.329` → `H197.329`). This was the deferred title-width decision; measurement showed clipping at every 4-col viewport below ~1250px. Only the absolute `H` changed — everything after it in the path is relative, so radii and the diagonal angle are preserved.
- **Reused Dawn's `t:` keys** for every setting that already exists in `main-collection-product-grid`. Those are translated into all 50 locales; minting our own took theme check from 2 → 241 errors, reuse brought it to 40. **General lesson: prefer an existing Dawn locale key over a new one — a new key costs ~20 missing-translation errors.**
- **Vertical filter layout dropped**; only horizontal and drawer are offered, since a sidebar narrows the grid and breaks the near-square card ratio.

**Findings worth remembering beyond this feature:**
- **`facets.js` has no null guards** on `#ProductGridContainer` (L83), `.collection` (L41) or `#product-grid[data-id]` (L248) — a missing hook *throws*. They must exist in the **empty state** too. Verified by filtering to zero results and back.
- **Definitions referenced by `clip-path: url(#…)` must live outside `#ProductGridContainer`**, because `facets.js` replaces that element's innerHTML. Verified surviving a filter round-trip.
- **Don't share a stretched SVG outline via `<symbol>`/`<use>`** — `preserveAspectRatio="none"` does not inherit reliably through a `use`. Inline the path per card; it gzips away.
- **Dawn's `.grid` is flexbox with percentage widths**, not CSS Grid, despite the name (`base.css:879`). Its base `.grid__item` is already 25%, which is why Dawn shows four columns from 750 up.
- `--duration-long` is 500ms (`base.css:584`). Root font-size is 62.5%, so 1rem ≈ 10px.
- **Measuring a transitioned property synchronously returns the start value** — cost me a false "the loading state is broken" before I re-measured. Wait a frame.

**Risk flagged to user:** none of the four `bike-helmets` products has a second image, so the hover reveal — the feature's headline effect — cannot fire on the real collection until lifestyle shots are uploaded as image 2.

**Open question carried forward:** the grid gap uses Dawn's 40px spacing variables, but the reference's gaps are roughly 3.6% of card width versus ~12% here — the reference grid is visibly denser. Left on theme convention deliberately; tunable via `--modern-grid-gap`. **→ Resolved 2026-08-07, see below.**

## 2026-08-07 — "custom-modern-grid" QA passed, feature complete

**What happened:** QA round 2 passed. Two rounds total, two real defects found and fixed, both by measurement rather than inspection.

**Defects QA caught:**
1. **Title truncation** at every 4-column viewport below ~1250px — the notch is a percentage of the card while the type is fixed. Fixed by widening the notch to 51% and moving the 4-column breakpoint to 990px (`5797475`).
2. **Mobile downloaded the hover image it can never display** — three images, ~190KB at 390px. `loading="lazy"` is not sufficient when an image is laid out at full size and hidden only by `clip-path`, which is a paint operation the lazy-loading heuristic does not account for. Fixed with `<picture>` + a `<source media="(hover: hover)">` and an inline 1×1 GIF fallback (`b447e41`). **Worth remembering for any future hover-image pattern.**

**The blocker that was not a code problem:** the hover reveal appeared dead because `bike-helmets` contained four single-image Dawn sample products (`copy-of-blue-helmet` and friends) while the catalogue held twelve real helmets — Camo, Dragon, Flames, Galaxy, Horizon, Military, MRBeast, Neon, Skull Racer, Spartan, Sunset, Techno — each with a second image and short one-word titles matching the reference. Resolved by fixing collection membership. **Lesson: check whether a collection actually contains the intended products before treating missing content as a content-creation task.**

**Verified end-to-end:** filtering, sorting, pagination, zero-result empty state *and recovery from it*, back/forward, the year accent on "Spartan 2026", and accessibility. Chrome's accname inserts a word space between blockified flex items, so `<span>Spartan</span><span>2026</span>` correctly announces as "Spartan 2026" — no markup workaround needed.

**Accepted trade-offs:** no price or sold-out indicator; hover invisible on touch; no scroll-reveal on grid items; grid gap left on Dawn's 40px rather than the reference's tighter ~3.6%.

**Outstanding at go-live:** two touch-device checks (no physical device available), and assigning `collection.modern-grid` to the collection — impossible until the dev theme is published, because the admin's template selector reads from the *published* theme.

**Still true and load-bearing:** the card's `aspect-ratio: 407 / 411`; the stagger's `nth-child(4n)` staying tied to the 990px four-column breakpoint; and the clip-path defs living outside `#ProductGridContainer`.

## 2026-08-07 — `custom-modern-grid` merged to `main`

**What happened:** Merged `feature/custom-modern-grid` into `main` with `--no-ff` and pushed both branches to `origin`. Feature branch kept, not deleted.

**Decision — `--no-ff` over fast-forward:** the merge was a clean fast-forward, but a merge commit keeps the thirteen feature commits grouped under one revertable parent. On a theme repo that maps to a live storefront, being able to back a whole feature out with a single `git revert -m 1` is worth the extra commit.

**Important distinction, easy to get wrong later:** this repo has **no GitHub↔Shopify theme connection**. Pushing to `main` is version control only — it does not deploy. Code reaches the store exclusively via `shopify theme push --theme <id>`. Nothing a shopper sees changed as a result of this merge.

**Still outstanding to actually go live** (unchanged by the merge, and each one is the user's call):
1. ~~Confirm the dev theme `#154833191106` holds the final merged code.~~ **Verified same day, no push needed** — pulled the theme to a scratch dir and diffed: all theme files match the repo byte-for-byte, including `section-modern-grid.liquid`, `section-modern-grid.css` and `collection.modern-grid.json`. The `theme dev` session had already synced everything.
2. Publish that theme. Only then does the admin's template selector offer `collection.modern-grid`, because it reads from the *published* theme.
3. Assign the template to the `bike-helmets` collection in admin.

**Method worth reusing before any `theme push`:** pull the target theme into a scratch dir and diff it against the repo first. A blind `theme push` overwrites `config/settings_data.json` and template JSON, silently discarding any theme-editor changes made on that theme. Note when diffing that remote copies carry an auto-generated comment header and are pretty-printed while the repo stores minified JSON — compare *parsed* JSON, not raw text, or every JSON file reads as a false positive.

**Went live 2026-08-07:** user renamed `#154833191106` to `1-bike-shack-ai-theme-2026-08-07` and published it. **`#154833191106` is now the LIVE theme — stop targeting it with `theme push`/`dev`.** The previous live theme `#154044203202` is unpublished and is the rollback. Preview work now goes through the CLI development theme (`#154864844994`, created by a bare `shopify theme dev` with no `--theme` flag), which never touches the live theme.

**Risk to watch:** step 2 publishes over the current live theme (`#154044203202`). That is the "never edit the live/published theme" line, so it needs deliberate approval each time — and the live theme should stay recoverable (it is still its own unpublished-able theme record, so rollback is a re-publish, not a restore).

## 2026-08-07 — Modern grid: tightened the card gap to match the reference

**What happened:** Reopened the carried-forward gap question. Re-measured both approved references instead of trusting the earlier estimate: desktop is 16px gutters on 477px cards (**3.35%** of card width), mobile 14px on 182px cards (**7.70%**). Against our 1600px page width both resolve to ~14px, so `--modern-grid-gap` is now a flat `14px` and the mobile-halving override at 750px is deleted as redundant.

**Decision — decoupled from Dawn's `--grid-*-horizontal-spacing`:** the notched silhouette only reads as one connected system when cards nearly touch; at Dawn's 40px (10.8% here, ~3x the reference) they float as separate tiles. Density is part of this section's design, not a theme-wide convention, so following the theme's grid-spacing slider would actively break it. Trade-off accepted: changing "grid spacing" in theme settings no longer affects this section.

**Decision — no schema setting for the gap.** CLAUDE.md's schema philosophy is CMS-not-Webflow; a gap slider is exactly the pixel-level design control to avoid. It stays a single CSS custom property, which is also the stagger's input, so the two cannot drift.

**Why one value across breakpoints:** the reference's desktop and mobile gaps differ in *ratio* (3.35% vs 7.70%) but land on nearly the same absolute pixel value, because the mobile cards are proportionally much smaller. One constant is simpler than two and lands within ~0.4pp of both references.


## 2026-08-07 — Modern grid: card focus indicator fixed; Safari Tab behaviour explained

**Reported:** "cannot reach the cards via keyboard" while previewing in Safari.

**Not a code bug — Safari's default.** macOS Safari excludes *links* from the Tab sequence unless "Press Tab to highlight each item on a webpage" (Safari → Settings → Advanced) is enabled; only form controls get focus. The cards are `<a href>` and are correctly focusable — verified in Chrome via DevTools that a real Tab press lands on the first card (position 22 of 51 focusable elements) and `:focus-visible` matches. **`Option+Tab` is the Safari modifier that includes links.** Screen readers are unaffected: VoiceOver navigates with VO keys, not Tab. **Check the browser before treating "keyboard can't reach it" as a defect** — this will come up again on every link-based component.

**Two real defects found while investigating, both now fixed:**
1. **A rectangular focus ring around a notched card.** Dawn's `*:focus-visible` (`base.css:718`) sets `outline` *and* `box-shadow`; the section suppressed only `outline`, so the box-shadow kept painting a rectangle that ignored the silhouette. **Suppressing Dawn's focus ring means killing both properties, not just `outline`.**
2. **Focus was pixel-identical to hover, at 1.5px.** Both merely recoloured the stroke. Focus now thickens it to 3px — 1.5px is under the 2px perimeter WCAG 2.2 SC 2.4.11 asks for, and the neon on the dark card was already far past the 3:1 contrast minimum, so thickness was the only failing dimension.

**Note on the outline SVG:** the path carries `vector-effect="non-scaling-stroke"`, so `stroke-width` is in real screen pixels despite the `preserveAspectRatio="none"` viewBox scale. Authored px = rendered px.

**Theme state:** work now targets `Copy of 1-bike-shack-ai-theme-2026-08-07` (**`#154876543170`**, unpublished), duplicated from the live theme. Live remains `#154833191106` — do not push to it.


## 2026-08-07 — Theme naming convention adopted

**Convention: `YYYY-MM-DD-<feature-slug>`**, matching the git branch that produced it.

| Theme | ID | Contains |
|---|---|---|
| `2026-08-07-modern-grid` | `#154833191106` | original custom-modern-grid feature |
| `2026-08-07-grid-gap-a11y` | `#154876543170` | + 14px gap, focus indicator fixes |

**Why:** the previous `1-bike-shack-ai-theme-<date>` scheme collided the first time two themes were cut on the same day, and the name said *when* but not *what*. Date-first preserves chronological sorting; the slug traces the theme back to its branch. Dropped the `1-bike-shack-ai-theme` prefix as redundant — every theme in the library belongs to this store.

**Do not encode role in the name** (no "LIVE", no "copy"). Shopify already shows `[live]` / `[unpublished]` badges, and the live role moves between theme records on every publish, so a role in the name goes stale immediately. Same reason the date must mean "when this theme was cut", not "when it was last touched".

**`shopify theme rename -t <id> -n <name> -s <store>`** does this from the CLI. Renaming is metadata only — not code, not shopper-visible, fully reversible, safe on the live theme. **Theme IDs never change**, so renames break nothing.


## 2026-08-11 — Template attribution moved out of `.claude/` and into the README

**What happened:** Every file under `.claude/` that came from the third-party Shopify development framework carried the same five-line branded footer — the framework's name, author, and marketing URL — repeated across 12 files. Removed the three branded lines from all of them. Kept the `# <filename> — v1.0` banner: that's version metadata, not attribution.

**Why it mattered:** this repo is shown as portfolio work, and another vendor's marketing footer in every workflow file reads as a bought template rather than a build.

**Decision — relocate the credit, don't delete it.** The skills, the `_template` folder, and most of `.claude/CLAUDE.md` are substantively someone else's authoring (~1,100 lines) and are distinctive enough to be recognized. Silently stripping the credit and presenting the repo as self-directed would be the worse failure mode of the two. So a single line in `README.md` now states what was adapted and what is original. **Alternative rejected:** removing attribution outright.

**Boundary worth keeping straight:** the theme code (`sections/`, `assets/`, `snippets/`) and every feature output under `.claude/features/` are original. Only the workflow scaffolding is adapted. The `feature-custom-modern-grid/` files carried the footer purely because they were copied from `_template`.

**Note:** `~/ai-os` still carries the same attribution in several READMEs. Left intact deliberately — that repo is local-only and never pushed, so it isn't a portfolio surface.


# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

# OUTPUT-project-log.md — v1.0

# ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
