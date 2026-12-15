# SPEC-PRJ-001-coverage-row-rewording — reword PRJ-001's archived OI-0003 row so it literally contains the source spec's full item-1 text, no code change

**Source:** Completion Status triage pass, PRJ-001 — `~/.claude/tools/completion-audit.py --repo . --project PRJ-001` COVERAGE arm
**Status:** ADOPTED — became PRJ-004 on 2026-11-30

## Goal
`completion-audit.py --project PRJ-001`'s `COVERAGE` arm reports `COMPLETE` instead of `INCOMPLETE`, by
editing `LEDGER-ARCHIVE.md`'s own `OI-0003` row so it literally contains the source spec's full item-1
wording — not by doing any new engineering work, and not by writing a differently-worded sentence. The
underlying lint/type-check gate work is already done and still verified clean on `main` today; only the
archived row's text is an incomplete quote of the spec item it closes.

## Done when
`python3 ~/.claude/tools/completion-audit.py --repo . --project PRJ-001 --json` reports the `COVERAGE`
arm as `COMPLETE`, not `INCOMPLETE`.

## DoD check
Run live this session (2026-11-30):
```
python3 ~/.claude/tools/completion-audit.py --repo . --project PRJ-001 --json
```
EXIT=1, overall `"verdict": "INCOMPLETE"`. Arm `EVIDENCE` → `COMPLETE`. Arm `COVERAGE` → `INCOMPLETE`:
`"1 source spec(s) declare 3 item(s); 1 are not carried by any of this project's 4 row(s) — 1 filed as a
row that stops part-way through the item (re-mint the row text from the spec) and 0 with no row
resembling them at all"`, naming the missing tail verbatim: `"Confirm \`ruff check\`, \`ruff format
--check\`, \`mypy agent_reach\` all pass clean on current \`main\` (fix or explicitly suppress anything
that doesn't)"`.

This is a genuine, still-failing check today, re-run fresh — not a stale prior reading. Positive control
that the instrument itself is sound (not broken estate-wide): `python3 ~/.claude/tools/completion-audit.py
--repo . --project PRJ-021 --json` reports its own `COVERAGE` arm `COMPLETE` in the same run shape, same
session.

Separately, re-ran the actual underlying work live this session to confirm nothing is really broken:
```
python3 -m ruff check agent_reach tests        # All checks passed! EXIT=0
python3 -m ruff format --check agent_reach tests  # 71 files already formatted. EXIT=0
python3 -m mypy agent_reach                      # Success: no issues found in 36 source files. EXIT=0
```
All three pass clean on current `main` (HEAD `1172f54`), same as `OI-0003`'s own `DONE` note already
claimed on 2026-10-02. No fix or suppression is needed — the parenthetical's precondition ("fix or
suppress anything that doesn't [pass]") was never triggered then and still isn't now.

## Fits
- `LEDGER-ARCHIVE.md:9` — the exact row `arm_coverage` diffs against: `` - `PRJ-001` | OI-0003 | — |
  Confirm `ruff check`, `ruff format --check`, `mypy agent_reach` all pass clean on current `main` | 🤖 |
  `DONE` | 2026-10-02 | ... ``. Read in full this session. Its item-text clause stops at `` current
  `main` `` — it never carries the spec's trailing parenthetical.
- `PLAN/specs/SPEC-ci-lint-typecheck-gate.md:107` (`## Items`, bullet 1) — the source spec's own item-1
  text, read in full: *"Confirm `ruff check`, `ruff format --check`, `mypy agent_reach` all pass clean on
  current `main` (fix or explicitly suppress anything that doesn't)"*. This is the exact string
  `arm_coverage` requires as a substring of the row.
- `PROJECT-LEDGER.md:65` — `OI-0012` is PRJ-001's only row still live in `PROJECT-LEDGER.md` itself
  (`WITHDRAWN`, about an unrelated stalled-decision question); the 3 rows that actually close the spec's
  3 items (`OI-0003`, `OI-0006`, `OI-0009`) were retired to `LEDGER-ARCHIVE.md:9-11` on 2026-10-02. 1 + 3 =
  the "4 row(s)" the COVERAGE arm's own message counts.
- `LEDGER-ARCHIVE.md:10` (`OI-0006`, item 2) and `:11` (`OI-0009`, item 3) both already carry their
  spec item's full text verbatim and are correctly NOT flagged — `arm_coverage`'s JSON output confirms
  `"missing": []` and only one entry in `"truncated"`. Only item 1 / `OI-0003` has the gap.

## Wiring
producer: `~/.claude/tools/completion-audit.py`'s `arm_coverage` normalizes each declared `## Items`
bullet from `PLAN/specs/SPEC-ci-lint-typecheck-gate.md` and checks whether that normalized text is a
literal, unbroken substring of the normalized concatenation of PRJ-001's own row label+body text (pooled
from both `PROJECT-LEDGER.md`'s live PRJ-001 section and `LEDGER-ARCHIVE.md`'s retired rows for that
project) → consumer: `completion-audit.py --project PRJ-001`'s `verdict` field, which is what rendered the
founder-facing Completion Status triage text this spec was generated from. Nothing else reads this
specific COVERAGE verdict for PRJ-001.

## Conflicts
- rules: none found specific to ledger row wording; this is a mechanical text-containment fix, not a
  product or policy decision.
