# Instructions: Build a Marp deck — "Accessibility, WCAG & GDPR for Web Developers"

## 0. Your task (for the agent)

Create a **Marp** slide deck (single Markdown file) for a Year 2 IT web development lecture, plus two supporting files:

| File                   | Purpose                                                                     |
| ---------------------- | --------------------------------------------------------------------------- |
| `lecture-wcag-gdpr.md` | The Marp deck (this is the main deliverable)                                |
| `demo-page.html`       | A deliberately broken demo page used in the hook, live demo and activity    |
| `answer-key.md`        | Instructor-only list of every planted issue, with criterion/article and fix |

**Context**

- Audience: Year 2 IT students (Netherlands, taught in English), comfortable with HTML/CSS/JS, little legal background.
- Duration: ~20 min presentation + ~30 min activity (students build a small agent skill that audits a page).
- Framing: one professional task — _"A client wants their site checked before launch."_ Keep returning to this.
- Tone: practical, developer-focused, no legal lecturing. Show code and real examples, not walls of text.

**Constraints**

- Aim for **16–19 slides**. Max ~6 bullet lines per slide, max ~10 words per bullet.
- Put the detail in **speaker notes** (HTML comments), not on the slide.
- The deck itself must be accessible (it is a lecture about accessibility): sufficient contrast, real headings, alt text on every image, no information conveyed by colour alone, minimum ~24px body text.
- Do not use copyrighted images or logos. Use simple shapes/emoji sparingly, or none.
- Do not invent statistics. If you add a number, it must come from a source you can name in the notes.

---

## 1. Marp setup

Use this front matter:

```markdown
---
marp: true
theme: default
paginate: true
size: 16:9
lang: en
title: Accessibility, WCAG & GDPR for Web Developers
style: |
  section { font-size: 26px; color: #1a1a1a; background: #ffffff; }
  h1, h2 { color: #0b3d91; }
  code { background: #f2f2f2; color: #1a1a1a; }
  section.lead { text-align: center; justify-content: center; }
  section.lead h1 { font-size: 56px; }
  .small { font-size: 20px; }
  .bad { border-left: 6px solid #b00020; padding-left: 12px; }
  .good { border-left: 6px solid #1b5e20; padding-left: 12px; }
---
```

Conventions:

- Separate slides with `---`.
- Speaker notes: `<!-- Notes: ... -->` directly under the slide content.
- Title/section slides: `<!-- _class: lead -->`.
- Hide page number on the title slide: `<!-- _paginate: false -->`.
- For "bad vs good" comparisons, use `<div class="bad">` / `<div class="good">` with text labels ("❌ Bad", "✅ Good") so meaning is not colour-only.
- Two-column layouts: use a simple HTML grid (`<div style="display:grid;grid-template-columns:1fr 1fr;gap:24px">`) — Marp supports inline HTML when `html: true` is enabled; mention in the deck README comment that it must be rendered with `--html`.

---

## 2. Slide-by-slide outline

Timings are guidance for the speaker notes. Total talk ≈ 20 min.

### Section A — Hook (≈2 min)

**Slide 1 — Title** (`lead`)

- Title: _Accessibility, WCAG & GDPR for Web Developers_
- Subtitle: _Would you ship this?_
- Notes: Introduce the scenario — a client wants their site checked before launch.

**Slide 2 — "Would you ship this?"**

- Instruction to presenter: open `demo-page.html` live.
- On slide: one line — _"Find as many problems as you can in 60 seconds."_
- Notes: Collect answers from the room. Don't reveal the full list; it is reused in the activity.

### Section B — Why it matters (≈3 min)

**Slide 3 — Who is affected?**

- Permanent: blind, low vision, deaf, motor impairments, cognitive disabilities
- Temporary: broken arm, eye surgery
- Situational: bright sunlight, noisy train, slow connection, one hand holding a baby
- Notes: Accessibility helps everyone ("curb-cut effect").

**Slide 4 — It's also the law**

- European Accessibility Act (EAA): applies since **28 June 2025** to many consumer services, incl. e-commerce
- Public sector (Web Accessibility Directive; in NL the _Besluit digitale toegankelijkheid overheid_)
- Both point to the European standard **EN 301 549**, which points to **WCAG**
- GDPR: applies to almost every site with a form, analytics or embeds
- Notes: Emphasise the chain _law → EN 301 549 → WCAG_. Students will meet this in client contracts.

### Section C — WCAG essentials (≈7 min)

**Slide 5 — Section title** (`lead`): _WCAG in 7 minutes_

**Slide 6 — POUR**

- **P**erceivable — can users perceive the content?
- **O**perable — can they use it (keyboard, time, motion)?
- **U**nderstandable — is it predictable and clear?
- **R**obust — does it work with assistive tech?
- Notes: Every WCAG success criterion sits under one of these four principles.

**Slide 7 — Levels and versions: why WCAG 2.2 AA?**

