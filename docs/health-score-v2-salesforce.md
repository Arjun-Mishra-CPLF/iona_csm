# Health Score v2 — CSM-led, from the Salesforce "Customer Health" section

Status: **phase 1 built (2026-12-10).** Accounts with a CSM assessment in Salesforce are scored from it; the rest keep the signal score.
Data checked live in Databricks on 2026-12-09 and 2026-12-10.

**Phase 1, as built:**
- **Notebook:** STEP 3.6 reads the assessment and STEP 5b applies it. New columns: `score_source` (csm / auto), `auto_score`, `csm_status`, `csm_trend`, `csm_source`, `csm_assessed_at`, `csm_assessed_by`, `likely_renewal_pct`.
- **Backend:** for these accounts the health modal shows a "CSM Assessment (Salesforce)" factor. The four signals stay visible as "(flag)" rows marked "Not scored". "Why it moved" reports assessment changes. No frontend change.
- **Defaults chosen pending Misagh** (section 7):
  - The Accelerate picklist counts when there's no Renewal assessment.
  - "Bad" with no STATUS line maps to AMBER.
  - The STATUS line wins over the picklist, so National Grid US's "AMBER → Static --> Green" reads as AMBER.
  - The 77 accounts without an assessment keep the signal score (the user confirmed about 60 tracked accounts is expected), so decision 1 is option (b).
  - Assessments older than 90 days are labelled stale but still count.
  - The reason text is not shown in the app yet (question 11).
- **First run, 2026-12-10:** 133/4/0 → 120/11/6 (Good / At Risk / Critical). 60 accounts are scored from an assessment and 16 change category.

---

## 1. TL;DR

- **The data is already in Databricks.** Fivetran syncs the Salesforce Account object into `workspace.salesforce.account`, and it synced today. All the Customer Health fields in the screenshot are there, so we need **no new integration**. Salesforce access is only needed to understand field definitions and picklists.
- **Today's score doesn't agree with the CSM team.** On 2026-10-01, before the Pendo outage and two weeks after the CSM entries were written, the app flagged **2 of the 15** accounts the CSMs rate AMBER or RED. RED accounts like SoCalGas, TECO, BRK, Houston Metro and CNRL scored **90–100 ("Good")**. The score has put **0 accounts in "Critical"** on every date sampled since September.
- **The current score is also broken right now.** Pendo was **retired on 2026-10-07** and replaced by **Sumo Logic** (see section 3b), but IONA still reads the frozen Pendo tables.
  - From about 6 November roughly 40 accounts showed "At Risk" because their recent usage read as zero.
  - Since 7 December the Pendo factor has dropped out entirely, and **136 of 137** accounts are "Good".
  - Neither picture is real.
- **Proposal:** the score comes from the CSM's own RAG status and trend in Salesforce. It maps onto the existing 0–100 bands, so every downstream consumer keeps working. Pendo, Freshdesk and Gong stop deducting points and become **early-warning flags** shown next to the CSM's assessment.
- **Coverage is the main gap.** **60 of 138** active customers have an assessment today, and **36 of the 62** with a renewal due in the next 12 months.

---

## 2. How the health score works today

**Formula:** `100 − (renewal + Pendo + Freshdesk + Gong deductions)`.
Categories: **≥70 Good**, **40–69 At Risk**, **<40 Critical**. The UI shows these as Healthy, Needs Attention and At Risk ([healthLabels.ts](../frontend/src/utils/healthLabels.ts)).

| Factor | Signal | Max deduction (stored score) |
|---|---|---|
| Contract renewal | Days to nearest open renewal (`fct_contracts`), scaled by that renewal's share of ARR | 20 |
| Pendo usage | Active visitors, last 30 days vs the 30 days before (joined on account *name*) | 35 |
| Freshdesk | Open Urgent / High tickets (joined on account *name*) | 30 |
| Gong | Tracker keyword hits over 90 days (competitor / pricing vs champion / value) | 15 |

**Where it runs:** the daily notebook [CustomerHealthScore.py](../notebooks/CustomerHealthScore.py) writes `silver.silver_layer.account_health_scores_history`. The app reads the latest `score_date`.

**Who uses it:** accounts list and filters, dashboard KPI counts and "usage decline" KPI, health trend chart, distribution-change view with "why it moved" text, weekly AI summaries ([compute_weekly_summaries.py](../notebooks/compute_weekly_summaries.py)), email digests and daily-change alerts (emailing branch), QBR deck/PDF ([qbr_generator.py](../backend/app/services/qbr_generator.py)).

