# Content analytics — outcomes tracking (posts + articles/guides)

> The standing process for tracking how published content performs, so we **learn what resonates** (which
> pillar / angle lands) and steer future content. Created Conv 058 at the operator's direction; board row
> `[CONTENT-ANALYTICS]`.

## Principle — qualitative-first (CHANNELS.md "Measurement")
Leads resist attribution; a serious person arrives already convinced. **Success is qualitative:** right-fit
inbound that references a specific piece. We do **not** chase vanity metrics as the goal.

🔑 **Early-phase exception (operator, Conv 058):** at the *start* of the posting history, before qualitative
signal accumulates, **likes/reactions are tracked** as a weak proxy for "the post was at least seen." Vanity
or not, it points to which posts got read. A weak early signal — revisit (and possibly drop) once richer
qualitative data exists.

## Capture set (small + meaningful — not everything a platform shows)
**Social posts (LinkedIn, X):**
- Likes / reactions *(early-phase readership proxy)*
- Link clicks (to the site)
- Saves / reshares
- Substantive comments (not raw impression/like counts beyond the proxy above)

**Site content (guides, articles):**
- GA4 pageviews + engagement
- GSC impressions / clicks / avg position for the piece's URL
- Top referrers

**Both — the signal that matters most:**
- Qualitative: any inbound / DM / mention that *referenced* the piece — captured **verbatim**.
- A one-line **read**: did the angle / pillar land? more or less of what?

## Where it lives
- **Per piece:** an **Outcomes** section in the piece's durable record — a post's
  `docs/content/posts/<slug>.md`, an article/guide's graduated dossier `docs/content/<slug>.md`.
- **Per post — machine-readable snapshot (`DEC-061`, Conv 061):** a `stats:` block in each post dossier's
  frontmatter holds the **latest numbers only** (the table source). **`/r-post-stats`** renders per-channel
  `.html` reports from it (read-only, into `.scratch/`); **`/r-post-stats-refresh`** re-reads the live
  numbers via Chrome and writes the block. The `## Outcomes` narrative stays the dated-read history; the
  `stats:` block is the at-a-glance current state.
- **Rollup:** the table below (one row per published piece).

## Cadence + method
🔁 **The GSC sweep (`[GOOGLE-SERVICES]`; next Conv 68) is the batch moment; *which* posts get captured is
driven by their per-post dated markers (Tracking horizon below), not "every sweep".** **Method:** GA4 + GSC
for site content (linked Conv 035); LinkedIn / X native post analytics read manually via Chrome with the
operator's session (same as GSC). No new tooling.

## Tracking horizon — how long a piece stays tracked (operator-ruled Conv 059)
Horizons are **per-channel wall-clock windows** matching how long each platform actually distributes a post
— **not conv-count** (convs don't map to days). Rationale: LinkedIn has a weeks-long tail (median post ~90%
of 30-day impressions by day 8–9, still growing to day 30 — Contentin 427-post study); X is effectively done
in a day (impression half-life ~80 min; ~95% of tweets get no meaningful impressions after 24h).

| Channel | Active window | Capture plan |
|---|---|---|
| **LinkedIn** | ~2 weeks | **final read at ~pub + 14 days** (load-bearing); optional early read ~day 2–3 for trajectory; a ~day-30 glance only for a strong performer |
| **X** | ~48 hours | **one read at ~pub + 2 days** (numbers are final by then), then settle |

🔧 **Mechanism — dated capture-due markers.** When a post publishes, drop a dated `⬜` capture-due marker in
its record (`docs/content/posts/<slug>.md` Outcomes) — e.g. "LinkedIn final read due ~2026-12-07". Execute it
at the **nearest GSC sweep on/after that date** (or sooner if convenient). Mirrors the `[GOOGLE-SERVICES]`
request-indexing `⬜` follow-up pattern.
⚪ **Settle.** After the final read, mark the rollup row `settled (Conv NN / date)`, keep the final numbers +
one-line read, stop tracking.
🔑 **Qualitative / inbound: no horizon** — any inbound that *references* a piece is logged verbatim whenever
it arrives, active or settled. That's the signal that matters; re-open a settled piece only on a notable
event. The horizon governs only the likes/impressions proxy.

