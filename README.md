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
(1–31) and November 2026 (1–5). Every month shown is complete and settled —
**there is no part-day anywhere on the page**, because neither account has spent
since 5 November. If delivery ever resumes, stop the newest tab at the last
complete day: Meta keeps revising the most recent ~48h and the live part-day
moves between calls minutes apart, which would read as a collapse in spend that
is not real. The range under each tab name is read off that month's own `DAILY_*`
rows at load, so it cannot drift from them.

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

Frozen **6 Dec 2026, 8:10 am IST**. Four tabs: **August (1–31)**, **September
(1–30, now complete)**, **October (1–31)** and **November (1–5)**.

> **Both accounts are dark, and have been for a month.** Pallavi Halcyon last
> spent on **5 November**; Pallavi Kiran last spent on **9 October**. Nothing on
> either account has delivered between 6 November and this snapshot. Every
> campaign on both accounts reads PAUSED or ARCHIVED at Meta. That is the first
> thing a human should look at — it is not a reporting gap, and the November tab
> is five days long because five days is all there is.
>
> **September is now complete and barely moved.** The month had been published as
> 1–28; the 29th and 30th are in. They are Pallavi Halcyon alone and were the
> month's cheapest stretch — ₹17,062.70 for 283 calls, **₹60.29** each, against
> ₹69.65 over the first twenty-eight days — which pulls the month to **₹69.07**.
> The first twenty-eight days settled **+₹18.45** with no call count changed;
> website leads over that stretch went 26 → 22 as Meta closed the pixel
> attribution.
>
> **A third result type arrived in November.** `Halcyon | ABO | WhatsApp |
> 6 numbers | 700 each | Telangana regions` spent ₹4,160.90 over 4–5 November for
> **56 conversations started**, ₹74.30 each. A WhatsApp conversation is neither a
> phone call nor a website lead, so `DAILY_*` grew two fields and the page grew a
> table — see **Three result types** below. Blending it into cost per call would
> have read ₹157.11 instead of ₹87.42.
>
> **The 200-row cap bit again, and the reconciliation caught it again.** The first
> pull of this refresh asked for 6 campaigns × 61 days and 5 campaigns × 61 days;
> both silently dropped campaigns, leaving 17 day-level mismatches across the
> three months — including the whole of the archived `4 Numbers` campaign and all
> of Pallavi Kiran's October. Re-pulled one month at a time it reconciles to the
> paisa on every delivering day. **Keep every daily call under ~180 campaign-days
> and check the account reconciliation before believing anything.**
>
> One campaign appeared that no earlier cut had seen: **`Calls | ABO | Hyderabad |
> Ara + Top Performers`** on Pallavi Kiran, ₹10,486.48 over 6–9 October. This is
> why the whole-window campaign list is re-listed every refresh instead of
> re-using known ids.

| | August (1–31) | September (1–30) | October (1–31) | November (1–5) |
|---|---|---|---|---|
| Spent (all campaigns) | ₹3,62,046.60 | ₹3,27,210.50 | ₹1,68,508.95 | ₹10,594.70 |
| Call-ad spend | ₹3,08,602.82 | ₹3,13,497.97 | ₹1,27,364.09 | ₹5,245.18 |
| Calls placed | 5,144 | 4,539 | 1,834 | 60 |
| **Cost per call** | **₹59.99** | **₹69.07** | **₹69.45** | **₹87.42** |
| Lasted 20s+ | 1,448 (28.1%) · ₹213.12 | 1,328 (29.3%) · ₹236.07 | 442 (24.1%) · ₹288.16 | 17 (28.3%) · ₹308.54 |
| Lasted 60s+ | 608 (11.8%) · ₹507.57 | 548 (12.1%) · ₹572.08 | 172 (9.4%) · ₹740.49 | 6 (10.0%) · ₹874.20 |
| Website-lead spend / leads | ₹53,443.78 / 332 | ₹13,712.53 / 63 | ₹41,144.86 / 226 | ₹1,188.62 / 13 |
| WhatsApp spend / chats | — | — | — | ₹4,160.90 / 56 |
| Pallavi Halcyon (calls) | ₹2,18,901.90 / 3,063 / ₹54.02 | ₹1,15,914.55 / 1,971 / ₹58.81 | ₹1,15,623.01 / 1,740 / ₹66.45 | ₹5,245.18 / 60 / ₹87.42 |
| Pallavi Kiran (calls) | ₹1,43,144.70 / 2,081 / ₹68.79 | ₹1,97,583.42 / 2,568 / ₹76.94 | ₹11,741.08 / 94 / ₹124.91 | ₹0 |
| Impressions / clicks | 23,38,227 / 6,921 | 45,42,427 / 14,574 | 21,36,472 / 10,716 | 1,15,097 / 523 |
| Reach (dedup, per account) | 11,39,310 / 6,12,279 | 8,00,412 / 8,37,451 | 8,55,599 / 90,931 | 82,250 / — |
| Frequency | 2.68 / 3.25 | 2.44 / 3.09 | 2.34 / 1.46 | 1.40 / — |

