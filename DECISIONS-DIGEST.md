# Decisions digest — fgw

🔴 **Generated — do not edit.** A deterministic projection of `DECISIONS.md`: each entry's heading + its `Decision:` gist (tombstones = heading only). Regenerate with `.claude/scripts/gen-decisions-digest.sh`; `/r-end` refreshes it when `DECISIONS.md` changed. Load THIS file to scan for precedent, then open the cited `DEC-NNN-N` in `DECISIONS.md` for the full Decision/Rationale/Consequences.

_As of 2026-12-08._

---

### DEC-072-5 — Inline static totem portraits in the body; foot colophon kept (extends `DEC-071-3`)

The four colophon square treatments are *also* shown **inline and static** (no click) beside each animal as it's introduced in "Four totems" (herring, whale, rabbit, tortoise); the clickable teaser→modal full-plate+provenance gallery of `DEC-071-3` stays unchanged at the foot. The inline squares are additive, and placed together in "Four totems" (not distributed through the piece).

### DEC-072-4 — Article card thumbnail = the herring square

The herring-or-whale article's card `image` (Library/Home thumbnail) = the herring (`clupea-harengus-bloch`, square treatment).

### DEC-072-3 — Rabbit colophon full plate = operator's composed hand-coloured crop

The rabbit colophon full plate = the operator's tightly-composed crop of the hand-coloured Schreber CCXXXVI.A copy (`colophon-duotone-v2.jpg`), replacing the Conv-071 CC-made provisional whole-plate.

### DEC-072-2 — "Committed-then-abandoned" totem = elephant tortoise; article prose turtle→tortoise

That totem's image = the elephant / Galápagos giant tortoise (*Testudo elephantopus*, *The Royal Natural History* 1896, after G. Mützel), replacing the *Chelonia mydas* Iconographia sea-turtle; the article prose changes **turtle → tortoise** throughout (incl. "nesting beach" → "nesting ground").

### DEC-072-1 — K-extreme whale totem = Anderson 1746 cachalot

The whale's image = Johann Anderson's 1746 cachalot (sperm whale), replacing the Conv-067 Lacépède pl.2 right whale.

### DEC-071-6 — Article TL;DR relocated to a closing "In Summary" section

The herring article's top "In short" TL;DR blockquote moves to a closing `## In Summary` section, placed just before the whale-close/CTA so the CTA is the final beat. Reverses the Conv-069 top-of-page TL;DR placement.

### DEC-071-5 — Article subtitle deck, eyebrow-styled

Blog articles gain an optional `subtitle` deck under the title, rendered as an eyebrow kicker (small-caps, letter-spaced, accent). The herring article's subtitle = "An unusual angle on building software with AI".

### DEC-071-4 — Cross-cutting article header: date-only + "Related guides" mini-cards + type-coloured lede bar

An article drawing on multiple pillars declares `relatedGuides: Pillar[]` and shows **no single-pillar header** (date only); the pillars it touches appear in a foot **"Related guides"** block of mini-cards (pillar-colour bar + label + guide title, whole card clickable, blurb dropped). The lede gains the guide-style left identity bar, coloured by the piece's **type** — silver `--bar-article` for articles, pillar colour for guides, white for posts — matching the Library card edge-bar system.

### DEC-071-3 — Article colophon = teaser → modal lightbox (reusable article pattern)

Blog articles present their colophon as an ordered row of **square teaser tiles** that open the full plate (natural aspect ratio) + its provenance in a native-`<dialog>` **modal lightbox** — distinct from the guides' static foot-colophon. Driven by a `colophon: reference(images)[]` list.

### DEC-071-2 — Rabbit engraving = Schreber *Die Säugthiere* plate CCXXXVI.A

The rabbit in the herring article's animal set = *Lepus cuniculus* from Schreber's *Die Säugthiere in Abbildungen nach der Natur* plate CCXXXVI.A (hand-coloured copperplate engraving, public domain).

### DEC-071-1 — Log every public-domain image we find (used or not)

Every PD image found while sourcing colophon art is logged in `_cc/colophon-image-candidates.md` with at least its source URL + one species name, whether or not it ships; a `COLOPHON.md` workflow note points to it.

### DEC-069-3 — Content-draft workflow: shape in `.scratch`, prose-edit in-repo + viewable in dev

A content piece is **shaped** in `.scratch` (free, uncommitted — outline/structure), but once **prose editing** begins the working document is the real file in the code repo (`fgw-26`), edited directly and **viewable in dev**. Parallel working copies in `fgw-26-docs/docs/content` are retired.

### DEC-069-2 — Standing directive: hone Fraser's voice from his edits to CC prose

On every operator reword of CC-authored prose, CC classifies the change **voice** ("I wouldn't say it that way") vs **context** (this piece's subject/argument) — the operator may annotate the reason, CC asks when unclear — and surfaces **only voice-class** changes as one-line `VOICE.md` candidates for operator ruling; confirmed ones accrete to the signatures / AI-tell lists. Further AI-free sample-gathering is opportunistic only. (CLAUDE.md References rule, active immediately.)

### DEC-069-1 — Teach CC Fraser's voice from his AI-free prose; distil signatures + store the corpus

Teach CC Fraser's authentic voice by reading a corpus of his **pre-AI prose** (8 pieces — 7 emails across business/personal/delicate/first-contact registers + 1 long-form public article), distilling the recurring patterns into a new `VOICE.md` "Fraser's writing signatures" section (+ a list of CC structural AI-tells to hunt + his native judgement lexis), and storing the corpus durably in git at `_cc/voice-samples.md` (working analysis `_cc/voice-extraction.md`). **Redaction policy:** third-party personal names → role placeholders, emails/logins redacted, credentials removed; company/product names kept (operator's call, own repo).

### DEC-068-5 — GSC request-indexing quota-push each sweep; skip zero-impact `/record` pages

Each `[GOOGLE-SERVICES]` sweep spends the ~10/day URL-inspection request-indexing quota on still-unindexed submitted pages; at a deploy, new URLs (next: the r/K article + Planning guide) take priority. This sweep pushed `/history/` + the 7 `/work` case pages but **skipped the 5 `/work/{slug}/record` pages** (GA4 showed them ~zero traffic/impact).

### DEC-068-4 — GA4 bot-skepticism re-weight + one-sweep probation

GA4 raw Users/Views are treated as unreliable at this traffic scale. The impact report **leads with GSC (bot-free) + actual inbound contacts**; GA4 reports only bot-resistant metrics (engaged sessions, engagement rate, key events), geo-filtered, with raw Users/Views as a one-line caveat. GA4 is on **one-sweep probation**: if the Conv-068 internal-traffic fix doesn't visibly clean the data next sweep (dark-page views stop, views/user ratios normalise), GA4 drops to a single line.

### DEC-068-3 — Next-sweep mini-tasks carried in the task row itself

Each `[GOOGLE-SERVICES]` run's "potential next steps" become **carry-forward mini-tasks** stored in a checklist block at the **top of the `[GOOGLE-SERVICES]` board row**; each run does them first, then rewrites the block with its own next-steps.

### DEC-068-2 — Standing summary-of-changes report shape for the sweep

Every `[GOOGLE-SERVICES]` run emits a **summary-of-changes** report with four sections — **GSC · GA4 · LinkedIn · X** — each = *what changed since last run* + *potential next steps*. The GA4 section additionally carries each run: (a) site-impact summary, (b) traffic by country, (c) the `/work` → `/work/{slug}` → `/work/{slug}/record` click-through funnel.

### DEC-068-1 — GA4 internal-traffic exclusion fixed + published (refines `DEC-063-1`'s IP match)

The operator's-own-traffic GA4 exclusion is made **actually live**: the internal-traffic rule (unpublished since Conv 063) is **published as Tag Manager Version 2**, with IPv4 broadened from `/32` to **`99.236.63.0/24`** and the IPv6 `/64` condition **dropped**.

### DEC-067-3 — Site North star recorded (why frasergorrie.com exists)

The site's reason for being is captured as a governance touchstone: Fraser brings **ecology + software + business depth** and works **knowingly with AI**; the site's job is to make the big-picture question — *"how should I use AI in my business?"* — **concrete and decidable** for the reader. Recorded as a `## North star` rule in `CLAUDE.md` + a fuller `## North star` section in `reference/PERSONA.md` (with an augmentation-log entry).

### DEC-067-2 — The Planning guide co-gates the combined library launch

Nothing pending deploys until **both** the first blog article (the r/K piece) **and** the **Planning** cornerstone guide are ready; it all ships in **one combined deploy**. The r/K article makes Planning + Steering co-equal pillars and forward-links all three pillar guides (Trust + Steering live; Planning not yet written), so Planning must be live at launch.

### DEC-067-1 — Two creation approaches documented in GUIDE-CREATE.md

`GUIDE-CREATE.md` names two valid paths into a first draft: **A) outline-led** (agree the arc, then prose it — sub-modes: CC-led default, and operator-led where the operator authors the outline stab and **take + outline are co-revised in one loop**) and **B) draft-led** (rough draft first, carve the outline out). First run of the operator-led sub-mode: the r/K article.

### DEC-066-2 — The home "latest" section is an operator-curated stored selection (via `/r-home-latest`), not auto-ranked

The home-page "Latest" section shows a **stored 2-item selection** (`fgw-26/src/data/home-latest.json`)
that changes **only** when the operator runs the new **`/r-home-latest`** skill — never auto-recomputed at
build. The skill computes the 2 latest dated pieces (posts + articles by `pubDate`) and then lets the operator
optionally swap one for a guide (which slot / which guide). The section renders the selection as shared small
cards, gated behind `LIBRARY_LIVE`.

### DEC-066-1 — `/guides` is cornerstones + diagram only; the "latest content" idea moves to the home page

The `/guides` hub is the three cornerstone guides + the pillar diagram **only** — **no** "latest
writing" teaser (resolves the `[LIBRARY-CARDS]` open question). The "show recent content" idea relocates to a
new home-page "Latest" section. The new cards' **white post-bar is accepted as-is** (near-invisible in light
theme, bold in dark; the vertical channel label carries the type).

### DEC-065-3 — Library card + browse design; split the build into `[LIBRARY-CARDS]` + `[LIBRARY-BROWSE]`

Two card formats — `/library` = SMALL cards (shortDescription + optional small thumbnail),
`/guides` hub = LARGE cards (longDescription + bigger image). `/library` grid responsive 1-up → 2-up → 3-up
(`lg`) → 4-up (`xl`); `/guides` stays **3-up** (the cornerstone triptych). Small cards get a ~10rem
equal-height floor. Card images are **image-optional** (render the piece's `image` if present — guides =
`square` treatment — else text-only, **no placeholder**). Left-edge: keep the existing **12px** inset colour
bar + add a rotated vertical type-label in the existing ~24px left-padding rail — **guide** = pillar colour +
"GUIDE", **article** = silver + "ARTICLE", **post** = white + channel ("X"/"LINKEDIN"); the white post-bar
gets a theme-aware keyline for light-theme legibility. The build splits into **`[LIBRARY-CARDS]`** (the
next-conv card redesign) + **`[LIBRARY-BROWSE]`** (pagination threshold/page-size **10**, live search,
date-sort, tags facet). `/guides` gets **no** pagination (guides < 10); the Conv-064 cap-and-punt "Latest
writing" teaser is **dropped**.

### DEC-065-2 — The library launch is gated on the first blog article; library + writing launch together

Do **not** flip `LIBRARY_LIVE` until the first real blog article is written. At that point
`LIBRARY_LIVE` **and** `WRITING_LIVE` flip **together** (library index + writing stream + the indexed first
article), then deploy → mirror staging → GSC submit. `[WRITING-BUILDOUT]` (write the first article) becomes
the gating task for the whole library launch.

### DEC-065-1 — Unify the content schema on a shared base with two-tier descriptions

Guides, blog (articles) and posts all extend a shared `contentBase` (`title`,
`shortDescription` req, `longDescription` opt, `snippet` opt for SEO/GEO, `image` optional `images`-ref,
`tags`, `draft`); meta fallback chain `snippet → longDescription → shortDescription`. Small cards render
`shortDescription`, large cards `longDescription`. Per type: **guides** override `image` to **required**, keep
`pillar`(enum)/`order`/`glossary`; **blog** keep `pillar`(enum,opt)/dates + `heroImage` (coexists with the
signature `image`); **posts** drop the loose `pillar` in favour of `tags`, add channel/dates/post_url/
related_*/links_out. Migrate the 6 content files + 5 consumer pages **before** the library launch.

### DEC-064-4 — A non-working Chrome bridge is a hard blocker: signal + stop, retry after login

When the Chrome bridge fails, signal the operator **immediately** and **STOP** — do not move
on to other work. It is usually the browser's Claude extension logged out: say so plainly, do not retry or
diagnose it as a code fault, and retry exactly what was intended once the operator confirms they have logged
in.

### DEC-064-3 — A pinned channel-anchor post is excluded from the on-site library

A "starting" post that marks a channel's (re)launch **and** sits **pinned** at the top of it
(e.g. the buyer-facing X pinned post, Conv 038) is **not graduated** to the site — it stays out of
`/library`. Scoped to the *pinned-starter* role; ordinary posts on the same channel graduate normally.

### DEC-064-2 — Content model A: two content surfaces; the `/writing` hub retired

The site's content routes are settled as — **`/guides/` = the single header content door**
(curated pillar hub, the SEO/GEO backbone); **`/library/` = the footer-level browse-everything** faceted
index; the standalone **`/writing/` HUB is retired** (per-article `/writing/<slug>/` URLs stay). Library is
kept **out of the header**. `/guides`↔`/library` cross-link; the article back-link + JSON-LD `section` + the
`/guides` "Latest writing" link re-point to `/library`; the `/guides` hero eyebrow becomes "Guides".

### DEC-064-1 — The `/library` index ships facets-only; live search deferred

The `/library/` faceted index ships **facets only** — type-facet chips filtering a
server-rendered, client-hidden list — with live **text search deferred**. Every item carries a `data-search`
hook (lowercased title/description/pillar) so search drops in later with no rework.

### DEC-063-3 — POSSE `posts` relations are loose slug strings, not Astro `reference()`

In the new `posts` collection schema (`fgw-26 src/content.config.ts`), `related_article` and
`related_posts` are loose slug **strings** (resolved in `getStaticPaths`), not Astro `reference()`s; `pillar`
is likewise a loose optional string, not the guides `PILLARS` enum.

### DEC-063-2 — `👉👉👉` anchor-drop: watch for recurrence, don't change the hook

After I dropped the `👉👉👉` anchor on a casual, turn-ending options question (a real miss), the
operator chose to **watch for recurrence rather than change `check-ab-options.sh`**. A conservative fix is
pre-analyzed (trailing-line detector: final line ends with `?` + unquoted `or` fork + no anchor anywhere →
nudge) and held, ready if it recurs.

### DEC-063-1 — GA4 hygiene: exclude the operator's own traffic + fold a GA4 review into the GSC sweep

The operator's own home traffic (**Hamilton** — IPv4 `home-IPv4/32` + IPv6
`home-IPv6/64`) is excluded from GA4 via an **activated** internal-traffic data filter; and a
standing **GA4 review** (the monthly performance report + a bot/IP recheck) is **folded into the
`[GOOGLE-SERVICES]` sweep**.

### DEC-062-5 — `check-promises` Trigger 2 stays bare-match; backtick tolerance tried and rejected

`check-promises.sh` Trigger 2 keeps matching only the bare `at /?r-end` — not backticked or
quoted forms. A backtick-tolerant variant added earlier this same conv was **reverted**.

### DEC-062-4 — Auto-mode-denial behaviour: stop + ask the operator to toggle auto mode off, then retry

On an auto-mode classifier denial, I **stop, state exactly what was blocked, and ask the
operator to temporarily turn off auto mode** so the action can proceed, then retry once they confirm it is
off. No routing around it with `!<command>` or a silent retry.

### DEC-062-3 — On-site type-filtered content library (POSSE): architecture D1–D5

POSSE is designed as — **D1** an *additive* unified faceted index (e.g. `/library/`) spanning
all types, `/guides/` + `/writing/` kept as curated landings; **D2** a new `posts` content collection in
`fgw-26` with per-post `/posts/<slug>/` pages (schema: channel · type · pillar · `post_url` ·
`related_article`/`related_posts` · `links_out` + final copy); **D3** a *manual* dossier→site copy at the
publish gate; **D4** substance-threshold indexing — each post page self-`rel=canonical`, substantial posts
indexed, micro-posts `noindex` (first heuristic: LinkedIn indexed, X `noindex`), and **no retro-edit of live
social posts** to add back-links; **D5** dark build behind a `LIBRARY_LIVE` flag, single flip at launch.

### DEC-062-2 — Guide/article dossier file born at `/r-content` (Option A), fleshed out at graduation

`/r-content` creates the piece's `docs/content/<slug>.md` dossier **at the start** as a
frontmatter-only stub (`slug`/`type`/`track`/`status: drafting`/`pillar`), so `/r-content-pipeline` shows it
mid-draft. At graduation, `GUIDE-REVIEW` step 17 **fills in** that existing file (8-section body + flips
`status`/`published`) rather than creating it anew.

### DEC-062-1 — Wire `/r-post` + `/r-content` to the pipeline (frontmatter at creation; stats at publish; single-source backlog)

