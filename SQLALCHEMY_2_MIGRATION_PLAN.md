# SQLAlchemy 1.4 → 2.0 Migration Plan

## Status: Needs Human Review — Do NOT Auto-Merge

This document is the deliverable for Issue #6. After a thorough assessment of the
codebase, the migration from SQLAlchemy 1.4 to 2.0 is classified as **high blast
radius** and **must not be attempted as a single autonomous change**. This plan
describes the migration surface, risks, and a phased approach.

---

## 1. Current State

| Artifact | Pin | Notes |
|---|---|---|
| `pyproject.toml` | `sqlalchemy>=1.4, <2` | Hard upper cap blocks 2.0 |
| `superset-core/pyproject.toml` | `sqlalchemy>=1.4.0, <2.0` | Same cap in the core package |
| `requirements/base.txt` (compiled) | `sqlalchemy==1.4.54` | Resolved version |
| `flask-sqlalchemy` (compiled) | `2.5.1` | Does **not** support SA 2.0; needs ≥3.0 |

SQLAlchemy 1.4 is **end-of-life** — no further bug or security fixes will be released.

---

## 2. Migration Surface Assessment

### 2.1 Legacy Query API (`session.query()`)

This is the largest single category of breaking change. SA 2.0 deprecates the
legacy `Query` object in favour of `select()` statements.

| Location | `session.query()` call sites | Unique files |
|---|---|---|
| `superset/` (application) | **521** | **203** |
| `tests/` | **1 137** | **111** |
| **Total** | **1 658** | **314** |

Each call site must be rewritten to use `db.session.execute(select(...))` with
the new 2.0-style result API.

### 2.2 Declarative Base Imports

`from sqlalchemy.ext.declarative import declarative_base` is removed in SA 2.0
(moved to `sqlalchemy.orm`).

- **97 import statements** across `superset/` (mostly in migration files)
- **188 total references** to `declarative_base` / `as_declarative`

### 2.3 Connectionless / Implicit Execution

`engine.execute()` and bare `connection.execute()` with string SQL are removed in
SA 2.0.

- **54 call sites** in `superset/` application code
- **56 `execute()` calls** in `superset/migrations/`

### 2.4 Flask-SQLAlchemy Upgrade

`flask-sqlalchemy==2.5.1` is incompatible with SA 2.0. Upgrading to 3.x introduces
its own breaking changes:

- `db.session` behaviour changes (scoped session configuration)
- `Model.query` property removed (not heavily used here, but worth verifying)
- Initialization API changes (`SQLAlchemy(app)` vs factory pattern)

### 2.5 Third-Party SQLAlchemy Dialects

`pyproject.toml` lists **20+ optional SQLAlchemy dialect packages** (BigQuery,
Databricks, DuckDB, Druid, Hana, Redshift, etc.). Each must be verified for SA 2.0
compatibility before the cap is lifted. An incompatible dialect would break that
database connector entirely.

### 2.6 Other Ecosystem Dependencies

- `marshmallow-sqlalchemy==1.4.0` — needs verification for SA 2.0
- `sqlalchemy-utils==0.42.0` — needs ≥0.41 for SA 2.0
- `shillelagh` — uses SQLAlchemy internally

---

## 3. Risk Assessment

| Risk | Severity | Rationale |
|---|---|---|
| Silent behaviour changes in ORM semantics | **Critical** | Autobegin, identity map, lazy loading defaults all change in 2.0. Bugs may not surface until production. |
| Dialect incompatibilities | **High** | 20+ optional database drivers; any one could break. |
| Migration file breakage | **High** | Alembic migrations use `declarative_base` and raw `execute()`; breaking these blocks schema upgrades for deployed instances. |
| Flask-SQLAlchemy 3.x breaking changes | **High** | Cascading upgrade with its own migration surface. |
| Test suite churn | **High** | 1 137 test call sites need updates; risk of masking real regressions during migration. |

**Conclusion:** A single-PR bump is infeasible and dangerous. This requires a
multi-phase, human-supervised migration.

---

## 4. Recommended Migration Phases

### Phase 0: Enable SA 2.0 Deprecation Warnings (Low Risk)

Set `SQLALCHEMY_WARN_20=1` in the test/dev environment. This causes SA 1.4 to
emit `DeprecationWarning` for every pattern that will break in 2.0, giving a
machine-readable list of every call site that needs attention.

**Effort:** ~1 day. **Risk:** None (no code changes).

### Phase 1: Migrate Declarative Imports (Low Risk)

Replace `from sqlalchemy.ext.declarative import declarative_base` with
`from sqlalchemy.orm import declarative_base` across all files. This import
location is supported in both SA 1.4.14+ and 2.0, so it is backwards-compatible.

**Effort:** ~1–2 days. **Risk:** Low — mechanical find-and-replace.

### Phase 2: Migrate `session.query()` → `select()` (High Effort)

Rewrite all 521 application call sites and 1 137 test call sites from the legacy
`session.query(Model).filter(...)` pattern to `select(Model).where(...)`. This is
the bulk of the work and should be done **module by module** with tests passing at
each step.

**Effort:** 2–4 weeks. **Risk:** Medium — semantic changes possible.

### Phase 3: Migrate `engine.execute()` / Connectionless Execution

Replace bare `engine.execute()` and string SQL execution with the context-managed
`with engine.connect() as conn: conn.execute(text(...))` pattern.

**Effort:** ~3–5 days. **Risk:** Medium — transaction semantics change.

### Phase 4: Upgrade Flask-SQLAlchemy 2.x → 3.x

This is a coordinated upgrade that touches session configuration, app factory
initialization, and potentially the `db` object usage across the codebase.

**Effort:** ~1 week. **Risk:** High — must be done with SA 2.0 cap still in place
using SA 1.4 compatibility, then tested again after SA 2.0 is enabled.

### Phase 5: Verify Third-Party Dialect Compatibility

For each of the 20+ optional dialect packages, verify that a version exists which
supports SA 2.0. Update pins. Flag any dialect that lacks SA 2.0 support.

**Effort:** ~1 week. **Risk:** Medium — may require dropping or replacing dialects.

### Phase 6: Lift the `<2` Cap

After all previous phases are complete and the full test suite passes with
`SQLALCHEMY_WARN_20=1` showing zero warnings:

1. Update `pyproject.toml`: `sqlalchemy>=2.0, <2.1`
2. Update `superset-core/pyproject.toml` similarly
3. Re-compile `requirements/base.txt`
4. Run full CI + integration test suite

**Effort:** ~1–2 days. **Risk:** Low if previous phases are complete.

---

## 5. Estimated Total Effort

| Phase | Effort | Can Be Parallelized? |
|---|---|---|
| Phase 0 (warnings) | 1 day | — |
| Phase 1 (imports) | 1–2 days | Yes |
| Phase 2 (Query API) | 2–4 weeks | Module-by-module |
| Phase 3 (execute) | 3–5 days | Yes, with Phase 2 |
| Phase 4 (Flask-SA) | 1 week | After Phase 2 |
| Phase 5 (dialects) | 1 week | Yes |
| Phase 6 (cap lift) | 1–2 days | After all others |
| **Total** | **5–8 weeks** | |

---

## 6. Decision

This migration **should not be performed autonomously**. The correct action is to:

1. Assign a human engineer (or team) to own the migration.
2. Execute the phases above incrementally, with code review at each phase.
3. Run the full integration and E2E test suites between phases.
4. Coordinate with downstream dialect maintainers for Phase 5.

This document serves as the migration plan deliverable for Issue #6.
