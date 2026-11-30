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

- CMS vs. Admin Panel (structured and unstructured data)
- Headless CMS: Contentful
- How to: creating content, retrieving and displaying in PHP
- Workshop: create a landing page

---

<style scoped>
  section {
    font-size: 22px;
    padding-top: 40px;
    padding-bottom: 40px;
  }
  h2 {
    margin-bottom: 0;
  }
  p {
    margin: 8px 0;
  }
  p:has(img) {
    display: flex;
    justify-content: center;
    gap: 40px;
    margin: 12px 0;
  }
</style>

## SQL vs NoSQL

Two pages: artist profile, order confirmation

![h:420](./assets/artist_page_plain.png) ![h:420](./assets/ticket_checkout_plain.png)

What is the underlying data in the page? Which database is a better fit?

Come up with an answer and then discuss with a partner.

---

## Web data: which data storage option?

- Often, **sites mix highly structured relational data with less structured data**. For instance, mixing order data and content data.
- There are **downsides to putting variable, changing, loosely structured data in a SQL database** (brittle structure, high-risk database changes to accommodate new designs, etc.)
- There are **downsides to putting structured transactional data in a NoSQL database**.
- **We can use a hybrid approach.** We don't necessarily need to stick to one option.

---

<style scoped>
  section {
    font-size: 18px;
  }
</style>

## Artist profile

Copy, a photo gallery, fields that differ per artist. Potentially a good fit for JSON/NoSQL.

![bg contain right:50%](./assets/artist_page_plain.png)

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

## Ticket ordering

![bg contain right:40%](./assets/ticket_checkout.png)

A user places an order containing tickets. The underlying data is highly structured and related.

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

---

## Hybrid approach: connect the content to the entity

- Transactional data (users, orders, tickets) → MySQL via PDO
- Content (artist page: copy, media) → CMS
- Link them with the CMS entry ID:

```sql
-- events.artist_entry_id holds the Contentful entry ID
SELECT artist_entry_id FROM events WHERE id = 42;
```

---

<!-- class: invert -->

# A view of our data (CMS vs Admin Panel)

---

<!-- class: lead -->

## Different data view requirements and users

Often, we need a way for users to change data without direct database access.

**Editors** usually need to update content (like copy, descriptions, images).

**Admins** often need more privileged access, to see orders, sales and customer data, etc.

Using our previous example, **which user (admin/editor) needs access to which type of data**:

- SQL for orders (admin/editor?)
- NoSQL for content (admin/editor?)

**Come up with an opinion then we'll vote and discuss.**

---

<style scoped>
  section {
    font-size: 22px;
  }
</style>

## Admin panel vs CMS

|              | Admin panel                                  | CMS                                            |
| ------------ | -------------------------------------------- | ---------------------------------------------- |
| **Manages**  | Relational core data (orders, users)         | Content (copy, media)                          |
| **Schema**   | The database schema, where changes are risky | A content model that evolves with the business |
| **Coupling** | Tied to core data                            | Decoupled from core data                       |
| **Users**    | Admins and privileged users                  | Admins and editors                             |

---

## Admin panel

![bg contain right:60%](./assets/admin_panel_orders.png)

- A view on relational data (orders)
- Users: admins and privileged users

---

## CMS

![bg right:60% 90% drop-shadow:0,6px,20px,rgba(0,0,0,0.35)](./assets/contentful_entry.png)

- Update media, copy and other content
- Flexible, decoupled from core data
- Code must still handle and sync with model changes
- Users: admins and editors

---

<style scoped>
  section {
    font-size: 18px;
  }
  pre {
    font-size: 13px;
  }
</style>

## A CMS entry can result in a JSON document

![bg contain right:50%](./assets/artist_page.png)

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

Like a NoSQL/MongoDB document, but edited by people in a UI and delivered over an API

---

<style scoped>
  section {
    font-size: 24px;
  }
</style>

## CMS options

Some standard CMS options and major tradeoffs:

**Custom (build it)**: full control and fits your schema · you build editor, media, roles, and upkeep
**WordPress**: huge ecosystem, quick start · coupled theme/PHP stack, plugin and security upkeep
**Strapi / Directus**: open-source headless, self-hosted, own your data · you host, update, and back it up
**Contentful**: hosted headless, nothing to run · vendor lock-in, usage and tier limits

---

<!-- class: invert -->

# Contentful

---

<!-- class: lead -->

## Headless CMS architecture

![bg contain right:50%](./assets/headless_cms.png)

- "Headless" means an application to manage content plus an API to retrieve it.
  **The headless CMS doesn't display the content directly, only provides an interface for managing it.**
- Editors work in the CMS UI; your PHP app fetches JSON
- One content source can serve web, mobile, and more

---

<style scoped>
  section {
    font-size: 22px;
  }
</style>

## Headless CMS costs and benefits

![bg contain right:40%](./assets/balance_scale.jpg)

### Benefits

- Editors publish without developers
- Hosted service, so there is no CMS server to run

### Costs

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

![bg contain right:50%](./assets/artist_page.png)

In Contentful, you need to model your content.

Here is an example of content field types for artist page.

Review docs for your own use case.

| Field ID  | Type       | Settings         |
| --------- | ---------- | ---------------- |
| `name`    | Short text | required         |
| `slug`    | Short text | required, unique |
| `bio`     | Rich text  | —                |
| `photo`   | Media      | one file         |
| `gallery` | Media      | many files       |
| `genre`   | Short text | optional         |

---

<!-- class: invert -->

# Contentful how to

---

<!-- class: lead -->

# Step 1, sign up for Contentful

---

<style scoped>
  section {
    padding: 40px 40px;
    justify-content: flex-start;
  }
  h1 {
    margin-bottom: 16px;
  }
  img {
    width: 100%;
    max-height: 560px;
    object-fit: contain;
  }
</style>

# Step 2, create a new content type

![drop-shadow:0,6px,20px,rgba(0,0,0,0.35)](./assets/contentful_create_content_type.png)

---

<style scoped>
  section {
    padding: 40px 40px;
    justify-content: flex-start;
  }
  h1 {
    margin-bottom: 16px;
  }
  img {
    width: 100%;
    max-height: 560px;
    object-fit: contain;
  }
</style>

# Step 3, add fields

![drop-shadow:0,6px,20px,rgba(0,0,0,0.35)](./assets/image.png)

---

<style scoped>
  section {
    padding: 40px 40px;
    justify-content: flex-start;
  }
  h1 {
    margin-bottom: 8px;
  }
  p:not(:has(img)) {
    margin: 0 0 16px;
  }
  img {
    width: 100%;
    max-height: 500px;
    object-fit: contain;
  }
</style>

# Step 3, continued

Add field validation where appropriate (uniqueness and required for `slug` in this example)

![drop-shadow:0,6px,20px,rgba(0,0,0,0.35)](./assets/field_validation.png)

---

<style scoped>
  section {
    padding: 40px 40px;
    justify-content: flex-start;
  }
  h1 {
    margin-bottom: 16px;
  }
  img {
    width: 100%;
    max-height: 560px;
    object-fit: contain;
  }
</style>

# Step 4, save the content type

![drop-shadow:0,6px,20px,rgba(0,0,0,0.35)](./assets/save_fields.png)

---

<style scoped>
  section {
    padding: 40px 40px;
    justify-content: flex-start;
  }
  h1 {
    margin-bottom: 16px;
  }
  img {
    width: 100%;
    max-height: 560px;
    object-fit: contain;
  }
</style>

# Step 5, add content

![drop-shadow:0,6px,20px,rgba(0,0,0,0.35)](./assets/add_content.png)

---

<style scoped>
  section {
    padding: 40px 40px;
    justify-content: flex-start;
  }
  h1 {
    margin-bottom: 16px;
  }
  img {
    width: 100%;
    max-height: 560px;
    object-fit: contain;
  }
</style>

# Step 6, create and publish content

![drop-shadow:0,6px,20px,rgba(0,0,0,0.35)](./assets/create_content.png)

---