### Problems found

1. **It doesn't separate healthy from at-risk accounts.** On a normal day (2026-10-01) it rated 126 of 129 accounts Good and 0 Critical. Missing data counts as no deduction, so an account with no Pendo, Freshdesk or Gong data scores 100.
2. **Renewal proximity is treated as ill health.** A GREEN account becomes "less healthy" just because its renewal date is getting close.
3. **There are five copies of the formula, each with different weights.**

   | Copy | Renewal | Pendo | Freshdesk |
   |---|---|---|---|
   | Notebook, the stored score ([CustomerHealthScore.py:245](../notebooks/CustomerHealthScore.py:245)) | 20/15/10/4 × nearest/total ARR | 35/30/22/10, 18 if no activity | 18 + 4/high, cap 30 |
   | Live calc ([databricks.py:721](../backend/app/services/databricks.py:721)) | 25/18/12/5 × a different materiality weight | 40/35/25/12, 20 | 20 + 5/high + 10 if negative sentiment, cap 35 |
   | Breakdown shown next to the stored score ([databricks.py:1057](../backend/app/services/databricks.py:1057)) | 25/18/12/5, unscaled | 40/35/25/12, 20 | 20 + 5/high, cap 35 |
   | "Why it moved" text ([databricks.py:1618](../backend/app/services/databricks.py:1618)) | 25/18/12/5 | 40/35/25/12, 20 | 20 + 5/high (no Gong) |
   | KPI fallback SQL ([databricks.py:1866](../backend/app/services/databricks.py:1866)) | 25/18/12/5 | — | 15 + 5/high |

   The factor bars in the health modal therefore often don't add up to the score shown on the badge. The labels claim maxima of 20/35/30/15.
4. **The Account Detail page shows a hard-coded score.** `HealthBreakdown(overall_score=74, …)` at [databricks.py:5472](../backend/app/services/databricks.py:5472) gives every real account a 74 in its header and Health widget.
5. **Dead or broken helpers.**
   - `_get_health_scores_sql` ([databricks.py:1994](../backend/app/services/databricks.py:1994)) is never called.
   - `_derive_primary_signal_from_health` ([databricks.py:1387](../backend/app/services/databricks.py:1387)) maps the factor names "Renewal", "Engagement" and "Support", which no longer exist, so it always falls through.
   - `_derive_health_score` (an older renewal-days-only rule) still drives health on account-by-id ([databricks.py:3330](../backend/app/services/databricks.py:3330)) and the CSM accounts list ([databricks.py:7173](../backend/app/services/databricks.py:7173)).
6. **It depends on fragile pipelines.** Pendo and Freshdesk are joined by `lower(trim(name))`. When a source changes, as with the Pendo-to-Sumo switch on 2026-10-07, the score quietly swings for the whole portfolio and nothing alerts anyone.

---

## 3. What Salesforce gives us

Table: `workspace.salesforce.account`. Fivetran adds `_c` in place of Salesforce's `__c` suffix. There are **three parallel field sets**, and only the first two are being used.

| Screenshot label | Renewal set | Accelerate set | Generic set |
|---|---|---|---|
| Health Relationship (Good/Bad) | `renewal_health_relationship_c` — **50** | `accelerate_health_relationship_c` — **31** | — |
| Reason for … Health (long text) | `reason_for_renewal_health_c` — **51** | `reason_for_accel_health_c` — **24** | `reason_for_health_c` — 0 |
| Likely Renewal (number) | `likely_renewal_c` — 1 | `likely_accelerate_renewal_c` — **25** (values 0/30/70) | — |
| Risk 1–3 | `renewal_risk_1..3_c` — 1 | `accel_risk_1..3_c` | `risk_1..3_c` — 0 |
| 1st–3rd Focus Area | `renewal_1_st..3_rd_focus_area_c` — 1 | `accel_1_st..` | `x_1_st..` — 0 |
| Renewal Start / End Date | `renewal_start_date_c` 0, `renewal_end_date_c` 1 | — | — |
| Can be used for Reference | `can_be_used_for_reference_c` — 2 | `can_be_used_for_accelerate_reference_c` | — |
| (audit) | `account_health_last_updated_c`, `account_health_updated_by_c` — shared by both sets | | |

Counts are non-null rows out of 6,378 Salesforce accounts.

### What the data looks like

