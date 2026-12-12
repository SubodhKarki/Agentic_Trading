# Agentic_Trading — start here (for Claude / any AI, any machine)

Owner: Subodh Karki (retrocumulative87@gmail.com), DFW, Central Time. Retail options
trader (Robinhood, Unusual Whales flow) plus a small systematic stock sleeve.
Prefers direct, ranked recommendations; Go/No-Go verdicts use 🟢 GO / 🟡 CAUTION / 🔴 NO-GO
on the verdict AND on each checklist item.

## Where we are (updated 2026-10-02)

- **S3 Top 20 is LIVE.** Run #1 done: 20 positions (~$12.50 each) bought 2026-10-01 in ••••8009 by the user's
  order script, verified by Claude. Next: picks after the close **Fri 2026-10-30**, user trades **Mon 2026-11-02**
  2:00–2:45pm CT. Paper ledger filled at the 2026-10-01 close (recorded 10-02). Review on/after 2027-10-01. Full status, monthly cycle, lessons and the user's to-do list:
  `autonomous_Stock/HANDOFF.md` (top section).
- Options side (UW_agentic_claude) unchanged by the S3 work.
- **Machine move DONE for the local daemons (verified 2026-11-05).** All nine launchd jobs run on the
  MacBook Pro out of `/Users/Automation/Claude/`. The **cloud** scheduled tasks are still tied to the
  Air and must be re-linked to the Pro — see "Machines" below.

## Machines (which Mac does what)

| Machine | Claude device name | Role |
|---|---|---|
| **MacBook Air** | `sabinas-macbook-air-local` | Subodh's everyday Mac. Options side (UW_agentic_claude: trail check, heartbeat, status bot). Runs autonomous_Stock only until the move. NOT on 24/7 — may be off for weeks. |
| **MacBook Pro** | ComputerName “SubodhKarki’s MacBook Pro”; Claude device name still to fill in | **autonomous_Stock host (live since the move):** S3 Discord push, momentum_v2, momentum_stocks, stock cycle/boot/listener, the S3 order script (UW venv + Robinhood login only), and the cloud S3 scheduled tasks. On 24/7, plugged in, sleep off, through Oct–Nov 2026. |

- **Move status: launchd jobs DONE (2026-11-05), cloud tasks NOT yet re-linked.** Evidence for the
  local half: `launchctl list` shows all nine labels loaded on the Pro, last exit 0, and
  `com.trading.statusbot` + `com.autonomousstock.listener` hold live PIDs. Still open: the Pro's
  **Claude** device name (not the same string as ComputerName — fill it in from a linked session),
  and re-linking the cloud scheduled tasks, which this machine's task list does not show at all.
  Until that is done they stay tied to the Air and switch themselves off whenever it is off.
  Steps: `autonomous_Stock/HANDOFF.md` → "Moving to another Mac" (helper `scripts/move_mac.sh`).
  NOT verified from here: whether the Air still has its copies of these jobs loaded. If it does,
  both Macs are running them — the duplicate-ledger hazard below. Check it on the Air.
