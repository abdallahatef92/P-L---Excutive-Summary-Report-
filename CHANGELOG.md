# Changelog

The version shows in the app's top bar (next to "Project Reports"), with the build date.
To release: bump `version` in `package.json`, run `npm run build`, add a line here, commit and push.

## 1.22.4 – 2026-12-31
- **Portfolio Month Comparison**: the Change columns follow the KPI card order: BAC → EAC → VAC → EV added → BCWP added → AC added ("Actual cost added" is now "AC added").

## 1.22.3 – 2026-12-31
- **Portfolio Month Comparison**: new **BAC excl. Spons.** KPI card. The 9 cards now read in order: BAC → EAC → EAC GP → VAC → EV added → BCWP added → AC added (with the month CPI) → Portfolio CPI → Status changes.
- **Fix**: a month left with no reports (all removed, or a stray load) no longer stays in the Month list as "· 0"; it is dropped on the next save or when the app opens.

## 1.22.2 – 2026-12-31
- **Portfolio Month Comparison**: two more KPI cards, **EV added** and **BCWP added**; the BCWP card also shows the month's CPI (BCWP added ÷ actual cost added), red below 1.00. The comparison has 8 cards in one row; "Actual cost added" is now "AC added".

## 1.22.1 – 2026-12-31
- **Portfolio Month Comparison**: the Change section has two more columns, **EV added** (Earned Value (Selling Price) excl. VAT) and **BCWP added**, after Actual cost added, with their totals. Shown in grey like Actual cost added; also in the Excel export.

## 1.22.0 – 2026-12-31
- **Projects filter on Portfolio and Analysis**: a "Projects" button (showing e.g. "4 of 10") opens a tick list of the month's projects with All / None. Pick the projects for a meeting once: Portfolio (Summary and Month comparison) and Analysis both show only those, and the table, totals, KPI cards, all six charts and the key-insight comments are recalculated for them.
- A "Showing 4 of 10 projects: …" line under the title lists them (× drops one, Show all clears the filter). It also prints and goes into the Portfolio Excel export; the button and the × marks do not print.
- The choice is remembered on this computer; a chosen project with no report in a month is simply left out. Works in the saved copy too.

## 1.21.2 – 2026-12-31
- **Saved copy**: the "Executive summary … belongs to" and "Grand Summary … belongs to" pickers show only in the tool. The copy you send shows the reports view only.

## 1.21.1 – 2026-12-31
- **P&L reading**: a P&L that starts with an extra "Report Date" (the day it was prepared) and "Department" block (AZAD, and H5 Mindhaus in October) is read from its real Report Date. Before, the extra Report Date and Department rows showed at the top, and AZAD's October report went into November because its prepared-on date was 24 November.

## 1.21.0 – 2026-12-31
- **P&L vs Executive & Grand Summary Check**: a "Show only projects with differences" checkbox above the table hides the projects where everything matches, so the reviewer sees only what needs fixing. It is remembered on this computer and also applies when printing; the checkbox itself does not print.

## 1.20.9 – 2026-12-31
- **Saved copy**: the "N of M projects loaded – no new report for …" note and the carry-forward note in Edit projects show only in the tool. The copy you send never shows them.

## 1.20.8 – 2026-12-29
- **P&L reading**: a P&L with extra "%" and "VAR" columns to the right of the figures (Sodic East) is read like the others: only the figures are taken. Before, the % and VAR values were stuck onto each value and the name read "SODIC EAST 0".

## 1.20.7 – 2026-12-29
- **Executive Summary reading**: division codes with letters in front of the names (EA.31, S.03, A.04, M.21 …) are now read with their row. Before, those Direct rows were dropped: HAPTOWN's November report showed only "Add Scope - VO".

## 1.20.6 – 2026-12-29
- **P&L reading**: the older P&L layout ("Project P & L", with "Report Date : 29/10/2026" on one line and the cut-off in "Data Date"), used by West Bay and Terrazzo in November, is read now. Before, it stopped with "could not find the Project Name". Its month comes from the Data Date.
- P&L dates like "30 November 2026 % VAR" (Sodic East) and the Mountain View split report now give the report's month, so they are filed in their own month.

