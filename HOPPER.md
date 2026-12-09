# Hopper

Mid-work spin-offs captured as `- [ ]` lines — convenience capture, subject to scrutiny, not a
commitment. Ruled via `/r-hopper` (promote to a board row / do it now / drop / carry) before `/r-end`.
The durable record of what was done is the conv record + the board, never a line left here.

## Open

- [x] rk card thumbnail — ✅ RESOLVED Conv 072 (operator "settle the thumbnail now"): set `image: clupea-harengus-bloch` (herring square — title's first animal + r-end hook). (/r-hopper may delete this line.)
- [ ] Distill Conv-072 colophon/image DECs into `DECISIONS.md` at close (source: the `[WRITING-herring-or-whale]` board row + this conv record): (a) **whale = Anderson 1746 cachalot** replacing the eyeless Lacépède right whale; (b) **tortoise = elephant/Galápagos giant tortoise** (Royal Nat Hist 1896) replacing the pink-cast cut-out sea turtle, **+ article prose turtle→tortoise** (incl. "nesting beach"→"ground"); (c) **rabbit full plate = operator's composed hand-coloured crop** (`colophon-duotone-v2.jpg`, replaces the Conv-071 provisional whole-plate); (d) **card thumbnail = herring**; (e) **inline static totem portraits** in "Four totems" (choice A) **+ foot colophon kept unchanged** — extends `DEC-071-3`. (The dev image-cache-keyed-by-path footgun has its own hopper line above.)
- [ ] 🔴 FOOTGUN (Conv 072): **updating a content/colophon image in place (same filename) does NOT refresh in `astro dev`** — the optimized `/_image` output is cached **by source file path** and survived clearing `node_modules/.astro` + `.vite` + `.astro` AND a full server restart. Only a **rename** (new path) forced regeneration (whale square → `square-scaled.png`, Conv 072). Workaround for any future image swap: rename the file + update provenance `file`. ⚠️ **Confirm whether the PROD build has the same stale-by-path behaviour before the combined launch deploy** (the rabbit's provisional full plate + any re-swapped image could ship stale). Worth a small note in COLOPHON.md if it holds.


