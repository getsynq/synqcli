# Driving `synqcli`

This guide is for a coding agent. The agent uses `synqcli` to declare data quality monitors, SQL tests, deployment rules, owners and data products as code. The guide gives the loop to follow, how to read the output and what each refusal means. It also lists the mistakes that cause the largest loss of time. Read it from the start.

`synqcli deploy` reconciles a workspace with a YAML file. You declare which monitors and tests belong on which assets. Then `deploy` changes the workspace to match the file. Thus `deploy` creates, updates and deletes. It deletes everything that the namespace of the file owns and that the file no longer declares. If you remember this rule, you prevent most of the damage that this tool can do.

Two more facts have an effect on most of the other behaviour (§ 3, § 6):

- The `id:` of a check is its address. If a check has an `id:`, you can edit the other fields of the check. If a check has no `id:`, the content of the check is its identity, so some edits replace the check.
- A check belongs to exactly one namespace. If a second config declares the check, `deploy` refuses. It does not merge the two configs.

---

## 1. The loop

```bash
synqcli auth status                        # 1. know which workspace you are about to change
synqcli export --source api existing.yaml  # 2. see what is already declared
synqcli deploy config.yaml --dry-run       # 3. read the plan, especially the deletes
synqcli deploy config.yaml                 # 4. apply, after the same plan is shown again
synqcli deploy config.yaml --dry-run       # 5. confirm the plan is now empty
```

Do not skip step 5. Only an empty plan proves that the file and the workspace agree. It also proves that the file is now the source of truth. If the plan is not empty, the next person who runs `deploy` gets changes that they did not write.

First, load the schema into the editor. The schema is the field reference, and it has priority over all text descriptions:

```bash
synqcli schema > schema.json
```

Start each config file with this line. The line gives completion and validation while you type:

```yaml
# yaml-language-server: $schema=https://schemas.synq.io/synq-monitors/v1/config.schema.json
```

The URL serves the same schema, so the local copy is optional.

---

## 2. Entity ids: resolve them, never guess them

A wrong entity id is the most frequent failure. It is also the failure where the CLI can help the least. A wrong id is not a typo that the CLI can correct, because the asset does not exist.

You can write an entity id in three forms. `deploy` resolves all three forms against the workspace before it deploys anything:

| Form | Example | Resolved by |
|---|---|---|
| Full path, `::` separated | `ch-prod::default::runs` | direct lookup |
| Full path, dot separated | `ch-prod.default.runs` | each dot is changed to `::`, then direct lookup |
| Warehouse coordinates (SQL FQN) | `analytics.public.orders` | compared with known warehouse objects |

The first two forms are the same path. The third form is the name of the table in the warehouse. `deploy` uses the third form only for ids that the first lookup did not find.

Resolution works only for an asset that the platform already knows. The asset must be a table, a view or an equivalent model.

- `deploy` accepts an id of the same asset in another integration, for example a Coalesce node or a dbt model. The id resolves to the warehouse table. If there is no table, the id resolves to the view. If you write such an id as a full `::` path, `deploy` prints the replacement as `<id> → <path>`.
- You cannot monitor other known entities, for example a dashboard or a job. They fail with the message below.

Use real ids. Do not construct them. These two sources are reliable:

- Run `synqcli export --source all out.yaml` and read the `entities[].id` values. They are already in the form that the config accepts.
- The page of the asset in the web app shows the same path.

### Reading the failure

```
The following entity IDs could not be resolved:
  - ch-prod.default.runz
```

The id names no asset in this workspace. There are three possible causes: the id is misspelled, the asset is not ingested yet, or you use the wrong workspace. The last cause is more frequent than it seems. Check `auth status` before you check the spelling.

```
The following entity IDs resolved to multiple entities:
  - orders
      - ch-prod::default::orders
      - bq-prod::analytics::orders
  Please specify more specific entity IDs to resolve to a single entity.
```

A short id or a coordinate-shaped id matched more than one asset. Replace it with one of the full paths in the list below it. The CLI prints these paths so that you can paste them into the file. A Coalesce node or a dbt model that builds several views and no table gives the same message.

```
coalesce-prod::env::node-1 (coalesce node) has no warehouse table or view to monitor
```

The id names a real asset. But the warehouse has no object for this asset that a check can run on. Examples are a node that is not materialised, or an asset that is not a table. Use the id of the table or the view itself.

