# Photographs — provenance and rules

Every photograph is a **licensed Pexels photo**: five chosen for the "Mirror"
design on 2026-11-06; the studio and shopfront photos and the four Live Demo
service photos chosen on 2026-11-26 to replace AI-generated images whose
redistribution rights could not be confirmed ("Replaced AI images" below).
Every file is a processed crop (AVIF + WebP at three widths; the demo's service
photos JPEG at 922×1152). Nothing is hot-linked, and no unaltered original ships
in this starter.

## Pexels photos (Pexels License)

[Pexels License](https://www.pexels.com/license/): free to use and modify,
attribution not required (credited here anyway); unaltered copies may not be
sold or redistributed as stock. Each source page was checked when its photo was
chosen — 2026-11-06, or 2026-11-26 for the replacements (License: Free). Downloaded from images.pexels.com at 2400 px wide; the working
copies stay outside this repository.

| Served as (`public/photos/…`) | Where | Source page | Photographer | Edits |
|---|---|---|---|---|
| `hero-curls-{480,720,960}` (4:5) | Hero mirror (`hero.photo`) | https://www.pexels.com/photo/woman-s-hairstyle-3065208/ | Engin Akyurt | Cropped from the top so a blurred person at the mirror behind the client is out of frame |
| `salon-arch-{400,640,864}` (3:4) | The studio, arched detail (`studio.detailPhoto`) | https://www.pexels.com/photo/empty-armchairs-in-the-room-7823407/ | Marina Chocobar | Cropped to 3:4 |
| `sample-color-{400,640,922}` (4:5) | Sample stylist card 1 | https://www.pexels.com/photo/woman-getting-her-hair-color-3993323/ | cottonbro studio | Tight crop on the hair and the gloved hand: the client's profile is out of frame |
| `sample-precision-{400,640,922}` (4:5) | Sample stylist card 2 | https://www.pexels.com/photo/a-person-holding-scissors-and-green-comb-7253877/ | cottonbro studio | Cropped to 4:5, hands only |
| `sample-curls-{400,640,922}` (4:5) | Sample stylist card 3 | https://www.pexels.com/photo/anonymous-woman-drying-hair-of-unrecognizable-black-man-7389084/ | John Diez | Cropped from the top: the client's face (lower edge) is out of frame |
| `studio-wide-{640,1080,1600}` (3:2) | The studio's wide pane (`studio.photo`) | https://www.pexels.com/photo/brown-leather-barbers-chairs-in-a-barber-shop-13138476/ | Marvin Sacdalan | Cropped to 3:2 on the first chairs and the mirrors (2026-11-26). No people. Retouched: every product label on the shelves and by the basins, and the clock maker's name, is blurred, so no brand name or trade dress is legible |
| `storefront-{640,1080,1600}` (3:2) | Visit pane (`visit.photo`) | https://www.pexels.com/photo/photo-of-store-front-3988037/ | Viktor Mogilat | Cropped to the deep-red shopfront (2026-11-26): the neighbouring door's house number and the next shop's window lettering are out of frame. Retouched: the house-number plaque on the door frame is painted over with the frame's own red. A real shopfront in Amsterdam, photographed from the street, with no name or number left in the image |

The three sample-card photos show stylists and clients at work in other
salons. No face is visible, the cards are tagged "Sample photo", and the
section says "Sample profiles".

### Terms and limits

Read on [pexels.com/license](https://www.pexels.com/license/) on 2026-11-26 (each
source page above shows License "Free"): free to use and modify, attribution not
required, explicitly including "a template you sell" (the licence page's own
example of an allowed use, read on 2026-11-26). Not allowed: identifiable
people in a bad light or an offensive way; selling unaltered copies (posters,
prints, products); implying endorsement by the people or brands in the imagery;
redistributing on other stock photo or wallpaper platforms; using a photo in a
trade mark, design mark, trade name, business name or service mark.

How this starter stays within them: people appear only as hands, hair or from
behind, never identifiable; the stylist-card photos are labelled "Sample photo",
so no one is presented as staff; no brand is legible (the product labels in the
studio photo are blurred); only processed crops ship. The shopfront is a
real building in another city: a site built from this starter shows it as a
default until the owner uploads a photo of their own door — which every owner
should do (dashboard → Website), together with their own room photos.

### Stock photography policy and LIC-2 (owner decision, 2026-11-26)

Profit Studio uses legitimate free stock photography — Pexels and Unsplash Free (the
Unsplash License, never Unsplash+) — inside complete, functional website designs. This
starter is a working website template with integrated photos, not a stock collection,
a wallpaper set or a sale of individual images.

- **Confirmed restrictions** (Pexels License and Terms of Service §5, read
  2026-11-26), all respected here: no identifiable person in a bad light (only hands,
  hair and backs); no implied endorsement by people or brands (no legible brand — the
  studio photo's labels are blurred); no use in a trade mark or business name; no
  redistribution on stock-photo or wallpaper platforms; no sale of unaltered copies.
- **Interpretation question, recorded — not a confirmed violation (LIC-2):** the
  Terms prohibit distributing content "on a Standalone basis", count cropping and
  resizing as Standalone, and name no grant for people who download a template. Here
  the photos are integrated parts of a complete website design, documented file by
  file. Should Pexels object to a specific use, the smallest correction is to replace
  that file in the starter (the frame keeps its size; owners upload their own anyway).
- **Third-party rights:** the shopfront is a real building photographed from the
  street (no name or number in the image); every owner is asked to replace it with
  their own door. The photographs' licence is Pexels', not the starter's MIT code
  licence.

## Replaced AI images (2026-11-26)

Until 2026-11-26 the studio and shopfront panes and the four Live Demo service
photos were AI-generated (ElevenLabs image tools, model ByteDance Seedream 5 Pro,
2026-11-01/02). Neither condition for redistributing them in a free public
template could be confirmed — that the ElevenLabs account was on a paid plan
then, and that ByteDance's terms for Seedream output allow it — so they were
replaced (production-readiness finding LIC-1). No AI-generated image ships in
this starter.

## Your own photos

To use your own photos, add variants in the same sizes under `public/photos/`
(and `src/content/photos.json`), or upload them in the dashboard → Website.

Photographic direction for replacements: soft, warm light; hair, hands at work
and the room; never a face presented as staff. The design frames photos in
arches and rounded panes on porcelain and blush.

Rules this site follows:

- **No invented staff.** The stylist cards show hands and work, never a face;
  each photo is tagged “Sample photo” and the section says “Sample profiles”
  until the owner enters their real team in the dashboard (Website →
  Stylists), where they upload real portraits. A stylist without a portrait
  shows their initials, not someone else's photo.
- Every photo is a **default**: the owner replaces it in the dashboard. Each
  frame has a fixed shape and crops with `object-fit: cover`, so a replacement
  never breaks the layout.
- **Captions are the photos' descriptions** (the alt text the owner edits with
  the photo): a replaced photo never keeps a wrong caption.
- Delivery: AVIF + WebP at three widths with `src/content/photos.json`; the
  hero loads eagerly with high priority (and is preloaded in `index.html`),
  everything else lazily; every image has `width`/`height` (no layout shift).

## Sample service photos (seed data, not site assets)

Four sample **service photos**: licensed Pexels photos chosen on 2026-11-26
(same terms and limits as above), cropped to 4:5 at 922×1152 (JPEG). They live in `sample-data/service-photos/` (with `manifest.json`:
service name, file, description) and are **not** part of the built site: the
preview/setup uploads them to Supabase Storage (`services/` folder) the way the
owner would and attaches each to its service. The owner replaces or removes
them in the dashboard (Services); a service without a photo is the normal case.

| File (`sample-data/service-photos/…`) | Attached to | Source page | Photographer | Edits |
|---|---|---|---|---|
| `cut-and-style.jpg` | Cut & Style | https://www.pexels.com/photo/a-person-cutting-hair-8467965/ | Nataliya Vaitkevich | 4:5 crop from the top: hands and scissors only |
| `blow-dry-and-style.jpg` | Blow-Dry & Style | https://www.pexels.com/photo/woman-in-black-and-gold-round-watch-3993467/ | cottonbro studio | 4:5 crop on the round brush and the dryer; no face |
| `balayage.jpg` | Balayage | https://www.pexels.com/photo/back-view-of-woman-with-brown-hair-13543276/ | Mathilde Langevin | 4:5 crop on the hair, seen from behind: the shoulders and clothing are out of frame |
| `deep-conditioning.jpg` | Deep Conditioning Treatment | https://www.pexels.com/photo/woman-applying-hair-conditioner-from-red-bottle-28994650/ | Beyzanur K | 4:5 crop from the landscape original; seen from behind; no label on the bottle |

All four: no faces — hands at work or hair seen from behind, warm hair tones
on quiet backgrounds — the same direction as the photos above. Their
descriptions (in the manifest) become each photo's `alt`; on the page the
plates are captioned with the service's name, duration and price.
