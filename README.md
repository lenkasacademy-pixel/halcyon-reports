# Halcyon Pain Management — Meta Ads calls report

Client-facing report for **Halcyon Pain Management**, covering **both** ad accounts:

| Account | ID | What it runs |
|---|---|---|
| Pallavi Halcyon | `1999324147481098` | Call ads + website-lead campaigns |
| Pallavi Kiran | `694358492762548` | Call ads only |

Live: https://lenkasacademy-pixel.github.io/halcyon-reports/

A single self-contained `index.html` with a **month tab bar** (August / September /
October). Figures are baked into the `DAILY_AUG` / `DAILY_SEP` / `DAILY_OCT` arrays
and the `MONTHS` object near the bottom of the file — nothing calls the network.

**Scope: three tabs**, all closed and fully settled — August 2026 (1–31),
September 2026 (1–30) and October 2026 (1–31). A month is only added once it has
stopped moving: Meta keeps revising the most recent ~48h, and a live part-day shifts
between calls minutes apart, which would read as a collapse in spend that is not real.
The range under each tab name is read off that month's own `DAILY_*` rows at load, so
it cannot drift from them. **The default tab is whichever one the markup marks
`aria-selected="true"`** — currently October; the active month is no longer also
hard-coded in the script.

## What it shows

- Amount spent, phone calls placed, blended cost per call, reach.
- A three-panel day-wise chart on one shared calendar: daily spend stacked by
  account (with the website-lead spend split out), calls placed stacked by
  account, and cost per call against that period's average. One hover reads all three.
- A two-up comparison card carrying each tab's headline finding (August's
  1–9 vs 10–31 split; September against the August average).
- A **call-quality funnel**: placed → 20s+ → 60s+, with each step's share of
  placed calls and its true cost.
- Per-campaign totals for the call campaigns and, separately, the website-lead
  campaigns.
- Calls and cost per call by age band, both accounts combined.
- The full day-by-day table for the selected month.

## Snapshot

Frozen **8 Dec 2026, 11:05 am IST**. Three tabs: **August (1-31)**, **September (1-30)**
and **October (1-31)**, all closed and fully settled. October opens by default.

| | August | September | **October** |
|---|---|---|---|
| Spent | ₹3,62,046.60 | ₹3,27,210.50 | **₹1,68,508.95** |
| Calls placed | 5,144 | 4,539 | **1,834** |
| Cost per call | **₹59.99** | **₹69.07** | **₹69.45** |
| Lasted 20s+ | 1,448 (28.1%) · ₹213.12 | 1,328 (29.3%) · ₹236.07 | 442 (24.1%) · ₹288.15 |
| Lasted 60s+ | 608 (11.8%) · ₹507.57 | 548 (12.1%) · ₹572.08 | 172 (9.4%) · ₹740.49 |
| Website-lead spend | ₹53,443.78 / 332 | ₹13,712.53 / 67 | ₹41,144.86 / 226 |

All figures ex-GST. Per-call figures are call-campaign spend only.

### September is now closed

The previous cut stopped at the 28th and held the 29th out as a live part-day. Three
days moved; **days 1-27 are identical to what was published**:

| day | was | now |
|---|---|---|
| 28 Sep | ₹8,421.70 | ₹8,442.84 — Meta settled it up ₹21.14 |
| 29 Sep | part-day, excluded | ₹11,858.31 · 167 calls |
| 30 Sep | not in the data | ₹10,816.72 · 116 calls |

**Pallavi Kiran spent nothing after 27 September** and has spent nothing since 9 October.
From 10 October this is a one-account report.

### October: a rename hid a 2.5x rise in cost per call

**This is the finding of the refresh.** On **6 October at 10:13-10:14 am** the campaign
`Halcyon | Call 8585072072 | TS only | All days` was renamed
`Halcyon | Call 094906 31010 | TS only | All days` **and all six of its ads had their
creative replaced in the same minute** - each went Pending Process -> Pending Review ->
Active, which a pure rename never triggers. Two days later its ad set was renamed
`8585 | Hyderabad 30km` -> `9490 | Kukatpally-Chandanagar-Moosapet` and its targeting cut
from a 30 km radius to three 3-4 km pockets.

