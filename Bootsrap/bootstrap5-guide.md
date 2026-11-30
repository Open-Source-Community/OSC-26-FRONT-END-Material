# Bootstrap 5 – From Basics to Responsive Web Design

A practical reference for beginners. Every section starts with a short explanation, then shows realistic examples with comments that explain **why** each class is used.

**Contents**

1. [Introduction to Bootstrap](#1-introduction-to-bootstrap)
2. [Bootstrap Utilities](#2-bootstrap-utilities)
3. [Bootstrap Components](#3-bootstrap-components)
4. [Bootstrap Forms](#4-bootstrap-forms)
5. [Bootstrap Grid System](#5-bootstrap-grid-system)
6. [Navbar, Nav and Nav Tabs](#6-navbar-nav-and-nav-tabs-research--discovery)
7. [ScrollSpy](#7-scrollspy-research--discovery)
8. [Responsive Design & Breakpoints](#8-responsive-design--breakpoints)
9. [Practical Activity Solutions](#9-practical-activity-solutions)

---

## 1. Introduction to Bootstrap

### What is Bootstrap?

Bootstrap is a free, open-source front-end framework made of two parts:

- **CSS**: a large library of ready-made classes (`btn`, `card`, `row`, `text-center`…).
- **JavaScript**: small scripts that power interactive components (collapsing navbar, tabs, ScrollSpy, modals…).

### Why do we use Bootstrap?

| Without Bootstrap | With Bootstrap |
|---|---|
| You write every style yourself | You add classes to HTML |
| Responsive layouts need many media queries | Responsive grid built in (`col-md-6`) |
| Buttons, cards, navbars built from scratch | Pre-designed, consistent components |
| Browser differences to debug | Normalized across modern browsers |

### How to include Bootstrap using the CDN

A CDN (Content Delivery Network) lets you use Bootstrap without downloading anything. You add one `<link>` for CSS and one `<script>` for JavaScript.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <!-- WHY: without this tag phones pretend to be 980px wide and responsive classes won't work -->
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>My First Bootstrap Page</title>

  <!-- Bootstrap CSS: goes in <head> so the page is styled as soon as it renders -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<body>
  <h1 class="text-center text-primary mt-4">Hello, Bootstrap!</h1>
  <button class="btn btn-success d-block mx-auto">Click me</button>

  <!-- Bootstrap JS Bundle: goes at the end of <body> so it doesn't block rendering -->
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

### Bootstrap CSS vs. JavaScript Bundle

| File | What it gives you | Needed for |
|---|---|---|
| `bootstrap.min.css` | All styles and layout classes | Everything visual: grid, buttons, cards, utilities |
| `bootstrap.bundle.min.js` | Bootstrap JS **plus Popper** (positioning engine) | Navbar collapse, tabs, ScrollSpy, dropdowns, modals, tooltips |

> **Tip:** Use the **bundle**, not `bootstrap.min.js`. The bundle already includes Popper, so dropdowns and tooltips work without an extra file. A page with only static content (grid, cards, utilities) works with the CSS alone.

### Understanding Bootstrap's ready-made classes

Bootstrap classes follow patterns. Once you see the pattern you can guess new classes:

| Pattern | Meaning | Example |
|---|---|---|
| `component` | Base class | `btn`, `card`, `alert` |
| `component-variant` | Color / style variant | `btn-primary`, `alert-warning` |
| `property-size` | Utility with a scale | `mt-3`, `fs-5`, `w-50` |
| `property-breakpoint-value` | Responsive utility | `d-lg-none`, `col-md-6` |

```html
<!-- Base class "btn" gives shape and padding; "btn-danger" adds the red color.
     You almost always combine a base class with a variant. -->
<button class="btn btn-danger">Delete account</button>
```

---

## 2. Bootstrap Utilities

Utilities are small, single-purpose classes. Instead of writing CSS, you stack them on an element.

### Background colors

| Class | Look |
|---|---|
| `bg-primary` | Blue |
| `bg-success` | Green |
| `bg-dark` | Near-black |
| `bg-light` | Light grey |

### Text colors, alignment and fonts

| Class | Purpose |
|---|---|
| `text-primary` / `text-secondary` | Blue / grey text |
| `text-white` | White text (use on dark backgrounds) |
| `text-start` / `text-center` / `text-end` | Left / center / right (they flip automatically in RTL languages, unlike `text-left`) |
| `fw-bold` / `fw-normal` | Bold / normal weight |
| `fs-1` … `fs-6` | Font size, `fs-1` is the largest |

```html
<!-- A status banner for a food-delivery app -->
<!-- bg-success: green = good news. text-white: keeps contrast readable on green. -->
<div class="bg-success text-white text-center fw-bold fs-5 py-2">
  Your order is on its way!
</div>

<!-- A subtle footer note: bg-light + text-secondary = low-emphasis information -->
<p class="bg-light text-secondary text-end fs-6 p-2 mb-0">
  Last updated 2 minutes ago
</p>

<!-- bg-dark with a big heading for a page title strip -->
<h1 class="bg-dark text-white fs-1 fw-normal p-3">Dashboard</h1>
```

### Margin and padding

**Format:** `{property}{side}-{size}`

- **Property:** `m` = margin (space *outside* the element), `p` = padding (space *inside*).
- **Side:** `t` top · `b` bottom · `s` start (left in LTR) · `e` end (right in LTR) · `x` left+right · `y` top+bottom · *(blank)* all four sides.
- **Size:** `0`, `1` (0.25rem), `2` (0.5rem), `3` (1rem), `4` (1.5rem), `5` (3rem), plus `auto` for margins.

```html
<!-- Notification card: padding = breathing room INSIDE, margin = distance from neighbours OUTSIDE -->
<div class="bg-light p-4 mb-3 border">
  <!-- px-3 py-1: more horizontal than vertical padding gives a pill shape -->
  <span class="bg-primary text-white px-3 py-1">New message</span>
  <!-- ms-3: space only on the start side, pushes the text away from the label -->
  <span class="ms-3">From Mariam</span>
</div>

<!-- mx-auto centers a block element with a set width (margin left/right = auto) -->
<div class="bg-dark text-white w-50 mx-auto p-3 text-center">Centered box</div>

<!-- me-2 puts space on the end of the first button, so the buttons don't touch -->
<button class="btn btn-primary me-2">Save</button>
<button class="btn btn-secondary">Cancel</button>
```

### Width utilities

`w-25`, `w-50`, `w-75`, `w-100` set width as a percentage of the **parent**.

```html
<!-- A skill progress look-alike: widths show relative amounts -->
<div class="bg-light mb-2"><div class="bg-primary text-white w-75 px-2">HTML 75%</div></div>
<div class="bg-light mb-2"><div class="bg-success text-white w-50 px-2">CSS 50%</div></div>
<div class="bg-light"><div class="bg-dark text-white w-25 px-2">JS 25%</div></div>

<!-- w-100 on a button makes a full-width mobile-style "Pay now" button -->
<button class="btn btn-success w-100">Pay now</button>
```

### Display utilities

| Class | Result |
|---|---|
| `d-none` | Element is hidden completely |
| `d-block` | Element is a block (takes the full row) |
| `d-flex` | Children line up in a row (flexbox) |

```html
<!-- d-flex puts the avatar and the text side by side without writing CSS.
     gap-3 adds space between the flex children. align-items-center centers them vertically. -->
<div class="d-flex align-items-center gap-3 p-3 bg-light">
  <div class="bg-primary rounded-circle" style="width:48px;height:48px"></div>
  <div>
    <div class="fw-bold">Omar Khaled</div>
    <small class="text-secondary">Online</small>
  </div>
</div>
```

### Responsive display classes

```html
<!-- Shown ONLY on large screens (≥992px). d-none hides it by default (mobile first), d-lg-block reveals it from lg up. -->
<div class="d-none d-lg-block bg-primary text-white p-3">Desktop sidebar</div>

<!-- Shown ONLY on screens smaller than lg. d-block shows it by default, d-lg-none hides it from lg up. -->
<div class="d-block d-lg-none bg-dark text-white p-3">Mobile menu button</div>
```

### How responsive utilities work across breakpoints

A responsive class has the form `{property}-{breakpoint}-{value}`. It applies **from that breakpoint and wider**.

| Breakpoint | Infix | Applies from |
|---|---|---|
| Extra small | *(none)* | 0px (all screens) |
| Small | `sm` | ≥ 576px |
| Medium | `md` | ≥ 768px |
| Large | `lg` | ≥ 992px |
| Extra large | `xl` | ≥ 1200px |
| Extra extra large | `xxl` | ≥ 1400px |

Reading `d-none d-lg-block` step by step:

1. `d-none`: on every screen, hide it.
2. `d-lg-block`: from 992px upward, show it as a block (this overrides step 1).

Result: hidden on phones and tablets, visible on desktops.

---

## 3. Bootstrap Components

Components are pre-designed UI pieces: a base class plus optional variants.

### Buttons

```html
<!-- Solid buttons: color communicates meaning -->
<button class="btn btn-primary">Enroll</button>        <!-- main action -->
<button class="btn btn-success">Download certificate</button> <!-- positive action -->

<!-- Outline: same color, transparent fill → a lower-priority "secondary" action -->
<button class="btn btn-outline-primary">Preview course</button>

<!-- Size variants: btn-sm, btn-lg -->
<button class="btn btn-primary btn-lg">Start free trial</button>
```

### Cards

A card is a flexible content box. Its parts: `card-header` (top strip), `card-body` (main area), `card-title`, `card-text`, `card-footer` (bottom strip).

```html
<!-- A recipe card -->
<!-- style="max-width" keeps the card from stretching on wide screens -->
<div class="card" style="max-width: 20rem;">
  <div class="card-header bg-warning fw-bold">Dessert · 25 min</div>  <!-- category label -->
  <div class="card-body">
    <h5 class="card-title">Basbousa</h5>                              <!-- title with correct spacing -->
    <p class="card-text">Semolina cake soaked in sweet syrup, topped with almonds.</p>
    <a href="#" class="btn btn-outline-primary">View recipe</a>
  </div>
  <div class="card-footer text-muted small">Serves 6</div>             <!-- small meta info -->
</div>
```

### Badges

```html
<!-- A badge inside a heading: ms-2 spaces it from the text -->
<h4>Inbox <span class="badge bg-primary ms-2">4</span></h4>

<!-- Status tags in a task list: color = state -->
<p>Homework 3 <span class="badge bg-success">Submitted</span></p>
<p>Homework 4 <span class="badge bg-warning text-dark">Pending</span></p>
<!-- text-dark: yellow background needs dark text for contrast -->
```

### Alerts

```html
<!-- Alerts give feedback after an action. Choose the color by meaning. -->
<div class="alert alert-success" role="alert">Your password was changed successfully.</div>
<div class="alert alert-warning" role="alert">Your subscription ends in 3 days.</div>
<!-- role="alert" lets screen readers announce the message -->
```

### Navbar basics

| Class | Role |
|---|---|
| `navbar` | Base class for the whole bar |
| `navbar-expand-lg` | Links show in a row from `lg` up; below `lg` they collapse |
| `navbar-brand` | Logo / site name |
| `navbar-nav` | The list of links |
| `nav-link` | Each link |
| `navbar-toggler` | The ☰ hamburger button (visible only when collapsed) |
| `collapse navbar-collapse` | The container that is hidden/shown by the toggler |
| `data-bs-toggle="collapse"` + `data-bs-target="#id"` | Tell Bootstrap's JS which element the button opens |

```html
<nav class="navbar navbar-expand-lg bg-dark navbar-dark">
  <div class="container">
    <a class="navbar-brand" href="#">BookNest</a>

    <!-- Hamburger: on small screens clicking it expands the element with id="mainMenu" -->
    <button class="navbar-toggler" type="button"
            data-bs-toggle="collapse" data-bs-target="#mainMenu"
            aria-controls="mainMenu" aria-expanded="false" aria-label="Toggle navigation">
      <span class="navbar-toggler-icon"></span>
    </button>

    <!-- This block is hidden on mobile until the button is clicked -->
    <div class="collapse navbar-collapse" id="mainMenu">
      <ul class="navbar-nav ms-auto">  <!-- ms-auto pushes the links to the right -->
        <li class="nav-item"><a class="nav-link active" href="#">Library</a></li>
        <li class="nav-item"><a class="nav-link" href="#">Authors</a></li>
        <li class="nav-item"><a class="nav-link" href="#">Cart</a></li>
      </ul>
    </div>
  </div>
</nav>
```

### Responsive navbar behavior

| Screen | What you see | Why |
|---|---|---|
| Below `lg` (< 992px) | Brand + ☰ button; links hidden | `.collapse` hides the links; `navbar-toggler` is shown |
| `lg` and wider | Brand + links in a row; no ☰ | `navbar-expand-lg` turns off the collapse and hides the toggler |

Change `lg` to `md` or `xl` to choose when the navbar expands. Without the Bootstrap JS bundle, the ☰ button will do nothing.

---

## 4. Bootstrap Forms

| Class | Used on | Purpose |
|---|---|---|
| `form-label` | `<label>` | Spacing + style for labels |
| `form-control` | `<input>`, `<textarea>` | Full-width, styled text fields |
| `form-select` | `<select>` | Styled dropdown |
| `form-check` | wrapper `<div>` | Groups a checkbox/radio with its label |
| `form-check-input` | `<input type="checkbox/radio">` | Styled checkbox/radio |
| `form-check-label` | `<label>` | Label next to a check |
| `mb-3` | wrapper `<div>` | Vertical space between fields |

### Simple registration form

```html
<form class="container my-5" style="max-width: 480px;">
  <h2 class="mb-4">Join a Course</h2>

  <!-- mb-3 on each wrapper creates equal spacing between fields -->
  <div class="mb-3">
    <!-- for="name" matches id="name": clicking the label focuses the input -->
    <label for="name" class="form-label">Full name</label>
    <input type="text" class="form-control" id="name" placeholder="Nour Hassan" required>
  </div>

  <div class="mb-3">
    <label for="email" class="form-label">Email address</label>
    <!-- type="email" gives free browser validation -->
    <input type="email" class="form-control" id="email" placeholder="nour@example.com" required>
  </div>

  <div class="mb-3">
    <label for="course" class="form-label">Course</label>
    <select class="form-select" id="course" required>
      <option value="" selected disabled>Choose a course…</option>
      <option>HTML &amp; CSS</option>
      <option>JavaScript</option>
      <option>Bootstrap 5</option>
    </select>
  </div>

  <!-- form-check groups the checkbox and its label so they align correctly -->
  <div class="form-check mb-3">
    <input class="form-check-input" type="checkbox" id="newsletter">
    <label class="form-check-label" for="newsletter">Send me weekly tips</label>
  </div>

  <!-- w-100 makes a full-width submit button, comfortable to tap on mobile -->
  <button type="submit" class="btn btn-primary w-100">Register</button>
</form>
```

**Radio buttons** (choose one) work the same way; give them the same `name`:

```html
<div class="form-check">
  <input class="form-check-input" type="radio" name="level" id="beginner" checked>
  <label class="form-check-label" for="beginner">Beginner</label>
</div>
<div class="form-check">
  <input class="form-check-input" type="radio" name="level" id="advanced">
  <label class="form-check-label" for="advanced">Advanced</label>
</div>
```

---

## 5. Bootstrap Grid System

The grid is built on flexbox and works in a fixed chain:

```
container  →  row  →  col
```

| Element | Purpose |
|---|---|
| `container` | Centers content and sets a max-width that changes per breakpoint |
| `container-fluid` | Always 100% of the screen width (good for navbars, full-bleed layouts) |
| `row` | Wraps columns; cancels the container's padding so columns align properly |
| `col-*` | A column: takes some of the **12** available parts |

| | `container` | `container-fluid` |
|---|---|---|
| Width | Fixed steps (540, 720, 960, 1140, 1320px) | 100% |
| Side margins | Grows on big screens | None |
| Use for | Readable page content | Dashboards, full-width bars |

### Column sizing (12-column grid)

```html
<div class="container">
  <!-- Columns in one row add up to 12. Wrap to a new line when they exceed 12. -->
  <div class="row mb-3">
    <div class="col-4 bg-primary text-white">col-4 (⅓)</div>
    <div class="col-8 bg-dark text-white">col-8 (⅔)</div>
  </div>

  <div class="row mb-3">
    <div class="col-3 bg-success text-white">col-3</div>
    <div class="col-6 bg-dark text-white">col-6</div>
    <div class="col-3 bg-success text-white">col-3</div>
  </div>

  <!-- Plain "col" = equal share of the remaining space, no math needed -->
  <div class="row">
    <div class="col bg-light border">col</div>
    <div class="col bg-light border">col</div>
    <div class="col bg-light border">col</div>
  </div>

  <!-- col-12 = full width, one column per row -->
  <div class="row mt-3"><div class="col-12 bg-warning">col-12</div></div>
</div>
```

### Breakpoints and responsive columns

`col-12 col-md-6 col-lg-4` read mobile-first:

| Screen | Active class | Columns per row |
|---|---|---|
| Phone (< 768px) | `col-12` | 1 (12/12) |
| Tablet (≥ 768px) | `col-md-6` | 2 (6/12) |
| Desktop (≥ 992px) | `col-lg-4` | 3 (4/12) |

```html
<!-- Product grid for a small shop -->
<div class="container">
  <div class="row g-4">  <!-- g-4 adds gutters (spacing) between all columns -->
    <div class="col-12 col-md-6 col-lg-4"><div class="card card-body">🎧 Headphones</div></div>
    <div class="col-12 col-md-6 col-lg-4"><div class="card card-body">⌚ Smartwatch</div></div>
    <div class="col-12 col-md-6 col-lg-4"><div class="card card-body">📷 Camera</div></div>
  </div>
</div>
```

### Gutters

Gutters are the gaps between columns.

| Class | Meaning |
|---|---|
| `g-0` … `g-5` | Gap horizontally **and** vertically |
| `gx-*` | Horizontal gap only |
| `gy-*` | Vertical gap only |

```html
<!-- gx-2 gy-5: tight side-by-side, but roomy when columns stack on mobile -->
<div class="row gx-2 gy-5">
  <div class="col-12 col-md-6"><div class="p-3 bg-light border">A</div></div>
  <div class="col-12 col-md-6"><div class="p-3 bg-light border">B</div></div>
</div>
```

### Different layouts at different sizes

```html
<!-- Blog layout: main article + sidebar -->
<div class="container">
  <div class="row g-4">
    <!-- Mobile: stacked. Desktop: article takes 8 of 12 parts. -->
    <main class="col-12 col-lg-8">
      <h2>Article</h2>
      <p>Long content…</p>
    </main>
    <!-- Sidebar takes the remaining 4 parts from lg up. order-first on mobile is possible too. -->
    <aside class="col-12 col-lg-4 bg-light p-3">
      <h5>Related posts</h5>
    </aside>
  </div>
</div>
```

---

## 6. Navbar, Nav and Nav Tabs (Research & Discovery)

> This section introduces the ideas. For every option, see the official docs: <https://getbootstrap.com/docs/5.3/components/navs-tabs/>

### Nav, nav-item, nav-link

`nav` is a plain list of links, with no background and no collapsing behavior (unlike `navbar`).

```html
<ul class="nav">
  <li class="nav-item"><a class="nav-link active" href="#">Overview</a></li>
  <li class="nav-item"><a class="nav-link" href="#">Reviews</a></li>
  <!-- disabled greys out and blocks clicks -->
  <li class="nav-item"><a class="nav-link disabled" aria-disabled="true">Coming soon</a></li>
</ul>
```

### nav-tabs vs nav-pills

| Style | Class | Looks like |
|---|---|---|
| Tabs | `nav nav-tabs` | Folder tabs with a bottom border |
| Pills | `nav nav-pills` | Rounded buttons; the active one is filled |

### A working Nav Tabs example

How it works:

1. Each tab button has `data-bs-toggle="tab"` (mark it as a tab trigger) and `data-bs-target="#paneId"` (which pane to show).
2. Each pane has the matching `id` and the class `tab-pane`, all inside one `tab-content` wrapper.
3. When a tab is clicked, Bootstrap's JS removes `active` from the old tab/pane and adds it to the new ones. **No custom JavaScript needed.**
4. `fade` animates the switch; `show active` marks the pane visible at page load.

```html
<!-- Product page: switch between Description, Specs and Reviews -->
<ul class="nav nav-tabs" id="productTabs" role="tablist">
  <li class="nav-item" role="presentation">
    <!-- "active" = this tab is selected at load -->
    <button class="nav-link active" data-bs-toggle="tab" data-bs-target="#desc" type="button" role="tab">Description</button>
  </li>
  <li class="nav-item" role="presentation">
    <button class="nav-link" data-bs-toggle="tab" data-bs-target="#specs" type="button" role="tab">Specs</button>
  </li>
  <li class="nav-item" role="presentation">
    <button class="nav-link" data-bs-toggle="tab" data-bs-target="#reviews" type="button" role="tab">Reviews</button>
  </li>
</ul>

<div class="tab-content border border-top-0 p-3">
  <!-- id must match data-bs-target above (without needing "#" in the id itself) -->
  <div class="tab-pane fade show active" id="desc" role="tabpanel">Lightweight laptop for students.</div>
  <div class="tab-pane fade" id="specs" role="tabpanel">16GB RAM · 512GB SSD · 14" screen</div>
  <div class="tab-pane fade" id="reviews" role="tabpanel">⭐⭐⭐⭐☆ 4.3 from 128 reviews</div>
</div>
```

Switch the style to pills by changing only `nav-tabs` → `nav-pills` (and drop the border classes on `tab-content`).

### Responsive navbar behavior (recap)

`navbar-expand-lg` + `navbar-toggler` + `collapse navbar-collapse` + `data-bs-toggle="collapse"` + `data-bs-target="#id"`. See [Section 3](#navbar-basics) for the full example. All the interactivity comes from the JavaScript bundle.

---

## 7. ScrollSpy (Research & Discovery)

ScrollSpy watches the scroll position and automatically adds `active` to the nav link of the section currently in view. Docs: <https://getbootstrap.com/docs/5.3/components/scrollspy/>

### Required pieces

| Attribute / class | Where | Purpose |
|---|---|---|
| `data-bs-spy="scroll"` | The scrolling element (usually `<body>`) | Turns ScrollSpy on |
| `data-bs-target="#navId"` | Same element | Which nav's links to update |
| `data-bs-offset="80"` | Same element | Activates a section a bit **earlier/later**, to account for a fixed navbar (note: in Bootstrap 5.3 the newer `data-bs-root-margin` replaces it, but `data-bs-offset` still works) |
| `tabindex="0"` | Scrollable boxes (not `<body>`) | Makes a scrollable box keyboard-accessible |
| `href="#section-id"` | Each nav link | Must **exactly match** a section's `id` |
| `sticky-top` | The navbar | Keeps it visible while scrolling |

### Link ↔ section relationship

```html
<a class="nav-link" href="#pricing">Pricing</a>   <!-- link says: "I belong to #pricing" -->
...
<section id="pricing">…</section>                   <!-- section answers: "I am #pricing" -->
```

If an `id` is misspelled, that link will never activate.

### Practical example: sticky navbar + ScrollSpy on the whole page

```html
<!-- data-bs-spy on <body>: the page itself is the scrolling area -->
<body data-bs-spy="scroll" data-bs-target="#siteNav" data-bs-offset="80" tabindex="0">

  <!-- sticky-top: stays at the top while the user scrolls; id="siteNav" is referenced by data-bs-target -->
  <nav id="siteNav" class="navbar navbar-expand-md bg-white shadow-sm sticky-top">
    <div class="container">
      <a class="navbar-brand" href="#features">SaaSify</a>
      <ul class="navbar-nav flex-row gap-3">
        <li class="nav-item"><a class="nav-link" href="#features">Features</a></li>
        <li class="nav-item"><a class="nav-link" href="#pricing">Pricing</a></li>
        <li class="nav-item"><a class="nav-link" href="#faq">FAQ</a></li>
      </ul>
    </div>
  </nav>

  <!-- min-vh-100 makes each section tall enough to scroll; scroll-margin-top stops the sticky navbar covering the heading when jumping -->
  <section id="features" class="min-vh-100 p-5 bg-light"  style="scroll-margin-top:70px"><h2>Features</h2></section>
  <section id="pricing"  class="min-vh-100 p-5 bg-white"  style="scroll-margin-top:70px"><h2>Pricing</h2></section>
  <section id="faq"      class="min-vh-100 p-5 bg-light"  style="scroll-margin-top:70px"><h2>FAQ</h2></section>

</body>
```

**What happens while scrolling:** at the top, **Features** has the `active` class. As **Pricing** reaches the offset zone near the top of the viewport, Bootstrap removes `active` from Features and adds it to Pricing. The `active` class is styled by `nav-link` automatically (darker/bolder), so you don't write any JS.

---

## 8. Responsive Design & Breakpoints

### Mobile-first

Bootstrap's styles are written for the **smallest screen first**. Breakpoint classes (`md`, `lg`…) add changes as the screen grows. Benefits: phones get the simplest layout, and you only write what changes.

### Styles carry upward unless overridden

A class **without** a breakpoint applies at every size. A breakpoint class applies at that size **and above**, until another larger breakpoint overrides it.

```html
<!-- Reading from small → large:
     col-12     : 1 per row      (phones, and continues up until overridden)
     col-sm-6   : 2 per row      (≥576px; replaces col-12)
     col-xl-3   : 4 per row      (≥1200px; replaces col-sm-6)
     On md and lg nothing new is defined, so col-sm-6 (inherited) still applies. -->
<div class="row g-3">
  <div class="col-12 col-sm-6 col-xl-3">A</div>
  <div class="col-12 col-sm-6 col-xl-3">B</div>
  <div class="col-12 col-sm-6 col-xl-3">C</div>
  <div class="col-12 col-sm-6 col-xl-3">D</div>
</div>
```

The same idea works for padding and text alignment:

> ⚠️ **Heads-up:** `fs-*` font sizes have no breakpoint versions (there is no `fs-md-3`). Use responsive spacing (`p-2 p-md-4`) and alignment (`text-md-start`) instead.

```html
<!-- Padding and alignment change at md -->
<div class="p-2 p-md-5 text-center text-md-start bg-light">
  Compact and centered on phones; roomy and left-aligned from tablet up.
</div>
```

### Responsive visibility

| Goal | Classes |
|---|---|
| Show only on desktop (≥ lg) | `d-none d-lg-block` |
| Show only on mobile/tablet (< lg) | `d-block d-lg-none` |
| Hide only on tablets (md) | `d-md-none d-lg-block` |

```html
<!-- Same page, two navigation styles -->
<nav class="d-none d-lg-flex gap-4 p-3 bg-dark text-white">   <!-- full menu on desktop -->
  <a class="text-white" href="#">Home</a><a class="text-white" href="#">Shop</a><a class="text-white" href="#">Help</a>
</nav>
<button class="btn btn-dark d-lg-none">☰ Menu</button>         <!-- single button below lg -->
```

### How the grid changes across devices

| Device | Width | `col-12 col-md-6 col-lg-3` layout |
|---|---|---|
| Mobile | < 768px | 1 column (stacked) |
| Tablet | 768–991px | 2 columns |
| Desktop | ≥ 992px | 4 columns |

```html
<!-- Dashboard stat tiles that re-flow from 1 → 2 → 4 columns -->
<div class="container">
  <div class="row g-3">
    <div class="col-12 col-md-6 col-lg-3"><div class="p-4 bg-primary text-white rounded">Visits<br><b class="fs-3">12.4k</b></div></div>
    <div class="col-12 col-md-6 col-lg-3"><div class="p-4 bg-success text-white rounded">Sales<br><b class="fs-3">860</b></div></div>
    <div class="col-12 col-md-6 col-lg-3"><div class="p-4 bg-warning rounded">Refunds<br><b class="fs-3">14</b></div></div>
    <div class="col-12 col-md-6 col-lg-3"><div class="p-4 bg-dark text-white rounded">Rating<br><b class="fs-3">4.8</b></div></div>
  </div>
</div>
```

To test: open the page, press **F12**, toggle the device toolbar, and resize.

---

## 9. Practical Activity Solutions

### Example 1: Responsive Profile Card

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Profile Card</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
</head>
<!-- bg-light: soft page background; min-vh-100 + d-flex + align-items-center centers the card vertically -->
<body class="bg-light min-vh-100 d-flex align-items-center">
  <div class="container">
    <div class="row justify-content-center">  <!-- justify-content-center centers the column horizontally -->

      <!-- Responsive sizing: nearly full width on phones, narrower as the screen grows -->
      <div class="col-11 col-sm-8 col-md-6 col-lg-4">
        <div class="card border-0 shadow text-center">

          <!-- A colored cover strip made only with utilities -->
          <div class="bg-primary rounded-top" style="height: 90px;"></div>

          <div class="card-body pt-0 px-4 pb-4">
            <!-- rounded-circle + fixed size + negative margin: avatar overlaps the cover -->
            <img src="https://i.pravatar.cc/200?img=47" alt="Profile photo of Laila Mostafa"
                 class="rounded-circle border border-4 border-white shadow-sm"
                 width="110" height="110" style="margin-top:-55px;">

            <h4 class="card-title fw-bold mt-3 mb-0">Laila Mostafa</h4>
            <p class="text-secondary mb-3">Frontend Developer · Cairo</p>

            <p class="card-text px-md-3">
              I turn Figma designs into fast, accessible, responsive websites.
            </p>

            <!-- Badges: small skill tags. me-1 spaces them, text-dark keeps the yellow one readable -->
            <div class="mb-4">
              <span class="badge bg-primary me-1">HTML</span>
              <span class="badge bg-success me-1">CSS</span>
              <span class="badge bg-warning text-dark me-1">JavaScript</span>
              <span class="badge bg-dark">Bootstrap</span>
            </div>

            <!-- d-grid + gap-2: buttons fill the width and stack on mobile.
                 d-sm-flex: side by side from sm and up. -->
            <div class="d-grid gap-2 d-sm-flex justify-content-sm-center">
              <button class="btn btn-primary px-4">Follow</button>
              <button class="btn btn-outline-primary px-4">Message</button>
            </div>
          </div>

          <!-- Footer: three stats in one row using the grid -->
          <div class="card-footer bg-white border-0 pb-4">
            <div class="row text-center">
              <div class="col"><div class="fw-bold">48</div><small class="text-secondary">Projects</small></div>
              <div class="col"><div class="fw-bold">2.1k</div><small class="text-secondary">Followers</small></div>
              <div class="col"><div class="fw-bold">310</div><small class="text-secondary">Following</small></div>
            </div>
          </div>

        </div>
      </div>
    </div>
  </div>

  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

---

### Example 2: Responsive Courses Website (one page)

This combines: responsive sticky navbar, hero, grid of cards (4 / 2 / 1), nav tabs for categories, About, contact form, footer, and ScrollSpy. Save as `index.html` and open it in a browser.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>CodeNest – Learn Web Skills</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">

  <style>
    /* Only a little custom CSS, for things utilities can't do */
    section { scroll-margin-top: 70px; }               /* sticky navbar won't hide headings after clicking a link */
    .hero { background: linear-gradient(135deg, #4f46e5, #db2777); }  /* gradient hero */
    .course-card { transition: transform .2s; }
    .course-card:hover { transform: translateY(-6px); }  /* small "lift" on hover */
  </style>
</head>

<!-- ScrollSpy on <body>: watches scrolling and updates the links inside #mainNav.
     data-bs-offset="80" ≈ the navbar height, so a section is "active" once it passes under the navbar. -->
<body data-bs-spy="scroll" data-bs-target="#mainNav" data-bs-offset="80" tabindex="0">

  <!-- ============ NAVBAR ============ -->
  <!-- sticky-top: always visible. navbar-expand-lg: collapses into ☰ below 992px. -->
  <nav id="mainNav" class="navbar navbar-expand-lg navbar-dark bg-dark sticky-top shadow">
    <div class="container">
      <a class="navbar-brand fw-bold" href="#home">🎓 CodeNest</a>

      <button class="navbar-toggler" type="button" data-bs-toggle="collapse"
              data-bs-target="#navMenu" aria-controls="navMenu" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
      </button>

      <div class="collapse navbar-collapse" id="navMenu">
        <!-- ms-auto: links aligned to the right on desktop.
             Each href matches a section id below; that is how ScrollSpy knows which link to highlight. -->
        <ul class="navbar-nav ms-auto">
          <li class="nav-item"><a class="nav-link" href="#home">Home</a></li>
          <li class="nav-item"><a class="nav-link" href="#courses">Courses</a></li>
          <li class="nav-item"><a class="nav-link" href="#about">About</a></li>
          <li class="nav-item"><a class="nav-link" href="#contact">Contact</a></li>
        </ul>
      </div>
    </div>
  </nav>

  <!-- ============ HERO ============ -->
  <header id="home" class="hero text-white text-center d-flex align-items-center" style="min-height: 80vh;">
    <div class="container py-5">
      <span class="badge bg-light text-dark mb-3">New · Spring 2026 cohort</span>
      <h1 class="display-4 fw-bold">Learn to build the web, one project at a time</h1>
      <!-- w-75 + mx-auto: keeps the paragraph at a comfortable reading width -->
      <p class="lead w-75 mx-auto my-4">Short, practical courses for beginners. Finish each one with something you can show on your portfolio.</p>
      <a href="#courses" class="btn btn-light btn-lg px-5 me-2 mb-2">Browse courses</a>
      <a href="#contact" class="btn btn-outline-light btn-lg px-5 mb-2">Register</a>
    </div>
  </header>

  <!-- ============ COURSES ============ -->
  <section id="courses" class="py-5">
    <div class="container">
      <h2 class="fw-bold text-center mb-1">Our Courses</h2>
      <p class="text-secondary text-center mb-4">Pick a category</p>

      <!-- Nav pills as category switcher; each button targets a tab-pane below -->
      <ul class="nav nav-pills justify-content-center mb-4" id="courseTabs" role="tablist">
        <li class="nav-item" role="presentation">
          <button class="nav-link active" data-bs-toggle="tab" data-bs-target="#tab-web" type="button" role="tab">💻 Web Development</button>
        </li>
        <li class="nav-item" role="presentation">
          <button class="nav-link" data-bs-toggle="tab" data-bs-target="#tab-other" type="button" role="tab">🎨 Design &amp; Data</button>
        </li>
      </ul>

      <div class="tab-content">

        <!-- Pane 1. Card columns: col-12 (1 per row on mobile) → col-md-6 (2 on tablet) → col-lg-3 (4 on desktop). g-4 = spacing between cards. -->
        <div class="tab-pane fade show active" id="tab-web" role="tabpanel">
          <div class="row g-4">

            <div class="col-12 col-md-6 col-lg-3">
              <!-- h-100: every card in the row gets the same height even if text lengths differ -->
              <div class="card course-card h-100 border-0 shadow-sm">
                <div class="bg-danger text-white text-center fs-1 py-4 rounded-top">🌐</div>
                <div class="card-body">
                  <span class="badge bg-danger mb-2">Beginner</span>
                  <h5 class="card-title">HTML &amp; CSS</h5>
                  <p class="card-text small text-secondary">Structure and style your first pages.</p>
                </div>
                <div class="card-footer bg-white border-0 pb-3"><a href="#contact" class="btn btn-outline-danger btn-sm w-100">Enroll</a></div>
              </div>
            </div>

            <div class="col-12 col-md-6 col-lg-3">
              <div class="card course-card h-100 border-0 shadow-sm">
                <div class="bg-warning text-center fs-1 py-4 rounded-top">⚡</div>
                <div class="card-body">
                  <span class="badge bg-warning text-dark mb-2">Intermediate</span>
                  <h5 class="card-title">JavaScript Essentials</h5>
                  <p class="card-text small text-secondary">Make pages react to clicks and input.</p>
                </div>
                <div class="card-footer bg-white border-0 pb-3"><a href="#contact" class="btn btn-outline-warning btn-sm w-100">Enroll</a></div>
              </div>
            </div>

            <div class="col-12 col-md-6 col-lg-3">
              <div class="card course-card h-100 border-0 shadow-sm">
                <div class="bg-primary text-white text-center fs-1 py-4 rounded-top">📱</div>
                <div class="card-body">
                  <span class="badge bg-primary mb-2">Beginner</span>
                  <h5 class="card-title">Bootstrap 5</h5>
                  <p class="card-text small text-secondary">Build responsive layouts in hours.</p>
                </div>
                <div class="card-footer bg-white border-0 pb-3"><a href="#contact" class="btn btn-outline-primary btn-sm w-100">Enroll</a></div>
              </div>
            </div>

            <div class="col-12 col-md-6 col-lg-3">
              <div class="card course-card h-100 border-0 shadow-sm">
                <div class="bg-success text-white text-center fs-1 py-4 rounded-top">⚛️</div>
                <div class="card-body">
                  <span class="badge bg-success mb-2">Advanced</span>
                  <h5 class="card-title">React Basics</h5>
                  <p class="card-text small text-secondary">Components, props and state.</p>
                </div>
                <div class="card-footer bg-white border-0 pb-3"><a href="#contact" class="btn btn-outline-success btn-sm w-100">Enroll</a></div>
              </div>
            </div>

          </div>
        </div>

        <!-- Pane 2: same grid, different category -->
        <div class="tab-pane fade" id="tab-other" role="tabpanel">
          <div class="row g-4">
            <div class="col-12 col-md-6 col-lg-3"><div class="card course-card h-100 border-0 shadow-sm"><div class="bg-info text-center fs-1 py-4 rounded-top">🖌️</div><div class="card-body"><span class="badge bg-info text-dark mb-2">Beginner</span><h5 class="card-title">UI Design 101</h5><p class="card-text small text-secondary">Color, type and layout rules.</p></div></div></div>
            <div class="col-12 col-md-6 col-lg-3"><div class="card course-card h-100 border-0 shadow-sm"><div class="bg-dark text-white text-center fs-1 py-4 rounded-top">📐</div><div class="card-body"><span class="badge bg-dark mb-2">Intermediate</span><h5 class="card-title">Figma to Code</h5><p class="card-text small text-secondary">Turn a design file into HTML.</p></div></div></div>
            <div class="col-12 col-md-6 col-lg-3"><div class="card course-card h-100 border-0 shadow-sm"><div class="bg-success text-white text-center fs-1 py-4 rounded-top">📊</div><div class="card-body"><span class="badge bg-success mb-2">Beginner</span><h5 class="card-title">Data with Python</h5><p class="card-text small text-secondary">Read, clean and plot data.</p></div></div></div>
            <div class="col-12 col-md-6 col-lg-3"><div class="card course-card h-100 border-0 shadow-sm"><div class="bg-secondary text-white text-center fs-1 py-4 rounded-top">🗄️</div><div class="card-body"><span class="badge bg-secondary mb-2">Intermediate</span><h5 class="card-title">SQL Basics</h5><p class="card-text small text-secondary">Query databases with confidence.</p></div></div></div>
          </div>
        </div>

      </div>
    </div>
  </section>

  <!-- ============ ABOUT ============ -->
  <section id="about" class="py-5 bg-light">
    <div class="container">
      <div class="row align-items-center g-4">
        <!-- Two columns on md+, stacked on mobile -->
        <div class="col-12 col-md-6">
          <h2 class="fw-bold">About CodeNest</h2>
          <p class="text-secondary">We teach by building. Every lesson ends with a working result, and every course has a final project you can share.</p>
          <ul class="list-unstyled">
            <li>✅ Small classes</li><li>✅ Weekly mentor sessions</li><li>✅ Lifetime access to materials</li>
          </ul>
        </div>
        <div class="col-12 col-md-6">
          <div class="row g-3 text-center">
            <div class="col-6"><div class="bg-white shadow-sm rounded p-4"><div class="fs-2 fw-bold text-primary">1.2k</div>Students</div></div>
            <div class="col-6"><div class="bg-white shadow-sm rounded p-4"><div class="fs-2 fw-bold text-success">8</div>Courses</div></div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- ============ CONTACT ============ -->
  <section id="contact" class="py-5">
    <div class="container" style="max-width: 640px;">
      <h2 class="fw-bold text-center mb-4">Register Now</h2>
      <form>
        <div class="mb-3">
          <label for="cName" class="form-label">Name</label>
          <input type="text" class="form-control" id="cName" required>
        </div>
        <div class="mb-3">
          <label for="cEmail" class="form-label">Email</label>
          <input type="email" class="form-control" id="cEmail" required>
        </div>
        <div class="mb-3">
          <label for="cCourse" class="form-label">Course</label>
          <select class="form-select" id="cCourse">
            <option>HTML &amp; CSS</option><option>JavaScript Essentials</option><option>Bootstrap 5</option><option>UI Design 101</option>
          </select>
        </div>
        <div class="form-check mb-3">
          <input class="form-check-input" type="checkbox" id="cTerms" required>
          <label class="form-check-label" for="cTerms">I agree to the terms</label>
        </div>
        <button type="submit" class="btn btn-primary w-100">Submit</button>
      </form>
    </div>
  </section>

  <!-- ============ FOOTER ============ -->
  <footer class="bg-dark text-white-50 text-center py-4">
    <div class="container">
      <p class="mb-1">© 2026 CodeNest. Built with Bootstrap 5.</p>
      <!-- Footer links: stacked on mobile, in a row from sm up -->
      <div class="d-flex flex-column flex-sm-row justify-content-center gap-2 gap-sm-4 small">
        <a href="#home" class="text-white-50">Home</a><a href="#courses" class="text-white-50">Courses</a><a href="#contact" class="text-white-50">Contact</a>
      </div>
    </div>
  </footer>

  <!-- Bootstrap JS Bundle: powers the navbar collapse, the course tabs AND ScrollSpy -->
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
```

**What to check after saving:**

- Resize the window: the cards go **4 → 2 → 1**, and the menu collapses into ☰ below 992px.
- Scroll: the navbar link of the visible section turns active.
- Click the category pills: the course cards switch with no custom JavaScript.

---

## Quick Reference

| Topic | Remember |
|---|---|
| Include | CSS in `<head>`, JS bundle before `</body>`, viewport meta tag |
| Spacing | `m`/`p` + `t b s e x y` + `0–5` |
| Grid | `container → row → col`, 12 parts, `g-*` gutters |
| Breakpoints | `sm 576` · `md 768` · `lg 992` · `xl 1200` · `xxl 1400` |
| Mobile-first | No prefix = all sizes; `-md-` = md and up |
| Navbar | `navbar-expand-lg` + `navbar-toggler` + `collapse navbar-collapse` |
| Tabs | `data-bs-toggle="tab"` + `data-bs-target="#id"` ↔ `.tab-pane#id` |
| ScrollSpy | `data-bs-spy="scroll"` + `data-bs-target="#nav"` + matching `href`/`id` |
