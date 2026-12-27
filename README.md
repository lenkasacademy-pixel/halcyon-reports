# Halcyon Pain Management — Meta Ads calls report

Client-facing report for **Halcyon Pain Management**, covering **both** ad accounts:

| Account | ID | What it runs |
|---|---|---|
| Pallavi Halcyon | `1999324147481098` | Call ads + website-lead campaigns |
| Pallavi Kiran | `694358492762548` | Call ads only |

Live: https://lenkasacademy-pixel.github.io/halcyon-reports/

A single self-contained `index.html` with a **month tab bar** (August /
September / October / November). Figures are baked into the `DAILY_AUG`,
`DAILY_SEP`, `DAILY_OCT` and `DAILY_NOV` arrays and the `MONTHS` object near the
bottom of the file — nothing calls the network.

**Scope: four tabs.** August 2026 (1–31), September 2026 (1–30), October 2026
(1–31) and November 2026 (1–5). Every month is complete and settled — the
accounts stopped spending on 5 November 2026, so there is no live part-day
anywhere in this report any more. The range under each tab name is read off that
month’s own `DAILY_*` rows at load, so it cannot drift from them.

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

Frozen **27 Dec 2026, 8:08 am IST**. **Four tabs now: August, September, October,
November.** September has been completed to the 30th and October and November are
new.

> **Both accounts are dark. The last day with any spend on either is 5 November
> 2026.** Pallavi Kiran stopped on 9 October and Pallavi Halcyon on 5 November;
> nothing has been billed on either since. No stop reason appears in the data —
> the campaigns were simply switched off. Unless the clinic restarts, this report
> is final.

| | August (1–31) | September (1–30) | **October (1–31)** | **November (1–5)** |
|---|---|---|---|---|
| Spent | ₹3,62,046.60 | ₹3,27,210.50 | **₹1,68,508.95** | **₹10,594.70** |
| Calls placed | 5,144 | 4,539 | **1,834** | **60** |
| Cost per call | **₹59.99** | **₹69.07** | **₹69.45** | **₹87.42** |
| Lasted 20s+ | 1,448 (28.1%) · ₹213.12 | 1,328 (29.3%) · ₹236.07 | 442 (24.1%) · ₹288.15 | 17 (28.3%) · ₹308.54 |
| Lasted 60s+ | 608 (11.8%) · ₹507.57 | 548 (12.1%) · ₹572.08 | 172 (9.4%) · ₹740.49 | 6 (10.0%) · ₹874.20 |
| Pallavi Halcyon | ₹2,18,901.90 / 3,063 / ₹54.02 | ₹1,15,914.55 / 1,971 / ₹58.81 | ₹1,15,623.01 / 1,740 / ₹66.45 | ₹5,245.18 / 60 / ₹87.42 |
| Pallavi Kiran | ₹1,43,144.70 / 2,081 / ₹68.79 | ₹1,97,583.42 / 2,568 / ₹76.94 | ₹11,741.08 / 94 / **₹124.91** | — |
| Website-lead spend | ₹53,443.78 / 332 | ₹13,712.53 / 67 | ₹41,144.86 / 226 | ₹1,188.62 / 13 |

(Every account row from September onward is **call spend only**; website-lead
spend sits outside it. August's Pallavi Halcyon row is total spend with a
call-only cost per call — that inconsistency is in the August figures as
published and has been left alone.)

### What September gained

September was published as 1–28 at ₹69.65. It now runs to the 30th at
**₹69.07**. **Days 1–27 did not move by a single paisa** between the 29 Sep cut
and this one; only the 28th was revised, by **₹21.14** (four call campaigns
+₹18.45, Enquiry LP +₹2.69, no change to any call or lead count). The 29th and
30th added ₹22,675.03 and 283 calls at ₹60.26 — the cheapest two days of the
month, which is what pulls the monthly average down.

> **A campaign was renamed at Meta.** What this report published on 29 September
> as `Halcyon | Call 8585072072 | TS only | All days` now reports as
> **`Halcyon | Call 094906 31010 | TS only | All days`**. It is the same campaign
> object: same id (`120255796887700348`), same 27 calls on the 28th, same whole
> history, and the spend differs only by the ₹3.98 Meta settled afterwards. The
> row was **renamed in place**, exactly as the ad-level rule in `elixir-reports`
> requires — do not add it as a new campaign. Only the phone number in the name
> changed; nothing about the campaign did.

### October

₹1,68,508.95 billed, ₹1,27,364.09 of it on call ads, 1,834 calls at **₹69.45** —
within half a rupee of September, but bought completely differently. Call volume
fell 60% (151 calls a day to 59) and **eight days served nothing at all**
(17–20 and 25–28 October); those days are carried as explicit zero rows so the
gaps read as data rather than as missing figures.

**The find of the month is ₹37.11 a call.** `Halcyon | ABO | Calls | 7788 + 7272
+ 9490 | 600 each` ran 9–17 October on about ₹2,900 a day and bought **525 calls
— more than a quarter of the month — for ₹19,482.72**. That is the cheapest
call line on either account since `Halcyon | Calls — Age 35+ | FB only | CBO`
did ₹19.60 in early August. One ABO campaign carrying three numbers beat every
single-number campaign running beside it, several at two and three times the
price. **Worth restarting in that shape.** The caveat is the same one Age 35+
had: its calls are short — 21.5% past twenty seconds and 5.3% past a minute,
the weakest minute rate of any October line with real volume — though at
₹172.41 per 20-second call it still wins by a distance.

