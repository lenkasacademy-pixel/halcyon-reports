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

**Scope: four tabs, every one of them a closed month.** August, September,
October and November 2026, all complete. There is **no part-day on this page at
all**: nothing has been delivered on either account since 5 November, so the
usual rule — stop at the last settled day, because Meta keeps revising the most
recent ~48h — costs nothing here. The range under each tab name is read off that
month's own `DAILY_*` rows at load, so it cannot drift from them.

> **Both accounts are dark.** The last rupee was spent on 5 Nov 2026; at the
> 3 Dec snapshot that is 28 days with no delivery and every campaign paused.
> Confirmed, not inferred: an account-level pull for 1 Nov – 3 Dec returns one
> November row and **no December row at all** on Pallavi Halcyon, and nothing
> whatsoever on Pallavi Kiran after 9 Oct. Re-check this before assuming the
> report is simply stale.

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

Frozen **3 Dec 2026, 8:45 am IST**, data window **1 Aug – 30 Nov 2026**.

| | August (1–31) | September (1–30) | October (1–31) | November (1–30) |
|---|---|---|---|---|
| Spent | ₹3,62,046.60 | ₹3,27,210.50 | ₹1,68,508.95 | ₹10,594.70 |
| Calls placed | 5,144 | 4,539 | 1,834 | 60 |
| Cost per call | **₹59.99** | **₹69.07** | **₹69.45** | **₹87.42** |
| Lasted 20s+ | 1,448 (28.1%) · ₹213.12 | 1,328 (29.3%) · ₹236.07 | 442 (24.1%) · ₹288.15 | 17 (28.3%) · ₹308.54 |
| Lasted 60s+ | 608 (11.8%) · ₹507.57 | 548 (12.1%) · ₹572.08 | 172 (9.4%) · ₹740.49 | 6 (10.0%) · ₹874.20 |
| Website leads | ₹53,443.78 / 332 | ₹13,712.53 / 67 | ₹41,144.86 / 226 | ₹1,188.62 / 13 |
| WhatsApp | — | — | — | ₹4,160.90 / 56 |
| Pallavi Halcyon calls | ₹2,18,901.90 / 3,063 / ₹54.02 | ₹1,15,914.55 / 1,971 / ₹58.81 | ₹1,15,623.01 / 1,740 / ₹66.45 | ₹5,245.18 / 60 / ₹87.42 |
| Pallavi Kiran calls | ₹1,43,144.70 / 2,081 / ₹68.79 | ₹1,97,583.42 / 2,568 / ₹76.94 | ₹11,741.08 / 94 / ₹124.91 | — |

Every account row from September on is **call spend only**; website-lead and
WhatsApp spend sits outside it. August's Pallavi Halcyon row is total spend with
a call-only cost per call — that inconsistency is in the August figures as
published and is left alone.

All figures are **ex-GST** (Meta bills 18% GST on top in India). Unlike
`o2-reports`, this page does not show a GST-inclusive billed total — if the
client asks for one, add it, don't silently change the per-call numbers.

**September was revised.** The published cut covered 1–28 Sep only
(₹3,04,514.33 · 4,256 calls · ₹69.65). Days 29–30 are new, and **28 Sep moved up
by ₹18.45** (₹4,447.54 → ₹4,465.99, calls unchanged at 68) as Meta settled what
had been the part-day. Expect that: do not treat a changed historical day as a
build error without checking the account pull first.

### A campaign was repurposed, not replaced

Campaign `120255796887700348` ran as `Halcyon | Call 8585072072 | TS only | All
days` in September and was **renamed on 6 October** to carry 094906 31010. It is
the same campaign object with unbroken history, so it appears under its
September name on the September tab and its October name on the October tab.
Confirmed in the account activity log, not guessed. **Do not "fix" this into one
name** — relabelling September's rows with the October name would attribute
September's spend to a phone number that was not being advertised then. This is
the same trap the `elixir-reports` README documents for renamed ads.

### The findings

Cost per call rose **61%** on 10 August: ₹44.82 (2,310 calls on ₹1,03,528) for
1–9 Aug, ₹72.36 (2,834 calls on ₹2,05,075) for 10–31 Aug. Two causes, both real:
₹53,444 moved to website-lead campaigns, and `Halcyon | Calls — Age 35+ | FB
only | CBO` — **410 calls at ₹19.60**, the best rate this report has ever seen —
stopped after 8 Aug and has never restarted.

**The restructure on 28 Sep worked.** Splitting the budget into one campaign per
clinic number bought calls at ₹61.34 over 28–30 Sep against ₹69.72 for the three
weeks before. Within those four, 8585072072 ran at ₹46.62 and 7788091092 at
₹104.71 — same clinic, same three days, more than double the cost.

