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

**Scope: four tabs.** August (1–31), September (1–30) and October (1–31) are
complete months; November is 1–29. The newest tab is the one that opens.
November stops at the last complete day — Meta keeps revising the most recent
~48h, and the live part-day moves between calls minutes apart. Showing it would
read as a collapse in spend that is not real. The range under each tab name is
read off that month's own `DAILY_*` rows at load, so it cannot drift from them.

## What it shows

- Amount spent, phone calls placed, blended cost per call, reach.
- A three-panel day-wise chart on one shared calendar: daily spend stacked by
  account (with the website-lead spend split out), calls placed stacked by
  account, and cost per call against that period's average. One hover reads all three.
- A two-up comparison card carrying each tab's headline finding (August's
  1–9 vs 10–31 split; every later month against the one before it).
- A **call-quality funnel**: placed → 20s+ → 60s+, with each step's share of
  placed calls and its true cost.
- Per-campaign totals for the call campaigns and, separately, the website-lead
  campaigns.
- Calls and cost per call by age band, both accounts combined.
- The full day-by-day table for the selected month.

## Snapshot

Frozen **1 Dec 2026, 8:45 am IST**, data window **1 Aug – 30 Nov 2026** — all four
months now complete and settled.

> **Nothing is running on either account.** The last day either ad account
> delivered was **5 November**. As of 30 November every campaign on both accounts
> is PAUSED or ARCHIVED — a filtered listing for `ACTIVE`/`WITH_ISSUES`/
> `PENDING_*` returns an empty array on both. Both accounts are `ACTIVE` with
> `has_payment_method: true`, so this is a set of deliberate pauses, not a
> billing block.
>
> The activity log on Pallavi Halcyon dates them: Enquiry LP switched off
> **2 Nov 7:51 am**, the three *Daily 500* call campaigns **4 Nov 2:43 pm**, the
> new WhatsApp campaign on **18 Nov 9:18 am**. One campaign —
> `Halcyon | ABO | Calls | 7788 + 7272 + 9490 | 600 each`, October's cheapest
> line — was switched back **on** 7 Nov 12:57 pm and **off** 18 Nov 9:17 am and
> **served nothing in those eleven days**. That is worth a human look before it is
> trusted again. Pallavi Kiran last delivered on **9 October**.
>
> **A campaign was renamed underneath the report.** What the September cut called
> `Halcyon | Call 8585072072 | TS only | All days` is now
> `Halcyon | Call 094906 31010 | TS only | All days`. Same id
> (`120255796887700348`), same ₹1,172.70 and 27 calls on 28 September. Rename in
> place; never treat it as a new campaign.
>
> **November needs a third result type.** `Halcyon | ABO | WhatsApp | 6 numbers`
> reports `actions:onsite_conversion.messaging_conversation_started_7d` — not a
> call and not a website lead. Its ₹4,160.90 is 39% of November's spend, so it
> cannot be dropped. It sits in the non-call bucket (`a1WebSpend`), and the
> November tab renames the series, the day-table columns and the section
> (`webWord` / `webSpendWord` / `legendWord` / `webEyebrow` /
> `dayWebSpendCol` / `dayWebCountCol` / `webFoot` / `webFootCount`). The defaults
> keep August, September and October reading exactly as before.
>
> **Meta revised September after it was published.** 28 September moved
> +₹21.14; the whole month is rebuilt from a fresh pull rather than appended to.

| | Aug (1–31) | Sep (1–30) | Oct (1–31) | Nov (1–29) |
|---|---|---|---|---|
| Spent | ₹3,62,046.60 | ₹3,27,210.50 | ₹1,68,508.95 | ₹10,594.70 |
| Calls placed | 5,144 | 4,539 | 1,834 | 60 |
| Cost per call | **₹59.99** | **₹69.07** | **₹69.45** | **₹87.42** |
| Lasted 20s+ | 1,448 (28.1%) · ₹213.12 | 1,328 (29.3%) · ₹236.07 | 442 (24.1%) · ₹288.15 | 17 (28.3%) · ₹308.54 |
| Lasted 60s+ | 608 (11.8%) · ₹507.57 | 548 (12.1%) · ₹572.08 | 172 (9.4%) · ₹740.49 | 6 (10.0%) · ₹874.20 |
| Pallavi Halcyon, calls | — | ₹1,15,914.55 / 1,971 / ₹58.81 | ₹1,15,623.01 / 1,740 / ₹66.45 | ₹5,245.18 / 60 / ₹87.42 |
| Pallavi Kiran, calls | ₹1,43,144.70 / 2,081 / ₹68.79 | ₹1,97,583.42 / 2,568 / ₹76.94 | ₹11,741.08 / 94 / ₹124.91 | ₹0 / 0 |
| Non-call spend | ₹53,443.78 | ₹13,712.53 | ₹41,144.86 | ₹5,349.52 |
| De-dup reach | 11,39,310 + 6,12,279 | 8,00,412 + 8,37,451 | 8,55,599 + 90,931 | 82,250 + 0 |

