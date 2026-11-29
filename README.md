# Halcyon Pain Management — Meta Ads calls report

Client-facing report for **Halcyon Pain Management**, covering **both** ad accounts:

| Account | ID | What it runs |
|---|---|---|
| Pallavi Halcyon | `1999324147481098` | Call ads, website-lead campaigns, and from Nov 2026 a WhatsApp campaign |
| Pallavi Kiran | `694358492762548` | Call ads only |

Live: https://lenkasacademy-pixel.github.io/halcyon-reports/

A single self-contained `index.html` with a **month tab bar** (August /
September / October / November). Figures are baked into the `DAILY_AUG` /
`DAILY_SEP` / `DAILY_OCT` / `DAILY_NOV` arrays and the `MONTHS` object near the
bottom of the file — nothing calls the network. **November opens by default**,
because that is where the delivery stop is.

**Scope: four tabs.** August 2026 (1–31), September 2026 (1–30) and October 2026
(1–31) are all complete and fully settled. November 2026 covers **1–6 only**,
because **both accounts stopped spending on 5 November** — the 6th carries three
late-attributed WhatsApp conversations on zero spend and nothing has been spent
since. There is no live part-day in any tab: the most recent day with delivery is
24 days before this snapshot, so Meta's ~48h revision window has long closed.
The range under each tab name is read off that month's own `DAILY_*` rows at load,
so it cannot drift from them.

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

Frozen **29 Nov 2026, 8:20 am IST**. Four tabs, every one of them settled.

> ## Both accounts are dark
>
> **Pallavi Halcyon last spent on 5 November 2026. Pallavi Kiran last spent on
> 9 October 2026.** At this snapshot that is **24 days** and **51 days** of
> nothing. Every campaign on both accounts reads paused at Meta.
>
> Nothing in the data explains it as a block: there is no account spending
> limit, no billing failure and no disapproval — the campaigns were switched
> off and not switched back on. **This needs a human decision, not a data
> fix.** It is also why the November tab is five spending days rather than a
> month, and why it must not be read against the tabs beside it.

| | August (1–31) | September (1–30) | October (1–31) | November (1–6) |
|---|---|---|---|---|
| Spent | Rs 3,62,046.60 | Rs 3,27,210.50 | Rs 1,68,508.95 | Rs 10,594.70 |
| Calls placed | 5,144 | 4,539 | 1,834 | 60 |
| Cost per call | **Rs 59.99** | **Rs 69.07** | **Rs 69.45** | **Rs 87.42** |
| Lasted 20s+ | 1,448 (28.1%) · Rs 213.12 | 1,328 (29.3%) · Rs 236.07 | 442 (24.1%) · Rs 288.15 | 17 (28.3%) · Rs 308.54 |
| Lasted 60s+ | 608 (11.8%) · Rs 507.57 | 548 (12.1%) · Rs 572.08 | 172 (9.4%) · Rs 740.49 | 6 (10.0%) · Rs 874.20 |
| Call spend | Rs 3,08,602.82 | Rs 3,13,497.97 | Rs 1,27,364.09 | Rs 5,245.18 |
| Website-lead spend | Rs 53,443.78 / 332 | Rs 13,712.53 / 67 | Rs 41,144.86 / 226 | Rs 1,188.62 / 13 |
| WhatsApp spend | — | — | — | Rs 4,160.90 / 56 |
| Pallavi Halcyon | Rs 2,18,901.90 / 3,063 / Rs 54.02 | Rs 1,15,914.55 / 1,971 / Rs 58.81 | Rs 1,15,623.01 / 1,740 / Rs 66.45 | Rs 5,245.18 / 60 / Rs 87.42 |
| Pallavi Kiran | Rs 1,43,144.70 / 2,081 / Rs 68.79 | Rs 1,97,583.42 / 2,568 / Rs 76.94 | Rs 11,741.08 / 94 / Rs 124.91 | Rs 0 / 0 / — |

(Every account row from September on is **call spend only**; website-lead and
WhatsApp spend sit outside them. August's Pallavi Halcyon row is total spend
with a call-only cost per call — that inconsistency is in the August figures as
published and is left alone.)

All figures are **ex-GST** (Meta bills 18% GST on top in India).

### The three things worth acting on

**1. The minute-long call keeps getting dearer, and October was the worst month
on record for call quality.** Rs 507.57 (Aug) → Rs 572.08 (Sep) → **Rs 740.49**
(Oct). The 20-second share fell with it: 28.1% → 29.3% → **24.1%**. Cost per
call placed barely moved across those three months (Rs 59.99 → Rs 69.07 →
Rs 69.45), so the headline hides the whole problem — the clinic is paying about
the same for a ring and steadily more for a conversation.

