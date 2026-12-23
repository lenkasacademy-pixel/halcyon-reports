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
(1–31) and November 2026 (1–5). Every one of them is complete and settled: both
accounts have been dark for weeks, so for the first time this report carries **no
part-day at all**. November is five days long because that is all the account
spent, not because of a cut-off. The range under each tab name is read off that
month's own `DAILY_*` rows at load, so it cannot drift from them.

**Both accounts are currently dark.** Pallavi Halcyon last spent on **5 November
2026** (48 days before this snapshot); Pallavi Kiran last spent on **9 October
2026** (75 days). Nothing in the activity log explains either stop. There is no
December tab because neither account spent a rupee in December.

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

Frozen **23 Dec 2026, 8:00 am IST**. All four months complete and settled.

| | August (1–31) | September (1–30) | October (1–31) | November (1–5) |
|---|---|---|---|---|
| Spent (all campaigns) | ₹3,62,046.60 | ₹3,27,210.50 | ₹1,68,508.95 | ₹10,594.70 |
| Calls placed | 5,144 | 4,539 | 1,834 | 60 |
| Cost per call | **₹59.99** | **₹69.07** | **₹69.45** | **₹87.42** |
| Lasted 20s+ | 1,448 (28.1%) · ₹213.12 | 1,328 (29.3%) · ₹236.07 | 442 (24.1%) · ₹288.15 | 17 (28.3%) · ₹308.54 |
| Lasted 60s+ | 608 (11.8%) · ₹507.57 | 548 (12.1%) · ₹572.08 | 172 (9.4%) · ₹740.49 | 6 (10.0%) · ₹874.20 |
| Pallavi Halcyon | ₹2,18,901.90 / 3,063 / ₹54.02 | ₹1,15,914.55 / 1,971 / ₹58.81 | ₹1,15,623.01 / 1,740 / ₹66.45 | ₹5,245.18 / 60 / ₹87.42 |
| Pallavi Kiran | ₹1,43,144.70 / 2,081 / ₹68.79 | ₹1,97,583.42 / 2,568 / ₹76.94 | ₹11,741.08 / 94 / ₹124.90 | — |
| Website-lead spend | ₹53,443.78 / 332 | ₹13,712.53 / 67 | ₹41,144.86 / 226 | ₹1,188.62 / 13 |
| WhatsApp spend | — | — | — | ₹4,160.90 / 56 |

Every per-call figure is **call-campaign spend only**. August's Pallavi Halcyon
row is total spend with a call-only cost per call — that inconsistency is in the
August figures as published and has been left alone.

### September closed at ₹69.07 (was ₹69.65 at the 28th)

The 29th and 30th were added and the 28th revised up ₹21.14. Pallavi Kiran spent
nothing after the 27th, so every rupee of the new days is Pallavi Halcyon, and
those two days are the restructured account at full tilt: **₹9,214.92 for 167
calls (₹55.18) and ₹7,847.78 for 116 (₹67.65)**, against ₹65.67 on the 28th.
Adding them pulled the month *down* from ₹69.65 to ₹69.07. Of the four
per-number campaigns, **8585072072 was cheapest by a distance** — 117 calls at
₹46.62 over three days, against ₹55.13 (9490631010), ₹65.69 (7272897897) and
₹104.71 (7788091092). Previous cut (1–28 Sep, published 29 Sep): ₹2,96,416.82 ·
4,256 calls · ₹69.65.

### October: the rate held, but a quarter of the budget stopped making calls

₹69.45 a call, almost exactly September's ₹69.07 — but **call volume halved**,
151 calls a day to 73. Two causes, neither a price problem:

1. **₹41,144.86 — 24% of the month — went to website leads** (up from ₹13,713),
   buying 226 contact-good leads at ₹182.06. Blending it into the headline would
   read **₹91.88 a call** instead of ₹69.45. Don't.
2. **Pallavi Kiran effectively stopped.** ₹11,741.08 across five days (5–9 Oct)
   for 94 calls at **₹124.90**, the dearest line of the month, then nothing.

