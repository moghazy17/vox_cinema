# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A single-purpose scraper + notifier: a GitHub Actions cron job runs `check_showtimes.py`, which
checks Date watches for Published or Bookable Showtimes and Movie watches for New Showtimes,
then sends Alerts to their Telegram and/or Discord Channels. There is no server, no package, no build — the repo root *is* the
deployable unit. The one exception is `scheduler/`, an independently deployed Cloudflare Worker that
does nothing but trigger the workflow on time (see below); it contains no scraping logic.

The directory is still named `vox_cinema` for historical reasons; it now watches both VOX Cinemas
Egypt and Scene Cinemas at District 5 and Cairo Festival City.

## Commands

```bash
pip install -r requirements.txt pytest   # deps; python-dotenv optional, only for the helper scripts
pytest -q                                # full suite (tests/test_check_showtimes.py)
pytest -q -k vox                         # single test / group by name substring
python check_showtimes.py                # live run of every Watch; WILL send Alerts + write state.json
WATCHES_FILE=/tmp/scratch.json python check_showtimes.py   # dry-run against a scratch watch config
python send_test_message.py              # one sample alert per watch (real wording), TEST-bannered
python send_test_message.py <watch-id>   # ...or just one watch
python get_chat_id.py                    # print chat IDs from getUpdates (message the bot first)
```

Credentials live in GitHub secrets (`gh secret set`); **what** to watch lives in `watches.json` in
the repo. Verify end-to-end with `gh workflow run test-telegram.yml` (delivery only) or
`gh workflow run check-showtimes.yml` (full scrape + parse + notify).

Env vars: `TELEGRAM_BOT_TOKEN` and `TELEGRAM_CHAT_ID` are required if any Watch routes to
Telegram; `DISCORD_WEBHOOK_URL` is required if any Watch routes to Discord. Watch `channels`
defaults to both. `TIMEZONE` (default
`Africa/Cairo`) is the fallback for watches that don't set their own. `WATCHES_FILE` overrides the
`watches.json` path — the safe way to test config changes. A local `.env` is gitignored and read
only by `get_chat_id.py` / `send_test_message.py`.

## Architecture

`check_showtimes.py` is the whole program. `main()` loads `watches.json`, then calls `check_watch`
per watch inside a try/except so one failing site can't sink the others; the run exits 1 if any
watch failed, after all of them have been attempted.

Per-watch flow: `resolve_target_date` → `site.build_url` → `fetch_page` → `site.parse` →
`should_notify` → state dedupe → `format_message` → `send_telegram`.

Site differences are isolated in the `SITES` dict of `Site` adapters (`build_url`, `parse`,
`display_names`, `headers`, `empty_is_expected`, `soldout_label`). **Add a site by adding an
adapter, not by branching inside the pipeline.**

Load-bearing details that aren't obvious from the code:

- **Absence of showtimes is the signal.** Both sites publish only a rolling window of dates, so
  "parsed nothing" means "not published yet" and exits 0 quietly. The two sites express it
  differently: Scene returns an **empty body**; VOX returns a **full page** with a "No showtimes
  could be found" notice, or ignores the movie filter and lists other movies. That's why each
  adapter carries a slug-aware `empty_is_expected` — for VOX, no showtimes, no notice and no
  other-movies-only response means the markup may have moved and we log a warning instead of
  silently never notifying. If alerts stop, suspect the parser before the schedule.
- **"Published" and "bookable" are different events, and watches choose.** Both sites list a
  date's showtimes before opening sales, so `Watch.notify_on` selects the trigger via
  `should_notify`: `published` (default) fires on any showtime; `bookable` waits for a non-sold-out
  one. When a `bookable` watch is holding off, **state is deliberately not written** — that's what
  lets it keep checking and fire later when sales open. Don't "fix" that by recording it.
- **VOX's "unavailable" is not "sold out".** VOX uses one state for both sold-out and
  not-yet-on-sale, and times routinely flip to bookable (observed live within the hour). Hence
  `Site.soldout_label`: Scene says `sold out` (it has a real `showtime_soldout` class), VOX says
  `not bookable`. Don't collapse these back into one word.
- **VOX renders non-bookable times as `<span>`, not `<a>`.** `span.action.showtime.unavailable`
  entries are real published showtimes that just aren't on sale; the original selector was
  `a.action.showtime`, which silently dropped entire experience groups (GOLD, 4DX). Both element
  types are parsed and spans map to `Showtime.soldout`.
