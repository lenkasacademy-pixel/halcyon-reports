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

**Scope: four tabs.** August 2026 (1–31), September 2026 (1–30), October 2026
(1–31) and November 2026 (1–6). **Every day shown is settled** — nothing has
been spent on either account since 5 November 2026, so there is no live part-day
in this cut at all. The range under each tab name is read off that month's own
`DAILY_*` rows at load, so it cannot drift from them.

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

Frozen **12 Dec 2026, 8:05 am IST**. Data window **1 Aug – 6 Nov 2026**.
**Both accounts are dark**: Pallavi Kiran has not spent since 9 October and
Pallavi Halcyon not since 5 November.

| | August (1–31) | September (1–30) | October (1–31) | November (1–6) |
|---|---|---|---|---|
| Spent | ₹3,62,046.60 | ₹3,27,210.50 | ₹1,68,508.95 | ₹10,594.70 |
| Calls placed | 5,144 | 4,539 | 1,834 | 60 |
| Cost per call | **₹59.99** | **₹69.07** | **₹69.45** | **₹87.42** |
| Lasted 20s+ | 1,448 (28.1%) · ₹213.12 | 1,328 (29.3%) · ₹236.07 | 442 (24.1%) · ₹288.15 | 17 (28.3%) · ₹308.54 |
| Lasted 60s+ | 608 (11.8%) · ₹507.57 | 548 (12.1%) · ₹572.08 | 172 (9.4%) · ₹740.49 | 6 (10.0%) · ₹874.20 |
| Pallavi Halcyon | ₹2,18,901.90 / 3,063 / ₹54.02 | ₹1,15,914.55 / 1,971 / ₹58.81 | ₹1,15,623.01 / 1,740 / ₹66.45 | ₹5,245.18 / 60 / ₹87.42 |
| Pallavi Kiran | ₹1,43,144.70 / 2,081 / ₹68.79 | ₹1,97,583.42 / 2,568 / ₹76.94 | ₹11,741.08 / 94 / **₹124.91** | — |
| Non-call spend | ₹53,443.78 / 332 | ₹13,712.53 / 67 | ₹41,144.86 / 226 | ₹5,349.52 / 13 + 56 WA |

All call rows are **call spend only**; the non-call row sits outside every
per-call figure. All figures are **ex-GST**. August's Pallavi Halcyon row is
total spend, its cost per call call-only — that inconsistency is in the August
figures as published.

### September closed cheaper than it was published

September was published on the 29th with that day excluded as a part-day
(₹3,04,514.33 · 4,256 calls · ₹69.65 over 1–28). The 29th and 30th have settled
and **they were the two cheapest days of the month** — 283 calls for ₹17,062.70,
**₹60.29 each** — which pulls the month to **₹69.07**. Meta also revised 28 Sep
up by ₹21.14. Pallavi Kiran spent nothing after the 27th.

### October split in two, and the second half was expensive

- **1–16 Oct: ₹60.77 a call** (1,476 calls on ₹89,702.56) — the best stretch
  since early August.
- **17–20 Oct: dark.** No account row at all.
- **22–24 Oct: ₹112.63 a call** (301 calls on ₹33,901.95), almost all of it
  through `Halcyon | ABO | Calls | 7788 + 7272 + 9490 | 600 each` at ~₹13,000/day:
  ₹98.79 on the 22nd, ₹113.85 on the 23rd, **₹148.16 on the 24th**.
- **25–28 Oct: dark.** Then three new per-number `Daily 500` campaigns from the
  29th at ₹68.36 a call.

That ABO campaign is **also the cheapest line of the month over its full run** —
525 calls at ₹37.11 — which is exactly why its last three days read so badly
against it. Worth asking whether the 22–24 ramp was a budget change or a
targeting change.

**October is the first month where call quality fell as well as price**: 24.1%
held 20 seconds (September 29.3%, August 28.1%) and 9.4% held a minute (12.1%,
11.8%). The ABO campaign is the extreme case — cheapest placed call on the
account, but only 28 of its 525 calls (5.3%) reached a minute, at ₹695.81 each.

