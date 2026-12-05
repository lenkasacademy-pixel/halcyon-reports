# Halcyon Pain Management — Meta Ads calls report

Client-facing report for **Halcyon Pain Management**, covering **both** ad accounts:

| Account | ID | What it runs |
|---|---|---|
| Pallavi Halcyon | `1999324147481098` | Call ads + website-lead campaigns + (Nov) one WhatsApp campaign |
| Pallavi Kiran | `694358492762548` | Call ads only |

Live: https://lenkasacademy-pixel.github.io/halcyon-reports/

A single self-contained `index.html` with a **month tab bar** (August /
September / October / November). Figures are baked into the `DAILY_AUG` /
`DAILY_SEP` / `DAILY_OCT` / `DAILY_NOV` arrays and the `MONTHS` object near the
bottom of the file — nothing calls the network.

**Scope: four tabs, and no live part-day at all.** August 2026 (1–31),
September (1–30), October (1–31) and November (1–6). The account **last
delivered on 5 November 2026**, a month before this snapshot, so every day in
this report has long since settled and nothing has to be held back. The page
opens on November, because the stop is the first thing a reader needs. The range
under each tab name is read off that month's own `DAILY_*` rows at load, so it
cannot drift from them.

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

Frozen **5 Dec 2026, 9:10 am IST**, data window **1 August – 6 November 2026**.
Every month is closed.

> **The account has spent nothing since 5 November 2026.** That is the headline,
> not any rate below it. Both accounts are dark: Pallavi Kiran stopped on
> 9 October and Pallavi Halcyon on 5 November. Every campaign on both is
> paused or archived. If the client believes ads are running, that is the
> conversation to have first.

| | Aug (1–31) | Sep (1–30) | Oct (1–31) | Nov (1–6) |
|---|---|---|---|---|
| Spent (all types) | ₹3,62,046.60 | ₹3,27,210.50 | ₹1,68,508.95 | ₹10,594.70 |
| Calls placed | 5,144 | 4,539 | 1,834 | 60 |
| Cost per call | **₹59.99** | **₹69.07** | **₹69.45** | **₹87.42** |
| Lasted 20s+ | 1,448 (28.1%) · ₹213.12 | 1,326 (29.2%) · ₹236.42 | 442 (24.1%) · ₹288.15 | 17 (28.3%) · ₹308.54 |
| Lasted 60s+ | 608 (11.8%) · ₹507.57 | 548 (12.1%) · ₹572.08 | 172 (9.4%) · ₹740.49 | 6 (10.0%) · ₹874.20 |
| Pallavi Halcyon calls | ₹2,18,901.90 / 3,063 / ₹54.02 | ₹1,15,914.55 / 1,971 / ₹58.81 | ₹1,15,623.01 / 1,740 / ₹66.45 | ₹5,245.18 / 60 / ₹87.42 |
| Pallavi Kiran calls | ₹1,43,144.70 / 2,081 / ₹68.79 | ₹1,97,583.42 / 2,568 / ₹76.94 | ₹11,741.08 / 94 / ₹124.91 | — |
| Website leads | — | ₹13,712.53 / 67 | ₹41,144.86 / 226 | ₹1,188.62 / 13 |
| WhatsApp | — | — | — | ₹4,160.90 / 56 |

The per-account rows are **call spend only**; website-lead and WhatsApp spend
sit outside them, which is why they do not add up to the "Spent" row. (August's
Pallavi Halcyon row is total spend with a call-only cost per call — that
inconsistency is in the August figures as published and is left alone.)

### What moved since the last publication (29 Sep 2026)

Two and a half months of data were added and **exactly one published number
changed**:

- **28 September settled up by ₹21.14** (₹8,421.70 → ₹8,442.84) after the last
  publication. It was the live part-day of that snapshot. Its call count did not
  move. Days 1–27 did not move by a paisa, on spend, calls, impressions, reach
  or clicks — two and a half months later, every one still reconciles exactly.
  This is the part-day guard earning its keep: the only figure that moved is the
  only one that had not settled.
- **September gained the 29th and 30th**: ₹17,062.70 for 283 calls at ₹60.29,
  the cheapest stretch of the month, both days Pallavi Halcyon alone.
- October and November are new tabs.

### A campaign was renamed on 6 October

`ads_account_get_activity_logs` (`event_category: "campaign"`) records:

    6 Oct 2026, 10:14 AM   Campaign name updated   (120255796887700348)
    "Halcyon | Call 8585072072 | TS only | All days"
      -> "Halcyon | Call 094906 31010 | TS only | All days"

**Same campaign id, same history** — a phone-number change, not a new campaign.
The September tab previously named it `8585072072`; it now shows the current
name throughout, and the September narrative says so. Unlike the ad-level
rename trap in `elixir-reports`, a campaign has no creative to swap underneath
it, so the history carries forward intact. **Still check the log whenever a
name changes** — the id is what proves it is the same object.

