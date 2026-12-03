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

## Contents

- What is Bootstrap?
- Components
- Forms
- Layouts
- Utilities
- Other CSS frameworks
- Accessibility and privacy concerns

---

## Activity: warm up and review

- In the boilerplate repo, run `git fetch` and then switch to the `bootstrap-exercise` branch: [github.com/danpaul/web_development_1_boilerplate](https://github.com/danpaul/web_development_1_boilerplate)
  - Alternatively, switch to the branch on GitHub and download a zip
- Run `docker-compose up`
- Review the routes, controller, models and view models
- Improve the main view (`View/product/index.php`) by moving the header and footer sections into partial view files.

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

<style scoped>
  section {
    font-size: 26px;
  }
</style>

## What is Bootstrap?

- Bootstrap's goal of making web development easier translates to:
  - Consistent look & feel through standard UI components
  - Overrides the browser's default styling
  - Responsive layout through the responsive grid system
- What is responsive?
  - Responsive refers to the layout responding to screen/viewport size. It means to take advantage of large screen "real estate" but also be usable on tablets or even small mobile devices. "Adaptive" layout might have been a better name.

---

## Activity: quick start!

- Use the boilerplate repo's `bootstrap-exercise` branch.
  - Alternatively, if you have a collection of items in your own controller that is ready to be displayed, you can use your assignment code.
- Go to the Bootstrap quickstart guide:
  - [getbootstrap.com/docs/5.3/getting-started/introduction](https://getbootstrap.com/docs/5.3/getting-started/introduction/)
- Use it to add Bootstrap CSS and JS to your page.
- Refresh the page in the browser. Do you notice any differences?
- Explore the Bootstrap docs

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
  p:has(img) {
    display: flex;
    align-items: center;
    gap: 30px;
    margin: 16px 0;
  }
</style>

## Components

Bootstrap comes with easily customizable looks for components like form controls (input fields, buttons), tables, lists and so on:

![h:210 Table markup with class="table"](./assets/table_code.png) → ![h:150 Rendered Bootstrap table](./assets/table_rendered.png)

![h:150 List group markup](./assets/list_group_code.png) → ![h:170 Rendered list group with badges](./assets/list_group_rendered.png)

---

## Demo

![bg contain right:48%](./assets/form_validation_demo.png)

- Add Bootstrap to a page (CDN link)
- Tour components
- Add some elements
- Explore some classes
- Create a decent looking login form with validation

<!-- Demo code: http://localhost/bootstrap_demo.php -->

---

<style scoped>
  section {
    font-size: 24px;
  }
  p:has(img) {
    display: flex;
    justify-content: center;
    align-items: flex-end;
    gap: 30px;
  }
</style>

## Activity: create a product card

- Update the loop in `app\src\Views\product\index.php`
- Using the Bootstrap card docs, create a product card:
  - [getbootstrap.com/docs/5.3/components/card](https://getbootstrap.com/docs/5.3/components/card/)
- Bonus: add a hero section to the top of the page
  - [getbootstrap.com/docs/5.0/examples/heroes](https://getbootstrap.com/docs/5.0/examples/heroes/)

![h:260 Basic product card](./assets/product_card_basic.png) ![h:260 Styled product card with category, price and rating](./assets/product_card_styled.png) ![h:200 Hero section](./assets/hero_section.jpg)

---

## Demo: product card

<!-- app\src\Views\partials\product_card.php -->

---

<!-- class: invert -->

## Bootstrap layout

![w:420 Bootstrap layout](./assets/layout.gif)

[getbootstrap.com/docs/5.3/layout/containers](https://getbootstrap.com/docs/5.3/layout/containers/)

---

<!-- class: lead -->

<style scoped>
  section {
    font-size: 24px;
  }
</style>

## The Bootstrap grid

- Bootstrap provides a grid system for building layouts. When properly implemented, this allows for easy development of layouts that scale well depending on screen/browser size.
- The grid system was developed with support for mobile UIs in mind.
- This 12 column grid system is based on the 960 grid system by Nathan Smith (960.gs), which was itself based on grid layout systems that were used in newspaper and magazine design.

![w:850 12-column grid with col-md-1, 8+4, 4+4+4 and 6+6 rows](./assets/grid_columns.jpg)

---

## Demo

![bg contain right:35%](./assets/breakpoints.png)

- We will explore the grid system
  - Containers (`.container` & `.container-fluid`)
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

![bg contain right:42%](./assets/grid_code.png)

- A Bootstrap grid consists of three main parts:
  - A `container` or `container-fluid` that wraps everything and provides some default container sizing and padding.
  - A `row` which can be divided into columns.
  - Mobile-first columns that specify width as number of columns (out of 12) that should be taken up, above a given breakpoint.
    - In this example, the columns take up all 12 initially (full-width).
    - At the small breakpoint and above, the column takes up 6/12 (50%) of the columns
    - At medium and above 4/12 (33.3%), etc.

---

## Demo: Bootstrap grid

<!-- http://localhost/bootstrap_grid.php -->

---

## Activity: implement a page layout

![bg contain right:25%](./assets/page_layout_desktop.png)

- Using the grid documentation, create a grid for your homepage:
  - [getbootstrap.com/docs/5.3/layout/grid](https://getbootstrap.com/docs/5.3/layout/grid/)
- Make it responsive
- Add nav and footer sections to complete page layout
  - [getbootstrap.com/docs/5.3/components/navbar](https://getbootstrap.com/docs/5.3/components/navbar/)
  - [getbootstrap.com/docs/5.3/examples/footers](https://getbootstrap.com/docs/5.3/examples/footers/)

---

## Assignment discussion

![bg contain right:8%](./assets/page_layout_mobile.png)
![bg contain right:25%](./assets/page_layout_desktop.png)

- What was easy?
- What was difficult?

---

## Assignment

![bg contain right:48%](./assets/assignment_grid_layout.png)

- Use the grid system to create this page (don't use an LLM for this one)
- Lorem ipsum text was generated using [lipsum.com](https://lipsum.com)
- The only custom CSS used is:

```css
div {
  border: 1px solid black;
}
```

---

## Note

![bg contain right:30%](./assets/mobile_friendly.png)

- If you are developing websites, remember that mobile-friendliness influences ranking on Google.
- [search.google.com/test/mobile-friendly](https://search.google.com/test/mobile-friendly)
- Do you know a website that is not mobile friendly?

---

<!-- class: invert -->

## Bootstrap utilities

![w:400 Bootstrap utilities](./assets/utilities.gif)

[getbootstrap.com/docs/5.3/utilities/api](https://getbootstrap.com/docs/5.3/utilities/api/)

---

<!-- class: lead -->

<style scoped>
  section {
    font-size: 26px;
  }
</style>

## Bootstrap utilities

- Bootstrap provides a variety of utility classes for common styling tasks including applying spacing (margin/padding), laying items out with flexbox, applying shadows, borders, and more.
- Utility styling is a common approach that moves styles closer to the things they are styling. This can be beneficial since it becomes clearer which styles are applied to which markup (fewer orphaned styles and fewer accidental side effects when we are making style changes).
- The use of utility styles makes use of an external style sheet very infrequent and almost unnecessary in most cases.

---

## Bootstrap flexbox

![bg contain right:55%](./assets/flex_justify_content.png)

- Flexbox is the standard display property to use for positioning elements on the page.
- Bootstrap provides utilities for common flex positioning tasks.
- [getbootstrap.com/docs/5.1/utilities/flex](https://getbootstrap.com/docs/5.1/utilities/flex/)

---

<style scoped>
  section {
    font-size: 24px;
  }
  p:has(img) {
    display: flex;
    align-items: center;
    gap: 30px;
    margin: 12px 0;
  }
</style>

## Bootstrap responsive flexbox

- Like all Bootstrap classes, flexbox allows adding breakpoints to the classes.
- When added, these styles are applied above that specific breakpoint (mobile first).

![h:110 flex-column flex-md-row markup](./assets/flex_direction_code.png)

![h:200 Below md: items stacked in a column](./assets/flex_direction_column.png) → ![h:110 md and above: items side by side in a row](./assets/flex_direction_row.png)

---

## Bootstrap spacing

- Bootstrap provides spacing utilities for applying margin and padding in a standard way.
- Syntax: `{property}{sides}-{breakpoint}-{size}`
- [getbootstrap.com/docs/5.3/utilities/spacing](https://getbootstrap.com/docs/5.3/utilities/spacing/)

![w:850 Spacing classes with and without breakpoints](./assets/spacing_code.png)

---

## Read the docs!

![bg contain right:35%](./assets/read_the_docs.gif)

- There are many other Bootstrap utilities and components. Spend some time reviewing the docs now and as you need to add additional UI components to your site.
- For standard UI functionality, you should have most of what you need here. Don't reinvent the wheel!

---

<style scoped>
  section {
    font-size: 24px;
  }
</style>

## JavaScript

- Bootstrap also makes use of JavaScript for some components. You might have noticed the link to the separate `.js` file when we included the link to Bootstrap's CSS via CDN earlier.
- The `.js` file contains all of the Bootstrap JavaScript plugins, for dropdowns, popovers, tooltips, modals, toasts et cetera.
- The documentation specifically mentions when something uses a JavaScript plugin. If you use that component, you need to include the `.js` file.

![w:600 Modal docs: "Use Bootstrap's JavaScript modal plugin..."](./assets/modal_docs.png)

---

## Assignment

- Preparation:
  - Clone the starter project from: [github.com/ahrnuld/bootstrap-starter](https://github.com/ahrnuld/bootstrap-starter)
- Then:
  - We will add a navbar with a hamburger menu (requires JavaScript)
  - Add a nice banner that welcomes the visitor to the page

---

<style scoped>
  p:has(img) {
    display: flex;
    justify-content: center;
    align-items: flex-end;
    gap: 20px;
  }
</style>

## Assignment

Turn `index.php` into a responsive webpage that is usable on mobile phone, tablet, laptop and desktop screen. Feel free to add custom CSS in `style.css` to get those details looking perfect.

![h:380 Store on mobile](./assets/store_mobile.png) ![h:290 Store on laptop](./assets/store_laptop.png) ![h:260 Store on desktop](./assets/store_desktop.png)

---

<style scoped>
  p:has(img) {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 60px;
  }
</style>

## Reminder: media queries

To make our images smaller and floating on the left side on mobile devices, a media query was used.

![h:180 .product-card img default styles](./assets/product_card_img_css.png) ![h:260 Media query for max-width 768px](./assets/media_query_css.png)

---

<style scoped>
  section {
    font-size: 26px;
  }
</style>

## Icons

![bg contain right:38%](./assets/social_icons.png)

- For icons (like the social media icons) we can make use of FontAwesome.
- Let's add FontAwesome to the page.
- Can you make the icons highlight when you mouseover them?
- Alternative: you can use Bootstrap icons. Just select the icon you want and copy/paste the SVG:
  - [icons.getbootstrap.com](https://icons.getbootstrap.com/)
  - Put these in a location, i.e. `Views/partials/icons`

---

<style scoped>
  section {
    font-size: 26px;
  }
</style>

## Other CSS frameworks

- There are other CSS frameworks out there, such as Foundation, Materialize, Bulma and more.
- A popular choice is [tailwindcss.com](https://tailwindcss.com/).
- Tailwind works by providing utility classes for everything, instead of complete components like Bootstrap.

```html
<!-- Bootstrap -->
<div class="alert-danger">

<!-- Tailwind -->
<div class="m-4 p-4 bg-red-200 border-red-400 rounded-lg">
```

---

## Accessibility and privacy considerations

- By making our website responsive and functional on all devices, we have already made steps toward improving our website's accessibility.
- In addition to the ethical benefit there are legal requirements which may be relevant. The Web Content Accessibility Guidelines (WCAG) are the standard guidelines for achieving website accessibility.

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
- Allow text resizing without breaking layouts
- Follow the design rules for accessibility (minimum text size & contrast ratio)

---

<style scoped>
  section {
    font-size: 24px;
  }
</style>

## GDPR and ePrivacy Directive

- The General Data Protection Regulation (GDPR) and ePrivacy Directive have implications about what user data you are allowed to collect, how you maintain that data and what permissions you must receive before collecting that data.
- Before collecting user data, you should be aware of these guidelines and seek additional guidance where appropriate.
- For the final assignment, you should review the Netherlands guidelines on GDPR and ensure basic compliance (only collecting needed data, storing data securely, etc.). Document your efforts in your assignment README.
  - [business.gov.nl: How to make your business GDPR compliant](https://business.gov.nl/running-your-business/legal-matters/how-to-make-your-business-gdpr-compliant/#art:gdpr-in-practice)

---

## Homework

- Pick a CSS framework for your individual assignment, and create HTML pages for your functionality.
- You now have the tooling to create almost all of your final assignment.
- Build on the backend CRUD functionality you have in place already and start providing layout and style using Bootstrap or a similar framework.

---

<!-- class: invert -->

# Any questions?