Best line of the month: **Halcyon | ABO | Calls | 7788 + 7272 + 9490 | 600 each**
— **525 calls at ₹37.11** over sixteen days, nearly twice any other campaign's
volume and the cheapest call on either account since August's Age 35+ campaign.
It ran only to the 24th; worth restarting.

### November: five days, then dark — and a third result type

₹87.42 a call on sixty calls across five days. Too small a base to judge, and the
tab says so. What changed is the mix: **call ads took less than half the budget**
(₹5,245 of ₹10,595) and on the 4th took ₹539 against WhatsApp's ₹1,949. A new
**Halcyon | ABO | WhatsApp | 6 numbers** campaign bought **56 conversations for
₹4,160.90, ₹74.30 each**. Then the account stopped and has not spent since.

**Messaging is a third result type and is never merged.** Its spend is out of
every cost per call and out of cost per site lead; it has its own subtotal row
and its own colour band (`--s4`).

## The findings

Cost per call rose **61%** on 10 August: ₹44.82 (2,310 calls on ₹1,03,528) for
1–9 Aug, ₹72.36 (2,834 calls on ₹2,05,075) for 10–31 Aug. Two causes, both real:

1. ₹53,444 — 34% of the Pallavi Halcyon budget from the 10th — moved to
   website-lead campaigns, which do not produce calls.
2. `Halcyon | Calls — Age 35+ | FB only | CBO` (`120254451805720348`) stopped
   after 8 Aug. It returned **410 calls at ₹19.60**, the month's best by a wide
   margin, on ~₹1,000/day. Worth restarting — still ₹0.00 in every month since.

**September (1–30).** ₹69.07 a call, 15% above the August average, tracking
August's second half (₹72.36). The gap is one account: Pallavi Halcyon ₹58.81 a
call, Pallavi Kiran ₹76.94 on 1.7× the spend. `ad set level 3 camp` remains the
standout at **₹45.77** across 1,102 calls; the archived `4 Numbers` campaign did
469 calls at ₹67.68, cheaper than `Kiran | Calls — 3 Numbers | ABO` (₹72.90).
Kiran's two dearest lines, `New Leads Campaign` (₹95.69) and its copy (₹94.47),
both stopped by the 23rd, and the account went dark after the 27th.

**October (1–31).** ₹69.45 — flat against September. The story is mix, not price:
24% of the budget moved to website leads and Pallavi Kiran stopped. See the
Snapshot section above. `ABO | Calls | 7788 + 7272 + 9490 | 600 each` is the best
line since August's Age 35+ campaign: **525 calls at ₹37.11**.

**November (1–5).** ₹87.42 on sixty calls — the dearest reading on the page, but
on five days and three small campaigns. Do not quote it as a trend; the tab's own
copy says the same.

**The minute-long call keeps getting dearer:** ₹497 → ₹503 → ₹512 → ₹526 →
₹543 → ₹546 → ₹564.60 → **₹572.08** (September, final) → **₹740.49** (October)
→ **₹874.20** (November), against August's ₹507.57. September's Kiran lines hold
callers best (4 Numbers ₹460, New Leads ₹480, 3 Numbers ₹484 per 60s call);
Pallavi Halcyon's cheap calls are short (`ad set level 3 camp` ₹664,
`7788- call ads-new` ₹1,825). October's and November's figures rest on 172 and 6
sixty-second calls respectively — read the share, not the price.

## A campaign can be pointed at a different phone number underneath you

**This happened on 6 October 2026 and it is the same class of error the Elixir
report hit in September.** `Halcyon | Call 8585072072 | TS only | All days`
(`120255796887700348`) was renamed to `Halcyon | Call 094906 31010 | TS only |
All days` at 10:14 am. One minute earlier, **all six of its ads had their
creative replaced on the same ad ids** and went Pending Process → Pending Review
→ Active (activity log, Power Editor, actor Abhijeet Lenka).

It is not a rename. It is a **different phone number being advertised by the same
campaign object**, so the campaign's history must be split at the swap date — the
same rule `elixir-reports` uses for a creative swap:

