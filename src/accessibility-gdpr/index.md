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

<!-- README: this deck uses inline HTML (two-column grids, .bad/.good boxes). Render with HTML enabled: `marp --html index.md`, or use the repo's generate-presentations skill, which already passes --html. Instructor-only files: _answer-key.md and _demo-page-instructor.html (not published). Students get assets/demo-page.html. -->

<!-- _class: lead -->
<!-- _paginate: false -->

# Accessibility, WCAG & GDPR for Web Developers

## Would you ship this?

<!-- Notes: (≈1 min) The scenario for today: a client wants their site checked before launch. Everything in this lecture is something you would check for that client: is it usable by everyone (accessibility / WCAG), and does it respect visitors' personal data (GDPR)? At the end you will turn that check into an agent skill. -->

---

## Would you ship this?

**Find as many problems as you can in 60 seconds.**

[Open the demo page](./assets/demo-page.html)

<!-- Notes: (≈1 min) Open assets/demo-page.html live in the browser. Let students shout out problems: anything they notice, visual or technical. Write a few on the board. Do NOT reveal the full list: the same page is used in the live demo and in the activity, and the answer key (_answer-key.md) stays with the instructor. -->

---

## Who is affected?

- **Permanent:** blind, low vision, deaf, motor or cognitive disabilities
- **Temporary:** broken arm, recovering from eye surgery
- **Situational:** bright sunlight, noisy train, slow connection
- **Situational:** one hand holding a baby
- Fixes for one group help everyone

<!-- Notes: (≈1.5 min) Accessibility is not a niche feature for "other people". Everyone moves between these categories during their life. The curb-cut effect: kerb ramps were made for wheelchair users, but parents with buggies, travellers with suitcases and delivery workers all use them. Same on the web: captions help people on a noisy train, good contrast helps on a phone in sunlight, keyboard support helps power users. -->

---

## It's also the law

- **European Accessibility Act:** applies since 28 June 2025
- Covers many consumer services, including e-commerce
- **Public sector:** Web Accessibility Directive (NL: _Besluit digitale toegankelijkheid overheid_)
- Both → **EN 301 549** → **WCAG**
- **GDPR:** almost every site with forms, analytics or embeds

<!-- Notes: (≈1.5 min) Emphasise the chain: law → European standard EN 301 549 → WCAG. The laws themselves don't list technical rules; they point to EN 301 549, and for web content EN 301 549 points to WCAG. So in a client contract you will often read "must conform to EN 301 549" or "WCAG 2.x AA": that is the same requirement.
EAA: Directive (EU) 2019/882, applies from 28 June 2025. Microenterprises providing services (fewer than 10 employees and max €2 million turnover or balance sheet) are exempt from the service requirements. Public sector: Directive (EU) 2016/2102; in the Netherlands implemented through the Besluit digitale toegankelijkheid overheid (2018).
GDPR applies as soon as you process personal data: a contact form, a newsletter signup, analytics with IP addresses, embedded third-party content. -->

---

<!-- _class: lead -->

# WCAG in 7 minutes

<!-- Notes: Section transition. We'll cover the four principles, which level and version to target, what's new in 2.2, the most common failures, and then test the demo page live. -->

---

## POUR: the four principles

- **P**erceivable: can users perceive the content?
- **O**perable: can they use it (keyboard, time, motion)?
- **U**nderstandable: is it predictable and clear?
- **R**obust: does it work with assistive tech?

<!-- Notes: (≈1 min) Every WCAG success criterion sits under one of these four principles. Quick examples: Perceivable = alt text, captions, contrast. Operable = keyboard access, enough time, no flashing content. Understandable = clear labels and error messages, consistent navigation. Robust = valid, semantic markup so screen readers and other assistive tech can interpret it. -->

---

## Levels and versions: why WCAG 2.2 AA?

- Levels: A (minimum) · **AA (target)** · AAA (enhanced)
- AA is what EU law and contracts reference
- AAA not required site-wide: not all content can meet it
- WCAG 2.2: current W3C Recommendation, compatible with 2.1
- WCAG 3: still a working draft, years away

