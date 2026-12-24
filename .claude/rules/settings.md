# Settings

- Colours are the theme's settings (`background_color` … `danger_color`, and their `dark_` twins), read through the CSS variables of `snippets/css-variables.liquid`. A new colour is a pair of settings (light and dark) and a variable there, not a colour picker in one section.
- The font is the `type_primary_font` setting, a `font_picker` of Shopify's font library (handles such as `sans_serif_n4`, `work_sans_n4`), loaded with `font_face`: never a font file or a Google Fonts link. A second font (for headings) is a second `font_picker` and a variable beside `--font-primary--family`.
- A setting has an `id`, a `label` through the schema locales: a section's own words under `t:sections.<name>.settings.<id>` (as `add-section` writes them), words several sections share under `t:labels.<id>` and `t:general.<id>` (as the theme's own sections use them), and a `default` that reads well in the store's language.
- `config/settings_data.json` is the store's saved values: change its `current` values for the look the user asked for; the merchant's own changes in the Theme Editor are read back by the app before a publish, so never reformat or reorder the file needlessly.
- Text on its background keeps a contrast of 4.5:1 at least (3:1 for large text), light and dark.
