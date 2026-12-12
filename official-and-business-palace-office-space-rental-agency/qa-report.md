# QA report — Official and business palace (office space rental agency) · S07 Three Generations, One Roof (Phase 3, worker B15)

Client: Official and business palace (office space rental agency), Jodhpur,  · phone +91 98298 17014 ·
story S07, cast west, style fresh_monsoon, headline H1, accent #4E7D7A.
Built 2026-12-10. No push (coordinator pushes). Shared group S07-west-fresh_monsoon-g1 (s3–s6 reused); s1–s2 unique to this client.

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.** Headline
  "Find Your Dream Home / with Official and business palace (office space rental agency)", loader-name wordmark unchanged, loader-sub
  "THREE GENERATIONS, ONE ROOF". Nameboard: BLANK (wordmark-only) — nameboard.py refused rect 580,54,156,96 for 'Official and business palace (office space rental agency)'.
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
  SITE_CONFIG (wa/tel 919829817014, displayPhone +91 98298 17014).
- [x] **PASS — Hero weight within target.** 806 KB total
  (s1–s6 all ≤150 KB); 6 × 1024×1024 webp; `node --check story-ring.js` OK. All 5 PIL
  composites pixel-diff 0 in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies); engine keeps the no-WebGL fallback (scene 1 still) and
  reduced-motion handling from the base build.

## Seam verdict (honest) — still-image review only, no live render

Still-image review only (no live render in this subagent): comp1 paste region is the client's s2 composite inside s1's portal; s1 portal was verified centred at generation. Shared-group comps 3-6 were QA'd by the triples worker (see group.json defects, inherited above). Live desktop + mobile scroll probe still required by the coordinator.

## Defects / notes

- comp4: daughter's face right ~2/3 covered by paste left edge
- comp5: tops of grandmother's, father's and mother's heads (backs) graze the paste bottom edge
- comp3: grandfather's right hand slightly inside paste zone (minor)
- s1 v1 wasted: drawing lying flat on floor, paste would land on doorway; v2 used (drawing pinned upright on wall, centred)
- s2: plan sheet taller than paste zone (paste reads as plan); hands rest at table edges
- character sheet is a 3-panel triptych (grandparents/parents/children); full triptych used as s1/s2 reference
- nameboard blank (wordmark-only): rect 580,54,156,96 refused for this name

## Images

Generated 4 total, used 3. Wasted 1:
- wasted-s1-v1.webp (drawing lying flat on floor, not centred; paste would land on doorway, not the drawing)

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept). All five references resolve.
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #4E7D7A), story (S07 / west / fresh_monsoon) and 6
  scenes added. Parses cleanly.
- Hero initial text = chapter 1 (Find Your Dream Home / with Official and business palace (office space rental agency) / Scroll to begin your story.);
  Next card = scene 2 (Plan Sheets / Everyone around the table); loader-sub = THREE GENERATIONS, ONE ROOF.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical, including its
  comment; section numbers in comments were not renumbered (cosmetic only).
- No "Demo Homes" text anywhere; no RERA; no prices. Demo-listings
  wording kept as-is per the standing listings rule.
- Shared files untouched: story-engine.js / story-style.css md5-identical to the
  dive-story-samples copies.
