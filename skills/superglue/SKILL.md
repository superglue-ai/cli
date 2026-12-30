---
name: superglue
description: "Build, test, deploy, and integrate superglue tools with the sg CLI and superglue SDKs. Load before running any sg command or writing superglue SDK, REST, or webhook integration code, then run `sg skill <topic>` for the protocols and topics involved."
---

# superglue CLI (`sg`) — Agent Reference

This file is the entry point for operating superglue via the `sg` CLI. It covers setup, tool building, tool editing, system management, running tools, schedules, and deployment via SDK/REST/webhooks.

For protocol-specific details (HTTP, databases, Redis, file servers, GraphQL), file handling, access rules, SDK integration, and general superglue information, run `sg skill <topic>` (linked throughout and listed at the bottom).

## Reference Files

Read these on demand — they are authoritative for their topic and kept in sync with the web agent's skill references.

| `sg skill` command         | When to read                                                                                                                          |
| -------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `sg skill superglue-info`  | Company info, interfaces (SDK, REST API, MCP, Web), web UI layout, execution pipeline, internals                                      |
| `sg skill integration`     | Deploying tools — SDK (TS/Python) usage, REST API calls, webhook triggers, retry patterns                                             |
| `sg skill http`            | HTTP step configuration, auth patterns, file uploads, response handling, pagination, error detection                                  |
| `sg skill graphql`         | GraphQL step config, schema introspection, error recovery                                                                             |
| `sg skill postgres`        | PostgreSQL connection URLs, SSL/TLS handling, schema introspection, parameterized queries                                             |
| `sg skill mssql`           | MSSQL / Azure SQL connection URLs, schema introspection, parameterized queries                                                        |
| `sg skill odbc`            | ODBC connections (SAP ASE / Sybase via FreeTDS), driver config, positional `?` params                                                 |
| `sg skill redis`           | Redis command syntax, connection URLs, key type handling                                                                              |
| `sg skill mongodb`         | MongoDB connection URLs (mongodb:// / mongodb+srv://), CRUD operations, Extended JSON, aggregation                                    |
| `sg skill sftp-smb`        | SFTP, FTP, and SMB operations, file upload/download semantics, path handling                                                          |
| `sg skill suitecloud`      | NetSuite SuiteCloud deploys: custom fields, record types, scripts; validate, preview, deploy                                          |
| `sg skill file-handling`   | File detection, parsing, `file::` reference syntax, lazy base64 access, transform-produced files                                      |
| `sg skill access-rules`    | RBAC roles, resource grants, and tool/credential permissions (enterprise only)                                                        |
| `sg skill superglue-email` | Custom report and notification emails with attachments through superglue's email service                                              |
| `sg skill agents`          | Support, migration, integration, status, testing, scope, demo prep, client, and custom agents: settings, permissions, triggers, items |

## Before You Start

**Pre-requisites for using the CLI**

1. **Check CLI exists**: Run `sg --version`. If it fails with `command not found`, install: `npm install -g @superglue/cli`.
2. **Keep CLI and SDK up to date**: Always use the latest versions. Run `sg update` to update the CLI. For the SDK, run `npm install @superglue/client@latest` (JS) or `pip install --upgrade superglue-client` (Python).
3. **Verify configuration**: Run `sg whoami` or `sg system list`. If it fails with `fetch failed` or auth errors, the CLI needs configuration via `sg login` (see Setup below). For custom/self-hosted instances, the CLI must know the instance API endpoint; browser login also needs the web app endpoint when it differs from the API URL. Use API-key auth only for headless/legacy environments.

**Calling systems and running tools**

1. Pull the relevant system context with `sg system find` before calling system endpoints and before building tools.
2. Consult provider documentation when an API or service behavior is unclear.

**Authentication & Credentials**

- `sg system call --system-id <id> --url <url>` selects your connection (your starred one, otherwise the accessible one you have held longest, owned or shared), refreshes OAuth tokens, and adds the `Authorization` header for `oauth2`, `basic_auth`, and `api_key` systems. The output reports the connection as `credential`, plus `auth`; `auth.applied: "unavailable"` names what is missing. Pass `--connection-id` to use a specific connection. `--url` is the absolute URL, or `<<systemId_url>>` plus the path for tenant-specific hosts.
- Pass `--headers` with `<<systemId_credentialKey>>` placeholders only when the API expects another header or a query parameter; that replaces the default header. `sg system find --id <id>` prints each secret's exact placeholder; `sg system call` rejects bare `<<credentialKey>>` placeholders before sending.
- Saved tool steps inject nothing: put the auth header or connection string in the step config.
- Databases/Redis/file servers: embed secret placeholders in the connection URL (e.g. `postgres://<<sys_user>>:<<sys_pass>>@host/db`).

**Saving tools**

- Never save a tool without explicit user confirmation. Write the config file and run it, present results, then save with `sg tool save --config-file <path>` only after the user approves.

**Non-interactive environments (AI agents, CI)**

- Pass all secret values directly via `--credentials '{"api_key":"sk-xxx"}'`. Ask the user for secret values, then include them in the JSON.

---

## Setup

### Installing the CLI

```bash
npm install -g @superglue/cli
```

After installation the `sg` command is available globally.

### Authentication

The preferred CLI setup is browser OAuth via `sg login`. Headless/API-key auth is available for CI and legacy automation. The API endpoint defaults to `https://api.superglue.cloud`.

**Browser login (humans):**

```bash
sg login
sg --endpoint "https://custom-api.example.com" login --web-endpoint "https://custom-app.example.com" --save-config
```

Opens the browser, completes OAuth login, and stores the OAuth session in `~/.superglue/auth.json`. This file is separate from `config.json`. Use `--save-config` to persist non-secret endpoint settings in `config.json`, and `sg logout` to remove the OAuth session.

**Headless/API-key auth (CI, agents, backwards-compatible):**

Use environment variables, global flags, or an existing `.superglue/config.json`. `sg init` remains available as a legacy hidden command for scripts that already use it, but new setup should prefer `sg login` for humans and env vars/config files for headless API-key auth.

**Environment variables (no config file):**

```bash
export SUPERGLUE_API_KEY="your-api-key"
export SUPERGLUE_API_ENDPOINT="https://api.superglue.cloud"   # optional, this is the default
```

**Config resolution order:** CLI flags > environment variables > local `.superglue/config.json` > global `~/.superglue/config.json`. For authentication, API keys from flags/env/config take precedence; if no API key is configured, the CLI uses the matching OAuth session from `~/.superglue/auth.json`.

Verify with `sg whoami` or `sg system list` — should return authenticated context without errors.

### Capability Presets

Set via `SUPERGLUE_CLI_PRESET` env var or `config.json` as `"preset"`. Legacy `sg init --preset` still writes this value for existing scripts.

| Preset    | Description                                                                                               |
| --------- | --------------------------------------------------------------------------------------------------------- |
| `runner`  | Run saved tools by ID only. Read-only lookups. No building/editing                                        |
| `builder` | Runner + test and save tools, call systems, manage connections, MCP servers, schedules, and project tasks |
| `admin`   | Full access (default)                                                                                     |

Blocked commands print a clear error showing the current preset and how to change it.

### Global Flags

| Flag               | Description                                 |
| ------------------ | ------------------------------------------- |
| `--table`          | Human-readable table output (default: JSON) |
| `--full`           | Disable truncation of large fields          |
| `--api-key <key>`  | Override API key                            |
| `--endpoint <url>` | Override API endpoint                       |

---

## Workflow

### Building a Tool

1. **Load relevant protocol references** via `sg skill <topic>` based on the systems involved (http, postgres, graphql, etc.)
2. Use `sg system find` for every involved system — note the available secret names and the connection URL
3. Consult provider documentation for endpoints, authentication, pagination, and response structure.
4. Use `sg system call` to test 1-2 primary endpoints — verify response structure and field names before building
5. Write the full tool config to a local JSON file, for example `tool.json` (see Reference → Tool Config Schema). Include `inputSchema` for the payload fields the tool expects
6. Test with `sg tool run --config-file tool.json`. Use `--include-step-results` to inspect raw step data
7. Iterate by editing the file and running it again
8. Present results to the user and ask for approval. Only then run `sg tool save --config-file tool.json`

### Editing a Tool

1. Use `sg tool find --id <toolId>` or `sg tool find <query>` to locate the tool and inspect its current config
2. Determine whether upstream steps use object or array selectors so you reference `.data` correctly in downstream code
3. Write the saved config to a file with `sg tool pull <toolId> --out tool.json`
4. Edit the file. If you change a step's output shape, check whether later `dataSelector` functions and `outputTransform` need updating
5. Test with `sg tool run --config-file tool.json`. The saved tool stays unchanged until you save
6. Present results to the user and ask for approval. Only then run `sg tool save --config-file tool.json`, which replaces the config of the saved tool with the same `id`. A field removed from the file (`outputTransform`, `inputSchema`, `outputSchema`) is removed from the saved tool

### Connecting a System

Systems are derived: a connection namespace is derived from existing connections. There is no system record to create or edit; you create and edit your connection.

Match accessible owned and shared connections to the requested account, tenant, and environment, even across different system IDs. Respect an explicit connection choice or request for separate access. Otherwise, prefer suitable existing access; ask only when the account or connection choice is unclear. Defaults apply within one system ID and do not establish authentication or suitability.

1. Read the relevant tool's namespace first, then inspect existing namespaces with `sg system find <query>`. List accessible connections in each candidate namespace with `sg system connection list --system-id <id>`. Reuse an existing id for the same logical service; preserve IDs referenced by saved tools. For a new namespace, use the template id, not its display name. Without a template, choose a descriptive id. Keep account labels in connection names; separate namespaces when tools need distinct services or environments.
2. Save your connection under the id: `sg system connection set --system-id <id> --url "..." --credentials '{...}' --authentication '{"type":"api_key"}'`. `--authentication` or `--oauth-app-id` is required when creating a connection; use `{"type":"none"}` for unauthenticated systems. Use the saved connection's returned `systemId` in later commands, tool steps, and placeholders.
3. For OAuth: discover reusable apps with `sg system oauth-apps [--system-id <id>]` and link one with `--oauth-app-id <id>`. When several apps fit, ask the user which one to use. A new client ID and secret creates a reusable org app automatically, including default scopes. Otherwise add the client config with `--authentication '{"type":"oauth2",...}'`, then `sg system oauth --system-id <id> [--scopes "..."]` opens a browser flow. Omit `--scopes` to use saved connection scopes. Supply it to replace the set, including more or fewer scopes; `--scopes ""` requests none. Each sign-in interrupts the user, so request at the first sign-in every scope the work with the system will likely need, reads and writes, and keep the saved scopes when you add one. Overrides are saved on the connection and do not change app defaults. User approves → tokens saved to your connection
4. For private systems: `--gateway <name>` sets the gateway the connection goes through. `--allowed-hosts "host1,*.corp.example.com,host2:8443"` lists extra hosts of the system: they may receive the connection's secrets, and on a connection through a gateway they are reached through that gateway; `--allowed-hosts ""` clears them
5. Verify connectivity with `sg system call`
6. For updates: re-run `sg system connection set --system-id <id>` with the fields to change. When the namespace holds several connections, pass `--connection-id <id>` from `sg system connection list` to `set`, `clear`, `oauth`, and `call`; without it, `set` and `oauth` target your default or oldest owned connection

A connection linked to an OAuth app uses the app's client ID, client secret, and token URL; app secret rotations reach every linked connection. Other authentication fields are copied on selection and stay connection-specific; scope edits remain local. Changing the client ID or token URL detaches the connection and requires its own client secret; `--oauth-app-id ""` also detaches and must be sent together with the connection's own client secret. Linking, switching, or detaching an app, or changing the client ID, deletes the connection's OAuth tokens; authorize again afterward. Other authentication changes keep tokens and supplemental secrets. Managed secrets stay hidden and restricted to approved provider endpoints. Every org member can use any organization OAuth app; its creator and administrators edit it. Client credentials connections keep their own client ID and secret and never take `--oauth-app-id`.

When selecting an OAuth app on an existing non-OAuth connection, also pass `--authentication '{"type":"oauth2"}'`. An app-only update to a non-OAuth connection returns a validation error.

### Running a Tool (Ad-hoc)

```bash
sg tool run --tool <toolId> --payload '{"userId":"123"}'
sg tool run --config-file tool.json --payload-file payload.json
```

When a saved tool with the config's `id` exists, the run is recorded as a draft run with the tool ID `<id>_draft`. Otherwise the run is recorded under the config's `id`.

Streams live execution logs to the terminal. Use `--include-step-results` for raw per-step responses and `--include-config` for the full config dump.

### Creating/Editing a Named MCP Server

Named MCP servers expose a selected set of saved tools through an MCP endpoint. The CLI always uses the configured superglue API endpoint, so it works for Cloud and self-hosted instances when `SUPERGLUE_API_ENDPOINT` or `--endpoint` points at the right API.

1. Verify CLI setup: `sg system list` or `sg mcp list`
2. Find saved tools to expose: `sg tool list` or `sg tool find <query>`
3. Create the server:
   ```bash
   sg mcp create --name sales-tools --tool get_customer --tool create_invoice
   ```
4. Use the returned `server.connection.endpoint` and `clientConfig` in the MCP client.
5. Edit later with:
   ```bash
   sg mcp edit --id <serverId> --add-tool another_tool
   sg mcp edit --id <serverId> --tools get_customer,create_invoice
   ```

Auth modes:

- `oauth` (default): OAuth-capable MCP clients authenticate users through the MCP auth flow.
- `creator_api_key`: private/headless clients must send `Authorization: Bearer <SUPERGLUE_API_KEY>` where the key is active and assigned to the MCP server creator.

Header inputs: a string input marked `"x-superglue-header": "<header>"` in the tool's input schema is filled on MCP calls from that request header, hidden from the schema MCP clients see, and any model value for it is discarded. Allowed headers: `X-Message-Id`, `X-Conversation-Id`, `X-Request-Id`, `X-Correlation-Id`, `X-Trace-Id` (Langdock sends message and conversation IDs); other headers and non-string inputs are ignored. A required marked input without its header fails the call. `sg tool run` and other non-MCP runs treat it as a normal input. Clients set these headers freely, so use them to link records, never for access decisions, and name the headers the tool reads in its instruction so callers know.

If `sg mcp ...` returns "MCP server management is not available", the target instance or plan does not support named MCP server management. The default all-tools MCP endpoint may still be usable at `<api-endpoint>/mcp`.

### Creating/Editing Tool Schedules

Schedules run saved tools on cron expressions. Use 5-field cron syntax. The timezone is optional and defaults to the CLI host's local timezone, with UTC as the fallback.

```bash
sg schedule list
sg schedule list --tool <toolId>
sg schedule create --tool daily_report --cron "0 9 * * 1-5" --timezone UTC
sg schedule edit --tool daily_report --id <scheduleId> --disabled
sg schedule edit --tool daily_report --id <scheduleId> --cron "0 8 * * *" --timezone UTC
```

Optional flags:

- `--payload '{"key":"value"}'` or `--payload-file payload.json` sets the scheduled run payload.
- `--webhook-url <url>` posts results to a webhook after success.
- `--tool-chain <toolId>` runs another saved tool after success.
- `--retries <n>` and `--timeout <ms>` set request options.
- `--clear-webhook` removes the webhook/tool-chain success action during edit.

### Managing Project Tasks

Projects group tasks in four status columns: `not_started`, `in_progress`, `waiting`, and `done`. Task order is per column. `--position` is the 0-based index in the column: `0` is the top, and values past the end place the task last.

```bash
sg project list
sg project task list --project <projectId>
sg project task create --project <projectId> --name "Map customer fields"
sg project task create --project <projectId> --name "Fix blockers" --position 0
sg project task edit --project <projectId> --id <taskId> --position 0
sg project task edit --project <projectId> --id <taskId> --status done
sg project label list --project <projectId>
sg project label create --project <projectId> --name "Blocked" --color "#ef4444"
sg project task edit --project <projectId> --id <taskId> --labels blocked
```

- `sg project task list` returns tasks in board order with each task's `position`. Add `--full` for descriptions.
- A new task, or a status change without `--position`, goes to the end of its column. Other edits keep the order.
- `sg project task edit` changes only the given fields. `--clear-due-date`, `--unassign`, and `--clear-labels` clear those fields.
- Labels belong to one project. `--labels` takes comma-separated label IDs from `sg project label list` and replaces the task's labels. `sg project task list --label <ids>` returns tasks with any of those labels.
- `sg project label create` derives the label ID from the name; without `--color` it picks the first unused palette color. `sg project label edit` renames or recolors a label and keeps its ID. `sg project label delete` removes the label from every task; the agent module cannot delete labels.
- Tasks have no attachments. Name the files a task needs in its description; files link to projects only.
- Tasks cannot be deleted from the CLI. Archived projects reject task writes.

---

## Reference

### Tool Translation (web agent tool → CLI command)

Agents familiar with the web agent (its native tools and the `superglue` node module used inside `run_command`) can map them directly to CLI commands:

| Web agent tool                                    | CLI command                                        | Notes                                                                                                    |
| ------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `tools.writeTool` (superglue module; new id)      | `sg tool save --config-file tool.json`             | CLI is not AI-powered — you write the full JSON config file                                              |
| `tools.writeTool` (superglue; saved id)           | `sg tool pull <id> --out tool.json`, then save     | Edit the file, test it, then `sg tool save --config-file`                                                |
| `tools.runTool`                                   | `sg tool run --tool <id>` / `--config-file`        | Add `--include-step-results` to inspect per-step data                                                    |
| `run_command` with `vfs` for `/org/tools/`        | `sg tool find --id <id>` / `sg tool find <q>`      | Full config with `--id`, compact search with a query string                                              |
| `tools.writeConnection`                           | `sg system connection set --system-id <id>`        | Creates or updates your connection under its namespace                                                   |
| `run_command` with `vfs` for `/org/connections/`  | `sg system find <query>` / `--id <id>`             | Returns your connection's secret names, url, and auth type                                               |
| `/org/connections/<id>.json`                      | `sg system connection list/get/set/clear`          | Manage your connection; `--connection-id` targets a specific one                                         |
| `fetch` and `sql`/`redis`/`mongo`/`files`         | `sg system call --system-id <id> --url <url>`      | Ad-hoc calls; connection and auth header are added server-side; `--connection-id` matches `connectionId` |
| `connect`                                         | `sg system connection set` and `sg system oauth`   | Saves configuration and secrets, then opens OAuth when needed                                            |
| `run_command` with `vfs` for `/org/runs/`         | `sg run list` / `sg run get <runId>`               | Filter `list` by `--tool`, `--status`, `--source`, `--limit`                                             |
| `run_command` with `vfs` for `/org/mcp-servers/`  | `sg mcp list` / `sg mcp find --id <id>`            | Returns endpoint, auth mode, selected tool IDs, and client config                                        |
| `tools.writeMcpServer` (superglue module; new)    | `sg mcp create --name <n> --tool <id>`             | Creates a named MCP endpoint for selected saved tools                                                    |
| `tools.writeMcpServer` (superglue)                | `sg mcp edit --id <id> ...`                        | Edits name, auth mode, description, or selected tool IDs                                                 |
| `tools.writeSchedule` (superglue module; new)     | `sg schedule create --tool <id> --cron <expr>`     | Creates a cron schedule for a saved tool                                                                 |
| `tools.writeSchedule` (superglue; id)             | `sg schedule edit --tool <id> --id <schedule>`     | Updates, enables, or disables an existing schedule                                                       |
| `run_command` with `vfs` for `/projects/`         | `sg project list` / `sg project task list`         | Tasks are listed in board order with `position`                                                          |
| `tools.writeTask` (superglue module; no id)       | `sg project task create --project <id>`            | Same fields; `--position` places the task in its column                                                  |
| `tools.writeTask` (superglue module; id)          | `sg project task edit --project <p> --id <t>`      | Updates only the given fields, including `--position`                                                    |
| `tools.writeProjectLabel` (superglue module)      | `sg project label create` / `label edit`           | Same fields; `sg project label delete` has no module equivalent                                          |
| `tools.writeProjectWorkstream` (superglue module) | `sg project workstream create` / `workstream edit` | Same fields; `sg project workstream delete` has no module equivalent                                     |
| `tools.writeProjectActivity` (superglue module)   | `sg project activity add` / `activity edit`        | Same fields; agent lines are marked as written by the agent; neither deletes a line                      |
| `tools.writeAgent` (superglue module; no id)      | `sg agents create --kind <kind> --name <n>`        | Same fields; see `sg skill agents`                                                                       |
| `tools.writeAgent` (superglue module; id)         | `sg agents update <agentId>`                       | File flags hold the desired destinations, triggers, and standing permissions                             |
| `tools.createAgentItem` (superglue module)        | `sg agents items create <agentId>`                 | Same fields; `created: false` when the external ID already has an item                                   |
| (no direct equivalent)                            | `sg login`, `sg update`, `sg skill`                | CLI-specific setup, updater, and this reference system                                                   |

Web-agent-only concepts with no CLI equivalent: `run_command`'s virtual filesystem (CLI uses concrete `sg` subcommands), `connect`'s secure input form (CLI accepts secrets through connection commands), and `setup_gateway` (the gateway install command is created in the web app).

### Command Reference

**`sg login`** — Browser OAuth setup. Stores the OAuth session in `~/.superglue/auth.json`. Flags: `--web-endpoint`, `--no-browser`, `--save-config`, `--global`. Use global `--endpoint` for custom/self-hosted API URLs.

**`sg logout`** — Removes the stored OAuth session from `~/.superglue/auth.json`.

**`sg whoami`** — Shows the authenticated superglue user and organization.

**Tool commands:**

```bash
sg tool run --config-file tool.json --payload '{"userId":"123"}'   # test a local config file
sg tool run --config '{"id":"...","steps":[...]}'                  # test inline JSON
sg tool run --tool my-tool --payload-file payload.json --include-step-results
sg tool save --config-file tool.json                # create the tool, or replace the saved tool with the same id
sg tool save --config-file tool.json --id other-id  # save under another id
sg tool pull my-tool --out tool.json                # write a saved tool's config to a file
sg tool list
sg tool find "shopify orders"       # keyword search (compact results)
sg tool find --id my-tool           # exact lookup (full config)
sg tool find --id my-tool --fields instruction,inputSchema  # only selected top-level fields (token-efficient)
```

**System commands:**

```bash
sg system connection set --system-id my_api --url https://api.example.com --credentials '{"api_key":"sk-xxx"}' --authentication '{"type":"api_key"}'
sg system connection set --system-id slack --credentials '{}' --authentication '{"type":"oauth2"}'   # template id as system id
sg system list
sg system find slack
sg system find --id my_api
sg system connection list --system-id my_api
sg system connection get --system-id my_api
sg system connection set --system-id my_api --credentials '{"api_key":"sk-xxx"}'
sg system connection clear --system-id my_api
sg system call --system-id my_api --url "<<my_api_url>>/users"
sg system call --system-id my_api --url https://api.example.com/users --headers '{"X-API-Key":"<<my_api_api_key>>"}'
sg system oauth --system-id gmail --scopes "https://www.googleapis.com/auth/gmail.modify"
sg system oauth --system-id my_api --grant-type client_credentials --scopes "read write"
```

**MCP server commands:**

```bash
sg mcp list
sg mcp find sales
sg mcp find --id <serverId>
sg mcp create --name sales-tools --tool get_customer --tool create_invoice
sg mcp create --name sales-tools --tools get_customer,create_invoice --auth-mode oauth
sg mcp edit --id <serverId> --add-tool another_tool
sg mcp edit --id <serverId> --remove-tool old_tool
sg mcp edit --id <serverId> --auth-mode creator_api_key
```

**Project commands:**

```bash
sg project list --include-archived
sg project task list --project crm-migration --status in_progress
sg project task create --project crm-migration --name "Await credentials" --status waiting --due-date 2026-11-01
sg project task edit --project crm-migration --id await-credentials --status in_progress --position 0
sg project task edit --project crm-migration --id await-credentials --description-file notes.md --unassign
sg project task list --project crm-migration --label blocked,backend
sg project label edit --project crm-migration --id blocked --color "#f97316"
```

**Run commands:**

```bash
sg run list --tool my-tool --status failed --limit 20
sg run get <runId> --full
sg run get <runId> --fetch-results  # alias for --full
```

**File attachments:**

```bash
sg tool run --config-file tool.json --payload '{"data":"file::mysheet"}' --file mysheet=data.xlsx
```

Attach files with repeatable `--file key=path`. Reference in payloads with `file::<key>`. Auto-parsed to JSON where applicable. See `sg skill file-handling` for the full reference syntax including `.raw`, `.base64`, and `.extracted` suffixes.

### Tool Config Schema

```json
{
  "id": "kebab-case-tool-name",
  "instruction": "Brief 1-2 sentence description of what this tool does and returns",
  "steps": [
    {
      "id": "unique-step-id",
      "config": {
        "type": "request",
        "systemId": "example_system",
        "url": "<<example_system_url>>/endpoint?param=<<payload_field>>",
        "method": "GET",
        "headers": { "Authorization": "Bearer <<example_system_access_token>>" },
        "queryParams": { "limit": "10" },
        "body": "{ \"key\": \"<<payload_field>>\" }"
      },
      "dataSelector": "(sourceData) => sourceData.previousStep.data.items",
      "failureBehavior": "fail",
      "modify": false
    }
  ],
  "outputTransform": "(sourceData) => sourceData.stepId.data",
  "outputSchema": { "type": "object", "properties": {} },
  "inputSchema": { "type": "object", "properties": {} }
}
```

**Request step fields** (HTTP, Postgres, MSSQL, Redis, MongoDB, FTP/SFTP, SMB) — see protocol-specific references for full details:

| Field         | Type   | Description                                                        |
| ------------- | ------ | ------------------------------------------------------------------ |
| `type`        | string | `"request"` (default, can be omitted)                              |
| `systemId`    | string | Optional. Resolves connection secrets as `<<systemId_secretName>>` |
| `url`         | string | Full URL with `<<variable>>` placeholders. Required.               |
| `method`      | string | HTTP method (HTTP only)                                            |
| `headers`     | object | HTTP headers with secret placeholders (HTTP only)                  |
| `queryParams` | object | URL query parameters (HTTP only)                                   |
| `body`        | string | Request body / DB query / Redis command / file operation           |
| `pagination`  | object | Auto-pagination config (HTTP only, see `sg skill http`)            |

**Transform step fields:**

| Field           | Type   | Description                                        |
| --------------- | ------ | -------------------------------------------------- |
| `type`          | string | `"transform"` — required for transform steps       |
| `transformCode` | string | `(sourceData) => transformedData` — single-line JS |

Transform steps do NOT have `systemId`, `url`, `method`, `headers`, `body`, `queryParams`, or `pagination`.

**Step behavior fields:**

| Field             | Type    | Description                                                                                                       |
| ----------------- | ------- | ----------------------------------------------------------------------------------------------------------------- |
| `dataSelector`    | string  | JS function controlling step input and loop mode                                                                  |
| `failureBehavior` | string  | `fail` (default) or `continue`                                                                                    |
| `modify`          | boolean | Defaults to `false`. Set `true` when the step writes, updates, or deletes live data or has transform side effects |

### Expression Syntax (`<<>>`)

All step config fields (url, headers, body, queryParams) support `<<expression>>` placeholders.

**Simple top-level keys** — only these work without arrow functions:

```
<<userId>>             payload inputs
<<currentItem>>        whole current loop item
<<page>> <<offset>> <<cursor>> <<limit>> <<pageSize>>   pagination variables
<<systemId_api_key>>   connection secrets (namespaced: systemId_secretName)
<<systemId_url>>       connection base URLs (namespaced: systemId_url)
<<sg_auth_email>>      email of the user triggering this run (in scheduled runs: the schedule creator)
<<sg_auth_jwt>>        short-lived signed JWT proving the identity of the user triggering this run; receivers verify it against superglue's outbound JWKS endpoint (/api/auth/outbound-jwks on the web app origin)
```

Simple `<<varName>>` only works for top-level keys. No dots, no nesting. `<<currentItem.id>>`, `<<sourceData.userId>>`, `<<user.name>>` all FAIL at runtime.

**Arrow function expressions** — for everything else:

```
<<(sourceData) => sourceData.currentItem.player_id>>
<<(sourceData) => sourceData.getUsers.data.map(u => u.id)>>
<<(sourceData) => JSON.stringify({ ids: sourceData.fetchUsers.data.map(u => u.id) })>>
```

Object/array return values are `JSON.stringify`'d automatically when spliced into strings.

### sourceData Object

`sourceData` is the cumulative state available to every JS expression, data selector, and transform:

```javascript
sourceData = {
  // Payload fields at root level, not under sourceData.payload
  userId: "123",
  date: "2024-01-15",

  // Previous step results, keyed by step ID
  getUsers: { currentItem: {}, data: { users: [...] }, success: true },   // object selector
  fetchDetails: [                                                           // array selector
    { currentItem: "id1", data: { name: "Alice" }, success: true },
    { currentItem: "id2", data: { name: "Bob" }, success: true }
  ],

  // Current loop item (only set inside a looping step's config)
  currentItem: { id: 1 },

  // Persistent per-tool state (see Persistent Tool State)
  persistedState: { lastSyncedAt: "..." },

  // Credentials (flattened, namespaced)
  my_api_access_token: "...",
  my_api_api_key: "..."
}
```

### Persistent Tool State

`sourceData.persistedState` is a per-tool key-value object that persists across runs of a saved tool. It is loaded before the run starts and written back only after the workflow and run record complete successfully. A failed step that stops execution, failed output processing, cancellation, or run-finalization failure leaves the previous state unchanged. A step with `failureBehavior: "continue"` does not fail the run, so earlier state changes can still commit when the remaining workflow succeeds.

- Write it by setting keys inside a transform: `(sourceData) => { sourceData.persistedState.cursor = sourceData.fetchOrders.data.nextCursor; return sourceData.fetchOrders.data.items; }`. Never reassign `sourceData.persistedState` itself — whether reassignment takes effect depends on the execution context, so only key mutation is reliable.
- Read it anywhere: `<<(sourceData) => sourceData.persistedState.lastSyncedAt || "2024-01-01">>`. A tool's first run starts with `{}`, so every read needs a fallback.
- Inline runs (`sg tool run` with an unsaved config) start with empty state and do not persist it; only saved-tool runs (frontend, agent, REST, MCP, webhook, schedule, tool-chain) persist state.
- Limits: 100 keys, 64KB per value. Exceeding a limit rejects the entire state write and records a run warning — the run itself still succeeds.
- Concurrent runs of the same tool are reconciled per key with compare-and-set: if another run changed a key first, this run's value for that key is discarded and a run warning is recorded.
- Batch continuation: process a large import in manageable batches and save the next cursor, so each scheduled run continues where the previous run stopped.
- Polling-based change detection: poll an API on a schedule, compare its version or fingerprint with the previous result, and trigger follow-up work only when it changes. This is useful when the provider lacks the required webhook.
- Incremental syncs and dedupe: store a timestamp or cursor for new records, or a bounded set such as `persistedState.seenIds`.
- State gives at-least-once execution with progress tracking, never exactly-once: crashes, concurrent-run conflicts, and state resets all cause re-processing, which re-executes side effects. Steps that write to external systems must be replay-safe — upsert by a stable external id or pass an idempotency key — or duplicates will land in the target system.
- Keep set-valued keys bounded (e.g. keep only the most recent ~1,000 ids): an unbounded set eventually exceeds the 64KB value limit, which rejects the tool's entire state write on every run.
- Never copy credential values into state — state is stored unencrypted and readable by anyone with read access to the tool.
- Inspect current state via `sg tool state get <toolId>` (values matching known connection secrets are masked); reset it via `sg tool state reset <toolId>`. A reset wins over in-flight runs: their updates to pre-reset keys are discarded as conflicts; only keys they newly add are kept.
- Set state deliberately via `sg tool state set <toolId> --state '<json>'` (or `--state-file`) — a full replace, subject to the same key and size limits. To test warm-state behavior without touching real state, pass `--state-fixture '<json>'` (or `--state-fixture-file`) to `sg tool run`: it seeds `sourceData.persistedState` for that run and the run never saves state changes. Side effects still execute, including `tool:` chain webhooks — a chained tool runs for real against its own real state.

### Naming Rules — Avoiding Key Collisions

Everything in `sourceData` shares ONE flat namespace. Saving a tool rejects payload input keys and step ids that collide with it:

- `__files__`, `currentItem`, `persistedState`, `sg_auth_email`, `sg_auth_jwt` — injected by the runtime
- `page`, `offset`, `cursor`, `limit`, `pageSize` — rejected only when the tool has a paginated step, because they would shadow the live pagination counters; on non-paginated tools they are allowed but discouraged (a later edit that adds pagination will force a rename)
- the tool's own step ids — the step result overwrites a same-named payload key
- anything starting with `<systemId>_` for a system the tool uses — the entire prefix is reserved for namespaced secrets (`<systemId>_<secretName>`, `<systemId>_url`), even names that don't match an existing secret, because secrets added to a connection later would silently shadow the input

Safe naming: payload inputs get specific, domain-flavored names (`customerId`, `reportMonth`, `maxResults` — prefer `maxResults` over `limit` even on non-paginated tools, and never prefix an input with a referenced system's id); step ids are verb-prefixed camelCase (`fetchUsers`) and distinct from every payload key. If the user asks for an input named like a reserved key, use a safe alternative and explain why.

### Step Result Envelopes

**Every** step result is wrapped in `{ currentItem, data, success }`. Account for it when writing data selectors or transforms.

- **Object selector (or none)** — access via `sourceData.stepId.data`
- **Array selector (loop)** — array of envelopes: `sourceData.stepId.map(i => i.data)`
- **Paginated step** — all pages merged into a single `.data` field: access via `sourceData.stepId.data`. Do NOT `.map()` over it — returns a single object if one result, array if multiple (unwrapped from single-element array).

Read step results through `.data`: `sourceData.stepId.results` hits the envelope, not the API response.

### Data Selectors

Control what a step receives as input and whether it loops:

| Return type        | Behavior                            |
| ------------------ | ----------------------------------- |
| Single object      | Step runs once with that object     |
| Array              | Step runs once per item (loop mode) |
| `undefined`/`null` | Step receives full sourceData       |

In loop mode, `sourceData.currentItem` is set to the current array element. Empty arrays are valid — the step skips execution.

### Transform Steps vs outputTransform

| Need                                        | Use                                                                    |
| ------------------------------------------- | ---------------------------------------------------------------------- |
| Reshape data for a SUBSEQUENT request step  | Transform step (`config.type: "transform"`)                            |
| Shape the final tool output                 | `outputTransform` (runs after all steps; slightly different signature) |
| Control input / looping for a step          | `dataSelector` on the step                                             |
| Inline data computation in URL/body/headers | `<<(sourceData) => ...>>` expressions                                  |

`outputTransform` must be a single-line JS string (no literal newlines or tabs).

**File output:** To make files downloadable from the tool's API response, set `outputFile: true` on the step that produces the file. The `outputTransform` is for shaping JSON data only — it does not handle files. Libraries `Papa` (CSV), `XLSX` (Excel), and `yaml` (YAML) are available in all transforms. See `sg skill file-handling` for details. Use `sg run download <runId>` to download artifacts.

**Complex request bodies** — when a body needs data from multiple steps or aggregation, use a preceding transform step:

```javascript
// Step: prepareBody (transform)
transformCode: "(sourceData) => { var items = sourceData.step1.data.results; return { data: items.filter(function(i) { return i.active; }), count: items.length }; }";

// Step: submitData (request)
body: "<<(sourceData) => JSON.stringify(sourceData.prepareBody.data)>>";
```

### Execution Pipeline

For each step in order:

1. Build `sourceData`: `{ ...originalPayload, ...previousStepResults, ...credentials }`
2. Run `dataSelector(sourceData)` → determines single vs loop execution
3. For each item: merge `currentItem` into `sourceData`, resolve `<<>>` variables, execute step
   - **Request step**: makes the HTTP/DB/FTP/Redis call, raw response becomes `.data`
   - **Transform step**: runs `transformCode(sourceData)`, return value becomes `.data`
4. Wrap result: `{ currentItem, data, success }` and store in `sourceData[stepId]`
5. After all steps: run `outputTransform(sourceData)` to shape final output

All user-provided JS runs in an isolated Deno sandbox.

### Connections and placeholders

Secrets are referenced by name as `<<systemId_credentialKey>>` and resolved from the selected connection at execution time. Reference them explicitly:

```
System id="stripe", selected connection has secret named: api_key
→ Available as: <<stripe_api_key>>
```

**Auth header patterns for tool steps** (`sg system call` adds the Bearer or Basic header itself):

```json
{"Authorization": "Bearer <<stripe_api_key>>"}
{"Authorization": "Bearer <<gmail_access_token>>"}
{"X-API-Key": "<<my_api_api_key>>"}
{"Authorization": "Basic <<my_api_username>>:<<my_api_password>>"}
```

Basic auth auto-encodes: if the value after `Basic ` isn't already base64, the engine encodes it.

**Connection URL variables** — use these instead of hardcoding base URLs. They resolve the URL of the selected connection for the exact referenced system ID:

```json
{ "url": "<<salesforce_url>>/services/data/v58.0/sobjects/Account" }
```

`<<systemId_url>>` resolves to the selected connection's `url`. Set it with `sg system connection set --system-id <id> --credentials '{...}' --url <url>` when each tenant has its own host; pass an empty string to clear it. A deployment with `SECRET_HOST_BINDING=enforce` (default) refuses calls that send the connection's secrets to another host; with `SECRET_HOST_BINDING=log` it only logs them. Tool runs that hold connection secrets cannot reach request echo and capture services, and run results show the connections' secret values as `****`. A request step with a system reaches only that system's hosts and drops secret headers on a redirect to another origin; a step without a system gets only the connections' public values (usernames, identifiers such as `account_id`, and URLs without a password); transform code still reads every connection's secrets, and a request it sends with a secret to another host is logged or refused like any other. A host on the allowed list can still forward the secrets. `--allowed-hosts "host1,host2:8443"` adds hosts that may receive the secrets.

**Credential lifecycle:**

OAuth saves provider metadata from both the callback and token response automatically, including company IDs and instance URLs. Ordinary field names become connection secrets, such as `realmId` or `instance_url`; use their `<<systemId_secretName>>` placeholders before asking the user for these values. The `oauth_metadata` secret holds the metadata as JSON under `callback` and `tokenResponse`, including nested fields and names that cannot be secret names. For example, `<<(data) => JSON.parse(data.my_api_oauth_metadata).tokenResponse.team.id>>` reads a nested team ID. Refresh preserves omitted metadata and updates fields the provider returns. Callback data cannot replace OAuth tokens or client configuration.

- Pass all secret values via `--credentials '{"api_key":"...","client_secret":"..."}'` on create/edit
- Use `sg system connection set --system-id <id> --credentials '{...}'` to save secrets on the current API-key user's connection
- Use `sg system connection get --system-id <id>` to inspect the current user's secret names and whether each has a non-empty value; secret values are never returned, and a URL password, secret query parameter or stored secret in the URL shows masked (sending the masked URL back unchanged keeps the stored value; any other URL with masked parts is refused)
- OAuth tokens (`access_token`, `refresh_token`) auto-refresh before each step execution
- Non-sensitive fields (`client_id`, `auth_url`, `token_url`) can be submitted alongside secrets in the same `--credentials` JSON

**System IDs:** a system ID groups connections and resolves tool steps and placeholders. Use existing IDs exactly as written, including case; a tool can reference an ID that no connection uses yet, so create a connection with that exact ID. For a new ID, use the matching template's `id`, such as `hubspot`; otherwise use lowercase letters, digits, and underscores, such as `acme_billing`. The server saves IDs as sent and does not correct them. Do not rename a working system ID to match a template.

**Templates:** matched by system id (or connection url) and supply display and OAuth defaults. `sg system find --id <id>` shows the matched template.

- **superglue-managed OAuth** (no user `client_id`/`client_secret` needed): `sg system oauth-apps --system-id <id>` lists an app with `source: "superglue"` when this deployment has one, such as for gmail, googleDrive, outlookMail, microsoftTeams, slack, salesforce, notion, and asana
- **Common OAuth templates:** gmail, googleDrive, googleCalendar, googleSheets, slack, salesforce, github, jira, confluence, notion, airtable, hubspot, shopify, dropbox, zoom, microsoft

**Custom OAuth (no template):** put the client config on your connection's authentication:

```bash
sg system connection set --system-id my_api --url https://api.example.com --credentials '{}' \
  --authentication '{"type":"oauth2","clientId":"...","clientSecret":"...","authUrl":"https://example.com/oauth/authorize","tokenUrl":"https://example.com/oauth/token"}'
```

### Deployment

After building and saving, tools can be invoked from code via REST API, SDK, or webhook. See `sg skill integration` for complete SDK (TypeScript/Python), REST API, and webhook examples including retry patterns.

**IP whitelisting:** if a customer's system requires IP whitelisting for firewall rules, security groups, or vendor access controls, superglue Cloud outbound requests come from `34.234.12.178` and `18.198.191.215`. These IPs apply to superglue Cloud only; self-hosted and enterprise deployments use deployment-specific networking.

Quick reference:

```bash
# REST (sync)
curl -X POST "https://api.superglue.cloud/v1/tools/{toolId}/run" \
  -H "Authorization: Bearer $SUPERGLUE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"inputs":{"userId":"123"}}'

# Webhook trigger (async, fire-and-forget)
curl -X POST "https://api.superglue.cloud/v1/hooks/{toolId}?token=$SUPERGLUE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"userId":"123"}'
```

---

## Common Pitfalls

- **Guessing API endpoints** — verify against provider documentation, then check uncertain request shapes with `sg system call`
- **`systemId` in the wrong place** — it belongs inside `step.config.systemId`, not on the step object
- **`<<(sourceData) => sourceData.payload.X>>`** — payload fields are at root level of `sourceData`, not under `.payload`
- **`<<currentItem.id>>`** — must use arrow function syntax: `<<(sourceData) => sourceData.currentItem.id>>`
- **Hardcoded pagination params** — use `<<page>>`, `<<offset>>`, `<<cursor>>`, `<<limit>>`
- **Missing auth headers** — credentials are never automatically included in any protocol, including for OAuth connections (only token refresh is automatic)
- **Hardcoded base URLs** — prefer connection URL variables (`<<systemId_url>>`) so tools follow the selected connection's URL
- **Empty `instruction`** — never leave the tool-level `instruction` blank
- **Adding `outputSchema` unsolicited** — only add when the user explicitly requests a specific response structure
- **Multi-line `outputTransform`** — must be a single-line JS string (no literal newlines or tabs)
- **Regex literals in transforms** — `/.../ ` literals and complex escapes corrupt during serialization. Use `new RegExp()`, `.split()`, or `new URL()` instead
- **Complex bodies inline** — for bodies built from multiple steps, use a preceding transform step rather than stuffing multi-statement logic into `<<>>` expressions
- **Double-encoded JSON** — when the body contains nested/stringified JSON (e.g. LLM APIs), have `<<>>` expressions return a string via `JSON.stringify(...)`, and use a single expression for the whole body rather than mixing `<<>>` with static JSON
- **Live-data writes** — Set `modify: true` for writes, updates, deletes, and transform side effects. Judge side effects, not HTTP method alone
- **Leaving clutter behind** — change what you made in place instead of adding another version. Before you report the work done, remove the helper scripts, test files, and exports that you made only to do or test the work, and ask about everything else. Where a system cannot delete them, switch them off and move their files to a folder named `superglue archive`. Tell the user what stays and why
- **Saving without approval** — always present `sg tool run` results and ask before `sg tool save`
- **Reserved key collisions** — payload inputs or step ids named after reserved/injected keys (see Naming Rules) are rejected at save time; pick a different name instead of retrying

---

## Error Recovery

For protocol-specific error recovery (HTTP, Postgres, MSSQL, Redis, MongoDB, GraphQL, SFTP/SMB), run `sg skill <protocol>`. General strategies below.

Every failed command exits with code 1 and prints its JSON on stderr. This includes a failed `sg tool run`, whose result keeps the same fields as a successful run.

### Tool config fails validation

`sg tool run --config-file` or `sg tool save` returns a validation error. Read the message, fix the config, and re-run. Common causes: missing `id` (required to save), empty `steps`, missing `url` on request steps, missing `transformCode` on transform steps, `systemId` on the step object instead of `step.config.systemId`, or a key name collision (see Naming Rules) — rename the flagged input or step id.

### Tool runs but a step fails

1. Re-run with `--include-step-results` to see raw per-step responses and `data` fields
2. Use `sg system call` to test the failing endpoint directly — isolates step config vs system/auth issues
3. Use `sg system find --id <systemId>` to verify the stored secret names match what the step references
4. For HTTP: run `sg skill http` and follow the error recovery section (endpoint vs system isolation, credential scopes, rate limiting)
5. For databases: run `sg skill postgres` or `sg skill mssql` — SSL/TLS and schema issues are common causes
6. Consult provider documentation and web search to verify the current API shape. APIs change across versions

### Authentication failures

1. Run `sg system find --id <systemId>` → check which secret names are present and whether they have non-empty values
2. For OAuth: re-run `sg system oauth` if tokens are missing or expired
3. For custom OAuth: verify `client_id`, `client_secret`, `auth_url`, `token_url` are all present. Confirm the redirect URI is registered on the provider's OAuth app
4. Check scopes — 403 / empty responses often mean the token lacks required scopes

### Connection save fails

1. Check for an existing connection under the id with `sg system connection get --system-id <id>`; `set` updates it in place
2. Ensure the id uses only lowercase letters, numbers, underscores, and hyphens
3. For templated systems, use the template id as the system id so the template applies

### Data selector / transform returns wrong data

1. Confirm whether the upstream step used an object selector (access `.data` directly) or an array selector (access via `.map(i => i.data)`)
2. Re-run with `--include-step-results` to see the exact envelope shape
3. Paginated steps merge into a single `.data` field — do not `.map()` over them
4. Verify `sourceData.currentItem` is only referenced inside looping steps (set by the step's own `dataSelector`, not upstream)

### Persistent failures

After 3-5 unsuccessful iterations on the same step, stop and ask the user for clarification or additional context (credentials, docs, expected payload shape). Don't keep guessing — gather evidence first.
