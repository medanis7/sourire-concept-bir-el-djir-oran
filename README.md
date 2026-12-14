# Cabinet dentaire FAIZA HAMDI — Bir El Djir, Oran

Prototype site for **Cabinet dentaire FAIZA HAMDI**, a dental practice in Bir El Djir (Oran, Algeria), including a dedicated aesthetic dentistry section.

- Bilingual French / Arabic with instant toggle and automatic RTL layout
- Dental services plus aesthetic treatments: smile correction, Botox, treatment safety
- Phone, email, WhatsApp, Instagram and Facebook / Messenger in contact, booking and footer
- Content-driven: all copy and images live in `public/data/content.json`
- Existing project images reused; the logo and two treatment photos are still placeholders and should be replaced with the clinic's own assets

## Local preview

```bash
npx serve public
```

## Structure

```
public/
  index.html          # single-page prototype
  robots.txt
  sitemap.xml
  404.html
  data/content.json   # all editable content (FR/AR)
  images/client/      # existing client assets
  images/stock/       # generic placeholders
```

Deploy the `public/` folder to Cloudflare Pages. No build step is required.

Live: https://sourire-concept-bir-el-djir-oran.pages.dev
