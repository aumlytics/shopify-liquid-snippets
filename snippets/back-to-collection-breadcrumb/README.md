# Back to Collection Breadcrumb Navigation

A smart breadcrumb navigation snippet for Shopify that remembers which collection the customer came from and provides accurate "back to collection" navigation.

## The Problem

When customers navigate from a collection to a product page, Shopify's default breadcrumbs often show:
- The product's first collection (alphabetically), not where they came from
- A generic "Products" link that doesn't help navigation
- No collection context at all

This creates a frustrating user experience and breaks the natural shopping flow.

## The Solution

This snippet uses JavaScript to track the customer's navigation path and stores the referring collection in `sessionStorage`. It then displays an accurate breadcrumb that links back to the **actual** collection they came from.

## Features

- ✅ **Smart Collection Memory** - Remembers the actual collection the customer navigated from
- ✅ **Fallback Support** - Falls back to product's primary collection if no history exists
- ✅ **SEO Friendly** - Uses proper Schema.org BreadcrumbList markup
- ✅ **Fully Accessible** - ARIA labels, roles, and semantic HTML
- ✅ **OS 2.0 Compatible** - Works with Dawn, Horizon, Craft, and all OS 2.0 themes
- ✅ **Zero Dependencies** - Pure Liquid and vanilla JavaScript
- ✅ **Customizable** - Easy to style and configure
- ✅ **Performance Optimized** - Minimal JavaScript, no external requests

## Installation

### Step 1: Add the Liquid Snippet

Copy `back-to-collection-breadcrumb.liquid` to your theme's `snippets/` folder:


your-theme/
├── snippets/
│   └── back-to-collection-breadcrumb.liquid
```

### Step 2: Add the JavaScript

Copy `snippet.js` to your theme's `assets/` folder and rename it:

```
your-theme/
├── assets/
│   └── back-to-collection-breadcrumb.js
```

### Step 3: Include the Snippet

Add the snippet to your product template. For OS 2.0 themes, edit `sections/main-product.liquid` or your product template:

```liquid
{%- comment -%}
  Add this near the top of your product section, 
  typically after the opening container div
{%- endcomment -%}

{% render 'back-to-collection-breadcrumb' %}
```

### Step 4: (Optional) Add to Collection Pages for Tracking

For the best experience, also include the snippet on collection pages to ensure navigation is tracked:

```liquid
{% render 'back-to-collection-breadcrumb', page_type: 'collection' %}
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `show_home` | Boolean | `true` | Whether to show "Home" as the first breadcrumb item |
| `home_text` | String | `"Home"` | Text for the home link |
| `separator` | String | `"/"` | Character(s) used between breadcrumb items |
| `show_product_title` | Boolean | `true` | Whether to show the current product title as the last item |
| `truncate_length` | Number | `50` | Maximum characters for product title before truncating |
| `collection_fallback` | String | `"all"` | Fallback collection handle if no collection is found |
| `enable_schema` | Boolean | `true` | Whether to output Schema.org JSON-LD markup |
| `page_type` | String | `auto` | Force a page type: `"product"`, `"collection"`, or `auto` |
| `custom_class` | String | `""` | Additional CSS class(es) to add to the wrapper |

## Usage Examples

### Basic Usage

```liquid
{% render 'back-to-collection-breadcrumb' %}
```

### Custom Separator with Chevron

```liquid
{% render 'back-to-collection-breadcrumb',
  separator: '›',
  show_home: true
%}
```

### Without Home Link

```liquid
{% render 'back-to-collection-breadcrumb',
  show_home: false
%}
```

### Custom Styling Class

```liquid
{% render 'back-to-collection-breadcrumb',
  custom_class: 'my-custom-breadcrumb'
%}
```

### Full Customization

```liquid
{% render 'back-to-collection-breadcrumb',
  show_home: true,
  home_text: 'Shop',
  separator: '→',
  show_product_title: true,
  truncate_length: 30,
  collection_fallback: 'shop-all',
  enable_schema: true,
  custom_class: 'breadcrumb--large'
%}
```

### On Collection Pages (Tracking Only)

```liquid
{% render 'back-to-collection-breadcrumb', page_type: 'collection' %}
```

## Styling Customization

The snippet includes scoped CSS with CSS custom properties for easy theming. Override these in your theme's CSS:

```css
.breadcrumb-nav {
  --breadcrumb-font-size: 0.875rem;
  --breadcrumb-link-color: #2563eb;
  --breadcrumb-link-hover-color: #1d4ed8;
  --breadcrumb-text-color: #6b7280;
  --breadcrumb-separator-color: #9ca3af;
  --breadcrumb-spacing: 0.5rem;
  --breadcrumb-padding: 1rem 0;
}
```

Or add your own styles using the `custom_class` parameter:

```css
.my-custom-breadcrumb {
  background: #f9fafb;
  padding: 1rem;
  border-radius: 0.5rem;
}

.my-custom-breadcrumb .breadcrumb-nav__link {
  font-weight: 600;
}
```

## How It Works

1. **On Collection Pages**: When a customer views a collection, JavaScript stores the collection URL and title in `sessionStorage`.

2. **On Product Pages**: The snippet checks `sessionStorage` for a stored collection. If found, it uses that collection for the breadcrumb. If not, it falls back to the product's first collection.

3. **Dynamic Update**: JavaScript updates the breadcrumb link dynamically if a stored collection is found, ensuring the displayed path matches the customer's actual navigation.

4. **SEO Markup**: Schema.org BreadcrumbList JSON-LD is generated for search engines, using the server-side rendered collection (the fallback or primary collection).

## Browser Support

- Chrome 60+
- Firefox 55+
- Safari 11+
- Edge 79+
- iOS Safari 11+
- Chrome for Android 60+

## Accessibility

This snippet follows WCAG 2.1 AA guidelines:

- Uses semantic `<nav>` element with `aria-label`
- Implements `role="list"` and `role="listitem"` for consistent screen reader behavior
- Current page marked with `aria-current="page"`
- Proper focus indicators on interactive elements
- Sufficient color contrast (customizable via CSS variables)

## Troubleshooting

### Breadcrumb shows wrong collection

Ensure the JavaScript file is loading correctly. Check the browser console for errors.

### Breadcrumb doesn't remember collection after page refresh

This is expected behavior. `sessionStorage` is cleared when the browser tab is closed. For persistent memory, modify the JavaScript to use `localStorage` instead (see code comments).

### Schema markup not appearing

Verify `enable_schema: true` and check that you're on a product page. Schema is only output on product pages.

### Styling looks broken

The snippet uses scoped CSS with low specificity. Your theme's CSS may need `!important` or more specific selectors to override.

## Changelog

### v1.0.0
- Initial release
- Smart collection memory using sessionStorage
- Full accessibility support
- Schema.org markup
- Customizable parameters
- Scoped CSS with CSS custom properties

## License

MIT License - Free for personal and commercial use.

## Support

For issues or feature requests, please open an issue on GitHub or contact the theme developer.
```

---
