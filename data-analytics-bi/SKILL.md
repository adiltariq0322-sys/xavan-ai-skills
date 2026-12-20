# Data Analytics & Business Intelligence — Production Skill (Adil / Xavan)

Use when: building a client dashboard or report, Excel/Power BI/SQL analysis,
data cleaning, KPI definition, school/EverShine reporting, or DigiSkills Data
Analytics revision. Source: DigiSkills Data Analytics and Business Intelligence,
**100% in two batches** (DSTP3.0-Batch-01 and Batch-02, LMS-verified
2026-12-20), 178 topics, instructor Jahangir Sachwani. Pairs with Deloitte
Data Analytics Forage virtual experience (Dec 2026) — **that is a job
simulation, not Deloitte employment and not a formal certification; never
present it as either.**

## Evidence limit (honest, always)
Deep-listen done 2026-12-20: **173/178 lectures transcript-verified**
(auto-captions Hindi/Urdu mix, garbled in places; notes
`~/workspace/digiskills-deep/data-week-01..12.md`, progress.md).
**UNVERIFIED: Lec 35 (captions disabled), 45 + 49 (unplayable), 143 + 178
(not found publicly).** Lec 50–65 / 66–95 overlap in sources (Power BI intro
twice). Never present UNVERIFIED points as instructor wording. Verify DAX/SQL
syntax against current Microsoft/MySQL docs before client delivery.

## Hard rules (Adil, standing)
- **Never attempt Adil's quiz/exam.** Explain, he answers himself.
- Teach in simple Roman Urdu/English, one step at a time, learn by building.
- **Client data is private:** never shared, never uploaded to random tools,
  never mixed between clients, deleted/returned at project end as agreed.
- **No invented data:** sample/demo data is labelled SAMPLE on the dashboard
  itself; a dashboard with no real data says so, it does not fake numbers.
- Free tools first: Excel, Power BI Desktop (free), MySQL — Power BI Service
  publishing/licences only with client/Adil approval of cost.
- Every number on a dashboard must be traceable to a source row and a written
  KPI definition. If it cannot be traced, it does not ship.

## Course map (178 topics; 173 transcript-verified)
- **W1 (1–32) Sheets/Excel foundations:** data types, repositories, Google
  Sheets/Forms, word clouds, grade-sheet math, frequency/average, freeze/
  protect, sort/filter, Sheets pivot, recoding, cell references, Apps Script
  custom functions, PMT/FV, ToolPak descriptive stats, histogram/Pareto,
  scatter/outliers, RANK/Flash Fill, conditional formatting, Excel PivotTables
  I–III (calculated field, Show Values As, PivotCharts, dashboard thinking).
- **W2 (33–63) Excel advanced → Power BI start:** macros, regression/forecast
  (35,45,49 UNVERIFIED), VLOOKUP, What-If (Scenario/Goal Seek/Data Table),
  quartiles/percentiles, moving average/exponential smoothing, chart types,
  bullet/pie/line charts, Power BI intro vs Excel, install, slicers, KPI
  dashboards, ETL/Power Query interface, transforms, cleaning, append/folders.
- **W3 (64–95) Power Query deep:** merge (VLOOKUP alternative), unpivot,
  CSV connect, text/number/date tools, calendar table + M code, index/
  conditional columns, group/aggregate, pivot/unpivot, folder import, source
  settings, disable refresh, hierarchies, best practices, modeling intro,
  normalization, fact vs lookup, PK/FK.
- **W4 (96–125) Modeling + DAX:** relationships, star vs snowflake, active/
  inactive, multiple dates, cardinality, filter direction single/both, hide
  fields; DAX columns vs measures, row/filter context, implicit vs explicit
  + measure trees, syntax/operators, date/logical/text functions, RELATED,
  math/count, matrix totals trap, CALCULATE + ALL override, FILTER, SUMX.
- **W5–8 (126–151) Visuals/dashboards:** time intelligence, report design
  framework, panes, chart types/tooltips, formatting, Top N, KPI cards,
  treemap, line/area, matrix drill-down, pie vs donut (143 UNVERIFIED),
  slicers, maps, forecasting, gauge, drill-through, interactions, bookmarks/
  sync slicers, mobile layout.
