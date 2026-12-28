# Liquid

- Sections live in `sections/` with one `{% schema %}` each; pieces they share in `snippets/`, rendered with `{% render 'name', param: value %}` (its own scope: pass what it needs).
- Use the theme's own pieces: the CSS variables of `snippets/css-variables.liquid` (`var(--color-foreground)`, `var(--color-primary)`), the base styles of `assets/critical.css` (buttons, fields, `.card`), and the page grid every `.shopify-section` has (its children sit in the page's width; a child with `full-width` spans the window). A section's own CSS goes in its `{% stylesheet %}`.
- Images through `image_url` and `image_tag` with `widths` and `sizes`, and `loading: 'lazy'` below the first screen; never `img_url`.
- No parentheses or ternaries in Liquid conditions; `for` loops see at most 50 items: use `{% paginate %}` for a collection's products.
- `{{ block.shopify_attributes }}` on each block's wrapper, so the Theme Editor can select it.
- Scripts are files in `assets/` loaded with `defer`, no library from a CDN; a feature works without JavaScript first (a form that posts, a link), and the script improves it.
- A dropdown is the native `<select>`: `assets/critical.css` gives it the fields' look, a thin caret, and, where the browser lets it be styled, its list. Never add a caret icon of its own, set `appearance` or a `background` on it in a section's `{% stylesheet %}`, or wrap it to draw one (the caret would be lost or doubled); a list of your own (`role="listbox"`) only when an option needs more than words, and then it works by keyboard.