### The archived Pallavi Kiran campaign, still carried by hand

> From 23 Sep the Kiran campaign rows sum to only 33.8% of the account's spend.
> The missing ₹31,740.53 is in `Halcyon | Calls — 4 Numbers | ABO | 22 Sep`
> (`120251289083450425`), which ran 23–27 Sep and is **ARCHIVED**. Archived
> (and deleted) campaigns are **not returned by an unfiltered campaign listing** —
> filter `effective_status IN ["ARCHIVED","DELETED"]` to see them.
>
> **Its calls are derived.** Meta labels it a lead campaign (`results` indicator
> `actions:lead`, "Not available"), though it is a call campaign. Calls =
> `spend / cost_per_action_type:click_to_call_native_call_placed` (request the
> plain `cost_per_action_type` field; the `:subtype` form is rejected). Every day
> divides to a whole number: 76, 111, 102, 93, 87 = **469 calls**.
>
> This refresh re-derived the gap from scratch and landed on the same campaign
> and the same ₹31,740.53 — so the fix is stable, but it is **not automatic**.
> Any future refresh that lists campaigns without the archived filter will
> silently lose it again.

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
   margin, on ~₹1,000/day. It has spent ₹0 ever since.

**September closed at ₹69.07** — 15% above August, on ₹4,895 *more* call spend
for 605 *fewer* calls. The gap is one account: Pallavi Halcyon ₹58.81,
Pallavi Kiran ₹76.94 on 1.7× the spend. `ad set level 3 camp` is the month's
standout at **₹45.77** across 1,102 calls. Pallavi Kiran went dark on the 28th.

**October split in two.** 1–16 Oct ran at **₹60.77** (1,476 calls on ₹89,703),
the best stretch since early August. Then nothing for five days, and 22–24 Oct
cost **₹112.63 a call** (₹33,902 for 301), which drags the month back to ₹69.45.
Delivery ran on only **23 of 31 days**. The month's best line —
`Halcyon | ABO | Calls | 7788 + 7272 + 9490 | 600 each`, opened 9 Oct —
bought **525 calls at ₹37.11**, the cheapest on this report since August's
Age 35+ campaign, and was paused on 24 Oct. **That is the obvious thing to
restart.** Website-lead spend tripled to ₹41,145, a quarter of the month.

**November is five days and a stop.** ₹87.42 a call on 60 calls — the dearest
month here, but far too little volume to read as anything but a direction. The
one new thing is a **WhatsApp campaign** (4–5 Nov, ₹4,160.90, 56 conversations
at ₹74.30), a third result type. Then everything stopped.

**The minute-long call has got dearer every single month:** ₹507.57 → ₹572.08 →
₹740.49 → ₹874.20. It is the one figure on this page that has never reversed.
The Kiran lines hold callers best (4 Numbers ₹460, New Leads ₹480, 3 Numbers
₹484 per 60s call); Pallavi Halcyon's cheap calls are short ones
(`ad set level 3 camp` ₹664, `7788- call ads-new` ₹1,825, and October's cheap
`600 each` campaign ₹696).

**Age bands flip between months and should not be planned against.** September's
cheapest band was 18–24 (₹55.56); October's was 65+ (₹58.07) with 18–24 the
*dearest* at ₹100.43. The stable part is that 25–44 takes ~60% of call spend.

## 20s and 60s calls are derived, not reported

There is **no count field** for call duration. Meta returns only an average cost
per connect, so each figure is:

    calls20s = spend / cost_per_action_type:click_to_call_native_20s_call_connect
    calls60s = spend / cost_per_action_type:click_to_call_native_60s_call_connect

**Every division must land on a whole number** — that is the check that the
derivation is sound. Assert it; if one does not, something is wrong. (Confirmed
for every campaign-period in Sep, Oct and Nov, and for the archived campaign
day by day.) Same method as `o2-reports`.

A day with spend but no `click_to_call_native_60s_*` key genuinely had zero
60-second calls — record 0, do not treat the missing key as an error.

These are derived **per campaign per period**, which is why they appear in the
funnel and the campaign table but not in the day table. Daily duration figures
are possible but need one `cost_per_action_type` pull per account per month with
`time_increment` — large responses, so expect them to spill to a file.

Watch the quality/price trade: `Halcyon | Calls — Age 35+ | FB only | CBO` has
by far the cheapest placed calls (₹19.60) **and** the cheapest 20s calls
(₹91.32), but the worst 60s rate of any campaign (3.4%) — its calls skew short,
so the headline number flatters it. The same trap recurs in October:
`Halcyon | ABO | Calls | 7788 + 7272 + 9490 | 600 each` is the cheapest line on
the report at ₹37.11 a call, but only 5.3% of its calls reach a minute, so it
costs ₹696 per minute-long call. Always quote both.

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
| `Halcyon \| Enquiry LP \| Contact-good lead \| …` (Sep onward) | `offsite_conversion.custom.1564834054962652` |

