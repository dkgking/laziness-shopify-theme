# Settings

- Colours come from the colour schemes (`settings.color_schemes`, applied by `color-{{ section.settings.color_scheme }}`); a section offers a `color_scheme` setting rather than its own colour pickers.
- Fonts are `font_picker` settings (`type_header_font`, `type_body_font`) from Shopify's font library, loaded with `font_face`: never a font file or a Google Fonts link.
- A setting has an `id`, a `label` through the schema locales (`t:sections.<name>.settings.<id>.label`), and a `default` that reads well in the store's language.
- `config/settings_data.json` is the store's saved values: change its `current` values for the look the user asked for; the merchant's own changes in the Theme Editor are read back by the app before a publish, so never reformat or reorder the file needlessly.
- Text on a scheme's background keeps a contrast of 4.5:1 at least (3:1 for large text).
