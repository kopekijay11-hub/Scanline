# Freeze record addendum: freeze binding (audit F1/F2) and era artifacts (F3/F5)

Decision of record (operator completion job, 2026-12-21), following the 2026-12-20/21 end-to-end audit findings F1–F5. This addendum is a new freeze-record entry, not an edit to any existing record (`docs/freezes/level_proximity-*.md`, `docs/freezes/session_anomalies-*.md` are untouched), and no frozen param file is edited by it. All hashes below were recomputed from the files and freeze-commit bytes at write time and length-checked (64 hex).

## Finding F1 — level_proximity: post-freeze module-ID canonicalization changed raw bytes

Commit `75f78a27eba1e1f0d3dfd07486e2df601b49f6c9` ("SCAN-014: canonicalize module IDs and configuration", 2026-11-20) landed after all four level_proximity freezes and changed exactly one line in each frozen param file: `"module": "module_1"` → `"module": "level_proximity"`. Consequently the sha256 recorded at freeze time (freeze record for 1.0.0; batch manifests and ledger for 1.1.0/2.0.0/2.1.0) no longer equals the current raw file sha256, even though no parameter value changed.

| param_version | file | freeze commit | recorded sha256 (freeze-commit bytes) | current raw sha256 |
|---|---|---|---|---|
| 1.0.0 | `config/scanner_params.level_proximity.json` | `301aefb7ef3ffba5bf63d27d57acf507850f0be4` | `e6da10333947c007ae55ad6764dbc89fa1c448bd61ffbc3cdd84b436837a754c` | `1f921fa1e84a1a1f5c0d3ae9d67a454eb27715c9aa7fc606e4ad5956a4eb5f0a` |
| 1.1.0 | `config/scanner_params.level_proximity-1.1.0.json` | `6d1a6eebaf94edfc0c4bd685d0d0b98c145bf30a` | `53a99a5f426c95c7bb6a4577ed6988c45d7ebabe27aced22ed560d54e604b1d6` | `dc0a2315521c393c9b14392de838fdbd10c13665a9d9cd0a5403735ed46d022c` |
| 2.0.0 | `config/scanner_params.level_proximity-2.0.0.json` | `6ab2bc4f5416b92d4a582b1380197415729f9a2a` | `a11ff2b961d3b0212003187b28ace302826a3f69ad3223dbb3f2df03d4495445` | `247dcc38ab022d46091d39419549e69c235bc428cceb20349f868bd3e6eae37e` |
| 2.1.0 | `config/scanner_params.level_proximity-2.1.0.json` | `367c0b44d48bc703275cdf5505867d00e53abda8` | `1181255cfb1b9529211ec3df2c9dd725748c7079775d20fc2d288673b4e6c6fb` | `d18dfb5a7a8f12281a0a71a4628b449d255e33940af9e49d2c45802fb6f39e01` |

Parsed-diff proof (freeze-commit bytes vs current file, per file):

- `config/scanner_params.level_proximity.json` (freeze commit `301aefb7ef3ffba5bf63d27d57acf507850f0be4` → current): parsed diff keys = ['module'] only; `module` was `"module_1"` at freeze, is `"level_proximity"` now; every other key/value identical.
- `config/scanner_params.level_proximity-1.1.0.json` (freeze commit `6d1a6eebaf94edfc0c4bd685d0d0b98c145bf30a` → current): parsed diff keys = ['module'] only; `module` was `"module_1"` at freeze, is `"level_proximity"` now; every other key/value identical.
- `config/scanner_params.level_proximity-2.0.0.json` (freeze commit `6ab2bc4f5416b92d4a582b1380197415729f9a2a` → current): parsed diff keys = ['module'] only; `module` was `"module_1"` at freeze, is `"level_proximity"` now; every other key/value identical.
- `config/scanner_params.level_proximity-2.1.0.json` (freeze commit `367c0b44d48bc703275cdf5505867d00e53abda8` → current): parsed diff keys = ['module'] only; `module` was `"module_1"` at freeze, is `"level_proximity"` now; every other key/value identical.

### Binding rule from this addendum forward

Consumers bind to the **current raw bytes** listed in the right-hand column above. The recorded-at-freeze hashes remain the historical provenance of record and are reproduced exactly by the freeze-commit bytes in git; the freeze-commit → current parsed diff is proven above to be the single `module` key, so parameter values are unchanged from freeze. Any future byte change to a frozen param file requires a new addendum; it is never absorbed silently.

