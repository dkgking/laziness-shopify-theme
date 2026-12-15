---
name: remove-example
description: Replace Dawn's demo home page and default words with the store's own (sections chosen for its kind, its words in their defaults), and remove the sections and presets it does not use. Use on the first round that builds the user's store, or whenever Dawn's demo words still show.
---

# Remove the example

1. `templates/index.json`: keep, reorder, or replace Dawn's sections (`image_banner`, `rich_text`, `featured_collection`, `collage`, `video`, `multicolumn`) for the store's kind, and write their settings' words for the store. A featured collection names a collection by handle the store may not have: leave it empty (`""`) for the merchant to pick, or `all`.
2. The header and footer groups (`sections/header-group.json`, `sections/footer-group.json`): the announcement bar's text, the footer's blocks.
3. `config/settings_data.json`: the colour schemes and fonts for the store (`settings.md`), and its social links left empty for the merchant.
4. Sections no template uses and the merchant will not add can stay: Dawn's sections are the Theme Editor's library. Remove only what you added and no longer use.
5. Keep `LICENSE.md` and the credit to Dawn in `README.md`.
6. `shopify theme check --fail-level error`.
