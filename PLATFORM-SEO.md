# BretaCommerce platform SEO

[← SEO hub](README.md) · [Content templates](SEO-CONTENT-TEMPLATES.md) · [Storefront catalog](STOREFRONT-TEMPLATE-CATALOG.md)

## Purpose

BretaCommerce has two SEO surfaces. They have different audiences and must not
compete with each other:

| Surface | Audience | Primary goal | Owner |
| --- | --- | --- | --- |
| Marketing site | Merchants evaluating BretaCommerce | Rank pages about creating and running an online store | BretaCommerce marketing team |
| Published merchant store | Shoppers looking for a merchant's products | Rank product, collection, category and editorial pages | Each merchant |

## Existing technical foundation

The codebase already implements the following for the public marketing site:

- A common metadata helper builds a canonical URL, description, Open Graph
  tags and Twitter tags for each public route. See [the SEO helper](https://github.com/techbreta/Ecommerce-website-fe/blob/main/src/lib/seo.ts).
- Organization, website, software, breadcrumb, article, FAQ and HowTo schema
  objects are available in the same helper.
- Public pages are included in [the generated sitemap](https://github.com/techbreta/Ecommerce-website-fe/blob/main/src/app/sitemap.ts).
- Private application, account and API routes are excluded in
  [the robots route](https://github.com/techbreta/Ecommerce-website-fe/blob/main/src/app/robots.ts).
- Storefront templates receive store SEO settings through /api/store; the
  platform's [template contract](https://github.com/techbreta/bretacommerce-templates/blob/main/README.md) documents the expected
  title, description, image, favicon, robots, canonical, sitemap and crawler
  behavior.
- The [edge worker](https://github.com/techbreta/techbretamart-edge-worker) fills the
  store-specific head for crawlers and link previews, and serves each store's
  robots.txt and sitemap.xml.

## Canonical public identity

- **Live website:** [https://www.techbretamart.com/](https://www.techbretamart.com/)
- **GitHub account:** [techbreta](https://github.com/techbreta)
- **Marketing-site repository:** [Ecommerce-website-fe](https://github.com/techbreta/Ecommerce-website-fe)
- **Template repository:** [bretacommerce-templates](https://github.com/techbreta/bretacommerce-templates)
- **Edge-worker repository:** [techbretamart-edge-worker](https://github.com/techbreta/techbretamart-edge-worker)

## Configuration before launch

1. Set NEXT_PUBLIC_SITE_URL to https://www.techbretamart.com in the
   marketing-site deployment. This is the canonical public URL. The current
   fallback is defined in
   [the SEO helper](https://github.com/techbreta/Ecommerce-website-fe/blob/main/src/lib/seo.ts).
2. Set one preferred protocol and hostname, then redirect every other domain,
   HTTP address and www variant to it with a permanent redirect.
3. Publish a square brand icon and a 1200 × 630 default share image.
4. Verify that the production sitemap uses only canonical, indexable URLs.
5. Add the final domain to Google Search Console and submit /sitemap.xml after
   the first production deployment.
6. Create analytics and conversion events separately from SEO metadata; do not
   put tracking parameters in canonical URLs.

## Indexing policy

| URL type | Index? | Canonical / action |
| --- | --- | --- |
| Homepage, features, pricing, templates and solutions | Yes | Self-canonical |
| Guides and blog posts | Yes, when complete and useful | Self-canonical; use Article/HowTo/FAQ markup only when it matches visible content |
| Template detail pages | Yes | Self-canonical; add a unique business-use-case description |
| Login, signup and password recovery | No | Keep out of the sitemap |
| Dashboard, admin, onboarding and API routes | No | Block in robots and do not link in the sitemap |
| Merchant product and collection pages | Yes, when active | Store's primary-domain canonical |
| Cart, checkout, account, order confirmation and internal search | No | noindex, follow; do not include in sitemap |
| Filter, sort and query-parameter variants | Usually no | Canonicalize to the clean category or collection URL unless the filtered page has unique, curated content |

## On-page standards

| Field | Standard |
| --- | --- |
| Title | One primary intent; aim for about 50–60 visible characters, include the brand only when it remains clear. |
| Meta description | A unique 140–160 character summary that explains the page benefit and invites the right click. |
| H1 | One clear human-readable page topic; it may be similar to, but need not exactly repeat, the title. |
| URL slug | Lowercase, short, descriptive and stable; use hyphens; do not add dates or tracking terms unless essential. |
| Images | Descriptive alternative text for meaningful images; file names that identify product/type; compressed responsive images. |
| Internal links | Link relevant guides, features, template pages and solution pages with descriptive anchor text. |
| Structured data | Describe visible, truthful page content only. Do not invent ratings, prices, FAQs or availability. |

## Release checklist

- [ ] NEXT_PUBLIC_SITE_URL points at the production canonical domain.
- [ ] The home, feature, pricing, template, solution, guide and blog pages
  return a unique title, description and self-canonical URL.
- [ ] robots.txt is reachable and points to the production sitemap.
- [ ] sitemap.xml returns only canonical indexable pages with no 3xx, 4xx or
  noindex URLs.
- [ ] Social preview tags use absolute production image URLs and render well in
  a link-preview tester.
- [ ] Schema validates and corresponds to text users can see on the page.
- [ ] Mobile pages render with content available without a user interaction.
- [ ] No private dashboard or checkout URL can be found in the sitemap.
- [ ] Each merchant template release has passed the template acceptance checks
  below.

## Storefront template acceptance checks

Every template in [the catalog](STOREFRONT-TEMPLATE-CATALOG.md) should pass:

- [ ] Store name, SEO title, description, share image and favicon can be
  supplied by the store rather than hard-coded.
- [ ] The primary store address is canonical, with aliases redirected to it.
- [ ] The route supports the sitemap paths listed in
  [the template contract](https://github.com/techbreta/bretacommerce-templates/blob/main/README.md).
- [ ] Product, collection, category, content and published blog pages produce
  a meaningful title, description and canonical URL.
- [ ] Cart, checkout, customer account, internal search and order pages are
  not indexable.
- [ ] Product images have useful alternative text; decorative images have empty
  alternative text.
- [ ] The mobile layout preserves headings, product names, prices and links in
  the initial HTML/rendered page.
- [ ] The template works when a store has no social image, logo or description.

## Measurement

Review monthly by page type, not only by total traffic:

| Report | Question it answers |
| --- | --- |
| Search performance | Which non-brand queries generate qualified merchant leads? |
| Index coverage | Which important URLs are excluded, duplicated, redirected or blocked? |
| Page experience | Which templates or routes are slow or unstable for mobile users? |
| Merchant-store health | Which stores lack titles, descriptions, share images, products or indexable content? |
| Conversion path | Which landing pages lead to trials, published stores and paid plans? |

