# SQLAlchemy 1.4 → 2.0 Migration Plan

## Status: Needs Human Review

This document is the migration assessment for **Issue #12** — migrating from
end-of-life SQLAlchemy 1.4.54 to SQLAlchemy 2.0.

**Conclusion: This migration cannot be safely executed as an automated,
single-PR change.** The blast radius is too large. Below is a phased migration
plan for human-led execution.

---

## 1. Current State

| Artifact | Pin |
|---|---|
| `requirements/base.txt` | `sqlalchemy==1.4.54` |
| `pyproject.toml` | `SQLAlchemy>=1.4, <2` |
| `flask-sqlalchemy` | `==2.5.1` (does **not** support SA 2.0) |
| `marshmallow-sqlalchemy` | `==1.4.0` |
| `sqlalchemy-utils` | `==0.42.0` |

---

## 2. Migration Surface Assessment

### 2.1 Legacy Query API (`session.query()`)

This is the single largest migration item. SQLAlchemy 2.0 removes the legacy
`Query` API in favor of `select()` statements.

| Location | Files | Occurrences |
|---|---|---|
| `superset/daos/` | 16 | 112 |
| `superset/commands/` | — | 57 |
| `superset/views/` | — | 33 |
| `superset/security/` | — | 28 |
| `superset/mcp_service/` | — | 14 |
| `superset/models/` | — | 10 |
| `superset/examples/` | — | 10 |
| `superset/migrations/` | 93+ files | 191 |
| Other `superset/` modules | — | ~66 |
| **Total `superset/`** | **204 files** | **521** |
| `tests/` | 111 files | 1,137 |
| **Grand total** | **315 files** | **1,658** |

Each `session.query(Model).filter(...)` must become
`session.execute(select(Model).where(...)).scalars()` (or equivalent), often
requiring changes to how results are consumed (`.all()`, `.first()`, iteration).

### 2.2 `declarative_base` Import Relocation

In SA 2.0, `declarative_base` moves from `sqlalchemy.ext.declarative` to
`sqlalchemy.orm` (or is replaced by `DeclarativeBase` class-based syntax).

- **97 imports** of `from sqlalchemy.ext.declarative` across the codebase
- 3 non-migration files: `superset/connectors/sqla/models.py`,
  `superset/connectors/sqla/utils.py`, `superset/models/helpers.py`
- ~94 in migration files (these are frozen and should not be changed)

### 2.3 `engine.execute()` / `connection.execute()` Removal

`engine.execute()` is removed in SA 2.0; all execution must go through
`connection.execute()` or `session.execute()`.

- **12 `engine.execute()` calls** in application code (cli, db_engine_specs,
  utils, initialization)
- **42 `connection.execute()` calls** (some may need signature updates to use
  `text()` wrappers)

### 2.4 Column / Relationship Definitions

SA 2.0 introduces `mapped_column()` and `Mapped[]` type annotations as the
recommended ORM pattern. The codebase has:

- **2,061 usages** of `Column()`, `relationship()`, `backref`
- **0 usages** of `mapped_column`, `DeclarativeBase`, or `MappedAsDataclass`
- 17 model files in `superset/models/`

While the legacy `Column()` syntax still works in SA 2.0 with the
compatibility layer, full type-safety benefits require migrating to
`mapped_column()`.

### 2.5 Flask-SQLAlchemy Dependency

`flask-sqlalchemy==2.5.1` does **not** support SQLAlchemy 2.0. This requires:
- Bumping to `flask-sqlalchemy>=3.0` (which itself has breaking changes)
- `BaseQuery` import from `flask_sqlalchemy` (used in 2 filter files) is
  removed in Flask-SQLAlchemy 3.x
- `db.session` behavior changes (scoped session handling)

### 2.6 Other Ecosystem Dependencies

| Package | Current | SA 2.0 Compatible? | Notes |
|---|---|---|---|
| `marshmallow-sqlalchemy==1.4.0` | 1.4.0 | Needs ≥1.1.0 (likely OK) | Test |
| `sqlalchemy-utils==0.42.0` | 0.42.0 | Partial; check release notes | May need bump |
| `alembic` (via flask-migrate) | (transitive) | Yes, alembic 1.10+ | Should be fine |
| DB-specific SQLAlchemy dialects | Various | Varies | Each must be tested |

---

## 3. Risk Assessment

| Factor | Risk Level | Detail |
|---|---|---|
| Code change volume | **Critical** | 1,658 query-API call sites across 315 files |
| Dependency chain | **High** | flask-sqlalchemy 2→3 has its own breaking API |
| Migration files | **Medium** | 191 usages in migrations; these are frozen snapshots but may run during upgrades |
| DB dialect compatibility | **High** | 20+ dialect packages; each needs SA 2.0 compat verification |
| Runtime behavior changes | **High** | Autobegin semantics, connection management, lazy loading defaults |
| Test suite coverage | **Medium** | 1,137 test usages must be updated in lockstep |

**Overall risk: Very High.** This is not a version bump — it is a
foundational ORM rewrite.

---

## 4. Recommended Phased Migration Plan

### Phase 0: Enable SA 2.0 Deprecation Warnings (Low Risk)

Keep SA 1.4 but enable the 2.0 forward-compatibility flags to surface all
deprecated patterns at runtime:

