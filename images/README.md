# Images Folder

## Required Images

### Product Image
- **Filename**: `product.jpg` (with `product.webp` for modern browsers)
- **Dimensions**: 600x600px (square, optimized for retina)
- **Format**: WebP preferred, JPG fallback
- **Size target**: < 50KB for WebP, < 80KB for JPG

Currently using `product.svg` as a placeholder. Replace with actual product photo.

### Certificate of Analysis (COA)
- **Filename**: `coa.png` (with `coa.webp` for modern browsers)
- **Dimensions**: 800px wide (maintain aspect ratio)
- **Format**: WebP preferred, PNG fallback
- **Size target**: < 100KB
- **Note**: This is lazy-loaded so slightly larger is acceptable

The user provided a COA image that should be saved here.

## Image Optimization Tips

1. Use [Squoosh](https://squoosh.app/) to convert to WebP
2. Keep quality at 80-85% for WebP
3. Always include width/height attributes in HTML to prevent CLS
4. Product image loads eagerly (above fold)
5. COA image loads lazily (below fold)
