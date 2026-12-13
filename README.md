# Halcyon Pain Management — Meta Ads calls report

Client-facing report for **Halcyon Pain Management**, covering **both** ad accounts:

| Account | ID | What it runs |
|---|---|---|
| Pallavi Halcyon | `1999324147481098` | Call ads + website-lead campaigns |
| Pallavi Kiran | `694358492762548` | Call ads only |

Live: https://lenkasacademy-pixel.github.io/halcyon-reports/

A single self-contained `index.html` with a **month tab bar** (August / September /
October / November). Figures are baked into the `DAILY_AUG` / `DAILY_SEP` /
`DAILY_OCT` / `DAILY_NOV` arrays and the `MONTHS` object near the bottom of the
file — nothing calls the network.

**Scope: four tabs.** August 2026 (1–31), September 2026 (1–30, now complete),
October 2026 (1–31) and November 2026 (1–6). The range under each tab name is read
off that month's own `DAILY_*` rows at load, so it cannot drift from them.

**There is no December tab, because there is no December.** Neither account has
served anything since **5 November**. Pallavi Kiran has been dark since 9 October.

## What it shows

- Amount spent, phone calls placed, blended cost per call, reach.
- A three-panel day-wise chart on one shared calendar: daily spend stacked by
  account (with the non-call spend split out), calls placed stacked by account, and
  cost per call against that period's average. One hover reads all three.
- A two-up comparison card carrying each tab's headline finding.
- A **call-quality funnel**: placed → 20s+ → 60s+, with each step's share of
  placed calls and its true cost.
- Per-campaign totals for the call campaigns and, separately, the non-call
  campaigns.
- Calls and cost per call by age band, both accounts combined.
- The full day-by-day table for the selected month.

## Snapshot

Frozen **13 Dec 2026, 8:00 am IST**.

| | Aug (1–31) | Sep (1–30) | Oct (1–31) | Nov (1–6) |
|---|---|---|---|---|
| Spent | ₹3,62,046.60 | ₹3,27,210.50 | ₹1,68,508.95 | ₹10,594.70 |
| Calls placed | 5,144 | 4,539 | 1,834 | 60 |
| Cost per call | **₹59.99** | **₹69.07** | **₹69.45** | **₹87.42** |
| Lasted 20s+ | 1,448 (28.1%) · ₹213.12 | 1,328 (29.3%) · ₹236.07 | 442 (24.1%) · ₹288.15 | 17 (28.3%) · ₹308.54 |
| Lasted 60s+ | 608 (11.8%) · ₹507.57 | 548 (12.1%) · ₹572.08 | 172 (9.4%) · ₹740.49 | 6 (10.0%) · ₹874.20 |
| Non-call spend | ₹53,443.78 | ₹13,712.53 | ₹41,144.86 | ₹5,349.52 |

All figures **ex-GST**. Per-call figures cover **call campaigns only** throughout.

### September is now complete, and it moved

The last cut stopped at the 28th. Adding the 29th and 30th — both big Pallavi
Halcyon days, ₹11,858.31 and ₹10,816.72 — takes the month from ₹3,04,514.33 to
**₹3,27,210.50** and from 4,256 calls to **4,539**. Cost per call falls from
₹69.65 to **₹69.07**: the two closing days bought 283 calls at ₹60.11, cheaper
than the month around them.

**Only the 28th was revised.** Re-pulling all of September found 1–27 byte-identical
on both accounts and Pallavi Kiran unchanged to the paisa (₹1,97,583.42). The 28th
moved up ₹21.14 in total across the five campaigns that started that day. The
published day-28 row also carried **68 calls where the campaign rows sum to 64**;
the campaign figures reconcile against Meta's own account daily total, so 64 is
what the page now shows.

### A campaign was renamed underneath the report

`Halcyon | Call 8585072072 | TS only | All days` now reports as
**`Halcyon | Call 094906 31010 | TS only | All days`**. It is the **same campaign
object** — id `120255796887700348`, same 27 calls on 28 September, spend moved only
by the ₹3.98 that day settled by. The September row is therefore **carried forward
in place under the new name**, not split in two and not duplicated. Note the new
name collides confusingly with the separate `Call 9490631010 | TS+AP | All days`
campaign, which is a different object targeting the same number on different geo.

