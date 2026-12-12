# Project status brief

## Purpose / current state

none

## Focus

none

## In flight

- wild-cyn — Adopt kaya: research record as the single source of truth (status: open; priority: 1; age: 17d)
- wild-cyn.5 — kaya record gates: hooks, CI parity, record-lag (status: open; priority: 1; age: 17d)
- wild-cyn.6 — kaya publication: generated dossier in docs + link check (status: open; priority: 1; age: 17d; blocked by: wild-cyn.5)
- wild-cyn.7 — kaya SSOT cutover: versions.ddl.toml pin + duplicate-doc retirement (status: open; priority: 1; age: 17d; blocked by: wild-cyn.6)
- wild-dr2 — Implement Hegel property tests (status: open; priority: 1; age: 26d)
- wild-6fe — Option A follow-up: typed-receiver facts as extraction inputs (status: open; priority: 2; age: 15d)
- wild-c41 — Authoring-cost study for contract authoring/maintenance (status: open; priority: 2; age: 31d)
- wild-ee4 — tmpfs near-full: /tmp at 18G/25.4G quota after compile-oracle run - Errno 122 risk for next heavy cargo/pytest run (status: open; priority: 2; age: 31d)
- wild-xgd — ddl: bundle verify + base-contract cache + shadow verdict rendering in upgrade (status: in_progress; priority: 2; age: 59d)
- wild-qe4 — stale wild shim on PATH: bare 'wild' resolves to deleted /tmp/wild-pre; release scripts need WILD_BIN override (status: open; priority: 3; age: 15d)
- wild-77c — release: bump Node-20 actions to Node-24-compatible versions (checkout@v6, download-artifact@v7) - deprecation warnings in release runs (status: open; priority: 4; age: 15d)

## Blocked / waiting

- wild-cyn.6 — kaya publication: generated dossier in docs + link check (status: open; priority: 1; age: 17d; blocked by: wild-cyn.5)
- wild-cyn.7 — kaya SSOT cutover: versions.ddl.toml pin + duplicate-doc retirement (status: open; priority: 1; age: 17d; blocked by: wild-cyn.6)

## Next / ready

- wild-cyn — Adopt kaya: research record as the single source of truth (status: open; priority: 1; age: 17d)
- wild-cyn.5 — kaya record gates: hooks, CI parity, record-lag (status: open; priority: 1; age: 17d)
- wild-dr2 — Implement Hegel property tests (status: open; priority: 1; age: 26d)
- wild-6fe — Option A follow-up: typed-receiver facts as extraction inputs (status: open; priority: 2; age: 15d)
- wild-c41 — Authoring-cost study for contract authoring/maintenance (status: open; priority: 2; age: 31d)
(3 more omitted)

## Parked

none

### Needs re-triage

none

## Recent

- 4c4914c2ab730cc338f1c0fbfb1a69cdb17a6a54 fix(release): gh release attach matches the bundle's hyphen filename — wild_\${VERSION}-contract-bundle.tar.gz never matched the script's wild-<version>-... asset; surfaced by ddl's v0.12.0 port hitting the same mismatch (ddl run 46720400304, DDL-eki4) (2026-12-01T20:17:04Z)
- cc360b790fe12076a91e4a6e51b2a96e0481f177 beads: record wild-twd ddl-side landing (PR #122, branch dfc490e) (2026-12-01T14:55:13Z)
- 315685a26828c9426839be0e99272940fe90888e style: fix remaining clippy warnings (2026-11-28T00:09:39Z)
- c6271293b72dab6d1fe7a1362d8ee9711ffbc309 style: rustfmt reflows from finished sessions + cv assessment docs (2026-11-28T00:02:30Z)
- dc0353e4159457649ece34f2a924d38359fb9d26 docs(pipeline): quality ledger and gate-fix record for widen run (2026-11-27T23:32:24Z)
(195 more omitted)

## Health + confidence

Health: **amber** — basis: signals — owner: none — reason: orphan_commits: 3 commits in the 14-day window link no tracker id or open work-item path: 315685a26828c9426839be0e99272940fe90888e (style: fix remaining clippy warnings); 4c4914c2ab730cc338f1c0fbfb1a69cdb17a6a54 (fix(release): gh release attach matches the bundle's hyphen filename — wild_\${VERSION}-contract-bundle.tar.gz never matched the script's wild-<version>-... asset; surfaced by ddl's v0.12.0 port hitting the same mismatch (ddl run 46720400304, DDL-eki4)); c6271293b72dab6d1fe7a1362d8ee9711ffbc309 (style: rustfmt reflows from finished sessions + cv assessment docs)
- signal: orphan commits — 3 commits in the 14-day window link no tracker id or open work-item path: 315685a26828c9426839be0e99272940fe90888e (style: fix remaining clippy warnings); 4c4914c2ab730cc338f1c0fbfb1a69cdb17a6a54 (fix(release): gh release attach matches the bundle's hyphen filename — wild_\${VERSION}-contract-bundle.tar.gz never matched the script's wild-<version>-... asset; surfaced by ddl's v0.12.0 port hitting the same mismatch (ddl run 46720400304, DDL-eki4)); c6271293b72dab6d1fe7a1362d8ee9711ffbc309 (style: rustfmt reflows from finished sessions + cv assessment docs)

## Sources & freshness

| source | status | observed_at | staleness | detail |
| --- | --- | --- | --- | --- |
| beads | present | 2026-12-01T14:54:37Z | stale | none |
| git | present | 2026-12-01T20:17:04Z | stale | none |
| openspec | present | 2026-11-27T23:21:19Z | stale | none |
| whisper | present | 2026-11-27T17:47:02Z | stale | none |
| curation | present | 2026-11-18T21:12:09Z | stale | none |

Curation: updated_at 2026-11-18T21:12:09Z; confirmed_at none.

Freshness: generated_at 2026-12-12T14:23:25Z; per-source observed_at and staleness are listed above.
