# Recipe: predictive search

The header gets a search field that shows matching products, with their prices and a link to all results, as the visitor types; Enter opens the search page. Built on Shopify's predictive search (`/search/suggest` with `resources[type]`, `resources[limit]`, and `section_id`). Without JavaScript the field is a plain search form. Tested in Chromium and WebKit: typing shows products and prices, a click on one opens it, the link to all results, Enter, and no script error.

It needs `window.routes.predictive_search_url` in `layout/theme.liquid` (the cart drawer recipe adds the whole `window.routes`; without it add the script tag with that one key).

## 1. The results section

`sections/predictive-search.liquid` (never placed on a template):

```liquid
{% comment %}
  The header's search suggestions, rendered by the Section Rendering API for
  /search/suggest (assets/predictive-search.js asks for it by the id
  "predictive-search"). Never placed on a template.
{% endcomment %}

{% if predictive_search.performed %}
  <div class="predictive-search__results" id="PredictiveSearchResults">
    {% if predictive_search.resources.products.size > 0 %}
      <ul aria-label="{{ 'search.suggestions' | t }}">
        {% for product in predictive_search.resources.products %}
          <li>
            <a href="{{ product.url }}">
              <span>{{ product.title }}</span>
              <span class="subtle">{{ product.price | money }}</span>
            </a>
          </li>
        {% endfor %}
      </ul>
    {% endif %}
    <a class="predictive-search__all" href="{{ routes.search_url }}?q={{ predictive_search.terms | url_encode }}">
      {{ 'search.search_for' | t: terms: predictive_search.terms }}
    </a>
  </div>
{% endif %}

{% stylesheet %}
  .predictive-search__all {
    display: block;
    padding: 0.5rem;
    color: var(--color-primary-strong);
  }
{% endstylesheet %}

{% schema %}
{
  "name": "t:general.predictive_search",
  "settings": []
}
{% endschema %}
```

## 2. The script

`assets/predictive-search.js`:

```js
/**
 * The header's search field shows matching products as the visitor types,
 * from Shopify's predictive search, as a plain list of links (Tab reaches
 * them). Enter still opens the search page.
 */
class PredictiveSearch extends HTMLElement {
  connectedCallback() {
    this.input = this.querySelector('input[type="search"]');
    this.results = this.querySelector('[data-predictive-results]');
    this.input.addEventListener('input', () => {
      clearTimeout(this.timer);
      this.timer = setTimeout(() => this.search(this.input.value.trim()), 250);
    });
    this.addEventListener('keydown', (event) => {
      if (event.key === 'Escape') this.close();
    });
    // Closed by a press outside, or once focus has left it: Safari never
    // focuses a link it clicks, so a link pressed inside must not close it.
    document.addEventListener('pointerdown', (event) => {
      if (!this.contains(event.target)) this.close();
    });
    this.addEventListener('focusout', () => {
      setTimeout(() => {
        if (!this.contains(document.activeElement)) this.close();
      });
    });
  }

  async search(terms) {
    this.controller?.abort();
    if (!terms) {
      this.close();
      return;
    }
    this.controller = new AbortController();
    const params = new URLSearchParams({
      q: terms,
      'resources[type]': 'product',
      'resources[limit]': '4',
      section_id: 'predictive-search',
    });
    try {
      const response = await fetch(`${window.routes.predictive_search_url}?${params}`, { signal: this.controller.signal });
      if (!response.ok) return;
      const html = new DOMParser().parseFromString(await response.text(), 'text/html');
      const found = html.querySelector('#PredictiveSearchResults');
      this.results.replaceChildren(...(found ? [found] : []));
      this.results.hidden = !found;
    } catch (error) {
      if (error.name !== 'AbortError') throw error;
    }
  }

  close() {
    this.results.hidden = true;
  }
}

customElements.define('predictive-search', PredictiveSearch);
```

## 3. The header

In `sections/header.liquid`, in place of the search icon's link:

```liquid
      <predictive-search class="site-header__search">
        <form action="{{ routes.search_url }}" method="get" role="search">
          <label class="visually-hidden" for="HeaderSearch">{{ 'search.title' | t }}</label>
          <input
            id="HeaderSearch"
            type="search"
            name="q"
            value="{{ search.terms | escape }}"
            placeholder="{{ 'search.title' | t }}"
            autocomplete="off"
          >
          <div class="site-header__suggestions card" id="PredictiveSearchPanel" data-predictive-results hidden></div>
        </form>
      </predictive-search>
```

Load the script before the header's `{% stylesheet %}` with `<script src="{{ 'predictive-search.js' | asset_url }}" defer></script>`, and add to the stylesheet:

```css
  .site-header__search {
    position: relative;
  }
  .site-header__search input {
    width: 12rem;
    min-height: 2.25rem;
  }
  .site-header__suggestions {
    position: absolute;
    top: calc(100% + 0.5rem);
    right: 0;
    z-index: 10;
    width: min(22rem, calc(100vw - 2 * var(--page-margin)));
    padding: 0.75rem;
  }
  .site-header__suggestions[hidden] {
    display: none;
  }
  .site-header__suggestions ul {
    list-style: none;
    padding: 0;
    margin: 0 0 0.5rem;
  }
  .site-header__suggestions li a {
    display: flex;
    justify-content: space-between;
    gap: 1rem;
    padding: 0.5rem;
    border-radius: var(--style-border-radius-inputs);
  }
  .site-header__suggestions li a:hover {
    background-color: var(--color-muted);
  }
```

On a phone the field may need its own row: let `.site-header__inner` wrap it, or show the field behind the search icon.

## 4. Words

`locales/en.default.json`, under `search`: `"suggestions": "Suggestions"`, `"search_for": "Search for “{{ terms }}”"`. `locales/en.default.schema.json`, under `general`: `"predictive_search": "Predictive search"`.
