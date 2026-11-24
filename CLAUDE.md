# CLAUDE.md: Insubordinate Finance: The Terminal

Context for Claude when working in this repository. Read it first.

## What this is
A weekly research dashboard for the ERC project **InsubordinateFINANCE** (PI J. Christopher Mizes, IRD; Kevin Donovan, University of Edinburgh, is AR1 for Nairobi and runs this dashboard). The project asks whether financial centres in the Global South are vectors of financial subordination or offer independence from Northern financial dominance. It covers 11 case-study cities: São Paulo, Santiago, Montevideo, Casablanca, Abidjan, Nairobi, Johannesburg, Port Louis, Mumbai, Bangkok and Ho Chi Minh City.

Every Monday a GitHub Action sweeps sources, filters and de-duplicates them, has Claude (Haiku) tag them, and opens a **review issue** with tick-boxes. Kevin ticks or stars items and closes the issue, which publishes a static site to GitHub Pages and an RSS feed (the future newsletter source).

Write for a researcher, not a developer: explain changes and their trade-offs in plain language, naming the mechanism rather than the code. Honest disagreement and academic rigour are wanted; agreement for its own sake is not.

## Layout
- `config/themes.yaml`: **the sweep profile**. Themes and keywords, cities and aliases, `countries` (count as places for news and grey literature only), finance anchors, negative keywords, research, news and grey queries, watched authors, journals and series, `quality` rules, team.
- `config/sources.yaml`: `news_outlets` allowlist (ranked) plus sources by section: openalex, gdelt, rss, worldbank, pagewatch, email.
- `config/site.yaml`: title and base_url (Kevin edits this one; never overwrite it wholesale).
- `config/participants/*.yaml`: written by the "Update my research focus" issue form.
- `terminal/`:
  - `harvesters.py`: all fetching, with `get_with_backoff` for 429s
  - `dedupe.py`: work keys, news clustering
  - `quality.py`: venue levels, outlet allowlist
  - `relevance.py`: the keyword gate
  - `tagger.py`: Claude relevance 0–3, quality 0–2, note, digest
  - `review.py`: issue body, pre-tick rules, parse ticks
  - `build.py`: static site
  - `cli.py`: commands `harvest`, `publish`, `build`, `suggest`, `focus`, `collect-news`
- `templates/`, `static/`: site (pages: this week, past issues, search, themes & sources, source health).
- `.github/workflows/`:
  - `weekly-harvest.yml`: Mon 05:17 UTC
  - `publish.yml`: on review-issue close
  - `pages.yml`: rebuild on push
  - `forms.yml`: issue forms
  - `news-daily.yml`: daily GDELT collector into `data/news_cache/`
- `data/`: run outputs, committed by the bot. Includes `runs/<week>/candidates.json` and `review.md`, `issues/<week>.json` (published), `health.json` (per-source status, **read this first when diagnosing**), `seen.json`, `venues.json`, `pagewatch/`, `news_cache/`.
- `tests/test_pipeline.py`: offline end-to-end test with every network call mocked. **Run `python tests/test_pipeline.py` after any change.**

## Rules and decisions
- No university credentials in automation. Link only, never republish text. Respect robots.txt (hence no Google News RSS).
- **No paid add-ons** (no Claude web-search pass, no Overton). The free OpenAlex key (`OPENALEX_API_KEY`) is set.
- **Concept-level searching was added across all three sections** (6 Oct): the sweep leaned too
  heavily on named places and institutions, so concept-led work surfaced only when it happened
  to name a case-study city. `research_queries` 46 -> 71, `news_queries` 31 -> 38,
  `grey_queries` 12 -> 28, plus ten new theme keywords. Watch the W42 run for whether this
  over-corrects; the levers are the same lists.
- **No bibliometrics anywhere.** The h-index was removed entirely on 6 Oct — not just as a gate.
  Scholarship earns a pre-tick by collecting signal points: watched journal / watched author /
  team author (2 each), Claude quality 2 (2), reputable publisher, DOAJ, peer-reviewed (1 each);
  2 points pre-ticks. "Peer-reviewed" is only worth 1 on purpose, since nearly every journal
  article claims it, so it cannot pre-tick on its own. Items with too few signals are still
  listed, with their signals shown and the reason visible, just unticked. The only items dropped
  are deny-listed predatory venues, which is a separate judgement from citation counts.
