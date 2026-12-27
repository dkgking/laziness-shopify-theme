---
name: add-sample-products
description: Pick the sample products the preview shows (.laziness/sample/kind) or write the store's own (.laziness/sample/catalog.json, pictures in .laziness/sample/media/), then check them with laziness-shopify-check. Use when the user describes what the store sells, asks for other sample products, or the preview shows products that do not fit the store.
---

# The store's sample products

When no store is connected, the preview shows the theme over sample products: a pack for the kind of store, or the store's own catalog. It is a stand-in, not Shopify: it renders the theme's Liquid with a cart, search, filters, and Section Rendering, but checkout, customer accounts, discounts, markets, and metafields are not there, and a filter it lacks renders empty (`laziness-shopify-check` names it). None of it is published: products belong to the user's store, and only the theme goes there.

The preview reads the catalog on each request: after a change, reload it. Never start a server yourself.

## 1. The kind

`.laziness/sample/kind` holds one word, the pack: `fashion`, `coffee`, `skincare`, `furniture`, `bakery`, or `books`. Pick the nearest for what the store sells (a tea shop: `coffee`; a candle maker: `skincare` or `furniture`, whichever is nearer). None, or a word that is not a pack, shows a general pack of homeware.

## 2. The store's own catalog

When no pack fits (ceramics, bicycles, flowers) or the user named their products, write `.laziness/sample/catalog.json`. It comes before the kind's pack.

```json
{
	"shop": { "name": "Gốm Bát Tràng", "description": "Bowls and cups thrown by hand", "currency": "VND" },
	"products": [
		{
			"handle": "rice-bowl",
			"title": "Rice bowl",
			"vendor": "Gốm Bát Tràng",
			"type": "Bowls",
			"tags": ["bowls", "gift"],
			"price": "180000",
			"compare_at_price": "220000",
			"description": "<p>Celadon glaze, 12 cm across.</p>",
			"options": [{ "name": "Glaze", "values": ["Celadon", "Ash"] }, { "name": "Size", "values": ["Small", "Large"] }],
			"variants": [
				{ "options": ["Celadon", "Small"], "price": "180000" },
				{ "options": ["Celadon", "Large"], "price": "240000", "image": "rice-bowl-large.svg" }
			],
			"sold_out": [["Ash", "Large"]],
			"images": [{ "src": "rice-bowl.svg", "alt": "A celadon rice bowl" }]
		}
	],
	"collections": [
		{ "handle": "bowls", "title": "Bowls", "description": "<p>…</p>", "image": { "src": "rice-bowl.svg", "alt": "…" }, "products": ["rice-bowl"] }
	],
	"pages": [{ "handle": "about", "title": "About us", "body": "<p>…</p>" }],
	"blogs": [
		{
			"handle": "news",
			"title": "News",
			"articles": [
				{ "handle": "a-new-glaze", "title": "A new glaze", "author": "Lan", "published_at": "2026-11-02T09:00:00Z", "excerpt": "<p>…</p>", "body": "<p>…</p>", "image": { "src": "rice-bowl.svg", "alt": "…" }, "tags": ["glaze"] }
			]
		}
	],
	"menus": {
		"main-menu": [{ "title": "Shop all", "url": "/collections/all" }, { "title": "Bowls", "url": "/collections/bowls" }],
		"footer": [{ "title": "Search", "url": "/search" }, { "title": "About us", "url": "/pages/about" }]
	}
}
```

- Required: `shop.name`, `shop.currency` (three letters), and products with a `title`, a `handle` (lowercase words joined by hyphens, each once), and a `price` in the currency's units (`"48.00"`, `"180000"` for VND).
- `options`: at most three. Without `variants`, every combination of their values is a variant at the product's price; `variants` gives some their own price or picture. `sold_out` lists combinations that cannot be bought; `"available": false` makes the whole product sold out.
- `collections` list products by handle; `/collections/all` lists every product by itself. Without `menus`, the menus link the first collections and pages.
- About twelve products, a few collections, two or three pages, a blog with two articles: enough to fill every page type, as a real store of that kind would.
- Write for the user's store and in their language: products, prices, and words that fit. Never real people's names, reviews, or quotes the user did not give.

## 3. Pictures

A picture is a file in `.laziness/sample/media/` (svg, png, jpg, webp), named by its file name in `src`. Make pictures you are allowed to use: flat SVG drawings of the products that you draw yourself (a 500 by 500 `viewBox`, a plain background, a `<title>`), pictures the user gave, or pictures the app's image tool made for this project when it offers you one. Never copy a picture from a website, and never link one.

## 4. Check

Run `laziness-shopify-check`. A mistake in the catalog prints one line naming the entry and the field (`products[2].price must be a number such as "48.00"`), a picture the catalog names but `media/` lacks is named too, and then every page type is rendered over the catalog, printing what broke and where. Fix it and run it again.