- **Confirmed cost of the un-finished re-link, as of 2026-11-18:** `stock.notifications` shows a
  quiet alarm from 2026-11-17 reporting **"Stock notifications relay + Mac health check" is OFF**
  with `suspension_reason: device_absent`, and no Discord post between 2026-11-04 and 2026-11-18.
  The other four tasks were healthy and enabled in that same alarm. So this is no longer a
  theoretical risk — it has already cost ~13 days of relayed cards. Fix is the owner's: open the
  Claude desktop app signed in **on the Pro** and re-link/re-enable that task; the catch-up
  watchdog re-enables it once the Mac is reachable. Cannot be done from an `Automation` session
  (`list_scheduled_tasks` returns empty there — not evidence the task is gone).
  The new 7am health card does NOT depend on this task or on any device binding: Supabase posts it
  over the webhook in `stock.config`, so it keeps arriving while the relay is down.
  **It went off a SECOND time on 2026-11-18, and this one is different** (quiet alarm 2026-11-22):
  `enabled=false` with an **empty** `suspension_reason`. An empty reason is not a Mac-absent skip,
  so the catch-up watchdog will NOT revive it — waking the Mac does nothing. Only the owner
  switching it back on fixes this variant. Re-confirmed 2026-11-22 that `list_scheduled_tasks`
  returns empty from an `Automation` session, so no AI session here can re-enable it.
  That outage proved the card's design: the four unattended 7:01am CT cards on 2026-11-19..22
  all arrived while the relay was dead.
  **Checks that lived inside that task are blind whenever it is off.** The ledger-backup
  staleness check was one, so on 2026-11-22 it moved into `stock.mac_health_card()`, which
  nothing can silently disable. **The unpushed-git check moved there too, the same day**, so
  neither check depends on that task any more: `mac_health.py` reports commits ahead of origin
  for Agentic_Trading, autonomous_Stock and UW_agentic_claude, and the card prints them under
  "Needs a look" (and, in the DOWN card, as work that exists only on an unreachable machine).
  `launchd_pro` is excluded on purpose — it has no remote, so it would alarm forever.
  Month-end picks are NOT at risk from this: `s3-picks-missing-alarm` and
  `top3-picks-missing-alarm` are pg_cron jobs, and the Mac's `*_discord_push.py` fallback
  still posts the picks themselves.
  **A THIRD check moved out on 2026-11-28: the Alpha Vantage cross-check of the month's 20
  picks** (the GRML split-adjustment guard, forward-test change log 2026-10-06 item d). That one
  existed ONLY inside the relay task — no script in the repo, no file in `sql/` — so it had been
  dead since 2026-11-18 and would have been dead for the 2026-11-30 picks. It is now
  `stock.s3_pricecheck_tick()` + pg_cron job `s3-pricecheck`
  (`autonomous_Stock/sql/2026-11-28_s3_pricecheck_guard.sql`). It needs no Mac: the picks file
  arrives in the cloud inside `stock.ledger_snapshots.files`. **It needs no key either, since
  2026-11-29**: Alpha Vantage only issues one through a signup form that needs an email address,
  so the guard would have sat waiting on a manual step — the very thing that killed the original
  check. It now reads a keyless endpoint, and compares the picker's own 21/252 TRADING-day
  definition instead of a calendar month-end approximation, which it reproduces to 0.0pp on all
  20 of October's picks (the approximation was out by up to 58pp and would have flagged a correct
  pick while missing a worse gap). Live file:
  `autonomous_Stock/sql/2026-11-29_s3_pricecheck_keyless.sql`; the reasoning and the dials are in
  that repo's CLAUDE.md.
- **The daily quiet alarm's wording is NOT reliable — read the card, not its "cost while off"
  paragraph** (found 2026-11-28). That alarm is a cloud ROUTINE whose text the model rewrites
  each run from a prompt that still describes the pre-2026-11-22 layout, so for six mornings
  running it claimed "the Mac + ledger-backup + unpushed-git health checks are not running"
  while quoting the 07:01 CT health card — which IS those checks — as proof Discord was alive.
  It also named the Alpha Vantage guard on the 25th and 27th and dropped it on the 28th, and
  that was the one claim that was true. The facts it gets right are the task states
  (`enabled`, `suspension_reason`, last run); treat its consequences as stale prose. Fixing the
  prompt needs the owner's login, like re-enabling the task itself.
- Which machine am I on? The session's linked computer name (`get_device_info`), or `scutil --get ComputerName` in the
  user's Terminal. (`hostname` inside Claude's device shell just says `claude` — not useful.)
- Never run the autonomous_Stock launchd jobs on both Macs at once (duplicate Discord posts, two ledgers).
- Cloud scheduled tasks that use a Mac are tied to ONE computer. After the move they must be re-linked to the Pro;
  otherwise they stay tied to the Air and switch themselves off whenever the Air is off (see the watchdog row below).

## What's in here

| Path | What | Read first |
|---|---|---|
| `autonomous_Stock/` (submodule) | Systematic stock strategies. **Active: S3 Top 20 momentum** (paper $10k + live $250). | `autonomous_Stock/HANDOFF.md` (top section), then `momentum_s3_top20_forward_test.md` |
| `UW_agentic_claude/` (submodule) | Options side: Unusual Whales alerts → playbook scoring → Discord; trailing-stop/ladder engine; trade journal (xlsx + Supabase SQL). | `UW_agentic_claude/CLAUDE.md`, `README.md`, `SETUP.md` |
| `FRAMEWORK_ROUTER.md` | **Which Go/No-Go doc to use for which alert**, the two known conflicts between them, and the scoring-only preamble for screenshot chats | **before pasting any framework into a chat** |
| `*GoNoGo*.md`, `PUT_Options_Flow_*.md` | The four Go/No-Go frameworks themselves (calls 8+ DTE, calls 0-7 DTE, puts operational, puts spec) | via the router |
| `Supabase_Review_Guide.md` | Trade-journal database notes | as needed |
| `GIT_SETUP.md` | Repo layout, submodule workflow, new-machine setup, sandbox git quirks | **before any git command** |

