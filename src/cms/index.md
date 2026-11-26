---
marp: true
theme: default
paginate: true
---

<style>
@media screen {
  /* Hide not current fragments */
  [data-marpit-fragment]:not([data-marpit-fragment]:current) {
    display: none;
  }
}
</style>

<!-- class: invert -->

# Content Management Systems (CMS)

---

<!-- class: lead -->

## What you'll learn

- CMS vs and Admin Panel (structured and unstructured data)
- Headless CMS: Contentful
- How to: creating content, retrieving and displaying in PHP
- Workshop: create a landing page

---

## Web data: what to keep where?

- A site mixes data that changes through code (orders, users) with content that changes through editors (copy, images)
- You already know two stores: relational (MySQL) and document (NoSQL)
- Which store fits which kind of data?

---

<style scoped>
  section {
    font-size: 18px;
  }
</style>

## Use case 1: artist profile

Copy, a photo gallery, fields that differ per artist.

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

Another artist may have no gallery, a genre, or a video link.

**SQL or NoSQL?**

<div data-marpit-fragment>

**NoSQL-style document**: loosely structured content, read as a whole.

</div>

---

<style scoped>
  section {
    font-size: 16px;
    padding-top: 40px;
    padding-bottom: 40px;
  }
  h2 {
    margin-bottom: 0;
  }
  p {
    margin: 6px 0;
  }
  table {
    margin: 0;
  }
  th, td {
    padding: 2px 10px !important;
  }
</style>

## Use case 2: ticket ordering

![bg contain right:40%](./assets/ticket_checkout.png)

A user places an order containing tickets. The confirmation page reads all three tables.

`users`

| id  | email           |
| --- | --------------- |
| 1   | ana@example.com |
| 2   | ben@example.com |

`orders`

| id  | user_id | created_at       | total |
| --- | ------- | ---------------- | ----- |
| 10  | 1       | 2026-03-01 19:02 | 70.00 |
| 11  | 2       | 2026-03-02 09:15 | 35.00 |

`tickets`

| id  | order_id | event_id | seat | price |
| --- | -------- | -------- | ---- | ----- |
| 100 | 10       | 42       | A12  | 35.00 |
| 101 | 10       | 42       | A13  | 35.00 |

**SQL or NoSQL?**

<div data-marpit-fragment>

**SQL (MySQL)**: related, transactional data that needs constraints and consistency.

</div>

---

## Answer: use both

- Transactional data (users, orders, tickets) → MySQL via PDO
- Content (artist page: copy, media) → CMS
- Link them with the CMS entry ID:

```sql
-- events.artist_entry_id holds the Contentful entry ID
SELECT artist_entry_id FROM events WHERE id = 42;
```

---

<style scoped>
  section {
    font-size: 18px;
  }
  pre {
    font-size: 13px;
  }
</style>

## A CMS entry is a JSON document

![bg contain right:40%](./assets/artist_page.png)

What Contentful's Delivery API returns, shortened:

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

- Same idea as a NoSQL document, but edited by people in a UI and delivered over an API

---

<style scoped>
  section {
    font-size: 22px;
  }
</style>

## Admin panel vs. CMS

|              | Admin panel                                  | CMS                                            |
| ------------ | -------------------------------------------- | ---------------------------------------------- |
| **Manages**  | Relational core data (orders, users)         | Content (copy, media)                          |
| **Schema**   | The database schema, where changes are risky | A content model that evolves with the business |
| **Coupling** | Tied to core data                            | Decoupled from core data                       |
| **Users**    | Admins and privileged users                  | Admins and editors                             |

---

## Admin panel

![bg contain right:50%](./assets/admin_panel_orders.png)

- A view on relational data (orders)
- Schema changes are risky: migrations and app code
- Users: admins and privileged users

---

## CMS

![bg contain right:50%](./assets/contentful_entry.png)

- Edit copy and media without a deploy
- The content model evolves with the business
- Decoupled from core data, so lower risk
- But your code must handle model changes
- Users: admins and editors

---

<style scoped>
  section {
    font-size: 22px;
  }
</style>

## Build vs. buy

