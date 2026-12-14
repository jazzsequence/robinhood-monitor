# CLAUDE.md — robinhood-monitor

> **At the start of every session, read `session_notes.md`** for current project state, recent changes, and known issues. Update it at the end of the session before closing.

Daily Robinhood portfolio digest: pulls live positions, enriches with technical indicators (RSI, MAs, volume), scans a self-updating watchlist for momentum opportunities, fetches market news from the Robinhood/Sherwood newsletters (with wire feeds as fallback) plus per-ticker Yahoo Finance news, generates a Claude AI analysis, and emails a formatted HTML digest.

## Project Structure

| File | Purpose |
|------|---------|
| `portfolio_monitor.py` | Main script — orchestration, prompt, digest, state |
| `portfolio_risk.py` | Pure risk calculations (gain giveback, correlation clusters, benchmarks) + their text rendering. Split out because `portfolio_monitor.py` is already 3.6k lines; importable for tests |
| `market_regime.py` | Regime block (index drawdowns, VIX, 20-session tape → UPTREND/CORRECTION/DOWNTREND), the multi-day dip stabilization test, and the buy-tranche schedule. Importable without the rest |
| `macro_view.py` | Weekly 2–3 week macro read distilled from the newsletter archive (one Sonnet call per week, quote-verified, cached in `macro_view.json`) |
| `macro_view.json` | Cache of the weekly macro read (gitignored; regenerated when ≥ 7 days old — delete it to force a refresh) |
| `newsletter_views.py` | Distills each Sherwood newsletter into verified analyst views, events and a dated catalyst calendar (one model call per issue), plus the prompt/digest renderers for them. Importable without the rest of `portfolio_monitor.py` |
| `tickers.json` | Screener watchlist — read at startup, rewritten by Claude each run |
| `news.json` | Latest run's fetched news with URLs (overwritten each run, gitignored) |
| `last_analysis.json` | Full daily technical snapshot + analysis. Lives in `~/Dropbox/robinhood-monitor/` (gitignored — repo is public and this carries real dollar figures), synced across machines via Dropbox instead |
| `protected_commitments.json` | Outstanding protected-symbol reinvestment commitments. Also Dropbox-synced, same reasoning as above |
| `ethical_exclusions.json` | Ethically-screened symbols and screening cache (committed — auto-pushed by the script; syncs across machines via git, since it carries no dollar figures) |
| `requirements.txt` | Python dependencies |
| `.env` | Credentials (never commit) |
| `.env.example` | Credentials template |
| `.robin_token` | Cached Robinhood session (never commit) |
| `monitor.log` | Appended each run |
| `.venv/` | Virtual environment (never commit) |

## Running

```bash
.venv/bin/python portfolio_monitor.py
```

Logs to stdout and `monitor.log`. Sends an HTML digest email on success, an error email on failure. Non-critical failures (news fetch, watchlist sync, ticker recommendations) are logged and skipped without aborting.

**First run:** Robinhood will prompt for MFA/device approval. Complete it interactively. The session is cached in `.robin_token` for subsequent silent runs.

## Auth Failures: Stale Token and Pickle Truncation

When the session expires, `reauth.py` copies the web app's token from the browser's
`localStorage` into `~/.tokens/robinhood.robin_token.pickle`. Two non-obvious failure modes:

- **Stale browser token.** If the robinhood.com tab sat idle, `web:auth_state` still holds an
  already-expired access token. Saving it gives a 401 `JWT verification failed` on every endpoint
  and the 6am run fails exactly as if reauth never happened (2026-10-09: token `exp` was 3 days old).
  `reauth.py` now decodes the JWT `exp` and refuses to save an expired token. Fix: hard-reload
  robinhood.com and click around so it refreshes, then rerun.
- **Pickle truncation.** `robin_stocks.login()` opens the pickle with `'wb'` *before* checking the
  login response, so a failed password login leaves a 0-byte file and destroys the session reauth
  just wrote. `robinhood_login()` snapshots the pickle before `r.login()` and restores it if it comes
  back empty (logged as `Fresh login left an empty session file`).

Diagnosing: `ls -la ~/.tokens/` (0 bytes = truncated), then decode the access token's `exp` claim.
Never print the token itself.

## Environment Variables

```
ROBINHOOD_USERNAME=
ROBINHOOD_PASSWORD=
ANTHROPIC_API_KEY=
GMAIL_ADDRESS=
GMAIL_APP_PASSWORD=   # Gmail App Password, not account password
```

Copy `.env.example` to `.env` and fill in values. `python-dotenv` loads `.env` from the working directory — cron must `cd` into the project first or `.env` won't be found.

## Dependencies

```bash
.venv/bin/python -m pip install -r requirements.txt
```

Key packages: `robin_stocks`, `yfinance`, `anthropic`, `python-dotenv`, `pandas`, `numpy`, `requests`, `feedparser`.

Python 3.11+ required (uses `float | None` union type syntax).

## Key Constants (top of `portfolio_monitor.py`)

| Constant | Default | Purpose |
|----------|---------|---------|
| `TICKERS_FILE` | `tickers.json` | Path to screener watchlist |
| `NEWS_FILE` | `news.json` | Path to news cache |
| `MIN_SCREENER_TICKERS` | `25` | Minimum watchlist size |
| `MAX_SCREENER_TICKERS` | `40` | Hard cap on watchlist size |
| `WATCHLIST_MIN_SCORE` | `15` | Minimum momentum score to surface a Robinhood watchlist ticker |
| `CLAUDE_MODEL` | `claude-sonnet-5-5` | Model for the analysis, newsletter extraction and macro read. Adaptive thinking is ON by omission of the `thinking` param (5-5 returns a 400 for `{"type": "disabled"}`) — see Model & Thinking (2026-11-24) |
| `CLAUDE_ANALYSIS_EFFORT` | `high` | `output_config.effort` for the analysis call; extraction and the macro read use `low` (`EXTRACTION_EFFORT`, `MACRO_EFFORT`) |
| `CLAUDE_MAX_TOKENS` | `16000` | Max response length for analysis, **including thinking tokens** (the TL;DR is written last, so truncation loses it — `_fallback_tldr()` recovers it; `stop_reason` is logged). Capped at 16000 for the SDK's non-streaming timeout guard |
| `RSI_PERIOD` | `14` | RSI calculation window |
| `MOMENTUM_TOP_N` | `10` | Max momentum candidates returned |
| `USER_WATCHLISTS` | `{"My First List", "Gaming", "Tech"}` | Your watchlists (highest priority) |
| `ROBINHOOD_WATCHLISTS` | `{"Cannabis", "Software"}` | Robinhood-provided watchlists (lower priority) |
| `PROTECTED_SYMBOLS` | `{"COST"}` | Core long-term holdings — trims are heavily constrained, see below |
| `PROTECTED_COMMITMENT_MAX_DAYS` / `PROTECTED_COMMITMENT_RESTORE_FRACTION` | `14` / `0.6` | A confirmed reinvestment commitment expires this many days after the trim; buys after the trim adding back this share of the trimmed $ (at any price) also clear it |
| `NEWSLETTER_MAX_CHARS` | `12000` | Per-issue cap on newsletter text reaching the prompt |
| `CATALYST_TAG_DAYS` / `CATALYST_HORIZON_DAYS` | `4` / `10` | (`newsletter_views.py`) a held name reporting inside the first window gets a `[REPORTS EARNINGS …]` tag; catalysts past the second are ignored |
| `PROTECTED_TRIM_MAX_PCT` | `0.10` | Max fraction of a protected symbol's own equity trimmable per action |
| `SMALL_POSITION_THRESHOLD` | `10` | Equity ($) at/under which a position is a stale-cleanup candidate |
| `WATCH_ITEM_MAX_AGE_DAYS` | `15` | Days a "one key thing to watch" item is carried forward and re-reported (was 5 until 2026-11-24) |
| `WATCH_ITEM_MIN_RESOLVE_AGE_DAYS` | `5` | A RESOLVED verdict on a watch item younger than this is ignored (item stays open) |
| `WATCH_ITEM_MAX_OPEN` | `3` | Max watch items open at once |
| `WATCH_ITEM_MAX_SYMBOLS` | `8` | Max symbols tracked per watch item |
| `BREADTH_HISTORY_LEN` / `BREADTH_DETAIL_ROWS` | `20` / `7` | Sessions of portfolio breadth kept, and how many are printed in full in the prompt (older ones are a one-line roll-up). Was 5 until 2026-11-24 |
| `TRANCHE_SCHEDULE` | `CORRECTION (5%, every 2 sessions)`, `DOWNTREND (3%, every 3)` | (`market_regime.py`) size of the idle-cash tranche as % of portfolio value (capped at the idle cash actually in the account — never a deposit) and minimum trading sessions between buys; sale-funded buys are not capped; UPTREND has no cap |
| `CORRECTION_SCORE` / `DOWNTREND_SCORE` | `2` / `4` | (`market_regime.py`) regime score thresholds (of 5 conditions) |
| `DIP_BASE_SESSIONS` / `DIP_LOW_LOOKBACK` | `5` / `20` | (`market_regime.py`) a dip is stabilized when no close in the last 5 sessions undercut the lowest close of the 20 before them |
| `MACRO_WINDOW_DAYS` / `MACRO_MAX_AGE_DAYS` | `21` / `7` | (`macro_view.py`) archive window read and cache lifetime |
| `GIVEBACK_MIN_PEAK_GAIN_PCT` / `GIVEBACK_ALERT_PCT` | `20` / `33` | (`portfolio_risk.py`) peak gain over cost needed to be protectable / share of it surrendered to alert |
| `CONCENTRATION_ALERT_PCT` | `25` | (`portfolio_risk.py`) cluster share of equity flagged CONCENTRATED |
| `CLUSTER_CORR_THRESHOLD` | `0.45` | (`portfolio_risk.py`) average-linkage cutoff for "moves together" |
| `BREAKDOWN_MA_SHARE` / `BREAKDOWN_DRAWDOWN_PCT` | `0.6` / `8` | (`portfolio_risk.py`) cluster breakdown trigger: share of names under their own 50-session average, and % under the cluster's 60-session high — see Cluster Breakdown |
| `BREAKDOWN_TARGET_PCT` / `BREAKDOWN_MAX_CUT_SHARE` | `25` / `0.5` | (`portfolio_risk.py`) a broken-down cluster is cut toward this share of equity, never by more than this fraction of the cluster per session |
| `MIN_PARTIAL_TRADE_USD` | `10` | (`portfolio_risk.py`) smallest partial sale ever recommended; anything under it is only valid as a **full exit**. Also hard-coded as "$10" in the `POSITION-SIZE-AWARE TRIM SIZING` and `CLUSTER BREAKDOWN` prompt text — keep in step |
| `CLUSTER_CUT_MIN_FRACTION` | `0.85` | (`portfolio_monitor.py`) trims summing to less than this share of the required cut are logged as under-delivered |
| `ETHICAL_SCREEN_CRITERIA` | (see below) | Exclusion rubric applied by the ethical screen — not a user-curated symbol list |

## Script Flow