- Levels: A (minimum) · **AA (target)** · AAA (enhanced)
- AA = the level European law and contracts reference
- AAA not required site-wide — W3C says not all content can meet it
- WCAG 2.2 is the current W3C Recommendation; backwards compatible with 2.1
- WCAG 3 is still a working draft — years away, won't replace 2.x soon
- Notes (include these facts):
  - EN 301 549 **V4.1.1** was published on **2 September 2026** and moves the web baseline from WCAG 2.1 AA to **WCAG 2.2 AA**.
  - Until V4.1.1 is cited in the Official Journal of the EU, V3.2.1 (WCAG 2.1 AA) remains the formal baseline for presumption of conformity. The citation was reported as planned for **22 January 2027** (it has slipped before — check the date before presenting).
  - Meeting WCAG 2.2 AA ≠ full EN 301 549 conformance (the standard also covers e.g. real-time communication), but for web developers WCAG is the core.
  - **Agent: verify these dates against current sources before finalising, and update the notes if anything has changed.**

**Slide 8 — What's new in WCAG 2.2 (A/AA)**
Short table, criterion number + name + one-line meaning:

- 2.4.11 Focus Not Obscured (Minimum) — AA — focused element not hidden by sticky headers/banners
- 2.5.7 Dragging Movements — AA — offer a non-drag alternative
- 2.5.8 Target Size (Minimum) — AA — targets at least 24×24 CSS px (with exceptions)
- 3.2.6 Consistent Help — A — help in the same place on every page
- 3.3.7 Redundant Entry — A — don't make users re-type info
- 3.3.8 Accessible Authentication (Minimum) — AA — no cognitive tests to log in (allow paste / password managers)
- Footnote: 4.1.1 Parsing was removed in 2.2.

**Slide 9 — Top 5 failures you can fix tomorrow**

1. Low colour contrast (1.4.3) — 4.5:1 for normal text
2. Missing/poor alt text (1.1.1)
3. Form fields without labels (1.3.1, 3.3.2, 4.1.2)
4. No keyboard access / invisible focus (2.1.1, 2.4.7)
5. Broken heading & landmark structure (1.3.1, 2.4.6)

**Slide 10 — Code: bad vs good** (two columns)

- ❌ Bad:
  ```html
  <div onclick="send()">Send</div>
  <input placeholder="Email" />
  <img src="team.jpg" />
  ```
- ✅ Good:
  ```html
  <button type="submit">Send</button>
  <label for="email">Email</label>
  <input id="email" type="email" autocomplete="email" />
  <img src="team.jpg" alt="Our five-person support team in the office" />
  ```
- Notes: Native HTML elements give you keyboard support and semantics for free. "No ARIA is better than bad ARIA."

**Slide 11 — Live demo: test it yourself**

- ⌨️ Unplug the mouse: Tab, Shift+Tab, Enter, Space, Esc
- 🔊 Screen reader for 30 seconds (NVDA / VoiceOver)
- 🤖 Automated check: axe DevTools or Lighthouse
- Key message: **automated tools catch only part of the issues**
- Notes: Run all three on `demo-page.html`. Point out an issue axe finds and one it misses (e.g., meaningless alt text like `alt="image"`, or a logical keyboard order problem). This sets up the activity.

### Section D — GDPR for developers (≈6 min)

**Slide 12 — Section title** (`lead`): _GDPR for developers — not lawyers_

**Slide 13 — Principles you implement in code**

- Lawful basis for processing (Art. 6) — e.g., consent, contract
- Data minimisation (Art. 5(1)(c)) — only collect what you need
- Privacy by design & by default (Art. 25)
- Transparency (Art. 13) — clear privacy notice, linked where data is collected
- Security (Art. 32) — HTTPS, hashing passwords, least privilege
- Notes: Example — does a newsletter signup need a birth date and phone number? No.

**Slide 14 — Cookie consent done right**

- No non-essential cookies/trackers **before** consent
- No pre-ticked boxes; consent must be a clear, active choice
- "Reject" as easy as "Accept" (same layer, same prominence)
- Withdraw consent as easily as giving it
- Notes: Cookie rules come from the ePrivacy Directive (in NL: _Telecommunicatiewet_ art. 11.7a) together with GDPR's consent definition (Art. 4(11), Art. 7). Strictly necessary cookies (e.g., session, shopping cart) don't need consent.

**Slide 15 — Hidden third parties**

- Google Fonts loaded from Google's CDN → visitor IP sent to a third party
- YouTube/Maps embeds load trackers on page load → use click-to-load / `youtube-nocookie.com`
- Analytics scripts → consent or a privacy-friendly, self-hosted setup
- Tip: open DevTools → Network tab and look at every external domain
- Notes: Mention the 2022 Munich Regional Court ruling on dynamically loaded Google Fonts as an example of real consequences. Self-hosting fonts is the easy fix.

