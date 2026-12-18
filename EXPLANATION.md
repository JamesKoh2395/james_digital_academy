# Detailed Explanation of the Project

Project: **James Digital Academy** (landing page for an educational school)
Purpose of this file: explain what every part of the code does and how the HTML, CSS and Bootstrap are linked, so I can answer questions in the oral clarification.

---

## 1. Project structure

| File / folder | What it is | Linked from |
|---|---|---|
| `index.html` | Home / landing page | Navbar and footer of every page |
| `programmes.html` | Programme details and FAQ | Navbar and footer of every page |
| `contact.html` | Enquiry form and school info | Navbar and footer of every page |
| `css/style.css` | My own stylesheet | `<link>` in the `<head>` of all 3 HTML pages |
| `images/logo.png` | Logo (AI-generated image, cropped square and resized to 256x256) | `<img>` in navbar, and favicon `<link>` |
| `images/hero.svg` | Champion image (placeholder, to be replaced by AI image) | `<img>` in the hero section of `index.html` |
| `README.md` | Short project notes | Not linked (documentation only) |
| `EXPLANATION.md` | This file | Not linked (documentation only) |

## 2. How HTML, CSS and Bootstrap work together

1. The browser reads the HTML file from top to bottom and builds the page structure (the DOM).
2. When it reaches a `<link rel="stylesheet">` in the `<head>`, it downloads that CSS file.
3. Stylesheets are loaded in this order, and **later rules win** when they have the same priority:
   1. Google Fonts (gives the Poppins font)
   2. **Bootstrap CSS** (ready-made styles and components)
   3. **`css/style.css`** (mine, loaded last so it can override Bootstrap)
4. The CSS finds elements using **selectors** (tag name, `.class`, `#id`) and applies properties.
5. The Bootstrap JavaScript file at the bottom of the page makes the navbar toggle button and the accordion open and close.

Link between HTML and CSS: the **class names and IDs** written in the HTML (for example `class="why-box"`) must match the selectors in `style.css` (`.why-box { ... }`).

---

## 3. The `<head>` (same pattern on all pages)

| Code | What it does | Link to CSS / Bootstrap |
|---|---|---|
| `<!DOCTYPE html>` | Tells the browser this is an HTML5 document | - |
| `<html lang="en">` | Root element. `lang="en"` says the page is in English (helps screen readers and the validator) | - |
| `<meta charset="utf-8">` | Character encoding so symbols and letters display correctly | - |
| `<meta name="viewport" content="width=device-width, initial-scale=1">` | Makes the page fit the phone screen width instead of zooming out. Needed for media queries and Bootstrap to work on mobile | Required for `@media` rules to react to phone width |
| `<title>` | Text shown in the browser tab | - |
| `<link rel="icon" type="image/png" href="images/logo.png">` | Small icon in the browser tab (favicon) | Uses the logo image |
| `<link href="https://fonts.googleapis.com/css2?family=Poppins...">` | Loads the Poppins font from Google | `font-family: "Poppins"` in `style.css` uses it |
| `<link href="...bootstrap.min.css">` | Loads Bootstrap CSS (grid, navbar, cards, accordion, forms, buttons) | Provides classes such as `container`, `row`, `col-md-6`, `card`, `navbar`, `btn` |
| `<link href="css/style.css" rel="stylesheet">` | Loads **my** stylesheet. It is last so my rules override Bootstrap where needed | Provides `#hero`, `.why-box`, `.btn-orange`, etc. |

---

## 4. `index.html` explained

### 4.1 Navigation bar (inside `<header>`)