**2. `Halcyon | ABO | Calls | 7788 + 7272 + 9490` is the cheapest line since
early August.** It opened 9 October and bought **525 calls at Rs 37.11** — 29%
of October's calls for 15% of its call spend, against Rs 68–Rs 95 on the
per-number campaigns running beside it. Its calls are short (21.5% past 20s,
5.3% past a minute), so it is not a quality win, but on volume per rupee
nothing else on either account is close. This is the structure to restart on.

**3. The WhatsApp test was the cheapest contact the account has ever bought,
and it ran for five days.** `Halcyon | ABO | WhatsApp | 6 numbers | 700 each |
Telangana regions` took **Rs 4,160.90 for 56 conversations — Rs 74.30 each** on
1–5 November, against Rs 87.42 for a phone call in the same five days and
Rs 182.06 for an October website Contact. Five days is a signal, not a verdict,
but it is the first thing to turn back on.

Also still true from earlier cuts: `Halcyon | Calls — Age 35+ | FB only | CBO`
(`120254451805720348`) produced **410 calls at Rs 19.60** in 1–8 August and has
spent **Rs 0.00 in every month since**. It remains the best cost per call the
account has ever recorded, with the worst 60-second rate (3.4%).

### What moved since the 29 September cut

- **September is complete.** It was published as 1–28 (Rs 3,04,514.33 · 4,256
  calls · Rs 69.65); the full month is Rs 3,27,210.50 · 4,539 calls ·
  **Rs 69.07**. The extra two days were Pallavi Halcyon alone — Rs 11,858.31 and
  Rs 10,816.72 — the four new per-number call campaigns ramping. Meta also
  revised 1–28 September up by **Rs 21.14** after publication, with no call
  counts moving.
- **October and November are new tabs.**
- **Pallavi Kiran never came back.** It stopped on 27 September, ran five days
  (5–9 October) on a new campaign `Calls | ABO | Hyderabad | Ara + Top
  Performers` at Rs 126.34 a call, and has been silent since.
- **Pallavi Halcyon went dark twice inside October** — 17–20 and 25–28, eight
  blank days — before stopping entirely after 5 November.
- **A third result type appeared.** See below.

## Three result types now — do not merge them

**Call campaigns** report `results` with indicator
`actions:click_to_call_native_call_placed` ("Phone calls placed"). There is no
queryable `calls` field — `ads_get_field_context` returns `calls`,
`call_confirm` and `click_to_call_*` as unknown. Same trap as `o2-reports`.

**Website-lead campaigns** (Pallavi Halcyon only) each optimise for a
*different* event, so their counts are **not one comparable number**:

| Campaign | Event | Months |
|---|---|---|
| `Halcyon \| LP 8585 \| Website Leads` | `HContacted` | Aug, Sep (0 spend) |
| `Halcyon \| LP 7788 \| Website Leads` | `HContacted` | Aug, Sep |
| `Halcyon \| LP 8585 \| Website Leads \| 7788` | `HEnquiry` | Aug |
| `Halcyon \| LP 8585 \| Website Leads \| TEST - Copy` | `fb_pixel_lead` | Aug |
| `Halcyon \| Enquiry LP \| Contact-good lead \| Mon–Sat 9–5` | custom `1564834054962652` | Sep, Oct |
| `Halcyon \| Enquiry LP \| Contact-good lead \| Daily 1000` | custom `1564834054962652` | Oct, Nov |

The two Enquiry LP campaigns share one custom conversion, so those two are
comparable with each other — but not with anything else.

**WhatsApp (new, November 2026).** `Halcyon | ABO | WhatsApp | 6 numbers | 700
each | Telangana regions` reports `results` with indicator
`actions:onsite_conversion.messaging_conversation_started_7d`. A conversation is
not a call and has no 20s/60s durations at all.

The page names the event on every row and keeps **website-lead and WhatsApp
spend out of cost per call**. Blending the website-lead budget into August reads
Rs 70.38 instead of the true Rs 59.99 — don't. Blending November's WhatsApp
spend in reads Rs 174.91 a call instead of Rs 87.42, which is worse.

**Late attribution on a dead account.** The WhatsApp campaign's three remaining
conversations landed on **6 November with zero spend**, as Meta's 7-day window
closed after delivery stopped. `DAILY_NOV` carries a day-6 row of zeros with
`a1MsgConvos: 3` so the daily rows still sum to the month total (56). A check of
6–29 November found **no** late-attributed calls or website leads — only those
three conversations.

## The findings