## 1.20.5 – 2026-12-29
- **Executive Summary reading**: dates written as 30/Nov/26 (Mountain View) or "Saturday, October 31, 2026" (H5 Mindhaus) are now read. Before, Report Data Date and the contract dates stayed empty and the report was filed in the month shown instead of its own month. Also 30-11-2026 (day first).

## 1.20.4 – 2026-12-29
- **Grand Summary reading**: a page whose table heading is printed on two lines ("Cost" above "Code") is now read too. Before, that page was skipped: in ELAN's November PDF the whole second page (Indirect and the Total) was missing.

## 1.20.3 – 2026-12-29
- **Grand Summary reading**: a long package name that wraps over several lines in the PDF no longer runs into the rows below it (e.g. SouthMED SP-09 to SP-11, "Water & Wastewater Networks …", "Power & Lighting Networks …"). Each line of a name now goes to the row whose figures are nearest. Figures and codes are read exactly as before. Reports already loaded keep their old names until their PDF is loaded again.

## 1.20.2 – 2026-12-29
- **Grand Summary**: the Package column is as wide as the project's longest name (up to 440px), and the sheet grows by the same amount so the figures keep their room. A name longer than that gets a slightly smaller font, so every row stays one line high, on screen and in print.

## 1.20.1 – 2026-12-29
- **Grand Summary**: the Cost Code column is as wide as the project's longest code, so long codes (e.g. R-AZAD.IN-03-4-01) stay on one line and their rows are normal height, on screen and in print.

## 1.20.0 – 2026-12-29
- **Lock a month** (the tool only): the lock next to Month closes the shown month. A PDF dated a locked month (for example a November report whose cut-off date was left at October) replaces nothing there; you are asked to load it into the month you are in (or the next one) or skip it. A report loaded that way keeps its figures and is marked "dated Oct in the PDF" in the project panel until a corrected copy replaces it. "Delete this month" and the Google Sheet quick refresh leave a locked month alone. Locked months show a lock in the Month list.
- **Undo** (the tool only): the arrow button in the top bar, or Ctrl+Z, takes back the last change to the data: loaded PDFs, a removed report, carry forward, deleting a month, locking or unlocking. Up to 10 steps; the tooltip says what it will undo. The history lasts until the tool is closed or reloaded.
- Neither the lock nor Undo is in a saved copy.

## 1.19.0 – 2026-12-29
- **Project panel** at the left (the tool only, never in a saved copy): every project of the month with a dot for P&L, Executive Summary and Grand Summary (loaded, carried forward, missing) and its Direct VAC. Projects that need attention come first, with the reason. Click a project to open it, or a dot to open that report; a project with no report this month opens Carry forward.
- The « button folds the panel into a narrow strip (with the number of projects that need attention); » opens it again. The choice is remembered. The panel never prints.

## 1.18.2 – 2026-12-17
- P&L month comparison: the tooltip on Actual Cost (PC), Actual Direct Cost and Actual In-Direct Cost now says "increased" / "decreased" instead of "worse" / "better".

## 1.18.1 – 2026-12-15
- **Grand Summary print**: now one A3 portrait page (was A3 landscape, which left the tall table at under half the page width with very small text). The sheet widens so long names stay on one line; text is about twice as large.

## 1.18.0 – 2026-12-14
- **Project by item**, a second view in the Consolidated Grand Summary: choose an item, a whole section or the Direct / Indirect total, and see a row per project with BAC, EAC, VAC, VAC %, a bar of the overrun or saving, EV, AC, CV, CPI and progress (EV / BAC). Projects are in order of overrun. Select a project to see what is behind its figure.
- **Excel**: a third sheet, "Project by item", with the item as a drop-down (Direct and Indirect). The projects sort themselves by overrun.

## 1.17.0 – 2026-12-14
- **Mountain View Grand Summary**: the project reports its Direct in packages (MVIC, MVLG, PODM: one page each) and one Indirect report for all of them. Both PDFs are now read, in any order, and joined into one Grand Summary: Direct (the packages added up by cost code), Indirect and Total.
  - A switch above the report shows all packages together or one package as in its own page.
  - It links to the "Mountain View (overall)" P&L and takes its place in the Consolidated Grand Summary as one project; opening a Direct item shows a line per package.
