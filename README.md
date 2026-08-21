# Giga Glam Studios — demo site

Wilson Innovations demo build. **Wave 66**, built **2026-08-21**.
Live at https://wilsoninnovations.net/giga-glam-studios/

## Business

- **Name:** Giga Glam Studios
- **Category:** lash & skincare studio.
  The lead CSV labeled this a tattoo shop — that is **wrong**. Every Google review describes lash
  sets, lash aftercare, facials and skincare. The category was corrected in the wave-66 manifest
  and **zero tattoo content** appears on this site.
- **Phone:** (813) 515-3355 — GBP-verified via the wave-66 manifest, matched. The only number
  anywhere on the page (`tel:+18135153355` / `sms:+18135153355`).
- **Location:** Plant City, Florida (Hillsborough County). **No street address is published** —
  see "Address privacy" below.
- **Rating:** 5.0 from 25 Google reviews. All five sampled reviews verified 5-star, zero sub-5,
  so the rating is used freely including the hero chip.
- **Owner:** Soraisha — explicitly evidenced by a review ("The owner Soraisha is a pleasure to
  work with"). One review spells it "Soriasha" and a client nickname "Sodi" appears; both are
  left verbatim inside that quote, and the site's own copy uses **Soraisha**. Spelling to be
  confirmed on the call.
- **Prior website:** none.

## Provenance

All business data (name, phone, hours, rating, review count, review text, owner name, category
correction, address-privacy call) comes from the **Google Business Profile record captured in
`wave66_manifest.json`, entry index 4**. Nothing on the page originates anywhere else.

## Build

- **Tier:** 2 — showpiece, dark glow lane.
- **Palette:** velvet-black canvas (`#0A070D` / `#100B15`) + **bronze glow** (`#BE7F3E`,
  light `#E8C08A`) + **orchid** accent (`#C77BD8`, light `#E7B7F0`).
  Deliberately distinct from the beauty siblings: dees-spa is warm brown-black with bronze only
  (no orchid, no violet canvas); brows-spa-nail-beauty is plum-black with peach rose-gold;
  bloomy is rosewood; lei is black/venetian-red/champagne-gold (no red or champagne here).
- **Fonts:** Forum (display) + Jost (body) — pre-assigned in the manifest; the pair is unused
  across every other site and template.
- **Design system:** Aesthetic Glow — aurora blob backdrop, film grain, glass cards, gradient
  text fills, glow CTAs. All motion is transform/opacity and gated behind
  `prefers-reduced-motion`.
- **Sections:** hero · marquee · seven-year pull quote · services · your first set · stat band ·
  the room · reviews · visit & hours · final CTA · footer.
- Single self-contained `index.html`, inline CSS/JS, works from `file://`.
- **No contact form. No fixed bottom mobile call bar** (the only two `position:fixed` rules are
  the aurora and grain backdrops, both `pointer-events:none`). Sticky header carries the call CTA.
- `noindex` meta + `<!-- DEMO: remove noindex when site goes live -->` comment in place.
- Exactly one footer credit: "Website by Wilson Innovations" → https://wilsoninnovations.net.

## Address privacy (mandate)

The GBP address is a **residential street in Plant City** — almost certainly a home studio. The
site therefore publishes:

- **No street address** anywhere in the copy, footer, metadata or structured data.
- **Locality-only JSON-LD**: `addressLocality: "Plant City"`, `addressRegion: "FL"`,
  `addressCountry: "US"` — **no `streetAddress`, no `postalCode`**.
- **No map embed and no maps link.**
- Framing throughout: "private studio", "address shared when you book", "the studio address goes
  out with your confirmation".

Confirm this framing with Soraisha before go-live.

## Hours — presented honestly, not padded

The studio is genuinely part-time. The page lists all seven days exactly as GBP publishes them:

| Day | Hours |
|---|---|
| Thursday | 10:00 AM – 7:00 PM |
| Friday | 10:00 AM – 5:00 PM |
| Saturday | 11:00 AM – 5:00 PM |
| Sunday–Wednesday | Closed |

Framed as "appointment only, Thu–Sat studio days" with an explicit "call or text to confirm the
current schedule, since studio days can shift". No weekday availability was invented.
**Verify the real schedule on the call** — part-time posted hours often lag reality.

## Content sourcing — no invented facts

- **Reviews:** 5 real Google reviews, reproduced **verbatim** (including the reviewers' own
  typos, spellings and punctuation), attributed **first name + last initial**, **no dates**.
  The seven-year Tampa-commuter review (Leonaidies L.) is the page's trust centerpiece; the
  other four fill the reviews grid. Each review appears exactly once.
- **Aggregates** (5.0 · 25 reviews · 7 yrs · Thu–Sat) sit in a plain stat band and are **not**
  styled as quotes.
- **Services** are only what reviews evidence: lash sets, lash care/aftercare after installation,
  facials and skincare. No lash styles (classic/volume/hybrid), no med-spa services, no
  certifications, no licenses, no pricing, no founding year, no email.
- **The "array of spa services"** line is attributed to reviewers and points the reader to call
  and ask what is currently on the menu — rather than listing services that were never evidenced.
- **Eye-shape mapping**, **step-by-step first-timer explanation**, **aftercare education**,
  **cleanliness** and **laid-back environment** all trace to specific review sentences.
- **No owner-personality section.** Soraisha is named in body copy where reviews establish her,
  never as a shrine.
- Reviews mention a nickname and an alternate spelling; these stay inside the verbatim quote only.

## Photos

Stock photography (Unsplash, hotlinked, HTTP 200 verified, each one visually inspected against
its alt text). The business has **no own photos** matched by name in the GBP set, so this is a
stock-led build — **ask Soraisha for real lash and studio photos on the call and swap them in.**
Alt text describes each image plainly and never implies the person shown is a Giga Glam client.

| Image ID | Placement | Subject |
|---|---|---|
| `photo-1639629509821-c54cdd984227` | hero background + og:image | warm golden-lit close-up of an eye with long lashes |
| `photo-1683719312734-e31de63957ab` | service card — Lash sets | macro of lash extensions along a closed eye |
| `photo-1548902378-2ec44c906391` | service card — Lash care after | warm close-up of an eye with a full, even lash line |
| `photo-1570172619644-dfd03ed5d881` | service card — Facials & skincare | treatment mask applied with a brush in a dim room |
| `photo-1589710751893-f9a6770ad71b` | your first set | lash tech applying extensions with tweezers |
| `photo-1707355274813-633939fbc8e0` | the room | a hand lighting a candle in a darkened room |

**Dedup:** the global grep `(premium_)?photo-[0-9]+-[0-9a-zA-Z_-]{8,}` was run across
`websites/*/index.html`, `websites/*/README.md` and `templates/*/index.html` both before download
and again immediately before committing — **0 collisions** for all six IDs. No `premium_photo-`
assets. The known repeat-collision landmine ID is not used. Perceptual (average-hash) comparison
against the 35 self-hosted images in `woods-fencing`, `da-costa-construction`,
`coastal-irrigation`, `out-fox-welding` and `marquez-pavers` returned a minimum Hamming distance
of **79/256** — no near-duplicates.

**Painted-phone check:** no lettered signage, storefront or phone number appears in any image.
The only lettering anywhere is a blurred manufacturer engraving on a lash tweezer.

## Verification

Rendered with puppeteer-core + Edge at true **390 px** and **1440 px** viewports:

- `scrollWidth === clientWidth` at both widths — zero horizontal overflow.
- H1 renders in exactly **2 lines** at 390 px.
- Every link and button measures **≥ 44 px** tall at both widths.
- All six images load (`naturalWidth > 0`).
- **JS disabled:** all 20 `.reveal` elements render fully opaque, no overflow — reveals are gated
  behind a `.js` class added at runtime, so the page is complete without JavaScript.
- Reveal animations respect `prefers-reduced-motion`; the aurora and marquee stop under it too.

## On sale

Register a domain, remove `noindex`, swap in Soraisha's real lash and studio photos, confirm the
studio schedule and the address-privacy framing, point the domain, send the Stripe link.
