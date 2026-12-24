---
name: add-section
description: Add a section to the theme (sections/<name>.liquid with its styles, schema, settings, blocks, presets, and translations) and place it on a template. Use for the home page's sections and for any part of a page the theme's sections do not give, such as a banner, featured products, opening hours, or a size guide.
---

# Add a section

1. `sections/<name>.liquid`:

   ```liquid
   <div class="opening-hours">
     <h2>{{ section.settings.heading }}</h2>
     <ul role="list">
       {%- for block in section.blocks -%}
         <li {{ block.shopify_attributes }}>{{ block.settings.text }}</li>
       {%- endfor -%}
     </ul>
   </div>

   {% stylesheet %}
     .opening-hours ul {
       list-style: none;
       padding: 0;
       display: grid;
       gap: 0.5rem;
       color: var(--color-subtle);
     }
   {% endstylesheet %}

   {% schema %}
   {
     "name": "t:sections.opening_hours.name",
     "settings": [
       { "type": "text", "id": "heading", "label": "t:sections.opening_hours.settings.heading", "default": "Opening hours" }
     ],
     "blocks": [
       { "type": "row", "name": "t:sections.opening_hours.blocks.row", "settings": [
         { "type": "text", "id": "text", "label": "t:sections.opening_hours.settings.text", "default": "Mon–Fri 7:00–18:00" }
       ] }
     ],
     "presets": [{ "name": "t:sections.opening_hours.name" }]
   }
   {% endschema %}
   ```

   The section sits in the page's width by itself (every `.shopify-section` is the page grid); give its outer element `class="... full-width"` to span the window, as a banner does. Colours are the theme's variables (`var(--color-card)`, `var(--color-primary)`), buttons `class="button"` or `button--quiet`, boxes `class="card"`.
2. A section showing products reads them from a `collection` or `product_list` setting (`section.settings.collection.products`), with `limit:` in its `for`; pictures through `{% render 'image', image: product.featured_image, url: product.url, width: 600 %}`. With nothing chosen yet it shows the store's first products (`collections.all.products`), never invented ones.
3. The labels in `locales/en.default.schema.json` under `sections.<name>`; fixed words (not settings) in `locales/en.default.json`.
4. Place it: in `templates/<page>.json`, add it to `sections` with its settings and list its key in `order`.
5. `shopify theme check --fail-level error`.