- **`curl_cffi`, not `requests`, for scraping.** Both sites' WAFs reject plain `requests`/`urllib3`
  TLS handshakes with 403; `fetch_page` uses `impersonate="chrome124"`. WebFetch and plain
  `requests` will fail against these hosts — don't "simplify" it back. `requests` is still used for
  the Telegram API, which has no such gate.
- **Scene fetches as XHR, VOX as a navigation.** Hence `SCENE_HEADERS` (`X-Requested-With`,
  `Sec-Fetch-Dest: empty`) vs `VOX_HEADERS` (`Sec-Fetch-Dest: document`). Headers come from the
  adapter, not a global.
- **Three date formats, deliberately.** `business_day=DD-MM-YYYY` (Scene wire), `d=YYYYMMDD` (VOX
  wire), and `YYYYMMDD` as the `state.json` dedupe key. Don't unify them.
- **`vox_display_names` is scoped on purpose.** It reads `article.movie-compare h2`, not the first
  `<h2>` — the page footer has `<h2>Stay in touch</h2>`, which a bare `find("h2")` returns whenever
  the movie block is absent.
- **Cloudflare owns the clock, Actions owns the run.** GitHub's `schedule` trigger is
  deprioritized: it drifts 10-60 minutes and drops firings rather than backfilling them, so `*/10`
  degraded to roughly hourly. API-dispatched runs don't queue that way, so `scheduler/` (a Worker on
  a `*/15` cron) POSTs to the `workflow_dispatch` endpoint and the workflow's own `schedule` block
  is now just a fallback at off-peak offsets. **Don't port the scraper into the Worker** — `fetch()`
  there can't do `curl_cffi`'s TLS impersonation, so it would be back to 403s with no workaround.
  The Worker needs a fine-grained PAT with **Actions: write** on this repo only, stored via
  `wrangler secret put`. Expect duplicate runs occasionally (Worker + fallback); `state.json`
  dedupes them.
- **State is committed back to the repo.** `state.json` stores Date watch keys under `notified_for`
  as `{watch_id: "YYYYMMDD"}` and Movie watch identities under `movie_alerted` as
  `{watch_id: {identity: "YYYYMMDD"}}`. Past Movie watch dates are pruned; New Showtime identities
  are recorded only after delivery. The workflow commits state after changes. That's the dedupe mechanism. `load_state` migrates the legacy
  flat-string form onto the first watch. A watch's `id` *is* its dedupe key — renaming an id
  re-arms that watch. Expect `main` to receive bot commits, so pull before pushing.
- **Movie match uses listings before Showtimes.** Scene listing discovery reads each selected
  Cinema's home page (`a[href*="/movie-details/"]`); `/next_releasing` has no raw movie links.
  VOX reads `/movies/whatson`, `/movies/comingsoon` (`article.movie-summary[data-slug][data-title]`)
  and `/showtimes` (`input[name=m]`). Listing requests use navigation headers, including Scene;
  `PacedFetch` caches listing successes and failures across Watches for the run. Keep listing
  sources and parsers on the Site adapter. Match all keywords against slug/title, ignoring case
  and treating hyphens, underscores and whitespace equally. **The `avengers` keyword trap:** it
  also matches `avengers-endgame-encore`; use `doomsday` to find just the Doomsday releases.
  Config keeps `movie` as slug lists, with sibling `match` as a shared list or per-Site map.
  Heads-up Alerts exclude explicit slugs; `movie_listed` stores `{watch_id: ["site:cinema:slug"]}`
  (`site` in the Cinema position for VOX). Keep these identities indefinitely and commit them
  only after delivery, alongside `movie_alerted`.
- **`experiences` filters after parsing.** An optional Movie watch list (e.g. `["IMAX"]`),
  matched as a case-insensitive part of the Experience label. Filtered-out Showtimes are not
  recorded in state, and heads-up Alerts are suppressed because listings carry no Experience.
- **Movie watch discovery and identity matter.** VOX's cinema-less movie showtimes page supplies
  the date picker; each date page lists Cinemas, filtered after parsing. VOX `data-id` is the
  Showtime identity even when Not bookable. Scene discovers dates per Cinema; its identity combines
  Cinema, date, time and Experience. `SCENE_CINEMAS` maps `district-5` and
  `cairo-festival-city` to their URLs and names; a Scene Date watch defaults to District 5.