<!-- Notes: (≈1.5 min)
- AAA: W3C itself says it is not recommended as a general policy for entire sites because some content cannot satisfy all AAA criteria (see "Understanding Conformance" on w3.org).
- WCAG 2.2 became a W3C Recommendation on 5 October 2023. Content that meets 2.2 also meets 2.1 and 2.0.
- EN 301 549 V4.1.1 was published on 2 September 2026 (ETSI/CEN/CENELEC; adopted 24 August 2026). It moves the web baseline from WCAG 2.1 AA to WCAG 2.2 AA.
- BUT: until V4.1.1 is cited in the Official Journal of the EU, V3.2.1 (based on WCAG 2.1 AA) remains the formal baseline for presumption of conformity. As of early December 2026 the citation was not yet confirmed. Reported expected dates differ: the ETSI work programme listed 16 December 2026; Deque updated its estimate to 22 January 2027. This date has slipped before: CHECK EUR-Lex before presenting.
- Practical advice: build to WCAG 2.2 AA now. It is a superset of 2.1 AA, so you are covered either way.
- Meeting WCAG 2.2 AA is not the same as full EN 301 549 conformance (the standard also covers e.g. real-time text, hardware, documentation), but for web developers WCAG is the core.
- WCAG 3: W3C still publishes it as a Working Draft (latest update September 2026) and says it is not expected to be a completed standard for a few more years; WCAG 2 will not be deprecated for several years after that.
Sources: w3.org/TR/WCAG22, w3.org/WAI/WCAG3, Deque blog "EN 301 549 v4.1.1 is final!", accessibilityteam.eu timeline. -->

---

<style scoped>
table { font-size: 22px; }
</style>

## What's new in WCAG 2.2 (A/AA)

| SC     | Name                             | Level | Meaning                                         |
| ------ | -------------------------------- | ----- | ----------------------------------------------- |
| 2.4.11 | Focus Not Obscured (Minimum)     | AA    | Focus not hidden by sticky headers or banners   |
| 2.5.7  | Dragging Movements               | AA    | Offer a non-drag alternative                    |
| 2.5.8  | Target Size (Minimum)            | AA    | Targets at least 24×24 CSS px (with exceptions) |
| 3.2.6  | Consistent Help                  | A     | Help in the same place on every page            |
| 3.3.7  | Redundant Entry                  | A     | Don't make users re-type information            |
| 3.3.8  | Accessible Authentication (Min.) | AA    | No cognitive tests to log in                    |

<p class="small">Also: 4.1.1 Parsing was removed in WCAG 2.2.</p>

<!-- Notes: (≈1.5 min) These are the six new A/AA criteria (2.2 also added three AAA criteria, not shown).
- 2.4.11: think of the sticky header and cookie banner: when you Tab to an element it must not be completely hidden behind them. Fix: scroll-padding-top in CSS.
- 2.5.7: a sortable list or map that only works by dragging needs buttons as an alternative.
- 2.5.8: exceptions include enough spacing around a smaller target, an equivalent larger target elsewhere, inline links in text, and browser-default controls.
- 3.2.6: if you offer a help link/chat/phone number, keep it in the same relative place on each page.
- 3.3.7: e.g. a checkout shouldn't make you type your address twice: offer "same as delivery address" or prefill.
- 3.3.8: allow paste and password managers; no "retype these distorted characters" or puzzles without an alternative.
- 4.1.1 Parsing was removed because modern browsers and assistive tech handle markup errors consistently. -->

---

## Top 5 failures you can fix tomorrow

1. Low colour contrast (1.4.3): 4.5:1 for normal text
2. Missing or poor alt text (1.1.1)
3. Form fields without labels (1.3.1, 3.3.2, 4.1.2)
4. No keyboard access / invisible focus (2.1.1, 2.4.7)
5. Broken heading and landmark structure (1.3.1, 2.4.6)