## Finding F2 — session_anomalies 1.1.0: the preserved runtime snapshot is the binding artifact

The 1.1.0 confirmatory batch (`records/scans/20261123T081126751440Z_852b86b3fcc1134079fa71923e07d342`) was run from a generated 33-symbol param file (`param_file=scan022_params_33.json` in its scanner manifest), not directly from the repo config file. The binding artifact for that batch is therefore its preserved raw snapshot:

- Batch binding (manifest `param_sha256`, ledger confirmatory line): `707a04904d4906c1e978a813874fce1fa760d9aa73f263544ae046d6db697113`
- Repo config freeze of record (`config/scanner_params.session_anomalies-1.1.0.json`, 39-symbol universe): `9ba0340dd5419f2c20f1f286074542192f6ae1f0467d8811131d1d84d65e556f`

The two differ only in `universe` (config 39 symbols vs snapshot 33; config-only: FEEDBEEF, HEATOIL, LEANHOGS, LIVEBEEF, LSGOIL, US2000; snapshot-only: none); every other key is identical (no other differences). This matches the freeze record (`docs/freezes/session_anomalies-1.1.0.md`): the params file retains the full 39-symbol cluster table, and the confirmatory pre-registration/scan uses the 33-symbol mechanical set. The ledger reserved line for 1.1.0 records the config hash (`9ba0340dd5419f2c20f1f286074542192f6ae1f0467d8811131d1d84d65e556f`) and the confirmatory line records the snapshot hash (`707a04904d4906c1e978a813874fce1fa760d9aa73f263544ae046d6db697113`) — both are correct for what they bind, and this addendum is the join between them.

## Unchanged bindings (recomputed at write time)

- `config/scanner_params.session_anomalies-1.0.0.json` raw sha256 `65e26e645c48c6f8a4f5f6b15be61bd2f8ca998d6ff5193f21fe3c94f7507b26` — identical to its freeze record and to the 1.0.0 batch manifests/ledger. No canonicalization commit ever touched this file.
- `config/calendars/session_anomalies.calendar.v1.json` raw sha256 `e98447ff3b2bcf74c2c614cf57f15839e698b623b236809b5773af5171d8e8f4` — as recorded in `reports/scan021/SCAN-021-calendar-fixtures.md`.
- `config/calendars/session_anomalies.calendar.v2.json` raw sha256 `d958a74296302612066a160d259de26bb6b8cbb29138594aad10c542eaffcea4` — as recorded in `docs/freezes/session_anomalies-1.1.0.md`. (“v1 untouched” in that record means byte-identical, verified here.)

## Era artifacts F3/F5 — historical, records unrewritten

These are documented here as era artifacts of the records as published. `records/` (ledger, catalog, batch manifests) is append-only provenance and is never rewritten to harmonize them.

- **F3 (schema era):** the published level_proximity 1.1.0 batch header lacks ['evidence_tier'] relative to the current closed header schema in `records/schemas/level_proximity.batch.json`. `evidence_tier` was introduced with contract v3 in params 2.0.0; the 1.1.0 batch is a contract-v2 artifact. Its event field sets are exact against the schema's closed event fields; only the header field set reflects its era.
- **F5a (ledger terminology era):** the session_anomalies 1.0.0 entry carries `status=confirmatory` in the ledger and catalog while its outcome text is a calibration breach (`calibration; breach: missing_session,stub_session (ceilings operative); inside: intra_session_gap,sunday_anomaly; Juneteenth set named`). The outcome text is the operative record; the status word is its era's vocabulary.
- **F5b (catalog generation era):** the session_anomalies 1.1.0 catalog line was written by a newer generator generation. Keys only it carries: ['batch_end_ts', 'batch_start_ts', 'events_sha256', 'manifest_sha256', 'scan_mode', 'status', 'validation_status']; keys the four earlier lines carry that it does not: ['batch_sha256', 'ledger_outcome', 'ledger_status', 'path', 'publication_manifest', 'window']. Cross-checks resolve through `scan_id`/dirname and `events_sha256` (see audit S4); no catalog line is rewritten.

## Unchanged

No frozen param file (`config/scanner_params.*.json`, `config/calendars/*.json`) is edited by this addendum or the job that produced it, no existing freeze record is edited, and nothing under `records/` is written. This addendum is a new freeze-record entry, not an edit to any original record.