| Code | What it does | Related CSS |
|---|---|---|
| `<header>` | Semantic element for the top of the page | - |
| `<nav class="navbar navbar-expand-lg navbar-custom navbar-dark">` | The navigation bar. `navbar` = Bootstrap navbar component. `navbar-expand-lg` = show full menu on large screens, collapse into a button on smaller screens. `navbar-dark` = white text/toggler icon for dark backgrounds. `navbar-custom` = **my** class | `.navbar-custom { background-color: #1b2a49; }` makes it dark blue |
| `<div class="container">` | Bootstrap container: centres the content and sets a maximum width | Bootstrap only |
| `<a class="navbar-brand" href="index.html">` | The brand/logo link. Clicking returns to the home page | `.navbar-custom .navbar-brand { color: white; }` |
| `<img src="images/logo.png" alt="James logo" class="logo">` | The logo image. `alt` describes it for screen readers | `.logo { width: 40px; height: 40px; margin-right: 8px; }` sets size and space |
| `<button class="navbar-toggler" ... data-bs-toggle="collapse" data-bs-target="#menu">` | The "hamburger" button shown on phones. `data-bs-*` attributes tell Bootstrap JavaScript to open/close the element with `id="menu"` | Bootstrap only |
| `<span class="navbar-toggler-icon">` | The three-line icon inside the button | Bootstrap only |
| `<div class="collapse navbar-collapse" id="menu">` | The menu that collapses on phones. Its `id="menu"` matches `data-bs-target="#menu"` above | Bootstrap only |
| `<ul class="navbar-nav ms-auto">` | List of links. `ms-auto` (margin-start auto) pushes the links to the right | Bootstrap utility |
| `<li class="nav-item"><a class="nav-link active" href="index.html">Home</a></li>` | A menu item. `active` highlights the current page | `.navbar-custom .nav-link.active { color: #ffd43b; }` makes it yellow |
| `<a class="nav-link" href="programmes.html">` and `href="contact.html"` | **Inner site navigation** to the other pages | `.navbar-custom .nav-link:hover` turns yellow when hovered |

### 4.2 Hero section

| Code | What it does | Related CSS |
|---|---|---|
| `<main>` | Holds the main content of the page (only one per page) | - |
| `<section id="hero">` | The big top section. It has an **ID** so CSS can target it uniquely | `#hero { background-color: #fff3bf; padding: 50px 15px; margin-bottom: 30px; }` light yellow background, **padding** inside and **margin** below |
| `<div class="container">` | Centres the content | Bootstrap |
| `<div class="row align-items-center">` | Bootstrap **row** (grid). `align-items-center` vertically centres both columns | Bootstrap |
| `<div class="col-12 col-md-6">` (first) | Column for the text. `col-12` = full width on phones. `col-md-6` = half width from medium screens (768px) up | Bootstrap grid |
| `<h1>Learn to code after work</h1>` | Main heading of the page (only one `h1` per page) | `h1, h2, h3 { color; font-weight }` and `#hero h1 { font-size: 40px; }` |
| `<p>Want to change careers...</p>` | Explains the **problem and solution** for the target users | `body` font and colour |
| `<a href="contact.html" class="btn btn-orange">` | Call-to-action button linking to the contact page. `btn` = Bootstrap button base style. `btn-orange` = my colour | `.btn-orange { background-color: #d9480f; color: white; padding: 10px 24px; }` and `.btn-orange:hover` darker orange |
| `<div class="col-12 col-md-6">` (second) | Column for the image | Bootstrap grid |
| `<img src="images/hero.svg" alt="..." class="hero-img" width="800" height="600">` | The champion image. `width`/`height` attributes reserve space so the page does not jump while loading | `.hero-img { width: 100%; height: auto; border-radius: 10px; }` makes it fit its column and round the corners |

### 4.3 "Why learn with us?" section (Flexbox)

| Code | What it does | Related CSS |
|---|---|---|
| `<section class="section container">` | A section using two classes. `container` is Bootstrap, `section` is mine | `.section { padding: 30px 15px; }` |
| `<h2>Why learn with us?</h2>` | Section heading | `.section h2 { text-align: center; margin-bottom: 20px; }` |
| `<div class="why-row">` | The **flex container** that holds the three boxes | `.why-row { display: flex; flex-direction: row; flex-wrap: wrap; justify-content: center; align-items: stretch; gap: 15px; }` |
| `<div class="why-box">` (x3) | The **flex items** (three boxes) | `.why-box { flex-basis: 250px; flex-grow: 1; flex-shrink: 1; ... }` |
| `<h3>Flexible time</h3>` etc. | Box titles | `.why-box h3 { color: #ffd43b; font-size: 20px; }` |
| `<p>` inside each box | Box description | Inherits white text from `.why-box` |

### 4.4 Programmes preview (Bootstrap cards)