- **W9 (152–157) Service/AI visuals:** AppSource custom visuals, Power BI
  Service licensing, publish, Q&A/Smart Narrative/Decomposition Tree,
  best practices, final assignment.
- **W10–12 (158–177) SQL/MySQL + integration:** Workbench install/connect,
  create DB, CSV import wizard, scripts, data types; SELECT/FROM/DISTINCT,
  WHERE + AND/OR, LIKE, GROUP BY, HAVING, ORDER BY, create/edit tables,
  **MySQL → Power BI Desktop connection (176)**, career wrap-up (178 UNVERIFIED).

## Production offer shape (Xavan)
Client dashboard/report service, sold after a pain is verified (owner cannot
see sales/fees/bookings clearly), one offer at a time per standing sales rule:
1. **KPI definition first, with the client:** each KPI named, formula written,
   source table/column named, time window fixed. Signed off before building.
2. **Data audit:** what data exists, where, how clean, how often updated.
   Missing data is reported, not invented around.
3. **Pipeline:** source (Excel/MySQL/CSV export) → Power Query cleaning steps
   (documented, repeatable) → star-schema model → DAX measures → dashboard.
4. **Dashboard:** one page answers one question; cards for headline KPIs,
   trend line, breakdown bar, detail table; slicers for date/branch/category.
5. **Handover:** refresh instructions in plain words, KPI definition sheet,
   data-source access stays with client, maintenance/refresh plan agreed.
Pricing is not set for this offer — never invent a price; Adil decides per
client after data audit scope is known.

## Data cleaning workflow (every project)
- [ ] Raw file copied untouched; all cleaning in Power Query steps, never by
      hand-editing the only copy
- [ ] Column types fixed (date is date, money is number, IDs stay text)
- [ ] Duplicates, blanks, errors counted and reported to client with examples
- [ ] Category spellings unified (one "Lahore", not three variants)
- [ ] Merge keys checked for unmatched rows before joining tables
- [ ] Row counts before/after cleaning recorded; difference explained

## KPI & DAX standards
- Measures, not calculated columns, for anything aggregated.
- CALCULATE + FILTER patterns written once, reused; no copy-paste variants.
- Time intelligence only on a proper date table marked as date table.
- Percentages show denominator; growth % shows both periods' values.
- Currency/number formats consistent; totals cross-checked against source
  (Excel pivot or SQL SUM) before delivery — mismatch stops delivery.

## SQL standards
- Read-only SELECT for reporting wherever possible; reporting user has no
  DELETE/DROP rights on client databases.
- GROUP BY + HAVING for aggregates, JOIN type chosen deliberately, LIKE only
  where pattern search is intended.
- Queries saved with comments (what, why, source tables) in project folder.
- No client credentials in code/chat — Secure Vault / environment only.

## School system dashboard idea (counts-only rule)
Future principal/owner reporting from Smart School data: fees collected vs
pending, attendance %, class-wise counts. **Owner view stays counts and dates
only — never a child's name, mobile or individual fee** (standing privacy
rule). Principal sees only their own school. Any dashboard export is tested
as owner and as principal before delivery.

## EverShine dashboard (when real orders exist)
Sales by product/bundle, COD success vs returns, city split, repeat buyers —
**only when real order data exists.** Today the store has only old test
orders; no sales dashboard is built or claimed until real orders arrive.
Test orders (#220, #333, #334) are excluded and labelled if ever shown.

## Production checklist gate
- [ ] KPI definitions written and client-approved
- [ ] Source data traced; cleaning steps repeatable and documented
- [ ] Totals cross-checked source vs dashboard
- [ ] Sample data labelled SAMPLE; real data contains no invented rows
- [ ] Filters/slicers tested empty-state (no data for a month = clean message)
- [ ] Refresh tested end-to-end once in front of the numbers changing
- [ ] Client data access/privacy confirmed; handover sheet delivered
All ticked = ready. One missing = tell Adil plainly which one.

## Teaching / revision mode
Roman Urdu, one concept, one small build: Excel pivot → Power Query clean →
star schema → DAX measure → one-page dashboard → MySQL query feeding it.
Quiz questions explained, never answered for him.
