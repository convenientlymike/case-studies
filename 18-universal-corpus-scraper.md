# A universal offline corpus scraper — polite, resilient, and honest about robots.txt

*Tiered fetch (API → static HTTP → real browser) into a resumable SQLite + FTS5 corpus. A generic tool, extracted from a one-off need into something reusable across any domain.*

> **Status:** open source — code, tests, and CI are public: **[github.com/convenientlymike/corpuscrawl](https://github.com/convenientlymike/corpuscrawl)**.

## Context

I kept needing the same thing on different projects: take a body of reference knowledge scattered
across a wiki and a few guide sites, and make it **searchable offline in milliseconds** — no
re-fetching, no live rate limits, no brittle one-off scraper per site. The first version was
domain-specific. The interesting work was pulling it apart into an engine that knows *nothing* about
any particular domain, so a "collection" is just a namespace and the sources are pure config.

## Problem

Ad-hoc scrapers fail in a handful of predictable, annoying ways:

1. **They re-fetch everything on every run.** No resume, no idempotency — a crash or a sleep means
   starting over, and re-hammering the source.
2. **They choke on modern sites.** A JS-rendered SPA shell or an anti-bot challenge interstitial
   returns HTML that *looks* like a response but contains none of the content.
3. **They get `robots.txt` wrong — in both directions.** Most ignore it; the ones that respect it
   often use Python's stdlib `urllib.robotparser`, which **false-negatives an explicitly *allowed*
   path** when a site combines `Allow: /` with a wildcard `Disallow: /*?…`. So a "polite" scraper
   silently refuses pages the site owner explicitly opened.
4. **Search is an afterthought.** A pile of JSON files isn't a corpus; you want ranked full-text
   search with snippets.

## The design

One tiered **fetch engine**, pluggable **adapters** by source type, and a resumable **SQLite + FTS5
pack** per source — all domain-agnostic.

**Fetch tiers, escalating only as needed:**
- **API** — for wikis, the MediaWiki API (structured, paginated, cheap).
- **Static** — a polite `httpx` GET: honest identifiable User-Agent, rate-limit + jitter, exponential
  backoff on `429/503` (honoring `Retry-After`), and a *correct* robots check.
- **Browser** — automatic escalation to a **real Chrome-for-Testing render** (Playwright) *only* when
  a response is a JS/SPA shell or an anti-bot wall. It's a real browser reading public content, reused
  once per run — not a headless-detection arms race.

**A resumable, searchable pack:** SQLite with an FTS5 index (BM25 ranking + highlighted snippets),
WAL with a bounded journal, idempotent upsert-by-title, and checkpointed continue-tokens so a crash /
sleep / Ctrl-C resumes mid-crawl. Images are captured as URLs + metadata, never multi-GB binaries.

## Two engineering highlights

**1. Replacing the standard library because it's subtly wrong.** Python's `urllib.robotparser`
returned "disallowed" for a path a site had explicitly *allowed* (its group carried `Allow: /` plus a
wildcard `Disallow: /*?z=`). Rather than special-case it, I wrote a small, self-contained matcher that
follows the Google robots.txt spec: **longest-matching rule wins, `Allow` breaks ties, with `*`/`$`
wildcards.** It's ~40 lines, dependency-free, and correct — verified with negative-control tests
including the exact case the stdlib botches. Being *right* about robots.txt is both a correctness and
a courtesy property.

**2. The browser tier, verified end-to-end on a real, widely deployed anti-bot interstitial.** The
escalation path is the kind of thing that's easy to claim and hard to prove. I verified it end-to-end
against a live site behind a JS-challenge interstitial: the static tier received a
**5 KB challenge-page 403**; the browser tier rendered **114 KB of real content** from the same URL.
That's the difference between a scraper that *reports* it fetched a page and one that actually did.
(The tier is for public content — it's an escalation for JS/anti-bot gating, explicitly not a login
or paywall bypass.)

## Verification

The honesty bar I hold myself to: a capability isn't done until a byproduct proves it.

- A full real crawl — thousands of articles and their image URLs into one compact pack in about a
  minute — then BM25 search returning ranked hits with highlighted snippets, offline.
- The browser tier proven on a real anti-bot interstitial (above).
- **19 offline unit tests** (robots matcher, wall detection, wikitext extraction, pack
  upsert/resume/FTS, config validation, search ranking), green in **CI on Python 3.10–3.12**.
- Builds a clean sdist + wheel; ships a real CLI (`crawl / search / list / info / reprocess`) *and* a
  library API.

## What I'd reuse

- **Extract the engine from the use case early.** The moment a second consumer appears, "domain
  concept" belongs in config, not code. The payoff is a tool you reach for again instead of rewriting.
- **Escalate, don't over-engineer.** Static-first with a browser fallback is far cheaper and more
  polite than driving every fetch through a browser — and it degrades gracefully when Playwright
  isn't installed.
- **Distrust convenient dependencies at the edges.** The stdlib robots parser was the one component I
  assumed was correct; it wasn't. A 40-line replacement with a negative control that *bites* was worth
  more than the import.