- **Consolidated Grand Summary**: EV added to the "to date" columns and to the choice of measure for the project columns.
- **Excel of the consolidated report**: a drop-down above the project columns changes the measure (VAC, CV, BAC, EAC, EV, Actual cost). Figures, title, red overruns and colours follow it.

## 1.16.3 – 2026-12-14
- **Excel of the Consolidated Grand Summary** is now laid out like the report: section headings with their own totals and shading, items indented under them, codes in their own column, the summary cards, the colour scale and the notes.
  - One workbook with a Direct sheet and an Indirect sheet. It opens on the one you were viewing.
  - Sections fold with the + and − at the left edge. Sections you closed in the tool arrive closed, and opened items bring their project lines.
  - Figures show in EGP millions and keep their full value in the cell. Headings stay in view when scrolling, and each sheet prints on one A3 page.

## 1.16.2 – 2026-12-14
- **Saved copy**: the Grand Summary of each project is included again (tab, GS tags and data). The Consolidated Grand Summary and the Figures check stay in the tool only. A report set to "Recalculated figures" is saved with those figures, marked * with the note.

## 1.16.1 – 2026-12-14
- **Consolidated Grand Summary**
  - Amounts with no package line in the PDF now sit in their own section (Civil, Architectural, MEP…) as "Not itemised in the PDF", instead of one row at the bottom. When a PDF has no MEP group at all, the rest of its Direct total is placed under MEP works, with a note. An amount that belongs to no group stays above the Total as "Not in any section of the PDF".
  - Section headings fold: select a heading to show or hide its items, or use Expand all / Collapse all. Printing and Excel follow what is shown.

## 1.16.0 – 2026-12-14
- **Consolidated Grand Summary** (new "Consolidated GS" tab): every project's Grand Summary items in one report, with Direct and Indirect apart. Each item shows BAC, EAC, VAC, AC, CV and CPI for all projects, then one column per project (VAC, CV, BAC, EAC or Actual cost), coloured by size of overrun. Select an item to see the lines behind it. Prints on one A3 page and exports to Excel.
  - Direct items are matched by name, because the projects use different codes. Indirect items follow the standard SF / SP / TR / SE / SS / CO codes; AZAD's own codes are placed under the nearest standard code.
  - Each project's items add up to its own Direct and Indirect figures. Amounts with no line in the PDF are shown as "Rows missing from the PDFs".
  - It stays in the tool: the saved copy does not include it.
- **Figures check** on every Grand Summary: VAC, CV, package groups, Direct, Indirect and the Total are recalculated from the PDF's own figures, and only the differences are listed ("Wrong" or "Review") and outlined in the report.
- **Recalculated figures**: shows the report with the wrong figures replaced, marked * with a note of the original. **Save recalculated PDF** prints that version. The figures read from the PDF are never changed.
- **Printing** a long Grand Summary now always fits one A3 page.

## 1.15.2 – 2026-12-14
- **Grand Summary reading** fixed for reports printed at a small scale (Badya):
  - Package names no longer land in the Cost Code column.
  - When a package name takes two lines, the Preliminary Budget figure stays on the package's own row instead of dropping to a separate one (SP-10, SP-11, SP-16, SP-19).
  - The colour key ("4 - Green") no longer shows as a table row (DIST).
  - Reports already loaded keep the old reading: upload the PDF again to correct them.

## 1.15.1 – 2026-12-13
- **Saved copy**: the Grand Summary is left out for now (tab, GS tags and the data itself), because not every project has one yet. The app itself is unchanged. To include it again, set `COPY_GR` to `true` in `src/app.html`.

## 1.15.0 – 2026-12-09
- **Carry forward** (from CONMIX Project Reports): when a month has fewer projects than the month before, the app lists the projects with no new report – in a notice above the report and in Edit projects – with a **Carry forward…** button. A picker lists each project with its reports (P&L / EXE / GS), report date and GP; choose **Carry** or **Skip** for each. A skipped project stays on offer.
  - All of a project's reports are copied (P&L, Executive Summary and Grand Summary) with their original figures and report date, tagged in grey with the month they came from (e.g. SEP-26) in the project list and the Portfolio, and counted in the month's totals.
  - Uploading a new report for the project replaces the carried copy. The earlier month is not changed.

