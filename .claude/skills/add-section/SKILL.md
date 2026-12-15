---
name: add-section
description: Add a section to the theme (sections/<name>.liquid with its CSS, schema, settings, blocks, presets, and translations) and place it on a template. Use when the store needs a part of a page Dawn's sections do not give, such as opening hours, a size guide, or a brewing guide.
---

# Add a section

First look for a Dawn section that does it with other settings (`rich-text`, `image-with-text`, `multicolumn`, `collapsible-content`, `featured-collection`, `collage`): a section added to a template with new settings is less code to keep.

1. `sections/<name>.liquid`, from the closest Dawn section:

   ```liquid
   {{ '<name>.css' | asset_url | stylesheet_tag }}

   <div class="color-{{ section.settings.color_scheme }} gradient">
     <div class="page-width section-{{ section.id }}-padding">
       <h2 class="h2">{{ section.settings.heading }}</h2>
       {%- for block in section.blocks -%}
         <div {{ block.shopify_attributes }}>{{ block.settings.text }}</div>
       {%- endfor -%}
     </div>
   </div>

   {% schema %}
   {
     "name": "t:sections.<name>.name",
     "settings": [
       { "type": "text", "id": "heading", "label": "t:sections.<name>.settings.heading.label", "default": "Opening hours" },
       { "type": "color_scheme", "id": "color_scheme", "label": "t:sections.all.colors.label", "default": "scheme-1" }
     ],
     "blocks": [
       { "type": "row", "name": "t:sections.<name>.blocks.row.name", "settings": [
         { "type": "text", "id": "text", "label": "t:sections.<name>.blocks.row.settings.text.label", "default": "Mon–Fri 7:00–18:00" }
       ] }
     ],
     "presets": [{ "name": "t:sections.<name>.presets.name" }]
   }
   {% endschema %}
   ```

2. `assets/<name>.css`: styles scoped to the section's classes, using Dawn's variables.
3. The labels in `locales/en.default.schema.json` under `sections.<name>`; fixed words (not settings) in `locales/en.default.json`.
4. Place it: in `templates/<page>.json`, add it to `sections` with its settings and list its key in `order`.
5. `shopify theme check --fail-level error`.