An unresolved id stops the full run, also a `--dry-run` run. The run prints no plan. Fix all ids to get a plan.

---

## 3. The namespace is the reconcile boundary

```yaml
namespace: "team-analytics"
```

`namespace` groups checks, so that each team can reconcile its checks independently. It is the most important field in the file:

- Deletes stay in the namespace. `deploy` deletes the checks that this namespace owns and that the file no longer declares. It never changes the checks of another namespace.
- If the file has no `namespace`, the file uses the default namespace. A missing `namespace` does not mean "no grouping".
- A wrong namespace is not a no-op. A typo means "this namespace declares nothing that it owned before". That is a request to delete.
- Several files can use one namespace. `deploy` parses these files together and reconciles them as one unit. Thus the plan for a namespace includes all files that declare it.

`deploy --namespace <name>` selects which namespaces of the parsed files this run processes. You can repeat the flag. It does not change what a namespace owns.

`export --namespace` has a different function. On `export`, `--namespace` is the value that `export` writes into the generated YAML. It is a label, not a filter. `export` has no namespace filter. It returns everything that matches the other scopes and writes your namespace into all of it. If you export the full workspace under one namespace and deploy that file, one config takes the checks of all other configs.

---

## 4. `--dry-run` and the confirmation prompt are not the same thing

- `--dry-run` calculates and prints the plan. Then it exits and does not deploy. It never shows a prompt, and it writes nothing.
- Without `--dry-run`, the run prints the same plan. Then, for each namespace, the run asks if it can apply the plan. Each answer other than `y` cancels that namespace. The run then continues with the next namespace.
- `--auto-confirm` answers `y` for you. The run still prints the plan, but nobody reviews it.

This is important for an agent:

- Without `--auto-confirm`, a non-interactive run waits for an answer to the prompt. It does not continue and it does not fail.
- `--auto-confirm` removes the review step. It is safe only after you read a `--dry-run` of the same file.

Use this order. It does not stop at a prompt, and it includes a review:

```bash
synqcli deploy config.yaml --dry-run     # read this output, it is the review
synqcli deploy config.yaml --auto-confirm
```

If you set `--dry-run` and `--auto-confirm` together, `--dry-run` has priority. The run deploys nothing.

---

## 5. Authoring the config

This is a complete, minimal file:

```yaml
# yaml-language-server: $schema=https://schemas.synq.io/synq-monitors/v1/config.schema.json
version: v1beta2
namespace: "team-analytics"

defaults:
  severity: ERROR

entities:
  - id: ch-prod.default.orders
    time_partitioning_column: created_at
    monitors:
      - id: orders_volume
        type: volume

      - id: orders_freshness
        type: freshness
        expression: created_at

    tests:
      - id: order_id_unique
        type: unique
        columns: [order_id]

      - id: required_order_fields
        type: not_null
        columns: [customer_id, order_date]

      - id: order_status_values
        type: accepted_values
        column: status
        values: [pending, processing, shipped, delivered, cancelled]
```

Give each monitor and each test an `id:` of your own, as in the example. The `id:` is optional, but it is the address of the check. If a check has an `id:`, an edit to any other field updates the check and keeps its history. If a check has no `id:`, many edits replace the check (§ 6).

Use `version: v1beta2`. `v1beta1` is legacy and exists only for compatibility. Do not write new files in it.

### Check types

A monitor type watches an asset over time and learns what is normal. The monitor types are `volume`, `freshness`, `field_stats`, `custom_numeric`, `category_distribution`, `table_stats` and `custom_table_stats`. Each column of a `field_stats` monitor can have its own metric selection. Each metric can have its own sensitivity.

A SQL test type asserts that a condition is true now. The SQL test types are `not_null`, `empty`, `unique`, `accepted_values`, `rejected_values`, `min_max`, `min_value`, `max_value`, `freshness`, `relative_time`, `business_rule`, `business_query` and `relationships`.

- `business_rule` and `business_query` contain your own SQL. They accept `{{ table }}`. In the SQL, `{{ table }}` is replaced with the fully qualified name of the anchored table.
- On a `sql_tests` deployment rule, `{{ table }}` lets one query apply to each matched table.
- The time placeholders `{{ executed_at }}`, `{{ last_executed_at }}` and `{{ last_passed_at }}` work in the SQL of each SQL test. Use them instead of `NOW()` or `CURRENT_DATE`, so that a test checks the same rows when it runs again. Write a placeholder without quotes. For a `DATE` column, convert the placeholder: `CAST({{ last_executed_at }} AS DATE)`, or `DATE(...)` on BigQuery. Any other `{{ name }}` token is rejected when you save. See [SQL tests](README_SQL_TESTS.md), "Compare a placeholder with a column".

