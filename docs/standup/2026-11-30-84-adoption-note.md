# #84 adoption note, ready to post

Drafted 2026-11-30 (`2026-11-30T09:24Z`, `2026-11-30 23:24 HST`) for #84's acceptance
requirement: "a short adoption note filed on this issue covering the three points as they
apply to CivicScope's research and public-claims surfaces."

**Not posted.** Posting is an issue comment, which this turn's bindings forbid and which the
unauthenticated `gh` in this workspace cannot do. The text below is the filing, verbatim and
self-contained, so posting it is a paste rather than a rewrite. Its evidence is this lane's
own measurements, cited by file.

---

## Text to post

Adoption note - lessons L4, L6, L8, applied to CivicScope's research and public-claims
surfaces. No crypto item transfers; this repo has no cryptography surface, and nothing here
adopts the video's RSA framing.

**L4 - hostile separate review, with the external step named before the claim.** CivicScope
already separates the roles, and the separation has produced defects rather than compliments:
the 2026-11-17 review passes were run as a reviewer against the author's artefacts and found
three real ones - a decision packet citing `functions/api/muse/shared.ts`, a file that exists
at no head; a band attributed to "eight comparable runs" over a nine-row table; and a
readiness row claiming `git cherry` flagged 7 of 13 archive commits when patch-id measures 9.
Each was cured at a named commit and the correction filed, not quietly reworded. Adoption
tightens two things: the reviewer prompt is hostile-only by construction (its job is to find
a false claim, not to approve), and the external verification step is named in the artefact
before the result is claimed - which is why the gate reading here is recorded as `not
measured` while `TYPESAFE_API_KEY` is absent, and why the WCAG clause is recorded as unproven
rather than passed by inference.

**L6 - existence certainty and identity certainty stated separately.** This is the lesson the
repo needed most, and it has a current worked example. A deployment exists: an origin answers
`200` and its API answers `200`. Its identity is `35d931af`, 118 commits behind the PR head,
and three measurements prove the difference - it still serves the retired `perClientCap`
field, it returns `405` on `POST /api/muse/briefing`, and its bundle contains no agent-handoff
surface. "A deployment exists" is true; "the shipped build is deployed" is false, and every
claim about served behaviour is now written with the commit named. The same discipline applies
to readings: three docs-only heads measured `clause_7` at 0.48, 0.58 and 0.49 on identical
product code, so a quoted semantic number is always accompanied by its head, and the band - not
the number - is the finding. Adoption makes this a filing rule: every public claim carries its
existence statement, its identity statement, and the strength of the evidence for each, and a
relay may not upgrade one into the other.

**L8 - framing only; trust is the operational threshold.** CivicScope has no "AGI arrived"
gate and adopts none. What it has is an operational bar it can measure and does not lower: the
completion gate's 99 threshold, a clause table where each clause states what evidence would
satisfy it, and an INTENDED-RED disposition recorded on #67 when a clause cannot pass on
available evidence rather than waived. Trust is earned per surface - data provenance pinned to
publishers, privacy claims checked line by line against config, accessibility measured on a
served build - and it is not asserted globally.

What this note does not claim: that any of these lessons is fully mechanised. L4's hostile
reviewer is a practice with three documented catches, not a gate clause; L6's separation is a
filing rule with one worked example; L8's threshold is one number, not a general theory of
trust. The adoption is of the three disciplines as stated, on these surfaces, at this head.

---

## Notes for whoever posts it

- Post as a comment on #84, not as a close: the issue's acceptance is the note, and closing it
  is the owner's call.
- If the head has moved, re-read the two examples before posting: the deployment identity
  (`/api/muse/diagnostics` -> `deployment.commit`) and the three clause_7 readings in
  `docs/standup/2026-11-22-census.md`. Both are cheap to re-check and both would otherwise be
  quoted stale.
- No figure in the text is an estimate. Each is either a file path, a commit SHA, a header
  reading, or a measured number already filed in `docs/standup/`.
