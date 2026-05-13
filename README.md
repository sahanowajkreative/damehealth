# Dame Health - Shopify Theme

A customized Shopify storefront for **Dame Health**, a women's health and wellness brand offering plant-based supplements. Built on Shopify's Dawn theme (v15.4.1) with targeted customizations for product presentation, mobile UX, and brand identity.

---

## Setup Instructions

### Prerequisites

- A [Shopify Partner](https://partners.shopify.com/) account or a Shopify store with theme access
- [Shopify CLI](https://shopify.dev/docs/themes/tools/cli) installed (`npm install -g @shopify/cli @shopify/theme`)
- Node.js 18+ and Git

### Local Development

```bash
# Clone the repository
git clone https://github.com/sahanowajkreative/damehealth.git
cd damehealth

# Authenticate with your Shopify store
shopify theme dev --store your-store.myshopify.com
```

This starts a local development server with hot reload. Changes to `.liquid`, `.css`, and `.js` files reflect immediately in the browser.

### Deploying to Shopify

```bash
# Push theme to your store (as unpublished draft)
shopify theme push --unpublished

# Or push to a specific theme
shopify theme push --theme THEME_ID
```

### Project Structure

```
├── assets/          CSS, JS, SVGs, and static assets
├── config/          Theme settings schema and current settings
├── layout/          Base layout templates (theme.liquid, password.liquid)
├── locales/         Translation files (30+ languages)
├── sections/        Modular page sections (header, footer, product, etc.)
├── snippets/        Reusable Liquid partials (cards, icons, variant pickers)
└── templates/       Page-level JSON templates binding sections to routes
```

---

## Approach and Architecture Decisions

### Base Theme: Dawn v15.4.1

Dawn was chosen as the foundation because it is Shopify's reference theme - performance-optimized, accessible, and maintained by Shopify's own team. Rather than building from scratch, the approach was to extend Dawn with surgical customizations, keeping the upgrade path open for future Dawn updates.

### Customization Strategy

All customizations follow a **non-destructive override** pattern:

1. **Custom CSS** (`assets/custom.css`) - All visual overrides are isolated in a single stylesheet rather than modifying Dawn's core CSS files. This makes it easy to identify what was changed and simplifies future theme updates.

2. **Custom Sections** (`sections/trust-badges.liquid`) - New sections are added as standalone files rather than modifying existing Dawn sections. The trust badges section is a fully self-contained component with its own schema settings, making it configurable from the Shopify theme editor without touching code.

3. **Template-Level Composition** (`templates/product.json`) - Product pages are composed through JSON templates that wire together sections and blocks. Feature badges, trust badges, and rich text callouts ("No Side Effects", "Vetted by Doctors") are configured as section blocks rather than hardcoded, allowing non-developers to edit content from the admin.

### Product Page Architecture

The product page is the primary conversion surface and received the most attention:

- **Thumbnail slider gallery** with horizontal scrolling on mobile (6 visible thumbnails)
- **Feature badges** using a block-based system with configurable icons and text (energy, hormonal balance, plant protein, gut health)
- **Variant picker** with button-style selectors and circular swatch support
- **Sticky product info** panel that follows the user on scroll (desktop)
- **Trust badges** section below product details reinforcing shipping, COD, delivery, and origin

### Typography and Branding

- **Poppins** font family for both headings and body text, loaded via Shopify's font CDN
- Custom color scheme (`scheme-69a34176...`) with brand purples (`#7b2d8e`, `#6b1c6b`) used consistently across badges, icons, and accents
- Page width constrained to 1200px for comfortable reading on wide screens

---

## Performance Considerations

### Asset Loading

- All JavaScript files use `defer` loading to avoid blocking the initial render
- CSS is loaded per-section using Shopify's `stylesheet_tag` filter, meaning only styles needed for the current page are fetched
- Scroll-reveal animations (`animations.js`) are conditionally loaded only when enabled in theme settings

### Image Optimization

- Images are served through Shopify's CDN with automatic format negotiation (WebP where supported) and responsive `srcset` sizing
- Product media uses `contain` fit mode to avoid cropping, with constrained viewport height to prevent layout shifts
- SVG icons are used for all UI elements (120+ SVGs) instead of icon fonts, reducing payload and eliminating FOIT

### Rendering

- Liquid templates leverage Shopify's server-side rendering and edge caching
- Section-based architecture enables Shopify's built-in lazy loading of below-the-fold sections
- No external JavaScript frameworks or dependencies - all interactivity is built with vanilla JS custom elements (`<product-info>`, `<variant-selects>`, `<slider-component>`)

### Mobile Optimization

- Custom CSS in `assets/custom.css` specifically targets sub-750px viewports
- Thumbnail gallery converts to a scrollable single row on mobile with hidden scrollbars for a clean native feel
- Product media containers add horizontal padding (20px) on mobile to prevent edge-to-edge bleed

---

## Trade-offs Made

| Decision | Benefit | Trade-off |
|----------|---------|-----------|
| **Dawn as base theme** | Battle-tested performance, accessibility, and Shopify support | Constrained to Dawn's structural patterns; some UI ideas required workarounds rather than clean implementations |
| **Single `custom.css` file** | All overrides in one place; easy to audit and update | Uses `!important` overrides in some cases to beat Dawn's specificity, which is fragile if Dawn changes its selectors |
| **Template-scoped section IDs in CSS** | Targets exact elements without side effects | CSS rules like `#GalleryThumbnails-template--26647364272447__main` are tied to a specific template ID and will break if the template is recreated |
| **No build step or preprocessor** | Zero tooling overhead; any developer can edit immediately | No CSS variables scoping, no SCSS nesting, no autoprefixer - manual vendor prefixes and repetition in places |
| **Hiding scrollbars on mobile thumbnails** | Cleaner visual appearance | Reduces discoverability - users may not realize the row is scrollable without visual affordance |
| **Disabled sections (related products, image-with-text)** | Keeps the product page focused on conversion | Content is still in the template JSON; not removed, just toggled off. Adds minor parse overhead. |
| **30+ locale files included** | Full internationalization ready out of the box | Adds ~2MB to the repo for languages that may never be used; could be trimmed for stores targeting a single market |