- **Renewal health** follows the North America template: `ACCOUNT TEAM / STATUS / DELIVERY / EXEC ENGAGEMENT / RENEWAL/EXPANSION / OPEN ISSUES / NEXT ACTIONS`.
  - The **STATUS line carries a real RAG plus a trend**, e.g. `STATUS: RED ▼ Declining` or `GREEN → Static`. 48 accounts have one: **31 GREEN, 10 AMBER, 7 RED**; 6 Declining and 3 Improving.
  - Wording drifts in places: `AMBER improving` with no arrow, and `AMBER → Static --> Green`.
  - Not every entry has every section. NEXT ACTIONS appears in about half.
- **The Good/Bad picklist is coarser than the STATUS line.** GREEN is always Good and RED is always Bad. AMBER is split: 7 Bad (PG&E, Eversource, Duke Dx and Transmission, BPA-T, YVR, PNM) and 3 Good (National Grid US, COPEL, AEP).
- **Accelerate health** is a dated running log about the services engagement: SUN consumption, success plans, advisors. It comes with a renewal probability (0/30/70). The UK entries (Matt Bather, 1 Dec) are Accelerate only and don't use the template.
- **Freshness.** About 40 entries were bulk-entered on **2026-09-17** (Agnes Kjaergaard). The rest came in on 9–10 Nov, 23 Nov and 1 Dec. One timestamp covers both sets, so we can't tell which one was edited.
- **No Salesforce field history.** None of these fields is tracked in `account_history`. Our own daily snapshot would be the only source of trend history.
- **Account hierarchy.** "Duke Energy" (the screenshot account `0016000001A6K9yAAF`) is the **parent**, which is **not in IONA**. Its children, Duke Dx and Duke Transmission, carry their own AMBER entries with near-duplicate text.
  - Also not in `dim_customers`: Hydro Québec, WGL, AEP, Scotia Gas Networks, and the Acme training account.
  - COPEL has an entry but is `Churn` in the app.
- **Text sensitivity.** The notes name customer staff and include candid commentary such as "churn flagged explicitly" or "quite mad at us because of the price increase".

---

## 3b. Usage data: Pendo has been replaced by Sumo Logic

**Pendo is retired, not broken.** The raw Fivetran `workspace.pendo.event` table last synced on 2026-10-07 at 08:31 UTC. Weekday volume was normal right up to the end (about 150k events a day). The nightly jobs still rebuild the silver Pendo tables, but they have no new rows after 10-07.

**What replaced it.** Sumo Logic, which collects the IIS web-server logs from each customer's hosted environment:

| Table | Created | What it is |
|---|---|---|
| `workspace.default.sumo_iis_access_logs`, `sumo_iis_login_events` | 2026-09-22 | Raw IIS access and login logs |
| `silver.silver_layer.sumo_master_enriched` | 2026-10-07 | Logs with `resolved_account_id` (Salesforce ID), `environment_guess`, `user`, `match_confidence` |
| `silver.silver_layer.dim_sumo_account_customers` | 2026-10-19 | Collector → account mapping, internal flag, first/last event date |

History is backfilled to 2026-02-21, and the tables refresh daily.

### How Sumo compares with Pendo

- **Better coverage.** 90 of 138 app customers are mapped (75 active in the last 7 days). Pendo covered 52.
- **No name matching.** Sumo joins on the Salesforce account ID instead of a fuzzy name match.
- **Not a drop-in for Pendo's numbers.** In 1 Sep – 6 Oct (weekdays, both feeds live, 42 accounts in both):
  - Sumo's daily distinct users correlate only **0.53** with Pendo's active visitors.
  - The median account shows **0.77×** Pendo's count: 438 vs 645 daily users in total.
  - Use Sumo for **within-account trends**, not for comparing absolute numbers with the old Pendo history.
- **Service accounts need filtering.** Over the last 30 days, 13 service-style users generated about 6% of production log rows. Real users are emails (3,365) or plain usernames (2,450).
- **No feature or page analytics.** Sumo has URL paths (`cs_uri_stem`) but no Pendo-style feature or page events. The Usage widget's feature and page tabs can't be rebuilt one-for-one.
- **Personal data.** The logs hold user names, emails and client IPs. IONA should only read aggregated counts.

### Everything in IONA that still reads Pendo, now frozen at 2026-10-07