1. Load `.env` via `python-dotenv`
2. Load `tickers.json` into screener watchlist
3. Robinhood login (session-cached in `.robin_token`)
4. Fetch open positions + cash balance via `robin_stocks`, plus filled order history and **pending (unfilled) orders** — see Pending (Unfilled) Orders
5. Fetch market data for portfolio symbols + screener tickers (yfinance, bulk)
6. Score Robinhood watchlist tickers not in screener/portfolio — surface interesting ones as preferred add candidates
7. Compute indicators per symbol: RSI, MA50, MA200, volume ratio, daily % change
8. Run momentum scan — score each screener ticker (0–100), return top N
9. Build summary dict
10. Fetch market news (Sherwood newsletters via IMAP, else first fresh wire feed — see Market News Sources); when newsletters are present, distill them into verified analyst views / events / catalysts (`newsletter_views.extract_all`, one Sonnet call per issue, non-critical — see Newsletter Analyst Views & Catalysts); fetch per-ticker Yahoo Finance news (parallel); save to `news.json`
11. Call Claude Haiku for ticker recommendations (JSON: adds + removes with reasons, informed by news + watchlist candidates) → rewrite `tickers.json`
11b. Build the risk context (`portfolio_risk.build_risk_context`) from the price history `fetch_bulk_market_data` stashed in `PRICE_HISTORY` — non-critical, omitted on failure. Includes the per-cluster **breakdown** flag and required cut (see Cluster Breakdown)
11c. Compute the market regime (`market_regime.compute_regime`: SPY/QQQ/SOXX/VIX history, holdings under their averages, 20-session tape) — non-critical, omitted on failure, and with it the buy cap — see Market Regime below
12. Compute session breadth (keyed by the session the closes belong to; the 20-session history is reconstructed from price history), derive the regime buy budget, and load any still-open watch items — see Session-Over-Session Continuity
12b. Load/refresh the weekly macro read (`macro_view.ensure`; usually a cache read, one Sonnet call when ≥ 7 days old)
13. Call Claude Sonnet for portfolio analysis
14. Parse the analysis's `SINCE LAST SESSION` verdicts (closing resolved/escalated watch items) and its new `ONE KEY THING TO WATCH` line (snapshotting baselines for next run)
15. Format HTML + plain text digest (includes watchlist changes with linked articles, news sections)
16. Send via Gmail SMTP SSL (port 465)

## Cash Balance

