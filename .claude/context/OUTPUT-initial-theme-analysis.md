# Theme Analysis — Dawn (Bike Shack AI)

Generated: 2026-08-06

## Summary

This is **Dawn v15.4.1** by Shopify — the stock reference theme, effectively unmodified at the code level. No custom sections, snippets, or assets exist yet (no files matching the `section-[feature-name].liquid` custom-build pattern from our workflow). All customization so far is **content-only**: hero copy, "Bike Shack" branding/logo, testimonials, and product imagery, entered through the theme editor and already committed to this repo (see `templates/index.json`, `sections/header-group.json`, `config/settings_data.json`). Building on this theme means working entirely within Dawn's existing conventions — nothing to reconcile with prior custom code.

## File Structure Overview

- 54 sections, 37 snippets, 14 templates, 185 asset files, 51 locale files — all stock Dawn filenames (e.g. `image-banner.liquid`, `multicolumn.liquid`, `global.js`, `pubsub.js`). No custom/renamed files found.
- `layout/theme.liquid` and `layout/password.liquid` are stock.
- `header-group.json` / `footer-group.json` (section groups) hold the only settings-level customization (site title, nav, logo reference).
- No `.claude/context/reference/` folder exists yet — no design mockups or brand guidelines uploaded. If any exist, add them there and re-run this skill to fold them in.

## CSS Conventions

### Grid System

CSS Grid utility classes generated per-section, e.g. `.grid--{{ columns_desktop }}-col-desktop`, `.grid--{{ columns_mobile }}-col-tablet-down`. Sliders reuse the same grid markup with a `slider`/`slider--tablet`/`grid--peek` class added when `swipe_on_mobile` is enabled. Flexbox is used for smaller component layouts (buttons, card internals); no separate custom grid framework.

### Breakpoints

Two breakpoints used consistently throughout `base.css` and every section:
- **`750px`** (mobile → tablet/desktop transition; `min-width: 750px` / `max-width: 749px`)
- **`990px`** (tablet → desktop; `min-width: 990px` / `max-width: 989px`)

No other breakpoints found — don't introduce a third without a clear reason.

### Color Variables

Colors are driven by **color schemes** (`settings.color_schemes`), rendered as CSS custom properties per scheme in `layout/theme.liquid`:
- `--color-background`, `--color-foreground`, `--color-background-contrast`, `--color-shadow`
- `--color-button`, `--color-button-text`, `--color-secondary-button`, `--color-secondary-button-text`, `--color-link`
- `--color-badge-foreground`, `--color-badge-background`, `--color-badge-border`

Applied via `.color-{{ scheme.id }}` classes (e.g. `color-scheme-1`). Every color-consuming section setting is a `color_scheme` schema type, never a raw `color` picker for section-level theming — follow this pattern for any new section.

### Naming Convention

BEM-flavored, Dawn-specific — not strict BEM. Pattern: `.component-name`, `.component-name__part`, `.component-name--variant` (e.g. `.banner__media`, `.banner--content-align-left`, `.multicolumn-card__image-wrapper--half-width`). Utility classes are flat (`.page-width`, `.visually-hidden`, `.isolate`, `.hidden`).

### Spacing Patterns

- Section-to-section spacing: `.section + .section { margin-top: var(--spacing-sections-mobile) }`, desktop override at 750px using `--spacing-sections-desktop`. Both driven by the theme setting `settings.spacing_sections`.
- Grid gaps: `--grid-desktop-vertical-spacing`, `--grid-desktop-horizontal-spacing` (and mobile equivalents at half value), from `settings.spacing_grid_vertical`/`horizontal`.
- No fixed spacing scale (no `--space-1/2/3` tokens) — spacing is either a section padding range setting or a global theme setting, not ad-hoc magic numbers.

### Page Width / Containers

`.page-width { max-width: var(--page-width); margin: 0 auto; padding: 0 1.5rem; }`, expanding to `padding: 0 5rem` at 750px. `--page-width` is set from `settings.page_width` (theme setting, in rem). Variants: `.page-width--narrow` (max 72.6rem desktop), `.page-width-desktop` (no padding below 750px, padded only on desktop).

