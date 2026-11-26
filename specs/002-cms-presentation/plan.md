# Plan: CMS presentation

[Spec](./spec.md)

Replace the stub deck `src/cms/index.md` with a 24-slide Marp deck. It covers when content belongs in a CMS rather than MySQL, links CMS entries to NoSQL-style documents, and then models, publishes, and fetches an "Artist" entry from Contentful in plain PHP.

## Technical context

- Deck: `src/cms/index.md`. The stub (title, "What is a CMS?", "How a CMS works", "Types of CMS") is replaced entirely. `src/cms/assets/` exists and is empty.
- Frontmatter: `marp: true`, `theme: default`, `paginate: true`.
- Fragment style block: one **unscoped** `<style>`, placed right after the frontmatter, with the same CSS as the stub:

```html
<style>
@media screen {
  /* Hide not current fragments */
  [data-marpit-fragment]:not([data-marpit-fragment]:current) {
    display: none;
  }
}
</style>
```

- The stub's block is `<style scoped>`. The spec requires unscoped, so drop `scoped`.
- Drop the stub's `<!-- only include once in document -->` comment. Marp turns any HTML comment that is not a directive into a speaker note, and the spec forbids speaker notes. The only HTML comments allowed are `<!-- class: ... -->` directives.
- Class directives follow the SDD deck: `<!-- class: invert -->` on `#` title and section slides, and `<!-- class: lead -->` on the slide after each one.
- Content slides use `##` headings, `-` bullets, `---` separators, and fenced code blocks with a language tag (`json`, `php`, `bash`, `dotenv`).
- Dense slides get a scoped block. Use `18px` for code and table slides and `22px` for long bullet slides:

```html
<style scoped>
  section {
    font-size: 18px;
  }
</style>
```

- Fragments:
  - Use-case answers: one `<div data-marpit-fragment>` per use-case slide, with blank lines inside the div so the Markdown renders. A test build confirmed the div survives.
  - Build vs. buy: a `*` list, which is Marp's built-in fragmented list. It is the only `*` list in the deck.
- Images use a split layout, `![bg contain right:50%](./assets/<file>.png)`, with bullets on the left. The four placeholder files are not created; a build with missing images is acceptable.
- Build with `node .claude/skills/generate-presentations/scripts/generate.mjs src/cms`. Output goes to `presentations/cms/`.
- PHP stack: Contentful Delivery SDK `contentful/contentful`, which pulls in `contentful/rich-text` and `contentful/core`, plus `vlucas/phpdotenv`. Use content type ID `artist`.
- Example data: a fictional artist, "Nova Reyes", slug `nova-reyes`. Use no real people or brands except the CMS products named in the spec.

## Target structure

- Change: `src/cms/index.md` (full rewrite).
- Add: nothing. The four images are referenced but supplied later by the user: `admin_panel_orders.png`, `contentful_entry.png`, `headless_cms.png`, `contentful_api_keys.png`.
- Generated: `presentations/cms/index.html` and `presentations/cms/assets/` from the build.

## Slides

24 slides, in this order.

### 1. Title (`invert`)

`# Content Management Systems`, with the subtitle line "Contentful + plain PHP".

### 2. `## What you'll learn` (`lead`)

- Decide what data goes in MySQL and what goes in a CMS
- See how CMS content relates to NoSQL documents
- Model and publish an Artist in Contentful
- Fetch and render it from plain PHP

### 3. `## Web data: what to keep where?`

- A site mixes data that changes through code (orders, users) with content that changes through editors (copy, images)
- You already know two stores: relational (MySQL) and document (NoSQL)
- End with the question: which store fits which kind of data?

### 4. `## Use case 1: artist profile` (18px)

- Line: "Copy, a photo gallery, fields that differ per artist."
- `json` block:

```json
{
  "name": "Nova Reyes",
  "slug": "nova-reyes",
  "bio": "Berlin-based synth-pop artist ...",
  "photo": "nova.jpg",
  "gallery": ["live-1.jpg", "studio.jpg"],
  "socials": { "instagram": "@novareyes" }
}
```

- Line: "Another artist may have no gallery, a genre, or a video link."
- Prompt: "**SQL or NoSQL?**"
- Fragment div: "**NoSQL-style document**: loosely structured content, read as a whole."

### 5. `## Use case 2: ticket ordering` (18px)

