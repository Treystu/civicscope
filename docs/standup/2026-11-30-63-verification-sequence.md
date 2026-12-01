# #63 deployed-config verification sequence: eight checks, their expected values, today's baseline

Prepared 2026-11-30 (`2026-11-30T09:05Z`, `2026-11-30 23:05 HST`). Prep only: nothing was
deployed, no header was changed, no text was signed, no issue was commented on.

The privacy text's code-side half is already verified. What this pack turns into commands is
the **deployed-configuration half** of `docs/privacy-verification-checklist.md`: the checks
that need a serving build, each with its exact command, its expected value, and what a
mismatch means. It also records a baseline reading of the deployment that exists today, so
the post-deploy comparison has a starting point.

---

## Precondition, and the one number that decides whether the sequence means anything

Every check below is only evidence about the build it was run against. So the first reading
is the deployment's own identity:

```
curl -sS https://submission.civicscope.pages.dev/api/muse/diagnostics
```

The response carries `deployment.commit`. The sequence is valid only if that SHA is an
ancestor of the head being certified:

```
git merge-base --is-ancestor <deployed-sha> <head-sha> && echo ancestor || echo NOT-AN-ANCESTOR
```

**Measured today:** `deployment.commit` = `35d931affae338fd19961ba53ed9b4ee91bbfffe`,
branch `submission`, `pages: true`. That commit is an ancestor of `30a29317` and **118
commits behind it**. So today's deployment cannot certify the lane's config, and the reason
is not the headers (those match) but the build's age: it predates both the K3 meter cure and
the handoff surface. This is the same single blocker as #59's Gate 0, seen from the other
side.

---

## The sequence

Run every step against `<origin>`, the deployment being certified. Record the observed value
beside the expected one. `PASS`/`FAIL`/`INCONCLUSIVE` readings are defined after the table.

