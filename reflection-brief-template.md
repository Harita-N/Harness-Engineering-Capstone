# Reflection Brief — Harness Engineering Capstone

**Name:** Harita Nagarajan  
**Date:** December 3, 2026

## Environment

- **Model(s):** `claude-haiku-4-5-20251001` was used for the System 1 live run.
- **OS / Python:** Udacity browser-based Linux Project Workspace, Python 3.13.0.
- **Approx. API spend:** System 1 run `20261203_103938` reported an estimated API cost of **$0.1357**.

---

## Part 1 — Per-system

### System 1 — Agentic loop

**1. Loop control.**

In my System 1 run `20261203_103938`, `runs/20261203_103938/traces/claim_05_auto_collision.jsonl` recorded the sequence `tool_use → tool_use → end_turn`. The continue-versus-stop decision is implemented in `claims_intake/loop.py`: when `response.stop_reason == "tool_use"`, the harness executes the requested tools and continues the loop; when `response.stop_reason == "end_turn"`, processing terminates. Unexpected stop reasons raise an error rather than being silently retried. In my trace, the intermediate turns used tools including `classify_claim`, `assess_severity`, and `route_to_adjuster`, so the trace demonstrates that the model requests work while the harness deterministically controls execution and termination.

**2. Anti-pattern.**

`tests/test_antipatterns.py` checks that `stop_reason` is actually used as the loop-breaking signal. It verifies that the main loop can terminate based on `stop_reason` and that an unexpected value is not silently retried. This matters in my run `20261203_103938`, where `claim_05_auto_collision.jsonl` moved through `tool_use → tool_use → end_turn`; ignoring `stop_reason` could either stop the claim before routing was complete or continue making unnecessary model/tool calls after completion. My System 1 evidence also contains **30 passing tests** in `system1-pytest.txt`, so this control behavior is tested independently of the successful live run.

**3. Tool design.**

In `runs/20261203_103938/traces/claim_05_auto_collision.jsonl`, the agent first used `classify_claim` and `assess_severity`, then used `route_to_adjuster`. These tools intentionally separate evidence gathering from the terminal routing action: classification establishes the kind of claim, severity assessment establishes seriousness, and routing consumes the resulting information to choose the downstream path. That separation reduces the chance of treating an information-gathering operation as the final business action. Structured tool results also let the next model turn distinguish successful results from explicit errors and decide whether to gather additional evidence, route, or escalate rather than trying to interpret an ambiguous free-form string.

**4. Your numbers.**

In run `20261203_103938`, `claim_05_auto_collision` finished **routed in 6 turns**. The complete run processed **8 fixtures** and reported an estimated cost of **$0.1357** in `runs/20261203_103938/summary.md`. Those values are properties of my run rather than constants that should be copied from the README. Turn count and cost can vary because model decisions determine how many tool-use turns are required before the harness receives `end_turn`.

---

### System 2 — Context strategy

**5. The reduction.**

My `runs/20261203-104936/budget.json` recorded a baseline of **38,708 tokens** and an assembled context of **16,872 tokens**, a **56.41% reduction**, exceeding the 50% requirement. The active-context section dominated the assembled prompt at **15,789 tokens**, compared with **204 Case Facts tokens**, **365 resolved-refund tokens**, and **532 resolved-subscription tokens**. The active conversation is kept verbatim because it contains the current unresolved interaction, where recent wording, constraints, and customer details have the highest probability of being needed verbatim to answer the next question.

**6. Summarize vs preserve.**

The strategy compresses older or resolved portions of the conversation but preserves information whose exact wording or current relevance makes lossy compression risky. In `runs/20261203-104936/budget.json`, the final **16,872-token** context consisted of **204 Case Facts**, **365 resolved-refund**, **532 resolved-subscription**, and **15,789 active-context tokens**, compared with a raw baseline of **38,708 tokens**. This is position-aware context management: resolved history is compressed aggressively, while the active part of the conversation remains available at high fidelity. The result demonstrates that the system can substantially reduce token load without indiscriminately summarizing everything.

**7. Facts block.**

In run `20261203-104936`, the full `eval.jsonl` evaluation passed **6/6 questions**. When the Case Facts block was removed for the control evaluation, **Q6 regressed and failed**, while Q1 remained correct. This shows that the Case Facts block is not merely decorative prompt text; it preserves information that can otherwise become difficult to recover after compression. The comparison between the full run and the control provides direct evidence that a relatively small explicit facts section can protect answerability while most of the conversation is compressed.

