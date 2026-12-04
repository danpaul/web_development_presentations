# Answer key: `demo-page.html` (instructor only)

Planted issues in `assets/demo-page.html`. Each one is marked with `<!-- ISSUE n -->` in `_demo-page-instructor.html`. Bakkerij Zonnestraal is fictional. The analytics URL is a placeholder, and the YouTube embed uses `VIDEO_ID`.

"Automated?" means: would axe DevTools or Lighthouse (or, for the privacy rows, a quick look at the DevTools Network tab or a privacy scanner) be likely to catch it?

| #   | Issue | Location | WCAG SC / GDPR article | Severity | Fix | Automated? |
| --- | ----- | -------- | ---------------------- | -------- | --- | ---------- |
| 1 | No `lang` on `<html>` | `<html>` | WCAG 3.1.1 (A) | Med | `<html lang="en">` | Yes |
| 2 | Light grey text on white (`#aaaaaa`, about 2.3:1) | `.tagline` (hero), `footer` | WCAG 1.4.3 (AA) | Med | Use a darker grey, e.g. `#595959` (7:1) | Yes |
| 3 | Hero image has no `alt`; product image has `alt="image"` | `.hero img`; first `.products img` | WCAG 1.1.1 (A) | High | Describe purpose, e.g. `alt="Fresh sourdough loaves on the counter"`; use `alt=""` only for decorative images | Partly: a missing alt is caught, `alt="image"` is not |
| 4 | Newsletter inputs use a placeholder only, no `<label>` | `.newsletter input` (email, dob, phone) | WCAG 1.3.1, 3.3.2 (A), 4.1.2 (A) | High | Visible `<label for>` per input; keep placeholder only as a hint | Partly: axe accepts a placeholder as an accessible name; WAVE and manual review flag it |
| 5 | "Submit" is a `<div onclick>`: not focusable, no role, no Enter/Space | `.newsletter .btn` | WCAG 2.1.1 (A), 4.1.2 (A) | High | `<button type="submit">Subscribe</button>` | No |
| 6 | `*:focus { outline: none; }` with no replacement | `<style>`, `*:focus` rule | WCAG 2.4.7 (AA) | High | Remove the rule, or add a clear `:focus-visible` style (e.g. `outline: 3px solid #0b3d91`) | No |
| 7 | Heading jumps h1 → h3; "Our story" is a styled `<div>`, not a heading | `#products`, `#news`, `#newsletter` (h3); `.section-title` | WCAG 1.3.1 (A) | Med | Use `<h2>` for page sections; make "Our story" an `<h2>` | Partly: axe `heading-order` (best practice) flags the skip; the fake div heading is not detected |
| 8 | "Read more" link repeated three times with no context | `.news article a` | WCAG 2.4.4 (A) | Med | Descriptive text ("Read more about the rye and walnut bread"), or `aria-describedby` pointing to the card heading | Partly: WAVE warns about suspicious link text; axe usually doesn't |
| 9 | Search and cart icon buttons are 16×16 px with no accessible name | `header .icon-btn` (×2) | WCAG 2.5.8 (AA), 4.1.2 (A) | High | `aria-label="Search"` / `aria-label="Shopping cart"`; make them at least 24×24 px (44×44 recommended) | Partly: the missing name is caught (`button-name`); target size only with axe's WCAG 2.2 rules enabled |
| 10 | Sticky header (100 px) covers focused elements when tabbing, especially Shift+Tab | `header { position: sticky }`, no `scroll-padding-top` | WCAG 2.4.11 (AA) | Med | `html { scroll-padding-top: 120px; }` or a smaller / non-sticky header | No |
| 11 | Google Fonts loaded from `fonts.googleapis.com`, so the visitor IP goes to Google | `<head>` `<link>` | GDPR Art. 6 (no lawful basis); cf. LG München I, 3 O 17493/20 | Med | Self-host the font files | Partly: visible in the Network tab and in privacy scanners; not in axe or Lighthouse a11y |
| 12 | YouTube `<iframe>` loads immediately (not click-to-load, not `youtube-nocookie.com`) | `#story` + `iframe` | ePrivacy / Telecommunicatiewet art. 11.7a + GDPR Art. 6, 7 | High | Click-to-load placeholder, loaded only after consent; at least `youtube-nocookie.com` | Partly: privacy scanners and the Network tab |
| 13 | Analytics script runs before consent | `<head>` `<script src="https://analytics.example.com/track.js">` | ePrivacy / Telecommunicatiewet art. 11.7a + GDPR Art. 6, 7 | High | Load only after opt-in, or use a privacy-friendly, self-hosted, cookieless setup | Partly: privacy scanners and the Network tab |
| 14 | Cookie banner: "Marketing" pre-ticked, only "Accept all", no equal "Reject" | `#cookie-banner` | GDPR Art. 4(11), Art. 7 (and 7(3) withdrawal); CJEU Planet49 (C-673/17) | High | Unticked by default; "Reject all" button with the same style and layer as "Accept all"; a way to change the choice later | No |
| 15 | Newsletter asks for date of birth and phone number | `.newsletter input[name=dob]`, `[name=phone]` | GDPR Art. 5(1)(c) (data minimisation), Art. 25 | Med | Ask for email only | No |
| 16 | No link to a privacy notice near the form | `#newsletter` section | GDPR Art. 13 | Med | Short text plus a link to the privacy notice directly under the form | No |

## Things that need human judgement

- **Alt text quality:** a tool can see that `alt` exists, but not whether it is meaningful (`alt="image"`, file names, or text that misses the point of the image).
- **Whether consent is freely given:** design pressure, prominence of buttons, wording, nagging, and whether "Reject" really stops the trackers.
- **Logical reading and focus order:** whether the tab order and the reading order make sense, and whether focus disappears under sticky elements while you actually use the page.
- **Whether collected data is really necessary:** only the purpose tells you if a field is justified; tools can't judge that.
- Plus anything that needs real assistive technology: how a screen reader actually announces the page, and whether the experience makes sense end to end.
