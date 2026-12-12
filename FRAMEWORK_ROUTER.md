# Which Go/No-Go framework do I use? — router

Written 2026-12-10. **Read this before pasting a framework into an AI chat.**

You have four Go/No-Go documents. They are **not combined**, they disagree with
each other in two places, and the wrong one gives you the wrong thresholds.

---

## 1. The routing rule

| The alert is | Paste this |
|---|---|
| a **CALL**, 8 DTE or more | `GoNoGo_Framework_InMemory.md` |
| a **CALL**, 0–7 DTE | `0-7DTE_GoNoGo_Framework_InMemory.md` |
| a **PUT** | `Puts_inMemory_GoNoGo_framework.md` |

`PUT_Options_Flow_Go_NoGo_Framework_7-45_DTE.md` is a **reference spec, not a
session doc.** It holds the original put baseline table. Do not paste it as the
operating framework — see the conflict in section 2.

One doc per chat. Do not paste two and ask the AI to reconcile them; they use
the same tier names for different numbers.

### 1a. The same rule, by the alert name you will actually see

**All seven rules were renamed on 2026-12-11** to carry a `WATCH` or `TAKE`
prefix, because four of the old names said nothing about whether clearing the
rule meant anything. Only the names changed — every threshold on every rule
was re-read after the rename and is unchanged.

**What the two prefixes mean:**

- **`TAKE …`** — the rule's own thresholds are set at or near a tradeable
  grade, so an alert clearing it is a candidate. Still score it; the prefix
  says it is worth scoring, not that it passed.
- **`WATCH …`** — the rule's thresholds sit *below* every tier in its
  framework, so clearing it means only "this flow exists". Never act on one
  of these because it fired. If an individual alert's own numbers happen to
  reach a tier, score it on those numbers — the rule did not vouch for it.

**The 0–7 DTE rule was split in two on 2026-12-11**, because that framework
changes tier inside the range: 0–2 DTE needs $1M and 80%, 3–7 needs $750K
and 75%. One rule at $750K/75% could not be right for both, so the front two
days were alerting below tier under a `TAKE` prefix. Both halves now sit at
their own tier and both still route to the same document — read the DTE and
pick the tier as always. Full reasoning in `UW_ALERT_FILTERS.md` §0c.

**Every alert graded gets logged.** Since 2026-12-11 each grading is written
to Supabase `alert_scores` — the rule, the numbers it was judged on, the tier,
the verdict and the per-check colours — and linked to the resulting trade when
it closes, which also backfills `trades.setup_type`. Read the payoff with
`select * from alert_rule_performance order by net_pnl;`. **Log the NO-GOs
too:** a rule whose skipped alerts would all have won is as important a finding
as one whose taken alerts lose, and only the skips can show it. Schema, usage
and a safe self-test: `UW_agentic_claude/journal/2026-12-11_alert_scoring_log.sql`.

**The prefix is about the rule, never about the alert.** A `WATCH` rule can
carry a $2M print that grades out; a `TAKE` rule can carry a weak one. Still
route on the direction and DTE you see in the screenshot, and still check the
numbers yourself — names in this account have been wrong before.

**A third prefix exists since 2026-12-11: `EXIT`. Do NOT route it here.** An
`EXIT` alert fires on a contract the owner ALREADY HOLDS — it is not an entry
candidate, and running it through a Go/No-Go framework is a category error that
would read as advice to buy more of a losing position. There is exactly one so
far (`EXIT CRWV 85C 2027-03-19`, a Contract alert on `from_high <= -0.25`), and
the right response to one is the owner's own stop discipline, not a scorecard.
The only numbers worth stating back are the position's: entry, mark, percent
off, and what his own −15 / −20 / −25% rule says. Nothing in this router
applies. Definition: `UW_agentic_claude/docs/UW_ALERT_FILTERS.md` §1.

Also note `WATCH PUT 14-90DTE (calibrating)` carries its suffix for a reason:
its thresholds were loosened on 2026-12-11 to find out whether put flow exists
at all at this account's size gates, and they are explicitly NOT validated.
Grade what it sends, but treat a `GO` from it as provisional and do not let it
promote a put to a trade on its own — `TAKE PUT 7-45DTE` remains the only put
trade trigger, and it has still never fired.

