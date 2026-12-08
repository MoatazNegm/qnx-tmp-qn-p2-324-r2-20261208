# Fix task QN-P2-324 (re-offer r2): changeover report rows missing on page 5 (plant manager)

## Why a re-offer
The first round (task t-694067ffc96614e7, fix repo `qnx-fix-qn-p2-324-client2-20261208` @4c80c57, kept for reference) was
validated, but it was sliced on the OLD base (QN Lean @9cc1a07). Meanwhile the fix for QN-P1-178 (role change: the technician
may no longer start/end a changeover) was merged into the same file. The first-round fix code itself applies cleanly, but its
sheet CO324-04 step 1 and the coder test "neighbour regression: floor list (line 14) ..." pin line 14 to the PRE-178 floor list
`['Machine Operator', 'Maintenance Technician', 'Supervisor']`, so they fail on the merged module. This slice is cut from the
merged base: branch `nats-trial-20261208` @580919e (includes QN-P1-178 a894fbb).

## The new base (already in this slice, do NOT change it)
`features/changeover/ui/ChangeoverPanel.tsx` lines 14-16 are now the 178 role change:
```
  // QN-P1-178: start/end form and end buttons only for the operator and the supervisor; the technician still marks tasks done
  const floor = ['Machine Operator', 'Supervisor'].includes(role);
  const taskWorker = floor || role === 'Maintenance Technician';
```
`floor` (line 15) is the new floor list; `taskWorker` gates the task "Done" button. Any neighbour check must expect THIS text
(prefer matching the text, not a fixed line number). Because of the two added lines, the report block is now at lines ~61-64.

## Bug
QN Lean MS-08 (SMED changeover), platform test 324 step 4098: the plant manager reads the changeover REPORT ROWS on screen
(one row per completed changeover: C1 SKU-01 -> SKU-02 25 min, target 20 min, +5, internal 17 / external 8; C2 SKU-02 -> SKU-03
15 min, target 'not defined', internal 15 / external 0). Page 5 shows only the line summary (Line 1 | 2 | 20 | 1 of 1).

## Evidence
Judge (opus high): `GET /api/changeover/report` returns `rows` with all the right values (`summary`, `duration_min`,
`target_text`, `smed_comparison`, `internal_min`, `external_min`), but `ChangeoverPanel.tsx` (report block, lines ~61-64)
renders only `rep.lines`, never `rep.rows`; completed runs also leave the open list, so they are nowhere on screen.

## Expected behaviour
Under the existing line summary (keep it as it is), page 5 shows a table of `rep.rows`, one `<tr data-testid="co-report-row">`
per completed changeover with: line, from -> to (`summary`), duration min, target (`target_text`), SMED comparison
(`smed_comparison`, e.g. "target 20 min, +5 min (125.00 %)"), internal min, external min, status. Every role that sees page 5 sees
it (read-only, no buttons, no role condition). No row table when there are no rows. Use the existing `th`/`td` styles.

## Boundary (change ONLY this file)
- `features/changeover/ui/ChangeoverPanel.tsx` (the report block at the end of `ChangeoverPanel`, lines ~61-64)

Do not touch lines 14-16 (the 178 role lists). `features/changeover/server/msChangeover.js` is in the slice READ-ONLY (it already
returns the rows; it also carries 178's server role check). Everything else is a STUB or test support (`server/msOps.js`,
`client/src/shared/*`, `tests/harness.js`): do not change them; the master drops them.

## Module test
`node --test tests/*.test.js` (Node 20+, no install). TSX is checked statically (no build). Before the fix the two BUG tests
fail; after it all pass. Add at least 5 test cases of your own in `tests/` (normal, edge, refusal, neighbour regression, role
variant) and >= 5 sheets under `sheets/`. You may reuse the first round's repo, but move every line-14 / floor-list pin to the
post-178 text above (sheet CO324-04 and the coder neighbour test), and check them on THIS slice.

## Return
Publish your fixed slice as a NEW public repo (e.g. `qnx-fix-qn-p2-324-r2-client2-20261208`) and send its name back as the
result of this task.
