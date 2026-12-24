# Recipe: filters and sort on a collection

A collection page with Shopify's storefront filters (the ones the store set up in Search & Discovery: options such as colour and size, availability, price) and its sort options. Each change opens the filtered address at once; the active filters show above the products, each a link that removes it. Without JavaScript the form's Apply button submits it. Prices go in the address as amounts with a decimal point (`divided_by: 100.0` of the cents), whatever the store's money format: a format with decimal commas would read `12,99` as 1299. Tested: filtering keeps the filter in the address, a price of 12.5 kept as 12.5, the active filter's remove link, sort by price, and no JavaScript.

## 1. The form

In `sections/collection.liquid`, after the `<h1>`:

```liquid
{% liquid
  assign sort_by = collection.sort_by | default: collection.default_sort_by
%}

<form class="facets" action="{{ collection.url }}" method="get" data-facets>
  {% for filter in collection.filters %}
    <details class="facets__group" {% if filter.active_values.size > 0 %}open{% endif %}>
      <summary>{{ filter.label }}</summary>
      <div class="facets__values">
        {% case filter.type %}
          {% when 'price_range' %}
            <label>
              {{ 'collections.price_from' | t }}
              <input
                type="number"
                name="{{ filter.min_value.param_name }}"
                min="0"
                step="0.01"
                placeholder="0"
                {% if filter.min_value.value %}
                  value="{{ filter.min_value.value | divided_by: 100.0 }}"
                {% endif %}
              >
            </label>
            <label>
              {{ 'collections.price_to' | t }}
              <input
                type="number"
                name="{{ filter.max_value.param_name }}"
                min="0"
                step="0.01"
                placeholder="{{ filter.range_max | divided_by: 100.0 | ceil }}"
                {% if filter.max_value.value %}
                  value="{{ filter.max_value.value | divided_by: 100.0 }}"
                {% endif %}
              >
            </label>
          {% else %}
            {% for value in filter.values %}
              <label>
                <input
                  type="checkbox"
                  name="{{ value.param_name }}"
                  value="{{ value.value }}"
                  {% if value.active %}
                    checked
                  {% elsif value.count == 0 %}
                    disabled
                  {% endif %}
                >
                {{ value.label }} <span class="subtle">({{ value.count }})</span>
              </label>
            {% endfor %}
        {% endcase %}
      </div>
    </details>
  {% endfor %}

  <label class="facets__sort">
    {{ 'collections.sort_by' | t }}
    <select name="sort_by">
      {% for option in collection.sort_options %}
        <option value="{{ option.value }}" {% if option.value == sort_by %}selected{% endif %}>{{ option.name }}</option>
      {% endfor %}
    </select>
  </label>

  <button type="submit" data-facets-apply>{{ 'collections.apply' | t }}</button>
</form>

{% capture active_filters %}
  {% for filter in collection.filters %}
    {% for value in filter.active_values %}
      <a class="button button--quiet" href="{{ value.url_to_remove }}" aria-label="{{ 'collections.remove_filter' | t: label: value.label }}">{{ value.label }} &times;</a>
    {% endfor %}
    {% if filter.type == 'price_range' %}
      {% if filter.min_value.value or filter.max_value.value %}
        <a class="button button--quiet" href="{{ filter.url_to_remove }}">{{ filter.label }} &times;</a>
      {% endif %}
    {% endif %}
  {% endfor %}
{% endcapture %}
{% if active_filters != blank %}
  <div class="facets__active">{{ active_filters }}</div>
{% endif %}
```

The form's names and values are Shopify's (`value.param_name`, `filter.min_value.param_name`), and each remove link is its `url_to_remove`: never build them by hand. A filter shows only when the store set it up; with none the form keeps the sort alone.

## 2. Its styles

In the section's `{% stylesheet %}`:

```css
  .facets {
    display: flex;
    flex-wrap: wrap;
    align-items: flex-start;
    gap: 0.75rem;
    margin-bottom: 1rem;
  }
  .facets__group {
    position: relative;
  }
  .facets__group summary {
    min-height: 2.75rem;
    display: flex;
    align-items: center;
    padding: 0.5rem 1rem;
    border: 1px solid var(--color-border);
    border-radius: 999px;
    cursor: pointer;
  }
  .facets__values {
    display: grid;
    gap: 0.5rem;
    margin-top: 0.5rem;
    padding: 1rem;
    border: 1px solid var(--color-border);
    border-radius: var(--style-border-radius-inputs);
    background-color: var(--color-card);
  }
  .facets__values label,
  .facets__sort {
    display: flex;
    align-items: center;
    gap: 0.5rem;
  }
  .facets__active {
    display: flex;
    flex-wrap: wrap;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
  }
```

## 3. The script

`assets/facets.js`, loaded by the section before its `{% schema %}` with `<script src="{{ 'facets.js' | asset_url }}" defer></script>`:

```js
/**
 * Filters and sort apply as soon as one changes: the form's address is opened
 * without its empty fields. Without JavaScript the form's Apply button
 * submits it.
 */
for (const form of document.querySelectorAll('form[data-facets]')) {
  form.querySelector('[data-facets-apply]')?.setAttribute('hidden', '');
  form.addEventListener('change', () => {
    const params = new URLSearchParams();
    for (const [name, value] of new FormData(form)) {
      if (value !== '') params.append(name, value);
    }
    const query = params.toString();
    window.location.assign(query ? `${form.action}?${query}` : form.action);
  });
}
```

## 4. Words

`locales/en.default.json`, under `collections`: `"sort_by": "Sort by"`, `"apply": "Apply"`, `"price_from": "From"`, `"price_to": "To"`, `"remove_filter": "Remove filter {{ label }}"`.

The search page takes the same form with `search.filters`, `search.sort_options`, and `action="{{ routes.search_url }}"` plus a hidden `q`.