<style scoped>
  section {
    padding: 40px 40px;
    justify-content: flex-start;
  }
  h1 {
    margin-bottom: 8px;
  }
  p:not(:has(img)) {
    margin: 0 0 16px;
  }
  img {
    width: 100%;
    max-height: 500px;
    object-fit: contain;
  }
</style>

# Step 7, grab the entry ID

After publishing your content, copy the entry ID

![drop-shadow:0,6px,20px,rgba(0,0,0,0.35)](./assets/entry_id.png)

---

<style scoped>
  section {
    padding: 40px 40px;
    justify-content: flex-start;
  }
  h1 {
    margin-bottom: 16px;
  }
  img {
    width: 100%;
    max-height: 560px;
    object-fit: contain;
  }
</style>

# Step 8, create API keys

![drop-shadow:0,6px,20px,rgba(0,0,0,0.35)](./assets/create_api_keys.png)

---

<style scoped>
  section {
    padding: 40px 40px;
    justify-content: flex-start;
    font-size: 22px;
  }
  h1 {
    margin-bottom: 8px;
  }
  ul {
    margin: 0 0 16px;
  }
  img {
    width: 100%;
    max-height: 440px;
    object-fit: contain;
  }
</style>

# Step 9, set your environment variables

- Switch to the `contentful` branch
- Set the Contentful variables in `.env` to the Space ID and Content Delivery API access token you created in Contentful

![drop-shadow:0,6px,20px,rgba(0,0,0,0.35)](./assets/contentful_env_variables.png)

---

# Step 10, review PHP code integration

In the `contentful` branch, carefully review the following files:

- app\src\Controllers\HomeController.php
- app\src\Services\ContentfulService.php
- app\src\Views\home\index.php
  - _Pay special attention to the comments at the top and the code showing how contentful data is added to the view._
  - _This week we are taking shortcuts with our index.php file. Normally, we break things out into reusable partials but we are deliberately keeping things simple for this exercise._

---

<!-- _class: invert -->

# Workshop: Polderpit Hot Sauce

---

<!-- _paginate: false -->

![bg](./assets/hot_sauce.png)

---

## Client brief, Polderpit Hot Sauce Co.

Polderpit is a tiny hot-sauce company started by two Inholland alumni in a shared kitchen near the Haarlem campus. They make three small-batch sauces: Dijkbreuk (mild, smoked paprika and stroopwafel syrup), Spaarne Inferno (medium, habanero and Dutch apple) and Code Red (extra hot, Carolina Reaper, "not tested on students"). Their web agency was supposed to deliver a landing page today. This morning the agency stopped answering their calls, and the Dutch Hot Sauce Convention opens in one hour. Polderpit has a booth there (stand 42) with a big QR code on the banner that currently leads nowhere. **They need a single landing page that tells their story and showcases their hot sauces. It must work well on mobile, because almost everyone will open it by scanning the QR code with a sauce-covered hand.** They also need to update content throughout the weekend themselves.

---

## Workshop

Use the slides in the previous section and the code in the `contentful` branch to help you complete the assignment.

- Divide into groups of 3-4
- Within your group divide into two teams
- One team is the editor team. They should set up Contentful account and model the content.
- The backend team should create a single-file landing page (replace home/index.php) to display the content of the page.
- **We will stop with about 30 minutes left of class so everyone can showcase their work**

---

## Tips

- Start simple with the content: name (short text), bio (rich text), and photo (media/image) align with the code already in the repo
- Prompt for the HTML/CSS content of the homepage. The focus of this exercise is the integration not styling. Example prompt on the next slide. _Don't prompt for the integration. Do that on your own._
- If you complete things quickly, add more complex content (like a gallery of images).

---

## Prompt example (adjust to your preference)

Create a simple single page landing for a Haarlem based, small-batch hot-sauce company. The page must be responsive. Generate a single self-contained landing page (HTML and CSS only) containing only these main items:

- name (the name of the hot sauce company)
- bio (rich text description of the company)
- photo (featured hero image)

---

## Demo

During the 5 minute (max) demo, show the following:

- The content page in Contentful
- The code integration
- Show and describe one challenge you faced

---

<!-- class: invert -->

# Questions?
