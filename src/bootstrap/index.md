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

# Frontend with Bootstrap

Web Development 1 – Lecture 4

---

<!-- class: lead -->

## Learning objectives

By the end of this lecture you can:

- Add Bootstrap to a page and use its components and form classes
- Build a responsive page layout with the Bootstrap grid
- Style elements with Bootstrap utility classes (spacing, flexbox)
- Explain when Bootstrap needs its JavaScript bundle
- Apply basic accessibility (WCAG) and privacy (GDPR) checks to your pages

---

## Contents

- What is Bootstrap?
- Components
- Forms
- Layout and the grid
- Utilities
- JavaScript and icons
- Other CSS frameworks
- Accessibility and privacy

---

## Activity: review and warm up

Review of last lecture (partial views):

- In the boilerplate repo, run `git fetch` and then switch to the `bootstrap-exercise` branch: [github.com/danpaul/web_development_1_boilerplate](https://github.com/danpaul/web_development_1_boilerplate)
  - Alternatively, switch to the branch on GitHub and download a zip
- Run `docker-compose up`
- Review the routes, controller, models and view models
- Improve the main view (`app/src/Views/product/index.php`) by moving the header and footer sections into partial view files.
- Today, these partials will hold the navbar and footer we build with Bootstrap.

---

<style scoped>
  section {
    padding-right: 380px;
  }
  img[alt~="boots"] {
    position: absolute;
    top: 60px;
    right: 60px;
  }
  img[alt~="creators"] {
    position: absolute;
    bottom: 50px;
    right: 70px;
  }
</style>

## What is Bootstrap?

- The term "bootstrap" is used for various things in IT.
- In this case, it refers to the Bootstrap CSS framework:
- A large collection of CSS classes, released by developers at Twitter in 2011
- Goal: quick development of consistent web UIs

![w:260 A pair of boots](./assets/boots.jpg)
![w:250 Bootstrap creators Mark Otto and Jacob Thornton](./assets/bootstrap_creators.jpg)

<!-- Photo: Mark Otto and Jacob Thornton -->

---

## What is Bootstrap?

- Consistent look and feel through standard UI components
- Replaces the browser's default styling
- Responsive layout through the grid system
- **Responsive:** the layout responds to screen (viewport) size
  - Uses the space on large screens
  - Stays usable on tablets and phones

<!-- Responsive means taking advantage of large screen "real estate" while still being usable on tablets or even small mobile devices. -->

---

## Activity: quick start!

- Go to the Bootstrap quickstart guide:
  - [getbootstrap.com/docs/5.3/getting-started/introduction](https://getbootstrap.com/
    docs/5.3/getting-started/introduction/)
- Read the guide, answer the questions:
  - What do we need to add to our page template to get Boostrap working?
  - Where should we add those things?

---

<style scoped>
  section {
    font-size: 22px;
  }
</style>

## Load Bootstrap CSS via a CDN

```html
<link
  href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.x/dist/css/bootstrap.min.css"
  rel="stylesheet"
  integrity="sha384-..."
  crossorigin="anonymous"
/>
```

- `integrity`: a hash of the file. The browser refuses the file if the CDN serves something different (Subresource Integrity).
- `crossorigin="anonymous"`: fetch the file without cookies; needed for the integrity check on another domain.
- Every file loaded from a third-party CDN sends the visitor's IP address to that party.
  - In 2022 a German court fined a website for loading Google Fonts this way without consent.
- Alternative: download Bootstrap and serve it from your own server. More on GDPR at the end of this lecture.

---

<style scoped>
  section {
    font-size: 22px;
  }
</style>

## When do you need Bootstrap's JavaScript?

The quickstart also adds a `<script>` tag. You only need it for components that _do_ something when you interact with them.

| CSS only: no script needed                     | Needs `bootstrap.bundle.min.js`                         |
| ---------------------------------------------- | ------------------------------------------------------- |
| Grid, utilities, buttons, cards, tables, forms | Navbar toggler (collapse), dropdowns, modals, carousels |
| Alerts, badges, list groups                    | Tooltips, popovers, toasts, dismissible alerts          |

- Rule of thumb: if the markup has `data-bs-*` attributes (`data-bs-toggle`, `data-bs-target`), it needs the script.
- Tooltips and popovers are opt-in: you also turn them on with a line of your own JavaScript.
- Put the `<script>` just before `</body>`, so the page content loads first.

---

<!-- class: invert -->

## Bootstrap Components

![w:600 Bootstrap components](./assets/components.gif)

[getbootstrap.com/docs/5.3/components](https://getbootstrap.com/docs/5.3/components)

---

<!-- class: lead -->

<style scoped>
  section {
    font-size: 24px;
  }
</style>

## Components: table

![bg contain right:40%](./assets/table_rendered.png)

Bootstrap styles components like form controls, tables and lists. Add one class:

```html
<table class="table">
  <thead>
    <tr>
      <th>#</th>
      <th>First Name</th>
      <th>Last Name</th>
      <th>Email</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>1</td>
      <td>Clark</td>
      <td>Kent</td>
      ...
    </tr>
  </tbody>
</table>
```

---

<style scoped>
  section {
    font-size: 22px;
  }
</style>

## Components: list group

![bg contain right:35%](./assets/list_group_rendered.png)

```html
<div class="list-group w-50">
  <a href="#" class="list-group-item list-group-item-action active">
    <i class="bi-house-fill"></i> Home
  </a>
  <a href="#" class="list-group-item list-group-item-action">
    <i class="bi-camera-fill"></i> Pictures
    <span class="badge rounded-pill bg-primary float-end">145</span>
  </a>
  <a href="#" class="list-group-item list-group-item-action">
    <i class="bi-music-note-beamed"></i> Music ...</a
  >
</div>
```

---

## Activity: Bootstrap components doc review

Spend 5 minutes exploring Bootstrap components:

[https://getbootstrap.com/docs/6.0/components/accordion/](https://getbootstrap.com/docs/6.0/components/accordion/)

Which would you use to...

- display a temporary message to the user that automatically goes away?
- alert the user that an error occurred?
- show user's place in a hierarchy of navigation?

---

## Bootstrap forms

![bg contain right:50%](./assets/form_validation_demo.png)

---

<style scoped>
  section {
    font-size: 22px;
  }
</style>

## Forms: layout and labels

```html
<div class="mb-3">
  <label for="email" class="form-label">Email address</label>
  <input type="email" class="form-control" id="email" name="email" />
</div>

<div class="form-floating mb-3">
  <input
    type="password"
    class="form-control"
    id="password"
    placeholder="Password"
  />
  <label for="password">Password</label>
</div>

<div class="input-group mb-3">
  <span class="input-group-text">€</span>
  <input type="number" class="form-control" name="price" />
</div>
```

- Every input gets a `<label>` with a matching `for`/`id`. This is also a WCAG requirement (see the end of this lecture).
- [getbootstrap.com/docs/5.3/forms/overview](https://getbootstrap.com/docs/5.3/forms/overview/)

---

<style scoped>
  section {
    font-size: 22px;
  }
</style>

## Forms: validation

```html
<form class="needs-validation" novalidate>
  <input type="email" class="form-control is-invalid" id="email" required />
  <div class="invalid-feedback">Please enter a valid email address.</div>
</form>
```

- `is-valid` / `is-invalid`: show the field as valid or invalid, e.g. after your PHP code checked it.
- `.needs-validation` + `novalidate`: turn off the browser's own popups and show Bootstrap's styles with a small script (see the validation docs).
- Client-side validation is only for user experience. **Always validate again on the server.**
- [getbootstrap.com/docs/5.3/forms/validation](https://getbootstrap.com/docs/5.3/forms/validation/)

---

<!-- class: invert -->

## Bootstrap layout

![w:420 Bootstrap layout](./assets/layout.gif)

[getbootstrap.com/docs/5.3/layout/containers](https://getbootstrap.com/docs/5.3/layout/containers/)

---

class: lead

<style scoped>
  section {
    font-size: 24px;
  }
</style>

## The Bootstrap grid

- A grid system for layouts that scale with screen size
- Designed mobile first
- 12 columns, based on the 960 grid system (960.gs), which came from newspaper and magazine layouts

![w:850 12-column grid with col-md-1, 8+4, 4+4+4 and 6+6 rows](./assets/grid_columns.jpg)

<!-- The 960 grid system was created by Nathan Smith and was itself based on grid layout systems used in newspaper and magazine design. -->

---

## Bootstrap breakpoints

![bg contain right:35%](./assets/breakpoints.png)

Goal: build a layout that changes from 1 to 2 to 4 columns as the screen gets wider.

- Containers (`.container` and `.container-fluid`)
- Rows
- Columns
- Column breakpoints (`sm`, `md`, `lg`, `xl`, `xxl`)

<!-- http://localhost/bootstrap_grid.php -->

---

<style scoped>
  section {
    font-size: 22px;
  }
</style>

## The Bootstrap grid in code

```html
<body class="p-4 container">
  <div class="row">
    <div class="col-12 col-sm-6 col-md-4 col-lg-3">Column 1</div>
    <div class="col-12 col-sm-6 col-md-4 col-lg-3">Column 2</div>
    ...
  </div>
</body>
```

- `container` / `container-fluid`: wraps everything, sets width and padding
- `row`: divided into columns
- Columns: how many of the 12 columns to use, from a breakpoint upward (mobile first)
  - `col-12`: full width by default
  - `col-sm-6`: 6/12 (50%) from `sm` up; `col-md-4`: 4/12 (33.3%) from `md` up; etc.

---

## Check: the grid

```html
<div class="col-12 col-sm-6 col-lg-4">...</div>
```

- How many of these cards fit in one row on a tablet (`md`)?
- And on a laptop (`lg`)?

<!-- Answer: on a tablet (md) there is no md class, so col-sm-6 still applies: 2 per row. On a laptop (lg) col-lg-4 applies: 3 per row. -->

---

<!--
## Activity: implement a page layout

![bg contain right:25%](./assets/page_layout_desktop.png)

- Using the grid documentation, create a grid for your homepage:
  - [getbootstrap.com/docs/5.3/layout/grid](https://getbootstrap.com/docs/5.3/layout/grid/)
- Make it responsive
- Add nav and footer sections to complete page layout
  - [getbootstrap.com/docs/5.3/components/navbar](https://getbootstrap.com/docs/5.3/components/navbar/)
  - [getbootstrap.com/docs/5.3/examples/footers](https://getbootstrap.com/docs/5.3/examples/footers/)

---

## Activity debrief

![bg contain right:8%](./assets/page_layout_mobile.png)
![bg contain right:25%](./assets/page_layout_desktop.png)

- What was easy?
- What was difficult?

--- -->

## Note: mobile-friendliness and search ranking

![bg contain right:30%](./assets/mobile_friendly.png)

- Google uses mobile-first indexing: it ranks your site based on its mobile version.
- Page experience (Core Web Vitals) also plays a role.
- Check your pages with Lighthouse or device mode in the browser's DevTools.
- Do you know a website that is not mobile friendly?

---

<!-- class: invert -->

## Bootstrap utilities

![w:400 Bootstrap utilities](./assets/utilities.gif)

[getbootstrap.com/docs/5.3/utilities/api](https://getbootstrap.com/docs/5.3/utilities/api/)

---

<!-- class: lead -->

## Bootstrap utilities

- Utility classes for common styling tasks: spacing, flexbox, shadows, borders and more
- Styles sit on the markup they style: fewer orphaned styles and fewer side effects when you change something
- You will need much less custom CSS in a separate style sheet
- Downsides: long class lists in the markup, and the same class combinations repeated in many places

<!-- Utility styling moves styles closer to the things they are styling. This makes it clearer which styles apply to which markup. The downsides are why some teams still extract repeated combinations into components or custom classes. Tailwind (later in this lecture) takes this approach all the way. -->

---

## Bootstrap flexbox

![bg contain right:55%](./assets/flex_justify_content.png)

- Flexbox lays out items in one dimension (a row or a column). CSS Grid is for two dimensions.
- Bootstrap's grid is itself built on flexbox.
- Bootstrap provides utilities for common flex positioning tasks.
- [getbootstrap.com/docs/5.3/utilities/flex](https://getbootstrap.com/docs/5.3/utilities/flex/)

---

<style scoped>
  section {
    font-size: 22px;
  }
  p:has(img) {
    display: flex;
    align-items: center;
    gap: 30px;
    margin: 12px 0;
  }
</style>

## Bootstrap responsive flexbox

- Flex classes can have breakpoints too. They apply from that breakpoint upward (mobile first).

```html
<div class="d-flex flex-column flex-md-row gap-3 border p-3 rounded">
  <div class="flex-fill p-3 bg-primary text-white rounded">Item 1</div>
  <div class="flex-fill p-3 bg-success text-white rounded">Item 2</div>
  <div class="flex-fill p-3 bg-danger text-white rounded">Item 3</div>
</div>
```

![h:180 Below md: items stacked in a column](./assets/flex_direction_column.png) → ![h:100 md and above: items side by side in a row](./assets/flex_direction_row.png)

---

<style scoped>
  section {
    font-size: 22px;
  }
</style>

## Bootstrap spacing

- Spacing utilities apply margin and padding in a standard way.
- Syntax: `{property}{sides}-{breakpoint}-{size}`
- [getbootstrap.com/docs/5.3/utilities/spacing](https://getbootstrap.com/docs/5.3/utilities/spacing/)

```html
<!-- Without breakpoints -->
<div class="m-3 p-3 bg-primary text-white rounded">m-3 p-3</div>
<div class="mt-4 mb-1 ms-5 me-2 p-2 bg-success text-white rounded">
  mt-4 mb-1 ms-5 me-2 p-2
</div>

<!-- With breakpoints -->
<div class="p-2 p-md-4 bg-warning rounded">p-2 on mobile, p-md-4 on md+</div>
<div class="mt-1 mt-lg-5 p-2 bg-info rounded">
  mt-1 on mobile, mt-lg-5 on lg+
</div>
```

---

## Check: spacing

What does `px-md-3` do below `md`? And from `md` up?

<!-- Answer: below md the class does nothing (no extra horizontal padding). From md up it sets padding-left and padding-right to spacer 3 (1rem). -->

---

## Read the docs!

![bg contain right:35%](./assets/read_the_docs.gif)

- There are many other Bootstrap utilities and components. Spend some time reviewing the docs now and as you need to add additional UI components to your site.
- For standard UI functionality, you should have most of what you need here. Don't reinvent the wheel!

---

<!-- <style scoped>
  section {
    font-size: 22px;
  }
</style>

## JavaScript

- Some components need Bootstrap's JavaScript: dropdowns, popovers, tooltips, modals, toasts, the navbar toggler, et cetera.
- The docs say when a component uses a JavaScript plugin. If you use it, include the `.js` file.
- Use `bootstrap.bundle.min.js`: it includes **Popper**, which dropdowns, tooltips and popovers need.
  - `bootstrap.min.js` does not include Popper. With only that file, those components do not work.

![w:600 Modal docs: "Use Bootstrap's JavaScript modal plugin..."](./assets/modal_docs.png)

--- -->
<!--
<style scoped>
  section {
    font-size: 22px;
  }
</style>

## Reminder: media queries (mobile first)

Small, left-floating images on mobile; centred images from `md` (768px) up:

```css
/* Mobile: default styles */
.product-card img {
  float: left;
  width: 85px;
  height: auto;
  margin: 0 10px 0 0;
}

/* md and up */
@media (min-width: 768px) {
  .product-card img {
    float: none;
    display: block;
    width: auto;
    max-width: 115px;
    max-height: 100px;
    margin: 0 auto 10px;
  }
}
```

--- -->

<style scoped>
  section {
    font-size: 24px;
  }
</style>

## Icons

![bg contain right:38%](./assets/social_icons.png)

- For icons (like social media icons) use Bootstrap Icons: same ecosystem, no account needed.
  - [icons.getbootstrap.com](https://icons.getbootstrap.com/)
  - Use the icon font, or copy the SVG into a partial, e.g. `app/src/Views/partials/icons`
- Can you make the icons highlight when you mouse over them?
- Alternative: FontAwesome. Its kits need an account and load from a CDN (the same privacy point as before).

---

<style scoped>
  section {
    font-size: 24px;
  }
</style>

## Other CSS frameworks

- There are other CSS frameworks out there, such as Foundation, Materialize, Bulma and more.
- A popular choice is [tailwindcss.com](https://tailwindcss.com/).
- Tailwind works by providing utility classes for everything, instead of complete components like Bootstrap.

```html
<!-- Bootstrap -->
<div class="alert alert-danger">Something went wrong.</div>

<!-- Tailwind -->
<div class="m-4 p-4 bg-red-200 border border-red-400 rounded-lg">
  Something went wrong.
</div>
```

---

---

## Accessibility

- A responsive site that works on all devices is already a step toward accessibility.
- Accessibility is an ethical choice, and often a legal requirement.
  - The European Accessibility Act (in force since 28 June 2025) requires many consumer websites and apps in the EU to be accessible.
- The standard guidelines are the Web Content Accessibility Guidelines (WCAG), currently version 2.2.

---

## WCAG at a glance

![bg contain right:60%](./assets/wcag_guidelines.png)

[w3.org/WAI/standards-guidelines/wcag/glance](https://www.w3.org/WAI/standards-guidelines/wcag/glance/)

---

## WCAG for your assignment

- Although full compliance with WCAG is outside the scope of this class, awareness of these guidelines and making an effort to comply is important.
- The following checklist is a good starting point.
- As part of your final assignment, you should try to implement checklist items and document in your README if you have made additional steps toward WCAG compliance.

---

## WCAG basics checklist

- Use semantic HTML (headings `<h1>`–`<h6>`, `<nav>`, `<main>`, `<article>`)
- Properly label form inputs (`<label>` with `for` attributes)
- Avoid empty links or buttons
- Use descriptive alt texts for images
- Text can be resized to 200% without breaking the layout (WCAG 2.2, SC 1.4.4)
- Normal text has a contrast ratio of at least 4.5:1 (SC 1.4.3)

---

<style scoped>
  section {
    font-size: 24px;
  }
</style>

## Bootstrap's accessibility helpers

```html
<button
  class="navbar-toggler"
  type="button"
  data-bs-toggle="collapse"
  data-bs-target="#nav"
  aria-controls="nav"
  aria-expanded="false"
  aria-label="Toggle navigation"
>
  <span class="navbar-toggler-icon"></span>
</button>

<a href="/cart"
  ><i class="bi-cart"></i><span class="visually-hidden">Shopping cart</span></a
>
```

- `visually-hidden`: hidden on screen, but read by screen readers
- Keep the ARIA attributes from the docs' examples when you copy them
- Custom theme colours can break the contrast rules: check them

---

## GDPR and ePrivacy Directive

- GDPR and the ePrivacy Directive set rules on:
  - what user data you may collect
  - how you store it
  - which permissions you need first
- Remember the CDN slide: loading third-party files also shares data.
- Final assignment: review the Dutch GDPR guidelines, ensure basic compliance and document it in your README.
  - [business.gov.nl: How to make your business GDPR compliant](https://business.gov.nl/running-your-business/legal-matters/how-to-make-your-business-gdpr-compliant/#art:gdpr-in-practice)

<!-- Before collecting user data, be aware of these rules and seek additional guidance where appropriate. Basic compliance for the assignment: only collect data you need, store data securely, etc. -->

---

<!-- _class: invert -->

# Workshop: Polderpit Hot Sauce, part 2

---

<!-- _paginate: false -->

![bg](./assets/hot_sauce_devs_quit.png)

---

<style scoped>
  section {
    font-size: 24px;
  }
</style>

## The story continues

- Thanks to your landing page, Polderpit sold out at stand 42.
- With the profits they hired a developer team to build a real site: an overview of all sauces and a detail page per sauce.
- The developers finished the backend. Meanwhile, the founders discovered AI coding tools and kept pushing generated "improvements" straight to `main`.
- The last one, "✨ AI cleaned up HTML", stripped every Bootstrap class from four views.
- The developers quit. The backend still works, but the site looks like it is 1996.
- **Polderpit needs your team to restore the look of the site.**

---

<style scoped>
  section {
    font-size: 22px;
  }
</style>

## Workshop: setup

- In the boilerplate repo, run `git fetch`, switch to the `bootstrap_hot_sauce_exercise` branch and run `docker compose up`
- Work in groups of 4. Each student restores one part, in their own file:

| Student | Part                         | File                                       |
| ------- | ---------------------------- | ------------------------------------------ |
| 1       | Landing page hero            | `app/src/Views/partials/hero.php`          |
| 2       | Landing page layout and grid | `app/src/Views/hot-sauces/index.php`       |
| 3       | Product card                 | `app/src/Views/partials/hot-sauce-card.php` |
| 4       | Product detail page          | `app/src/Views/hot-sauces/show.php`        |

- Rules: Bootstrap classes only (no custom CSS), keep the `htmlspecialchars` escaping, don't change PHP logic
- The assignment lists the task, the Bootstrap docs you need and a target screenshot for each part

---

## No AI today

- An AI tool could add these classes in seconds. That is exactly how Polderpit got here.
- Use this exercise to find your way around the Bootstrap docs:
  - Each part links the doc pages you need
  - Use DevTools to inspect what a class does
- Knowing the docs is what lets you judge (and fix) what a tool produces later.

---

## Showcase

We stop about 20 minutes before the end of class. Each group shows:

- The restored site on desktop and in a phone-sized viewport (DevTools device mode)
- One class you found in the docs that you didn't know before
- One part that was harder than expected

---

## Homework

- Pick a CSS framework for your individual assignment, and create HTML pages for your functionality.
- You now have the tooling to create almost all of your final assignment.
- Build on the backend CRUD functionality you have in place already and start providing layout and style using Bootstrap or a similar framework.

---

## Recap

- Bootstrap gives you ready-made components, form styles and a responsive 12-column grid.
- Columns and utilities are mobile first: a breakpoint class applies from that size up.
- Utility classes (spacing, flexbox) replace most custom CSS.
- Use `bootstrap.bundle.min.js` for components that need JavaScript.
- Check accessibility (labels, alt text, contrast, resizing) and privacy (CDNs, data you collect).

---

<!-- class: invert -->

# Any questions?
