# CLIENT_RESEARCH — Sourire Concept (Bir El Djir, Oran)

Research date: 2026-12-14
Sources fetched: Google Maps listing (via brief), DzAdvisor listing, Dalil Atibaa listing, Facebook page (blocked by login), sourireconcept.fr (website listed on DzAdvisor), project-provided logo.

## Identity

- **Business name:** Sourire Concept
- **Category:** Dental clinic / cabinet dentaire (also listed as "Teeth Whitening Service")
- **City:** Bir El Djir, Oran 31000, Algeria
- **Address:** Résidence Arcoprim el Mordjane, CEM Hai El Yasmine 2, Bir El Djir 31000, Oran
- **Plus code:** PFR6+F5G, Bir El Djir (geo 35.7017563, -0.5581802)
- **Rating:** 4.0/5 (Google), 4.0/5 (Dalil Atibaa), 5.0/5 from 1 review (DzAdvisor)
- **Existing website:** No dedicated clinic website found. DzAdvisor lists `sourireconcept.fr`, which is a UK-registered whitening-products and training shop (Sourire Concept LTD, founded 2017 by Nasserallah "Nasro" Berkoun). It is not a clinic site: it sells gels, LED lamps, kits and training, with an active "code ORAN" promotion for gels shipped from Algeria. Treated as the brand's commercial site, **not** as the clinic's website.
- **Important listing discrepancy:** The Google Maps listing in the brief shows 0540 28 58 79; directories show 0542 15 44 65. Both are published for the same address and both are used on the site. Business hours also differ between directories (DzAdvisor says 12:00–18:00, Sat–Thu); the brief's Google hours were kept as the primary source.

## Brand colors (extracted from public/images/client/profile.jpg)

| Token | Hex | Use |
|---|---|---|
| Deep teal | `#0F7C80` | Primary buttons, links, icons |
| Dark teal | `#0A5F63` | Hover states, booking panel gradient |
| Aqua / mint accent | `#18A7A6` | Eyebrows, focus rings, small accents |
| Pale teal wash | `#E6F5F4` | Icon tiles, highlight strips |
| Deep blue | `#16339E` | Secondary accent (from the sparkles in the logo) |
| Ink | `#0C2A31` | Headings, dark sections |
| Cream | `#F6FAF9` | Section backgrounds |

Logo: stylised tooth outline in deep teal with an inner dark-blue stroke and two blue sparkles on a light grey background. Rounded, clean, medical-modern.

## Typography

- Latin: **Manrope** (400–800), tight headings, generous body line-height.
- Arabic: **Noto Kufi Arabic** (400–700), automatically applied with `dir="rtl"`.
- Device fallbacks: Segoe UI / Tahoma.

## Copy summary (authentic details used)

Tagline direction: a neighbourhood dental practice in Bir El Djir that explains treatment clearly, with extended hours on Wednesday and Sunday until 20:00.

Services extracted verbatim from the listings (8):
1. Appareil dentaire (تقويم الأسنان)
2. Blanchiment dentaire (تبييض الأسنان)
3. Couronne dentaire (تيجان الأسنان)
4. Détartrage (إزالة الجير)
5. Extraction dentaire (قلع الأسنان)
6. Implant dentaire (زراعة الأسنان)
7. Prothèse dentaire (التركيبات السنية)
8. Soins de caries (علاج التسوس)

Opening hours (from the brief / Google listing): Sun 08:30–20:00, Mon 08:30–17:00, Tue 08:30–17:00, Wed 08:30–20:00, Thu 08:30–17:00, Fri closed, Sat 08:30–17:00.

Facilities mentioned on DzAdvisor: PMR access, PMR parking, PMR toilets, seating.

## Social & WhatsApp Contacts

```
facebook_url: https://www.facebook.com/sourire.concept.algerie/
instagram_url: 
linkedin_url: 
phone_whatsapp: +213542154465
```

- Facebook page "Sourire Concept | Bir el Djir" (≈144 likes, category Teeth Whitening Service, same Arcoprim address). Page content is login-gated; the URL and metadata were confirmed from the public search result.
- WhatsApp link `https://wa.me/213542154465` is the public WhatsApp link shown on the Dalil Atibaa listing for this exact business. It matches the second published phone number.
- Instagram / LinkedIn: no profile found for the clinic itself. `instagram.com/sourireconcept_fr` belongs to the Sourire Concept LTD products shop, so it was **not** recorded as the clinic's social profile.
- Email: the clinic publishes no email. `contact@sourireconcept.fr` is the only email published by the brand's listed website and is used for outreach only, with this caveat documented. It was **not** displayed on the clinic site.

## Assets

| File | Status | Source URL | Notes |
|---|---|---|---|
| `public/images/client/profile.jpg` | **[REAL]** | Provided in project folder | Official logo, used in header, footer, favicon and JSON-LD |
| `public/images/client/listing-photo-1.jpg` | **[REAL]** | https://dzadvisor.com/img/v1/17996/large | In-chair whitening session with gingival barrier, published on the clinic's listing |
| `public/images/client/listing-photo-2.jpg` | **[REAL]** | https://dzadvisor.com/img/v1/96238/gallery | Before/after smile collage published by the clinic |
| `public/images/stock/clinic-interior.jpg` | **[GENERIC_STOCK]** | https://images.unsplash.com/photo-1629909613654-28e377c37b09 | Hero / gallery: bright treatment room. Placeholder for a real clinic interior photo |
| `public/images/stock/dentist-tools.jpg` | **[GENERIC_STOCK]** | https://images.unsplash.com/photo-1606811841689-23dfddce3e95 | About section + gallery: practitioner explaining an X-ray |
| `public/images/stock/smile-closeup.jpg` | **[GENERIC_STOCK]** | https://images.unsplash.com/photo-1588776814546-1ffcf47267a5 | Gallery: panoramic X-ray review |
| `public/images/stock/dental-chair.jpg` | **[GENERIC_STOCK]** | https://images.unsplash.com/photo-1609840114035-3c981b782dfe | Gallery: clear aligner placement |

No stock image is used to replace the logo or the two genuine clinic treatment photos. All stock images are scene-setting placeholders and are disclosed in the outreach email as swappable.

## Implementation notes

- Bilingual FR/AR with instant toggle, `dir` switch and persisted choice (`localStorage`).
- Booking form composes a pre-filled WhatsApp message to the clinic (no backend, no fake confirmation).
- Live "open now" indicator computed in the visitor's clock against the published schedule.
- `Dentist` JSON-LD with address, geo, phone, hours and Facebook `sameAs`.
- No admin panel (deferred to `/add-admin` per brief).