**Pallavi Kiran is the worst value on the account and has stopped.** Five October
days, 94 calls, ₹11,741.08 — **₹124.91 each**, nearly double Pallavi Halcyon's
₹66.45. ₹10,486.48 of it went through `Calls | ABO | Hyderabad | Ara + Top
Performers` at ₹126.34 a call. Nothing since 9 October.

### November is a stub, and the product changed

Five delivering days. The three per-number `Daily 500` call campaigns ran 1–4 Nov
for **60 calls at ₹87.42** — the worst rate in the report, and getting worse day
by day (₹67.46, ₹91.07, ₹107.09, ₹107.85) — then stopped. On the 4th a brand-new
campaign, `Halcyon | ABO | WhatsApp | 6 numbers | 700 each | Telangana regions`,
started optimising **WhatsApp conversations**: ₹4,160.90 over two days for **56
conversations at ₹74.30**. Nothing has run on either account since 5 November.

## A third result type arrived in November

The page's `DAILY_*` row has one non-call bucket per account
(`a1WebSpend` / `a1WebLeads`). From November that bucket carries **two
incomparable things**: the Enquiry LP website-lead campaign (custom conversion
`offsite_conversion.custom.1564834054962652`) and the new WhatsApp campaign
(`onsite_conversion.messaging_conversation_started_7d`).

The rule in this repo is never to merge result types, so:

- **Spend** for both goes in `a1WebSpend`, because the chart stacks it to make
  each day's total and the day totals must still reconcile against Meta.
- **`a1WebLeads` counts only the comparable custom conversions** (13 in
  November). The 56 WhatsApp conversations appear on their own `campWeb` row with
  their own event name and are in no total.
- Each month may set **`webLabel`** (default `"website leads"`); November sets
  `"non-call"`, which renames the section eyebrow, the chart legend, the day-table
  tooltip and the totals row. It may also set **`webMixed: true`**, which blanks
  the blended cost per result — dividing ₹5,349.52 by 69 mixed results would be a
  number that describes nothing.
- **Cost per call is untouched on every tab.** It still divides call-campaign
  spend only.

## A campaign was renamed between refreshes

`Halcyon | Call 8585072072 | TS only | All days` — published in the September cut
with ₹1,168.72 and 27 calls on 28 Sep — is now called **`Halcyon | Call 094906
31010 | TS only | All days`**. Same campaign id (`120255796887700348`), same 27
calls on the 28th, spend revised to ₹1,172.70. The tell is that the day sum and
the call count still agree to the paisa; only the name moved.

**That leaves two campaigns pointing at the 9490631010 number** (this one, TS
only, and `Halcyon | Call 9490631010 | TS+AP | All days`) and **none at
8585072072**. Either the 8585 line was deliberately dropped or the rename was a
mistake — worth checking with the clinic, because the renamed line is the
cheapest of the four (₹46.62 a call in September, ₹68.95 in October).

## Late-attributed calls on zero-spend days are real

On 28 Sep, two paused campaigns (`ad set level 3 camp` and `new 3 ads 8585`)
booked 3 and 1 calls on no spend. That is why 28 Sep shows **68** calls while the
four per-number campaigns sum to 64 — the campaign table lists campaigns that
spent, the day row counts every call Meta attributed to the day. The same happens
on 17 and 25 October (one call each) and 6 November (three WhatsApp
conversations). **Keep those rows; do not drop a day because it has no money in
it.**

## The findings

Cost per call rose **61%** on 10 August: ₹44.82 (2,310 calls on ₹1,03,528) for
1–9 Aug, ₹72.36 (2,834 calls on ₹2,05,075) for 10–31 Aug. Two causes, both real:

1. ₹53,444 — 34% of the Pallavi Halcyon budget from the 10th — moved to
   website-lead campaigns, which do not produce calls.
2. `Halcyon | Calls — Age 35+ | FB only | CBO` (`120254451805720348`) stopped
   after 8 Aug. It returned **410 calls at ₹19.60**, the month's best by a wide
   margin, on ~₹1,000/day. Worth restarting — still ₹0.00 across 1–28 Sep.