| Consumer | Where |
|---|---|
| Health score (notebook UDF) | [CustomerHealthScore.py:129](../notebooks/CustomerHealthScore.py:129) |
| Health score (backend live calc) | `calculate_health_score_detail` and the batch helpers in `databricks.py` |
| "Usage decline" KPI | `_get_usage_decline_count_from_precomputed` |
| Account page Usage widget | `_fetch_pendo_usage` ([databricks.py:3946](../backend/app/services/databricks.py:3946)), `UsageTrendWidget.tsx` |
| Weekly AI summaries | [compute_weekly_summaries.py:17](../notebooks/compute_weekly_summaries.py:17) |
| QBR usage slides | `qbr_generator.py` |
| Email usage-change alerts | `get_pendo_usage_changes_for_notification` (emailing-features branch) |

---

## 4. Proposed v2 model

### 4.1 The CSM assessment is the score

Resolve one **CSM status** per account. Use the first source that exists:

1. **Dedicated RAG and Trend picklists**, if Salesforce adds them. This is the preferred option.
2. The **STATUS line** parsed from `reason_for_renewal_health_c`.
3. The `renewal_health_relationship_c` picklist: Good → GREEN, Bad → RED. Mark the source as "picklist only".
4. The Accelerate set (`accelerate_health_relationship_c`), *if Misagh confirms it should count*. Today this would cover the 15 IONA accounts that have only Accelerate. They are mostly UK, EU and APAC accounts, e.g. Portsmouth Water, Cadent, SGN and Teréga.
5. Otherwise **Not assessed**.

Map RAG and trend onto the existing 0–100 bands. The thresholds, KPI counts, trend chart, emails and weekly summaries then keep working unchanged.

| CSM status | ▲ Improving | → Static | ▼ Declining | Stored category | UI label |
|---|---|---|---|---|---|
| GREEN | 95 | 85 | 75 | Good | Healthy |
| AMBER | 65 | 55 | 45 | At Risk | Needs Attention |
| RED | 35 | 25 | 15 | Critical | At Risk |

The number is only for sorting and charts, so it carries no false precision. The **category is exactly what the CSM said**.

### 4.2 Freshness

`account_health_last_updated_c` older than **N days** (proposal: 90, to confirm with CS) adds a **Stale** tag and puts the account on a "needs re-assessment" list. The status itself stays. Today most of the North America entries are about 83 days old.

### 4.3 Machine signals become early-warning flags, not deductions

These are computed in the same daily job, shown as chips next to the assessment, and **never change the score**:

- Open **Urgent** Freshdesk ticket.
- **Usage down ≥50%.** Use Sumo, not Pendo: distinct production users, excluding internal and service accounts, last 30 days vs the 30 before, per `resolved_account_id`. Only raise it when the feed's latest event is under 2 days old, so a feed outage can't trigger false alarms.
- **Renewal ≤ 90 days** and status not GREEN, or not assessed.
- **Assessment stale.**
- **Conflict:** the CSM says GREEN but a red flag fires. Shown as "Review assessment".

The Gong tracker-hit factor is dropped. Keyword hits are a weak signal, and the Gong widget stays on the account page.

### 4.4 Show the assessment, not factor bars

- Parse the reason text into its sections and show a **CSM Assessment card**. It goes in the health modal and the Account Detail header, replacing the hard-coded 74. Show status, trend, who updated it and when, likely renewal %, and the sections.
- Feed the same sections to the weekly-summary prompt and the QBR "Health" slide.
- Detect status changes from our daily snapshot. These replace the "score moved" alerts.

### 4.5 History table

Keep `account_health_scores_history`; its past history is still useful.

- Add `csm_status`, `csm_trend`, `csm_source`, `assessed_at`, `assessed_by`, `likely_renewal_pct`, `flags` and `scoring_version = 'csm-v2'`.
- Mark the cutover date on the trend chart, because scores will jump that day.

---

## 5. What gets deprecated