August's Pallavi Halcyon row is total spend with a call-only cost per call — that
inconsistency is in the August figures as published and is left alone. Every
other account row is **call spend only**.

All figures are **ex-GST** (Meta bills 18% GST on top in India). Unlike
`o2-reports`, this page does not show a GST-inclusive billed total — if the
client asks for one, add it, don't silently change the per-call numbers.

## The findings

### October: one campaign for three numbers beat three campaigns for the same numbers

This is the clearest lever the account has shown since August. October ran in
blocks, and they priced very differently:

| Block | What ran | Call spend | Calls | Per call |
|---|---|---|---|---|
| 1–9 Oct | four separate per-number campaigns | ₹71,709.89 | 998 | ₹71.85 |
| 10–16 Oct | one pooled campaign, almost alone | ₹17,992.67 | 478 | **₹37.64** |
| 17–20 Oct | nothing delivered | — | — | — |
| 21–24 Oct | per-number campaigns again | ₹33,901.95 | 301 | **₹112.63** |
| 25–28 Oct | nothing delivered | — | — | — |
| 29–31 Oct | three new "Daily 500" lines | ₹3,759.58 | 55 | ₹68.36 |

Over its whole run `Halcyon | ABO | Calls | 7788 + 7272 + 9490 | 600 each`
delivered **525 calls at ₹37.11** — the best cost per call since August's
`Age 35+` line at ₹19.60, and **less than half** the ₹79.64 the four per-number
campaigns averaged over the same month (₹94.80 on 7788091092, ₹96.81 on
7272897897, ₹68.95 on 094906 31010, ₹59.68 on 9490631010).

It is also the **cheapest connected call** in October at ₹172.41 per 20-second
call, so this is not only a volume artefact. **The caveat is the familiar one:**
only **5.3%** of its calls reached a minute, the weakest share of any line with
real volume — its calls skew short, exactly the trap `Age 35+` set in August.
Pooling three numbers into one budget deserves a deliberate test rather than
being left to the next restructure.

October's daily range is eightfold: **₹17.97 on the 16th**, the cheapest day this
report has ever recorded, against **₹148.16 on the 24th**.

### October's website-lead spend is, for once, one comparable number

₹41,144.86 — **24% of the month's budget** — and every rupee of it optimised the
*same* custom conversion (`offsite_conversion.custom.1564834054962652`,
"Contact-good lead"). So October's **226 leads at ₹182.06** is a real blended
figure, not a blend of incomparable events. The page's footer now names the event
when all rows share one and only says "mixed" when they genuinely differ.

### September: the four per-number campaigns were the cheapest thing running

The account was rebuilt on 28 September — old call campaigns paused, four new
ones opened, one per clinic number. Over their first three days they took
₹21,528.69 for 347 calls at **₹62.04**, better than the ₹65.41 the single-day
read suggested. The spread is wide: `094906 31010` **₹46.62** (117 calls),
`9490631010` ₹55.13 (97), `7272897897` ₹65.69 (82), `7788091092` **₹104.71** (51)
— still the dearest of the four, as its first-day ₹377.06 warned.

### November: five days, then silence

The three `Daily 500` lines got steadily dearer — ₹67.46, ₹91.07, ₹107.09,
₹107.85 across 1–4 November, averaging **₹87.42**, the dearest month in this
report. On 60 calls read the direction, not the number. On the 4th the budget
moved to the WhatsApp campaign, and after the 5th the account stopped.

### The August finding still stands, and still has not been acted on

Cost per call rose **61%** on 10 August: ₹44.82 (2,310 calls on ₹1,03,528) for
1–9 Aug, ₹72.36 (2,834 calls on ₹2,05,075) for 10–31 Aug. Two causes, both real:
₹53,444 moved to website-lead campaigns, and
`Halcyon | Calls — Age 35+ | FB only | CBO` (`120254451805720348`) stopped after
8 August having returned **410 calls at ₹19.60** on ~₹1,000/day.

**It has still never been restarted** — ₹0.00 in September, ₹0.00 in October,
₹0.00 in November. Four months. It remains the single cheapest line the account
has ever run, with the caveat that only 3.4% of its calls reached 60 seconds.

