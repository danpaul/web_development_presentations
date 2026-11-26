## Goal

Create a Marp presentation on content management systems for second-year IT students. It shows when content belongs in a CMS rather than the MySQL database and connects NoSQL-style (unstructured) data to CMS content. It then walks through modelling, publishing, and fetching an "Artist" entry from Contentful in plain PHP.

## Requirements

- Audience: second-year IT students who have already used NoSQL databases and use MySQL this term from plain PHP with PDO and Composer (no framework).
- Replace the stub deck at `src/cms/index.md` with the new presentation. Drop the existing stub slides ("What is a CMS?", "How a CMS works", "Types of CMS").
- Put any assets in `src/cms/assets/`.
- Fit the deck into a session of 50 minutes at most; shorter is better. Keep it to about 25 slides or fewer.
- Keep the course Marp conventions: frontmatter `marp: true`, `theme: default`, `paginate: true`; a single unscoped fragment style block; `##` slide headings, `-` bullets, `---` separators; a smaller scoped font size on dense slides; fenced code blocks.
- Reference placeholder image files in `src/cms/assets/` for the user to supply later: the admin panel screenshot (`admin_panel_orders.png`), the CMS screenshot (`contentful_entry.png`), the headless CMS diagram (`headless_cms.png`), and the API keys screen (`contentful_api_keys.png`).
- Use fragments to reveal the SQL-or-NoSQL answers and the build-vs-buy rows. Do not add speaker notes.
- Follow this sequence. Content may be expanded within a topic, but no topics may be added:
  - Title / what you'll learn
  - Web data: what to keep where?
  - Two use cases: SQL or NoSQL?
    - Artist profile (copy, gallery, loosely structured), shown as a JSON document
    - Ticket ordering (user → order → tickets), shown as related tables
    - Students are asked to pick SQL or NoSQL for each
  - Answer: transactional data vs. content, so use both
    - Orders in MySQL, the artist page in a CMS, linked by entry ID
    - A CMS entry is itself a JSON document, which links back to NoSQL
  - Admin panel vs. CMS (comparison table)
  - Admin panel [screenshot with order data]
    - A view on relational data; schema changes are risky
    - Users: admins and privileged users
  - CMS [screenshot]
    - Edit copy and media; the content model evolves with the business
    - Decoupled from core data, so lower risk (but code must handle changes)
    - Users: admins and editors
  - Build vs. buy: custom / WordPress / Strapi or Directus / Contentful, with tradeoffs
  - [Section] Contentful
  - Headless CMS: what it is (diagram), why use it, what it costs you
    - Costs are general only: vendor lock-in, API rate limits, building your own frontend, preview complexity, and free-tier limits. No specific prices or plan numbers.
  - Model an "Artist" content type (2–3 slides) with these fields:
    - `name`: short text, required
    - `slug`: short text, required, unique
    - `bio`: rich text
    - `photo`: media, single
    - `gallery`: media, many
    - `genre`: short text, optional (used as the missing-field example)
  - Create and publish an entry; get the Space ID and Delivery token
    - Short numbered UI steps (for example Settings → API keys → add key) with the API keys placeholder screenshot
  - PHP integration (3–4 slides)
    - `composer require contentful/contentful`
    - Load the Space ID and Delivery token from a `.env` file or config, not hard-coded, with a note not to commit them
    - Create a client and query entries by content type
    - Render fields: rich text rendered with the `contentful/rich-text` library, image URL parameters, and handling missing fields
  - Recap: back to the two use cases
  - Questions

## Acceptance Criteria

- `src/cms/index.md` contains a complete deck covering every topic in the sequence, in order, and none of the old stub slides.
- The use-case slides and the answer slide link unstructured, NoSQL-style data to CMS content and transactional data to MySQL.
- The use-case slides show the artist profile as JSON and ticket ordering as related tables.
- The Artist content type slides list exactly the six fields above, and the PHP examples use those field IDs.
- No slide states specific Contentful prices or plan limits.
- The deck has about 25 slides or fewer.
- The admin panel, CMS, headless CMS diagram, and API keys slides reference the four named placeholder images in `src/cms/assets/`.
- The SQL-or-NoSQL answers and the build-vs-buy rows are revealed with fragments, and the deck has no speaker notes.
- The PHP slides show installing `contentful/contentful`, loading credentials from `.env`/config, querying by content type, rendering rich text with `contentful/rich-text`, building an image URL with parameters, and handling a missing field.
- The deck builds with the generate-presentations skill (missing placeholder images are acceptable).

## Out of Scope

- Adding topics beyond the proposed sequence (expanding content within a topic is fine).