### October: the price held, the volume did not

₹69.45 a call against September's ₹69.07 — but for 1,834 calls instead of 4,539,
on ₹1,27,364 of call spend instead of ₹3,13,498. **The cheapest line of the whole
report since August is in here**: `Halcyon | ABO | Calls | 7788 + 7272 + 9490 | 600
each` bought **525 calls at ₹37.11**, running 9–17 October and once more on the
24th. It is worth restarting — and worth checking first that its calls last, since
only 5.3% of them reached a minute.

The account stopped twice inside the month (17–20 and 25–28 October) and restarted
on the 29th at a much smaller daily budget. Two days, the 17th and the 25th, carry a
single late-attributed call each on zero spend; those rows are kept deliberately.

### November: a third result type appears

Four days of calls (₹5,245.18, 60 calls) and then nothing. **Over half the month's
money went to campaigns that produce no phone calls**: a new
`Halcyon | ABO | WhatsApp | 6 numbers | 700 each | Telangana regions` campaign took
₹4,160.90 for **56 messaging conversations**, and the Enquiry LP website campaign
₹1,188.62 for 13 custom conversions. The 6th is carried as a row because three
WhatsApp conversations were attributed to it after spend had stopped.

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

## Three result types now — do not merge them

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

**From November there is a third kind: WhatsApp.**
`Halcyon | ABO | WhatsApp | 6 numbers | 700 each | Telangana regions` reports
`results` with indicator `actions:onsite_conversion.messaging_conversation_started_7d`
— messaging conversations. These are **not** phone calls and **not** website leads.

`DAILY_*` has only two spend columns per account, so WhatsApp spend rides in the
`a1WebSpend` / `a1WebLeads` slots with the website-lead spend. That is deliberate and
safe for the one figure that matters: **those columns never touch cost per call**.
It is *not* safe to read the non-call count as one number, so:

- every `campWeb` row names its own event, and November's `webIntro` says plainly
  that the two rows cannot be added;
- the total row of that table prints `mixed` in the event column, and is now
  labelled **All non-call campaigns** rather than *All website-lead campaigns*,
  which stopped being true the day WhatsApp started.

If a future month runs calls, website leads *and* WhatsApp at meaningful size, the
honest fix is a third pair of columns in `DAILY_*`, not more labelling.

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
  campaign listing silently omits them. **This bit again on the 13 Dec pull**: a
  September campaign listing filtered only on `amount_spent > 0` came back
  ₹31,740.53 short, the archived `4 Numbers` campaign missing exactly as before.
  Always filter `effective_status IN [..., "ARCHIVED", "DELETED"]`, or fetch the
  known archived ids directly. On 28 Sep this made ₹31,740.53 of Pallavi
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
  appending. On the 13 Dec pull this caught the 28 Sep revision (+₹21.14) that a
  straight append of the 29th and 30th would have missed.
- **Build the day list from campaign rows as well as account days.** A campaign can
  book a result on a day the account billed nothing — late attribution. October has
  two such days (the 17th and the 25th, one call each) and November one (the 6th,
  three WhatsApp conversations). Taking day numbers from the `ad_account` daily pull
  alone silently drops them, and the month's call count then disagrees with the
  per-campaign totals by exactly those calls.
- **A campaign can be renamed underneath you.** Match on campaign **id**, never on
  name. If a name has changed but the id, the day count and the per-day results
  still line up, it is the same object: rename the `campCalls` row **in place** so
  its history stays with it. `Call 8585072072` → `Call 094906 31010` on
  `120255796887700348` is the worked example.
- **The age table excludes the archived `4 Numbers` campaign.** Meta reports its
  spend by age but returns no per-age `results`, so including it would add ₹31,740
  of spend with none of its 469 calls and make every band's cost per call wrong.
  Leave it out of `age` entirely; the month totals above the table still include it.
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
