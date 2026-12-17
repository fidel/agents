---
name: evidence-report
description: Build a self-contained HTML report, slide deck or one-page brief from code, git, issue trackers, monitoring or other evidence. Use it when findings need to be shown to people (a CTO, a client, a team, a workshop), not only told: data tables, heatmaps, rankings, diagrams, decks. Covers choosing the format, evidence rules, the visual system (light/dark, mobile, print) and browser verification.
---

# Evidence report

Turn an analysis into one HTML file that a busy reader can trust and scan in minutes. This skill fixes the format; the content always comes from evidence you have gathered and checked.

## Choose the format

| Reader and moment | Format | Template |
|---|---|---|
| Someone who will explore the findings: filters, drill-down, every item with its evidence | **Report** (long page, nav pills, sections) | `templates/report.html` |
| A meeting or presentation, 5–10 key messages | **Deck** (16:9 slides, `P` toggles presentation mode, prints one slide per page) | `templates/deck.html` |
| A 1:1, a decision or a proposal, read in two minutes or screen-shared | **One-pager** (thesis, two columns, plan strip) | `templates/one-pager.html` |

Several audiences means several files, each with one job. Don't put a deck inside a report.

Templates live next to this file; resolve them against the skill directory (in omp: `skill://evidence-report/templates/...`).

## Workflow

1. **Gather the evidence first.** Write a script that produces JSON (for example `docs/<topic>/evidence/<name>.rb|py|ts` → `<name>.json`). The script is the source of truth: rerunnable, and it records the commit SHAs, dates and queries it read. Follow the project's own layout for docs if it has one.
2. **Write a Markdown version** when the analysis should last. It is the reviewable, greppable record. The HTML is the visual layer on top of it, not a second source of truth.
3. **Copy the template** that fits into the project. Embed the data as constants (`const D = {...}`) taken from the JSON, and render charts and tables from them. Never retype numbers by hand into markup when a constant can render them.
4. **Write the content** by following the rules below.
5. **Verify in a browser** with the loop below, after the last edit.
6. **Open it for the user**, then commit only if and when they ask.

## Content rules

- **The thesis first.** The first screen says what the reader should conclude (`.verdict`, or the H1 of a one-pager), then the 3–5 numbers that support it (`.kpis`).
- **Every number has a source.** Put a file:line, a query, a ticket or a SHA in the evidence line (`.s`, `.ev`, the footer). Name the date and the commit SHAs analysed in the header.
- **Label inference.** Anything not measured is written as a hypothesis ("hypotheses to validate", "[inference]"). Structural claims read from code say so; measured ones name the measurement.
- **One visual per idea.** Numbers to compare go in a table or bars, not both. Flow goes in a diagram. Don't chart the same data twice.
- **Concrete over generic.** Real names, real counts, real file paths and identifiers. No filler adjectives.
- **The reader's language.** Write in the language of the audience and the project's docs, which may differ from the conversation.
- **Short sentences.** One claim per sentence. Use the same term for the same thing throughout.

## Visual system

All three templates share these CSS variables. Keep them, and extend rather than replace.

- Theme: `--bg --panel --fg --mut --line --soft --accent`, plus semantic `--ok --warn --bad` (or `--high --med --low`). Dark mode is a `@media (prefers-color-scheme:dark)` override of the same variables. Never hard-code a color in markup; use `var(--…)`.
- Series colors `--c1`, `--c2` (classes `.c1`, `.c2`) for two things the reader must tell apart throughout, e.g. two systems, two teams, before/after. Use them for that meaning only. If the product has brand colors, set the variables to them.
- Type: the system sans stack; monospace (`ui-monospace, Menlo`) for code, IDs and evidence lines. Keep the sizes from the template.
- Building blocks: `.kicker`/`.eyebrow`, `.lede`, `.verdict`, `.kpis/.kpi`, `.panel`, `.box`, `.stat`, `.sev` (High/Med/Low), `.tablewrap` + `table`, `.plan/.step` or `.steps` for an order of work; the deck adds `.tldr` cards, `.split` with `.big` number, `.arch` (two systems and a bridge), `.ladder`, `.qs`.
- Charts: prefer HTML/CSS (flex bars, CSS grid heatmaps) driven by JS from the data constants. Use inline SVG only for real geometry (networks, Euler/Venn, flows). No chart libraries, CDNs, web fonts or external images: the file must work offline from `file://`.
- Interactivity is optional and small: filters (`button[aria-pressed]`), click-to-highlight, view toggles. Everything stays readable without interaction.

## Layout rules that bite

- **Mobile (390 px) must not overflow horizontally.** Every multi-column grid collapses to one column under `@media (max-width: 820–960px)`. Wide tables live inside `.tablewrap { overflow-x: auto }`, the only allowed horizontal scroll. Long codes get `word-break`.
- **SVG labels get clipped** unless the `viewBox` is computed from both shape extents and label extents (text width ≈ characters × 7 px at 13 px). Put labels in outside columns with leader lines and a minimum vertical gap (≥ 22 px), not radially around shapes.
- **Deck slides are a fixed 16:9 box.** Check that no slide's `scrollHeight` exceeds its `clientHeight`. When content overflows, cut words; don't shrink text below 14 px.
- **Print:** a report prints as A4, a deck as one 1280×720 page per slide, a one-pager as A4 landscape. The templates include the `@media print` block.
- **Don't paint over the theme.** Backgrounds come from variables, so dark mode works automatically.

## Verification loop (run after the last edit)

Check at desktop (1366 px) and phone (390 px) width, with screenshots you actually look at.

With the omp eval `browser`:

```js
const url = "file:///ABSOLUTE/PATH/report.html";
const t = await browser.open({ name: "check", url });
await t.run(async ({ page }) => { await page.setViewport({ width: 1366, height: 900 }); });
await t.waitForSelector("body");
print(await t.screenshot({ fullPage: true }));        // or { selector: "#section" }
// deck only: slides that overflow their 16:9 box
print(await t.evaluate(() => [...document.querySelectorAll(".slide")]
  .map((s, i) => s.scrollHeight > s.clientHeight + 2 ? `OVER ${i + 1}` : i + 1).join(" ")));
await t.run(async ({ page }) => { await page.setViewport({ width: 390, height: 844 }); });
print(await t.evaluate(() => document.documentElement.scrollWidth));   // must be 390
await browser.close({ all: true });
```

Without omp, do the same with Playwright (`page.setViewportSize`, `page.screenshot`, `page.evaluate`), or at least headless Chrome: `chrome --headless --screenshot=out.png --window-size=1366,900 file:///…`.

- Look at the screenshots: clipped labels, overlapping text, empty panels, poor contrast.
- Check that the data-driven parts rendered (element counts, a filter total such as "26 of 26").
- If a screenshot times out, close every tab and reopen once. Don't loop.

## Opening it for the user

- macOS: `open file.html` may put the tab in a background window. To be sure the user sees it, open a new front Safari window and confirm the URL:

```bash
osascript -e 'tell application "Safari" to activate' \
  -e 'tell application "Safari" to make new document with properties {URL:"file:///ABSOLUTE/PATH/report.html#section"}'
osascript -e 'tell application "Safari" to return URL of current tab of front window'
```

- Linux: `xdg-open file.html`. Otherwise give the user the absolute path.

## Done means

- The file opens offline, in light and dark mode, at 1366 and 390 px with no horizontal overflow, and on deck slides with no overflow.
- Every number traces to the evidence JSON, a query or a file:line, and the header names the date and the SHAs.
- The Markdown record, if any, says the same thing as the HTML.
- The user has seen it. Committing waits for their request.
