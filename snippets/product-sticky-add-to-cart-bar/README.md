# Sticky Add to Cart Bar with Variant Selector

A production-ready Shopify snippet that displays a fixed bottom bar with product information, variant selector, and add-to-cart functionality when the main product buy section scrolls out of view.

## What It Solves

When customers scroll down to read product descriptions, reviews, or other content, they lose sight of the add-to-cart button. This snippet keeps the purchase option always accessible, reducing friction and potentially increasing conversions.

## Features

- 🎯 **Smart Visibility** - Only appears when the main buy section is out of view
- 🔄 **Variant Sync** - Syncs with the main product form's variant selector
- 💰 **Dynamic Pricing** - Updates price when variants change
- 📱 **Fully Responsive** - Optimized for mobile, tablet, and desktop
- ♿ **Accessible** - Proper ARIA labels, keyboard navigation, and screen reader support
- 🎨 **Customizable** - Configurable colors, positioning, and behavior
- 🚀 **Performance** - Debounced scroll handling, no external dependencies
- 🛒 **AJAX Cart** - Optional AJAX add-to-cart with feedback

## Installation

### Step 1: Create the Snippet Files

1. In your Shopify admin, go to **Online Store > Themes > Edit code**
2. Under **Snippets**, click **Add a new snippet**
3. Name it `product-sticky-add-to-cart-bar` and paste the liquid code
4. Create another snippet named `product-sticky-add-to-cart-bar-js` for the JavaScript (or include inline)

### Step 2: Include in Product Template

Add this line to your product template (usually `sections/main-product.liquid` or `templates/product.liquid`):

```liquid
{% render 'product-sticky-add-to-cart-bar', product: product %}

**Recommended placement:** Just before the closing `</section>` tag of your main product section.

### Step 3: Mark Your Main Buy Section

Add a `data-buy-section` attribute to your main add-to-cart form container:

```liquid
<div class="product-form-container" data-buy-section>
  <!-- Your existing product form -->
</div>
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `product` | Object | **Required** | The product object |
| `show_thumbnail` | Boolean | `true` | Show product thumbnail image |
| `show_title` | Boolean | `true` | Show product title |
| `show_price` | Boolean | `true` | Show current price |
| `show_compare_price` | Boolean | `true` | Show compare-at price if available |
| `show_variant_selector` | Boolean | `true` | Show variant dropdown (if variants exist) |
| `button_text` | String | `'Add to Cart'` | Add to cart button text |
| `sold_out_text` | String | `'Sold Out'` | Text when variant is unavailable |
| `sticky_position` | String | `'bottom'` | Position: 'bottom' or 'top' |
| `z_index` | Number | `999` | CSS z-index value |
| `offset_threshold` | Number | `100` | Pixels past buy section before showing |
| `enable_ajax` | Boolean | `true` | Use AJAX add-to-cart |
| `main_form_id` | String | `'product-form-{{ product.id }}'` | ID of main product form to sync with |
| `background_color` | String | `'#ffffff'` | Bar background color |
| `text_color` | String | `'#1a1a1a'` | Text color |
| `button_bg_color` | String | `'#1a1a1a'` | Button background color |
| `button_text_color` | String | `'#ffffff'` | Button text color |
| `accent_color` | String | `'#c41e3a'` | Sale/accent color |

## Example Usage

### Basic Usage

```liquid
{% render 'product-sticky-add-to-cart-bar', product: product %}
```

### Minimal Bar (No Image/Title)

```liquid
{% render 'product-sticky-add-to-cart-bar',
  product: product,
  show_thumbnail: false,
  show_title: false
%}
```

### Custom Styling

```liquid
{% render 'product-sticky-add-to-cart-bar',
  product: product,
  background_color: '#1a1a1a',
  text_color: '#ffffff',
  button_bg_color: '#c41e3a',
  button_text_color: '#ffffff'
%}
```

### Top Position

```liquid
{% render 'product-sticky-add-to-cart-bar',
  product: product,
  sticky_position: 'top'
%}
```

### Without AJAX (Standard Form Submit)

```liquid
{% render 'product-sticky-add-to-cart-bar',
  product: product,
  enable_ajax: false
%}
```

### Custom Button Text

```liquid
{% render 'product-sticky-add-to-cart-bar',
  product: product,
  button_text: 'Buy Now',
  sold_out_text: 'Currently Unavailable'
%}
```

## Syncing with Main Product Form

The sticky bar automatically syncs with your main product form. For this to work:

1. Your main variant selector should have `name="id"` attribute
2. Wrap your main buy section with `data-buy-section` attribute
3. Optionally set a form ID matching the `main_form_id` parameter

The bar listens for changes on the main form and updates accordingly.

## Customization

### CSS Custom Properties

You can override styles using CSS custom properties in your theme:

```css
:root {
  --sticky-bar-bg: #ffffff;
  --sticky-bar-text: #1a1a1a;
  --sticky-bar-button-bg: #1a1a1a;
  --sticky-bar-button-text: #ffffff;
  --sticky-bar-shadow: 0 -4px 20px rgba(0, 0, 0, 0.1);
}
```

### Animation Customization

Modify the transition in CSS:

```css
.sticky-add-to-cart-bar {
  transition: transform 0.4s cubic-bezier(0.16, 1, 0.3, 1);
}
```

## Browser Support

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+
- iOS Safari 12+
- Android Chrome 60+

## Troubleshooting

### Bar Not Appearing

1. Ensure `data-buy-section` attribute is on your main buy section
2. Check browser console for JavaScript errors
3. Verify the product has variants/is available

### Variant Not Syncing

1. Confirm your main variant selector has `name="id"`
2. Check the `main_form_id` parameter matches your form ID

### Z-Index Issues

Increase the `z_index` parameter if other elements appear above the bar:

```liquid
{% render 'product-sticky-add-to-cart-bar',
  product: product,
  z_index: 9999
%}
```

## Performance Notes

- Uses `requestAnimationFrame` for smooth scroll handling
- Debounced resize listener (150ms)
- Passive scroll listeners for better scroll performance
- Minimal DOM queries (cached on init)
- CSS transforms for GPU-accelerated animations

## Accessibility

- Proper `role="region"` with `aria-label`
- Form labels associated with inputs
- Keyboard-accessible controls
- `aria-hidden` when bar is not visible
- Focus management after add-to-cart
- Screen reader announcements for status changes

## License

MIT License - Free for personal and commercial use.
```

---