### The minute-long call keeps getting dearer

₹507.57 (Aug) → ₹572.08 (Sep) → **₹740.49 (Oct)** → ₹874.20 (Nov, 6 calls).
October is the worst month on duration on both measures: 24.1% of calls held 20
seconds against August's 28.1%, and 9.4% held a minute against 11.8%. The
quality/price trade is now the thing to watch, not the headline rate.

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

## Three result types — do not merge them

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

From 28 Sep the website-lead budget moved to the `Halcyon | Enquiry LP |
Contact-good lead | …` campaigns, which optimise a **custom conversion**
(`offsite_conversion.custom.1564834054962652`) — a fifth distinct lead event.
In October both live web campaigns optimised that one event, so October's blended
₹182.06 per lead *is* comparable; the page's footer names the event when all rows
share one and only says "mixed" when they genuinely differ.

The page names the event on every row and keeps this spend **out of cost per
call**. Blending it in reads ₹70.38 for August and overstates what a call costs
— don't.

**Messaging campaigns** (new in November, Pallavi Halcyon only) report `results`
with indicator `actions:onsite_conversion.messaging_conversation_started_7d`.
`Halcyon | ABO | WhatsApp | 6 numbers | 700 each | Telangana regions` spent
₹4,160.90 over 4–5 Nov for 56 conversations, ₹74.30 each. **A conversation is
neither a phone call nor a website lead.** It has its own `DAILY_*` fields
(indices 10 and 11), its own band in the spend chart, its own column in the day
table and its own table on the page, and its spend never enters call spend or
cost per call. Blending it in would have read **₹157.11 a call instead of
₹87.42**.

One wrinkle to know: Meta attributes a conversation to the **day of the click
within a 7-day window**, so the `DAILY_NOV` day rows sum to **53** while Meta's
own monthly aggregate is **56**. The campaign table carries 56 (what Ads Manager
reports) and `msgIntro` says so on the page. Do not "fix" one to match the
other.

## Refreshing

`DAILY_*` rows are
`[day, a1CallSpend, a1Calls, a1WebSpend, a1WebLeads, a2CallSpend, a2Calls, impressions, reachSum, linkClicks, a1MsgSpend, a1MsgChats]`
where `a1` = Pallavi Halcyon, `a2` = Pallavi Kiran. `day` is the day of month.

**The last two fields were appended in December 2026** for the first WhatsApp
campaign. They are *appended*, not inserted, so no existing index moved; August
through October carry `0, 0`. A month with `msgSpend` of 0 hides the WhatsApp
column and the whole messaging section, so the two zeros cost nothing. The day
table's "Total spend" column is call + web + WhatsApp, so the columns always add
up to it.

Everything else a tab shows — headline totals, narrative copy, campaign tables,
age rows — lives in the `MONTHS` object keyed `aug` / `sep` / `oct` / `nov`.
**To add a month, add a `DAILY_*` array and a `MONTHS` entry, then add one
`<button class="tab">` with a matching `data-month`.** Nothing else is
month-specific. A month that ran a messaging campaign also needs `msgSpend`,
`msgChats`, `msgTitle`, `msgIntro` and `campMsg` in its `MONTHS` entry; months
without one need only `msgSpend: 0`.

Pull with Meta MCP `ads_get_ad_entities`, `level: "campaign"`,
`time_increment: "1"`, one call per account.

- **Include ARCHIVED and DELETED campaigns in the listing.** An unfiltered
  campaign listing silently omits them. On 28 Sep this made ₹31,740.53 of Pallavi
  Kiran spend look like a Meta data gap for six days; it was an archived campaign.
  Filter `effective_status IN ["ACTIVE","PAUSED","ARCHIVED","DELETED",...]`.
- **Watch the 200-row cap on daily pulls — it is the single most reliable way to
  publish wrong numbers.** 11 campaigns × 28 days returned exactly 200 rows and
  dropped the last campaigns. **It bit this refresh too:** 6 campaigns × 61 days
  and 5 campaigns × 61 days both came back short, producing 17 day-level
  mismatches — the entire archived `4 Numbers` campaign and all of Pallavi
  Kiran's October went missing. Pull **one month at a time**, keep each call
  under ~180 campaign-days, and check every id came back.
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
- **The month tabs wrap.** With four tabs the row no longer fits on a 320px
  screen, so `.tabs` is `flex-wrap: wrap` and under 430px each tab takes
  `flex: 1 1 calc(50% - 2px)` — two rows of two, every month reachable without a
  swipe. Before this the November tab pushed the page 27px sideways at 320px.
  If a fifth month is added, re-check 320px.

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
