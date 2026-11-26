# Tasks: CMS presentation

[Plan](./plan.md) · [Spec](./spec.md)

## Deck setup

- [x] Rewrite `src/cms/index.md` completely, so none of the stub slides ("What is a CMS?", "How a CMS works", "Types of CMS") or the `example.png` reference remain.
- [x] Set the frontmatter to `marp: true`, `theme: default`, `paginate: true`.
- [x] Add one **unscoped** `<style>` fragment block right after the frontmatter, with the stub's CSS and without `scoped`.
- [x] Do not add the `<!-- only include once in document -->` comment or any other non-directive HTML comment, since these become speaker notes.
- [x] Use `<!-- class: invert -->` on the title, `# Contentful`, and `# Questions?` slides, and `<!-- class: lead -->` on the slide after the title and after `# Contentful`.

## Intro and use cases (slides 1–7)

- [x] Add the title slide `# Content Management Systems` and `## What you'll learn`.
- [x] Add `## Web data: what to keep where?`.
- [x] Add `## Use case 1: artist profile` (18px) with the plan's Nova Reyes `json` block, "SQL or NoSQL?", and a `<div data-marpit-fragment>` that reveals "NoSQL-style document".
- [x] Add `## Use case 2: ticket ordering` (18px) with the `users`, `orders`, and `tickets` tables (foreign keys visible), "SQL or NoSQL?", and a fragment div that reveals "SQL (MySQL)".
- [x] Add `## Answer: use both`: transactional data → MySQL, content → CMS, linked by entry ID, with the `events.artist_entry_id` `sql` snippet.
- [x] Add `## A CMS entry is a JSON document` (18px) with the Delivery API `json` sketch, which links the CMS entry back to NoSQL documents.

## Admin panel, CMS, build vs. buy (slides 8–11)

- [x] Add the `## Admin panel vs. CMS` comparison table (Manages, Schema, Coupling, Users).
- [x] Add `## Admin panel` with `![bg contain right:50%](./assets/admin_panel_orders.png)`: a view on relational data, risky schema changes, admins and privileged users.
- [x] Add `## CMS` with `![bg contain right:50%](./assets/contentful_entry.png)`: copy and media, an evolving model, decoupled and lower risk while code must handle changes, admins and editors.
- [x] Add `## Build vs. buy` as a `*` fragment list with four items: Custom, WordPress, Strapi / Directus, and Contentful, each with its tradeoff. This is the only `*` list in the deck.

## Contentful (slides 12–17)

- [x] Add the `# Contentful` section slide.
- [x] Add `## Headless CMS` with `![bg contain right:50%](./assets/headless_cms.png)`.
- [x] Add `## Why headless, and what it costs you`, with costs limited to lock-in, rate limits, building your own frontend, preview complexity, and free-tier limits. Include no prices or numbers.
- [x] Add `## Model an Artist content type` (18px) with API identifier `artist` and a table listing exactly `name`, `slug`, `bio`, `photo`, `gallery`, and `genre` with the spec's types and settings.
- [x] Add `## Field settings that matter`: field IDs are used in code, required and unique validations, one vs. many media, and `genre` as the optional or missing case.
- [x] Add `## Create, publish, get your keys` with `![bg contain right:50%](./assets/contentful_api_keys.png)` and the five numbered UI steps, ending with Settings → API keys → Add API key.

## PHP integration (slides 18–22)

- [x] Check the current `contentful/contentful` and `contentful/rich-text` READMEs for `Client` argument order, `Query`, `getItems`, `Entry::has`/`get`, `Renderer`, and `ImageOptions`. Use the documented names.
- [x] Add `## Install the SDK`: `composer require contentful/contentful vlucas/phpdotenv`, the `.env` keys `CONTENTFUL_SPACE_ID` and `CONTENTFUL_DELIVERY_TOKEN`, and a "don't commit `.env`" note covering `.gitignore` and `.env.example`.
- [x] Add `## Create a client and query by content type`: Dotenv load, `Client` from `$_ENV`, and `setContentType('artist')->where('fields.slug', ...)`, plus the one-line `getEntry($artistEntryId)` aside.
- [x] Add `## Render rich text`, which renders `bio` with `Contentful\RichText\Renderer` and escapes `name`.
- [x] Add `## Images with URL parameters`: `ImageOptions` width, format, and quality on `photo`, a `gallery` loop, and the `https:` prefix note.
- [x] Add `## Handle missing fields`: a 404 when `$artist` is null, then a guarded `genre` check before rendering.
- [x] Use only the six field IDs in the PHP code. Do not hard-code the Space ID or token.

## Close (slides 23–24)

- [x] Add `## Recap`, which maps the artist profile → Contentful and ticket ordering → MySQL, linked by entry ID.
- [x] Add the final `# Questions?` slide.

## Verify

- [x] The slide order matches the plan and the spec sequence, with no extra topics, and there are at most 25 slides (24 planned).
- [x] The only HTML comments are `<!-- class: ... -->` directives, so the deck has no speaker notes.
- [x] The deck has exactly one fragment `<style>` block, and it is unscoped.
- [x] All four placeholder images are referenced from `./assets/` with the exact filenames.
- [x] No slide contains Contentful prices, plan limits, or numeric quotas.
- [x] `node .claude/skills/generate-presentations/scripts/generate.mjs src/cms` succeeds and writes `presentations/cms/index.html`. Missing images are acceptable.
- [x] Do not create the placeholder images, edit other decks, or edit the spec.
