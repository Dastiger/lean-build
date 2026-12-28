<p align="center">
  <img src="assets/lean-build.gif" width="720" alt="Use /lean-build in Claude Code to fix a rounding bug">
</p>

<h1 align="center">/lean-build</h1>
<p align="center"><strong>A Claude Code skill for smaller edits and shorter answers.</strong></p>
<p align="center">
  <a href="#install">Install</a> &nbsp;·&nbsp;
  <a href="SKILL.md">Read the skill</a> &nbsp;·&nbsp;
  <a href="benchmarks/README.md">Benchmarks</a> &nbsp;·&nbsp;
  <a href="LICENSE">MIT</a>
</p>

Ask Claude to fix a rounding bug and it can spend more tokens explaining the project than changing it. `/lean-build` asks Claude to find the relevant code, change the smallest useful part, check the result and give you a short handoff.

```text
/lean-build Prices like $1.15 save as $1.14. Fix rounding for prices, tax
and discounts. Add regression tests for each.
```

On a six-task order project, the skill used **35% fewer output tokens** and reduced **estimated cost by 26%**. Both versions passed all six task checks.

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

## What changes

| When Claude… | The skill asks it to… |
| --- | --- |
| Reads code | Search for the exact symbol and open the relevant section. |
| Makes a change | Reuse existing helpers, keep edits local and skip unrelated features. |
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