| Item | Where | Action |
|---|---|---|
| Renewal-proximity deduction and ARR materiality | notebook steps 1–1b; `_renewal_tier_deduction_and_detail`, `_materiality_renewal_adjustment` ([databricks.py:435–524](../backend/app/services/databricks.py:435)) | **Delete.** The renewal date stays as a column and a flag. |
| Pendo / Freshdesk / Gong deductions | notebook steps 2–3.5 and the UDF ([CustomerHealthScore.py:129–331](../notebooks/CustomerHealthScore.py:129)) | **Replace** with the flags in 4.3 |
| Live per-account recalculation | `calculate_health_score_detail`, `_get_pendo_engagement_metrics`, `_get_freshdesk_support_metrics`, `_get_all_pendo_metrics_batch`, `_get_all_freshdesk_metrics_batch` ([databricks.py:721](../backend/app/services/databricks.py:721), 1193–1485) | **Delete.** Health always comes from the snapshot. |
| Factor reconstruction / "why it moved" | `_reconstruct_health_factors`, `_explain_health_movement` ([databricks.py:1057](../backend/app/services/databricks.py:1057), [1618](../backend/app/services/databricks.py:1618)) | **Replace** with a status-change diff ("AMBER → RED, updated by X") |
| KPI fallback estimate | `_calculate_at_risk_count_by_health_score` fallback SQL ([databricks.py:1866](../backend/app/services/databricks.py:1866)) | **Delete** the fallback; keep the precomputed read |
| Dead code | `_get_health_scores_sql` ([databricks.py:1994](../backend/app/services/databricks.py:1994)) | **Delete** |
| Old rules | `_derive_health_score`, `_derive_primary_signal`, `_derive_primary_signal_from_health` | **Delete.** Account-by-id and the CSM list read the snapshot instead. |
| Hard-coded `HealthBreakdown(74)` | [databricks.py:5472](../backend/app/services/databricks.py:5472) and the HealthScoreWidget | **Replace** with the CSM Assessment card |
| Renewal Health Insight drawer + LLM narrative | `get_renewal_health_insight`, `_llm_renewal_narrative` ([databricks.py:574–720](../backend/app/services/databricks.py:574)), `RenewalHealthInsightDrawer.tsx` | **Repurpose:** show the Salesforce Reason text instead of a materiality narrative |
| Health modal factor bars and Pendo/Freshdesk/Gong chips | [AccountTable.tsx](../frontend/src/components/AccountTable.tsx) (~lines 198–480) | **Replace** with the assessment card plus flags |
| QBR "Health Score Breakdown" slide | [qbr_generator.py:410](../backend/app/services/qbr_generator.py:410) | **Replace** with the assessment sections |
| "Usage decline" KPI read from the health table | `_get_usage_decline_count_from_precomputed` | **Move** to the Pendo flag |

**Stays:** the daily snapshot job and table (repurposed), the Good / At Risk / Critical categories and their labels, and the Pendo usage, Support and Gong *widgets* on the account page.

