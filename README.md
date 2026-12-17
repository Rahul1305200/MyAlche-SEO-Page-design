# MyAlche – Health Capsules category page SEO sections

Design for the new SEO content sections on
https://www.myalche.com/product-category/health-capsules/ (TeamHub SEO task 41).

**Live preview:** https://rahul1305200.github.io/MyAlche-SEO-Page-design/

## Sections

1. Category intro (above the product grid)
2. Botanical & Herbal Capsules
3. Health Capsules at a Glance
4. How to Choose Your Capsules
5. Explore More (internal links)
6. FAQ (with FAQPage structured data)

## Built on the live design system

All new styles use MyAlche's own `go-custom-blocks` tokens (`--gcb-*`):
Poppins 800 headings with a Fraunces italic accent word, Lato body text,
the site's colour palette, `.gcb-btn` pill buttons and the existing card style.

## For the developer

- Ship only the `<style id="mya-seo-css">` block and the markup inside the two `.mya-seo` wrappers.
- The header, sidebar, product grid and footer in `index.html` are a preview copy of the live site. Do not ship them.
- Replace the shipping FAQ answer with a link to the real shipping policy page.
