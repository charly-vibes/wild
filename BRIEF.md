# Project status brief

## Purpose / current state

none

## Focus

none

## In flight

- wild-6ig — Re-anchor adoption matrix and experiments in contract-checked software updates (status: open; priority: 1; age: 78d)
- wild-aoq — Implement the controlled update evaluation harness (status: open; priority: 1; age: 77d)
- wild-aoq.1 — Report update outcomes without hiding failures or effort (status: open; priority: 1; age: 77d)
- wild-aoq.2 — Replay independently graded Cargo range-misclassification cases (status: open; priority: 1; age: 77d; blocked by: wild-aoq.1, wild-aoq.5)
- wild-aoq.3 — Compare all four arms under equal authority and protected grading (status: open; priority: 1; age: 77d; blocked by: wild-aoq.1, wild-aoq.2, wild-mh5.4, wild-nic.4)
- wild-aoq.4 — Deliver the reproducible evaluation report and integrated capability (status: open; priority: 1; age: 77d; blocked by: wild-aoq.3, wild-nic.5)
- wild-aoq.5 — Replay minimal independent Rust update and protection cases (status: open; priority: 1; age: 77d)
- wild-aoq.6 — Independently audit the delivered evaluation comparison (status: open; priority: 1; age: 77d; blocked by: wild-aoq.4)
- wild-mh5 — Implement bounded local contract checking (status: open; priority: 1; age: 77d)
- wild-mh5.1 — Extract Rust contracts with deterministic identities and visible gaps (status: open; priority: 1; age: 77d; blocked by: wild-aoq.5)
- wild-mh5.2 — Check consumer-specific updates without hiding unresolved demand (status: open; priority: 1; age: 77d; blocked by: wild-mh5.1)
- wild-mh5.3 — Keep candidate edits from weakening accepted obligations (status: open; priority: 1; age: 77d; blocked by: wild-mh5.2)
- wild-mh5.4 — Check authored behavior against the actual candidate artifact (status: open; priority: 1; age: 77d; blocked by: wild-mh5.3)
- wild-mh5.5 — Deliver the local checker with verified runtime conformance (status: open; priority: 1; age: 77d; blocked by: wild-mh5.4)
- wild-mh5.6 — Independently audit the delivered local checker (status: open; priority: 1; age: 77d; blocked by: wild-mh5.5)
(10 more omitted)

## Blocked / waiting

- wild-aoq.2 — Replay independently graded Cargo range-misclassification cases (status: open; priority: 1; age: 77d; blocked by: wild-aoq.1, wild-aoq.5)
- wild-aoq.3 — Compare all four arms under equal authority and protected grading (status: open; priority: 1; age: 77d; blocked by: wild-aoq.1, wild-aoq.2, wild-mh5.4, wild-nic.4)
- wild-aoq.4 — Deliver the reproducible evaluation report and integrated capability (status: open; priority: 1; age: 77d; blocked by: wild-aoq.3, wild-nic.5)
- wild-aoq.6 — Independently audit the delivered evaluation comparison (status: open; priority: 1; age: 77d; blocked by: wild-aoq.4)
- wild-mh5.1 — Extract Rust contracts with deterministic identities and visible gaps (status: open; priority: 1; age: 77d; blocked by: wild-aoq.5)
(12 more omitted)

## Next / ready

- wild-6ig — Re-anchor adoption matrix and experiments in contract-checked software updates (status: open; priority: 1; age: 78d)
- wild-aoq — Implement the controlled update evaluation harness (status: open; priority: 1; age: 77d)
- wild-aoq.1 — Report update outcomes without hiding failures or effort (status: open; priority: 1; age: 77d)
- wild-aoq.5 — Replay minimal independent Rust update and protection cases (status: open; priority: 1; age: 77d)
- wild-mh5 — Implement bounded local contract checking (status: open; priority: 1; age: 77d)
(3 more omitted)

## Parked

none

### Needs re-triage

none

## Recent

- 2dc1d5d8e41374618ad601c9d09d52757000eebb Merge pull request #2 from charly-vibes/feat/fleet-pass-0.15.0 (2026-12-15T20:02:28Z)
- d4e66f3ea8a9acd4f1366e1f307d34234cf36d9c ci: drop the manual specodelic alias shim - ddl 0.15.0+ installs both names natively (cp same-file failed) (2026-12-15T19:57:21Z)
- ffcc897829fbcd4daf56299b281ab03989534304 chore: micro-pass - bajan 0.4.2, ddl 0.15.1 bootstrap, wai relocation symlink (2026-12-15T19:38:08Z)
- 1afc8536eac44afcf5f3ad96420befd710a8e70d chore(ddl): relocate tool state into .ddl/ (2026-12-15T18:49:16Z)
- 8b96500c8d62db1e48c8e9ec096868261670bee5 chore: fleet pass - ddl 0.15.0, verified bajan/kaya/podras releases, retire versions.ddl.toml, drop unverified escape (2026-12-15T18:49:15Z)
(195 more omitted)

