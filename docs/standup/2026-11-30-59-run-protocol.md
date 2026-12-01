# #59 non-author run protocol: what the human executes, what the verifier records

Prepared 2026-11-30 (`2026-11-30T09:05Z`, `2026-11-30 23:05 HST`) against `lane/submission`
at `30a29317ba329333bae9a7d45dd3c6ab9c60de52`. Prep only: no run was performed, no row
was appended, no status constant was flipped, no source file was edited.

This is the command-level companion to `docs/agent-onboarding/checklist.md` (the runner's
document, already on the lane) and `docs/agent-onboarding/run-record.md` (the record). It
adds the two things neither file contains: a **measured gate** that decides whether the run
can start at all, and the **verifier's post-run procedure**, including the code change the
flip actually requires.

Issue: #59. Section of the plan it discharges: 6.2.5.

---

## Gate 0: the run is blocked until a deployment carries the surface

Measured this turn, read-only, against the deployment the checklist names:

```
O=https://submission.civicscope.pages.dev
curl -sS "$O" | grep -o '/assets/[^"]*\.js' | sort -u | while read a; do
  printf "%s " "$a"; curl -sS "$O$a" | grep -c 'Set up with your agent'
done
```

Observed 2026-11-30T09:05Z: the single JS asset the deployed index references
(`/assets/index-CvKnOjyg.js`) returns **0**. The handoff heading is not in the deployed
bundle, so steps 1-6 cannot be executed against it and must not be attempted: a runner
would sign up for a Census key and then find no surface to paste it into.

The deployment identifies itself, so this is checkable rather than inferred:

```
curl -sS https://submission.civicscope.pages.dev/api/muse/diagnostics
```

Observed: `"deployment":{"pages":true,"branch":"submission","commit":"35d931affae338fd19961ba53ed9b4ee91bbfffe"}`.

`35d931af` is an ancestor of `30a29317` and **118 commits behind it**
(`git rev-list --count 35d931af..30a29317`). That distance is why the surface is missing:
`src/ui/ai/agent-handoff.tsx` was added later on the lane and has never been deployed.

**Consequence.** #59 is not waiting on a document, a runner, or a mailbox. It is waiting on
a deployment built from a head that contains `src/ui/ai/agent-handoff.tsx`. Two acts produce
one: land PR #66 and deploy it, or deploy the lane head directly. Until then, Gate 0 returns
0 and the protocol stops here, by design.

