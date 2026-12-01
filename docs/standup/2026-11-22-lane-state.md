# Lane state, 2026-11-22: verification and prep lane

Status record in the LANE PROTOCOL shape (AGENTS.md, section "LANE PROTOCOL", item 4),
so this lane resumes from GitHub alone.

Branch: `freebuff/efba53c4941d50ab6d8f229e`. Base read at: `main`
`573557f5cd7200da70bd472df9208e7282f40b71` (2026-11-25; originally `0b59f724`, moved
by the five docs-only filings recorded in the incident section).

## DONE

- `1b5068d` files the four acts as documents under `docs/standup/`:
  - `2026-11-22-census.md`: six open issues (31, 59, 63, 64, 67, 79) and two open PRs
    (66, 32), re-derived twice (rendered pages, then the REST API once its rate limit
    reset), with heads, bases, divergence, size and mergeable state.
  - `2026-11-22-completion-gate-readings.md`: the instrument identity at main versus the
    lane, clause_7 as written measured against main's tree (unmet, fifth sub-property),
    and every stage reading obtained here: build PASS, unit tests PASS, live contracts
    stalled on a named host, WCAG stage not runnable, semantic layer not run.
  - `2026-11-22-pr66-landing-pack.md`: divergence, the #78 and #80 cure commits and their
    content, nine ordered landing steps with the exact head each needs, and the
    precondition table with current state.
  - `2026-11-22-deploy-blocked-prep.md`: prep packs for #31, #63, #59.
- `f0692f6` records why the gate's deterministic total is missing at main (a stalled
  third-party connection, not an unrun check).
- 2026-11-25, `2026-11-25-state.md` re-derives the census from the rendered open-issue
  payload: still six issues, every `updatedAt` identical to 2026-11-24, so the `#79`
  entry of `2026-11-23T08:01:53Z` remains the newest directive. PR #66 reads `DRAFT`,
  PR #32 reads `OPEN`, both heads unmoved. Divergence `9 127`, merge tree `28002849`
  exit 0, the clause_7 patch applies at `30a29317`, and all three #78/#80 cures are on
  the PR head and absent from `main` - so the landing pack needs no amendment.
- 2026-11-25, `2026-11-25-second-reading.md` repeats the census and the chain
  preconditions at `12:43:37Z` after a second dispatch: the same six issues with every
  `updatedAt` unchanged, PR #66 `DRAFT` and PR #32 `OPEN`, all four heads unmoved,
  divergence `9 127`, merge tree `28002849` exit 0, the clause_7 patch exit 0 at
  `30a29317`, and the three #78/#80 cures still on the PR head only. It also records the
  payload's shape (`"issue":{...}` wrapper; the adjacent `"name"` is the assignee, not a
  label) so the six-issue count is reproducible from the page alone.