<!-- Notes: (≈1.5 min) These are the issues you will meet again and again in real audits, and all of them are cheap to fix in HTML/CSS.
- Contrast: 4.5:1 for normal text, 3:1 for large text (18pt / 24px regular or 14pt / ~18.7px bold). Use the DevTools colour picker: it shows the ratio.
- Alt text: describe the purpose of the image; decorative images get alt="".
- Labels: a placeholder is not a label: it disappears when you type and often has poor contrast.
- Keyboard: everything clickable must be reachable with Tab and work with Enter/Space; never remove the focus outline without a visible replacement.
- Structure: one h1, no skipped levels, use header/nav/main/footer landmarks.
(The WebAIM Million report, published yearly, consistently lists these categories among the most common detected errors: check the current edition at webaim.org/projects/million if you want to quote numbers.) -->

---

<style scoped>
pre { font-size: 20px; }
</style>

## Code: bad vs good

<div style="display:grid;grid-template-columns:1fr 1fr;gap:24px">
<div class="bad">

**❌ Bad**

```html
<div onclick="send()">Send</div>

<input placeholder="Email" />

<img src="team.jpg" />
```

</div>
<div class="good">

**✅ Good**

```html
<button type="submit">Send</button>

<label for="email">Email</label>
<input id="email" type="email" autocomplete="email" />

<img
  src="team.jpg"
  alt="Our five-person support
          team in the office"
/>
```

</div>
</div>

<!-- Notes: (≈1.5 min) Native HTML elements give you keyboard support and semantics for free. A <button> is focusable, works with Enter and Space, and is announced as "button". A <div onclick> is none of these: you would need tabindex, role, and key handlers to rebuild what <button> gives you. The label is clickable, is read by screen readers, and stays visible. type="email" gives the right mobile keyboard; autocomplete="email" helps everyone (and supports WCAG 1.3.5 Identify Input Purpose). The alt text says what is in the picture and why it matters. Rule of thumb: "No ARIA is better than bad ARIA" — use native HTML first. -->

---

## Live demo: test it yourself

- ⌨️ Unplug the mouse: Tab, Shift+Tab, Enter, Space, Esc
- 🔊 Screen reader for 30 seconds (NVDA / VoiceOver)
- 🤖 Automated check: axe DevTools or Lighthouse
- **Automated tools catch only part of the issues**

<!-- Notes: (≈2 min) Run all three on assets/demo-page.html.
1. Keyboard: try to subscribe to the newsletter — the "Submit" can't be reached. Notice you can't see where focus is. Shift+Tab back up the page and watch focused links disappear under the sticky header.
2. Screen reader: NVDA (Windows, free) or VoiceOver (macOS: Cmd+F5). Listen to the images and the "Read more" links.
3. axe DevTools / Lighthouse: it will flag e.g. the missing lang attribute, the image without alt and low contrast.
Then point out what it misses: alt="image" passes the automated check but is meaningless; the sticky header hiding focus isn't detected; nor is the div-as-button. This is why the activity is "checklist + human judgement". -->

---

<!-- _class: lead -->

# GDPR for developers — not lawyers

<!-- Notes: Section transition. You don't need to be a lawyer, but many GDPR obligations are decided in code: what you collect, what you load, and when. -->

---

## Principles you implement in code

- Lawful basis (Art. 6): e.g. consent, contract
- Data minimisation (Art. 5(1)(c)): collect only what you need
- Privacy by design and by default (Art. 25)
- Transparency (Art. 13): privacy notice where data is collected
- Security (Art. 32): HTTPS, hashed passwords, least privilege

<!-- Notes: (≈1.5 min) Example: does a newsletter signup need a birth date and phone number? No: an email address is enough. Every extra field is data you have to justify, secure, and possibly delete or hand over on request. Privacy by default: the most privacy-friendly setting is the default (e.g. marketing opt-in unticked, profile private). Transparency: link the privacy notice right next to the form, not only in the footer of another page. Security: HTTPS everywhere, hash passwords with bcrypt/argon2 (never plain or MD5), give database users only the rights they need. The next five slides take these one at a time. -->

---

## Lawful basis: why may you process this?

- Six bases (Art. 6(1)): consent, contract, legal obligation, vital interests, public task, legitimate interests
- Pick the basis **per purpose**, before you build
- Order form → _contract_; newsletter → _consent_
- Consent? Store proof: who, when, what text (Art. 7(1))

