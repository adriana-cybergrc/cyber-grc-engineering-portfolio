# CRISC-MAP-003 — Synthetic Remediation Reconciliation R0.1

**Status:** Proposed — Review Required  
**Evidence class:** Synthetic, disposable SQLite `:memory:` fixture  
**Repository baseline:** `main` source reviewed statically; no runtime database accessed  
**Scope:** Cardinality and referential-integrity behavior across the legacy remediation model and the granular finding lifecycle model  
**Non-scope:** Production data reconciliation, code changes, schema migration, state-machine approval, Git merge, or Notion publication

## 1. Purpose

This document records a bounded synthetic experiment designed to test whether records keyed by the legacy composite key `(control_id, finding_type)` can be mapped unambiguously to granular findings identified by `finding_key`.

The experiment also checks whether historical records can be preserved when a current-state record is absent, and whether the disposable fixture itself satisfies SQLite integrity checks.

## 2. Source structures examined

Static source review identified two different models:

- **Granular lifecycle:** `finding_entities`, `finding_occurrences`, `remediation_cases`, and `remediation_events`. A finding identity includes `control_id`, `finding_type`, `source_type`, and `source_record_id`. A remediation case is uniquely associated with a `finding_key`.
- **Legacy remediation:** `remediation_records` and `remediation_history`. Current state is keyed by `(control_id, finding_type)`; the history table records successive writes using that same pair.

The legacy key is therefore less granular than the lifecycle identity. This is a schema-level observation; it does not establish that real operational records are conflated.

## 3. Synthetic fixture

A fresh SQLite in-memory database was created for this experiment. The fixture used a schema subset matching the relevant columns, constraints, and relationships identified in the source review. No repository database, runtime database, local project file, or persistent database file was opened or changed.

Synthetic lifecycle entities:

| finding_key | control_id | finding_type | source_type | source_record_id |
|---|---|---|---|---|
| fk-A | CTRL-01 | MISSING_EVIDENCE | EVIDENCE | EV-100 |
| fk-B | CTRL-01 | MISSING_EVIDENCE | TASK | TASK-200 |
| fk-C | CTRL-02 | EXPIRED_EVIDENCE | EVIDENCE | EV-300 |

Synthetic lifecycle cases:

| case | finding_key | case_status | verification_result |
|---|---|---|---|
| case-A | fk-A | RESOLVED | PASS |
| case-B | fk-B | REOPENED | PENDING |
| case-C | fk-C | PENDING_VALIDATION | PENDING |

The legacy current-state fixture included three records: one for `CTRL-01 / MISSING_EVIDENCE`, one for `CTRL-02 / EXPIRED_EVIDENCE`, and one for `CTRL-03 / MISSING_EVIDENCE`. The legacy history fixture included four events, including two events for the ambiguous CTRL-01 key and one event for an unknown CTRL-99 key.

All values, identifiers, timestamps, and evidence references in this fixture are invented test data.

## 4. Results

### 4.1 Fixture cardinality

| Table | Synthetic rows |
|---|---:|
| finding_entities | 3 |
| remediation_cases | 3 |
| remediation_events | 5 |
| remediation_records | 3 |
| remediation_history | 4 |

### 4.2 Ambiguous mapping

The granular model contains two findings with the same legacy key:

`(CTRL-01, MISSING_EVIDENCE)`

Their identities differ by source:

- `fk-A`: `EVIDENCE / EV-100`
- `fk-B`: `TASK / TASK-200`

The corresponding legacy current-state row and both legacy history rows each have **two candidate granular findings**. No deterministic one-to-one mapping can be established from the legacy key alone.

**Result:** ambiguity reproduced in the synthetic fixture.

### 4.3 Unmatched history

The synthetic history row `CTRL-99 / UNKNOWN_FINDING` had zero matching granular entities and no corresponding current-state legacy record.

**Result:** historical record without a current-state counterpart reproduced. It must remain preserved and classified as unmatched; it must not be dropped or assigned an invented finding identity.

### 4.4 Referential and database integrity

- `PRAGMA integrity_check`: `ok`
- `PRAGMA foreign_key_check`: zero violations

**Result:** PASS for the disposable fixture only.

## 5. Reconciliation classification

| Situation | Classification | Required handling |
|---|---|---|
| One legacy key matches exactly one granular identity | Candidate for conditional mapping | Verify source identity and temporal evidence before mapping |
| One legacy key matches multiple granular identities | Ambiguous / non-convertible automatically | Preserve legacy record; require independent provenance |
| Legacy history row has no granular candidate | Unmatched historical record | Preserve as legacy-only history; do not synthesize a case |
| Legacy current-state row has no granular candidate | Unmatched current state | Preserve and investigate; do not infer source identity |
| Legacy event label resembles a lifecycle state/event | Semantic equivalence unproven | Preserve original event type; use an explicit mapping rule only after approval |

## 6. State and event semantics

The experiment does not approve direct state conversion. In particular:

- Legacy `REOPENED` is assigned when a previous result changes to `PENDING`; granular `CASE_REOPENED` is generated when a finding reappears after its case was `RESOLVED`.
- Legacy `VALIDATION` does not by itself prove that a granular case is `RESOLVED`.
- `verification_result` (`PENDING`, `PASS`, `FAIL`) is a verification dimension, not a substitute for `case_status`.
- A legacy `VALIDATED` derived status requires `PASS`, an evidence reference, and a timezone-aware `validated_at`; this does not independently establish case closure or evidence integrity.

Accordingly, event names and state labels must be preserved as source facts. Any normalized interpretation must be stored separately and traceably.

## 7. Limitations

1. The fixture is a schema-level synthetic subset, not an execution of the repository's migration implementation.
2. No operational or production database was accessed.
3. No real-world cardinality, orphan rate, duplicate rate, or migration loss rate can be inferred.
4. The experiment did not test the full `finding_occurrences` temporal history, migration rollback, external objects, or every state transition.
5. The synthetic event rows validate referential integrity only; they do not establish that all event types are emitted by the current implementation.
6. No source code, schema, database, runtime artifact, or historical evidence was modified.

## 8. Decisions and pending work

**Recommended controls:**

- Do not infer `finding_key` from `(control_id, finding_type)`.
- Preserve unmatched and ambiguous legacy rows without destructive normalization.
- Keep source event type and source timestamps intact.
- Separate raw source values from any normalized lifecycle interpretation.
- Require independent provenance before resolving one-to-many mappings.

**Pending:**

- Review the proposed reconciliation classifications.
- Extend the synthetic fixture to repeated finding occurrences and additional temporal cases.
- Test the actual migration implementation against disposable inputs only, under a separately bounded test plan.
- Define and approve the semantic mapping policy before any migration behavior is changed.

## 9. Governance statement

This artifact is **Proposed — Review Required**. It records synthetic experimental evidence and static source interpretation only. It does not authorize code changes, runtime database access, migration execution against operational data, pull request creation, merge, or publication to Notion.
