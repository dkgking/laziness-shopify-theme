# Laziness Shopify theme

A Shopify theme made from Shopify's [Skeleton theme](https://github.com/Shopify/skeleton-theme) 1.0.0, as a template of Laziness's Web Studio: a project made from it is a theme the coding agent shapes to the user's store, previewed live on the store's own products (`shopify theme dev` on a hidden development theme), and published to it by the app with a backup of the live theme.

It ships the frame every store keeps (header, footer, every page type's section, light and dark colours as theme settings) in Laziness's look, and one starter section (`sections/starter.liquid`) that the agent replaces with the store's home page in its first round. `sh .laziness/check-starter.sh` fails while the starter is still there. A cart drawer, filters and sort, and predictive search are tested recipes in the `shopify-liquid` guide, added when a store asks for them.

- The theme: `layout/`, `sections/`, `blocks/`, `snippets/`, `templates/`, `config/`, `locales/`, `assets/`.
- For the coding agent: `AGENTS.md` (with `CLAUDE.md`), `.claude/rules/`, and `.claude/skills/` (also `.agents/skills/`).
- For Web Studio: `.laziness/` (the template's card, its setup questions, the preview's command, and the starter check).

`.shopifyignore` keeps the agent's and Studio's files out of the theme sent to a store.

## License

Skeleton is Shopify's, under the license in `LICENSE.md`: it may be used to develop themes for Shopify stores. The `shopify-liquid` guide is built from Shopify's AI Toolkit (MIT, `.claude/skills/shopify-liquid/NOTICE.md`).