```html
<label><input type="checkbox" name="newsletter" /> Send me the newsletter</label>
```

<!-- Notes: (≈1.5 min) Most sites only need two bases. Data you need to deliver what the user asked for (the delivery address for an order) falls under contract. Anything extra, like marketing email, usually needs consent, and that consent must be separate: don't bundle "I accept the terms and want the newsletter" into one checkbox. Art. 7(1) says the controller must be able to demonstrate consent, so in code that means storing a consent record (user/email, timestamp, the wording shown, and how it was given) and supporting withdrawal. Legitimate interests is not a free pass: it requires a balancing test and the user can object. -->

---

## Data minimisation: collect only what you need

- Every field needs a purpose: no purpose → no field
- Optional fields clearly marked, not required by default
- Logs and analytics: truncate or drop IP addresses
- Delete when the purpose ends (storage limitation, Art. 5(1)(e))

<div class="bad">

Newsletter form: name, email, phone, birth date, gender

</div>
<div class="good">

Newsletter form: email

</div>

<!-- Notes: (≈1.5 min) Minimisation applies to everything you store, not only forms: server logs, error-tracking payloads (do your Sentry events include the full request body with passwords?), analytics, backups. Storage limitation is the time dimension of the same idea: build a retention rule into the system (e.g. a scheduled job that deletes unconfirmed signups after 30 days or anonymises old orders) instead of keeping everything forever. Less data also means less damage in a breach and less work for access and erasure requests. -->

---

## Privacy by design and by default

- **By design:** privacy decided at the start, not patched before launch
- **By default:** the most private option is the starting state
- Marketing checkboxes unticked; profiles private
- Pseudonymise where you can (IDs instead of names)
- Third-party scripts off until the user opts in

<!-- Notes: (≈1.5 min) Art. 25(1) is "by design": appropriate technical and organisational measures from the moment you determine the means of processing, e.g. pseudonymisation and minimisation. Art. 25(2) is "by default": by default only the personal data necessary for each specific purpose is processed, and personal data is not made accessible to an indefinite number of people without the individual's intervention. Practical examples: a new user profile is not public until the user chooses so; an analytics event uses a random ID rather than the email address; a feature that shares location is off until switched on. Ask "what is the least data this feature could work with?" in the design review, not after the code is written. -->

---

## Transparency: tell people at the point of collection

- Art. 13: inform people **when** you collect their data
- Who you are, purpose, legal basis, retention, recipients, their rights
- Plain language: no legal maze
- Link the privacy notice **next to the form**

```html
<p>We use your email only to send the newsletter.
  <a href="/privacy#newsletter">How we handle your data</a></p>
```

<!-- Notes: (≈1.5 min) Art. 13 lists what the privacy notice must contain when data is collected directly from the person: identity and contact details of the controller (and DPO if there is one), purposes and legal basis, legitimate interests if relied on, recipients (e.g. your email provider), transfers outside the EU, retention period, the rights (access, rectification, erasure, restriction, objection, portability, withdrawing consent, complaining to the supervisory authority). Art. 12 requires it to be concise, transparent, intelligible and in clear and plain language. Developer part: a short layered explanation right at the form, linked to the full notice. Note the accessibility link: the explanation and link must be readable and reachable like any other content. -->

---

## Security: protect what you collect

- HTTPS everywhere (+ HSTS)
- Passwords: Argon2id or bcrypt, never plain text, MD5 or SHA-1
- Parameterised queries; validate input; escape output
- Least privilege for database users and API keys
- Secrets out of the repo; dependencies kept up to date

