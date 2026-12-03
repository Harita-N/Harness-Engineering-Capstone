# Reflection Brief — Harness Engineering Capstone

**Name:** Harita Nagarajan  
**Date:** December 3, 2026

## Environment

- **Model(s):** `claude-haiku-4-5-20251001` was used for the System 1 run.
- **OS / Python:** Udacity browser-based Linux Project Workspace, Python 3.13.0.
- **Approx. API spend:** System 1 reported an estimated cost of **$0.1357** for run `20261203_103938`. Other live API usage should be added from the generated artifacts if the final brief requires a combined total.

---

## Part 1 — Per-system

### System 1 — Agentic loop

**1. Loop control.**  
In run `20261203_103938`, `runs/20261203_103938/traces/claim_05_auto_collision.jsonl` showed the sequence `tool_use → tool_use → end_turn`. On the intermediate turns, the system continued processing tool calls such as `classify_claim`, `assess_severity`, and `route_to_adjuster`; when the model returned `end_turn`, processing stopped. **[Add exact loop file and function after inspecting the implementation.]**

**2. Anti-pattern.**  
**[Needs exact `test_antipatterns.py` evidence before answering. Do not guess.]**

**3. Tool design.**  
In `runs/20261203_103938/traces/claim_05_auto_collision.jsonl`, the model used `classify_claim` and `assess_severity` before `route_to_adjuster`, showing that classification/severity gathering and final routing are separate responsibilities. **[Add exact tool-description wording and structured-error behavior after inspecting the implementation.]**

**4. Your numbers.**  
In run `20261203_103938`, `claim_05_auto_collision` finished as **routed in 6 turns**. The complete run processed eight fixtures and reported an estimated API cost of **$0.1357** in `runs/20261203_103938/summary.md`. The exact difference from the README sample should be described using the sample's turn/cost values rather than assuming they will match, because model behavior can vary between executions.

### System 2 — Context strategy

**5. The reduction.**  
My `runs/20261203-104936/budget.json` recorded a baseline of **38,708 tokens** and an assembled context of **16,872 tokens**, a **56.41% reduction**, exceeding the 50% requirement. The active-context section was the largest component at **15,789 tokens**, compared with 204 tokens for Case Facts, 365 for the resolved-refund section, and 532 for the resolved-subscription section. Active context remains verbatim because it contains the current unresolved conversation where exact recent wording and details are most important for answering the customer's current questions.

**6. Summarize vs preserve.**  
The strategy compresses resolved or older material while preserving the information most relevant to the active issue exactly. In `runs/20261203-104936/budget.json`, the assembled context contained **204 Case Facts tokens, 365 resolved-refund tokens, 532 resolved-subscription tokens, and 15,789 active-context tokens**, for **16,872 total tokens** versus the 38,708-token baseline. This position-aware strategy saves tokens on older/resolved information while protecting the recent context needed for accurate answers.

**7. Facts block.**  
In run `20261203-104936`, the full evaluation in `eval.jsonl` passed **6/6 questions**. In the control evaluation with the Case Facts block removed, **Q6 regressed and failed**, while Q1 still passed. This demonstrates that a small explicit facts section can preserve critical information that may otherwise be lost or become difficult to recover after conversation compression.

### System 3 — Claude Code config

**8. Path-scoped rules.**  
**[Needs exact rule filename and glob frontmatter before answering.]**

**9. Forked skill.**  
The deploy-check skill in `.claude/skills/deploy-check/SKILL.md` declares `context: fork` and restricts `allowed-tools` to read-oriented operations including `Read`, `Grep`, `Glob`, and specific Git/GitHub commands such as `git status`, `git diff`, `git log`, `git rev-parse`, `git ls-files`, and `gh pr view`. My System 3 configuration validated successfully with **35 passing tests**, and `system3-validator.txt` reported **OK**. Forking keeps deployment-analysis exploration out of the main conversation context, while the allowlist prevents the skill from modifying repository files. Without the fork, exploratory details could pollute the main context; without the read-only allowlist, a validation skill could potentially make changes while it is supposed to inspect them.

### System 4 — Orchestration

**11. Push work down.**  
My System 4 warm tier contained **40 defects**, while the SQL query for records after `2026-04-01T00:00:00Z` returned only **17**, matching the `run_shift done: shift=C new=17` output from my Shift C run. In `shift_monitor/warm.py`, the system creates the `idx_defects_ts` index on `defects(ts)` and filters records using a query with `WHERE ts > ? ORDER BY ts DESC LIMIT ?`. This pushes selection into SQLite before any model processing occurs, so the model sees the 17 relevant new defects rather than the full 40-record history. The approach lowers context load and also prevents old defect history from competing with current-shift evidence.