`/r-post` and `/r-content` scaffold the **full pipeline frontmatter at creation**. A post's
`stats:` block is a stub at creation but its values are **filled at publish** — because `/r-post-stats` skips
any post whose `status:` ≠ `published`. A graduating idea's **backlog row is deleted at creation**
(single-source: `content-backlog.md` is the ideas tier only; `drafting`→ lives in the dossier). The stale
"seeds → drafts → published" wording is removed from `CHANNELS.md`, `POST-CREATE.md`, `POST-REVIEW.md`.

### DEC-061-4 — Unified content pipeline (tracks × states; backlog file + dossier `status:`; chat-capture, joint shaping)

A unified content pipeline across **tracks** (`x` · `linkedin` · `guide` · `article`) and
**states** (`backlog → drafting → review → approved → published → settled`; posts use all, guides/articles
skip `approved`/`settled` — evergreen). **Source of truth:** `_cc/content-backlog.md` holds the `backlog`
tier only — a **🧩 Unshaped** intake (raw ideas, no track/order) plus per-track **ordered** lists (priority =
list position); each dossier's `status:` frontmatter holds `drafting`→`settled`. **`/r-content-pipeline`**
renders the merged, read-only view and answers "next N ideas for `<track>`". **Capture + shaping:** ideas are
presented **freeform in chat** (no capture skill); each lands **unshaped**, and its track(s)/primary/order/
angle are decided **in discussion** — never auto-assigned — then it moves into a track's ordered list. Guide
dossiers gained frontmatter (`type`/`track`/`status: published`/`pillar`/`published`); the 2 posts gained
`type`/`track`.

### DEC-061-3 — Social post-stats reporting system (`stats:` snapshot + `/r-post-stats` render + `/r-post-stats-refresh`)

Each post dossier gains a machine-readable `stats:` frontmatter block (latest-snapshot numbers
only — the table source; `## Outcomes` stays the dated-read narrative). **`/r-post-stats`** renders a
per-channel standalone **`.html`** report into `.scratch/` (filename `<channel>_<most-recent-last_read>.html`),
**two rows per post** (Opening+Read band over the stats row), posts **striped light-blue per pair + a divider
line**; read-only. **`/r-post-stats-refresh`** drives Chrome (operator's session) to re-read live X/LinkedIn
numbers, writes the `stats:` blocks, then regenerates the reports; a past-due horizon surfaces a settle
prompt (never auto-settles). The `read:` line is **number-free** (numbers live in the fields, so it never
goes stale).

### DEC-061-2 — GSC report-legibility governing principle (actively stifle every artifact we can)

Actively stifle every GSC-reportable artifact we *can* — via Google's own tools or our settings
— so Search Console's results read cleanly without per-item caveats; artifacts that only heal with time (e.g.
old-path 301 "Page with redirect" ghosts) we let age out. **First application:** the `/api/contact` "Blocked
due to other 4xx issue" (the contact POST handler returns 405 to a GET, which Google found via the form's
`action="/api/contact"`) was stifled with `Disallow: /api/` in `robots.txt` (`fgw-26 src/pages/robots.txt.ts`),
deployed prod (ver `acfc013c`) + staging, verified live, then GSC **Validate Fix** started.

### DEC-061-1 — `check-promises.sh` Trigger 2 exclusion (stop self-nudging on hopper-ruling turns)

`check-promises.sh` Trigger 2 (the "at /r-end" close-deferral nudge) now **skips** when the same
turn also carries an "already-captured / ruling an existing item" marker (`already (captured|routed|a
durable|in the hopper|a hopper line)` · `capture line` · `rul(e|ing) an existing`), so a `/r-hopper` turn that
*quotes* an already-captured capture line no longer self-fires. A genuine prose deferral ("DEC at /r-end")
carries no such marker and still fires.

### DEC-060-4 — Marine-biology branding: differentiators, 🐳 sign-off mark, engravings = site carrier

Two differentiators in the custom-AI niche — (1) **40+ years** building apps for clients
(carried well), (2) **marine-biology** background (*"a marine biologist who settled 1000 miles from the
sea"*), to register **subtly**. The **🐳 spouting whale** is the standing X post sign-off mark (already the
operator's DM mark). **Colophon engravings are a *site* carrier** (guide colophons + a possible plates/
field-notes gallery), **not X-post media**; X-post imagery = 🐳 mark + text, with infographics a possible
future direction. Recorded in `PERSONA.md` (Implications).

### DEC-060-3 — British/Canadian spelling across all content

Fraser **always** uses British/Canadian spelling in all content — site copy, guides/articles,
social posts (judgement, behaviour, colour, organise, licence/license, -re endings, catalogue…). Recorded in
`VOICE.md` (Spelling section); `POST-CREATE.md`/`GUIDE-CREATE.md` inherit it via "consult `VOICE.md`."

### DEC-060-2 — Readable `.scratch/<slug>-draft.md` copy-from surface for every post/guide/article

For every post, guide, and article, CC keeps a clean plain-prose copy of the **current draft**
at `.scratch/<slug>-draft.md` (no frontmatter/MDX/markup) as the operator's read-and-copy surface. The
operator reviews there and pastes changes back **in chat** — never editing the `.scratch` file (CC sole
editor, `DEC-024-1`); CC applies each change to **both** the mirror and the durable source. Recorded in
`POST-CREATE.md` step 4 + `GUIDE-CREATE.md`.

### DEC-060-1 — X given its own content model + cadence; LinkedIn-echo model retired

X is a **parallel** channel that **originates its own posts** from the 40-years **Judgement
thread** (personality/POV), on its own set cadence — **~monthly now, biweekly the goal**. Retires the
Conv-038 "opportunistic, no schedule / adapt a LinkedIn piece" echo model. Recorded in `CHANNELS.md` §X +
change log; `[POSTING-PLAN]` updated; X seed track in `_cc/content-backlog.md`.

### DEC-059-5 — `/r-start` cadence pre-compute made resume-aware

The `/r-start` cadence snippet now derives the current conv number resume-aware: if
`.conv-current` exists and equals `CONV-COUNTER` (a resume) use `c`; else (fresh start) `c+1`. Was always
`c+1`.

### DEC-059-4 — Brian/PeerLoop testimonial published; first public naming of PeerLoop

Added Brian's real, signed-off testimonial (founder of **PeerLoop** = the `learning-marketplace`
engagement) as the **2nd AI-era testimonial** (`testimonials.json` `brian-peerloop`) on **both** home
(pull-quote) and `/testimonials` (full). Names PeerLoop publicly for the first time. Corrected "Frasier"→
"Fraser"; attribution "Brian, founder, PeerLoop" (lowercase, matching Gabriel). The `learning-marketplace`
**case page stays de-identified** (no case link).

### DEC-059-3 — `/guides/` hub title "Writing" → "Guides" (eyebrow kept)

Fixed the `/guides/` hub `title`/`headerTitle` from "Writing — Fraser Gorrie"/"Writing" to
"Guides — Fraser Gorrie"/"Guides"; `<title>`/og:title/twitter:title derive from `title`. Kept the on-page
eyebrow "Writing".

### DEC-059-2 — content-analytics tracking horizon: per-channel wall-clock + dated markers

A published post is actively tracked for a per-channel **wall-clock** window — **LinkedIn
~2 weeks** (final read ~pub+14d), **X ~48h** (one read) — then settles. Mechanism: a dated `⬜` capture-due
marker dropped in the post's record at publish (wired into `POST-REVIEW`), executed at the nearest GSC batch
on/after its date. Qualitative/inbound has no horizon.

### DEC-059-1 — `[GSC-SUBMIT-SKILL]`: a manual page-submit skill (`/r-submit-page-to-gsc`)

Built `/r-submit-page-to-gsc <url|path>` (`.claude/skills/r-submit-page-to-gsc/`): for a new or
materially-changed page, resubmit the sitemap (new page only) → **live-test-first** Request-index the URL →
log a `⬜` follow-up into `[GOOGLE-SERVICES]`. **Manual** — not auto-wired. Covers both new pages and material
in-place edits.

### DEC-058-9 — per-page og:image + the `/guides/` pillar-triangle (share card + on-page `[PILLAR-DIAGRAM]` v1)

Added a per-page `ogImage`/`ogImageAlt` prop (`Layout.astro` → `SiteLayout.astro`), defaulting
to the sitewide `og-image.jpg`; `/guides/` sets it to a purpose-built **pillar triangle**
(`public/guides-pillar-triangle-og.png`, 1200×630 — three pillar-coloured circles in Fraunces, connectors).
The same triangle also ships **on the hub** beside the lede as a static, theme-aware inline-SVG figure
(`[PILLAR-DIAGRAM]` v1), with inside knockout labels (`--surface`, AA in both themes).

### DEC-058-8 — standing rule: keep staging updated

After a production deploy (and at `/r-end`), also run `deploy:staging` so the staging worker
mirrors prod.

### DEC-058-7 — standing authorization: CC drives social via the Chrome bridge

The operator durably authorizes CC to drive **all** social posts + checks (LinkedIn, X)
through the Chrome bridge; the operator keeps Chrome open + logged into X and LinkedIn (separate tabs).

### DEC-058-6 — no video on social posts (general rule)

Social posts are text + at most one image; video is off by default.

### DEC-058-5 — post draft candidates stored as plain prose (no markup)

Draft candidates in `docs/content/posts/<slug>.md` are plain prose — no blockquote (`> `) or
decorative markup.

### DEC-058-4 — content prose lives in a file from draft-time (B) + a content-analytics process

(a) **Prose-home split:** social posts draft into `docs/content/posts/<slug>.md` (docs repo)
from draft-time; guides/articles draft in `fgw-26` `src/content/` (site repo); the board row stays a
lightweight dossier/pointer. (b) **Content-analytics process:** a per-piece **Outcomes** section +
`_cc/content-analytics.md` rollup + the `[CONTENT-ANALYTICS]` board row, riding the 9-conv GSC cadence;
qualitative-first, with likes/reactions tracked as an early-phase readership proxy.

### DEC-058-3 — `check-promises.sh` gains a close-deferral trigger

Added a second, independently-tunable trigger to the `check-promises.sh` Stop hook — the
phrase deferring work to the conv close (e.g. "DEC at /r-end") now fires a nudge (7 test cases pass).

### DEC-058-2 — social funnel strictly website-only; one outbound link per post

Dropped the Conv-038 LinkedIn → X downstream cross-link: LinkedIn and X are now **parallel**
confirmation layers, each linking only to the site, neither to the other. Added a social-copy convention:
**at most one outbound link per post**, pointing to the site.

### DEC-058-1 — social-post rigor machinery (POST-CREATE / POST-REVIEW / r-post)

Built a channel-tagged social-post pipeline mirroring the guide pipeline: `POST-CREATE.md`
(creation pass) + `POST-REVIEW.md` (finalize pass) + the `r-post` skill (scaffolds a per-post dossier,
deriving steps from the docs at runtime) + `_cc/content-backlog.md` (seeds → drafts → published index).
Steps tagged `[all]`/`[LinkedIn]`/`[X]`, extensible to future channels (Substack, YouTube Shorts) by
adding a tag, not forking the doc.

### DEC-057-3 — amend + lift `[PROD-DEPLOY-BAN]` for the guides-only launch (amends `DEC-039-2`)

`[PROD-DEPLOY-BAN]`'s condition (`DEC-039-2`: "first blog page AND all guide pages
finalized") is **amended** — the "first blog page" clause is dropped; the condition is now "all guide
pages finalized." All three guides are finalized/graduated and flipped `draft:false`, so the amended
condition is met and the ban is **lifted** (`PROD_DEPLOY_BANNED = false` in
`scripts/assert-prod-deploy-allowed.mjs`).

### DEC-057-2 — old-site `/blog` 301s to `/guides/`, not `/writing/`

The free `/blog` path (open since `DEC-039` dropped the provisional `/blog`→`/` 301) now
**301-redirects to `/guides/`** (trailing-slash target, single hop; `astro.config.mjs` `redirects`).

### DEC-057-1 — guides-only launch: split the content-home flag into `CONTENT_HOME_LIVE` + `WRITING_LIVE`

The single `CONTENT_HOME_LIVE` dark-switch is **split into two** (`consts.ts`):
`CONTENT_HOME_LIVE` (now `true`) gates the guides (`/guides/` hub + `/guides/<slug>/`); a new
`WRITING_LIVE` (default `false`) independently gates the dated writing stream — the `/guides/` "Latest
writing" block, `/writing/` + `/writing/<slug>/` (their `noindex` + sitemap inclusion), and the footer
"Writing" link. The 3 cornerstone guides were flipped `draft:false` so a prod build generates their pages.

### DEC-056-4 — the graduated-dossier format is codified into the pipeline (`DOSSIER-FORMAT`)