| Code | What it does | Related CSS |
|---|---|---|
| `<div class="row g-4">` | Bootstrap row. `g-4` adds a gap between the columns | Bootstrap |
| `<div class="col-12 col-md-4">` (x3) | Three columns. Stacked on phones, three across from 768px up | Bootstrap grid |
| `<div class="card programme-card">` | A Bootstrap **card** component. `programme-card` is mine | `.programme-card { height: 100%; }` makes all three cards the same height |
| `<div class="card-body">` | Padding area inside the card | Bootstrap |
| `<h3 class="card-title h5">` | Card title. `h5` makes it look like an h5 while keeping the correct h3 heading order | Bootstrap |
| `<p class="card-text">` | Card description text | Bootstrap |
| `<p class="text-center mt-4"><a href="programmes.html">See more details</a></p>` | Link to the programmes page. `text-center` centres it, `mt-4` adds top margin | Bootstrap utilities |

### 4.5 Footer and script

| Code | What it does | Related CSS |
|---|---|---|
| `<footer class="footer">` | Bottom of the page | `.footer { background-color: #1b2a49; color: white; text-align: center; padding: 20px; margin-top: 40px; }` |
| `<p>... made-up school ...</p>` | States this is a fictional school | - |
| `<a href="programmes.html">` and `<a href="contact.html">` | More inner navigation | `.footer a { color: #ffd43b; }` yellow links |
| `<script src="...bootstrap.bundle.min.js">` | Bootstrap JavaScript. Powers the navbar toggle button and the accordion. Placed at the end so the page loads first | - |

---

## 5. `programmes.html` explained

The `<head>`, navbar, footer and script are the same as `index.html`. Differences:

| Code | What it does | Related CSS |
|---|---|---|
| `class="nav-link active"` is on **Programmes** (not Home) | Highlights the current page in the menu | `.navbar-custom .nav-link.active` |
| `<h1 class="text-center mb-4">Programmes</h1>` | Page heading. `mb-4` is bottom margin | `h1, h2, h3` rule |
| Three `card programme-card` inside `row g-4` / `col-12 col-md-4` | Same grid + cards as the home page, but with more detail | `.programme-card` |
| `<h2 class="card-title h4">` | Card titles are `h2` here because the page `h1` is directly above | Bootstrap `h4` size class |
| `<ul><li>` inside each card | Bullet list of duration and topics | Default browser list styles |
| `<a href="contact.html" class="btn btn-orange">Ask about this</a>` | Button to the contact page | `.btn-orange` |
| `<div class="accordion" id="faq">` | Bootstrap **accordion** (FAQ). `id="faq"` is used by `data-bs-parent="#faq"` so only one answer is open at a time | Bootstrap |
| `<div class="accordion-item">` | One question and answer pair | Bootstrap |
| `<h3 class="accordion-header"><button class="accordion-button" data-bs-toggle="collapse" data-bs-target="#q1">` | The clickable question. `data-bs-target="#q1"` points to the answer panel | Bootstrap JS |
| `aria-expanded="true"` / `"false"` and `aria-controls="q1"` | Accessibility info for screen readers about open/closed state | - |
| `<div id="q1" class="accordion-collapse collapse show" data-bs-parent="#faq">` | The answer panel. `show` = open by default (first question only). The `id` matches the button's target | Bootstrap |
| `<div class="accordion-body">` | The answer text | Bootstrap |

---

## 6. `contact.html` explained

Head, navbar, footer and script are the same pattern. **Contact** has the `active` class.

| Code | What it does | Related CSS |
|---|---|---|
| `<form id="enquiry-form" action="contact.html" method="get">` | The enquiry form. It has an **ID** for styling. `action`/`method` are required for a valid form; it does not send data anywhere (design only) | `#enquiry-form { background-color: white; padding: 25px; border: 1px solid #ccc; border-radius: 8px; }` |
| `<div class="mb-3">` | Wrapper that adds bottom margin between fields | Bootstrap utility |
| `<label for="fullname" class="form-label">` | Label text. `for` matches the input's `id` so clicking the label focuses the field | Bootstrap |
| `<input type="text" class="form-control" id="fullname" name="fullname" required>` | Text box. `form-control` = Bootstrap styling. `required` means it cannot be empty | Bootstrap |
| `<input type="email" ...>` | Email box. Browser checks the email format | Bootstrap |
| `<select class="form-select">` with `<option>` | Drop-down to choose a programme | Bootstrap |
| `<textarea class="form-control" rows="4">` | Multi-line message box | Bootstrap |
| `<button type="submit" class="btn btn-orange">Send</button>` | Submit button | `.btn-orange` |
| `<div class="col-12 col-lg-7">` and `<div class="col-12 col-lg-5">` | Two columns: form (7/12) and info (5/12) from large screens (992px) up; stacked on smaller screens | Bootstrap grid |
| `<div class="info-box">` (x3) | Boxes with address, contact and info session times | `.info-box { background-color: white; border-left: 5px solid #d9480f; padding: 15px; margin-bottom: 15px; }` |
| `<h2 class="h5">` | Heading styled smaller | Bootstrap |

