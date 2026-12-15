# Liquid

- Sections live in `sections/` with one `{% schema %}` each; pieces they share in `snippets/`, rendered with `{% render 'name', param: value %}` (its own scope: pass what it needs).
- Follow Dawn's way where it has one: its CSS variables (`rgb(var(--color-foreground))`, `var(--font-heading-family)`), its `page-width` and `section-{{ section.id }}-padding` classes, its components in `assets/` (`component-*.css`, `global.js`).
- Images through `image_url` and `image_tag` with `widths` and `sizes`, and `loading: 'lazy'` below the first screen; never `img_url`.
- No parentheses or ternaries in Liquid conditions; `for` loops see at most 50 items: use `{% paginate %}` for a collection's products.
- `{{ block.shopify_attributes }}` on each block's wrapper, so the Theme Editor can select it.
- Scripts are deferred, CSS loaded per section (`{{ 'section-name.css' | asset_url | stylesheet_tag }}`), no library from a CDN.