The richer **8-section graduated-dossier shape** (header block + **1** Take · **2** Outline ·
**3** How-it-was-made · **4** Image · **5** per-step finalize record · **6** Decisions · **7** Interlinks ·
**8** Published), proven by the Steering dossier, is codified as the standard: `GUIDE-REVIEW` **step 17**
now carries the explicit template (what "graduate" writes), and `r-content` Step 3 notes the live board row
**accrues toward** that shape (reshape at graduation, don't rebuild). Two process learnings from the
Trust→Steering→Deciding runs are folded into the method docs: `COLOPHON.md` (hand-coloured plates duotone
cleanly; **crop tight before duotoning** to fix the level stretch) and `GUIDE-REVIEW` step 15 (phrase-wrap
existing body phrases as anchors, reword raw-slug anchors, defer forward-links to unbuilt guides, FAQ
on-ramp at flip). Step 17's marker-strip broadened to the full **`✎`-family**.

### DEC-056-3 — guides-only launch: go live with the 3 cornerstones, suppress the blog section

Launch the content home with the **three cornerstone guides only** (Trust / Steering /
Deciding), **fully suppressing the blog articles section on `/guides/`** (the "Latest writing" stream) and
the `/writing/` stream. Building real articles + re-revealing the blog is a **separate later task**.

### DEC-056-2 — `r-start` Step 6: single-recommendation, and the continuation-notice never shares an options turn

Reworked `r-start` Step 6 so the **recommended next action is a single recommendation, never
a labelled A/B fork**, and the **continuation-mode notice is an informational standing notice** (no 👉👉👉,
no A/B to answer) that **never shares a turn with an options-bearing recommendation** — if the next action
is a real fork, it takes its turn alone and the notice defers.

### DEC-056-1 — `check-ab-options.sh` ignores "or" inside quotes / backticks

`check-ab-options.sh` now strips double-quoted and `` `backtick` `` spans before its "or"-fork
test, so an "or" inside a quoted heading or code span no longer false-fires a yes/no confirm as an options
ask.

### DEC-055-2 — a pure-text no-op-promise Stop hook (`check-promises.sh`)

Added `check-promises.sh`, a Stop hook that fires on the "don't-drop" self-reassurance
construction ("so it isn't dropped", "to make sure we don't forget", "so it's not lost", …) and nudges CC
to either name the concrete artifact (a `HOPPER.md`/board line) or route the item now. It is **pure-text
with no allow-path** (unlike `check-routing.sh`'s review-line gate) and **no git check**: the phrase is a
smell whether or not the item was routed — if routed, the artifact is the proof and the prose reassurance
is redundant; if not, it is the no-op. Registered as the 3rd Stop hook in `settings.json` (after
`check-ab-options`, `check-routing`).

### DEC-055-1 — `[AGENT-DISCOVERY-WATCH]` gains a three-part output; `[AGENT-INITIATIVE]` becomes the standing action plan

Each `[AGENT-DISCOVERY-WATCH]` run now produces three things, not just a snapshot: (1) the
landscape-snapshot refresh (deltas vs the prior snapshot); (2) a **ban-aware assessment of the findings** —
which *strengthening* initiatives we can inch toward despite `[PROD-DEPLOY-BAN]`, as a build-now-ship-later
vs genuinely-blocked split, recorded newest-first in `AGENT-DISCOVERABILITY.md` §10 (now a per-watch
ledger); and (3) a **reconciliation into the `[AGENT-INITIATIVE]` board row**. `[AGENT-INITIATIVE]` is
reframed from the Conv-045 one-shot ("assessed + deferred, revisit at Conv 055") into the **standing,
re-weighed-each-watch action-plan home**; act-point ~20–30 convs out (~Conv 75–85, operator Conv 055).

### DEC-054-3 — `GUIDE-REVIEW` gains a Cross-linking step (site link-graph wiring)

A new `GUIDE-REVIEW` step **15 "Cross-linking"** (Wiring cluster, before Safety/Gate): when a
guide is finalized, wire it into the site's link graph — relevant `/faq/` entries link to it (the curated
`/faq/` as another on-ramp into the cornerstones), sibling/related guides interlink where the content invites,
forward-links to related/future guides. The full **3-cornerstone interlink pass fires at Deciding's step 15**
(Deciding is the last of the three). 🔴 **One-time retrofit:** the pass must reach back into the
already-graduated **Trust and Steering** — they finalized before this step existed, so they won't get it from
their own reviews.

### DEC-054-2 — `GUIDE-REVIEW` gains a Signature-phrase / AI-tell audit (+ a VOICE alternatives mechanism)

A new `GUIDE-REVIEW` step **9 "Signature-phrase / AI-tell audit"** (voice cluster, after the
metaphor audit): CC counts phrases repeated often enough to read as an AI verbal tic and surfaces each with
count + context; the operator rules keep / vary / trim. Each flagged phrase gets an **acceptable-alternatives
list** (logged in `VOICE.md`) to rotate through — the flagged word is the *always-change tic*, its approved
subs may recur. First lists: *lean on* (always-change → relies on / depends on); *load-bearing* (~1/guide,
must earn it → crucial / critical); *stand behind* (~1/guide → vouch for / be sure of / support / defend /
uphold); *reach* (not a tic — watch proximity, keep the growth-throughline noun).

### DEC-054-1 — pasted block rewrites lose markup; always re-apply it

Standing redline rule (`GUIDE-REVIEW` step 1): the operator's pasted block rewrites come off the
*rendered* page, so markup (bold stage-markers, links, italics) is stripped from the paste. CC **always
re-applies existing markup** when applying a pasted rewrite; the absence of markup in a paste is never read as
intent to remove formatting — a removal is confirmed only if the operator says so.

### DEC-053-2 — the Deciding §4 decision matrix renders as a standalone business figure

The understanding × risk 2×2 renders as a self-contained styled **HTML figure** (approach A),
deliberately **off the site style guide** (operator Conv 053): a bordered, elevated panel on `--font-sans`
(not the prose Fraunces serif), **green/red traffic-light cells** (keep-going vs get-help) with the verdict
word (No./Yes.) coloured, **named axes** (Understanding vertical × Risk horizontal, the X-title spanning its
columns), a **two-line scenario+question title** so the graphic stands alone (names the "it"), equal-height
rows, **theme-adaptive** via `light-dark()`. Cell text stays real (GEO-liftable) and identity is never
colour-alone (every cell carries No/Yes → CVD-safe). Lives as `.decision-matrix` in `global.css` + a raw
`<figure>` in the guide `.md`.

### DEC-053-1 — guide headings get a FAQ/GEO liftability scrutiny

`GUIDE-REVIEW` step 5 (Headings) gains a **liftability scrutiny**: read every H2 **cold, out
of the page** — the way it appears in a `FAQPage` rich result, an AI/GEO answer, or a search snippet, with
none of the surrounding prose — and confirm it still names its own subject. A heading that borrows its
referent from the paragraph above it is seated with the subject itself (usually the entity keyphrase),
weighed against heading length.

### DEC-052-4 — the point-form round-trip is a breadcrumb/intent layer, not prose

In the `GUIDE-CREATE` step-6 augmentation round-trip, the `.scratch/<guide>-points.txt`
skeleton is a **breadcrumb/intent layer** (WHAT must land + WHY), not prose. CC resolves prose-level
choices — final word choice, voice, deduping (e.g. two metaphors where one will eventually serve) — when
writing the **second draft** (and again at the `GUIDE-REVIEW` audits), not by policing wording in the
points file.

### DEC-052-3 — colophon provenance carries a required `year`

The image `source` provenance schema gains a **required `year`** string (plate/work year or
range, e.g. "1733" or "1685-1692"), rendered in the colophon caption after the title: *<title> (<year>) —
<credit>*.

### DEC-052-2 — guide image + glossary pin as one sticky aside

On the cornerstone guide page the content-art image and the glossary share **one sticky right
aside** (`.guide-aside`) at ≥1024px, pinning as a single unit; on mobile the aside is `display:contents`, so
its children flow back into the grid and keep the documented image → prose → glossary order. Supersedes the
prior solo-sticky-image layout.

### DEC-052-1 — pre-existing lint/typecheck findings route to the hopper as a full-lint pass

When a lint or typecheck run surfaces errors or warnings **not caused by the change in hand**,
CC adds a `- [ ]` hopper line recording that a **full lint pass is required** — it does not fix them inline,
and it does not let them pass unrecorded. Findings caused by the current change are fixed as normal.

### DEC-051-5 — `/r-start` rules carried findings one at a time, de-bundled from Step 6

The `r-start` SKILL now rules each carried finding in its **own turn** (one finding, one
question, ending the turn — the `/r-hopper` cadence). Sequencing: Step 5's heartbeat commits **before** any
finding is presented, and Step 6's surface runs **only after the last finding is ruled**. A finding ruling
never shares a turn with another finding, with the Step 6 surface, or with the continuation-mode ask (now a
standing notice carried once, with the surface).

### DEC-051-4 — guide-page pillar colour UI: a bar beside the lede + a coloured eyebrow label

The cornerstone guide page carries its pillar colour as a **12px inset bar down the left of the
lede paragraph** (the bold colour hit, mirroring the hub card stripe; fill tone — a graphic, so 3:1 suffices)
plus the **eyebrow label in the pillar colour** (the text-safe `-strong` tone).

### DEC-051-3 — cornerstone hub card treatment: pillar stripe, 1024 stack, 2× art tile with gutter

The `/guides/` hub cards get a **12px pillar identity stripe** down the left (an inset
box-shadow via a new `Card` `accent` prop + `.card-accent` — not a real `border-left`, so it survives the
`--accent` hover border and the rounded corners); the **stack breakpoint moves `sm`→`lg`** (single column
below 1024, 3-up at ≥1024); and the **square art tile shows at 2× (128px) below 1024** with the description
wrapping in a left gutter (`pr-36 lg:pr-0`), reverting to the 64px corner mark at ≥1024; the tile drops to
`bottom-4` for clearance.

### DEC-051-2 — pillar identity colour system: muted full-spectrum, fill + text-safe tokens

Each content pillar gets a fixed categorical identity colour; the 3 live: **trust = terracotta,
steering = teal, deciding = plum**. Each is a hand-tuned `light-dark()` pair exposed as a `--pillar-<key>`
**fill token** (marks: card stripe, diagram circle) plus a darker `--pillar-<key>-strong` **text-safe
variant** (the colour used as TEXT — AA on the warm paper, where the fill tone is not; mirrors
`--accent`/`--accent-strong`), surfaced via `PILLAR_META.color`/`.colorStrong`. All validated with the
dataviz `validate_palette.js` in both modes.

### DEC-051-1 — retire `raised`/`flagged` from the go-list review-signal

The go-list (the `check-routing.sh` trigger grep + the CLAUDE.md `DEC-047-2` line) drops
`raised/raising` and `flagged/flagging`, leaving 5 forms: `routing/routed`, `surfaced/surfacing`,
`disposition`.

### DEC-050-2 — content creation gains a coordinate-view step + a point-form augmentation round-trip

`GUIDE-CREATE.md` gains two steps after the first draft. **Step 5 — coordinate view:** CC
generates `.scratch/<guide>-view.txt` (`node scripts/number-content.mjs`), the `P#S#` addressing substrate.
**Step 6 — point-form skeleton + augmentation round-trip:** CC boils each paragraph down to
`.scratch/<guide>-points.txt` (keyed to the `P#` blocks) — terse bullets of the bare essentials (**WHAT**)
+ a kept one-line **WHY** — **mirroring the draft, inventing nothing**; CC's own suggestions/questions go
**only in `[square brackets]`**; the operator augments with the bits he judges missing (unbracketed) and
keeps/cuts the bracketed ones; CC then writes the **second draft** from the resulting notes. Conventions:
`*-view.txt` = coordinate view, `*-points.txt` = skeleton, `[...]` = a CC addition awaiting keep/cut. The
`r-content` skill picks these up automatically (it reads `GUIDE-CREATE.md` at creation; no step copy).

### DEC-050-1 — GSC check cadence changed from every-3 convs to every-9

The standing `[GOOGLE-SERVICES]` Search Console check drops from every 3 convs to **every 9**.
Conv 50's due check is **skipped** (the prior check is effectively current); next due **Conv 59**, then 68,
77, … Implemented in the `/r-start` cadence formula (`n ≥ 59 && (n − 59) % 9 == 0`) and the `[GOOGLE-SERVICES]`
board row.

### DEC-049-4 — force-end close mechanics: dual commit markers, commits-first best-effort push, thin alias

The `/r-force-end` close commits CC work in both repos **first** (staged by name, never `-A`),
then pushes **best-effort** with **no permission allowlist** — a prompted / blocked / offline push is a
*handled* outcome, not a failure (the local commit holds; RESUME-STATE + the carried hopper item say "push
next conv"; the next `/r-start` catches `ahead > 0`). The closing `fgw-26-docs` commit carries **both** a
loud `⚠️ FORCE-END (screen garble)` subject (for conscious rollback / timecard reads) **and** the
load-bearing `Type: end-of-conv` trailer; Step 5a self-checks that `conv-state.sh` reads `CLOSED` **before**
removing `.conv-current`. `/rfe` is a logic-free thin redirect that reads + follows `r-force-end/SKILL.md`.

### DEC-049-3 — built `/r-force-end` (`/rfe`) — emergency screen-garble conv close

New skill `/r-force-end` (blind-typeable alias `/rfe`): a one-command, no-approval-gate
emergency conv close for when the operator's screen garbles mid-conv (~3×/month) and they must quit blind.
It writes the `RESUME-STATE.md` handoff, saves the conv history (record stub + dialogue drain), carries the
hopper **unruled**, commits + pushes + closes cleanly. The invocation **is** the authorization. It does
**not** distill decisions and does **not** rule the hopper — both deferred to the next conv (captured as raw
material in RESUME-STATE + a carried hopper item so nothing is lost).

### DEC-049-2 — GUIDE-REVIEW step 1 is whole-draft-first; the `✎ ARC` on-arc block

`GUIDE-REVIEW.md` step 1 (coordinate-view redline) is now **whole-draft-first**: once the arc
+ key design are locked, CC writes the **entire** piece in one coherent pass against the approved **`✎ ARC`**
block (a new on-arc outline marker) — *not* block-by-block with a ruling between each — marking deferred
items inline (`✎ ANECDOTE`, `✎ OPTIONAL`, provisional wording) and never fabricating, then self-checks the
finished draft against the `✎ ARC` block and reports any drift; **only then** does the operator read/edit
the whole piece and move block by block. The pre-flip strip gate is broadened to catch the **single `✎`
token** (all three families — `✎ ARC` / `✎ ANECDOTE` / `✎ OPTIONAL`), not only `✎ OPTIONAL`.

### DEC-049-1 — GUIDE-CREATE keeps a take + a named emphasis as dossier fields

`GUIDE-CREATE.md` names two kept dossier fields: the **take** (the thesis / what the piece
argues — a kept field, not a throwaway framing chat, grown through the pass) and, added this conv, the
**emphasis** (one line: where the guide puts its weight / its spine — what it foregrounds to argue the take).
A piece leaves the creation pass with slot · take · emphasis · approved outline · first-draft body.

### DEC-048-2 — hub `/guides/` cards carry the guide's square art as a lower-right corner tile

On the `/guides/` hub, each cornerstone guide's `square` image treatment renders as a small
(64px) framed tile tucked into the lower-right corner of its card, reusing the `guides/[slug].astro`
treatment loader (glob + `loadTreatment`). Placement `bottom-6 right-6`, `h-16 w-16 rounded-sm border
border-ink`; the tile is decorative (empty `alt`, the card already links its title). Guides with no image
yet (Deciding) render a bare card.

### DEC-048-1 — the graduated dossier uses a richer format than Trust's retroactive record

The graduated per-piece dossier (`docs/content/<slug>.md`) uses a fuller structure than the
Trust record: header · take · outline (honest — N/A where none) · how-it-was-made · a **per-step finalize
record** (every `GUIDE-REVIEW` step with its outcome/ruling) · a **piece-level decision home** · image ·
interlinks · published. Established by the Steering graduation (Conv 048). Codifying it into
`GUIDE-REVIEW.md` step 15 and/or the `r-content` dossier template is tracked by the `[DOSSIER-FORMAT]`
board row.

### DEC-047-8 — the piece dossier: per-piece decision home, graduating to a permanent record

The `r-content` board row is each content piece's **dossier** — the home for its take,
outline pointer, ordered checklist, **piece-specific decisions**, and publish record. Piece-level content
decisions live here, **not** in `DECISIONS.md` (which stays project / process / design). At the
`GUIDE-REVIEW` final gate (declare final), the dossier **graduates** to a permanent per-piece record at
`fgw-26-docs/docs/content/<slug>.md` (keyed by the piece id), and the board row retires.

### DEC-047-7 — content-creation infra: `GUIDE-CREATE.md` (drafting pass) + the `r-content` skill

Added `reference/GUIDE-CREATE.md` — the **creation pass** (idea → first draft): slot it
(guide = pillar / article → pillar) → **get the operator's take** (a small, rough take is fine) → **outline
the arc** (kept as the on-arc reference, checked during the redline) → **first draft from the outline**.
And built the **`r-content` skill**: starting a new guide/article, it reads `GUIDE-CREATE` + `COLOPHON` +
`GUIDE-REVIEW` **live** and emits the piece's full ordered checklist (create → image → finalize) as a
`CURRENT-TASKS.md` board row.

### DEC-047-6 — guide = pillar (1:1); the pillar taxonomy grows with each cornerstone

Each cornerstone **guide IS a pillar** and vice versa (1:1), making explicit the model the
code already assumes (`content.config.ts` "one cornerstone guide per pillar"; `pillars.ts` closed enum;
the `/guides/` hub renders one cornerstone per pillar). **Adding a guide = adding a pillar** (extend the
`Pillar` enum + the join). **Pillar labels are gerunds** (Conv 047 — Trusting / Steering / Deciding; the
user-facing label is the gerund, the internal key stays a short slug). The taxonomy grows past the first
three to the operator's evergreen set: **Planning, Documenting, Creating Skills, Creating Subagents,
Testing, Reviewing, Rewriting** (10 so far, more possible; living list in `[PILLAR-ROADMAP]`).

### DEC-047-5 — central image-sourcing reference (`reference/COLOPHON.md`); resolution dropped as a gating criterion

Created `reference/COLOPHON.md` as the single lookup for sourcing guide/article imagery —
the go/no-go criteria + where to find the plates (BHL, Wikimedia Commons, Internet Archive) + a running
list of works drawn from. It defers to `_cc/content-art-and-copyright.md` for the copyright tiers and the
treatment/architecture (no duplication). Same conv, **resolution is no longer a gating criterion** (operator):
low-res images are fine, higher is a nice-to-have — reversing the earlier ≥1500px sourcing target.

### DEC-047-4 — operator-viewable images live in `.scratch/`, not the session temp dir

Any image the operator needs to see — tentative/candidate source images as well as their
manipulations (treatments for a post) — is stored in the repo's `.scratch/` (gitignored), named with its
provenance, never left only in the session scratchpad. CLAUDE.md §Scratch carries the rule.

### DEC-047-3 — codified the guide-review finalize pass (`reference/GUIDE-REVIEW.md`)

Wrote a single reusable **guide/article** finalize checklist (`reference/GUIDE-REVIEW.md`)
that takes a cornerstone guide or blog article from body-redlined to prose-final. Steps (expanded to 15
the same conv with the operator's additions): coordinate-view redline → "it" pass → anecdote check →
glossary → headings/FAQ-lift → entity naming → conjunction audit → metaphor audit → pull-quote → rendered
read → em-dash → colophon selection+fitting → card/SEO-GEO-snippet match → masking check → final whole-page review +
declare final. CC does the mechanical part and presents; the operator rules each.

### DEC-047-2 — routing guard reworked: go-list review-signal + lapse-catcher hook (reworks `DEC-046-1`)

`check-routing.sh` changes from a board-dirtiness "verifier" to a **lapse-catcher** with a
self-signal partner. (1) A **go-list** of surfacing/routing words — routing/routed ·
surfaced/surfacing · raised/raising · flagged/flagging · disposition (9 forms; the present-tense bases
route/surface/raise/flag are deliberately excluded as too noisy) — a **living list**, tuned over time. (2) By CLAUDE.md rule, whenever a turn
uses a go-list word, Claude ends it with a compact `🔎 Review: words=[…]; changed files=[git status
--short, or none] — please review.` line, and the **operator** verifies the claim against the actual
`git` diff. (3) The hook nudges (exit 2) **only** when a go-list word appears **without** the `🔎 Review:`
marker; the old `git status` dirty-board allow-path is removed.

### DEC-047-1 — `/r-end` drains only the closing conv's turns, surfaces orphans (never `rm -f` the whole file)

The `/r-end` dialogue-drain step (r-end `SKILL.md` Step 3) no longer `rm -f`s
`.conv-turns.jsonl` wholesale. After writing the companion from this conv's lines (`select(.conv==$c)`,
unchanged), it rewrites the file to the complement (`select(.conv != $c)`): if the remainder is empty the
file is removed; if not, the leftover lines are **orphans from another conv** and are surfaced (conv +
count) for recovery before the conv closes. The `capture-turn.sh` hook is unchanged — it already tags
every line with its conv correctly.

### DEC-046-2 — read-only reference repos attach via `additionalDirectories`, not launch `--add-dir`

The read-only reference repos `fg` and `frasergorrie` attach to the `fgw` session through
`permissions.additionalDirectories` in `fgw-26-docs/.claude/settings.json` (`["../fg","../frasergorrie"]`),
not via the launch command's `--add-dir` flags. The `fgw` alias is slimmed to `--add-dir ../fgw-26` (the
actively-edited website repo) only.

### DEC-046-1 — Surfacing rule strengthened + `check-routing.sh` enforcement (refines `DEC-008-2`)

Strengthen the CLAUDE.md "Surfacing & guards" rule: (1) the words *route / routing / routed /
surfaced* assert a destination — writing one without the concrete artifact edit it names, landed the same
turn, is the same empty gesture as "flag"; (2) a live/unresolved caveat must go to the hopper as a `- [ ]`
line (or a board row) — "surfaced inline" is **not** a valid disposition for one, and inventing a
disposition (e.g. "no durable record needed") to dodge the hopper is barred; "surfaced inline" is reserved
for a caveat mitigated the same turn or a pure visible-only aside. Enforced by a new `check-routing.sh`
Stop hook that blocks (exit 2) when a disposition phrase appears in a turn with no pending edit to
`HOPPER.md`/`CURRENT-TASKS.md`.

### DEC-045-4 — `✎ ANECDOTE` token for REQUIRED author insertions (distinct from `✎ OPTIONAL`)

Introduce a `✎ ANECDOTE (Fraser)` HTML-comment token for **required** first-person author
insertions, separate from the existing droppable `✎ OPTIONAL (Fraser)` token. The pre-flip strip gate (which
greps `✎ OPTIONAL`) deliberately does **not** match `✎ ANECDOTE`, so a required insertion can't be silently
swept at flip; each `✎ ANECDOTE` is instead a tracked pre-flip **blocker** (hopper) and ships empty only if
forgotten.

### DEC-045-3 — the future PLANNING guide folds in the "need"/discovery gap (one guide, not two)

The "need"/discovery guide seeded by `DEC-044-1` is **folded into a single future PLANNING
guide**. The Steering guide's new "Don't I just need a better plan?" section foreshadows that one guide.

### DEC-045-2 — Steering title's last word `mean` → `meant` (past tense)

The Steering guide title's last word changes from "mean" to "meant": *"How do you get AI to
build what you actually meant?"*. Slug and body unchanged.

### DEC-045-1 — agent-discoverability initiative: start nothing now, revisit at Conv 055

After the Conv-045 `[AGENT-DISCOVERY-WATCH]` refresh and the first `AGENT-DISCOVERABILITY.md`
§10 action-plan assessment, **start none of the agent-discoverability rows now**; the initiative stays dark
behind the content-home flip + `[PROD-DEPLOY-BAN]`. Revisit the full plan at the next watch (**Conv 055**),
re-weighing `[DATA-PRIVATE-SCHEMA]` (the one unblocked, standard-risk-free row) and the **`ai-agent.json` L1
commitment** (manifest namespace now unconverged — `ai-agent.json` an also-ran vs A2A AgentCard; three specs
contest `/.well-known/agent.json`).

### DEC-044-2 — `[GOOGLE-SERVICES]` check: filter to submitted pages + Nov-9 floor; push + track indexing

Every `[GOOGLE-SERVICES]` cadence check (not just a health scan) now: (a) filters the Pages
report to **All submitted pages** so the self-healing old-URL 301 ghosts drop out and are never re-reported;
(b) treats **Nov 9** as the crawl floor (sitemap submitted Nov 8, so only Nov-9+ fetches count as real);
(c) reports **exactly which real pages were crawled and when, which have issues, and what to do**. The
operator's standing lever against crawl-stall is **manual URL-Inspection → Request indexing** on priority
pages, **logged per push** so the next check can judge whether it worked.

### DEC-044-1 — Steering guide's thrust is "mean" (transmission gap); "need" (discovery gap) is a separate future guide

The Steering guide is about the **transmission gap** — intent you hold but didn't voice, which
the AI can't read; the skill is articulation ("say the quiet part out loud"). Its title/description/snippet
revert `need`→`mean` (undoing the Conv-043 title change), re-aligning with the body and slug (already
"mean"). The **discovery gap** — what you'll actually use and that fits the job but can't pre-specify even to
yourself, surfacing only as you exercise the build — is named **"need"** and reserved for a **separate future
guide** (seeded in the hopper).

### DEC-043-4 — Entity naming: seat "AI-built software" across guides (F1); keep pillar-signature phrasing distinct

"AI-built software" is seated as the shared **subject noun** in the Steering and Deciding
guide bodies (one natural insertion each). "Worthy companion to AI" stays **Steering-only** (its pillar's
signature), and the "bring someone in" vs "second opinion / second set of eyes" variance is left as-is —
Trust (final, and ruled "leave its help content as-is") is not reopened.

### DEC-043-3 — Per-piece JSON-LD: Article/BlogPosting + FAQPage, Q&A auto-extracted from the page

Guides and blog posts emit per-piece JSON-LD in the detail-page `slot="head"` via a reusable
`components/ArticleJsonLd.astro` (+ `lib/articleJsonLd.ts`): an `Article` (guides, **undated**) or
`BlogPosting` (blog, dated) + a `BreadcrumbList` + a `FAQPage`. The FAQ Q&A is **auto-extracted from the
on-page body** — question = each `?`-ending H2, answer = that section's opening paragraph, and when the
opening is a lead-in ending on a colon it reads on to the next H2 so the answer is complete — never
hand-authored. `author`/`publisher` reference the site-wide `#fraser`/`#meristics` nodes (already emitted by
`Layout.astro`) by `@id`.

### DEC-043-2 — Card copy and SEO/GEO snippet are decoupled fields

The guide (and blog) `description` frontmatter is the **on-page card blurb** — evocative,
evoke-and-stop register. A new optional `snippet` field is the **search/GEO meta** text — direct-answer,
keyphrase-forward, in Fraser's voice — feeding `<meta name="description">` + `og:description` +
`twitter:description` via `snippet ?? description`. The card keeps `description`.

### DEC-043-1 — Guide content-art layout: two-column sticky aside, dark thin border, fixed square below 1024

The guide renders a two-column layout at ≥1024px — prose in the main column, the square image +
glossary in a **sticky right aside** (mirrors `.case-grid`); the full-plate colophon + provenance stays
full-width at the foot. Square and colophon carry a **1px `--ink`** (dark, thin) border. The in-page square
is a **fixed 320px** below 1024 (matching the aside width, continuous across the breakpoint), going fluid
only below ~360px; it fills the 20rem aside at ≥1024.

### DEC-042-2 — Image storage + provenance: single-repo, co-located provenance.json + one central schema

Every source image used (or planned) gets a folder `fgw-26/src/content/images/<id>/` holding
the archived original + **every kept treatment** (full-res masters) + a co-located `provenance.json`,
validated by **one central Zod schema** (the `images` content collection; folder name = the id via
`generateId`). Schema is **one source → many treatments** (`name`/`file`/`role`/`usedOn`/`derivedFrom`/
`crop`/`cleanup`/`conv`/`date`); failed experiments are **excluded** (they live in scratch + the conv
record). Everything in **one repo** (`fgw-26`), one copy, no cross-repo sync. `guides` gained an optional
`image` reference; `guides/[slug].astro` renders the `square` treatment in-page + the `colophon` at the foot
(name + PD credit), glob-importing the treatment files so Astro optimizes them at build.

### DEC-042-1 — Guide/article imagery: cleaned public-domain line engravings (square tile + colophon)

Per-guide/article illustration comes from **public-domain natural-history line engravings**
(BHL/Wikimedia/Wellcome — e.g. Lister's *Historiae Conchyliorum*), **cleaned as a raster engraving** (gentle:
grayscale + a mild `contrast-stretch` + a warm duotone; no flat-field), presented as a **square detail crop**
in-page (operator picks the diagnostic feature) + the **full plate in a foot colophon** (species name +
public-domain credit). Text is removed by **cropping** (captions sit in the plate margins), not inpainting.
**No light/dark theming** (fixed background). O'Reilly is loose inspiration only.

### DEC-041-2 — Content-media policy: no byline, optional updated-date, optional on-page hero

How content pieces (guides + blog) handle attribution, dates, and images. (a) **No visible
byline** anywhere; authorship is carried in JSON-LD only (a `Person`/`author`, owned by
`[SITE-STRUCTURED-DATA]`) — no `author` field in either schema. (b) **Dates:** guides stay **undated**;
blog keeps `pubDate` and gains an **optional `updatedDate`** (renders "Updated <date>", feeds
`dateModified` in the deferred per-post JSON-LD). (c) **Images:** optional `image()` **hero on blog posts
only** (schema object: `src` + required `alt` + optional `caption`/`credit`), rendered as an **on-page
adornment** atop the article and **not** wired to `og:image` (shares keep the branded 1200×630 card in
`Layout.astro`); plus `.prose img` styling for inline markdown images. Guides stay text-only. Any
third-party image needs alt + a visible credit.

### DEC-041-1 — Inline prose links unified on a shared `--link` token (semibold, no underline)

All inline prose/content links across the site share one treatment: a new `--link` token
(`light-dark(#b23a0b, #f6b85e)`) + `font-weight: 600`, no underline. Both `.prose a` (markdown bodies) and
`.text-link` (hand-authored inline links) point at it; `.text-link` drops its former underline to match;
hover standardized to `--ink`. `.prose img` added alongside.

### DEC-040-4 — Voice-balance rules: conjunction cap (~2 each) + metaphor surface-and-rule

Two standing content voice guidelines, recorded in `VOICE.md`. (a) **Sentence-initial
conjunctions** ("And"/"But"/"So"): a guideline of **~2 of each per article** (not a hard cap, not 2
total); CC audits a piece, presents a per-type summary, and the operator rules which to keep vs. reword.
(b) **Metaphors / clichéd "pull-back" phrases**: **no hard cap** — CC audits and **highlights the
unexpected/distinctive ones** (vs. mild expected phrasings), the operator rules each; structural metaphors
(a whole analogy, the core hook) are the spine and kept. Both serve one aim: the **balance** of
transitions/contrasts/emphasis that keeps the reader feeling talked to directly — not mechanical counting,
never about provenance (a CC-written sentence can stay; an operator-written one can be the one reworded).

### DEC-040-3 — Guides carry an optional end-of-page glossary (frontmatter + template)

Guides may define an optional **`glossary`** array in frontmatter (`term` + `definition`),
rendered as a **small, muted block** (hairline top rule) at the very bottom of the guide by `[slug].astro`,
only when present. The Trust guide seeds four terms (Edge case, Happy path, Silent failure, Automated test).

### DEC-040-2 — Editing working-mode: improve in-voice, surface candidates, watch audience-drift

The cadence for CC editing pre-curated content. (a) When applying a `P#S#` edit, CC is **free
to normalize and improve the prose while keeping the voice** (consulting `VOICE.md`/`PERSONA.md`); the
operator says **"verbatim"** for a literal replacement. (b) CC **notices good turns of phrase / deliberate
voice departures**, surfaces them (inline, or a `VOICE-CANDIDATE` hopper line mid-flow); operator-approved
ones land in `VOICE.md`'s accretion section. (c) CC **watches for audience-drift** (teaching coders inside
buyer copy), **reframes to the buyer**, and **preserves the coder-angled material** in
`_cc/for-builders-tidbits.md` (a capture bin toward a rare, separate "for builders" article). The
buyer/coder line is blurred (these buyers have built with AI) — the real divider is **vernacular**, not
concept (recorded in `PERSONA.md`, refining `DEC-036-2`).