- Line: "A user places an order containing tickets."
- Three small Markdown tables (`users`, `orders`, `tickets`) with two sample rows each and the foreign keys visible:
  - `users`: `id`, `email`
  - `orders`: `id`, `user_id`, `created_at`, `total`
  - `tickets`: `id`, `order_id`, `event_id`, `seat`, `price`
- Prompt: "**SQL or NoSQL?**"
- Fragment div: "**SQL (MySQL)**: related, transactional data that needs constraints and consistency."

### 6. `## Answer: use both`

- Transactional data (users, orders, tickets) → MySQL via PDO
- Content (artist page: copy, media) → CMS
- Link them with the CMS entry ID, as in this `sql` snippet:

```sql
-- events.artist_entry_id holds the Contentful entry ID
SELECT artist_entry_id FROM events WHERE id = 42;
```

### 7. `## A CMS entry is a JSON document` (18px)

- Line: "What Contentful's Delivery API returns, shortened:"
- `json` block using only the spec's field IDs:

```json
{
  "sys": { "id": "4xYz...", "contentType": { "sys": { "id": "artist" } } },
  "fields": {
    "name": "Nova Reyes",
    "slug": "nova-reyes",
    "bio": { "nodeType": "document", "content": [ ... ] },
    "photo": { "sys": { "type": "Link", "linkType": "Asset", "id": "..." } }
  }
}
```

- Bullet: same idea as a NoSQL document, but edited by people in a UI and delivered over an API

### 8. `## Admin panel vs. CMS` (22px)

A Markdown table with columns `|  | Admin panel | CMS |` and these rows:

- Manages: relational core data (orders, users) | content (copy, media)
- Schema: the database schema, where changes are risky | a content model that evolves with the business
- Coupling: tied to core data | decoupled from core data
- Users: admins and privileged users | admins and editors

### 9. `## Admin panel`

`![bg contain right:50%](./assets/admin_panel_orders.png)`

- A view on relational data (orders)
- Schema changes are risky: migrations and app code
- Users: admins and privileged users

### 10. `## CMS`

`![bg contain right:50%](./assets/contentful_entry.png)`

- Edit copy and media without a deploy
- The content model evolves with the business
- Decoupled from core data, so lower risk
- But your code must handle model changes
- Users: admins and editors

### 11. `## Build vs. buy` (22px)

A `*` fragment list, one item per option:

* **Custom (build it)**: full control and fits your schema · you build editor, media, roles, and upkeep
* **WordPress**: huge ecosystem, quick start · coupled theme/PHP stack, plugin and security upkeep
* **Strapi / Directus**: open-source headless, self-hosted, own your data · you host, update, and back it up
* **Contentful**: hosted headless, nothing to run · vendor lock-in, usage and tier limits

### 12. Section `# Contentful` (`invert`)

### 13. `## Headless CMS` (`lead`)

`![bg contain right:50%](./assets/headless_cms.png)`

- "Headless" means content plus an API, with no built-in frontend
- Editors work in the CMS UI; your PHP app fetches JSON
- One content source can serve web, mobile, and more

### 14. `## Why headless, and what it costs you` (22px)

- Why:
  - Your app stays in your stack (plain PHP)
  - Editors publish without developers
  - Hosted service, so there is no CMS server to run
- Costs (general only, no prices or plan numbers):
  - Vendor lock-in for the content model and API
  - API rate limits
  - You build the whole frontend yourself
  - Previewing drafts is more complex
  - Free-tier limits

### 15. `## Model an Artist content type` (18px)

- UI line: Content model → Create content type → Name `Artist`, API identifier `artist`
- Table `| Field ID | Type | Settings |` with exactly these six rows:
  - `name` | Short text | required
  - `slug` | Short text | required, unique
  - `bio` | Rich text | —
  - `photo` | Media | one file
  - `gallery` | Media | many files
  - `genre` | Short text | optional

### 16. `## Field settings that matter`

- The field ID is what your PHP code uses, so don't rename it later
- Required and Unique are validations, set when adding the field
- Media "one file" returns one asset; "many files" returns a list
- `genre` is optional, so some entries won't have it, and the code must cope (see slide 22)

### 17. `## Create, publish, get your keys` (22px)

`![bg contain right:50%](./assets/contentful_api_keys.png)`

A numbered list:

1. Content → Add entry → Artist
2. Fill in the fields, upload the photo and gallery
3. Publish. The Delivery API only returns published entries
4. Settings → API keys → Add API key
5. Copy the Space ID and the Content Delivery API access token

### 18. `## Install the SDK` (18px)

`bash` block:

```bash
composer require contentful/contentful vlucas/phpdotenv
```

