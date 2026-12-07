# Halcyon Pain Management — Meta Ads calls report

Client-facing report for **Halcyon Pain Management**, covering **both** ad accounts:

| Account | ID | What it runs |
|---|---|---|
| Pallavi Halcyon | `1999324147481098` | Call ads + website-lead campaigns |
| Pallavi Kiran | `694358492762548` | Call ads only |

Live: https://lenkasacademy-pixel.github.io/halcyon-reports/

A single self-contained `index.html` with a **month tab bar** (August /
September / October / November). Figures are baked into the `DAILY_AUG` /
`DAILY_SEP` / `DAILY_OCT` / `DAILY_NOV` arrays and the `MONTHS` object near the
bottom of the file — nothing calls the network.

**Scope: four tabs, all complete months.** August, September, October and
November 2026, each 1st to last day. **The page opens on November**, the newest
tab, not on August — `let M=MONTHS.nov` plus `aria-selected="true"` on
`#tab-nov`. When you add a month, move both.

**There is no part-day anywhere.** Meta keeps revising the most recent ~48h and
the live part-day moves between calls minutes apart, so an unsettled day is never
allowed to set a headline. Nothing is unsettled here: the last day either account
spent on was **5 November**, and 1–6 December was checked and is ₹0 on both. The
range under each tab name is read off that month's own `DAILY_*` rows at load, so
it cannot drift from them.

## What it shows

- Amount spent, phone calls placed, blended cost per call, reach.
- A three-panel day-wise chart on one shared calendar: daily spend stacked by
  account (with the website-lead spend split out), calls placed stacked by
  account, and cost per call against that period's average. One hover reads all three.
- A two-up comparison card carrying each tab's headline finding. August is the
  only within-month split (1–9 vs 10–31); the later tabs compare against the
  month before.
- A **call-quality funnel**: placed → 20s+ → 60s+, with each step's share of
  placed calls and its true cost.
- Per-campaign totals for the call campaigns and, separately, the website-lead
  campaigns and (November onward) the messaging campaigns. Three tables, three
  result types, never summed together.
- Calls and cost per call by age band, both accounts combined.
- The full day-by-day table for the selected month.

## Snapshot

Frozen **7 Dec 2026, 8:45 am IST**, data window **1 August – 30 November 2026**.

> **The client has been dark for 31 days.** Last spend on either account:
> 5 November. 1–6 December checked on the day of this snapshot: ₹0 on both
> accounts. Nothing in the data explains the stop — no spend cap hit, no campaign
> left running at ₹0 delivery. That is a question for the clinic.
>
> **A third result type appeared in November.** `Halcyon | ABO | WhatsApp |
> 6 numbers | 700 each | Telangana regions` ran 4–5 Nov: ₹4,160.90 for **56
> messaging conversations started** at ₹74.30 each. It is neither a phone call
> nor a website lead, so it is counted on its own — see "Three result types"
> below. It is also the only thing in November that looks like a good buy.
>
> **A campaign was renamed underneath us.** `Halcyon | Call 8585072072 | TS only |
> All days` (`120255796887700348`) now reads `Halcyon | Call 094906 31010 | TS only
> | All days`. Same campaign object, same id, same history — confirmed by its
> 28 Sep spend lining up with the published row to the paisa. It is **relabelled
> in place** in `MONTHS.sep.campCalls`, never added as a new row.
>
> **September is now complete (1–30).** Days 1–27 are unchanged from the previous
> cut. The 28th settled upward by ₹21.14 on Pallavi Halcyon (₹8,421.70 →
> ₹8,442.84), calls unchanged at 64. 29–30 Sep are new and are the first two full
> days of the restructured account.