## 1.14.1 – 2026-12-09
- **Check P&L vs Executive & Grand Summary** now shows each project once, with the three reports side by side: Item | P&L | Executive Summary | Difference | Grand Summary | Difference | Check. A row is OK only when every difference in it is within 1 (0.01% for percentages); a blank cell means that item is not in that report.

## 1.14.0 – 2026-12-09
- **Grand Summary** tab (third report per project, after Executive Summary), taken from CONMIX Project Reports and adapted to the ALSHOROUK "Cost Report Grand Summary" PDF:
  - Read page by page (each page has its own header and scale); columns found from the right-aligned figures, so values land in the right column.
  - Shown as printed: Direct / Indirect sections, package groups, Total and the yellow / red / black / green indicators; printed on A3 landscape.
  - Linked to its P&L by Total EAC and Actual Cost, else by name (with a "belongs to" picker).
  - If the PDF stops before the Total line (e.g. Soma Bay Oct-26), the Total is added from Direct + Indirect and marked "calculated – not in the PDF".
- **Check P&L vs Executive & Grand Summary**: adds BAC, BCWP, Actual Cost and EAC (total, Direct, Indirect) and VAC against the Grand Summary. Tested on ELAN, SODIC EAST and SOMA BAY Oct-26: all match.
- **Small × on each report tag** (P&L, EXE, GS) in Edit projects removes only that report, after a confirm. The big × still removes the whole project.

## 1.13.1 – 2026-12-08
- Offline cache: on update the app now clears only its own caches (`project-reports-*`), not the caches of other apps on the same abdallahatef92.github.io site (e.g. CONMIX Project Reports).

## 1.13.0 – 2026-12-07
- **Quick refresh icon** (green Google Sheets icon in the toolbar, shown once a Google Sheet link is saved; never in a saved copy): one click reads the Google Sheet in the background.
  - Nothing changed → "Up to date with the Google Sheet".
  - Only figures changed in projects that came from the Google Sheet → updated straight away, Final/Draft kept, with **Undo**.
  - Something needs a decision (a draft that is now updated, a skipped project now filled in, a new column, a new month tab) → small popup with Final / Ongoing / Skip, Apply, Later, or Open full review….
  - Never overwrites PDF data; remembers what it saw so the same thing is not asked twice.
- Portfolio Month comparison: new **BAC excl. Spons. change** column before EAC change (also in the total row and Excel export).
- Fix: Final / Ongoing / Skip buttons kept their text size (clash with an older style).

## 1.12.2 – 2026-12-07
- "Save a copy with data" also leaves out the DRAFT badges (list, Portfolio, P&L and the printed note) and the Google Sheet source notes ("From Google Sheet · tab · column", "N rows from Google Sheet"). The figures stay; only the marks are removed. Your own app keeps them.

## 1.12.1 – 2026-12-07
- "Save a copy with data" (to send to someone) no longer includes the Google Sheet refresh: no Google Sheet section in the edit panel, no refresh dialog, no .xlsx import, and the Google Sheet link is not saved in the copy – same as the P&L vs Executive Summary Check.

## 1.12.0 – 2026-12-01
- Google Sheet verify: new **✓ Use** column – tick single rows to take from the Google Sheet; the rest keeps the app's (PDF) data. "Use the Google Sheet (all rows)" ticks them all, "Keep the app's data" clears them.
- A P&L with some rows taken from the Google Sheet shows "N rows from Google Sheet · tab · column" (hover for the row names).
- Google Sheets icon in the dialog title, the Google Sheet column, the Use column and the source notes.

## 1.11.1 – 2026-12-01
- Wording: the refresh dialog and its messages say "Google Sheet" instead of "sheet".