**Slide 16 — Where accessibility meets privacy**

- The cookie banner itself must be accessible:
  - keyboard reachable, focus moves into it
  - buttons are real `<button>`s with clear labels
  - sufficient contrast for "Reject"
  - must not obscure focused content (WCAG 2.2 — 2.4.11)
- Notes: A dark-pattern banner is often both a GDPR and a WCAG failure.

### Section E — Bridge to the activity (≈2 min)

**Slide 17 — Auditing = checklist + judgement**

- Repeatable part → a checklist → an agent can do a first pass
- Judgement part → is the alt text _meaningful_? Is consent _freely given_? → human
- Today: package the checklist as an **agent skill**

### Section F — Activity (≈30 min, slides shown during work)

**Slide 18 — Activity: build a `web-compliance-audit` skill**

- Pairs or groups of 3
- 12 min — write the skill (skeleton below)
- 8 min — run it on `demo-page.html`
- 5 min — compare with the answer key
- 5 min — debrief
- Show the skeleton in a code block:

```markdown
---
name: web-compliance-audit
description: Audit an HTML page for WCAG 2.2 AA and GDPR issues before launch.
---

# Web compliance audit

## Steps

1. Read the HTML (and CSS if provided).
2. Check accessibility: <fill in — alt text, labels, contrast, headings, focus, lang...>
3. Check privacy/GDPR: <fill in — third-party requests, consent banner, form fields...>
4. Flag anything you cannot verify from code alone as "needs human check".

## Output

A table: Issue | Location | WCAG criterion or GDPR article | Severity | Suggested fix
```

- Notes: No API budget? Option A — the instructor runs one skill live with a real model. Option B — students use any free tier they have. Option C — groups swap skills and execute another group's skill _by hand_ as a checklist; this tests how clear the instructions are.

**Slide 19 — Debrief**

- What did the agent find that you missed?
- What did it miss or get wrong?
- What should _never_ be left to the agent alone?
- Follow-up assignment: audit a page from your own project with your skill; submit the report + your manual fixes.

---

## 3. `demo-page.html` specification

A single, self-contained HTML page for a fictional company (**invent a clearly fictional brand**, e.g. "Bakkerij Zonnestraal"). It should look plausible at a glance, but contain these **planted issues** (and no others you didn't list in the answer key):

**Accessibility**

1. No `lang` attribute on `<html>` (3.1.1)
2. Light grey text on white, contrast < 4.5:1 (1.4.3)
3. `<img>` with no `alt`, and one with `alt="image"` (1.1.1)
4. Newsletter form: inputs with placeholder only, no `<label>` (1.3.1, 3.3.2, 4.1.2)
5. "Submit" implemented as `<div onclick>` — not keyboard operable (2.1.1, 4.1.2)
6. `outline: none` on `:focus` with no replacement (2.4.7)
7. Headings skip levels / visual headings made of styled `<div>`s (1.3.1)
8. A "Read more" link repeated three times with no context (2.4.4)
9. Small icon-only buttons < 24×24 px with no accessible name (2.5.8, 4.1.2)
10. A sticky header that covers focused elements when tabbing (2.4.11)

**GDPR / privacy** 11. Google Fonts loaded from `fonts.googleapis.com` 12. YouTube `<iframe>` embed that loads immediately (not click-to-load, not `youtube-nocookie.com`) 13. Analytics `<script>` tag that runs before consent (use a fake/placeholder URL, e.g. `https://analytics.example.com/track.js` — no real tracker) 14. Cookie banner with pre-ticked "marketing" checkbox and only an "Accept all" button (no equal "Reject") 15. Newsletter form asks for date of birth and phone number (data minimisation, Art. 5(1)(c)) 16. No link to a privacy notice near the form (Art. 13)

Mark each issue in the HTML source with an HTML comment such as `<!-- ISSUE 5 -->` **only in an instructor copy**; also produce a clean version without the comments for students (`demo-page.html` = clean, `demo-page-instructor.html` = annotated).

---

## 4. `answer-key.md` specification

A table with one row per planted issue:

| # | Issue | Location (selector/line) | WCAG SC / GDPR article | Severity (High/Med/Low) | Fix | Automated tool likely to catch it? (Yes/Partly/No) |

Add a short closing section: _"Things that need human judgement"_ — alt text quality, whether consent is freely given, logical reading/focus order, whether collected data is really necessary.

---

## 5. Quality checklist before you finish

- [ ] Deck renders with `marp --html lecture-wcag-gdpr.md` without errors
- [ ] 16–19 slides; speaker notes on every content slide
- [ ] Every legal/standards date in the notes verified against a current source
- [ ] Deck text contrast ≥ 4.5:1; no meaning conveyed by colour alone
- [ ] Every planted issue in `demo-page.html` appears in `answer-key.md`, and vice versa
- [ ] No real company names, logos, or real tracking scripts in the demo page