## Accounts (never print full numbers — mask as ••••1234)

- Robinhood **Agentic** ••••9209 — the one agent-tradable account (options trading, journal sync).
  NOT used for S3.
- Robinhood individual (default) ••••8009 — **the S3 live sleeve account** since 2026-09-30 ($250
  deposited, S3-only money). Read-only to Claude. `S3_ACCOUNT_NUMBER` in `autonomous_Stock/.env`.
- Fidelity Roth IRA (long-term) and a taxable account — not connected; not used for S3.
- S3 stays in a **taxable** account by the user's choice. Tax notes: churn is mostly short-term
  gains; **wash sales apply across all accounts incl. the IRA and options on the same ticker**
  (e.g. S3 sells AMD at a loss, then AMD calls bought within 30 days → loss disallowed).

## How this tree reaches Robinhood (checked 2026-12-11)

Two paths, and they are NOT in the same position. Checked the same day as the
Unusual Whales finding (`UW_agentic_claude/CLAUDE.md`, "Never automate the
website"), because the obvious next question was whether the broker side had the
same problem. **It does not.**

**1. The Robinhood MCP — official, and the journal sync runs on it.** 🟢
Robinhood's own product, documented on their support page "Onboarding an
external agent": endpoint `agent.robinhood.com/mcp/trading`, OAuth, Claude a
listed client alongside ChatGPT, Codex, Cursor and Grok. Their stated scope is
read access to every account but trading only in the Agentic account — exactly
what the connector reports: `agentic_allowed: true` on ••••9209 ("MCP"),
`false` on ••••8009. The vendor built the permission model, which is the opposite
of scraping. The Robinhood Trade Journal Sync task reads `get_pnl_trade_history`
here and needs no change.

**2. `robin_stocks` — amber, not red, and unresolved.** 🟡
A reverse-engineered client for Robinhood's PRIVATE API, used in
`autonomous_Stock/scripts/s3_place_orders.py:182` (the script that places real
S3 orders), `UW_agentic_claude/trading/automation/robinhood_direct.py` and the
status service.

What was actually read, so nobody repeats the search:

- **Customer Agreement** (Robinhood Financial LLC & Robinhood Securities LLC,
  revised 2020-06-22, `cdn.robinhood.com/assets/robinhood/legal/Customer%20Agreement.pdf`).
  Its API clause is **section 33**, and it is NOT a prohibition — it is consent
  and risk allocation covering third parties Robinhood itself licenses ("API
  Licensees"): who is liable, how data flows, that Robinhood endorses nothing.
- **User Account Agreement** and **Terms & Conditions** PDFs: no API clause, and
  no robot / spider / automated-access clause of any kind.

Widely repeated online is that "Section 29" bars API use without Robinhood's
"express written consent". **That is wrong** — no such wording is in the
agreement and the API section is 33. Do not cite it; it was checked.

So no rule was found that `robin_stocks` breaks. That is **not** the same as
permission: there may be a developer or market-data agreement not read here, and
the Customer Agreement lets Robinhood, at its sole discretion and without prior
notice, restrict access to the App or Website and the ability to trade, refuse
or decline transactions, or close the account. Treat it as a live risk the owner
has to accept rather than a settled question, and do not expand its use. Most of
what those scripts READ is now available over the MCP, which is the cheap way to
shrink the exposure if he ever wants to.

## Hard rules for Claude

1. **Claude never places, previews, stages, cancels or modifies stock orders for S3**, even with the
   user's approval (session safety rule — not a Robinhood limit). The user places S3 orders by running
   `autonomous_Stock/scripts/s3_place_orders.py --execute` in their own Terminal (one "yes") or by hand.
   Claude never runs `--execute` and never logs in to Robinhood with the user's credentials.
2. Locked rule documents (`*_preregistration.md`, `*_forward_test.md`) are never changed after results
   are seen — bug fixes only, each logged in that file's change log with a reason.
3. Secrets: `.env*`, `config/local.yaml`, `~/.tokens/robinhood.pickle`, webhooks, account numbers —
   never commit, never print. UW repo has a content-scanning pre-commit hook.
4. **Git must run as the `Automation` user** (verified 2026-11-04). From a `subodhkarki` session
   git refuses twice over: *"fatal: detected dubious ownership"*, and
   `.git/modules/autonomous_Stock/index` is `-rw-r--r--` owned by `Automation`, so a commit could
   not write it even past that check. Do NOT add a `safe.directory` exception for another account's
   repo to work around it. Instead hand the user one command:
   `su - Automation -c 'cd ~/Claude/Agentic_Trading/... && git ...'` — it asks for **Automation's**
   password (not `sudo`: root's `~` is `/var/root`, so the paths break). Push works fine from that
   account. Order matters: commit the submodule, bump the parent, then push submodule **then**
   parent, or the parent points at a commit the remote does not have. Prefer explicit paths in
   `git add` — other jobs leave unrelated files modified. Details in `GIT_SETUP.md`.
   (The old version of this rule named `/Users/sabinagodar/Agentic_Trading` and a stale `index.lock`;
   that is the pre-move MacBook Air setup, and that path is outside the access boundary set in
   `autonomous_Stock/AI_ACCESS_POLICY.md` anyway — never touch it.)
5. Computer use (desktop control): Claude may **click and type**. The user granted typing on
   2026-11-04; the earlier "click only, no typing" line was Claude's own note from the MacBook Air
   setup, not a rule the user set. Two caveats that are not permissions: *availability* is separate
   (some sessions have no computer-use tool at all — check before promising it), and for a long or
   locked piece of text (a scheduled-task prompt, a rules doc) prefer the clipboard or a handed-over
   command over typing it out, because a single mistyped character there is hard to spot afterwards.

## Scheduled tasks (cloud, on the user's claude.ai account; they need the Mac on + Claude app open)

| Task | ID | Notes |
|---|---|---|
| S3 Top 20 — monthly picks (paper + live $250 ticket) | trig_01PjHvF9websBbM51BgMvaqo | Last NYSE trading day, 3:15pm CT + retries to ~9:15pm CT. Tied to the MacBook Air until re-linked to the Pro. |
| S3 Top 20 — monthly paper fill | trig_01FvJ84hkrueD8WH6PVyRmYC | Days 2-9, ~6am/~8pm CT |
| Missed-run catch-up watchdog (all scheduled tasks) | trig_015Dt5P6PpfMEWeeKxqN1KbN | Cloud-only, every 2h 7am-9pm CT. A missed run (Mac offline) switches a task OFF (`suspension_reason: device_absent`). Watchdog tries to re-enable + fire; unattended runs are usually blocked from that, so it posts "ACTION NEEDED: <task>" → user says "re-enable and run <task>" in a chat. Leaves user-disabled tasks alone. |
| Robinhood Trade Journal Sync | trig_01W3YeaJr8yV3spbYjpSLMUd | Weekdays **3:30pm CT** → Supabase `trades`. Audited and repaired 2026-12-11: the cron had no `CRON_TZ`, so it was really 20:30 UTC = **2:30pm CT in winter, half an hour before the close** (3:30pm only during CDT). Now `CRON_TZ=America/Chicago 30 15 * * 1-5`. Window widened `week`→`month` (a >7-day suspension used to lose those trades for good; the existing dedupe makes overlap free), dedupe now tolerates the API's rounding, `return_pct` is pinned to a fraction, and an empty pull reports the journal's last close and its age instead of a bare "nothing new". **It was never dead** — it ran every weekday; the account simply had no closed option trade after 2026-09-23, confirmed by reconciling all 88 Robinhood option trades against the journal (zero missing). **Runs on Robinhood's official MCP**, so it is unaffected by the 2026-12-11 Unusual Whales ToS finding — see "How this tree reaches Robinhood" above. |
| Supabase keep-alive ping | trig_01REnSWVHo13wMZBridLwaSv | every 3 days |
| ma200 daily fetch + reconcile | trig_01WbmahrEWKz2Hjg2mrnx5U4 | ma200 is paused (`PAUSE_MA200`); candidate to disable |
| Momentum Top 3 — monthly picks | trig_01CzvVot9ykbuWLmNXRYJpZR | **NOT cancelled — this row said so until 2026-11-08 and was a month stale.** Re-enabled 2026-10-06 as a notification-only paper signal (user decision, logged in `momentum_top3_forward_test.md`). Fires after the close on the LAST trading day of the month. **It does the real work:** refreshes the universe + bars via the Robinhood MCP, runs `momentum_top3_picker.py`, writes the paper ledger. The Mac only POSTS what this produces (`top3_discord_push.py`). |
| Momentum Top 3 — paper fill + scorecard | trig_01DymfRBDNkXxdufBoxeCLiK | Monthly, early in the month. Writes `compare_<date>.md` + the marks. |
| Stock notifications relay + Mac health check | trig_01PoxxrwNwLGjGyz8mdjU6a2 | Frequent. The only short-cycle task of the five that require a computer — so its next-run time is the fastest way to tell whether a re-bind took. |

**Silent-failure mode worth knowing (2026-11-08):** for Momentum Top 3 the cloud task is the picker and the Mac is only the postman. If that task is disabled, suspended or bound to an absent Mac, no `picks_<date>.md` is ever written — and the Mac's daemon keeps running, finds nothing new, posts nothing and exits 0. Nothing alarms. S3 has a month-end guard for exactly this (`autonomous_Stock/sql/2026-11-04_s3_picks_missing_alarm.sql`); Top 3 has none yet. Last picks: 2026-10-30. Next due: the last trading day of November.

Use the list/update scheduled-task tools to check state; IDs above may go stale. **But they do not
work from an `Automation` session** (verified 2026-11-08): the cloud tasks belong to the Claude app
running under the owner's own login, `/Users/Automation/.claude/scheduled-tasks/` does not exist, so
`list_scheduled_tasks` returns empty and `list_task_runs` says "not found" for a valid `trig_` ID.
An empty list here is NOT evidence a task is gone or unbound. Check it in the desktop app, or in a
conversation in that app. See `autonomous_Stock/MOVE_TO_PRO.md` §6.

## Local daemons (launchd; autonomous_Stock ones move to the MacBook Pro)

- `com.autonomousstock.momentumv2` → `autonomous_Stock/scripts/run_momentum_v2.sh` (~every 3h +
  3:45/4:45pm CT weekdays). Also runs `s3_discord_push.py`, which posts new S3 order tickets to
  Discord #agentic_gent (Claude's sandboxes can't reach Discord).
- UW_agentic_claude jobs (heartbeat, trail check, status bot) — see its `SETUP.md`.
- `com.machine.heartbeat` → `autonomous_Stock/scripts/mac_health.py` (every 5 min, `RunAtLoad`).
  Stamps `stock.mac_heartbeat` in Supabase with a machine-health snapshot (uptime, how many of
  the nine launchd jobs are loaded, any non-zero last exits, quiet job logs, disk, load, power).
  **It sends nothing.** The morning notification is produced in the cloud — see below.

## Daily 7am CT machine-health card (added 2026-11-18, owner's standing request)

One Discord card every morning at 7:00am CT saying whether this Mac and its jobs are up, "or if
this computer is down". The down half is why the design is split:

| Piece | Where | When |
|---|---|---|
| `scripts/mac_health.py` | the Mac (`com.machine.heartbeat`) | every 5 min — leaves a timestamp, sends nothing |
| `stock.mac_health_card()` | Supabase, pg_cron job `mac-health-7am` | 7:00am CT — reads the heartbeat's AGE and posts the card |

A job on the Mac cannot report that the Mac is down; it dies with it and the only symptom is an
absence. So the judge lives in the cloud. 🟢 up (heartbeat ≤20 min), 🟡 late (≤2 h), 🔴 DOWN
(>2 h, or never seen). Problems the Mac found are listed under "Needs a look"; a clean machine
says "Nothing needs your attention."

pg_cron fires hourly across 11–15 UTC and the function gates on the America/Chicago hour, so it
is DST-proof; a per-day dedupe key makes the other four invocations no-ops. Definition and full
rationale: `autonomous_Stock/sql/2026-11-18_mac_health_daily_card.sql`. To watch a different Mac,
update the `mac_health_host` row in `stock.config` — no function edit.

## Common requests

- "S3 Top 20: status" / "run picks now" (on demand: fire the picks scheduled task) / "done" / "12-month review" → `autonomous_Stock/HANDOFF.md`.
- Any scheduled task can be run on demand with the fire-scheduled-task tool; IDs in the table above.
- "commit and push" → `GIT_SETUP.md` (commit in submodules, bump parent, give user one push command).
