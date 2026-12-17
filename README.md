# Coalesce Quality CLI (`synqcli`)

Command-line tool for managing data quality tests, monitors, deployment rules, owners and
data products on [Coalesce Quality](https://synq.io).

`AGENTS.md`, shipped beside the binary, is the operating guide: the deploy
loop, what a reconcile deletes, how to confirm which workspace you are pointed at,
and what each command costs. It is written for a coding agent that runs the tool, and
it is also published at
[docs.synq.io/monitors/agent-workflow](https://docs.synq.io/monitors/agent-workflow).
This README covers what the tool is and how a config is structured.

## Features

- `deploy`: deploy data quality tests, monitors, deployment rules, data products and owners from YAML configuration files
- `advisor`: get suggestions for data quality tests from an AI model, based on your schema
- `export`: export existing monitors, tests, deployment rules, data products and owners to YAML

Reference documentation:

- [Every command and flag](https://docs.synq.io/monitors/cli), generated from this CLI
- [The YAML configuration format](https://schemas.synq.io/synq-monitors/v1/config.schema.json), field by field ([rendered](https://schemas.synq.io/synq-monitors/v1/config.html))
- [Defining monitors in code](https://docs.synq.io/monitors/monitors-as-code) and [SQL tests](https://docs.synq.io/monitors/sql-tests) on the documentation site
- [`README_SQL_TESTS.md`](README_SQL_TESTS.md) for the SQL-test YAML in depth

## Installation

### macOS — Homebrew

```bash
brew install getsynq/tap/synqcli
```

After that, upgrade with `brew upgrade synqcli`. Homebrew owns the binary once it installs it,
so `synqcli upgrade` does not replace it and tells you to use Homebrew.

### macOS and Linux — release archive

The archive file name contains the version, so find the version first. GitHub
redirects `/releases/latest` to the tag of the newest release. This needs no API
token and no login:

```bash
VERSION=$(curl -fsSLI -o /dev/null -w '%{url_effective}' \
  https://github.com/getsynq/synqcli/releases/latest | sed 's#.*/v##')
OS=$(uname -s | tr '[:upper:]' '[:lower:]')          # darwin or linux
ARCH=$(uname -m | sed 's/x86_64/amd64/; s/aarch64/arm64/')

curl -fL "https://github.com/getsynq/synqcli/releases/download/v${VERSION}/synqcli_${VERSION}_${OS}_${ARCH}.tar.gz" \
  | tar -xz
sudo mv synqcli /usr/local/bin/
```

To pin a version instead, set `VERSION` by hand from the
[releases page](https://github.com/getsynq/synqcli/releases).

Builds are published for macOS and Linux on both amd64 and arm64, and every
release ships a `checksums.txt` (`sha256sum -c checksums.txt --ignore-missing`).

### Windows

Download `synqcli_<version>_windows_amd64.zip` (or `_arm64`) from the
[releases page](https://github.com/getsynq/synqcli/releases) and extract
`synqcli.exe` to your PATH.

### Upgrading

```bash
synqcli upgrade --check      # what it would do, without doing it
synqcli upgrade
```

`upgrade` resolves the latest release, downloads the archive for this platform,
verifies it against the release's `checksums.txt`, and runs the new binary once to
check that it works on this machine before it replaces anything. If you cannot
write to the directory of the binary (often the case for `/usr/local/bin`), it says
so and changes nothing. Run it again with `sudo`. If a package manager installed the
binary, `upgrade` leaves it to that package manager and tells you so. For a Homebrew
install, use `brew upgrade synqcli`.

`synqcli` also tells you about a newer release on stderr, at most once a day. This
check reads a tag from a public GitHub URL. It sends only the tool name and version,
with no credentials and nothing about your workspace or identity. It never delays the
command it runs beside and never reports its own failure, so a machine with no route
to the internet behaves exactly like one that is up to date. It is silent in CI,
when output is not a terminal, and inside a container or a Kubernetes pod. To
switch it off everywhere:

```bash
export QUALITY_NO_UPDATE_CHECK=1     # DO_NOT_TRACK=1 has the same effect
```

## Configuration

### API Credentials

For interactive use, log in through the browser once:

```bash
synqcli auth login             # EU, the default deployment
synqcli auth login --region us # or au
synqcli auth login --coalesce  # with your Coalesce account
synqcli auth status
```

The credential is cached under `~/.synq/oauth/` and shared with the other Coalesce
Quality CLIs, so later commands need no flag. The login records which deployment it
authenticated against.

For CI, set client credentials via environment variables:

```bash
export QUALITY_CLIENT_ID="your-client-id"
export QUALITY_CLIENT_SECRET="your-client-secret"
export QUALITY_REGION="eu"     # eu (default), us, or au
```

Or create a `.env` file in your project root:

```bash
QUALITY_CLIENT_ID=your-client-id
QUALITY_CLIENT_SECRET=your-client-secret
QUALITY_REGION=eu
```

Or use command-line flags (highest priority):

```bash
synqcli deploy --client-id="your-id" --client-secret="your-secret" --region=eu
```

Pass `--endpoint` (or `QUALITY_API_ENDPOINT`) instead of `--region` to reach a staging
or self-hosted deployment.

The priority order is: client credentials (flags > environment variables > `.env`) > a
pre-issued `QUALITY_TOKEN` > the cached browser login. The CI paths win on purpose,
so a new browser login cannot change what an existing pipeline authenticates as.

#### API client permissions

An API client used for CI needs these permissions in Coalesce Quality:

| Command | Permissions |
|---|---|
| `synqcli deploy --dry-run` and `synqcli deploy` | Read Monitors, Read SQL Tests or Edit SQL Tests, Edit Automatic Monitors or Edit Deployment Rules, Read Entities or Edit Entities |
| `synqcli deploy` that creates, changes or deletes monitors | also Edit Custom Monitors |
| `synqcli deploy` that creates, changes or deletes SQL tests | Edit SQL Tests instead of Read SQL Tests |
| `synqcli deploy` that creates, changes or deletes SQL test deployment rules | also Edit SQL Tests or Edit Deployment Rules |
| `synqcli deploy` of a config with `dataproducts` | also Read Data Products |
| `synqcli deploy` of a config with `domains` | also Read Domains. Read Users finds the users of `members` |
| `synqcli deploy` of a config with `owners` | also Read Owners and Read Ownership. Read Users checks the `users` contacts |
| `synqcli deploy` that creates, changes or deletes data products, domains, owners or ownerships | also Edit Data Products, Edit Domains, Edit Owners or Edit Ownership, for each kind that changes |
| `synqcli deploy` that adds or removes domain members | also Assign Users |

Every deploy needs the read permissions, also a `--dry-run`, because it first plans the changes.
The plan needs Edit Automatic Monitors or Edit Deployment Rules even when your config has no deployment rules.
The plan lists SQL tests too, so it needs Read SQL Tests or Edit SQL Tests even when the config has none.
It needs Read Entities to resolve the entities your config names.
A deploy that only creates or changes monitors also works with Edit Custom SQL Monitors
instead of Edit Custom Monitors. A deploy that deletes a monitor needs Edit Custom Monitors.
A monitor with a `sql_source` also needs Edit Custom SQL Monitors.
A deploy also lists the data products, domains and owners of each namespace, to delete what a config removed.
If the client cannot read a kind that no config of the namespace declares, the deploy skips that kind
and prints a notice.

When the token of a client credential or `QUALITY_TOKEN` lacks one of these,
`synqcli deploy` lists every missing permission in a highlighted block at the end of a
`--dry-run`, before the confirmation of a deploy, at the end of a deploy with nothing
to apply, and again at the end of a failed deploy. A deploy checks the edit permissions only for the changes its plan has, so a
deploy with nothing to apply checks only the read permissions. It writes the same list
to `--log-file` and continues. The command itself is never blocked by this check.

A permission cannot be added to an existing client. Create a new client with the
Coalesce Quality CLI package under Settings > API > Add client, replace the client id and secret
in your CI secrets, then delete the old client.

### Advisor Credentials

The `advisor` command calls an OpenAI-compatible API. Set `OPENAI_API_KEY`:

```bash
export OPENAI_API_KEY="your-api-key"
```

To use another endpoint, set `OPENAI_BASE_URL`. To select the model, set `OPENAI_MODEL`:

```bash
export OPENAI_API_KEY="your-api-key"
export OPENAI_BASE_URL="https://your-endpoint.com/v1"
export OPENAI_MODEL="your-model-name"
```

To use models hosted on AWS Bedrock, Azure or another provider, run an OpenAI-compatible proxy such as [LiteLLM](https://docs.litellm.ai/) in front of the provider. Then set `OPENAI_BASE_URL` to the proxy and `OPENAI_MODEL` to a model name that the proxy serves.

### DWH Connection (Optional)

With a warehouse connection, the advisor profiles your data before suggesting tests, so it can propose real accepted values and real bounds instead of guesses. Pass a connections file with `--connections`.

The file uses the same `connections:` format as the Coalesce Quality DWH agent, and supports every warehouse the agent does: BigQuery, Snowflake, Databricks, Redshift, Postgres, MySQL, ClickHouse, Trino, SQL Server, Oracle, Microsoft Fabric and Athena. Every field of every warehouse is in the [configuration reference](https://schemas.synq.io/synq-dwh/v1/config.html).

```yaml
# connections.yaml
connections:
  my-postgres:
    postgres:
      host: localhost
      port: 5432
      database: mydb
      username: user
      password: ${PG_PASSWORD}
```

`${VAR}` is replaced with the environment variable of that name, so secrets can stay out of the file. A `*_file` field, such as `private_key_file`, is read relative to the connections file.

#### Snowflake

**Password:**
```yaml
connections:
  my-snowflake:
    snowflake:
      account: myaccount.us-east-1     # Account identifier, with the region if your account needs it
      warehouse: COMPUTE_WH
      role: ANALYST
      username: myuser
      password: ${SNOWFLAKE_PASSWORD}
      databases: ["PROD", "DEV"]       # Optional: limit to these databases
      use_get_ddl: true                # Optional: read view definitions with GET_DDL
```

**Key pair:**
```yaml
connections:
  my-snowflake-key:
    snowflake:
      account: myaccount.us-east-1
      warehouse: COMPUTE_WH
      role: ANALYST
      username: myuser
      private_key_file: ./rsa_key.p8
      private_key_passphrase: ${SNOWFLAKE_KEY_PASSPHRASE}   # Only if the key is encrypted
      databases: ["PROD"]
```

**SSO in the browser (`externalbrowser`):**

If your organization signs in to Snowflake through an identity provider (Okta, Microsoft Entra ID and so on), let the advisor open the browser:

```yaml
connections:
  my-snowflake-sso:
    snowflake:
      account: myaccount.us-east-1
      warehouse: COMPUTE_WH
      role: ANALYST
      username: myuser@company.com     # Your SSO username or email
      auth_type: externalbrowser
      databases: ["PROD"]
```

The first connection opens your default browser for the SSO sign-in. The token Snowflake returns is cached in your operating system's credential store (Keychain on macOS, Credential Manager on Windows; on Linux a file, which you have to opt in to), so later connections reuse it until it expires, after about four hours. Then the browser opens again.

This needs ID token caching enabled on the Snowflake account, and your identity provider set up in Snowflake:

```sql
ALTER ACCOUNT SET ALLOW_ID_TOKEN = TRUE;
```

```bash
synqcli advisor \
  --entity-id "snowflake::PROD::ANALYTICS::ORDERS" \
  --instructions "Suggest data quality tests" \
  --connections ./connections.yaml
```

#### The older formats

Earlier releases read a list of connections, and environment variables for a single one. Both still work, but only for BigQuery, Postgres, MySQL, Snowflake with a password, ClickHouse, Redshift and Databricks, and they won't learn new warehouses or options. Move to the `connections:` format above when you can.

```yaml
# connections.yaml, list format
- id: my-postgres
  type: postgres
  host: localhost
  port: 5432
  database: mydb
  username: user
  password: pass
```

```bash
# Environment variables, used when --connections is not given
export DWH_TYPE="postgres"           # postgres, mysql, bigquery, snowflake, clickhouse, redshift or databricks
export DWH_HOST="localhost"
export DWH_PORT="5432"
export DWH_DATABASE="mydb"
export DWH_USERNAME="user"
export DWH_PASSWORD="pass"
```

---

## Commands

### Deploy

Deploy data quality tests, monitors, deployment rules, data products and owners from YAML configuration files.

```bash
synqcli deploy [FILES...] [flags]
```

#### How It Works

1. If you give no files, it finds all `.yaml` files in the current directory.
2. It parses the YAML files and converts them to the API format.
3. It resolves the short entity ids in the YAML to full asset paths.
4. It shows the configuration changes and the delta (creates, updates, deletes).
5. It asks for confirmation, unless you pass `--auto-confirm`.
6. It applies the configuration changes.

#### Examples

```bash
# Deploy specific files
synqcli deploy tests.yaml monitors.yaml

# Deploy all YAML files in current directory
synqcli deploy

# Deploy all YAML files recursively
synqcli deploy **/*.yaml

# Preview changes without deploying (dry run)
synqcli deploy --dry-run

# Deploy with auto-confirmation (for CI/CD)
synqcli deploy --auto-confirm

# Deploy only specific namespaces
synqcli deploy --namespace=data-team-pipeline

# Deploy with debug output
synqcli deploy -p  # prints protobuf messages in JSON format
```

#### Flags

`synqcli deploy --help`, or the [CLI reference](https://docs.synq.io/monitors/cli#synqcli-deploy).

#### Execution log

`--log-file <path>` (or `$QUALITY_LOG_FILE`) writes one JSON object per line. The `namespace_result` record has one group per resource kind: `monitors`, `sql_tests`, `deployment_rules` and `sql_test_deployment_rules`. Each group has `created`, `updated` and `deleted` lists of objects, and `unchanged`, a count. An empty list is `[]`.

The same record has a `governance` object with the groups `dataproducts`, `domains`, `owners` and `ownerships`. Each group has `created`, `updated`, `taken_over` and `deleted` lists of `{slug, id, title}` objects, and `unchanged`. A taken over object also has `from`, its namespace before the deploy. `governance.warnings` lists the overlaps with other owners. `governance` is `null` for a namespace with no plan of these kinds.

```json
{"ts":"2026-01-15T10:00:00Z","level":"info","event":"namespace_result","data":{"namespace":"data-team","monitors":{"created":[{"path":"ch-prod.default.orders","type":"freshness","name":"Orders Table Freshness","id":"3f1c0a52-8d1e-4b7a-9c52-6a1f0e2d7b10"}],"updated":[],"deleted":[],"unchanged":4},"sql_tests":{"created":[],"updated":[],"deleted":[],"unchanged":0},"deployment_rules":{"created":[],"updated":[],"deleted":[],"unchanged":0},"sql_test_deployment_rules":{"created":[],"updated":[],"deleted":[],"unchanged":0},"validation_errors":0,"cancelled":false}}
```

Each entry has these keys:

- `path`: the resource path of the asset the check is on. It is empty when the asset has no path, and for a rule that selects by query or by data product.
- `identifier`: the asset's identifier as compact JSON. It is present only when the asset is not given by a path.
- `type`: the monitor type (the same name as in the YAML), the SQL test type, or for a rule how it selects (`query`, `static`, `exclusive_query`, `exclusive_static`, `product`).
- `name`: the name of the monitor or test, or the title of a rule. It can be empty for a rule that selects one asset. For a rule that selects a data product and has no title, it is the product id.
- `query`: the selection of a rule. It is present only for a rule that selects by query.
- `id`: the id of the check or rule.

A `deleted` entry describes the item as it is now in the workspace. An `updated` entry describes it as your config declares it. A monitor that is replaced appears in `deleted` under its old id and in `created` under its new id.

---

### Advisor

Get suggestions for data quality tests from an AI model, based on your table schema.

```bash
synqcli advisor [flags]
```

#### How It Works

1. It reads the table schema, the existing checks and the code from Coalesce Quality.
2. If a DWH connection is configured, it profiles the columns to find the actual values, the min/max bounds and the null rates. This step is optional.
3. The AI model reads the schema (and the profiling results) and suggests tests.
4. It returns JSON (the default) or writes YAML files to the directory you give.
5. If you ask for it, it deploys the generated tests at once.

#### Examples

```bash
# Get suggestions for a single entity (outputs JSON)
synqcli advisor \
  --entity-id "postgres::public::users" \
  --instructions "Suggest basic data quality tests"

# Generate YAML files for multiple entities
synqcli advisor \
  --entity-id "postgres::public::users" \
  --entity-id "postgres::public::orders" \
  --entity-id "postgres::public::products" \
  --instructions "Suggest comprehensive tests for e-commerce tables" \
  --output ./generated-tests

# Use instructions from a file
synqcli advisor \
  --entity-id "snowflake::analytics::customers" \
  --instructions-file ./test-instructions.txt \
  --output ./tests

# Generate and deploy in one step
synqcli advisor \
  --entity-id "bigquery::dataset::events" \
  --instructions "Suggest freshness and volume monitors" \
  --output ./tests \
  --deploy \
  --auto-confirm

# Customize namespace and severity
synqcli advisor \
  --entity-id "postgres::public::transactions" \
  --instructions "Suggest tests for financial data" \
  --output ./tests \
  --namespace "finance-team" \
  --severity "ERROR"

# Force overwrite existing files
synqcli advisor \
  --entity-id "postgres::public::users" \
  --instructions "Suggest tests" \
  --output ./tests \
  --force

# With DWH connection for data profiling (discovers actual values)
synqcli advisor \
  --entity-id "postgres::public::users" \
  --instructions "Suggest accepted_values tests for enum-like columns" \
  --connections ./connections.yaml \
  --output ./tests

# DWH connection via environment variables
DWH_TYPE=postgres DWH_HOST=localhost DWH_DATABASE=mydb \
  synqcli advisor \
  --entity-id "postgres::public::users" \
  --instructions "Suggest min/max tests based on actual data ranges"

# Verbose mode to see AI reasoning and tool calls
synqcli advisor \
  --entity-id "postgres::public::users" \
  --instructions "Suggest tests" \
  --connections ./connections.yaml \
  --verbose

# Filter suggestions to specific columns (comma-separated)
synqcli advisor \
  --entity-id "postgres::public::users" \
  --columns "status,email,role" \
  --instructions "Suggest accepted_values tests for these columns"

# Filter to specific columns (multiple flags)
synqcli advisor \
  --entity-id "postgres::public::orders" \
  --columns status \
  --columns priority \
  --columns region \
  --instructions "Suggest tests for these enum-like columns" \
  --output ./tests
```

#### Flags

`synqcli advisor --help`, or the [CLI reference](https://docs.synq.io/monitors/cli#synqcli-advisor).

---

### Export

Export existing monitors, tests, deployment rules, data products and owners to YAML format.

```bash
synqcli export [flags] <output-file>
```

#### Examples

```bash
# Export all app-created monitors
synqcli export --namespace=exported-monitors output.yaml

# Export monitors for a specific table
synqcli export \
  --namespace=orders-monitors \
  --monitored="bq-prod.dataset.orders" \
  output.yaml

# Export monitors from multiple tables
synqcli export \
  --namespace=sales-monitors \
  --monitored="bq-prod.dataset.orders" \
  --monitored="bq-prod.dataset.customers" \
  output.yaml

# Export all monitors (including API-created)
synqcli export --namespace=all-monitors --source=all output.yaml

# Export monitors from a specific integration
synqcli export \
  --namespace=dbt-monitors \
  --integration="dbt-cloud-prod" \
  output.yaml
```

`--source=api` and `--source=all` can export checks that another config deploys. A deploy of the
file refuses them, so the export names their namespaces in a warning. Remove them from the file
before the deploy. An entity `id` is the short SQL name of the table only if that name finds one
table. Else the export writes the full entity id.

#### Selective export by resource type

By default `export` writes every resource type (custom monitors, SQL tests,
deployment rules and SQL test deployment rules). Use `--type` (repeatable) to narrow
the export. If you pass an ID-scoped flag, the export picks the type from it.

```bash
# Only SQL tests
synqcli export --type=sql-tests generated/tests.yaml

# SQL tests + deployment rules, no custom monitors
synqcli export --type=sql-tests --type=deployment-rules generated/tests_and_rules.yaml

# One specific test (auto-narrows to --type=sql-tests)
synqcli export --sql-test=<test-uuid> generated/one_test.yaml

# All monitors plus one specific test (a union: an explicit --type widens, it does not restrict)
synqcli export --type=monitors --sql-test=<test-uuid> generated/mix.yaml
```

The two kinds of deployment rule export differently, because each supports a
different kind of selection:

- SQL test deployment rules (`--type=sql-test-deployment-rules`) are
  query-based, and are written to the `deployment_rules` list as
  `type: sql_tests` entries.
- Monitor deployment rules (`--type=deployment-rules`) are written as
  single-asset `table_stats` monitors under the entity they cover. Their
  query-based form is authoring-only and is not exported.

`--monitored` and `--integration` narrow monitors and SQL tests. They do not
narrow a query-based rule: it carries no asset path of its own, and what its
selection matches is resolved server-side. An export that passes them therefore
still writes every SQL test deployment rule in the workspace, and says so. Use
`--sql-test-deployment-rule=<rule-uuid>` to pick specific rules, or leave the type
out with `--type`.

#### Export data products, domains and owners

`--dataproducts`, `--domains` and `--owners` add the data products, the domains with their members,
and the owners with their ownerships, that were created in the app or over the API. They need
`--namespace`. Without `--type` or an ID-scoped flag, the export holds only these kinds.

```bash
synqcli export --namespace=governance --dataproducts --domains --owners governance.yaml
```

- Each object gets its UUID as `id:`, so a deploy of the file keeps it. The slug comes from the title.
- Every alert key of an ownership is written, so the plan shows a later app edit of each key.
- An ownership that selects a data product of the same export names it by its slug, else by its UUID.
  A domain names its parent, its domains and its data products the same way.
- Each domain gets `members`, the emails of its members. If the client has no Read Users
  permission, or a member has no email, the domain gets no `members` key, and a deploy keeps
  its stored members. A warning names these domains.
- A domain can still reference a data product that was deleted. The export leaves that reference out,
  and a warning names the domain. A deploy of the file then removes the reference.
- An object that already belongs to another namespace gets a warning. Remove it from the file, or
  take it over (see [Take over an object](#take-over-an-object)).

A deploy of the export shows no change except that it stores the namespace on each object, and that it
removes the references to deleted data products.

#### Flags

`synqcli export --help`, or the [CLI reference](https://docs.synq.io/monitors/cli#synqcli-export).

---

## YAML Configuration Format

`synqcli` uses the v1beta2 YAML format for defining tests and monitors.

### Basic Structure

```yaml
version: v1beta2
namespace: my-project

defaults:
  severity: WARNING

entities:
  - id: postgres::public::users
    tests:
      - type: not_null
        description: Ensure critical user identifiers are always present
        columns: [user_id, email]
    monitors:
      - type: table_stats
        metrics: [ROW_COUNT, DELAY]
```

### Complete Example

```yaml
# yaml-language-server: $schema=https://schemas.synq.io/synq-monitors/v1/config.schema.json
version: v1beta2
namespace: data-team-pipeline

defaults:
  severity: ERROR
  schedule:
    type: daily
    query_delay: 2h
  mode:
    anomaly_engine:
      sensitivity: BALANCED

entities:
  - id: bq-prod.dataset.orders
    time_partitioning_column: created_at

    tests:
      # Ensure critical columns are never null
      - type: not_null
        description: Order ID, customer ID and total amount are required for all orders
        columns:
          - order_id
          - customer_id
          - total_amount

      # Ensure order_id is unique
      - type: unique
        description: Each order must have a unique identifier
        columns: [order_id]

      # Validate status values
      - type: accepted_values
        description: Order status must be one of the valid workflow states
        column: status
        values: [pending, processing, shipped, delivered, cancelled]

      # Ensure amounts are positive
      - type: min_value
        description: Order amounts cannot be negative
        column: total_amount
        min_value: 0

      # Business rule: ship_date must be after order_date
      - type: relative_time
        description: Ship date must be on or after order date
        column: ship_date
        relative_column: order_date

    monitors:
      # Table health: row count, freshness and change delays
      - type: table_stats
        metrics: [ROW_COUNT, DELAY, VOLUME_CHANGE_DELAY]
        severity: ERROR
        sensitivity: BALANCED

      # Volume monitoring segmented by region
      - id: orders_by_region
        type: volume
        segmentation:
          expression: region
        filter: "region IN ('US', 'EU', 'APAC')"

      # Field statistics monitoring
      - id: order_stats
        type: field_stats
        columns:
          - total_amount
          - column: discount_amount
            metrics: [PCT_NULL, MEAN]

  - id: bq-prod.dataset.customers
    tests:
      - type: not_null
        description: Customer ID and email are required for all customers
        columns: [customer_id, email]

      - type: unique
        description: Email addresses must be unique across all customers
        columns: [email]

      - type: business_rule
        description: Updated timestamp must be on or after creation timestamp
        sql_expression: "created_at > updated_at"
```

### Schema Reference

Reference the JSON schema in your YAML files for IDE autocompletion and validation:

```yaml
# yaml-language-server: $schema=https://schemas.synq.io/synq-monitors/v1/config.schema.json
version: v1beta2
```

The published schema always describes the current release. To pin the schema to the
CLI version you deploy with, write it out and reference the local file instead:

```bash
synqcli schema > schema.json
```

```yaml
# yaml-language-server: $schema=./schema.json
version: v1beta2
```

A rendered, browsable version of the same schema is at
<https://schemas.synq.io/synq-monitors/v1/config.html>.

---

## Query-based deployment rules

A monitor or test under an `entities[].id` targets a single asset. To cover many assets
by a rule instead of listing each one, author
[query-based deployment rules](https://docs.synq.io/monitors/deployment-rules) at the
top level with a ResolverQL selection string. This is the same selection that the app and
the API use. New assets that match are covered automatically, with no YAML edit.

`type` says what the rule deploys: `table_stats` deploys monitors, `sql_tests` deploys
SQL tests. Both kinds live in the same `deployment_rules` list.

```yaml
# yaml-language-server: $schema=https://schemas.synq.io/synq-monitors/v1/config.schema.json
version: v1beta2
namespace: "data-team-pipeline"

# Inclusion: deploy monitors to every matching asset (full config).
deployment_rules:
  - name: snowflake tables row-count and delay
    type: table_stats
    resolver_ql: with_type("table", filter=with_platform("snowflake"))
    severity: ERROR
    sensitivity: RELAXED
    metrics:
      - ROW_COUNT
      - DELAY

# Exclusion: remove matching assets from coverage. Only a selection, with no
# metrics/severity/sensitivity (those describe how to monitor, not what to skip).
deployment_exclusions:
  - name: exclude staging tables
    type: table_stats
    resolver_ql: with_type("table", filter=with_tag("staging"))
```

Notes:

- `name` is required on every rule and exclusion, and it is the rule's identity
  within its namespace. An edit to the `resolver_ql`, the `metrics` or the `sensitivity`
  updates the rule in place, and a rename replaces it. Change the query as often as you
  need, and keep the `name`. A rule and an exclusion may share a name, as they are two
  different things.
- `resolver_ql` is the only selection form supported here. The string is forwarded
  verbatim; the backend compiles and validates it, so an invalid query fails at deploy
  time. What is stored is the compiled selection, not the text, so reformatting a
  query or spelling it differently is not a change: when the credential can read
  entities, the deploy preview compares selections rather than strings. A type alias such as `"table"` is expanded to the types it
  names when the rule is deployed, so redeploy the rule to pick up a type added later.
- Query rules are authoring-only: `export` does not emit them (it writes single-asset
  `entities` rules). A full example is
  [`examples/v1beta2/query_deployment_rules.yaml`](examples/v1beta2/query_deployment_rules.yaml).
- The deploy preview (before confirm, and under `--dry-run`) shows the effect of each
  query rule: how many monitors it will create, delete or change, and the skipped
  assets. The asset lists are capped; pass `--verbose` to list every affected asset.

### Deploying SQL tests by rule

A `type: sql_tests` rule carries the tests to deploy onto every table or view its
selection matches, in the same shape as `entities[].tests[]`.

```yaml
deployment_rules:
  - name: PII email checks
    type: sql_tests
    resolver_ql: with_columns("email")
    schedule: daily              # omit to inherit `defaults.schedule`, else daily; `ondemand` deploys unscheduled
    timezone: Europe/London
    severity: ERROR
    save_failures: true
    lookback: 2d                 # omit for the default lookback of a SQL test
    # When a table stops matching, its deployed tests are deleted. Set true to keep them.
    keep_removed_tests: false
    tests:
      - type: not_null
        columns: [email]
      - type: business_rule
        name: email looks like an address
        sql_expression: email NOT LIKE '%@%'
      # Every matched table is checked against the same reference table: the
      # rule cannot name a different reference per match.
      - type: relationships
        references:
          - entity: ch-prod.default.customers
            columns:
              - source: customer_id
                reference: id
```

Notes:

- `schedule`, `timezone`, `severity`, `save_failures` and `lookback` are rule-level: they
  apply to every test the rule deploys. A test may override `severity`; the others cannot
  be set per test and are rejected there, because the deployed test has nowhere to carry
  them. `lookback` takes the same values as the `lookback` of a single test, see
  `lookback` in [`README_SQL_TESTS.md`](README_SQL_TESTS.md).
- `name` is required on `business_rule` and `business_query` tests. For a test a rule
  deploys, it is also that test's identity across redeployments, so a rename makes it a
  different test. A test under `entities[].tests[]` has an `id:` for this instead. For
  every other kind, leave it out and a name is generated from the test's kind and
  columns (`Unique on order_id`), the same as for a test under `entities[].tests[]`.
- `id`, `category`, `governance_category` and `business_query` `evaluators` are not
  supported on a *test* inside a rule (the rule's own `id` is separate). The deploy rejects them, it does not drop them without a message.
  Author such a test under `entities[].tests[]` instead.
- Rules covering the same table merge additively: each deploys the tests that are not
  there yet and never touches a test another rule owns. The deploy preview names the
  tests it skipped and the rule that owns them.
- A `relationships` test in a rule names one reference table (per `references[]`
  entry), and every matched table is checked against that same table. This is the star
  shape: many tables with `customer_id` against one `dim.customers`. The reference is not
  resolved per match: a rule cannot express "each `staging.X` against its own `raw.X`".
  Write such tests under `entities[].tests[]`, one per table. The reference table must
  be in the same integration as the matched tables, since the test runs on the matched
  table's connection. Nothing narrows the selection to that integration for you, so
  limit it yourself (`with_integration_ids(...)`). A match in another integration gets
  a test whose reference resolves on the wrong connection: it fails every run, or joins
  a different table that has the same name.
- A test is deployed only onto the matched tables that have every column it reads:
  the columns it checks, any `select_columns`, a `unique` or `relationships` test's
  `time_partition_column`, and for `relationships` the columns on the referenced table
  too. The other tables appear in the deploy plan as skipped tests, and no test is
  created there, as it could only fail every run against the warehouse. So a broad
  selection is safe to write. A rule with three tests deploys to each table only the
  tests that fit it.
  - A test is skipped whole. `not_null` on `[email, account_id]` where only `account_id`
    is missing is not narrowed to `email`: `unique(a, b)` is a different assertion from
    `unique(a)`, and a narrowed test would have a different identity and a wrong
    name. If you want one test per column, declare one test per column.
  - A table whose schema is not known yet keeps the tests it already has. They are
    left as they are and retried on the next sync, not deleted. A test that is not
    deployed there yet waits and is not created, as nobody can tell yet if the columns
    are there. For a matched table, this resolves once its schema is ingested. The
    referenced table of a `relationships` test is named by hand and may never be
    ingested. In that case the test waits indefinitely, and the deploy plan says so and
    names the referenced table.
  - A column dropped from a table the rule still matches removes that table's test on
    the next sync, and `keep_removed_tests` does not protect it. That flag is about the
    table leaving the selection, not about the test losing a column it reads. A table that
    has already left the selection is a different case: `keep_removed_tests` freezes its
    tests, the rule stops resyncing them, and the column check does not reach them
    either. If such a test starts failing, remove it yourself.
  - A `business_rule` is gated on its `select_columns` alone: its SQL expression is
    never parsed, so a rule whose expression reads `status` without declaring it
    deploys anyway, while one that declares `select_columns: [status]` is skipped on
    every table without that column. A `business_query` declares no columns of its
    own and is never gated.
- `id` is optional and is the rule's address when present: a name of your own works,
  and so does a UUID, which is used verbatim. `export` writes one, so deploying an
  exported config updates the rules it was exported from rather than creating copies
  of them. With an `id`, renaming the rule is an update.
- Without an `id`, a rule is identified by its `name` within its namespace (every
  query-based rule under `deployment_rules`, both types, and every
  `deployment_exclusions` entry), so a rename replaces the rule.
- The exception is the other `table_stats` shape: a `table_stats` monitor under an
  entity covers that one asset and is addressed by it, so its `id` takes only the
  UUID `export` writes and a name of your own is rejected there. See
  ["How a check is identified"](#how-a-check-is-identified).
- Either way, editing the `resolver_ql` updates the rule and resyncs it: tests appear
  on tables the selection now matches, go away from tables it no longer matches, and
  tables matching both before and after keep the tests they already had. A replace
  costs much more: **the old rule is deleted with every test it deployed**,
  with their check entities and their history, and the next scheduled sync builds them
  again from scratch. So give a rule an `id` before you need to rename it. A delete of
  a rule is different: nothing declares it any more, so nothing brings its
  tests back.
- A full example is
  [`examples/v1beta2/sql_test_deployment_rules.yaml`](examples/v1beta2/sql_test_deployment_rules.yaml).

---

## Owners, data products and domains

A config can declare data products, domains, owners and their ownerships beside its checks, under
the top-level keys `dataproducts`, `domains` and `owners`. A config can also hold only these keys.
The `domains` key needs `synqcli` 0.13.0 or newer. An older release ignores the key and shows no change. `synqcli deploy`
creates, updates and deletes them in the namespace of the config, as it does for monitors.

```yaml
# yaml-language-server: $schema=https://schemas.synq.io/synq-monitors/v1/config.schema.json
version: v1beta2
namespace: team-analytics

defaults:
  alert:
    severities: [ERROR, FATAL]

dataproducts:
  sales-orders:
    title: Sales & Orders
    priority: P1
    resolver_ql: 'with_type("table", filter=with_name("sales"))'

domains:
  sales:
    name: Sales
    dataproducts: [sales-orders]
    members: [alice@example.com]
  emea-sales:
    name: EMEA Sales
    parent: sales
    resolver_ql: 'with_type("table", filter=with_annotation("region", values=["emea"]))'

owners:
  data-platform:
    title: Data Platform Team
    contacts:
      slack: "#data-platform"
      users: [alice@example.com]
    ownerships:
      sales:
        dataproduct: sales-orders
      finance-models:
        resolver_ql: 'with_type("dbt_model", filter=with_annotation("team", values=["finance"]))'
```

A full example is [`examples/v1beta2/governance.yaml`](examples/v1beta2/governance.yaml). The
schema describes every key and names its field in the
[owners](https://buf.build/getsynq/api/docs/main:synq.owners.v1),
[data products](https://buf.build/getsynq/api/docs/main:synq.dataproducts.v2),
[domains](https://buf.build/getsynq/api/docs/main:synq.domains.v2) and
[domain members](https://buf.build/getsynq/api/docs/main:synq.domains.members.v1) APIs.

### Identity

The map key is the slug. The slug and the namespace give the UUID of a data product, a domain or an owner,
and the owner and the slug give the UUID of an ownership. So an edit of a field updates the
object, and a new slug or a new namespace replaces it. An `id:` pins the UUID of an existing
object instead. `export` writes it.

### What a deploy changes

- It deletes each data product and owner of the namespace that no config declares, and each
  ownership of a declared owner that its config no longer lists.
- If a config declares no `dataproducts` and no `owners`, the deploy deletes the ones that its
  namespace holds.
- If a key is absent, the deploy keeps the stored value: `description`, `folder`, `priority`,
  `contacts` and each `alert` key. An app user can pause an alert that the config does not declare.
- An `alert` key comes from the ownership, else from its owner, else from `defaults.alert`.
  `severities: []` declares no failure alerts.
- A Slack channel in the short form keeps the stored `team_name` and mentions of that channel.
- ResolverQL is compared in canonical form, so a reformatted query is no change.
- An ownership can select a data product of another namespace with `{namespace, slug}` or its UUID.
  If the same run deploys that namespace, it goes first.
- A data product has one owner. The plan fails if two ownerships of a config select the same
  data product.
- A delete of a data product also deletes its ownerships. The plan fails if it deletes a data
  product that an ownership of the run selects.
- The plan fails if an email in `users` is not a member of the workspace.
- An ownership with an alert that is on needs an owner with a contact. If the owner has no
  contact, add one or set `alert: { is_disabled: true }`.

The namespaces `app` and `opentofu` are reserved. A config with `dataproducts`, `domains` or `owners` cannot use them.

### Domains

A domain groups assets. Its definition is the union of its parts: `resolver_ql`, `entity_ids`,
the assets of the data products in `dataproducts`, and the assets of the domains in `domains`.
A domain also includes the assets of its sub-domains, the domains that name it as `parent`.

- A domain needs a `name`, unique in the workspace. A domain with no part only groups its sub-domains,
  which can be in any namespace.
- `parent`, an item of `domains` and an item of `dataproducts` take a slug of the same
  namespace, `{namespace, slug}` or a UUID. If the same run deploys that namespace, it goes first.
- If `parent` is absent, the domain is top-level. A deploy then removes a parent set in the app.
- `resolver_ql` can use `in_product` and `in_domain`. A query that is only one `in_domain` call
  is refused: list that domain in `domains`.
- The plan fails on a cycle of `parent` and `domains` links, before any write.
- A domain from an integration, for example one synced from a catalog, is read-only. The plan
  fails if a config declares it.
- A delete of a domain fails the plan if a sub-domain stays under it. Delete the sub-domain or give
  it another parent in the same run. Sub-domains are deleted before their parent.
- The plan fails if it deletes a data product or a domain that a domain of the run names.

### Domain members

The members of a domain are the users who see it in the app. `members` lists their emails.

- If `members` is absent, the deploy keeps the stored members.
- If `members` is present, the deploy adds and removes members so that the domain has exactly
  these users. `members: []` removes every member.
- The plan fails if an email is not a user of the workspace.
- A deploy that deletes a domain removes its members first.
- The default domain of a user is the choice of that user. A deploy does not change it.

### Take over an object

A data product, a domain or an owner that has a namespace belongs to that config. If another config
declares it, the plan fails and names the namespace and the file it came from. An object with no
namespace, created in the app, is adopted with no extra step.

Monitors and SQL tests have the same take over, see [Take over a check](#take-over-a-check).

To move an object to your config, give it its `id:` and `take_over_from: <namespace>`. The value
`app` takes back an object that an app user detached from its config. The object keeps its UUID,
history and links.

```yaml
owners:
  finance:
    id: owner-5b0c2f4e-8f0e-4a8e-9d1f-3c2b7a1e6d90
    take_over_from: team-old
    title: Finance
```

The plan shows each take over on its own line. With `--auto-confirm`, a deploy that takes an object
over also needs `--allow-take-over`. After the deploy, remove `take_over_from`.

To move a config to a new namespace, export it, copy each `id:` into the config, add
`take_over_from: <old namespace>` to each object, and set the new `namespace`.

You can deploy both configs of a move in one run. The old config drops the object, and the new
config takes it over. The plan of the old config then does not delete the object, and shows a
notice.

To move an object to the OpenTofu provider, take it over with OpenTofu first, then remove it from
your config. After the take over the object has the namespace `opentofu`, so a deploy does not
delete it. If you remove it from your config first, the next deploy deletes it. To move an object
from OpenTofu to your config, add it with its `id:` and `take_over_from: opentofu`.

### Overlap with other owners

Two owners of one asset both get its alerts. The plan warns when an ownership selects assets that
an owner of another namespace, or of the app, already owns. The warning names the owner, its
namespace and the number of shared assets. If that owner holds most of them, a take over is often
the better choice. The warning never stops a deploy.

### Move from the governance-as-code tool

A file of the `governance-as-code` Python tool holds the UUIDs of its objects. Export keeps them:

1. Run `synqcli export --namespace=<namespace> --dataproducts --domains --owners governance.yaml`.
2. If several teams deploy from several repositories, split the file by namespace.
3. Run `synqcli deploy --dry-run` on the new files.
4. Make sure the plan only stores the namespace on each object.
5. Run `synqcli deploy` on the new files.
6. Remove the Python tool from CI.

---

## SQL Tests Reference

SQL tests are data quality validation rules that run SQL queries to check your data.
[`README_SQL_TESTS.md`](README_SQL_TESTS.md) covers the parts this summary leaves out:
`business_query` evaluators, `save_failures`, and exactly which edits reset a test.

### Test Types

#### not_null

Ensures specified columns do not contain null values.

```yaml
- type: not_null
  description: Critical user fields must always have values
  columns:
    - user_id
    - email
    - created_at
```

#### empty

Ensures column values are not empty. A null or whitespace-only value counts as empty.

```yaml
- type: empty
  description: Description and notes should contain meaningful content when present
  columns:
    - description
    - notes
```

#### unique

Ensures column values are unique, optionally within a time window.

```yaml
# Simple unique check
- type: unique
  description: Order ID must be unique across all orders
  columns: [order_id]

# Composite unique key
- type: unique
  description: Customer can only have one order per day
  columns:
    - customer_id
    - order_date

# Unique within time window (e.g., last 30 days)
- type: unique
  description: Transaction IDs must be unique within rolling 30-day window
  columns: [transaction_id]
  time_partition_column: created_at
  time_window_seconds: 2592000  # 30 days
```

#### accepted_values

Ensures column values are within a predefined list of acceptable values.

```yaml
# String values
- type: accepted_values
  description: Account status must be a valid lifecycle state
  column: status
  values:
    - active
    - inactive
    - pending

# Numeric values
- type: accepted_values
  description: Priority must be between 1 (highest) and 5 (lowest)
  column: priority
  values: [1, 2, 3, 4, 5]
```

#### rejected_values

Ensures column values are NOT in a predefined list of blocked values.

```yaml
- type: rejected_values
  description: Error codes must not contain placeholder or invalid values
  column: error_code
  values:
    - -1
    - 0
    - 999
```

#### min_value

Ensures column values are greater than or equal to a minimum value.

```yaml
# Numeric minimum
- type: min_value
  description: Users must be at least 18 years old
  column: age
  min_value: 18

# Strict comparison (greater than, not equal)
- type: min_value
  description: Quantity must be positive (greater than zero)
  column: quantity
  min_value: 0
  strictly: true

# Date minimum
- type: min_value
  description: Start date must be in 2024 or later
  column: start_date
  min_value: "2024-01-01"
```

#### max_value

Ensures column values are less than or equal to a maximum value.

```yaml
# Numeric maximum
- type: max_value
  description: Product price cannot exceed maximum allowed price
  column: price
  max_value: 1000.99

# Use SQL expression (e.g., no future dates)
- type: max_value
  description: Created timestamp cannot be in the future
  column: created_at
  max_value:
    type: expression
    value: NOW()
  strictly: true
```

#### min_max

Ensures column values fall within a specified range.

```yaml
# Numeric range
- type: min_max
  description: Percentage values must be between 0 and 100
  column: percentage
  min_value: 0
  max_value: 100

# Date range
- type: min_max
  description: Event dates must fall within the 2024 calendar year
  column: event_date
  min_value: "2024-01-01"
  max_value: "2024-12-31"

# Temperature range
- type: min_max
  description: Temperature readings must be within valid sensor range
  column: temperature
  min_value: -40
  max_value: 120
```

#### freshness

Ensures data is updated within a specified time window.

```yaml
- type: freshness
  description: Table should be updated at least every 2 hours
  time_partition_column: updated_at
  time_window_seconds: 7200  # 2 hours
```

#### relative_time

Ensures temporal relationships between columns (e.g., end_date >= start_date).

```yaml
- type: relative_time
  description: Ship date must be on or after order date
  column: ship_date
  relative_column: order_date

- type: relative_time
  description: End time must be after start time
  column: end_time
  relative_column: start_time
```

#### business_rule

Validates custom SQL expressions that represent business logic. The expression should return TRUE for **invalid** rows.

```yaml
# Accounting equation must balance
- type: business_rule
  description: Assets must equal liabilities plus equity (accounting equation)
  sql_expression: "assets != liabilities + equity"

# Discount cannot exceed total
- type: business_rule
  description: Discount amount cannot exceed order total
  sql_expression: "discount_amount > total_amount"

# Complex validation
- type: business_rule
  description: Shipped orders must have a ship date
  sql_expression: "status = 'shipped' AND ship_date IS NULL"
```

---

## Monitors Reference

Monitors continuously track metrics and detect anomalies in your data.

### Monitor Types

#### table_stats

The simplest way to monitor table health. Tracks row count, freshness and change
delays from the table metadata the warehouse already keeps, so it runs no query
over the table itself. Under an entity it covers that one asset. `sensitivity`
applies to every metric, and a metric may override it.

**It monitors tables, not views.** A view has no such metadata behind it, and
the deploy does not refuse one: the rule is created and the monitor then has
nothing to read. For what to use on a view instead, see
[`custom_table_stats`](#custom_table_stats) below.

```yaml
- type: table_stats
  severity: ERROR
  sensitivity: BALANCED
  metrics:
    - ROW_COUNT          # Monitor row count changes
    - DELAY              # Monitor data freshness
    - VOLUME_CHANGE_DELAY # Monitor when data typically changes
```

There is one `table_stats` entry per entity, and a second one is rejected. To vary
sensitivity across the metrics, set it per metric instead of on the monitor:

```yaml
- type: table_stats
  severity: ERROR
  metrics:
    - metric: ROW_COUNT
      sensitivity: BALANCED
    - metric: DELAY
      sensitivity: PRECISE
```

As it is a rule, it takes no `id:` of your own (see
["How a check is identified"](#how-a-check-is-identified)) and no `mode`,
`schedule`, `filter` or `segmentation`. To cover many assets with one rule
instead of listing each, write a
[query-based deployment rule](#query-based-deployment-rules); for the same
metrics as an ordinary monitor, use `custom_table_stats` below.

#### custom_table_stats

The same three metrics as a `table_stats` rule, but authored as an ordinary
monitor: it takes an `id:` of your own, a `name`, a `schedule`, a `mode`, a
`timezone`, and there may be several on one entity.

```yaml
# All three metrics, monitor-level sensitivity
- id: orders_table_stats
  type: custom_table_stats
  schedule: hourly
  metrics: [ROW_COUNT, DELAY, VOLUME_CHANGE_DELAY]
  sensitivity: BALANCED

# Freshness read from a column you name, rather than from table metadata
- id: orders_freshness_from_column
  type: custom_table_stats
  metrics:
    - DELAY
    - metric: ROW_COUNT
      sensitivity: PRECISE
  freshness_source:
    field: updated_at
```

Leave `metrics` out and every metric is monitored.

`freshness_source` says where "last loaded" comes from: `field:` names a
timestamp column, `sql:` is an expression wrapped in `MAX(…)`
(`COALESCE(updated_at, created_at)`). Without it the metric comes from table
metadata, as it does for a `table_stats` rule.

`DELAY` and `VOLUME_CHANGE_DELAY` support only the `anomaly_engine` mode. A
`custom_table_stats` monitor that monitors either of them (also when `metrics`
is left out) and has `fixed_thresholds`, set on the monitor or in `defaults`,
is rejected at parse and by the API. A monitor with `metrics: [ROW_COUNT]`
accepts `fixed_thresholds`. For a fixed limit on how late a table may be, use a
`freshness` SQL test with `time_window_seconds`.

To choose between the two: a `table_stats` rule is the cheaper one and covers
tables. Prefer it, and use `custom_table_stats` when you need a schedule,
a mode, several table-stats monitors on one asset, or a freshness source of your
own.

**On a view, only `freshness_source` makes these metrics real.** It moves the
whole monitor from the table metadata to a query against the asset, and
`ROW_COUNT` also comes from that query. Without it, a `custom_table_stats`
monitor reads the same metadata as a `table_stats` rule, and a view does not
have it. The deploy enforces this only for `DELAY` and `VOLUME_CHANGE_DELAY`,
which are rejected on a view with no `freshness_source`. So `metrics: [ROW_COUNT]`
on a view is accepted and then reports whatever the warehouse says about a view
it never counted, with no error.

So on a view: `custom_table_stats` with a `freshness_source` for `DELAY` or
`VOLUME_CHANGE_DELAY`, and [`volume`](#volume) when you need only the row count.
A `volume` monitor with no `expression` queries the asset for one whole-table
count per run and needs no timestamp column to do it.

Full examples:
[`examples/v1beta2/custom_table_stats_monitor.yaml`](examples/v1beta2/custom_table_stats_monitor.yaml)
and
[`examples/v1beta2/freshness_source.yaml`](examples/v1beta2/freshness_source.yaml).

#### volume

Monitors row count with optional segmentation and filtering.

```yaml
# Basic volume monitoring
- type: volume

# Volume with segmentation (creates separate time series per segment)
- id: orders_by_region
  type: volume
  segmentation:
    expression: region
    include_values:
      - US
      - EU

# Volume with filter
- id: high_value_orders
  type: volume
  filter: "total_amount > 1000"
```

#### freshness

Monitors data freshness based on a timestamp column.

```yaml
- id: orders_freshness
  type: freshness
  expression: created_at
```

With `fixed_thresholds`, `min` and `max` are the age of the newest value in seconds, measured when the monitor runs. `max` alerts when the data is older than the limit.

```yaml
- id: orders_freshness_10h
  type: freshness
  expression: created_at
  mode:
    fixed_thresholds:
      max: 36000  # alert when the newest value is older than 10 hours
```

#### field_stats

Monitors column-level statistics including null rates, distinct values, and min/max values.

```yaml
- id: customer_stats
  type: field_stats
  columns:
    - email                              # every metric of the column's type
    - column: status
      metrics: [PCT_NULL, NUM_UNIQUE]    # sensitivity from mode.anomaly_engine
    - column: amount
      metrics:
        - MEAN
        - { metric: PCT_NULL, sensitivity: PRECISE }
  mode:
    anomaly_engine:
      sensitivity: BALANCED
```

- A plain column name monitors every metric available for the column's data type.
- `column` with `metrics` restricts what is predicted to the listed metrics.
- A metric is an id string or `{metric, sensitivity}`. A metric's `sensitivity` overrides the monitor's `mode.anomaly_engine.sensitivity`, which overrides `defaults.mode`, which falls back to `BALANCED`.
- A metric must exist for the column's data type, otherwise the deploy is rejected. A column or a metric listed twice is an error.
- Changing the selection updates the monitor in place: it does not reset the monitor or change its id. A removed metric stops being predicted, and adding it back resumes its history.
- Redshift does not compute `NUM_UNIQUE` or `PCT_UNIQUE` on numeric columns, so they are skipped there.
- The order of the metrics never shows as a change.

| Column data type | Metrics |
|---|---|
| String | `NUM_ROWS`, `NUM_UNIQUE`, `NUM_EMPTY`, `NUM_NULL`, `PCT_NULL`, `PCT_UNIQUE`, `PCT_EMPTY` |
| Numeric, integer, float | the string metrics plus `MEAN`, `MIN`, `MAX`, `MEDIAN`, `STDDEV` |
| Date, datetime, time, timestamp | `NUM_ROWS`, `NUM_NULL`, `NUM_UNIQUE`, `MIN`, `MAX`, `PCT_NULL`, `PCT_UNIQUE` |

#### custom_numeric

Monitors custom SQL aggregations.

```yaml
# Monitor active user count
- id: active_users
  type: custom_numeric
  metric_aggregation: "COUNT(DISTINCT user_id)"
  mode:
    fixed_thresholds:
      min: 100
      max: 100000

# Monitor average order value
- id: avg_order_value
  type: custom_numeric
  metric_aggregation: "AVG(total_amount)"
  mode:
    anomaly_engine:
      sensitivity: HIGH

# A value that can never be negative: the anomaly engine never forecasts below 0
- id: daily_signups
  type: custom_numeric
  metric_aggregation: "COUNT(DISTINCT user_id)"
  never_negative: true

# Monitor with segmentation
- id: revenue_by_country
  type: custom_numeric
  metric_aggregation: "SUM(revenue)"
  segmentation:
    expression: country
```

### Monitor Options

#### Severity

```yaml
severity: INFO | WARNING | ERROR
```

#### Schedule

```yaml
# Daily schedule
schedule:
  type: daily
  query_delay: 2h  # Wait 2 hours after midnight before running

# Hourly schedule
schedule:
  type: hourly
  query_delay: 15m
```

#### Time segmentation

`time_partitioning_column` splits the asset into time segments (one data point per day or
hour) and is set on the monitor, the entity, or in `defaults`:

```yaml
entities:
  - id: bq-prod.dataset.orders
    time_partitioning_column: created_at
    monitors:
      - type: volume
        id: orders_volume
```

Omit it to monitor the asset without time segmentation. The metric is then computed over the
whole asset once per run, and there is no historical backfill on the first run:

```yaml
entities:
  - id: bq-prod.dataset.reference_data
    monitors:
      - type: volume
        id: reference_data_row_count
```

`time_partitioning_interval` (ondemand schedules) requires a `time_partitioning_column`.

Without time segmentation there are no segments to skip, so `ignore_last` has no effect.

#### Mode

```yaml
# Anomaly detection
mode:
  anomaly_engine:
    sensitivity: LOW | BALANCED | HIGH

# Fixed thresholds
mode:
  fixed_thresholds:
    min: 0
    max: 1000
```

#### Categories (`category`, `governance_category`)

A monitor or a SQL test can declare its own categories. `category` is the **technical** dimension: what kind of check this is mechanically, for example `volume`, `freshness` or `nullness`. `governance_category` is what the check is *for*, the data quality dimension that governance reports on, for example `timeliness` or `completeness`. Both are free-form strings, so use the words your categorisation rules already use. They resolve independently, so a check may set either, both, or neither:

```yaml
entities:
  - id: bq-prod.dataset.orders
    time_partitioning_column: created_at
    monitors:
      - type: volume
        id: orders_volume
        category: volume
        governance_category: timeliness

      - type: freshness
        id: orders_freshness
        expression: created_at
        category: freshness
        # governance category left to the categorisation rules
    tests:
      - type: not_null
        columns: [id]
        category: nullness
        governance_category: completeness
```

What a check declares here **takes precedence over your workspace's categorisation rules** for that check. If you leave a category out, the rules decide it. If you delete one from the file, the next deploy gives that dimension back to the rules. Values are shown with underscores as spaces, so `snake_case` reads well.

A segmented monitor's segments take the monitor's categories. A segment is the same monitor sliced by a column value, so it cannot declare categories of its own.

There is no `defaults:` entry for either field, on purpose. A default would categorise every check in the file, and because a declared category outranks the rules, that would switch the rules off for all of them rather than fill a gap.

Changing a category does not reset a monitor's learned baseline. It does not re-run a test or discard its historical results.

---

## Check Lifecycle

### How a check is identified

A check's id is derived, deterministically, so redeploying the same file updates
the checks instead of duplicating them. What the id is derived from decides
whether an edit updates a check or **replaces** it. A replacement deletes the old
check, with its issue history and its error runs, and for a monitor also the
baseline it has learned.

**Write an `id:` of your own and it is the check's address.** The id is then
derived from the namespace (`namespace:`), the entity, the check type and that
`id:`, so every other field is editable in place. A UUID in `id:` is used verbatim,
which is what `export` writes. The id of a SQL test made in the app
(`sqlt-<integration>::<test>`) is also used verbatim, and `export` writes it too.

One check narrows that: a `table_stats` monitor under an entity is a rule on that
one asset, and there is one per asset, so the asset is its address. Its `id:`
accepts only the UUID that `export` writes for it, which adopts that rule. A name
of your own is rejected there, not read in another way.

**Omit `id:` and the check's content is its identity**: the namespace, the
entity and the check type, plus, for a monitor, its mode, partitioning and
segmentation, the `metric_aggregation` of a `custom_numeric` and the column of a
`category_distribution`, and for a test, the columns it names and the SQL of a
`business_rule` or `business_query`. This lets two checks of one type be on one
entity with no `id:`. The cost is that an edit to one of those fields replaces
the check.

Either way the id is seeded with the workspace, so the same file deployed to two
workspaces produces two independent sets of checks.

Three edits replace a check whichever way it is identified: renaming its `id:`,
moving it to another entity, and changing its `type`. Changing `namespace:`
replaces every check in the file whose `id:` is not a UUID or an app test id,
except a `table_stats` monitor under an entity, which its asset addresses.

`--dry-run` reports a renamed monitor as one line, `Replaced, id changed:`, and
a replaced test or rule as a delete plus a create.

The [agent guide](AGENTS.md) § 6 has the per-field tables, for monitors,
tests and deployment rules.

### Re-runs and resets

Some in-place updates disturb what a check already has, and the deploy plan flags
them.

**A test re-run discards nothing.** A test has no learned state; changing its
recurrence, severity, evaluators or template body re-arms it, so it runs
immediately rather than at its next slot. A test with no `schedule:` is not
re-armed at all.

**A monitor reset discards its learned baseline**, and it has no anomaly baseline
until it has collected enough history again. A monitor resets on a change to its
timezone, its mode, its schedule, its `metric_aggregation`, a
`category_distribution`'s column or `top_k_limit`, its time partitioning or its
segmentation.

Neither happens when only metadata changes (name, description, categories).

### Take over a check

A monitor or a SQL test that a config deployed belongs to the namespace of that config. If
another config declares it, the plan fails and names that namespace. A config without
`namespace:` shows as namespace `default`. A check created in the app, or over the API with no
namespace, is adopted with no extra step.

To move a check to your config, set its `id:` to the UUID of the check and add
`take_over_from: <namespace>`. `export` writes the UUID. A name of your own in `id:` gives a
different id in each namespace, so it cannot take a check over, and the plan fails. The error
gives the UUID that the old namespace derived from the same definition.

```yaml
entities:
  - id: ch-prod.default.orders
    monitors:
      - id: 3f1c0a52-8d1e-4b7a-9c52-6a1f0e2d7b10
        take_over_from: default
        type: volume
    tests:
      - id: 9a2e4c71-0b3d-4f5e-8a6c-7d1e2f3a4b5c
        take_over_from: team-old
        type: not_null
        columns: [order_id]
```

- `take_over_from: default` takes over a check of a config without `namespace:`. It also takes
  over a check of a config with `namespace: default`, as the deploy shows both as `default`.
- If the check is in another namespace than `take_over_from` names, the plan fails and names the
  real namespace.
- If the check does not exist, or is in your namespace already, the plan shows a warning and
  continues.
- The update keeps the id, the history and the learned baseline. It changes only the namespace,
  and any field that your config changes.
- A test of a `sql_tests` deployment rule cannot have `take_over_from`.

The plan shows each take over on its own line. With `--auto-confirm`, a deploy that takes a check
over also needs `--allow-take-over`. After the deploy, remove `take_over_from`.

You can deploy both configs in one run. The old config drops the check, and the new config takes
it over. The plan of the old config then does not delete the check.

---

## Production Deployment

The recommended workflow for production environments separates test generation from deployment:

1. Local development: use `advisor` to generate YAML files locally.
2. Code review: commit the generated files and review them in a pull request.
3. Deployment: CI/CD deploys them on merge to main.

### Recommended Project Structure

```
my-data-project/
├── data-quality/
│   ├── orders.yaml           # Tests for orders table
│   ├── customers.yaml        # Tests for customers table
│   └── products.yaml         # Tests for products table
├── .github/
│   └── workflows/
│       └── deploy-data-quality.yml
└── README.md
```

### Local Workflow

```bash
# 1. Generate tests using advisor
synqcli advisor \
  --entity-id "bq-prod.dataset.orders" \
  --entity-id "bq-prod.dataset.customers" \
  --instructions "Suggest comprehensive data quality tests" \
  --output ./data-quality \
  --namespace "production-tests"

# 2. Review generated files
cat data-quality/*.yaml

# 3. Make any manual adjustments if needed
# Edit files as necessary

# 4. Commit and push
git add data-quality/
git commit -m "Add data quality tests for orders and customers"
git push origin feature/add-dq-tests

# 5. Create PR for review
# After approval and merge, CI/CD handles deployment
```

### GitHub Actions Workflow

Create `.github/workflows/deploy-data-quality.yml`:

```yaml
name: Deploy Data Quality Tests

on:
  push:
    branches: [main]
    paths:
      - 'data-quality/**/*.yaml'
  pull_request:
    branches: [main]
    paths:
      - 'data-quality/**/*.yaml'

jobs:
  validate:
    name: Validate Configuration
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install synqcli
        run: |
          # The archive filename carries the version, so resolve it first. Set
          # VERSION to a literal instead to pin the pipeline to a known release.
          VERSION=$(curl -fsSLI -o /dev/null -w '%{url_effective}' \
            https://github.com/getsynq/synqcli/releases/latest | sed 's#.*/v##')
          curl -fL "https://github.com/getsynq/synqcli/releases/download/v${VERSION}/synqcli_${VERSION}_linux_amd64.tar.gz" | tar -xz
          sudo mv synqcli /usr/local/bin/
          synqcli --version

      - name: Validate YAML files
        env:
          QUALITY_CLIENT_ID: ${{ secrets.QUALITY_CLIENT_ID }}
          QUALITY_CLIENT_SECRET: ${{ secrets.QUALITY_CLIENT_SECRET }}
          QUALITY_API_ENDPOINT: https://developer.synq.io
        run: |
          synqcli deploy data-quality/**/*.yaml --dry-run

  deploy:
    name: Deploy to Coalesce Quality
    runs-on: ubuntu-latest
    needs: validate
    if: github.ref == 'refs/heads/main' && github.event_name == 'push'
    steps:
      - uses: actions/checkout@v4

      - name: Install synqcli
        run: |
          # The archive filename carries the version, so resolve it first. Set
          # VERSION to a literal instead to pin the pipeline to a known release.
          VERSION=$(curl -fsSLI -o /dev/null -w '%{url_effective}' \
            https://github.com/getsynq/synqcli/releases/latest | sed 's#.*/v##')
          curl -fL "https://github.com/getsynq/synqcli/releases/download/v${VERSION}/synqcli_${VERSION}_linux_amd64.tar.gz" | tar -xz
          sudo mv synqcli /usr/local/bin/
          synqcli --version

      - name: Deploy tests and monitors
        env:
          QUALITY_CLIENT_ID: ${{ secrets.QUALITY_CLIENT_ID }}
          QUALITY_CLIENT_SECRET: ${{ secrets.QUALITY_CLIENT_SECRET }}
          QUALITY_API_ENDPOINT: https://developer.synq.io
        run: |
          synqcli deploy data-quality/**/*.yaml --auto-confirm
```

On a pull request, this workflow validates the YAML files with `--dry-run`, with no
actual deployment. On a merge to main, it deploys the tests and monitors to Coalesce Quality.

### GitLab CI

Create `.gitlab-ci.yml`:

```yaml
stages:
  - validate
  - deploy

validate-data-quality:
  stage: validate
  image: alpine:latest
  script:
    - apk add --no-cache curl
    # The archive filename carries the version, so resolve it first. Set VERSION
    # to a literal instead to pin the pipeline to a known release.
    - VERSION=$(curl -fsSLI -o /dev/null -w '%{url_effective}' https://github.com/getsynq/synqcli/releases/latest | sed 's#.*/v##')
    - curl -fL "https://github.com/getsynq/synqcli/releases/download/v${VERSION}/synqcli_${VERSION}_linux_amd64.tar.gz" | tar -xz
    - mv synqcli /usr/local/bin/
    - synqcli --version
    - synqcli deploy data-quality/**/*.yaml --dry-run
  variables:
    QUALITY_CLIENT_ID: $QUALITY_CLIENT_ID
    QUALITY_CLIENT_SECRET: $QUALITY_CLIENT_SECRET
    QUALITY_API_ENDPOINT: https://developer.synq.io
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
      changes:
        - data-quality/**/*.yaml

deploy-data-quality:
  stage: deploy
  image: alpine:latest
  script:
    - apk add --no-cache curl
    # The archive filename carries the version, so resolve it first. Set VERSION
    # to a literal instead to pin the pipeline to a known release.
    - VERSION=$(curl -fsSLI -o /dev/null -w '%{url_effective}' https://github.com/getsynq/synqcli/releases/latest | sed 's#.*/v##')
    - curl -fL "https://github.com/getsynq/synqcli/releases/download/v${VERSION}/synqcli_${VERSION}_linux_amd64.tar.gz" | tar -xz
    - mv synqcli /usr/local/bin/
    - synqcli --version
    - synqcli deploy data-quality/**/*.yaml --auto-confirm
  variables:
    QUALITY_CLIENT_ID: $QUALITY_CLIENT_ID
    QUALITY_CLIENT_SECRET: $QUALITY_CLIENT_SECRET
    QUALITY_API_ENDPOINT: https://developer.synq.io
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
      changes:
        - data-quality/**/*.yaml
```

### Required Secrets

Add these secrets to your CI/CD environment:

| Secret | Description |
|--------|-------------|
| `QUALITY_CLIENT_ID` | Your Coalesce Quality API client ID |
| `QUALITY_CLIENT_SECRET` | Your Coalesce Quality API client secret |

For GitHub: Settings → Secrets and variables → Actions → New repository secret

For GitLab: Settings → CI/CD → Variables

---

## Troubleshooting

### Common Issues

**Authentication errors:**
```
Error: failed to connect to Coalesce Quality API: authentication failed
```
- Verify `QUALITY_CLIENT_ID` and `QUALITY_CLIENT_SECRET` are correct
- Check you're using the correct `QUALITY_API_ENDPOINT` for your region

**Entity not found:**
```
Error: failed to resolve entity: postgres::public::users
```
- Verify the entity ID matches exactly what's shown in the app
- Check the entity exists and is synced to Coalesce Quality

**Invalid YAML:**
```
Error: failed to parse YAML: ...
```
- Validate your YAML syntax
- Reference the JSON schema for field names and types

### Debug Mode

Use the `-p` flag to print detailed protobuf messages:

```bash
synqcli deploy tests.yaml -p
```

---

## Support

Every Coalesce Quality customer has a shared Slack channel with a Technical Account
Manager. Ask there for anything: help to deploy a configuration, a platform you
want supported, or something that looks wrong.
[Support](https://docs.synq.io/support/support) has the details, and
[docs.synq.io](https://docs.synq.io) covers the rest of the platform.
