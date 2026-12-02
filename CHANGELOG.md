# Changelog

All notable changes to `diesel-clickhouse` will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and this project adheres to [Semantic Versioning](https://semver.org/).

The crate's major version tracks Diesel's third-party backend surface: a Diesel
3.x release should correspond to a `diesel-clickhouse` 3.x release.

## [Unreleased]

### Changed
- Requires Diesel 2.4 (`>=2.4, <2.5`) and diesel-async 0.10, up from Diesel 2.3 and diesel-async 0.9. Callers must move both in the same step.
- The query wrappers (`SettingsQuery`, `FormattedQuery`, `IntoOutfileQuery`, `LimitBy`, `LimitWithTies`, `WithQuery`, `QualifyQuery`, `WindowQuery`, `ClickHouseJoin` and the source wrappers such as `Final` and `Sample`) now implement Diesel 2.4's `RunQueryDslSupport` marker instead of `RunQueryDsl` directly. Diesel and diesel-async both derive their `RunQueryDsl` from it, so `.load(&mut conn).await` on a wrapper keeps working under diesel-async 0.10.
- The backend declares no batch `UPDATE` support and positional-only function arguments, Diesel 2.4's two new dialect options. ClickHouse row changes are `ALTER TABLE ... UPDATE` mutations, and its functions take no named arguments.

## [0.11.1] — 2026-10-03

### Fixed
- `in_list` now renders `(column IN ?)`, not `has(?, column)`. Before ClickHouse 26.6, `has` with a constant array compares each row against the whole array (O(rows × ids)); `IN` builds a hash set once. Pruning, binds, URI-budget spill and results are unchanged. With 3,000 UUIDs over 1.5M rows on 26.3: 1.5 s before, 0.09 s after.

## [0.11.0] — 2026-10-01

### Added
- `in_list(column, values)`: `column IN (values)` as one `Array` bind, rendered `has(?, column)`. Use it where `eq_any` does not compile. `eq_any` works only for Diesel's own types (`i16`, `i32`, `i64`, `f32`, `f64`, `bool`, `String`, `&str`). It fails for `UInt*`/`Int128`-style ClickHouse types (`u64: AsExpression<UInt64>` is not satisfied) and for `bind(..)` elements, because of Diesel's coherence rules. `Nullable<_>` columns are a compile error: array binds do not carry element nullability, so `None` would read as `0`. See the `in_list` docs and the cookbook.
- `Array<Uuid>` binds accept `Vec<String>` / `Vec<&str>` (canonical UUID text), like the scalar `Uuid` bind.

### Fixed
- Large binds no longer fail client-side with `invalid params: uri too long`. Server-side `param_*` values travel in the request URI, which the `http` crate caps at 64 KB. Each query now has a URI budget (default 32 KiB, `DEFAULT_MAX_PARAM_URI_BYTES`). Past it, binds move to the request body: `String` as a quoted literal, and arrays, numbers, decimals, dates and UUIDs as `CAST('<escaped text>' AS <declared type>)`. The server parses the same text the URI would carry, so values (including `UInt128`/`Int256`) and types are unchanged, and bad input is a parse error, never executed SQL. This covers one huge array bind and thousands of scalar binds (`eq_any`). Other types (`JSON`, `Map`, ...) stay parameters. Tune with `AsyncClickHouseConnection::with_max_param_uri_bytes` (`usize::MAX` restores the old behaviour). Named parameters are never inlined. Inlined values count against ClickHouse's `max_query_size` instead.

## [0.10.0] — 2026-06-06

## [0.10.0] — 2026-06-05

### Added
- Async connection support for Diesel-owned array binds in the Carson-critical shapes: `Vec<u64>`/`Array(UInt64)`, `Vec<String>`/`Array(String)`, and `Vec<f32>`/`Array(Float32)`, covered by live ClickHouse tests for membership filters, parallel-array `arrayExists`, and vector scoring.
- Targeted ClickHouse helpers for common Carson raw SQL patterns: `position_case_insensitive`, `length_utf8`, `left_utf8`, `null_if`, and typed `alias_ref::<ST>(...)` for validated `ORDER BY`/`GROUP BY` alias references.
- `InsertBatchOptions` and `AsyncClickHouseConnection::insert_batch_with_options(...)` for RowBinary insert send/end timeouts and per-insert settings, with table identifier validation.
- `array_exists2(lambda2(...), left, right)` for ClickHouse `arrayExists` predicates over two parallel arrays while keeping both arrays as Diesel expressions/binds.
- Richer `to_sql_with_metadata` output: positional bind ClickHouse types plus named HTTP parameter type/occurrence summaries.
- Cookbook/usage bootstrap recipe for creating a database with the direct `clickhouse` client before constructing a database-scoped `AsyncClickHouseConnection`.
- `vector_dot_product_f32(left, right)` for Diesel-owned `Array(Float32)` vector scoring without hand-assembling `arrayMap`/`arraySum` SQL.
- `cosine_similarity_f32_with_query_norm(left, right, query_norm)` for Diesel-owned `Array(Float32)` cosine scoring with a caller-computed query norm.
- `AsyncClickHouseConnection::load_clickhouse_rows(...)`, a migration bridge that keeps Diesel-owned binds while decoding results into existing `#[derive(clickhouse::Row, serde::Deserialize)]` structs via RowBinary.
- `named_param::<ST, _>("name", value)` / `ch_param(...)` for reusable ClickHouse `{name:Type}` HTTP parameters bound through Diesel and de-duplicated during async execution.

### Fixed
- Added placeholder-mismatch tests for `AsyncClickHouseConnection` bind parameterization, covering both extra rendered placeholders and unused collected binds.
- Added live coverage for raw SQL literal binds with repeated values and literal/comment `?` characters, plus `when(...)` optional predicates followed by a later `LIMIT` bind.
- `insert_batch`/`insert_batch_with_options` now correctly handle database-qualified table names by escaping each identifier segment before using the `clickhouse` client's unescaped insert path.
- Reserved the async connection's internal HTTP-parameter prefix so generated positional-bind parameters cannot collide with user-visible `named_param(...)` or raw `{name:Type}` parameters.

### Documentation
- Clarified async bind ownership, array bind usage, `with_client(...)`, pooling trade-offs, connection-level settings versus SQL `SETTINGS`, Diesel `allow_tables_to_appear_in_same_query!(...)`, and downstream migration steps in the usage/design docs and feature matrix.
- Added live-generated cookbook recipes for migrating from `to_sql` + external binds, repeated named search parameters, async array parameters, vector scoring, cosine similarity, and named struct result mapping.

## [0.9.0] — 2026-06-04

### Added
- `when(enabled, predicate)` for optional filters. The ClickHouse backend does not support boxed queries (`.into_boxed()`), so the usual "conditionally add `.filter(...)`" pattern is unavailable; `when` fills the gap by rendering the predicate when `enabled` and the always-true constant `1` (binding nothing) when not. It replaces the `(? = '' OR col = ?)` sentinel workaround — the value is referenced once and the predicate stays fully typed.
- `bind(value)` for binding a Rust value against a ClickHouse-only column type, such as the unsigned integers (`UInt8`..`UInt128`) and `Int8`/`Int128`. Diesel cannot implement `AsExpression` for primitives like `u64` against these SQL types — its blanket `AsExpression` impl makes a hand-written one a coherence conflict (E0119) in every crate, including this one — so `column.gt(after_id)` does not compile. `column.gt(bind(after_id))` does: it wraps the value in an expression of the inferred SQL type and renders it as a real `?` bind parameter, replacing the untyped `sql::<UInt64>("?")` escape hatch.

## [0.8.0] — 2026-06-04

### Added
- Cookbook guide (`docs/COOKBOOK.md`, `docs::cookbook` on docs.rs) of copyable raw-SQL-to-Diesel recipes. It is generated by `examples/cookbook.rs` (`just cookbook`), which runs each recipe's raw SQL and Diesel form against a live server and asserts they return identical rows — so the recipes are verified, not just illustrative.
- `count()` aggregate helper returning ClickHouse's native `UInt64`, so it loads into `u64` directly — a typed replacement for `aggregate::<UInt64>("count").no_args()`. Diesel's built-in `count_star()` (typed `BigInt`) still works where you want `i64`.
- `expr_as(expr, "alias")`, the general form of `source_column_as(...)`: it aliases any expression (e.g. an aggregate) as `expr AS alias` for struct-friendly result metadata. `source_column_as(...)` remains as the column-oriented spelling.
- Usage-guide section "Predicates: prefer typed expressions" plus render, compile, and live tests covering typed `.filter(...)` over a `ClickHouseJoin` and typed multi-column `.on(...)`.

### Changed
- `ClickHouseJoinBuilder::on(...)` now requires a boolean predicate (`Predicate::SqlType: BoolOrNullableBool`). Typed comparisons such as `left::col.eq(right::col)` are unaffected; a stray non-boolean expression is now a compile error instead of rendering `ON <non-bool>`.

## [0.7.0] — 2026-06-04

### Added
- `source_column(...)` and `source_column_as(...)` helpers for typed projections through custom ClickHouse sources such as `FINAL`, `SAMPLE`, `PREWHERE`, `ARRAY JOIN`, and `ClickHouseJoin`; `join_column(...)` remains as a backwards-compatible alias.
- `alias_source(...)` / `.alias_source(...)` for rendering `source AS alias` around ClickHouse source wrappers.
- `to_sql_with_metadata(...)` and `analyze_rendered_sql(...)` to report positional `?` placeholder counts and ClickHouse named HTTP parameters outside quoted strings/comments.

### Changed
- Updated `diesel-async` to `0.9`, matching Diesel `2.3`.
- Enabled the `uuid` and `time` features on the re-exported `clickhouse` client so downstream crates can use those row/bind types through `diesel_clickhouse::clickhouse`.

## [0.6.0] — 2026-06-03

### Changed
- **Breaking:** the connection is now native async. `ClickHouseConnection` is replaced by `AsyncClickHouseConnection`, which implements [`diesel_async::AsyncConnection`] directly over the async `clickhouse` client's futures — no owned Tokio runtime and no `block_on`. Drive queries with `diesel_async::RunQueryDsl` and `.await` (e.g. `query.load(&mut conn).await?`); `establish`, `ClickHouseConnectionOptions::connect`, `insert_batch`, and `batch_execute` are now `async`. Callers no longer need `spawn_blocking`/`r2d2`, and the "Cannot start a runtime from within a runtime" hazard is gone.
  - Import `diesel_async::RunQueryDsl` explicitly; it shadows the `RunQueryDsl` from diesel's prelude glob so method resolution picks the async connection's methods.
  - Sync/blocking callers (and `diesel_migrations`) can wrap it in diesel-async's `AsyncConnectionWrapper` via the new `async-connection-wrapper` feature.

### Added
- `diesel-async` 0.7 dependency and native `AsyncConnection`/`AsyncConnectionCore`/`SimpleAsyncConnection` impls for ClickHouse.
- Opt-in connection pooling behind the `bb8`, `deadpool`, and `mobc` features (each enables the matching diesel-async pool integration plus the `PoolableConnection` impl).
- `async-connection-wrapper` feature exposing diesel-async's sync/migration adapter.

### Removed
- The blocking `ClickHouseConnection`, its owned current-thread runtime, and the `ClickHouseCursor` cursor type (the async connection streams rows instead).

## [0.5.0] — 2026-06-03

### Added
- `ClickHouseConnection::insert_batch(table, rows)`: multi-row ingestion through the `clickhouse` client's native RowBinary inserter (one columnar request per batch), returning the number of rows sent. Diesel's DSL still cannot express multi-row `INSERT` on a third-party backend; this is the supported high-throughput write path.

### Changed
- `execute`/`execute_returning_count` now report the number of written rows ClickHouse declares in its `X-ClickHouse-Summary` response trailer instead of always returning `0`. The execute path runs with `wait_end_of_query=1` so the count reflects the completed write. Statements ClickHouse does not count (DDL, some background `ALTER ... DELETE`/`UPDATE` mutations) still report `0`.

### Fixed
- `cargo test --doc` is clean again: the narrative `docs/TUTORIAL.md` snippets are marked `ignore` (they reference schema/bindings defined elsewhere in the guide and were never standalone-compilable), matching the convention already used in `docs/USAGE.md`.

## [0.4.0] — 2026-06-03

### Changed
- Upgraded the `clickhouse` client dependency from `0.13.3` to `0.15.0` and migrated the deprecated `with_option` calls to `with_setting` (behaviour-identical). MSRV unaffected (the client's 1.79 floor is below this crate's 1.96).

### Added
- `join_column(...)` helper: makes a Diesel table column selectable from a `ClickHouseJoin` source while preserving its SQL type, replacing hand-written `sql::<...>("...")` join projections with type-checked select lists.
- Idiomatic single-row inserts through `ClickHouseConnection`: `insert_into(t).values((col.eq(v), ...))` and `#[derive(Insertable)]` structs (with `#[diesel(treat_none_as_default_value = false)]`).

### Changed
- Result loading shares one column-name header (`Arc`) across all rows in a result set instead of cloning a `HashMap` and the column-name strings per row, cutting allocations when loading large results.
- Backend now reports `DoesNotSupportBatchInsert` (was the incorrect `PostgresLikeBatchInsertSupport`). Multi-row batch inserts are not expressible through Diesel on a third-party backend; use the `clickhouse` client's RowBinary `insert()`/`inserter()` for high-throughput ingestion (documented in `docs/USAGE.md`).

### Documentation
- Documented that `ClickHouseConnection` is blocking and must be called from a blocking context (not directly from an `async fn`); `diesel-async` is noted as future work.
- Documented precisely why `execute` returns `0`: ClickHouse reports written rows in `X-ClickHouse-Summary`, but the `clickhouse` client's `execute()` discards that header.

## [0.3.0] — 2026-06-01

### Added
- Fluent `.over_ch(spec)` helper for ClickHouse window specifications, avoiding ambiguity with Diesel 2.3's no-argument `.over()` method.

### Changed
- Require Diesel 2.3 (`>=2.3, <2.4`) and current stable Rust 1.96.

## [0.2.1] — 2026-05-31

## [0.2.0] — 2026-05-31

Initial release.

### Added
- ClickHouse Diesel backend marker and query builder.
- SQL rendering helper via `diesel_clickhouse::to_sql`.
- HTTP-backed `ClickHouseConnection` with `load`, `first`, `execute`, and `batch_execute`.
- Explicit `ClickHouseConnectionOptions` for URL, credentials, database, and ClickHouse HTTP options/settings.
- Server-side HTTP parameters for supported binds, with escaped-literal fallback for ambiguous cases.
- Row decoding for primitives, nullable values, arrays, maps, tuples, string-form date/time/UUID/IP/JSON/Dynamic/Variant values, and optional BigDecimal decimals.
- ClickHouse SQL type markers, DDL builders, query clause extensions, functions, aggregates, vector helpers, joins, windows, grouping extensions, and live ClickHouse coverage.
- NYC taxi tutorial and executable tutorial example.

[Unreleased]: https://github.com/cjrh/diesel-clickhouse/compare/v0.11.1...HEAD
[0.11.1]: https://github.com/cjrh/diesel-clickhouse/releases/tag/v0.11.1
[0.11.0]: https://github.com/cjrh/diesel-clickhouse/releases/tag/v0.11.0
[0.10.0]: https://github.com/cjrh/diesel-clickhouse/releases/tag/v0.10.0
[0.10.0]: https://github.com/cjrh/diesel-clickhouse/releases/tag/v0.10.0
[0.9.0]: https://github.com/cjrh/diesel-clickhouse/releases/tag/v0.9.0
[0.8.0]: https://github.com/cjrh/diesel-clickhouse/releases/tag/v0.8.0
[0.7.0]: https://github.com/cjrh/diesel-clickhouse/releases/tag/v0.7.0
[0.6.0]: https://github.com/cjrh/diesel-clickhouse/releases/tag/v0.6.0
[0.5.0]: https://github.com/cjrh/diesel-clickhouse/releases/tag/v0.5.0
[0.4.0]: https://github.com/cjrh/diesel-clickhouse/releases/tag/v0.4.0
[0.3.0]: https://github.com/cjrh/diesel-clickhouse/releases/tag/v0.3.0
[0.2.1]: https://github.com/cjrh/diesel-clickhouse/releases/tag/v0.2.1
[0.2.0]: https://github.com/cjrh/diesel-clickhouse/releases/tag/v0.2.0