**Pallavi Kiran had its worst month and then stopped.** ₹11,741.08 over five days
(5–9 Oct) for 94 calls — **₹124.91 each**, against ₹76.94 in September and
₹68.79 in August — and no delivery since.

**Website-lead spend tripled** to ₹41,144.86, now 24% of everything billed, for
226 leads at ₹182.06. Both October campaigns optimise the *same* custom
conversion (`offsite_conversion.custom.1564834054962652`), so for the first time
the two website-lead counts are comparable with each other — still not with any
call figure, and not with the HContacted or HEnquiry counts in the earlier tabs.

**Calls got shorter.** 24.1% past twenty seconds against September's 29.3%, and
9.4% past a minute against 12.1%. With the headline price flat, both real costs
got worse: ₹288.15 per 20-second call and ₹740.49 per minute-long call.

### November, and a third result type

Five days, Pallavi Halcyon alone, ₹10,594.70 billed, and then the account stops.

- **₹5,245.18** on three single-number `Daily 500` call campaigns — 60 calls at
  **₹87.42**, the highest monthly figure anywhere in this report, 46% above
  August. On 60 calls, read it as a reading, not a trend.
- **₹1,188.62** on the Enquiry LP (Daily 1000) for 13 leads.
- **₹4,160.90 on a brand-new WhatsApp campaign** — `Halcyon | ABO | WhatsApp |
  6 numbers | 700 each | Telangana regions` — which ran on the 4th and 5th and
  reports **56 conversations started at ₹74.30 each**.

**The WhatsApp campaign is a third result type and is deliberately not merged
with either of the other two.** A conversation is not a phone call and not a
website lead. It is counted in November's "Amount spent" because the clinic was
billed for it, but the `DAILY_*` row format has no column for it, so it appears
in neither band of the day chart. That is why **5 November reads as an empty
day**: everything billed that day went to WhatsApp. The November tab's note says
so in as many words.

**If WhatsApp comes back, this page needs a fourth column** (`a1MsgSpend`,
`a1MsgConvos`) in `DAILY_*` and a third band in the top chart panel. That is a
schema change, not a month addition, so it was left for a human rather than
bolted on during a refresh.

### Reconciliation at this refresh

Clean on every check:

- Campaign day-sums equal each account's own `level: "ad_account"` daily totals
  on **every delivery day** of September, October and November, to the paisa —
  for Pallavi Halcyon that means call + website-lead + WhatsApp spend together.
- Campaign period totals equal the sums of their own day rows on spend and calls.
- Each month's `campCalls` rows sum to that month's `calls20` / `calls60`.
- Age rows sum to the month's call spend and calls, less the `Unknown` band the
  table omits by design (September ₹3.55 and 1 call, October ₹0.74 and no calls,
  November nil).
- Every 20s/60s derivation landed on a whole number.

**One trap fired again this refresh.** Filtering the campaign list on
`amount_spent > 0` silently dropped the ARCHIVED `Halcyon | Calls — 4 Numbers |
ABO | 22 Sep` campaign and left Pallavi Kiran's September ₹31,740.53 short. The
status filter in the Refreshing section below is not optional — use it, and let
the account reconciliation catch what it misses.

## The findings

Cost per call rose **61%** on 10 August: ₹44.82 (2,310 calls on ₹1,03,528) for
1–9 Aug, ₹72.36 (2,834 calls on ₹2,05,075) for 10–31 Aug. Two causes, both real:

1. ₹53,444 — 34% of the Pallavi Halcyon budget from the 10th — moved to
   website-lead campaigns, which do not produce calls.
2. `Halcyon | Calls — Age 35+ | FB only | CBO` (`120254451805720348`) stopped
   after 8 Aug. It returned **410 calls at ₹19.60**, the month's best by a wide
   margin, on ~₹1,000/day. Worth restarting — still ₹0.00 across 1–28 Sep.

**September (1–28).** ₹69.65 a call, 16% above the August average, tracking
August's second half (₹72.36). 23–28 Sep ran slightly cheaper (₹67.63) than
1–22 (₹70.24), but the daily series is noisy — ₹56.76 (23rd), ₹63.06, ₹67.39,
₹78.02 (26th), ₹68.74, ₹65.41 (28th) — not a trend.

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

`DAILY_AUG` / `DAILY_SEP` / `DAILY_OCT` / `DAILY_NOV` rows are
`[day, a1CallSpend, a1Calls, a1WebSpend, a1WebLeads, a2CallSpend, a2Calls, impressions, reachSum, linkClicks]`
where `a1` = Pallavi Halcyon, `a2` = Pallavi Kiran. `day` is the day of month.

Everything else a tab shows — headline totals, narrative copy, campaign tables,
age rows — lives in the `MONTHS` object keyed `aug` / `sep` / `oct` / `nov`. **To add a month,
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
- Update the snapshot date in the masthead and in this README.