- **VOX's cinema-less picker can hide real Showtimes.** Observed 2026-10-28:
  `/showtimes?m=avengers-doomsday` has the empty notice and no picker, while its
  `&d=20261217` page ignores the unsupported movie filter and lists separate
  `article.movie-compare[data-slug]` blocks for Infinity Vision and Dune: Part Three.
  The plain slug has no Showtimes on that page; Almaza IMAX 7:30pm (`0047-276744`)
  belongs to Dune. Parse only the watched slug's own article, so other movies never
  become its Showtimes or Alerts. Other-movies-only dated pages are expected empty
  results, without markup warnings. Dated pages can also lack date navigation.
  A missing picker is not proof that a slug
  has no Showtimes. Discover all of a Watch's slugs on a Site first, then use the
  union of their dates for each slug. Seat watches also add every date from
  max(today, configured start) through configured end. Fetch dates absent from
  a slug's own picker explicitly; the ordinary empty notice there is expected.
  Keep this union Site-agnostic in the shared pipeline, bounded by existing Watch
  filters. `PacedFetch` caches page successes and failures for the run, while
  seat-session GETs (including processing polls) remain uncached.
- **Discord mentions are restricted.** The webhook sender sets `allowed_mentions` to the Watch's
  listed users, disabling role and everyone mentions. Alerts use each Watch's Channels, defaulting
  to both; a failed Channel causes a retry and may duplicate delivery to a successful Channel.
- **Bookable on VOX ? seats left.** A full house can still have a booking link.
  Seat watches use Movie watch discovery, then filter one Cinema, inclusive dates,
  earliest local start and Bookable status before reading seat maps. `Site.read_seats`
  owns this capability; Scene has none. Keep Site behavior on the adapter.
- **Seat maps need one cookie Session per read.** With curl_cffi `chrome124`, GET
  `/booking/<id>` and retain the final `/booking/<uuid>_<id>/guest/processing` URL;
  GET that booking base's `/seats/fetch`, then poll `/seats/processing?json=1` with
  `X-Requested-With: XMLHttpRequest` and `Accept: application/json`, at most five
  times with two-second waits. When `data.status == 1`, GET `data.url` for the map.
  Use `PacedFetch.session()` so every request shares pacing with ordinary fetches;
  inject the session factory and sleep in tests. These are GETs only: never select
  or reserve seats. Processing/HTTP/markup failures isolate one Showtime and fail
  the run; they must not re-arm its state.
- **Count only the seating plan.** `.seating-plan td.seat.<category>` without
  `sold` or `blank` are free; the legend outside the plan is not a seat. Category
  matching ignores case and Regular maps to `standard`. Labels come from
  `label[title]`. An absent category is logged and skipped; a missing plan is a
  failure. `seat_alerted` stores `{watch_id: [currently_fired_showtime_identities]}`.
  Add identities only after Alert delivery; remove them below the threshold to
  re-arm, saving that removal even when there is no Alert. Unchanged state is not
  written. Retain the existing Date/Movie state keys when loading seat state.
- **Scene parsing keys off `ex_*` classes.** Experience groups are `<span class="ex_imax|ex_vip|
  ex_stand">` labels; `ex_*_content` wrappers are excluded so only label spans match. Sold out =
  `showtime_soldout` class or a `javascript:` href.

## Tests

`tests/` covers the pure functions: date resolution (frozen clocks, never `datetime.now`), both
parsers against saved HTML in `tests/fixtures/`, URL building, `watches.json` validation, and state
migration, Movie watch discovery, dedupe, pruning, Channels, and sample Alerts. Real network,
Telegram/Discord delivery, and the workflow state commit are untested by design.
`test_repo_watches_file_is_valid` asserts the committed `watches.json` actually loads and still
contains the Avengers Movie watch and Almaza Premium Seat watch — it guards production config, so don't relax it.

When a site's markup changes, capture a fresh page into `tests/fixtures/` and fix the parser against
it rather than testing live.

## Gotchas

- `TELEGRAM_CHAT_ID` points at a shared group. If Telegram promotes that group to a supergroup its
  ID changes to a `-100…` form and sends fail silently — re-fetch via `get_chat_id.py` and update
  the secret.
- Fixed-date watches go dormant once the date passes (logged, not an error). Remove them from
  `watches.json` when they're done.
- The workflow needs **Read and write** workflow permissions to push `state.json`.

## Agent skills

### Issue tracker

GitHub Issues on moghazy17/vox_cinema via `gh`. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five roles (needs-triage, needs-info, ready-for-agent, ready-for-human, wontfix). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: root `GLOSSARY.md` + `docs/adr/`. See `docs/agents/domain.md`.