- Don't re-run the weekly harvest mid-week. It marks items as seen, so they vanish from the next Monday issue. `collect-news` is safe to run any time.
- Pushes made by the bot (GITHUB_TOKEN) don't trigger other workflows, so `publish.yml` deploys Pages itself.
- Secrets: `ANTHROPIC_API_KEY`, `OPENALEX_API_KEY`, `IMAP_USER` / `IMAP_PASSWORD` (alerts inbox insubordinatefinanceterminal@gmail.com; may not be set yet). Variables: `REVIEWER` (kevinpdonovan), `CONTACT_EMAIL`, `TAGGER_MODEL`.

## Status (5 Oct 2026)
- Update 1 is live. **Update 2a is applied** (5 Oct, via GitHub Desktop): news gate rebalanced with country names, daily GDELT collector (`.github/workflows/news-daily.yml`), OpenAlex backoff and cap 25, looser archive gate, 6 dead news feeds removed, World Bank lookback 45 days.
- **Caveat on 2a's test coverage.** `tests/test_pipeline.py` passes, but it contains only `test_end_to_end`, and 2a's change to it was limited to loosening one news-gate assertion. The 429 backoff (`get_with_backoff`), the `data/news_cache/` read/write and the `collect-news` command have **no offline coverage**. Treat the first scheduled runs as the real test: check `data/health.json` and whether `data/news_cache/` is filling.
- **52 Google Alerts** exist in the project Gmail (16 places and institutions, 31 concepts from
  the ERC proposal, 5 covering sources that block GitHub's servers). They are listed with their settings in `docs/google-alerts.md`, which is the
  source of truth; the README points there rather than repeating the table. `IMAP_USER` / `IMAP_PASSWORD` were set by Kevin on 6 Oct, so the first
  harvest that reads them is Monday 12 Oct; check the Google Alerts row in `data/health.json`. The email source reads `INBOX` only,
  so do not add a Gmail filter that archives the alerts or skips the inbox. A filter pinning
  `from:googlealerts-noreply@google.com` to "never send to spam" is required and was added on
  24 Nov after Gmail quietly spam-filed every alert for six weeks (`docs/backlog.md` item 3b).

## Scheduling reality, and the October GDELT incident

**GitHub runs these schedules about seven hours late, consistently.** The weekly harvest is set
for Mondays 05:17 UTC and actually starts around 12:15; the daily collector is set for 04:41 and
starts between 10:45 and 11:35. This is queue delay, not jitter — don't treat a missing run as
broken before mid-afternoon UTC.

**What went wrong 6–12 Oct.** Five of the daily collector's six runs hit the 30-minute job
timeout, which GitHub reports as "cancelled" rather than "failed". The sixth finished in 27
minutes and cached nothing. Three compounding causes, all fixed on 12 Oct:

- `get_with_backoff` slept even after its final attempt, so an exhausted query waited
  20+40+80+160 = 300s before giving up. It now breaks out after the last try.
- GDELT used four tries; now three. Worst case per refused query is 60s, not 300s.
- The circuit breaker counted *consecutive* refusals and reset on any success, so an
  alternating fail/succeed pattern never tripped it. It now counts total refusals per run
  (`max_refusals`, default 5), and the "stopped after N refusals" message goes at the *front*
  of the health note — it used to be truncated away by `errors[:3]`.

**The trap worth remembering:** the harvest treated "a cache file exists" as "the cache is
usable". One empty file from a failed collector run meant GDELT reported `ok: true, count: 0`
instead of failing — a silent zero that looks healthier than last week's visible failure.
`_from_gdelt_cache` now returns a `usable` flag and the harvest queries GDELT live when the
cache holds nothing for that source.

`tests/test_pipeline.py` now covers all three: the backoff's final try, the breaker's counting,
and the empty-cache fallback.

## Open question to raise with Kevin after the first run with alerts

The Google Alerts email source is set `filter: false` in `config/sources.yaml`, so alert items
skip the keyword gate and go straight to Claude for tagging. That was sound at 16 narrow alerts;
at 47, including deliberately broad concept alerts, it means paying Claude to read every item
every alert catches. Kevin has no strong view yet and **asked to be shown this again once there
are real numbers**. After the first harvest with IMAP live, report: how many items arrived from
Google Alerts, how many Claude rated >=2, and the resulting share of the tagging spend. Then
propose keeping `filter: false` or switching it on.

## Backlog

Improvements and known faults that are not part of the current task live in
**`docs/backlog.md`** — read it before proposing work, and record new findings there rather than
letting them expire with a session. As of 12 Oct the live faults are Eurodad (403 to GitHub),
GDELT (returning nothing; a reduced query set is awaiting its first run) and the non-Google email
sources (Bloomberg and Scholar both returned zero once IMAP went live).

## To do (Update 2b)
1. ~~Move "From the archive" to the right-hand column~~ **Done 6 Oct**: left = New research; right = News, Reports, From the archive (`templates/week.html`).
2. ~~Finish the rebrand~~ **Done 6 Oct**: README title, `themes.yaml → project.name`, the package
   docstring and the review-issue header. `short_name: InsubordinateFINANCE` is the ERC project,
   not the dashboard, so it was left alone. `SECTIONS` was also reordered to
   `research, news, grey, archive` so the review issue and the stats row match the new columns.
3. ~~Replace h-index gating with multi-signal pre-ticking~~ **Done 6 Oct.** See the decision above.
   Replayed against W41's 36 real scholarly items, exactly one changed outcome (an Indonesian sukuk
   overview in a weak accounting journal, previously pre-ticked because its venue was simply
   unindexed). 6 of 36 pre-tick, against 7 before. The value is not the count — it is that the
   reason is now visible and no decision rests on citations. **Kevin declined the curated-index
   signal because it looked unbuildable; DOAJ turned out to be already cached from OpenAlex, so it
   was added as a 1-point signal.** Remove the `info.get("doaj")` block in `quality.py` to drop it.
   SciELO, AJOL, Cairn, Érudit and Redalyc are still not available and were not attempted.
