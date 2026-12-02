# Halcyon Pain Management — Meta Ads calls report

Client-facing report for **Halcyon Pain Management**, covering **both** ad accounts:

| Account | ID | What it runs |
|---|---|---|
| Pallavi Halcyon | `1999324147481098` | Call ads + website-lead campaigns |
| Pallavi Kiran | `694358492762548` | Call ads only |

Live: https://lenkasacademy-pixel.github.io/halcyon-reports/

A single self-contained `index.html` with a **month tab bar** (August /
September / October). Figures are baked into the `DAILY_AUG` / `DAILY_SEP` /
`DAILY_OCT` arrays and the `MONTHS` object near the bottom of the file — nothing
calls the network.

**Scope: three tabs.** August 2026 (1–31), September 2026 (1–30) and October 2026
(1–31) — all three complete and settled. The range under each tab name is read off
that month's own `DAILY_*` rows at load, so it cannot drift from them. No month on
the page now ends in a part-day; if a live month is ever added, stop it at the last
complete day, because Meta keeps revising the most recent ~48h and showing the
part-day reads as a collapse in spend that is not real.

**November 2026 is deliberately not a tab yet — see "Why November is missing".**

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

Frozen **2 Dec 2026, 8:26 am IST**. All three months are complete and settled, and
every day of September and October reconciles to the paisa against each account's
own daily totals.

| | August (1–31) | September (1–30) | October (1–31) |
|---|---|---|---|
| Spent | ₹3,62,046.60 | ₹3,27,210.50 | ₹1,68,508.95 |
| Calls placed | 5,144 | 4,539 | 1,834 |
| Cost per call | **₹59.99** | **₹69.07** | **₹69.45** |
| Lasted 20s+ | 1,448 (28.1%) · ₹213.12 | 1,328 (29.3%) · ₹236.07 | 442 (24.1%) · ₹288.15 |
| Lasted 60s+ | 608 (11.8%) · ₹507.57 | 548 (12.1%) · ₹572.08 | 172 (9.4%) · ₹740.49 |
| Pallavi Halcyon | ₹2,18,901.90 / 3,063 / ₹54.02 | ₹1,15,914.55 / 1,971 / ₹58.81 | ₹1,15,623.01 / 1,740 / ₹66.45 |
| Pallavi Kiran | ₹1,43,144.70 / 2,081 / ₹68.79 | ₹1,97,583.42 / 2,568 / ₹76.94 | ₹11,741.08 / 94 / ₹124.91 |
| Non-call spend | ₹53,443.78 / 332 | ₹13,712.53 / 67 | ₹41,144.86 / 226 |

September and October account rows are **call spend only**; the non-call row sits
outside them. August's Pallavi Halcyon row is total spend with a call-only cost per
call — that inconsistency is in the August figures as published and is left alone.

**September moved from 1–28 to 1–30.** The two added days are the largest on the
Pallavi Halcyon account all month (₹11,858 on the 29th, ₹10,817 on the 30th) and
they pull the month down from ₹69.65 to **₹69.07**. Pallavi Kiran stopped after the
27th and spent nothing on the 28th–30th, so its month is unchanged at ₹1,97,583 /
2,568 calls. All three of the last days are the four new per-number campaigns, which
over 28–30 Sep took ₹21,528.69 for 347 calls — **₹62.04 each, better than the month
average**, and a much fairer read than the one-day ₹65.41 published before.

### A creative swap hid behind a rename — October's main finding

**This is the same trap `elixir-reports` documents, and it bit here.** On **6 Oct at
10:14 am** campaign `120255796887700348` was renamed:

    Halcyon | Call 8585072072 | TS only | All days
      -> Halcyon | Call 094906 31010 | TS only | All days

It was **not a rename**. One minute earlier, at 10:13 am, **all six of its ads had
their creatives replaced** (`Ad updated`, old creative id → new), and every one then
went Pending Process → Pending Review → Active. *A pure rename never triggers
Pending Review.* Two days later the ad set was renamed
`8585 | Hyderabad 30km` → `9490 | Kukatpally-Chandanagar-Moosapet` and its targeting
cut from Hyderabad +30 km to three small radii.