Cost per call rose **61%** on 10 August: ₹44.82 (2,310 calls on ₹1,03,528) for
1–9 Aug, ₹72.36 (2,834 calls on ₹2,05,075) for 10–31 Aug. Two causes, both real:

1. ₹53,444 — 34% of the Pallavi Halcyon budget from the 10th — moved to
   website-lead campaigns, which do not produce calls.
2. `Halcyon | Calls — Age 35+ | FB only | CBO` (`120254451805720348`) stopped
   after 8 Aug. It returned **410 calls at ₹19.60**, the month's best by a wide
   margin, on ~₹1,000/day. Worth restarting — still ₹0.00 in September,
   October and November.

**September (1–30, complete).** ₹69.07 a call, 15% above the August average,
tracking August's second half (₹72.36). The gap is one account: Pallavi Halcyon
₹58.81 a call, Pallavi Kiran ₹76.94 on 70% more money. `ad set level 3 camp` is
the standout at **₹45.76** across 1,102 calls; the archived `4 Numbers` campaign
did 469 calls at ₹67.68, cheaper than `Kiran | Calls — 3 Numbers | ABO`
(₹72.90). Kiran's two dearest lines, `New Leads Campaign` (₹95.69) and its copy
(₹94.47), both stopped by the 23rd. The four per-number campaigns that opened on
the 28th took ₹21,529 for 347 calls over three days — **₹62.04**, better than
either account's monthly average, which is why October was built on them.

**October (1–31, complete).** ₹69.45 a call — level with September — but
**60% fewer calls** (1,834 against 4,539) and the worst quality on record: 24.1%
past 20 seconds at **₹288.15**, 9.4% past a minute at **₹740.49**. Website-lead
spend more than tripled to ₹41,145, a quarter of the month, for 226 Contact
conversions at ₹182.06. The month's one bright spot is
`Halcyon | ABO | Calls | 7788 + 7272 + 9490` at **₹37.11** across 525 calls.
Pallavi Kiran's five days (5–9 Oct) were the dearest calls of the year:
₹11,741 for 94 calls, **₹124.91** each.

**November (1–6, then nothing).** Five spending days. 60 calls at **₹87.42**,
the dearest ring on record. The new WhatsApp campaign bought **56 conversations
at ₹74.30** — cheaper than a call in the same five days and less than half an
October website Contact. **5 November is the last day either account spent
anything.**

**The minute-long call keeps getting dearer:** ₹497 → ₹503 → ₹512 → ₹526 →
₹543 → ₹546 → ₹564.60 across the September cuts, then **₹572.08** for the
complete September and **₹740.49** for October, against August's ₹507.57. The
Kiran lines hold callers best (4 Numbers ₹460, New Leads ₹480, 3 Numbers ₹484
per 60s call); Pallavi Halcyon's cheap calls are short (`ad set level 3 camp`
₹664, `7788- call ads-new` ₹1,825). The earlier claim that 22 Sep was "the best
day of the month on duration" was removed — it rested on a five-day comparison.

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

`DAILY_*` rows are
`[day, a1CallSpend, a1Calls, a1WebSpend, a1WebLeads, a2CallSpend, a2Calls, impressions, reachSum, linkClicks, a1MsgSpend, a1MsgConvos]`
where `a1` = Pallavi Halcyon, `a2` = Pallavi Kiran. `day` is the day of month.

The last two fields were **added in the 29 Nov 2026 refresh** for the WhatsApp
campaign and are `0.00, 0` for every month before November 2026 (`DAILY_AUG` was
padded rather than reshaped). `render()` derives
`HASMSG = M.daily.some(r => (r[10]||0) > 0 || (r[11]||0) > 0)`; when it is false the
two `.msg-col` day-table columns are hidden and the legend drops its WhatsApp
swatch, so the older tabs keep the layout they were published with. WhatsApp spend
**is** included in the stacked spend chart (a fourth band, `--s4`), in the tooltip
and in the "Total spend" column — it is real money — but never in cost per call.

Everything else a tab shows — headline totals, narrative copy, campaign tables,
age rows — lives in the `MONTHS` object keyed `aug` / `sep` / `oct` / `nov`.
Each entry also needs `msgSpend` and `msgConvos` (0 when the month had no
WhatsApp). `let M = MONTHS.nov` at the top of the script sets the opening tab —
move it when a newer month is added. **To add a month,
add a `DAILY_*` array and a `MONTHS` entry, then add one `<button class="tab">`
with a matching `data-month`.** Nothing else is month-specific.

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
- Update the snapshot date in the masthead (the "Figures pulled from Meta on
  ..." line), the baked-figures comment above the arrays, and in this README.
