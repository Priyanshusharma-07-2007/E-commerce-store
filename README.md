# BLACKHOLE CLOTHING — Pure HTML & CSS E-Commerce Storefront

I have built an E-commerce website in which you can order cloths. I have used HTML and CSS for this website building.

## Features

- **Pure-CSS Slide-Over Shopping Bag Drawer**: Implemented using a hidden checkbox (`#cart-toggle`) and `:checked` sibling selectors.
- **Pure-CSS Category Filtering**: Filter products by *All Pieces*, *Apparel*, *Footwear*, and *Accessories* using hidden radio inputs (`#filter-*`).
- **Pure-CSS Mobile Navigation**: Responsive hamburger menu toggle (`#nav-toggle`) for smaller viewports.
- **Product Detail Page (`product.html`)**:
  - Interactive colorway/image gallery switcher using CSS radio inputs
  - Size selector pills (`XS`–`XL`)
  - Native HTML `<details>` / `<summary>` accordions for fabric care, sizing, and shipping info
- **Self-Contained Vector Artwork**: Inline SVGs for all product cards and editorial visuals so the site loads reliably without external image dependencies.
- **Responsive Design System**: Built with CSS custom properties, CSS Grid, and Flexbox.

## Project Structure

```text
├── index.html          # Main e-commerce storefront
├── product.html        # Product detail page (Merino Atelier Overcoat)
├── styles.css          # Design system, black hole background & pure-CSS interactions
├── blackhole-bg.svg    # Self-contained black hole cosmic background artwork
└── README.md           # Project documentation
```

## Running Locally

You can open `index.html` directly in your browser, or serve the folder over HTTP:

```bash
python -m http.server 8080
```

Then visit `http://localhost:8080`.
