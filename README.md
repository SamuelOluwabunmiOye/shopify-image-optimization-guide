# Shopify Image Optimization Guide

How to fix heavy images and speed up product pages on Shopify stores. Written in plain English for store owners and developers.

Images are often the biggest files on a Shopify page. Large or badly loaded images slow down LCP, push content around (CLS) and make the store feel slow on mobile. This guide shows what to check and what to fix.

## Common image problems

- Images much larger than the space they fill
- Photos saved at very high quality or size
- The main hero image set to lazy load
- Images without width and height, so the page jumps
- Many large images loading at once on collection pages
- Sliders and banners that load every slide at the start

## Step 1: Find the heavy images

1. Run PageSpeed Insights on your home page, a collection page and a product page.
2. Look for these items: **Properly size images**, **Defer offscreen images**, **Serve images in next-gen formats**, **Largest Contentful Paint element**.
3. Write down which images are flagged.

## Step 2: Fix the files before upload

- Resize images to the size you really need. A photo that shows at 800 px wide rarely needs a 4000 px file.
- Compress images before you upload them.
- Use clear file names, such as `blue-running-shoe-side.jpg`.
- Add short, honest alt text to product images.

## Step 3: Fix how the theme loads images

Use Shopify's image filters so the theme can serve the right size for each screen.

**Normal images (below the top of the page)**

```liquid
{{ image | image_url: width: 1200 | image_tag:
  widths: '400, 800, 1200',
  sizes: '(min-width: 750px) 50vw, 100vw',
  loading: 'lazy'
}}
```

**Main hero image (top of the page)**

Do not lazy load this one. Load it early.

```liquid
{{ image | image_url: width: 1600 | image_tag:
  widths: '800, 1200, 1600',
  sizes: '100vw',
  loading: 'eager',
  fetchpriority: 'high'
}}
```

Rules to follow:
- Use `fetchpriority: 'high'` only on the main image at the top of the page, and only on one image per page. Never use it together with lazy loading.
- Always set `sizes` on images that show at the top of the page.
- Four to six widths are usually enough. Too many widths can hurt caching.
- Change the `sizes` value to match how wide the image really shows in your layout.

## Step 4: Stop the page from jumping

- `image_tag` adds width and height for you. If your theme builds image t
