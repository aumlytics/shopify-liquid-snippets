# Product Image and Video Gallery

A production-ready Shopify snippet that creates a unified gallery displaying product images and videos (YouTube, Vimeo, or hosted MP4) with thumbnail navigation.

## What It Solves

Standard Shopify product templates separate images from videos or don't support mixed media well. This snippet:

- Unifies images and videos in a single, cohesive gallery
- Supports YouTube, Vimeo, and self-hosted MP4 videos
- Provides accessible thumbnail navigation
- Works seamlessly with OS 2.0 themes (Dawn, Horizon, Craft)
- Lazy loads media for optimal performance
- Handles responsive layouts gracefully

## Installation

### Step 1: Add the Liquid Snippet

Copy `product-image-video-gallery.liquid` to your theme's `snippets/` folder.

### Step 2: Add the JavaScript

Copy `snippet.js` content to your theme's `assets/` folder as `product-image-video-gallery.js`.

Or, include the JavaScript inline by adding it to your theme's main JavaScript file.

### Step 3: Include in Your Product Template

Add the snippet to your product template (e.g., `sections/main-product.liquid`):

```liquid
{% render 'product-image-video-gallery',
  product: product,
  video_urls: product.metafields.custom.video_urls,
  aspect_ratio: '4/3',
  enable_zoom: true,
  thumbnail_position: 'bottom',
  lazy_load: true
%}

### Step 4: Configure Video URLs (Optional)

Create a metafield for video URLs:

1. Go to **Settings > Custom data > Products**
2. Add a metafield:
   - Name: `Video URLs`
   - Namespace and key: `custom.video_urls`
   - Type: `Multi-line text` or `List of URLs`

Enter video URLs (one per line):
```
https://www.youtube.com/watch?v=dQw4w9WgXcQ
https://vimeo.com/123456789
https://cdn.shopify.com/videos/my-product-video.mp4
```

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `product` | Object | **Required** | The Shopify product object |
| `video_urls` | String/Array | `nil` | Newline-separated video URLs or array of URLs |
| `aspect_ratio` | String | `'1/1'` | CSS aspect ratio for the main viewer (`'1/1'`, `'4/3'`, `'16/9'`, `'3/4'`) |
| `enable_zoom` | Boolean | `true` | Enable click-to-zoom on images |
| `thumbnail_position` | String | `'bottom'` | Thumbnail placement: `'bottom'`, `'left'`, `'right'` |
| `lazy_load` | Boolean | `true` | Lazy load images and videos |
| `show_thumbnails` | Boolean | `true` | Show/hide thumbnail navigation |
| `max_thumbnails` | Number | `8` | Maximum thumbnails to display (rest accessible via scroll) |
| `autoplay_video` | Boolean | `false` | Autoplay videos when selected |
| `loop_video` | Boolean | `true` | Loop videos when they end |
| `muted_video` | Boolean | `true` | Start videos muted (required for autoplay) |
| `section_id` | String | `'main'` | Unique ID for multiple galleries on one page |

## Example Configurations

### Basic Usage

```liquid
{% render 'product-image-video-gallery', product: product %}
```

### With External Videos

```liquid
{% render 'product-image-video-gallery',
  product: product,
  video_urls: 'https://www.youtube.com/watch?v=abc123
https://vimeo.com/456789',
  aspect_ratio: '16/9'
%}
```

### Left-Side Thumbnails (Desktop)

```liquid
{% render 'product-image-video-gallery',
  product: product,
  thumbnail_position: 'left',
  aspect_ratio: '4/3',
  enable_zoom: true
%}
```

### Multiple Galleries on One Page

```liquid
{% render 'product-image-video-gallery',
  product: product,
  section_id: 'gallery-1'
%}

{% render 'product-image-video-gallery',
  product: related_product,
  section_id: 'gallery-2'
%}
```

### Using with Metafields

```liquid
{% comment %} Using product metafield for videos {% endcomment %}
{% render 'product-image-video-gallery',
  product: product,
  video_urls: product.metafields.custom.product_videos.value,
  autoplay_video: false,
  loop_video: true
%}
```

## Supported Video Formats

| Platform | URL Formats |
|----------|-------------|
| YouTube | `youtube.com/watch?v=ID`, `youtu.be/ID`, `youtube.com/embed/ID` |
| Vimeo | `vimeo.com/ID`, `player.vimeo.com/video/ID` |
| MP4 | Any URL ending in `.mp4` or Shopify CDN video URLs |

## Accessibility Features

- Full keyboard navigation (Arrow keys, Tab, Enter)
- ARIA labels on all interactive elements
- Screen reader announcements for slide changes
- Focus management and visible focus states
- Reduced motion support for users who prefer it
- Proper heading hierarchy

## Browser Support

- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

## Troubleshooting

### Videos not loading
- Check that video URLs are correct and publicly accessible
- YouTube/Vimeo videos must be embeddable (not private)
- Check browser console for CORS errors

### Thumbnails not showing
- Ensure `show_thumbnails: true`
- Product must have media attached
- Check for CSS conflicts with theme styles

### Zoom not working
- Ensure `enable_zoom: true`
- Only works on images, not videos
- Check for JavaScript errors in console

## Performance Considerations

- Images use `srcset` for responsive loading
- Videos load only when selected (lazy loading)
- YouTube/Vimeo use `loading="lazy"` on iframes
- Thumbnail images use smaller sizes
- Intersection Observer used for lazy loading

## Customization

The snippet uses CSS custom properties for easy theming:

```css
:root {
  --pivg-primary-color: #000;
  --pivg-secondary-color: #666;
  --pivg-border-color: #e0e0e0;
  --pivg-active-border-color: #000;
  --pivg-background: #fff;
  --pivg-thumbnail-size: 64px;
  --pivg-gap: 10px;
  --pivg-border-radius: 4px;
  --pivg-transition-duration: 0.3s;
}
```

## License

MIT License - Free for personal and commercial use.
```

---