```python
# In superset config or engine creation:
engine = create_engine(url, future=True)  # Enables 2.0-style Engine
Session = sessionmaker(bind=engine, future=True)  # Enables 2.0-style Session
```

Add `SQLALCHEMY_WARN_20=1` to CI environment to surface deprecation warnings
as errors in test runs. This identifies exactly which code paths need changes
without breaking production.

**Deliverable:** CI job that runs tests with `SQLALCHEMY_WARN_20=1` and
catalogues all warnings.

### Phase 1: Eliminate `engine.execute()` (12 Call Sites, Low Risk)

Replace `engine.execute(stmt)` with `with engine.connect() as conn: conn.execute(text(stmt))`.

This is backward-compatible with SA 1.4 and forward-compatible with 2.0.

**Files:** `superset/cli/test_db.py`, `superset/initialization/__init__.py`,
`superset/db_engine_specs/{doris,impala,hive,databricks}.py`,
`superset/utils/mock_data.py`

### Phase 2: Wrap Raw SQL Strings in `text()` (~42 Sites, Low Risk)

Ensure all `connection.execute("SELECT ...")` calls use
`connection.execute(text("SELECT ..."))`. This is required in SA 2.0 and
is already best practice in 1.4.

### Phase 3: Relocate `declarative_base` Imports (3 Non-Migration Files)

Change `from sqlalchemy.ext.declarative import declarative_base` to
`from sqlalchemy.orm import declarative_base` in the 3 non-migration
application files. This import location works in both SA 1.4.14+ and 2.0.

**Do not modify migration files** — they are frozen historical snapshots.

### Phase 4: Migrate `session.query()` → `select()` (Largest Phase)

This is the bulk of the work. Recommended sub-phases by module:

1. **`superset/daos/`** (112 occurrences, 16 files) — Start here; DAOs are
   the primary data-access layer
2. **`superset/commands/`** (57 occurrences)
3. **`superset/views/`** (33 occurrences)
4. **`superset/security/`** (28 occurrences)
5. **`superset/models/`** (10 occurrences)
6. **Remaining modules** (~66 occurrences)
7. **`tests/`** (1,137 occurrences, 111 files) — Update in lockstep with
   each module above

Each sub-phase should be a separate PR with its own test verification.

### Phase 5: Bump Flask-SQLAlchemy 2.x → 3.x

- Replace `BaseQuery` imports with SA 2.0 `select()` patterns
- Update `db.session` usage per Flask-SQLAlchemy 3.x API
- Test scoped session behavior changes

### Phase 6: Bump `pyproject.toml` and `requirements/base.txt`

Once all code is forward-compatible:

```
# pyproject.toml
"sqlalchemy>=2.0, <2.1"

# requirements/base.txt
sqlalchemy==2.0.x  # latest 2.0 patch
flask-sqlalchemy==3.1.x
```

### Phase 7: Adopt New ORM Patterns (Optional, Long-Term)

Migrate `Column()` → `mapped_column()` and `declarative_base()` →
`DeclarativeBase` class for full type-safety. This is optional since the
legacy syntax still works in SA 2.0 via compatibility shims.

---

## 5. Why This Cannot Be a Single Automated PR

1. **1,658 query-API rewrites** require semantic understanding of each query's
   result consumption pattern (`.all()`, `.first()`, `.one()`, iteration,
   scalar access). Mechanical find-and-replace will introduce subtle bugs.

2. **Flask-SQLAlchemy 2→3 migration** is a separate breaking change that must
   be coordinated with — but not conflated with — the SA 1.4→2.0 migration.

3. **20+ database dialect packages** must each be verified for SA 2.0
   compatibility. Some may not yet support SA 2.0.

4. **Runtime behavior changes** (autobegin, lazy loading defaults, connection
   pooling) can cause subtle production bugs that only surface under load or
   specific query patterns.

5. **Migration files** contain frozen SA 1.4 patterns. These should not be
   modified but must be tested to ensure they still execute correctly under
   SA 2.0's compatibility layer.

---

## 6. Estimated Effort

| Phase | Effort | Risk |
|---|---|---|
| Phase 0: Deprecation warnings | 1-2 days | Low |
| Phase 1: `engine.execute()` | 1 day | Low |
| Phase 2: `text()` wrappers | 1-2 days | Low |
| Phase 3: Import relocation | < 1 day | Low |
| Phase 4: Query API migration | 2-4 weeks | High |
| Phase 5: Flask-SQLAlchemy bump | 3-5 days | High |
| Phase 6: Version bump | 1 day | Medium |
| Phase 7: New ORM patterns | Optional / ongoing | Low |
| **Total** | **4-6 weeks** | **High** |

---

## 7. References

- [SQLAlchemy 2.0 Migration Guide](https://docs.sqlalchemy.org/en/20/changelog/migration_20.html)
- [What's New in SQLAlchemy 2.0](https://docs.sqlalchemy.org/en/20/changelog/whatsnew_20.html)
- [Flask-SQLAlchemy 3.0 Migration](https://flask-sqlalchemy.readthedocs.io/en/stable/changes/#version-3-0-0)
- [SQLAlchemy 1.4 EOL Notice](https://www.sqlalchemy.org/blog/2024/03/04/sqlalchemy-2.0.28-released/)
