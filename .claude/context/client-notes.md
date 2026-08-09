# Client Notes

## There is no client

Bike Shack is a **demo brand on a personal Shopify development store**
(`bike-shack-ai-9qf5lgbt.myshopify.com`). No client, no customers, no revenue.
This project exists as a portfolio piece and as practice for the theme-dev
workflow.

That matters in two directions:

- **Nothing here is confidential.** Everything is publishable.
- **Nothing here is evidence of client work.** Any writing about this project
  says "self-directed build on my own development store." Never imply a Shopify
  client. See `~/ai-os/context/about-me.md`.

The course template intends this file for real client context. Repurposed here
as the demo brand brief, because design decisions still need a brand to answer
to, even an invented one.

## The brand

Mountain bike gear, currently centered on full-face helmets.

**Visual identity, as configured in `config/settings_data.json`:**

- `scheme-1` background `#1f1f21` (near-black)
- `scheme-1` button `#e3fc02` (neon lime), used as the accent throughout
- Dark, high-contrast, performance-oriented

The neon-on-near-black pairing is load-bearing for the modern grid feature. It
is why that section needed no color settings at all: the theme already carried
the exact accent the design called for.

## The catalog

The `bike-helmets` collection holds twelve helmets: Camo, Dragon, Flames,
Galaxy, Horizon, Military, MRBeast, Neon, Skull Racer, Spartan, Sunset, Techno.

Two facts about this catalog shape the theme work:

1. **Titles are short, usually one word.** The modern grid's notched title area
   depends on that. A real catalog with names like "Fox Proframe RS Full Face
   Helmet" would truncate, which is exactly the defect QA found and why the
   notch was widened to 51% of card width.
2. **Image order is configuration.** Image 1 is the product shot and is the
   only image mobile ever sees. Image 2 is the lifestyle shot that drives the
   desktop hover reveal. Products without a second image simply have no hover
   reveal, and nothing breaks.

Four Dawn sample products (`copy-of-blue-helmet` and friends) were once in this
collection and caused a false "hover reveal is broken" diagnosis. Check
collection membership before treating a missing effect as a content problem.

## Things to keep in mind

- Treat this store as though it were live. That is the point of the exercise:
  never edit the published theme, work on branches, push to an unpublished
  theme and publish deliberately.
- Themes follow the `YYYY-MM-DD-<feature-slug>` naming convention matching the
  branch that produced them. Identify themes by **ID**, never by name. IDs are
  permanent; names are display labels that go stale.
- This repo has **no GitHub↔Shopify connection**. Pushing to `main` is version
  control only. Code reaches the store exclusively via `shopify theme push`.

## Open

Whether Bike Shack gets a fuller invented brand story (audience, positioning,
tone) or stays a minimal demo. Only worth doing if a future feature needs brand
voice to decide something. Content-free features do not.