---

### System 3 — Claude Code config

**8. Path-scoped rules.**

System 3's `.claude/rules/tests.md` declares path-scoped rules for:

- `**/*.test.tsx`
- `**/*.test.ts`

This is preferable to putting the convention in a directory-level `CLAUDE.md` because test files may be co-located with implementation files across many repository directories. The path glob makes the convention follow the file type wherever the file appears instead of depending on where a developer happened to place it. The root `CLAUDE.md` also documents the preference for `.claude/rules/` with `paths:` when a convention cuts across repository boundaries. My System 3 evidence contains **35 passing tests** and `system3-validator.txt` reporting **OK**, showing that the complete harness structure satisfied the validator.

**9. Forked skill.**

`.claude/skills/deploy-check/SKILL.md` declares `context: fork`. Its `allowed-tools` are restricted to read-oriented capabilities including `Read`, `Grep`, `Glob`, and selected inspection commands such as `git status`, `git diff`, `git log`, `git rev-parse`, `git ls-files`, and `gh pr view`. Running the skill in a fork isolates deployment investigation from the main working conversation so transient exploratory material does not consume or distort the parent context. The allowlist creates a second boundary: a skill whose purpose is inspection cannot turn itself into a code-editing workflow simply because the model decides that writing a file would be convenient. My System 3 suite passed **35 tests**, and `system3-validator.txt` reported **OK**.

**10. Scope.**

The configuration I submitted is primarily **project-scoped**: the repository's `CLAUDE.md`, `.claude/rules/tests.md`, `.claude/commands/`, and `.claude/skills/deploy-check/SKILL.md` travel with the project and define behavior that should be shared consistently by contributors. `system3-validator.txt` reported **OK**, and the associated suite passed **35 tests**, confirming that the project-level configuration satisfies the supplied validator. A user-level configuration, by contrast, is appropriate for preferences that belong to one developer rather than the repository and therefore should not be committed as team policy. In this capstone I rely on the submitted project-scoped artifacts as evidence and do not claim a personal user-level configuration artifact that was not part of my captured evidence.

---

### System 4 — Orchestration

**11. Push work down.**

My System 4 warm tier contained **40 defects**, while the SQL query for records after `2026-04-01T00:00:00Z` returned only **17**, matching the output `run_shift done: shift=C new=17`. In `shift_monitor/warm.py`, the system creates the `idx_defects_ts` index on `defects(ts)` and filters records using `WHERE ts > ? ORDER BY ts DESC LIMIT ?`. Selection therefore happens in SQLite before model processing. Instead of asking the model to inspect all 40 historical records and discover relevance itself, orchestration gives it only the 17-record working slice. This reduces token load and limits stale history from competing with current-shift evidence.

**12. Crash recovery.**

System 4 implements resume-versus-fresh logic in `shift_monitor/recovery.py`, where `STALE_RESUME_THRESHOLD_MINUTES = 30`. A usable session within that threshold can be resumed, while missing or older state causes a fresh session; the behavior is covered by my System 4 suite of **33 passing tests**. The implementation treats 30 minutes as a meaningful fraction of a shift, beyond which a partially completed session may contain assumptions that are too stale to trust. A fresh run with a compact prior summary is therefore more reliable than blindly restoring an old conversational execution context.

**13. Small state.**

After my Shift C run, `data/hot_state.json` was **965 bytes**, well below the approximately **5 KB** state budget. The file kept compact operational information such as recent defect hashes, current-shift summary, active alerts, and threshold status rather than accumulating the complete defect history. This budget matters because the system is intended to execute shift after shift indefinitely. Without bounded hot state, persistence would slowly become another growing prompt, increasing cost and carrying stale context forward forever.

---

## Part 2 — Synthesis

**14. Three layers.**

**Model:** In System 1 run `20261203_103938`, the model produced semantic decisions represented by `stop_reason` values and tool calls such as `classify_claim`, `assess_severity`, and `route_to_adjuster`. The trace `runs/20261203_103938/traces/claim_05_auto_collision.jsonl` is direct evidence of that layer.

**Harness:** System 3 makes the Harness layer concrete through `CLAUDE.md`, `.claude/rules/tests.md`, and `.claude/skills/deploy-check/SKILL.md`. The test rule applies `**/*.test.tsx` and `**/*.test.ts` conventions repository-wide, while the deploy-check skill uses `context: fork` and a read-oriented `allowed-tools` list. My evidence includes **35 passing tests** and `system3-validator.txt` reporting **OK**.

