# Dame Health — Shopify Theme

This is a customized Shopify storefront I built for **Dame Health**, a women's health and wellness brand selling plant-based supplements. I started with Shopify's Dawn theme (v15.4.1) and made targeted customizations focused on the product page experience, mobile usability, and brand presentation.

---

## Setup Instructions

### Prerequisites

- A [Shopify Partner](https://partners.shopify.com/) account or a store with theme access
- [Shopify CLI](https://shopify.dev/docs/themes/tools/cli) installed — `npm install -g @shopify/cli @shopify/theme`
- Node.js 18+ and Git

### Running Locally

```bash
git clone https://github.com/sahanowajkreative/damehealth.git
cd damehealth

# Connect to your Shopify store and start the dev server
shopify theme dev --store your-store.myshopify.com
```

This gives you a local preview with hot reload. Any changes to `.liquid`, `.css`, or `.js` files show up in the browser right away.

### Deploying

```bash
# Push as an unpublished draft
shopify theme push --unpublished

# Or target a specific theme by ID
shopify theme push --theme THEME_ID
```

### Project Structure

```
├── assets/          CSS, JS, SVGs, static files
├── config/          Theme settings and schema
├── layout/          Base layouts (theme.liquid, password.liquid)
├── locales/         Translation files (30+ languages)
├── sections/        Modular page sections
├── snippets/        Reusable Liquid partials
└── templates/       JSON templates that wire sections to routes
```

---

## My Approach and Architecture Decisions

### Why I chose Dawn as the base

I didn't want to build a theme from scratch when Dawn already solves the hard problems — accessibility, performance, responsive design, and Shopify's Online Store 2.0 compatibility. Starting from Dawn let me spend my time on the parts that actually matter for this brand instead of reinventing the wheel.

That said, I was careful about *how* I customized it. I wanted to keep the upgrade path open so the store can benefit from future Dawn updates without painful merge conflicts.

### How I structured the customizations

I followed a simple rule: **don't touch Dawn's core files unless absolutely necessary.**

- **`assets/custom.css`** — All my visual overrides live in one dedicated stylesheet. I didn't scatter changes across Dawn's existing CSS files. This way, anyone reviewing the code can open one file and immediately see everything I changed.

- **`sections/trust-badges.liquid`** — When I needed new functionality (like trust badges on the product page), I created standalone section files with their own schema. This means they're fully configurable from the Shopify admin — no code changes needed to update the badge text or icons.

- **`templates/product.json`** — I used Shopify's JSON template system to compose the product page from sections and blocks. Things like the feature badges ("Boosts Energy & Immunity", "Supports Hormonal Balance") and the "No Side Effects / Vetted by Doctors" callout are all block-based, so the store owner can edit them without a developer.

### Product page — where I spent the most time

This is the main conversion page, so it got the most attention:

- A **thumbnail slider gallery** that collapses into a horizontal scrollable row on mobile (showing 6 thumbnails)
- **Feature badges** with configurable icons and labels, styled with the brand's purple palette
- **Button-style variant picker** with circular swatch support
- **Sticky product info** on desktop so the "Add to Cart" button stays visible while scrolling through images
- **Trust badges** below the product details (free shipping, COD, delivery time, Made in India)

### Branding choices

I used **Poppins** for both headings and body text — it's clean, modern, and fits the health/wellness space well. The brand colors are built around purples (`#7b2d8e`, `#6b1c6b`), which I applied consistently across feature badges, trust badge icons, and accent elements through a custom color scheme in the theme settings.

---

## Performance Considerations

### What I did to keep things fast

**JavaScript** — Every script in the theme uses `defer` loading, so nothing blocks the initial HTML render. I didn't reach for React, Vue, or any framework. All the interactive components (product info, variant selectors, sliders) are built with vanilla JS custom elements, which keeps the bundle size minimal.

**CSS** — Styles are loaded per-section using Shopify's `stylesheet_tag` filter. So if a page doesn't have a slideshow, it doesn't load slideshow CSS. The scroll-reveal animations are also conditionally loaded — they only get fetched when enabled in theme settings.

**Images** — Shopify's CDN handles the heavy lifting here: automatic WebP conversion, responsive `srcset` generation, and edge caching. I used `contain` fit mode for product media to avoid awkward cropping, and constrained the viewport height to prevent layout shifts as images load. For UI icons, I went with inline SVGs (120+) instead of an icon font — no extra HTTP request, no flash of invisible text.

**Mobile-specific work** — The custom CSS in `custom.css` targets viewports under 750px. The thumbnail gallery switches to a single scrollable row with hidden scrollbars for a cleaner look. Product images get horizontal padding so they don't bleed to the screen edges.

---

## Trade-offs I Made

**Dawn as the foundation** — This gave me a reliable, well-tested starting point, but it also means I'm working within Dawn's structural constraints. A few UI ideas I had required CSS workarounds rather than clean implementations because I didn't want to fork Dawn's core templates.

**Single custom.css file** — Having all overrides in one place makes the codebase easy to audit, but some of those overrides use `!important` to beat Dawn's specificity. That's a bit fragile — if Dawn updates its selectors in a future version, those rules could break.

**Template-scoped CSS selectors** — In a couple of places, I targeted specific template IDs in my CSS (like `#GalleryThumbnails-template--26647364272447__main`). This avoids unintended side effects, but those selectors are tied to a specific template instance and would break if the template gets recreated in the Shopify admin.

**No build tooling** — I kept things simple with plain CSS and JS — no Sass, no bundler, no preprocessor. Any developer can jump in and start editing immediately without setting up a build pipeline. The downside is some repetition in the CSS that a preprocessor would handle more elegantly.

**Hidden scrollbars on mobile thumbnails** — This looks cleaner, but it removes the visual hint that the row is scrollable. I thought the trade-off was worth it for the cleaner aesthetic, but it's something I'd want to A/B test with real users.

---

## What I'd Improve with More Time

- **Replace the template-scoped CSS selectors** with more generic class-based targeting. Right now a couple of rules are tied to specific template IDs, which is brittle. I'd refactor those to use Dawn's existing CSS class patterns instead.

- **Add a proper scroll indicator** for the mobile thumbnail gallery — maybe a subtle fade at the edges or a dot indicator — so users know there's more to scroll.

- **Clean up disabled sections** in `product.json`. I left related products and image-with-text toggled off rather than removing them entirely. With more time, I'd either wire them up properly or remove them to keep the template lean.

- **Trim the locale files**. The theme ships with 30+ translation files. For a store targeting primarily one market, I'd strip it down to just the languages actually needed — saves a couple megabytes in the repo.

- **Introduce CSS custom properties** for the brand colors and spacing values. Right now the purples and padding values are scattered across files. A small set of CSS variables at the root level would make future brand updates much easier.

- **Add lazy loading for below-the-fold trust badge images**. They load eagerly right now, which isn't a huge deal since they're small, but every bit helps on mobile connections.
