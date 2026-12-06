# Roadmap

Checked items are covered by tests in `src/DuckDB-Tests`. Contributions and feature
requests are welcome — please open an issue.

## Core
- [x] Open and close databases, in memory or in a file (`DuckDB`, `DuckDBConnection`).
- [x] Release every handle explicitly through `ensure:` (`close`, `disconnect`,
      `destroy`), so nothing depends on the garbage collector.
- [x] Signal failures as `DuckDBError` subclasses (`DuckDBConnectionError`,
      `DuckDBQueryError`, `DuckDBBindError`, `DuckDBUnsupportedTypeError`).
- [x] Load `libduckdb` on macOS and Linux, or from `DUCKDB_LIB_PATH` (`DuckDBLibrary`).
- [x] Pharo 12, 13 and 14 with DuckDB 1.5.x, and Pharo 14 with DuckDB 2.x, tested in CI.

## Queries
- [x] Run SQL and read rows by column name or index (`DuckDBResult`, `DuckDBRow`).
- [x] Enumerate results with `do:`, `collect:` and `select:`.
- [x] Prepared statements (`DuckDBStatement`), with `bind:at:` choosing the type from
      the Smalltalk value, and `executeWith:` to bind and run in one call.
- [x] One-shot parameterized queries with `execute:with:` on a connection.
- [ ] Block-based transactions (`inTransaction:`) that roll back on error —
      [transactions](https://duckdb.org/docs/stable/sql/statements/transactions).
- [ ] Run one statement over a collection of parameter arrays, like Python's
      `executemany` or Rust's `execute_batch`.

## Types
See DuckDB's [data types](https://duckdb.org/docs/stable/sql/data_types/overview).
- [x] BOOLEAN, signed and unsigned integers, FLOAT, DOUBLE and VARCHAR; NULL as `nil`.
- [x] DATE, TIME and TIMESTAMP as `Date`, `Time` and `DateAndTime`, both in results
      and as parameters.
- [x] INTERVAL as an exact `DuckDBInterval` (months, days, microseconds).
- [x] BLOB as `ByteArray`, DECIMAL as `ScaledDecimal`, HUGEINT and UHUGEINT as
      `Integer`, all exact.
- [x] UUID, ENUM and TIMESTAMP_TZ, read through the
      [data chunk API](https://duckdb.org/docs/stable/clients/c/data_chunk)
      (`DuckDBVectorReader`), since the per-cell C API can't extract them.
- [ ] LIST, STRUCT and MAP. They already take the data chunk path but signal
      `DuckDBUnsupportedTypeError`, which blocks most nested JSON and Parquet data.

## Large data
- [ ] Bulk inserts with the [Appender](https://duckdb.org/docs/stable/clients/c/appender);
      today rows can only be inserted through SQL statements.
- [ ] Read results chunk by chunk instead of materializing the whole result first.
- [ ] Iterate rows lazily on top of that.

## Files
- [x] Read CSV with `read_csv_auto` and import it into a table.
- [ ] Parquet read and write helpers —
      [Parquet](https://duckdb.org/docs/stable/data/parquet/overview).
- [ ] JSON read helpers — [JSON](https://duckdb.org/docs/stable/data/json/overview).
- [ ] `COPY TO` / `COPY FROM` helpers to export results as CSV or Parquet —
      [COPY](https://duckdb.org/docs/stable/sql/statements/copy).
- [ ] Helpers and docs for `INSTALL` / `LOAD` of extensions such as httpfs and icu —
      [extensions](https://duckdb.org/docs/stable/extensions/overview).

## Smalltalk API
- [ ] A lazy relational query builder (`filter:`, `select:`, `join:`, `order:`) that
      runs as one SQL query, like the
      [Python relational API](https://duckdb.org/docs/stable/clients/python/relational_api).
- [ ] Blocks as scalar SQL functions, like
      [Python UDFs](https://duckdb.org/docs/stable/clients/python/function).
- [ ] Smalltalk collections as tables, like Python's
      [`register()` / replacement scans](https://duckdb.org/docs/stable/clients/python/data_ingestion).

## Integration
- [ ] Convert to and from Pharo [DataFrame](https://github.com/PolyMathOrg/DataFrame).
- [ ] Import BigQuery results through
      [google-cloud-smalltalk](https://github.com/newapplesho/google-cloud-smalltalk).
- [ ] Query S3 objects (CSV, Parquet, JSON) with credentials from
      [aws-sdk-smalltalk](https://github.com/newapplesho/aws-sdk-smalltalk), including
      STS temporary credentials, passed to DuckDB's
      [S3 support](https://duckdb.org/docs/stable/core_extensions/httpfs/s3api).
- [ ] Import DynamoDB items through aws-sdk-smalltalk.
- [ ] A row protocol shared with other Smalltalk data libraries.

## Project
- [ ] Tagged releases, installable with Metacello `github://`.
- [ ] Getting-started and per-feature docs in `docs/`.
- [ ] Concurrency guidance: one connection per Pharo process, following
      [DuckDB's concurrency model](https://duckdb.org/docs/stable/connect/concurrency).
- [ ] Windows in CI; library loading there is implemented but untested.
