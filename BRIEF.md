# Project status brief

## Purpose / current state

none

## Focus

none

## In flight

- wild-cyn — Adopt kaya: research record as the single source of truth (status: open; priority: 1; age: 20d)
- wild-cyn.5 — kaya record gates: hooks, CI parity, record-lag (status: open; priority: 1; age: 20d)
- wild-cyn.6 — kaya publication: generated dossier in docs + link check (status: open; priority: 1; age: 20d; blocked by: wild-cyn.5)
- wild-cyn.7 — kaya SSOT cutover: versions.ddl.toml pin + duplicate-doc retirement (status: open; priority: 1; age: 20d; blocked by: wild-cyn.6)
- wild-dr2 — Implement Hegel property tests (status: open; priority: 1; age: 29d)
- wild-6fe — Option A follow-up: typed-receiver facts as extraction inputs (status: open; priority: 2; age: 18d)
- wild-c41 — Authoring-cost study for contract authoring/maintenance (status: open; priority: 2; age: 34d)
- wild-ee4 — tmpfs near-full: /tmp at 18G/25.4G quota after compile-oracle run - Errno 122 risk for next heavy cargo/pytest run (status: open; priority: 2; age: 34d)
- wild-xgd — ddl: bundle verify + base-contract cache + shadow verdict rendering in upgrade (status: in_progress; priority: 2; age: 62d)
- wild-qe4 — stale wild shim on PATH: bare 'wild' resolves to deleted /tmp/wild-pre; release scripts need WILD_BIN override (status: open; priority: 3; age: 18d)
- wild-77c — release: bump Node-20 actions to Node-24-compatible versions (checkout@v6, download-artifact@v7) - deprecation warnings in release runs (status: open; priority: 4; age: 18d)

## Blocked / waiting

- wild-cyn.6 — kaya publication: generated dossier in docs + link check (status: open; priority: 1; age: 20d; blocked by: wild-cyn.5)
- wild-cyn.7 — kaya SSOT cutover: versions.ddl.toml pin + duplicate-doc retirement (status: open; priority: 1; age: 20d; blocked by: wild-cyn.6)

## Next / ready

- wild-cyn — Adopt kaya: research record as the single source of truth (status: open; priority: 1; age: 20d)
- wild-cyn.5 — kaya record gates: hooks, CI parity, record-lag (status: open; priority: 1; age: 20d)
- wild-dr2 — Implement Hegel property tests (status: open; priority: 1; age: 29d)
- wild-6fe — Option A follow-up: typed-receiver facts as extraction inputs (status: open; priority: 2; age: 18d)
- wild-c41 — Authoring-cost study for contract authoring/maintenance (status: open; priority: 2; age: 34d)
(3 more omitted)

## Parked

none

### Needs re-triage

none

## Recent

- 82bbb09bde241189bfb353f4e48ea143eb43f93d Merge pull request #1 from charly-vibes/feat/ddl-5f0m-env-rollout (2026-12-15T15:46:53Z)
- 934717fb9495ebfea061ffbe431d88bba0de780b ci: drop the shim-chain diagnostics — the alias shim was the fix (2026-12-15T15:42:21Z)
- bf6e88b53c25a7d013a0b0c337f9a1fcb0c12848 ci: provide the specodelic alias shim — ddl installs it only as spk, the corpus gate spawns specodelic (2026-12-15T15:37:19Z)
- 33fb453711efa7f162076184b365c9e27192d231 ci: add shim-chain diagnostics + exec-mode guard to the provision step (openspec spawn follow-up) (2026-12-15T15:31:33Z)
- 5e9578e8970fb018d3ff665693bb0c9846e2bb58 chore: bump ddl pin to 0.14.3 (coordinated fleet bump, npm-bind wrapper fix) (2026-12-15T15:23:37Z)
(195 more omitted)

## Health + confidence