**Consolidation then beat splitting.** October's standout is
`Halcyon | ABO | Calls | 7788 + 7272 + 9490 | 600 each`: **525 calls at ₹37.11**,
less than half what the separate per-number campaigns paid over the same days
(₹68.94–₹96.81). It is the cheapest line since the ₹19.60 campaign in August.
If delivery restarts, restart with this structure.

**October ran in four pieces.** 1–16 Oct at ₹60.77 (the best sustained stretch
since early August), nothing 17–21, ₹112.63 over 22–24, nothing 25–28, then a
₹500/day restart at ₹68.36. Pallavi Kiran spent its last ₹11,741 on 5–9 Oct at
₹124.91 a call and has been dark since.

**The minute-long call has got dearer every single month:** ₹507.57 (Aug) →
₹572.08 (Sep) → ₹740.49 (Oct) → ₹874.20 (Nov). That is **+72% in three months**
and it is the only unbroken trend on this page. The 20s+ rate fell too, from
29.3% in September to 24.1% in October.

**A WhatsApp pilot, then silence.** On 4–5 Nov a new campaign —
`Halcyon | ABO | WhatsApp | 6 numbers | 700 each | Telangana regions` — took
₹4,160.90, **39% of November**, for 56 conversations at ₹74.30. That is cheaper
than a phone call (₹87.42) or a site enquiry (₹91.43), but it is two days and a
different kind of contact, so it is a pilot and not a result. Everything stopped
on 5 Nov.

### WhatsApp is a third result type — the page keeps it separate

A WhatsApp conversation is **not** a call and **not** a site lead. It is carried
in two **optional** `DAILY_*` columns that exist only on days with messaging
spend:

    [..., linkClicks, a1MsgSpend, a1MsgConversations]
       index 9          index 10        index 11

Read them as `(r[10]||0)` and `(r[11]||0)` — every chart, table, tooltip and
total already does, so **a month without messaging needs no change**. The month
entry carries `msgSpend` / `msgConvs` / `msgTitle` / `msgIntro` / `campMsg`; set
`msgSpend: 0` and the whole WhatsApp section, its chart band, its legend entry
and the two day-table columns disappear on their own. `--s4` (violet) is the
series colour, defined in all three theme blocks.

**The legend is computed from the daily rows**, one entry per series that
actually has spend, so it can never promise a band the chart does not draw —
that is why November shows no Pallavi Kiran entry. Don't hand-edit it.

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

From 28 Sep a fifth campaign, `Halcyon | Enquiry LP | Contact-good lead`,
optimises a **custom conversion** (`offsite_conversion.custom.1564834054962652`)
— a different event again. It is the only website-lead campaign still running by
October, so October's two rows finally compare with each other.

**Messaging campaigns** (November, Pallavi Halcyon) report
`onsite_conversion.messaging_conversation_started_7d`. A third kind of contact
at a third price — never added to either of the others.

The page names the event on every row and keeps all non-call spend **out of cost
per call**. Blending the website-lead budget in reads ₹70.38 for August and
overstates what a call costs — don't.

## Refreshing

`DAILY_*` rows are
`[day, a1CallSpend, a1Calls, a1WebSpend, a1WebLeads, a2CallSpend, a2Calls, impressions, reachSum, linkClicks]`
where `a1` = Pallavi Halcyon, `a2` = Pallavi Kiran. `day` is the day of month.
Two further columns, `a1MsgSpend` and `a1MsgConversations`, are **optional** and
present only on days that had messaging spend — see the WhatsApp section above.

Everything else a tab shows — headline totals, narrative copy, campaign tables,
age rows — lives in the `MONTHS` object keyed `aug` / `sep` / `oct` / `nov`.
**To add a month, add a `DAILY_*` array and a `MONTHS` entry, then add one
`<button class="tab">` with a matching `data-month`.** Nothing else is
month-specific.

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
  `time_increment`). Assert each campaign's age rows sum to its month total. An
  `Unknown` band is omitted from the age table: ₹1.93/1 call in August, ₹3.55/1
  in September, ₹0.74/0 in October. September's six bands therefore show 4,538
  calls against the month's 4,539, and ₹1.00 less than its call spend — Meta's
  own breakdown rounding plus that one unknown-age call. The page totals the
  table from its own rows, so nothing on it is wrong; don't force the figures.
- **A zero-spend day can still carry a 20s connect.** On 20 and 27 Sep a
  campaign that spent ₹0 recorded a connect attributed back from earlier
  delivery, and `cost_per_action_type:...20s_call_connect` is `0` on those rows,
  so division recovers nothing. Count one per such row. That rule takes
  September from 1,326 to **1,328**, which is exactly Meta's own month figure —
  and it independently reproduces the 28 that the previously published page
  showed for `7788- call ads-new – Copy`. A missing key still means zero; it is
  only a *present but zero* cost with no spend that means one.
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