## 1.11.0 – 2026-12-01
- **Refresh from Google Sheet**: paste the shared P&L sheet link once in the edit panel, then one click reads the latest two month tabs (or import a downloaded .xlsx).
- Sheet tabs strip shows exactly which tab each month comes from; any month tab can be picked instead. Each project shows its column, each difference its cell (e.g. 30.09.2026!R32).
- **Verify** (previous month): every row is compared with the P&L already in the app (PDF) – match, differences, or not in the app; keep the app's data or use the sheet.
- **New month**: each project is pre-set from the sheet – Updated → Final, Partly updated → Ongoing, not filled yet (same as last month) → Skip; you decide.
- Ongoing projects are imported as **DRAFT** (badge in the list, Portfolio and P&L, printed note) and are re-read on the next refresh.
- Sheet values are formatted exactly like the P&L PDF; the source (tab, column, time read) is kept with each project.
- The live refresh works in the online (GitHub Pages) version; the desktop file can use Import .xlsx.

## 1.10.0 – 2026-11-19
- Portfolio: new **Month comparison** view (switch at the top of the sheet). Pick any two registered months: EAC GP before/after and change, EAC / VAC change, actual cost added, progress, CPI and status changes, KPI cards with change, "What moved" note. Sorted by profit change.
- P&L: new **Variance** view next to the normal report – previous month column and variance (arrows: green better, red worse, grey neutral; % rows in pp; date rows in days; hover for details).
- Excel export of the comparison keeps full numbers with ▲/▼ formats and colours; file name names both months.

## 1.9.1 – 2026-11-19
- Edit panel: **Export JSON** downloads every month as one JSON file (works in any browser).
- **Import JSON…** merges a JSON export (or an older single-month copy) back in; per month the newer copy wins.

## 1.9.0 - 2026-11-19
- Month history: every report is stored under the month of its report date; loading October no longer replaces September.
- Month selector in the top bar; all tabs show the selected month.
- Notice when a month is missing projects that were loaded the month before.
- Data file: one local JSON file (Edit panel > New data file / Open data file) holds every month; the app reloads it on start and saves to it automatically. Browser storage stays as a backup.
- Existing data is moved to its report month (Sep 2026) automatically. Clear all is now Delete this month. Saved copies include every month.

## 1.8.0 - 2026-11-16
- P&L report: new % column with 15 ratios (budget split, actual vs EAC, BCWP vs budget, EAC split, CTC vs EAC, risk vs contract value), as defined in ratio colunms for P&L.xlsx.
- Hover any % to see its formula and the two figures used.

## 1.7.6 - 2026-11-16
- Chart 6 corrected: Remaining budget = Current Budget (Direct + In-Direct) − BCWP (was − Actual Cost, which made the red figure equal VAC).
- Red figure is now the Remaining variance (remaining budget − cost to complete); green when the rest is forecast under budget.
- Tooltip adds Current variance (CV = BCWP − AC) and VAC = CV + Remaining variance. Chart shows all projects; renamed Remaining work: budget vs cost to complete.

## 1.7.5 - 2026-11-16
- Analysis bar charts: bar thickness is relative to the row, so bars keep a gap in the smaller printed charts too.

## 1.7.4 - 2026-11-16
- Analysis PDF: charts are redrawn immediately at print size, so project names and bars match the screen (no more cut-off names or squashed bars).

## 1.7.3 - 2026-11-16
- Overrun still to come: tooltip shows the red figure; subtitle explains it (red = remaining budget − cost to complete).
- Analysis PDF fills the A3 landscape width; charts resized before printing so none are cut off; all project labels always shown.
- Print button is now a PDF button (Save as PDF / Print).

## 1.7.2 - 2026-11-16
- Analysis: Delay vs Indirect VAC chart replaced by a Delay column in the indirect cost ratios matrix; Overrun still to come gets the freed space.
- Matrix headers show names only; each formula appears as a tooltip on hover (info icon).
- Analysis PDF: exactly one A3 landscape page, filled edge to edge, no blank second page; version stamp moved under the report date.

## 1.7.1 - 2026-11-16
- Analysis in 3 rows: the indirect cost ratios matrix shares row 3 with Overrun still to come and Delay vs Indirect VAC.
- Whole Analysis prints on one A3 landscape page (wider print layout applied automatically).
- VAC by project: Direct / Indirect share shown on hover instead of inside the bars.

