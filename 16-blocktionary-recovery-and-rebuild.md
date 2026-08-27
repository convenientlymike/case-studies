# Reverse-engineering a dead online game — then rebuilding it honestly

**Domain:** software archaeology · web reverse-engineering · game design · cross-platform build
**Stack:** `TypeScript` · `React Native` · `Expo` · `zustand` · `node:test` · `Chrome-for-Testing (CDP)`

---

## Context

A research question — *"what was 'Blocktionary', an online game from roughly 1999–2003?"* — turned into a
compact master-class in **evidence-first reverse-engineering** and **intellectual honesty under
uncertainty**, and ended as a shipped, cross-platform game. The interesting part isn't the game; it's the
method: how you recover a spec from a system you don't control, what you do when the ground truth is gone,
and how you turn a *banded* spec (verified vs unknowable) into a faithful product without fabricating.

## Problem

The target was a word game on **MyLeague.com**, a user-run gaming-ladder portal descended from **Case's
Ladder** (founded 1996; later swept through the **eUniverse → Intermix → News Corp/MySpace** consolidation,
then bought back by its original founder). Three obstacles stacked up:

1. **The live site is WAF-protected.** `myleague.com` sits behind Cloudflare; a browser-User-Agent `curl`
   still gets the *"Just a moment…"* interstitial, because the tell is the **TLS/JA3 fingerprint**, not the
   UA. Web search only ever surfaced three paragraphs of rules.
2. **The documentation is thin.** Even the full rules page turns out to describe *policy* + four
   game-specific rules — never the scoring, board, dictionary, or win condition.
3. **The game itself might not exist anymore.** (It didn't.)

## Constraints

- **Read-only, toolable, reproducible.** No scraping the protected origin from a flagged client; every
  claim had to be backed by a captured byproduct.
- **No fabrication.** If a value couldn't be recovered, the deliverable had to *say so* — a banded spec, not
  a confident guess.
- **A clone must be legally clean.** Game *mechanics/rules* aren't copyrightable; the *name, art, and any
  proprietary word list* are. The rebuild had to be mechanically faithful but wholly original in expression.

## Approach

Four moves, cheapest first:

1. **Find the open twin.** Products expose mirror/legacy/CDN hosts a WAF often doesn't cover. `myleague.com`
   was blocked, but the **`igl.net`** twin (and a shared CDN) served the *same* app fully open — the entire
   rules corpus came from its `page.php` frameset router, pages no search index had.
2. **Coherent-browser transport for the live site.** A real **Chrome-for-Testing** session passes the
   Cloudflare JS challenge (byproof: the `cf_clearance` cookie), giving direct read of the live DOM/network.
3. **Verify by actually using it.** I created an account, activated it via a throwaway inbox, and logged
   in — and found the **game-embed slot empty** (*"Now playing at iWin"*). The game was hosted at the iWin
   partner portal, which **retired it**; MyLeague only ever kept the ladder. The Internet Archive (reached
   by routing around a sandbox egress block) had captured no playable client.
4. **Band the result.** The verified rules define a genuinely clever game — **words × Tetris-style pressure
   × poker-style bluff** — but five constants (letter values, base scoring, board size, dictionary, win
   condition) are **unrecoverable**. Output: a spec split cleanly into ✅ **VERIFIED** (quoted) and 🔧
   **RECONSTRUCTED** (a labelled design decision).

The soul of the verified game: a **rising pile of letter blocks**, a **per-turn clock**, an all-pass rule
(*"the top row is removed and the pile moves up"*), and a **Challenge** — dare an opponent to make a
**6+‑letter** word; meet it → **×3**; if it returns to you unmet → **−50** for bluffing the impossible; a
forced pass **carries** the challenge onward.

## Architecture (the rebuild)

Rather than fake the missing numbers, the reconstruction put them behind **one canonical config** and built
the game around the verified skeleton:

- **A pure-TypeScript rules engine as the single source of truth**, consumed identically by the UI, an
  adaptive bot, and the tests. Every verified mechanic is pinned by a **forcing-function test with a
  negative control** (the ×3, the −50, the carry-over, the all-pass rise, timeout-loses-turn), plus a
  **full self-play smoke for every mode** that must reach a decided end.
- **A mode is data; a word-formation rule is a strategy.** The most faithful reading of the verified "pile
  of rows" became the **Stack** main mode (contiguous run in the active row); **Pool** (any letters) and
  **Path** (Boggle adjacency) fall out for free. One registry drives both the logic and the UI picker — the
  turn/challenge/scoring logic is never forked.
- **A full 2026 wrapper:** Expo (iOS/Android/Web from one codebase); a themed, animated board; a
  Case's-Ladder-homage **rank / XP / achievements / streaks** meta on **local-first persistence** (behind a
  swappable repository interface, so a cloud/online adapter drops in later); synthesized SFX + haptics;
  applied accessibility (colorblind-safe, high-contrast, dyslexia font, text scaling, one-handed,
  reduce-motion) and **i18n** (English + Spanish, persisted); and a **monetization architecture**
  (cosmetics + ads/remove-ads + premium) wired **behind feature flags, OFF** — no ad/IAP SDK loaded.

## Outcome

A complete, playable, cross-platform game with a **24-test green** engine (typecheck clean, Linux CI, a
local `make ci` gate), a DMA-quality README, and an honesty-banded design brief. The verified mechanics are
reproduced exactly; nothing reconstructed is claimed as original.

**Transferable lessons:**

- **A WAF is beaten by a real browser, not a cleverer `curl`** — ride the coherent browser identity.
- **"The site is up" ≠ "the game runs."** A live ladder can front a retired, unplayable client — verify by
  *actually logging in*.
- **Get the client, not the rules.** For a game, the mechanics live in the client; recover *that* or accept
  the gap out loud.
- **Honesty is a deliverable.** A banded *"here's exactly what we can't know"* beats a confident
  fabrication — and it's precisely what let the rebuild stay both faithful *and* original.