Health: **amber** — basis: signals — owner: none — reason: orphan_commits: 10 commits in the 14-day window link no tracker id or open work-item path: 33fb453711efa7f162076184b365c9e27192d231 (ci: add shim-chain diagnostics + exec-mode guard to the provision step (openspec spawn follow-up)); 4c4914c2ab730cc338f1c0fbfb1a69cdb17a6a54 (fix(release): gh release attach matches the bundle's hyphen filename — wild_\${VERSION}-contract-bundle.tar.gz never matched the script's wild-<version>-... asset; surfaced by ddl's v0.12.0 port hitting the same mismatch (ddl run 46720400304, DDL-eki4)); 5e9578e8970fb018d3ff665693bb0c9846e2bb58 (chore: bump ddl pin to 0.14.3 (coordinated fleet bump, npm-bind wrapper fix)); 6b84d1c0e4d3abbac99e0aef709989678411b3ae (chore(corpus): add scenario bindings tables for specodelic 0.16.0 (pin bump follow-through)); 82bbb09bde241189bfb353f4e48ea143eb43f93d (Merge pull request #1 from charly-vibes/feat/ddl-5f0m-env-rollout); 8d8d1de1737a4ea9246893bf3b1139e7565619ac (chore: declare the tool environment and convert CI to the lock (DDL-5f0m)); 934717fb9495ebfea061ffbe431d88bba0de780b (ci: drop the shim-chain diagnostics — the alias shim was the fix); ac931131547255ed9195a85d435d5be6c748b52b (fix(ci): create ~/.cargo-gates/bin before the lefthook install — the removed cargo-install step implicitly created it); bf6e88b53c25a7d013a0b0c337f9a1fcb0c12848 (ci: provide the specodelic alias shim — ddl installs it only as spk, the corpus gate spawns specodelic); e5294498402456eb50f5cb9fe616039e7b649024 (chore(gates): arm EGRP gates via ddl init --gates (DDL-c0a9.11))
- signal: orphan commits — 10 commits in the 14-day window link no tracker id or open work-item path: 33fb453711efa7f162076184b365c9e27192d231 (ci: add shim-chain diagnostics + exec-mode guard to the provision step (openspec spawn follow-up)); 4c4914c2ab730cc338f1c0fbfb1a69cdb17a6a54 (fix(release): gh release attach matches the bundle's hyphen filename — wild_\${VERSION}-contract-bundle.tar.gz never matched the script's wild-<version>-... asset; surfaced by ddl's v0.12.0 port hitting the same mismatch (ddl run 46720400304, DDL-eki4)); 5e9578e8970fb018d3ff665693bb0c9846e2bb58 (chore: bump ddl pin to 0.14.3 (coordinated fleet bump, npm-bind wrapper fix)); 6b84d1c0e4d3abbac99e0aef709989678411b3ae (chore(corpus): add scenario bindings tables for specodelic 0.16.0 (pin bump follow-through)); 82bbb09bde241189bfb353f4e48ea143eb43f93d (Merge pull request #1 from charly-vibes/feat/ddl-5f0m-env-rollout); 8d8d1de1737a4ea9246893bf3b1139e7565619ac (chore: declare the tool environment and convert CI to the lock (DDL-5f0m)); 934717fb9495ebfea061ffbe431d88bba0de780b (ci: drop the shim-chain diagnostics — the alias shim was the fix); ac931131547255ed9195a85d435d5be6c748b52b (fix(ci): create ~/.cargo-gates/bin before the lefthook install — the removed cargo-install step implicitly created it); bf6e88b53c25a7d013a0b0c337f9a1fcb0c12848 (ci: provide the specodelic alias shim — ddl installs it only as spk, the corpus gate spawns specodelic); e5294498402456eb50f5cb9fe616039e7b649024 (chore(gates): arm EGRP gates via ddl init --gates (DDL-c0a9.11))

## Sources & freshness

| source | status | observed_at | staleness | detail |
| --- | --- | --- | --- | --- |
| beads | present | 2026-12-01T14:54:37Z | stale | none |
| git | present | 2026-12-15T15:46:53Z | fresh | none |
| openspec | present | 2026-12-15T14:52:58Z | fresh | none |
| whisper | present | 2026-11-27T17:47:02Z | stale | none |
| curation | present | 2026-11-18T21:12:09Z | stale | none |

Curation: updated_at 2026-11-18T21:12:09Z; confirmed_at none.

Freshness: generated_at 2026-12-15T18:48:24Z; per-source observed_at and staleness are listed above.
