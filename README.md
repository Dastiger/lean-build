<h1 align="center">/lean-build</h1>
<p align="center"><strong>An open-source Claude Code skill for focused edits and shorter answers.</strong></p>
<p align="center">
  <a href="#install">Install</a> &nbsp;·&nbsp;
  <a href="SKILL.md">Read the skill</a> &nbsp;·&nbsp;
  <a href="benchmarks/README.md">Benchmarks</a> &nbsp;·&nbsp;
  <a href="LICENSE">MIT</a>
</p>

<p align="center">
  <a href="https://github.com/Dastiger/lean-build/raw/refs/heads/main/assets/grandmas-table.mp4">
    <img src="assets/grandmas-table.webp" width="800" alt="Grandma’s Table. A 36-second replay of Claude Code building a searchable family cookbook with /lean-build, followed by the token comparison.">
  </a>
</p>
<p align="center">
  <a href="https://github.com/Dastiger/lean-build/raw/refs/heads/main/assets/grandmas-table.mp4">Download the trailer with sound (MP4, 36s)</a> &nbsp;·&nbsp;
  <a href="benchmarks/README.md#grandmas-table">See the cookbook benchmark</a>
</p>

We gave Claude Code the same recipe notes and photos twice. With `/lean-build`, it used **48.8% fewer output tokens** (13,783 → 7,056) and **1.0% fewer total tokens**. Both cookbooks passed all 15 browser checks.

## Install

The entire skill lives in [one Markdown file](SKILL.md). It needs no build step, package manager or background service.

**macOS or Linux**

```sh
git clone --depth 1 https://github.com/Dastiger/lean-build.git "$HOME/.claude/skills/lean-build"
```

**Windows PowerShell**

```powershell
git clone --depth 1 https://github.com/Dastiger/lean-build.git "$HOME\.claude\skills\lean-build"
```

Open Claude Code and type `/lean-build` followed by your request. Use lowercase. For a single project, copy only [SKILL.md](SKILL.md) to `.claude/skills/lean-build/SKILL.md` in the project root. See [Claude Code’s skill guide](https://code.claude.com/docs/en/skills) for installation scopes.

## Examples

A customer clicks **Pay**. The payment goes through, but the server times out before it saves the order. When the customer tries again, they get charged twice.

`/lean-build` asks Claude to trace the failure across the codebase, change only what the fix requires, and test the cases that could break it.

```text
/lean-build Make checkout safe to retry across the API, database,
and payment provider. Keep existing clients working.

Use one idempotency key per checkout attempt. If two requests arrive
at once, create one order and charge once. If the provider accepts
payment but our server crashes before saving the result, recover the
original payment on retry. Reject a reused key if the cart has changed.

Add a backward-compatible migration and integration tests for concurrent
requests, crash recovery, and conflicting carts. Run the checkout suite
and flag any provider behavior you couldn't verify.
```

**For a smaller fix**, a couple of lines are enough.

```text
/lean-build Prices like $1.15 save as $1.14. Fix rounding for prices, tax
and discounts. Add regression tests for each.
```

In a separate six-task order benchmark, lean-build v3 used **35% fewer output tokens** and reduced **estimated cost by 26%**. Both versions passed all six task checks.

## What changes

| When Claude… | The skill asks it to… |
| --- | --- |
| Reads code | Search for the exact symbol and open the relevant section. |
| Makes a change | Reuse existing helpers, keep edits local and skip unrelated features. |
| Builds a UI | Give the main content visual priority, group related controls and check narrow screens. |
| Handles saved data | Read the latest state before writing, preserve unreadable data and offer undo or confirmation for deletion. |
| Checks the result | Exercise the risky logic and show failures and totals. |
| Hands work back | Say what works, how to use it and what remains unchecked in up to three lines. |

### Try it on a real task

```text
/lean-build Add partial refunds. Reject over-refunds without changing
inventory. Test both successful and rejected refunds.
```

```text
/lean-build Build an offline flashcard app in one HTML file.
Support keyboard study, undo on delete and edits from two tabs.
```

**Want broader coverage?** Name the checks you need in the prompt. The skill favors a focused check by default. In the order benchmark, the projects built with the skill averaged 17 passing project tests versus 28.3 without it.

## Results

### Interface builds

We tested the updated skill against Claude Code with skills disabled. Both versions passed the same Chrome checks, including layout checks at desktop and mobile widths.

| Build | Output tokens | Total tokens | Checks per build |
| --- | ---: | ---: | ---: |
| Camera landing page | 70.9% fewer | 45.3% fewer | 14/14 |
| Invoice dashboard | 48.5% fewer | 4.3% more | 18/18 |

Total tokens include input and cache traffic. [Compare the updated skill, v3 and both controls →](benchmarks/README.md#interface-builds)

### Pong-style game comparison

After building two Pong-style games, **Neon Volley** and **Neon Rally**, we tried a controlled comparison. We gave Claude Code the same brief twice for **Orbit Rally**, a paddle game with a gravity well that bends the ball’s path. One run used `/lean-build` v3.

![Orbit Rally token comparison. Without skill, 44,844 total and 15,073 output tokens. With lean-build v3, 31,633 total and 7,069 output tokens. Both passed 19 of 19 Chrome checks.](assets/orbit-rally-tokens.gif)

The v3 run used **29.5% fewer total tokens** and **53.1% fewer output tokens**. The baseline also added touch controls and on-screen buttons beyond the brief. [See the exact prompt, token breakdown and gameplay checks →](benchmarks/README.md#orbit-rally)

### Cost by task with v3

Average estimated cost per run with Claude Opus 5.6 at high effort.

| Task | Without skill | With lean-build v3 | Cost reduction |
| --- | ---: | ---: | ---: |
| Offline flashcard app | $0.861 | **$0.600** | **30.3%** |
| Six changes to an order system | $1.411 | **$1.044** | **26.0%** |
| Clean up a folder | $0.371 | $0.367 | 1.2% |
| Migrate saved contacts | $0.387 | $0.384 | 0.9% |

The biggest savings came from building the app and editing the order system. Cleanup and migration cost about the same either way.

[**Explore the benchmark and verification results →**](benchmarks/README.md) &nbsp; · &nbsp; [Download the run data](benchmarks/runs.csv)

---

[MIT License](LICENSE) · Dastiger
