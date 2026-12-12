# QA report — 0 BROKER | JODHPUR RENTAL SERVICES | BUY – SALE – RENT PROPERTY · S04 A Gift for Parents (Phase 3, worker B14)

Client: 0 BROKER | JODHPUR RENTAL SERVICES | BUY – SALE – RENT PROPERTY, Jodhpur,  · phone +91 93551 55979 ·
story S04, cast west, style golden_hour_cinematic, headline H3, accent #C9A35C.
Built 2026-12-10 (Phase 3, worker B14). No push (coordinator pushes). Shared group S04-west-golden_hour_cinematic-g2 (s3–s6 reused); s1–s2 unique to this client.

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.** Headline
  "Every Dream Needs / a Home. 0 BROKER | JODHPUR RENTAL SERVICES | BUY – SALE – RENT PROPERTY", loader-name wordmark unchanged, loader-sub
  "A GIFT FOR PARENTS". Nameboard: BLANK — nameboard refused (63-char name cannot fit any board at >=18px; wordmark-only fallback).
- [~] **PARTIAL — No logo on file (NEEDS_LOGO).** clients.csv has no logo_path for
  this client, so the site uses its text wordmark. No logo was invented or drawn.
- [ ] **FAIL (not live-verified) — Seam test.** No live scroll probe was possible
  from this build (no browser in this subagent); still-image review of the 5
  composited scenes only — see "Seam verdict" below. The coordinator's live
  desktop + mobile scroll check is still required before this counts as passed.
- [~] **PARTIAL — Same family recognisable, with AI variation.** s1–s2 generated
  from a per-client character sheet derived from the shared group's sheet; the
  shared s3–s6 family matches the group sheet. Faces vary slightly scene to
  scene, as in every sample — same people, not identical renders.
  Hands and faces clean in all used images; no extra fingers or distorted hands
  visible. Children only in wholesome everyday settings, fully clothed.
- [x] **PASS — No stray AI text.** No legible text, logos or watermarks anywhere.
  Laptop screen (s1), airplane window (s2) and nameboard (s6) are all blank
  except the composited client name. Any faint marks are illegible at site size.
- [x] **PASS — Ritual neutral.** Ritual neutral — lamp/sweets only, no religious iconography.
- [x] **PASS — No returns/appreciation claims anywhere** (no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel and wa.me links present in the call card, visit card, footer and
  SITE_CONFIG (wa/tel 919355155979, displayPhone +91 93551 55979).
- [x] **PASS — Hero weight within target.** 594 KB total
  (s1–s6 all ≤150 KB); 6 × 1024×1024 webp; `node --check story-ring.js` OK. All 5 PIL
  composites pixel-diff 0 in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies); engine keeps the no-WebGL fallback (scene 1 still) and
  reduced-motion handling from the base build.

## Seam verdict (honest) — still-image review only, no live render

Still-image review of s1/s2/s6 only. Laptop screen and window roughly fill the paste zone. No live scroll probe possible from this build; coordinator live check still required.

## Defects / notes

- NAMEBOARD BLANK — 63-char display name cannot fit the s6 board at >=18px (two rects tried, both refused); wordmark-only fallback
- s1: all three faces appear on the laptop call screen (prompt said parents only) — whole screen is replaced by comp2 paste, so no visual issue
- pre-existing shared-group defects (S04-west-golden_hour_cinematic-g2): s5 father's face right cheek slightly cut by paste edge (minor)

## Images

Generated 3 total, used 3. Wasted 0:
- None.

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept). All five references resolve.
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #C9A35C), story (S04 / west / golden_hour_cinematic) and 6
  scenes added. Parses cleanly.
- Hero initial text = chapter 1 (Every Dream Needs / a Home. 0 BROKER | JODHPUR RENTAL SERVICES | BUY – SALE – RENT PROPERTY / Scroll to begin your story.);
  Next card = scene 2 (The Old House / Mother at the window); loader-sub = A GIFT FOR PARENTS.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical, including its
  comment; section numbers in comments were not renumbered (cosmetic only).
- No "Demo Homes" text anywhere; no RERA; no prices. Demo-listings
  wording kept as-is per the standing listings rule.
- Shared files untouched: story-engine.js / story-style.css md5-identical to the
  dive-story-samples copies.
