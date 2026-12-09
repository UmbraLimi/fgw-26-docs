# CURRENT-TASKS — fgw

**This file is the durable board state — CURRENT work only.** Keyed by `[CODE]` mnemonic (the sole
stable id; readable, hyphenated). One file, all sections (`DEC-000-4`); format from `fps-docs`
(`DEC-007-1`).

🔴 **Done work is not archived here (`DEC-000-7`, lean).** When a task completes, its row is deleted and
it drops to the one-line **✅ Completed tags** list at the bottom — the full record lives in the commit
messages, `DECISIONS.md` (`DEC-NNN-N`), and the per-conv records in `docs/convs/`. The board shows what
is **live**, not what is finished.

> **The board vs. the hopper.** [`HOPPER.md`](HOPPER.md) is spin-off capture — subject to scrutiny, not a
> commitment. A row here is a commitment. Hopper items are ruled at `/r-hopper` / `/r-end`.

---

## 🔥 Ordered

> 🎉 **Launch milestone done** — `[SITE-GO-LIVE]` ✅ Conv 032; the Conv-007 critical path is complete.
> **Post-launch presence thread** (added Conv 035): `[SOCIAL-MAKEOVER]` is now **✅ done** (LinkedIn Conv 036,
> X.com Conv 037). The two rows below remain: the standing **GSC monitor**, and the **posting plan** (now
> unblocked by the makeovers). Order as the operator listed them. **Conv 057:** the **guides-only launch
> (Phase 2) SHIPPED** — the 3 cornerstone guides are **live on frasergorrie.com** (`CONTENT_HOME_LIVE`
> flipped, `[PROD-DEPLOY-BAN]` lifted, `/blog` → `/guides/`, `[SITE-CONTENT-HOME]` retired). The writing
> stream stays dark behind the new `WRITING_LIVE` flag → `[WRITING-BUILDOUT]` (Unordered). So the two rows
> below (GSC monitor + posting plan) are again what remains ordered — the posting plan is now unblocked by
> live guides to point at. **Conv 058:** the launch's **cross-pillar lead post is LIVE on LinkedIn**
> (`guides-launch`, 2026-11-23). Social-post machinery built (`POST-CREATE`/`POST-REVIEW`/`r-post`); the
> `/guides/` og:image + on-page pillar triangle deployed (fgw-26 `00ab7d50`); the post dossier graduated to
> `docs/content/posts/guides-launch.md`. Per-pillar follow-ons (Trust → Steering → Deciding) are seeds in
> `content-backlog.md`. **Conv 059:** GSC Conv-59 sweep done + `[GSC-SUBMIT-SKILL]` built + content-analytics
> tracking horizon set; **Brian/PeerLoop testimonial + `/guides/` title fix + testimonial tidy-ups deployed to
> prod + staging**. The two Ordered rows below still stand.

### [GOOGLE-SERVICES] · added Conv 035 · standing GSC monitor (initial alignment ✅ Conv 035)

⬜ **NEXT-SWEEP MINI-TASKS (carry-forward — rewrite this block at the end of every run; `DEC` at /r-end, Conv 068).** Each run: do these first, then replace the list with the new run's next-steps. Seeded Conv 068:
- [ ] GSC — verify the **8 Conv-068 request-index pushes** got crawled+indexed (~1-day lever): `/history/` + the 7 case pages (`/work/` `discover-jesus`, `discover-the-ub`, `learning-marketplace`, `personal-productivity-app`, `redline`, `this-site`, `translation-platform`). The 5 `/record` pages were deliberately NOT pushed (zero traffic/impact, Conv 068). Any still Last-crawled N/A = push failed → re-try.
- [ ] GSC — confirm the `/api/contact` 4xx validation flipped to Passed/dropped (fix live Conv 061, validation "Started").
- [ ] GSC — **standing practice: each sweep, spend the ~10/day request-indexing quota on still-unindexed submitted pages** (operator, Conv 068). Push the remaining discovered-never-crawled work pages; at a deploy, prioritise the new URLs (next deploy = the r/K article + Planning guide).
- [ ] GA4 — **PROBATION DECISION (operator, Conv 068):** verify the Conv-068 internal-traffic fix bit in live data — dark-page views (`/writing/`, `/library/`) stopped climbing + guide views/user ratios normalised. If clean → keep a slimmed, bot-resistant GA4 section (engaged sessions / engagement rate / key events, geo-filtered). If still noise → **demote GA4 to a single line**; lead on GSC + inbound contacts + social outcomes.
- [ ] GA4 (optional) — consider adding a **contact-form-submission key event** so real inbound is captured (currently 0 key events); or just track inbound via the emails the form generates.
- [ ] GA4 — re-verify the `/24` (`99.236.63.0/24`) still contains `home-IPv4` (dynamic IP; update the rule + republish if it left the subnet).
- [ ] LinkedIn/X — per-pillar follow-on posts (Trust→Steering→Deciding) + next X-native post are the open cadence (not a sweep task; noted for awareness).

🆕 **STANDING REPORT SHAPE (operator, Conv 068; `DEC` at /r-end).** Every run emits a **summary-of-changes** report with four sections — **GSC · GA4 · LinkedIn · X** — each = *what changed since last run* + *potential next steps* (next-steps become the carry-forward mini-tasks above). The **GA4 section additionally carries, every run:** (a) **site-impact summary**; (b) **traffic by country**; (c) **the `/work` → `/work/{slug}` → `/work/{slug}/record` click-through funnel** (are the case-study + `/record` pages getting any onward traffic — do the `/record` pages have impact?). Method detail: `_cc/content-analytics.md`.

⚖️ **GA4 bot-skepticism re-weight (operator, Conv 068; `DEC` at /r-end).** Raw GA4 Users/Views are bot-polluted at this traffic scale. So: **lead the impact story with GSC (bot-free) + actual inbound contacts**; in GA4 report only the **bot-resistant metrics — engaged sessions, engagement rate, key events — geo-filtered to target markets**, and relegate raw Users/Views to a one-line caveat. 🔴 **GA4 is on ONE-SWEEP PROBATION:** next sweep, judge whether the Conv-068 internal-traffic fix actually cleaned the data (dark-page `/writing/`+`/library/` views stopped; guide views/user ratios normalised). If still noise → **demote GA4 to a single line** and rely on GSC + inbound + social outcomes. (GA4 already auto-excludes *known* crawlers; what leaks through is JS-executing bots.)