**Custom (build it)**: full control and fits your schema · you build editor, media, roles, and upkeep
**WordPress**: huge ecosystem, quick start · coupled theme/PHP stack, plugin and security upkeep
**Strapi / Directus**: open-source headless, self-hosted, own your data · you host, update, and back it up
**Contentful**: hosted headless, nothing to run · vendor lock-in, usage and tier limits

---

<!-- class: invert -->

# Contentful

---

<!-- class: lead -->

## Headless CMS

![bg contain right:50%](./assets/headless_cms.png)

- "Headless" means content plus an API, with no built-in frontend
- Editors work in the CMS UI; your PHP app fetches JSON
- One content source can serve web, mobile, and more

---

<style scoped>
  section {
    font-size: 22px;
  }
</style>

## Why headless, and what it costs you

- Why:
  - Your app stays in your stack (plain PHP)
  - Editors publish without developers
  - Hosted service, so there is no CMS server to run
- Costs:
  - Vendor lock-in for the content model and API
  - API rate limits
  - You build the whole frontend yourself
  - Previewing drafts is more complex
  - Free-tier limits

---

<style scoped>
  section {
    font-size: 18px;
  }
</style>

## Model an Artist content type

Content model → Create content type → Name `Artist`, API identifier `artist`

| Field ID  | Type       | Settings         |
| --------- | ---------- | ---------------- |
| `name`    | Short text | required         |
| `slug`    | Short text | required, unique |
| `bio`     | Rich text  | —                |
| `photo`   | Media      | one file         |
| `gallery` | Media      | many files       |
| `genre`   | Short text | optional         |

---

## Field settings that matter

- The field ID is what your PHP code uses, so don't rename it later
- Required and Unique are validations, set when adding the field
- Media "one file" returns one asset; "many files" returns a list
- `genre` is optional, so some entries won't have it, and the code must cope

---

## What is a slug?

- A URL-friendly version of a name: lowercase, hyphens, no spaces or special characters
- `Nova Reyes` → `nova-reyes` → `/artists/nova-reyes`
- Readable and good for SEO, unlike `/artists/4xYz...`
- Must be unique, because the page looks the entry up by it
- Keep it stable: changing a slug breaks existing links

---

<style scoped>
  section {
    font-size: 22px;
  }
</style>

## Create, publish, get your keys

1. Content → Add entry → Artist
2. Fill in the fields, upload the photo and gallery
3. Publish. The Delivery API only returns published entries
4. Settings → API keys → Add API key
5. Copy the Space ID and the Content Delivery API access token

![width:1100px](./assets/contentful_api_keys.png)

---

<style scoped>
  section {
    font-size: 18px;
  }
</style>

## Install the SDK

```bash
composer require contentful/contentful vlucas/phpdotenv
```

- `contentful/contentful` also installs `contentful/rich-text`

`.env`:

```dotenv
CONTENTFUL_SPACE_ID=your_space_id
CONTENTFUL_DELIVERY_TOKEN=your_delivery_token
```

- **Don't commit `.env`**: add it to `.gitignore` and commit a `.env.example` without values

---

<style scoped>
  section {
    font-size: 18px;
  }
</style>

## Create a client and query by content type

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

- Coming from MySQL with an entry ID? Use `$client->getEntry($artistEntryId)`

---

<style scoped>
  section {
    font-size: 18px;
  }
</style>

## Render rich text

```php
use Contentful\RichText\Renderer;

$renderer = new Renderer();

echo '<h1>' . htmlspecialchars($artist->get('name')) . '</h1>';
echo $renderer->render($artist->get('bio'));
```

- The SDK parses rich text into nodes; `Renderer` turns them into HTML

---

<style scoped>
  section {
    font-size: 18px;
  }
</style>

## Images with URL parameters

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

- The URL starts with `//`, so add `https:`. The Images API resizes and converts on the fly

---

<style scoped>
  section {
    font-size: 18px;
  }
</style>

## Handle missing fields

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

- Optional fields may be empty, and editors can change the model
- Check before rendering; never assume every field exists

---

## Recap

- Artist profile → loosely structured content → Contentful entry (a JSON document) → fetched with the PHP SDK
- Ticket ordering → related, transactional data → MySQL via PDO
- Linked by the Contentful entry ID

---

<!-- class: invert -->

# Questions?
