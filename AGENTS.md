# AGENTS.md

Guide for coding agents working in this repository. Read it, and `.claude/rules/`, before changing code.

## What this is

A **Shopify theme** (Online Store 2.0), made from Shopify's Skeleton theme 1.0.0:

- Liquid templates: `layout/`, `sections/`, `snippets/`, `templates/` (JSON templates naming sections, and `gift_card.liquid`).
- `config/settings_schema.json` defines the theme's settings (colours light and dark, font, layout); `config/settings_data.json` holds the store's values.
- `locales/` holds every visible word (`en.default.json`), and the Theme Editor's labels (`en.default.schema.json`).
- `assets/` holds `critical.css` (the theme's base styles), icons, and the scripts sections load.

The theme reads the store's own products, collections, pages, and blog: it never writes them. It is published to the user's store by the app, with a backup of the live theme; `.shopifyignore` keeps `.laziness/`, `.claude/`, `.agents/`, and these guides out of it.

## The starter page

The home page (`templates/index.json`) shows one section of the template's own: the **starter page**, `sections/starter.liquid` (marked `laziness:starter`), with the store's first products under it. It is a placeholder, not a design to keep. **In the first round**, give the home page the store's own sections in `templates/index.json`, and delete `sections/starter.liquid` and the `starter` keys of both locale files. `sh .laziness/check-starter.sh` fails while any theme file still holds the marker (outside `*.md` and the tool folders), and Studio runs the same check when you end.

Nothing else is an example: the header, footer, and the sections of the other page types are the frame every store keeps and restyles. They are plain on purpose; give them the store's look.

## The pages of a store

| Page | Template | Section | What it holds |
|---|---|---|---|
| Home | `templates/index.json` | the store's own (it replaces `starter`) | Sections made for the store's kind (`add-section`) |
| Collection | `templates/collection.json` | `collection` | The collection's products, 20 a page; filters and sort when the store has many (recipe below) |
| All collections | `templates/list-collections.json` | `collections` | Every collection |
| Product | `templates/product.json` | `product` | Pictures, price, variants, quantity, add to cart |
| Cart | `templates/cart.json` | `cart` | Lines, quantities, subtotal, checkout; a drawer when asked (recipe below) |
| Search | `templates/search.json` | `search` | The search form and results |
| Page | `templates/page.json` | `page` | A page of the store's (About, Contact, shipping) |
| Blog, article | `templates/blog.json`, `article.json` | `blog`, `article` | The store's blog |
| Not found | `templates/404.json` | `404` | A short line and a way back to shopping |
| Password, gift card | `templates/password.json`, `gift_card.liquid` | | Shopify's own; keep them |

The header's menu is the store's `main-menu` and the footer's its `footer` menu (Online Store → Navigation): the theme reads them, never writes them.

## The look

The colours are theme settings, light and dark (`config/settings_schema.json`: background, foreground, card, muted, subtle, border, field border, primary, primary foreground, primary strong, danger), turned into CSS variables by `snippets/css-variables.liquid`: `var(--color-background)`, `var(--color-foreground)`, `var(--color-card)`, `var(--color-muted)`, `var(--color-subtle)`, `var(--color-border)`, `var(--color-field-border)`, `var(--color-primary)`, `var(--color-primary-foreground)`, `var(--color-primary-strong)`, `var(--color-danger)`; with `--style-border-radius-cards`, `--style-border-radius-inputs`, `--page-width`, `--page-margin`. `assets/critical.css` styles headings, links, fields, buttons (`button`, `.button`, `.button--quiet`), `.card`, `.subtle`, `.error`, and `.visually-hidden` once for every page. Use those, never raw colours. To change the look, change the settings' defaults (and the store's values in `config/settings_data.json` when it has any), not section by section. Dark mode follows the visitor's device while `dark_mode` is on.

The footer's "Made with Laziness" line is the footer section's `made_with_laziness` setting: it stays unless the user asks to take it away.

## Working in Web Studio

