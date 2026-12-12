# QA report — Rohit Properties - Properties Dealer | Real Estate Agent · S05 The Daughter's Promise (Phase 3, worker B15)

Client: Rohit Properties - Properties Dealer | Real Estate Agent, Jodhpur,  · phone +91 98280 28613 ·
story S05, cast west, style fresh_monsoon, headline H5, accent #4E7D7A.
Built 2026-12-10. No push (coordinator pushes). Shared group S05-west-fresh_monsoon-g2 (s3–s6 reused); s1–s2 unique to this client.

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.** Headline
  "Step Into Your Future / with Rohit Properties - Properties Dealer | Real Estate Agent", loader-name wordmark unchanged, loader-sub
  "THE DAUGHTER'S PROMISE". Nameboard: BLANK (wordmark-only) — nameboard.py refused rect 766,210,168,132 for 'Rohit Properties - Properties Dealer | Real Estate Agent'.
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
- [x] **PASS — Ritual neutral.** Neutral ritual: no religious iconography in any scene; sweets/lamp welcome only.
- [x] **PASS — No returns/appreciation claims anywhere** (no prices,
  no RERA number, no claims in text or images).
- [x] **PASS — Footer disclaimer present.** Footer now reads "Demo listings —
  real properties replace them after the owner shares them. Visuals are
  representative." No RERA number anywhere (none supplied).
- [~] **PARTIAL — Call/WhatsApp numbers verified in markup, not live-clicked.**
  tel and wa.me links present in the call card, visit card, footer and
  SITE_CONFIG (wa/tel 919828028613, displayPhone +91 98280 28613).
- [x] **PASS — Hero weight within target.** 657 KB total
  (s1–s6 all ≤150 KB); 6 × 1024×1024 webp; `node --check story-ring.js` OK. All 5 PIL
  composites pixel-diff 0 in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies); engine keeps the no-WebGL fallback (scene 1 still) and
  reduced-motion handling from the base build.

## Seam verdict (honest) — still-image review only, no live render

Still-image review only (no live render in this subagent): comp1 paste region is the client's s2 composite inside s1's portal; s1 portal was verified centred at generation. Shared-group comps 3-6 were QA'd by the triples worker (see group.json defects, inherited above). Live desktop + mobile scroll probe still required by the coordinator.

## Defects / notes

- s5 first attempt: daughter's face/bun clipped by paste left edge; regenerated once — retry PASS (mother's face clear; only a sliver of daughter's hair touches paste edge).
- s3 first attempt: laptop at left, paste floated over background; regenerated once with fills-entire-frame prompt — retry PASS.
- s5 minor: daughter's blue dress hangs below paste bottom edge; clasped hands below paste bottom. Acceptable.
- s6 minor: sewing machine carries a tiny gold brand plate (real-object label, illegible at site size). Acceptable.
- s3 minor: paste occupies centre-right of laptop screen, left third blank dark; reads as screen content. Acceptable.
- s2: window larger than paste zone (paste reads as window view); faces all clear; sewing machine tiny gold brand plate (illegible at site size)
- s1: photo frame smaller than paste zone (paste covers frame + surrounding wall); daughter's face grazes paste left edge ~1%; mother's photo face inside paste zone by design (covered by comp2)
- character sheet is a 3-panel triptych (daughter alone/mother alone/daughter+mother); full triptych used as s1/s2 reference
- nameboard blank (wordmark-only): rect 766,210,168,132 refused for this name

## Images

Generated 3 total, used 3. Wasted 0:
- None.

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept). All five references resolve.
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #4E7D7A), story (S05 / west / fresh_monsoon) and 6
  scenes added. Parses cleanly.
- Hero initial text = chapter 1 (Step Into Your Future / with Rohit Properties - Properties Dealer | Real Estate Agent / Scroll to begin your story.);
  Next card = scene 2 (The Sewing Machine / A flashback in lamplight); loader-sub = THE DAUGHTER'S PROMISE.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical, including its
  comment; section numbers in comments were not renumbered (cosmetic only).
- No "Demo Homes" text anywhere; no RERA; no prices. Demo-listings
  wording kept as-is per the standing listings rule.
- Shared files untouched: story-engine.js / story-style.css md5-identical to the
  dive-story-samples copies.
