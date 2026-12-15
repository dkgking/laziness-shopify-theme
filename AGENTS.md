# AGENTS.md

Guide for coding agents working in this repository. Read it, and `.claude/rules/`, before changing code.

## What this is

A **Shopify theme** (Online Store 2.0), made from Dawn 16.2.0:

- Liquid templates: `layout/`, `sections/`, `snippets/`, `templates/` (JSON templates naming sections, and `gift_card.liquid`).
- `config/settings_schema.json` defines the theme's settings (colour schemes, fonts, layout); `config/settings_data.json` holds their values.
- `locales/` holds every visible word (`en.default.json` and Dawn's other languages), and the Theme Editor's labels (`*.schema.json`).
- `assets/` holds the CSS, JavaScript, and icons the sections load.

The theme reads the store's own products, collections, pages, and blog: it never writes them. It is published to the user's store by the app, with a backup of the live theme; `.shopifyignore` keeps `.laziness/`, `.claude/`, `.agents/`, and these guides out of it.

## The example is not the store

Dawn's home page (image banner, featured collection, rich text) and its default words only show what the theme can do. **In the first round that builds the user's store**, choose the home page's sections for the store's kind and remove what it does not use with `.claude/skills/remove-example/SKILL.md`. Never hand back a theme that still shows Dawn's demo words.

## Working in Web Studio

- Work in `/workspace`, on this one theme. Never start a second theme beside it, and never start it over.
- Never commit, push, or change git history: Studio records each round itself.
- **The preview is already running** once a store is connected: `.laziness/preview.json` runs `shopify theme dev` on a hidden development theme of the user's store, with its real products, and reloads as you save. Without a connected store there is no preview; the checks still run.
- **Never run `shopify theme push`, `publish`, `delete`, `rename`, `share`, or `pull`**, and never `shopify auth`: the store's theme is changed only by the app's Publish, which keeps a backup. Never start `shopify theme dev` yourself.
- **Before you say a change is done**, run `shopify theme check --fail-level error` once, at the end, and fix what it reports.
- Never open a browser (Playwright, Chromium) to look at the store: Studio shows the preview and tells you what failed on the page.
- `/workspace/.cache` holds caches: never edit, format, search, or delete it.

## Commands

| Task | Command |
|---|---|
| Check the theme (Liquid, JSON, schemas, translations) | `shopify theme check --fail-level error` |
| The same, as JSON | `shopify theme check --output json` |
| Check that a JSON file parses | `jq empty config/settings_data.json` |

## Layout

```
layout/theme.liquid        # <head>, header and footer groups, content_for_layout
sections/                  # full-width parts of a page, each with its {% schema %}
snippets/                  # pieces rendered by sections ({% render %})
templates/*.json           # which sections each page type shows, in order, with their settings
config/settings_schema.json
config/settings_data.json  # colour schemes, fonts, and the other settings' values
locales/en.default.json    # every visible word, English
locales/en.default.schema.json  # the Theme Editor's labels
assets/                    # CSS, JS, icons
.laziness/                 # Web Studio: preview, template card
```

## Rules

The must-follow rules are in `.claude/rules/`: `liquid.md`, `settings.md`, `i18n.md`. In short:

- Colours and fonts are the theme's settings (colour schemes, `type_header_font`, `type_body_font`), read through Dawn's CSS variables, never hard-coded in a section.
- Every text a merchant may change is a section or block setting with a default, editable in the Theme Editor; every fixed word goes through `{{ 'key' | t }}`.
- A section has a `{% schema %}` whose JSON is valid, with `presets` when it can be added from the Theme Editor.
- No app, script, or font from another server unless the user asks: the store's speed and its customers' privacy come first.

## Task guides

Step-by-step guides in `.claude/skills/` (also at `.agents/skills/`, the same folder); read the one that matches the task before starting it:

| Task | Guide |
|---|---|
| Remove Dawn's demo sections and words (first round) | `.claude/skills/remove-example/SKILL.md` |
| Liquid, sections, blocks, schemas, filters | `.claude/skills/shopify-liquid/SKILL.md` |
| A section | `.claude/skills/add-section/SKILL.md` |
| A template (a page type, or another layout of one) | `.claude/skills/add-template/SKILL.md` |
| Review the store's HTML and CSS (accessibility, forms, focus, motion) | `.claude/skills/web-design-guidelines/SKILL.md` |
