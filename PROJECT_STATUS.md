# MyLibrary — Project Status

## Windows recovery fingerprint reinvestigation — 2026-12-18

[Issue #64](https://github.com/fatihemres/MyLibrary/issues/64) remains open. The second full Rust run on local candidate `119be14` failed before either startup. The preserved fixture still matches its 39-entry manifest. The later rescue of a copy does not change that failed result.

On `test/recovery-fingerprint-reliability-20261130`, the revised Windows fixture reserves three observed scratch paths with nonempty directories. The [test walker](src-tauri/src/backup_recovery_tests.rs) now rejects every failed file read and compares entry types as well as paths and bytes. Controlled experiments reproduced the race without identifying its producer. [Verification](VERIFICATION.md) separates those findings from the exact-commit gate.

Canonical `v2` remains `4a1296652f32f8fbbcc344016070626c30a7fadf`. This work is local. Independent review and separate PO authorization are required before publication. [Collections #33](https://github.com/fatihemres/MyLibrary/issues/33) remains blocked pending resolution of #64.

## Windows recovery fingerprint candidate — 2026-11-30

Canonical `v2` is `4a1296652f32f8fbbcc344016070626c30a7fadf` after [PR #63](https://github.com/fatihemres/MyLibrary/pull/63). [Final push CodeQL](https://github.com/fatihemres/MyLibrary/actions/runs/45414127982) passed 3/3. The separate Advanced Security success belongs to the PR.

The original pre-Collections baseline remains **FAILED**. Windows frontend 385/385 and native desktop 47/47 passed at that base. The original Rust run exited 101 with 45 passed and one failed recovery fingerprint test. A focused run reproduced the failure at the initial fingerprint. A later normal full Rust run passed 140 tests and retained one ignored benchmark. The evidence supports a likely Windows enumeration/read race. The file lifecycle remains unresolved, and no product recovery defect or data loss was confirmed.

Open [#64](https://github.com/fatihemres/MyLibrary/issues/64) tracks the PO-authorized test-only work on `test/recovery-fingerprint-reliability-20261130` in the isolated `recovery-fingerprint-reliability-20261130` worktree. Initial candidate `40bcfda1ce7848f21afcbed886882bdc8b652cfc` passed four deterministic tests, ten nine-point interruption runs, and two normal Rust suites on Windows. Independent review returned **CHANGES REQUIRED**. A sentinel-containing WAL `.tmp` directory moved after enumeration, and the walker returned an empty fingerprint.

The local corrective delta uses the enumerated entry type and limits the Windows omission to regular files. The same regression exposes the reviewed false success and passes with the correction. The corrected Windows runs passed five deterministic tests, all ten nine-point interruption attempts, and the first complete Rust suite. The second Rust run exited 101 on a strict read of a missing `LIBRARY.SQLITE3.tmp` entry under `.previous-*`. The full Rust gate remains **CHANGES REQUIRED** and independent delta review is pending. Publication, candidate CI, integration authorization, and issue closure remain separate gates. [Verification](VERIFICATION.md)

Subsequent Astra review, as reported by the PO, confirmed that candidate `12c367200c2e66aa0b86f9ddd42439e17c047991` resolves the directory-classification blocker. The local diagnostic delta records the crash point, fingerprint phase, artifact, operation, original OS error, and initial fingerprint membership, and retains a failed synthetic fixture. Six fingerprint tests, three nine-point interruption attempts, and one complete Rust run passed. The nested `.previous-*/LIBRARY.SQLITE3.tmp` failure did not recur in those runs. Its lifecycle remains unresolved and Stage B remains on hold. [Verification](VERIFICATION.md)

[Issue #54](https://github.com/fatihemres/MyLibrary/issues/54) stays closed. [Issue #32](https://github.com/fatihemres/MyLibrary/issues/32) stays open. All 56 [Collections acceptance scenarios](docs/product/collections-specification.md) remain **NOT RUN** under [#33](https://github.com/fatihemres/MyLibrary/issues/33).

## Collections discovery checkpoint — 2026-11-24

The PO resolved independent Wishlist membership and the related Manual, Smart, lifecycle and assisted-series product decisions for [#33](https://github.com/fatihemres/MyLibrary/issues/33). The documentation candidate records D-028 and COL-01 through COL-20. Schema, controls and delivery slices still require design and scoped authorization. The proposed acceptance cases await execution. [Decision ledger](docs/DECISIONS.md) · [Collections specification](docs/product/collections-specification.md)

The verified base was `13e469579db1b702e0fb0b1fc6f92ee75d671c15` after [PR #62](https://github.com/fatihemres/MyLibrary/pull/62), with successful [push CodeQL](https://github.com/fatihemres/MyLibrary/actions/runs/45161841420). Schema-5 acquisition is integrated through [#56](https://github.com/fatihemres/MyLibrary/pull/56). [#32](https://github.com/fatihemres/MyLibrary/issues/32) remains open for final acceptance. M2 is PO-closed, M3 is open and Collections implementation requires separate approval.

## PO-approved acceptance and M2 closure checkpoint — 2026-11-23

**Current `v2` at this decision checkpoint:** `2dc7de93c7020b17e510f464291ede74e65324bf` (reviewed/merged [PR #60](https://github.com/fatihemres/MyLibrary/pull/60)); its push CodeQL Rust, JS/TS, Actions **3/3 PASS** on 23 November. This section records three **direct PO-authorized administrative closure decisions**, not newly executed Windows tests, new implementation or a stable V2 release.

| Scope | Final PO decision / GitHub Issue | Accepted limitations / remaining work |
| --- | --- | --- |
| **M2 — Barcode & Metadata / [#31](https://github.com/fatihemres/MyLibrary/issues/31)** | **PO milestone CLOSED — 2026-11-23; Issue #31 CLOSED/completed.** M2-A/B/C previously closed, M2-D [PR #7](https://github.com/fatihemres/MyLibrary/pull/7), M2-E [PR #17](https://github.com/fatihemres/MyLibrary/pull/17), M2-F [PR #19](https://github.com/fatihemres/MyLibrary/pull/19) integrated. Historical PO-reported synthetic Windows USB/camera scan-to-lookup passed. | [#29](https://github.com/fatihemres/MyLibrary/issues/29) Google Books quota/availability and [#30](https://github.com/fatihemres/MyLibrary/issues/30) ambiguous set/multivolume ISBN remain **OPEN**. D-014 ordinary-webcam optimization deferral holds. Other platforms' real GUI/hardware, high-DPI/accessibility and provider behavior not newly verified. |
| **M3-B Wishlist / [#26](https://github.com/fatihemres/MyLibrary/issues/26)** | **Bounded M3-B acceptance issue CLOSED/completed** by PO, [PR #42](https://github.com/fatihemres/MyLibrary/pull/42) already integrated. Historical PO-reported **38/38 functional**, **6/6 narrow gallery**, **4/6 visual**. | The **two** incomplete cosmetic hover/focus-outline quality criteria stay deferred to [UX #27](https://github.com/fatihemres/MyLibrary/issues/27), which remains **OPEN**; this is **not** whole-app UX/DPI/macOS/Linux native signoff. |
| **V2 restore/backup safety / [#54](https://github.com/fatihemres/MyLibrary/issues/54)** | **Safety hardening issue CLOSED/completed** by PO; [PR #55](https://github.com/fatihemres/MyLibrary/pull/55) already integrated. Previous **2026-11-06 PO-reported isolated Windows backup/restore and persist/reopen PASS** preserved with separate synthetic failure-injection and code-review evidence. | Actual sudden hardware power loss, some cross-filesystem/durability cases and independently reconstructed per-step native evidence remain **unverified**. This is **not** completion of planned M5 Backup V2 [#36](https://github.com/fatihemres/MyLibrary/issues/36). |

**Still OPEN:** [#32 M3-C acquisition](https://github.com/fatihemres/MyLibrary/issues/32) for final-flow/Windows acceptance reconciliation; [#33 Collections](https://github.com/fatihemres/MyLibrary/issues/33) and [#34 Visual Shelves](https://github.com/fatihemres/MyLibrary/issues/34) remain discovery/planned without implementation approval. No GitHub Milestone object was changed: the closure of M2 is the explicit **roadmap/PO milestone decision**, and the GitHub integration used for Issue updates does not expose a Milestones-object update. Historical 16 November and earlier OPEN records **below are retained as true snapshots for their dates**, superseded by this dated PO decision.

**Governance:** No automatic release, milestone M3 closure, tag, signing, updater, branch cleanup, personal-library testing, product implementation or protected-ref integration follows from these Issue closures. See [verification](VERIFICATION.md), [decisions](docs/DECISIONS.md) and [roadmap](docs/v2/ROADMAP.md).

---

## Live integration and acceptance reconciliation — 2026-11-16 (no milestone closure or release)

**Canonical `v2` at this checkpoint:** `10510ab0c5a5d413717cf736b1d74d3590b39e2b`, identical to the head/merge commit of [PR #57](https://github.com/fatihemres/MyLibrary/pull/57). GitHub's commit check-runs returned 11 successful entries, including PR platform/CodeQL and a separate CodeQL result; this is **automated evidence**, not native Windows PO acceptance, an installer release or permission to close issues. Source npm/Cargo/Tauri version remains `2.0.0-alpha.1`; no V2 release/tag was found.

**Important reading rule:** The dated 6–7 November sections immediately below are *immutable candidate-time snapshots*. Their “NOT INTEGRATED” headings do **not** describe today's state. Do not delete or retroactively reinterpret them. The current integration status and remaining acceptance gates are:

| Work | Verified GitHub integration | Still open / evidence boundary |
| --- | --- | --- |
| **M2-A/B/C/D/E/F — Barcode & Metadata** | A/B/C historically closed; D [PR #7](https://github.com/fatihemres/MyLibrary/pull/7), E [PR #17](https://github.com/fatihemres/MyLibrary/pull/17) and F [PR #19](https://github.com/fatihemres/MyLibrary/pull/19) integrated. PR #19 head/merge `6b62eb8c9dbc87df351e4d1a4b87f3ca3b7e6eaf` (27 Oct). | **M2 milestone OPEN**; [closeout #31](https://github.com/fatihemres/MyLibrary/issues/31) needs an explicit PO decision. [Google Books #29](https://github.com/fatihemres/MyLibrary/issues/29) and [multi-volume ISBN #30](https://github.com/fatihemres/MyLibrary/issues/30) remain distinct follow-ups, neither auto-closed nor automatically declared milestone blockers. |
| **M3-A Search / M3-B Wishlist** | [PR #41](https://github.com/fatihemres/MyLibrary/pull/41) and [PR #42](https://github.com/fatihemres/MyLibrary/pull/42) merged; #42 head/merge `889ae3eb6299a1aa9dd85d9fd4211dc11e5fdefa` (27 Oct). | [M3-B acceptance #26](https://github.com/fatihemres/MyLibrary/issues/26) **OPEN**. Historical PO-reported Windows Wishlist functional **38/38**, narrow Gallery **6/6**, appearance **4/6** with remaining visual concerns tracked by [#27](https://github.com/fatihemres/MyLibrary/issues/27); this is not a new physical-DPI, screen-reader or final acceptance test. |
| **#54 restore/backup crash-recovery safety** | [PR #55](https://github.com/fatihemres/MyLibrary/pull/55) **MERGED** 6 Nov at exact head/merge `f54472b962505ded0c27f4e2d837aaf10e93d56a`. | [#54](https://github.com/fatihemres/MyLibrary/issues/54) **OPEN** for administrative closure/evidence reconciliation. The PO directly reported **synthetic Windows native/manual backup/restore and reopen acceptance PASS on 6 Nov** (Issue #54 comment), while underlying step logs were not independently reconstructed; sudden power loss and some filesystem behaviors remain unverified. **M5 Backup V2 #36 is not delivered by this safety patch**. |
| **M3-C explicit Wishlist acquisition** | [PR #56](https://github.com/fatihemres/MyLibrary/pull/56) **MERGED** 7 Nov at exact head/merge `05580f51cb9dcc11f53aa63ffbf6afc522f87945`, including scoped native-harness origin security correction. | [#32](https://github.com/fatihemres/MyLibrary/issues/32) still **OPEN** with outdated discovery-only wording. **D-026 accepted three specific Purchased/Fulfilled, basic new-Edition and safe Unlink/Reopen semantics**; the PO reported **4/4 visual + 3/3 functional PASS** on a preceding candidate, not a new human rerun of the final security SHA. Full acquisition-flow, EN/TR focus, physical DPI and synthetic save/reopen/backup acceptance must be reconciled separately; merge is not automatic final PO signoff. |
| **DevEx Foundation CI/branch lifecycle** | [PR #57](https://github.com/fatihemres/MyLibrary/pull/57) **MERGED** 7 Nov at `10510ab0c5a5d413717cf736b1d74d3590b39e2b`. Full Foundation remains on PRs; duplicate Foundation on `v2` push was removed, with push CodeQL/security preserved. | D-027 cleanup is an **approval process**, not permission for automatic branch/worktree deletion. Existing Draft research [PR #48](https://github.com/fatihemres/MyLibrary/pull/48), [#58](https://github.com/fatihemres/MyLibrary/pull/58), [#59](https://github.com/fatihemres/MyLibrary/pull/59) remain unmerged and require independent reconciliation/PO decisions. |

**M3 remaining:** [Collections #33](https://github.com/fatihemres/MyLibrary/issues/33) and [Visual Shelves #34](https://github.com/fatihemres/MyLibrary/issues/34) are still **discovery/planned**, with no silent implementation approval. M4/M5/M6 stay planned. Early Design Council [#52](https://github.com/fatihemres/MyLibrary/issues/52) is design research, **not** final whole-app UI/UX acceptance. See the [verification reconciliation](VERIFICATION.md) for what was directly checked versus inherited from prior agents/PO reports.

**No change to scope or authorities:** [Decisions](docs/DECISIONS.md) and the [roadmap](docs/v2/ROADMAP.md) remain controlling. This dated record does **not** close M2, #26/#32/#54, authorize Collections development, merge/review PRs, bump versions, edit protected refs, publish installers, enable signing/updater, or release.

## DevEx Foundation trigger / cleanup policy candidate — 2026-11-07 (NOT INTEGRATED)

Verified live `v2` base **`05580f51cb9dcc11f53aa63ffbf6afc522f87945`**; PR #56 is
MERGED with head/merge SHA equal to that base. Its PR Foundation/CodeQL runs and duplicate
push Foundation/CodeQL runs succeeded; the separate Advanced Security check is SUCCESS.
Those are base evidence, not this candidate's checks. The PO authorizes only a new isolated
`codex/devex-foundation-ci-lifecycle` candidate: remove Foundation's `push: v2` trigger,
preserve PR platform/security coverage and document D-027's independent cleanup gates.
All jobs/bundles/artifacts/Intel diagnostics and CodeQL workflow bytes remain unchanged.
Live preflight found three active rulesets, with v2 deletion/non-fast-forward/linear-history
protection; unconditional automatic head deletion is off. No setting or existing ref/worktree
is changed. PR #48 and the PR #56 PO data/evidence remain preserved.
Manual-dispatch execution is not verified: default `main` lacks this workflow, though its
ID is registered active. It is not assumed to be an operational fallback.
Local validation and exact-candidate review belong in VERIFICATION / the new Draft PR.
Publish once and stop; new CI remains PENDING for PO/ChatGPT verification, without polling.

## PR #56 native-harness origin security correction — 2026-11-07 (NOT INTEGRATED)

The separate GitHub Advanced Security check failed at `e517832` with High alert #2,
`js/incomplete-url-substring-sanitization`, despite Foundation 4/4 and CodeQL analysis
3/3 passing. The correction replaces two native page selectors and two equivalent
request-report exclusions with exact parsed-origin checks. Product/UI, schema, network
policy, dependencies and workflows are unchanged. New exact-SHA review and **all eight**
checks, including Advanced Security, are required; prior seven-job success is insufficient.
The PO now reports Windows visual 4/4 and functional 3/3 PASS for the previous candidate
and accepts only the three semantics recorded in the D-026 supplement. These observations
are historical, not new tests on the security SHA. Integration remains separately gated.

## PR #56 scoped UI polish — 2026-11-07 (NOT INTEGRATED; PO VISUAL ACCEPTANCE PENDING)

The PO reported native Windows confirmation padding, long Wishlist card/action alignment
and black-cover observations. Scoped shared dialog/Wishlist fixes and native visual
regressions are documented in [UI polish evidence](docs/testing/m3c-ui-polish.md).
The black cover is the existing 1x1 opaque-black synthetic fixture, not a demonstrated
media/rendering defect. The PO's observation of history events does not accept the whole
history model. Local frontend **337 PASS**, native visual **64 card / 32 dialog cases PASS**
and the complete synthetic native suite **47/47 PASS** apply to the new EXE recorded in
verification. Exact committed source review and newly triggered CI belong to Draft PR #56;
old checks do not certify a new SHA. Intel DMG intermittency remains unverified even if
a later run passes. Original PO data/profile, old artifacts and unrelated worktrees remain
preserved. No integration, cleanup, release or history-model acceptance is implied.

## PR #56 Intel DMG diagnostics — 2026-11-06 (NOT FIXED / NOT INTEGRATED)

The PO authorized scoped packaging investigation on the existing M3-C branch. Both Intel
attempts at candidate `7da6c5ec96480d7028b8ec03cc5b63b7d570213f` fail inside
`bundle_dmg.sh`; the last successful base build uses the same recorded runner image and
tool versions. Child stderr is missing, so root cause remains unverified. The diagnostic
candidate enables Intel-only verbose packaging with path redaction and failure propagation;
all four platforms, app/dmg requirements and security checks remain required. Product code
is unchanged. See [comparison/evidence](docs/testing/pr56-intel-dmg.md). No speculative
runner/dependency/signing change, integration, cleanup or additional rerun loop is authorized.

## M3-C explicit Wishlist acquisition candidate — 2026-11-06 (NOT INTEGRATED)

- Live `origin/v2` independently fetched and matched **`f54472b962505ded0c27f4e2d837aaf10e93d56a`**.
  [PR #55](https://github.com/fatihemres/MyLibrary/pull/55) is CLOSED/MERGED with head and merge SHA equal
  to that exact single-parent commit. Final push [Foundation 4/4](https://github.com/fatihemres/MyLibrary/actions/runs/42254408922)
  and [CodeQL 3/3](https://github.com/fatihemres/MyLibrary/actions/runs/42254408881) SUCCESS.
  The older Issue #54 candidate-only statements below are historical. Old Draft #48 remains untouched.
- The PO explicitly authorized this bounded [Issue #32](https://github.com/fatihemres/MyLibrary/issues/32)
  candidate, synthetic verification, commit/push and a Draft PR targeting `v2`. After confirming no
  task worktree existed, the PO authorized exactly one; managed worktree
  `C:\Users\emre-\.codex\worktrees\m3c-explicit-wishlist-acquisition\MyLibrary`, branch
  `codex/m3c-explicit-wishlist-acquisition`. The historical `C:\Dev\MyLibrary` checkout and other
  worktrees are preserved. The known fresh-checkout research-JSON EOL anomaly remains untouched,
  byte-identical to the base and excluded from staging.
- Candidate: explicit read-only acquisition review, deliberate existing/new Edition choice,
  one transactional owned Copy and persisted fulfillment link, preserved Wishlist/retailers/history,
  active budget/count exclusion and safe unlink/reopen without inventory deletion. Schema 5 is
  additive; no historical schema rewrite. Candidate semantics and exclusions are documented in
  [acquisition architecture](docs/architecture/wishlist-acquisition.md), not asserted as accepted product decisions.
- Actual checks, remaining native/PO gates and independent source-review attribution are in
  [VERIFICATION](VERIFICATION.md) and the Draft PR. No integration, issue/milestone closure,
  release, signing/updater change, real personal-library access or cleanup is authorized.
- Local candidate evidence: frontend **337 PASS**, Rust **140 PASS / 1 existing benchmark ignored**,
  typecheck/lint/web and native build/format/locked offline check PASS; final isolated Windows
  desktop **47/47 PASS**, including EN/TR acquisition, Cancel, focus, narrow windows, safe unlink,
  archived-Copy navigation and restart. This is agent-run native automation, not PO acceptance.

## Issue #54 backup/restore safety candidate — 2026-11-06 (NOT INTEGRATED)

- Live GitHub `v2` and a fresh safe fetch both verified base **`6528653a00a96d2e671ce1a75683499e33228f1e`**; PR #53 is MERGED at that SHA. Base final-push [Foundation #42106732949](https://github.com/fatihemres/MyLibrary/actions/runs/42106732949) and [CodeQL #42106732955](https://github.com/fatihemres/MyLibrary/actions/runs/42106732955) SUCCESS. These are base checks, not candidate CI. Old Draft PR #48 remains untouched.
- Separate candidate branch **`codex/issue54-restore-recovery-hardening`**, managed worktree `C:\Users\emre-\.codex\worktrees\issue54-restore-hardening\MyLibrary`; original local `v2` and other worktrees/dirty files preserved. A historical research JSON reports an EOL-only Git difference on fresh checkout, but its bytes equal HEAD (SHA-256 `444484353a4b628e1f1b42c1368a11e6b0538af6457aaf3a817faad18d126e0a`); untouched and excluded from the candidate.
- **Experimental baseline:** before behavioral changes, four new regression tests FAILED as expected: interrupted restore reopened with zero Copies at three move boundaries, secondary rollback error hid the primary, missing referenced cover still published, and interrupted copy left a partial final-name ZIP. Seven real synthetic child-process exit points were exercised; original records/media remained recoverable from safety ZIPs. This demonstrates silent empty reopening, not physical deletion of previous data.
- **Candidate:** synced pending marker and fail-closed startup/connection/dispatch; all safe rollback actions attempted with primary/secondary error retention; staged safety-ZIP validation; complete Edition/media reference and writer-limit checks; owned same-directory temporary + synced no-clobber publication. No format/schema/UI/workflow/dependency changes. See [recovery contract](docs/architecture/restore-recovery.md) and [verification](VERIFICATION.md).
- **Local Windows automation:** complete Rust suite **124 PASS / 1 existing performance test ignored**, frontend **336 PASS**, typecheck/lint/web build PASS. Rust format, locked all-target check and advisory Clippy run; existing baseline warnings are recorded in verification. Real Windows sharing-lock test passes; this is not desktop PO acceptance.
- **Review/gates:** distinct read-only recovery/Windows and archive-security/Ponytail perspectives; the recovery review found a direct media-dispatch bypass, corrected at the shared command guard. Exact committed HEAD, final review attribution and candidate CI belong to the Draft PR / [Issue #54](https://github.com/fatihemres/MyLibrary/issues/54), not these base CI links. Candidate remains unintegrated; Issue #54, M2 and other acceptance gates stay open. No real personal library or default WebView profile used. No automatic recovery/cleanup, release, tag or `v2` push.


## DevEx PR #49 public-safe research library — exact-SHA integration and final CI (2026-11-05; M2 OPEN)

- **Canonical `v2` checkpoint:** PO separately authorized documentation-only [PR #49](https://github.com/fatihemres/MyLibrary/pull/49). GitHub independently shows `v2` advanced from `83bdc097256171e1f1b629685f28ad8312249374` to `4c2e599cf8e076a048ee9e28e9a45f881f4cb1b1`, PR #49 CLOSED/MERGED with its `merge_commit_sha` equal to `v2` HEAD, and a three-commit linear fast-forward ancestry (no merge commit, squash or rebase). The separately recorded integration tool operation used exact-SHA, matching `expected_sha` and `force=false`; those invocation arguments are attributed to that operation record, not inferred from the public commit graph.
- **Included:** nine new files (six Markdown and three JSON) exclusively in [`docs/development/devex/`](docs/development/devex/README.md): dated 29 October research, publicly sanitized/format-adjusted derivatives, 33-repo positional-license erratum (all 33 unverified in v0.2), and an attributed later discovery checkpoint. No application code, schema, dependency, CI, milestone roadmap or release change.
- **CI checkout provenance (same files, different commits):** [PR Foundation 4/4](https://github.com/fatihemres/MyLibrary/actions/runs/42023230737) and [PR CodeQL 3/3](https://github.com/fatihemres/MyLibrary/actions/runs/42023230799) **SUCCESS**, associated with PR HEAD `4c2e599cf8e076a048ee9e28e9a45f881f4cb1b1` but actually checked out GitHub's temporary test-merge `52cb72964d6074bd6d5343214c1d71ee7a6d4b58`. Separately [final push Foundation 4/4](https://github.com/fatihemres/MyLibrary/actions/runs/42030887992) and [final push CodeQL 3/3](https://github.com/fatihemres/MyLibrary/actions/runs/42030887702) **SUCCESS**, checking out actual `v2` commit `4c2e599cf8e076a048ee9e28e9a45f881f4cb1b1`. Both checked-out commits have identical Git tree `bb59b366efeb23ab96f78314b93de4389037a734`, not identical commit SHAs.
- **Review attribution:** PO-supplied independent Codex read-only nine-file review **PASS WITH NOTES**; subsequent four-line semantic delta review **PASS WITH NOTES** (identified stale public handoff SHA-256); final review of the supplied two-line hash-reference correction **PASS**, without independently inspecting the updated GitHub HEAD. These are attributed agent findings, **not** a submitted GitHub `Approve`. Full provenance and limits: [VERIFICATION.md](VERIFICATION.md).
- **Open boundaries:** [DevEx Issue #47](https://github.com/fatihemres/MyLibrary/issues/47) is discovery, **not** tool adoption; [M2 evidence Issue #31](https://github.com/fatihemres/MyLibrary/issues/31) and M2 remain OPEN. Old [Draft PR #48](https://github.com/fatihemres/MyLibrary/pull/48) remains OPEN/UNMERGED; its older public Git history is not erased. Independent comparison against the separately held **five private original source files** and their archival preservation remains open. No real Windows desktop acceptance or private library test was performed for this docs-only change. PR #48 closure, branch/worktree cleanup, milestone closure, tag/release and additional integration require separate PO approvals.

## Follow-up: historical M3 branches archived and remote-cleaned — 2026-10-28 (no local cleanup)

- **Archive verification (PO-provided Windows terminal evidence):** Separate historical `C:\Dev\ML-M3A` and `C:\Dev\ML-M3B` worktrees were on the expected original PR #20/#22 commit SHAs and reported Git-clean (tracked/untracked) before archiving, but both contain ignored build artifacts and historical test evidence. A non-destructive local script generated two `git bundle` files and copied 13 M3-A plus 26 M3-B selected evidence entries. Subsequent user-run verification reported **3,503/3,503 SHA-256 checks PASS**, both Git bundles **PASS** with complete history and original exact branch SHAs, and **no deleted files/refs/worktrees**. Local archive: `C:\Dev\MyLibrary-Evidence-Archives\M3AB-Historical-20261028-163151`. These are PO-shared command outputs, not assistant-direct Windows file inspection; excluded Cargo/npm/tmp cache contents remain in place.
- **Additional remote-only cleanup authorized by PO:** Following that reported archive verification, the PO ran exact-SHA lease guarded deletion of `codex/m3a-search-foundation` (`0afab459cf050f82c4479b1a387f643b0b910069`), `codex/m3b-real-wishlist` (`0b0ce136199a489d22c5d79313ef87209d2e5d55`) and `docs/issue-review-governance-20261026` (`bd4de1f6fc69304a7ae3aa7f946c0162025fb9ca`). GitHub independently confirmed **5 live remote refs** after these deletions: protected `main`/`v1-maintenance`/`v2`, retained old `docs/memory-checkpoint-20261022` (closed PR #16), and this in-progress `docs/cleanup-evidence-20261028` Draft PR #46 branch. **Total 10 original remote branches deleted**, relative to the earlier inventory of 14; the present 5 includes the newly created #46 documentation branch.
- **Safety boundary:** The historical original PR #20/#22/#39 commits remain available through linked closed PR records and, for M3-A/B, PO-reported locally verified Git bundles. Their old remote refs were deleted; this does **not** mean their original SHAs were integrated into `v2`. No local worktree, ignored test/log contents or other agent worktrees were removed. No release, milestone closure, feature, code or protected-ref change followed.

## Exact-SHA PR #45 integration and branch-cleanup checkpoint — 2026-10-28 (M2 OPEN)

- **Verified canonical `v2` HEAD:** `19affab7743ab0d96faf1195d02f6936cf3c9833`. Documentation-only [PR #45](https://github.com/fatihemres/MyLibrary/pull/45) was integrated from `42f963e450186d81da3922a209eaffae11e843c6` by separately PO-authorized **exact-SHA fast-forward** (`force=false`), with no merge commit, squash or rebase. GitHub reports **MERGED/CLOSED** with `merge_commit_sha` equal to the new `v2` HEAD. The 11-file PR changed Markdown only, not application code, workflows, schemas or licensing.
- **Exact-head checks verified separately:** PR-triggered [Foundation #40671321982](https://github.com/fatihemres/MyLibrary/actions/runs/40671321982) **4/4 SUCCESS** and [CodeQL #40671321994](https://github.com/fatihemres/MyLibrary/actions/runs/40671321994) **3/3 SUCCESS**; final **push-triggered** [Foundation #40674452979](https://github.com/fatihemres/MyLibrary/actions/runs/40674452979) **4/4 SUCCESS** and [CodeQL #40674453015](https://github.com/fatihemres/MyLibrary/actions/runs/40674453015) **3/3 SUCCESS**, all for `19affab...`. PO-supplied Antigravity PR #45 independent **PASS WITH FINDINGS** reported one outdated PR-body Medium (corrected in PR metadata, without a code commit) and one CI-in-progress informational finding (superseded by final green CI). An attributed external review is **not** a submitted GitHub `Approve`.
- **Remote branch housekeeping:** PO-provided Windows PowerShell exact-SHA-deletion logs reported seven integrated remote branch removals in two passes: `ci/issue40-macos15-arm64-20261028`, `codex/m3a-search-v2-linear-20261027`, `codex/m3b-wishlist-v2-linear-20261027`, `docs/m2e-integration-memory-20261023`, `docs/status-acceptance-rights-20261028`, `codex/m2e-series-genre` and `codex/m2f-scan-lookup`. GitHub's subsequent live branch inventory independently confirmed **14 → 7 remote refs** (three protected and four old closed-unmerged branches) before this new documentation PR branch was created. This was remote-ref cleanup only; it did **not** delete local branches, worktrees, generated data or tests.
- **Four preserved historical remote candidates:** `codex/m3a-search-foundation` ([#20](https://github.com/fatihemres/MyLibrary/pull/20), superseded by merged [#41](https://github.com/fatihemres/MyLibrary/pull/41)); `codex/m3b-real-wishlist` ([#22](https://github.com/fatihemres/MyLibrary/pull/22), superseded by [#42](https://github.com/fatihemres/MyLibrary/pull/42)); `docs/issue-review-governance-20261026` ([#39](https://github.com/fatihemres/MyLibrary/pull/39), superseded by [#43](https://github.com/fatihemres/MyLibrary/pull/43)); and `docs/memory-checkpoint-20261022` ([#16](https://github.com/fatihemres/MyLibrary/pull/16), closed unmerged). Direct Git tree/blob comparisons by this assistant found old M3-A/M3-B and their integrated successors differing only at `src/components/ScanBooks.tsx` and `scripts/desktop-smoke.mjs`, attributable to the intervening integrated M2-F focus fix/test; original feature branches themselves were **not** FF-integrated. Supersession is not license to remove uninspected local worktrees or unique historical Git commits.
- **Local worktree evidence limit:** PO-reported `C:\Dev\ML-M2E` was Git-clean except ignored generated/cache directories, including test records; `C:\Dev\ML-M2F` was modified in two files matching the later integrated M2-F focus fix/regression, and contained ignored PO-test folders/logs. PO previously reported separate linked worktrees `C:\Dev\ML-M3A` and `C:\Dev\ML-M3B`, but **no current clean/ignored data check or owner clearance** for those folders was supplied. No local Windows filesystem cleanup or synchronization occurred in this checkpoint; earlier PO checks reported local `C:\Dev\MyLibrary` `v2` behind the GitHub HEAD.
- **Open decisions unchanged:** M2 milestone and [Issue #31](https://github.com/fatihemres/MyLibrary/issues/31) remain **OPEN**; [#26](https://github.com/fatihemres/MyLibrary/issues/26) and rights [#21](https://github.com/fatihemres/MyLibrary/issues/21) remain separate PO gates. [#29](https://github.com/fatihemres/MyLibrary/issues/29)/[#30](https://github.com/fatihemres/MyLibrary/issues/30) are not silently resolved. No new features, milestone closure, release, tag, signing/updater, `main` or V1 changes are authorized by this documentation checkpoint.

## M2 physical scan-to-lookup acceptance and independent audit — 2026-10-28 (milestone OPEN)

- **Evidence classification, not milestone closure:** PO-supplied Antigravity independent read-only M2 audit Revision 2 returned **PASS WITH FINDINGS** for 39 reviewer-defined criteria: 33 VERIFIED, five PARTIALLY VERIFIED, one accepted camera-optimization deferment (D-014); no Critical/High finding was reported. This is an external agent source review, **not** GitHub Approve, a new local test run, or formal PO milestone acceptance. The five partial classifications predate the physical acceptance reports below; no automatic 39-item reclassification is claimed. See [VERIFICATION](VERIFICATION.md) and [Issue #31](https://github.com/fatihemres/MyLibrary/issues/31).
- **PO-reported real Windows physical-device delta:** In a locally built unreleased test EXE from verified source `42f963e450186d81da3922a209eaffae11e843c6`, the PO reported M2F-PHY-01 **USB reader → opt-in single-scan metadata workflow PASS** and M2F-PHY-02 **physical camera → opt-in single-scan metadata workflow PASS** (28 October). Source Audit/Sync confirmed a clean exact checkout; local Build reported EXE SHA-256 `DA38FCF47BD49DAD72F406CF2D0BE9F5A0D05A5B525E0C95EE282BA1ED48C85E`. The acceptance launcher was configured for synthetic `MYLIBRARY_DATA_DIR` plus separate WebView2 profile; no independent observation of the live process/environment, per-step Cancel outcome, network trace or hardware track teardown is asserted. Prior PO manual Apply/Cancel/no-Save observations are recorded separately in [Issue #24](https://github.com/fatihemres/MyLibrary/issues/24).
- **Outstanding:** M2 remains **OPEN** pending a distinct PO milestone closure decision; the recorded #29 Google Books availability and #30 multi-volume ISBN discoveries remain OPEN follow-ups, with separate PO classification needed at closeout. Windows 10 default camera choice is not an in-app device selector; exact camera device and per-platform hardware support are not established by this report. [Draft PR #45](https://github.com/fatihemres/MyLibrary/pull/45) is documentation-only and **not integrated**; review and separate exact-SHA integration authorization remain required. No M3/release/tag/signing/updater scope change.

## Verified integration checkpoint — 2026-10-28 (no milestone closure)

- **Canonical `v2` SHA `42f963e450186d81da3922a209eaffae11e843c6`.** [PR #44](https://github.com/fatihemres/MyLibrary/pull/44) switched Apple Silicon from `macos-14` to `macos-15`, merged by separate PO-authorized exact-SHA FF. [PR #43 governance](https://github.com/fatihemres/MyLibrary/pull/43) previously integrated; superseded [#39](https://github.com/fatihemres/MyLibrary/pull/39) CLOSED **UNMERGED**. No open PRs at this checkpoint.
- **Final `push`-triggered CI on exact #44 SHA:** [Foundation #40651855231](https://github.com/fatihemres/MyLibrary/actions/runs/40651855231) **4/4 SUCCESS** (Windows, Linux, macOS Intel and Apple Silicon on `macos-15`) and [CodeQL #40651857486](https://github.com/fatihemres/MyLibrary/actions/runs/40651857486) **3/3 SUCCESS** (JS/TS, Rust, Actions). Distinct from candidate PR CI. [Issue #40](https://github.com/fatihemres/MyLibrary/issues/40) **CLOSED** after verification. Independent Antigravity #44 review PASS, **not** formal GitHub Approve.
- **M2:** A/B/C closed and D/E/F integrated, but **overall milestone remains OPEN**. [Issue #31](https://github.com/fatihemres/MyLibrary/issues/31) has an evidence audit and awaits separate PO closure/acceptance of outstanding Google Books [#29](https://github.com/fatihemres/MyLibrary/issues/29), ambiguous multi-volume ISBN [#30](https://github.com/fatihemres/MyLibrary/issues/30), and native platform/hardware limitations. No new hardware tests inferred.
- **M3:** [#41 search](https://github.com/fatihemres/MyLibrary/pull/41) and [#42 independent Wishlist](https://github.com/fatihemres/MyLibrary/pull/42) integrated. Historical PO-reported Windows Wishlist 38/38 functional and narrow gallery 6/6 PASS; appearance 4/6 with two deferred cosmetics in [#27](https://github.com/fatihemres/MyLibrary/issues/27). [Acceptance Issue #26](https://github.com/fatihemres/MyLibrary/issues/26) **OPEN**, separate PO signoff pending. M3-C/Collections/Visual Shelves remain planned/discovery.
- **Rights/release:** [Issue #21](https://github.com/fatihemres/MyLibrary/issues/21) OPEN. Root `LICENSE` with proprietary notice exists on protected `main` but **not on `v2`**; no license was imported or assigned to third-party material. No V2 release, signing/updater, tag, `main` promotion, branch/worktree cleanup or personal library testing.
- This is a new dated summary. Prior 2026-10-27 blocks below remain historical snapshots; their older “pending”/“draft” statements are **not current**.


> **Previous dated checkpoint: 2026-10-27** (see below). Dated checkpoint, not a live Git/CI feed.
> The PO controls scope, milestone closure, integration and release.
> The **2026-10-20 evidence review** is preserved further below as a historical checkpoint.

## Final verified checkpoint — 2026-10-27: M3-B closed out, governance successor pending

- **Canonical `v2` HEAD `889ae3eb6299a1aa9dd85d9fd4211dc11e5fdefa`.** [PR #42](https://github.com/fatihemres/MyLibrary/pull/42) is GitHub MERGED/CLOSED at that identical SHA via exact-SHA fast-forward after [#19 M2-F](https://github.com/fatihemres/MyLibrary/pull/19) and [#41 M3-A](https://github.com/fatihemres/MyLibrary/pull/41). The original stacked M3-B [PR #22](https://github.com/fatihemres/MyLibrary/pull/22) is now **CLOSED UNMERGED / SUPERSEDED**, with the correctly verified explanation linked to merged #42; old M3-A [#20](https://github.com/fatihemres/MyLibrary/pull/20) was likewise previously closed unmerged/superseded by #41.
- **Final post-push CI on canonical SHA: [V2 Foundation #40498417989](https://github.com/fatihemres/MyLibrary/actions/runs/40498417989) 4/4 SUCCESS** (Windows x64, Linux x64, macOS Apple Silicon, macOS Intel), and **[CodeQL #40498418115](https://github.com/fatihemres/MyLibrary/actions/runs/40498418115) 3/3 SUCCESS** (Actions, JS/TS, Rust). Original #42 PR-triggered CI on same SHA was 4/4 + 3/3 PASS. See [VERIFICATION](VERIFICATION.md) for evidence attribution.
- **Review/acceptance:** Antigravity final exact-SHA read-only delta/security report PASS WITH FINDINGS, 0 critical/high/medium, four LOW, **not a GitHub-submitted Approve**. Historical PO Windows functional 38/38 PASS and narrow-gallery 6/6 PASS; final visual criteria 4/6 checked, two cosmetic items deferred to [#27](https://github.com/fatihemres/MyLibrary/issues/27). No new on-SHA native Windows suite or macOS/Linux manual GUI acceptance is claimed.
- **Governance:** [Draft PR #43](https://github.com/fatihemres/MyLibrary/pull/43) is a separate docs-only, forward-only successor to outdated [Draft PR #39](https://github.com/fatihemres/MyLibrary/pull/39), which **remains open and unmerged** pending successful successor integration. The new documentation PR still requires independent exact-diff review, its own SHA-based PR CI, distinct integration safety gate, and post-push CI; it is not yet canonical. D-022 in the proposed docs is the PO-approved 2026-10-26 Issue/PR/Review process.
- **M2 overall OPEN** — [#31](https://github.com/fatihemres/MyLibrary/issues/31) requires separate PO closure; remaining M3 slices remain PLANNED without automatic approval. No release/tag/signing/updater, V1/`main` changes, destructive cleanup, or personal library tests. GitHub connectivity does not establish clean local Windows worktrees; unrelated agent worktrees remain untouched.

## Historical same-day checkpoint — 2026-10-27: M2-F / M3-A / M3-B integration with Foundation still running

- Verified canonical `v2` HEAD: `889ae3eb6299a1aa9dd85d9fd4211dc11e5fdefa`. [PR #19 M2-F](https://github.com/fatihemres/MyLibrary/pull/19) integrated at `6b62eb8c9dbc87df351e4d1a4b87f3ca3b7e6eaf`; [PR #41 M3-A](https://github.com/fatihemres/MyLibrary/pull/41) at `ec742660f9c2e2bb33df9f4434b8dcf9efd0fab8`; [PR #42 M3-B](https://github.com/fatihemres/MyLibrary/pull/42) at `889ae3eb6299a1aa9dd85d9fd4211dc11e5fdefa`, exact-SHA FF, GitHub MERGED/CLOSED. The original stacked [#20](https://github.com/fatihemres/MyLibrary/pull/20) was closed unmerged as superseded. Original stacked [#22](https://github.com/fatihemres/MyLibrary/pull/22) remains a superseded source record, not a merged feature; its administrative closure follows only after verified final push CI.
- PR #42 exact candidate [V2 Foundation #40482774114](https://github.com/fatihemres/MyLibrary/actions/runs/40482774114) **4/4 PASS** and [CodeQL #40482773994](https://github.com/fatihemres/MyLibrary/actions/runs/40482773994) **3/3 PASS**. On canonical `v2` after FF, [CodeQL #40498418115](https://github.com/fatihemres/MyLibrary/actions/runs/40498418115) **3/3 SUCCESS**. [V2 Foundation #40498417989](https://github.com/fatihemres/MyLibrary/actions/runs/40498417989) still **IN PROGRESS at this dated checkpoint**; do not describe final post-push as 7/7 until all platform jobs succeed. See current GitHub status and [VERIFICATION](VERIFICATION.md).
- The independent Antigravity final #42 delta/security report, **PASS WITH FINDINGS** (0 critical/high/medium; four low), explicitly reviews its exact SHA. Attribution is an external agent report, **not a submitted GitHub PR Approve**. Earlier PO isolated Windows functional **38/38 PASS** and gallery **6/6 PASS**; separate final appearance checklist **4/6** with two cosmetic criteria deferred by PO to [Issue #27](https://github.com/fatihemres/MyLibrary/issues/27). Historic agent native tests are not presented as tests rerun on #42. See [Issue #26](https://github.com/fatihemres/MyLibrary/issues/26) and [verification](VERIFICATION.md).
- **Governance:** PO's D-022 GitHub Issues/Review decision (2026-10-26) is implemented in a separate docs-only successor to old [draft #39](https://github.com/fatihemres/MyLibrary/pull/39); the original docs PR and its 26 Oct source checkpoint have not been merged. [Issue #23](https://github.com/fatihemres/MyLibrary/issues/23) tracks delivery. [#24](https://github.com/fatihemres/MyLibrary/issues/24) and [#25](https://github.com/fatihemres/MyLibrary/issues/25) are CLOSED; [#26](https://github.com/fatihemres/MyLibrary/issues/26) remains OPEN in this checkpoint.
- **M2 milestone is still OPEN** awaiting explicit PO decision [#31](https://github.com/fatihemres/MyLibrary/issues/31). Remaining M3 areas are planned/discovery only. No tag, release, updater/signing activation, main/V1 ref changes, real personal library tests or unsafe cleanup are authorized. GitHub cannot verify local Windows worktree cleanliness; unrelated agent worktrees are not touched.

## Sources of truth

- [AGENTS.md](AGENTS.md): agent safety and working rules.
- [Decision Register](docs/DECISIONS.md): accepted PO decisions, discovery directions and open questions.
- [Issue/PR/Review workflow](docs/development/issue-review-workflow.md): attributed independent reviews, Github Reviews and exact-SHA gates.
- [V2 roadmap](docs/v2/ROADMAP.md): approved milestone scope and closure.
- [VERIFICATION.md](VERIFICATION.md): CI, automated tests and attributed manual observations.
- [Post-V2 discovery](docs/product/post-v2-discovery.md): unapproved ideas, not implementation scope.
- [Idea Register](docs/product/idea-register.md): preserved idea IDs and their status; not implementation scope.
- [Founding decision origins](docs/product/founding-decision-origins.md): qualified historical directions, not new approvals.
- [Architecture](ARCHITECTURE.md), [versioning](docs/versioning.md) and
  [repository hardening](docs/development/repository-hardening.md): design and delivery policies.

## Historical checkpoint — M3-B local implementation, 2026-10-25

- Preflight verified integrated `v2` at `441d5481ae21525c42207060cc3d8dd2b9ff97d8`,
  M2-F Draft PR #19 at `4ca8bf7811751fbb4345db817c307aab509e43b6`, and M3-A Draft PR #20
  at `0afab459cf050f82c4479b1a387f643b0b910069`. Neither feature PR is integrated.
- The PO explicitly authorized M3-B local implementation/testing/docs on that exact M3-A parent.
  The uncommitted candidate adds independent Wishlist, schema 4, retailer/target-budget handling,
  explicit metadata review, list/gallery UI and private-by-default JSON catalogue export.
- See [Wishlist architecture](docs/architecture/wishlist.md) and [verification](VERIFICATION.md)
  for actual scope and evidence. Parent CI is not M3-B CI. Independent review and physical Windows
  PO acceptance remain separate gates; no M3-B commit, push or PR is authorized.
- **M2 remains OPEN.** No integration, milestone closure, release or cleanup. M3-C conversion,
  other organization slices and M5 Wishlist Studio are outside this implementation.

## Historical checkpoint — M3-A stacked draft preparation, 2026-10-24

- Live integrated `v2` remains `441d5481ae21525c42207060cc3d8dd2b9ff97d8` (PR #18).
- M2-F [PR #19](https://github.com/fatihemres/MyLibrary/pull/19) remains OPEN/DRAFT at
  `4ca8bf7811751fbb4345db817c307aab509e43b6`; its seven requested CI jobs passed.
- The PO separately authorized the bounded M3-A search/filter slice, local verification and now
  commit/push plus a stacked DRAFT PR from `codex/m3a-search-foundation` targeting
  `codex/m2f-scan-lookup`. This supersedes earlier planning-only statements solely for M3-A.
- M3-A adds Turkish-aware FTS5 search, a transactional schema-3 derived-index rebuild and validated
  copy-aware concise/detailed filters. See [search architecture](docs/architecture/search.md)
  and [agent-run evidence](VERIFICATION.md). Application/test file hashes match the verified candidate.
- Independent review and physical Windows PO acceptance remain pending. The stacked PR base is
  outside the existing workflows' `v2` PR filters; parent CI is not M3-A CI.
- **M2 remains OPEN. No M3 integration, milestone closure or release is authorized.** Other M3
  features remain planned and unauthorized. No integration into either the parent branch or `v2`.

## Checkpoint — M2-E integrated, 2026-10-23 (historical)

- GitHub `v2` was verified at `7c3430eacc47b1c5cf7996e9fbf71a4b25f636ef` after PO-authorized
  [PR #17](https://github.com/fatihemres/MyLibrary/pull/17) integration by **exact-SHA
  fast-forward** (2026-10-23). GitHub reports the PR as merged with
  `merge_commit_sha=7c3430eacc47b1c5cf7996e9fbf71a4b25f636ef`. Its sole commit has parent
  `11f7a767bb24d14139b489ab153b564e9e8a7d48`; no merge commit, squash or rebase.
  Documentation [PR #14](https://github.com/fatihemres/MyLibrary/pull/14) and
  [PR #15](https://github.com/fatihemres/MyLibrary/pull/15) were integrated earlier;
  PR #16 was closed without merge.
- **Final `v2` push-triggered CI for that exact SHA: 7/7 PASS**:
  [V2 foundation run 39946788500](https://github.com/fatihemres/MyLibrary/actions/runs/39946788500)
  (Windows x64, Linux x64, macOS Apple Silicon/Intel 4/4) and
  [CodeQL run 39946788497](https://github.com/fatihemres/MyLibrary/actions/runs/39946788497)
  (JavaScript/TypeScript, Rust, Actions 3/3). PR CI on the same candidate also passed 7/7;
  neither substitutes for native macOS/Linux desktop acceptance.
- **M2-E was PO-accepted on 2026-10-23 with explicit limitations**, after independent
  static review and isolated Windows native/manual verification (295 frontend and 86 Rust
  tests Codex-reported; 35/35 native smoke PO-executed). See
  [verification evidence](VERIFICATION.md); the candidate's local test artifacts were
  not committed.
- **Open follow-ups, not newly authorized work:** Google Books returned HTTP 429 daily
  quota rejection in two live ISBN probes; community-tag series suggestions are sparse
  and have no inferred order; multi-volume/one-set-ISBN duplicate messaging needs separate
  UX discovery. Upstream `Panama Yay?nc?l?k` can be manually corrected.
  See [metadata provider policy](docs/architecture/metadata-providers.md) and
  [Idea Register](docs/product/idea-register.md) IDEA-0006/0008.
- **Overall M2 remains OPEN.** M2-F is a local implementation candidate based on live `v2`
  `441d5481ae21525c42207060cc3d8dd2b9ff97d8` (documentation PR #18 integrated). The PO
  authorized commit/push and a DRAFT PR on 2026-10-23; automated evidence is in
  [VERIFICATION.md](VERIFICATION.md). Physical USB/camera Windows acceptance is deferred,
  not waived. Independent review and separate integration authorization remain required.
  M3 and later remain planned. No release, tag, signing, updater activation or cleanup
  is authorized by M2-E integration.

## Checkpoint 2026-10-22 (historical)

- GitHub `v2` was verified on 2026-10-22 (GitHub API) at `96b87461f4b3fb75861156d802bcfde0d2f47fc0`,
  the head and merge SHA of [PR #13](https://github.com/fatihemres/MyLibrary/pull/13)
  (`docs: reconcile project memory and integrated M2 evidence`, merged 2026-10-19T22:07:53Z).
  Passed on that SHA: push `V2 foundation` run 39332737260 and CodeQL run 39332737353; PR runs
  39327208978 and 39327208945. Per-platform job detail was not re-inspected in this update.
- **Chronology:** GitHub records the PR #13 merge at `2026-10-19T22:07:53Z`, which is
  2026-10-20 01:07:53 in Türkiye (UTC+3). The 2026-10-20 snapshot below states that PR #13 was
  not yet integrated "as of the evidence review"; the exact time of that review is not recorded,
  so no ordering relative to the merge is asserted. That text is preserved unchanged as history.
- M2 overall remains **OPEN**. **M2-E** (Series & Genre Metadata Enrichment) and **M2-F**
  (Optional Scan-to-Lookup) are PLANNED; neither is implemented or authorized. See
  [ROADMAP](docs/v2/ROADMAP.md) and [D-012..D-021](docs/DECISIONS.md). Roadmap placement is not
  implementation authorization.
- Camera performance work is **parked** by PO decision D-014; M2-D webcam scanning stays integrated.
  Local candidates such as `codex/m2d-camera-ux` / `codex/m2d-camera-performance` are not integrated.
- The PO's 2026-10-22 physical Windows observations are PO-reported; see [VERIFICATION.md](VERIFICATION.md).
- The local checkout `v2` was at `7c54e81` (behind `origin/v2`) when this checkpoint was prepared;
  this documentation branch is based on `96b8746`.

## Integrated checkpoint of 2026-10-20 (historical)

GitHub `v2` was verified at `f4e0d6ecf946bcb23310dc926656b65908c1d3cb` on 2026-10-20.
The 2026-10-19 integration sequence was `7c54e814554f3ce048f33c3e004c73fa681df767`
→ [PR #11](https://github.com/fatihemres/MyLibrary/pull/11)
(`625ea3dff84ac138c455e17a24eea0983268999f`)
→ [PR #12](https://github.com/fatihemres/MyLibrary/pull/12)
(`f4e0d6ecf946bcb23310dc926656b65908c1d3cb`). Git ancestry and GitHub merge SHAs
match the two exact-SHA fast-forwards; separate authorizations are PO-reported.
This is the dated pre-integration snapshot for [PR #13](https://github.com/fatihemres/MyLibrary/pull/13):
as of the 2026-10-20 evidence review, that documentation candidate was not integrated.
This historical statement does not assert its integration status after that review.

| Area | Status | Remaining gate |
| --- | --- | --- |
| M1; M2-A/B/C | CLOSED per roadmap | Preserve regression coverage |
| M2-D webcam ISBN | INTEGRATED via [PR #7](https://github.com/fatihemres/MyLibrary/pull/7); [Issue #6](https://github.com/fatihemres/MyLibrary/issues/6) closed | Windows physical scan is PO-observed; macOS/Linux native acceptance is not established |
| M2 overall | **OPEN** | Separate explicit PO milestone closure |
| CQ-02-A covers; Explorer opener | PR #11 and stacked PR #12 integrated | Preserve cover-failure safety and folder-open responsiveness |
| M3–M6 | PLANNED | Separate PO scope and implementation authorization |

Final integrated push CI passed: platform 4/4 and CodeQL 3/3. The exact runs,
PR CI evidence and manual/automated boundaries are in [Verification](VERIFICATION.md).
PO observations cover Open Library cover persistence and actual Explorer opening in
an isolated Windows test app. Cover preservation after failed download is automated
native evidence, not an additional PO manual test. Packaging does not certify native UX.

## Product and safety boundaries

Windows-first Tauri 2 / React / TypeScript / Rust / SQLite; local/offline-first core,
no mandatory account, cloud or telemetry. Edition and Physical Copy remain separate;
no Work table or title-based inferred merge. Preserve V1 IDs, relationships, database/WAL,
managed covers, attachments and backup/restore. Verification uses only synthetic
`MYLIBRARY_DATA_DIR` data with separate WebView2 profiles.

`main`, `v1-maintenance` and immutable `v1.0.0` remain protected V1 references.
No V2 release, signing/updater activation, automatic cover deletion or M3 implementation
is authorized by these documents. Kaspersky's earlier false-positive assessment is
PO-reported; see the attribution and limitations in [Verification](VERIFICATION.md).

## Open questions and historical context

- M2 closure and the first M3 slice require separate PO decisions.
- D-010/D-011 preserve PO-confirmed M3 discovery directions, not an approved schema or implementation.
- Post-V2 ideas and performance/cover-lifecycle candidates remain unapproved;
  static risk suggestions are not measured defects.
- Older verification and hardening documents retain candidate-era statements such as
  M2-D pending or CI not yet run. Read them as historical evidence alongside this checkpoint;
  do not retroactively rewrite their results.
- Other agent-owned worktrees were not inspected or cleaned. Their state is not certified here.

## Maintenance

Update this short checkpoint after verified integration. Keep detailed evidence in
Verification, decisions in the register, approved scope in the roadmap, and ideas in
discovery. Check live `v2` and relevant PR/CI evidence before relying on this snapshot.