**WhatsApp campaigns** are new in November — one campaign,
`Halcyon \| ABO \| WhatsApp \| 6 numbers \| 700 each \| Telangana regions`,
reporting `actions:onsite_conversion.messaging_conversation_started_7d`. It took
**39% of November's spend**, which is why it could not be left out of the page:
without it the stacked bars would not sum to the account total. It has its own
`campMsg` table and `msgSpend` / `msgConvos` fields, is rendered in `--s4`
(purple), and the whole `#msg-section` is `hidden` in months that ran none.

The page names the event on every row and keeps website-lead and WhatsApp spend
**out of cost per call**. Blending the website budget in reads ₹70.38 for August
and overstates what a call costs — don't. Classify by the `results.indicator`
a campaign reports, not by its name: the archived `4 Numbers` campaign is named
"Calls" and reports `actions:lead`, and is a call campaign anyway.

## Refreshing

`DAILY_*` rows are
`[day, a1CallSpend, a1Calls, a1WebSpend, a1WebLeads, a2CallSpend, a2Calls, impressions, reachSum, linkClicks, a1MsgSpend, a1MsgConvos]`
where `a1` = Pallavi Halcyon, `a2` = Pallavi Kiran. `day` is the day of month.
**The last two fields were appended in the 5 Dec refresh** for the WhatsApp
campaign — appended, not inserted, so indexes 0–9 keep the meaning every
existing row already had. August's rows carry `,0,0`.

Every day of the month gets a row, including days with no delivery, so the
chart's x-axis is a real calendar rather than a list of active days. The one
exception is November, which ends at the 6th: that is the last day carrying
*anything* (three WhatsApp conversations Meta attributed after spending had
stopped), and the tab label is read off the first and last row, so padding out
to the 30th would make the tab claim a month of delivery that did not happen.

Everything else a tab shows — headline totals, narrative copy, campaign tables,
age rows — lives in the `MONTHS` object keyed `aug` / `sep` / `oct` / `nov`.
**To add a month, add a `DAILY_*` array and a `MONTHS` entry, then add one
`<button class="tab">` with a matching `data-month`.** Nothing else is
month-specific. Set `whole:true` only if the array covers the entire calendar
month — it picks "month average" vs "period average" on the chart.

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
  `time_increment`), **per account per month**, and the archived campaign needs
  its own `object_ids` call or its bands go missing exactly as its day rows do.
  Assert the six bands sum to that month's call total: Sep lands ₹3.55 / 1 call
  short, Oct ₹0.76 / 0, Nov exact — all of it the `Unknown` band, which the page
  omits. Drop a band entirely when it has 0 spend *and* 0 calls (November has no
  18–24 delivery): leaving it in divides 0 by 0 and prints `₹NaN`.
- `reachSum` is the sum of each day's reach and double-counts people across days.
  The de-duplicated per-account figures in `MONTHS[*].reach` / `.freq` come from
  a call *without* `time_increment` (or with `time_increment: "monthly"`, which
  returns all three months in one small response):

  | | Pallavi Halcyon | Pallavi Kiran |
  |---|---|---|
  | Aug | 11,39,310 (2.68) | 6,12,279 (3.25) |
  | Sep | 8,00,412 (2.44) | 8,37,451 (3.09) |
  | Oct | 8,55,599 (2.34) | 90,931 (1.46) |
  | Nov | 82,250 (1.40) | — |

  When an account did not run at all, set its entry to `0` — the Reach tile then
  names the one account that did instead of printing `0.0L`.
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
  `campWeb` and `campMsg` rows are `[name, daysLive, spend, eventLabel, count]`.
  Count a campaign's calls over **every** day in the month, not only the days it
  spent: Meta attributes calls back to days with no delivery, and skipping those
  leaves the campaign table footing short of the month total (it cost 5 calls in
  September and 3 in October before this was fixed).
- **A day can book a result against zero spend.** 17 and 25 October each show
  one call on no call spend; 6 November shows three WhatsApp conversations after
  delivery stopped. Dividing gives ₹0.00, which would win the chart's
  cheapest-day marker and flatten the panel. Both the chart and the day table
  print no cost per call for such a day. The same guard is why the chart's
  "latest" dot walks back to the last day that actually has a cost per call —
  November ends on two rows that do not.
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
- **Check `ads_account_get_activity_logs` (`event_category: "campaign"`) for
  `Campaign name updated` on every refresh.** One campaign was renamed on
  6 Oct 2026; the id is what proves the history belongs to it.
