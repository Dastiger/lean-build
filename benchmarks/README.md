[← lean-build](../README.md) · [Run data (CSV)](runs.csv)

# Benchmark results

The same order-system brief took **25,920 output tokens** on average without the skill and **16,827** with lean-build v3. Both groups passed all six task checks. The flashcard app showed the largest cost reduction, at **30.3%**.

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

**Rounding regression.** Both focused tests passed on v3 build 1. They exercised typed prices, half-cent rounding, taxes and percentage discounts across 0–20,000 cents. The example in the demo comes from a price of $1.15 that had been stored as $1.14.

### Flashcards · Chrome

Each of the six saved apps passed the 15 core checks again. Separate browser sessions exercised these storage and deletion cases.

| Rerun | Baseline | v3 |
| --- | ---: | ---: |
| Two tabs added cards and retained all three after reload | 3/3 | 3/3 |
| Could add a card after loading malformed or unexpected data | 3/3 | 3/3 |
| Retained a copy of unreadable data | 2/3 | 3/3 |
| Provided working undo or confirmation before deletion | 1/3 | 3/3 |

## How to read the numbers

- **Setup** — Claude Code 2.1.332, Opus 5.6, high effort. Each task had three runs per variant. Both variants used the same local host application. Baseline means the skill was off. The flashcard and order baselines were recorded earlier.
- **Version** — [SKILL.md](../SKILL.md) matches the v3 skill used for the order benchmark byte for byte. The tables use the final v3 wording. The preceding v3 draft averaged $0.625 on flashcards, compared with $0.600 for the released wording.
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
