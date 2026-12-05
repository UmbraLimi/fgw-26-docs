---
name: r-home-latest
description: Set the home page "Latest" section — the 2 small cards shown on the live home page ([HOME-LATEST]). Computes the 2 latest dated content pieces (posts + articles, by pubDate), presents them, and lets the operator optionally replace one with a guide. Writes the operator-curated selection to fgw-26/src/data/home-latest.json; the home section changes ONLY when this runs (never auto-recomputed at build). Never commits, pushes, or touches the conv marker.
---

# Set the home "Latest" section

The home page's **Latest** section shows **2** content pieces as small cards ([HOME-LATEST], Conv 066). The
selection is **operator-curated and stored** in `fgw-26/src/data/home-latest.json` — the section never
recomputes at build; it changes only when this skill runs. This skill proposes the 2 latest dated pieces,
lets the operator swap one for a guide, and writes the result.

🔴 **CC is the sole file editor.** The operator rules; CC reads, presents, asks, and writes the JSON.
🔴 **Never commit, push, or touch the conv marker.** Committing is `/r-commit` / `/r-end`.

## Step 1 — Compute the 2 latest dated pieces

Read the site content collections in `fgw-26`:
- **posts** — `src/content/posts/*.md` (social; `channel` + `pubDate`)
- **blog (articles)** — `src/content/blog/*.md` (`pubDate`)

Consider only **non-draft** entries (`draft: false`) — the selection renders on the live home page, so a
draft would point at a page that isn't published. Sort the combined set by `pubDate` **newest-first** and
take the **top 2**. (Guides are undated and are NOT in this base — they enter only by the Step-3 swap.)

If fewer than 2 non-draft dated pieces exist, say so and fill what you can (the section renders only the
items present).

## Step 2 — Present the proposed selection

Show the 2 computed items in order (slot 1, slot 2), each: **type** (post/article), **channel** (for posts),
**title**, **pubDate**, **slug**. This is the default selection.

## Step 3 — 🔴 Offer the guide swap (operator rules)

Ask whether to keep the 2 latest as-is, or replace one with a guide. One `👉👉👉` question, labelled:
- **A) Keep both** — the 2 latest dated pieces stand.
- **B) Replace one with a guide** — then ask, one at a time: **which slot** (1 or 2), and **which guide**
  (list the available guides by title + slug). Only one slot may be a guide (the section is "latest + an
  optional pinned guide"); if the operator wants both slots to be guides, allow it but confirm.

🔴 Never pick for the operator. Present the options; wait for the ruling.

## Step 4 — Write the selection

Write the resolved 2-item selection to `fgw-26/src/data/home-latest.json`, preserving the `$comment` key:
```json
{
  "$comment": "<keep the existing comment>",
  "items": [
    { "type": "<guide|article|post>", "slug": "<entry id>" },
    { "type": "<guide|article|post>", "slug": "<entry id>" }
  ]
}
```
`type`: `post` → posts collection, `article` → blog collection, `guide` → guides collection. `slug` = the
entry id (the filename without `.md`). Order = slot 1, slot 2.

## Step 5 — Report + preview note

Report the written selection (both slots: type · title). Remind the operator:
- The home section is **gated behind `LIBRARY_LIVE`** — it won't appear on the live home page until the
  combined library launch; it previews in `astro dev`.
- The change is **uncommitted** — it rides the next `/r-commit` / `/r-end`.

---

- **Nothing is optional-by-omission.** Fewer than 2 dated pieces, or no guides to offer → state it in one line.
- This skill only ever edits `fgw-26/src/data/home-latest.json`. It reads collections; it writes one file.