**12. Crash recovery.**  
System 4 implements the resume-versus-fresh decision in `shift_monitor/recovery.py`, where `STALE_RESUME_THRESHOLD_MINUTES = 30`. A usable session within that 30-minute window is resumed, while missing or older state results in a fresh session; the behavior is covered by my System 4 suite of **33 passing tests**. The source explains that 30 minutes is about 1/16 of an eight-hour shift, so an older partial session is considered stale. Starting fresh with the prior summary injected is safer for stale work because the model receives compact, known-good context rather than continuing from an old partially completed session whose assumptions may no longer reflect the current shift.

**13. Small state.**  
After my Shift C run, `data/hot_state.json` was only **965 bytes**, well below the approximately 5 KB budget. The file kept compact information such as recent defect hashes, the current shift summary, active alerts, and threshold statuses instead of accumulating the entire defect history. Keeping hot state bounded matters because this architecture runs indefinitely across shifts; without a strict budget, cross-session context would continually grow in cost and potentially introduce stale information.

---

## Part 2 — Synthesis

**14. Three layers.**

- **Model:** In System 1 run `20261203_103938`, the model produced decisions represented in the trace by `stop_reason` values and tool calls such as `classify_claim`, `assess_severity`, and `route_to_adjuster`.
- **Harness:** System 3's configuration layer was validated by `system3-validator.txt`, which reported **`OK`**, with the accompanying suite reporting **35 passing tests**. **[Add a named CLAUDE.md/rule/skill file.]**
- **Orchestration:** System 4's shift pipeline coordinated persistent state and a filtered workload. Its Shift C run processed **17 new defects**, producing `data/hot_state.json` at **965 bytes** and appending a Shift C record to `data/shift_scratchpad.jsonl`.

Together, these show distinct responsibilities: the model makes semantic decisions, the harness constrains how model-driven work is performed, and orchestration determines how work and state are managed across sessions.

**15. Deterministic vs prompt.**  
**[Needs one exact code-enforced example and one exact prompt-guided example from the implementation before answering.]**

**16. Context, two faces.**  
System 2 manages context **within one long conversation**. In `runs/20261203-104936/budget.json`, it reduced **38,708 baseline tokens to 16,872 assembled tokens**, a **56.41% reduction**, while still passing **6/6** evaluation questions. System 4 applies the same principle across sessions: instead of accumulating every past defect in model context, it SQL-filters recent work and keeps `data/hot_state.json` to only **965 bytes** after processing 17 new Shift C defects. Both designs preserve high-value context while discarding or externalizing lower-value history, but System 2 accomplishes this through intra-session summarization/selection whereas System 4 uses persistence tiers and database filtering between sessions.

**17. Reliability you can't see in one run.**  
System 4's **33-test** suite checks crash-recovery cases that a single successful Shift C run cannot demonstrate. The visible tests exercised resume/fresh decisions at different ages, including the **30-minute staleness threshold**, as well as missing and incomplete state cases. This matters before shipping because a successful normal run only establishes the happy path; recovery behavior determines whether the orchestrator remains safe and predictable after interruption or stale state.

**18. Blast radius.**  
System 4 has a bounded blast radius because model analysis operates on a SQL-filtered defect slice and compact state rather than unrestricted historical state; my Shift C run processed **17 defects** and left `data/hot_state.json` at **965 bytes**. **[Add the exact deterministic enforcement/kill-switch mechanism from the implementation before final submission.]** This separation limits how much persistent operational context a faulty model response can influence at once.

---

## Part 3 — Honest assessment

**19. What broke.**  
System 1 initially failed for me with **`No module named claims_intake`** even though its test suite had previously passed **30 tests**. I found that I was in the correct `solution` directory but the previously created virtual environment was one level above it at `../.venv`; activating it with `source ../.venv/bin/activate` restored the correct Python environment. I also initially found `ANTHROPIC_API_KEY` unset in the Udacity Project Workspace, so I retrieved the course-provided `voc-` credential through Udacity Cloud Resources and configured `ANTHROPIC_BASE_URL=https://claude.vocareum.com` before run `20261203_103938`.

**20. What you'd change.**  
I would make environment validation an explicit preflight step before any paid model call. My System 1 problems were caused by an inactive virtual environment and initially missing API configuration, even though the implementation itself already passed **30 tests**. A small preflight that checks the active interpreter, installed project package, API-key presence, Vocareum base URL, and writable evidence directory would fail fast with a clear message before starting a run, reducing setup errors without changing the system's agentic behavior.