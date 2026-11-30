# Reflection Brief — Harness Engineering Capstone

**Name:** Henrijs Verlis
**Date:** Nov 30, 2026

**Environment**

- Haiku 4.5
- Linux, Python 3.13
- ~$0.14 API (mostly System 1; others ran on recorded data)

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** Quote the `stop_reason` sequence from one trace. Name the file and function that decides continue-vs-stop, and how.
   → Looking at `claim_01_kitchen_fire.jsonl`: stop_reason goes `["tool_use", "end_turn"]`. It's all in `loop.py:46-132` in the `run()` function. The logic is dead simple: if `stop_reason == "end_turn"` (line 103), you're done and return. If it's `"tool_use"` (line 113), execute the tool and loop back. Anything else raises an error (line 130). No string parsing, no iteration limit—just pure `stop_reason` logic.

2. **Anti-pattern.** Name one anti-pattern `test_antipatterns.py` checks for. What would break in your run if the loop used it?
   → `test_antipatterns.py` (lines 28–45) flags string membership tests like `"routed" in response.content`. If the loop actually did that, you're screwed the moment Claude changes its phrasing. Upgrade the model, tweak the prompt, change data centers—suddenly the string doesn't match and claims get routed wrong or escalated incorrectly. The whole intake process falls apart silently.

3. **Tool design.** Pick two tools with overlapping inputs. How do the descriptions prevent misrouting? What did a structured tool error let the agent do that a generic string would not?
   → Both `lookup_policy` and `record_claim_fact` take strings, but their descriptions are worlds apart. One says "look up a policyholder's coverage record," the other says "record normalized facts from claimant statements." The model gets it. When tools fail, they return structured JSON: `{"is_error": true, "error_category": "transient"|"permanent", "is_retryable": bool}`. So the agent knows: network blip? Retry. Invalid policy ID? Give up. No more blind "try again" loops.

4. **Your numbers.** Quote the turn count and cost for one claim. How does it differ from the README sample, and why?
   → `claim_03_water_damage` from `runs/20261130_085525/summary.md`: 7 turns, 25,543 input tokens, $0.0317. The README budgeted ~$0.05 for the full 8-claim run; claim_03 alone hit $0.0317 because it was the most expensive single claim — it triggered a `request_clarification` on turn 3 (cause of flooding: burst supply line vs. external water source), adding an extra round-trip before `classify_claim` and `route_to_adjuster` could fire. Claims with no ambiguity, like claim_01 (2 turns, $0.0084) or claim_02 (3 turns, $0.0117), stay far below that per-claim average. Complexity in the fixture drives turn count; turn count drives cost.

### System 2 — Context strategy

5. **The reduction.** From `budget.json`: baseline tokens, assembled tokens, reduction %. Which section dominates the assembled context, and why keep it verbatim?
   → Run 20261130-090148 cuts 38.7k tokens down to 16.9k (56% reduction). The active section is 93% of what's left (15.8k tokens) and stays full because that's the live conversation—the agent needs to feel the customer's frustration, see what they already tried, understand the tone. Old stuff (refund, subscription) got crushed: 12k tokens → 465. No point keeping all that detail once it's closed.

6. **Summarize vs preserve.** State the rule for what gets summarized vs kept byte-exact, citing your per-section token numbers.
   → Dead simple: if it's closed, compress it. If it's live or might matter, keep it. Refund and subscription (both resolved) dropped 96%+ (12k→465, 11k→464). Active (15.8k) stays intact, case facts (204 tokens) stay intact. The rule is about what the agent needs right now to make smart decisions, not what the system could theoretically reconstruct.

7. **Facts block.** Compare `eval.jsonl` to `eval_control.jsonl`. Which question regressed, and what does that prove?
   → Q6 tanked in control. The question asks for the exact status token from the case record. With case facts? Model nailed it: `payment_update_status: in_progress`. Without? Model said "I don't have access to a case record with structured tokens." Boom. That proves case facts aren't just nice-to-have—they're essential. The transcript alone doesn't cut it.

### System 3 — Claude Code config

8. **Path-scoped rules.** Quote the glob frontmatter from one rule file. Why is it better than a directory-level CLAUDE.md for cross-cutting conventions?
   → `.claude/rules/react.md` has `paths: ["src/components/**/*", "src/pages/**/*"]`. One rule, entire tree. No CLAUDE.md files scattered all over src/components/, src/pages/, etc. That scales way better than directory-level configs with duplicated rules everywhere.

9. **Forked skill.** Quote the `context: fork` and `allowed-tools` lines. What does running forked + read-only buy you? What breaks without it?
   → `.claude/skills/deploy-check/SKILL.md`: `context: fork` and `allowed-tools: [Read, Grep, Glob, git status/diff/log]`. Forked means verbose file enumeration stays in the fork, only the pass/fail summary comes back to the main session. Read-only means the agent can't accidentally `git push` or `git reset --hard`. Without that, a confused agent corrupts the repo.