| | August | September | October | November |
|---|---|---|---|---|
| Days | 1–31 | 1–30 | 1–31 | 1–30 |
| Spent | ₹3,62,046.60 | ₹3,27,210.50 | ₹1,68,508.95 | ₹10,594.70 |
| Calls placed | 5,144 | 4,535 | 1,834 | 60 |
| Cost per call | **₹59.99** | **₹69.13** | **₹69.45** | **₹87.42** |
| Lasted 20s+ | 1,448 (28.1%) · ₹213.12 | 1,328 (29.3%) · ₹236.07 | 442 (24.1%) · ₹288.15 | 17 (28.3%) · ₹308.54 |
| Lasted 60s+ | 608 (11.8%) · ₹507.57 | 548 (12.1%) · ₹572.08 | 172 (9.4%) · ₹740.49 | 6 (10.0%) · ₹874.20 |
| Website leads | ₹53,443.78 / 332 | ₹13,712.53 / 67 | ₹41,144.86 / 226 | ₹1,188.62 / 13 |
| WhatsApp chats | — | — | — | ₹4,160.90 / 56 |
| Pallavi Halcyon | ₹2,18,901.90 / 3,063 / ₹54.02 | ₹1,15,914.55 / 1,967 / ₹58.91 | ₹1,15,623.01 / 1,740 / ₹66.45 | ₹5,245.18 / 60 / ₹87.42 |
| Pallavi Kiran | ₹1,43,144.70 / 2,081 / ₹68.79 | ₹1,97,583.42 / 2,568 / ₹76.94 | ₹11,741.08 / 94 / ₹124.91 | ₹0 |

(September, October and November account rows are **call spend only**; the
website-lead and WhatsApp spend sits outside them. August's Pallavi Halcyon row is
total spend, its cost per call call-only — that inconsistency is in the August
figures as published.)

Previous cut (1–28 Sep, published 29 Sep): ₹3,04,514.33 · 4,256 calls · ₹69.65.

All figures are **ex-GST** (Meta bills 18% GST on top in India). Unlike
`o2-reports`, this page does not show a GST-inclusive billed total — if the
client asks for one, add it, don't silently change the per-call numbers.

### Reconciliation at this cut

Campaign sums equal each account's own `level: "ad_account"` daily spend
**exactly, on every day of all four months**, both accounts. Impressions likewise.

One discrepancy is **inside Meta** and is not a dropped campaign. On the oldest
days, Meta's whole-month `results` figure runs a few calls ahead of the sum of its
own `time_increment: "1"` rows:

| September campaign | month window | sum of daily rows |
|---|---|---|
| `ad set level 3 camp` | 1,102 | 1,099 |
| `new 3 ads 8585` | 271 | 270 |

4 calls on 4,535, or 0.09%. Spend and impressions match to the paisa on both.
October and November show no drift at all — it reads like attribution still
settling on the oldest days.

**The page uses the daily sum everywhere it can**, so the headline, the charts,
the campaign table and the day-table foot all agree at 4,535. The one exception is
the **age table**, which has no per-day equivalent and so comes from the month
window; its foot therefore reads 4,538 on the September tab. This is stated in the
page footer. If you refresh and the drift has grown, say so in the PR rather than
quietly republishing.

## The findings

**August.** Cost per call rose **61%** on 10 August: ₹44.82 (2,310 calls on
₹1,03,528) for 1–9 Aug, ₹72.36 (2,834 calls on ₹2,05,075) for 10–31 Aug. Two
causes, both real: ₹53,444 moved to website-lead campaigns, and
`Halcyon | Calls — Age 35+ | FB only | CBO` (`120254451805720348`) stopped after
8 Aug after returning **410 calls at ₹19.60**. That campaign has still not
restarted — ₹0.00 in September, October and November.