**`WATCH 0-1DTE <$1 (calibrating)` is a RECORDER, not a signal.** Added
2026-12-11. It is the only rule that filters on what a contract costs
(`price` $0.20-$1.00) and it reports both calls and puts on purpose. Two
reasons not to route it to a framework yet: its thresholds are unvalidated
like the put rule's, and **the account cannot fund a 0DTE trade** — $13.07 of
buying power across both accounts on that date, about $119 even after selling
the CRWV call, where a $100 position is 84% of capital. Log what it sends to
`alert_scores`; do not grade it as a trade candidate. Full reasoning, the
friction table and the capital thresholds:
`UW_agentic_claude/docs/UW_ALERT_FILTERS.md` §1.

As of 2026-12-11 the ten live UW rules map like this (eight entry rules below,
plus the `EXIT` rule and the 0DTE recorder above, which this table
deliberately omits):

| UW alert name | What it fires on | Paste |
|---|---|---|
| `TAKE CALL 0-2DTE $1M` | calls, 0–2 DTE | `0-7DTE_GoNoGo_Framework_InMemory.md` |
| `TAKE CALL 3-7DTE $750K` | calls, 3–7 DTE | `0-7DTE_GoNoGo_Framework_InMemory.md` |
| `TAKE CALL 5+DTE (3+ green)` | calls, **5+ DTE, no ceiling** | `GoNoGo_Framework_InMemory.md` |
| `WATCH CALL 8-16DTE SCALP 5%` | calls, 8–16 DTE | `GoNoGo_Framework_InMemory.md` |
| `WATCH CALL 8-60DTE ITM` | calls, 8–60 DTE, ITM | `GoNoGo_Framework_InMemory.md` |
| `WATCH CALL 14-90DTE myFLOW` | calls, 14–90 DTE | `GoNoGo_Framework_InMemory.md` |
| `TAKE PUT 7-45DTE` | puts, 7–45 DTE, OTM ≤15%, $2B+ | `Puts_inMemory_GoNoGo_framework.md` |
| `WATCH PUT 14-90DTE` | puts, 14–90 DTE | **nothing — do not score it** |

**Why `WATCH PUT 14-90DTE` is the one rule with no framework at all**, where
the other three `WATCH` rules still get graded against the call doc: the put
side has exactly one tier, and it runs 7–45 DTE. This rule runs 14–90, so
beyond 45 DTE there is no tier to grade against even in principle. Inside the
14–45 overlap an alert can be scored on its own numbers, but only if it also
clears `TAKE PUT 7-45DTE` — and then the Discord card names both rules, which
is the cue.

**`WATCH PUT 14-90DTE` is a watch feed, added 2026-12-11.** It is the put
counterpart to `WATCH CALL 14-90DTE myFLOW`, built so the owner can see what put
notifications look like and monitor put flow, because `TAKE PUT 7-45DTE` has never fired. It has no market-cap floor and no moneyness band
on purpose, so it will surface hedges and far-OTM long shots alongside real
directional bets. **Do not paste a Go/No-Go framework for it and do not
grade it.** If one of its alerts also clears `TAKE PUT 7-45DTE`, the
Discord card will name both rules — that, and only that, is the cue to score
it against `Puts_inMemory_GoNoGo_framework.md`.

**Correction, 2026-12-10.** An earlier version of this table sent
`TAKE CALL 5+DTE (3+ green)` to the 0–7 DTE doc, on the grounds that it stored
`dte <= 5`. It does not. It stores **`dte >= 5`** — a floor with no ceiling —
and it is the owner's swing filter. It had been changed to `<= 5` in error
earlier that day and was restored; the full account is under "The retracted
trap 3" in `UW_agentic_claude/docs/UW_ALERT_FILTERS.md`.

It is still the row to be careful with, for a different reason: it has **no
upper DTE bound**, so a single alert from it can be anything from next week to
a LEAP. One it produced on 2026-08-25 was 479 DTE. That open top end is a
**deliberate choice of the owner's, confirmed 2026-12-10** — it is not a gap
awaiting a fix, and it should not be aligned with the ceilings on the other
rules. Check the expiry on the
screenshot and pick the tier by the actual DTE — Standard or Take the Trade at
14+, Scalp-5 Core or Scalp-Flex at 8–14 — rather than assuming the rule's name
means the framework's Take-the-Trade tier. "TAKE CALL 5+DTE (3+ green)" is
**UW's own alert category**, not that tier.

Two consequences of the rename done on 2026-12-10: alerts that arrived before
that date carry the old names `0DTE - 0-7days` and `Watch Swing bull Flow
alerts`, and they route exactly as their replacements above do.

---

## 2. The two known conflicts

### 2a. CALL alerts at 0–2 DTE have two owners

