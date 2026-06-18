# The Main Room — Recon & Art Direction

BWYW pre-built sales site. City of Orange, NJ — Main St cluster sprint.
Single self-contained file: `builds/the-main-room/index.html` (no build step, opens in a browser as-is).

---

## Verified facts (only these were used in copy)

| Field | Value |
|---|---|
| Name | The Main Room |
| Category | Lounge / cocktail bar / night club |
| Address | 200 Main St, City of Orange, NJ 07050 |
| Phone | (973) 280-0890 → `tel:+19732800890` |
| Rating | 4.5 stars, 59 Google reviews |
| Standing | Highest-rated nightlife on the block |
| Hours | NOT publicly listed. Deliberately NOT invented. |

### Hours treatment (per brief)
Hours are not public, so the site never states fake exact times. Instead:
- Live status pill reads **"Call ahead for tonight"** (no fake open/closed clock).
- A recurring **"Call for tonight's hours and bookings."** line in the hero CTA area, the
  reservation section, the Visit panel, and the footer.
- The "Your Night" section describes the *rhythm* of a typical lounge evening
  (early evening → mid evening → late) using relative language only — no invented clock times.
  This satisfies "mention typical lounge evenings without stating fake exact times."
- Because there are no real hours to compute against, NO numeric open/closed pill was rendered
  (rendering one would require inventing hours). The "Call ahead" status is the honest substitute.

### Socials
None shown. No social handle could be verified as exactly this business, so all were omitted
(per the verified-socials rule).

---

## Art direction

**Mood:** moody upscale nightlife — intimate, after-dark, cocktails-and-music, reservation-worthy.

**Palette**
- Near-black base: `#070509` / `#0d0a11` / panels `#120c17`–`#170f1e`
- Neon accent: magenta `#e0379a` → violet `#b53cff` / `#8a3bd6` (gradient CTAs, spotlight, timeline dots)
- Champagne gold: `#e7c98c` / `#c9ab73` (eyebrows, the italic "Room", stat numbers, hairlines)
- Text `#efe9f2`, muted `#b3a8bf`

**Type** (Fontshare CDN, verified 200)
- Display: **Boska** (700) for the hero "The Main Room" — elegant high-contrast serif
- Serif: **Gambetta** (400/500/700) for section headings + the italic accent words ("Room",
  "after hours", "night lands here", "unfolds", "light", "night", "warmest door")
- Body: **Satoshi** (400/500/700) — clean, modern, high legibility
- No type pairing reused from sibling builds.

**Imagery** (Pexels direct source URLs, all verified 200, each used exactly once, all read "moody lounge")
| Slot | Pexels ID |
|---|---|
| Hero | 941861 (candlelit lounge dining, magenta glow) |
| Atmosphere | 2796105 (candlelit back-bar bottles, warm string lights) |
| Experience · cocktails | 616836 (gin cocktail, dark wood) |
| Experience · sound | 2741454 (intimate live singer, red lounge glow) |
| Experience · room | 1267257 (group toasting, dim social warmth) |
| Nights photo | 1763075 (red-lit late stage, hands up) |
| Gallery 1 | 1283219 (backlit bottle wall, jewel tones) |
| Gallery 2 | 1170599 (garnished cocktail close-up) |
| Gallery 3 | 1190298 (violet/magenta night-club crowd) |
| Gallery 4 | 1304473 (celebratory drinks at the bar) |
| Gallery 5 | 1304540 (bartender finishing a drink, low light) |

No image repeats on the page. Sibling lounge builds in this cluster
(the-lounge-orange, brandys-lounge-liquors) are Next.js app folders, not single-file HTML, and
reference none of these IDs, so there is no cross-site photo collision.

---

## Signature interaction (assigned: cursor-following spotlight glow)
A soft radial light tracks the pointer across the dark hero (`#spot`), eased with a
`requestAnimationFrame` lerp (0.12) so it glides rather than snaps. Champagne core →
magenta → violet falloff, `mix-blend-mode: screen` over the moody hero photo.
- **Touch / coarse-pointer devices degrade gracefully** to a slow ambient breathing glow
  (`.amb`, 7s ease) centered on the hero — no pointer dependency.
- `prefers-reduced-motion` disables the breathing animation and reveal transitions.
This is the only signature device; no horizontal-scroll section was used (per sprint anti-sameness).

---

## Required furniture (BUILD_RULES compliance)
- **Nav bar** — per-brand: circular "M" mark + "The Main Room / Orange · NJ" lockup, section
  links (The Room, Experience, Your Night, Gallery, Visit), persistent magenta→violet call pill.
  Scrolled state adds blur + champagne hairline. On ≤760px the section links hide and the call
  pill **collapses to a 46px icon** (number kept in `aria-label`); a 56px fixed call FAB appears.
- **Footer** — business name, real address (200 Main St, City of Orange, NJ 07050), real phone,
  the "Call ahead for tonight's hours" line, a "Reserve by phone" CTA, and a bespoke
  **"Built by bysemaj.com"** credit linking https://bysemaj.com (styled to this palette, not a
  pasted block).
- **No em dashes** anywhere in visible copy (verified). Attribution-style dashes: none used.
- **12-hour discipline** — no numeric times shown at all (hours not public), so no 24-hour risk.
- **Google Maps** — keyless Ramos pattern:
  `https://www.google.com/maps?q=200+Main+St,+City+of+Orange,+NJ+07050&z=16&output=embed`,
  lazy, with a flat low-opacity brand overlay (no CSS filter on the iframe). Taller portrait
  aspect on phones via `min-height`.
- Semantic landmarks (`header/main/section/footer/nav/figure`), real alt text on every content
  image (decorative hero/card backgrounds marked `aria-hidden`), visible focus ring (champagne),
  AA-contrast text on dark.

---

## Verification (headless Chrome via CDP, live server)
- **375px:** `scrollWidth === 375`, **zero** overflowing elements; nav links hidden; call pill
  collapsed to 46px; call FAB visible.
- **1280px:** zero overflow; hero `font-family` resolves to Boska; map src correct.
- **All 11 images** return `naturalWidth > 0` once scrolled into view (lazy-load confirmed
  working, not broken). Each Pexels URL independently verified HTTP 200 image/jpeg.
- **Map iframe** present with the exact Ramos `output=embed` src (renders in real browsers per the
  documented standard; preview-sandbox screenshots may show it blank).
- Hero spotlight tracks pointer; ambient fallback on touch; reduced-motion respected.

## Notes for LIVE (Phase 2)
- Swap stock Pexels imagery for the venue's real interior/cocktail/event photos before launch.
- Confirm real operating hours with the owner and, if provided, replace the "Call ahead" status
  with a computed 12-hour open/closed pill (America/New_York).
- Add verified social handles only if confirmed to be this exact business.
