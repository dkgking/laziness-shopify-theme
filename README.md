# Laziness Shopify theme

A Shopify theme made from [Dawn](https://github.com/Shopify/dawn) 16.2.0, as a template of Laziness's Web Studio: a project made from it is a theme the coding agent shapes to the user's store, previewed live on the store's own products (`shopify theme dev` on a hidden development theme), and published to it by the app with a backup of the live theme.

- The theme: `layout/`, `sections/`, `snippets/`, `templates/`, `config/`, `locales/`, `assets/`.
- For the coding agent: `AGENTS.md` (with `CLAUDE.md`), `.claude/rules/`, and `.claude/skills/` (also `.agents/skills/`).
- For Web Studio: `.laziness/` (the template's card, its setup questions, and the preview's command).

`.shopifyignore` keeps the agent's and Studio's files out of the theme sent to a store.

## License

Dawn is Shopify's, under the license in `LICENSE.md`: it may be used to develop themes for Shopify stores. The `shopify-liquid` guide is built from Shopify's AI Toolkit (MIT, `.claude/skills/shopify-liquid/NOTICE.md`).
