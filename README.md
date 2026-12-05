# rengimizkahve

Rengimiz Kahve sitesinin kaynagi. Cloudflare Workers (static assets) uzerinde yayinlanir.

- `public/` — yayinlanan dosyalar. Her alt dizin bir sayfa: `public/<slug>/index.html` → `/<slug>`
- `public/ortak/` — butun sayfalarin paylastigi CSS, logo ve paylasim gorselleri
- `wrangler.jsonc` — Cloudflare yapilandirmasi