### DEC-040-1 — Content coordinate-view tool + `P#S#` edit-addressing convention

Build **`scripts/number-content.mjs`** (fgw-26): it prints a guide/article with a positional
address on every block (`P#`) and sentence (`S#`), computed on demand and **never stored in the content**.
The operator points CC at an exact edit site ("change P2S4 to read …"); CC edits the clean source and
reprints the view. An `npm run number` alias is added.

### DEC-039-1 — Content home built dark; one `CONTENT_HOME_LIVE` flip switch

Build the `[SITE-CONTENT-HOME]` guides + writing surface in `fgw-26` but keep it **dark**
until the first cornerstone guide (and first article) are finalised and approved. One boolean
`CONTENT_HOME_LIVE` (consts.ts) drives `noindex`, sitemap exclusion, and (DEC-039-4) nav/footer
visibility; `[slug]` routes stay draft-filtered so a prod/staging build generates only approved pieces
(drafts still preview in `astro dev`). Per-piece JSON-LD (`CreativeWork`) is deferred to
`[SITE-STRUCTURED-DATA]`, with a clean `slot="head"` hook left on the detail pages.

### DEC-039-2 — Production deploys banned until the content home is finalised (fail-closed)

No **production** deploy until the first article + all three guide pages are finalised.
Enforced technically: `scripts/assert-prod-deploy-allowed.mjs` runs first in the `deploy` script and exits
non-zero while `PROD_DEPLOY_BANNED` is true; `deploy:staging` does **not** call it (staging deploys as
usual).

### DEC-039-3 — Content-home IA: "Guides" + "Writing", single-purpose pages, `/blog/` → `/writing/`

The content home is two single-purpose sections bound by cross-links, not a mixed index:
**`/guides/`** (label "Guides") holds the undated cornerstones; **`/writing/`** (label "Writing") holds the
dated articles, renamed from `/blog/`. One nav entry, "Guides" → `/guides/` (which leads with the
cornerstones + a "Latest writing" teaser); "Writing" is reached from the guides hub, each guide's related
list, and a footer link. Each article up-links to its pillar guide; each guide lists related articles.

### DEC-039-4 — Content-home nav/footer links gated `CONTENT_HOME_LIVE || DEV`, committed

The nav + footer content-home links render only when `CONTENT_HOME_LIVE ||
import.meta.env.DEV` — shown in `astro dev` and once the flag flips, hidden in prod/staging builds while
dark — so they are **committed as ordinary code** rather than kept as uncommitted working-tree
"dev-preview" edits reverted each conv.

### DEC-039-5 — Nav trimmed: drop "Home", keep Phases (Phases also added to the footer)

Drop the "Home" item from the top nav — the brand logo/wordmark already links home — and keep
Phases. Nav = Work · Guides · Method · Phases · About · Contact. Phases is also added to the footer (it was
the one main-nav page missing there).

### DEC-038-1 — Posting-plan channel & funnel strategy (`reference/CHANNELS.md`)

Stand up the X + LinkedIn posting plan as a durable **channel/funnel reference**,
`reference/CHANNELS.md` — a third content axis beside `PERSONA.md` (who he is) and `VOICE.md` (how it
sounds). It sets: two funnel entries — **word of mouth** (traditional, unpredictable) + **inbound
discovery** via search/GEO (cultivated secondary, DEC-038-2); the social channels as a
**confirmation/qualification layer** (not cold acquisition), with the site's evergreen content the one
acquisition surface; channel roles — **LinkedIn** primary (positioning/credibility), **X** downstream echo
(personality), **Website** (qualify/convert + content home); cadence — **biweekly LinkedIn, opportunistic
X**; pillars — **Trust / Steering / Deciding** + a 40-years **Judgement** thread; sourcing — capture habit +
case-record mining + de-identified project drip; workflow — **CC drafts → operator approves → publish**,
write-once-then-distribute.

### DEC-038-2 — Secondary funnel entry: inbound discovery (search + GEO), not referral partnerships

Diversify the top of funnel with **inbound discovery** — buyer-education content found via
search and AI assistants — as the cultivated second entry point.

### DEC-038-3 — Content home: guides + blog, hub-and-spoke

Build the content home as undated cornerstone **guides** (one per pillar — the GEO/SEO
acquisition backbone) + a dated **blog** (the "alive" stream and the owned home for
write-once-then-distribute to LinkedIn/X), with posts linking *up* to the guides.

### DEC-038-4 — Editor model reaffirmed: CC is sole editor of every file; per-project, operator approves

CC makes **every file edit** in this project (process, governance, and — with operator approval
before publish — site/deliverable copy); the operator **directs or approves** and does **not** edit files.
Standing for this project, **adopted per-project on onboarding** — not a blanket all-projects rule, and does
not preclude the operator editing directly in a project that hasn't adopted it.

### DEC-038-5 — Em-dash policy: all-content sanity check (surface before publishing), not a ban

Before publishing *any* new content (site page, blog, guide, LinkedIn/X post), CC **surfaces
every em-dash** for the operator to rule; em-dashes are **not banned**. Existing vetted copy stands. Also:
prefer complete sentences over fragment pile-ups on social (one rhetorical question is fine).

### DEC-038-6 — OG share card names the subject + carries a headshot (supersedes `DEC-031-5`)

Rebuild the sitewide OG/Twitter card (`public/og-image.jpg`, 1200×630 JPEG,
`summary_large_image`) from a **durable HTML source** (`_cc/assets/og-image.html`, headless-Chrome render +
`sips`) that **names what is built** ("Custom Software"), adds **"MSc"** (eyebrow treatment) + **"Over 40
years"**, uses **"Built with AI for speed / Steered by me for quality"**, and includes a **circular
headshot**. `og:image:alt` updated to match.

### DEC-038-7 — No X Premium

Keep X free/lean; do not buy Premium.

### DEC-037-6 — `DEC-024-1` affirmed: CC surfaces site-copy edits for approval (the balk was right)

`DEC-024-1` stands. The operator is the **approver** of site/deliverable-copy changes; CC
presents the exact change for approval rather than editing site content silently. When the operator
explicitly directs it and the exact wording is already approved in chat, CC may apply the edit, but still
shows it. Process/working files (`_cc/*`, board, hopper, `DECISIONS.md`) are outside `DEC-024-1` — CC
maintains them directly, as always.