**Orchestration:** System 4 coordinates work and persistent state outside a single model interaction. My Shift C run selected **17 new defects from a 40-defect warm tier**, generated a **965-byte** `data/hot_state.json`, and appended the Shift C analysis to `data/shift_scratchpad.jsonl`.

Together, the layers separate concerns: the **Model** performs semantic reasoning, the **Harness** defines the controlled environment in which model-driven work is allowed to happen, and **Orchestration** controls workloads, persistence, recovery, and execution across sessions.

**15. Deterministic vs prompt.**

A deterministic rule appears in System 3's `.claude/skills/deploy-check/SKILL.md`: its `allowed-tools` restrict the forked skill to `Read`, `Grep`, `Glob`, and selected inspection-oriented Git/GitHub commands. That is a hard boundary; the model cannot simply decide to grant itself a write operation. System 1 provides another hard boundary in `claims_intake/loop.py`, where `tool_use` continues execution, `end_turn` terminates it, and unexpected stop reasons raise instead of silently continuing. Prompt guidance is appropriate for semantic decisions such as deciding how to classify a claim, how severe it is, or which appropriate tool should be called, as demonstrated by run `20261203_103938`. I would use prompts when model judgment is desirable, but deterministic code, validation, tool allowlists, and state budgets when violating the constraint could cause unsafe, invalid, or state-changing behavior.

**16. Context, two faces.**

System 2 manages context **inside one long conversation**. In `runs/20261203-104936/budget.json`, it reduced **38,708 baseline tokens to 16,872 assembled tokens**, a **56.41% reduction**, while the complete context still passed **6/6 evaluation questions**. System 4 applies the same principle across sessions: rather than carrying the full defect history into every shift, it SQL-filtered the **40-record warm tier down to 17 new defects** and retained only **965 bytes** in `data/hot_state.json`. The shared principle is selective retention of high-value information, but System 2 implements it through summarization and position-aware assembly within a conversation, while System 4 uses persistence tiers, SQL filtering, and bounded cross-session state.

**17. Reliability you can't see in one run.**

System 4's **33-test** suite checks crash-recovery cases that my successful Shift C run cannot demonstrate by itself. The tests exercise fresh-versus-resume decisions at different state ages, including the **30-minute staleness threshold**, as well as missing and incomplete state conditions. A happy-path run only proves that one execution succeeded; it cannot establish that a crash at an inconvenient point or restoration of stale state is handled safely. Testing these conditions matters before shipping because recovery behavior is often exercised precisely when the surrounding system is already degraded.

**18. Blast radius.**

System 4 bounds blast radius at the orchestration layer instead of allowing a model response to act over unrestricted historical state. My Shift C run selected **17 new defects from a 40-defect warm tier** through the indexed timestamp query in `shift_monitor/warm.py`, and the resulting `data/hot_state.json` remained only **965 bytes**. Those are deterministic containment mechanisms: the model receives a filtered working set, and persistent hot state is deliberately small rather than becoming an unlimited model-maintained memory. If model-driven analysis becomes unreliable or state is stale, shift execution can be stopped before additional state is committed and restarted through the recovery path; `shift_monitor/recovery.py` chooses fresh execution when prior state exceeds the **30-minute** staleness threshold instead of blindly resuming it. Together, filtered input, bounded persistence, and fresh recovery limit how far an incorrect model interpretation can propagate.

---

## Part 3 — Honest assessment

**19. What broke.**

System 1 initially failed with `No module named claims_intake` even though I had previously obtained **30 passing tests**. I discovered that I was in the correct `solution` directory but the virtual environment I had created earlier was one level above it at `../.venv`; activating it with `source ../.venv/bin/activate` restored the correct interpreter and installed package. I also initially had no `ANTHROPIC_API_KEY` in the Udacity Project Workspace, so I retrieved the course-provided Vocareum credential through Cloud Resources and configured `ANTHROPIC_BASE_URL` before run `20261203_103938`. These failures were environment/setup problems rather than failures in the supplied agent implementation.

**20. What you'd change.**

I would add an explicit environment preflight before any paid model call. My System 1 setup problems occurred because the wrong Python environment was active and the expected API configuration was initially missing even though the implementation itself already passed **30 tests**. A preflight could deterministically verify the active interpreter, import the installed project package, check that the API key and base URL are present, and verify that the evidence directory is writable before allowing the run to begin. That would fail early with a precise setup error instead of spending troubleshooting time after execution starts, while leaving the core agentic design unchanged.