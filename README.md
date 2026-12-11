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

Change the `sizes` value to match how wide the image really shows in your layout.

## Step 4: Stop the page from jumping

- Always give images a width and height, or a fixed aspect ratio.
- Reserve space for banners and sliders.
- Avoid adding images late with scripts.

## Step 5: Reduce what loads at the start

- Load only the first slide of a slider at the start.
- Lazy load images below the fold.
- Limit how many products show per page on collection pages.
- Remove image-heavy sections you do not need.

## Test after each change

1. Preview the page on your theme copy.
2. Check the page on mobile and desktop.
3. Run PageSpeed Insights and compare with your starting notes.

Lab scores and real user data can differ. Check both.

## Safe workflow

Never edit your live theme first.

1. Duplicate the live theme.
2. Make changes on the copy.
3. Test before and after.
4. Publish only after the store owner approves.

Theme code differs from store to store. Shopify filters and settings can change over time. Check each snippet against your own theme and the Shopify developer docs before you use it.

## Image checklist

```
Hero image resized and not lazy loaded
Other images lazy loaded
Images have width and height
Sizes and widths set in image tags
No oversized files uploaded
Sliders load only the first slide first
Alt text added to key images
Tested on mobile and desktop
```

## Want help with your store images?

I fix slow Shopify stores on a theme copy, so your live store stays safe.

Message me on Upwork with your store link:
https://www.upwork.com/freelancers/~0146d6116bf5ce755f
