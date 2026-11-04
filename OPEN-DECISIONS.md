# Open decisions

One block per 👤 row. Five fields, every one required — a decision brief with a missing field renders as `MISSING` on his page.

None open. `DEC-0012` (the only one filed) was withdrawn 2026-10-02 — its underlying cause (`ruff format --check` failing on 54 files on `main`) was fixed in the same build cycle with `ruff format agent_reach tests`, so no ruling was needed. See `PROJECT-LEDGER.md` (`OI-0012`, `WITHDRAWN`) and `LEDGER-ARCHIVE.md` for evidence.

## DEC-0024 — Will you open https://github.com/petebeke/Agent-Reach/actions and click the one-time 'I understand my workflows, go ahead and…?

<!-- park-key: gh-actions-fork-enable-agent-reach -->
**Row:** OI-0024 (PRJ-002)
**Clock:** not urgent, but it blocks the row above until answered
**What is true right now:** OBSERVED 2026-10-05: pushed 6c1e02f/6d5f425/780d08c/89e0e5a to origin/main (OI-0015 DONE); pushed demo/ci-lint-gate-red-check and opened https://github.com/petebeke/Agent-Reach/pull/1 (OI-0018). gh api repos/petebeke/Agent-Reach/actions/runs -> total_count=0 across all history incl. 2 pushes to main + 2 to the demo branch today; gh run list on the PR's branch -> 'no checks reported'; a fresh nudge commit pushed to rule out propagation delay produced no run after 20s.
**Your options:** A) Click the banner at https://github.com/petebeke/Agent-Reach/actions (~1 click, 10s) -> OI-0018/OI-0021 finish inside PR #1 with no further action from you. B) Leave Actions disabled -> PRJ-002's own DoD second clause ('a Checks-tab URL or screenshot ... cannot be simulated locally') goes unmet and the project closes PARTIAL, not DONE.
**The moment you answer:** I open PR #1's Checks tab, confirm the lint job is red, copy its URL, revert agent_reach/_ci_lint_demo.py, push, confirm the same check goes green, close PR #1 with --delete-branch, and mark OI-0018/OI-0021/PRJ-002 DONE with the Checks URL as evidence.

## DEC-0025 — Should it be dropped, re-scoped, or do you want to unblock it yourself?

**Row:** OI-0025 (PRJ-002)
**Clock:** not urgent, but it blocks the row above until answered
**What is true right now:** PRJ-002 is "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…". the remedy ladder is spent for CLEAN-NOOP after 2 prior cycle(s) (2 re-escalation(s) of the same incident) and keeps producing nothing.
**Your options:** (a) Drop PRJ-002 — COST: its cycles stop being spent estate-wide, and whatever is still sitting unfiled or unbuilt in it stays that way. (b) Re-scope PRJ-002 (currently: "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…") — COST: narrow what it is allowed to hold or attempt, so a remedy this estate already knows can actually clear it; needs a read from you on the new scope. (c) Tell me what to try — COST: you name a remedy, I run it, and it counts as a genuinely new attempt rather than a repeat of one already spent.
**The moment you answer:** the item is re-queued and built normally — the withhold clears itself the moment it produces real output again

## DEC-0026 — Should it be dropped, re-scoped, or do you want to unblock it yourself?

**Row:** OI-0026 (PRJ-002)
**Clock:** not urgent, but it blocks the row above until answered
**What is true right now:** PRJ-002 is "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…". the remedy ladder is spent for CLEAN-NOOP after 7 prior cycle(s) (2 re-escalation(s) of the same incident) and keeps producing nothing.
**Your options:** (a) Drop PRJ-002 — COST: its cycles stop being spent estate-wide, and whatever is still sitting unfiled or unbuilt in it stays that way. (b) Re-scope PRJ-002 (currently: "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…") — COST: narrow what it is allowed to hold or attempt, so a remedy this estate already knows can actually clear it; needs a read from you on the new scope. (c) Tell me what to try — COST: you name a remedy, I run it, and it counts as a genuinely new attempt rather than a repeat of one already spent.
**The moment you answer:** the item is re-queued and built normally — the withhold clears itself the moment it produces real output again

## DEC-0027 — Should it be dropped, re-scoped, or do you want to unblock it yourself?

**Row:** OI-0027 (PRJ-002)
**Clock:** not urgent, but it blocks the row above until answered
**What is true right now:** PRJ-002 is "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…". the remedy ladder is spent for CLEAN-NOOP after 8 prior cycle(s) (3 re-escalation(s) of the same incident) and keeps producing nothing.
**Your options:** (a) Drop PRJ-002 — COST: its cycles stop being spent estate-wide, and whatever is still sitting unfiled or unbuilt in it stays that way. (b) Re-scope PRJ-002 (currently: "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…") — COST: narrow what it is allowed to hold or attempt, so a remedy this estate already knows can actually clear it; needs a read from you on the new scope. (c) Tell me what to try — COST: you name a remedy, I run it, and it counts as a genuinely new attempt rather than a repeat of one already spent.
**The moment you answer:** the item is re-queued and built normally — the withhold clears itself the moment it produces real output again

