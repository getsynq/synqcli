# SQL Tests

SQL tests are data quality validation rules that you define on entities in your YAML configuration.

## Basics

SQL tests are defined under the `tests` section of an entity in your YAML configuration. Each test checks one thing about your data, for example that columns are not null, that values are in an accepted range, or that a custom business rule holds.

### Example Structure

```yaml
version: v1beta2
namespace: financial_data

entities:
  - id: ch-prod.default.financial_statement
    tests:
      - type: not_null
        columns:
          - total_revenue
          - total_tips
```

## Supported Test Types

The following test types are supported:

- `not_null`: ensures specified columns do not contain null values
- `empty`: ensures column values are not empty. A null or whitespace-only value counts as empty
- `unique`: ensures column values are unique (optionally within a time window)
- `accepted_values`: ensures column values are within a predefined list of acceptable values
- `rejected_values`: ensures column values are not in a predefined list of rejected values
- `min_max`: ensures column values fall within a specified numeric range
- `min_value`: ensures column values are greater than (or equal to) a minimum value
- `max_value`: ensures column values are less than (or equal to) a maximum value
- `freshness`: ensures data is updated within a specified time window
- `relative_time`: ensures time relationships between columns (for example ship_date >= order_date)
- `business_rule`: validates custom SQL expressions that represent business logic. The expression is a FAIL condition: a row is flagged when it evaluates to `TRUE`
- `business_query`: runs a full SELECT statement, and every row it returns is a failure. Optional `evaluators` add named FAIL conditions, each with a severity
- `relationships`: ensures every value of the source columns exists in the reference table (referential integrity). A test has one or more reference tables, each with source→reference column pairs. `references` names them (`entity`, plus `columns[].source` / `columns[].reference`). `ignore_nulls` and `select_columns` are optional, and so are `time_partition_column` with `time_window_seconds`. The window is applied only when both are set. A deployment rule requires the partition column on every matched table either way, so if you set it alone, the test is dropped from the tables that lack the column and filters nothing on the rest

## Examples

See [`examples/v1beta2/all_sql_tests_types.yaml`](examples/v1beta2/all_sql_tests_types.yaml) for examples of all supported SQL test types and their configuration options.

## Test Creation and Updates

### How a test is identified

A test's id is derived, deterministically, so redeploying the same file updates
the tests instead of duplicating them. What the id is derived from decides whether
an edit updates a test or replaces it.

**Write an `id:` and it is the test's address.** The derived id is then a hash of
the namespace (`namespace:`, sent as the config id), the entity, the test type and
that `id:`, and of nothing else, so every other field is editable in place. A
UUID in `id:` is used verbatim, which is what `export` writes. A test made in the
app has an id of the form `sqlt-<integration>::<test>`. `export` writes it, and it
is also used verbatim.

**Omit `id:` and the test's content is its identity**: the namespace, the entity,
the test type, the columns it names, and the SQL of a `business_rule` or a
`business_query`. This lets two tests of one type be on one entity with no
`id:`. The cost is that an edit to a column or to the SQL replaces the test.

Either way the hash is seeded with the workspace, so the same file deployed to two
workspaces produces two independent sets of tests.

### Creating New Tests

When you add a new test to your YAML configuration and deploy:

1. The system generates a deterministic UUID based on the test configuration
2. If no test with that UUID exists, a new test is created
3. The test begins running according to its schedule

### Updating Existing Tests

When you modify an existing test in your YAML configuration and deploy:

1. The system generates a UUID based on the updated configuration
2. If the UUID matches an existing test, the system recognizes it as an update
3. The test configuration is updated accordingly

**Important**: renaming `id:`, moving a test to another entity or changing its
type deletes the old test and creates a new one, even when the rest of the
configuration is identical. The new test is a new check entity, so the
old test's issues and its error runs do not carry over. The deploy plan shows this
as a delete plus a create; read both sections after editing an `id:`.

## Test Re-Run Behavior

When a test is updated, `synqcli` decides whether to re-trigger it. This is a
re-run, not a reset: **a test has no learned state, and nothing is discarded.** A
test that carries a `schedule:` is re-armed and runs immediately instead of
waiting for its next slot. A test with no `schedule:`, triggered by something
outside `synqcli`, is not re-armed and runs at its next external trigger.

### When Tests Are Re-Triggered

A test is re-armed when any of the following changes occur:

1. The recurrence rule changes: the schedule or frequency of the test.
2. The severity level (INFO, WARNING, ERROR) changes.
3. The test type changes (for example from `not_null` to `unique`). This also *replaces* the test, since the type is part of its address.
4. A field of the test template changes:

   - For `not_null`, `empty`, `unique`, `accepted_values`, `rejected_values`, `freshness`, `relative_time`, `business_rule`: any field change re-arms it
   - For `min_max`, `min_value`, `max_value`: changes to `strictly`, `min_value`, `max_value`, or `column` re-arm it
5. An evaluator of a `business_query` test is added, removed or changed.

### When Tests Are Not Re-Triggered

Tests are updated without a re-run when:

- Only metadata fields change (name, description), which do not affect the test logic
- A change does not affect how the test runs
- `save_failures` changes (it turns the storage of failure runs on or off). It is stored at once, and no historical data is affected

A re-run keeps the test's results and its history. Only a *replacement* loses
them, see "How a test is identified" above.

### Saving Failure Runs (`save_failures`)

By default, failure run details are not persisted. Set `save_failures: true` to store the full result of each failed test execution. This can be set per-test or in `defaults` (per-test takes precedence):

```yaml
defaults:
  save_failures: true   # apply to all tests

entities:
  - id: project.dataset.table
    tests:
      - type: not_null
        columns: [id]
        # inherits save_failures: true from defaults

      - type: unique
        columns: [id]
        save_failures: false   # override: disable for this test
```

Failing rows are stored in the integration's audit table, so `save_failures` takes
effect only once the integration has an audit table configured. Until then the test
is still deployed with the setting, and `deploy` prints a warning for each such test.