Meta keeps all of that on **one campaign id**. Reported as one row it reads ₹68.95 a call.
Split at the swap:

| | spend | calls | each | 20s+ | 60s+ |
|---|---|---|---|---|---|
| 1-5 Oct — **8585072072** | ₹8,362.02 | 204 | **₹40.99** | 54 | 17 |
| 6-31 Oct — **094906 31010** | ₹17,216.73 | 167 | **₹103.09** | 35 | 19 |

The old number was the cheapest line on the account all month. The page carries the two
eras as separate `campCalls` rows for exactly this reason - the same rule `elixir-reports`
uses for a creative swap on one ad id. **Whether the number changed for a business reason
is a question for the client; on the advertising alone it cost 2.5x per call.**

The month still landed flat at ₹69.45 because `Halcyon | ABO | Calls | 7788 + 7272 + 9490`
ran 9-16 October and delivered **525 calls at ₹37.11**, the month's cheapest, absorbing it.

### October is the worst month here for call quality

24.1% of calls held twenty seconds (September 29.3%, August 28.1%) and only **9.4% held a
minute** - the first time under ten. The 20-second call went ₹236.07 -> ₹288.15 and the
minute-long call ₹572.08 -> ₹740.49, while cost per call placed barely moved. The cheap ABO
campaign is part of the reason: 525 calls at ₹37.11, but only 21.5% reached 20s and 5.3%
reached a minute (₹695.81 each). **Same trade as August's Age 35+ campaign: the cheapest
placed calls are not the ones that last.**

### Age inverted between the two months

| band | Sep each | Oct each |
|---|---|---|
| 18-24 | **₹55.56** (cheapest) | **₹100.43** (dearest) |
| 25-34 | ₹63.03 | ₹69.47 |
| 35-44 | ₹74.70 | ₹68.84 |
| 45-54 | ₹74.29 | ₹73.64 |
| 55-64 | ₹78.38 | ₹70.80 |
| 65+ | ₹59.83 | **₹58.07** (cheapest) |

October's 18-24 volume is thin (22 calls, all from Pallavi Kiran's four days), so read it
as a small sample rather than a collapse.

## November is NOT on this page, and here is why

Pallavi Halcyon spent ₹10,594.70 across **1-5 November** and has spent nothing since.
₹4,160.90 of that - **39% of the month** - is
`Halcyon | ABO | WhatsApp | 6 numbers | 700 each | Telangana regions`, which reports
**56 WhatsApp conversations started**, a *third* result type alongside calls and website
leads.

The `DAILY_*` row shape is
`[day, a1CallSpend, a1Calls, a1WebSpend, a1WebLeads, a2CallSpend, a2Calls, impressions, reachSum, linkClicks]`.
**It has no column for messaging.** Adding November would mean either

- dropping ₹4,160.90 out of the day rows, which breaks the rule that campaign rows equal
  the account's own daily total on every day, or
- filing messaging spend under `a1WebSpend`, which would silently blend WhatsApp
  conversations into the website-lead count - the exact merge the "two result types" rule
  below forbids, now with three types.

Extending the row shape and the renderer is a change to the page's data contract and a
design decision, **so this refresh did not make it**. November is also a part-month: the
account may spend again. Add the two columns (or a third stacked series) and November
drops straight in - all its figures are in this README's history above.

## The findings

Cost per call rose **61%** on 10 August: ₹44.82 (2,310 calls on ₹1,03,528) for
1-9 Aug, ₹72.36 (2,834 calls on ₹2,05,075) for 10-31 Aug. Two causes, both real:

1. ₹53,444 - 34% of the Pallavi Halcyon budget from the 10th - moved to
   website-lead campaigns, which do not produce calls.
2. `Halcyon | Calls - Age 35+ | FB only | CBO` (`120254451805720348`) stopped
   after 8 Aug. It returned **410 calls at ₹19.60**, the month's best by a wide
   margin, on ~₹1,000/day. **Still ₹0.00 in September and October** - three months
   now. It remains the single clearest thing to try again.

## 20s and 60s calls are derived, not reported