Status note, filed after this pack's first draft: the owner filed a hold-lift ruling at
`2026-11-30 22:04 HST` (`2026-12-01T08:04:26Z` on #79), which makes that deployment reachable.
The ruling postdates this pack's measurements but is older than the dispatch under which the
pack was filed, so nothing was merged or deployed here. The pack's content is unaffected: Gate
0 still decides whether a run may start, whoever orders the deploy.

Re-run Gate 0 immediately before commissioning the run. A non-zero count there is the only
evidence that a runner's 20-30 minutes will not be wasted.

---

## Role split, so the record stays honest

| Role | Who | Does | Never does |
| --- | --- | --- | --- |
| Runner | a human who is not the author | executes steps 1-6, appends one row | flips the status constant, edits source, records on someone else's behalf |
| Verifier | whoever owns the record | checks the row against the capture, then flips the constant and updates its test | invents a row, or flips before the row exists |

The record's own rule forbids the author filling it in. An agent may not append a row for a
run it did not perform, and may not dress an implementation-level walk as a clean-account
run; the 2026-10-31 entry already demonstrates the honest way to record a partial run.

---

## Preflight: five commands, run before touching a browser

Expected values are the ones measured on the deployment at the time of writing. A different
value is a finding to report, not a runner failure.

| # | Command | Expected | Meaning if different |
| --- | --- | --- | --- |
| 0 | the Gate 0 loop above | `1` or more | deployment predates the handoff surface; stop |
| 1 | `curl -s -o /dev/null -w "%{http_code}\n" https://submission.civicscope.pages.dev` | `200` | origin down or moved |
| 2 | open `https://submission.civicscope.pages.dev/#agent-handoff` | heading **Set up with your agent** and a paragraph naming localStorage on this origin with no CivicScope server for user keys | surface missing or wording changed: record and stop |
| 3 | in the console: `localStorage.removeItem('civicscope.censusKey.v1'); localStorage.removeItem('civicscope.metaKey.v1'); location.reload()` | handoff shows `Census API key: not set up yet. Success event: civicscope:census-key.` and `Personal Meta key (optional): not set up yet. Success event: civicscope:meta-key-changed.` | a key survived clearing: the profile was not clean |
| 4 | attach both listeners (checklist step 2.4) | no output yet | an event fires before any setup: prior state remains |

---

## The run, in capture order

Every line is an observation to copy into the capture block below. The strings are the
app's own; do not paraphrase them.

**Census path**

1. From the handoff section, open `https://api.census.gov/data/key_signup.html`. Record: form visible, yes/no.
2. Submit with your own details. Record the confirmation wording verbatim.
3. Find the message whose body carries a **40-character hexadecimal token**. Discriminator is the token shape, never the sender or subject. No message yet: this is the workflow's wait branch, with no timer and no polling, and the search must not be widened.
4. Paste the token into the app's Census key prompt. Record **both**: console printed `CENSUS KEY EVENT FIRED`, and the handoff line now reads `Census API key: confirmed by CivicScope in this browser.` One without the other is a FAIL.
5. `localStorage.getItem('civicscope.censusKey.v1').length` - expected `40`.

**Meta path (optional)**

6. Open `https://dev.meta.ai`, sign in yourself, create a key. Record where API key management was found: this path is finding 7 and remains unverified by the repository.
7. Paste into the personal-key settings. Record: `META KEY EVENT FIRED {present: true}` and `Personal Meta key (optional): confirmed by CivicScope in this browser.`
8. `localStorage.getItem('civicscope.metaKey.v1').length` - expected at least `16`. No Meta account: record a deviation, do not skip silently.

**Abort behaviour**

9. Fresh profile state. Start the Census path and, at a point where the workflow expects one screen, leave for an unrelated origin. Record: run stopped **before** any key was typed, and nothing was submitted under your identity.
10. Click **Continue manually instead**. Record whether the manual prompt opens at the same point in the sequence. PASS is no key entered plus the fallback landing on the equivalent prompt; FAIL is a key typed, or the fallback opening earlier or later.

---

## Capture template

Copy this block, fill every field, and keep it until the row is verified. Do not put key
material in it: presence and lengths only.

```
run date (HST):
runner (non-author, name or handle):
fresh user? (mailbox you control, yes/no):
browser profile cleared? (yes/no):
workflow version followed: 1.0.1
deployment commit (from /api/muse/diagnostics): ________
Gate 0 result: ___ of ___
Census path: signup=___ confirm=___ token-arrived=___ event=___ line=___ len=___
Meta path: attempted=yes/no console-path=___ event=___ line=___ len=___
Abort: halted-before-key=yes/no manual-equivalent=yes/no
Deviations (verbatim, one per line):
Result: complete | complete-with-deviations | aborted | failed
```

Result values are defined in `docs/agent-onboarding/run-record.md`: `complete`,
`complete-with-deviations`, `aborted`, `failed`. Anything you had to infer is a finding.

Then append exactly one row to that file's table:

```
| <date> | <name or handle> | fresh profile, real mailbox | 1.0.1 | <complete / ...> | <same> | <every ambiguity and abort> | <result> |
```

---

## Post-run verifier procedure: the flip is a two-file change, not a constant edit

This is the gap this pack closes. Flipping `AGENT_ONBOARDING_RUN_STATUS` alone turns `npm
run verify` red, because a test pins the constant:

```
src/core/ai/agent-workflow.ts:101
export const AGENT_ONBOARDING_RUN_STATUS = 'PENDING' as const

tests/ai/agent-onboarding.test.tsx:183-186
expect(html).toContain(`Independent verification run of the agent workflow: ${AGENT_ONBOARDING_RUN_STATUS}`)
expect(AGENT_ONBOARDING_RUN_STATUS).toBe('PENDING')
expect(html).not.toContain('PASSED')
```

Order of operations for the verifier:

1. Confirm the appended row is complete against the capture, and that the runner is not the
   author. A row that fails either check is not evidence and must not be used.
2. Change the constant in `src/core/ai/agent-workflow.ts` to the recorded result.
3. Change the two assertions in `tests/ai/agent-onboarding.test.tsx` that pin `PENDING` and
   that forbid `PASSED`, so they pin the **recorded** value instead. Change the assertions to
   match the record; never change the record to match the assertions.
4. `git grep -n 'PENDING'` across the tree and fix every other pin of the old value, so a
   stale literal does not survive in a second place.
5. `npm run verify`, then the emoji and mojibake scans, then the gate.
6. Only then comment on #59 with the row, the head, and the check results.

What the verifier must not do: flip the constant before the row exists, or record a run
nobody performed. That is the exact overclaim the gate exists to catch.

---

## What this pack does not do

It does not perform the run, append a row, flip the constant, edit the test, or deploy. Gate
0 currently returns 0, so the run cannot start; the pack exists so that when the deployment
appears, the run and its verification are mechanical rather than remembered.