**September (1–30).** ₹69.07 a call, 15% above the August average, tracking
August's second half (₹72.36). The month ended on its two best days (₹60.29 over
29–30); before that 23–28 Sep ran slightly cheaper (₹67.63) than 1–22 (₹70.24),
but the daily series is noisy — ₹56.76 (23rd), ₹63.06, ₹67.39, ₹78.02 (26th),
₹68.74, ₹65.41 (28th) — not a trend.

The gap is one account: Pallavi Halcyon ₹58.55 a call, Pallavi Kiran ₹76.94 on
twice the spend. `ad set level 3 camp` remains the standout at **₹45.77** across
1,102 calls; the archived `4 Numbers` campaign did 469 calls at ₹67.68, cheaper
than `Kiran | Calls — 3 Numbers | ABO` (₹72.90). Kiran's two dearest lines,
`New Leads Campaign` (₹95.69) and its copy (₹94.47), both stopped by the 23rd.

**The minute-long call keeps getting dearer:** ₹497 → ₹503 → ₹512 → ₹526 →
₹543 → ₹546 → **₹564.60** across seven cuts, against August's ₹507.57. The Kiran
lines hold callers best (4 Numbers ₹460, New Leads ₹480, 3 Numbers ₹484 per
60s call); Pallavi Halcyon's cheap calls are short (`ad set level 3 camp` ₹664,
`7788- call ads-new` ₹1,825). The earlier claim that 22 Sep was "the best day of
the month on duration" was removed — it rested on a five-day comparison.

**The new per-number campaigns have one day of data** (28 Sep): ₹4,447.54,
68 calls, ₹65.41 — from ₹43.29 (8585072072, 27 calls) to ₹377.06 (7788091092,
3 calls). Too early to judge; watch 7788091092.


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
with a matching `data-month`.** Nothing else is month-specific. Optional per-month
keys: `webLabel` (renames the non-call bucket) and `webMixed` (blanks its blended
cost per result).

**The default tab is still August** (`aria-selected="true"` on `#tab-aug`). With
four tabs that means the report opens on the oldest month; move it if the client
would rather land on the newest.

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
  ₹1.93 and 1 call land in an `Unknown` band and are omitted from the age table.
- `reachSum` is the sum of each day's reach and double-counts people across days.
  Meta's own de-duplicated monthly reach (a call *without* `time_increment`,
  quoted in the footer only) is, per account — Pallavi Halcyon / Pallavi Kiran:
  Aug 11,39,310 (freq 2.68) / 6,12,279 (3.25); Sep 8,00,412 (2.44) / 8,37,451
  (3.09); Oct 8,55,599 (2.34) / 90,931 (1.46); Nov 82,250 (1.40) / none.
- The `reachSum` column is **each account's own daily reach, added together** —
  two numbers, not a sum over campaigns. September days 1–10 were originally
  built from campaign-level reach, which double-counts within an account and ran
  5–9k a day high; they were rebuilt from the account pull on 18 Sep.
  **August is the one month still carrying campaign-level reach** in `reachSum`
  (it runs 1–8% a day above the two accounts' own daily reach — e.g. 2,17,116
  on 1 Aug against 2,05,625). It is left as published because it is the figure
  the client has already seen and reach is excluded from every reconciliation;
  rebuild it from the account pull if the column is ever used for anything but
  display.
- **`MONTHS.*.impressions` and `.clicks` must equal that month's `DAILY_*`
  columns.** August's were wrong from the start (23,38,227 / 6,921 against the
  true 50,47,184 / 27,226) and were corrected on 12 Dec 2026. They feed the
  "XX.XL impressions, N link clicks" note under the reach tile, so a stale value
  is visible on the page. Every month is now checked against both its own day
  rows and an `ad_account` monthly pull.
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
- Update the snapshot date in the masthead and in this README (the masthead
  sentence is "Figures pulled from Meta on …", and there is a second stamp in the
  `Baked figures` comment above `DAILY_AUG`).
- **Watch the `age:` array's closing bracket when splicing a new month in.** A
  dropped `]` there is a syntax error that empties every table on the page with
  one `Unexpected token` in the console and nothing else — the render check is
  what catches it.
