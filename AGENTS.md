# Presentation standards

Marp slide decks for the Web Development courses. Follow these rules when you create or edit a deck so every deck looks and reads the same. The reference decks are `src/bootstrap/index.md`, `src/cms/index.md` and `src/spec-driven-development/index.md`.

## Repo layout

```text
src/<deck-name>/
  index.md        # the only Marp file in the folder
  assets/         # images and demo files, referenced as ./assets/...
presentations/<deck-name>/   # built output, do not edit by hand
```

- One Marp file (`marp: true`) per deck folder.
- Files and folders starting with `_` are instructor-only (answer keys, reviews) and are not published.
- Start a new deck with the `template-presentation` skill.

## Build

```bash
node .claude/skills/generate-presentations/scripts/generate.mjs src                # all decks
node .claude/skills/generate-presentations/scripts/generate.mjs src/<deck-name>    # one deck
```

The generator enables inline HTML, so `<div>` grids and `<style scoped>` work.

## Deck skeleton

```markdown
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

# Deck title

Optional subtitle line

---

<!-- class: lead -->

## Learning objectives / Contents

- ...

---

<!-- class: invert -->

# Section title

---

<!-- class: lead -->

## First slide of the section

---

<!-- class: invert -->

# Any questions?
```

- Frontmatter: only `marp`, `theme: default` and `paginate`. `lang` and `title` are allowed (metadata only). No global `style:` block.
- The fragment `<style>` block appears once, right after the frontmatter.
- `<!-- class: invert -->` marks the title slide, each section slide and the closing slide. `class:` persists, so put `<!-- class: lead -->` on the first slide after each inverted slide.
- Use `_class` / `_paginate` (underscore, this slide only) only for one-off slides such as a full-bleed image.

## Slides

- `#` only on title, section and closing slides. Every other slide has one `##` heading.
- Max ~6 bullets per slide, short bullets. Put detail and timings in speaker notes.
- Speaker notes are plain HTML comments (`<!-- ... -->`) at the end of the slide.
- Recurring slide types:
  - `## Activity: ...` for student work
  - `## Check: ...` for a quick question, with the answer in the speaker notes
  - a workshop section, a `## Recap`, and a closing `# Any questions?`
- Progressive disclosure: wrap items in `<div data-marpit-fragment>`.

## Styling

- Use the default theme's colours and fonts. No custom colour palettes or global CSS.
- Size and spacing changes go in a `<style scoped>` block on that slide, indented like this:

  ```html
  <style scoped>
    section {
      font-size: 22px;
    }
  </style>
  ```

  Typical sizes are 22–24px. Go smaller only for code-heavy or reference slides.
- Images go in `./assets/`. A side image uses `![bg contain right:40%](./assets/file.png)`; an inline image uses `![w:600 Alt text](./assets/file.png)`.
- For two columns, use a `bg right:N%` image or an inline grid: `<div style="display:grid;grid-template-columns:1fr 1fr;gap:24px">`.
- Link docs with the full URL as the link text or a short label, pinned to the version used in the course (e.g. Bootstrap 5.3).

## Content and accessibility

- Every image that carries meaning has alt text.
- Never use colour alone for meaning (pair a red/green border with "❌ Bad" / "✅ Good").
- Don't invent statistics or dates. Name the source in the speaker notes and check anything time-sensitive before presenting.
- Write in plain English for second-year IT students. Be practical and developer-focused, with code examples over prose.

## Review skills

Use the repo skills (`.claude/skills/`) for review passes: `proofread-presentations`, `fact-checker`, `structure-review` and `content-reviewer`. They write reports and don't change decks unless asked.