| # | Check | Command | Expected | What a mismatch means |
| --- | --- | --- | --- | --- |
| S1 | Deployment identity | `curl -sS "$O/api/muse/diagnostics"` | `200`; `schema":"civicscope.diagnostics.v1"`; `deployment.commit` = the certified head | the certified config is not what is serving; every later row is about a different build |
| S2 | Script policy | `curl -sS -D - -o /dev/null "$O" \| grep -i '^content-security-policy'` | `script-src 'self'` with no `unsafe-inline` and no `unsafe-eval`; `frame-ancestors 'none'`; `object-src 'none'`; `base-uri 'self'` | the text's claim about what the deployment permits is false: do not sign |
| S3 | Connect policy | same header | ten `https://` origins, including `https://api.meta.ai`, and `'self'` first | a missing origin means a shipped caller cannot reach its own service; an extra origin means the allowlist outgrew the text |
| S4 | Permissions policy | `curl -sS -D - -o /dev/null "$O" \| grep -i '^permissions-policy'` | `microphone=()` and `camera=()` present and empty | the "voice is not part of this build" claim loses its mechanical backing |
| S5 | Transport and framing | same header read | `strict-transport-security: max-age=63072000; includeSubDomains; preload`; `x-frame-options: DENY`; `x-content-type-options: nosniff` | weaker posture than the checklist records |
| S6 | No per-client cap in the served meter | `curl -sS "$O/api/muse/diagnostics" \| grep -c perClientCap` | `0` | a non-zero count means the served build predates the K3/FU1 meter cure (#83), so the served diagnostics disagree with the text |
| S7 | Meter shape | same body | `"meterPersistence":"isolate"`, `"budgetCapMicroUsd":52500000`, no cap-per-client field | the aggregate-shutoff claim in the text does not describe the served meter |
| S8 | Route inventory | see the block below | five functions: `intent`, `explain`, `briefing`, `transcribe`, `diagnostics` | the text names `briefing` as one of three model routes; a build without it cannot support that sentence |

Route inventory, as commands. At an **unkeyed** deployment the discriminator is `503` (the
adapter ran) versus `405` (no function at that path, static fallback answered):

```
O=https://submission.civicscope.pages.dev
for r in intent explain briefing transcribe; do
  printf "%s " "$r"
  curl -sS -o /dev/null -w '%{http_code}\n' -X POST \
    -H 'content-type: application/json' -H "origin: $O" --data '{}' "$O/api/muse/$r"
done
curl -sS -o /dev/null -w 'diagnostics %{http_code}\n' "$O/api/muse/diagnostics"
```

At a **keyed** deployment, an existing route answers `400 shape_invalid` instead of `503`,
and the same rule holds: any non-`405` is presence, `405` is absence.

Two method-probe traps, measured, so the sequence does not fall into them:

- `GET /api/muse/intent` returns **`200` with the SPA's HTML**, not `405`. The Pages asset
  fallback answers a GET on an API path. Never use GET to test whether a route exists.
- `OPTIONS /api/muse/intent` returns `405`, which is the platform method answer, not a
  measure of route presence either. Use the POST probes above.

Also confirm the API serves no CORS header:

```
curl -sS -D - -o /dev/null "$O/api/muse/diagnostics" | grep -ci 'access-control-allow-origin'   # expected 0
```

The HTML document does carry `access-control-allow-origin: *` from the static asset path;
that is the page, not the proxy, and it is not a CORS grant to any origin for user data.

---

## Baseline reading, 2026-11-30T09:05Z, against `35d931af`

Recorded so the post-deploy run has something to compare with. This is the deployment that
exists now, not a certification of it.

| Check | Observed today | Reading |
| --- | --- | --- |
| S1 identity | `200`, `schema` present, commit `35d931af`, branch `submission` | INCONCLUSIVE for the lane head: 118 commits behind |
| S2 script policy | `script-src 'self'`, no `unsafe-inline`, no `unsafe-eval`; `frame-ancestors 'none'`; `object-src 'none'`; `base-uri 'self'` | PASS |
| S3 connect policy | ten origins including `https://api.meta.ai`, matching `public/_headers` exactly | PASS |
| S4 permissions policy | `geolocation=(), microphone=(), camera=(), payment=(), usb=(), interest-cohort=()` | PASS |
| S5 transport and framing | HSTS with preload; `x-frame-options: DENY`; `nosniff`; `cross-origin-opener-policy: same-origin`; `cross-origin-resource-policy: same-origin` | PASS |
| S6 per-client cap | body contains `"perClientCap":"unset"` (count 1) | FAIL against the lane: pre-#83 build |
| S7 meter shape | `meterPersistence":"isolate"`, `budgetCapMicroUsd":52500000`, `spentMicroUsd: 0`, `requests: 0`, `breaker: closed` | PASS on the two values the text uses; the extra cap field is S6's finding |
| S8 route inventory | `intent` 503, `explain` 503, `transcribe` 503, `briefing` **405**, `diagnostics` 200 | FAIL: four routes, not five. `briefing` is absent from this build, and the text names it |
| CORS on API | no `access-control-allow-origin` on any API response | PASS |
| Foreign origin | `POST /api/muse/intent` with `origin: https://evil.example` returns `403 {"error":"not_allowlisted"}` | PASS |

The pattern is worth stating plainly: the **headers** the text relies on already hold on the
deployed config, and the **build content** does not. That is why the checklist's earlier
2026-11-14 pass could truthfully record the configuration half as done while the behaviour
half stayed open, and it is why the run must start with S1: a header result is only about
the build that served it.

---

## Reading rules

- **PASS** - observed value equals expected, on a build whose S1 identity matches the head
  being certified.
- **FAIL** - observed differs, or S1 shows a different build. A FAIL blocks the sign-off; it
  does not block the text, which is already verified against code.
- **INCONCLUSIVE** - the check needs a configured key or a deployed layer that is not there
  (for example the transcribe shell, which at a keyed deployment answers
  `503 provider_down` with detail `transcribe shell: mic wiring is item 12`, and at an unkeyed
  one answers the adapter's `no shared key configured` before the shell is reached). Record
  INCONCLUSIVE, never PASS-by-default.

Two checks cannot be made mechanical and stay as they are in the checklist: the wording
judgements, and the personal-key probe's verdict mapping against the real provider, which
needs a key the lane must not hold.

---

## Status note on the hold

The owner filed a hold-lift ruling at `2026-11-30 22:04 HST` (`2026-12-01T08:04:26Z` on #79).
It makes the deployment this sequence needs reachable, and it changes nothing in the sequence
itself: S1 still decides whether a reading is about the certified head. The ruling postdates
these measurements but is older than the dispatch under which this pack was filed, so no merge
and no deploy was performed here.

## What remains owner-side after this sequence

1. A deployment from a head that carries the layer, so S1 can name a head the lane certifies.
2. The signature on `docs/privacy.md`. The sequence produces the evidence a signature reads;
   it cannot produce the signature.

Nothing in this pack changes the text, the headers, the config, or the deployment.
