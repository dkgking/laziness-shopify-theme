# Recipe: a cart drawer

Adding to the cart opens a drawer on the same page, with each line's quantity, a remove button, the subtotal, and checkout; the header's cart opens it too, and its count follows. Without JavaScript the product form still posts to `/cart` and the header's link opens the cart page. Built on Shopify's Ajax Cart API (`/cart/add.js`, `/cart/change.js` with `sections`) and the Section Rendering API. Tested against those APIs in Chromium and WebKit: add, quantity, remove, Escape, the count and the link's name ("Cart 3"), a sold-out variant, focus kept after a change, a double click adding once, and no JavaScript.

## 1. The drawer's section

`sections/cart-drawer.liquid` (never placed on a template: the layout renders it, and the script asks for it again by its id after each change):

```liquid
{% comment %}
  The cart drawer's content, rendered in layout/theme.liquid inside the drawer
  and again by the Section Rendering API after each change
  (assets/cart-drawer.js asks for it by the id "cart-drawer").
{% endcomment %}

<div class="cart-drawer__content" id="CartDrawerContent">
  <div class="cart-drawer__head">
    <h2 id="CartDrawerTitle">{{ 'cart.title' | t }}</h2>
    <button type="button" class="button--quiet cart-drawer__close" data-cart-close aria-label="{{ 'cart.close' | t }}">
      &times;
    </button>
  </div>

  {% if cart.item_count == 0 %}
    <p class="subtle">{{ 'cart.empty' | t }}</p>
  {% else %}
    <ul class="cart-drawer__items" role="list">
      {% for item in cart.items %}
        <li class="cart-drawer__item">
          {% if item.image %}
            {% render 'image', class: 'cart-drawer__image', image: item.image, url: item.url, width: 160 %}
          {% else %}
            <span class="cart-drawer__image cart-drawer__image--none"></span>
          {% endif %}
          <div>
            <p><a href="{{ item.url }}">{{ item.product.title }}</a></p>
            {% unless item.product.has_only_default_variant %}
              <p class="subtle">{{ item.variant.title }}</p>
            {% endunless %}
            <p>{{ item.final_line_price | money }}</p>
            <div class="cart-drawer__quantity">
              <button
                type="button"
                class="button--quiet"
                data-cart-line="{{ forloop.index }}"
                data-cart-quantity="{{ item.quantity | minus: 1 }}"
                data-cart-action="decrease"
                aria-label="{{ 'cart.decrease' | t: title: item.product.title }}"
              >
                &minus;
              </button>
              <span>{{ item.quantity }}</span>
              <button
                type="button"
                class="button--quiet"
                data-cart-line="{{ forloop.index }}"
                data-cart-quantity="{{ item.quantity | plus: 1 }}"
                data-cart-action="increase"
                aria-label="{{ 'cart.increase' | t: title: item.product.title }}"
              >
                +
              </button>
              <button
                type="button"
                class="button--quiet"
                data-cart-line="{{ forloop.index }}"
                data-cart-quantity="0"
                data-cart-action="remove"
                aria-label="{{ 'cart.remove_item' | t: title: item.product.title }}"
              >
                {{ 'cart.remove' | t }}
              </button>
            </div>
          </div>
        </li>
      {% endfor %}
    </ul>
  {% endif %}

  <p class="error" role="alert" data-cart-error></p>

  {% if cart.item_count > 0 %}
    <form action="{{ routes.cart_url }}" method="post" class="cart-drawer__foot">
      <p data-cart-subtotal>{{ 'cart.subtotal' | t }} <strong>{{ cart.total_price | money }}</strong></p>
      <button type="submit" name="checkout">{{ 'cart.checkout' | t }}</button>
    </form>
  {% endif %}
</div>

{% stylesheet %}
  .cart-drawer__content {
    height: 100%;
    display: flex;
    flex-direction: column;
    gap: 1rem;
    padding: 1.25rem;
    overflow-y: auto;
  }
  .cart-drawer__head {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 1rem;
  }
  .cart-drawer__head h2 {
    margin: 0;
    font-size: 1.25rem;
  }
  .cart-drawer__close {
    min-height: 2.5rem;
    padding-inline: 0.875rem;
  }
  .cart-drawer__items {
    list-style: none;
    padding: 0;
    margin: 0;
    display: grid;
    gap: 1rem;
  }
  .cart-drawer__item {
    display: grid;
    grid-template-columns: 4.5rem 1fr;
    gap: 0.875rem;
  }
  .cart-drawer__item p {
    margin: 0 0 0.25rem;
  }
  .cart-drawer__image--none {
    display: block;
    aspect-ratio: 1;
    border-radius: var(--style-border-radius-inputs);
    background-color: var(--color-muted);
  }
  .cart-drawer__image img {
    border-radius: var(--style-border-radius-inputs);
    background-color: var(--color-muted);
  }
  .cart-drawer__quantity {
    display: flex;
    flex-wrap: wrap;
    align-items: center;
    gap: 0.5rem;
  }
  .cart-drawer__quantity button {
    min-height: 2.75rem;
    min-width: 2.75rem;
    padding-inline: 0.75rem;
  }
  .cart-drawer__content[aria-busy='true'] button {
    opacity: 0.6;
    pointer-events: none;
  }
  .cart-drawer__foot {
    margin-top: auto;
    display: grid;
    gap: 0.75rem;
    padding-top: 1rem;
    border-top: 1px solid var(--color-border);
  }
  .cart-drawer__foot p {
    margin: 0;
  }
  [data-cart-error]:empty {
    display: none;
  }
{% endstylesheet %}

{% schema %}
{
  "name": "t:general.cart_drawer",
  "settings": []
}
{% endschema %}
```