4. ~~Grey literature fixes~~ **Done 6 Oct.** 17 broken sources removed; `grey` is now 21 sources,
   all verified. Replacements: BIS retired its all-publications feed, so **BIS — FSI publications**
   and **BIS — central bank speeches** were added in its place (both parse; speeches look valuable —
   governors on financial centres). Bretton Woods Project serves HTML at every `/feed/` path, so it
   is now a page watcher on `/articles/`. **The World Bank zero was not the lookback**: the v2 WDS
   API is frozen, newest indexed document 2025-03-12, so any recent-date filter returned nothing.
   Switched to v3, where 20 of the 28 grey queries return documents in a 45-day window.
   **Coverage restored 6 Oct.** Of the nine dropped sources, four are back in code: ODI, CGD and
   the AfDB arrive through a new OpenAlex `institutions` mode (`themes.yaml → watch_institutions`,
   verified live: 16 items in 45 days), and Eurodad's feed was only at the wrong URL
   (`/news?format=rss` works). Five cannot be reached from GitHub Actions and need Google Alerts
   instead — UNCTAD and JSE refuse everything; WFE and Bank Al-Maghrib answer a home connection but
   block datacentre addresses, which nothing on our side changes; Finance in Common renders its
   listing in JavaScript. Those five alerts were created on 6 Oct and are listed in `docs/google-alerts.md` → Set 3,
   so all nine dropped sources are now covered one way or the other.
   The User-Agent is not the problem: a real browser string makes no difference to any of them.
5. Email sources: IMAP went live 6 Oct and Google Alerts work (71 items in W42), but Bloomberg
   and Google Scholar both returned zero. See `docs/backlog.md` item 3.
6. News balance was the W41 complaint (0 news). W42 gave 28 listed, 13 published, 23 of 28 from
   Google Alerts. Watch for over-correction — `docs/backlog.md` item 12.
7. Later: newsletter via Buttondown RSS-to-email; Zotero group library for the archive section;
   decide whether Bloomberg headlines stay team-only once the site is public.