## Health + confidence

Health: **amber** — basis: signals — owner: none — reason: orphan_commits: 12 commits in the 14-day window link no tracker id or open work-item path: 1afc8536eac44afcf5f3ad96420befd710a8e70d (chore(ddl): relocate tool state into .ddl/); 33fb453711efa7f162076184b365c9e27192d231 (ci: add shim-chain diagnostics + exec-mode guard to the provision step (openspec spawn follow-up)); 5e9578e8970fb018d3ff665693bb0c9846e2bb58 (chore: bump ddl pin to 0.14.3 (coordinated fleet bump, npm-bind wrapper fix)); 6b84d1c0e4d3abbac99e0aef709989678411b3ae (chore(corpus): add scenario bindings tables for specodelic 0.16.0 (pin bump follow-through)); 8b96500c8d62db1e48c8e9ec096868261670bee5 (chore: fleet pass - ddl 0.15.0, verified bajan/kaya/podras releases, retire versions.ddl.toml, drop unverified escape); 8d8d1de1737a4ea9246893bf3b1139e7565619ac (chore: declare the tool environment and convert CI to the lock (DDL-5f0m)); 934717fb9495ebfea061ffbe431d88bba0de780b (ci: drop the shim-chain diagnostics — the alias shim was the fix); ac931131547255ed9195a85d435d5be6c748b52b (fix(ci): create ~/.cargo-gates/bin before the lefthook install — the removed cargo-install step implicitly created it); bf6e88b53c25a7d013a0b0c337f9a1fcb0c12848 (ci: provide the specodelic alias shim — ddl installs it only as spk, the corpus gate spawns specodelic); d4e66f3ea8a9acd4f1366e1f307d34234cf36d9c (ci: drop the manual specodelic alias shim - ddl 0.15.0+ installs both names natively (cp same-file failed)); e5294498402456eb50f5cb9fe616039e7b649024 (chore(gates): arm EGRP gates via ddl init --gates (DDL-c0a9.11)); ffcc897829fbcd4daf56299b281ab03989534304 (chore: micro-pass - bajan 0.4.2, ddl 0.15.1 bootstrap, wai relocation symlink)
- signal: orphan commits — 12 commits in the 14-day window link no tracker id or open work-item path: 1afc8536eac44afcf5f3ad96420befd710a8e70d (chore(ddl): relocate tool state into .ddl/); 33fb453711efa7f162076184b365c9e27192d231 (ci: add shim-chain diagnostics + exec-mode guard to the provision step (openspec spawn follow-up)); 5e9578e8970fb018d3ff665693bb0c9846e2bb58 (chore: bump ddl pin to 0.14.3 (coordinated fleet bump, npm-bind wrapper fix)); 6b84d1c0e4d3abbac99e0aef709989678411b3ae (chore(corpus): add scenario bindings tables for specodelic 0.16.0 (pin bump follow-through)); 8b96500c8d62db1e48c8e9ec096868261670bee5 (chore: fleet pass - ddl 0.15.0, verified bajan/kaya/podras releases, retire versions.ddl.toml, drop unverified escape); 8d8d1de1737a4ea9246893bf3b1139e7565619ac (chore: declare the tool environment and convert CI to the lock (DDL-5f0m)); 934717fb9495ebfea061ffbe431d88bba0de780b (ci: drop the shim-chain diagnostics — the alias shim was the fix); ac931131547255ed9195a85d435d5be6c748b52b (fix(ci): create ~/.cargo-gates/bin before the lefthook install — the removed cargo-install step implicitly created it); bf6e88b53c25a7d013a0b0c337f9a1fcb0c12848 (ci: provide the specodelic alias shim — ddl installs it only as spk, the corpus gate spawns specodelic); d4e66f3ea8a9acd4f1366e1f307d34234cf36d9c (ci: drop the manual specodelic alias shim - ddl 0.15.0+ installs both names natively (cp same-file failed)); e5294498402456eb50f5cb9fe616039e7b649024 (chore(gates): arm EGRP gates via ddl init --gates (DDL-c0a9.11)); ffcc897829fbcd4daf56299b281ab03989534304 (chore: micro-pass - bajan 0.4.2, ddl 0.15.1 bootstrap, wai relocation symlink)

## Sources & freshness

| source | status | observed_at | staleness | detail |
| --- | --- | --- | --- | --- |
| beads | present | 2026-12-24T19:45:45Z | fresh | none |
| git | present | 2026-12-15T20:02:28Z | stale | none |
| openspec | present | 2026-12-15T14:52:58Z | fresh | none |
| whisper | present | 2026-11-27T17:47:02Z | stale | none |
| curation | present | 2026-11-18T21:12:09Z | stale | none |

Curation: updated_at 2026-11-18T21:12:09Z; confirmed_at none.

Freshness: generated_at 2026-12-24T19:46:04Z; per-source observed_at and staleness are listed above.