## DEC-0028 — Should it be dropped, re-scoped, or do you want to unblock it yourself?

**Row:** OI-0028 (PRJ-002)
**Clock:** not urgent, but it blocks the row above until answered
**What is true right now:** PRJ-002 is "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…". the remedy ladder is spent for CLEAN-NOOP after 9 prior cycle(s) (4 re-escalation(s) of the same incident) and keeps producing nothing.
**Your options:** (a) Drop PRJ-002 — COST: its cycles stop being spent estate-wide, and whatever is still sitting unfiled or unbuilt in it stays that way. (b) Re-scope PRJ-002 (currently: "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…") — COST: narrow what it is allowed to hold or attempt, so a remedy this estate already knows can actually clear it; needs a read from you on the new scope. (c) Tell me what to try — COST: you name a remedy, I run it, and it counts as a genuinely new attempt rather than a repeat of one already spent.
**The moment you answer:** the item is re-queued and built normally — the withhold clears itself the moment it produces real output again

## DEC-0029 — Should it be dropped, re-scoped, or do you want to unblock it yourself?

**Row:** OI-0029 (PRJ-002)
**Clock:** not urgent, but it blocks the row above until answered
**What is true right now:** PRJ-002 is "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…". the remedy ladder is spent for CLEAN-NOOP after 10 prior cycle(s) (5 re-escalation(s) of the same incident) and keeps producing nothing.
**Your options:** (a) Drop PRJ-002 — COST: its cycles stop being spent estate-wide, and whatever is still sitting unfiled or unbuilt in it stays that way. (b) Re-scope PRJ-002 (currently: "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…") — COST: narrow what it is allowed to hold or attempt, so a remedy this estate already knows can actually clear it; needs a read from you on the new scope. (c) Tell me what to try — COST: you name a remedy, I run it, and it counts as a genuinely new attempt rather than a repeat of one already spent.
**The moment you answer:** the item is re-queued and built normally — the withhold clears itself the moment it produces real output again

## DEC-0030 — Should it be dropped, re-scoped, or do you want to unblock it yourself?

**Row:** OI-0030 (PRJ-002)
**Clock:** not urgent, but it blocks the row above until answered
**What is true right now:** PRJ-002 is "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…". the remedy ladder is spent for CLEAN-NOOP after 11 prior cycle(s) (6 re-escalation(s) of the same incident) and keeps producing nothing.
**Your options:** (a) Drop PRJ-002 — COST: its cycles stop being spent estate-wide, and whatever is still sitting unfiled or unbuilt in it stays that way. (b) Re-scope PRJ-002 (currently: "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…") — COST: narrow what it is allowed to hold or attempt, so a remedy this estate already knows can actually clear it; needs a read from you on the new scope. (c) Tell me what to try — COST: you name a remedy, I run it, and it counts as a genuinely new attempt rather than a repeat of one already spent.
**The moment you answer:** the item is re-queued and built normally — the withhold clears itself the moment it produces real output again

## DEC-0031 — Should it be dropped, re-scoped, or do you want to unblock it yourself?

**Row:** OI-0031 (PRJ-002)
**Clock:** not urgent, but it blocks the row above until answered
**What is true right now:** PRJ-002 is "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…". the remedy ladder is spent for CLEAN-NOOP after 12 prior cycle(s) (7 re-escalation(s) of the same incident) and keeps producing nothing.
**Your options:** (a) Drop PRJ-002 — COST: its cycles stop being spent estate-wide, and whatever is still sitting unfiled or unbuilt in it stays that way. (b) Re-scope PRJ-002 (currently: "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…") — COST: narrow what it is allowed to hold or attempt, so a remedy this estate already knows can actually clear it; needs a read from you on the new scope. (c) Tell me what to try — COST: you name a remedy, I run it, and it counts as a genuinely new attempt rather than a repeat of one already spent.
**The moment you answer:** the item is re-queued and built normally — the withhold clears itself the moment it produces real output again

## DEC-0032 — Should it be dropped, re-scoped, or do you want to unblock it yourself?