To create the audit table yourself, set `audit_table_user_managed` on the integration, next
to `audit_table_fqn`. Coalesce Quality then never creates the table. Its role needs `INSERT`
on the table, and `SELECT` to show stored failing rows and for tests that store a row limit.
The [audit table schema](https://docs.synq.io/monitors/sql-tests#audit-table-schema) has the
`CREATE TABLE` statement for each warehouse.

Changing `save_failures` does not discard a test's historical results. No edit to
a test does. Only a replacement does, because the replacement is a different check.

### Categories (`category`, `governance_category`)

A test can declare its own categories. `category` is the **technical** dimension: what kind of check this is mechanically, for example `nullness` or `uniqueness`. `governance_category` is what the check is *for*, the data quality dimension that governance reports on, for example `completeness`. Both are free-form strings, so use the words your categorisation rules already use. They resolve independently, so a test may set either, both, or neither:

```yaml
entities:
  - id: project.dataset.table
    tests:
      - type: not_null
        columns: [id]
        category: nullness
        governance_category: completeness

      - type: unique
        columns: [id]
        category: uniqueness
        # governance category left to the categorisation rules
```

What a test declares here **takes precedence over your workspace's categorisation rules** for that test. If you leave a category out, the rules decide it. If you delete one from the file, the next deploy gives that dimension back to the rules. Values are shown with underscores as spaces, so `snake_case` reads well.

There is no `defaults:` entry for either field, on purpose. A default would categorise every test in the file, and because a declared category outranks the rules, that would switch the rules off for all of them rather than fill a gap.

Changing a category does not discard a test's historical results, and does not re-run it.

## Evaluators (business_query only)

Evaluators add several named SQL boolean FAIL conditions, each with a severity, to a `business_query` test. Each evaluator checks a row-level expression against the result rows on its own. When any evaluator fails, the test outcome is the worst severity among the failing evaluators.

### When to use evaluators

Use evaluators when one business-query test checks several different things that you want to track and alert on separately. For example: revenue must be positive, tips must not exceed revenue, and gross margin must be within range.

### Evaluator fields

| Field | Required | Description |
|---|---|---|
| `id` | One of id/name | Stable identifier, unique within the test. If provided, must match `^[A-Za-z0-9_-]+$`. Inferred from `name` when omitted (lowercase, runs of non-alphanumerics → `-`). |
| `name` | One of id/name | Human-readable label shown in alerts and audit reports. Inferred from `id` when omitted (`-`/`_` → spaces). |
| `sql_expression` | Yes | SQL boolean FAIL condition: a row is flagged when the expression evaluates to `TRUE`. `NULL` evaluates as pass. |
| `severity` | No | `INFO`, `WARNING`, or `ERROR`. Defaults to the parent test's severity when omitted. |

> At least one of `id` or `name` must be provided. When only one is given, the other is inferred.

### UUID stability

Adding, removing, or changing evaluators does **not** change the test's UUID, so the test is updated in place and keeps its deployment identity.

### Re-run behavior

Any change to evaluators (add/remove/edit) re-arms the test, so it runs again
straight away. Nothing is discarded: its previous results and its history stay.

### Example

The `sql_query` of the `business_query` template is the SELECT that produces result rows (e.g. a grouped aggregate query). Each evaluator then defines a named FAIL condition applied to every row of that result set. A row is flagged when the evaluator expression evaluates to `TRUE`.

```yaml
- type: business_query
  id: revenue-metrics-by-region
  name: Daily revenue metrics per region
  sql_query: |
    SELECT
      region,
      COUNT(*)                                    AS statement_count,
      SUM(total_revenue)                          AS total_revenue,
      AVG(total_tips / NULLIF(total_revenue, 0)) AS avg_tip_rate
    FROM financial_statement
    WHERE date = CURRENT_DATE
    GROUP BY region
  evaluators:
    - id: min-statements-per-region
      name: Each region must have at least 5 statements
      sql_expression: "statement_count < 5"
      severity: WARNING
    - id: negative-regional-revenue
      name: Total revenue per region must not be negative
      sql_expression: "total_revenue < 0"
      severity: ERROR
    - id: tip-rate-too-high
      name: Average tip rate must not exceed 30%
      sql_expression: "avg_tip_rate > 0.30"
      # severity omitted → inherits from parent test severity
```

> **Note:** Evaluators are only supported on `business_query` tests. Other test types do not accept the `evaluators:` field.

## The `{{ table }}` placeholder

`business_rule` and `business_query` carry SQL you write yourself, so nothing in
them names the table unless you do. Write `{{ table }}` and it is replaced with
the fully qualified name of the table the test is anchored to, quoted for your
warehouse. The other supported placeholders are the time placeholders (see
"Time placeholders: check only new rows"). Any other `{{ name }}` token is
rejected when the test is saved.

The substitution is textual, so the token is replaced everywhere it appears:
inside a string constant or a comment, as well as in a `FROM` clause. There is no
escape; write the name out yourself if you need the literal text `{{ table }}` in
a result.

On a single test it saves repeating a name you already gave under `entities:`. On
a `sql_tests` deployment rule it matters more: the rule deploys its `tests:` onto every table the selection matches, so without the
placeholder all of them run the same query against whichever table you typed.

```yaml
deployment_rules:
  - name: No negative order totals
    type: sql_tests
    resolver_ql: with_columns("total")
    tests:
      - type: business_query
        name: Orders with a negative total
        sql_query: |
          SELECT * FROM {{ table }} WHERE total < 0
```

The placeholder renders a table name, so put it where a table name goes. In a
`business_query` you own the whole statement, so you can alias it and qualify
columns with that alias, which is what a correlated subquery needs:

```yaml
- type: business_query
  name: Every order is in the audit log
  sql_query: |
    SELECT t.* FROM {{ table }} t
    WHERE t.id NOT IN (SELECT id FROM audit a WHERE a.ref = t.id)
```

In a `business_rule` the `FROM` clause is generated for you and carries no alias,
so the placeholder is for a subquery of your own rather than for qualifying a
column:

```yaml
- type: business_rule
  name: Order predates the first shipped order
  sql_expression: "created_at < (SELECT min(created_at) FROM {{ table }} WHERE status = 'shipped')"
```

Writing `{{ table }}.column` is not portable: on BigQuery the fully qualified name
is a single quoted identifier and cannot qualify a column. Use
`business_query` when you need to name the anchor's columns.

Two things to know before you add one to a test that already exists:

- The placeholder is stored unrendered and substituted per table, so one rule test
  covers N tables and editing it is one edit.
- A `business_rule` or `business_query` without an `id:` is identified by its
  content, SQL included (see "How a test is identified"), so adding a placeholder
  to a deployed test replaces it and it starts a fresh history. Give the test an
  `id:` to edit it in place instead. A test a deployment rule deploys is identified
  by its `name:`, so there the edit is in place either way. A rename of that test
  creates a new test.

## Time placeholders: check only new rows

A test that uses `NOW()`, `CURRENT_DATE` or a similar function checks different
rows each time it runs. If you fix the data and run the test again, or look at a
failure later, it no longer checks the rows that failed. Use the time placeholders
instead. Each one is replaced with a UTC timestamp when the test runs:

| Placeholder | Value |
| -- | -- |
| `{{ executed_at }}` | The time of this run. For a scheduled run it is the scheduled time, also when the run starts late. |
| `{{ last_executed_at }}` | The `{{ executed_at }}` of the previous run that had a result: it passed, or it failed on data. A run that failed before its query ran, for example on a connection error, is skipped, so the next run checks its rows. |
| `{{ last_passed_at }}` | The `{{ executed_at }}` of the previous run that passed. |

To check only the rows that are new since the previous run, filter on both ends.
The window of each run starts where the window of the previous run ended, so no
row is checked twice and no row is skipped:

```yaml
- type: business_query
  id: new-orders-have-a-customer
  name: New orders have a customer
  sql_query: |
    SELECT * FROM {{ table }}
    WHERE loaded_at > {{ last_executed_at }} AND loaded_at <= {{ executed_at }}
      AND customer_id IS NULL
```

Use `{{ last_passed_at }}` when every row since the last good state must be
checked again. While the test fails, its window grows on each run. After you fix
the data, the next run checks the whole period that failed, passes, and the window
becomes small again.

Filter on the time a row was loaded when the table has such a column. A row that
arrives late, with an event time inside a window that was already checked, is not
checked by a filter on the event time.

### Compare a placeholder with a column

A placeholder has the type that `NOW()` returns on your warehouse, so you can use it
wherever `NOW()` works: `loaded_at > {{ last_executed_at }}`. Write it without
quotes. `'{{ executed_at }}'` is rejected, because the value is already a timestamp.

Convert it only when the column is not a timestamp:

| Column type | Write |
| -- | -- |
| Timestamp, on any warehouse | `loaded_at > {{ last_executed_at }}` |
| `DATE` or `DATETIME` on BigQuery | `load_date >= DATE({{ last_executed_at }})` or `load_dt > DATETIME({{ last_executed_at }})`. BigQuery does not compare a `TIMESTAMP` with these types. |
| `DATE` on other warehouses | `load_date >= CAST({{ last_executed_at }} AS DATE)` |

A comparison with a `DATE` column is per day. Use `>=` on the start of the window,
so the rows of the day of the previous run are checked again and none are missed.

### `lookback`

`lookback` sets how far back the placeholders may reach, for example `6h` or `1d`:

- When a placeholder has no earlier run to take its value from (the first run, or
  a test that has not passed yet), its value is `{{ executed_at }}` minus the
  lookback.
- No placeholder is older than `{{ executed_at }}` minus the lookback. After a long
  outage or a long series of failures, the run message says that the run did not
  check the full window.

When you leave `lookback` out, the first run looks back one interval of the
test's `schedule` (1 day for a test without one), and the limit is seven intervals,
at least 7 days. A test deployed by a `sql_tests` deployment rule takes the
`lookback` of the rule, see Deploying SQL tests by rule in [`README.md`](README.md).

```yaml
- type: business_query
  id: new-orders-have-a-customer
  name: New orders have a customer
  lookback: 2d
  sql_query: |
    SELECT * FROM {{ table }}
    WHERE loaded_at > {{ last_passed_at }} AND loaded_at <= {{ executed_at }}
      AND customer_id IS NULL
```

### Run a test again with the same time values

After you fix the data, or to look at a failure, run the failed execution again.
The run uses the current SQL of the test and the placeholder values of that
execution, so it checks the same rows. Later scheduled runs do not take their
values from it.

- App: open the run of the SQL test and click **Run again**. The run shows the
  values of the placeholders under **Time window**.
- API: `POST /api/datachecks/scheduler/v1/trigger/sql-test-run-again` with the
  `execution_id` of the earlier execution. It is
  `TriggerService.TriggerSqlTestRunAgain` in
  [`synq/datachecks/v1/trigger_service.proto`](https://buf.build/getsynq/api).
  It accepts the `execution_id` of a trigger result, or the `id` of the execution
  in the executions API.
- MCP: the `run_sql_test_again` tool.

### A warning for time functions

When a test uses a time function, the deploy succeeds and prints a warning that
names the function, with a suggested SQL. The suggestion replaces each function
with `{{ executed_at }}`, cast to a date for `CURRENT_DATE`. `{{ executed_at }}` is
in UTC. If your warehouse session uses another time zone, `CURRENT_DATE` and the
suggestion can give different days, so check the suggestion before you use it.
To check only new rows instead, change the filter to `{{ last_executed_at }}` as
shown above. That checks different rows, so decide on it yourself.

In the app, the query editor shows the warning with the suggested SQL as a diff.
When Scout is set up, it can also suggest a rewrite to `{{ last_executed_at }}`
with the reason. Check that suggestion before you use it, as it changes which
rows the test checks.

## Configuration Reference

For every field and its validation rules, see the [published schema](https://schemas.synq.io/synq-monitors/v1/config.schema.json). You can also reference it from your YAML files for IDE support:

```yaml
# yaml-language-server: $schema=https://schemas.synq.io/synq-monitors/v1/config.schema.json
version: v1beta2
```