## Site-wide GA4 reads (the monthly GA "performance report" email)
GA4 emails a monthly **property performance report** to the operator's GA account (property 271677611). It's
a **site-wide** snapshot, not per-piece — reviewed as part of the `[GOOGLE-SERVICES]` cadence (folded in
Conv 063, operator).

### 🟢 Launch baseline — Nov 5 – Dec 2, 2026 (first post-launch report)
First GA4 performance report after the Conv-057 guides launch. The headline period-over-period %s are a
**near-zero-baseline artifact** — the prior 28-day window was essentially dead (back-computes to ~5 active
users / ~20 events), so the "↑3,320%" etc. are **not** real growth. Read these as the **Phase-2 launch
baseline**:
- Active Users **171** · New Users **169** · Avg engagement **1m 5s** · Events **2,197** (Nov 5 – Dec 2).
- Top pages (Views / Users / Bounce): Home **253 / 107 / 80.9%**; Guides hub **~268 total** (split across the
  Conv-59 title rename: "Writing" 211/3 + "Guides" 57/7); Deciding guide **211 / 2 / 22.2%**; Trust guide
  **136 / 3 / 28.6%**; Steering guide **128 / 2 / 23.8%**; Testimonials **112 / 8 / 21.6%**.
- First *real* period-over-period read is the next report (Dec→Jan).

### 🔴 Bot-traffic caveat — the page-VIEW counts are not trustworthy yet
The content pages show a wildly off **views-to-users ratio** (211 views / 2 users; 128 / 2; 136 / 3) while the
homepage reads normal (253 / 107). That shape = bot/crawler or repeat non-human traffic inflating **views**.
**Until bot traffic is accounted for, treat GA4 page-VIEW counts (esp. on guide/writing pages) as unreliable;
unique-user counts are the safer read.** Accounting/removal is standing work — `[GOOGLE-SERVICES]` sweep +
the Conv-063 hopper item. (Investigation ran Conv 063 — findings below.)

**Conv-063 GA4 investigation (Chrome, operator session) — confirmed + localized (window Nov 5 – Dec 2):**
- **Source:** of **303 sessions, 292 (96.4%) are `(direct)/(none)`**; real referral traffic is near-zero
  (t.co/X = 1 session, **zero** LinkedIn). Overall engagement rate **33%** (a normal site is ~55–70%).
- **The inflation is concentrated on specific content URLs**, each from **1–3 persistent client-IDs**
  generating 100–260 views with multi-minute "engagement" — not human:

  | Page | Views | Users | views/user | avg engagement |
  |---|---|---|---|---|
  | `/guides/build-it-yourself-or-bring-someone-in/` | 219 | 2 | 109.5 | 6m 29s |
  | `/guides/` | 259 | 10 | 25.9 | 2m 23s |
  | `/guides/steer-ai-to-build-what-you-mean/` | 144 | 2 | 72.0 | 13m 18s |
  | `/guides/is-your-ai-built-software-sound/` | 136 | 3 | 45.3 | 7m 42s |
  | `/testimonials` **(no trailing slash)** | 101 | 1 | 101.0 | **47m 35s** |
  | `/writing/` | 18 | 1 | 18.0 | 1m 31s |

- **Human-shaped pages read normally** by contrast: `/` **259 views / 113 users** / 2.3 per user / 11s;
  `/contact/` 19/11; `/work/` 17/13; `/testimonials/` (slash) 16/8.
- **Read:** raw **Views are badly inflated** — of **1,303 total views / 178 users**, ~850 views come from
  ~19 client-IDs on content URLs. **Active Users (178) and Engaged sessions are the trustworthy metrics** and
  already tell the real story (~100–180 humans, homepage-led). The email's headline "171 Active Users" is
  actually fine; it's the per-page VIEW counts that are junk.
- **Lead:** the bot magnet is `/testimonials` **without** the trailing slash — the canonical page is
  `/testimonials/`. Whatever hits it is following the **non-slashed internal hrefs** (`[SITE-TRAILING-SLASH-LINKS]`),
  i.e. an automated agent crawling raw links, not a browser landing on canonical URLs.