### Deployment rules

Deployment rules (`deployment_rules`, and `deployment_exclusions` to remove assets again) apply checks by query, not by a list of assets. Thus a new asset that matches the query gets the checks with no change to the file.

- `type` sets what a rule deploys. `table_stats` deploys monitors. `sql_tests` deploys the SQL tests in its own `tests:` on each table or view that the selection matches.
- On a `sql_tests` rule, you set the schedule, timezone, severity and `save_failures` on the rule. These values apply to each test. A test can override only `severity`.
- A `sql_tests` rule deploys a test only on a matched table that has all columns that the test reads. The plan lists the other tables as skipped tests. Thus a broad selection is safe. Each table gets the tests that fit it, and the plan shows where each test went.
- `export` writes `sql_tests` rules back into `deployment_rules`. Thus you can use the loop in § 1 to adopt a workspace that has these rules.
- `export` writes a `table_stats` rule as the single-asset `table_stats` monitors that the rule covers. The query form of a `table_stats` rule is only for authoring. If a file must keep the query form, keep your hand-written version.

### Where to find fields

In order of priority:

1. [The published schema](https://schemas.synq.io/synq-monitors/v1/config.schema.json): every field and every accepted value.
2. [`examples/`](examples/): one file per monitor type, per test type and per pattern. You can deploy each file as written.
3. [SQL tests](README_SQL_TESTS.md) for the test types in prose, and [Monitors as code](https://docs.synq.io/monitors/monitors-as-code) for what the YAML declares and why.

An unknown key on an entity, a monitor or a test is an error. Thus a misspelled field there stops the run. In the options of a single test, this validation is weaker. Thus a successful run does not prove that the CLI applied every key. Read the plan: an accepted field shows in the diff of an existing check.

---

## 6. What re-deploying changes, and what it replaces

`deploy` matches a check by its id. Thus the source of the id decides if an edit is an update or a replacement. A replacement is not an edit. `deploy` deletes the old check with its issue history and its error runs. For a monitor, `deploy` also deletes the learned baseline. Then `deploy` creates a new check.

### The `id:` is the address

| `id:` | What identifies the check |
|---|---|
| a name of your own, for example `orders_nulls` | the namespace, the entity, the check type and that name, nothing else |
| a UUID | the UUID itself; this is what `export` writes |
| omitted | the content of the check, which is different per type (tables below) |

If a check has an `id:` of your own, all fields except the entity and the type are attributes. You can edit an attribute in place. Examples: the `metric_aggregation` of a `custom_numeric`, the column of a `category_distribution`, the columns or SQL of a test, the mode, the segmentation, the partitioning column. These three edits still replace the check:

- A new `id` is a new address, so it gives a new check.
- A move to a different entity gives a new check, because the API refuses to move a monitor to a different asset.
- A new `type` gives a new check. A `volume` monitor that becomes a `freshness` monitor measures a different thing, so its baseline and history have no meaning.

If a check has no `id:`, the content of the check is its identity. Thus one entity can have two checks of the same type with no ids. But an edit to the content replaces the check. The content is:

- for a `custom_numeric`, its `metric_aggregation`;
- for a `category_distribution`, its column;
- for a test, its columns, and for `business_rule` or `business_query` also the SQL;
- for every monitor, also the mode, the time-partitioning expression and the segmentation expression.

Two `field_stats` monitors on one entity are an exception. Their content does not include `columns`. If two such monitors are different only in `columns`, they get the same id, and the deploy fails on the duplicate. Give at least one of them an `id:`.

### Monitor edits

| Edit | With an `id:` | Without one |
|---|---|---|
| `severity`, `sensitivity`, thresholds, `timezone`, schedule, `name`, `description`, `filter`, `category`, the `never_negative` of a `custom_numeric` | update in place | update in place |
| the `metric_aggregation` of a `custom_numeric` | update in place | replace |
| the column of a `category_distribution` | update in place | replace |
| `time_partitioning_column`, segmentation | update in place | replace |
| switch `anomaly_engine` ⇄ `fixed_thresholds` | update in place | replace |
| the `columns` of a `field_stats` | update in place | update in place |
| the metrics of a `field_stats` column | update in place | update in place |
| move the monitor to a different entity | replace | replace |
| change the monitor `type` | replace | replace |
| rename the `id` | replace | n/a |

### Test edits

| Edit | With an `id:` | Without one |
|---|---|---|
| `severity`, recurrence, evaluators, `name`, `description`, `save_failures`, `category` | update in place | update in place |
| the `values` of an `accepted_values`, the bounds of a `min_max` | update in place | update in place |
| the `column`/`columns` of a test | update in place | replace |
| the SQL of a `business_rule` or `business_query` | update in place | replace |
| move the test to a different entity | replace | replace |
| change the test `type` | replace | replace |
| rename the `id` | replace | n/a |

### Deployment rule edits

Rule identity works the same way, but the risk is higher. If you delete a `sql_tests` rule, you delete every test that the rule deployed, with their check entities and history. Nothing can restore them.

- If a rule has no `id:`, a rename replaces the rule. `deploy` deletes the old rule with everything that it deployed. The next scheduled sync then creates the tests again from the start, under the new name.
- A monitor rule is safer. Its monitors stay while a rule still covers the asset. But the id of the rule changes. Thus every link and every `id=` that someone kept stops working.

| `id:` on a rule | What identifies the rule |
|---|---|
| a name of your own | the namespace and that name, so you can edit the `name:` of the rule |
| a UUID | the UUID itself; `export` writes one |
| omitted | the namespace and the `name:` of the rule, so a rename replaces it |

This identity applies to both kinds of rule and to a `deployment_exclusions` entry. All other fields are attributes: the `resolver_ql` selection and the fields that describe the deployed checks. The two kinds of rule have different attributes. A field of the other kind is rejected, not ignored.

| Edit | With an `id:` | Without one |
|---|---|---|
| `resolver_ql`: broaden, narrow, or only reformat | update in place | update in place |
| `severity`, either kind | update in place | update in place |
| `metrics`, `sensitivity`, `delay_model`, `table_stats` only | update in place | update in place |
| the `tests:` of a rule, and `schedule`, `timezone`, `save_failures`, `lookback`, `keep_removed_tests`, `sql_tests` only | update in place | update in place |
| `name` | update in place | replace |

An update in place syncs the rule again. Assets that the selection now matches get the checks. Assets that the selection no longer matches lose the checks. Assets that match before and after the update keep their checks and history.

- An entity-anchored `table_stats` monitor becomes a rule on that one asset. Each asset has one such rule. Thus the asset is the address of the rule. Its `id:` accepts only the UUID that `export` writes for it, and that UUID adopts the rule. A name of your own in this `id:` is rejected.
- If you change such a monitor into a query rule under `deployment_rules`, the result is a different rule with a different selection, not an edit. Expect a create and a delete.
- A rule and an exclusion can use the same name or the same `id:`. They are different objects, and each keeps its own identity.

### Reading a replacement in the plan

`--dry-run` shows a monitor replacement on one line: `Replaced, id changed: <old> → <new>`. The line also shows what the replacement discards and the fields that are different. The plan does not count it as a create or as a delete.

- The plan pairs one monitor that leaves an asset with one monitor that arrives on the same asset with the same type. The pair can be a renamed `id:`, an edit to a monitor without an `id:`, or two unrelated monitors that have the same asset and the same type.
- Read the diff, not the word "Replaced". The diff shows which of the three cases it is. The line above prints the name of the new monitor. Thus a `name:` in the diff means that the old monitor had a different name.
- The plan shows an entity move and a `type:` change as a delete and a create, in the two sections of the plan.
- A replaced test or rule is also a delete and a create. If you edited an `id:` or the `name:` of a rule, read those two sections.

"Update in place" means that the check keeps its id and its history. Some updates in place still discard what the check learned (§ 7).

---

## 7. Resets and re-runs: updates that are not free

Some updates in place keep the check but change what the check has. The plan shows these updates. The cost is different for a monitor and for a test.

### Monitor reset

A monitor reset discards the learned baseline. The monitor has no anomaly baseline until it collects enough history again. During that time, the monitor does not really watch anything. A monitor resets when one of these items changes:

- its timezone;
- its mode (`anomaly_engine` ⇄ `fixed_thresholds`);
- its schedule (type, time of day, minute of hour, or delay);
- its `metric_aggregation`, or the column or `top_k_limit` of a `category_distribution`;
- its time-partitioning expression or interval;
- its segmentation.

The mode, the `metric_aggregation`, the `category_distribution` column, the partitioning expression and the segmentation cause a reset only if the monitor has an `id:`. If the monitor has no `id:`, these items are part of its identity. Then the same edit replaces the monitor, and a replacement is worse.

### Test re-run

A test re-run discards nothing. A test has no learned state. The plan only tells you that the test runs again. The test is re-armed and runs immediately, not at its next scheduled time.

- A test is re-armed when its recurrence, its severity, its evaluators or its template body change. The template body is any test-specific field, for example the columns, the `values` of an `accepted_values`, or the bounds of a `min_max`.
- A test with no `schedule:` runs from a trigger outside `synqcli`. It is not re-armed. It runs at its next external trigger.
- A test loses data only on a replacement (§ 6). A new id gives a new check entity, so the issues and the error runs of the test are lost. An `id:` prevents the replacement. It does not prevent the re-run.

No flag prevents a reset, and you cannot deploy the change without the reset. You can accept the reset, or you can keep the field as it is. Thus find the reset in the plan, and tell the person before you confirm.

---

## 8. Refusals, and what each one means

### "managed by other configs": the deploy is refused

```
🚫 2 monitors managed by other configs.
   - Monitor ID: 7f3b…, Managed by namespace: team-platform (remove it from this config, or add take_over_from: team-platform to take it over)
```

This is the ownership gate. It is the only condition that refuses a deploy. Your file declares a check that exists and that belongs to a different namespace. If two configs declared one check, each deploy would undo the changes of the other. Thus the tool stops.

The gate stops the full run, not only that namespace. It also stops `--dry-run`. The run prints no plan for any namespace until you resolve the conflict.

Try these steps in order:

1. Check if the namespace in your file is wrong. The message names the namespace that owns the check. If your file must declare that namespace, correct `namespace`. Then the conflict is resolved.
2. Stop the declaration of the check. If the check belongs to the other config, remove it from your config. This is usually the correct answer.
3. If the check must move, take it over. Set `id:` to the UUID of the check (`export` writes it). Add `take_over_from: <namespace>` with the namespace from the message. The check keeps its id and its history. See "Take over a check" in the [README](README.md). Then remove the check from the old config, or deploy both configs in one run.

The choice of the config that owns a check is a team decision. Ask the owner of the config. Do not edit the file of the other team.

### "Managed by API (No Config)" and monitors created in the app: not refused

The plan shows both under their own headings, and neither stops the deploy. Both are adoptions. Your config can declare a check that someone created in the web app, or with the API and no namespace. Then your namespace takes the check. After that, the check belongs to your namespace. If a later deploy does not declare the check, that deploy deletes it.

Usually you want this result, but the adoption is silent and one-way. If someone maintains a check in the UI on purpose, a config that declares the check takes it from that person.

### Everything else that stops a run

| Refusal | What it means |
|---|---|
| An entity id could not be resolved | § 2: the asset is unknown, or you are on the wrong workspace |
| An entity id resolved to multiple entities | § 2: use one of the full paths it lists |
| An entity id has no warehouse table or view to monitor | § 2: it names an asset that is not a table; use the table or view itself |
| Duplicate checks | Two entries in the file have the same identity. Give them different columns, expressions or ids |
| A validation error | The message names the field. Check it against the schema |
| A field is rejected as unknown | Unknown keys are errors, not warnings. Usually a misspelling, or a v1beta1 field in a v1beta2 file |
| A parse error in a file you did not mean to deploy | `deploy` with no arguments reads every `.yaml` and `.yml` in the working directory. Pass files explicitly |

The run collects these errors from all files and namespaces and reports them together. Then the run exits and deploys nothing. Fix all of them in one pass.

---

## 9. Running it non-interactively

```bash
synqcli deploy config.yaml --dry-run
synqcli deploy config.yaml --auto-confirm
```

Credentials, in order of precedence:

1. The `--client-id` / `--client-secret` flags.
2. `QUALITY_CLIENT_ID` / `QUALITY_CLIENT_SECRET`, or a pre-issued `QUALITY_TOKEN`.
3. A `.env` file in the working directory.
4. A cached browser login.

Client credentials have priority over a cached login. Thus the last person who logged in has no effect on CI. `synqcli auth login --coalesce [--organization <org-id>]` caches a login with your Coalesce account. That credential has your Coalesce Quality roles in the workspace of the organization. It does not have consented permissions.

- Select the deployment by name with `--region eu|us|au`. For a self-hosted deployment, use `--endpoint`. `synqcli auth login` remembers the choice, and `synqcli auth use <region>` changes it. Thus later commands need no flag.
- A wrong region is the mistake with the highest cost here. The run reconciles a workspace that does not declare your checks, and a reconcile deletes.
- Before you write, confirm the target. Each `deploy` and `export` prints the workspace that it connected to before it does anything. Read that line.
- Set `--log-file` or `$QUALITY_LOG_FILE` to get a JSONL execution log. The log has one record per phase, per namespace result and per error. Parse this log, not the formatted output. Each `namespace_result` record lists the checks that changed. See "Execution log" in the [README](README.md).
- Exit code `0` means that the command did what it said. Exit code `1` means that it did not. The causes of `1` are a failed deploy or export, a mistyped flag, an unknown command, a missing argument, or an unusable `--region` / `--endpoint`. Thus a CI step that checks the status also finds an invocation that an older `synqcli` does not understand.
- A cancelled namespace is not a failure. If you decline the prompt, the run exits `0`. `--dry-run` also exits `0`, with or without changes. If a CI gate needs "nothing to deploy", read the log file, not the status.

---

## 10. `advisor`: propose tests for an asset

`advisor` asks a model to suggest tests for an entity. It can write the tests into a config:

```bash
synqcli advisor \
  --entity-id "ch-prod::default::orders" \
  --instructions "Suggest data quality tests for this table" \
  --output ./suggested
```

- `--output` is a directory. `advisor` writes one file per entity into it. If a file exists, `advisor` skips it, unless you pass `--force`.
- You can repeat `--entity-id`.
- `--columns` makes the scope smaller. `--instructions-file` reads a long prompt from a file. `--severity` sets the default severity. `--namespace` sets the namespace that `advisor` writes into.
- `--connections` lets `advisor` profile the warehouse. With this flag, `advisor` proposes real `accepted_values` and real bounds, not guesses.

Review the output before you deploy it. The safe order is `--output`, then read the files, then `deploy --dry-run`. `advisor` only proposes tests. It does not know what the workspace already has.

Specific instructions give better results. These examples work:

```
This is an orders table. Suggest tests for:
- Order ID uniqueness
- Required fields: customer_id, order_date, total_amount
- Amount validation (total_amount >= 0)
- Date consistency (order_date <= ship_date)
- Status values should be: pending, processing, shipped, delivered, cancelled
```

```
This is financial transaction data. Suggest tests for:
- Transaction ID must be unique
- Amount must be non-negative
- Currency code should be valid ISO 4217
- Created timestamp must not be in the future
- Account IDs must not be null
```

```
This is time series data. Suggest tests for:
- Timestamp freshness, within the expected arrival interval
- Volume monitoring, to detect missing periods
- Metric value ranges
- No duplicate timestamps per entity
```

---

## 11. What each command costs

- `schema`: free and offline. No credentials and no API call.
- `auth status`: reads only local files. No network.
- `export`: reads the workspace, and is cheap. It refuses to overwrite an existing output file, so give it a new path.
- `deploy --dry-run`: resolves each entity id and compares the file with the workspace. It is cheap, and always recommended.
- `deploy`: writes. The cost is the scope of the changes, not the runtime. It creates, updates and deletes in one pass.
- `advisor`: one model call per entity, plus reads of warehouse metadata. With `--connections`, it also runs profiling queries on the warehouse. It is the only command with a significant cost per run. Limit it with `--entity-id` and `--columns`.
- `upgrade`: replaces this binary with the latest release. It verifies the new binary against the `checksums.txt` of the release. `upgrade --check` reports what it would do and changes nothing. Neither command changes the workspace.

Approximately once a day, `synqcli` shows a notice about a newer release on stderr. The notice does not show when an agent runs `synqcli`, when the output is not a terminal, in CI, or in a container. Thus the notice is never in output that you parse. Set `QUALITY_NO_UPDATE_CHECK=1` to disable it.

---

## 12. Never do these

- If you did not write the config of a workspace, never run `deploy` on it before you read a `--dry-run`. A deploy is a reconcile, so an incomplete file causes deletes.
- Never guess a `namespace`. A typo does not make the run smaller. It is a request to delete.
- Never export the full workspace under one namespace and then deploy the export. `export --namespace` sets a label. It does not filter (§ 3).
- Never invent a UUID for an `id:`. A name of your own is the supported address (§ 6). An invented UUID addresses nothing. On an entity-anchored `table_stats` monitor, it adopts a rule that does not exist. Copy a UUID only from `export` or from the app.
- Never assume that a rename only changes the name. Compare it with § 6. Read the replacement line and the delete list in the plan.
- Never confirm a monitor reset yourself. If the plan says that a monitor resets, tell the person and let the person decide. You cannot recover the discarded baseline. A test that "will run again" discards nothing and needs no pause.
- Never use a config on a workspace that you did not confirm. Run `auth status`, and read the workspace line that the command prints.
- Never edit the schema or the CLI reference by hand. Both are generated.

---

## 13. Owners, data products and domains

`dataproducts`, `domains` and `owners` reconcile like checks. A deploy deletes each object that the namespace owns and that no config declares. The format is in "Owners, data products and domains" in the [README](README.md). The `domains` key needs `synqcli` 0.13.0 or newer. An older release ignores the key and reports no changes. These rules are different from the rules for checks:

- The map key is the slug, and the slug is the address. A new slug replaces the object. To keep an object under a new slug, add its `id:`.
- As for checks, `deploy` refuses an object of another namespace. Here a take over in place exists: `id:` plus `take_over_from: <namespace>`. Never add `take_over_from` on your own decision to avoid the refusal. It takes the object from another team, so ask the person first.
- With `--auto-confirm`, a plan with a take over stops, unless `--allow-take-over` is set. Set the flag only for a take over that the person asked for.
- An absent key keeps the stored value. To set a key back to its default, declare the default. `severities: []` means no failure alerts.
- The overlap warning is only advice. One asset can have two owners. Report the warning. Do not "fix" it with a delete of ownerships.
- If an email in `users` is not a workspace member, the plan fails. Do not remove the email. Ask who the person is.
- Domain `members` set who sees a domain in the app. An absent `members` keeps the stored members. `members: []` removes all of them. Never add or remove a member that the person did not ask for.
- The plan refuses a cycle of domain `parent` and `domains` links. It also refuses the delete of a domain that still has a sub-domain. Fix the config. Do not move or delete a sub-domain of another namespace on your own decision.
- To put existing objects under a config, run `export --namespace=<ns> --dataproducts --domains --owners` into a new file. As for checks, `--namespace` sets a label and does not filter (§ 3). Read the warnings. If the export has an object of another namespace, the deploy stops until you remove that object.

---

## 14. When something looks wrong

| Symptom | Cause |
|---|---|
| The plan deletes checks you did not expect | A wrong `namespace`, or a file that does not have all that the namespace already owns. Export first |
| The command does not continue and prints nothing more | It waits for an answer to the confirmation prompt. Use `--dry-run`, or `--auto-confirm` |
| A check was created again instead of updated | Its address changed (a renamed `id:`, another entity, another `type`), or it has no `id:` and a field of its content changed. § 6 |
| A monitor updated but lost its baseline | A reset, § 7 |
| "managed by other configs" refuses everything | The ownership gate, § 8 |
| An entity id does not resolve | § 2. Check the workspace before the spelling |
| A check created in the app is now in your plan | Adoption, which is expected and one-way, § 8 |
| `deploy` reports errors in YAML that you did not write | With no file arguments, it reads the working directory. Pass files explicitly |
| Nothing deploys and the status is still `0` | The prompt was declined, or `--dry-run` was set |
| An owner, a data product or a domain "belongs to namespace" another one | Another config owns it, § 13. Ask before a take over |
| A take over stops a CI run | `--auto-confirm` without `--allow-take-over`, § 13 |

The full command and flag reference is generated from the CLI and published as the [CLI reference](https://docs.synq.io/monitors/cli). For what the YAML declares and why, start with [Monitors as code](https://docs.synq.io/monitors/monitors-as-code). For the test types in detail, see [SQL tests](https://docs.synq.io/monitors/sql-tests) and [Deployment rules](https://docs.synq.io/monitors/deployment-rules).