---

## 7. `css/style.css` explained (every rule)

| CSS rule | Selector type | What it does | Used in HTML |
|---|---|---|---|
| `body { font-family: "Poppins", Arial, sans-serif; color: #222; background-color: #fffdf8; }` | Element (tag) | Sets the **font family** (Poppins, with Arial as backup), dark grey text and a cream page background for the whole page | `<body>` on every page |
| `h1, h2, h3 { color: #1b2a49; font-weight: 700; }` | Element (grouped) | Dark blue, bold headings | All `h1`, `h2`, `h3` |
| `.navbar-custom { background-color: #1b2a49; }` | Class | Dark blue navbar background | `<nav class="... navbar-custom ...">` |
| `.navbar-custom .navbar-brand, .navbar-custom .nav-link { color: white; }` | Descendant (class inside class) | White brand text and menu links, only inside the custom navbar | Brand link and menu links |
| `.navbar-custom .nav-link:hover, .navbar-custom .nav-link.active { color: #ffd43b; }` | Pseudo-class + class | Yellow when hovered or when it is the current page | Menu links |
| `.logo { width: 40px; height: 40px; margin-right: 8px; }` | Class | Small logo with space to its right (**margin**) | `<img class="logo">` in navbar |
| `#hero { background-color: #fff3bf; padding: 50px 15px; margin-bottom: 30px; }` | **ID** | Hero background colour, **padding** (50px top/bottom, 15px left/right), **margin** below | `<section id="hero">` |
| `#hero h1 { font-size: 40px; }` | ID + element | Bigger heading, only inside the hero | The hero `<h1>` |
| `.hero-img { width: 100%; height: auto; border-radius: 10px; }` | Class | Image fills its column, keeps its shape, rounded corners | `<img class="hero-img">` |
| `.btn-orange { background-color: #d9480f; color: white; padding: 10px 24px; }` | Class | Orange button with space inside (**padding**) | All "Book", "Ask", "Send" buttons |
| `.btn-orange:hover { background-color: #b33a0b; color: white; }` | Pseudo-class | Darker orange when the mouse is over it | Same buttons |
| `.section { padding: 30px 15px; }` | Class | Space inside each content section | `class="section container"` |
| `.section h2 { text-align: center; margin-bottom: 20px; }` | Descendant | Centres section headings and adds space below (**margin**) | `h2` inside sections |
| `.why-row { display: flex; flex-direction: row; flex-wrap: wrap; justify-content: center; align-items: stretch; gap: 15px; }` | Class | **Flexbox container.** `display: flex` turns on flexbox. `flex-direction: row` = items side by side (the **main axis** is horizontal). `flex-wrap: wrap` = items move to the next line if there is no room. `justify-content: center` = align items along the **main axis**. `align-items: stretch` = align along the **cross axis** (all boxes get equal height). `gap` = space between boxes | `<div class="why-row">` |
| `.why-box { flex-basis: 250px; flex-grow: 1; flex-shrink: 1; background-color: #1b2a49; color: white; padding: 20px; margin: 5px; border-radius: 8px; }` | Class | **Flexbox items.** `flex-basis: 250px` = ideal starting width. `flex-grow: 1` = share any extra space equally. `flex-shrink: 1` = allowed to shrink if space is tight. The rest is colour, **padding** inside, **margin** outside and rounded corners | The three boxes |
| `.why-box h3 { color: #ffd43b; font-size: 20px; }` | Descendant | Yellow box titles | `h3` inside boxes |
| `.programme-card { height: 100%; }` | Class | Cards in the same row have equal height | `<div class="card programme-card">` |
| `#enquiry-form { background-color: white; padding: 25px; border: 1px solid #ccc; border-radius: 8px; }` | **ID** | White form box with a border (CSS box model: padding + border) | `<form id="enquiry-form">` |
| `.info-box { background-color: white; border-left: 5px solid #d9480f; padding: 15px; margin-bottom: 15px; }` | Class | Info boxes with an orange left border | Contact page info boxes |
| `.footer { background-color: #1b2a49; color: white; text-align: center; padding: 20px; margin-top: 40px; }` | Class | Dark blue centred footer | `<footer class="footer">` |
| `.footer a { color: #ffd43b; }` | Descendant | Yellow footer links | Links in footer |
| `@media (max-width: 768px) { ... }` | **Media query** | Everything inside only applies when the screen is **768px wide or less** (tablets and phones) | All pages |
| &nbsp;&nbsp;`#hero { text-align: center; padding: 30px 15px; }` | ID (in media query) | Centres hero text and reduces padding on phones | Hero |
| &nbsp;&nbsp;`#hero h1 { font-size: 26px; }` | ID + element | Smaller heading on phones | Hero `h1` |
| &nbsp;&nbsp;`.hero-img { margin-top: 20px; }` | Class | Space between text and image when they stack | Hero image |
| &nbsp;&nbsp;`.why-row { flex-direction: column; }` | Class | Boxes are stacked vertically on phones (main axis becomes vertical) | Why boxes |
| &nbsp;&nbsp;`.why-box { flex-basis: auto; }` | Class | In a column, `flex-basis` controls height, so it is reset to automatic | Why boxes |