## JavaScript Conventions

### Base Files (do not modify)

`global.js` (1332 lines — houses most core components), `pubsub.js`, `constants.js`, `details-disclosure.js`, `details-modal.js`, `search-form.js`, `animations.js`, `theme-editor.js`. Loaded via `<script defer>` in `layout/theme.liquid`. Per project rules, these are off-limits unless a change is discussed first.

### Existing Components

Dawn already registers ~35 custom elements — check this list before building anything new, since the behavior you need likely already exists:

- **Layout/UI:** `menu-drawer`, `header-drawer`, `header-menu`, `modal-dialog`, `modal-opener`, `details-disclosure`, `details-modal`, `password-modal`
- **Media:** `deferred-media`, `media-gallery` (file), `product-model`, `slider-component`, `slideshow-component`
- **Product/Variants:** `variant-selects`, `quantity-input`, `product-recommendations`, `pickup-availability`
- **Cart:** `cart-drawer`, `cart-drawer-items`, `cart-items`, `cart-remove-button`, `cart-notification`
- **Search:** `main-search`, `predictive-search`, `search-form`
- **Facets/filtering:** `facet-filters-form`, `price-range`, `facet-remove`
- **Quick add / bulk order:** `quick-add-bulk` (file), `bulk-modal`, `bulk-add`, `quick-order-list`, `quantity-popover`, `price-per-item`
- **Misc:** `account-icon`, `share` (file), `recipient-form` (file), `show-more` (file), `localization-form`

### Event Patterns

Simple pub/sub in `pubsub.js` (`subscribe(eventName, callback)` / `publish(eventName, data)`), with event names centralized in `constants.js` as `PUB_SUB_EVENTS`: `cartUpdate`, `quantityUpdate`, `optionValueSelectionChange`, `variantChange`, `cartError`. If a new component needs to react to cart/variant changes, subscribe to these rather than inventing a new event name.

### Third-Party Libraries

None loaded — no Flickity, Swiper, etc. Sliders (`slider-component`) are custom-built with vanilla JS/CSS scroll-snap, not a library. Confirms the "ask before adding a library" rule is currently moot — there's nothing to reconcile with.

### Script Loading

Global/base scripts: `<script src="..." defer="defer">` in `theme.liquid`. Section-scoped scripts are loaded conditionally inside the section file itself, only when a relevant setting is active — e.g. `featured-collection.liquid` only loads `product-form.js`/`quick-add.js`/`quick-add-bulk.js` when `quick_add` isn't `"none"`. Follow this: don't load a component's JS/CSS unconditionally if it's only needed for one setting state.

## Liquid Conventions

### Section Wrapper Pattern

Load order at the top of every section file: CSS via `stylesheet_tag` first, then conditional component JS, then a `{% style %}` block for section-id-scoped dynamic CSS, then markup, then `{% schema %}`. Example (`rich-text.liquid`):
```liquid
{{ 'section-rich-text.css' | asset_url | stylesheet_tag }}
{%- style -%} ... {%- endstyle -%}
<div class="isolate{% unless section.settings.full_width %} page-width{% endunless %}">
  ...
</div>
{% schema %} ... {% endschema %}
```
Most content sections wrap in `.page-width`; full-bleed sections (e.g. `image-banner.liquid`) skip it and let inner content position itself instead.

### Section Padding Approach