| | Spend | Calls | Each | 20s+ | Per 20s call |
|---|---|---|---|---|---|
| 8585072072 (1–5 Oct) | ₹8,362.02 | 204 | **₹40.99** | 54 | ₹154.85 |
| 094906 31010 (6–24 Oct) | ₹17,216.73 | 167 | **₹103.09** | 35 | ₹491.91 |

**The same campaign's calls got 2.5× dearer the moment the number changed.**
The October tab carries these as two rows and names the swap in its note. The
September tab keeps the row under its name of record, `8585072072`, because all
of that month's delivery predates the swap.

Two further things a reader should know, both on the page:

- **The ad names still say "8585"** even though those ads now dial 9490. Meta
  does not rename ads when their creative is replaced.
- **8585072072 has not been advertised at all since 6 October**, and the account
  now runs two campaigns against 9490631010.

The tell is `ads_account_get_activity_logs` with `event_category: "ad"` — the
campaign-category log alone shows only the rename and looks innocent. **If a
campaign name changed, pull the ad-level log before carrying history forward.**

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

The page names the event on every row and keeps this spend **out of cost per
call**. Blending it in reads ₹70.38 for August and overstates what a call costs —
don't. The same test on October is starker: blending gives **₹91.88** against the
true **₹69.45**, because a quarter of that month's budget bought site leads.

**Messaging campaigns** (Pallavi Halcyon, from 4 Nov 2026) are the third type.
`Halcyon | ABO | WhatsApp | 6 numbers | 700 each | Telangana regions` reports
`results` with indicator `actions:onsite_conversion.messaging_conversation_started_7d`.
Its spend lives in `DAILY` indexes **10 and 11** (`a1MsgSpend`, `a1MsgChats`),
gets its own band colour (`--s4`), its own column pair in the day table and its
own subtotal row under the website-lead table. **A conversation is not a site
lead and neither is a phone call** — nothing on this page adds any two of them
together.

One quirk to expect on messaging: the **daily rows sum to 53 conversations while
the campaign row says 56**. Both are Meta's. The daily figures are what each day
had been credited with; the campaign figure is Meta's own period total, and the
gap is the 7-day attribution tail landing after the campaign stopped. Quote the
campaign figure; the November tab says this in its own words.

## Refreshing

`DAILY_*` rows are
`[day, a1CallSpend, a1Calls, a1WebSpend, a1WebLeads, a2CallSpend, a2Calls, impressions, reachSum, linkClicks, a1MsgSpend, a1MsgChats]`
where `a1` = Pallavi Halcyon, `a2` = Pallavi Kiran. `day` is the day of month.

**Indexes 10 and 11 were added in November 2026** for the first WhatsApp
campaign. They are optional: every reader does `r[10]||0` / `r[11]||0`, so rows
from months with no messaging campaign simply end at index 9 and need no edit.
Only `DAILY_NOV` carries them today. Adding them touched the spend chart's
`spendMax` and `stack`, the tooltip, the day table's header/body/footer and the
legend — if a future month has messaging, nothing further is needed.

**Beware `%g` when you print these rows.** The 23 Dec rebuild wrote
`[22,13435.5,...]` and `[23,13206.7,...]` into `DAILY_OCT` because the generating
script formatted floats with `%g`, which keeps only **6 significant digits** and
silently truncated ₹13,435.46 and ₹13,206.71. The per-day account reconciliation
is what caught it — run that check with `Decimal`, not floats, and compare
**exactly**, not with a tolerance.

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
- **Check the ad-level activity log whenever a campaign name has changed.** See
  *A campaign can be pointed at a different phone number underneath you* above.
- **Adding a month:** one `DAILY_*` array, one `MONTHS` entry, one
  `<button class="tab" data-month=...>`. Nothing else is month-specific. A
  `MONTHS` entry needs `msgSpend` / `msgChats` (0 when there is no messaging
  campaign) and a `campMsg` array (empty when there is none).
- **There is no part-day to exclude any more.** Both accounts are dark, so every
  tab is a settled month. If delivery resumes, the old rule comes back: stop the
  newest tab at the last complete day, because Meta revises the most recent ~48h
  and a live part-day reads as a collapse in spend that is not real.
