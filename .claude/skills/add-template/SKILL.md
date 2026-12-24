---
name: add-template
description: Add a JSON template (templates/<type>.<name>.json) for another layout of a page type - a landing page, a product with a size guide, a collection with a banner - which the merchant assigns to a page, product, or collection in the admin. Use when one kind of page needs its own sections.
---

# Add a template

1. Copy the closest template: `templates/page.json` to `templates/page.<name>.json`, `templates/product.json` to `templates/product.<name>.json`, and so on.
2. Change its `sections` and `order`: the theme's sections, or ones added with `add-section`. Each section's `type` is its file name in `sections/`.
3. The merchant picks it per page in the admin (Theme template). Say so in your answer: the preview shows it on a page, product, or collection only once one uses it.
4. `shopify theme check --fail-level error`.

A whole new page type is not possible: the types are Shopify's (`index`, `product`, `collection`, `page`, `blog`, `article`, `cart`, `search`, `list-collections`, `404`, `password`, `customers/*`, `gift_card`).