- Work in `/workspace`, on this one theme. Never start a second theme beside it, and never start it over.
- Never commit, push, or change git history: Studio records each round itself.
- **The preview is already running**: `.laziness/preview.json` runs `laziness-shopify-dev`. Once a store is connected, it runs `shopify theme dev` on a hidden development theme of the user's store, with its real products, and reloads as you save. Without one, it shows the theme over **sample products** (a stand-in storefront, labelled so in Studio): the pack of `.laziness/sample/kind` (fashion, coffee, skincare, furniture, bakery, books), or the store's own `.laziness/sample/catalog.json` (the `add-sample-products` guide). The stand-in is close to Shopify, not Shopify: checkout, customer accounts, discounts, and markets are not there.
- **Never run `shopify theme push`, `publish`, `delete`, `rename`, `share`, or `pull`**, and never `shopify auth`: the store's theme is changed only by the app's Publish, which keeps a backup. Never start `shopify theme dev` yourself.
- **Before you say a change is done**, run `sh .laziness/check-starter.sh`, `shopify theme check --fail-level error`, and `laziness-shopify-check` once, at the end, and fix what they report.
- Never open a browser (Playwright, Chromium) to look at the store: Studio shows the preview and tells you what failed on the page.
- `/workspace/.cache` holds caches: never edit, format, search, or delete it.

## Commands

| Task | Command |
|---|---|
| Check the theme (Liquid, JSON, schemas, translations) | `shopify theme check --fail-level error` |
| Check that the starter page is gone | `sh .laziness/check-starter.sh` |
| The same, as JSON | `shopify theme check --output json` |
| Check the setting values, and render every page type over the sample products (Liquid errors, missing translations, filters the stand-in lacks) | `laziness-shopify-check` |
| Check that a JSON file parses | `jq empty config/settings_schema.json` (`settings_data.json`, `templates/*.json`, and the section groups start with Shopify's comment block, which `jq` refuses: theme check reads them) |

## Layout

```
layout/theme.liquid        # <head>, header and footer groups, content_for_layout
sections/                  # full-width parts of a page, each with its {% schema %}
snippets/                  # pieces rendered by sections ({% render %})
templates/*.json           # which sections each page type shows, in order, with their settings
config/settings_schema.json
config/settings_data.json  # the store's values of those settings
locales/en.default.json    # every visible word, English
locales/en.default.schema.json  # the Theme Editor's labels
assets/                    # critical.css, icons, scripts
blocks/                    # theme blocks (group, text) for sections that nest blocks
.laziness/                 # Web Studio: preview, template card, starter check, sample products (sample/)
```

## Rules

The must-follow rules are in `.claude/rules/`: `liquid.md`, `settings.md`, `i18n.md`. In short:

- Colours and the font are the theme's settings, read through the CSS variables of `snippets/css-variables.liquid`, never hard-coded in a section.
- Every text a merchant may change is a section or block setting with a default, editable in the Theme Editor; every fixed word goes through `{{ 'key' | t }}`.
- A section has a `{% schema %}` whose JSON is valid, with `presets` when it can be added from the Theme Editor.
- No app, script, or font from another server unless the user asks: the store's speed and its customers' privacy come first.

## Task guides

Step-by-step guides in `.claude/skills/` (also at `.agents/skills/`, the same folder); read the one that matches the task before starting it:

| Task | Guide |
|---|---|
| Liquid, sections, blocks, schemas, filters | `.claude/skills/shopify-liquid/SKILL.md` |
| A cart drawer | `.claude/skills/shopify-liquid/recipes/cart-drawer.md` |
| Filters and sort on a collection | `.claude/skills/shopify-liquid/recipes/filters-and-sort.md` |
| Search suggestions as you type | `.claude/skills/shopify-liquid/recipes/predictive-search.md` |
| A section | `.claude/skills/add-section/SKILL.md` |
| A template (a page type, or another layout of one) | `.claude/skills/add-template/SKILL.md` |
| The sample products the preview shows (a pack, or the store's own) | `.claude/skills/add-sample-products/SKILL.md` |
| Review the store's HTML and CSS (accessibility, forms, focus, motion) | `.claude/skills/web-design-guidelines/SKILL.md` |