## 2. The script

`assets/cart-drawer.js`:

```js
/**
 * The cart drawer: adds from any product form without leaving the page,
 * changes and removes lines, and keeps the header's count. Without
 * JavaScript the forms post to /cart as usual. One request at a time: a
 * click while one runs is ignored, so a double click never adds twice.
 */
class CartDrawer extends HTMLElement {
  connectedCallback() {
    this.dialog = this.querySelector('dialog');
    this.status = this.querySelector('[data-cart-status]');
    this.busy = false;
    this.onSubmit = this.onSubmit.bind(this);
    this.onClick = this.onClick.bind(this);
    document.addEventListener('submit', this.onSubmit);
    document.addEventListener('click', this.onClick);
    this.dialog.addEventListener('click', (event) => {
      if (event.target === this.dialog) this.dialog.close();
    });
  }

  disconnectedCallback() {
    document.removeEventListener('submit', this.onSubmit);
    document.removeEventListener('click', this.onClick);
  }

  async onSubmit(event) {
    const form = event.target;
    if (!(form instanceof HTMLFormElement) || !form.matches('form[action$="/cart/add"]')) return;
    event.preventDefault();
    if (this.busy) return;
    const formError = form.querySelector('[data-form-error]');
    if (formError) formError.textContent = '';
    const submit = form.querySelector('[type="submit"]');
    const body = new FormData(form);
    body.append('sections', 'cart-drawer');
    body.append('sections_url', window.location.pathname);
    const done = await this.request(`${window.routes.cart_add_url}.js`, { method: 'POST', body }, submit);
    if (!done.ok) {
      if (formError) formError.textContent = done.message;
      else window.alert(done.message);
      return;
    }
    this.render(done.data.sections['cart-drawer'], null);
    const cart = await (await fetch(`${window.routes.cart_url}.js`)).json();
    this.updateCount(cart.item_count);
    this.open();
  }

  onClick(event) {
    const target = event.target.closest('[data-cart-open], [data-cart-close], [data-cart-line]');
    if (!target) return;
    if (target.hasAttribute('data-cart-open')) {
      event.preventDefault();
      this.open();
    } else if (target.hasAttribute('data-cart-close')) {
      this.dialog.close();
    } else if (this.contains(target)) {
      this.change(target);
    }
  }

  async change(button) {
    const { cartLine, cartQuantity, cartAction } = button.dataset;
    const done = await this.request(`${window.routes.cart_change_url}.js`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        line: Number(cartLine),
        quantity: Number(cartQuantity),
        sections: ['cart-drawer'],
        sections_url: window.location.pathname,
      }),
    });
    if (!done.ok) {
      const error = this.querySelector('[data-cart-error]');
      if (error) error.textContent = done.message;
      return;
    }
    this.render(done.data.sections['cart-drawer'], { line: cartLine, action: cartAction });
    this.updateCount(done.data.item_count);
  }

  /** Sends one request, the drawer busy meanwhile; answers Shopify's own words on a refusal, such as "Linen apron is sold out." */
  async request(url, init, control = null) {
    this.busy = true;
    if (control) control.disabled = true;
    this.querySelector('#CartDrawerContent')?.setAttribute('aria-busy', 'true');
    try {
      const response = await fetch(url, { ...init, headers: { ...init.headers, Accept: 'application/json' } });
      const data = await response.json().catch(() => ({}));
      if (response.ok) return { ok: true, data };
      return { ok: false, message: data.description || data.message || this.dataset.errorText };
    } catch {
      return { ok: false, message: this.dataset.errorText };
    } finally {
      this.busy = false;
      if (control) control.disabled = false;
      this.querySelector('#CartDrawerContent')?.removeAttribute('aria-busy');
    }
  }

  /** Puts the new content in, focus back on the control that changed it (or on Close once its line is gone), and says the new subtotal. */
  render(html, from) {
    const next = new DOMParser().parseFromString(html, 'text/html').querySelector('#CartDrawerContent');
    const current = this.querySelector('#CartDrawerContent');
    if (!next || !current) return;
    current.replaceWith(next);
    if (from) {
      const same = next.querySelector(`[data-cart-line="${from.line}"][data-cart-action="${from.action}"]`);
      (same ?? next.querySelector('[data-cart-close]'))?.focus();
    }
    if (this.status) {
      const subtotal = next.querySelector('[data-cart-subtotal]');
      this.status.textContent = (subtotal ?? next.querySelector('.subtle'))?.textContent.trim() ?? '';
    }
  }

  updateCount(count) {
    for (const badge of document.querySelectorAll('[data-cart-count]')) {
      badge.textContent = count;
      badge.hidden = count === 0;
    }
  }

  open() {
    if (!this.dialog.open) this.dialog.showModal();
  }
}

customElements.define('cart-drawer', CartDrawer);
```