`GoNoGo_Framework_InMemory.md` contains a **"0DTE Express"** tier covering 0–2
DTE. `0-7DTE_GoNoGo_Framework_InMemory.md` covers the same range, and states
outright: *"separate, standalone framework from the 7-45 DTE doc — do not merge
tiers or numbers between the two."* The numbers genuinely differ:

| 0–2 DTE call | General doc ("0DTE Express") | 0–7 DTE doc |
|---|---|---|
| Premium | $500K+ | **$1M+** |
| Ask side | **85%+** | 80%+ |
| Vol/OI | **5x+** | 3x+ |
| Stop | −15% / +20% pair | −15% |

**Ruling for this router: 0–7 DTE always uses the 0–7 DTE doc.** Its tiers are
purpose-built (hard 2:45pm CST close, max-hold rules, % buying-power sizing)
rather than one row bolted onto a swing framework.

**Resolved 2026-12-10:** the "0DTE Express" row was deleted from
`GoNoGo_Framework_InMemory.md`, along with its three downstream references
(the day-trade note, the DTE-gap check and the exit-mechanics line). The
general doc's own alert config was already DTE MIN ~5, so the tier could never
fire from it anyway.

### 2c. 5–7 DTE calls — closed 2026-12-10

Removing 0DTE Express did not close the whole gap: **Scalp-Flex (5-14)** and
**Scalp-5 Core (7-14)** still reached below 8 DTE, where the 0-7 doc demands
$750K/75%/2.5x against Scalp-Flex's $500K/65%/1.5x.

Both tiers were narrowed to **8-14**. The `strategy.py` comment citing the old
7-14 range was updated in the same change. The boundary is now hard:

| DTE | Framework |
|---|---|
| 0–7 | `0-7DTE_GoNoGo_Framework_InMemory.md` |
| 8–14 | general doc — Scalp-5 Core or Scalp-Flex |
| 14+ | general doc — Standard or Take the Trade |

No gap, no overlap. The general doc's documented alert floor was raised from
~5 to **8** in the same change, so the alert config and the tiers agree.

**The live rules were brought into line the same day.** `WATCH CALL 8-16DTE SCALP 5%`
and `WATCH CALL 8-60DTE ITM` both carried MIN DTE 7; both are now **8**,
verified in the stored config. The boundary holds in the account, not just on
paper.

That rule was also **renamed** the same day, from `SCALP-7to14DTE 5% only` to
`WATCH CALL 8-16DTE SCALP 5%`, so its name finally matches what it stores — and its
"5% only" label, which was holding 500%, is true as well. Both were wrong for
six months. Rule names in this account are labels: read the stored values.

### 2b. The two PUT docs disagree on every threshold

| PUT, 7–45 DTE | `PUT_..._7-45_DTE.md` (spec) | `Puts_inMemory_...md` (operational) |
|---|---|---|
| Ask side | 65%+ | **80%+** |
| Vol/OI | 1.5x+ | **3x+** |
| Premium | $500K+ | $500K watch floor, **$900K+ deduped** to grade |
| OI floor | — | **50+** |
| Stop | −25% / −20% strong | −25% |

The operational doc is materially stricter. **Use `Puts_inMemory`** — it is the
one written to be held in session, and it carries the aggregation rule, the
circuit breaker and the exit ladder.

For context, the live UW alert rule `TAKE PUT 7-45DTE` fires at **70%**
ask-side with Vol/OI 3 and OI 50. That sits between the two docs, and that is
fine by design: the alert is the *watch* trigger, the framework is the *trade*
grade. A fired alert is not a qualifying setup.

---

## 3. Copy-paste preamble for a screenshot chat

Both call docs open by requiring a **connected Robinhood account that can place
and cancel real orders**, and a live market-data feed. A chat where you paste a
screenshot has neither. Without saying so, the AI will either invent the data
checks or stall on the execution steps.

Paste this above the framework:

> I am going to paste a Go/No-Go framework, then screenshots of Unusual Whales
> alerts.
>
> **Scoring only. No execution.** You have no broker connection and must not
> describe placing, cancelling or trailing any order. Skip every execution and
> stop-placement section.
>
> Score each alert against the framework's tiers and checks using only what is
> visible in the screenshot plus any market data you can actually retrieve.
> **Mark every check you cannot verify as UNVERIFIED — do not estimate, infer
> or fill it in from memory.** Give the tier, the verdict (🟢 GO / 🟡 CAUTION /
> 🔴 NO-GO), and list the unverified checks separately so I can see what the
> score is missing.
>
> If the alert does not fit any tier in this framework, say so instead of
> forcing it into the closest one.

