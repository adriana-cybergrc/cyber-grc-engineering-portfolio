# CRISC-MAP-004 — Synthetic Occurrence Cardinality and Temporal Reconciliation

**Status:** Proposed — Review Required  
**Scope:** Synthetic SQLite `:memory:` fixture only  
**Repository branch:** `docs/crisc-baseline-r0-2-review`  
**Operational impact:** None  
**Migration implementation invoked:** No

## 1. Objective

Extend the MAP-003 synthetic reconciliation with two additional dimensions:

1. Multiple observations (`finding_occurrences`) associated with a stable finding identity.
2. Temporal behavior when observations arrive out of chronological order.

This document records model-level experiments only. It does not validate the repository migration implementation, runtime database, or production data.

## 2. Execution boundary

The experiment used Python `sqlite3.connect(":memory:")` and a deliberately limited synthetic schema containing:

- `finding_entities`
- `finding_occurrences`

Foreign-key enforcement was enabled. No repository source files, runtime database, persistent database, Git working tree, or Notion content were modified by the experiment.

## 3. Synthetic fixture

Two distinct identities shared the same `control_id` and `finding_type`:

| finding_key | control_id | finding_type | source_type | source_record_id |
|---|---|---|---|---|
| fk-A | CTRL-01 | MISSING_EVIDENCE | EVIDENCE | EV-100 |
| fk-B | CTRL-01 | MISSING_EVIDENCE | TASK | TASK-200 |

Five occurrences were inserted:

| occurrence_id | finding_key | observed_at |
|---|---|---|
| occ-A1 | fk-A | 2026-11-01T10:00:00+00:00 |
| occ-A2 | fk-A | 2026-11-03T10:00:00+00:00 |
| occ-A3 | fk-A | 2026-11-05T10:00:00+00:00 |
| occ-B1 | fk-B | 2026-11-02T09:00:00+00:00 |
| occ-B2 | fk-B | 2026-11-04T09:00:00+00:00 |

## 4. Results

| Check | Result |
|---|---:|
| Synthetic finding entities | 2 |
| Synthetic occurrences | 5 |
| Occurrences linked to fk-A | 3 |
| Occurrences linked to fk-B | 2 |
| Distinct identities sharing control/type | 2 |
| Orphan occurrences | 0 |
| SQLite integrity_check | `ok` |
| Foreign-key violations | 0 |
| Historical occurrence timestamps unchanged by read-back | Yes |

The fixture demonstrates that the schema subset can represent multiple occurrences for each identity while retaining two distinct findings that share the same control/type pair.

This is a property of the synthetic schema and fixture. It is not evidence that the migration code correctly transfers all occurrences or preserves their identifiers and timestamps.

## 5. Temporal counterexample

A backdated observation was evaluated against a stored `last_seen_at`:

- Stored `last_seen_at`: `2026-11-05T10:00:00+00:00`
- Incoming `observed_at`: `2026-11-03T12:00:00+00:00`
- Direct assignment result: `2026-11-03T12:00:00+00:00` — temporal regression.
- Candidate monotonic result using the later instant: `2026-11-05T10:00:00+00:00`.

Three synthetic cases were also evaluated:

| Incoming observation | Candidate first_seen | Candidate last_seen | Direct last_seen assignment monotonic? |
|---|---|---|---|
| Earlier than first and last | incoming minimum | stored maximum | No |
| Between first and last | stored minimum | stored maximum | No |
| Later than last | stored minimum | incoming maximum | Yes |

The candidate policy is:

- `first_seen_at = min(existing_first_seen_at, incoming_observed_at)`
- `last_seen_at = max(existing_last_seen_at, incoming_observed_at)`

This is a policy candidate, not an approved code change. Comparisons must use parsed, timezone-normalized instants; lexical comparison of ISO strings is only safe under a consistent normalized representation. The experiment used UTC timestamps with the same offset.

## 6. Interpretation and limitations

1. Multiple occurrences can be represented without collapsing distinct identities in this fixture.
2. Direct assignment of a backdated observation to `last_seen_at` can regress the field.
3. A min/max temporal policy is a plausible invariant for first/last observation timestamps, but its semantics require explicit approval.
4. Historical occurrence timestamps were read back unchanged in the synthetic fixture; no migration or transformation was executed.
5. The test did not cover the full production schema, migration implementation, event reconstruction, rollback, sequence preservation, external objects, or runtime rows.
6. No claim is made about operational readiness or production suitability.

## 7. Follow-up work

- Verify the exact `finding_occurrences` DDL and migration path in the current implementation before designing implementation-level assertions.
- Define and approve temporal semantics, including timezone normalization, invalid timestamps, equal instants, and late-arriving observations.
- Design an independent source-to-target oracle for occurrence counts, identity links, timestamp values, and snapshots.
- Only after the synthetic contract is stable, request explicit authorization for tests of the actual migration implementation on a disposable database.
- Keep operational database changes and source-code changes out of scope until the reproducibility and readiness gates are met and separately authorized.

## 8. Evidence classification

**Executed:** Synthetic SQLite in-memory schema-subset experiment; 2 entities, 5 occurrences; integrity and FK checks; temporal policy counterexamples.

**Not executed:** Repository migration code, runtime database access, operational migration, source-code changes, Git PR/merge, or Notion updates.