The cost of that swap is the clearest thing in October:

| segment | days | spend | calls | per call | 20s | 60s |
|---|---|---|---|---|---|---|
| old creatives, Hyderabad +30km | 1–5 Oct | ₹8,362.02 | 204 | **₹40.99** | 54 (26.5%) | 17 |
| new creatives, 3 tight radii | 6–24 Oct | ₹17,216.73 | 167 | **₹103.09** | 35 (21.0%) | 19 |

Two and a half times dearer on twice the spend. **The October campaign table keeps
the two as separate rows** rather than averaging them into one ₹68.95 line, because
they are not the same advertisement. The September table keeps the name the campaign
actually carried that month — `Call 8585072072` — so no historical row re-labels
itself. The segments still sum to the campaign's month total (₹25,578.75 / 371 calls
/ 89 / 36), so the reconciliation holds.

**October's bright spot:** `Halcyon | ABO | Calls | 7788 + 7272 + 9490 | 600 each`,
opened 9 Oct — **525 calls at ₹37.11**, the most calls and the cheapest rate on the
account since August's Age 35+ campaign. Switched off on the 24th with everything
else. Only 28 of its calls (5.3%) reached a minute, ₹695.81 each, so its headline
flatters it the same way the Age 35+ campaign's did.

**October stopped a lot.** The account served nothing on 17–20 Oct or 25–28 Oct.
Pallavi Kiran spent on five days only (5–9 Oct) at **₹124.91 a call, its worst on
record**, and has been dark since. The three per-number "All days" campaigns were
switched off on the 24th and replaced by three "Daily 500" copies from the 29th.

### Why November is missing

November is real but small: **₹10,594.70**, all on Pallavi Halcyon, across 1–5 Nov
only; Pallavi Kiran spent nothing. It is not a tab because it **cannot be
represented in the current `DAILY_*` row shape without merging two result types**,
which this report's central rule forbids:

| November, Pallavi Halcyon | spend | result | indicator |
|---|---|---|---|
| 3 call campaigns ("Daily 500") | ₹5,245.18 | 60 calls | `actions:click_to_call_native_call_placed` |
| Enquiry LP, Daily 1000 | ₹1,188.62 | 13 leads | `offsite_conversion.custom.1564834054962652` |
| **ABO \| WhatsApp \| 6 numbers** | **₹4,160.90** | **56 conversations** | `onsite_conversion.messaging_conversation_started_7d` |

The WhatsApp campaign is **39% of November's spend** and a **brand-new third result
type** on this account (created 4 Nov, paused 18 Nov). The row shape
`[day, a1CallSpend, a1Calls, a1WebSpend, a1WebLeads, a2CallSpend, a2Calls, impressions, reachSum, linkClicks]`
has no slot for it. Folding it into `a1WebSpend`/`a1WebLeads` would label a WhatsApp
campaign "website-lead" in the chart and add 56 messaging conversations to 13
custom-conversion leads as if they were one number — exactly the merge the "Two
result types" section below forbids. Leaving it out would break the invariant that
campaign rows equal the account's daily spend.

Doing it properly means **extending the row shape with a messaging pair** and
teaching the spend chart a third band — a change to every month's array and to the
chart code, not a per-month addition. Figures for November are verified and ready
(reconciled to the paisa, 0 mismatches) and the messaging days are 4 Nov
₹1,949.20 / 26 conversations and 5 Nov ₹2,211.70 / 27, with 56 for the month on
Meta's own 7-day attribution. That is a design decision for a human, so it is
written up here rather than guessed at.

## The findings

Cost per call rose **61%** on 10 August: ₹44.82 (2,310 calls on ₹1,03,528) for
1–9 Aug, ₹72.36 (2,834 calls on ₹2,05,075) for 10–31 Aug. Two causes, both real:

1. ₹53,444 — 34% of the Pallavi Halcyon budget from the 10th — moved to
   website-lead campaigns, which do not produce calls.
2. `Halcyon | Calls — Age 35+ | FB only | CBO` (`120254451805720348`) stopped
   after 8 Aug. It returned **410 calls at ₹19.60**, the month's best by a wide
   margin, on ~₹1,000/day. Worth restarting — still ₹0.00 across September,
   October and November.

**September (1–30).** ₹69.07 a call, 15% above the August average, still tracking
August's second half (₹72.36). The daily series is noisy — ₹56.76 (23rd), ₹78.02
(26th), ₹68.74 (27th) — so read month-to-month, not day-to-day.

The gap is one account: Pallavi Halcyon ₹58.81 a call, Pallavi Kiran ₹76.94 on
63% of the month's call budget. `ad set level 3 camp` remains the standout at
**₹45.77** across 1,102 calls; the archived `4 Numbers` campaign did 469 calls at
₹67.68, cheaper than `Kiran | Calls — 3 Numbers | ABO` (₹72.90). Kiran's two
dearest lines, `New Leads Campaign` (₹95.69) and its copy (₹94.47), both stopped
by the 23rd, and the account itself stopped after the 27th.

**The four per-number campaigns now have three days, not one** (28–30 Sep):
₹21,528.69, 347 calls, **₹62.04** — better than the month they joined. Per number:
₹46.62 (8585072072, 117 calls), ₹55.13 (9490631010, 97), ₹65.69 (7272897897, 82),
₹104.71 (7788091092, 51). The previously published ₹377.06 on 7788091092 was a
three-call artefact; at three days it is the dearest of the four but not broken.
Note 8585072072 is the campaign whose creatives were swapped on 6 October — see
the Snapshot section.

**October (1–31).** ₹69.45 a call, almost exactly September's ₹69.07 — and that
flatness is misleading. It is the average of a ₹37.11 campaign, a line that went
from ₹40.99 to ₹103.09 when its creatives were replaced, and a Pallavi Kiran
five-day run at ₹124.91. Nearly a quarter of the month (₹41,144.86, 24%) went to
website-lead campaigns that produce no calls, at ₹182.06 per custom-conversion
lead.

**The minute-long call keeps getting dearer, and October is the biggest jump yet:**
₹497 → ₹503 → ₹512 → ₹526 → ₹543 → ₹546 → ₹565 → **₹572.08 (Sep)** →
**₹740.49 (Oct)**, against August's ₹507.57. October also lost ground on duration
share: 24.1% of calls held 20 seconds against September's 29.3%, and 9.4% reached
a minute against 12.1%. The Kiran lines hold callers best (4 Numbers ₹460, New
Leads ₹480, 3 Numbers ₹484 per 60s call); Pallavi Halcyon's cheap calls are short
(`ad set level 3 camp` ₹664, `7788- call ads-new` ₹1,825).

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
- **A zero-spend day can still carry calls.** Build the day axis from the union of
  the account-level days *and* the campaign days, and keep any campaign-day row
  that has spend **or** a result **or** impressions. Filtering on `spend > 0`, or
  iterating only over days the account spent on, silently loses late-attributed
  calls: it cost 10 calls in September and 2 in October before the per-campaign
  cross-check caught it. The test is that the daily rows sum to the same calls as
  the per-campaign monthly pull — 1,971 + 2,568 = 4,539 for September,
  1,740 + 94 = 1,834 for October.
- **Check every rename against the activity log before carrying history forward**
  (`event_category: "campaign"`, then the campaign's own log for its ads). A
  campaign renamed on 6 Oct had all six ads' creatives replaced a minute earlier;
  the tell is that each ad went back through **Pending Review**, which a pure
  rename never triggers. Split the campaign into two rows at the swap date and
  leave earlier months under the name that actually ran. See the Snapshot section.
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
