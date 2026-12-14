# Sourire Concept — Bir El Djir, Oran

Prototype site for **Sourire Concept**, a dental practice in Bir El Djir (Oran, Algeria).

- Bilingual French / Arabic with instant toggle and automatic RTL layout
- 8 services, real opening hours, click-to-call, WhatsApp booking
- Content-driven: all copy and images live in `public/data/content.json`
- Real client logo and two real treatment photos; remaining visuals are tagged generic stock in `CLIENT_RESEARCH.md`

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
  data/content.json   # all editable content (FR/AR)
  images/client/      # real client assets
  images/stock/       # generic placeholders
```

Live: https://sourire-concept-bir-el-djir-oran.pages.dev
