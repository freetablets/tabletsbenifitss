# Image Replacement Guide

The site already includes final SVG images so Cloudflare Pages will not show broken images.

To replace them with your own images later:

1. Open image-manifest.json.
2. Use the exact filename listed for each image.
3. Replace the matching file inside one of these folders:
   - assets/images/final/home/
   - assets/images/final/posts/
   - assets/images/final/infographics/
4. Keep width and height close to the manifest size.
5. Push the changed files to GitHub main.
6. Cloudflare Pages will redeploy and show the new images automatically.

Current image format is SVG. You can keep SVG, or change to WebP later. If you change file extensions, update the matching HTML image src paths and image-manifest.json.
