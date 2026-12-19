# Shopify Online Store 2.0 Sections

Production-ready sections I use in client stores. Every section is a separate
`.liquid` file with schema settings and blocks, so a merchant can edit content
in the theme editor without touching code — no Custom Liquid blobs.

## Sections

| File | What it does |
|---|---|
| `sections/free-shipping-bar.liquid` | Cart free-shipping progress bar that updates when the cart changes |
| `sections/product-badges.liquid` | Product badges driven by metafields, with fallback rules |
| `sections/faq-accordion.liquid` | Accessible FAQ accordion with FAQPage structured data |

## Snippets

| File | What it does |
|---|---|
| `snippets/sticky-add-to-cart.liquid` | Sticky add-to-cart bar that appears after the main form scrolls away |

## Install

1. Copy the section/snippet files into your theme (`sections/`, `snippets/`).
2. Add the section in the theme editor, or render the snippet from a product template:
   `{% render 'sticky-add-to-cart', product: product %}`
3. Edit text, colours and thresholds in the theme editor.

## Notes

- No jQuery, no external requests. Vanilla JavaScript and CSS only.
- Cart updates listen for `cart:updated` and also re-check on `visibilitychange`,
  because apps change the cart in different ways.
- Money values come from `cart.total_price` (cents) and are formatted with
  Shopify's `money` filter on the server, so currency formatting stays correct
  in every market.

Built by [Ali Hassan](https://github.com/engr-alihassan), Shopify developer since 2018.
