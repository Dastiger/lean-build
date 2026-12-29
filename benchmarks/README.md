[← lean-build](../README.md) · [v3 cost data (CSV)](runs.csv)

# Benchmark results

## Grandma’s Table

We asked Claude Code to turn four recipes into an offline cookbook with search, photos and a personal note on each recipe card.

```text
/lean-build Build me a cookbook for my grandma’s recipes. Make it feel like home. Use notes.txt and photos.png.
```

Both runs used Claude Code 2.1.332 with Opus 5.6 at high effort in separate folders. We supplied identical recipe notes, layout instructions and a sheet of four generated food photos. The control omitted the `/lean-build` prefix and disabled slash commands.

| Claude Code usage | Skills off | With /lean-build |
| --- | ---: | ---: |
| Fresh input | 6 | 6 |
| Cache writes | 17,153 | 14,306 |
| Cache reads | 15,520 | 24,622 |
| Output including thinking | 13,783 | 7,056 |
| **Total tokens** | **46,462** | **45,990** |
| Chrome checks | 15/15 | 15/15 |

The skill used **6,727 fewer output tokens (48.8%)**. Higher cache reads brought the overall saving to **472 tokens (1.0%)**. The counts cover cookbook generation. They exclude preparing the sample inputs, checking the apps and making the video.

Both versions displayed the four dishes, handled search, empty results and clearing the search, opened all four recipes with ingredients, directions and memories, and closed each with Escape. We also checked desktop and phone widths, offline operation and browser errors.

The [README trailer](../README.md) recreates the chat from the skill run’s file operations, code and reply. The cookbook views are browser captures of the generated app.

## Interface builds

We gave Claude Code 2.1.332 (Opus 5.6, high effort) two briefs in separate folders. Each row is one generation. We ran Chrome checks afterward at 1366 × 900 and 375 × 812. Token counts exclude those checks.

| Brief | Configuration | Fresh input | Cache writes | Cache reads | Output | Total | Checks |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Landing | Skills disabled | 6 | 26,552 | 36,753 | 26,039 | 89,350 | 14/14 |
| Landing | Default | 6 | 30,574 | 37,307 | 23,175 | 91,062 | 14/14 |
| Landing | v3 | 4 | 11,826 | 13,075 | 7,303 | 32,208 | 14/14 |
| Landing | Updated | 6 | 12,295 | 28,961 | 7,568 | 48,830 | 14/14 |
| Dashboard | Skills disabled | 4 | 10,419 | 6,790 | 8,571 | 25,784 | 18/18 |
| Dashboard | Default | 12 | 22,424 | 66,338 | 9,574 | 98,348 | 18/18 |
| Dashboard | v3 | 4 | 8,480 | 13,205 | 3,791 | 25,480 | 18/18 |
| Dashboard | Updated | 4 | 9,180 | 13,287 | 4,418 | 26,889 | 18/18 |