`get_cash()` sums the `portfolio_cash` field across `load_account_profile(dataType="results")`. Two earlier fixes (`load_portfolio_profile()['withdrawable_amount']`, then a single account's `load_account_profile()['cash']`) both read $0 — this account is on margin, and margin accounts hold settled cash against margin, so neither field reflects actual spendable balance. `portfolio_cash` was confirmed against a live account: it matched `load_portfolio_profile()`'s `equity - market_value` exactly, and matched the real balance shown in the Robinhood app.

## Pending (Unfilled) Orders

An order placed over a weekend or after hours sits in Robinhood in a `queued`/`confirmed`/
`unconfirmed`/`partially_filled` state until the next session opens. Such an order is invisible to
**both** account reads the script otherwise trusts: `get_open_stock_positions()` (no shares are held
yet) and `get_recent_orders()` (which keeps only `state == "filled"`). That blind spot produced a
real failure on 2026-08-17 — a weekend IONQ buy left the symbol looking unowned *and* left its
committed cash looking spendable, so the 6am Monday analysis recommended buying IONQ with money
already spent on IONQ.

`get_pending_orders()` closes it, via `r.get_all_open_stock_orders()`. Enforcement is mechanical,
the same pattern as trim warnings and protected commitments:

- **Pending buys count as owned.** `committed_symbols = portfolio_symbols | pending_buy_symbols`
  feeds the momentum scan, the screener data fetch, and the watchlist-candidate exclude set, so the
  symbol can never surface as a candidate. `build_prompt` filters held/pending symbols out of the
  momentum section a second time at render, since that section's header is the one place the prompt
  asserts a symbol is unowned.
- **Pending sells are not funding sources.** The position is tagged NOT FUNDING-ELIGIBLE and dropped
  from ELIGIBLE FUNDING SOURCES / PROTECTED SYMBOLS, so proceeds already in flight can't be
  double-counted.
- **Committed cash is not spendable.** `uncommitted_cash = cash - committed_cash` (summed notional of
  open buys). Robinhood does not reliably deduct a queued order from `portfolio_cash`, so this is
  netted in Python. The prompt's `Available Cash:` line, both digests, and `last_analysis.json` all
  lead with the deployable figure, showing the gross total only as a parenthetical.
- The `PENDING ORDERS` hard constraint in `CLAUDE_SYSTEM_PROMPT` states that absence from CURRENT
  POSITIONS and RECENT TRANSACTIONS is *not* evidence a symbol is unowned.

`_order_notional()` reads the dollar value across Robinhood's several order shapes: nested
`dollar_based_amount`/`total_notional`/`executed_notional` blocks (dollar-based fractional orders
often carry no `quantity` until they fill), falling back to `quantity × price`.

## TL;DR Ordering

The digest's TL;DR is generated **after** the analysis blocks, not before, and the parse in
`get_claude_analysis()` splits on the **last** `\n---\n` (`rsplit`) rather than the first.

The `TL;DR — WRITTEN LAST, ON PURPOSE` rule in `CLAUDE_SYSTEM_PROMPT` asks it to do **two** jobs,
in order:

1. **Read the broad market mood** — risk-on/risk-off, which sectors are leading or breaking down,
   how broad the move is, what the news flow is fixated on, and whether it looks like a one-day
   wobble or something sustained. Drawn from the market news plus the *breadth* of moves across the
   whole position list, not from any single ticker.
2. **Connect that mood to the decisions actually recommended** — the mood is the "why now" behind
   the advice, stated explicitly. A sector-wide selloff with intact theses is why almost everything
   is a hold; one real catalyst breaking is why the single buy goes where it goes.

The ordering is what makes job 2 possible, and it is not an implementation detail. The analysis call
ran with `thinking={"type": "disabled"}` when this was written (adaptive thinking was turned on 2026-11-24 —
see Model & Thinking; the ordering is kept), so whatever the model emits first *is* its first reasoning
about the portfolio. The original prompt said "First, write 2-3 sentences framed as a tl;dr…" and
framed it as "not a trade recommendation, but the broader context" — so it was written before any
trim/buy/hold decision existed *and* was pushed away from the advice, and it routinely narrated a
market theme that contradicted the recommendations printed beneath it in the same email. Generating
it last means the model reads the mood and then explains its own committed decisions through it.

The prompt states plainly that a TL;DR telling a different story than the advice beneath it is a
failure rather than a difference in altitude, and that if the market mood genuinely argues against
the recommendations then the *recommendations* are what need fixing.

The TL;DR rule also carries a continuity clause — read the breadth series and the prior TL;DR,
say which session of a condition this is rather than re-narrating it as new, and never hint at a
shift without either acting on it or naming the checkable trigger (which then belongs in the watch
item). See Session-Over-Session Continuity.

`rsplit` also makes the parse strictly more robust than the old `split`: a stray `---` inside the
analysis can no longer steal the boundary and swallow the recommendations. A trailing separator
after the TL;DR is stripped before splitting, and a response with no separator at all still falls
back to empty TL;DR + full text as analysis.

## Session-Over-Session Continuity (breadth + watch items)

The digest used to have no memory of its own narrative. Several consecutive runs opened with a
near-identical TL;DR about the same chip-sector pullback, each written as if that morning had
discovered it, and each closing with a "watch whether this is a one-day wobble or something
broader" line that the next run never followed up on. Both halves are structurally unfixable by
prompt wording alone: with thinking disabled (as it was then) the model saw one day's snapshot plus
the prior run's prose, and has no measured record of what the thing it flagged actually did.

So this is the third place in the codebase using the **Python-tracked state, not model
self-restraint** pattern (after `compute_trim_warnings` and protected-symbol commitments). Both
pieces of state ride on `last_analysis.json` rather than a new file — it is already dual-written
with a local mirror, already gitignored (real dollar figures, public repo), and already loaded
before the prompt is built.

### Market breadth

`compute_breadth()` reduces the position list to advancers/decliners, median move, and how many
are above their MA50. `build_breadth_history()` appends it to the prior run's series (replacing a
same-date entry, so a same-day rerun doesn't stack a duplicate) and keeps the last
`BREADTH_HISTORY_LEN` sessions; `describe_breadth_streak()` names the current run of down- or
up-breadth sessions. The whole series is injected as `=== MARKET BREADTH ===`, and the
`SESSION-OVER-SESSION CONTINUITY` hard constraint tells the analysis to characterize today's mood
*relative to* those rows and the prior TL;DR — naming which session of a condition this is rather
than re-narrating a multi-day pullback as this morning's news, and stating plainly when the
recommendations are unchanged plus the condition that would change them.

### Watch items

`ONE KEY THING TO WATCH TODAY:` is now a tracked commitment rather than a closing flourish:

- `extract_watch_item()` parses the line out of the analysis (pure string work, no extra API
  call), matches the symbols it names against the run's known universe, and **snapshots each
  one's current price/RSI/vs-MA50/volume** as a baseline.
- `carry_forward_watch_items()` reloads still-open items — younger than
  `WATCH_ITEM_MAX_AGE_DAYS`, not flagged today (a same-day rerun has nothing to report yet),
  capped at `WATCH_ITEM_MAX_OPEN`.
- `watch_item_deltas()` computes then→now for each tracked symbol, and those figures go into the
  prompt as `=== OPEN WATCH ITEMS ===`. The `WATCH ITEM FOLLOW-THROUGH` hard constraint requires
  the analysis to open with a `SINCE LAST SESSION` block, one line per open item, citing the
  supplied numbers and ending in exactly one of `RESOLVED` / `STILL OPEN` / `ESCALATED` —
  where ESCALATED requires a matching action line in TRIMS/EXITS or BUYS, and "still open" for
  several sessions while the numbers trend consistently one way is explicitly called a failure.
- `apply_watch_verdicts()` closes items marked RESOLVED or ESCALATED so an answered question stops
  being re-asked. This is the one place a verdict is taken from the model's prose rather than from
  real data — unlike a protected-symbol commitment, nothing here moves money, and a tracker
  silting up with zombie lines would be its own kind of daily repetition. It is deliberately
  conservative: an item closes only when a line naming one of *its own* symbols carries the
  verdict word, and anything unmatched stays open.
  RESOLVED is **age-gated** (`WATCH_ITEM_MIN_RESOLVE_AGE_DAYS`): on 2026-10-02 a multi-session MU
  cushion-compression watch was closed as "resolved bullish" the morning after it was flagged, off one
  up day, and the idle cash was then deployed into that same bounce. Younger items now stay open
  regardless of the verdict; ESCALATED is not gated (it already requires a real action line).
- `merge_watch_item()` folds today's item into the open list. A restatement (any symbol overlap)
  updates the text in place but **keeps the original `flagged_date` and baseline** — that is what
  makes a multi-session trend measurable instead of resetting to zero every morning. The prompt
  tells the model this, and tells it to restate deliberately rather than invent a new item when
  the old one still matters.
- The `ONE KEY THING TO WATCH TODAY` instruction now requires the line to be *trackable*: at least
  one specific symbol plus a condition a later run can check against price/RSI/MA data. "Watch
  whether the pullback continues" is invalid; "watch whether MU holds its MA50 near $X" is.

The digest renders both as a **Trend Tracker** section (breadth series + each open item with a
then→now table) directly under the TL;DR, so the follow-through is visible even if the analysis
prose is terse about it. It shows the items that were open *at the start of the run* — what the
analysis was asked to report on; verdict closures take effect on the next run.

## Analysis Persistence (Dropbox is not trusted alone)

`save_analysis()` writes **two** copies and `load_last_analysis()` reads whichever is intact and
newest:

| Constant | Location | Purpose |
|----------|----------|---------|
| `ANALYSIS_FILE` | repointed to `~/Dropbox/robinhood-monitor/` by `resolve_sync_paths()` | cross-machine sync |
| `ANALYSIS_MIRROR_FILE` | repo-relative `last_analysis.json`, **never** repointed | survives Dropbox eating the synced copy |

Both are gitignored under the same filename, so neither reaches the (public) repo.

**Why the mirror exists — a confirmed, still-live Dropbox fault.** On 2026-08-19 the Dropbox copy
read back as **0 bytes** despite the run logging `Analysis saved to …`, which broke the MCP
workflow that reads this file. Reproduced directly: a 514-byte write with `flush()` + `os.fsync()`
verified non-empty immediately after close, then measured 0 bytes 1.5 seconds later. A probe file
under a *new* name in the same directory survived intact for minutes, so it is not selective sync
or dehydration — Dropbox is actively zeroing these two specific paths, which have an existing
(evidently corrupt) sync record. `protected_commitments.json` is in the same state.

This is a Dropbox-side problem, not a code bug. The mirror means the script is correct regardless,
but **cross-machine sync for these two files is dead until the Dropbox state is repaired** (delete
them via the Dropbox web UI and let them be recreated, or roll back via version history). Until
then each machine effectively uses its own local mirror.

`save_analysis()` now also `fsync`s each write, verifies the file reads back non-empty, logs an
error naming any location that fails, and raises only if *no* location persisted.
`load_last_analysis()` treats a 0-byte file as absent (with a warning) rather than as a parse error.

## Market News Sources

Market news has a **trust hierarchy**, because the account owner trusts Robinhood's own analysis
over other traders' commentary. The two tiers are labelled in the prompt and the system prompt's
`NEWS SOURCE TRUST` rule tells the analysis how to weight each:

1. **Sherwood newsletters (preferred)** — fetched over IMAP from Gmail. Editorial analysis from
   the brokerage the portfolio is held at, not a wire summary. `SHERWOOD_NEWSLETTERS` lists them
   as `(name, sender)`; note the **differing domains**, neither guessable from the other:

   | Newsletter | Sender | Content |
   |---|---|---|
   | Snacks | `hello@snacks.robinhood.com` | Daily market wrap, written takeaway, chart of the day, **next session's earnings calendar** (no other source here provides this) |
   | EntryPoint | `entrypoint@sherwoodmedia.com` | Market insights and technical signals |

   The newest real issue of *each* is ingested, newest first. When any is available the wire feeds
   are not fetched at all. To add Scoreboard or another, append to the list.
2. **Wire feeds (fallback)** — `MARKET_NEWS_FEEDS`, used only when no recent Snacks issue exists.
   Marked in the prompt as a less-trusted source whose headlines are facts, not analysis; the
   analysis is told to keep the macro read tentative and not build a thesis on them.

### How the newsletters are ingested

- **No new credentials.** `fetch_snacks_newsletter()` logs into `imap.gmail.com` with the
  `GMAIL_ADDRESS` / `GMAIL_APP_PASSWORD` already used for sending. `imaplib` is stdlib.
- **Mailbox order** (`NEWSLETTER_MAILBOXES`): `[Gmail]/All Mail`, `INBOX`, then `[Gmail]/Trash`.
  All Mail holds everything retained, **including archived mail**, which is why archiving is the
  recommended habit — archived issues are found on the first search and are never auto-removed.
  Trash is searched last as a safety net, since a read-and-deleted issue is still the day's
  analysis, but Gmail purges Trash after ~30 days so it is not somewhere to rely on.
- **Subscription mail is filtered out** (`_is_newsletter_issue`). Welcome and confirmation emails
  come from the *same address* as the issues and are frequently the **newest** message from that
  sender — on 2026-10-23 the newest mail from Snacks was "Thank you for subscribing to Snacks!",
  so taking the latest message alone would have fed the analysis a signup receipt as the day's
  market news. Two independent checks: a subject pattern (`NEWSLETTER_SKIP_SUBJECT`) and a
  `NEWSLETTER_MIN_CHARS` (400) floor, since a real issue cleans to ~2KB and a receipt to a few
  hundred characters. Candidates are gathered across all mailboxes and tried newest-first, so a
  confirmation email sitting on top of a real issue is skipped rather than ending the search.
- **The issue is passed to Claude as prose, not parsed into fields.** `_clean_newsletter_text()`
  strips the table scaffolding these emails are built from, the tracking-link remnants, photo
  credits, the repeated preheader line, and the legal footer, then caps the result at
  `NEWSLETTER_MAX_CHARS` (12000, per issue — it was 5000, which cut off the back half of every
  issue: Snacks' "This Week" earnings calendar sits at the very end of a ~7.4k issue and EntryPoint's
  strategist quotes in the last half of ~11.2k; neither ever reached the model before 2026-10-26). Section structure is left intact on purpose: there are no
  per-section regexes to break when the layout changes, and the takeaway reaches the model in
  Sherwood's own words. The *analysis* in the prose is additionally distilled into structured items —
  see Newsletter Analyst Views & Catalysts below.
- **Whitespace-only text nodes are kept as a space** (`_TextExtractor.handle_data`). Snacks is
  HTML-only and often separates inline elements with nothing but `<a> <strong>…`; dropping those nodes
  glued words together ("fromCadence", "EntryPoint last Friday" → "entrypointlast"), which also broke
  exact quote matching.
- **Tickers are extracted mechanically, not linguistically.** The newsletter links every company
  it mentions to `robinhood.com/stocks/<TICKER>`, wrapped as a base64 path segment inside a
  `link.sherwood.news` tracking URL. `_decode_tracking_url()` + `_extract_tickers()` recover them,
  so the ticker list cannot hallucinate a symbol. It feeds both the analysis prompt and the
  ticker-recommendation call.
- **HTML without a dependency.** These emails are usually HTML-only, and a newsletter's
  `text/plain` part is often a "view in browser" stub, so `_message_body()` only trusts it above
  500 chars and otherwise converts the HTML with `_TextExtractor` (stdlib `html.parser`) — no
  BeautifulSoup. `_html_to_text()` also returns the hrefs, which is where the tickers come from.
- **Fails soft, never raises.** Missing credentials, an unreachable mailbox, no matching message,
  or an issue older than `NEWS_MAX_AGE_DAYS` all return `None`, and the run falls through to the
  wire feeds. The reason lands in the log and in the digest's warning block.
- `news.json` stores the issues actually used under `newsletters`.

## News Freshness

**A feed can die while still serving.** Robinhood wound down the Sherwood News website around
mid-2026 and moved the reporting into newsletters (Snacks, Chartr) and the Robinhood app, but
`sherwood.news/rss.xml` kept returning its final pre-shutdown articles. Nothing 404'd and nothing
raised, so for months the digest fed summer headlines to the analysis under the heading
"TODAY'S MARKET NEWS" — and since the prompt rendered only `title`, never the captured
`published` date, neither the model nor the reader could see the age. The 2026-10-23 digest's
newest market headline was from August.

Freshness is now validated rather than assumed:

- `MARKET_NEWS_FEEDS` is an ordered list of `(name, url)` pairs. Each is tried until one yields
  articles inside the window; a feed that errors, returns nothing, or has simply **stopped being
  updated** falls through to the next. To change sources, edit this list — no other code changes.
- `NEWS_MAX_AGE_DAYS` (4) is the cutoff. Four days so a Monday pre-market run still sees Friday's
  close and the weekend's reporting.
- `_fresh_entries()` **sorts newest-first before filtering** — feed order is not publication order,
  so the old `entries[:n]` slice could return old items even from a healthy feed. Undated entries
  are dropped, not trusted: an item whose age can't be established is the exact case this guard
  exists to catch.
- `fetch_market_news()` returns `(items, source_name, problems)`. Every item carries `published`
  and `age_days`, and the prompt renders each headline as `• [today] …` / `• [2d ago] …` with the
  source named, so the model can discount a stale story instead of being told it's current.
- **When no feed has fresh news the prompt says so explicitly** rather than omitting the section,
  and instructs the analysis not to infer a macro narrative or cite headlines it doesn't have — a
  silently absent macro frame is one the model will invent. Both digests show the failure (a red
  block in HTML, a `!! MARKET NEWS UNAVAILABLE` block in plain text) listing each feed's reason,
  so the next dead feed is visible in the email on day one.
- `fetch_ticker_news()` applies the same filter, since stale per-position headlines feed individual
  hold/trim decisions. It previously captured no date at all.
- `news.json` records the winning `source` and the `problems` list for post-hoc debugging.

## Same-Day Rerun Detection

`build_prompt()` compares `prior_analysis['date']` to the current run's date and injects an explicit note: if 0 days have elapsed, the analysis is told this is a same-day rerun (e.g. manual testing) and not to describe any position's price action as new movement since the prior run; if 1+ days have elapsed, it's told a new trading session has genuinely occurred.

## Momentum Scoring

Scores 0–100 across four signals:
- RSI in 55–75 zone: up to 40 pts (penalises overbought >75)
- Volume spike (ratio vs 30-day avg): up to 30 pts
- Today's % price move: up to 20 pts
- Price above MA50 but <20% extended: 10 pts

`TRIM SIGNALS` in `CLAUDE_SYSTEM_PROMPT` uses this same 20% figure as its overextension trim
trigger (see Opportunity Cost Check below) — it used to say 30%, which was inconsistent with
the scanner's own definition of "stretched" and, empirically, was never reached: on a live
snapshot of this portfolio the most-extended holding sat at 18.2% above its MA50. A threshold
the account's own biggest winners can't reach isn't a signal, it's dead code.

## Opportunity Cost Check

Every other trim rule in `CLAUDE_SYSTEM_PROMPT` (`REACTIVE SELLING RULE`, `COST BASIS
DISCIPLINE`, `REPEATED SELL PATTERN`, `PROTECTED SYMBOL RULE`) is a brake — each one exists to
stop a specific bad sell, and none of them exist to build a case *for* acting. That meant "no
rule was triggered" defaulted to HOLDS by construction, regardless of whether the week was good
or bad: a bad week has no broken thesis, a good week has no overextension either (see above), so
both land on the same output. The model was never actually asked to arbitrate "is there something
better to do with this capital right now" — only "did anything go wrong."

`OPPORTUNITY COST CHECK` is a mandatory block (ordered after `SINCE LAST SESSION`, before
`TRIMS/EXITS` — see `apply_watch_verdicts()`'s block-boundary regex, which had to learn this
header too, or it would swallow the block into the watch-item parse) that forces an explicit
comparison every run: name the single best-scoring candidate not already held, name the single
strongest funding candidate among `ELIGIBLE FUNDING SOURCES`, and state plainly whether the
former clears the bar to trim the latter. A "no" requires a specific, falsifiable reason (weak
score, cooling momentum, no catalyst, sector already represented) — "nothing is broken" is
explicitly disallowed as a reason here, since this check is about opportunity cost, not damage
control; those are separate questions and the other trim rules already own the damage-control
side. A field with nothing scoring above ~15 is a legitimate "ride it out," but it has to be
stated as that finding, not skipped.

## Idle Cash Is Deployed — Without Chasing

`POSITION-SIZE-AWARE TRIM SIZING` no longer has a sub-$50 "too small to trim" floor (this is a ~$1k
fractional-share account; $50 is a real holding). `BUYS` defaults to deploying all Available Cash each
session — holding it needs a named exception, "it's only $7" is not one. Because "deploy by default"
made the model grab the easiest target (MU, after a one-day bounce, in the same run that rejected SNPS
as a chase), the same block requires the target to pass the *same* entry standard as any buy: a green
day or price-target headline isn't a reason, and a name rejected as stretched can't be bought in the
same condition. Prompt-only; COST BASIS DISCIPLINE still blocks trimming underwater positions.

## Returns First, Dip-Buying, Minimum Trade Size (2026-11-12 — supersedes the sell-side rules below where they conflict)

Chris's stated goal: "increase returns … forward leaning — buying into the dip on worthwhile targets rather than selling when things get hard or dicey." Three changes, all in `CLAUDE_SYSTEM_PROMPT` / `portfolio_risk.py` / `portfolio_monitor.py`:

1. **GAIN GIVEBACK is advisory.** The `GAIN GIVEBACK` rule no longer forces an exit-or-named-reason; the data is relabelled (`[giveback note, advisory …]`, `=== GAIN GIVEBACK ALERTS ===` carries an "advisory, not a sell signal" line, `Gain giveback (advisory)` in the risk text). Reason: the 5-year re-test (see Portfolio Risk Context) found selling at the alert lost to holding. `strip_noop_trim_lines()` no longer protects giveback hold-lines (the model needn't write them). `OPPORTUNITY COST CHECK` no longer makes an alerted position the default funding candidate; `EXITS FUND BUYS` no longer has the "default outside a CONCENTRATED cluster" clause.
2. **`RETURNS FIRST` + `DIP-BUYING` in the prompt.** New principle paragraph (don't sell merely because a holding is down/volatile/dicey; sell only for a returns-tied reason). `BUYS` gains a dip standard: a DIP = at/below MA50 or ~10%+ under its recent high with RSI < ~50 (an extended name that's up sharply is a chase, not a dip); a WORTHWHILE TARGET has an evidenced reason to own it and is not a FALLING KNIFE (no company-specific adverse news, decline not still accelerating on heavy volume, one clause on why it is market/sector/valuation-driven); scale in (<= ~half of deployable cash) when >15% under MA50. It leads the "Prefer, in order" ladder. Cluster-breakdown cash-hold/buy-block remain only for when `BREAKDOWN_ENABLED` is flipped back on.
3. **Micro cuts are blocked mechanically.** `strip_micro_cuts()` (post-parse, every kind of trim) drops any partial trim under `MIN_PARTIAL_TRADE_USD` ($10) or that would leave under $10, plus its reasoning line; full exits (verb EXIT, "sell all"/"full exit", or amount >= equity) are exempt at any size. It drops rather than converts to an exit (converting would sell *more*). It logs a warning naming each dropped trade and that BUYS capital math may still count its proceeds. Limitation: a bold cluster header ("CUT … — Sell $X across …") is not touched if all its members are dropped — moot while clusters are off.

4. **`KNOWN CATALYST — TRIM INTO STRENGTH` (added the same day, after Chris's pushback).** The first draft of `RETURNS FIRST` listed only broken-thesis / company-specific news / overextension / better use of capital as sell reasons — which would have forbidden the sale Chris actually wanted before the 11-03 midterms. His grievance on 11-07 was NOT price weakness; it was that data centers were visibly unpopular going into the election, which would hit AI/chip names, and nothing was trimmed *while they were high, before the event*. The backtests above test reacting to weakness and say nothing about this. The prompt now allows (and `TRIM SIGNALS` lists) trimming part of a strong holding/group ahead of a dated or documented catalyst or headwind that this prompt evidences (election/policy/regulatory/earnings/sector theme in THIS WEEK'S CATALYSTS, ANALYST VIEWS or news), naming the event and source, sized by the normal rules, with dip-buying as the way back in. **Untested** (no way to replay the 11-02 prompt; it wasn't archived). **Structural limits:** the model can only act on catalysts present in the prompt — it is told not to invent them — and the `ANALYST VIEWS` block is capped at 5 lines, which on 11-04 dropped the BEARISH data-center item (see session_notes 2026-11-07). Not fixed.

5. **Analyst views are a major input — not the only one — and are not capped (added the same day, then rebalanced).** Chris: "the analyst evaluation should be the primary source of information … why is it capped at 5 lines? that defeats the purpose of reading those", and "i don't want to manage a file where i put my own opinions into the mix — the agent needs to be able to figure that out." Then, after the first rewrite made the newsletters the *primary* source and price/RSI "secondary": "we shouldn't ONLY be using the sherwood analyst views as advice — the agent needs to make its own decisions based on patterns it observes, which includes that as a data source but is not limited to the newsletters." So: the `ANALYST VIEWS` rule covers EVERY view with no line limit, names the held names each bears on, and has the agent work out what ticker-less theme/policy/political views mean for holdings; but it is explicitly *one of the most important sources, only one* — price/volume/breadth/benchmarks/risk/news count too, the agent may reach conclusions the newsletters never state, and when data and a view disagree it says which it follows and why. `RETURNS FIRST` tells it to form its own read from all the evidence (including how its own earlier recommendations turned out), act on observed patterns, and name the evidence behind each decision — without inventing facts the prompt lacks. `CLAUDE_MAX_TOKENS` 5000 -> 8000 so a longer block can't truncate the TL;DR (written last); `newsletter_views.symbol_notes` lost its 3-note-per-position cap. **No standing-views file was built — deliberately.** The extractor already keeps ticker-less theme views (`subjects` like "AI capex" pass `validate_extraction`); the 5-line cap was the prompt's.
6. **No round trips.** `REBUY_BLOCK_DAYS = 14`: a `=== RECENTLY SOLD — NO BUY-BACK ===` section lists symbols sold in the last 14 days (any size), the `NO ROUND TRIPS` rule forbids buying them back without a materially new, named reason (a price move or "it is a dip" is not one), and `strip_rebuys()` ENFORCES it post-parse: a BUY line for a recently sold symbol is dropped (with its reasoning line) unless the line contains the word "override" (the prompt asks for it plus the new reason); an override is kept but logged for a human to check. Enforced rather than just logged after dry run 5, where the model bought AMD three days after AMD was sold, on a +6% bounce, with only a price-action reason. Side effect: a dropped buy's cash simply isn't deployed and the model's own capital math may still count it. `SMALL POSITION CLEANUP` gained a consistency test: don't exit a name you would buy today as a dip; exit only when there's no thesis and nothing to wait for. Chris: selling at a loss is fine when exiting is the right move, but selling low only to rebuy on the bounce is "a stupid policy".
7. **Dip candidates are computed in Python.** Dry run 2 held all its idle cash and made no trades because the model scanned only unowned momentum names and never considered GOOGL (-10% vs MA50, RSI 41) — the hold-everything failure Chris feared. `dip_candidates()` (now in `market_regime.py`; its statuses were replaced 2026-11-24, see Market Regime) lists held names with RSI < 50 and either at/under MA50 or >= 10% under their 60-session high (excluding recently sold and pending-buy symbols), originally flagged WAIT (down >= 3% today on >= 1.5x volume), SCALE_IN (> 15% under MA50) or CLEAN, in a `=== DIP CANDIDATES ===` prompt section; the BUYS rule says idle cash goes to the best one that passes the news/thesis checks and that holding cash means naming the check each listed candidate fails. Held names only — unowned screener dips are not listed.

**Rebuy block is price-based (2026-11-16, supersedes the flat 14-day block in item 6).** NVDA was sold 11-09 at $178.31 and sat at ~$160 on 11-16 — a deep, clean dip — but the flat block hid it from `=== DIP CANDIDATES ===` and `strip_rebuys()` would have dropped the buy. Chris: dip candidates should trump rebuy blocks, or "the rebuy block should exclusively be looking at price difference from sale to potential rebuy." `portfolio_monitor.rebuy_blocks()` now blocks a symbol sold within `REBUY_BLOCK_DAYS` only while its current price is NOT at least `REBUY_MIN_DISCOUNT_PCT` (3) below the **lowest** recent sale price; unknown prices fail closed. The prompt section lists sale and current price per name, the `NO ROUND TRIPS` rule describes it as price-based, and `strip_rebuys()`/`dip_exclude` use the same helper. The `CATALYSTS` rule also now says an upcoming earnings report is not by itself a reason to skip a buy that passes the dip standard (the model had been treating "earnings tomorrow" as a veto). Unit-checked against real 11-16 prices (NVDA unblocked, AMD +3% and LRCX -2% stay blocked); the live dry run was cut short because Chris bought NVDA by hand mid-session (deployable cash went to $0, which suppresses the dip list entirely), so the model's behaviour with an unblocked NVDA is **untested**. The dip list is no longer hidden at $0 deployable cash (Chris: exits fund buys — \"sell winners to fund symbols likely to upswing\"); with no cash the section adds a line pointing the OPPORTUNITY COST CHECK at funding the best dip from ELIGIBLE FUNDING SOURCES. Untested live.

**Validated** by four live dry runs (writes stubbed), which differed a lot — run-to-run variance is real and was the point: run 1 exited LRCX/KLAC and bought GOOGL+AMZN; run 2 (before dip candidates were computed in Python) held everything and left the idle cash unspent; run 3 copied a stale cluster cut out of the prior-run text even though the rule was off (fixed with a prior-run NOTE + warning; the micro-cut guard stripped the trims but the orphan "CUT … CLUSTER" header survived, which is why the NOTE matters); run 5 formed its own read from breadth/volume/relative strength/retail flow/news (not just the newsletters) but bought back AMD (-> `strip_rebuys`); run 4 (all changes) covered all 8 analyst views, bought PANW+GOOGL from the dip list and deployed all cash, made no cluster cut. Not seen: a run where the KNOWN CATALYST rule actually fires — no strong holding sat near a documented headwind. Details of run 1: no micro cuts, no cluster cut, giveback treated as advisory, GOOGL bought as a dip (-10% under MA50, RSI 40) with the knife check argued, LRCX/KLAC full-exited under SMALL POSITION CLEANUP. Also verified `strip_micro_cuts` against the real 11-12 digest (all ten sub-$5 trims removed) and 7 edge cases.

**Observed in that run, NOT changed (Chris's call):** (a) AMZN was bought as "dip-adjacent" at +5.7% over its MA50 / RSI 59 — not a dip by the stated definition; the deploy-all-idle-cash default won over the dip standard. (b) AMZN+GOOGL are a 35%-of-equity correlated cluster and the buys push it toward ~45%; with cluster rules off nothing weighs that. (c) `SMALL POSITION CLEANUP` still exits sub-$10 holdings even at a loss (LRCX -40% from cost, KLAC -20%) — selling beaten-down names, which cuts against the returns-first stance.

## Market Regime, Stabilization & Buy Tranche (2026-11-24)

**Symptom (Chris):** the recent advice was "reactive to the bounces … slammed again when the bounce goes down … only reading the last five days rather than the bigger picture." **Cause, measured:** on 2026-11-24 QQQ was -16.6% from its high (both SPY and QQQ under their 200-day averages), SOXX -41.5%, VIX 28.8 vs a 60-day average of 18, 15 of 16 holdings under their own MA50, portfolio -14% in 20 sessions — and none of it was in the prompt. It carried per-stock RSI/MA50/MA200, 5d/1m/3m benchmark returns, and a 5-session breadth table; every narrative input (breadth, prior TL;DR, watch items capped at 5 days, newsletters ≤ 4 days old) was a 1–5 session window, so each morning read as a fresh tape. Worse, the dip test was **perverse**: `WAIT` only when down >= 3% today on heavy volume, otherwise CLEAN — on a red day everything said wait, on a green day everything said buy, so buys landed on relief-rally days (11-23: 13 of 13 candidates "buyable"; the old rule marked 87% of candidate-days in the last 35 sessions buyable). That test was added 11-12/11-16 to satisfy "buy dips"; it was the wrong test, not the wrong goal.

Built (all Python-measured, same pattern as trim warnings; thresholds are mine, chosen in-sample after the Oct–Nov drawdown, all named constants):

1. **`=== MARKET REGIME ===`** (`market_regime.compute_regime`, shown in the prompt first and in both digests): index drawdown from the 52-week closing high, index vs MA50/MA200, 1m/3m/6m, VIX vs its 60-day average and 1y high, holdings under their own 50/200-day averages, the back-cast portfolio's drawdown from its peak, 20-session tape (up/down days, ≥3% days, sign reversals, net, weekly returns, and a **Tape character**: DIRECTIONAL DECLINE/ADVANCE when the 20-session net is ≥ 8% either way, else CHOPPY if ≥ 3 big days, else QUIET). Classification = a 0–5 score (SPY<MA200, QQQ<MA200, QQQ ≥10% off high, VIX ≥25 or ≥1.3x average, ≥60% of holdings under MA50): ≥4 DOWNTREND, ≥2 CORRECTION, else UPTREND. 2026-11-24 scored 5/5. The `MARKET REGIME` hard constraint makes the OPPORTUNITY COST CHECK open with the classification, says a one-day move is noise unless a regime figure moved, and restricts "whipsaw/chop" to a CHOPPY tape.
2. **Multi-day stabilization replaces the 1-day knife check** (`market_regime.dip_candidates`): statuses are `WAIT_LOWS` (a close in the last 5 sessions undercut the lowest close of the prior 20 — still making lows), `BOUNCE` (up ≥ 4% today while under its 10-day average), `SCALE_IN` (> 15% under MA50, stabilized), `CLEAN`. Only CLEAN/SCALE_IN are buyable, and **`strip_unstable_dip_buys()` enforces it** post-parse (drops a BUY of a WAIT_LOWS/BOUNCE name unless the line says "override"; logged). `summary["dip_statuses"]` is set by `build_prompt`. **Backtest honesty:** replayed over the last 35 sessions on the 16 current holdings, the new rule makes 36% of candidate-days buyable (old 87%) and would have made 11-23 a 0-of-13 day under every variant tried (base 3/5/8/10 sessions, with/without a 10-day-average requirement). It did **not** show better forward returns: new-buyable days fwd 5d -7.2% / 10d -5.6% vs old -4.3% / -7.9%; blocked days -2.3% / -9.0%. One crash episode, overlapping windows, in-sample — noise either way. It was chosen because it fixes the specific failure (buying the relief spike), not because it is proven to add return.
3. **Buy tranche — paces idle cash already in the account; never a deposit allowance** (`market_regime.buy_budget`, `strip_regime_buys`): this portfolio is self-sustaining by design (exits fund buys, since inception; no money is added from outside), so a buy funded by trimming a winner is a rotation and is **not** capped. The first version capped total BUY dollars, which contradicted that premise and was reworked 2026-11-24. **Second correction 2026-12-02:** the reworked cap still called the remainder "net new money" and, whenever a tranche was "due", put a fixed dollar figure (5% of portfolio, ~$45) in the prompt regardless of cash. On a **$0-cash** account the 12-02 TL;DR told Chris "I'm not spending the $45 new-money allowance" and the analysis said the tranche "stays due" and would make names "buyable with the unspent tranche" — a phantom budget that read as an invitation to deposit, the opposite of the self-funding premise. Now `budget_usd = min(tranche, idle_cash)` when due (else 0), `idle_cash` is `uncommitted_cash` (cash minus open buy orders), and with $0 idle cash the prompt says there is nothing to deploy and forbids mentioning a tranche/allowance/"new money" or suggesting adding funds. In CORRECTION/DOWNTREND allowed buys = proceeds of sales written in TRIMS/EXITS this session (`_sale_proceeds`, computed after `strip_micro_cuts`; a full exit counts up to the position's equity) + `budget_usd` (one tranche — 3% of portfolio in DOWNTREND, 5% in CORRECTION — per 3 resp. 2 trading sessions, counted from the newest filled **or pending** buy of any symbol, manual trades included; 0 when none is due or no idle cash). `budget_usd == 0`: BUY lines are dropped in order once they would pass the sale proceeds (no override, deliberately; a line with no parseable $ is dropped only if there are no sales). `budget_usd > 0`: an overspend is only logged. UPTREND = no cap. Stabilization (WAIT_LOWS/BOUNCE) still gates every buy, sale-funded or not. The dip section's "fund it by trimming a winner" hint is back on for no-tranche days. A dropped buy can leave its funding trim in TRIMS/EXITS — logged, not removed. **Still present, deliberately left, Chris's call:** the older `CAPITAL STRATEGY` and `INTERNAL CONSISTENCY RULE` prompt text lets the analysis *flag* a compelling buy as worth funding with a deposit when no internal source exists (commit 51bd236) — separate from the tranche, which must never suggest one.
4. **Longer continuity windows:** `BREADTH_HISTORY_LEN` 5→20, `WATCH_ITEM_MAX_AGE_DAYS` 5→15, `WATCH_ITEM_MIN_RESOLVE_AGE_DAYS` 3→5. The breadth history is **reconstructed from price history of the current holdings** (`backfill_breadth`; rows flagged `backfilled`, marked "(reconstructed)" in the prompt) so the 20-session window exists on day one instead of after 20 runs, and today's row is keyed by **session date** (a 6am run reports the previous session, so run-date keys were a session off from reconstructed rows). Reconstruction is authoritative; stored rows are only the fallback. The prompt prints the last 7 rows in full plus a one-line roll-up of the older ones. TL;DR job 1, SESSION-OVER-SESSION CONTINUITY and the prior-run note were reworded to anchor on the regime; the prior run's wording ("whipsaw", "relief rally") is explicitly not evidence.
5. **Weekly macro read** (`macro_view.py`): `fetch_newsletter_archive(21)` (IMAP, same mailboxes and subscription filter; the candidate-gathering loop was extracted into `_gather_newsletter_candidates`, shared with the daily fetch) → one Sonnet call over ~15 issues (3.5k chars each, oldest first) → phase / arc narrative / themes / macro backdrop / views that reversed / dated items ahead. Every theme, macro, ahead and view-change item must carry a **verbatim quote** (`newsletter_views.quote_in_text`); unverifiable items are dropped and counted. The arc paragraph is synthesis and is NOT quote-checked, and, as with the daily extraction, a quote supporting only part of its claim is not caught. Cached in `macro_view.json`, regenerated at ≥ 7 days; a failed refresh falls back to the stale cache (shown with its age); too few issues (< 4) or no surviving theme → not generated. Rendered in the prompt (`=== WEEKLY MACRO READ ===`, with the `WEEKLY MACRO READ` hard constraint: say which theme today's news extends or contradicts) and both digests. Its "Phase" is the newsletters' word; the measured regime classification governs the buy cap.

**Live dry runs (4, writes stubbed):** (a) cap at $0 (real state): no BUYS, regime stated in the OPPORTUNITY COST CHECK, DIRECTIONAL DECLINE named; (b) tranche forced due: every candidate WAIT_LOWS, model held the tranche and named why; (c) breadth table correct after the session-date fix. **Not fixed / residual:** the model still sometimes calls the tape "chop"/"whipsaw" and echoes a newsletter's "third reversal in five sessions" framing despite the rule — `_warn_if_chop_in_a_decline()` logs it (blunt: it also trips on "not chop" and stock-level "whipsaw"). If it persists the next step is a post-parse retry, not more prompt text. A tranche-due run where a CLEAN/SCALE_IN name exists (does it buy it, within the cap?) has **not been seen** — every dip candidate was WAIT_LOWS on 11-24. The new constants and the DOWNTREND label have only seen one regime.

## Model & Thinking (2026-11-24)

`CLAUDE_MODEL` went `claude-sonnet-5` → `claude-sonnet-5-5` and the three Sonnet calls (analysis, `newsletter_views.extract_issue`, `macro_view.generate`) no longer send `thinking`. **Why omit rather than disable:** on 5-5 `{"type": "disabled"}` returns a 400 (the alternative `{"type": "between_tools"}` keeps thinking off at effort ≤ high); omitting it runs adaptive thinking. Effort is set explicitly through `output_config` — `high` for the analysis (`CLAUDE_ANALYSIS_EFFORT`), `low` for the structured extractions, where no thinking block appeared. The Haiku 4.5 calls are unchanged.

Consequences to know about:
- **Parse the text block, not `content[0]`.** With thinking on, `content[0]` is a `thinking` block. `newsletter_views.response_text()` returns the first `text` block and is used by all three calls; the Haiku calls (no thinking) still read `content[0]`.
- **`CLAUDE_MAX_TOKENS` 8000 → 16000** because thinking tokens count toward it and the TL;DR is written last.
- **Cost / latency** (one live dry run, usage logged): analysis 46.2K input + 10.1K output tokens (output includes thinking, roughly 6-7K by estimate) ≈ $0.19; two extractions ≈ $0.05; ≈ $0.25 per run, ≈ $5.40/month at ~21.7 runs, ~$6 with the Haiku calls and the weekly macro read (both estimated, not logged). A `claude-sonnet-5` no-thinking baseline was never logged; estimated ≈ $0.17/run, so thinking + 5-5 add ≈ $0.07/run (~$1.50/month). Analysis latency rose ~25 s.
- **Format:** the section skeleton and digest section headers were identical to the 5-0 run, but prose drifted (bold lead-ins in ANALYST VIEWS, a few extra lines). 5-5 had changed the email format before on a previous bump — if the digest looks off, compare against a 5-0 dry run.
- **Why:** Chris asked whether enabling thinking would fix the model echoing newsletter framing ("chop", "whipsaw", "third reversal") in a measured decline. One run had no such wording and one used only "not chop" (the log guard `_warn_if_chop_in_a_decline` fires on that — a known false positive), so it looks better but two runs prove nothing.
- **Not done:** Anthropic recommends server-side `fallbacks` for 5-5 refusals; not wired in.

## Portfolio Risk Context (gain giveback, concentration, benchmarks)

Added 2026-10-12 after a day when 16/20 positions fell, every one was "held — thesis intact", and
the portfolio had already given back ~4% from its 10-06 peak. The question raised: can the agent
tell when to *bail* on a position before a winner round-trips? The existing rules only authorised a
sell to fund a better buy, for a broken thesis, or for overextension — "sell because the gain is
evaporating" was not a recognised reason. Everything below is computed in Python
(`portfolio_risk.py`), same Python-tracked-state pattern as trim warnings; nothing is auto-sold.

**Gain giveback (formerly the sell trigger — ADVISORY since 2026-11-12, see section above).** Per position: peak close since `opened_at` (Robinhood's
position `created_at`, so a pre-purchase spike can't count), `peak_gain` vs `avg_cost`, and what share
of that open gain (`peak - cost`) has been surrendered. `status == "alert"` when peak gain
>= `GIVEBACK_MIN_PEAK_GAIN_PCT` (20), giveback >= `GIVEBACK_ALERT_PCT` (33) **and the position is still
above cost**. Below cost it is `"gone"` (informational) — alerting there would just demand a sale at a
loss, which `COST BASIS DISCIPLINE` separately restrains. Alerts get a tag on the position line, a
`=== GAIN GIVEBACK ALERTS ===` section, and the `GAIN GIVEBACK` hard constraint: for each alert,
TRIMS/EXITS must recommend an exit/trim or name a specific checkable reason to hold ("thesis intact" /
"sector-wide pullback" are explicitly not reasons). (Historical: a hold-despite-alert had to be stated in TRIMS/EXITS — no longer required.) `OPPORTUNITY COST CHECK` makes the
alerted position the funding candidate by default.

**Exits fund buys, not cash.** `EXITS FUND BUYS` requires giveback proceeds to be redeployed the same
session through the normal no-chasing entry standard, defaulting to a destination *outside* any
CONCENTRATED cluster (selling AMD to buy MU swaps semis for semis). Cash is allowed only when no
candidate clears the standard, and the rejected candidate must be named. Protected symbols keep their
10% cap + reinvestment condition even when alerted (COST alerted on the first live run).

**Why per-position and why flag-only — the backtests (1y, current holdings back-cast, so survivorship
flatters everything; read the comparisons, not the absolutes):**

| Rule | Return | Worst DD |
|---|---|---|
| Buy and hold, 20 positions equal-weight | +89% | -28% |
| Per-position exit at 33% giveback of a >=20% peak gain, final | +94% | -19% |
| Same, re-enter above 50d avg | +91% | -25% (27 exits — churn erodes it) |
| Semis sleeve buy and hold | +114% | -34% |
| Semis sleeve trailing stop 8/10/15% from high-water mark | +38/+46/+77% | -34/-33/-37% |

A portfolio- or sector-level trailing stop gave up half or more of the return and did *not* reduce
the worst drawdown (the sleeve fell 34% Jun 22 – Jul 29 and recovered; stops sold into it and
re-entered late). A per-position giveback exit did better: price was lower 40 sessions after the exit
~80% of the time. So the sell trigger is per position, and concentration is context only.
**(Revised 2026-11-07: concentration alone is still context, but a concentrated cluster that is *falling
together* is now a second sell trigger — see Cluster Breakdown below. The "context only" line above is what
let a 45% chip cluster fall 35% with no sell recommended.)**

**Re-test 2026-11-12 — the giveback rule did NOT hold up on a broader sample.** Same rule as coded (peak gain >=20%, >=33% given back, still above cost), run from a hypothetical entry every 10 sessions over up to 5y on the 16 current holdings (1,283 entries with an alert; entries overlap, so they are not independent; survivorship-biased — these are stocks Chris still holds, many of which multiplied). Selling at the alert vs holding to the horizon: **-11pp at 60 sessions, -22pp at 120, -53pp at 250**; selling beat holding in only 46% / 37% / 26% of entries, and it lost for 14 of 16 stocks (only AMZN and UNH gained). The 60-session move *after* an alert averaged +9.4% vs +9.7% for all stock-days, i.e. the alert carries no information about what comes next, and exiting to cash just forfeits the (large, survivor-inflated) drift. This conflicts with the +94% vs +89% 1y result in the table above, which was one window ending in a drawdown. Status: the rule is still a forced `MUST exit or name a reason` in the prompt; recommended to downgrade to advisory — awaiting Chris's decision.

**Concentration — no hard-coded sector lists.** `correlation_clusters()` does average-linkage
clustering (threshold 0.45) on ~6 months of daily returns. On this portfolio it recovered the real
10-name semis group (47% of equity) plus GOOGL/AMZN, IONQ/RKLB, CRWD/PANW with no labels, so it
adapts to whatever the portfolio becomes. yfinance sector/industry labels were rejected: they split
semis into "Semiconductors" and "Semiconductor Equipment" and lump everything else into
"Technology". Clusters >= `CONCENTRATION_ALERT_PCT` (25) of equity are flagged CONCENTRATED. Each
cluster is compared with the benchmark it *tracks* (highest correlation of QQQ/SOXX/SPY), not a fixed
pairing.

**Benchmarks.** Back-cast of current holdings vs QQQ (Nasdaq-100), SOXX (semiconductors) and SPY
(S&P 500) over 5d/1m/3m, plus 60-day beta/correlation to QQQ and SOXX. The "Portfolio minus X" and
"moves most like X" differences are computed in Python on purpose: the first live run had the model
call a cluster at -6.3% "underperforming" a benchmark at -7.6%. The rule tells it to quote those
lines, not re-derive them.

`PRICE_HISTORY` (module-level dict in `portfolio_monitor.py`) is the side-channel for daily closes —
kept out of `market_data` so no pandas Series reaches the JSON the summary is serialised into. The
risk context is also saved to `last_analysis.json` under `risk_context` and rendered in both digests
as **Portfolio Risk**. Not yet seen on a scheduled cron run — first validated by a live dry run
(real Robinhood + yfinance + Claude, email/git/state writes skipped): AMD (50% given back) and COST
(34%) alerted, both were trimmed, and proceeds went to GOOGL/META outside the semis cluster.

## Cluster Breakdown (sell trigger for a sector falling together)

> **DISABLED 2026-11-12** (`portfolio_risk.BREAKDOWN_ENABLED = False`). Chris: "i'm not interested in cluster rules, i'm interested in individual stock performance." It had been sending a proportional slice of every cluster member (ten trims of $0.51-$4.13 for a $15.69 cut) regardless of how each stock was doing. With the switch off, clusters are still computed and shown as risk context, but none is ever flagged, so no cut, cash hold, buy block or per-member tag reaches the prompt. Flip the constant to restore everything below; `plan_cut()` and the $10 floor are kept for that. The static CLUSTER BREAKDOWN text in `CLAUDE_SYSTEM_PROMPT` is conditional on the section appearing, so it is inert while off.
>
> **No per-stock replacement was built, on evidence.** Chris chose "replace with a per-stock trigger"; before building one the thresholds were backtested on the 16 current holdings (3y of daily closes; survivorship-biased because these are stocks he still holds, so read the comparison, not the absolutes). Flagging a stock that is >=10-20% under its own 50-day average AND >=20-30% under its own 60-session high, optionally with a falling 50-day average, was followed by a *better* 20-session return than average, not worse: +6.0% to +10.5% mean vs +3.7% for all stock-days, rising with the depth of the weakness; only 31-38% of flagged days fell further vs 42% unconditionally. Only MRVL and UNH kept falling after being flagged (-3.6%, -5.1%); IONQ, RKLB, TSM, PANW, NVDA, ARM bounced +8% to +20%. Same direction as the 1y trailing-stop result below. A forced sell-on-weakness rule would have sold into rebounds. Not built; awaiting Chris's call on what "individual stock performance" should mean as a sell input.

Added 2026-11-07, after the portfolio went ~$1,060 → $860 (10-06 → 11-06) while the analysis said "hold" every
day. Reading the archived digests (they live in Gmail **Trash**, which purges at ~30 days — see session_notes)
showed it was not one bad call but three independent rules that together left **no chip name sellable**:

1. `COST BASIS DISCIPLINE` — the names that fell hardest were underwater (MRVL -36%, ARM -36%, LRCX -22% on
   10-13), so NOT FUNDING-ELIGIBLE. The system could only sell winners (DELL, META, CRWD) and kept the laggards.
2. `REPEATED SELL PATTERN` — the 10-12..10-14 trims of AMD/MU were *correct* and then locked those names as
   `TRIM COUNT BLOCKED` through the crash.
3. `GAIN GIVEBACK` needs a >=20% peak gain; MRVL peaked +7.6%, TSM +3.6%, ASML +0.2%. It is a fading-winner
   alarm, blind to ordinary positions in a falling sector — and `PORTFOLIO RISK CONTEXT` told the model
   "concentration alone is not a sell trigger".

Plus `EXITS FUND BUYS` / deploy-idle-cash: proceeds were redeployed into GOOGL/NVDA/PANW (same risk factor,
-12% to -20% since). Net effect of all trading since 10-13 was only ~+$12. The election (11-03) was a *known*
catalyst: the 11-02 digest listed it "tomorrow" and called it "nothing actionable"; the 11-04 digest carried a
BEARISH data-center-build-out item, which the 5-line ANALYST VIEWS cap dropped.

**The trigger** (`portfolio_risk.compute_concentration`, per cluster >= 10% of equity, stateless — recomputed
every run, no new state file): `breakdown` = at least `BREAKDOWN_MA_SHARE` (60%) of the cluster's names are below
their own 50-session average AND the cluster's value is at least `BREAKDOWN_DRAWDOWN_PCT` (8%) under its
60-session high. Counted by name, not dollars, so one big position can't mask the rest.

**The action** (all computed in Python, same pattern as trim warnings; nothing is auto-sold):
- `cut_usd` — dollars to sell so the cluster is `BREAKDOWN_TARGET_PCT` (25%, the existing concentration line) of
  what remains, solved exactly (proceeds leave the positions list, so the denominator shrinks too) and **capped
  at half the cluster per session**. The cap matches what was backtested, keeps every member inside the 50%-per-
  position trim rule, and stops a portfolio that is mostly one cluster being told to sell nearly everything. A
  cluster still over target next session is cut by the remainder; when it is at/under target `cut_usd` is 0 but
  the restrictions below stay on while the condition holds.
- `plan_cut()` (stored as the cluster's `split`; `breakdown_split(c)` just reads it) — per-member sales. **Chris's rule (2026-11-12): a partial sale must be >= `MIN_PARTIAL_TRADE_USD` ($10) AND leave >= $10 in the position (no point trading a fragment); anything else is a FULL exit, valid at any size.** This is about trades, not holdings: Chris was explicit that holding a position under $10 is fine. (1) Partial sales are spread proportionally over members that can take one (equity >= $20; the 50%-of-position cap then guarantees the $10 remainder), dropping the smallest until every share is >= $10. (2) If partials can't cover the cut, the shortfall is filled with whole-position exits of smaller members of **any size, including under $10** (Chris, 2026-11-12: only *partial* trims are floored; a full exit is fine at any size — a needed ~$8 cut sells all of a ~$7.57 KLAC), the one closest to the shortfall first, never past half the cluster. The "$20" is a *consequence* (10 sold + 10 left), not a threshold of its own — and being small doesn't make a position a hold, it makes its sale all-or-nothing. History: v1 had no floor (ten trims of $0.51–$4.13 for a $15.69 cut, two sessions running); v2 excluded members under $20 outright and presented "$20" as the rule; v3 let the $10 floor override the 50% cap for small positions (Chris: a sale that leaves < $10 should have been a full exit). `cut_usd` is the *deliverable* total (sum of the split, floored to cents); `ideal_cut_usd` keeps what the 25%-target math wanted; a split value equal to a member's equity is rendered `FULL EXIT, sell all`. The same rule is the `MINIMUM TRADE` paragraph of the prompt. Now: one MRVL sale of $15.69.
  **Why the model does not size the trims:** on two live dry runs it wrote a headline "Sell ~$174" over trim lines that added
  up to $138 and then $86, and called $138 "within ~10%". The digest is what a person places trades from, so
  Python does the division and the model copies it (after that change: two runs, both exactly $173.94).
- Members are tagged `CLUSTER BREAKDOWN — SELL-ELIGIBLE` and removed from ELIGIBLE FUNDING SOURCES. The tag takes
  precedence over losing / trim-count tags (but not a pending sell; a member bought <7 days ago is cut last).
- `CLUSTER BREAKDOWN` hard constraint (in `CLAUDE_SYSTEM_PROMPT`): the cut must appear in TRIMS/EXITS and
  overrides COST BASIS DISCIPLINE (new override 3), REPEATED SELL PATTERN and the "must be up" logic of TRIM
  SIGNALS; "oversold", "RSI near 30", "thesis intact" are explicitly not reasons to skip it (being oversold is the
  normal state of a breakdown). A decline needs a dated catalyst or a named held support level, written as
  `**HOLD <member> (breakdown) — reason**` — `strip_noop_trim_lines` keeps those lines.
- **Hold the proceeds:** the cut's proceeds stay cash. `EXITS FUND BUYS` and the BUYS deploy-idle-cash default are
  suspended while any cluster is in breakdown (an explicit exception in both rules), and no member of the cluster
  may be bought. This reverses nothing from 10-12: that rule was about not leaving cash idle *by default*; this is a
  named exception.
- Re-measured every session; when the condition stops holding the restrictions end and normal rules (including
  deploying idle cash, still behind the no-chasing entry standard) resume. There is no separate re-buy trigger.
- Post-parse guard `_warn_if_cluster_cut_ignored()` logs (never patches): cut absent from TRIMS/EXITS; trims
  summing to < `CLUSTER_CUT_MIN_FRACTION` of the requirement (parses "**TRIM X — Sell $N**" and the verb-less
  "**X — Sell $N**" form; it first mistook the latter for a decline); and an INFO line when the cut was declined so
  a human checks the reason. If these fire repeatedly the next step is a post-parse retry, not more prompt text.
- Rendered in both digests inside **Portfolio Risk** (`** BREAKDOWN **` flag + the measurements + CUT REQUIRED),
  since that block is shared with the prompt. Saved to `last_analysis.json` under `risk_context.concentration`
  (new keys: `breakdown`, `cut_usd`, `ideal_cut_usd`, `split`, `equity`, `n_below_ma`, `n_with_ma`).

**Backtest** (2y of daily closes, the 10-name chip cluster, current share counts back-cast — survivorship flatters
everything, so read the comparison, not the absolutes): buy-and-hold **+71% / worst drawdown -44%**; the stateless
rule with a 50% cut **+94% / -36%**, in the cut state ~26% of days over 11 episodes. All 18 parameter variants tried
first fired on **2026-10-13/14**, with the cluster only ~8% off its high — about three weeks before the 11-05 crash —
and re-entry rules mattered (restoring at <=50% of names under the average beat <=30%). **Caveats stated plainly:**
the parameters were chosen after seeing that episode (in-sample; out-of-sample edge unproven); the cut is a hedge,
not an escape (max drawdown improved 44 -> 36, not to zero); and the earlier finding that portfolio/sector
*trailing stops* lose over a year still stands — this is a breadth rule, but ~11 whipsaws in 2 years is the price.
Replaying the real 10-13 portfolio against real prices: no fire on 10-02/10-06/10-09, fires 10-13 (6 of 9 names
under their average, -8.1% from the high).

**Known limitations / judgment calls to revisit:**
- Introduced mid-breakdown, the **first run recommends cutting at the lows**: on 2026-11-07 the cluster was 40% of
  equity, 10/10 names under their average, 34.4% under its high, RSI ~30, the morning after a +4.9% median bounce, and
  the rule asked for ~$174. Stateless means it cannot know the cut wasn't made on 10-14. The human-in-the-loop trade
  step is the filter. A grandfather clause (don't fire if already >X% under the high) would trade this off against
  whipsaw protection and is not built.
- Parameters, the 25% target and the 50% cap are mine, not Chris's. Only clusters >= 10% of equity are evaluated.
- Cluster membership comes from return correlations, so it can drift run to run (IONQ/RKLB are in the chip cluster).
- The guard checks the cut was *written*, not that a stated decline reason is *valid*.
- Not yet seen on a scheduled cron run. Validated by 4 live dry runs (see session_notes 2026-11-07).

## Newsletter Analyst Views & Catalysts

The newsletters are the one source here carrying *analysis*: Sherwood's own read, strategists and
firms it quotes, Robinhood retail-flow data, and (Snacks) the week's earnings calendar. Passing the
raw issue text was not enough — on 2026-10-26 the analysis trimmed META "for no dated catalyst" while
EntryPoint's lead item was Meta's $95B equity raise, and recommended buying GOOGL without noting that
GOOGL, MSFT and KLAC report Wednesday and AMZN Thursday (the calendar had been truncated away).
Matching tickers to paragraphs was rejected: it is sentiment-blind, and the useful content is the
view, not the mention.

`newsletter_views.extract_all()` runs one Sonnet call per issue (parallel, effort `low`, no thinking observed, fails soft —
the raw issue still reaches the analysis) and returns `views` (`editorial` / `third_party` /
`retail_flow`, each with direction, horizon, claim, reasoning, an invalidation condition only if the
text states one, and a **verbatim quote**), `events` (material facts: offerings, guidance, deals),
`catalysts` (dated earnings/macro, weekday names resolved against the issue date) and the issue's
overall `stance`. Nothing the model emits is trusted unchecked (`validate_extraction`):

- an item whose quote isn't a contiguous span of the issue (whitespace/case/curly-quote
  insensitive) is dropped and counted in the log (`N dropped as unverifiable`); stitched multi-sentence
  quotes with ellipses fail on purpose;
- a ticker not in the issue's own `robinhood.com/stocks/<T>` links is removed, so a symbol can't be
  invented; earnings catalysts keep tickers only; a bad date drops the catalyst.

What it does **not** check is that the claim is *entailed* by the quote — a quote can support only part
of a claim. The prompt tells the extractor the claim must not say more than the quote does, but this
is the residual risk.

How it reaches the analysis:
- `=== ANALYST VIEWS ===` and `=== THIS WEEK'S CATALYSTS ===` sections right after the raw issues, with
  the trust weighting stated (Sherwood editorial > third-party quoted analysts, who are second-hand and
  must be attributed > retail flow, which is behaviour, not analysis). Catalysts are deduplicated across
  issues (earnings merged per date + premarket/after-close slot; macro by word overlap).
- Each held position carries its own `Newsletter event` / `Newsletter view` lines and, if it reports
  within `CATALYST_TAG_DAYS` (4), a `[REPORTS EARNINGS …]` tag — next to the price/RSI data it is
  deciding on rather than in a section it has no reason to reread. This is what actually made the
  META trim cite the equity raise; the section alone did not.
- Hard constraints in `CLAUDE_SYSTEM_PROMPT`: `ANALYST VIEWS` (**the model weighs every view — no cap — but since 2026-11-25 does NOT write an ANALYST VIEWS block**; a view surfaces only in the one-sentence reasoning of the action it changes, see "Digest Length" below; hedging preserved; events on
  held symbols weighed in that position's reasoning) and `CATALYSTS` (any buy/add/trim of a symbol
  reporting within days must name the event). The TL;DR rule gained: do not state the market mood more
  confidently than the issue's own `stance`, and name only companies/themes present in the news or
  positions (it had coined "AMD-adjacent suppliers").
- An `=== BEFORE YOU WRITE ===` reminder ends the prompt (it was added when the model skipped a then-mandatory
  ANALYST VIEWS block on a same-day rerun; it is now always present and also carries the brevity reminder). The
  "missing ANALYST VIEWS block" log warning was removed with the block.
- `apply_watch_verdicts()`'s block-boundary regex now stops at `ANALYST VIEWS` too.
- Rendered in both digests (`What Sherwood is saying`); extraction results are saved to `news.json`
  under `newsletter_views`. They are not yet persisted to `last_analysis.json`, and view outcomes are
  not tracked across sessions (deferred: watch items already carry the multi-day thread).

`CLAUDE_MAX_TOKENS` went 4000 → 5000 because the new block lengthens the response, and the TL;DR is
written last — a truncated response would lose it.

Extraction is stochastic: across runs on the same issue the view count varied (3–5 Snacks, 7–12
EntryPoint) and the earnings-slot ticker lists varied in completeness (held names were found every
time). Not a correctness problem, but don't diff two runs expecting identical output.

## No-action lines in TRIMS/EXITS

The analysis was writing `**TRIM COST — no action**` into `TRIMS/EXITS` to explain a blocked protected
symbol. That block is for trades. The prompt now says a restricted position is one line in `HOLDS`, but
the model rewords around the rule (`**HOLD COST — no trim**`, then plain-prose `No action on COST — …`),
so `strip_noop_trim_lines()` enforces it after parsing: it drops no-action TRIM/EXIT/SELL and HOLD
header lines from the block, and plain-prose lines naming a commitment-blocked symbol. It leaves
alone members of a broken-down cluster (a declined cut is `**HOLD X (breakdown) — reason**`; gain giveback no longer needs a hold line since it became advisory) and any bold EXIT/TRIM header. If that empties the block it
writes `No trims or exits today.`

## Exits Belong in TRIMS/EXITS (block-order hazard)

The analysis blocks are written in order (`TRIMS/EXITS` → `BUYS` → `HOLDS`), and with thinking
disabled the model only walks the per-position list while writing `HOLDS`. On 2026-09-30 a
`SMALL POSITION CLEANUP` exit for SOLV was decided there: `TRIMS/EXITS` had already said "Nothing to
trim today", and the exit landed in `HOLDS` plus a stray `SMALL POSITION EXIT:` line. The cleanup
rule never said where an exit goes, and `TRIMS/EXITS` said "only list positions … exited" without
saying that overrides anything.

Prompt-only fix: the cleanup rule now requires checking every `[SMALL POSITION]` tag *before*
writing `TRIMS/EXITS` and puts the exit there as a normal bold line; `TRIMS/EXITS` may only say
"nothing to trim" after that check; `HOLDS` may never introduce a sell/exit/trim. Not
mechanically enforced — if it recurs, add a post-parse check for exit language outside
`TRIMS/EXITS` (same pattern as `apply_watch_verdicts()`).

## Robinhood Watchlist Integration

Reads all Robinhood watchlists each run. Tickers not already in `tickers.json` or the portfolio are scored. Those scoring ≥ `WATCHLIST_MIN_SCORE` are passed to Claude as preferred add candidates, split by priority:
- **User lists** (`USER_WATCHLISTS`) — highest priority
- **Robinhood lists** (`ROBINHOOD_WATCHLISTS`) — added only if signals are strong

## Protected Symbols & Small Position Cleanup

**Protected symbols** (`PROTECTED_SYMBOLS`, e.g. Costco) are core long-term holdings that shouldn't get trimmed just for being a consistent winner. They aren't off-limits, but every trim is capped at `PROTECTED_TRIM_MAX_PCT` (10%) of *that symbol's own equity* — far stricter than the normal ~50%-of-position trim rule — and must come with a stated reinvestment condition (buy back at/below the sale price, or a named dip/support level).

That reinvestment condition is **mechanically enforced across runs, not just requested in the prompt**. When the daily analysis *recommends* a protected-symbol trim, a small follow-up Claude call extracts the trim amount and reinvestment price into `protected_commitments.json` — but only as a **pending** commitment, since this script never places trades itself (trading is manual/human-in-the-loop, see the MCP workflow below). A recommendation is not a trade. Every subsequent run:
- Checks each pending commitment against real order history (`get_recent_orders`) for a matching sell — only then is it promoted to **confirmed** and actually enforced. If no matching trade shows up within `PROTECTED_COMMITMENT_PENDING_DAYS` (7 days), the pending commitment is dropped as never executed.
- Resolves each *confirmed* commitment against real order history. It clears on any of: a buy at/below the target price; buys after the trim, **at any price**, adding back ≥ `PROTECTED_COMMITMENT_RESTORE_FRACTION` (60%) of the trimmed dollars (the position is restored); the position being fully exited; or `PROTECTED_COMMITMENT_MAX_DAYS` (14) elapsing since the trim. Nothing the model says clears or confirms a commitment; only real trade data (or the clock) does.
  - **Why the last three exist (2026-10-26):** COST was trimmed at $938.04 and was $1,009 three days later. A confirmed commitment used to live until a buy at/below $938 landed, so a rising core holding was un-trimmable indefinitely and the prompt framed it as "condition not yet met", which in practice meant nobody added to it. The lock covers **trims only**; buying a protected symbol was never forbidden and the prompt now says so (a buy is judged by the normal no-chasing entry standard, and a big enough one clears the commitment). Restoring above the original price is deliberately allowed — the discipline is "don't sell and never come back", not "never pay more than you sold for".
- Injects any confirmed, still-outstanding commitment into the prompt as `=== OUTSTANDING REINVESTMENT COMMITMENTS ===`, and the `PROTECTED SYMBOL REINVESTMENT` hard constraint forbids recommending another partial trim of that symbol until it's gone (a full exit for a specifically broken thesis is the only override). A blocked trim is just a hold: it is not written up in `TRIMS/EXITS` (see No-action lines below). Pending (unconfirmed) commitments don't block anything yet.
- `protected_commitments.json` lives in `~/Dropbox/robinhood-monitor/` (via `resolve_sync_paths()`, called at the top of `main()`), not the repo, so the state stays in sync across the two machines this script runs from without putting real dollar figures in the (public) git history.

This is the second place in the codebase (after `compute_trim_warnings`/TRIM COUNT WARNINGS) where Python-tracked state — not model self-restraint — blocks what the analysis is allowed to recommend.

**Small position cleanup**: any position at/under `SMALL_POSITION_THRESHOLD` ($10) is tagged `[SMALL POSITION]` in the prompt. The `SMALL POSITION CLEANUP` rule defaults to recommending a full exit when it's stale (no momentum signal, no supportive news, not bought in the last 30 days) — and, unlike normal positions, this may happen even at a loss, since it's cleanup rather than funding a new buy.

## Ethical Investment Screen

The system prompt frames the analyst as pursuing "ethically responsible" investing, but that phrase alone has no teeth — it's judged fresh each run with no persisted criteria or memory. The screen fixes that with the same **Python-tracked state, not model self-restraint** pattern used for protected-symbol commitments and trim warnings:

- `ETHICAL_SCREEN_CRITERIA` (in `portfolio_monitor.py`) is a fixed rubric excluding: weapons/defense contractors, mass-surveillance/policing/ICE contractors, fossil fuel extraction, data center *builders/operators* (REITs, colocation, construction/cooling/power infrastructure — **not** chipmakers, cloud hyperscalers, or general hardware/software companies whose products merely run in data centers), private prisons, predatory lenders, and factory farming. Tobacco, gambling, cannabis, and other vice industries are explicitly **not** excluded.
- Nobody hand-curates a symbol list. Each run, `screen_ethical_exclusions()` sends any *new* symbol (screener tickers, watchlist candidates, portfolio holdings) not already in `ethical_exclusions.json`'s `screened` set to Claude Haiku for a verdict against the rubric, then persists the result — so a symbol is judged once, not re-litigated daily.
- Enforcement is mechanical: excluded symbols are stripped from `tickers.json`, from watchlist candidates, and — via `apply_ticker_changes(excluded=...)` — from the ticker-recommendation call's own `add` output, regardless of what that call proposes. An excluded symbol simply never reaches the main analysis prompt as a buy candidate.
- A currently-*held* position that gets flagged is **not** force-sold. It's tagged `[ETHICAL SCREEN: reason]` in the position line and surfaced in a dedicated `=== ETHICAL SCREEN — HELD POSITIONS FLAGGED ===` prompt section; the `ETHICAL INVESTMENT SCREEN` system-prompt rule asks the analysis to recommend a full exit and state the reason, subject to normal `RECENT POSITIONS` timing — but this one recommendation, unlike the trim/commitment rules, is not mechanically forced.
- `ethical_exclusions.json` is auto-committed and pushed by the script itself (`git_commit_ethical_exclusions()`, same pattern as `tickers.json`/`protected_commitments.json`) whenever it changes, so a symbol screened on one machine doesn't get re-screened (and potentially re-judged differently) on another.

## Ticker Recommendation Logic

A second Claude call (Haiku model, 500 tokens) runs after the momentum scan and news fetch. It receives current watchlist, portfolio positions, momentum results, watchlist candidates, and news headlines. Returns `{"add": [...], "remove": [...]}` with reasons per ticker. The script enforces min/max bounds regardless of what Claude returns. If the call or JSON parse fails, `tickers.json` is left unchanged.

## Digest Length — Output Is Not Input (2026-11-25)

**Symptom (Chris):** "the emails are getting particularly long and I don't need most of it. That was literally the point of the TL;DR, which was omitted from today's briefing. All of the information the AGENT gets is not information the agent PRODUCES."

**Two causes, both measured on the 2026-11-25 06:00 run:**
1. **The TL;DR was lost to truncation.** The saved analysis ended mid-sentence in HOLDS. The response hit `CLAUDE_MAX_TOKENS` (16000, shared with adaptive thinking) before it reached the `---` + TL;DR it writes last — which also lost `ONE KEY THING TO WATCH`. Until now `stop_reason` was never logged, so this was invisible. (Cannot simply raise the cap: 16000 is what keeps the non-streaming request under the SDK timeout guard.)
2. **The output restated the input.** A 12-entry ANALYST VIEWS block (the 2026-11-12 "cover EVERY view, no line limit" rule), the regime figures re-derived in OPPORTUNITY COST CHECK, and a HOLDS line for every position that duplicates the positions table. The email on top added Trend Tracker, Market Regime, Portfolio Risk, Technical Indicators, Top Momentum Movers, Watchlist Updates, the full newsletter text and Ticker News — all inputs the agent had already reasoned from.

**Changes:**
- Prompt: an `OUTPUT IS NOT INPUT` rule (no recap of input data, cite a number only when it is the reason for an action, whole analysis well under ~400 words on a no-trade day); the ANALYST VIEWS block is gone from the output (views are still all weighed — the 2026-11-12 "not capped" intent is about *consideration*, not *output* — and surface only where they decide an action); OPPORTUNITY COST CHECK is "about five lines"; `HOLDS` is exceptions only (non-obvious keeps, max ~5 lines + "All other positions: hold."); SINCE LAST SESSION items are two sentences; TL;DR is capped at ~90 words, must state the bottom line (the trades, or "no trades" + the one reason), and is told it is always written. A short unconditional reminder in `=== BEFORE YOU WRITE ===` repeats the brevity rule.
- **Short digest by default** (`digest_full()`, env `DIGEST_FULL=1` restores the long email): TL;DR → analysis → Pending Orders (only when present) → Current Positions → Market News *only* as the red "no fresh news" warning. Both HTML and plain text. The data is not lost: `last_analysis.json` still carries the full snapshot, `news.json` the news, and the log the rest.
- **TL;DR safety net.** `get_claude_analysis()` logs `stop_reason` + token usage on every run (`Analysis response: …`), logs an ERROR when it is `max_tokens`, and if the parsed TL;DR is empty `_fallback_tldr()` makes one low-effort call over the analysis text to write it (fails soft to ""). The watch item is still lost on a truncated response — only the TL;DR is recovered.
- Validated by two live dry runs (writes stubbed): output tokens 4.7K/4.9K (the failed real run hit 16K), `stop_reason=end_turn`, TL;DR present, analysis ~580–620 words including TL;DR (the failed run's was ~1,500 and cut off), lean HTML 23 KB vs 118 KB full, plain text 71 vs 204 lines. The fallback was exercised with a stubbed truncated response (recovers a TL;DR; no second call when one exists; fails soft). **Not verified:** run-to-run variance in length (n=2), and whether the model keeps HOLDS to ~5 lines on a day with several real exceptions.
- Watch for: `Analysis response: stop_reason=max_tokens` in `monitor.log` (adaptive thinking is unbounded by the prompt; if it recurs, lower `CLAUDE_ANALYSIS_EFFORT` or stream and raise the cap).

## Email Sections

**Default (short) digest:**

0. TL;DR
1. Claude Analysis (SINCE LAST SESSION → OPPORTUNITY COST CHECK → TRIMS/EXITS → BUYS → HOLDS exceptions → ONE KEY THING TO WATCH)
2. Pending Orders (table — only rendered when unfilled orders exist)
3. Current Positions (table, colour-coded returns)
4. Market News — only as the red "no market news newer than N days" warning, when no feed had fresh news

**With `DIGEST_FULL=1`** (the pre-2026-11-25 email), in this order: TL;DR, Trend Tracker (breadth history + open watch items with then→now deltas), Market Regime + weekly macro read, Pending Orders, Portfolio Risk, Current Positions, Technical Indicators, Top Momentum Movers, Watchlist Updates (add/remove with reasons + linked articles), Claude Analysis, Market News (**What Sherwood is saying** — each issue's overall read, direction-tagged views with `HELD` flags, the week's catalyst table — then each issue as sent, or dated wire headlines, or the red warning), Ticker News (Yahoo Finance per holding), Abbreviations glossary.

## Cron Schedule (weekdays 6am)

```cron
0 6 * * 1-5 cd /path/to/robinhood-monitor && /path/to/.venv/bin/python portfolio_monitor.py >> monitor.log 2>&1
```

## Robinhood MCP Integration

The official Robinhood Agentic Trading MCP is connected to this project:

```bash
# Already registered — do not re-add
claude mcp add robinhood-trading --transport http https://agent.robinhood.com/mcp/trading
```

**What it exposes:** accounts, positions, portfolio value, order history, equity quotes, watchlists (read/write), equity order placement, order simulation (`review_equity_order`).

**Two accounts are visible:**
- Main account (••••4532) — margin, `agentic_allowed=false` — read-only via MCP; trades not possible
- Agentic account (••••0906) — cash, `agentic_allowed=true` — trade execution enabled; currently unfunded

**Agentic trading is NOT Robinhood's AI.** It is your own AI (Claude) accessing a dedicated isolated account via official OAuth. This is the sanctioned replacement for `robin_stocks`, which reverse-engineers Robinhood's private API. The script still uses `robin_stocks` for the automated cron job; the MCP is used for interactive Claude Code sessions.

**Workflow for trade decisions:**
1. Script runs at 6am → email digest sent → `last_analysis.json` updated with full technical snapshot in `~/Dropbox/robinhood-monitor/` (see Security Notes), current regardless of which machine ran it
2. Open a Claude Code session here and read `last_analysis.json` (in `~/Dropbox/robinhood-monitor/` — Dropbox syncs it automatically, no git pull needed) — it now includes positions with RSI, MAs, volume ratios, top momentum movers, the open `watch_items` (each with the baseline readings it was flagged against) and the `breadth_history` series
3. Pull live quotes via `get_equity_quotes` MCP tool to check if the 6am thesis still holds. Check `portfolio.pending_orders` too — an order placed since the last session may have filled, changing what's actually owned and what cash is free
4. Discuss the recommendation before acting — the pre-trade conversation is the human-in-the-loop filter
5. If a trade is warranted: fund the agentic account manually in the Robinhood app, then use `review_equity_order` + `place_equity_order` MCP tools

**`last_analysis.json` schema** (as of 2026-10-12):
```json
{
  "date": "...", "tldr": "...", "analysis": "...",
  "watch_items": [{ "flagged_date": "...", "restated_date": "...", "text": "...",
                    "symbols": ["..."],
                    "baseline": { "SYM": { "current_price": 0, "rsi": 0,
                                           "price_vs_ma50_pct": 0, "volume_ratio": 0 } } }],
  "breadth_history": [{ "date": "...", "total": 0, "up": 0, "down": 0,
                        "median_pct": 0, "above_ma50": 0, "with_ma50": 0 }],
  "regime": { "label": "UPTREND|CORRECTION|DOWNTREND", "score": 0, "reasons": ["..."],
              "indexes": { "QQQ": { "last": 0, "drawdown_pct": 0, "vs_ma50_pct": 0, "vs_ma200_pct": 0 } },
              "vix": { "last": 0, "avg_60d": 0, "ratio": 0 }, "portfolio": { "drawdown_pct": 0 },
              "tape": { "character": "DIRECTIONAL DECLINE|DIRECTIONAL ADVANCE|CHOPPY|QUIET", "net_pct": 0, "weekly": [] } },
  "buy_budget": { "regime": "...", "tranche_usd": 0, "due": false, "idle_cash": 0, "budget_usd": 0, "next_due": "..." },
  "risk_context": { "giveback": { "SYM": { "peak_price": 0, "peak_date": "...", "peak_gain_pct": 0,
                                           "given_back_pct": 0, "status": "ok|alert|gone" } },
                    "concentration": [{ "symbols": ["..."], "pct_of_equity": 0, "ret_5d": 0, "ret_1m": 0,
                                        "below_high_pct": 0, "concentrated": true,
                                        "tracks": "SOXX", "tracks_corr": 0, "tracks_5d": 0 }],
                    "benchmarks": { "returns": { "Portfolio": { "5d": 0, "1m": 0, "3m": 0 } },
                                    "betas": { "QQQ": { "beta": 0, "corr": 0 } }, "coverage_pct": 100 } },
  "portfolio": {
    "total_value": 0.0, "cash": 0.0,
    "committed_cash": 0.0, "uncommitted_cash": 0.0,
    "pending_orders": [{ "symbol": "...", "side": "buy", "quantity": 0, "price": 0,
                         "notional": 0, "date": "...", "state": "queued" }],
    "positions": [{ "symbol": "...", "shares": 0, "avg_cost": 0, "current_price": 0,
                    "equity": 0, "total_return_pct": 0, "rsi": 0, "ma50": 0, "ma200": 0,
                    "price_vs_ma50_pct": 0, "price_vs_ma200_pct": 0,
                    "volume_ratio": 0, "pct_change_today": 0 }]
  },
  "momentum": [{ "symbol": "...", "score": 0, "rsi": 0, "ma50": 0, "ma200": 0,
                 "price_vs_ma50_pct": 0, "volume_ratio": 0, "pct_change_today": 0 }]
}
```

## Security Notes

- `.env`, `.robin_token`, `.venv/`, `monitor.log`, `news.json` are all gitignored — never commit them
- `ethical_exclusions.json` is intentionally *not* gitignored — it carries no dollar figures, and syncing it via git (auto-committed by the script) lets a symbol screened on one machine avoid re-screening on the other (see Ethical Investment Screen above)
- `last_analysis.json` and `protected_commitments.json` *are* gitignored — this repo is public, and both carry real dollar figures from the user's account. Since the script legitimately runs from two machines, they're instead synced via `~/Dropbox/robinhood-monitor/` (`resolve_sync_paths()`, called at the top of `main()`) rather than committed anywhere (see Robinhood MCP Integration and Protected Symbols sections above)
- Gmail requires an App Password (not the account password)
- `chmod 600 .env` recommended

## No Tests

No test suite. Validate changes by running the script directly and checking `monitor.log`.

Pure helpers (`newsletter_views.py`, `strip_noop_trim_lines`, `resolve_protected_commitments`, `_TextExtractor`) are easy to exercise inline without a suite. The validation that has actually caught things here is a **live dry run**: call `main()` with `send_email`, `git_*`, `save_analysis`, `save_news_cache`, `save_protected_commitments` and `save_ethical_exclusions` stubbed, `TICKERS_FILE` pointed at a scratch copy, and the file log handler removed — real Robinhood, yfinance and Claude, nothing written. Capture `build_prompt`'s output and read the prompt, not just the analysis. Model compliance is stochastic, so run it twice before believing a prompt change worked.
