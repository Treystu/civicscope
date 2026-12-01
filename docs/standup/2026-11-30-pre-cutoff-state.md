# Pre-cutoff state, 2026-11-30

Clock reading taken for this file: **`Mon Nov 30 23:19:17 HST 2026`** (`2026-12-01T09:19Z`).
Inside the window; the 00:00 HST cutoff had not passed. Lane head at read time
`46fe5bc9fc32cf67d50db4fc8a20e7cb8e5267ec`; this turn's commit advances it.

## Heads, read by `git ls-remote` at that clock reading

| Ref | SHA | State |
| --- | --- | --- |
| `refs/heads/main` | `573557f5cd7200da70bd472df9208e7282f40b71` | unmoved |
| `refs/heads/lane/submission` | `30a29317ba329333bae9a7d45dd3c6ab9c60de52` | unmoved |
| `refs/pull/66/head` | `30a29317ba329333bae9a7d45dd3c6ab9c60de52` | unmoved, still equal to `lane/submission` |
| `refs/pull/32/head` | `d303e04aa9a890da2f5e5fa8392e014bdda9c2ee` | unmoved |
| `refs/heads/contest/house-port` | `fc8addf6c8710180bdd1ac1f58861fa2d614e876` | unmoved |
| `refs/heads/freebuff/efba53c4941d50ab6d8f229e` | `46fe5bc9fc32cf67d50db4fc8a20e7cb8e5267ec` | the lane branch, advanced by this turn's commit |

## The checkpoint was held throughout

No merge, no deploy, no push to `main` or `lane/submission`, no modification of PR #66 or
PR #32 or their branches, no edit to `tools/completion-gate.mjs`, no clause_7 retarget, no
submission act, no issue comment, close or label, and no ref deletion. The eight
`archive/20261021/*` refs are all still present; the pack that describes deleting them does
not delete any. Only `docs/standup/` on the lane branch was written and pushed.

## Filed this turn

| File | What it is |
| --- | --- |
| `2026-11-30-31-archive-refs-pack.md` | ACT 4 for #31: needs, exists, missing, eight preconditions with current state, and the post-deletion verification |
| `2026-11-30-84-adoption-note.md` | #84's adoption note, drafted ready-to-post, not posted |
| `2026-11-30-pre-cutoff-state.md` | this receipt |
| `2026-11-30-59-run-protocol.md` | filed earlier this evening, commit `46fe5bc` |
| `2026-11-30-63-verification-sequence.md` | filed earlier this evening, commit `46fe5bc` |
| `2026-11-30-state.md` | the evening's receipt: clock, directive check, eight-issue census, stale-deployment finding |

## What this turn measured, in one line each

- **#31, refs.** Eight refs present at the tips #31 recorded; the issue's own unique-commit
  counts reproduce exactly (1,1,2,1,3,1,2,2 = 13). At `main 573557f`: 115 changed files,
  61 byte-identical to main now, 54 present earlier in main's history, **0 never in main**.
- **#31, line level.** Added lines present verbatim: 4,744/4,950 by the non-space rule,
  5,230/5,439 by the raw-length rule. The earlier filing's 4,868/5,073 reproduces under
  neither rule; the file totals match it exactly, so the difference is the selection rule and
  not the tree. Both variants sit near 96% and the conclusion is unchanged.
- **#31, CI.** Actions triggers only `main`/`contest/house-port`; CircleCI has no branch
  filter but a ref deletion pushes no commits. No tracked file references the refs.
- **#31, who can delete.** Shell `git push` is unauthenticated here; the platform push has no
  ref-deletion form. The act is owner-side by credential as well as by policy.
- **#85.** Read this turn: `JA1 - separation claims need a mechanism`, `2026-11-29`, filed as
  CivicScope PRIMARY for public-facing claims. New since the six-issue census and not covered
  by any Act in this mission; recorded, not started.

## Acts 1-3: where the records stand

- **ACT 1 census.** `2026-11-30-state.md` carries the eight-issue census, and this receipt adds
  the one-line description of #85 that was missing. The 2026-11-22 census file still says six;
  it is kept as the record of that date rather than rewritten, and the newer file supersedes it.