**Confirmed pattern — note the multiplier is `0.75`, not `0.5`:**
```liquid
.section-{{ section.id }}-padding {
  padding-top: {{ section.settings.padding_top | times: 0.75 | round: 0 }}px;
  padding-bottom: {{ section.settings.padding_bottom | times: 0.75 | round: 0 }}px;
}
@media screen and (min-width: 750px) {
  .section-{{ section.id }}-padding {
    padding-top: {{ section.settings.padding_top }}px;
    padding-bottom: {{ section.settings.padding_bottom }}px;
  }
}
```
32 of 54 sections use this exact pattern (the rest are full-bleed banners, groups, or utility sections like `apps.liquid` that don't need it). Always use `0.75`, never `0.5` — the CLAUDE.md example is illustrative only, not this theme's actual value.

### Standard Schema Settings

Nearly every content section includes, in this order: content settings → `header`-type grouping dividers → `color_scheme` (default `"scheme-1"`) → mobile-specific header/settings → padding header → `padding_top`/`padding_bottom` (range, 0–100, step 4, unit px, defaults vary 36–52).

### Section Structure

Settings are grouped with `{"type": "header", "content": "..."}` dividers (e.g. "Colors", "Mobile layout", "Padding") rather than one flat list — replicate this grouping in new sections for consistency with the customizer UX.

### Snippet Patterns

Snippets are heavily documented with a `{% comment %}` block at the top listing every accepted parameter, type, default, and a usage example (see `card-product.liquid`). Follow this exact documentation style for any new snippet. Most reused: `card-product.liquid` (rendered from `featured-collection.liquid` and others), `buy-buttons.liquid`, `price.liquid`, `pagination.liquid`.

### Translation Approach

Consistently uses `t:` keys for every schema label/setting default (`sections.rich-text.settings...`) — zero hardcoded schema text found in the sections read. This is a hard requirement per project rules; Dawn's own convention reinforces it.

### Block Patterns

Blocks are typed and rendered via `{% case block.type %}` / `{% when '...' %}`. Common block types: `heading`, `text`/`caption`, `buttons`/`button`, `column`, `image`. Most blocks accept `inline_richtext` for headings (not plain `text`) and `richtext` for body copy.

## Schema Conventions

### Common Settings

`color_scheme` (default `scheme-1`), `padding_top`/`padding_bottom` ranges, `heading_size` select (`h2`/`h1`/`h0`/`hxl`/`hxxl`, default `h1`), presets always include an unconfigured default preset entry.

### Color Scheme Handling

Section-level `color_scheme` setting (dropdown of theme-defined schemes) rather than raw color pickers — theming stays centralized and swappable from the theme editor's color scheme list.

### Padding / Spacing Approach

Standard range: `min: 0, max: 100, step: 4, unit: "px"`. Defaults cluster around 36–52px. Mobile value is computed automatically (×0.75) — never expose a separate mobile padding setting.

### Preset Patterns

Simple: `{"name": "t:sections....presets.name"}`, with default blocks pre-populated for sections that use blocks (e.g. `multicolumn` presets ship with 3 empty `column` blocks).

## Visual Analysis

No files exist in `.claude/context/reference/` — skipped. From the theme editor screenshot shared in conversation: black/yellow high-contrast palette, bold uppercase headings, single hero image with left-aligned text block, standard Dawn "image with text" + "featured collection" + "multicolumn testimonials" homepage layout. Nothing here suggests custom layout work beyond what Dawn's sections already support.

## Recommendations

- **This is unmodified Dawn.** Every future feature should default to reusing an existing section/snippet/component before writing something new — the component list above is extensive.
- **Live theme risk:** the theme currently being edited (`1-bike-shack-ai-theme`) is the store's **published/live** theme, which conflicts with this project's own "never edit the live theme" rule. Low risk today (personal dev store), but duplicate it into an unpublished theme before starting real feature work — see the 2026-08-06 project log entry.
- **No custom sections/snippets exist yet** — the first real feature will be the first true test of the `sections/section-[feature-name].liquid` / CSS / JS pattern from CLAUDE.md against this stock baseline.
- **Padding multiplier is 0.75, not 0.5** — flagged explicitly above since CLAUDE.md's own example uses 0.5 as a generic illustration.
- **No reference/design files uploaded yet** — if the client (or you, for the portfolio) has brand guidelines or mockups, drop them in `.claude/context/reference/` and re-run `/onboard-theme` to fold in a real Visual Analysis section.