### DEC-037-5 — Deactivate the stranded Meristics LinkedIn Company Page

Deactivate the Meristics LinkedIn Company Page (operator executed), orphaned after the
Conv-036 makeover repositioned the profile to "Fraser Gorrie · Self-employed".

### DEC-037-4 — Trailing-slash URLs: keep the slash, align internal links

Keep the site's **trailing-slash** canonical form (`/about/`) and fix the internal links
(written as `/about`) to include the slash — rather than switching the whole site to no-trailing-slash
URLs.

### DEC-037-3 — `/about` AI framing: drop "unreliable", keep candor where it's paired with the human-skill answer

On `/about`, reframe "a powerful, **unreliable** tool" → "a powerful tool" (drop the
defect-label), aligning with the persona's "worthy companion to AI" positioning. Leave the "confidently
wrong" candor on `/method` and `/llms.txt` **unchanged**.

### DEC-037-2 — Site client-geography: "US, Canada and Europe"

Add Europe to the site's client-geography statements to match the Conv-036 LinkedIn copy —
in `history.astro`, `llms.txt.ts`, and the homepage JSON-LD `areaServed` (`Layout.astro`). Deployed live.

### DEC-037-1 — X.com profile makeover (educating front door, inherited direction)

Reworked the X.com profile **live** to the same "educating front door" direction + buyer
audience as LinkedIn (`DEC-036-1`/`-2`): display name **"Fraser Gorrie, MSc 🇨🇦"** (MSc science nod + 🇨🇦 for
the Canada signal); a **concise bio** — "Software developer, over 40 years. Helping you get software worth
trusting out of AI." — seasoning kept quiet, the education angle reserved for *content* not the bio; a new
warm-dark brand **header** ("SOFTWARE DEVELOPER · 1982 → AI") re-rendered at X's 1500×500, replacing the
old "2 Paths / Done For You / Done With You" sales banner; kept location/website/photo; kept the current
pinned post, deferring a deliberate buyer-facing pin to `[POSTING-PLAN]`.

### DEC-036-3 — `reference/PERSONA.md` as the standing persona/audience reference

Create `reference/PERSONA.md` — Fraser's outlook, approach, propensities, and audience — as
the standing reference consulted (alongside `reference/VOICE.md`) for **all** social-media and website
content work. Registered via a new `## References` pointer in `CLAUDE.md`.

### DEC-036-2 — Social/educating audience: buyers, not builders

The audience for the social presence + educating content is **buyers** — business
owners/operators who need apps and are commissioning/buying AI-built software — explicitly **including
those who have tried to build with AI themselves** (the site's straw-man → tin-man → steel-man
self-qualification arc). Not professional programmers serving their own clients.

### DEC-036-1 — Social/LinkedIn positioning: the "educating front door"

The social presence mirrors the **site's** voice + brand and acts as a top-of-funnel that
**educates/teaches** (demonstrating judgement), routing people to `frasergorrie.com` for depth + proof.
The LinkedIn profile dropped the prior sales framing ("2 Paths / Done For You / Done With You", bold-unicode)
for the site's understated, candid register.

### DEC-035-4 — Port the fps inline-trigger cadence mechanism into `/r-start`

Add a "Cadence checks" block to `/r-start`'s pre-computed context (arithmetic on
`CONV-COUNTER`) plus a Step 6 instruction to surface each line verbatim — `DUE` becomes the conv's
recommended action; the trigger only *surfaces*, never runs the work. Two triggers: `[GOOGLE-SERVICES]`
due when `n%3==2 && n≥38` (every 3 convs from 038), `[AGENT-DISCOVERY-WATCH]` due when `n%10==5 && n≥45`
(every 10 from 045).

### DEC-035-3 — Pursue agent-discoverability as a tracked initiative

Pursue being found and answerable by AI agents as a first-class initiative, home doc
`AGENT-DISCOVERABILITY.md` (repo root). Layered: L0 be-extracted-correctly → L1 JSON-LD `Person` +
`ai-agent.json` manifest → L2 a remote MCP server on the Cloudflare Worker (query tools incl.
`evaluate_fit`) → L3 Web Bot Auth + lead capture. Discovery via the official MCP registry + directories.
Public profile facts captured: Ontario/Canada → serves North America; native/fluent English; Eastern
Time.

### DEC-035-2 — Agent-answer data model: a `.private` schema + parameterized prose

Gated data in `src/data` lives under a per-record `.private` key; a single `toPublic()`
boundary strips it and feeds both the rendered site and any MCP tool (default-deny). Target **100%
structural masking** — relational guards (no testimonial→case bridge; target language never named) made
structural by keeping sensitive values only under `.private`, never as public fields. Load-bearing prose
facts (e.g. project cost range) are parameterized out of page text into `src/data`.

### DEC-035-1 — `.btn-secondary`: 3:1 border + translucent-ink hover

`.btn-secondary` reads as a button via a 3:1 resting border (`--line` → `--field-border`)
and a hover that is a translucent ink overlay — `background-color: color-mix(in oklab, var(--ink) 8%,
transparent)`.

### DEC-034-2 — `[SITE-HEADER-TITLE]`: reveal the page title in the sticky header on scroll

Implement `[SITE-HEADER-TITLE]` as an explicit per-page `headerTitle` prop (threaded
`SiteLayout` → `Nav`), revealed by an `IntersectionObserver` on the page H1 once it scrolls above the
sticky bar. It shows **inline beside the brand at ≥1024px** and as a **full-width second row inside the
sticky header below 1024px**, styled as an **eyebrow** (uppercase, ember `--accent-strong`),
**left-aligned**. Home omits the prop, so no reveal there.

### DEC-034-1 — Masking exception: the Gabriel Rymberg testimonial may name Gabriel + the Center for Unity

Gabriel Rymberg's live testimonial (home mask-safe pull-quote + full named quote on
`/testimonials`, `#gabriel-rymberg`) names **Gabriel + the Center for Unity** under a deliberate
**testimonial-only** exception to the standing masking guard (`DEC-023-3`). The exception is bounded: the
`translation-platform` case stays de-identified, no case-study link bridges the named testimonial to that
case, the target language is never named anywhere, and `discover-jesus`/`discover-the-ub` are unchanged.

### DEC-033-2 — robots.txt single-source: disable Cloudflare Bot Preference Sync

Resolve the live `robots.txt` inconsistency by disabling Cloudflare's **Bot Preference Sync**
(the managed-robots.txt prepend, in the zone's AI-Crawler-access-policies panel), making the repo's own
`robots.txt.ts` the single published source. Do **not** reproduce Cloudflare's broader training-UA block
list into the repo.

### DEC-033-1 — Turnstile rendered "interaction-only" to hide the contact-form widget

The contact-form Turnstile widget renders with `appearance: "interaction-only"` so the box
stays hidden for a visitor who passes silently, surfacing a challenge only when Cloudflare judges one
needed. Server-side `siteverify` + the honeypot are unchanged.

### DEC-032-7 — `/r-hopper` gains a Carry disposition

`/r-hopper`'s per-item ruling adds a 4th option, **Carry** (`D`): leave the item in the
hopper untouched to ride to the next conv. "Save/keep for next conv" means Carry, not Promote.

### DEC-032-6 — Auto-mode denial → notify the operator and wait

On an auto-mode classifier denial, tell the operator it blocked the action and wait for
direction — no self-chosen workaround (`!<command>`, disabling auto-mode) and no retry.

### DEC-032-5 — Old-URL redirects: in-repo 301s, trailing-slash targets, fg-only

The URLs the fgw-26 rewrite changed/dropped from the previous live site (`fg`) get 301
redirects in `astro.config.mjs` → `_redirects`: `/how-i-work`→`/method/`, `/services|/web-dev|/ai-coaching`
→`/work/`, `/terms`→`/privacy/`, `/blog`→`/` (provisional). Targets carry trailing slashes (single hop).
The 2023 `frasergorrie` legacy URLs are **not** covered.

### DEC-032-4 — Routes are production-only; a deploy guard enforces it

Worker `routes` (apex custom domain + `www` route) live only in the top-level (production)
`wrangler.jsonc`; `env.staging` sets `routes: []` + `workers_dev: true`. `assert-worker.mjs` refuses to
deploy any non-prod build (`name !== "fgw"`) that carries routes.

### DEC-032-3 — Image brown-band fix: absolute-fill the `<img>`

`.hero-portrait` / `.headshot` / `.case-mockup` images are `position:absolute; inset:0`
inside their positioned box (keeping `object-fit:cover`), instead of relying on `height:100%`.

### DEC-032-2 — Contact form: inline handler re-bound per navigation

The contact form's JS enhancement is `is:inline` and re-binds on every `astro:page-load`
(idempotency guard `form.dataset.enhanced`); the `<form>` gets `data-astro-reload`.

### DEC-032-1 — DNS cutover: config-as-code, zone already on Cloudflare, email preserved

`frasergorrie.com` is cut to fgw-26 by binding the apex as a Worker **custom domain**
(`wrangler.jsonc` top-level `routes`, config-as-code) and `www` as a Workers **route** on its existing
proxied CNAME; the app redirects `www`→apex. The zone was **already active in this Cloudflare account**
(Namecheap NS already point to Cloudflare) → **no nameserver change**; MX + SPF/DKIM/DMARC TXT are a
different record type and left untouched.

### DEC-031-8 — Turnstile gates the cutover; explicit-render widget + fail-closed server verify

Cloudflare Turnstile on the contact form is a **cutover gate** (operator ruling at `/r-hopper`).
The widget renders *explicitly* and re-renders on every `astro:page-load` (survives view-transition nav);
`api/contact.ts` verifies the token via siteverify **fail-closed**, *after* field validation; the public
site key is in `consts.ts` (`TURNSTILE_SITEKEY`), the secret a Worker secret (`TURNSTILE_SECRET_KEY`, in
`wrangler.jsonc` `secrets.required` + `.dev.vars`).

### DEC-031-7 — A completed board row is deleted to the tags line, not archived inline

When a task completes, its `CURRENT-TASKS.md` row is **deleted** and the task drops to a
one-line `## ✅ Completed (tags)` entry; the detail lives in commit messages, `DECISIONS.md`, and
`docs/convs/`. The board shows only live work.

### DEC-031-6 — Staging stays mirrored to production until the domain cutover

Until `frasergorrie.com` is cut over, every production deploy is mirrored to staging (and
vice versa) so the two serve identical builds — only the intentional env differences remain (staging
`noindex` + GA gated off). Operator instruction; expires at cutover.

### DEC-031-5 — ⛔ superseded by `DEC-038-6`

### DEC-031-4 — Image optimization via astro:assets `<Picture>`

The two heavy rasters (`fraser.jpg` 335 KB, `redline.png` 352 KB) go through astro:assets
`<Picture>` (AVIF/WebP + resized fallback), right-sized per placement; `fraser.jpg` moved `public/` →
`src/assets/`; SVG mockups pass through; the `<picture>` wrapper is unwrapped with `display:contents` so
existing `object-fit:cover` sizing holds; the JSON-LD `image` single-sources the imported asset's `.src`.

### DEC-031-3 — Go-live split into two steps; reversible prod worker early, DNS cutover last

`[SITE-GO-LIVE]` splits into **step 1** (deploy the production worker + prod `EMAIL_TO`,
verify on `*.workers.dev` — reversible, domain untouched) done now, and **step 2** (custom-domain binding +
DNS cutover — irreversible) done **last**, after `[SITE-PERF]` + `[SITE-OG-IMAGE]`. Critical path re-sequenced.

### DEC-031-2 — GA4 is production-only; page_view sent manually on astro:page-load

GA4 (`G-EH3RJTF0VE`, lean gtag, no banner — `DEC-030-3`) renders **only in production**
(`!isStaging`). Because the site uses `<ClientRouter>`, the automatic page_view is disabled
(`send_page_view:false`) and one is sent manually on every `astro:page-load`. `/privacy` was rewritten to
name GA + an opt-out, the lede softened, stale no-analytics/legal notes dropped.

### DEC-031-1 — Social links: X as `x.com`; footer brand marks + JSON-LD `sameAs`

`[SITE-SOCIAL]` adds X (`x.com/frasergorrie`) + LinkedIn (`linkedin.com/in/frasergorrie`) to
the footer (inline fill-SVG brand marks, `sr-only` labels) + a `sameAs` array on the Person JSON-LD.

### DEC-030-6 — `/work` case layout: hoist the visual + benefit above the prose on mobile

The `/work/<slug>` case page is a 3-part grid — `.case-lead` (mockup/diagram/segment-table +
the one-line benefit), `.case-main` (prose), `.case-extra` (Built-with tools). Mobile (flex-column, DOM
order) stacks **lead → prose → tools**; desktop uses `grid-template-areas` ("main lead" / "main extra") to
reassemble the prior sticky two-column sidebar unchanged. `CaseExtras.astro` gained a `part` prop
("lead" | "tools") to render the two groups into their slots.

### DEC-030-5 — NODE-FLOOR: guard `typecheck` with a pretypecheck node check

Added `pretypecheck: node scripts/check-node.mjs` to `fgw-26/package.json` so `npm run
typecheck` fails with the clear "run `nvm use`" message on Node below the engines floor, matching the
existing `predev`/`prebuild` guards. The repo `.nvmrc` (24.22.1) already existed.

### DEC-030-4 — The Tooling statement ships on the home page only

Fraser's summative tools statement ("The tools I reach for" — Claude Code/Claude first;
comfortable with OpenAI + Codex; open-source LLMs on personal work; third-party in-app tools the client's
choice) ships as a Home section (eyebrow + h2), single-sourced. The `[SITE-TOOLS]` dedicated-page idea
stays parked.

### DEC-030-3 — GA4 as the analytics provider, lean and banner-less

`[SITE-ANALYTICS]` will wire **Google Analytics 4** into the Layout `<head>` and rewrite the
`/privacy` "Analytics and cookies" section with it (the two move together), mirroring the current live
site's approach in `fg`: a basic `gtag` snippet, **no consent banner**, with a plain privacy disclosure.
Blocked on the real `G-XXXXXXX` Measurement ID (operator standing GA up "today"; `fg` carried only a
`GA_MEASUREMENT_ID` placeholder).

### DEC-030-2 — Drop the `/privacy` legal-review go-live gate

The pre-production **legal review** of `/privacy` (CC-drafted, Conv 027) is removed as a
`[SITE-GO-LIVE]` gate — the operator deems the policy adequate and does not want a lawyer.

### DEC-030-1 — WCAG AA remediation: three fixes, with a scoped form-border token

Three WCAG AA gaps found in the `[SITE-A11Y]` review were fixed: **F1** input/textarea
placeholder colour `--faint`→`--subtle` (2.9:1 → 5.2–5.4:1, WCAG 1.4.3); **F2** a new `--field-border`
token (`light-dark(#8f8169,#7a7161)`, 3.1–3.7:1, WCAG 1.4.11) scoped to `.input/.textarea/.select`; **F3**
contact-form per-field error association — `aria-describedby` → a `field-error` slot, with blur-time
`aria-invalid` + a plain-language message cleared on valid input (WCAG 3.3.1).

### DEC-029-5 — Suppress the unfulfilled AI-era testimonials behind a reversible flag

The two AI-era testimonials (the home "Recent testimonials" band and the `/testimonials`
"In the AI era" section) are suppressed behind a `showAiTestimonials = false` flag in `index.astro` +
`testimonials.astro` — markup left intact; the `/testimonials` lede is flag-gated to a single-group
wording. The quotes never arrived from the two clients and may not. Restore = add a real signed-off quote
to `testimonials.json` and set the flag `true`.

### DEC-029-4 — Unique per-page meta descriptions for the pages that inherited the default

Home, About, Method, Contact, and Phases each get their own `description` (previously they
inherited a generic default predating the Conv 017/018 home rework). History/FAQ/Testimonials already had
their own; minor pages (Work, Privacy, etc.) keep the default.

### DEC-029-3 — Stop asserting honesty in copy; keep describing a candid record