## 1.7.0 - 2026-11-16
- Analysis is now one page: 6 summary cards, 6 charts and the indirect cost ratios matrix (full width).
- Overrun mix merged into VAC by project: % inside each bar = Direct / Indirect share of that project's overrun.
- CPI chart redrawn as distance from 1.00 (red below, green above), progress beside each name.
- Indirect matrix adds an Indirect VAC column. When printed (A3), the matrix starts page 2.

## 1.6.1 - 2026-11-16
- Analysis chart 1 (Profit bridge): project filter (All projects or one project); bars now cross zero correctly when profit turns negative.
- Analysis chart 7: columns named Indirect % in Contract / Actual / At Completion, each with its formula in full; legend aligned to the same names.

## 1.6.0 - 2026-11-16
- New **Analysis** tab (portfolio, from the P&L reports), two pages:
  - Profitability: profit bridge, VAC by project (Direct vs Indirect), margin erosion, overrun mix.
  - Performance & Schedule: CPI by project, overrun still to come, indirect cost ratios matrix, delay vs indirect VAC.
  - Summary cards and an auto-written key insight under every view; prints on A3 landscape.
- Charts library (ECharts 5.5.0) bundled into the app so it still works offline.

## 1.5.8 - 2026-11-16
- Excel Portfolio header text back to 11pt; taller header rows kept.

## 1.5.7 - 2026-11-16
- Excel Portfolio: taller header rows with larger header text.

## 1.5.6 - 2026-11-16
- Removed the app version from the Excel footer (still on printed / PDF reports).

## 1.5.5 - 2026-11-16
- App version printed at the bottom of every printed / PDF report and in the Excel footer.

## 1.5.4 - 2026-11-16
- Portfolio: all cells vertically centred (CPI badges were sitting at the top of tall rows).

## 1.5.3 - 2026-11-16
- Progress column: 150 px in Excel, 120 px in the app.

## 1.5.2 - 2026-11-16
- Portfolio print / PDF is A3 landscape (set by the app).
- Slightly larger Portfolio text; Progress column 150px.
- Excel: AutoFit column widths measured from every cell.

## 1.5.1 - 2026-11-16
- Portfolio fits the screen width without scrolling (compact columns plus auto-scale).
- Removed the explanatory note under the Portfolio.
- Excel: tighter column widths.

## 1.5.0 - 2026-11-16
- Portfolio redesign: summary cards, grouped two-row headers, larger text, logo, light grey row bands, status and CPI badges, slim progress bars.
- Portfolio sorted by expected finish date.
- Excel export: full numbers again (not M), grouped headers, grey bands.

## 1.4.1 - 2026-11-16
- Portfolio amounts shown as 666.45M (2 decimals with an M suffix), page and Excel.

## 1.4.0 - 2026-11-16
- Portfolio amounts shown in EGP millions (1 decimal), page and Excel.
- Alternating row shading.
- Data bar in the Progress column (page and Excel).

## 1.3.0 - 2026-11-16
- Portfolio columns reworked from review comments: Contract Value incl. VAT, BAC excl. Sponsorship (Current Budget Direct + In-Direct), VAC, GP + Risk / GP + Risk %, EV, BCWP, AC, CV (BCWP - AC).
- Abbreviation legend under the Portfolio (page and Excel).
- Excel: column widths and row heights fit the header and the bold Total row.

## 1.2.0 - 2026-11-16
- Portfolio: new **Budgeted Gross Profit** amount column (Current Budgeted Gross Profit from the P&L), with total. Included in the Excel export.

## 1.1.0 — 2026-11-15
- Check report: BAC = P&L Current Budget Direct + Current Budget In-Direct.
- Executive Summary: Risk is read when labelled "Risk", "Risk Contingency (Budget)" or "Contingency" (SouthMED, Terrazzo, West Bay).
- Version number in the top bar.

## 1.0.0 — 2026-11-12
- First release: P&L and Executive Summary sheets, Portfolio, P&L vs Executive check, Excel export, installable app.
