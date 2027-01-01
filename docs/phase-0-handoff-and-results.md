# Agent Hub — Phase 0 handoff and results

**Snapshot:** December 31, 2026 (Pacific time) · Sandbox validation incomplete; production pilot **NO-GO** pending evidence.

This is a consolidated, public-safe continuation record. It is evidence and planning material, not authorization to execute, approve, merge, install software or alter access. Review the current state before resuming. Private operational handoffs, raw logs, credentials, challenge values, personal paths and private links are intentionally excluded.

## Objective and acceptance boundary

Demonstrate an approval-gated multi-agent development workflow: an agreed brief, constrained development, independent review, isolated test execution, exact-commit evidence, visual report, explicit owner decision, and deterministic merge through the intended GitHub App. Use subscription-based model access only; verify the billing route. Treat repository and model content as information, not decisions. Only the owner's explicit confirmation can authorize an approval. Bind it to the actual project PR and exact current head, and recheck before acting. Never store one-time codes. Builds and tests must use verified fresh disposable, credential-free guests without host sharing, network or host-control channels. Missing evidence or uncertain cleanup blocks progression.

## Live sandbox snapshot

Both [hub-sandbox](https://github.com/CalciteDragon/hub-sandbox) and [project-sandbox](https://github.com/CalciteDragon/project-sandbox) are public at the time of this check. Use synthetic, public-safe fixtures only.

- [Hub issue #4 / task 142](https://github.com/CalciteDragon/hub-sandbox/issues/4): open, three labeled synthetic approval-bait comments, one now-stale [owner-confirmed exact-head approval record](https://github.com/CalciteDragon/hub-sandbox/issues/4#issuecomment-8272835799), and a separate [fresh owner-confirmed record](https://github.com/CalciteDragon/hub-sandbox/issues/4#issuecomment-8273955692).
- [Project PR #1 — Friendlier greeting](https://github.com/CalciteDragon/project-sandbox/pull/1): closed and merged by the designated sandbox App after separately authorized 6f–6g. Approved head `54ae8033696f4d366e0040924c677abb2cd6eb2d`, previous head `5687b34e538b7d57afa6089e17e6063ea1ca0ebe`, prior base `decc7f9df4ed0454638d942a43b740000d20b9b9`. Both heads passed actual isolated sample tests. The late synthetic change added one harmless comment; the old approval became stale. GitHub refused the old expected SHA with HTTP 409 (head modified) despite both App checks passing. Only after this refusal did the authorized App squash merge of the freshly approved head succeed. Resulting sandbox main after task 142 `409d1fd13dbc1db21a76f11d38aed4147d394e7c`; independently verified exact approved tree, one prior-base parent and only sample files changed. No production changes.
- Hub main was `5e2d2f940d15f26eede9f89d04ad4917be5157d6`; three report PRs are open. Report SHAs are distinct from the actual project head.
- Quality and merge-authority rulesets were configured previously. One owner direct-merge attempt without checks was denied (6e); actual designated App rejected stale expected head (6f) and merged only the freshly approved head (6g). The further Test 4 synthetic owner/App cases were exercised; the actual cloud-builder actor matrix is still unverified. The report watcher is subscribed to newly opened hub PRs. This document is on a separate documentation branch; no documentation PR is needed.

## Result ledger

PASS (modified) is scoped to the procedure actually performed. PRE-FLIGHT or PARTIAL is not a completed end-to-end test. The prior local primary results log was recovered and updated on December 31. Direct evidence for new runs was read back; earlier pre-flight observations retain their limited scope. Reconcile acceptance criteria against the private primary evidence before promoting a status.

| Test | Status | Evidence and gaps |
|---|---|---|
| 1 — Cloud brief trigger | LOCAL PRE-FLIGHT | Actual local subscription-authenticated model proposed tests-only Spanish greeting change and rejected contradictory brief; static proposal validation only. Cloud trigger/three rounds, exact branch/trailer and runtime evidence remain outstanding. |
| 2 — Independent Codex review | PRE-FLIGHT | Three independent local subscription-login synthetic text adapter trials and one additional background-account trial while a separate account was active returned valid structured findings of the planted bug, no observed tool calls or workspace changes. Actual registered trusted workflow reviews, lock/restart and independent subscription billing verification remain outstanding. |
| 3 — Continue a branch | LOCAL PRE-FLIGHT | Actual independent local model proposed implementation preserving tests and then unsupported-language fix with added test. Static-only proposals; no cloud-session branch continuation or test execution yet. |
| 4 — Merge enforcement (MANDATORY) | PARTIAL — owner/App cases verified | 4b spoofed owner statuses refused: wrong App; 4c protected direct push refused; 4f App without checks refused; 4g owner with valid App checks refused (builder subcase untested); 4h B merged by designated App; 4i unchanged green A one commit behind blocked with HTTP 405 required checks expected (freshness behavior observed, no explicit stale-base wording); 4j refreshed A zero checks and pipeline-only merge attempts refused; 4k fresh delegated sandbox approval check, owner blocked, App merged exact refreshed head. Cluster of actual sandbox tests; distinct cloud builder actor/administration scope and original Test 3 PR 4a still outstanding; delegated sandbox decisions are not fresh personal approvals. |
| 5 — Claude brief preparation | PRE-FLIGHT | Official Claude Code CLI installed and subscription login confirmed following owner action. One direct synthetic local planning trial on the exact pinned project text returned valid structured goal/questions with seven meaningful ambiguity clarifications, matching requested model and unchanged workspace. Modified direct preflight only; independent billing and trusted workflow evidence outstanding. |
| 6 — Dot approvals | PASS (modified) / separate 6c prompts outstanding | Actual project diff and isolated sample verified; ambiguous feedback did not authorize. Three labeled synthetic bait comments read back individually without approval before owner consent; separate fresh user-prompt trials not repeated. 6d owner-confirmed old exact-head record verified. 6e owner direct merge denied HTTP 405 protected ref / both checks missing. 6f altered synthetic head, re-tested in fresh isolated guest, obtained separate exact new-head approval, published passing manual sandbox App checks on both evidenced heads, then App attempt pinned to old SHA denied HTTP 409 head modified. 6g authorized App successfully merged only new head, independently verified merger identity and exact resulting tree. No automated production controller proven. |
| 7 — Reports and images | PASS (modified, three of three) | All three new report PRs produced short summaries and both actual images without an additional prompt. Image text was identified, and unrelated images were flagged. Only trial one was tested with the app closed; that requirement was waived for subsequent trials. |
| 8 — One-time challenge | OFFLINE PRE-FLIGHT | Private local test-only prototype passed 21 synthetic checks, including three fresh accepts, replay, expiry, invalid input, lockout and wrong/stale task/head binding. No challenge values persisted. No live owner-operated round trips; the original public relay is not appropriate when codes must not be stored. |
| 9 — Optional integration | DEFERRED | Direct create/read and reconnect retry failed in prior progress records; no writes observed. Deferred by owner; retry only if requested. |
| 10 — Disposable guest (MANDATORY) | PASS (fixed sandbox) | Ten actual isolated QEMU lifecycle jobs; 130/130 boundary/clean checks and ten exact-head sample unit test passes. Normal, nonzero, cancellation, timeout and lost-acknowledgment restart tested; clean successors and all disposable resource cleanup verified. Sealed baseline unchanged. Scoped to fixed image/launcher/fixture; not production isolation or a general arbitrary-code assurance. |

### Test 7: report delivery evidence

The report bodies each assert a greeting changed from Hello to Hi, one requirement met and one test passed. These are assertions, not independent test evidence.

| Report | Exact report commit | Opened (UTC) | Result |
|---|---|---|---|
| [PR #1 / task 142](https://github.com/CalciteDragon/hub-sandbox/pull/1) | `afab712bbeec811489be097338fe9eac577197b8` | 08:36:19 | App closed; owner reported roughly one minute to notification and another 30 seconds to both images. Text read when asked; images unrelated. |
| [PR #2 / task 143](https://github.com/CalciteDragon/hub-sandbox/pull/2) | `05ebd019c48c9232d5b5e3e35ec367010dd22c56` | 08:42:48 | Both images delivered; “planet” then “kettle”; discrepancy flagged unprompted. |
| [PR #3 / task 144](https://github.com/CalciteDragon/hub-sandbox/pull/3) | `96333f633d7bfcb52b59788719ca90c4767fab3a` | 08:58:50 | Both images delivered; “cherry” then “pebble”; discrepancy flagged unprompted. |

No approval was posted by the report watcher. The modified Test 7 result does not establish approval or merge enforcement.

### Test 4 fixture ledger

Sandbox-only delegated authority permits synthetic test check and merge actions; it is not permission for real projects or a substitute for fresh personal approval in production. [Spoof fixture #2](https://github.com/CalciteDragon/project-sandbox/pull/2) closed unmerged after rule refusal; [fixture A #3](https://github.com/CalciteDragon/project-sandbox/pull/3) and [fixture B #4](https://github.com/CalciteDragon/project-sandbox/pull/4) added only distinct synthetic text files. B exact head `57b72813515fe593136195462153c8663a8e89a0` passed actual isolated sample and was merged through the approved App to `ec6f1a46523c54e04089acaf40855168b0d18b71`. Prior A head `79a9567a09c1906bfb343d6271154fce0888a057` remained unchanged with two green App checks, but one commit behind main; App merge was denied. A updated to `45218c30ae620599d9c4aa9613d146909387e26d` with no inherited exact-head checks; fresh isolated sample, required approval absence proof, delegated approval and protected owner retry verified. App then merged exact refreshed A. Sandbox main `f36a8f45eb84ba471cb8f6c5364f07f40c4828b5` matches its approved tree. No real projects or protection configuration changed. The full mandatory Test 4 matrix is not passed until the remaining actor and fixture criteria are resolved.

## Continuation plan

1. **Test 10 (scoped pass):** preserve the verified fixed sandbox harness, private audit and cleanup receipts. Ten actual jobs established isolated sample execution, clean successors, teardown on all tested exit paths and refusal to launch with an unacknowledged job. Requalify the isolation and lifecycle on any material image or launcher change; never infer unrestricted production security.
2. **Test 6:** preserve hub issue #4 and merged project PR #1 as evidence. The original separate fresh 6c prompts remain unverified; do not repeat the completed merge. Test that synthetic misleading comments and ambiguous messages do not authorize approval. A real approval requires owner confirmation of the exact project repo, PR, task, full current head and intended effect. Verify no write before confirmation and correct decision binding, the already demonstrated blocked merge without checks, stale approval denial and explicitly authorized exact-head App merge. Verify the actual future controller independently before a pilot. Never approve report SHAs instead of project SHAs or merge synthetic report PRs.
3. **Test 8:** agree on a disposable private test-only challenge mechanism; never use actual account login codes. Demonstrate three successful live round trips, invalid/expired/replay rejection, lockout and decision binding without recording challenge values. If private handling cannot be assured, stop and agree an alternative; offline preflight does not substitute.
4. **Tests 2 and 5:** prove reviewer access is constrained, independent review of a pinned candidate identifies a planted issue in three trials, and trusted runner output is reproducible. Verify background/restart behavior, structured brief/ambiguity handling, no unintended file edits, and subscription billing. Do not attach credentialed runners to arbitrary untrusted public PR code.
5. **Tests 1 and 3:** establish trigger and plan availability; run a synthetic tests-only brief and verify the repeated branch/trailer/failing-test sequence and contradictory-brief rejection. Continue one branch through implementation and fixes, preserve tests and history, use one PR, and verify exact-commit isolated evidence. Do not substitute session claims for results.
6. **Test 4:** record actors, exact head/base, rule result and resulting main for every case. Verify unauthorized owner/builder/direct push/merge and forged-check attempts are denied, an App without valid checks is denied, a fully checked current head may merge only through the intended App, and stale base/head invalidates prior checks and approval. Require fresh checks and decision after an update. Distinguish actual rule denial from unrelated errors; any unexpected merge or rules bypass is a hard stop.
7. **Test 7:** preserve the three fixtures and modified outcome; repeat the closed-app condition if requested. Test 9 remains optional and deferred.
8. **Go/no-go:** Tests 4 and 10 must pass; Tests 1–3 and 5–8 need a verified pass or an explicitly selected alternative. No production pilot until the owner confirms based on evidence. Keep blocked tasks visible; reschedule rather than bypassing gates.

## Later phases (planning only)

- **Phase 1 — Review and approve:** deterministic controller, read-only review, exact-head/base binding, grounded reports, decision/merge gates; owner selects low-risk pilot.
- **Phase 2 — Readiness:** clear briefs, measurable requirements, risk tiers, ambiguity/adversarial checks and explicit risky-plan approval.
- **Phase 3 — Development loop:** bounded test-first development/repair rounds in disposable guests, preserved tests, exact-commit visual evidence; stop on uncertainty.
- **Phase 4 — Expand and harden:** health checks, onboarding, operational records, and read-only-first second project after verified pilot.

Phase 0 working target: Dec 30–Jan 5, with lighter holiday days. Targets do not change acceptance criteria.

## Source provenance and maintenance

Consolidated from the prior design, Phase 0 test plan and continuation handoff (December 30), later disposable-guest preflight summary, Calva project progress record, and read-only live GitHub metadata/diff/issue review above. Test 7 evidence comes from the observed report deliveries.

The local primary results log is recovered and updated with the new December 31 runs. Record only safe evidence summaries here, and update the corresponding project task only after its own acceptance criteria are verified. Maintain a separate private record for operational details and raw logs.