**September (1–30).** ₹69.13 a call, 15% above August. Call spend was almost
identical to August (₹3,13,498 vs ₹3,08,603) and bought **609 fewer calls**.
`ad set level 3 camp` was the standout at **₹45.89** across 1,099 calls; the
archived `4 Numbers` campaign did 469 calls at ₹67.68. Pallavi Kiran took 63% of
the call budget for 57% of the calls (₹76.94 against Pallavi Halcyon's ₹58.91)
and stopped on the 28th. The last three days — the restructured account — were
the cheapest run of the month at **₹62.04**, with the 29th the best single day in
September at ₹55.18.

**October (1–31) — the one thing to act on.**
`Halcyon | ABO | Calls | 7788 + 7272 + 9490 | 600 each` (`120255979446760348`)
delivered **525 calls at ₹37.11** on ₹19,483 across nine days of delivery: 15% of
the month's call budget producing 29% of its calls, and the cheapest call on this
page since August's Age 35+ campaign. The four per-number "All days" campaigns
carrying the rest of the budget ran at ₹59.68, ₹68.95, ₹94.80 and ₹96.81. The
difference is **structure, not creative** — one ad set per number inside one
₹600 budget, instead of one campaign per number on its own budget. **It was
switched off on the 24th and has not run since.** Recommend restarting it.

October also ran as three bursts (1–16, 21–24, 29–31) with the whole client dark
17–20 and 25–28, and website-lead spend nearly tripled to **₹41,145, 24% of the
month**, for 226 leads at ₹182.06.

**November (1–30).** Five days of delivery, then nothing. Only the three
`Daily 500` per-number call campaigns ran (1–4 Nov), at **₹87.42** a call — 26%
dearer than October and the most expensive calls in this report. The ₹19,483 ABO
campaign did not run; neither did any "All days" campaign. The one experiment
worth finishing is the WhatsApp campaign: **₹74.30 a started conversation**
against ₹87.42 for a dialler tap that may last two seconds.

**The minute-long call keeps getting dearer, at every single cut:** ₹507.57
(Aug) → ₹572.08 (Sep) → ₹740.49 (Oct) → ₹874.20 (Nov). The 60-second share moved
with it — 11.8%, 12.1%, 9.4%, 10.0%. October's drop is the real one; November's
60 calls carry no weight.

## 20s and 60s calls are derived, not reported

There is **no count field** for call duration. Meta returns only an average cost
per connect, so each figure is:

    calls20s = spend / cost_per_action_type:click_to_call_native_20s_call_connect
    calls60s = spend / cost_per_action_type:click_to_call_native_60s_call_connect

**Every division must land on a whole number** — that is the check that the
derivation is sound. Assert it; if one does not, something is wrong. (Confirmed
for all 39 campaign-periods in the current data.) Same method as `o2-reports`.

A day with spend but no `click_to_call_native_60s_*` key genuinely had zero
60-second calls — record 0, do not treat the missing key as an error.

These are derived **per campaign per period**, which is why they appear in the
funnel and the campaign table but not in the day table. Daily duration figures
are possible but need one `cost_per_action_type` pull per account per month with
`time_increment` — large responses, so expect them to spill to a file.

Watch the quality/price trade: `Halcyon | Calls — Age 35+ | FB only | CBO` has
by far the cheapest placed calls (₹19.60) **and** the cheapest 20s calls
(₹91.32), but the worst 60s rate of any campaign (3.4%) — its calls skew short,
so the headline number flatters it. In September, `7788- call ads-new` is the
one to watch: 132 calls, only 8 past 60 seconds, at ₹1,825 each. In October the
two dearest on both measures are the same campaigns —
`Call 7272897897 | All days` (₹96.81 a call, ₹897.97 a minute-long one) and
`Call 7788091092 | All days` (₹94.80 / ₹847.05). October's cheap ABO campaign is
**not** a short-call campaign: ₹695.81 a minute-long call is mid-table and its
21.5% 20-second rate is only a little under the month, so unlike the August
Age 35+ case its ₹37.11 headline is not flattering it.

## Three result types — do not merge them

**1. Call campaigns** report `results` with indicator
`actions:click_to_call_native_call_placed` ("Phone calls placed"). There is no
queryable `calls` field — `ads_get_field_context` returns `calls`,
`call_confirm` and `click_to_call_*` as unknown. Same trap as `o2-reports`.

**2. Website-lead campaigns** (Pallavi Halcyon only, from 10 Aug) each optimise
for a *different* event, so their counts are **not one comparable number**:

| Campaign | Event |
|---|---|
| `Halcyon \| LP 8585 \| Website Leads` | `HContacted` |
| `Halcyon \| LP 7788 \| Website Leads` | `HContacted` |
| `Halcyon \| LP 8585 \| Website Leads \| 7788` | `HEnquiry` |
| `Halcyon \| LP 8585 \| Website Leads \| TEST - Copy` | `offsite_conversion.fb_pixel_lead` |
| `Halcyon \| Enquiry LP \| Contact-good lead \| Mon–Sat 9–5` | `offsite_conversion.custom.1564834054962652` |
| `Halcyon \| Enquiry LP \| Contact-good lead \| Daily 1000` | `offsite_conversion.custom.1564834054962652` |

**3. Messaging campaigns** (new in November). `Halcyon | ABO | WhatsApp |
6 numbers | 700 each | Telangana regions` reports `results` with indicator
`actions:onsite_conversion.messaging_conversation_started_7d`. A started chat is
a third thing again: not a dialler tap, not a pixel event on a landing page.

The page names the event on every row and keeps **both** the website-lead and the
messaging spend out of cost per call. Blending website-lead spend into August
reads ₹70.38 instead of ₹59.99 — don't. The messaging campaign lives in
`MONTHS.<m>.campMsg` / `msgSpend` / `msgConvos` and its own table; never fold it
into `campWeb` / `webSpend` / `webLeads` just because both are "not calls".

## Refreshing

`DAILY_*` rows are
`[day, a1CallSpend, a1Calls, a1WebSpend, a1WebLeads, a2CallSpend, a2Calls, impressions, reachSum, linkClicks, msgSpend?, msgConvos?]`
where `a1` = Pallavi Halcyon, `a2` = Pallavi Kiran. `day` is the day of month.

**Indexes 10 and 11 are optional** and appear only on months that ran a messaging
campaign (November onward). Every reader guards with `(r[10]||0)` / `(r[11]||0)`,
so August–October rows stay ten long and do not need rewriting. The four readers
are `spendMax`, the spend-panel `stack(...)` call, `showTip()` and the day-table
body/foot in `renderTables()` — if you add an index, grep for all four.

The two WhatsApp columns in the day table carry `class="msg-col"` and are hidden
by a `no-msg` class that `renderTables()` toggles on `#day-table`; the messaging
section itself is `#msg-section`, hidden when `M.campMsg` is empty.

Everything else a tab shows — headline totals, narrative copy, campaign tables,
age rows — lives in the `MONTHS` object keyed `aug` / `sep` / `oct` / `nov`.
**To add a month, add a `DAILY_*` array and a `MONTHS` entry, then add one
`<button class="tab">` with a matching `data-month`** — and move the default
(`let M=MONTHS.<newest>` and `aria-selected="true"`) onto it. Nothing else is
month-specific.

**Every total on a tab must agree.** Before publishing, load the page and check
that the day-table foot equals `spend` / `calls` / `callSpend` / `webSpend` /
`webLeads` / `msgSpend` / `msgConvos`, and that `campCalls` sums to `callSpend`,
`calls`, `calls20`, `calls60`. The age table is the one allowed exception — see
"Reconciliation at this cut".

Pull with Meta MCP `ads_get_ad_entities`, `level: "campaign"`,
`time_increment: "1"`, one call per account.

- **Include ARCHIVED and DELETED campaigns in the listing.** An unfiltered
  campaign listing silently omits them. On 28 Sep this made ₹31,740.53 of Pallavi
  Kiran spend look like a Meta data gap for six days; it was an archived campaign.
  Filter `effective_status IN ["ACTIVE","PAUSED","ARCHIVED","DELETED",...]`.
- **Watch the 200-row cap on daily pulls.** 11 campaigns × 28 days returned
  exactly 200 rows and dropped the last campaigns. Split the `object_ids` so
  each call stays under 200 campaign-days, and check every id came back.
- **List all campaigns for the window first, every single refresh.** On the
  20 Sep pull, `New Leads Campaign – Copy` had appeared on Pallavi Kiran and was
  spending ₹1,318–₹2,346 a day; fetching only the known `object_ids` left the
  campaign sums ₹3,664.41 short of the account's own daily total. The account
  reconciliation is what caught it — it is not optional.
- **Fetch by `object_ids`, not by listing all campaigns.** Pallavi Halcyon has
  ~30 campaigns and Pallavi Kiran ~80; Meta returns a row for every campaign ×
  every day, almost all empty, which blows past the row cap and silently drops
  campaigns. Query the month at campaign level first to find which campaigns
  actually spent, then re-fetch only those ids with `time_increment`.
- The daily response for 5 campaigns × 31 days already exceeds the tool's output
  limit and gets spilled to a file — parse it with `jq`/python, don't try to read
  it inline.
- **Always reconcile.** Pull `level: "ad_account"` with `time_increment: "1"` for
  the same range and assert the campaign sums equal the account's own daily spend
  *and* impressions for every day. On the August pull both accounts matched to
  the rupee on all 31 days — that check is what proves no campaign was missed. It
  also earns its keep: on the September pull it flagged a ₹28.35 gap on the part-day
  that turned out to be Meta still settling, not a dropped campaign.
- Age figures come from a separate call with `breakdowns: ["age"]` (no
  `time_increment`). Assert each campaign's age rows sum to its month total.
  A few rupees and a call or two land in an `Unknown` band and are omitted from
  the age table (₹3.55 / 1 call in September, ₹0.74 in October). Because this
  pull has no daily equivalent, the age table is the only place on the page built
  from Meta's month window rather than from summed daily rows — which is why its
  call total can sit a few above the headline.
- `reachSum` is the sum of each day's reach and double-counts people across days.
  Meta's de-duplicated August reach was 11,39,310 (Pallavi Halcyon, frequency
  2.68) and 6,12,279 (Pallavi Kiran, frequency 3.25). Full months since:
  September 8,00,412 (2.44) and 8,37,451 (3.09); October 8,55,599 (2.34) and
  90,931 (1.46); November 82,250 (1.40) and 0. Those come from a call *without*
  `time_increment` and are quoted in the Reach tile only.