---

## 3a. The live session — added 2026-12-11

The owner's preferred workflow, and an upgrade on §3 rather than a replacement:
he is at the MacBook Air, logged into unusualwhales.com in Claude's browser
pane; Claude reads the live alert feed instead of a pasted screenshot; they
score together; **he places any order himself from the Claude app on his
phone.**

**Everything in §3's preamble still binds.** Scoring only. No execution. Claude
does not place, preview, stage, cancel or modify an order in any account, at
any size, with any confidence — session rule, not a broker limit. The phone is
the only thing that touches an order.

### What gets better than a screenshot

§4 lists what an alert card does not carry: RSI, VWAP, MACD, IV and IV rank,
earnings date, market cap, bid-ask spread. In a live session **most of those
are retrievable**, so the partial-score problem §4 warns about largely goes
away:

| §4 says missing | Live session source |
|---|---|
| Bid-ask spread, IV, greeks | Robinhood MCP `get_option_quotes` |
| Earnings date | Robinhood `get_earnings_calendar` |
| Market cap, fundamentals | Alpha Vantage `COMPANY_OVERVIEW` |
| RSI / VWAP / MACD | Alpha Vantage `RSI`, `VWAP`, `MACD` |
| Full filter detail | The rule's own Edit view |

**The UNVERIFIED discipline does not relax.** Anything not actually retrieved
is still marked UNVERIFIED and listed separately. A 🟢 GO built on four
verified checks and three guesses looks exactly like a real one, which is why
§4 calls it worse than no score at all.

### A GO is not a recommendation

This is the line that matters most, and it is easy to blur in a live chat.
Claude scores **the owner's own written criteria** and reports what they
produce. 🟢 GO means *his* checklist passed, not that Claude thinks the trade
is good. Claude is not a licensed advisor and gives no investment advice: no
"this looks strong", no position-sizing opinion, no view on whether to take a
trade the framework passed or skip one it failed. The verdict is arithmetic
against his rulebook; the decision is entirely his.

Exits work the same way: his documented stops are −15 / −20 / −25%, and saying
where a position sits against them is mechanical, not advice.

### Where the Terms of Service line falls

The ban recorded on 2026-12-11 is on `BrowserSource` and
`com.unusualwhales.alerts` — an **unattended daemon** polling
`phx.unusualwhales.com/api/user-alerts/alerts`, the site's own internal bell
endpoint, on a schedule, with a DOM-scraping fallback. That is plainly what
ToS 4(D) targets: a parallel data pipeline standing in for the API they sell.

A live session differs on both axes that matter: it is **attended and
session-bound** rather than scheduled and unattended, and it reads **the
rendered pages the owner is looking at** rather than calling internal
endpoints. It is the owner using his own account with assistance, at human
pace. **This is a judgement about where the line falls, not a permission UW
has granted** — their text says "automated systems or software", and nobody
has asked them. Treat it as defensible, not as cleared.

**These push it back over the line. Do not do them:**

- running it unattended, or on any timer or schedule
- calling `phx.unusualwhales.com` or any internal endpoint directly
- extracting their flow data in bulk, or storing their dataset anywhere
- leaving it polling for hours rather than working a session and stopping

**The clean answer is still the API** — $99/mo Options Starter, 7-day trial on
the monthly tier. If this becomes the daily workflow, that removes the question
instead of reasoning about it.

### What the session may write, on a dev machine

The Air is a dev machine: no launchd agents, no order scripts, nothing that
logs into a broker with credentials, no live Discord webhook, no backfill
(`docs/MACHINES.md`). Reading the Robinhood **MCP connector** is not "a script
logging into a broker" — it is OAuth at the account level, read-only on the
main account, and Claude places no orders from it regardless.

`alert_scores` is **not** classed as a ledger table anywhere in this tree, and
an interactive session is not a daemon, so there is no double-write hazard of
the kind `MACHINES.md` guards against. Logging scores from a live session is
fine. Live trade ledgers remain off-limits from the Air.

### Run it as a logging loop until the account is funded

As of 2026-12-11 buying power is about $13, and roughly $119 even after the
CRWV call is sold — §6 of `UW_agentic_claude/PENDING.md` shows there is no
position size that works at that level. **That does not make these sessions
premature; it makes them the right thing to be doing.** Score, record the
verdict and the reasoning in `alert_scores`, record the NO-GOs too, and let the
sample build. An account whose alerts have never once been tied to an outcome
needs exactly this, and it needs it whether or not there is money to trade.