That is roughly **1,400 lines** out of `databricks.py`, about 200 out of the notebook, and one fewer copy of the formula to keep in sync. Per the deploy notes, dev (Aqeel's folder, root `app/`) and prod each need the change.

---

## 6. Decisions needed (Arjun)

1. **Accounts with no assessment (78 of 138).**
   - **(a)** Show "Not assessed" (grey) plus flags. This is honest and pushes adoption.
   - **(b)** Keep the old signal score as an "Auto" fallback until coverage is high. This means keeping most of section 5 alive for longer.
   - Recommendation: **(a)**.
2. **Keep the 0–100 number** (banded as in 4.1) **or show RAG only?** Recommendation: **keep the banded number** so existing consumers don't break.
3. **Machine signals: flags or gone?** Recommendation: **flags** (4.3).
4. **Pendo was replaced by Sumo on 2026-10-07, but IONA was never switched over** (section 3b). This needs fixing regardless of v2.
   - **Interim fix (written 2026-12-09):** today's score now takes usage from Sumo. The daily notebook was deployed on 2026-12-09; the backend is not deployed yet.
     - Distinct Production users, service accounts excluded, joined on the Salesforce ID.
     - No usage deduction when the previous 30 days had fewer than 5 users, or when the feed is more than 2 days stale.
     - Simulated on 2026-12-09: 136/1/0 → 133/4/0 (Good / At Risk / Critical). Canadian Natural, E-REDES Portugal and Black Hills move to At Risk.
     - **First Sumo snapshot (2026-12-10): 133/4/0.** The At Risk accounts are Canadian Natural, E-REDES Portugal, Black Hills and Abbott Products Operations AG.
       - 27 accounts lose usage points: 1 × −30, 8 × −22 and 18 × −10.
       - 7 of those deductions come from a change of only 1–2 users on a baseline of 5–9. If that proves noisy, raise `MIN_USAGE_BASELINE` or require a minimum absolute drop.
   - **Bigger job:** move the Usage widget, weekly summaries, QBR and email alerts over to Sumo.
   - **Open question:** who owns the Sumo pipeline and its account mapping?

## 7. Questions for Misagh (Salesforce / CS side)

The full wording is the Teams draft in section 9.

1. Should the Renewal set or the Accelerate set drive the score (or both, worst-of)?
2. Can Salesforce add RAG and Trend picklists, or is the STATUS line the source of truth?
3. What coverage is planned, for which segments, and by when?
4. What refresh cadence is expected, and when should an entry count as stale?
5. Who owns each entry?
6. Will the template be standard everywhere? (The UK and Accelerate entries are running logs.)
7. Will Risk, Focus Area, Likely Renewal and Reference be filled in, and what are their picklist values?
8. Should Renewal Start/End dates override the Finance contract dates?
9. Which level is the source of truth: parent or child account?
10. Can field history tracking be turned on for these fields?
11. Can the text be shown to all IONA users and used in AI summaries and emails?

## 8. Rollout sketch

1. **Now:** send the questions; make the decisions in section 6.
2. **Shadow:** a `csm_health_assessment` view (parsed Salesforce fields) plus a side-by-side page of the old score vs the CSM status. Share it with CS.
3. **Switch:** the notebook writes v2 into the same table; the backend reads the new columns; the UI gets the assessment card. Mark the cutover on the trend chart.
4. **Clean up:** delete everything in section 5; update the weekly summaries, QBR and email templates.

---

## 9. Teams message to Misagh (draft)

> Hi Misagh 👋
>
> We want to make the new **Customer Health** section in Salesforce (Renewal Health, Reason for Renewal Health, etc.) the main input for the IONA health score. It would replace most of the current Pendo / Freshdesk / Gong formula. The good news is that these fields already sync into our Databricks, so no new integration is needed. Before we build anything, I have a few questions so we read the data the way your team means it:
>
> **What should drive the score**
> 1. **Renewal vs Accelerate.** Each account has two assessments, Renewal Health and Accelerate Health. Which one should drive the IONA score, or should we show both? If they disagree, which wins? (e.g. SoCalGas is Renewal = Bad but Accelerate = Good)
> 2. **Good/Bad vs Red/Amber/Green.** The picklist only has Good/Bad, but the notes start with "STATUS: RED / AMBER / GREEN" plus a trend (▲ / → / ▼). For AMBER accounts the picklist is split: PG&E, Eversource and Duke are "Bad", while National Grid US and COPEL are "Good". Could we add two picklists, **Health Status (Green/Amber/Red)** and **Trend (Improving/Static/Declining)**? Then we wouldn't have to read it out of free text. If not, should we treat the STATUS line as the source of truth?
>
> **Coverage and freshness**
> 3. Right now **60 of our 138** active customers have an assessment, including 36 of the 62 with a renewal in the next 12 months. Is the plan to cover everyone, or only certain regions/segments? Is there a target date?
> 4. Most of the NA entries were last updated on **17 Sep**. How often should they be refreshed (monthly / quarterly / ahead of each renewal)? After how many days should IONA flag one as out of date?
> 5. Who owns keeping them current? Each CSM, or Agnes / Matt centrally?
>
> **Structure**
> 6. Is the ACCOUNT TEAM / STATUS / DELIVERY / EXEC ENGAGEMENT / RENEWAL-EXPANSION / OPEN ISSUES / NEXT ACTIONS template the standard going forward? The UK entries and the Accelerate notes are dated running logs instead. We'd like to show each section separately in the app, so the same template everywhere would help a lot.
> 7. Risk 1–3, Focus Area 1–3, Likely Renewal, Renewal Start/End Date and Can be used for Reference are almost all empty right now. Will they be filled in? What are the allowed values for Risk and Focus Area? Is Likely Renewal a % (we see 0 / 30 / 70)?
> 8. Should Renewal Start/End Date override the Finance contract dates we use today, or is it just for information?
>
> **Account hierarchy**
> 9. Duke Energy is filled in at the parent (RED) and also on Duke Dx and Duke Transmission (AMBER, with very similar text). IONA works at the child-account level, and the parent isn't one of our customer accounts. Which level is the source of truth: should we roll up, roll down, or only use children?
>
> **History and visibility**
> 10. Salesforce field history isn't on for these fields, so we can't see when an account went from AMBER to RED. Could your SF admin turn on history tracking for the health picklists? We'll also snapshot daily on our side.
> 11. The notes are quite candid: they name customer contacts and say things like "churn flagged" or "mad about the price increase". IONA is open to a wide internal audience, and we'd also use the notes in the weekly AI summaries and email digests. Is that OK, or should the full text be visible to CS only?
>
> Happy to do a quick 20-min call instead if that's easier. Thanks!