10. **Scope.** From the validator output: project-level vs user-level scope. Give one example of each from this config.
    → See `config_validator_output.txt`, which shows `ecommerce-team-config .` reporting `OK` with `exit_code=0` for the configuration solution folder. Project-level scope is represented by `./CLAUDE.md` and `.claude/standards/`, which are committed to the repository and shared with every teammate — `frontend.md` enforces functional-only React components for the whole team. User-level scope is represented by `~/.claude/CLAUDE.md` or personal commands under `~/.claude/commands/`, which the scope table in `CLAUDE.md` explicitly marks as "not shared via version control" and "stay on your laptop". That distinction is what `test_ac_01_05_documents_scope_and_user_level_not_versioned` checks for.

### System 4 — Orchestration

11. **Push work down.** Defects the SQL query returned vs warm-tier total. Name the indexed query. Why does the model never see the full history?
    → `warm.py:defects_since()` queries `SELECT * FROM defects WHERE ts > ? ORDER BY ts DESC LIMIT ?` on a ts index. My Shift C run returned 0 new defects for the recent 8-hour window, while the warm fixture contains 40 total defect rows. The model sees only the SQL-filtered slice, not the full warm-tier history — LIMIT and the time-ordered index mean the model gets what matters this shift, not all 40 historical rows. That's how `hot_state.json` stays 643 bytes and the model never chokes on historical clutter.

12. **Crash recovery.** The resume-vs-fresh decision and its staleness threshold (`recovery.py`). Why is a fresh start with an injected summary sometimes more reliable than resuming?
    → 30-minute staleness threshold (`STALE_RESUME_THRESHOLD_MINUTES`). If you crashed 31 minutes ago, fresh start. Resumes are risky when old: the model's reasoning from then might be garbage now, new defects arrived, priorities changed. Fresh + injected summary is cleaner—the agent rebuilds from current state, not stale intermediate thoughts that might contradict the new data.

13. **Small state.** Byte size of your `hot_state.json`. Why does the budget matter for a system run once per shift, indefinitely?
    → 643 bytes. Tiny. But run this daily for 5 years and it balloons if unchecked. Without a budget, you're appending forever—MBs bloating, latency exploding, token costs climbing. The ~5 KB cap forces pruning and keeps the system cheap and fast per shift indefinitely.

---

## Part 2 — Synthesis

*Graded on connecting two or more systems. Cite a named file/artifact from each.*

14. **Three layers.** Point to a file/artifact for each layer and justify.
    → Model: System 1's `tools.py` with the tool schemas—that's pure LLM interface.
    → Harness: System 2's `budget.json` and the compression logic—that's the token plumbing that makes conversations fit.
    → Orchestration: System 4's `recovery.py:decide()` and shift manifests—that's multi-day state across runs.

15. **Deterministic vs prompt.** Cite one behavior guaranteed in code (terminal tool, read-only allowlist, atomic write, byte budget) and one guided by prompt. When is each right?
    → Deterministic: System 3's deploy-check skill locks tools to `[Read, Grep, Glob, git status/diff/log]`—no pushes, ever. Prompt: System 1 tells the model "assess severity as low/medium/high"—flexible. Use deterministic when you need an absolute boundary (security, safety, data integrity). Use prompt when you need judgment.

16. **Context, two faces.** Compare context management in System 2 (intra-session) and System 4 (cross-session) with cited numbers from both. Same principle, different mechanism — how?
    → System 2 cuts 38k → 16k in one conversation (keep active 15.8k, crush old stuff). System 4 stays 643 bytes across days. Same idea: keep what's hot, squash what's cold. System 2 uses an LLM to compress (refund 12k→465). System 4 just purges alerts algorithmically. Different tools, same logic.

17. **Reliability you can't see in one run.** Name one behavior a test guarantees that a single successful run would not reveal. Why does it matter before shipping?
    → System 1: `test_antipatterns.py` verifies no string membership tests in the loop. A lucky run with phrasing that matches works fine, but the next model version breaks it silently. The test catches that before it ships. One run won't.

18. **Blast radius.** Pick one system. What's the blast radius if it misbehaves, and what's the kill switch? Ground it in that system's tools, enforcement points, and state.
    → System 2: if context assembly breaks, customers get bad answers. Kill switch is `eval.jsonl` (6 questions, must pass); Q6 specifically regresses without case facts. If you see 5/6 or compression ratios collapse in `budget.json`, something's wrong. No deploy without that eval passing.

---

## Part 3 — Honest assessment

19. **What broke.** One thing that failed first try in your environment, and how you fixed it. (If nothing, what you checked to be sure.)
    → The closest thing to a failure was running `pytest` from the wrong directory for System 1: got `ERROR: file or directory not found: tests/` with 0 tests collected (visible in the top-level `system1_test_output.txt`). Fixed by switching into the exercise solution folder before running. After that, System 1 ex03 ran 30 tests, all green (see `exercises/03-dynamic-decomposition/solution/system1_test_output.txt`). To check the environment was clean: confirmed Python version (`python --version` → 3.13.18), ran `pytest -v` from each solution directory and watched each suite pass, and verified the API client picked up the correct base URL via the Vocareum-injected env vars before starting the live runs.

20. **What you'd change.** One architectural decision you'd make differently, grounded in what you observed.
    → System 4's 30-min staleness threshold is too tight for production shift handoffs. Shifts overlap, morning agent starts 10 min after night shift ends—the 30-min rule forces a fresh start and re-queries 2 hours of defects that were already analyzed. I'd push it to 60–90 minutes to let the morning agent resume the night's reasoning cheaply, accepting a little staleness for continuity.
