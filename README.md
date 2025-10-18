Bootstrap (v4.5.2) was added via CDN links in the `<head>` of `index.html` for CSS and before `</body>` for JS (jQuery, Popper, Bootstrap). This provides the grid, forms, buttons and table utilities used on the page.

Styling summary

- Custom styles live in `index.css` and a few small inline rules in `index.html`.
- Key custom classes:
  - `.form-panel` — card-like container for the form (padding, subtle border, rounded corners, shadow).
  - `.btn-primary` override — gradient background and stronger weight for the main action button.
  - `.site-navbar` — semi-transparent navbar with blur effect and custom link colors.
  - `.avatar`, `.banner` — responsive image sizing with `object-fit: cover` for consistent cropping.
  - Body & layout — radial + linear gradients, font stack, and container z-index to keep content above the background.

Table details

- The users table is wrapped in `<div class="table-responsive">` so it scrolls horizontally on small screens.
- The `<table>` uses Bootstrap classes: `table table-striped table-hover` for striping and hover states.
- The header uses `thead-dark` to visually separate column headings.
- Custom CSS tweaks in `index.css` adjust colors, borders, and hover background to match the site's dark theme.
- The table body has `id="userTableBody"` so rows can be added dynamically with JavaScript if desired.