The four assertion-type "honest/honestly" instances were reworded — FAQ h1 + its meta
description → "straight answers"; "Honestly," dropped in the `this-site` case; `/llms.txt` `/faq` note →
"Straight answers". The descriptive uses ("an honest record", "the honest account", "name its limits
honestly") are kept.

### DEC-029-2 — Execute the UK-spelling sweep site-wide, incl. metadata and the client-approved cases

The `DEC-028-2` UK standard was swept across all visible prose **and** the metadata layer
(page title, default meta description, JSON-LD, `/llms.txt`): judgment→judgement, organiz*→organis*,
modernization→modernisation, recognized→recognised, formalizing→formalising. The sweep **includes the four
client-approved Work cases** — a spelling standardisation is treated as a non-substantive copy-edit that
client content sign-off does not freeze. Left untouched: the `/record` transcripts (`DEC-014-1`, verbatim
auditor output), developer code comments, and the schema.org vocabulary keywords
`parentOrganization`/`Organization`.

### DEC-029-1 — Reconcile non-home vertical rhythm by reducing the global section rhythm

`--section-rhythm` reduced from `clamp(4rem, 8vw, 8rem)` to `clamp(3rem, 5vw, 4.5rem)`,
applied uniformly to all `.section`/`.band` edges (below the header, between sections, above the footer).
Home keeps its 2.5rem `-tight` override.

### DEC-028-2 — Site-wide spelling variety standard = UK English

The site standardises on **UK English** spelling. This conv fixed "judgment" → "judgement"
on the FAQ ("too old" answer) and Testimonials (pre-AI intro); a site-wide sweep for any remaining US
forms (-ize, color, etc.) is promoted into `[SITE-CONSISTENCY]` (part 6).

### DEC-028-1 — FAQ accordion legibility: lift the group headings and bar the open answers (scoped, not indented)

On the FAQ, group headings are lifted — weight 700 + a 2px accent underline rule
(`.faq-group h2`) — and open answers carry a 2px left accent bar (`.faq-a`). The same heading rule is
reused for the Testimonials time-period headings (`.testimonial-period-h2`). The treatment is kept
**scoped** to these grouped pages; other pages' section headings stay on plain `text-h3`.

### DEC-027-6 — Contact email unified to `fraser@frasergorrie.com`

`EMAIL_FROM` (in `wrangler.jsonc`, both the default and staging envs) and the contact page's
no-JS mailto fallback are both set to `fraser@frasergorrie.com`, replacing `fgw@frasergorrie.com` and a
`hello@frasergorrie.com` placeholder respectively. Verified **end-to-end on staging** this conv: Resend
accepts the sender (the whole `frasergorrie.com` domain is verified — `signed-by frasergorrie.com`),
the mail is delivered to the inbox, and `reply-to` carries the submitter's own address.

### DEC-027-5 — Method's per-section heading icons removed, for prose-page consistency

dropped the four decorative `<h2>` icons (lock / pie / document / alert) on `/method`; its
headings are now plain, like every other prose page (About, History, Phases, FAQ, Privacy). Removed the
now-unused `Icon` import and the dead `.method-h2` / `.method-icon` rules from `global.css`.

### DEC-027-4 — The contact API gets the first backend-endpoint test suite; a convention for where such tests live

added `src/pages/api/_contact.test.ts` — 12 vitest tests over the `/api/contact` route
(required-field validation, email-shape rejection, honeypot fake-success, `503` when unconfigured, the
Resend POST payload + success, `502` on Resend failure, the no-JS `303` redirects, `GET` → `405`). It runs
in the **node** vitest environment (per-file docblock) with `cloudflare:workers` (`env`) and global
`fetch` mocked, and is **underscore-prefixed** so Astro's file-based routing does not turn it into a route
— an un-prefixed `*.test.ts` under `src/pages` prerenders as an endpoint and breaks the build (hit this
conv).

### DEC-027-3 — A `/privacy` page now; no standalone ToS; a liability disclaimer folded in

shipped a footer-tier `/privacy` page describing the **actual** fgw-26 data flow (contact
form → Cloudflare edge → Resend email; no database; no analytics / cookies currently), with a short
**liability disclaimer** folded in ("provided as is… nothing is a professional commitment until it's set
out in a written agreement") and a footer "Privacy" link — and **no** standalone Terms of Service. The
"Analytics and cookies" section is a stub to revise when `[SITE-ANALYTICS]` wires a provider.

### DEC-027-2 — Pricing shown as a qualifier: a project-scale band, not a rate card

a **$10K–$150K** project-scale band appears as a qualifying line on the Phases close (a new
"What to budget" section before the CTA) and as a new FAQ entry ("What does an engagement cost?"). Framed
as a range to self-qualify against, **not** a quote; **no hourly rate** shown. The FAQ entry **reverses**
the Conv-013 scoping that dropped pricing from the FAQ (and now feeds the `FAQPage` JSON-LD).

### DEC-027-1 — `translation-platform`'s "judgment that mattered" + frontmatter reconciled to the real arc

the case's "The judgment that mattered" section was reworked (the operator's own account)
from the old "threw a number away / matched a free baseline, wound down cleanly" framing to the real arc —
he built a DeepL-correction pipeline (calibrated twice against a human gold standard, automated for
production), but general-purpose AI **leapfrogged** the whole approach (translating near-perfectly without
it) and the client called the hiatus before he did. The frontmatter `summary` (option **B** — now signals
the overtaken / paused reality), `outcome`, and `proof` were retold to match; `problem` left as-is.

### DEC-026-3 — The other five cases' frontmatter/SEO left as-is after a consistency audit

A Conv-026 audit compared each non-Urantia Work case (`this-site`, `redline`,
`translation-platform`, `learning-marketplace`, `personal-productivity-app`) against its `summary` — which
is both the `/work` card text and the SEO `description`/`og`/`twitter` — and its dark
`problem`/`outcome`/`proof` fields. Finding: **no material inconsistency**; every field faithfully reflects
its body. The operator ruled the remaining observations — summary phrasing drifts (redline "day" vs
"afternoon"; a `learning-marketplace` stray comma), the summary-doubles-as-meta-description length overruns
(137–309 chars vs ~155–160 typical SERP truncation), and the personal-vs-client heading-convention split —
are prose / inclusion choices, not inconsistencies, and left unchanged.

### DEC-026-2 — Named-client / spiritual-theme cases use a pipeline diagram, not a product screenshot

The two public Center-for-Unity cases (`discover-jesus`, `discover-the-ub`) take a line-art
pipeline SVG in the aside (`hideMockup: true` + `diagram: "<slug>"`), not a screenshot of the live site.

### DEC-026-1 — A case study presents only Fraser's actual contribution; others' content is attributed to them

The `discover-jesus` and `discover-the-ub` cases were reframed so the writing, editing,
reading-levels, images, and (DTUB) the entire AI-written corpus are attributed to the client's team/editor,
and Fraser's case text claims only the technical pipeline + the site build. Prior framing that implied he
shared in the writing or used AI *on the content* was dropped; where AI genuinely contributed (the site
builds) it is located precisely — DJ ≈95% of the web-app rebuild, DTUB the entire Astro site.

### DEC-025-2 — A record's audit is the AI's independent read, kept verbatim — the operator does not edit its findings

When a "The record" audit is refreshed, its findings — including unflattering ones (a
fabricated-transcript miss; a sibling case page that frames work ahead of its build) — are kept exactly as
the independent read produced them. The operator ruled **keep all three** of the sharpest debits on the
explicit ground that the audit is the AI's point of view, not his to adjust.

### DEC-025-1 — `currentAsOf` record-currency field, distinct from `reviewed`

Add a required `currentAsOf` ISO-date field to the `record` collection schema, stamped on
every record. It records when a record was last **assessed current** — a date that advances even when the
audit body is unchanged — as opposed to `reviewed`, which dates when the audit was **authored**. On
refreshing `this-site` both equal 2026-11-04; the four records whose projects are complete or on hiatus
(SPT, Peerloop, fps, redline) are stamped 2026-11-04 as "assessed and held current" with no content change.

### DEC-024-2 — Optional `segmentTable` caseExtras render type (segment→sections HTML table)

A new optional `segmentTable` field on the `caseExtras` schema — an ordered array of
`{ segment, sections[] }` — rendered by `CaseExtras` as an HTML table in the case aside, in place of a
diagram. Presence of the field is the switch, handled uniformly for every case; a case gives it the aside
slot by omitting `diagram` and setting `hideMockup: true`. `translation-platform` (SPT) is the first
adopter: a generalized, de-identified segment→sections view of its pipeline (7 segments / 40 sections),
replacing its flow diagram.

### DEC-024-1 — Claude Code is the sole editor of file content; the operator never edits files directly

Claude Code makes every change to file content. The operator never edits files directly;
instead the operator conveys changes in prose and Claude Code applies them. "Section by section" is a
collaborative cadence, not solo work: usually Claude presents a section and the operator corrects or
replaces it in words, but the operator may also hand Claude a section (e.g. a paste) to change without
Claude presenting it first. Either way, Claude makes the edit.

### DEC-023-3 — translation-platform: multi-language is intent only; the target language is not named

On the `translation-platform` case, the multi-language scope is presented as **design intent**,
not delivered scope — the "ten languages" claim is de-emphasised — and the single language it was actually
developed in is **not named** on the card.

### DEC-023-2 — Every Work case opens with a "Why it matters" section

Each `/work/<slug>` case study carries a dedicated **"Why it matters"** section as its first
`##` heading — 1–2 lines stating the project's motivation (the broader need it answers) — placed before "The
problem". "The problem" is correspondingly trimmed to the *difficulty* only, so motivation and difficulty no
longer share the opener.

### DEC-023-1 — Case narration: "I" for Fraser's own calls, "we" for client-shared decisions

In Work case-study narration, first-person **"I"** denotes Fraser's own decisions and actions;
first-person-plural **"we"** denotes decisions made jointly with the client. The operator works closely with
clients on strategy, so a mix of the two within one client case is intentional, not voice drift.

### DEC-022-5 — `::selection` uses the `--accent`/`--on-accent` pair, not `--accent-tint`

The global `::selection` rule sets `background-color: var(--accent)` + `color: var(--on-accent)`
instead of the old `background-color: var(--accent-tint)`.

### DEC-022-4 — Record section → "Fraser's Role — an AI's independent audit", written third-person

Every case's on-page record summary is retitled **"Fraser's Role — an AI's independent audit"**
(from "The record — an independent read") and rewritten in third person naming Fraser (past tense), matching
the already-third-person transcripts.

### DEC-022-3 — Click-to-enlarge lightbox for case mockups (native `<dialog>`)

Case mockups open to a full-size view via a native `<dialog>` lightbox, reusing RecordMethod's
delegated-inline-script pattern (bound once on `document`, dialog looked up at click time, ClientRouter-safe).

### DEC-022-2 — learning-marketplace mockup is an illustrative, de-identified system-map SVG

The learning-marketplace (Peerloop) case uses a generated, de-identified **system-map SVG** as
its sidebar mockup (sized 2:3 to fill the box), captioned "the moving pieces are real; the connections
between them are representative, not the client's exact architecture" (label also baked into the SVG). The
old mock `.case-figure` flow diagram was removed and its SVG deleted.

### DEC-022-1 — Mockup wiring by filename convention, not a caseExtras field

Case product mockups are wired by **filename convention** — a `src/mockups/<slug>.{png,svg}`
asset is globbed and rendered as a plain `<img>` cover-fit into the 2:3 `.case-mockup` box; a labelled
placeholder shows when no file exists. Caption text comes from an optional `caseExtras.mockupCaption`.

### DEC-021-4 — A/B labels required only for options-bearing asks; open-ended `👉👉👉` questions are fine

The A/B-options rule (`DEC-002-1`, extended `DEC-005-1`) is refined: labelled `A)`/`B)` options
are required only when a `👉👉👉` question **offers options** (a fork — in practice the word "or"); a purely
open-ended question carries the `👉👉👉` anchor alone and needs no labels. `check-ab-options.sh` now allows a
label-less block that contains no standalone "or", and blocks only an options-bearing block that lacks
labels. CLAUDE.md's `👉👉👉` bullet reworded to match.

### DEC-021-3 — `paused` added to the case-status enum; translation-platform relabelled + card reworded

The `caseExtras.status` enum (set in Conv 019) gains a fourth value, `paused`. The
`translation-platform` case moves from `experimental` to `paused`, its over-long two-sentence card summary
is cut to one sentence, and the summary now opens with "Exploratory." (renders as a lead on the Work card).

### DEC-021-2 — A shared "Why this is checkable" framing line + modal above every audited record

Every audited `/work` case renders, above its "The record" CTA, a shared one-line frame —
"An independent read like this is only possible because the project is built to be examined." — with a
"Why this is checkable" link that opens a modal explaining the method that makes the audit possible: a
separate docs repo, numbered decisions (the wrong ones kept, not erased), turn-by-turn capture the AI
learns from so a documented mistake isn't repeated, and full client access to every repo. Single-sourced
in a new `RecordMethod.astro`, rendered by `work/[slug].astro` only where a `record` exists (never on the
live-link-only Urantia cases). The modal is a native `<dialog>` driven by a view-transition-safe delegated
inline script — no hydrated island.

### DEC-021-1 — The four pre-existing "The record" transcripts accepted as genuine; no re-run

The four Conv-014 "The record" transcripts (`redline`, `this-site`, `translation-platform`,
`learning-marketplace`) are accepted as genuine independent-subagent captures and left as-is — no re-audit,
no re-label. Resolves the open question `DEC-020-4` carried to this `/r-start`.

### DEC-020-4 — "The record" transcripts must be genuine independent audits (redacted), not model-composed

A case's "The record" transcript must be the verbatim output of a genuine independent read — a
fresh AI agent, given no prior conclusions, pointed at the project's own documentation — not authoring-model
prose dressed in transcript framing. For fps the read is `fps-docs` only, never `fps-sensitive`. The output
is redacted per `DEC-014-2` (typed `{braces}` + in-body legend) and may be followed by a clearly-separated
author's-response section, with the audit above left unedited.

### DEC-020-3 — Public-site copy states the confidentiality hardening present-tense and vague, though planned-not-built

The fps case states name-obfuscation and secret-encryption as present capabilities, worded
vaguely ("identifying names obfuscated, secrets kept encrypted"), with no mechanism named. fps's committed
design is egress-only **isolation** (plaintext-at-rest; `fps-docs/07 §1`); obfuscation/encryption is
planned-not-built.

### DEC-020-2 — Per-case `hideMockup` opt-out for the case-study sidebar mockup box

`caseExtras` gains an optional `hideMockup` boolean; `/work/[slug]` renders the sidebar
mockup-placeholder box only when it is unset. The fps case sets `hideMockup:true` — its diagram fills the
sidebar slot.

### DEC-020-1 — [CASE-FPS] built: the fps case, whole-system scope, generically named, with a diagram + "The record"

The `personal-productivity-app` case is built real (replacing the Conv 019 mock): scope = the
whole FPS system (two-vault corpus + local-LLM confidentiality + CLI/MCP + desktop app), not the app alone;
kept generically named ("Secure personal productivity app", slug unchanged); type `desktop application` /
status `ongoing`; a new two-tier-egress diagram; real `tools`/`benefit`; `mock:false`; and a "The record"
independent-audit block.

### DEC-019-4 — Retire the per-case motif; cards + case pages share one type→icon map

The Conv 012 per-case "motif" icon is retired. `/work` cards **and** `/work/<slug>` case-page
headers both derive their glyph from the project `type` via one shared map (`src/lib/type-icon.ts`):
website→globe, web application→blocks, server application→box, browser extension→pin, desktop application→
monitor. The now-dead `caseExtras.icon` field is removed from the schema, every `case-extras.json` entry,
and the data README.

### DEC-019-3 — Case-study pages: two-column layout with a portrait mockup sidebar

`/work/<slug>` pages become a two-column grid at `lg`: a prose main column + a **sticky** right
sidebar (`top:5rem`, clears the header) holding, top-to-bottom, a **~2:3 portrait mockup** then the benefit /
diagram / tools (moved out of the flow above the prose). Each case gets a per-case mockup **placeholder** box
(labeled with the title) until real ~2:3 screenshots land; the Client badge is mirrored under the h1.

### DEC-019-2 — /work cards surface project type, status, and client

Each `/work` card header shows the project **type** (type-driven icon + uppercase eyebrow
label) on the left and **status** (uppercase eyebrow) right-aligned; client-owned cases also carry a tinted
**"Client" pill** (left cluster, mirrored under the case-page h1). `type` (website / web application /
server application / browser extension / desktop application) and `status` (ongoing / deployed /
experimental) are **required** `caseExtras` enums; the client marker is driven by the existing `work.client`
field and shows a **generic "Client"** — never the client's name (masking).

### DEC-019-1 — Project/testimonial data keeps the markdown-prose / JSON-structured split; no unified JSON

Per-case and testimonial data keeps its current **two-store** shape: long-form prose (the
`/work/<slug>` case bodies, and the reserved blog) stays in markdown content collections; structured
attributes (per-case `type`/`icon`/`tools`/`benefit`/`diagram`, and testimonials) stay in zod-schema'd
JSON (`src/data/case-extras.json`, `src/data/testimonials.json`). We do **not** build a unified per-case
JSON record, and do not migrate the card fields (`title`/`summary`) out of markdown. The two-file authoring
rule holds: **card text = `src/content/work/<slug>.md`; structured attributes = `src/data/case-extras.json`.**

### DEC-018-3 — Home surfaces the two AI testimonials in a "Recent testimonials" band, shared + masked

The home page gains a "Recent testimonials" band rendering the two AI-era testimonials, read
from `src/data/testimonials.json` (the same source the `/testimonials` page uses, not a copy), SAMPLE-badged
via the existing `mock` flag, with a secondary "See all testimonials" button → `/testimonials`. Attributions
stay the masked role descriptors for now.

### DEC-018-2 — "Find your phase" framing: everyone starts at phase one; progression is not guaranteed

The "Find your phase" band's prose is reworded from "Most people… pass through the same three
phases" to "Everyone starts at phase one. Getting beyond it is the hard part, and far from guaranteed."

### DEC-018-1 — "Judgment in practice" re-led as a question with conceptual "It happens in…" cards

The home "Judgment in practice" band is reframed: a question lead-in ("Where does my judgment
come in?") + intro sentence, and the three concrete anecdote cards (passing-tests fault / honest-when-not-
working / measured bake-off) are replaced with three conceptual cards — "It happens in choosing between AI's
options / judging whether the tests are enough / knowing when AI lacks the context to choose" — all using one
new `scales` balance icon. Card titles are `h3` under the new section `h2`.

### DEC-017-4 — Home-only tighter, uniform section rhythm via scoped modifiers

Home section spacing is unified with two modifier classes — `.section.section-tight` and
`.band.band-tight`, both `padding-block: 2.5rem` — applied to all five home blocks, replacing the prior
band→section `pt-0` pattern. Scoped to the home page only; every other page keeps the global
`--section-rhythm` (`clamp(4rem, 8vw, 8rem)`).

### DEC-017-3 — Home experience figure reads "over 40 years"; true 44 kept in `llms.txt`; other pages deferred

On the home page the "44 years" figure (hero sub-headline + "meet Fraser" teaser) is
replaced with the static phrase "over 40 years", and the now-unused `yearsExperience` import is dropped
from `index.astro`. The exact computed figure (`yearsExperience()`, =44) is deliberately **kept** in
`llms.txt.ts`; the remaining consumers (`about.astro` + its "1982" anchor, `faq.astro`) are left on the
computed 44 — the "44 vs over-40" call is deferred per-page.

### DEC-017-2 — Em-dash footnote owns the AI "tell"; marker is a pseudo-element anchor to an inner id

A site-wide footer `<details>` note ("On the em dashes…") reframes the em-dash "AI tell"
as the tool-vs-work thesis — collapsed to one teaser line + a `more…`/`less…` disclosure (no JS). The
home h1's first em dash carries a small circled "1" marker linking to it. The digit is a CSS `::before`
(presentational) so it stays **out of the h1's indexed/DOM text** (clean for SEO); the link's accessible
name is an `aria-label`. The anchor's `href` targets an id on an element **inside** the `<details>` (not
the `<details>` itself) so fragment navigation auto-opens the note (ancestor-reveal).

