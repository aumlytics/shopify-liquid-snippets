# Product Image Gallery Thumbnail Slider

A responsive, accessible product image gallery with clickable thumbnail navigation and touch swipe support for mobile devices.

## What It Solves

- Provides an intuitive way for customers to browse multiple product images
- Offers touch-friendly swipe gestures for mobile users
- Improves product page UX with smooth transitions and visual feedback
- Maintains accessibility standards for screen readers and keyboard navigation

## Features

- ✅ Responsive design (mobile, tablet, desktop)
- ✅ Touch swipe support for mobile devices
- ✅ Keyboard navigation (arrow keys, tab)
- ✅ Thumbnail slider with overflow scrolling
- ✅ Image zoom on hover (optional)
- ✅ Lazy loading for performance
- ✅ Full accessibility (ARIA labels, roles, focus management)
- ✅ No external dependencies
- ✅ Works with Shopify OS 2.0 themes

## Installation

### Step 1: Create the Snippet File

Copy `product-image-gallery-thumbnail-slider.liquid` to your theme's `snippets/` folder.

### Step 2: Add JavaScript

Copy `snippet.js` content to your theme's `assets/` folder as `product-gallery-slider.js`, or include the JavaScript inline within the snippet (already included).

### Step 3: Include in Product Template

Add the snippet to your product template or section:

{% render 'product-image-gallery-thumbnail-slider', product: product %}

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `product` | Object | **required** | The Shopify product object |
| `main_image_size` | String | `'800x800'` | Main image dimensions |
| `thumbnail_size` | String | `'100x100'` | Thumbnail image dimensions |
| `enable_zoom` | Boolean | `true` | Enable hover zoom on main image |
| `enable_swipe` | Boolean | `true` | Enable touch swipe on mobile |
| `thumbnails_position` | String | `'bottom'` | Position: 'bottom' or 'left' |
| `thumbnails_to_show` | Number | `5` | Number of visible thumbnails |
| `lazy_load` | Boolean | `true` | Enable lazy loading for images |
| `aspect_ratio` | String | `'square'` | Options: 'square', 'portrait', 'landscape', 'natural' |
| `gallery_id` | String | `'main'` | Unique ID for multiple galleries |

## Example Usage

### Basic Usage

```liquid
{% render 'product-image-gallery-thumbnail-slider', product: product %}
```

### Custom Configuration

```liquid
{% render 'product-image-gallery-thumbnail-slider',
  product: product,
  main_image_size: '1200x1200',
  thumbnail_size: '80x80',
  enable_zoom: true,
  enable_swipe: true,
  thumbnails_position: 'left',
  thumbnails_to_show: 4,
  lazy_load: true,
  aspect_ratio: 'portrait',
  gallery_id: 'featured'
%}
```

### Multiple Galleries on Same Page

```liquid
{% render 'product-image-gallery-thumbnail-slider',
  product: product,
  gallery_id: 'gallery-1'
%}

{% render 'product-image-gallery-thumbnail-slider',
  product: related_product,
  gallery_id: 'gallery-2'
%}
```

## Variant Image Support

The gallery automatically updates when a variant is selected. Add this to your variant selector JavaScript:

```javascript
document.addEventListener('variant:changed', function(event) {
  const gallery = document.querySelector('[data-product-gallery]');
  if (gallery && gallery.productGallery) {
    gallery.productGallery.goToVariantImage(event.detail.variant);
  }
});
```

## Customization

### CSS Custom Properties

Override these CSS variables to match your theme:

```css
:root {
  --gallery-thumbnail-border-color: #e0e0e0;
  --gallery-thumbnail-active-color: #000000;
  --gallery-transition-duration: 0.3s;
  --gallery-zoom-scale: 1.5;
  --gallery-nav-button-bg: rgba(255, 255, 255, 0.9);
  --gallery-nav-button-color: #333333;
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

### Images not loading
- Verify product has images attached
- Check image URL filters are correct for your theme

### Swipe not working on mobile
- Ensure `enable_swipe: true` is set
- Check for conflicting touch event handlers

### Thumbnails not scrolling
- Verify `thumbnails_to_show` is less than total images
- Check container has proper overflow styles

## License

MIT License - Free for commercial and personal use.

---