(Every account row from September on is **call spend only**. August's Pallavi
Halcyon row is omitted because the figure as published mixed total spend with a
call-only cost per call — that inconsistency is in the August data and is left
alone rather than silently restated.)

Previous cut (1–28 Sep, published 29 Sep): ₹3,04,514.33 · 4,256 calls · ₹69.65.

All figures are **ex-GST** (Meta bills 18% GST on top in India). Unlike
`o2-reports`, this page does not show a GST-inclusive billed total — if the
client asks for one, add it, don't silently change the per-call numbers.

## The findings

Cost per call rose **61%** on 10 August: ₹44.82 (2,310 calls on ₹1,03,528) for
1–9 Aug, ₹72.36 (2,834 calls on ₹2,05,075) for 10–31 Aug. Two causes, both real:

1. ₹53,444 — 34% of the Pallavi Halcyon budget from the 10th — moved to
   website-lead campaigns, which do not produce calls.
2. `Halcyon | Calls — Age 35+ | FB only | CBO` (`120254451805720348`) stopped
   after 8 Aug. It returned **410 calls at ₹19.60**, the month's best by a wide
   margin, on ~₹1,000/day. Still ₹0.00 from 1 Sep to 29 Nov.

**September (1–30).** ₹69.07, 15% above the August average and tracking August's
second half. One account carries the gap: Pallavi Kiran ₹76.94 against Pallavi
Halcyon ₹58.81 on two thirds of the spend. `ad set level 3 camp` is the standout
at ₹45.77 across 1,102 calls. On the 28th the account was rebuilt — four
per-number call campaigns and an Enquiry LP — and those three days ran at
₹62.04 across 347 calls.

**October (1–31).** Price held (₹69.45) and volume fell by 2,705 calls, because
Pallavi Kiran went quiet after the 9th and neither account delivered on
17–20 or 25–28 Oct. The month's find is
`Halcyon | ABO | Calls | 7788 + 7272 + 9490 | 600 each`: **525 calls at ₹37.11**,
29% of the month's calls on 15% of its call budget, the cheapest line since the
₹19.60 campaign that stopped on 8 August. Its calls are short, though —
5.3% reach 60 seconds, against 9.7% on `Call 094906 31010`. The dearest money was
Pallavi Kiran's `Calls | ABO | Hyderabad | Ara + Top Performers`: ₹10,486 over
four days, 83 calls, ₹126.34 each.

**November (1–30, complete).** Five delivering days. The three *Daily 500* call campaigns
bought 60 calls at **₹87.42**, the dearest window on the page, then stopped. A new
WhatsApp campaign spent ₹4,160.90 on the 4th and 5th for **56 messaging
conversations at ₹74.30** — a cheaper contact than a call, and a different one.
Everything is now off.

**The minute-long call keeps getting dearer:** ₹507.57 (Aug) → ₹572.08 (Sep) →
₹740.49 (Oct) → ₹874.20 (Nov, on six calls). The 20s and 60s *rates* fell in
October (24.1% / 9.4%), so October's cheaper calls are also shorter ones.

## Late attribution puts results on days that bought nothing

Meta attributes a conversion to the day it happened, not the day that paid for
it, so a campaign that has stopped keeps posting results:

- **17 and 25 October**: one call each, on days with **zero** spend on both
  accounts. `cost per call` on those days would read ₹0.00, which would win the
  chart's "cheapest day" marker. The chart now plots a cost per call only where
  there was both a call and spend, and the day table prints an em dash.
- **6 November**: three WhatsApp conversations, on a day with zero spend.
- **September**: `Halcyon | LP 8585 | Website Leads` spent nothing all month but
  carries four HContacted conversions from its August run. They are **left out**
  of September's table and totals, so the campaign table, the day table and the
  footer all add to the same 63.

Keep this rule: a month's totals count what that month's rows contain. Do not
add a campaign row whose spend is outside the window just because Meta
attributed a result into it — say it in prose instead.

## Delivery gaps are real and must stay visible

Three of the four months now contain days with no delivery at all (17–20 and
25–28 October; 6–29 November). The cost-per-call line **breaks** across them
rather than drawing a straight segment over days that did not happen, and the
"last day" marker is placed on the last day that has a value, not on
`length - 1` — otherwise a month ending in blanks parks a dot on the zero line.
The average caption moves to the right-hand end when the line stops in the left
half of the plot. Keep all three if you touch `buildCharts`.

## 20s and 60s calls are derived, not reported

There is **no count field** for call duration. Meta returns only an average cost
per connect, so each figure is:

    calls20s = spend / cost_per_action_type:click_to_call_native_20s_call_connect
    calls60s = spend / cost_per_action_type:click_to_call_native_60s_call_connect

**Every division must land on a whole number** — that is the check that the
derivation is sound. Assert it; if one does not, something is wrong. (Confirmed
for all 26 campaign-periods in the current data, to four decimal places.) Same
method as `o2-reports`.

