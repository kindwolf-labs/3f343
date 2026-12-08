# Development

The public catalog list is in [`README.md`](../README.md) and [`README.zh-CN.md`](../README.zh-CN.md). The notes below are the detail-page render and deploy instructions that used to live on the repository front page.

## Detail pages
New listings should be rendered with `renderDetailPage()` in `site/detail-page.cjs` (en and zh). That head matches the rich pattern already live on pages such as `/en/games/outpace-346/`: meta description, hreflang, absolute Open Graph URL and image, VideoGame JSON-LD, and Vercel Web Analytics. Copy comes from the catalog description or the sentence already on the page. Feature-tag lines (`玩法：` / `技术：`) and “no description” placeholders stay out of the meta description.

Backfill an existing static tree without rewriting `robots.txt` or `sitemap.xml`:

```bash
node scripts/render-game-detail.cjs --catalog catalog.json --patch-root out
node scripts/render-game-detail.cjs --catalog catalog.json --slug gitche-gumee-1299 --locale en
```

Current production HTML is packed into `pages.json.gz` and deployed on the Vercel project `3f343-home-refresh` (`src/build.cjs` only unpacks that archive). `3f343.com` serves that bundle. Merging this repo does not rewrite pages already deployed. The next ingest needs a full detail-page regen with this renderer, then the usual deploy. Leave `robots.txt` and `sitemap.xml` as they are.