- The `reachSum` column is **each account's own daily reach, added together** —
  two numbers, not a sum over campaigns. September days 1–10 were originally
  built from campaign-level reach, which double-counts within an account and ran
  5–9k a day high; they were rebuilt from the account pull on 18 Sep so the
  column means one thing down its whole length.
- Recent days keep settling for ~48h; re-pull the whole month rather than
  appending.
- `campCalls` rows are
  `[name, account(1|2), daysLive, spend, callsPlaced, calls20s, calls60s]`. The
  account flag drives the colour dot — keep it correct when adding rows, and keep
  each month's `calls20` / `calls60` totals equal to the sum of its rows.
- **A campaign can be renamed at Meta underneath you.** `120255796887700348` went
  from `... Call 8585072072 ...` to `... Call 094906 31010 ...` between the
  September and December cuts. The tell is that the id, the history and the
  per-day spend all still line up. **Rename in place** in `campCalls`; do not
  append it as a new campaign, or the September tab will look as though an old
  line died and a new one appeared on the same day.
- **Zero-spend campaigns can still carry results.** `Halcyon | LP 8585 | Website
  Leads` reports 4 HContacted conversions in September on ₹0 — a lagging pixel
  event from its August run. Three WhatsApp conversations land on 6 Nov the same
  way. These belong in the day rows and in the campaign table at ₹0, or the
  counts will not add up. An `amount_spent > 0` filter hides them, so list the
  month once without it and look for `results` on ₹0 rows.