A day with spend but no `click_to_call_native_60s_*` key genuinely had zero
60-second calls — record 0, do not treat the missing key as an error.

These are derived **per campaign per period**, which is why they appear in the
funnel and the campaign table but not in the day table. Daily duration figures
are possible but need one `cost_per_action_type` pull per account per month with
`time_increment` — large responses, so expect them to spill to a file.

Watch the quality/price trade: `Halcyon | Calls — Age 35+ | FB only | CBO` has
by far the cheapest placed calls (₹19.60) **and** the cheapest 20s calls
(₹91.32), but the worst 60s rate of any campaign (3.4%) — its calls skew short,
so the headline number flatters it. The same trap is October's headline: `ABO |
Calls | 7788 + 7272 + 9490` buys a call for ₹37.11 and a minute-long call for
₹695.81. In September, `7788- call ads-new` is the one to watch: 132 calls, only
8 past 60 seconds, at ₹1,825 each.

## Three result types — do not merge them

There were two until November, when a WhatsApp campaign added a third.

**Call campaigns** report `results` with indicator
`actions:click_to_call_native_call_placed` ("Phone calls placed"). There is no
queryable `calls` field — `ads_get_field_context` returns `calls`,
`call_confirm` and `click_to_call_*` as unknown. Same trap as `o2-reports`.
Only these campaigns' spend goes into cost per call.

**Non-call campaigns** (Pallavi Halcyon only, from 10 Aug) each optimise for
a *different* event, so their counts are **not one comparable number**:

| Campaign | Event |
|---|---|
| `Halcyon \| LP 8585 \| Website Leads` | `HContacted` |
| `Halcyon \| LP 7788 \| Website Leads` | `HContacted` |
| `Halcyon \| LP 8585 \| Website Leads \| 7788` | `HEnquiry` |
| `Halcyon \| LP 8585 \| Website Leads \| TEST - Copy` | `offsite_conversion.fb_pixel_lead` |
| `Halcyon \| Enquiry LP \| Contact-good lead \| …` | `offsite_conversion.custom.1564834054962652` |
| `Halcyon \| ABO \| WhatsApp \| 6 numbers \| …` | `onsite_conversion.messaging_conversation_started_7d` |

The page names the event on every row and keeps this spend **out of cost per
call**. Blending it in reads ₹70.38 for August and overstates what a call costs —
don't. When a month's rows measure genuinely incomparable things (November: a
WhatsApp conversation and a site enquiry), set `webFootCount: "mixed"` so the
footer prints no blended count or cost.

## Refreshing

`DAILY_*` rows are
`[day, a1CallSpend, a1Calls, a1WebSpend, a1WebLeads, a2CallSpend, a2Calls, impressions, reachSum, linkClicks]`
where `a1` = Pallavi Halcyon, `a2` = Pallavi Kiran. `day` is the day of month.

Everything else a tab shows — headline totals, narrative copy, campaign tables,
age rows — lives in the `MONTHS` object keyed `aug` / `sep` / `oct` / `nov`.
**To add a month, add a `DAILY_*` array and a `MONTHS` entry, then add one
`<button class="tab">` with a matching `data-month`.** Nothing else is
month-specific; move `aria-selected="true"` (and `#report`'s `aria-labelledby`,
and `let M=MONTHS.…`) to the new month so the newest tab opens first.

Optional per-month keys, all with safe defaults: `partial: true` (the chart
caption says "period average" instead of "month average") and the non-call
wording set listed under **Snapshot**.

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
  `time_increment`). Assert each campaign's age rows sum to its month total — all
  26 campaign-months do. An `Unknown` band holds a few paise (₹3.55 and 1 call in
  September, ₹0.74 in October, ₹0 in November) and is omitted from the age table,
  which is why the age footer can read ₹4 below the call-spend total.
  The archived `4 Numbers` campaign has no `results` per band either; its age
  calls are derived the same way (138 + 136 + 82 + 61 + 33 + 19 = 469).
- `reachSum` is the sum of each day's reach and double-counts people across days.
  The de-duplicated figure on the Reach tile comes from an `ad_account` call with
  `time_increment: "monthly"`, one row per month per account — that is the cheapest
  way to get all of them, and `frequency` comes back on the same row.
- The `reachSum` column is **each account's own daily reach, added together** —
  two numbers, not a sum over campaigns. September days 1–10 were originally
  built from campaign-level reach, which double-counts within an account and ran
  5–9k a day high; they were rebuilt from the account pull on 18 Sep so the
  column means one thing down its whole length.
- Recent days keep settling for ~48h; re-pull the whole month rather than
  appending. This is not theoretical: 28 September moved +₹21.14 between the
  29 Sep and 30 Nov pulls, and its impressions and reach moved too.
- **Large responses.** Adding `reach` and `link_click` to a daily campaign pull
  usually pushes it past the tool's inline limit so it spills to a file, which is
  what you want — parse it with `jq`/python. Account-level daily pulls tend to
  come back inline even for 90 days.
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