### DEC-017-1 — Home hero reworked: new positioning h1 + supporting deck + two-paragraph narrative

The home above-the-fold h1 becomes **"Custom software, designed with you — kept on course
by me."** (replacing `DEC-010-3`'s "Software development — built with AI, kept on course."). A supporting
deck follows (designed with you / AI builds for speed / I correct for quality — "Serious software, made
with you rather than handed over"), then a two-paragraph narrative (the shift + AI's capability; the
catch at scale) with a new **"Where I come in"** `<h2>` over the "my role" material. The "Let … years"
differentiator line stays beside the headshot (now "over 40 years", `DEC-017-3`).

### DEC-016-2 — Career length is computed at call time, not at module load (Workers Date-at-global-scope)

`src/consts.ts` exposes `yearsExperience()` (a function) instead of the former
`YEARS_EXPERIENCE` module const. Every consumer (`index`, `about`, `faq`, `llms.txt`) calls it at
render/request time. `CAREER_START_YEAR = 1982` stays a const.

### DEC-016-1 — AI-crawler policy: welcome answer/search crawlers, decline training-only crawlers

The production `robots.txt` endpoint (`[SITE-AI-SEO]`) adds explicit AI-crawler stanzas:
**allow** the generative-engine *answer/search* crawlers that drive discoverability — OAI-SearchBot,
ChatGPT-User, PerplexityBot, Perplexity-User, Claude-SearchBot, Claude-User, Google-Extended — and
**disallow** the *training-only* crawlers GPTBot, CCBot, ClaudeBot. Staging is unchanged (`Disallow: /`
for everyone, `DEC-015-1`). The roster lives in `src/pages/robots.txt.ts` and is easy to tune.

### DEC-015-1 — Staging builds are held out of search indexes, keyed on build MODE

Staging builds are blocked from indexing two ways: the `robots.txt` endpoint emits
`User-agent: * / Disallow: /`, and every page carries `<meta name="robots" content="noindex, nofollow">`.
Both are gated on `import.meta.env.MODE === "staging"` — the mode `astro build --mode staging` sets (the
`deploy:staging` script) — with production builds unchanged (allow-all robots, no robots meta). To make
the robots policy differ per build, the static `public/robots.txt` was converted to a prerendered endpoint
`src/pages/robots.txt.ts`.

### DEC-014-2 — Client "The record" transcripts: light typed-token redaction, not heavy rewriting

The two **client** "The record" transcripts (translation-platform, learning-marketplace) are
**light-token-redacted**: only true identifiers are replaced with typed `{braces}` placeholders carrying an
in-body legend — client/org, product, source-text identity, people, target languages — while counts, dates,
decision IDs, and the concrete steering moments and misses stay **verbatim**. Common third-party products
(DeepL, COMET, BigBlueButton, PlugNmeet, GetStream, Stripe, Cloudflare) and the owner's own harness (PLATO)
are named as themselves. The client summaries + transcripts are gated on **client sign-off before the
production deploy** (`DEC-009-2`); dev/staging is fine.

### DEC-014-1 — "The record" overhauled into genuine re-audits rendered as full, linkable transcripts

Each audited Work case (redline, this-site, translation-platform, learning-marketplace) is
re-audited by a **fresh independent subagent** reading that project's own repo (the `DEC-009-4` three-axis
method carried forward), the full question-plus-answer **transcript** is stored in a new `record` content
collection and rendered **read-only at `/work/<slug>/record`**, reached by a button below the case summary;
the public summary is re-derived from that real audit. The transcript is **viewable in-page, never
downloaded**. The two named/public Urantia cases — whose repos **predate Claude Code**, so there is no
decision-log to audit — take a **"Visit the live site"** button in the same slot instead.

### DEC-013-5 — Work cases: named + public (live-URL proof) alongside de-identified (record-block proof)

The two Urantia sites (DiscoverJesus.com, DiscoverTheUB.com, for The Center for Unity) are
published as **named, public** Work cases whose proof is the **live URL**, kept as **two** separate cases
(meaningfully different stacks), with **no "The record — an independent read" block**. They sit alongside the
de-identified client cases, whose proof is the NDA-safe "The record" audit.

### DEC-013-4 — Career length is computed from 1982, never hardcoded

"Years of experience" is computed site-wide as `currentYear − 1982` (`src/consts.ts` →
`YEARS_EXPERIENCE`), not a hardcoded number. 1982 (the software-business start) is the load-bearing anchor.

### DEC-013-3 — `fg` is the authoritative legacy reference; `frasergorrie` superseded

`~/projects/fg` (the current live frasergorrie.com source, Astro 5) is the authoritative legacy
reference; the `frasergorrie` repo (Next.js, frozen `2023-01-21`) is superseded, kept only for deep history.
Both are read-only (never committed/pushed). `fg` added as a working dir (`fgw` launch + guard roots + the
VS Code workspace).

### DEC-013-2 — The site is dev-only: no coaching, no pricing surfaces

fgw-26 presents **software development only** — no AI-coaching offering and no pricing /
hourly-block / "buy hours" surfaces (coaching may happen off-site; it is not promoted on the site).

### DEC-013-1 — Two-tier IA: top-nav = decide-to-look, footer links = explore-mode depth

Split navigation into two tiers by visitor intent. The **top nav** (Home, Work, Method, About,
Contact) is the "should I look further?" surface — lean, hook-and-differentiate, for a cold visitor deciding
whether FG is worth their time. **Footer links** are the "explore mode" surface — depth and reassurance for a
warmer, already-interested visitor: **Testimonials, FAQ, and a standalone History page** live here, not in the
top nav. Pages are also cross-linked as appropriate, so footer material is reachable by more paths than the
footer alone.

### DEC-012-4 — the site header uses the elevated `--surface` tone

Change `.site-header` background from `--paper` to `--surface` (the elevated tone the footer
already uses) so the sticky header reads as a subtle step above the body in both themes.

### DEC-012-3 — file-based secret-vs-config convention (`VARS_SECRETS.md`)

Adopt a documented, file-based convention: non-secret config as `vars` in `wrangler.jsonc`
(committed, commented); secret *names* declared in `secrets.required` (per env); secret *values* in
gitignored `.dev.vars[.<env>]` deployed via `wrangler deploy --secrets-file`. For the contact form,
`EMAIL_FROM` is a var; `RESEND_API_KEY` + `EMAIL_TO` are secrets. Captured as a portable playbook,
`VARS_SECRETS.md`.

### DEC-012-2 — contact form via a Worker → Resend route (supersedes `DEC-004-2`'s mailto-only surface)

Replace the Contact page's `mailto` with a real form posting to a Cloudflare Worker route
(`src/pages/api/contact.ts`) that emails via Resend; honeypot spam trap; progressive-enhancement fetch
with a no-JS mailto fallback.

### DEC-012-1 — `/work` case extras as a JSON data collection, separate from the prose