An add Shopify refuses (a variant sold out since the page loaded, more than the stock) answers 422 with its own words in `description`, such as "Linen apron is sold out."; the script shows them in the form's `[data-form-error]`, and the page stays as it was. A request that fails another way (no network, an answer that is not JSON) shows the drawer's `data-error-text`. After a change, focus goes back to the button that made it (Close once its line is gone), and the drawer's status line says the new subtotal to a screen reader.

## 3. The layout

In `layout/theme.liquid`, before `{{ content_for_header }}`:

```liquid
    <script>
      window.routes = {
        cart_url: '{{ routes.cart_url }}',
        cart_add_url: '{{ routes.cart_add_url }}',
        cart_change_url: '{{ routes.cart_change_url }}',
        predictive_search_url: '{{ routes.predictive_search_url }}',
      };
    </script>
    <script src="{{ 'cart-drawer.js' | asset_url }}" defer></script>
```

The dialog is the layout's, so its styles go at the end of `assets/critical.css`:

```css
.cart-drawer {
  width: min(26rem, 100vw);
  max-width: 100vw;
  height: 100dvh;
  max-height: 100dvh;
  margin: 0 0 0 auto;
  padding: 0;
  border: 0;
  border-left: 1px solid var(--color-border);
}

.cart-drawer::backdrop {
  background: rgb(0 0 0 / 0.4);
}

.cart-drawer .shopify-section {
  display: block;
  height: 100%;
}
```

After `{% sections 'footer-group' %}`:

```liquid
    <cart-drawer data-error-text="{{ 'cart.error' | t | escape }}">
      <dialog class="cart-drawer" aria-labelledby="CartDrawerTitle" scroll-lock>
        {% section 'cart-drawer' %}
        <p class="visually-hidden" role="status" data-cart-status></p>
      </dialog>
    </cart-drawer>
```

## 4. The header and the product form

In `sections/header.liquid`, the cart link opens the drawer and keeps a count the script can change. Replace the link and its count; its name is now its words and its count ("Cart 2"), so the `accessibility.cart_count` key is unused: delete it.

```liquid
      <a href="{{ routes.cart_url }}" class="site-header__cart" data-cart-open>
        {{- 'icon-cart.svg' | inline_asset_content -}}
        <span class="visually-hidden">{{ 'cart.title' | t }}</span>
        <span class="site-header__count" data-cart-count {% if cart.item_count == 0 %}hidden{% endif %}>
          {{- cart.item_count -}}
        </span>
      </a>
```

and in its stylesheet, before `.site-header__count {`:

```css
  .site-header__count[hidden] {
    display: none;
  }
```

In `sections/product.liquid`, inside the form, before the submit button:

```liquid
      <p class="error" role="alert" data-form-error></p>
```

## 5. Words

`locales/en.default.json`, under `cart`: `"close": "Close cart"`, `"decrease": "Decrease quantity of {{ title }}"`, `"increase": "Increase quantity of {{ title }}"`, `"remove_item": "Remove {{ title }}"`, `"error": "The cart could not be changed. Try again."`. `locales/en.default.schema.json`, under `general`: `"cart_drawer": "Cart drawer"`.
