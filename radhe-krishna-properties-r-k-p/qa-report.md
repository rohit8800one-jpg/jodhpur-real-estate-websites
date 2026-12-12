# QA report — Radhe Krishna Properties (R K P) · S06 The NRI Returns (Phase 3, worker B15)

Client: Radhe Krishna Properties (R K P), Jodhpur,  · phone +91 93528 51266 ·
story S06, cast west, style documentary_natural, headline H2, accent #7E8C6F.
Built 2026-12-10. No push (coordinator pushes). Shared group S06-west-documentary_natural-g2 (s3–s6 reused); s1–s2 unique to this client.

## QA gate (playbook §10) — honest verdicts

- [x] **PASS — Client name exact in headline, loader, and on the nameboard.** Headline
  "Your Story Begins / with Radhe Krishna Properties (R K P)", loader-name wordmark unchanged, loader-sub
  "THE NRI RETURNS". Nameboard: BLANK (wordmark-only) — nameboard.py refused rect 140,244,132,92 for 'Radhe Krishna Properties (R K P)'.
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
  SITE_CONFIG (wa/tel 919352851266, displayPhone +91 93528 51266).
- [x] **PASS — Hero weight within target.** 556 KB total
  (s1–s6 all ≤150 KB); 6 × 1024×1024 webp; `node --check story-ring.js` OK. All 5 PIL
  composites pixel-diff 0 in the inner paste region.
- [~] **PARTIAL — Reduced-motion / no-WebGL fallbacks present in code, not
  live-tested.** Shared story-engine.js / story-style.css untouched (md5 matches
  the samples' copies); engine keeps the no-WebGL fallback (scene 1 still) and
  reduced-motion handling from the base build.

## Seam verdict (honest) — still-image review only, no live render

Still-image review only (no live render in this subagent): comp1 paste region is the client's s2 composite inside s1's portal; s1 portal was verified centred at generation. Shared-group comps 3-6 were QA'd by the triples worker (see group.json defects, inherited above). Live desktop + mobile scroll probe still required by the coordinator.

## Defects / notes

- comp4: minor inherited edge slices inside nested office scene (representative left edge, grandmother right edge half-visible)
- s3 v1: daughter face straddled paste boundary — wasted; retry with WIDE SHOT + small figures fixed it
- s5: son's cheek grazes x=768 boundary by a sliver (comp5 shows him intact)
- s2: grandmother's nose grazes paste left edge ~1%, daughter's face grazes paste right edge ~1% (minor); rounded window, paste square covers centre
- s1: grandmother's face grazes paste left edge ~2% (minor); children at far bottom corners, faces clear
- character sheet is a 3-panel triptych (grandparents/parents/children); full triptych used as s1/s2 reference
- nameboard blank (wordmark-only): rect 140,244,132,92 refused for this name

## Images

Generated 3 total, used 3. Wasted 0:
- None.

## Site edits (vs backup `index-backup.html` in the work dir)

- CSS `../new-style.css` → `../story-style.css`; scripts `../dive-ring.js` +
  `../dive-engine.js` → `./story-ring.js` + `../story-engine.js`
  (`../site.js`, `../effects-newstyle.js` kept). All five references resolve.
- SITE_CONFIG: name/wa/tel/displayPhone/areas/photos/listings byte-identical to
  the backup; chapters replaced with the 3 story chapters; brand
  (#101A35 / #7E8C6F), story (S06 / west / documentary_natural) and 6
  scenes added. Parses cleanly.
- Hero initial text = chapter 1 (Your Story Begins / with Radhe Krishna Properties (R K P) / Scroll to begin your story.);
  Next card = scene 2 (Descending Home / Sunrise over the city); loader-sub = THE NRI RETURNS.
- Section order now listings → insights → contact → about (verified by id
  order). The #about block moved byte-identical, including its
  comment; section numbers in comments were not renumbered (cosmetic only).
- No "Demo Homes" text anywhere; no RERA; no prices. Demo-listings
  wording kept as-is per the standing listings rule.
- Shared files untouched: story-engine.js / story-style.css md5-identical to the
  dive-story-samples copies.