---

## 4. What a UW screenshot can and cannot support

An alert card carries: ticker, strike, expiry, DTE, B/A %, % OTM, ask volume,
total volume, open interest, average fill, total premium, and the rule name.

**That is enough for:** tier classification, the flow-quality checks, the
premium / ask-side / Vol/OI gates, and the liquidity read (OI, volume).

**That is NOT in the screenshot:** RSI, VWAP, MACD, IV and IV rank, earnings
date, market cap, bid-ask spread, dealer gamma. Several framework checks and
gates depend on these. Expect a **partial score**, and make sure it is labelled
partial — a 🟢 GO built on four verified checks and three guesses is worse than
no score, because it looks the same as a real one.

---

## 4a. The two put documents disagree — use the operational one

`Puts_inMemory_GoNoGo_framework.md` (operational) and
`PUT_Options_Flow_Go_NoGo_Framework_7-45_DTE.md` (reference spec) specify
different numbers for the same thing. Section 1 already says to paste the
operational one. **Section 2b's conflict is not academic: on 2026-12-10 the
spec's 1.5x was read, attributed to the operational doc, and applied to the
live put rule, loosening it. Reversed 2026-12-11.**

| | Operational (use this) | Spec (reference only) |
|---|---|---|
| Ask side | **80%+** | 65%+ |
| Vol/OI | **3x+** | 1.5x+ |
| Premium | $500K watch / **$900K+ deduped** for grade | $500K |

**The two premium figures are not alternatives.** $500K is the *alert's*
single-print floor, set low on purpose to catch fragmented orders; $900K is
the *scorecard's* deduplicated cumulative bar, applied by hand after summing
them (section 1c of the operational doc). The live rule holds $500K and must
keep it — raising it would hide the fragments the aggregation step needs.
When a put alert arrives, add up the same-ticker prints before grading it.

When quoting a threshold, open the file and read the line. Do not quote a
playbook from memory of what it says — that is how the wrong number got into
a live filter.

---

## 5. Live state flags — check these before acting

- **This account is set up for a rising market.** Six of the eight UW rules
  are `CALLS ONLY`. Both bearish rules are new to the tape: `TAKE PUT 7-45DTE` has **never fired** — it was arithmetically unsatisfiable from the
  day it was created until 2026-12-10 — and `WATCH PUT 14-90DTE` was only
  created on 2026-12-11. So every alert this account has ever produced has
  been bullish, and there is no track record at all on the put side.
  The watch rule should start changing that: it is as loose as the call-side
  watch rule, which carries 83 hits in the current window. **If it is still
  silent after a week of normal trading, something is wrong with it** — that
  is a far better early warning than the trade rule's silence ever was,
  because this one has no gate strict enough to explain an empty feed. Nothing
  covers a flat or choppy market either: every rule buys premium. When a
  screenshot arrives during a selloff, remember the bullish rules are
  direction-blind — they have no market-regime gate and will happily fire into
  a falling tape.
- **PUTs are paper-only.** `Puts_inMemory_GoNoGo_framework.md` states the first
  3 PUT trades are logged as mock, with no real orders, until you explicitly
  end the validation phase. **Lowered from 10 to 3 on 2026-12-10**, after
  Supabase showed 0 of 10 had ever been logged — the rule feeding that
  framework had been unsatisfiable since creation, so the phase never
  started. The bar is sized for operational validation, not for measuring
  edge. This matters now: the UW put rule was repaired on
  2026-12-10 after never having fired, so put alerts are about to arrive for
  the first time. Decide deliberately whether the mock phase still stands.
- **The ticker-history snapshot is stale.** §7a of
  `GoNoGo_Framework_InMemory.md` was refreshed 2026-09-18 and the doc already
  called itself stale on 2026-10-05. Treat those win rates as out of date;
  refresh from Supabase before using them for sizing.
- **The alert rules themselves changed on 2026-12-10.** Five of six were
  edited. Current definitions and what moved:
  `UW_agentic_claude/docs/UW_ALERT_FILTERS.md`.

---

## 6. Keeping this honest

The frameworks, `UW_agentic_claude/uw_alerts/strategy.py` and the UW alert
rules are three copies of the same thresholds. They drift. The general doc's
tiers currently match `strategy.py` (Standard 14+/$500K/65%/1.5x, Take the
Trade 14+/$1M/80%/3x, Scalp-5 watchlist NVDA NBIS META GOOGL AVGO PLTR) —
check that is still true before trusting either.

When you change a threshold, change it in all three or write down which one is
authoritative.