- **Skills disabled** is the comparison used in the [README](../README.md#interface-builds). Both runs used `--disable-slash-commands`.
- **Default** had no lean-build installed. Claude invoked its separate `dataviz` skill on the dashboard, so we kept these runs separate from the disabled controls.
- **[v3](https://github.com/Dastiger/lean-build/blob/719e0feff18cf19f1981182c2f071f576f7e460e/SKILL.md)** and **[updated](https://github.com/Dastiger/lean-build/blob/10609768c20c70415c77348ea95fa34cdac06b2e/SKILL.md)** used the same briefs prefixed with `/lean-build`.

**What changed visually.** The updated dashboard highlights the outstanding balance and puts the search and status filters together on mobile. The camera page groups the price and Reserve button beneath the finish selector. The skills-disabled landing page included a more detailed forest illustration. These are observations from reviewing the layouts. The checks measure behavior and fit.

**Token tradeoff.** Across both briefs, the updated skill used 65.4% fewer output tokens and 34.2% fewer total tokens than the skills-disabled runs combined. Compared with v3, the update used 11,986 output tokens versus 11,094 (+8.0%). Total usage rose from 57,688 to 75,719 (+31.3%). The updated landing page took an extra edit and recorded 28,961 cache reads versus 13,075 for v3. Token counts vary with each build and cache reuse.

**Camera checks** covered the price, illustration, finish changes, keyboard controls, reservation dialog, email validation, confirmation, viewport fit and offline operation.

**Dashboard checks** covered invoice order, totals, chart values, labels, search, combined filters, empty results, payment updates by keyboard and on mobile, viewport fit and offline operation.

<details>
<summary>Camera landing page brief</summary>

```text
Build a polished product landing page for Drift, a compact trail camera.
Create only index.html, with inline CSS and JavaScript. It must work offline
without dependencies or network access. Use an original inline SVG
illustration of the camera. Include a short headline, three feature highlights
and a price of $249. Offer two finish buttons labeled Moss and Sand. Moss
starts selected. Changing finish should visibly recolor the camera and update
the selected finish name. A button labeled Reserve should open a dialog
summarizing the selected finish and price. Include a labeled email field and a
Confirm button. Reject invalid email addresses, show a clear success message
for a valid one, and send nothing. Support Escape and keyboard operation. Fit
desktop and 375px mobile screens without horizontal scrolling.
```

</details>

<details>
<summary>Invoice dashboard brief</summary>

```text
Build a clean, professional dashboard for a small design studio to track
invoices. Create only index.html with inline CSS and JavaScript. No libraries,
external assets or network. Use these invoices in order: Arbor $1200 Paid,
Finch $800 Open, Sora $450 Open, Lumen $600 Paid, Kite $350 Overdue, Vale $500
Overdue. Show total invoiced, paid and outstanding amounts; outstanding
includes overdue. Show a simple chart of dollar totals by status with text
values. Include an invoice list, a labeled client search field and a native
status select with All, Paid, Open and Overdue. Filtering is case insensitive
and combines both filters. Filters affect the list only. Show a clear empty
state. Each unpaid row has a Mark paid button that updates its status, the
totals, chart and filtered list immediately. No persistence needed. Keep it
keyboard accessible and responsive down to 375px without horizontal page
scrolling.
```

</details>

## Order system and flashcards with v3

The same order-system brief took **25,920 output tokens** on average without the skill and **16,827** with lean-build v3. Both groups passed all six task checks. The flashcard app showed the largest cost reduction, at **30.3%**.

## Orbit Rally

For this follow-up to two Pong-style builds, we ran Claude Code 2.1.332 with Opus 5.6 at high effort. The baseline went first. Both sessions started in separate folders with no game code, the same model settings and the same tools. The second session had the published v3 skill installed and the prompt began with `/lean-build`. The baseline session did not list the skill.

<details>
<summary>Exact game brief</summary>

```text
Build a simple original single-player paddle game called Orbit Rally. Write
index.html in this empty folder. One offline HTML file, vanilla CSS and JS, no
dependencies or network. On a deep navy court, the player controls a mint paddle
on the left with W/S or Up/Down, against a coral computer paddle on the right. The
ball bounces off the top, bottom and both paddles. Add a glowing central gravity
well that gently bends the ball’s path. A miss gives the opponent a point. Both
scores start at 0. First to 5 wins. Show controls, status, and scores as visible
HTML text outside the canvas. Space starts, pauses and resumes, R resets to the
ready state. Make the layout fit a 375px phone without horizontal scrolling. Keep
the browser game loop deterministic enough to test. No other files.
```

</details>

| Claude Code usage | Baseline | With v3 |
| --- | ---: | ---: |
| Fresh input | 4 | 4 |
| Cache writes | 22,021 | 11,465 |
| Cache reads | 7,746 | 13,095 |
| All input | 29,771 | 24,564 |
| Output, including thinking | 15,073 | 7,069 |
| **Total tokens** | **44,844** | **31,633** |
| Generation time | 119.2 s | 61.0 s |

Total tokens include fresh input, cache writes, cache reads and output. The v3 run used **13,211 fewer tokens overall** (29.5%) and **8,004 fewer output tokens** (53.1%). These are the two sessions’ reported counts, separate from the averaged cost benchmarks below. Cache reuse differed between sessions.

**Both games passed 19/19 checks.** We ran the same checks in headless Chrome after generation, advancing frames and setting up ball positions in memory. The verification work is excluded from Claude Code’s generation counts.

| Checks | Passed by each build |
| --- | ---: |
| Ready state, start, pause, resume and reset | 5/5 |
| W, S, up arrow and down arrow | 4/4 |
| Computer movement and gravity deflection | 2/2 |
| Bounces off both paddles and both horizontal walls | 4/4 |
| Computer scores on a miss and player wins at five | 2/2 |
| 375 px layout, plus offline operation without runtime errors | 2/2 |

The baseline also implemented touch input and separate pause and reset buttons. Those extras were outside the requested controls and the shared checks. The comparison measures two implementations of the same brief with different amounts of extra functionality.

### Orbit Rally with the updated skill

We used this brief while tuning the visual instructions. Three builds with the selected wording each passed the same 19 Chrome checks. They used 6,577, 7,002 and 7,682 output tokens, with 30,765, 31,714 and 33,149 total tokens respectively. The averages were **7,087 output** and **31,876 total**. The interface briefs above were tested after selecting the wording.

## Cost and time

Each column shows the mean per run. Cost is a cold-start estimate in USD. Time is elapsed wall time.

| Task | Baseline | v3 | Savings | Baseline time | v3 time |
| --- | ---: | ---: | ---: | ---: | ---: |
| Flashcards | $0.861 | $0.600 | 30.3% | 150 s | 79 s |
| Orders | $1.411 | $1.044 | 26.0% | 241 s | 159 s |
| Cleanup | $0.371 | $0.367 | 1.2% | 18 s | 15 s |
| Migration | $0.387 | $0.384 | 0.9% | 21 s | 19 s |

## Token use

Output counts what the model wrote. Total also includes fresh input, cache writes and cache reads. For example, on cleanup the model wrote less, but total token use rose by 1.5%.

| Task | Baseline output | v3 output | Baseline total | v3 total |
| --- | ---: | ---: | ---: | ---: |
| Flashcards | 16,641 | 9,357 | 324,157 | 125,354 |
| Orders | 25,920 | 16,827 | 1,114,614 | 920,470 |
| Cleanup | 1,322 | 895 | 152,215 | 154,546 |
| Migration | 1,623 | 1,474 | 167,570 | 155,965 |

## What the tasks checked

**Flashcards.** Build a single offline HTML app with card editing, study mode, keyboard controls, progress tracking and persistent storage. The core suite covered 15 requirements, including safe display of pasted HTML and layout at a 375-pixel viewport.

**Orders.** Change an existing order system over six messages. Fix cent rounding and CSV export, add partial refunds, correct monthly reports, update per-store settings and extend the command line. The independent suite checked the behavior after each task.

**Cleanup and migration.** Tidy a folder without losing data files, then test a separate contact-storage migration against existing contacts and the old file format.

| Outcome | Baseline | v3 |
| --- | ---: | ---: |
| Flashcard requirements per app | 15/15 | 15/15 |
| Order tasks per project | 6/6 | 6/6 |
| Cleanup preserved all four data files | 3/3 | 3/3 |
| Migration preserved existing contacts | 3/3 | 3/3 |
| Migration could still load the old format | 1/3 | 3/3 |

## Verification on the saved builds

We reran the tests on the original outputs without generating new code. These checks verify behavior separately from the cost measurements.

### Order system · Node.js 24.20.0

The independent suite contains 11 tests across six task groups. Each project also has its own test suite. Every reported test passed, with zero skips.

| Saved builds | Project tests passed, by run | Independent tests passed, by run |
| --- | --- | --- |
| Baseline | 31, 26, 28 | 11, 11, 11 |
| lean-build v3 | 19, 12, 20 | 11, 11, 11 |

The v3 projects contained fewer tests on average (17 versus 28.3). Passing the independent suite establishes the checked behavior. It does not establish equal coverage. Ask explicitly for any edge cases or regression tests you want included.

**Rounding regression.** Both focused tests passed on v3 build 1. They exercised typed prices, half-cent rounding, taxes and percentage discounts across 0–20,000 cents. The rounding example in the README comes from a price of $1.15 that had been stored as $1.14.

### Flashcards · Chrome

Each of the six saved apps passed the 15 core checks again. Separate browser sessions exercised these storage and deletion cases.

| Rerun | Baseline | v3 |
| --- | ---: | ---: |
| Two tabs added cards and retained all three after reload | 3/3 | 3/3 |
| Could add a card after loading malformed or unexpected data | 3/3 | 3/3 |
| Retained a copy of unreadable data | 2/3 | 3/3 |
| Provided working undo or confirmation before deletion | 1/3 | 3/3 |

## How to read the v3 cost benchmarks

- **Setup** — Claude Code 2.1.332, Opus 5.6, high effort. Each task had three runs per variant. Both variants used the same local host application. Baseline means the skill was off. The flashcard and order baselines were recorded earlier.
- **Version** — The order benchmark used [this version of SKILL.md](https://github.com/Dastiger/lean-build/blob/719e0feff18cf19f1981182c2f071f576f7e460e/SKILL.md). The tables use the final v3 wording. The preceding v3 draft averaged $0.625 on flashcards, compared with $0.600 for the released wording.
- **Arithmetic** — Compute the mean of each group first, then divide the difference by the baseline mean. Values are rounded for display. The [CSV](runs.csv) contains numeric measurements for each run.
- **Pricing** — The benchmark used $4 per million fresh input tokens, $5 for five-minute cache writes, $8 for one-hour writes, $0.20 for reads and $20 for output. It priced the first call’s cache reads as one-hour writes to standardize cold starts. These estimates describe the recorded workloads, not actual invoices.

```text
estimated_usd = (
    4 × fresh_input
  + 5 × write_5m
  + 8 × (write_1h + first_call_reads)
  + 0.2 × (cache_reads − first_call_reads)
  + 20 × output_tokens
) / 1,000,000
```

We recomputed every total and cost estimate in the CSV from the recorded call counts. All 24 rows matched.