**Row:** OI-0032 (PRJ-002)
**Clock:** not urgent, but it blocks the row above until answered
**What is true right now:** PRJ-002 is "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…". the remedy ladder is spent for CLEAN-NOOP after 13 prior cycle(s) (8 re-escalation(s) of the same incident) and keeps producing nothing.
**Your options:** (a) Drop PRJ-002 — COST: its cycles stop being spent estate-wide, and whatever is still sitting unfiled or unbuilt in it stays that way. (b) Re-scope PRJ-002 (currently: "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…") — COST: narrow what it is allowed to hold or attempt, so a remedy this estate already knows can actually clear it; needs a read from you on the new scope. (c) Tell me what to try — COST: you name a remedy, I run it, and it counts as a genuinely new attempt rather than a repeat of one already spent.
**The moment you answer:** the item is re-queued and built normally — the withhold clears itself the moment it produces real output again

## DEC-0033 — Should it be dropped, re-scoped, or do you want to unblock it yourself?

**Row:** OI-0033 (PRJ-002)
**Clock:** not urgent, but it blocks the row above until answered
**What is true right now:** PRJ-002 is "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…". the remedy ladder is spent for CLEAN-NOOP after 14 prior cycle(s) (9 re-escalation(s) of the same incident) and keeps producing nothing.
**Your options:** (a) Drop PRJ-002 — COST: its cycles stop being spent estate-wide, and whatever is still sitting unfiled or unbuilt in it stays that way. (b) Re-scope PRJ-002 (currently: "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…") — COST: narrow what it is allowed to hold or attempt, so a remedy this estate already knows can actually clear it; needs a read from you on the new scope. (c) Tell me what to try — COST: you name a remedy, I run it, and it counts as a genuinely new attempt rather than a repeat of one already spent.
**The moment you answer:** the item is re-queued and built normally — the withhold clears itself the moment it produces real output again

## DEC-0034 — Should it be dropped, re-scoped, or do you want to unblock it yourself?

**Row:** OI-0034 (PRJ-002)
**Clock:** not urgent, but it blocks the row above until answered
**What is true right now:** PRJ-002 is "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…". the remedy ladder is spent for CLEAN-NOOP after 17 prior cycle(s) (2 re-escalation(s) of the same incident) and keeps producing nothing.
**Your options:** (a) Drop PRJ-002 — COST: its cycles stop being spent estate-wide, and whatever is still sitting unfiled or unbuilt in it stays that way. (b) Re-scope PRJ-002 (currently: "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…") — COST: narrow what it is allowed to hold or attempt, so a remedy this estate already knows can actually clear it; needs a read from you on the new scope. (c) Tell me what to try — COST: you name a remedy, I run it, and it counts as a genuinely new attempt rather than a repeat of one already spent.
**The moment you answer:** the item is re-queued and built normally — the withhold clears itself the moment it produces real output again

## DEC-0035 — Should it be dropped, re-scoped, or do you want to unblock it yourself?

**Row:** OI-0035 (PRJ-002)
**Clock:** not urgent, but it blocks the row above until answered
**What is true right now:** PRJ-002 is "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…". the remedy ladder is spent for CLEAN-NOOP after 18 prior cycle(s) (3 re-escalation(s) of the same incident) and keeps producing nothing.
**Your options:** (a) Drop PRJ-002 — COST: its cycles stop being spent estate-wide, and whatever is still sitting unfiled or unbuilt in it stays that way. (b) Re-scope PRJ-002 (currently: "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…") — COST: narrow what it is allowed to hold or attempt, so a remedy this estate already knows can actually clear it; needs a read from you on the new scope. (c) Tell me what to try — COST: you name a remedy, I run it, and it counts as a genuinely new attempt rather than a repeat of one already spent.
**The moment you answer:** the item is re-queued and built normally — the withhold clears itself the moment it produces real output again

## DEC-0036 — Should it be dropped, re-scoped, or do you want to unblock it yourself?

**Row:** OI-0036 (PRJ-002)
**Clock:** not urgent, but it blocks the row above until answered
**What is true right now:** PRJ-002 is "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…". the remedy ladder is spent for CLEAN-NOOP after 19 prior cycle(s) (4 re-escalation(s) of the same incident) and keeps producing nothing.
**Your options:** (a) Drop PRJ-002 — COST: its cycles stop being spent estate-wide, and whatever is still sitting unfiled or unbuilt in it stays that way. (b) Re-scope PRJ-002 (currently: "A PR opened against the real GitHub repo (github.com/Panniantong/Agent-Reach) that fails `ruff check`, `ruff format --check`, or `mypy agent_reach` shows a red CI check in GitHub's own PR UI — the original PRJ-001 goal, which remains unmet until GitHub itself actually carries the workflow, not just…") — COST: narrow what it is allowed to hold or attempt, so a remedy this estate already knows can actually clear it; needs a read from you on the new scope. (c) Tell me what to try — COST: you name a remedy, I run it, and it counts as a genuinely new attempt rather than a repeat of one already spent.
**The moment you answer:** the item is re-queued and built normally — the withhold clears itself the moment it produces real output again

## Settled decisions (history)

> Decisions whose work is complete. Kept for the record; nothing here is waiting on you.