Enrich each `/work` case with a vertical line-art **diagram** (SVG), a **tools** list, a
**benefit** line, and an index-card **motif**, driven by a JSON data collection (`src/data/case-extras.json`
+ a zod-schema'd `caseExtras` collection) kept separate from the markdown prose.

### DEC-011-3 — nvm `default` alias set to 24.22.1 (global) over a project-scoped direnv

Fix the recurring "wrong Node" friction by setting the machine's nvm `default` alias to
**24.22.1** (`nvm alias default 24.22.1`). Root cause: the alias was `22.19.0`, below the project floor
(Astro ≥22.23.4, `.nvmrc` 24.22.1), so every new shell nvm-activated a below-floor Node and
`npm run verify` died in `astro check` until a manual `nvm use`.

### DEC-011-2 — the site header is sticky

Make `.site-header` sticky site-wide (`position: sticky; top: 0; z-index: 50`, opaque
`--paper` background, existing bottom border) so the nav stays reachable as a visitor scrolls any page.

### DEC-011-1 — a `/phases` self-qualification page (three phases), with on-ramps and a dual nature

Add a new **Phases** page (`/phases`) walking the three phases of building software with AI
— **straw man → tin man → steel man** — so a prospect can place themselves and judge the fit. Reached
via a **"Phases"** nav item (after Method) and a **Home banner** ("Where are you in building with AI?").
The phases are **dual-natured**: they describe FG's build discipline *and* map the reader's own journey
(stated in the lede, demonstrated in the close). Each phase carries a "Where I come in" help callout.

### DEC-010-3 — Home hero leads with the business identity + a 44-year differentiator

Restructure the Home above-the-fold so the top headline states the **business** —
"Software development — built with AI, kept on course." The method sentence ("I plan, then steer — AI
drives development, and I course-correct where it's needed") is demoted and then replaced by a **44-year
client-experience differentiator** line ("Let 44 years of building software for clients guide your own
project"), with a small headshot beside it; the method is carried visually by the hero **flow sequence**
(Plan → Steer → AI drives → Course-correct). A "meet Fraser" teaser band (headshot + About link) was
also added lower on Home.

### DEC-010-2 — Voice gains a humility rule: seasoned, not above the reader or the field

Add a **Humility** section to `reference/VOICE.md` (extends `DEC-009-5`): avoid the
"I know…" / "I catch what others miss" / "…before you do" / "what a cheaper X can't do" framing — write
from "I'm good at this, I'm seasoned, here's how I can help you." Reframe the existing copy site-wide to
match (main pages, the four Work cases, the footer).

### DEC-010-1 — Visual direction A (warm-editorial) shipped; ember-as-text uses `--accent-strong` for AA

From three mocked directions, implement **A — warm-editorial**: deepen the light palette
so the warmth reads to the eye (paper `#faf7f2`→`#f2e8d7`, surface/line/accent-tint likewise); bring the
ember in as a disciplined accent (eyebrows + lead-rule, card icon chips, Work arrows, back-link, icons).
**Ember used as text moves to `--accent-strong`; ember as fill stays `--accent`.**

### DEC-009-5 — One documented site voice: Fraser to a client in a first meeting, lightly-warmed and candid

Every page adheres to a single voice/tone, documented in `reference/VOICE.md`: first person
as if Fraser is speaking to a prospective client in a first meeting; the **lightly-warmed** register
(contractions, plain verbs, measured but human); **candid** to the point of naming what went wrong (the
`this-site` "The record" block is the exemplar). No marketing superlatives/hype/AI-default cadence; no
engineer-speak at a business-owner reader.

### DEC-009-4 — "The record": an independent, evidence-cited assessment of Fraser's steering on each Work project

Each Work case carries a **"The record"** block — an independent read of that project's own
docs repo answering, with citations a reader could check: how big the project was (**convs first**), where
Fraser steered or overruled the AI (**including where he did NOT steer well**), and how well he planned.
Produced by a **fresh subagent per repo** (independent; keeps the big read out of the main context). Full
candor — documented misses stay. Client-project assessments are de-identified like the cases.

### DEC-009-3 — Critical path gains Phase 3 (findable & fast); go-live becomes Phase 4

The critical path adds **Phase 3 — Findable & fast**: `[SITE-SEO]` (site URL, sitemap,
robots.txt, canonical, og:image, `schema.org` JSON-LD), `[SITE-AI-SEO]` (llms.txt, structured facts,
AI-crawler policy), `[SITE-PERF]` (Lighthouse/CWV + budget, image optimization) — plus `[SITE-VISUAL]` as
pre-go-live polish. `[SITE-GO-LIVE]` (production + domain) becomes **Phase 4**.

### DEC-009-2 — Client-case publishability: sign-off gates production only; de-identification guards dev/staging

The two de-identified client Work cases ship to **dev and staging freely**; **client
sign-off is required only before the production deploy** to frasergorrie.com (`[SITE-GO-LIVE]`).
De-identification (no client/org/product/source-text identity, verified by scan — including HTML comments
and the independent reads) is the guard that makes dev/staging safe; sign-off is the guard for production.

### DEC-009-1 — Site IA unchanged; the three "services" fold into a "What I do" block, no Services page

The built 5-page IA (Home, Work + `/work/<slug>`, Method, About, Contact) stands; the three
candidate services (prototype→production, architecture & refactoring, fractional mentorship) appear as a
light **"What I do"** block on Home rather than a dedicated Services page/route. Also settled: Home `h1`
kept ("I steer; AI drives…"); the 3 Home proof cards = catch-what-checks-miss / tell-you-when-it-isn't-
working / measure-not-guess.

### DEC-008-2 — A footgun/caveat noted in prose is a routing trigger: highlight + hopper

Any footgun, warning, caveat, or special condition CC notes in prose is treated not as a
remark but as a routing trigger: CC **(1)** highlights it in a dedicated line at the end of the turn and
**(2)** adds it to `HOPPER.md` as a `- [ ]` line. A caveat already mitigated within the same turn is
stated as resolved rather than hoppered; a live one is hoppered. Recorded as a rule line under CLAUDE.md
*Surfacing & guards*.

### DEC-008-1 — Select the Cloudflare deploy env at build time via `CLOUDFLARE_ENV`, guarded by a resolved-name assertion

The staging/production split is driven by **`CLOUDFLARE_ENV` at build time**, not by
`wrangler deploy --env` at deploy time. `deploy:staging` = `npm run build -- --mode staging && node
scripts/assert-worker.mjs fgw-staging && wrangler deploy`; `deploy` = `npm run build && node
scripts/assert-worker.mjs fgw && wrangler deploy`. The selector lives in a committed, non-secret
`.env.staging` (`CLOUDFLARE_ENV=staging`). Env-var files are split by consumer into two maintained
families — **`.env.*`** (build-time, read by astro/vite/the Cloudflare plugin; `.env.<mode>` committable,
`.env*.local` secret/ignored) and **`.dev.vars.*`** (wrangler-dev runtime secrets, ignored; with a
committed `.dev.vars.example` template) — **not** symlinked to one source. A fail-closed guard
(`scripts/assert-worker.mjs`) reads the build output `dist/client/wrangler.json` and refuses to deploy
unless the resolved worker name matches the expected target. This **corrects the deploy-script wiring in
`DEC-007-2`** (the `fgw` / `fgw-staging` *naming* decision there stands unchanged).

### DEC-007-2 — Deploy to brand-stable `fgw` worker names, decoupled from the yearly repo

The Cloudflare Worker names are the stable brand `fgw`, independent of the per-year repo
name. Production worker = **`fgw`**; staging worker = **`fgw-staging`** (a `wrangler.jsonc` `env.staging`
block). The repo `fgw-26` — and future `fgw-27`, … — is a yearly rebuild that deploys *into* these same
two workers: a new year points a new repo at the existing names rather than minting `fgw-27`-named
infrastructure. The staging URL is therefore `fgw-staging.<account>.workers.dev` (`*.workers.dev` —
option A of the `[SITE-DEPLOY-STAGING]` staging-URL ruling).

### DEC-007-1 — Adopt the fps `CURRENT-TASKS.md` format; all sections stay in one file

Restructure fgw's `CURRENT-TASKS.md` to the `fps-docs` board format: a header stating it
is the durable state + the `[CODE]`-mnemonic rule; a `## 🔥 Ordered — index` (⚡ = do-next one-liners
pointing to the bodies below); a `## 🎯 Critical path` sequence-and-pointers section; the full
`## 🔥 Ordered` task bodies (a substantial row leads with a plain-language `#### Status — Conv NNN`
block, dense detail below it); then `## 📋 Unordered`, `## ⏸️ Parked`, `## ✅ Completed this conv`.
**Deviation from fps:** fps splits its backlog across three files (Unordered → `UNORDERED-TASKS.md`,
doc-debt → `DOC-TASKS.md`); fgw keeps **every** section — including `📋 Unordered` — in the single
`CURRENT-TASKS.md` (`DEC-000-4`).

### DEC-006-4 — Node 24 LTS as the project runtime, enforced by `engines.node >=24`

Baseline **Node 24 LTS** (`.nvmrc` = `24.22.1`), with `engines.node` raised to
`>=24.0.0` so the `predev`/`prebuild` guard (`scripts/check-node.mjs`) and `engine-strict` **refuse
anything older**. Supersedes an interim 22.23.4 pick made earlier this conv (the minimal bump to clear
Astro 7's floor; never recorded as a standing decision).

### DEC-006-3 — Resolve the `undici` dev-toolchain advisories with a scoped override, not `--force`

Add `overrides: { miniflare: { undici: "7.30.1" } }` to lift miniflare's transitive
`undici` (7.29.1, flagged) to the patched **7.30.1**, clearing all three advisories (their ranges are
`<7.30.1`).

### DEC-006-2 — Pin ESLint 9 / eslint-plugin-astro ^1 / TypeScript 6; latest elsewhere

Pin **ESLint 9** (`@eslint/js` 9 to match) and **`eslint-plugin-astro` `^1`**, and accept
**TypeScript 6.x** — all one major behind latest (ESLint 10, astro-plugin 3, TS 7). Every other package
is on latest.

### DEC-006-1 — fgw-26 scaffold architecture: static output, `light-dark()` theming, Fontsource fonts

Scaffold fgw-26 as Astro **`output: 'static'` + `@astrojs/cloudflare` adapter** (per-route
SSR available later via `export const prerender = false`). Light/dark via CSS **`light-dark()`** driven
by `color-scheme`, with `[data-theme]` on `<html>` overriding for the optional toggle (a no-flash inline
script persists the choice). The `DEC-004-7` component styles live as **semantic classes in one
`global.css` `@layer components`** (the single durable source). Fonts **self-hosted via Fontsource
variable** packages (Fraunces, Inter); **no mono webfont** (system mono stack for inline code).

### DEC-005-1 — The 👉👉👉 trigger covers every answer-expecting question, incl. the end-of-turn "what next?"

Extend the 👉👉👉 rule (`DEC-002-1`) in `CLAUDE.md` §Interaction model: the anchor is
required on *every question expecting an answer — ruling, pick, or aside alike, never a rhetorical one*,
not only on questions I classify as decisions. The A/B rule and the `check-ab-options.sh` Stop hook are
left unchanged.

### DEC-004-7 — `[STYLE-THEME]` component styles (buttons, inputs, cards, prose, nav/footer)

Component layer of the style guide, all driven by the `DEC-004-6` tokens + the new tokens
below. Chosen from rendered in-browser sheets; the `.scratch` mockups are illustrative only — this is
the durable source.
**Buttons** — variants **primary (ink)**, **accent (ember)**, **secondary (outline)**, **ghost**,
**link**. Primary = `--ink` fill + `--paper` text; **ember reserved for the single top conversion CTA +
accents** (not the default). Hover: primary→`--primary-hover`, accent→`--accent-strong`,
secondary/ghost→`--tint-hover`. **Focus = 2px `--accent` ring with 2px offset, site-wide.** Disabled =
45% opacity. Radius `--radius-sm`. In dark, primary inverts (light fill/dark text); accent text uses
`--on-accent`.
**Inputs (boxed)** — `--surface` bg, 1px `--line`, `--radius-sm`, 16px text, placeholder `--faint`;
focus = `--accent` border + 3px `--accent-tint` ring; error = `--danger` border + 3px `--danger-tint`
+ message; label Inter 500 / 13px; help & error text 12.5px.
**Cards/surfaces** — `--surface` fill, 1px `--line`, `--radius-md`, **no shadow**; interactive cards
hover → border `--accent` (no lift).
**Prose** — body `--body`/`--muted` at ~62ch; links `--accent` (underline-offset 3px) → `--accent-strong`;
`ul/ol` disc; blockquote left 3px `--accent` rule, `--subtle`, no italics; inline `code` in `--font-mono`
on `--code-bg`; `hr` 1px `--line`.
**Nav/footer** — header `--paper` + hairline underline, Fraunces brand, nav links Inter 14px `--subtle`
→ hover/active `--accent`; footer `--surface`, columnar, small `--subtle` text.
**Misc** — breakpoints Tailwind defaults (640/768/1024/1280); motion 150ms ease on hover/focus + Astro
View Transitions (subtle cross-fade), all behind `prefers-reduced-motion`.
**New tokens (light values; dark mirrors per `DEC-004-6`):** `--on-accent #fff` · `--primary-hover
#332e27` · `--tint-hover #f1ece3` · `--danger #b4231a` · `--danger-tint #fbeceb` · `--radius-sm 4px` ·
`--radius-md 8px` · `--radius-lg 12px` · `--font-mono "JetBrains Mono",ui-monospace,…` · `--code-bg
#f0ebe2`. Dark values for `--on-accent #1b1712` · `--primary-hover #e4ddd0` · `--tint-hover #2b251d`;
dark `--danger*`/`--code-bg` to be set at scaffold.

### DEC-004-6 — `[STYLE-THEME]` concrete token values (fonts, palette, scale)

Finalise the stand-ins from `DEC-004-5` into concrete tokens (all chosen from in-browser
specimens). These are the durable source — the `.scratch/style-*.html` mockups are illustrative only.
**Fonts:** headings **Fraunces** (variable, optical-size, weight 500); body/UI **Inter** (400/500/600).
No mono in the theme (add only if a later need appears).
**Palette (CSS-variable tokens) — light:** `--paper #faf7f2` · `--surface #fffdf9` · `--ink #1c1a17` ·
`--muted #44403a` · `--subtle #6b6459` · `--faint #9a9087` · `--line #e7e1d8` · `--accent #b45309` ·
`--accent-strong #92400e` · `--accent-tint #f6ead9`.
**Palette — dark:** `--paper #1b1712` · `--surface #241f18` · `--ink #f3eee5` · `--muted #cabfb0` ·
`--subtle #9a8f80` · `--faint #6f6557` · `--line #342e25` · `--accent #f0a53f` ·
`--accent-strong #f6b85e` · `--accent-tint #2a2114`. Accent derived from the legacy amber `#ffae1a`
(deepened for light, lifted for dark).
**Type scale (base 16px):** `--display clamp(2.75rem,5vw,3.75rem)` lh 1.08, -0.01em ·
`--h2 clamp(2rem,3.5vw,2.5rem)` lh 1.12, -0.005em · `--h3 1.6rem` lh 1.2 · `--h4 1.3rem` lh 1.3 ·
`--lede 1.25rem` lh 1.6 · `--body 1.0625rem` lh 1.65 (~42ch measure) · `--small 0.875rem` ·
`--eyebrow 0.75rem` +0.14em uppercase (Inter 600). All headings Fraunces 500.
**Spacing:** adopt Tailwind v4's default 0.25rem scale; section rhythm token `clamp(4rem,8vw,8rem)`.

### DEC-004-5 — Visual direction: "quiet authority / editorial craft"

fgw-26's visual personality is **direction A — quiet authority / editorial craft**:
- **Editorial serif headings** + **clean humanist sans body** (Fraunces / Inter shown as stand-ins).
- **Warm neutral palette** — off-white "paper" ground + near-black ink + **one disciplined accent**, an
  ember/ochre that **evolves the legacy amber** (`#ffae1a`) rather than discarding it (continuity +
  seniority).
- Generous type scale, roomy spacing, legibility-as-aesthetic (mirrors the honesty frame).
- **Light and dark both first-class**, via Tailwind v4 CSS-variable tokens (`DEC-004-3`).
- Exact font families, colour ramp, type scale and spacing are **not yet fixed** — the fonts/hexes in
  the Conv 004 mockup (`.scratch/style-directions.html`) are illustrative stand-ins; finalising them is
  the next `[STYLE-THEME]` step.

### DEC-004-4 — Claude runs `/r-commit` autonomously on its own judgment

Claude may run `/r-commit` **without asking**, on its own judgment, whenever meaningful
and relatively self-contained work has been completed. (`/r-commit` was already a standing right in
`CLAUDE.md`; this grants autonomous *timing* — no per-commit approval.) `/r-end` still needs explicit
approval and remains the only operation that pushes.

### DEC-004-3 — Do not adopt shadcn/ui; Tailwind v4 CSS-first theming instead

Resolve `DEC-000-1`'s open "shadcn under consideration" clause **against adoption**. The
token/theming layer is **Tailwind v4 CSS-first `@theme`** (CSS-variable tokens) directly. The few
interactive pieces (mobile nav; optional theme toggle, image lightbox, contact form) are built as
**CSS-only or tiny vanilla/React islands**. shadcn is deferred to a **per-component, island-scoped
trigger**: pull in a *single* shadcn component only if/when a genuinely complex interactive component
appears, and then only that one.

### DEC-004-2 — fgw-26 launch information architecture (page set + scope)

The launch site is these routes (multi-page, per `DEC-004-1` as amended below):
- **`/`** — home: hero (the "I steer; AI drives — and I know when to overrule it" helmsman thesis), the
  "sustained partnerships, not a portfolio grid" reframe, condensed proof-points, work teasers, a
  testimonial, and the contact CTA.
- **`/work`** — a rich index of **summary cards** (problem → outcome → proof), each **single-sourced**
  from its case's own excerpt; plus **`/work/<slug>`** detail pages where the full case text lives
  **once**. (Resolves A/B "both": rich index + detail pages, no full-text duplication.)
- **`/method`** — the working method + honesty/verification frame (from `WORKING-METHOD.md`); the key
  differentiator, successor to legacy `how-i-work`.
- **`/about`** — bio, 44 years, longevity, repositioning-as-adaptability.
- **`/contact`** — the **sole** conversion surface: email CTA, no checkout.

Scope calls: **(1) Commerce dropped** — no Stripe; the legacy SKU / `_agreement` / `-purchase-thanks`
pages are retired; this is a positioning/lead-gen site. **(2) Blog/podcast deferred from launch but
planned-for** — reserve the `/blog` route and stand up the Astro content-collection pattern at scaffold
so a blog is an *additive* insertion later, not a restructure; it is not surfaced in nav or launched
now. **(3) `/spa` reservation abandoned** — amends `DEC-004-1`.

### DEC-004-1 — Site structure: multi-page primary + reserved `/spa` long-scroll view

fgw-26 is a **multi-page site** as its primary structure — real Astro routes
(`/`, plus topic pages), with View Transitions (`<ClientRouter>`) for SPA-smooth navigation where it
helps. Build each content block as a **single-sourced Astro section component**, so routes compose
subsets of a shared component library. **Reserve a `/spa` route** that assembles all sections into one
long-scroll page — a *secondary view of the same source*, not a separate build. `/spa` earns its keep
only if a real job emerges (read-it-all-on-one-page / print-friendly / single-link-to-share); if none
does it can be dropped with zero content loss, and if single-page later wins outright its content is
promoted to `/`.

### DEC-003-2 — fgw-26 testing strategy (all layers)

Adopt one testing strategy across layers, most infra standing up at `[SITE-SCAFFOLD]`:
- **Unit/integration:** Vitest, co-located `*.test.ts`, kept thin (a marketing site has little logic).
  Add a `better-sqlite3`-as-D1 in-memory helper (Peerloop/fps pattern) **only if/when** the site reads
  or writes D1 — not before.
- **UI/component:** React Testing Library on Vitest/jsdom, testing the **interactive React islands
  only** (static Astro markup is eyeballed via the bridge, not unit-tested). If `[STYLE-THEME]` picks
  shadcn/ui, lift fps's `vitest.setup.ts` jsdom-hardening (Radix `ResizeObserver`/`matchMedia`/
  pointer-capture) wholesale.
- **Browser/e2e:** `/chrome` bridge is the live tool (ad hoc). PLATO deferred (`DEC-003-1`); Playwright
  deferred until real flows exist and then kept to a tiny genuinely-gating set (not left to rot as
  Peerloop's did).
- **Harness CLI/scripts:** hand-rolled POSIX `sh`/bash harnesses + a `test-harness.sh` aggregator;
  **mutation-check the guards** — each guard test names, in a comment, the deliberate break it must
  catch, verified to fail on it.
- **Gates/CI:** npm `verify` = lint + typecheck (`tsc --noEmit`) + test + build as the commit-safety
  command; **ESLint (flat) + Prettier** for `eslint-plugin-jsx-a11y` + `react-hooks`; GitHub Actions
  deferred to `[SITE-SCAFFOLD]`/deploy; no TZ-matrix.
- **Discipline:** keep the `[checked:]` tags + re-run-baseline-this-conv rule (`DEC-000-7`); treat the
  bridge-rendered DOM as ground truth (Peerloop's "only a DOM check exposed the empty feeds" lesson).

### DEC-003-1 — Defer PLATO for fgw-26; document the adoption playbook

Do not build a PLATO-style journey runner for fgw-26 now. Start browser/UI testing with
Vitest + React Testing Library on jsdom for components, and the `/chrome` bridge used ad hoc for visual
checks. Capture the full "what PLATO is / when to adopt / how to adopt" playbook in `_cc/PLATO.md` so
the deferral is revisitable. Browser testing still models on Peerloop's quadrant division of labour
(unit/API → PLATO → bridge-scripted UI walk → sparse Playwright) — only the PLATO layer is deferred.

### DEC-002-1 — A/B Stop guard: read `last_assistant_message`, assess only the ask block

`check-ab-options.sh` no longer parses the transcript. It reads the turn text from the
`last_assistant_message` field CC passes to the Stop hook, isolates the **ask** — everything after the
*last* `👉👉👉` anchor (`${text##*"$anchor"}`) — and requires both an `A)` and a `B)` label within that
block. A durable 15-case test suite (`.claude/hooks/check-ab-options.test.sh`) covers the behaviour.
DEC-001-1's decision (enforce A/B via a Stop hook) still stands; only the mechanism changes — this is
not a supersession.

### DEC-001-2 — Capture the operator's turns verbatim via a UserPromptSubmit hook

A `UserPromptSubmit` hook (`.claude/hooks/capture-turn.sh`) appends each operator prompt
verbatim as one JSON line to the untracked `.conv-turns.jsonl`; `/r-end` renders those into a per-conv
dialogue companion (`docs/convs/.../Conv NNN — dialogue.md`, specced in `reference/CONV-FORMAT.md`) and
deletes the `.jsonl`. The hook gates on `.conv-current`, writes only to files (never stdout — a
UserPromptSubmit hook's stdout enters context), and fails open.

### DEC-001-1 — Enforce the A/B question format with a Stop hook, not willpower

A project Stop hook (`.claude/hooks/check-ab-options.sh`, registered in
`.claude/settings.json`) inspects the last assistant turn; if it ends with a `👉👉👉` question but
presents no labelled `A)`/`B)` options, it blocks the stop (exit 2) and feeds the lapse back to be
re-asked. The `👉👉👉` anchor (CLAUDE.md "Interaction model") is the detection handle. Permission asks
count — every `👉👉👉` question must offer labelled options. The hook fails open and has a
`stop_hook_active` loop guard (at most one forced correction).

### DEC-000-7 — Keep the process lean by policy

The conv/documentation methodology is kept deliberately lean. Prune `CLAUDE.md` past
~120 lines; treat the documentation apparatus as a cost; verify in the running product, not just in
tests; a green check is not proof.

### DEC-000-6 — Site thesis: judgment over commoditized code

The new frasergorrie.com positions Fraser as the "route planner and helmsman" whose
44 years of judgment steer AI-driven development — understanding client needs and knowing when a
solution will actually work. It retires the legacy site's "NoCode-First for everything" framing and
updates "40 years" to 44.

### DEC-000-5 — Full decisions + learnings + generated digest from day one

`DECISIONS.md` (numbered, tombstoned), per-conv learnings records (`docs/convs/`), and
the generated `DECISIONS-DIGEST.md` are all set up from the start — not deferred until the record is
large.

### DEC-000-4 — Single-file task board to start

The board is one file, `CURRENT-TASKS.md`, with sections 🔥 Ordered / 📋 Unordered /
⏸️ Parked / ✅ Completed this conv.

### DEC-000-3 — Conv lifecycle adapted from fps (most current)

The session methodology is adapted from **fps**, the most current of the sibling
lifecycles: skills `r-start` / `r-commit` / `r-end` / `r-hopper`, plus `conv-state.sh` and
`gen-decisions-digest.sh`. Skill names kept as-is.

### DEC-000-2 — Dual-repo control

`fgw-26-docs` is the project home and governs the website code repo `fgw-26`; the
lifecycle commits and pushes both. `frasergorrie` (the legacy site) is read-only reference and is
never committed or pushed by the lifecycle.

### DEC-000-1 — Tech stack: Astro + Cloudflare Workers + Tailwind v4 (latest)

The website is built on Astro (SSR, Cloudflare adapter) deployed to **Cloudflare
Workers**, with **Tailwind v4** (CSS-first, via `@tailwindcss/vite`), on latest package versions.
**shadcn/ui** is under consideration for styling consistency (React islands + Tailwind + CSS-variable
theming). TypeScript throughout; Vitest; ESLint + Prettier; wrangler exact-pinned.

