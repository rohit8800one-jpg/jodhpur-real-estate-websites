# QA report — S.G. RENTAL SOLUTIONS · S05 The Daughter's Promise (pilot)

Client: S.G. RENTAL SOLUTIONS, Jodhpur, Rajasthan · phone +91 94133 29429 ·
story S05, cast west, style festive_lights (accent #D98E32), headline H1.
Method: v2 mechanical backwards rebuild (as in the S05 sample) — PIL paste,
pixel-diff 0 in the inner paste region for all 5 composites.
Hero weight: 659 KB total (s1 121 KB, s2 138 KB, s3 103 KB, s4 90 KB,
s5 109 KB, s6 98 KB — all 1024×1024 webp, all ≤150 KB).
Images: generated 8, used 6, wasted 2 (s4 first attempt — key box too small,
~25% of frame; s1 first attempt — photo frame too small, ~36% wide, and the
mother appeared in person instead of the daughter working alone; both
regenerated once, regens used).

## Playbook §10 gate (honest)

- [x] Client name spelled exactly as `S.G. RENTAL SOLUTIONS` in headline
  ("Find Your Dream Home / with S.G. RENTAL SOLUTIONS"), loader name, page
  title, wordmark, footer and SITE_CONFIG. PARTIAL: the s6 nameplate is BLANK
  (no name composited on it — no logo/name compositing step was in scope for
  this task; images were generated text-free by design).
- [ ] Real logo composited on the nameboard — NOT DONE. The s6 nameplate is
  blank; the site uses its text wordmark in the topbar (a `logo.webp` exists
  in the site folder but the topbar does not use it — pre-existing site
  design, untouched). Needs a decision: composite logo/name onto the s6
  nameplate with a script (playbook §6) or accept the text wordmark.
- [~] Seam test — PASS on stills with caveats, live scroll test NOT done by
  this agent (no browser in this subagent; coordinator's render check is the
  final proof). Mechanical guarantee holds: PIL paste is exactly the central
  50% square, pixel-diff 0, same as the S05 sample whose live probe passed.
  In static stills: 1→2 reads clean (frame borders the nested window scene);
  4→5 reads clean (doorway inside the key-box lid); 2→3, 3→4 clean. Faintest
  paste edge visible in the s5 still where the paste's right edge meets the
  grey door panel — the engine's feather + crossfade is designed to hide this
  during the dive, as in the S05 sample.
- [x] Same person recognisable across scenes — mother (grey hair in a bun,
  saree) and daughter (long black hair) read as the same two people in
  s2–s6; daughter wears the teal kurta in s3–s6. NOTE: in the s1 regen the
  daughter wears a dark navy patterned kurta, not the teal one — same face,
  different outfit. Hands and faces clean in all 6; no distorted hands or
  extra fingers observed.
- [x] No stray AI text anywhere in the images. NOTE: the sewing machines in
  s2 and s6 carry a tiny illegible gold emblem (same accepted deviation as
  the S05 v2 sample). Laptop screen (s3), key box (s4) and nameplate (s6)
  are blank.
- [x] Ritual neutral — fairy lights and marigolds only, no religious
  iconography.
- [x] No returns/appreciation claims anywhere (not applicable to S05; none
  present in text or images).
- [x] Footer disclaimer present — footer now reads "Visuals are
  representative. Demo listings — real properties replace them after the
  owner shares them." No RERA number anywhere (none was provided).
- [~] Call and WhatsApp buttons use the right number — verified in markup:
  `919413329429` appears 12× (tel: / wa.me links), display `+91 94133 29429`
  7×, SITE_CONFIG wa/tel match. Live click test NOT done (no browser here).
- [x] Hero asset weight within target — 659 KB total ≤ 1.2 MB; every scene
  ≤150 KB; `node --check story-ring.js` passes.
- [~] Reduced-motion and no-WebGL fallbacks work — inherited unchanged from
  the shared `story-engine.js` / `story-style.css` (md5-verified untouched);
  not live-tested by this agent.

## Images

- s1 "Late Nights" — regen used. Daughter alone at her laptop, large empty
  wooden photo frame (marigolds + fairy lights) filling the central ~50%.
- s2 "The Sewing Machine" — mother at the sewing machine at night, young
  daughter doing homework; window portal, dark panes, ~51% wide.
- s3 "Signing Alone" — daughter signing papers, blank laptop screen portal.
  Deviation (accepted, same as S05 v2): the mother looks over her shoulder
  although the brief says "signing by herself".
- s4 "The Key Box" — regen used. Large open key box, lid interior plain and
  empty, women at the edges. Deviation (same as S05 v2): the box is open but
  empty — no key visible inside.
- s5 "Mother Walks In" — front door portal, plain empty interior, mother and
  daughter holding hands either side.
- s6 "Her Mother's Kitchen" — mother at her sewing corner by the window,
  daughter hugging her, blank nameplate on the wall. Anchor scene, kept
  as generated.

## Notes for the coordinator

- Pre-existing content, NOT added by this task: the Insights news item
  "Jodhpur property prices, December 2026: median asking rate ₹1,272 per
  sq ft" (a Google News RSS headline already in the original index.html),
  the blog blurb "the right price", and the listing panel "Price on
  request". No price or RERA number was added by this build.
- Section order is now listings → insights → contact → about (about block
  moved byte-identical; verified by diff against the backup). Section
  comments renumbered 2/3/4/5 to match.
- No "Demo Homes" text, no demo ribbon anywhere. Shared files untouched:
  `story-engine.js` b0537fc84c30688b7e7bd6686c0207d5,
  `story-style.css` 730b6ff4e86f4f51ba7d83b4813c6cf6 (md5 before and after).
- Backup of the original index.html:
  `~/workspace/dive-story-rollout/pilot/s-g-rental-solutions/index-backup.html`
- NOT pushed. Live scroll / reduced-motion / no-WebGL checks still need the
  coordinator's render run.
