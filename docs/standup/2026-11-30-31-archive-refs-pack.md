# #31 deploy-blocked prep pack: eight archive refs, measured at `main 573557f`

Prepared 2026-11-30 (`2026-11-30T09:13Z`, `2026-11-30 23:13 HST`) against `origin/main`
`573557f5cd7200da70bd472df9208e7282f40b71` and `origin/lane/submission`
`30a29317ba329333bae9a7d45dd3c6ab9c60de52`. Prep only: no ref was deleted, no push was made
to `main` or `lane/submission`, nothing was deployed, and no issue was commented on, closed or
relabelled.

This pack exists because #31's own step is one line and the evidence behind it was split
across two filings that disagreed. Everything below was produced by the commands shown, in
this turn, at the heads above.

---

## What the act needs

#31's body ends with one unchecked box:

> Skim each archive branch for anything not in `main`; delete the archive refs when satisfied.

So the act is:

1. a content skim that answers "is anything on these branches absent from `main`?" - this pack;
2. eight remote ref deletions, `git push origin --delete archive/20261021/branch/<name>`;
3. the owner's authorisation, because a deleted remote ref is not recoverable from the remote.

The issue also records the provenance, which matters for the reading: the branches existed
only on one dev machine, all had **merged** PRs (#17, #21, #24-#29), and were pushed to
`archive/20261021/branch/<name>` before local cleanup precisely so nothing was lost.

---

## What exists

**All eight refs are still on `origin`, at the tips the issue recorded.**

    git ls-remote origin 'refs/heads/archive/*'

| Ref (suffix after `archive/20261021/branch/`) | Tip |
| --- | --- |
| audit-everything | `34a0129e619d0b17d27df13e0a46adc37a03df4d` |
| civicscope-complete-audit-20261019 | `748ce9ed21556e070392460f535ab0ec68df439d` |
| complete-remaining | `42499bce7221783bc32c857489f932a091993235` |
| fix-text-and-prompt | `5fad632a249bdd345d47532652d84a946c3654e3` |
| honest-labels | `0477fee1b2cc3b81587de3c4422be4f0b2a84358` |
| saved-ordering-fix | `add112cba711bca0b0b09fdc3459fac06906e68f` |
| similarity-distance | `6e5f502c8374bdd81580436f67b05bf83d703775` |
| similarity-search | `8bd4519379836cc0ed7d23532ba54df59192795a` |

**The issue's own commit counts reproduce exactly.** #31 tabulates 1, 1, 2, 1, 3, 1, 2, 2 -
thirteen unique commits. `git rev-list --count origin/main..<ref>` returns those eight values
in that order, total **13**. Two prior readings of this question disagreed; the issue's counts
are the ones a rerun confirms.

**Nothing in the tree depends on these refs.** `git grep -n 'archive/20261021'` over the
tracked tree returns hits only in this lane's own `docs/standup/` filings; no workflow, script,
config, test or source file names them. There is no deletion script to run and no allowlist to
update: the act is eight ref deletions and nothing else.

**CI is inert to the deletion.** `.github/workflows/ci.yml` triggers on `push` and
`pull_request` for `[main, contest/house-port]` only, so the archive refs are outside its
filter. `.circleci/config.yml` carries no branch filter - its `ci` workflow runs `verify`,
`live-contracts` and `completion-gate` for any branch push - but a **ref deletion is not a
push of commits**, so no pipeline starts. What CI would do is run if someone ever pushed to an
archive ref; deleting them removes that possibility rather than creating it.

**The content verdict, re-derived at `main 573557f`.** For every file changed on the ref side
of the merge base (`git diff --name-only main...<ref>`), the ref tip's blob was compared with
main's current blob and with every blob that path has ever had in main's history
(`git rev-list --objects main -- <path>`).

| Ref | Tip | Unique | Files | Byte-identical to main now | Landed earlier, edited since | Never in main |
| --- | --- | --- | --- | --- | --- | --- |
| audit-everything | `34a0129e61` | 1 | 7 | 4 | 3 | 0 |
| civicscope-complete-audit-20261019 | `748ce9ed21` | 1 | 52 | 38 | 14 | 0 |
| complete-remaining | `42499bce72` | 2 | 12 | 1 | 11 | 0 |
| fix-text-and-prompt | `5fad632a24` | 1 | 14 | 6 | 8 | 0 |
| honest-labels | `0477fee1b2` | 3 | 18 | 8 | 10 | 0 |
| saved-ordering-fix | `add112cba7` | 1 | 2 | 2 | 0 | 0 |
| similarity-distance | `6e5f502c83` | 2 | 4 | 2 | 2 | 0 |
| similarity-search | `8bd4519379` | 2 | 6 | 0 | 6 | 0 |
| **Total** | | **13** | **115** | **61** | **54** | **0** |

The thirteen commits, in the order `git rev-list` returns them per ref:

| Commit | Ref | Subject |
| --- | --- | --- |
| `34a0129` | audit-everything | Audit every figure end to end: registry vs publisher, export, and the live comparison |
| `748ce9e` | civicscope-complete-audit-20261019 | Expand CivicScope data coverage and verification |
| `42499bc` | complete-remaining | Skip the warm-cache contract without a Census key, as its own comment says it should |
| `9d956bd` | complete-remaining | Every figure documented from the registry, saved comparisons, and a change record |
| `5fad632` | fix-text-and-prompt | Repair the mojibake I shipped, and prompt a first-time visitor for a key |
| `0477fee` | honest-labels | Scope the no-fabricated-dollars checks to the names they pin, and stop quoting them in comments |
| `3a9f7e6` | honest-labels | Await both seeded transactions in the warm-cache fixture, and update the publisher reference for households |
| `b851721` | honest-labels | Four figures were not what their labels claimed, found by a reader |
| `add112c` | saved-ordering-fix | Keep save order for same-millisecond saves, and pin it under a frozen clock |
| `6e5f502` | similarity-distance | Teach the margin audit the two margin-only missing-value encodings |
| `2875dd7` | similarity-distance | Similar-ZIP distance was broken twice; both defects are fixed and pinned |
| `8bd4519` | similarity-search | Make the default test suite actually hermetic, as the CI job always claimed it was |
| `bd6e55f` | similarity-search | Similar-ZIP search: off by default, reader-weighted, alphabetical. Phase 2B ships |

The decisive column is the last one: **no file at any of the eight tips is absent from main's
history**, so "the branch's content never landed" is false for all eight, including
`similarity-search`, whose every file main has since rewritten.

**Line-level reading, and an honest disagreement with the earlier filing.** For each unique
commit, added lines were taken from `git show --format= --unified=0 <commit>` and counted
present when the identical line occurs in main's version of the same path.

- threshold "20 or more non-space characters": **4,744 of 4,950** added lines present (95.8%).
- threshold "line length 20 or more including spaces": **5,230 of 5,439** (96.2%).

The earlier pack recorded 4,868 of 5,073 (96.0%). **Neither rule reproduces that pair**, and
the difference is in the line-selection rule, not in the tree: the file totals above match the
earlier filing exactly (115 files; 61 / 54 / 0), and main has not changed the relevant files
since. The conclusion does not depend on which count is used - every variant is around 96%,
and the absent lines are comment and doc rewrites, catalogued in the 2026-11-24 revision of
`2026-11-22-deploy-blocked-prep.md`. Recording both rules here is cheaper than defending one
number that a rerun cannot reproduce.

---

## What is missing

1. **The owner's authorisation.** This is the whole remainder. It is a destructive act on
   eight refs, and the issue itself frames the deletion as conditional on being satisfied.
2. **A credentialled deleter.** Two facts, both measured rather than assumed. `git push` from
   this workspace fails authentication (`fatal: could not read Username for
   'https://github.com'`), which is how the 2026-11-24 base-push incident happened; the
   platform operation that does work pushes HEAD to a named branch and has no ref-deletion
   form. So the eight deletions are executable by the owner's own credentialled shell, not
   from here, independently of the policy hold.
3. **A closing record.** #31's checkbox wants the skim and the deletion; there is no artefact
   format for the deletion itself. The suggestion below is one line per ref with the tip that
   was removed, so the act is auditable after the refs are gone.

Nothing else is missing. The skim is done, the counts reproduce, CI is unaffected, and no
tracked file references the refs.

---

## Preconditions and their current state

| # | Precondition | How it was checked | State |
| --- | --- | --- | --- |
| 1 | Eight refs exist and are the ones the issue names | `git ls-remote origin 'refs/heads/archive/*'` | **HOLDS**: 8 refs, tips as tabulated |
| 2 | The issue's unique-commit counts are right | `git rev-list --count main..<ref>` | **HOLDS**: 1,1,2,1,3,1,2,2 = 13 |
| 3 | Nothing on the refs is absent from `main` | per-file blob identity against main's current and historical blobs | **HOLDS**: 115 files, 0 never in main |
| 4 | No tracked file depends on the refs | `git grep 'archive/20261021'` | **HOLDS**: hits only in this lane's standup docs |
| 5 | Deleting cannot break CI | read `.github/workflows/ci.yml` triggers and `.circleci/config.yml` workflows | **HOLDS**: Actions filters to `main`/`contest/house-port`; CircleCI has no filter but a deletion pushes no commits |
| 6 | `main` is where the comparison was made | `git rev-parse origin/main` | `573557f`, unmoved since 2026-11-24 |
| 7 | Owner authorisation | issue #31 open, its box unchecked | **MISSING** - the act's gate |
| 8 | A credentialled deleter | shell `git push` unauthenticated; platform push has no delete form | **MISSING** - owner-side |

---

## The act, when authorised

Each command is independent; run them one at a time and record the tip that was removed.

    git push origin --delete archive/20261021/branch/audit-everything
    git push origin --delete archive/20261021/branch/civicscope-complete-audit-20261019
    git push origin --delete archive/20261021/branch/complete-remaining
    git push origin --delete archive/20261021/branch/fix-text-and-prompt
    git push origin --delete archive/20261021/branch/honest-labels
    git push origin --delete archive/20261021/branch/saved-ordering-fix
    git push origin --delete archive/20261021/branch/similarity-distance
    git push origin --delete archive/20261021/branch/similarity-search

Verification after the act, all read-only:

1. `git ls-remote origin 'refs/heads/archive/*'` returns nothing.
2. `git ls-remote origin refs/heads/main refs/heads/lane/submission refs/pull/66/head refs/pull/32/head`
   is unchanged: `main` `573557f`, `lane/submission` and `refs/pull/66/head` `30a29317`,
   `refs/pull/32/head` `d303e04`. A deletion must not move any of them.
3. One closing line per ref: `archive/20261021/branch/<name> <tip-sha> deleted <date>`. The
   tip SHAs are in the table above, so the record survives the refs.
4. No deploy or gate re-run is implied: refs are not inputs to the build, the gate, or the
   deployment.

---

## Consistency with the stale-deployment finding

`#31` has no deployment dependency, and this pack asserts nothing about the deployed build.
The two facts it shares with the rest of the lane's current readings are the heads: `main`
`573557f` and `lane/submission` `30a29317` are the same commits the deployment analysis used,
and the live build (`35d931af`, 118 commits behind `30a29317`) is irrelevant to a ref
deletion - it serves neither `main` nor any archive ref, and no ref deletion changes what any
Pages deployment serves.

## What this pack does not do

It does not delete a ref, request authorisation by acting, comment on #31, or decide that the
nine patch-distinct commits are safe to drop. That judgement belongs to the owner's
authorisation; this pack only establishes that no *content* on the eight branches is absent
from `main`.
