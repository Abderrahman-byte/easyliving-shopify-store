# Easy Living — multi-brand Shopify theme

Copy of the current Shokz theme (`shokz-morocco-clarity`), reworked for a small
premium multi-brand store (3 to 6 brands), mobile first. Same branding, French only.

The old theme stays live; this one is installed as an **unpublished** theme until
the catalogue is ready.

## Structure

| Page | Template | Sections |
|---|---|---|
| Home | `index.json` | Hero → Categories → Best sellers → Banner → Brands → New arrivals → 2 banners → Reviews |
| Category | `collection.json` (default) | Header (category style) → Products + filters → SEO text + FAQ |
| Brand | `collection.brand.json` | Header (photo banner + logo) → Products + filters → SEO text + FAQ |
| Shokz brand | `collection.brand-shokz.json` | Brand page + the 3 former Shokz homepage heroes (keeps the SEO content) |
| All brands | `page.brands.json` | Brand cards (h1) |
| Product | `product.json` | Brand link above the title, the rest unchanged |

New files are prefixed `el-` (`sections/el-*.liquid`, `blocks/el-brand-link.liquid`).

## Concepts

- **Category = collection** using the default template.
- **Brand = collection** using the `brand` template (or `brand-shokz` for Shokz).
  Its **handle must match the product vendor**: vendor `Shokz` → `/collections/shokz`.
  This is how product pages link to their brand.
- Adding a brand needs no code: create the collection, fill its metafields, pick the
  `brand` template, add it to the homepage "Nos marques" section and the brands page.

## One-time setup in the Shopify admin

### 1. Collection metafields
Settings → Custom data → Collections, namespace `custom`:

| Key | Type | Used for |
|---|---|---|
| `brand_logo` | File (image) | Brand logo (cards, brand banner, product page). PNG/SVG with a transparent background |
| `brand_tagline` | Single line text | One-line brand pitch on brand cards and banner |
| `quick_links` | List of collections | Chips under the title. Brand → its categories; category → its brands |
| `seo_content` | Rich text | Long text at the bottom of the page (SEO/GEO) |
| `faq` | List of metaobjects (`FAQ`) | FAQ at the bottom + FAQPage markup |

### 2. FAQ metaobject
Settings → Custom data → Metaobjects → add definition `FAQ` (type `faq`):
- `question`: single line text
- `answer`: multi-line text

### 3. Collections
- One collection per category, default template, with a square or portrait image.
- One collection per brand, template `brand`, with a lifestyle photo as the collection
  image (portrait-friendly, no text in the image).
- A page "Nos marques" with handle `marques`, template `brands`.

### 4. Navigation (main menu)
`Catégories` (one sub-item per category collection) · `Marques` → `/pages/marques` (sub-items: each brand)
· `Nouveautés` · `Conseils` (blog).

### 5. Theme editor
- Homepage: pick collections in "Catégories" and "Nos marques", pick the collections of the
  two product lists, upload hero and banner images (desktop + mobile portrait).
- Brands page: pick the brand collections.

## Images (mobile first)
- Hero: desktop 2400×1200, mobile 1080×1350. No text in the image.
- Banners: desktop 2000×900 (1 banner) or 1200×900 (2 banners), mobile 1080×1350.
- Brand photo (collection image): 1200×1500.
- Category image: 1000×1250 (or 1000×1000 product cut-out with "Contenir").

## Deploy
Connect this repo in Shopify: Online Store → Themes → Add theme → Connect from GitHub,
branch `main`. It installs as unpublished; preview from there.