- Bullet: `contentful/contentful` also installs `contentful/rich-text`

`dotenv` block for `.env`:

```dotenv
CONTENTFUL_SPACE_ID=your_space_id
CONTENTFUL_DELIVERY_TOKEN=your_delivery_token
```

- **Don't commit `.env`**: add it to `.gitignore` and commit a `.env.example` without values

### 19. `## Create a client and query by content type` (18px)

`php` block:

```php
<?php
require __DIR__ . '/vendor/autoload.php';

use Contentful\Delivery\Client;
use Contentful\Delivery\Query;

Dotenv\Dotenv::createImmutable(__DIR__)->load();

$client = new Client(
    $_ENV['CONTENTFUL_DELIVERY_TOKEN'],
    $_ENV['CONTENTFUL_SPACE_ID']
);

$query = (new Query())
    ->setContentType('artist')
    ->where('fields.slug', $_GET['slug'] ?? '')
    ->setLimit(1);

$artist = $client->getEntries($query)->getItems()[0] ?? null;
```

- One-line aside: the MySQL link uses `$client->getEntry($artistEntryId)`

### 20. `## Render rich text` (18px)

`php` block:

```php
use Contentful\RichText\Renderer;

$renderer = new Renderer();

echo '<h1>' . htmlspecialchars($artist->get('name')) . '</h1>';
echo $renderer->render($artist->get('bio'));
```

- Bullet: the SDK parses rich text into nodes; `Renderer` turns them into HTML

### 21. `## Images with URL parameters` (18px)

`php` block:

```php
use Contentful\Core\File\ImageOptions;

$options = (new ImageOptions())
    ->setWidth(800)
    ->setFormat('webp')
    ->setQuality(80);

$photoUrl = $artist->get('photo')->getFile()->getUrl($options);
// //images.ctfassets.net/...?w=800&fm=webp&q=80

foreach ($artist->get('gallery') as $image) {
    echo '<img src="https:' . $image->getFile()->getUrl($options) . '" alt="">';
}
```

- Bullet: the URL starts with `//`, so add `https:`. The Images API resizes and converts on the fly

### 22. `## Handle missing fields` (18px)

`php` block:

```php
if ($artist === null) {
    http_response_code(404);
    exit('Artist not found');
}

$genre = $artist->has('genre') ? $artist->get('genre') : null;

if ($genre !== null) {
    echo '<p>Genre: ' . htmlspecialchars($genre) . '</p>';
}
```

- Bullets:
  - Optional fields may be empty, and editors can change the model
  - Check before rendering; never assume every field exists

### 23. `## Recap`

- Artist profile → loosely structured content → Contentful entry (a JSON document) → fetched with the PHP SDK
- Ticket ordering → related, transactional data → MySQL via PDO
- Linked by the Contentful entry ID

### 24. `# Questions?` (`invert`)

## Implementation notes

- Before writing slides 19–22, check the `contentful/contentful` and `contentful/rich-text` READMEs (current major) for `Client` constructor argument order, `Query::where`, `ResourceArray::getItems`, `Entry::has`/`get`, `Renderer::render`, and `Contentful\Core\File\ImageOptions`. If a name differs, use the documented one and keep the same teaching point.
- Every PHP field access uses only the IDs `name`, `slug`, `bio`, `photo`, `gallery`, and `genre`.
- No prices, plan names with limits, or numeric quotas anywhere.

## Implementation order

1. Rewrite `src/cms/index.md` with the frontmatter and the unscoped fragment `<style>`, without the "only include once" comment.
2. Add slides 1–11 (intro, use cases, answer, admin panel vs. CMS, build vs. buy).
3. Add the `# Contentful` section and slides 13–17 (headless, modelling, publish and keys).
4. Verify the PHP API names against the SDK docs, then add slides 18–22.
5. Add Recap and Questions.
6. Build with `node .claude/skills/generate-presentations/scripts/generate.mjs src/cms` and confirm that it succeeds and that `presentations/cms/index.html` exists.
7. Check every item in `task.md`.

## Out of scope

- Topics beyond the spec's sequence: GraphQL, the Preview API, webhooks, localization, caching, Strapi or WordPress code, and MySQL/PDO code beyond the one `SELECT` line.
- Creating, downloading, or drawing the four placeholder images.
- Speaker notes, and HTML comments other than Marp directives.
- Changing other decks, the generator skill, `README.md`, or the spec.
- Specific Contentful prices, plan names with limits, or numeric quotas.