✅ **Initial alignment done Conv 035** (via Chrome, operator's GSC session): submitted the correct
`sitemap-index.xml` (Success, 22 URLs); removed the broken legacy `sitemap.xml`; requested homepage
re-crawl; confirmed verified ownership / valid robots / HTTPS / **no manual actions** / AI "Include";
linked **GA4 ↔ Search Console**. Two owners (`EsoxAmericanusVermiculatus` + Fraser) + their two DNS
verification tokens confirmed legit by the operator — left untouched.
🔁 **Standing check — every 9 convs (changed Conv 050 from every-3; Conv-68 check done → next Conv 77; Conv-50 skipped):** review Search Console for (a) any new
concerns/errors raised, and (b) how far the crawl/indexing of the 22 URLs has progressed. Keep this row
open; CC drives via Chrome with the operator's GSC session. ⏰ Surfaced automatically at `/r-start` by the
cadence mechanism (`DEC-035-4`, built Conv 035).
🔴 **Method — operator-set Conv 044 (do this EVERY check, not just a health scan):** on the Pages report
switch the filter to **All submitted pages** (drops the self-healing old-path 301 ghosts — do **not**
re-report them each time), treat **Nov 9** as the crawl floor (sitemap submitted Nov 8, so only Nov-9+
crawls count as real), and report **exactly which real pages have been crawled and when**, **which have
issues**, and **what to do** about each. The operator reads bare GSC as "a confusing mess" — the job is
to filter it down to a current-pages answer, not to relay GSC's mixed all-known-pages view.
🆕 **GA4 review folded into this sweep (Conv 063, operator):** each `[GOOGLE-SERVICES]` check now also covers
the **GA4 side**, not just GSC — (a) the latest monthly GA4 **performance-report** email / property snapshot
(site-wide numbers + top pages), and (b) the standing **bot-traffic accounting** (below). Report GA4
alongside the GSC findings in the same current-pages answer. Full method + the launch baseline:
`_cc/content-analytics.md` §"Site-wide GA4 reads". 🔴 **Standing bot caveat:** GA4 page-VIEW counts are
inflated by non-human traffic (guide pages show ~100 views per unique user) — until bot traffic is accounted
for (Conv-063 hopper item), lead with unique-USER counts, not views.
💡 **Operating notes (Conv 059 — what works, employ EVERY check):**
- **Request-indexing is reliably effective on this site** — the lever gets a page crawled + indexed in
  **~1 day** (proven Conv 44 → verified Conv 59, and Conv 59's own batch). When pages are stuck
  "discovered-never-crawled", pushing the priority ones is the move, not waiting.
- 🔑 **Live-test-FIRST, then Request Indexing** (the clean way to dodge the Server-connection gotcha):
  inspect the URL → click **TEST LIVE URL** → if it flakes, re-run (↻) until "URL is available to Google"
  is green → *then* click **REQUEST INDEXING** from that green state. Clicking Request Indexing cold
  triggers its own internal live-fetch that flakes on the first probe and **rejects** the request. Running
  the live test yourself first makes the request succeed on the first try.
- **Pace the probes** — space live tests a few seconds apart; the flake is transient rate-limiting from
  rapid back-to-back fetches.
- 🆕 **New / changed pages are NOT discovered automatically in time** — GSC's sitemap "Last read" lags
  (Conv 59: the Nov-23 guide launch was still "unknown to Google" because the last read was Nov 18). After
  any launch or new page: **resubmit `sitemap-index.xml`** (forces a re-read → discovery) **and**
  **Request-index the specific new URLs** (priority crawl). Don't assume the sitemap alone will surface
  them before the next check. (This is the seed of `[GSC-SUBMIT-SKILL]`.)
✅ **Conv 41 check (cadence):** no new concerns — manual actions none, security none, HTTPS clean, sitemap
Success (22 discovered, read Nov 10). Indexing early but healthy: of the 22 real pages only **3 indexed**
(`/`, `/work/`, `/privacy/`); the core pages (`/about/`, `/method/`, `/phases/`, `/contact/`, `/faq/`,
`/history/`, `/testimonials/`, work cases) are discovered-but-not-yet-crawled (expected lag, new
low-authority site). Old-site paths (`/services/`, `/ai-coaching/`, `/how-i-work/`, `/terms/`) linger as
stale "indexed" entries that now 301 (verified live) — self-heal on re-crawl. GSC "All known pages"
filter chevron is non-functional (GSC-side glitch). Next cadence ~Conv 44.
🔴 **Conv 44 check (cadence) — filtered to submitted pages (operator-directed; `DEC` at /r-end):** no new
concerns (manual actions none, security none, sitemap `sitemap-index.xml` Success, re-read Nov 13, 22
discovered). **Real-page indexing has NOT materially moved since Conv 41** — the all-known count rose 3→7
but all four new "indexed" entries are old-path 301 ghosts (`/services/ /ai-coaching/ /how-i-work/ /terms/`,
live-verified 301→`/work/ /work/ /method/ /privacy/`, serving no old content — harmless, self-healing).
**Filtered to the 22 submitted pages: 3 indexed, 19 not (2 reasons).**
- **Indexed (3):** `/` (Nov 9), `/work/` (Nov 9), `/privacy/` (Nov 8) — same 3 as Conv 41.
- **Crawled, not indexed (1):** `/testimonials/` — last crawled **Sep 28** (stale, *pre-submission*; Google
  declined, not re-fetched since). The one real "issue" page.
- **Discovered, never crawled (18, all Last-crawled N/A):** 6 core (`/about/ /contact/ /faq/ /history/
  /method/ /phases/`) + 12 work (`/work/` cases + `/record` for discover-jesus, discover-the-ub,
  learning-marketplace, personal-productivity-app, redline, this-site, translation-platform).
**What to do (operator's call):** the 18 have been *discovered via sitemap but never crawled* — normal
crawl-budget lag for a new low-authority site; the lever is **URL Inspection → Request indexing** on the
priority pages (`/about/ /method/ /phases/ /contact/` first) to push them into the crawl queue, + re-request
`/testimonials/` to force a fresh post-submission crawl. (Not done this check — pending operator direction.)
The "All submitted pages" filter works fine now (the Conv-41 chevron glitch didn't recur). Next cadence ~Conv 47.
✅ **Conv 59 check (cadence) — filtered to submitted pages:** health all clean (manual actions none, security
none, HTTPS 6/6 with no 90-day issues, sitemap `sitemap-index.xml` Success, last read **Nov 18**). **Big
movement: 8 / 22 submitted pages indexed (was 3 at Conv 41 & 44); crawled-not-indexed now 0.**
- ✅ **The Conv-44 request-indexing push TOOK — all 5:** `/about/ /method/ /phases/ /contact/` + the
  re-requested `/testimonials/` were all crawled **Nov 16** (the request day) and are now **indexed**. With
  `/` (Nov 15), `/work/` (Nov 9), `/privacy/` (Nov 8) that makes the 8 indexed.
- **14 discovered-never-crawled** (all Last-crawled N/A): `/faq/`, `/history/`, + all 12 work pages (7 cases
  + 5 `/record`). Same normal crawl-budget lag.
- 🔴 **The Nov-23 guides launch was invisible to Google:** URL-inspected `/guides/` = **"unknown to Google"**,
  no referring sitemap detected, never crawled. Cause — Google last read the sitemap **Nov 18**, *before* the
  guides went live, so none of the 4 guide URLs had been discovered.
- 🚀 **Actions taken this check (operator-approved, Conv 059 option A):** resubmitted `sitemap-index.xml`
  (force a re-read that discovers the guides) **+** Request-indexed the 4 guide URLs (`/guides/` + 3 slugs) **+**
  `/faq/` + `/history/` (6 pushes). The Trusting-guide slug hit the Server-connection-error gotcha on the
  first probe → re-ran the live test green, then requested; the rest went clean. Next cadence ~Conv 68.
✅ **Conv 61 check (OUT-OF-CADENCE — triggered by a GSC "4xx issue" email; does NOT reset the cadence, next
cadence still ~Conv 68):** health clean (no manual actions / security). **The 4xx page = `/api/contact`**
(first detected 11/23), the contact-form POST handler whose GET returns **405 by design** — benign, found by
Google via the form's `action="/api/contact"`. **Fix (operator-approved, governing GSC-legibility principle
`DEC-061` — actively stifle every artifact we can):** added `Disallow: /api/` to `robots.txt`
(`fgw-26 src/pages/robots.txt.ts`), **deployed prod (ver `acfc013c`) + staging (`f5866353`)**, verified live
(`curl` robots.txt shows the rule; `/api/contact` → 405), then clicked GSC **VALIDATE FIX** (validation
started 11/26). ⬜ **Conv-68 follow-up:** confirm the "4xx issue" cleared (reclassified to "Blocked by
robots.txt" or dropped). **Indexing progress verified live (aggregate was stale to 11/22):** `/guides/` +
`/guides/is-your-ai-built-software-sound/` both now **indexed** — the Conv-59 request-index batch **took**
(both were undiscovered/"unknown to Google" at Conv 59). Did NOT re-push the remaining discovered-not-crawled
work pages this check (out-of-cadence focus was the 4xx).
✅ **Conv 68 check (cadence) — filtered to submitted pages:** health all clean (manual actions none, security
none, HTTPS 6/6 no 90-day issues, sitemap `sitemap-index.xml` Success, last read **Dec 3**, **26 discovered**
(was 22 — the 4 guide URLs picked up)). **Indexing climbed: 9/22 submitted indexed (was 8 at Conv 59),
crawled-not-indexed now 0.** Indexed 9: `/` (Nov 27), `/method/` (Nov 27), `/testimonials/` (Nov 25),
`/contact/`, **`/faq/` (NEW)**, `/privacy/` (Nov 24), `/work/` (Nov 19), `/phases/`, `/about/` (Nov 16).
13 still discovered-never-crawled: `/history/` + all 12 work pages. **Follow-ups cleared:** 4 guide URLs all
**indexed** (Conv-59 batch took, verified by inspection); `/faq/` indexed; Conv-60 `/` + `/testimonials/`
re-crawls landed (Nov 27 / Nov 25). `/history/` push did NOT take → re-pushed this conv. `/api/contact` 4xx:
live test confirms robots now blocks it (fix live); GSC issue still validation "Started" → re-check next sweep.
**Actions this check:** request-indexed `/history/` + the **7 case pages** (skipped the 5 `/record` pages per
operator — zero traffic/impact; `DEC-068-5`). **GA4 side:** found the Conv-063 internal-traffic exclusion was
never live (empty container) → fixed + published Version 2 (`/24`), `DEC-068-1`; GA4 on one-sweep probation
(`DEC-068-4`). Next cadence ~Conv 77.
🔁 **Request-indexing log (operator-directed Conv 044 — track each push + whether it took):** manual
URL-Inspection → Request indexing pushes a URL into a priority crawl queue (quota ~10/day; re-submitting
doesn't change queue position). **At every future check, verify whether the pages below actually got
crawled/indexed after their request — that's how we judge if the push worked.**
- **2026-11-16 (Conv 044):** requested `/about/`, `/method/`, `/phases/`, `/contact/` (core, never-crawled)
  + re-requested `/testimonials/` (was Crawled-not-indexed, Sep 28, Google declined). ✅ **TOOK (verified
  Conv 59):** all 5 crawled **Nov 16** and now **indexed**. The lever works decisively on this site.
- **2026-11-23 (Conv 057) — guides-only launch:** 4 new guide URLs went live + entered the sitemap
  (`/guides/` + the 3 cornerstone slugs). ✅ **Handled Conv 59:** verified at the check they were still
  *undiscovered* (Google's last sitemap read was Nov 18, pre-launch) → resubmitted the sitemap + Request-indexed
  all 4 (see Conv-59 entry below). `/writing/` stays `noindex` + off-sitemap by design (`WRITING_LIVE` dark).
- **2026-11-24 (Conv 059):** requested the 4 guide URLs (`/guides/`, `/guides/is-your-ai-built-software-sound/`,
  `/guides/steer-ai-to-build-what-you-mean/`, `/guides/build-it-yourself-or-bring-someone-in/`) — all
  previously "unknown to Google" — plus `/faq/` and `/history/` (the two core discovered-never-crawled pages).
  All 6 accepted into the priority queue; sitemap also resubmitted. ⬜ **Conv-68 follow-up —
  EXPECT (glance-test):** all **6 crawled + indexed** (per the ~1-day Conv-44 precedent, ample time by Conv 68);
  **Discovered pages 22 → ~26** (the sitemap re-read picked up the 4 guide URLs); **Indexed 8 → ~14+** (these 6,
  plus any of the 12 work pages Google got to). 🔴 **Any of the 6 still Last-crawled N/A = the push failed —
  investigate** (re-run the live test, re-request; check the page isn't genuinely broken). Also confirm
  `/guides/` moved off "unknown to Google".
- **2026-11-25 (Conv 060) — material in-place edits:** request-indexed `https://frasergorrie.com/` (home: 2nd
  testimonial card + "Read the full testimonials" button, deployed Conv 059) and
  `https://frasergorrie.com/testimonials/` (Brian/PeerLoop added + country-format standardized, deployed Conv
  059). Both were already **indexed** — this pushes a fresh crawl so Google re-reads the changed content; no
  sitemap resubmit (no new URLs). Home flaked once on the live test ("Something went wrong"; page served HTTP
  200 at the same moment — the transient gotcha), re-ran green then requested; `/testimonials/` went green
  first try. Both accepted into the priority queue. ⬜ **Conv-68 follow-up — EXPECT (glance-test):** both show
  a **Last-crawled on/after Nov 25** (i.e. the re-crawl of the changed content happened). Low-stakes — the
  pages were already indexed; this only freshens them. No crawl by Conv 68 = re-request, but not a failure to
  chase (unchanged-looking pages get a slow re-crawl regardless).
- **2026-12-06 (Conv 068) — backlog push (operator `DEC-068-5`):** request-indexed **8 URLs** (live-test-green
  first, all accepted): `/history/` + the 7 case pages (`/work/` `discover-jesus`, `discover-the-ub`,
  `learning-marketplace`, `personal-productivity-app`, `redline`, `this-site`, `translation-platform`). The 5
  `/record` pages were deliberately **skipped** (GA4 showed ~zero traffic/impact). ⬜ **Conv-77 follow-up:**
  verify all 8 crawled + indexed (~1-day lever); any still Last-crawled N/A = push failed → re-try. (Note:
  `/history/` was also request-indexed Conv 059 and did not take — this is its retry.)
⚠️ **Gotcha (Conv 044, resolved in-session):** Request-indexing runs a live fetch first; it can flake with
**"Page fetch — Failed: Server connection error" → request rejected** even when the page is perfectly
healthy (verified `/method/` served HTTP 200 / 20KB via curl at the same moment; recurred Conv 59 on a
guide slug). **Best fix (Conv 059) — do the live test FIRST:** TEST LIVE URL → re-run (↻) until green →
*then* Request Indexing, so the request never hits a cold flaky fetch (see Operating notes above). If you
clicked Request Indexing cold and it rejected: open **View live test**, re-run until green, request again.
Likely transient rate-limiting from rapid back-to-back live probes — space them out. Don't mistake this
for a real page problem.

### [POSTING-PLAN] · added Conv 035 · run the X + LinkedIn posting cadence (plan ✅ Conv 038)
✅ **Plan stood up Conv 038** — the full channel/funnel strategy lives in `reference/CHANNELS.md` (funnel,
channel roles, cadence, pillars, sourcing/workflow, content home, copy conventions). Buyer-facing **X pinned
post** done (Conv 038). 🔁 **Standing work:** run the **biweekly LinkedIn** cadence (pillar posts) **and the
new X cadence** (see Conv-060 note below), drafting per the pillars — CC drafts → operator approves → publish.
Posts point to the **live guides** (`/guides/`, live Conv 057).
🆕 **Conv 060 — X given its own content + cadence (echo model retired).** X is no longer an "opportunistic
echo" of LinkedIn — it **originates its own posts** from the **40-years Judgement thread** (personality /
POV / candid stories) on a **set rhythm: ~monthly now, biweekly the goal**. Parallel to LinkedIn, not
downstream (completes the Conv-058 move). Full model + change log: `reference/CHANNELS.md` §X; X seed track:
`_cc/content-backlog.md`. First X-native post drafted Conv 060. (DEC at /r-end.)
🚀 **Conv 058 — launch lead LIVE.** The cross-pillar launch lead (`guides-launch`) is **posted on LinkedIn**
(2026-11-23) via the new social-post machinery (`POST-CREATE`/`POST-REVIEW`/`r-post`; `DEC-058-1`) + the
one-link/website-only funnel (`DEC-058-2`). Remaining cadence: the **per-pillar follow-ons** (Trust →
Steering → Deciding) — seeds in `_cc/content-backlog.md`, run via `/r-post` when wanted; outcomes via
`[CONTENT-ANALYTICS]`.
📎 **GEO answer-structuring (folded in Conv 036):** as content gets built, structure it so generative
engines can lift clean answers — TL;DR / direct-answer blocks under key H2s, consistent entity naming
(a content-shaping guideline; vendor "30–40% citation gain" figures unverified).

### [LIBRARY-CARDS] · promoted Conv 065 · the /library + /guides card redesign (NEXT CONV)
🎯 **Next-conv build (operator, Conv 065; split from the Conv-065 library build-out).** All card-visual
changes — buildable **dark**, independent of the launch gate. Spec:
- **Two formats:** `/library` = SMALL cards (shortDescription + optional small thumbnail); `/guides` hub =
  LARGE cards (longDescription + bigger image). Needs a small-card variant of `Card` (today one component
  varied by grid + description tier).
- **Grid density:** `/library` responsive 1-up → 2-up (tablet) → 3-up (`lg`) → 4-up (`xl`); `/guides` stays
  **3-up** (the cornerstone triptych mirroring the pillar triangle). Alt on file: flat 3-up for `/library`
  if the 4th column reads cramped.
- **Min card depth:** small cards get a ~10rem equal-height floor (tuned in-browser) so a short blurb
  doesn't leave a stubby card; a thumbnail sits inside the floor, not added to it.
- **Signature images on cards (image-optional):** render the resolved base `image` per item (guides =
  `square` treatment; blog/posts = their image when they have one). No image → text-only card, **no
  placeholder**. Guides show their engraving; blog/posts are text-only until they earn one.
- **Left-edge bar + vertical type-label (ALL cards):** keep the existing **12px** inset colour bar; the
  rotated type-label sits in the existing ~24px left-padding rail. By type: **guide** = pillar colour +
  "GUIDE"; **article** = silver + "ARTICLE"; **post** = white + channel ("X"/"LINKEDIN"). Label
  small/legible/muted (CC's call on size/colour). 🔴 **White post-bar needs a theme-aware keyline** so it
  stays visible on a light-theme card (white-on-white otherwise). AA both themes.
🏗️ **BUILT Conv 066 (dark) — all card-visual spec done + browser-verified both themes.** `Card.astro` gained
`size` ("sm"/"lg"), `edgeLabel`, `edgeKeyline`; global.css got `.card-sm` (10rem floor), `.card-edge-label`
(rotated label in the 24px rail), `.card-keyline`, and `--bar-article` (silver) / `--bar-post` (white)
tokens. `/library` → small cards, image-optional thumbnails (square treatment; only the 3 guides carry one),
responsive 1→2→3→4 grid, per-type bars + labels (GUIDE/ARTICLE/LINKEDIN/X), type moved off the eyebrow onto
the edge label. `/guides` hub → large cards gained the "GUIDE" label (triptych + long descriptions intact).
Typecheck + build clean; dark + light verified via Chrome.
✅ **White post-bar — operator ruling Conv 066: fine as-is.** The vertical "X"/"LINKEDIN" label carries the
type; the white bar reads boldly in dark, subtly in light, and that's accepted. No change.
✅ **/guides teaser — resolved Conv 066: cornerstones + diagram ONLY (no teaser).** The "latest content"
idea moves to the HOME PAGE instead → new row `[HOME-LATEST]`. 🔴 Card build is done + dark; the cards ship
with the combined library launch (gated on the first article — see `[CONTENT-LIBRARY]`).

### [LIBRARY-BROWSE] · promoted Conv 065 · /library browse features (pagination · search · sort · tags)
The non-card `/library` browse features, on the unified `contentBase` schema (incl. `tags`). Buildable
**dark**. (Split from the Conv-065 library build-out; the operator's "ordered task" for these parts.)
- **Pagination** — threshold = page-size **10** (activates once a surface exceeds 10 items). `/guides` gets
  NO pagination (stays < 10; hub = cornerstones + `[PILLAR-DIAGRAM]` map; the Conv-064 cap-and-punt teaser
  is DROPPED).
- **Live search** — wire the seeded `data-search` hook (lowercased title + descriptions + pillar + tags)
  to a search `<input>` filtering the pre-rendered list. Decide client- vs server-side.
- **Date-sort** — newest/oldest on the dated stream.
- **Tags/keywords facet** — selectable chip/select UI beside the type facets (the `tags` schema field
  landed with the Conv-065 schema unify; this is the UI).
🔴 `/library` is the single browse-everything surface (guides + articles + posts). Part of the combined
library launch (gated on the first article — see `[CONTENT-LIBRARY]`).

---

## 📋 Unordered

### [WRITING-herring-or-whale] · added Conv 067 · (working) "Are you a herring or a whale?" — r/K "offspring" flagship article
🎯 **The first blog article — co-gates the combined library launch with the Planning guide** (see `[WRITING-BUILDOUT]` / `[CONTENT-LIBRARY]`). Article track; dark behind `WRITING_LIVE`. Scaffolded Conv 067 via `/r-content` (graduated from the Unshaped r/K backlog idea).
🔄 **Conv 069 — voice + structure pass (prose-edit phase; draft moved in-repo).** Rebuilt in Fraser's voice (new `VOICE.md` "writing signatures" distilled from his AI-free prose). Reframes this conv: (a) opening is now **"Biology meets business"** bio + a **totem/archetype** framing (animals as totems applied to the reader; substance lives in named axes) — satisfies the no-anthropomorphism rule; (b) spine = **totem → named axes (survival strategy · effort · climate) → overlay** with a nature→business→building-with-AI **translation table**; (c) a top **TL;DR**; (d) **offspring broadened** to "what you build & ship with AI" (apps/content/sites) — Fraser's case + CTA stay software; (e) **r-end re-weighted** from volume → *under-investment / shallowness* (content-farm = many thin; one shallow app = few-but-shallow); (f) r/K framed as ecologists' *characterisation*, not "answers life chose"; "cheap" scrubbed. 📍 **Draft now lives at `fgw-26/src/content/blog/herring-or-whale.md`** (dev: `/writing/herring-or-whale/`); redline/process notes `.scratch/herring-or-whale.redlines.md`; AI-free voice corpus `_cc/voice-samples.md`. Prose redline in progress — TL;DR + opening settled. Workflow (DEC Conv 069): shaping in `.scratch`, prose edits in-repo + viewable in dev.
**Take:** Ecology's r/K selection is a lens for *what kind of thing* you build + sell with AI — a spectrum, not a binary. r end = many cheap offspring, most die (herring); K end = few, heavily tended (whale); between = mixed + normal (rabbit, turtle). AI collapsed the cost of *producing* offspring, so the r end is newly, seductively cheap — but cheap to make ≠ good ≠ fit. **Hinge: the differentiator is human EFFORT** (planning + steering + domain judgement/trust), the thing AI won't supply. Primary question **"what are your offspring?"**, close second **"how variable is your climate?"**. Fraser = one worked whale (custom software, few long-term clients, tended).
**Emphasis (spine):** "What are your offspring?" first; climate variability just beneath; human effort throughout.
**Outline (kept arc):** `.scratch/rk-article-shaping.md` (v3+, Conv 067) — 12 sections, 2 tables (§2 map, §5 four-strategy matrix), 2 diagrams (§7 2×2, §8 r→K row), §9 succession chart TBD. Graduates into the dossier at sign-off.
**Dek:** "The way these animals invest in their young holds some surprising clues for building software with AI. The work is to identify your offspring, judge how changeable your climate is, and put your effort where it counts."
**Decisions (piece-specific):**
- Animals: herring (r) · rabbit (coloniser) · turtle (committed-then-abandoned) · whale (K); extremes herring↔whale, inner rabbit↔turtle; dandelion dropped (animals only).
- Continuum retained, NO clustering-at-ends (Wikipedia-checked Conv 067); 2×2 (planning × steering) linearises to a r→K row of 4 regions.
- Hinge = human effort, 3 efforts (planning/steering/judgement); judgement OFF the grid. Forward-links all 3 pillars: Trust (live) + Steering (live) + Planning (same launch).
- Animals = strategy archetypes; businesses = case studies (one recognisable pattern each; Fraser = one whale among many).
- Terminology climate (not weather); candor on r/K being dated = light touch. Title DEFERRED (slug `herring-or-whale` provisional, renameable while dark).
- 🔴 Guardrail (hopper): keep ALL r/K-applied-to-humans material out (scientific racism). Image-via-AI-outlines would depart from COLOPHON (hopper).
- **Subtitle (Conv 071, operator):** "An unusual angle on building software with AI" (deck under the title; de-hyped from his "A novel way…" — VOICE: no hype/rank). New optional `subtitle` blog field + deck render. BUILT + browser-verified.
- **Cross-cutting pillars (Conv 071, operator — option B; DEC at /r-end, REUSABLE mechanism):** this piece has NO single home pillar. Header shows date only (single-pillar eyebrow suppressed when `relatedGuides` is set); a foot **"Related guides"** block lists each pillar it draws on as a **mini-card** (pillar-colour bar + label + guide title; whole card clickable; blurb dropped Conv 071 — operator, killed the redundant TRUSTING blurb) → its cornerstone guide. New optional `relatedGuides: Pillar[]` blog field; `writing/[slug].astro` renders the block (fallback = legacy single-pillar up-link). Article set to `[steering, trust, deciding]`; **add `planning` when that cornerstone ships** (co-gates launch). BUILT + browser-verified both reorderable in frontmatter.
**Image — DESIGN SETTLED Conv 071 (operator; DEC at /r-end): a 4-teaser → click-to-modal lightbox, NOT a static foot-colophon or a composite row.** Supersedes the Conv-067 "4-animal row figure" plan.
- **On page:** 4 **square detail tiles** (intriguing head/detail crops, uniform squares) in **r→K order (herring → rabbit → turtle → whale)** + a **"click to view full images"** prompt. This single strip IS the article's figure (no separate full-figure composite row; size-weighting retired — tiles are uniform).
- **Modal (lightbox):** clicking opens that animal's **full plate in its natural aspect ratio** + the **provenance/credit** block (title · year · work · credit · source) that guides show at the foot — *moved into the modal*. New interactive element → the article page needs a lightbox (small self-contained JS); `writing/[slug].astro` has no foot-colophon today.
- **Treatment division of labour (operator, Conv 071):** OPERATOR supplies hand-lassoed cut-outs; CC does duotone + facing + wiring only. Done: rabbit square + duotoned (Conv 071); **herring square + full plate received + duotoned + wired (Conv 072)**; **whale done (Conv 072 — Anderson cachalot replacing the eyeless Lacépède pick; operator high-res de-lettered full + head square, CC flipped + duotoned + wired)**; **tortoise done (Conv 072 — elephant/Galápagos giant tortoise replacing the pink-cast cut-out sea turtle; CC-cropped from the Royal Nat Hist plate, duotoned + wired)**; **rabbit full plate done (Conv 072 — operator's tightly-composed hand-coloured crop replaced the Conv-071 provisional whole-plate; `colophon-duotone-v2.jpg`)**. All four face right. **Gallery COMPLETE — all 4 animals have real squares + full plates, browser-verified.**
- **Sources (all PD-verified; URLs + species in `_cc/colophon-image-candidates.md`):** herring = Bloch *Ichthyologie* pl.29 (top fish); **rabbit = Schreber pl. CCXXXVI.A *Lepus cuniculus* (hand-col. engraving — chosen Conv 071 over the Buffon scene + Iconographia litho)**; **tortoise = elephant / Galápagos giant tortoise (*Testudo elephantopus*), Royal Natural History 1896 (G. Mützel) — chosen Conv 072, replacing the *Chelonia mydas* Iconographia cut-out (pink paper cast + obvious cut-out border); article prose changed turtle→tortoise to match**; **whale = Anderson 1746 cachalot (*Physeter macrocephalus*) — chosen Conv 072, replacing the eyeless/unrecognizable Lacépède pl.2 right whale.**
- **Build:** 4 `images` entries (one per animal, each with `provenance.json` + `square` + full-plate treatments); the article `image` field (card thumbnail) points at ONE of them — **which animal = OPEN** (lean herring, the title/r-end animal). seahorse worked into §4 prose (no image).
**Checklist** (snapshot of process docs, Conv 067 — `GUIDE-CREATE` creation → `COLOPHON` image → `GUIDE-REVIEW` finalize):
- [x] Create-1 Slot (article → Steering primary; + Trust + Planning)
- [x] Create-2 Take (Conv 067)
- [x] Create-3 Outline + named emphasis (Conv 067, kept in `.scratch`)
- [x] Create-4 First draft (Conv 067) + full Conv-069 voice/structure rebuild
- [~] Create-5 Coordinate view — folded into the live in-repo/dev redline (Conv 069)
- [~] Create-6 Operator-augmented revision underway (Conv 069, prose-edit phase) ← **NEXT**
- [~] Image (`COLOPHON`) — design settled + **lightbox SCAFFOLD BUILT & browser-verified Conv 071** (typecheck clean; modal opens/centres, full plate + provenance + Public-domain link, close via ×/Esc/backdrop). Built: `components/ArticleColophon.astro` (teaser row + native-`<dialog>` modal), blog-schema `colophon: reference("images")[]`, resolver + render in `writing/[slug].astro`. **`images` entries — all 4 exist + browser-verified (both tiles + modal): `clupea-harengus-bloch` (herring, Conv 072) · `lepus-cuniculus-schreber` (rabbit — real square Conv 071 + real full plate `colophon-duotone-v2.jpg` Conv 072) · `testudo-elephantopus-mutzel` (tortoise, Conv 072 — CC-cropped Royal Nat Hist plate) · `physeter-macrocephalus-anderson` (whale, Conv 072). Wired into `colophon:` in r→K order herring · rabbit · tortoise · whale; all face right, edge-to-edge.** rabbit full plate = `colophon-duotone-v2.jpg` (operator's composed hand-coloured crop, Conv 072 — replaced the provisional whole-plate). tortoise square kept as the fuller shell+neck+head view (operator ruled "A", Conv 072). **Gallery complete.** ✅ **Card thumbnail set (Conv 072, operator): `image: clupea-harengus-bloch` (herring).** ✅ **Inline totem portraits added (Conv 072, operator choice A):** the 4 square treatments shown **static (no click)** beside each animal in "Four totems" (markdown relative-path images, Astro-optimized; floated-right ~6.5rem portraits via scoped CSS in `writing/[slug].astro`; table/h2 clear the floats). **The foot colophon gallery stays unchanged** (teaser row → modal, full plates + provenance) — the inline squares are additive, not a replacement. (`DEC-072-5`, extends `DEC-071-3`.)
- [ ] Review-1 Coordinate-view redline (whole-draft-first)
- [ ] Review-2 "It" pass
- [ ] Review-3 Anecdote check
- [~] Review-4 Glossary — **N/A (article)**
- [ ] Review-5 Headings (each H2 a liftable question)
- [ ] Review-6 Entity naming
- [ ] Review-7 Conjunction audit (And/But/So)
- [ ] Review-8 Metaphor audit
- [ ] Review-9 Signature-phrase / AI-tell audit
- [ ] Review-10 Pull quote
- [ ] Review-11 Rendered read (browser)
- [ ] Review-12 Em-dash sanity check
- [ ] Review-13 Colophon selection + fitting (the 4 teasers + modal lightbox)
- [ ] Review-14 Card + SEO/GEO snippet match
- [ ] Review-15 Cross-linking (FAQ + the 3 pillar guides)
- [ ] Review-16 Masking check (anecdotes not client-identifiable)
- [ ] Review-17 Final whole-page review + declare final + graduate (→ dossier, 8-section)
**Published:** — (dark; ships with the combined library launch). 🔴 **At publish: set `pubDate` to the real publish date** (frontmatter currently placeholder `2026-12-06`). (Conv 071, from hopper.)

### [HOME-LATEST] · promoted Conv 066 · home-page "latest content" section (skill-curated)
A section on the LIVE home page showing **2** content pieces in the new **small-card format**
(`[LIBRARY-CARDS]`). Operator direction Conv 066 — the dropped `/guides` teaser idea, relocated to home.
🆕 **Design (operator, Conv 066): the 2 cards are a STORED, operator-curated selection — the section does NOT
recompute at build; it changes ONLY when the operator runs a skill.** This dissolves the undated-guide
ranking problem (no auto-sort) — a run proposes the latest dated pieces, then lets the operator optionally
swap one for a guide. (Supersedes the Conv-066 auto-rank A/B.)
🏗️ **BUILT Conv 066 (dark) — skill + section + data + shared-card extraction. Typecheck+build clean,
browser-verified in dev.**
- **Skill `/r-home-latest`** (`.claude/skills/r-home-latest/SKILL.md`): computes the 2 latest NON-DRAFT dated
  pieces (posts + articles by `pubDate`), presents them, offers a guide swap (which slot / which guide, ruled
  one at a time), writes the 2-item selection to `fgw-26/src/data/home-latest.json`. Reads collections, writes
  that one file; never commits.
- **Data** `src/data/home-latest.json` (`{items:[{type,slug},…]}`, default = the 2 current posts).
- **Home section** (`index.astro`): a gated "Latest / Fresh from the library" section rendering the stored 2
  as small cards + a "Browse the full library" link; `showLatest = LIBRARY_LIVE || DEV`; static (reads the
  file, never recomputes).
- **Shared-card extraction** (also tidies `[LIBRARY-CARDS]`): `lib/contentCard.ts` (`guideCard`/`articleCard`/
  `postCard`/`haystack` + image resolver) + `components/ContentCard.astro`; `/library` refactored onto them so
  home + library share one card look. Library re-verified (6 cards intact).
❓ **Confirm (my read, easily changed):** the "latest" base = posts + articles vs social posts only.
🔴 **Gated on the combined library launch:** selected posts/articles stay dark until `LIBRARY_LIVE` +
`WRITING_LIVE` flip; part of the one combined-deploy payload (schema unify + cards + home-latest + eyebrow).

### [CONTENT-LIBRARY] · added Conv 062 · on-site type-filtered content library (POSSE)
The design thread for giving every content piece a canonical on-site home + a **type-faceted, searchable
index** (POSSE: site = canonical, social = syndication; **link-less posts still findable**). Reuses the
pipeline `type`/`track` as the facet. Origin: Conv 061 hopper (operator, "the next build"); opened + designed
Conv 062. Today social posts live **only** as `fgw-26-docs` dossiers (no site presence); the site has
collections `work/guides/blog/images/record` + surfaces `/guides/` (pillar hub) and `/writing/` (dated
stream, dark behind `WRITING_LIVE`).
**Decisions (accruing here; the model-level `DEC` lands at close):**
- **D1 — surface architecture: ✅ A (additive unified library).** A new faceted, searchable index (e.g.
  `/library/`) spanning all types; `/guides/` pillar hub + `/writing/` stream **stay** as curated landings
  beside it. (Conv 062)
- **D2 — post on-site home: ✅ A (new `posts` collection + per-post `/posts/<slug>/` pages).** Schema
  carries channel · type · pillar · `post_url` · `related_article` · `related_posts` · `links_out` + the
  final copy. The `/library/` index joins them at the presentation layer. (Conv 062)
- **D3 — dossier→site-content path: ✅ A (manual copy at the publish gate).** POST-REVIEW's graduate step
  creates `fgw-26/src/content/posts/<slug>.md` (frontmatter + final copy as body); CC syncs by hand at
  publish + on later edits. Fall back to a sync tool (B) only if drift bites. (Conv 062)
- **D4 — canonical / syndication policy: ✅ B (substance-threshold indexing) + defaults.** Each
  `/posts/<slug>/` page is **self-canonical**; **substantial posts indexed, micro-posts `noindex`** but
  still at a real URL + in the indexable `/library/` index (first heuristic: **by channel** — LinkedIn
  indexed, X `noindex`; refine later). **Don't retro-edit live social posts** to add back-links (respects
  link-less-by-design + one-link); "point back" = the site asserts canonicality + links out to the related
  guide/article, not rewriting published social copy. (Conv 062)
- **D5 — gating + rollout: ✅ A (dedicated `LIBRARY_LIVE` flag).** Build dark (`noindex` + off-nav/sitemap),
  flip one flag at launch (the `CONTENT_HOME_LIVE`/`WRITING_LIVE` house pattern); launch-time GSC submit +
  sitemap pass (`[GOOGLE-SERVICES]` / `/r-submit-page-to-gsc`). (Conv 062)
**Already decided (Conv 061):** the opt-in **post↔article relationship** — option A: `related_article` /
`related_posts` fields + a per-post `links_out` toggle. Folds into the D2 `posts` schema.

🟢 **Design settled Conv 062 (D1–D5) — the build is the remaining work.** Concrete spec:
1. **`posts` content collection** (`fgw-26 src/content.config.ts`) + schema: channel · type · pillar ·
   `post_url` · `related_article`/`related_posts` · `links_out` · final copy (+ `draft` default true,
   matching the house pattern).
2. **`/posts/[slug].astro`** per-post page — self-`rel=canonical`; `noindex` for micro-posts (channel
   heuristic: LinkedIn indexed, X `noindex`); links out to the related guide/article.
3. **`/library/` faceted index** — type facets (Guides · Articles · X · LinkedIn · …, from `type`/`track`)
   + search/subset; indexable; sits beside `/guides/` + `/writing/` (D1=A, additive).
4. **Dossier→site path** — POST-REVIEW graduate step writes `fgw-26/src/content/posts/<slug>.md` from the
   dossier final copy (D3=A, manual at publish).
5. **`LIBRARY_LIVE` flag** (`consts.ts`) — dark build, single flip; launch-time GSC pass.

🏗️ **Build progress:** steps 1–2 done Conv 063; **steps 3–4 done Conv 064 — the build is COMPLETE
(all behind `LIBRARY_LIVE`, dark).**
- **Step 1–2 (Conv 063):** `posts` collection + schema + `LIBRARY_LIVE` flag; `/posts/[slug].astro`
  per-post page, render-verified (`guides-launch`).
- **Step 3 (Conv 064):** `/library/` faceted index built — **facets only** (operator option B; live text
  search deferred, `data-search` hook seeded for a no-rework add later). Browser-verified (All/Guides/
  LinkedIn filter round-trip). Sitemap excludes `/library` + `/posts` while dark (closed a latent step-2
  `/posts` gap).
- **Step 4 (Conv 064):** dossier→site graduate step wired into `reference/POST-REVIEW.md` (+ the `/r-post`
  summary note) — the field map (channel-lowercase, `published`→`pubDate`, provisional `title`/`description`)
  + body-verbatim rule + launch sequencing. D3=A, manual at publish.
- **Content model A (Conv 064):** header = Guides only (Library dropped — header is breakpoint-tight);
  footer = Guides + Library (Writing retired); `/guides`↔`/library` cross-linked; the `/writing` **hub**
  retired (per-article `/writing/<slug>/` URLs kept), back-link + JSON-LD section + "Latest writing" link
  re-pointed to `/library`; `/guides` eyebrow "Writing"→"Guides" (the one prod-visible change). (DEC at close.)
🔴 **Remaining = the LAUNCH, not the build.** 🆕 **Launch gated on the FIRST BLOG ARTICLE — ONE COMBINED
LAUNCH with writing (operator, Conv 065; DEC at /r-end).** The operator will not go live until the first real
article is written; at that point `LIBRARY_LIVE` + `WRITING_LIVE` flip **together** (library index + writing
stream + the indexed first article), then deploy → mirror staging → GSC submit. So **`[WRITING-BUILDOUT]`
(write the first article) is now the gating task** for the whole library launch.
🆕 **Conv 067 (operator): the PLANNING guide is now ALSO a launch gate — nothing pending deploys until BOTH
the first article (`[WRITING-BUILDOUT]`) AND the Planning cornerstone (`[GUIDE-PLANNING]`) are ready; all
ships in ONE combined deploy.** The r/K first article elevates Planning + Steering to **co-equal pillars**;
Steering's guide is live but Planning's isn't, so Planning must be live at launch or the article's planning
forward-link dead-ends. (DEC at /r-end.) The `LIBRARY_LIVE` flip
(with a GSC/sitemap pass) is gated on:
✅ **(1) Pre-flip VOICE + em-dash review of ALL provisional on-site copy — DONE Conv 065** (operator ruled
each; em-dash scan clean across all new copy). Settled copy below; the `/library` lede + meta were revised to
"guide, article, and social post" (operator, Conv 065), and the schema-unify's 3 guide `shortDescription`s +
2 post `tags` were also VOICE-approved this conv.
- (a) `/library/` hero **H1** ("Everything in one place") + **lede** + meta **`description`**; ✅
- (b) the two **cross-link** strings — `/library`: "New here? Start with the cornerstone guides."; `/guides`:
  "Browse the full library"; ✅
- (c) each **graduated post's** new on-site `title`/`description` — `guides-launch` (LinkedIn) +
  `x-judgement-throughline` (X). The post **bodies** are vetted social copy and stand; only the on-site
  title/description are new. ✅
🔴 **(2) Launch sequencing — `LIBRARY_LIVE` flips with or BEFORE `WRITING_LIVE`** (model A): live articles
back-link to `/library` + carry a `/library` JSON-LD section, so flipping `WRITING_LIVE` first would point
live pages at a dark library. Never flip `WRITING_LIVE` ahead of `LIBRARY_LIVE`.

### [CONTENT-ANALYTICS] · added Conv 058 · standing content-outcomes monitor (posts + articles/guides)
🔁 **Standing cadence — the GSC sweep (`[GOOGLE-SERVICES]`; next Conv 77) is the batch moment; captures are
driven by per-post dated markers (per-channel wall-clock horizons, operator-ruled Conv 059 — LinkedIn ~2wk /
X ~48h).** A content-outcomes pass: update each **due** post's / article's **Outcomes** + the rollup (`_cc/content-analytics.md`).
**Method + capture set:** `_cc/content-analytics.md`. Qualitative-first (CHANNELS "Measurement"); **likes/
reactions tracked as an early-phase readership proxy** (operator Conv 058 — a weak "was it read" signal,
revisit later). Data: GA4 + GSC (site content, linked Conv 035); LinkedIn/X native post analytics via Chrome
(operator session).
🛠️ **Tooling (Conv 061, `DEC-061-3`):** per-post `stats:` frontmatter block = the at-a-glance snapshot;
**`/r-post-stats`** renders per-channel `.html` tables into `.scratch/`; **`/r-post-stats-refresh`** re-reads
live numbers (Chrome) and writes the blocks. Cross-content pipeline view: **`/r-content-pipeline`** (`DEC-061-4`).
📌 **Piggybacked on the GSC cadence** — not separately surfaced at `/r-start`. If independent surfacing is
wanted later, add a cadence entry to the r-start mechanism (`DEC-035-4`).

### [WRITING-BUILDOUT] · promoted Conv 057 · build out real articles + re-enable the writing stream
🆕 **Now the GATING TASK for the combined library launch (operator, Conv 065).** No longer the "separate,
later" buildout it was at Conv 057: the operator will not launch the library until the first real article
is written, and at that point `LIBRARY_LIVE` + `WRITING_LIVE` flip **together** (see `[CONTENT-LIBRARY]`
launch gate). So writing the first article is the single thing standing between here and the combined launch.
🆕 **Conv 067:** the first article is the **r/K "offspring" piece** — ecology's r/K-selection as a lens for
building with AI, with **care** (the thing AI doesn't supply) decomposed into a **planning × steering 2×2**.
It now **co-gates the launch with the Planning guide** (`[GUIDE-PLANNING]`): both must be ready, all deploys
together (DEC at /r-end). Shaping in progress (take + outline, operator-led; Conv 067).
Deferred by the **guides-only launch** (`DEC-056-3`, shipped Conv 057): the site went live with the 3
cornerstone guides while the dated writing stream stays dark behind the **`WRITING_LIVE`** flag
(`consts.ts`, default `false`). Covers:
- **Write the first real article(s)** — a whole content effort (per `reference/CHANNELS.md` pillars;
  CC drafts → operator approves). 🔑 The first one triggers the combined launch.
- **Flip `WRITING_LIVE = true`** (`consts.ts`) — ⚠️ **reshaped by model A (Conv 064):** the `/writing/`
  **hub is retired** and there is **no footer "Writing" link**. So the flip now re-enables only: the
  "Latest writing" stream on `/guides/` and the per-article **`/writing/<slug>/` pages** (drops their
  `noindex`, adds them to the sitemap). Articles are **browsed via `/library/`**, not a dedicated hub.
- 🔴 **Launch sequencing (model A):** `LIBRARY_LIVE` must flip **with or before** `WRITING_LIVE` — live
  articles back-link to `/library` + carry a `/library` JSON-LD section, so flipping writing first would
  point live pages at a dark library.
- **`[BLOG-REDIRECT]`** — `/blog` 301s to `/guides/` and **stays there** under model A (the earlier
  "re-point to `/writing/`" option is dropped — no hub to point at).
🔴 Gated behind `WRITING_LIVE` (`consts.ts`). Origin: Conv 056 hopper, promoted Conv 057; reshaped Conv 064.

### [CASE-RECORD-SIGNOFF] · promoted Conv 014 · sign-off ✅ Conv 030 (row stays for the standing masking guard)
✅ Sign-off complete (operator + clients checked both `/record` artifacts, no changes).
🔴 **Standing masking guard (why the row stays) — current as of Conv 034 (`DEC-034-1`):** the AI-era
testimonials are **live** (`showAiTestimonials = true`; `DEC-029-5`). **Gabriel's** testimonial runs under a
deliberate **testimonial-only naming exception**: it names **Gabriel + the Center for Unity** — he gave a
real, signed-off quote and cleared being named. The exception reaches no further than the testimonial text;
everything else the mask protects still holds:
- the `translation-platform` **case** stays de-identified (`DEC-023-3`) — no client, no source text, no target language on it;
- **no case-study link** sits on the testimonial — nothing may bridge the named quote to the de-identified case;
- the **target language is never named** anywhere;
- `discover-jesus` / `discover-the-ub` are unchanged.
**Brian** (marketplace) is unconstrained. ✅ **Conv 059:** Brian's real, signed-off testimonial (founder of
**PeerLoop** = the `learning-marketplace` engagement) added as the **2nd AI-era testimonial**
(`testimonials.json` `brian-peerloop`; home + `/testimonials`). This is the **first public naming of PeerLoop**
on the site — permitted (Brian unconstrained + consented via a public recommendation); does not touch the
translation-platform mask. The `learning-marketplace` **case page stays de-identified** ("Peer-to-peer
learning marketplace") — no case link added. ✅ **Shipped to prod + staging Conv 059** (`3455d697` / `62386e89`); live. (Status reconciled Conv 062 — was stale "pending deploy".)
🔴 **Restore mechanism (if a real, signed-off testimonial later arrives):** add it to
`src/data/testimonials.json` and set `showAiTestimonials = true` in `index.astro` + `testimonials.astro`
to restore the suppressed sections + two-group lede (`DEC-029-5`); the masking guard above applies before
it renders. (Moved here Conv 032 from the retired `[SITE-GO-LIVE]` row.)
🔴 **Case → project mapping (lives here, never in the `fgw-26` site source):** `translation-platform` =
the translation-system/SPT engagement — client **The Center for Unity**, source text the **Urantia Book**
(the *same* client named publicly in the two Urantia cases, which is what the masking guard protects);
`learning-marketplace` = the **Peerloop** engagement.

### [SITE-TOOLS] · parked Conv 012
A dedicated tools page/surface — **parked.** The operator's summative tools statement already ships on
home (the "Tooling" section); a standalone page didn't earn its place ("not sure it will stand the test of
time; individual projects give a taste"). Seeded by the per-case **Built with** chips. Revisit only if a
fuller tools surface earns it.

### [SITE-TRAILING-SLASH-LINKS] · added Conv 037 · stop internal links bouncing through the trailing-slash 307
**Decision made Conv 037 (operator):** keep the **trailing-slash** URL form (the site is already built,
canonicalised, and GSC-indexed on it — the smaller ripple; `DEC` at /r-end) and fix the **internal links**,
which are written *without* slashes (`href="/about"`) while pages serve at `/about/`, so every direct nav
hits a 307 → `/about/`. Google says trailing-slash vs not is a consistency/taste call, neither better.
**Scope (enumerated Conv 037 — ~42 links / 13 files):**
- **33 static `href="/page"` literals** (+ `/`): `Footer.astro` ×8, `index.astro` ×5 (incl.
  `/testimonials#gabriel-rymberg` → `/testimonials/#…`), `history.astro` ×3, `testimonials.astro` ×3,
  `work/index.astro` ×3, `work/[slug].astro` ×3, `about.astro` ×2, `method.astro` ×2, `faq.astro` ×2,
  `phases.astro` ×1, `privacy.astro` ×1.
- **5 nav links** — `Nav.astro` `links` array (`/work` `/method` `/phases` `/about` `/contact`).
  ⚠️ **Re-count before doing (Conv 039):** the nav/footer changed — Nav dropped "Home" and added `/guides/`
  (already slashed); Footer added `/guides/` `/writing/` `/phases/` (already slashed) and the Guides/Writing
  links are flag-gated. The Conv-037 enumeration above predates this; re-derive the exact non-slashed-link
  list when this row is worked.
- **3 dynamic case links** — `/work/${id}`, `/work/${id}/record`, record→case back-link.
- **1 markdown cross-link** — `content/work/discover-the-ub.md` (`/work/discover-jesus`).
- **Leave alone:** assets (favicons, og-image), `mailto:`, external live URLs, auto-gen canonical, root `/`,
  `/llms.txt` (Conv 033 already slash-correct). `Nav.astro` `isCurrent` uses `startsWith` → stays correct.
- **After edits:** rebuild + prod redeploy + **verify by crawling internal links for any remaining 307s**.
- ⚠️ **Standing habit once done:** every *new* internal link must include the trailing slash (consider a
  lint rule / a link helper so it doesn't regress).
**Benefit is minor** (removes one ~tens-of-ms redirect hop on direct loads; ClientRouter already does many
navs client-side) — hence boarded, not rushed.

### [SITE-HSTS] · promoted Conv 033 · security hardening, low priority
The live apex sends no `Strict-Transport-Security` header. HSTS would close the window where an on-path
attacker (same network as the visitor) intercepts the *first* plain-HTTP request and SSL-strips it before
the HTTP→HTTPS redirect. (Promoted Conv 033 from the hopper.)
**Likelihood: low for this site.** Static marketing site — no login, no sessions, no accounts; the only
user data in motion is a contact-form name/email/message, already sent over HTTPS. The attack needs an
attacker already positioned as MITM on the visitor's network and only touches the unprotected first
request; browsers increasingly default to HTTPS-first. The gain is marginal hardening — HSTS's real value
is for authenticated / sensitive-transaction sites, which this is not.
🔴 **If enabled, do it deliberately (hard to reverse):** start with a short `max-age` (~1 day), **no**
`includeSubDomains` / `preload` initially, ramp up only once confident — a browser that has cached a long
`max-age` stays pinned to HTTPS for that whole window even if HTTPS later breaks, with no HTTP fallback.
Routes: Cloudflare dashboard → SSL/TLS → Edge Certificates → HSTS (operator action), or a worker response
header (code).

### [SITE-CSP] · promoted Conv 035 · Content-Security-Policy (security hardening)
Add a **hash-based** CSP (static site → hashes, not nonces) + `frame-ancestors` (keep `X-Frame-Options`
for old browsers). Roll out **report-only first**, then enforce. Closes most XSS + clickjacking. Set via
the Cloudflare Worker response headers — same home as `[SITE-HSTS]`, so likely do them together.
(Promoted Conv 035 from the web-2026 research hopper.)

### [SITE-STRUCTURED-DATA] · promoted Conv 035 · JSON-LD structured data (SEO + GEO)
Add/expand JSON-LD: `Person` / `Organization` / `WebSite` + per-project `CreativeWork` + breadcrumbs, via
`@graph` with cross-ref `@id`s; validate with Rich Results Test. 🔗 **Overlaps `[AGENT-PROFILE]`**
(`AGENT-DISCOVERABILITY.md` §9 — the public `Person` profile with geo/lang/tz) — likely merge or sequence
together. (Promoted Conv 035.)
📎 **Geography reconcile — ✅ done Conv 037:** `areaServed` updated to `["United States","Canada","Europe"]`
(`Layout.astro`), matching the Conv-037 "US, Canada and Europe" copy edits. (The broader JSON-LD expansion
above is still the open work.)
📎 **Content authorship carrier (Conv 041 policy, `DEC-041-2`):** content pieces are **byline-less
on-page** by decision, so the author signal is carried **here** — add `author` (`Person`, → `/about/`) to the
per-post `Article`/`CreativeWork` JSON-LD, plus `datePublished`/`dateModified` from the blog `pubDate`/
`updatedDate` fields (added Conv 041). This is the agreed home for attribution; don't add a visible byline.
✅ **Per-piece JSON-LD built Conv 043 (`DEC-043-3`):** `Article` (guides, undated) + `BlogPosting` (blog,
dated) + `BreadcrumbList` + `FAQPage` (Q&A **auto-extracted** from each page's `?`-ending H2s; a lead-in
answer that opens on a colon reads on to the next H2 so the lift is complete, with no reshaping of the
prose). Built as a reusable `components/ArticleJsonLd.astro` + `lib/articleJsonLd.ts`, emitted in the
detail-page `slot="head"`. `author`/`publisher` reuse the site `#fraser`/`#meristics` nodes by `@id`
(satisfies the carrier above). ✅ **Conv 062:** author `@id` `url` pointed at `/about/` (`Layout.astro:55`,
org `#meristics` keeps home) — build-verified, **dark pending deploy**. Live JSON-LD **fetch-validated** on
all 3 guides: `Article`+`BreadcrumbList`+`FAQPage`+`Person`+`ProfessionalService` all well-formed, FAQ
Q-counts 5/5/6, author/publisher wired by `@id` (`datePublished` absent by design — undated `Article`,
`DEC-043-3`). ✅ **Deployed Conv 062** (prod `2b73ab27` + staging) — author-url fix live. ✅ **Official
Google Rich Results Test run Conv 062** (Trust guide, representative — shared `ArticleJsonLd` + `Layout`
template covers all 3): **4 valid items, all eligible** (Articles ✓ · Breadcrumbs ✓ · Local businesses ✓ ·
Organization ✓), crawled OK. Non-critical: the `ProfessionalService`/LocalBusiness node (`#meristics`) is
missing 4 **optional** fields — `telephone`, `address`, `priceRange`, `image` (eligible regardless;
`address`/`telephone` may be deliberately unpublished — a decision, not an auto-fix). **Remaining:** the
broader site-wide expansion (`WebSite`, per-project `CreativeWork`); optionally add `image`/`priceRange` to
`#meristics`.

### [GUIDE-PLANNING] · promoted Conv 046 · write the PLANNING guide (folds in the need/discovery gap)
A new cornerstone-style guide (promoted from the hopper Conv 046; origin: Conv 044 need/mean split
`DEC-044-1` + Conv 045 planning fold-in `DEC-045-3`). **Thesis:** you can't fully pre-specify complex
custom software up front — the AI fills the gaps on its own, so plan *good-enough* (outcomes + solid
starting points, not a perfect PRD), then steer. **Discovery-gap strand:** you can't pre-specify what
you'll actually use; it stays partly unvoiced even to you and surfaces as you build and react ("no, not
that") — the skill is **recognition, not articulation**. **Seeds** already in the Steering draft (the
notebook, "sits wrong with you") belong here. Steering **foreshadows** it (the "Don't I just need a
better plan?" section, `DEC-045-3`). 🔗 **On ship:** wire the forward-link from Steering's planning
paragraph to this guide.
🆕 **Conv 067 (operator): now a LAUNCH GATE** — promoted from "someday." The r/K first article
(`[WRITING-BUILDOUT]`) makes Planning a **co-equal pillar with Steering**, so the Planning cornerstone must be
**live at the combined launch** or the article's planning forward-link dead-ends. Nothing pending deploys
until Planning AND the first article are both ready; all ships together (DEC at /r-end). Also wire the r/K
article's planning-axis link to this guide on ship. (Supersedes the stale `[SITE-CONTENT-HOME]` /
`[PROD-DEPLOY-BAN]` gating note — both retired.)

### [PILLAR-ROADMAP] · promoted Conv 047 · the evergreen guide-pillar pipeline (guide = pillar, `DEC-047-6`)
The pipeline of cornerstone **guide-pillars** beyond the first three (Trusting ✅ dossier, Steering ✅
dossier (graduated Conv 048), Deciding ⬜). Each new guide **IS a pillar**: extend `pillars.ts` (`Pillar` enum +
`PILLAR_META` label / blurb / order / **colour**) + a `/guides/` hub slot, then run create→image→finalize
(`/r-content` scaffolds the dossier).
🔤 **Pillar labels are gerunds** (operator, Conv 047 — matches Trusting / Steering / Deciding; the label is
the user-facing gerund, the internal `pillars.ts` key stays a short slug).
**Pipeline (Conv 047):**
- **Planning** — already a row, `[GUIDE-PLANNING]` (need / discovery + planning gap).
- **Documenting** — keeping track of what you did, why you did it, what you learned; tasks and processing.
- **Creating Skills** — writing them, using them, extending them.
- **Creating Subagents** — when to use them.
- **Testing** — scope TBD.
- **Reviewing** — when a project gets big enough that you can't remember how it all works.
- **Rewriting** — knowing when to rewrite what you've already built.
Each gets a **colour** (feeds `[PILLAR-DIAGRAM]`). Promote a topic to its own active row (via `/r-content`)
as it's started. All dark/draft → flip gating + `[PROD-DEPLOY-BAN]`.
🎨 **Pillar-colour system built Conv 051 (`DEC-051-2`):** muted full-spectrum categorical colours, each a
`--pillar-<key>` fill token + `--pillar-<key>-strong` text-safe variant (light-dark pairs) exposed via
`PILLAR_META.color`/`.colorStrong`; validated for colourblind-separation (dataviz). **First 3 live**
(trust terracotta / steering teal / deciding plum). Each new pillar adds its own validated pair as it ships.

### [PILLAR-DIAGRAM] · promoted Conv 047 · interactive pillar map (coloured circles + hoverable connections)
An interactive diagram of the pillar set that shows a user how the pillars relate: coloured **circles =
pillars**, clickable → the pillar's guide; **lines = interrelations**, hoverable to reveal how the two
pillars connect. **Needs:** (1) ✅ **a colour per pillar — done for the 3 live pillars Conv 051**
(`DEC-051-2`; the diagram reuses `PILLAR_META.color` → `--pillar-<key>`, already validated both themes);
later pillars add theirs as they ship; (2) the **pairwise "how they relate"
content** — a one-line connection per linked pair (a content task); (3) the **interactive build** — inline
SVG + JS (clickable circles, hoverable lines), on the `/guides/` hub or a dedicated page, legible in both
themes. Operator-planned; benefits from the pillar colours being set first.
✅ **v1 static figure shipped Conv 058** — the `/guides/` hub hero carries a static, theme-aware inline-SVG
triangle (three pillar-coloured circles + connectors, inside knockout labels, AA both themes). The
**interactive** build (clickable circles → guides, hoverable relation lines) is the remaining work.

### [CONTENT-ART] · promoted Conv 042 · guide/article illustration programme
🎨 **Approach settled Conv 042** (full reasoning + recipes: `_cc/content-art-and-copyright.md`): per-guide/
article imagery from **public-domain natural-history line engravings** (not photos, not AI — a naturalist's
plate already does the diagnostic interpretation that tracing a photo can't), cleaned as a raster engraving,
a **square detail tile** in-page + a **full-plate colophon** at the foot (species name + PD credit). No
light/dark theming (fixed background). O'Reilly is loose inspiration only — a trade-dress watch-item
(software + woodcut animals is their niche); copyright is clean (same PD well, the original plate not their
redraw).
🏗️ **Built Conv 042:** the `images` content collection + central Zod schema (co-located `provenance.json`
per `src/content/images/<id>/`, one source → many kept treatments, folder = id); first image
**`conus-marmoreus-lister`** (Lister *Conus marmoreus*, PD) with `square` + `colophon` treatments + source;
`guides` schema `image` ref; **Trust guide wired + rendering** (verified in dev). Storage = single-repo
co-located (`DEC-042-2`; rejected the docs/site split — cross-repo duplication outweighs a leaner build).
🔜 **Remaining:** image for the **Deciding** guide (Steering ✅ `stella-marina-linck` Conv 047 — its square
tile now also marks the Steering `/guides/` hub card, Conv 048); articles as they land; more
treatments/alternates as chosen; operator selects further subjects (own PD photos possible later). Part of
what the `[SITE-CONTENT-HOME]` flip counts as "finalized".

### [IMAGE-PROVENANCE] · promoted Conv 042 · provenance + treatment + usage for ALL site images
🏗️ **Foundation built Conv 042** — the `images` content collection + central Zod schema (co-located
`provenance.json` per `src/content/images/<id>/`; see `[CONTENT-ART]` + `_cc/content-art-and-copyright.md`).
This row extends it site-wide.
🎯 **Goal:** *every* image on the site carries provenance + treatment history — not only the new guide/
article art but existing assets (work-case mockups/screenshots, diagrams, og-image, headshot, etc.).
🔧 **Three needs:**
- **A trigger / guard** so the ledger can't silently fall behind. Today it's manual discipline; the schema
  validates *structure* but nothing fails the build when an image asset has **no** provenance entry. Want a
  check (build step / pre-commit / `/r-end`) that flags any image not accounted for in a provenance record.
- **Backfill** existing site images into the model (one-time audit + entries).
- **Usage cross-reference** — a reliable way to know *where each image is used* (which pages). The per-
  treatment `usedOn` field is a manual start (drifts); better to derive/validate usage from content at
  build. Decide: hand-maintained `usedOn` vs a generated image→page map.
🔭 Design-heavy; sequence after the `[CONTENT-ART]` images are flowing.

### [SITE-CONSENT] · promoted Conv 035 · GA4 analytics consent decision (privacy/legal)
GA4 sets cookies → EU visitors likely need consent (cookieless ≠ consent-free; fingerprinting is the weak
point). Decide: a consent gate vs. switching to a genuinely cookieless analytics. A load-bearing
privacy/legal call, not a quick fix. (Promoted Conv 035.)

### [EMAIL-AUTH] · promoted Conv 036 · DMARC/SPF hardening (deliverability + anti-spoof)
Email auth is partially set up: DKIM `resend._domainkey` verified ✓ (Conv 035), but **DMARC is `p=none`**
(monitor-only — spoofed mail is neither quarantined nor rejected) and there is **no apex SPF** TXT record.
Raise DMARC to at least `p=quarantine` and add/confirm SPF. 🔴 **Deliverability-sensitive, do it
deliberately (hard to reverse cleanly):** verify Resend's SPF/DKIM alignment *first* — tightening DMARC
before SPF+DKIM align on the From domain can start bouncing legitimate mail. A Cloudflare DNS change.
(Promoted Conv 036 from the hopper; verified Conv 035.)

### [SECURITY-TXT-RENEW] · promoted Conv 036 · renew security.txt Expires before 2027-11-08
`public/.well-known/security.txt` in fgw-26 (RFC 9116) carries `Expires: 2027-11-08`. **Not actionable
now** — the file stays valid until that date, at which point it flips to invalid (compliant scanners then
ignore the disclosure contact). No decay in between; it's a dated reminder, not live work. **Do before the
date:** bump `Expires` further out (and re-confirm the contact). (Promoted Conv 036 from the hopper.)

### [AGENT-INITIATIVE] · added Conv 045 · standing agent-discoverability action plan — re-weighed each `[AGENT-DISCOVERY-WATCH]`; act-point ~Conv 75–85
🧭 **Standing row (`[operator, Conv 055]`):** the living action plan for the agent-discoverability
initiative, **refreshed every `[AGENT-DISCOVERY-WATCH]`** (not a one-shot deferral). Each watch reconciles
its findings into this row; the full per-watch assessment ledger lives in `AGENT-DISCOVERABILITY.md` §10.
**Act-point ~20–30 convs out (~Conv 75–85, operator Conv 055)** — until then we hold and keep the read current.
🔁 **Conv 065 re-weigh (held — not acting yet):** a quiet watch, **no tier changes.** Gates still hold
(`[PROD-DEPLOY-BAN]` binds; Deciding → flip stays the priority; act-point ~Conv 75–85). The only sharpened
delta: the **Tier 3 manifest re-pin** got *more* clearly right — the manifest layer diverged **further**
(AgentCard added Linux-Foundation backing; `ai-agent.json` now a confirmed also-ran, no adoption count, no
standards track), so the re-pin is the one move whose evidence strengthened. Full read: §10 Conv-065.
🔁 **Conv 055 re-weigh (held — not acting yet):** gates unchanged (`[PROD-DEPLOY-BAN]` binds; Deciding → flip
stays the priority). When acting begins, the live candidates are the **Tier 1 keystone
`[DATA-PRIVATE-SCHEMA]`** (internal `src/data` refactor, ban-independent, prerequisite for everything
agent-facing) and the **Tier 3 manifest re-pin** (below). Build-now-ship-later vs blocked split: §10
Conv-055 assessment.
🔴 **Open caveat — the manifest bet is the losing horse (gap WIDENED at Conv 065):** A2A **AgentCard**
(`/.well-known/agent-card.json`, signed cards v1.0, now Linux-Foundation-donated) keeps pulling ahead while
**`ai-agent.json` has faded to a confirmed also-ran** (Conv-065 watch: no adoption count, no W3C/IETF
track). Our L1 commitment to `ai-agent.json` (`AGENT-DISCOVERABILITY.md` §2/§5/§9) stays on-record as our
stated bet **until re-pinned** — it must not be inherited silently into any `[AGENT-PROFILE]` work.
Re-pinning is a ban-free docs edit, held per the act-horizon above.
✅ **Conv 045 (origin):** first watch + assessment (`DEC-045-1`); operator decided **start nothing now**;
candidate rows in §9, dispositions in §10. Next re-weigh: the **Conv 75** watch.

## ⏸️ Parked

### [HOW-I-WORK-PAGE] · promoted Conv 069 · put Fraser's "how I work" statement on the site
💡 **Idea (operator, Conv 069).** Fraser's reusable, client-augmented working-method statement (time
blocks · mini-goals · weekly cadence · experimental priority-flexibility · transparent billing) — his
voice Sample 7 — is worth a place on the site, likely referenced from `/work`. Design questions to settle
when picked up:
- **Form:** reduced vs full. 🔴 Omit specific rates — publishing them anchors pricing + kills negotiating room.
- **Re-voice:** written 1:1 ("you and I"); recast for an unseen public reader (no partner on the other end).
- **Placement:** new page? a Method/Phases addendum? a `/work` link? Overlaps existing Method/Phases — avoid duplication.
- **Effect:** good GEO (a clean, answerable "engagement model"); keep it in the site voice.
Source: `_cc/voice-samples.md` Sample 7. (Promoted from the Conv-069 hopper.)

---

## ✅ Completed (tags — full records in commits / `DECISIONS.md` / `docs/convs/`)

- **Conv 072:** **`[WRITING-herring-or-whale]` colophon gallery completed + inline totem portraits + thumbnail + turtle→tortoise (dark).** Built the 3 missing `images` entries (herring `clupea-harengus-bloch`, tortoise `testudo-elephantopus-mutzel`, whale `physeter-macrocephalus-anderson`) + replaced the rabbit's provisional full plate with the operator's composed crop (`colophon-duotone-v2.jpg`); all 4 animals now real + browser-verified. **Whale** = Anderson 1746 cachalot (replaced the eyeless Lacépède); **tortoise** = elephant/Galápagos giant tortoise (replaced the pink-cast Iconographia sea turtle) + article prose turtle→tortoise. **Thumbnail** = herring. **4 squares added inline + static** in "Four totems" (foot colophon modal gallery unchanged). `COLOPHON.md` dev-cache note strengthened (path-keyed; rename to bust). `DEC-072-1..5`. (The `[WRITING-herring-or-whale]` row stays open — article not yet through the `GUIDE-REVIEW` checklist.)
- **Conv 071:** **Article colophon lightbox scaffolded (dark) + `[WRITING-herring-or-whale]` header rework.**
  New `ArticleColophon.astro` (square teaser tiles → native-`<dialog>` modal: full plate in natural aspect +
  provenance moved into the modal), blog schema gained `subtitle` / `relatedGuides` / `colophon`, wired into
  `writing/[slug].astro`; first `images` entry `lepus-cuniculus-schreber` (real rabbit square + PROVISIONAL full
  plate pending the operator's cut-out). **Article front-matter:** subtitle as an eyebrow deck ("An unusual angle
  on building software with AI"); cross-cutting **Related guides** mini-cards (date-only header, no single pillar;
  silver `--bar-article` lede identity-bar mirroring the guide pillar stripe); TL;DR moved top→closing "In Summary"
  before the CTA. Rabbit source = **Schreber CCXXXVI.A** engraving (over the Iconographia litho, Buffon scene, Bewick
  hare). New `_cc/colophon-image-candidates.md` finds-log + a COLOPHON rule to log every PD image found. Typecheck
  clean, browser-verified both ends. `DEC-071-1..5`.
- **Conv 066:** **`[LIBRARY-CARDS]` + `[HOME-LATEST]` built (dark).** **Card redesign:** a small-card `Card`
  variant (10rem floor), rotated left-edge **type-labels** (GUIDE/ARTICLE/LINKEDIN/X) in the 24px rail + per-
  type **bars** (pillar / silver / white+keyline), **image-optional** thumbnails (square treatment, guides
  only today), responsive `/library` grid 1→2→3→4; `/guides` hub large cards gained "GUIDE" (triptych intact).
  **Home "Latest" section** ("Fresh from the library", gated `LIBRARY_LIVE||DEV`) + the **`/r-home-latest`**
  skill (operator-curated 2-item selection → `src/data/home-latest.json`, never auto-recomputed) + a **shared
  `ContentCard` / `lib/contentCard.ts`** (library refactored onto it; 6 cards re-verified). White post-bar
  accepted as-is (label carries the type); `/guides` teaser dropped → home. All dark (combined-launch payload);
  typecheck+build clean, Chrome-verified both themes. `DEC-066-1..2`. (Also fixed a 👉👉👉/A-B-guard gap noted
  by the operator; the hook keys off the anchor so an anchorless "or" question slips it — offered to patch.)
- **Conv 065:** **Agent-discovery watch** (Conv-065 snapshot + §10 assessment; disposition held, next watch
  Conv 75). **Content-schema unification** — unified guides/blog/posts on a shared `contentBase` (two-tier
  `shortDescription`/`longDescription` + SEO `snippet`, `images`-ref `image`, `tags`; posts `pillar`→`tags`;
  blog `heroImage` coexists; guide=tangible / pillar=conceptual encoded in the schema), migrated 6 content
  files + 5 consumer pages, shipped **dark** (typecheck+build clean, render-verified in dev; `cc4b5e0`).
  **Launch-gate VOICE review complete** — all provisional `/library` copy ruled; lede + meta revised to
  "guide, article, and social post"; 3 guide `shortDescription`s + 2 post `tags` approved. **Library launch
  re-gated on the FIRST BLOG ARTICLE** → one combined library+writing launch (`[WRITING-BUILDOUT]` now the
  gating task). Promoted **`[LIBRARY-CARDS]`** (next-conv card redesign) + **`[LIBRARY-BROWSE]`** (pagination/
  search/date-sort/tags), split from the library build-out. `reference/POST-REVIEW.md` field map corrected to
  the new schema. `DEC-065-1..3`.
- **Conv 064:** **`[CONTENT-LIBRARY]` build complete (steps 3–4) + content model A.** **Step 3:** the
  `/library/` faceted index — facets only (operator option B; live search deferred, `data-search` hook
  seeded), browser-verified. Sitemap excludes `/library` + `/posts` while dark (closed a latent step-2
  `/posts` gap). **Step 4:** the dossier→site graduate step wired into `reference/POST-REVIEW.md` (+ a
  pinned CHANNEL-ANCHOR exception — a pinned channel-starter is not graduated). **Model A:** header = Guides
  only (Library dropped — header breakpoint-tight + sticky-title); footer = Guides + Library (Writing
  retired); `/guides`↔`/library` cross-linked; `/writing` **hub** retired (per-article URLs kept, back-link
  + JSON-LD section + "Latest writing" re-pointed to `/library`); `/guides` eyebrow "Writing"→"Guides" (one
  prod-visible change). **Graduated** `x-judgement-throughline` (X) to the library. **Lint hygiene:**
  `eslint.config.js` → `defineConfig` (cleared `ts(6387)`). **Process:** Chrome-bridge = blocker rule
  (CLAUDE.md). `DEC-064-1..3`. Build done; the `LIBRARY_LIVE` launch (VOICE review + flip) remains.
- **Conv 063:** **GA4 bot-traffic exclusion + POSSE build steps 1–2.** Diagnosed the first post-launch GA4
  performance report (Nov 5 – Dec 2): headline %s a near-zero-baseline artifact; page-VIEW counts polluted
  (~850 of 1,303 views from a few client-IDs) while Active Users (178) + Engaged sessions are sound.
  Fingerprinted the pollution (GA4 City dim) to the operator's own **Hamilton** traffic; **built + activated**
  a GA4 internal-traffic exclusion (IPv4 `home-IPv4/32` + IPv6 `/64`) — future data clean, non-retroactive
  — and folded a standing GA4 review into the `[GOOGLE-SERVICES]` sweep (`DEC-063-1`). **POSSE
  `[CONTENT-LIBRARY]` build (steps 1–2):** `posts` collection + schema + `LIBRARY_LIVE` dark flag;
  `/posts/[slug].astro` per-post page (self-canonical, noindex by channel + dark gate, syndication pointer,
  `links_out`-gated); relations as loose slug strings, not `reference()` (`DEC-063-3`); seeded + **render-verified**
  `guides-launch`. Migrated deprecated `z.string().url()`→`z.url()`. `👉👉👉` anchor-drop watch (`DEC-063-2`,
  carried). `fgw-26-docs` `b8028dc` + `fgw-26` `ce1409e` (+ this close).
- **Conv 062:** **Content-pipeline wiring + POSSE design + 3 live site fixes.** Wired `/r-post`+`/r-content`
  to the pipeline model (`DEC-062-1`: full frontmatter at creation, `stats:` filled at publish, single-source
  backlog) and made the guide/article dossier born at `/r-content` (`DEC-062-2`, Option A). Designed the
  **on-site content library (POSSE)** D1–D5 (`DEC-062-3`; `[CONTENT-LIBRARY]` row, build remaining).
  **Shipped to prod + staging:** `[SITE-WCAG22]` **done** — 2.2 deltas 2.5.7/2.4.11/2.5.8 all pass
  (target-size hardened; `2b73ab27`); JSON-LD author `url`→`/about/` + **Rich Results Test** (4 valid items,
  all eligible) under `[SITE-STRUCTURED-DATA]`; guide-title **"Writing"→"Guides"** (`2db9f356`). Reconciled
  stale `[CASE-RECORD-SIGNOFF]` status. Process: auto-mode-denial rule (`DEC-062-4` — ask to toggle off, then
  retry) and **reverted** the Conv-062 `check-promises` backtick fix (noise > signal). Commits + this close.
- **Conv 061:** **Social-analytics tooling + content-pipeline model + a GSC artifact stifled.** Built the
  **post-stats reporting system** (`DEC-061-3`): a `stats:` snapshot per post dossier + **`/r-post-stats`**
  (per-channel `.html` reports into `.scratch/`, 2-rows-per-post striped by pair) + **`/r-post-stats-refresh`**
  (re-reads live X/LinkedIn numbers via Chrome); ran it live (LinkedIn 72 impr / 41 reached; X 37 views). Stood
  up the **content pipeline** (`DEC-061-4`): tracks (`x`/`linkedin`/`guide`/`article`) × states (`backlog → …
  → settled`), **`/r-content-pipeline`** (read-only merged view), ideas backlog restructured (🧩 Unshaped
  intake + per-track ordered; ideas shaped jointly, never auto-assigned), guide dossiers gained frontmatter,
  posts gained `type`/`track`; **r/K** idea captured (unshaped). **GSC out-of-cadence sweep** (4xx-email
  trigger, `DEC-061-2`): `/api/contact` 405 artifact stifled via `robots.txt` `Disallow: /api/` (deployed prod
  `acfc013c` + staging; GSC Validate Fix started); `/guides/` + Trust guide verified **indexed** (Conv-59 push
  took). Fixed `check-promises.sh` Trigger 2 false-fire (`DEC-061-1`). **Next build (carried):** on-site
  type-filtered content library (POSSE).
- **Conv 060:** **🐳 First X-native post LIVE** (`x-judgement-throughline`, @frasergorrie 2026-11-26) — the
  40-years **Judgement thread**: expertise is ephemeral, the lasting skill is knowing *when* to switch tools,
  then learn fast (🐳 mark, no link/image). **First post under the new X content model + cadence** (X
  originates its own content from the Judgement thread; ~monthly now, biweekly the goal — echo model retired;
  `CHANNELS.md` §X). Full `POST-REVIEW` pass clean (zero em-dashes). Also Conv 060: **British/Canadian
  spelling** rule + **readable `.scratch` copy-from draft** process + **marine-biology branding** (🐳 mark;
  engravings = site carrier, not X media — tested via a mock). Record:
  `docs/content/posts/x-judgement-throughline.md`; outcomes due ~2026-11-28. [post](https://x.com/frasergorrie/status/2125971418726740081).
- **Conv 059:** **Brian/PeerLoop testimonial LIVE + `/guides/` title fix + GSC sweep & submit-skill.**
  **Shipped to prod + staging** (`3455d697` / `62386e89`): Brian's signed-off testimonial as the **2nd AI-era
  testimonial** (home + `/testimonials`; **first public naming of PeerLoop**; `learning-marketplace` case
  stays de-identified), `/guides/` hub `<title>`/og:title fixed **"Writing"→"Guides"**, testimonial country
  attributions standardized to comma-form, and a headline-grid breakpoint (AI-era testimonials single-column
  <768px). **GSC Conv-59 sweep:** health clean, **8/22 submitted pages indexed** (was 3); the Conv-44
  request-indexing push **verified took** (all 5 crawled+indexed); resubmitted the sitemap + Request-indexed
  the 4 guide URLs + `/faq/` + `/history/`. Built **`[GSC-SUBMIT-SKILL]`** (`/r-submit-page-to-gsc`, manual;
  row retired here). **Content-analytics:** per-channel wall-clock **tracking horizon** (LinkedIn ~2wk /
  X ~48h) + dated capture-due markers, wired into `POST-REVIEW`. **Fixed** the `/r-start` resume-cadence bug
  (it nearly hid the due GSC check). Resumed from a dead Conv-059 session. 2 hopper items carried
  (home+testimonials GSC submit; X-post + posting rhythm).

- **Conv 058:** **🚀 Launch lead post LIVE on LinkedIn** (`guides-launch`, cross-pillar; 2026-11-23; share
  card = the pillar triangle) + the social-post **rigor machinery** (`POST-CREATE`/`POST-REVIEW`/`r-post` +
  `content-backlog`), the **content-analytics** process (`[CONTENT-ANALYTICS]`, likes-as-early-proxy), the
  `/guides/` **pillar triangle** (og:image + on-page `[PILLAR-DIAGRAM]` v1, deployed `00ab7d50`), and the
  **funnel→website-only + one-link + no-video** conventions. CC drove the post via the Chrome bridge
  (standing authorization). Post dossier: `docs/content/posts/guides-launch.md`. (Full record: commits + DECs at /r-end.)

- **Conv 057:** **🚀 Guides-only content home LIVE on frasergorrie.com** (Version `b8abe635`;
  `[SITE-CONTENT-HOME]` retired, `[BLOG-REDIRECT]` + `[PROD-DEPLOY-BAN]` resolved). Split
  `CONTENT_HOME_LIVE` into two switches — flipped `CONTENT_HOME_LIVE = true` (the 3 cornerstone guides go
  live) and added `WRITING_LIVE = false` so the dated writing stream stays dark (hub stream suppressed,
  `/writing/` + slugs `noindex`/off-sitemap/off-footer); flipped the 3 guides to `draft:false` so prod
  generates them (hub + 3 slug pages, indexable, in sitemap). `/blog` → `/guides/` 301 (`DEC-056-3` lean).
  Added the FAQ `/guides/` on-ramp. Amended + lifted `[PROD-DEPLOY-BAN]` (dropped the "first blog page"
  clause for guides-only; `PROD_DEPLOY_BANNED=false`). `npm run verify` passed; every output + live check
  confirmed. `[WRITING-BUILDOUT]` promoted (real articles + `WRITING_LIVE` flip). 2 hopper items done
  (ban reconcile, FAQ on-ramp), 1 dropped (GUIDE-PLANNING fwd-link), 1 promoted (WRITING-BUILDOUT).
- **Conv 056:** **`[GUIDE-DECIDING]` graduated (3rd cornerstone) + `[DOSSIER-FORMAT]` codified.** Deciding
  finalize: step 11 (rendered read — operator declared guide + glossary perfect; §5 markers kept), step 13
  (**Bloch *Esox lucius* pike** colophon — sourced + viewed + duotone-treated + wired, the first
  hand-coloured plate in the set), step 15 (**3-cornerstone cross-link mesh** + Trust/Steering retrofit),
  step 16 (masking, clean), step 17 (**declared final**, matrix wording + card opener finalized, all
  `✎` markers stripped, **graduated** → `docs/content/build-it-yourself-or-bring-someone-in.md`, row
  retired). `[DOSSIER-FORMAT]`: 8-section graduated-dossier template codified into `GUIDE-REVIEW` step 17
  + `r-content`; pipeline learnings folded into `COLOPHON.md` + step 15. Also: 2 hopper-ruling fixes
  (`check-ab-options` quoting, `r-start` Step 6 two-A/B) + a CLAUDE.md `check-promises` parallel mention.
  Deciding held dark pending the guides-only flip (`CONTENT_HOME_LIVE` + `[PROD-DEPLOY-BAN]`).
- **Conv 055:** **Deciding finalize steps 4–14 (minus 11/13) + agent-discovery watch + a no-op-promise
  Stop hook** (content + process; `[GUIDE-DECIDING]` stays open). Deciding: glossary confirmed (4);
  headings (5) — **§6 reseated via a whole-section rewrite** (reframed off keep/rebuild/hand-off, which
  fought straw→tin→steel, to *push on / start over / get help* on a stalled risky part; heading "When my
  build stalls, do I push on, start over, or get help?"), #5 → "…learn the hard part myself…", #1/#3/#6
  left (context/bookend); entity over-seeding trim **5→3** (6); conjunction leave (7); metaphor audit +
  "Grinding"→"Pushing harder" (8); pull quote at the §6→§7 seam — "Bringing someone in doesn't replace
  your learning; it accelerates it" (10); **em-dashes recast to zero** (12); card opener reworked +
  snippet "leans on"→"relies on" (14). Still `draft:true`/dark. **[AGENT-DISCOVERY-WATCH]** ran (Conv-055
  landscape snapshot; three-part output codified; **[AGENT-INITIATIVE]** reframed into the standing
  re-weighed-each-watch action plan, **held**; act-point ~Conv 75–85). **check-promises.sh** no-op-promise
  Stop hook built, tested (14 cases), registered (`DEC-055-1`, `DEC-055-2`). 4 commits + this close; hopper
  2 carried.
- **Conv 054:** **Deciding redline finished (step 1) + new §7 + review-process additions** (content +
  process; `[GUIDE-DECIDING]` stays open). Block-by-block redline completed **P1→P32**: added **§7 "Can I
  really learn enough on my own when I reach my limit?"** (the self-path arm, loose-bound to `/phases/`; P16
  trimmed to hand off), reworked §5 (P17 → "Which phase of building with AI am I in?", P18 phases +
  unembraced-straw-man, P19 merged, P22 straw/tin/steel bridge + places→phases), bound **"the test"** to §4
  (P9), rewrote the §8 close ("then I'm happy", solid software). Finalize **step 2 (it-pass, clean bar P15)**
  + **step 3 (anecdote — dropped: self-serving at the CTA)** done. **Process:** two new `GUIDE-REVIEW` steps —
  **9 signature-phrase / AI-tell audit** (`DEC-054-2`, + the `VOICE.md` alternatives mechanism; applied:
  leans on→relies on, stand behind 4→1) and **15 cross-linking** (`DEC-054-3`, folds the 3-cornerstone
  interlink + the one-time Trust/Steering retrofit); the **markup-stripping rule** → step 1 (`DEC-054-1`).
  Hopper cleared (6 ruled). Two commits + this close.
- **Conv 053:** **Deciding §1–§4 redline + the §4 decision-matrix figure** (content; `[GUIDE-DECIDING]`
  stays open). Block-by-block redline of the second draft: Short answer ("as much of it yourself as you can
  stand behind"), home-repair para, the empowerment beat, **§3 reworked off the floor/ceiling metaphor** into
  plain entry-barrier framing + a **new "your reach keeps growing" paragraph** (growth throughline, §3 node),
  **§4 retitled** doubt-framed + entity-seated ("How do I find the parts of my AI-built software I'm unsure
  of?"), §4 lead-in recast with Understanding/Risk bullets. **Matrix** (`DEC-053-2`): the §4 2×2 rebuilt from
  a markdown table into a standalone styled-HTML **business figure** — `--font-sans`, green/red stop-go cells
  with coloured verdicts, named axes (Understanding × Risk), two-line scenario+question title, equal rows,
  theme-adaptive; built + screenshotted both themes (`.scratch/deciding-matrix-v6-light.jpg`). **Process:**
  heading FAQ/GEO-liftability scrutiny folded into `GUIDE-REVIEW` step 5 (`DEC-053-1`). Hopper: 1 carried
  (interlink).
- **Conv 052:** **Deciding guide — points round-trip + second draft** (content; `[GUIDE-DECIDING]` stays
  open). Operator's augmentation pass through `deciding-points.txt` (P2 capacity drop, P3 naive framing, P5
  pure-gold + candor relocation, P8 lead-in, P18 sharpening, P22 heading → "What do I keep, rebuild, or hand
  off?", P23 third option, P24 rewrite) + CC's four arc reinforcements; **second draft written** (whole-draft
  pass, build-clean, dark; GUIDE-CREATE step 6c) → awaiting operator whole-piece read. Title + SEO/GEO snippet
  reworked (title read as a before-you-start fork; snippet presupposed help). **Site/design:** sticky-together
  guide aside — image + glossary pin as one unit, `display:contents` on mobile (`DEC-052-2`); **colophon year**
  added to the image `source` schema + caption (`DEC-052-3`). **Process:** lint-hopper rule (`DEC-052-1`) + the
  one pre-existing eslint error fixed; the points round-trip is a breadcrumb/intent layer, not prose
  (`DEC-052-4`). Hopper: 1 done (lint), 1 carried (interlink).
- **Conv 051:** **Pillar identity colours + cornerstone card/guide-page colour UI** (no content-guide row
  shipped; design + process). **Colour system** (`DEC-051-2`): muted full-spectrum categorical colours
  (trust terracotta / steering teal / deciding plum), `--pillar-*` fill + `--pillar-*-strong` text tokens
  (light-dark pairs), `PILLAR_META.color`/`.colorStrong`, validated via dataviz both themes — closes the
  `[GUIDE-DECIDING]` Slot/colour item + advances `[PILLAR-ROADMAP]`/`[PILLAR-DIAGRAM]`. **Hub card**
  (`DEC-051-3`): 12px pillar left stripe (inset), stack breakpoint `sm`→`lg` (3-up ≥1024), art tile 2×
  (128px) below 1024 with the description wrapping in a left gutter, tile dropped to `bottom-4`. **Guide
  page** (`DEC-051-4`): 12px pillar bar beside the lede (the bold colour hit) + pillar-coloured eyebrow
  label; the subtle eyebrow-rule approach rejected. **Process:** retired `raised`/`flagged` from the
  go-list (`DEC-051-1`; `check-routing.sh` + CLAUDE.md, now 5 forms); reworked
  `/r-start` so carried findings are ruled one at a time, de-bundled from Step 6 (`DEC-051-5`). All site
  work dark behind the content-home flip + `[PROD-DEPLOY-BAN]`. Hopper: 1 done (r-start fix), 1 carried.
- **Conv 050:** **`/rfe` force-end verified + content-process method extended** (no board row shipped; recovery
  + process). Confirmed the Conv-049 `/rfe` force-end worked **end-to-end** (clean `/r-start`, no HALT, no
  work lost, conv history saved + jsonl drained clean, pushed clean); paid its deferred debt — distilled the
  Conv-049 decisions (`DEC-049-1..4`) + regenerated the digest; corrected the handoff's false "Deciding
  untouched" (the arc-A whole-draft rewrite `31ae6a9` was committed Conv 049). **GSC cadence** every-3 →
  **every-9** (`DEC-050-1`; Conv-50 check skipped, next Conv 59). **Content creation** gained **step 5
  coordinate view** + **step 6 point-form augmentation round-trip** (`DEC-050-2`): CC distills each paragraph
  faithfully → operator augments the bits (unbracketed; CC's own go in `[brackets]`) → CC writes the second
  draft; `*-view.txt` / `*-points.txt` conventions. Deciding is first through it — `deciding-view.txt` +
  faithful `deciding-points.txt` done, awaiting operator augmentation → second draft. Hopper: 1 done, 1 carried.
- **Conv 048:** **Steering guide finalized + graduated** — `[GUIDE-STEERING]` row retired. Ran the full
  `GUIDE-REVIEW` finalize pass (steps 2–15): default "it" = the AI (P20/P24 edits); P8 forty-years aside
  added; glossary/headings/entity/conjunctions clean; metaphor audit kept all (P29-S3 sense-vs-choose pair);
  pull-quote confirmed at P17; rendered-read fixes (P24 confident-nonsense inversion, P25 corner/rewrite);
  zero em-dashes; snippet reworked to seat "AI-built software"; **P31 masking-generalized** (dropped the
  video/screen-sharing + session recording/replay that sat adjacent to the learning-marketplace/Peerloop
  case); `✎` markers stripped; **declared final**. **Graduated** to
  `docs/content/steer-ai-to-build-what-you-mean.md` under a **richer dossier format** (per-step finalize
  record + piece-decision home; `DEC` at /r-end). Still dark behind the content-home flip +
  `[PROD-DEPLOY-BAN]`.
- **Conv 047:** **Content-piece lifecycle built + Steering closing redline & image** (plus routing-guard
  rework + drain fix). **Tooling:** `/r-end` dialogue-drain scoped so one conv's turns can't bleed into the
  next (`DEC-047-1`); **routing guard reworked** to a go-list review-signal + lapse-catcher hook (`DEC-047-2`
  — 9 `-ing`/`-ed` trigger words, the `🔎 Review` line, no git gate). **Content lifecycle:** new
  `reference/GUIDE-CREATE.md` (drafting pass) + `GUIDE-REVIEW.md` expanded to 15 steps (anecdote, pull-quote,
  colophon, metadata, masking, final review; on-arc check) + `COLOPHON.md` learnings; the **`r-content`
  skill** composes a per-piece **dossier**/checklist from the three docs live (`DEC-047-3`/`-5`/`-7`);
  **guide = pillar** (`DEC-047-6` — gerund labels, 10-pillar roadmap); the dossier **graduates** to
  `docs/content/<slug>.md` at sign-off (`DEC-047-8`). Retrofitted **Trusting** (graduated dossier) +
  **Steering** (`[GUIDE-STEERING]` in-flight dossier). **Steering:** closing section redlined (heading
  "…anyone's help?", claim/anecdote/takeaway split, best-customer close) + the **Linck sea-star image**
  (firm duotone tile + cropped duotone colophon + bounded-box colophon sizing standard). New rows
  `[GUIDE-STEERING]` · `[PILLAR-ROADMAP]` · `[PILLAR-DIAGRAM]`. GSC cadence skipped (done Conv 44). Hopper:
  2 verified-dropped + 2 content-ruled (earlier), then 2 promoted / 1 institutionalized / 1 carried.
- **Conv 046:** **Routing-guard enforcement + reference-repo trust-prompt fix** (no content-guide rows
  changed). Strengthened the CLAUDE.md Surfacing rule so routing/disposition vocabulary must be backed by
  a real artifact edit the same turn and a live caveat goes to the hopper — "surfaced inline" barred for
  an unresolved one (`DEC-046-1`, refines `DEC-008-2`); built + registered **`check-routing.sh`** Stop
  hook enforcing it (blocks exit 2 when a disposition phrase appears with a clean board), all five logic
  paths verified. Moved the **fg + frasergorrie** read-only reference repos to
  `permissions.additionalDirectories` + slimmed the `fgw` alias to `--add-dir ../fgw-26` (`DEC-046-2`) —
  stops the per-folder workspace-trust prompt `--add-dir` began showing in CC v2.1.325; verify next launch
  (carried). Promoted **`[GUIDE-PLANNING]`** (the need/discovery guide) from the hopper. Hopper: 1
  promoted, 1 dropped, 4 carried.
- **Conv 045:** **Steering redline — title/opening/steer-section + intuition beat** (`[SITE-CONTENT-HOME]`
  stays — prose unapproved, guide still dark/draft) and **agent-discoverability assessed + deferred**
  (`[AGENT-INITIATIVE]`, `DEC-045-1`: start nothing, revisit Conv 055). Steering: title last word
  `mean`→`meant` (`DEC-045-2`); card/snippet retuned; bridging pull-quote; Short answer + Paras 2/3 reworked
  (seat "AI-built software" entity, tense fix, italic coinage, "a skill you can learn"); P7 closer; Decide +
  confident-nonsense bullets (latter reframed around **intuition**, Steering's first literal use); new
  **"Don't I just need a better plan?"** section foreshadowing the **PLANNING guide** (`DEC-045-3`, folds in
  need/discovery); H2 nouns seated for FAQ-lift (H1/H4); record-keeping + intuition anecdotes (new
  `✎ ANECDOTE` token, `DEC-045-4`). Hopper: 4 carried.
- **Conv 044:** **`[GOOGLE-SERVICES]` Conv-44 GSC check + indexing push** (row stays — standing monitor) and
  **Steering need→mean revert** (`[SITE-CONTENT-HOME]` stays — prose unapproved). GSC filtered to submitted
  pages (operator-directed): **3/22 real pages indexed — the same 3 as Conv 41** (`/`, `/work/`, `/privacy/`);
  18 discovered-never-crawled + 1 crawled-not-indexed (`/testimonials/`); the all-known 3→7 rise was
  old-URL 301 ghosts (live-verified harmless). Health clean (manual actions/security none, sitemap Success,
  re-read Nov 13). **Pulled the lever:** manual Request-indexing on 4 core pages (`/about/ /method/ /phases/
  /contact/`) + re-request `/testimonials/` — all queued; logged for Conv-47 follow-up. Standing-check method
  expanded (`DEC-044-2`: submitted-pages filter + Nov-9 crawl floor + which-crawled-when + issues). Steering
  title reverted `need`→`mean` (`DEC-044-1`: "need"/discovery = a separate future guide). Hopper: 2 carried
  (Deciding "honest" reword, new "need"-guide idea).
- **Conv 043:** **`[SITE-CONTENT-HOME]` SEO/GEO structure + Steering first pass** (rows stay — guide prose
  unapproved). Content-art **image layout finalized** (`DEC-043-1`: two-column sticky aside, dark thin
  border, fixed 320px below 1024); hub cards retoned to one evoke-and-stop register + equalized to one
  height. **Card/snippet decoupling** (`DEC-043-2`): new `snippet` field feeds search/GEO meta while the
  card keeps the evocative `description`; authored per guide + extended to the blog. **Per-piece JSON-LD
  built** (`DEC-043-3`): `Article`/`BlogPosting` + `BreadcrumbList` + `FAQPage` with Q&A auto-extracted from
  on-page `?`-H2s (lead-in answers completed to the next H2), reusing the site `#fraser`/`#meristics` nodes;
  `ArticleJsonLd.astro` + `lib/articleJsonLd.ts`. **Entity naming** (`DEC-043-4`): "AI-built software"
  seated in Steering + Deciding (F1; F2/F3 rejected, Trust frozen). Steering **first editorial pass** +
  4-term glossary + `mean`→`need` title. Hopper: 1 promoted (flip-gate: strip `✎ OPTIONAL` markers), 2
  carried (Deciding "honest" reword, Steering need/mean).
- **Conv 042:** **`[CONTENT-ART]` + `[IMAGE-PROVENANCE]` foundation built** (new rows; programme ongoing).
  Settled the guide/article illustration approach (`DEC-042-1`): public-domain natural-history **line
  engravings** (not photos/AI — a naturalist's plate already does the diagnostic interpretation that tracing
  a photo can't), cleaned as a raster engraving, a **square detail tile** in-page + a **full-plate colophon**
  (species name + PD credit); text handled by cropping; gentle cleanup (a flat-field washed detail away,
  rejected); O'Reilly copyright clean, trade-dress a managed watch-item. Built the **image-provenance
  architecture** (`DEC-042-2`): `images` content collection + one central Zod schema, co-located
  `provenance.json` per `src/content/images/<id>/` (one source → many kept treatments; folder = id);
  single-repo co-located (rejected the docs/site split). First image **`conus-marmoreus-lister`** (Lister
  *Conus marmoreus*, PD) — `source` + `square` + `colophon`; `guides` `image` ref; **Trust guide wired +
  rendering** (verified in dev). Hopper: 2 promoted (`[CONTENT-ART]`, `[IMAGE-PROVENANCE]`), 1 dropped.
- **Conv 041:** **Trust rendered-read redline + prose-link + content-media policy + GSC check** (rows stay
  — content + flip pending). Operator read the Trust guide as a rendered page; **11 content edits** applied
  (hook lede with keyphrase, tightened opening, "prompt"→"directions you gave it", edge-case "them"
  disambiguation, "recognizable kinds", "When does checking end?" two-part test). **`DEC-041-1` prose-link
  styling unification** (`--link` token; `.prose a`↔`.text-link` → semibold, no underline; fixed a
  light-mode content link that was invisible against `--ink`). **`DEC-041-2` content-media policy**
  (byline-less → JSON-LD author; `pubDate` + optional `updatedDate`; optional `image()` hero as on-page
  adornment, og decoupled) — implemented + verified (blog schema, `writing/[slug]` render, `.prose img`).
  **`[GOOGLE-SERVICES]` cadence check** (Conv 41): no new concerns; 3/22 real pages indexed, rest
  discovered-and-queued (expected lag), old-path URLs self-healing. Hopper cleared (3 items: Trust read done,
  content-media ruled, flip steps folded to board).
- **Conv 040:** **`[SITE-CONTENT-HOME]` Trust guide redlined + glossary feature** (row stays — content +
  flip pending). Heavy operator-directed redline of `is-your-ai-built-software-sound.md` (`draft:true`/
  dark): intuition throughline, edge-cases framing, human-nature testing → automated checks, new **"Know
  your limits, and grow past them"** section, home-repair + collaborative-close fixes; then a whole-guide
  **tone/presentation review** — **glossary feature** (`DEC-040-3`), an **"it" pass** (default "it" = your
  AI-built software; non-software "it"s named), and **"I"/conjunction/metaphor balancing** (headings →
  "you"). Built the **`scripts/number-content.mjs`** `P#S#` coordinate-view tool (`DEC-040-1`). Governance:
  editing working-mode + audience-drift/for-builders capture (`DEC-040-2`, `_cc/for-builders-tidbits.md`),
  conjunction + metaphor voice rules (`DEC-040-4`), intuition theme, `VOICE.md`/`PERSONA.md` accretions.
- **Conv 039:** **`[SITE-CONTENT-HOME]` dark scaffold built + IA settled** (row stays — content + flip
  pending). Hub-and-spoke content home in `fgw-26`, gated dark by `CONTENT_HOME_LIVE` (`DEC-039-1`): `guides`
  collection + `pillar` join on `blog`; hub `/guides/`, `/guides/<slug>/`, `/writing/` (renamed from
  `/blog/`), `/writing/<slug>/`; nav "Guides" + footer "Guides"/"Writing" — all gated `CONTENT_HOME_LIVE ||
  DEV` (`DEC-039-4`, flag-gate pattern retiring the dev-preview juggling). **IA** (`DEC-039-3`): "Guides"/
  "Writing" labels, single-purpose `/guides/`+`/writing/` bound by cross-links, `/blog/` retired →
  `[BLOG-REDIRECT]`. **Draft content** (all `draft:true`): 3 cornerstone guides (Trust/Steering/Deciding) +
  1 throwaway article — pending redline. New rows **`[PROD-DEPLOY-BAN]`** (`DEC-039-2`, fail-closed guard;
  staging exempt) + **`[BLOG-REDIRECT]`**. Interface polish: nav trimmed ("Home" dropped, logo covers it;
  `DEC-039-5`), Phases added to footer, **sticky footer** (short-page fix), footer "corrected"→"steered"
  (matches og-image), `/writing/` back-link + eyebrow-collision fixed. Verified in dev via Chrome.
- **Conv 038:** **`[POSTING-PLAN]` stood up** — built `reference/CHANNELS.md` (funnel: WoM + inbound-discovery
  entries; LinkedIn/X/Website roles; biweekly cadence; Trust/Steering/Deciding pillars; sourcing + CC-drafts
  workflow; **guides+blog** content home; em-dash sanity-check + complete-sentences copy conventions). New row
  `[SITE-CONTENT-HOME]`. **X pinned post** written → posted → pinned (Straw Man → `/phases`). **OG share card**
  rebuilt to name the subject, then augmented (MSc eyebrow mark, "Over 40 years", "Built with AI / Steered by
  me", circular headshot) with a durable HTML source — prod-deployed, pin re-imaged. Editor model reaffirmed
  (CC sole editor, per-project; `DEC-038-*`). No X Premium. GSC cadence check skipped (operator). Detail in
  `_cc/x-makeover.md` + `_cc/assets/og-image.html`.
- **Conv 037:** **X.com makeover** (`[SOCIAL-MAKEOVER]` X half → row **completed**, both halves done) ✅ —
  profile reworked **live** to the educating-front-door direction: name "Fraser Gorrie, MSc 🇨🇦", concise new
  bio, new warm-dark brand header (re-rendered at 1500×500, replacing the "2 Paths" sales banner); pinned-post
  deferred to `[POSTING-PLAN]`. Detail in `_cc/x-makeover.md`. Plus: **4 site-copy/structured-data edits
  deployed & verified live** (geography "US, Canada and Europe" in `history`/`llms.txt`/`areaServed`; About
  "unreliable tool" → "powerful tool"; `DEC`s at /r-end). **Meristics LinkedIn Company Page deactivated**
  (stranded by the makeover). GSC "Alternate page / canonical" alert investigated — **benign/stale old-site
  URL, no action**. Verified the Conv-036 LinkedIn profile still live. New row `[SITE-TRAILING-SLASH-LINKS]`
  (keep slashes, align internal links — boarded, not done). ⚠️ Operator still to send Gabriel the LinkedIn rec.
- **Conv 036:** **LinkedIn makeover** (`[SOCIAL-MAKEOVER]` LinkedIn half) ✅ — whole profile reworked **live**
  to the "educating front door" direction (`DEC-036-1`) for a **buyer** audience (`DEC-036-2`): new banner,
  headline, About ("worthy companion to AI"), Experience (Software developer · Fraser Gorrie ·
  Self-employed, with the Gabriel testimonial image + clickable `/testimonials` link as permanent media),
  pinned Top-3 capability skills; Services/Projects/Licenses removed; Calendly dropped; Featured =
  testimonials link + kept posts. Built **`reference/PERSONA.md`** (persona + audience, standing reference;
  `DEC-036-3`, now cited in `CLAUDE.md`). Hopper: 3 carried items ruled (→ `[EMAIL-AUTH]`,
  `[SECURITY-TXT-RENEW]`, GEO folded into `[POSTING-PLAN]`). ⚠️ Operator to send Gabriel the recommendation
  request.
- **Conv 035:** Secondary-button fix (3:1 border + translucent hover, `DEC-035-1`) — **deployed** (cleared
  the pending Conv-033/34 deploy to staging + prod). `[GOOGLE-SERVICES]` initial GSC alignment (correct
  `sitemap-index.xml`, broken legacy sitemap removed, homepage re-crawl, **GA4 ↔ Search Console linked**) —
  row kept as a standing monitor. `security.txt` (RFC 9116) added. Built the `/r-start` **cadence
  mechanism** (`DEC-035-4`, fps port). Opened the **agent-discoverability** initiative
  (`AGENT-DISCOVERABILITY.md`, `DEC-035-2`/`-3`). Web-2026 research → 4 new 📋 rows (`[SITE-CSP]` /
  `[SITE-STRUCTURED-DATA]` / `[SITE-CONSENT]` / `[SITE-WCAG22]`) + 3 carried hopper items.
- **Conv 034:** `[SITE-HEADER-TITLE]` ✅ — the page title now reveals in the sticky header once the H1
  scrolls off: inline beside the brand at ≥1024px, a full-width second row inside the header below that
  (keeps the horizontal nav down to 768px). Eyebrow styling (uppercase ember), `IntersectionObserver`
  re-bound across ClientRouter swaps, brand forced no-wrap, anchor `scroll-padding` bumped for the
  two-row header; home omits it. Plus hopper do-nows: masking exception recorded (`DEC-034-1`),
  orphaned `.sample-badge` CSS removed.
- **Conv 033:** Turnstile → "interaction-only" (hidden unless challenged; **deployed**) · robots.txt made
  single-source (disabled Cloudflare Bot Preference Sync; `Google-Extended` allow restored) · `/llms.txt`
  canonical trailing-slash links · **Gabriel Rymberg testimonial published** (home mask-safe pull-quote +
  full named quote on `/testimonials`, `#gabriel-rymberg` deep-link, AI-era section restored) — committed,
  **not yet deployed** · anchor `scroll-padding-top` fix · lede de-identification wording. (Hopper do-nows
  + fixes, not board rows.)
- **Conv 032:** `[SITE-GO-LIVE]` ✅ — DNS cutover complete; `frasergorrie.com` serves fgw-26 (apex custom
  domain + `www` route, MX/email left intact). Plus hopper do-nows (not board rows): contact-form
  ClientRouter submit fix, image brown-band fix, 6 old-URL 301 redirects, deploy-routes guard, lint debt.
- **Conv 031:** `[SITE-ANALYTICS]` · `[SITE-SOCIAL]` · `[SITE-PERF]` · `[SITE-OG-IMAGE]` · `[SITE-NARRATIVE]`
  (signed off) · `[CONTACT-TURNSTILE]` · `[SITE-GO-LIVE]` step 1 · `[CASE-MOCKUPS]` lightbox.
- **Earlier:** `[SITE-A11Y]` / `[CASE-RECORD-SIGNOFF]`* / `[NODE-FLOOR]` ✅ Conv 030 · `[SITE-CONSISTENCY]`
  ✅ 029 · `[CASE-MOCKUPS]` / `[CASE-DIAGRAMS]` / `[CASE-RECORD-REFRESH]` ✅ 025 · `[SITE-AI-SEO]` ✅ 016 ·
  `[SITE-SEO]` / `[SITE-CROSSLINK]` ✅ 015 · `[SITE-CONTACT]` / `[SITE-TESTIMONIALS]` / `[SITE-FAQ]` /
  `[SITE-HISTORY]` ✅ 013 · `[SITE-VISUAL]` ✅ 010 · `[SITE-PHASES]` ✅ 011 · `[SITE-ASSESS]` ✅ 009 ·
  `[SITE-DEPLOY-STAGING]` ✅ 008 · `[SITE-TEST-SETUP]` ✅ 006.
  (*`[CASE-RECORD-SIGNOFF]` row persists above for its standing masking guard.)