There is **no count field** for call duration. Meta returns only an average cost
per connect, so each figure is:

    calls20s = spend / cost_per_action_type:click_to_call_native_20s_call_connect
    calls60s = spend / cost_per_action_type:click_to_call_native_60s_call_connect

**Every division must land on a whole number** — that is the check that the
derivation is sound. Assert it; if one does not, something is wrong. (Confirmed
for all 15 campaign-periods in the current data.) Same method as `o2-reports`.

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
one to watch: 132 calls, only 8 past 60 seconds, at ₹1,825 each.

## Two result types — do not merge them

**Call campaigns** report `results` with indicator
`actions:click_to_call_native_call_placed` ("Phone calls placed"). There is no
queryable `calls` field — `ads_get_field_context` returns `calls`,
`call_confirm` and `click_to_call_*` as unknown. Same trap as `o2-reports`.

**Website-lead campaigns** (Pallavi Halcyon only, from 10 Aug) each optimise for
a *different* pixel event, so their counts are **not one comparable number**:

| Campaign | Event |
|---|---|
| `Halcyon \| LP 8585 \| Website Leads` | `HContacted` |
| `Halcyon \| LP 7788 \| Website Leads` | `HContacted` |
| `Halcyon \| LP 8585 \| Website Leads \| 7788` | `HEnquiry` |
| `Halcyon \| LP 8585 \| Website Leads \| TEST - Copy` | `offsite_conversion.fb_pixel_lead` |

The page names the event on every row and keeps this spend **out of cost per
call**. Blending it in reads ₹70.38 and overstates what a call costs — don't.

## Refreshing

`DAILY_AUG` / `DAILY_SEP` rows are
`[day, a1CallSpend, a1Calls, a1WebSpend, a1WebLeads, a2CallSpend, a2Calls, impressions, reachSum, linkClicks]`
where `a1` = Pallavi Halcyon, `a2` = Pallavi Kiran. `day` is the day of month.

Everything else a tab shows — headline totals, narrative copy, campaign tables,
age rows — lives in the `MONTHS` object keyed `aug` / `sep`. **To add a month,
add a `DAILY_*` array and a `MONTHS` entry, then add one `<button class="tab">`
with a matching `data-month`.** Nothing else is month-specific.

Pull with Meta MCP `ads_get_ad_entities`, `level: "campaign"`,
`time_increment: "1"`, one call per account.

- **A campaign rename can hide a creative swap — pull the activity log.** Same trap as
  `elixir-reports`, and it bit this report on 6 October 2026:
  `Halcyon | Call 8585072072` became `Halcyon | Call 094906 31010` on the **same campaign
  id**, and every ad under it had its creative replaced in the same minute. Meta carries
  the whole history forward under the new name, so an unsplit refresh would have shown one
  line at ₹68.95 a call instead of ₹40.99 before and ₹103.09 after. **If a campaign name
  changed, call `ads_account_get_activity_logs` with `object_id` set to that campaign
  before carrying its history forward.** The tell is `Pending Process -> Pending Review ->
  Active` on the ads: a pure rename never triggers review. When the creative changed too,
  split the campaign into two `campCalls` rows at the swap date and label each with the
  number that actually ran. Keep the *old* name on months that ended before the swap —
  September's row is still `8585072072`, because in September that is what it was.

- **Late-attributed calls land on campaigns that spent nothing that day.** A day-level
  pull restricted to the campaigns that *spent* will miss them and the day rows will come
  up short against the campaign totals. On 28 September four calls arrived this way
  (three on `ad set level 3 camp`, one on `new 3 ads 8585`), both long stopped. Query the
  day with **every** campaign that spent anywhere in the month, not just the ones live
  that day, and assert `sum(day rows calls) == sum(campCalls calls)` per account.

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
  ₹1.93 and 1 call land in an `Unknown` band and are omitted from the age table.
- `reachSum` is the sum of each day's reach and double-counts people across days.
  Meta's de-duplicated August reach was 11,39,310 (Pallavi Halcyon, frequency
  2.68) and 6,12,279 (Pallavi Kiran, frequency 3.25); September 1–28 is 7,00,847
  (2.37) and 8,37,451 (3.09) — those come from a call *without* `time_increment`
  and are quoted in the footer only.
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