## Mobile

The page is built to work at 320–430px, and there are a few rules to keep:

- **Tables pin their first column.** Under 760px the campaign/day name is
  `position: sticky; left: 0` inside the `.t-scroll` container, so it stays put
  while the numbers swipe under it. A `.swipe` hint sits above each table.
- **Inline percentages hide under 760px** (`.pct`). Without that, a numeric
  column ends up permanently parked under the pinned name column and its leading
  digits get cut — it reads like a data bug.
- **Charts narrow their own gutter.** `PAD_L` drops 54 → 38 and spend ticks
  switch to `₹20k` form when the plot is under 520px, or the y-axis labels eat
  the plot.
- **Day labels step from day 1** (`(day-1) % every === 0`), never "first + last +
  every Nth" — that older rule printed 30 and 31 on top of each other.
- The cost-per-call average moves from a label over the line into the panel
  title (`#cpc-unit`) when narrow.
- KPI tiles are 2-up down to 360px, 1-up below.

- **`<meta name="viewport">` must stay on line 1.** Without it mobile Safari
  renders at a 980px virtual viewport and scales the whole page down, so every
  media query above is dead and the page looks like the desktop layout shrunk.
  The Artifact wrapper injects its own viewport tag, so the artifact copy hides
  this bug — only the GitHub Pages copy shows it. A duplicate tag in the artifact
  is harmless; both carry the same directive.

Verify changes at phone width by loading the page in a 390px-wide `<iframe>` —
resizing the browser window does not reliably change the viewport. **Note the
iframe does not reproduce the mobile virtual viewport**, so it cannot catch a
missing viewport meta; check that tag separately, or open the real URL on a
phone.

- The file is deliberately **pure ASCII**: the rupee sign is `&#8377;` in markup
  and `\u20B9` in script (via the `RS` constant), dashes are entities/escapes. It
  renders correctly even when served without a charset header. Keep it that way.
- Update the snapshot date in the masthead and in this README.