- **ACT 2 gate readings.** Unchanged and still filed: stage readings at `0b59f724` in
  `2026-11-22-completion-gate-readings.md`, the restated-clause measurement at 99/100 in
  `2026-11-24-clause7-remeasurement.md`, and the clause_7-as-written property reading. No new
  gate run is claimed: `TYPESAFE_API_KEY` is absent and the WCAG stage cannot run here
  (`libnspr4`, no root). No instrument edit was made, so the retarget remains unlanded.
- **ACT 3 landing pack.** `2026-11-22-pr66-landing-pack.md`, re-derived 2026-11-25: divergence
  `9 127`, merge tree `28002849` exit 0, patch applies at `30a29317` and at the merged tree,
  three cures on the PR head only. The heads it depends on are the heads in the table above,
  so it is still current without amendment.

## What a next session can start from, without re-deriving anything

1. **The hold-lift ruling.** Filed on #79 at `2026-12-01T08:04:26Z` (`2026-11-30 22:04 HST`),
   signed Muse oversight seat, citing `Treystu/harness#295`: the hold is LIFTED, and the
   clause_7 ruling and every other standing ruling are unaffected. It is older than the
   dispatch that governed this turn, which is why nothing was merged or deployed here. If a
   newer instruction does not hold the checkpoint, step 1 of the landing pack is executable as
   written.
2. **The deploy gap, with its measurement.** Live build `35d931af`, 118 commits behind
   `30a29317`; it still serves `"perClientCap":"unset"`, answers `405` on
   `POST /api/muse/briefing`, and ships no agent-handoff surface - while its headers match
   `public/_headers` on every value the privacy text uses. Any post-deploy check starts with
   `deployment.commit` (S1 in the #63 sequence), not with headers.
3. **#59.** Gate 0 is a command, and it currently returns 0. Once a deployment carries the
   handoff surface, a human non-author runs the protocol; the verifier then flips the constant
   **and** the two assertions in `tests/ai/agent-onboarding.test.tsx` that pin it.
4. **#63.** Eight checks with expected values and today's baseline. Configuration passes;
   build content does not. The signature stays owner-side.
5. **#31.** Eight refs, thirteen commits, zero files absent from main. The only open items are
   the owner's authorisation and a credentialled deleter.
6. **#84 and #85.** #84's note is drafted and unposted; #85 is unread beyond its title, body
   head and date.

## Not done, and why

No run recorded, no status constant flipped, no privacy text signed, no deployment, no ref
removed, no issue act. Every one of those needs either an owner decision or a build that does
not exist yet; the packs turn each into a single mechanical step for the turn that has it.

The window was open at the clock reading above. If this file is read later, it is a record of
that moment, not a claim about the repository now: re-read the heads table before relying on
any SHA in it.

## Re-verification at `Mon Nov 30 23:26:14 HST 2026`

A second dispatch arrived while the window was still open, so the state was re-read instead of
assumed. Nothing moved, and no new document was filed for it: this section is the record.

| Check | Reading |
| --- | --- |
| Open issues | `totalCount` 8; numbers and `updatedAt` identical to the 23:19 reading (85, 84, 79, 67, 64, 63, 59, 31) |
| `refs/heads/main` | `573557f5cd7200da70bd472df9208e7282f40b71` |
| `refs/heads/lane/submission` | `30a29317ba329333bae9a7d45dd3c6ab9c60de52` |
| `refs/pull/66/head` | `30a29317ba329333bae9a7d45dd3c6ab9c60de52` |
| `refs/pull/32/head` | `d303e04aa9a890da2f5e5fa8392e014bdda9c2ee` |
| Lane branch | `2f7a1fb9d5c56580bb0371af7faf077c16fadf65` (this turn's parent; unchanged by the re-check) |
| Divergence `main...lane` | `9 127` |
| Merge tree | `28002849ffd743f078ec27bdb75727470bfa605f`, exit 0 |
| clause_7 patch at the PR head | `git apply --cached --check` exit 0 |
| Cures `06900bb`, `906ac8b`, `c4497e5` | PR head yes, `main` no, all three |

Every value equals the corresponding row above, so the eight-issue census, the landing pack's
preconditions and the three prep packs remain current without amendment. No merge, deploy, PR
edit, instrument edit, ref deletion or issue act was performed between the two readings, and
the checkpoint was held at both.