---

## 8. Assessment criteria and where they are met

| Assessment criteria | Where |
|---|---|
| Meets needs of a specific target group | Working adults who want to switch to tech: evening/weekend classes, beginner path |
| Clear problem(s) solved | Hero text and "Why learn with us?" (no time, no direction, no support) |
| Features that solve the problems | Flexible schedule info, programme levels, FAQ accordion, enquiry form |
| Public web address | Deploy on GitHub Pages (see README) |
| Aesthetically functional layout | Consistent colours, spacing, responsive grid |
| Inner site navigation | Navbar and footer links between the 3 pages |
| No HTML validation errors | Check each page at validator.w3.org/nu |
| 3+ other HTML elements | `header`, `nav`, `main`, `section`, `footer`, `ul`/`li`, `img`, `form`, `button`, `h1`-`h3` |
| Font properties | `body` and `h1, h2, h3` rules |
| Select by ID | `#hero`, `#hero h1`, `#enquiry-form` |
| Select by class | `.logo`, `.btn-orange`, `.why-box`, `.info-box`, `.footer` etc. |
| Padding / margin | `#hero`, `.section`, `.why-box`, `.logo`, `.info-box` |
| Mobile layout | Bootstrap grid + `viewport` meta + media query |
| Media query | `@media (max-width: 768px)` |
| 3+ Bootstrap components | Navbar, cards, accordion, buttons, form controls |
| 1 Bootstrap layout tool | Grid (`container`, `row`, `col-*`) |
| Generative AI responsive layout | Layout generated with Claude (Bootstrap rows/columns + flexbox), then reviewed |
| AI-generated champion image and logo | `images/hero` and `images/logo` (replace placeholders, see README) |
| Flexbox (LO5) | `.why-row` / `.why-box`: main axis, cross axis, basis, grow, shrink |
| CSS box model (LO4) | `padding`, `margin`, `border`, `border-radius` on `.why-box`, `.info-box`, `#enquiry-form` |

---

## 9. Possible questions in the oral clarification

| Question | Answer |
|---|---|
| How do HTML and CSS work together? | HTML gives the structure and content. CSS selects the elements using tags, classes and IDs and styles them. The `<link>` in the `<head>` connects them. |
| What is the difference between an ID and a class? | An ID is unique on a page (`#hero`). A class can be used on many elements (`.why-box`). |
| What is the CSS box model? | Every element is a box: content, then padding (inside), border, then margin (outside). |
| Show flex-grow / flex-shrink / flex-basis | In `.why-box`: basis 250px is the start width, grow 1 shares extra space, shrink 1 lets it get smaller. |
| What is the main axis and cross axis? | With `flex-direction: row`, main axis is horizontal (`justify-content`), cross axis is vertical (`align-items`). |
| What does the media query do? | Under 768px width the hero is centred, text is smaller and the flex boxes stack in a column. |
| Which Bootstrap components did you use? | Navbar, cards, accordion, buttons, form controls. |
| Which Bootstrap layout tool? | The grid system: `container`, `row`, `col-12 col-md-6`. |
| Why is `style.css` after Bootstrap in the `<head>`? | So my rules can override Bootstrap's when they conflict. |
| How did you use Generative AI? | AI generated the responsive layout (Bootstrap grid and flexbox section), and the logo and hero image (fill in tool and prompt). I then reviewed and simplified the code. |
