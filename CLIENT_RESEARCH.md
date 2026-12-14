# CLIENT_RESEARCH — Cabinet dentaire FAIZA HAMDI (Bir El Djir, Oran)

Research date: 2026-12-14
Updated: rebranded prototype for Cabinet dentaire FAIZA HAMDI, reusing the existing structure, palette and image set as instructed. Contact details below were supplied by the client. No new claims were invented.

## Identity

- **Business name:** Cabinet dentaire FAIZA HAMDI
- **Practitioner:** Dr Faiza Hamdi
- **Category:** Dental clinic / cabinet dentaire, with aesthetic dentistry
- **City:** Bir El Djir, Oran 31000, Algeria
- **Address:** Résidence Arcoprim el Mordjane, CEM Hai El Yasmine 2, Bir El Djir 31000, Oran
- **Plus code:** PFR6+F5G, Bir El Djir (geo 35.7017563, -0.5581802)
- **Phone:** 0540 28 58 79 (also 0542 15 44 65, the number behind the published WhatsApp link)
- **Email:** dr.hamdi.faiza@gmail.com — supplied by the client, now used across booking and contact sections
- **Instagram:** [@dr.hamdi_faiza](https://www.instagram.com/dr.hamdi_faiza/) — supplied by the client
- **Facebook / Messenger:** [Cabinet dentaire FAIZA HAMDI](https://www.facebook.com/share/1JSin5YxBh/) — supplied by the client

## Aesthetic treatments (added section)

The site now has a dedicated `#esthetique` section, in both French and Arabic, covering:

1. **Correction du sourire / تصحيح وتجميل الابتسامة** — smile line, tooth shape and shade analysis before any treatment.
2. **Traitement par Botox / العلاج بالبوتوكس** — muscular contractions and smile asymmetries, only after assessment.
3. **Sécurité des traitements esthétiques / سلامة وأمان العلاجات التجميلية** — verified indications, compliant products and follow-up; oral health always comes first.

Related approaches are linked back to the existing services: whitening, crowns, braces and dentures. No price, product brand or medical promise was added.

## Brand colors (kept from the existing prototype / provided logo)

| Token | Hex | Use |
|---|---|---|
| Deep teal | `#0F7C80` | Primary buttons, links, icons |
| Dark teal | `#0A5F63` | Hover states, booking panel gradient |
| Aqua / mint accent | `#18A7A6` | Eyebrows, focus rings, small accents |
| Pale teal wash | `#E6F5F4` | Icon tiles, highlight strips |
| Deep blue | `#16339E` | Secondary accent |
| Ink | `#0C2A31` | Headings, dark sections |
| Cream | `#F6FAF9` | Section backgrounds |

## Typography

- Latin: **Manrope** (400–800), tight headings, generous body line-height.
- Arabic: **Noto Kufi Arabic** (400–700), applied automatically with `dir="rtl"`.
- Device fallbacks: Segoe UI / Tahoma.

## Content used

- Existing services kept: soins de caries, détartrage, blanchiment, couronnes, appareil dentaire, implant, prothèse, extraction.
- Existing opening hours kept: Sun/Wed 08:30–20:00; Mon/Tue/Thu/Sat 08:30–17:00; Friday closed.
- Bilingual FR/AR with instant toggle and RTL layout.
- Booking form composes a pre-filled WhatsApp message; email and phone are also offered as direct contact options.

## Social & WhatsApp Contacts

```
facebook_url: https://www.facebook.com/share/1JSin5YxBh/
instagram_url: https://www.instagram.com/dr.hamdi_faiza/
linkedin_url: 
phone_whatsapp: +213542154465
email: dr.hamdi.faiza@gmail.com
```

## Assets

| File | Status | Source | Notes |
|---|---|---|---|
| `public/images/client/profile.jpg` | **[CARRIED OVER]** | Existing project asset | Logo from the previous prototype. It still shows the old "Sourire Concept" mark, so it should be replaced with the FAIZA HAMDI logo as soon as the client provides one. Used in header, footer, favicon and JSON-LD. |
| `public/images/client/listing-photo-1.jpg` | **[PLACEHOLDER]** | Existing project asset (previous clinic listing) | In-chair whitening session. Kept per instruction, now labelled "Aperçu" on the site, not "photo réelle". |
| `public/images/client/listing-photo-2.jpg` | **[PLACEHOLDER]** | Existing project asset (previous clinic listing) | Before/after smile collage. Kept and labelled "Aperçu". |
| `public/images/stock/clinic-interior.jpg` | **[GENERIC_STOCK]** | Unsplash | Hero / gallery treatment room. |
| `public/images/stock/dentist-tools.jpg` | **[GENERIC_STOCK]** | Unsplash | About section: practitioner explaining an X-ray. |
| `public/images/stock/smile-closeup.jpg` | **[GENERIC_STOCK]** | Unsplash | Gallery: panoramic X-ray review. |
| `public/images/stock/dental-chair.jpg` | **[GENERIC_STOCK]** | Unsplash | Gallery: clear aligner placement. |

The gallery text was changed to describe these as preview visuals, so the site does not claim they are the clinic's own photos. Replacing the logo and the two carried-over treatment photos with real FAIZA HAMDI photos is the main asset follow-up.

## Implementation notes

- Single content source: `public/data/content.json` (all copy, services, aesthetics, contacts, hours, FAQ).
- No admin panel (deferred to `/add-admin` per brief).
- Static site, no build step: deploy the `public/` folder to Cloudflare Pages.
- WhatsApp booking keeps working without a backend; no fake confirmation message.
- JSON-LD `Dentist` includes phone, email, Facebook and Instagram `sameAs` links.
