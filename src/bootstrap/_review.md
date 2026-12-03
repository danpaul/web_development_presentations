# Review: Frontend with Bootstrap (Web Development 1, Lecture 4)

Suggested improvements for [index.md](./index.md), written for second-year IT students. Reviewed 2026-12-03. `L` numbers are line numbers in `index.md`. The most important items come first in each section.

The leading `_` in this file's name keeps the presentation build from picking it up.

---

## 1. Errors and out-of-date content (fix first)

- **L297 – Dead link.** Google retired its Mobile-Friendly Test in December 2023. Use Lighthouse (Chrome DevTools) or DevTools device mode instead. Reword the point: mobile-friendliness affects ranking through mobile-first indexing and Core Web Vitals.
- **L473–476 – Bootstrap vs Tailwind example is incorrect.**
  - A Bootstrap alert needs `class="alert alert-danger"`. `alert-danger` on its own gives almost no styling.
  - Tailwind's `border-red-400` sets only the colour. It needs `border` as well before a border shows.
  - Close the `<div>`s and give both examples the same text so the comparison is fair.
- **L91 – "Adaptive layout might have been a better name."** "Adaptive design" is its own technique: fixed layouts for each breakpoint. Saying this will confuse students who meet the term later. Remove it, or explain the difference.
- **L511 – WCAG has no minimum text size.** Replace it with WCAG success criteria: text can be resized to 200% (1.4.4) and normal text has a contrast of at least 4.5:1 (1.4.3). Name the current version, WCAG 2.2.
- **L332 – "Flexbox is the standard display property for positioning" overstates it.** Flexbox is for layout in one dimension and CSS Grid is for two. You could add that Bootstrap's grid is itself built on flexbox.
- **L324 – "External style sheet … almost unnecessary" is too strong.** Also give the downsides of utility classes: long class lists in the markup and the same class combinations repeated. This also prepares the Tailwind comparison later.
- **Mixed documentation versions.** L173 links to the 5.0 heroes page and L334 to the 5.1 flex page. Point both to 5.3 like the rest of the deck.

## 2. Structure and flow

- **L28–34 – The contents slide does not match the deck.** It lists "Forms", but there is no forms section, and it leaves out JavaScript and Icons. Either update the list or add the forms section (see §3).
- **L266 vs L276 – "Assignment discussion" comes before the "Assignment".** It actually debriefs the page-layout activity, so rename it to "Activity debrief" or move it.
- **There are two different "Assignment" slides.** L276 uses the boilerplate repo. L396/L415 use `ahrnuld/bootstrap-starter`. Make clear which one is graded. Rename the second one (e.g. "Assignment 2: responsive store page") or use one repo for both.
- **The assignment slides have no deliverables.** Add what students hand in, the deadline and how it is assessed.
- **Duplicate and empty demo slides.** "Demo" (L213) and "Demo: Bootstrap grid" (L247) cover the same thing, and "Demo: product card" (L179) is empty. Merge them, or give each one a goal line so the slides still make sense when students look back at the deck.
- **Paths are written in different ways.** `View/product/index.php` (L44), `app\src\Views\product\index.php` (L169), `Views/partials/icons` (L455). Use one form, with forward slashes, everywhere.
- **Add learning objectives** after the title slide ("By the end of this lecture you can…") and a **recap slide** before "Any questions?".
- **L38–44 – The warm-up is a review of partial views from the last lecture.** Label it as review, or connect it to today's topic: "these partials will hold the navbar and footer we build today".

## 3. Missing content for this audience

- **Forms.** The contents slide promises them, and the students' CRUD final assignment depends on them. Cover `form-control`, `form-label`, `form-floating`, `input-group` and the validation classes (`is-valid` / `is-invalid`, `.needs-validation`). Link this to the WCAG `<label for>` item on L507.
- **Color modes / dark mode** (`data-bs-theme`, new in 5.3). It takes little time to show and students like it.
- **Customizing Bootstrap.** Show how to override CSS variables (e.g. `--bs-primary`, `--bs-body-font-family`) instead of fighting specificity with `!important`. Mention Sass via npm as the way to do it in production.
- **CDN vs local files, and privacy.** Loading Bootstrap or FontAwesome from a third-party CDN sends the visitor's IP address to that party. Under GDPR this has been a real issue, e.g. the 2022 German court ruling on Google Fonts. This links the CDN quickstart to the GDPR slide (L521). Also explain the `integrity` and `crossorigin` attributes in the quickstart snippet.
- **Bootstrap's own accessibility helpers.** Cover the `visually-hidden` class and the ARIA attributes in the component examples, and point out that custom theme colours can break contrast. This links the WCAG section back to Bootstrap.
- **European Accessibility Act** (in force since 28 June 2025). This gives the "legal requirements" on L484 a concrete example for students in the EU/NL.
- **When not to use Bootstrap.** Every site looks the same, the bundle is large, and much of the CSS goes unused. This helps students justify the framework they choose for the homework (L532).
- **The JS bundle and Popper (L388–390).** Explain that `bootstrap.bundle.min.js` includes Popper and plain `bootstrap.min.js` does not. Without Popper, dropdowns, tooltips and popovers do not work, and students often hit this.

## 4. Teaching suggestions

- **Show code as text, not screenshots.** These code images could be Marp code blocks: `table_code`, `list_group_code`, `grid_code`, `flex_direction_code`, `spacing_code`, `product_card_img_css`, `media_query_css`. Students can then copy the code and screen readers can read it, so the deck follows the accessibility rules it teaches.
- **Add check-for-understanding questions**, for example:
  - After the grid code slide (L233): "`col-12 col-sm-6 col-lg-4`: how many cards per row on a tablet? On a laptop?"
  - After spacing (L361): "What does `px-md-3` do below and above `md`?"
- **L434–436 – The media query reminder is desktop-first.** It uses `max-width: 768px`, which goes against the mobile-first message of the deck. Rewrite it with `min-width` at Bootstrap's `md` breakpoint (768px).
- **Icons (L450–455).** Lead with Bootstrap Icons: same ecosystem, no account and no kit. Note that FontAwesome kits need an account and load from a CDN, which is the same privacy point as above. On L455, "i.e." should be "e.g.".
- **Some slides are paragraphs of text:** L86–91, L322–324, L483–484 and L523–526. Cut them to short bullets and move the detail into presenter notes (`<!-- ... -->`).
- **L280 – The "don't use an LLM for this one" note is good.** Add one line on when LLM use *is* fine for CSS work in this course, so students know where the line is.
- **L172–173 – Hero bonus.** Link to the 5.3 examples and mention that the full examples source can be downloaded from that page.