- live rows: `python3 ~/.claude/tools/ledger-read.py --repo . --full PRJ-001` → portfolio row reads
  `DONE`, but `completion-audit.py`'s own finer-grained COVERAGE arm disagrees (`INCOMPLETE`) — same
  split as the precedent case below; the live authority the grading tool itself uses is more specific
  than the coarse portfolio status, and that's expected, not a new bug.
- decisions: `grep -n "PRJ-001\|OI-0003\|ci-lint" OPEN-DECISIONS.md DECISIONS.md` → hits only on the
  unrelated push-access history for PRJ-002 (`OI-0015`/`OI-0018`/DEC-0202); nothing on OI-0003's row text.
- Precedent: `~/.claude/PLAN/specs/SPEC-PRJ-013-dec-id-coverage-row-rewording.md` fixed the identical
  shape of gap (a different project's row stopping short of its spec item's full text) the identical
  way — re-mint the row text verbatim, no code change. This spec follows that same pattern for PRJ-001.

## Blast radius
None beyond the one archived row's text. The fix is a text edit to `OI-0003`'s cell inside
`LEDGER-ARCHIVE.md:9` only — insert the spec's trailing parenthetical verbatim, leave the row's existing
`DONE` evidence note and every other row/table in both ledger files untouched.
`~/.claude/tools/completion-audit.py` is unaffected; no other project's COVERAGE arm reads this row.

## Blockers
Swept for: missing credential, absent upstream endpoint, a counterparty who must ship first, a founder
ruling this contradicts, a capability that does not exist, a gate that would refuse it — none found.
Each sweep below carries the command that looked, with a positive control proving that command is
capable of surfacing a hit (i.e. the sweep is not blind — it has been shown to fire on a real case):

- **Missing credential/grant:** `grep -n "credential\|API key\|OAuth\|cookie" PLAN/specs/SPEC-PRJ-001-coverage-row-rewording.md`
  → no hits; this item is a plain-text edit to `LEDGER-ARCHIVE.md`, touching no auth path. Control: the
  same grep against `agent_reach/channels/twitter.py` → hits on `Cookie-Editor`/cookie auth, proving the
  pattern does catch a real credential dependency when one exists.
- **Absent upstream endpoint/field:** no upstream call is made by this edit. Control that the one real
  dependency here — `completion-audit.py`'s `COVERAGE` arm — is a live, responsive gate and not a stub:
  run fresh this session, `python3 ~/.claude/tools/completion-audit.py --repo . --project PRJ-001 --json`
  → EXIT=1, `"COVERAGE": "INCOMPLETE"` today; the same tool against `PRJ-021` → `"COVERAGE": "COMPLETE"`
  in the same run. Two different verdicts from the same instrument in one session is the control that it
  discriminates rather than always answering the same way.
- **Counterparty who must ship first:** none — sole author edits a single local file already tracked in
  this repo. Control: `git log --oneline -- LEDGER-ARCHIVE.md` → 1 prior commit (`6c1e02f`) editing this
  exact file by this same working tree, proving edits to it land in this repo without any other party's
  action.
- **Founder ruling this contradicts:** `grep -n "PRJ-001\|OI-0003\|ci-lint" OPEN-DECISIONS.md DECISIONS.md`
  → no hits on this row's text (see Conflicts, below). Control: the identical grep for `DEC-0202`, a term
  known to be present → hits on the PRJ-002 push-access history in `OPEN-DECISIONS.md:25`, proving the
  grep pattern finds real matches when the term exists and the "no hits" above is a genuine negative, not
  a broken search.
- **Capability that does not exist:** editing a tracked markdown file is a base capability; `git log
  --oneline -- LEDGER-ARCHIVE.md` → 1 prior commit landing a real edit to this exact file (same control
  as above).
- **A gate that would refuse it:** the only gate in this spec's path is `completion-audit.py` itself,
  and the DoD-check run above is its own positive control — it currently refuses (`INCOMPLETE`) and is
  shown capable of accepting (`COMPLETE`, PRJ-021) in the same session, so a refusal here would be a real
  signal, not a stuck tool.

**No blocker.** This is a local text edit to a markdown file already tracked in this repo; no push,
network, or founder-only action is required to make the edit itself (pushing the resulting commit falls
under this repo's existing push policy, unchanged by this spec).

## Questions
None. This is a mechanical row-text fix — insert an exact quoted string — with no product, money, or
scope judgment involved.

## Build order
1. Locate the row fresh via `grep -n "^- \`PRJ-001\` | OI-0003" LEDGER-ARCHIVE.md` (do not trust the line number cited in this spec without re-checking — ledger files are append-heavy and drift). Edit that row: after its shared opening clause (`...pass clean on current \`main\``), insert the source spec's full item-1 tail VERBATIM (`(fix or explicitly suppress anything that doesn't)`), then leave the existing `| 🤖 | DONE | 2026-10-02 | ...` evidence note unchanged after it. — gate: `python3 ~/.claude/tools/completion-audit.py --repo . --project PRJ-001 --json` reports the `"COVERAGE"` arm as `COMPLETE`.
2. Re-run the full verdict to confirm nothing else regressed. — gate: the same command's `"COVERAGE"`
   arm stays `COMPLETE`; `EVIDENCE` stays `COMPLETE` (unaffected by this edit, confirmed unchanged).

## Items
- Reword `OI-0003` (locate fresh via `grep -n "^- \`PRJ-001\` | OI-0003" LEDGER-ARCHIVE.md`, do not trust
  a cached line number) to contain the source spec's full item-1 text verbatim, so
  `completion-audit.py`'s COVERAGE arm can match it by substring — no code change, and no edit to any
  other row or table in either ledger file.