<!-- Notes: (≈1.5 min) Art. 32 requires security "appropriate to the risk", taking into account the state of the art; it names pseudonymisation and encryption, ongoing confidentiality/integrity/availability, the ability to restore after an incident, and regular testing. For web developers that translates into the OWASP basics: TLS with HSTS, slow salted password hashing (OWASP's Password Storage Cheat Sheet recommends Argon2id, with bcrypt for legacy systems), prepared statements against SQL injection, output escaping against XSS, a database user that can only do what the app needs, secrets in environment variables or a vault instead of Git. If it goes wrong: a personal data breach must usually be reported to the supervisory authority within 72 hours (Art. 33), so logging and an incident plan are part of security too. -->

---

## Cookie consent done right

![bg contain right:38% Consent dialog: analytics and marketing off by default, Reject all and Accept all equally prominent](./assets/cookie-consent-good.png)

- No non-essential cookies or trackers **before** consent
- No pre-ticked boxes: consent is an active choice
- "Reject" as easy as "Accept": same layer, same prominence
- Withdrawing consent as easy as giving it

<!-- Notes: (≈1.5 min) Cookie rules come from the ePrivacy Directive (in NL: Telecommunicatiewet art. 11.7a), combined with GDPR's definition of consent (Art. 4(11): freely given, specific, informed, unambiguous; Art. 7: conditions, including that withdrawing must be as easy as giving). The CJEU's Planet49 judgment (C-673/17, 2019) confirmed that a pre-ticked checkbox is not valid consent. Strictly necessary cookies (session, shopping cart, remembering the consent choice itself) don't need consent. Developer implication: scripts and embeds must not load until the user has said yes — that's a code decision, not a banner text decision. -->

---

## Hidden third parties

- Google Fonts from Google's CDN → visitor IP sent to Google
- YouTube/Maps embeds load trackers immediately → click-to-load
- Or use `youtube-nocookie.com` for video embeds
- Analytics → consent, or privacy-friendly self-hosted setup
- Tip: DevTools → Network → check every external domain

<!-- Notes: (≈1.5 min) Real consequence: Munich Regional Court (LG München I), judgment of 20 January 2022, case 3 O 17493/20: a website that dynamically loaded Google Fonts from Google's servers without consent passed the visitor's IP address to Google. The court awarded the visitor €100 damages (Art. 82 GDPR) and ordered the operator to stop. It noted the fonts could have been self-hosted. Self-hosting fonts is the easy fix: download the font files and serve them from your own domain. For video: a click-to-load placeholder (a thumbnail + "Load video from YouTube" button) is the safest; youtube-nocookie.com reduces cookies but still contacts Google. Demo: open the Network tab on the demo page and filter by domain. -->

---

## Where accessibility meets privacy

![bg contain right:38% Bad banner with faint reject link and hidden focused link, versus good banner with equal buttons and visible focus](./assets/cookie-banner-accessibility.png)

The cookie banner itself must be accessible:

- Keyboard reachable; focus moves into it
- Real `<button>`s with clear labels
- Sufficient contrast for "Reject"
- Must not obscure focused content (2.4.11)

<!-- Notes: (≈1.5 min) A dark-pattern banner is often both a GDPR failure and a WCAG failure: a faint grey "reject" link next to a big coloured "Accept" button fails equal prominence (consent) and probably contrast (1.4.3). A banner fixed to the bottom of the screen that covers the element you just tabbed to fails 2.4.11. If the banner is a modal dialog, focus should move into it and be returned afterwards. -->

---

## Auditing = checklist + judgement

- Repeatable part → checklist → an agent can do a first pass
- Judgement part → a human decides:
  - Is the alt text _meaningful_?
  - Is consent _freely given_?
- Today: package the checklist as an **agent skill**

<!-- Notes: (≈2 min) Bridge to the activity. A lot of an audit is mechanical: does every img have alt, does every input have a label, which external domains are loaded. That's ideal for a checklist, and a checklist is ideal for an AI agent. But some questions need judgement and context: is this alt text actually useful, is this banner pressuring people, do we really need this field. The agent should flag those as "needs human check" rather than pretend to decide. A skill is a reusable instruction file an agent loads when a task matches its description. -->

---

<style scoped>
pre { font-size: 18px; }
ul { font-size: 24px; }
</style>

## Activity: build a `web-compliance-audit` skill

<div style="display:grid;grid-template-columns:1fr 1.6fr;gap:24px">
<div>

- Pairs or groups of 3
- 12 min: write the skill
- 8 min: run it on the demo page
- 5 min: debrief

</div>
<div>

```markdown
---
name: web-compliance-audit
description: Audit an HTML page for WCAG 2.2 AA
  and GDPR issues before launch.
---

# Web compliance audit

## Steps

1. Read the HTML (and CSS if provided).
2. Check accessibility: <fill in — alt text,
   labels, contrast, headings, focus, lang...>
3. Check privacy/GDPR: <fill in — third-party
   requests, consent banner, form fields...>
4. Flag anything you cannot verify from code
   alone as "needs human check".

## Output

A table: Issue | Location | WCAG criterion or
GDPR article | Severity | Suggested fix
```

</div>
</div>

<!-- Notes: (≈30 min total, this slide stays up during work) Students fill in the checklists in steps 2 and 3 using what they learned today: be specific ("every <img> has an alt attribute; flag alt values like 'image' or file names") rather than vague ("check images").
No API budget? Option A — the instructor runs one or two groups' skills live with a real model. Option B — students use any free tier they have access to. Option C — groups swap skills and execute another group's skill BY HAND as a checklist on the demo page; this tests how clear and complete the instructions are, which is exactly what a model needs too.
After 8 minutes of running, hand out (or show) the answer key and let groups score their skill: what did it find, what did it miss, what did it get wrong? -->

---

<style scoped>
section { font-size: 21px; }
h3 { margin-bottom: 4px; }
</style>

## Sources for your skill

<div style="display:grid;grid-template-columns:1fr 1fr;gap:28px">
<div>

### Accessibility (WCAG 2.2)

- [WCAG 2.2 Quick Reference](https://www.w3.org/WAI/WCAG22/quickref/) — every criterion, filterable to AA
- [Understanding WCAG 2.2](https://www.w3.org/WAI/WCAG22/Understanding/) — intent and failure examples
- [W3C Easy Checks](https://www.w3.org/WAI/test-evaluate/easy-checks/) — a first-pass review
- [WebAIM WCAG 2 Checklist](https://webaim.org/standards/wcag/checklist) — plain-language checks
- [The A11Y Project Checklist](https://www.a11yproject.com/checklist/)
- [axe-core rule list](https://github.com/dequelabs/axe-core/blob/develop/doc/rule-descriptions.md) — what tools check automatically
- [WebAIM Contrast Checker](https://webaim.org/resources/contrastchecker/)

</div>
<div>

### Privacy (GDPR)

- [GDPR full text (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2016/679/oj) — the official source
- [gdpr-info.eu](https://gdpr-info.eu/) — the same text, article by article
- [EDPB Guidelines 05/2020 on consent](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-052020-consent-under-regulation-2016679_en) — what "freely given" means

### Writing the skill

- [Agent Skills specification](https://agentskills.io/specification) — `SKILL.md` format
- [Claude Agent Skills overview](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview)

</div>
</div>

<!-- Notes: (show during the 12-minute writing phase) Students should cite the criterion or article number in each checklist item, so the skill's output can name it in the "WCAG criterion or GDPR article" column. Steer them to the Quick Reference and WebAIM checklist for accessibility, and to Articles 5 (principles, incl. minimisation), 6 (lawful basis), 7 (consent), 13 (transparency), 25 (privacy by design) and 32 (security), plus the EDPB consent guidelines for privacy. The axe-core rule list is a good reminder of what automated tools already catch, so the skill can focus on what they don't. Point out that the agent skills format is an open standard, so the same SKILL.md works with several agents. -->

---

## Debrief

- What did the agent find that you missed?
- What did it miss or get wrong?
- What should _never_ be left to the agent alone?
- **Assignment:** audit a page from your own project
- Submit the report and your manual fixes

<!-- Notes: (≈5 min) Collect a few answers per question. Expected points: agents are good at the mechanical checks (missing alt, missing labels, external scripts) but miss things that only show at runtime (sticky header covering focus, contrast over images), and can't judge whether alt text is meaningful or whether consent is freely given. Never leave to the agent alone: the final sign-off to the client, legal judgements, and testing with real assistive technology. Follow-up assignment: run your skill on a page from your own project, then fix the issues by hand and submit both the report and the diff/fixes. -->