- **Fingerprint (Conv 063, City secondary dimension) — one city dominates:** nearly all inflated views trace
  to **Hamilton** — `/guides/` 251 views/2 users/11m58s · `/guides/build-it-yourself…/` 218/1/12m59s ·
  `/guides/steer…/` 143/1/26m37s · `/guides/is-your-ai…/` 135/2/11m33s · `/testimonials` (no slash)
  101/1/47m35s · `/` 158/5/4m01s. The 1–2-users-per-page + 10–47-minute signature = **a local person with
  pages open a long time, NOT a distributed/datacenter bot.** Working hypothesis: **self-inflicted —
  operator's own browsing / dev-preview / tabs left open** while building+reviewing these exact guide pages
  over recent convs. ⬜ **Pending operator confirmation that Hamilton = their location.** (Separate minor
  population: `/` from city `(not set)` = 35 views / **37 users** / 0s — privacy-stripped real visitors or
  light distributed noise, not the view-inflation driver.)
- **Removal lever implied (if Hamilton = operator):** GA4 **internal-traffic filter by IP** (Admin → Data
  Streams → Configure tag → Define internal traffic; then Admin → Data filters → Internal Traffic → Active)
  — the clean GA-blessed exclusion. ⚠️ Active data filters drop data irreversibly + non-retroactively; set up
  deliberately. Dynamic home IP makes it fragile (may need the IP range or periodic update).
- **⚠️ Set up Conv 063 but NOT actually live until Conv 068 (corrected Conv 068):** created the GA4
  internal-traffic rule **"Operator home (Hamilton) — Conv 063"** (traffic_type=internal) matching **IPv4
  `/32`** (exact) + **IPv6 `/64`**, and set the **Internal Traffic data filter** (Exclude
  `traffic_type=internal`) **Active**. 🔴 **But the RULE was never published** — it sat as an unsubmitted Tag
  Manager workspace draft (the live container was "Version 1 — Empty Container"), so **no traffic was ever
  tagged `internal` and the Active filter excluded nothing from Conv 063 → Conv 068.** The Conv-063 claim
  "excluded from all future data" was therefore premature/false. Compounding it, the `/32` IPv4 had drifted
  (`…176`→`…106`) and the network presents **no IPv6** (so GA matched only the stale IPv4). **Discovered + fixed
  Conv 068** (`DEC-068-1`): IPv4 broadened to **`99.236.63.0/24`**, dead IPv6 `/64` dropped, workspace
  **published as Version 2 (live)**. Exclusion works **future-only from Conv 068**; everything before Conv 068
  (incl. Nov 5 – Dec 2) stays polluted — read via Active Users / Engaged sessions, not Views.
- 🔴 **Standing maintenance:** home IP is assumed **dynamic** → re-verify the `/24` still contains
  `home-IPv4` at each `[GOOGLE-SERVICES]` sweep; republish the Tag Manager workspace if it moved. (No IPv6 on
  this network, so the IPv4 is the only matcher.) Past/polluted windows stay polluted.

## Rollup — published pieces

| Piece | Type | Published | Likes | Clicks | Qualitative / read |
|-------|------|-----------|-------|--------|--------------------|
| `guides-launch` | post · LinkedIn | 2026-11-23 | 2 | n/s¹ | ✅ **settled** — Conv 068 final (day 13): **97 impr / 54 reached** (72% in-network), 2 reactions, 0 comments·reposts·saves. Modest reach growth (72→97, 41→54), engagement flat. |
| `x-judgement-throughline` | post · X | 2026-11-26 | 0 | n/a² | ✅ **settled** — Conv 068 final (day 10, overdue): **40 views**, 0 likes·reposts·bookmarks, 1 reply. Flatlined, zero engagement. |

¹ **n/s = not surfaced** — LinkedIn's post analytics shows no link-clicks metric for this post. Clicks to `/guides/` would have to come from GA4 referral traffic (not yet pulled).

² **n/a = not applicable** — the X post is linkless (personality post, no site link), so there is no click metric to track.