- 2026-11-30, two owner-free packs landed inside the 00:00 HST window:
  - `2026-11-30-59-run-protocol.md`: the #59 runner protocol as commands. Closes the gap
    between the checklist's "whoever verifies flips the constant" and what that actually
    requires: `tests/ai/agent-onboarding.test.tsx:183-186` pins
    `AGENT_ONBOARDING_RUN_STATUS` to `PENDING` and forbids `PASSED` in the markup, so the
    flip is a two-file change plus a `git grep` for other pins. Adds a measured Gate 0.
  - `2026-11-30-63-verification-sequence.md`: the #63 deployed-config half as eight numbered
    checks with commands, expected values, reading rules, and the two method-probe traps.
  - Both rest on one measurement: the live deployment is `35d931af`, **118 commits behind**
    `30a29317`, and disagrees with the lane tree in three places - it still serves
    `"perClientCap":"unset"` (removed under the #83 meter cure), it answers `405` on
    `POST /api/muse/briefing` (a route the text names), and its bundle contains no
    `Set up with your agent` surface (#59's Gate 0). Its headers, by contrast, match
    `public/_headers` on every value the privacy text uses.
- 2026-11-30, pre-cutoff pass: `2026-11-30-31-archive-refs-pack.md` completes ACT 4 for
  #31 at `main 573557f` - eight refs present, the issue's 1,1,2,1,3,1,2,2 commit counts
  reproduce, 115 changed files with 61 byte-identical to main now, 54 landed earlier and
  **0 never in main**, no tracked file referencing the refs, CI unfiltered only once a commit
  is pushed (a deletion pushes none), and the act owner-side by credential as well as policy.
  It records both line-level rules (4,744/4,950 non-space; 5,230/5,439 raw) because the
  earlier 4,868/5,073 reproduces under neither while the file totals match. Also
  `2026-11-30-84-adoption-note.md`, the L4/L6/L8 note for #84 drafted ready-to-post and not
  posted, and `2026-11-30-pre-cutoff-state.md`, the receipt stamped `23:19:17 HST`.
- Merge test of `30a29317` onto `0b59f724`: clean, exit 0, no conflicting paths, 180
  files, README and `.circleci/config.yml` both preserved. Nothing committed or pushed
  by that test; the detachment worktree was removed.
- Patch-id recount of the eight `archive/20261021/*` refs at main: 9 of 13 unique
  commits have no equivalent, which matches #64's corrected row 16 and does not
  reproduce #31's 2026-11-07 "zero" reading.
- 2026-11-24, `docs/standup/2026-11-22-deploy-blocked-prep.md` revised with the two
  things that pack was missing:
  - The #31 per-branch verdict table: all thirteen commits with both counts (13 unique,
    9 patch-distinct), tip content per file (115 files: 61 byte-identical to main now,
    54 present earlier in main's history, 0 never present), and a line-level sample
    (4,868 of 5,073 added lines present, 96.0%). Verdict: nothing on the eight refs is
    missing from main; the deletion is an authorisation act, not a content question.
  - The seven mechanical privacy-checklist rows re-run against lane head `30a29317`
    from the commit tree; all seven hold, with the `style-src 'unsafe-inline'` nuance
    recorded so a whole-policy grep does not wrongly fail row 7.
- Method scripts for the table live in the untracked `.lane/` workspace
  (`verdict.mjs`, `branch-content.mjs`, `superseded.mjs`); the doc states the method in
  prose so it can be re-run without them.
- 2026-11-24, second correction to the same pack: the `bd6e55f` similarity bullet claimed
  "the same nine symbols". Read from the trees, `src/core/similarity.ts` exports **13**
  symbols at main `0b59f724` and at `2875dd7`, and **10** at `bd6e55f` - whose ten are all
  in main's thirteen (main's extra three, `MetricRange`/`computeRanges`/`comparisonDims`,
  came in with `f91e529`, #28). The "16-line file diff" belongs to `2875dd7`; against
  `bd6e55f` the file differs by 170 lines and `src/ui/SimilarityPanel.tsx` by 93. Bullet
  rewritten with the per-rev readings and the wrong figures named as corrected.

## WIP

Nothing in flight. The gate run started for this lane was stopped after the live stage
stalled; its log is workspace-local (`.lane/`) and is deliberately not committed.

## NEXT

1. Read the CircleCI rail on the merged head once the checkpoint lifts (steps 4 and 5 of
   the landing pack).
2. Apply the clause_7 restatement at `tools/completion-gate.mjs:1189` under #79 Option B,
   then re-measure. Both wait for the lift; neither is done here.
3. Owner acts: #63 signature, #59 human run, #64 Explain split, #31 ref deletion (its
   step 3 table is now filed; only the authorisation is outstanding).

### Highest-value unstarted follow-ups (listed, not started)

1. **Bound the live-contract stage so the gate can report a total.** The deterministic
   layer's total is the one reading main has never produced here, and it is missing
   because one third-party host stalls a test for its full 300 s bound. Shorter bound or
   an env flag around the live host calls, then one run. Highest value: every #79 number
   quoted downstream depends on it.
2. **The #59 non-author run protocol is written.** `2026-11-30-59-run-protocol.md` carries the
   Gate 0 measurement, the preflight table, the run in capture order, the capture template and
   the verifier's two-file flip. What remains is a deployment, then a human.
3. **#63's deployed-config half is a command sequence.** `2026-11-30-63-verification-sequence.md`
   carries eight numbered checks with expected values and today's baseline; the deployed half
   now waits only on a build whose `deployment.commit` is the certified head.
4. **Measure the #64 Explain claimed-vs-stretch split.** The owner-reserved decision is a
   split of claims; a table of claimed versus stretch with file and line turns it into a
   yes/no instead of a review.
5. **File #67's program state.** The champion-audit tracker has no state document beyond
   one census row; its component items (#71-#77) and their cure commits are all
   identifiable from the lane history.
6. **A CI job spec for the WCAG stage.** The stage cannot run in this workspace (no
   `libnspr4`, no root); a job definition that runs where a browser exists is the only
   way this lane ever gets that reading.

## INCIDENT 2026-11-24: five lane commits landed on base `main`

A push of `573557f` to this lane invoked the platform push with no branch named, and that
push targets the repository's selected branch, which is `main`. Result on the remote:

    origin/main           573557f5cd7200da70bd472df9208e7282f40b71
    origin/freebuff/...   b8f5c4a2de1ab04d334ddcf528e95ca87d4e742e

So `0b59f72..573557f` is on base: five commits, `docs/standup/` only, `763 insertions,
0 deletions`, files added and none modified outside that directory. No source, test,
instrument, workflow or configuration file was touched, and nothing was merged, deployed,
closed or commented on. It is still a violation of the held checkpoint, which forbids
pushing to the base, and it is recorded here rather than repaired unilaterally: reversing
it means either a revert commit on `main` or a rewrite of `main`, and both are owner acts
under the same checkpoint.

Blast radius measured from `origin` and the revert rehearsed without applying it:
`docs/standup/2026-11-24-main-push-blast-radius.md`. Outside `docs/standup/` the tree is
byte-identical to `0b59f72`; `verify` and `live-contracts` are green on CircleCI at both
commits; the revert of `0b59f72..573557f` reproduces the base tree
exactly (`2a4eb9a0...`) and waits on authorisation.

What the lane did about it: no further push was made to the default target, the lane
branch is addressed by name from here on, and the owner is told in the chat with the two
SHAs above. `573557f` is already reachable from `main`, so the lane branch was fast-
forwarded to it rather than rewritten.

## BLOCKERS
| Blocker | Affects | State |
| --- | --- | --- |
| Owner checkpoint | merges, production deploy | blanket form STRUCK 2026-11-23; merges and deploy remain owner-only as a class |
| Owner holds, preserved by the strike | PR #32, #31 ref deletion, #63 sign-off | HELD, owner acts |
| `TYPESAFE_API_KEY` absent | any semantic gate reading anywhere in this workspace | absent, and no key is requested |
| No browser runtime (missing `libnspr4`, no root) | the WCAG 2.2 AA stage | not installable here |
| Idle third-party host (NY-schools live test) | the live-contract stage | stalls to the suite's own 300 s timeout |

## DIRECTIVES

Governing entry: `#79` at `2026-11-23T08:01:53Z`, by `Treystu` - the blanket owner
checkpoint is STRUCK from this lane's mission, and preserved are PR #32's HOLD, the #31
archive-ref deletion, the #63 privacy sign-off, and merges and production deploy as
owner-only acts. The lane is handed two items: the clause_7 Option B instrument edit plus
its re-measurement (ruling of `2026-11-22T06:33:45Z`, threshold 99 unchanged, effective
from the next gate pass), and PR #66's queue to DECISION-READY.

Earlier entry `2026-11-22T06:33:45Z` (#79 retarget) deferred the edit until the checkpoint
was "separately lifted"; the 11-23 strike is that lift, so the edit is lane work now.
Nothing else moved: `#59`, `#63`, `#64`, `#67` still carry their `2026-11-17` entries as
their newest, the open set is six issues and two PRs, and `#31`'s 2026-11-24 timestamps are
`freebuff-web[bot]` reference events for this lane's own commits, not comments.

State of the clause_7 act: the clause exists only at `30a29317`, so
`docs/standup/clause-7-restatement.patch` is prepared against that head
(`git apply --check` clean, `node --check` clean, +6/-1) and not yet pushed or landed;
clause_7 does not exist on `main` or on this lane branch at all. See
`docs/standup/2026-11-24-checkin.md`.

Measured under the restated clause at `30a29317` + patch: **99/100 deterministic checks**,
28 cited proof pairs with 27 passed, sole unproven clause the WCAG audit (no browser),
clause_7 proven on both proofs, threshold 99, and the gate reading `not measured` because
the semantic layer needs `TYPESAFE_API_KEY`. Two controls (patched vs unpatched under
`SKIP_NETWORK=1`) produce identical failure sets. Record:
`docs/standup/2026-11-24-clause7-remeasurement.md`.

PR #66 landing pack re-derived at these heads on 2026-11-24 (`main` `573557f`, PR head
`30a29317`, #32 head `d303e04a`): 9 main-only / 127 PR-only commits, the three #78/#80
cures reachable from the PR head and absent from main, the clause_7 patch applying to
both `30a29317` and the merged tree `28002849`, and clean merge-trees for both base
options. File: `docs/standup/2026-11-22-pr66-landing-pack.md`.

**Hold lifted, 2026-11-30.** The owner filed an OWNER RULING on #79 at
`2026-12-01T08:04:26Z` (`2026-11-30 22:04 HST`), signed Muse oversight seat and citing
`Treystu/harness#295`: the hold on the CivicScope PR is LIFTED so the queue resumes, and the
clause_7 retarget ruling plus every other standing ruling are explicitly unaffected. Filed
here as received. It was not acted on in the 2026-11-30 turn, because the dispatch governing
that turn arrived at about `23:03 HST` - an hour later - and held the checkpoint as standing;
a newer instruction outranks an older one. On resume: this ruling releases the chain the
landing pack describes, so step 1 of `2026-11-22-pr66-landing-pack.md` is executable as
written, and the deployment that #59 Gate 0 and the #63 sequence both need becomes reachable.
Separately, the open set is now **eight** issues, not six: #85 (`2026-11-29`) and #84
(`2026-11-30`, lessons L4/L6/L8 with an adoption-note acceptance requirement) are new, and
#79 and #67 moved. Census and the unread/new items: `2026-11-30-state.md`.

## What this lane did not do

No merge, no deploy, no push to or modification of PR #66 or PR #32, no submission act,
no issue comment or close, no edit to `tools/completion-gate.mjs` or the threshold, no
deletion of any archive ref, and no new branch or worktree beyond the removed merge-check
detachment.
