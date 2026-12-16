# BrainBox Client Setup

This repository provides everything you need to explore the BrainBox context layer for your agents — including creating and querying your knowledge base and MCP integrations.

- **Product / app:** https://ctx.brainbox-ai.app/
- **Website:** https://brainbox-ai.app/

---

## Prerequisites

Before getting started, obtain the following (your org admin can generate these from the BrainBox app at [ctx.brainbox-ai.app/orgs](https://ctx.brainbox-ai.app/orgs) — open your org's API keys page for org/tenant keys, or a project's page for its project key):

| Credential | Purpose |
|---|---|
| Org & project name | Identifies your BrainBox project |
| `BRAINBOX_API_KEY` | Org-level key for CLI operations (starts with `bb_`) |
| `BRAINBOX_MCP_KEY` | Project-level key for the BrainBox MCP server (starts with `bb_proj_`) |
| `BRAINBOX_TENANT_KEY` | Tenant-level key for the BrainBox MCP server (starts with `bb_tenant_`) |

### Knowledge scopes

BrainBox knowledge can be shared or isolated at three levels — pick whichever key/URL pair fits how you want to query:

| Scope | Covers | Access | Key prefix | MCP path |
|---|---|---|---|---|
| **Project** | One project's knowledge only | Read / write | `bb_proj_` | `/api/mcp` |
| **Tenant** | One or more projects grouped together | Read-only (learnings save to the tenant scope; an admin can later promote them into a project) | `bb_tenant_` | `/api/tenant-mcp` |
| **Org** | Every project in the org | Confirm access level on the [orgs page](https://ctx.brainbox-ai.app/orgs) | `bb_` (same as `BRAINBOX_API_KEY`) | `/api/org-mcp` |

Only set up the MCP server for the scope(s) you actually need — the configs for all three are below.

---

## Installation

Requires Node >=22.3.

1. **Copy and configure the environment file:**

   ```bash
   cp env.example .env
   # Open .env and fill in your credentials
   ```

2. **Load environment variables and install dependencies:**

   ```bash
   set -a; source .env; set +a   # export the variables so the CLI can see them
   npm install
   ```

   This installs the BrainBox CLI (`brainbox`) and SDK (`@brainbox-labs/sdk`) from public npm — no GitHub token or `.npmrc` needed. Run `npm update` later to pick up new versions.

3. **Install the BrainBox Claude Code plugin** (provides the slash commands `/brain:brain-setup`, `/brain:brain-ingest`, `/brain:brain-recall`, `/brain:brain-workflow`, etc. and the brain MCP server):

   ```bash
   npx brainbox init
   ```

   `brainbox init` signs you in, lets you pick sample data or a project, and installs the plugin.

---

## Ingesting Data into the Brain

Use the `/brain:brain-ingest` skill to teach BrainBox about your data — databases, SQL files and documents are ingested in one step and published as a new brain version.

To start, simply run `/brain:brain-ingest` in Claude Code and follow the guided steps, or run it directly from the CLI:

```bash
npx brainbox ingest "$DATABASE_URL" --org "$BRAINBOX_ORG" --project "$BRAINBOX_PROJECT"   # add --review to stop before publishing
```

`bash connect.sh` does the same using the values in `.env`.

With `--review`, ingest stops before publishing and prints a context ID (`ctx_…`); approve it with `npx brainbox repo meta approve <context-id>` (needs CLI ≥ 0.20.12).

> **Postgres:** use `postgres://user:pass@host:5432/dbname` as `DATABASE_URL`, e.g. `postgres://analyst:secret@db.internal:5432/analytics`.
>
> **Two databases in one project?** Each source is labelled with its database name by default; if the names collide, pass a distinct `--source-name <label>` (letters, digits, `_ . -`; never a URL) to `brainbox ingest` (needs CLI ≥ 0.20.14).
>
> **Athena:** use a native `athena://<region>/<database>?catalog=AwsDataCatalog&workgroup=primary&output=s3://your-results-bucket/` URL as `DATABASE_URL`. Requires `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` in `.env`, and `@brainbox-labs/cli` >= 0.9.0 — run `npm update` if `brainbox --version` reports older. (Trino connection strings with `--dialect athena` also work if you're federating through an existing Trino cluster.)
>
> **Trino:** use `trino://user[:password]@host:8080/catalog[/schema][?ssl=true]` as `DATABASE_URL`, e.g. `trino://analyst:secret@trino.internal:8080/hive/analytics?ssl=true`. Requires the optional `trino-client` npm package to be installed.

---

## TypeScript agent examples

Runnable agent loops using the SDK live in [`examples/`](examples/): `agent-sdk-anthropic` (Claude, recommended starting point), `agent-sdk-vertex` (Gemini on Vertex AI), `agent-vertex` (raw MCP client), plus `ingest-and-query` and `ingest-correct-query`. Each has its own README.

---

## Querying the Brain

The BrainBox brain describes **what** your data means — entities, relationships, business rules, and workflows. For live data, use the local MCP tools or direct database access.

### MCP Server Configuration

Add the following to your Claude MCP configuration (e.g., `.mcp.json`). Use whichever scope matches the key you generated from the [orgs page](https://ctx.brainbox-ai.app/orgs):

**Project-level** (scoped to a single BrainBox project, key starts with `bb_proj_`):

```json
{
  "mcpServers": {
    "brain": {
      "url": "https://ctx.brainbox-ai.app/api/mcp",
      "headers": {
        "Authorization": "Bearer <BRAINBOX_MCP_KEY>"
      },
      "type": "http"
    }
  }
}
```

**Tenant-level** (key starts with `bb_tenant_`):

```json
{
  "mcpServers": {
    "brainTenant": {
      "url": "https://ctx.brainbox-ai.app/api/tenant-mcp",
      "headers": {
        "Authorization": "Bearer <BRAINBOX_TENANT_KEY>"
      },
      "type": "http"
    }
  }
}
```

**Org-level** (org-wide across all projects, key starts with `bb_` — same key as `BRAINBOX_API_KEY`):

```json
{
  "mcpServers": {
    "brainOrg": {
      "url": "https://ctx.brainbox-ai.app/api/org-mcp",
      "headers": {
        "Authorization": "Bearer <BRAINBOX_API_KEY>"
      },
      "type": "http"
    }
  }
}
```

---

### Recommended tool call sequence

Always follow this order to orient before drilling in:

1. `get_index` — retrieve an orientation snapshot of the brain
2. `list_learnings` / `create_learning` — **required** if `get_index` returns a non-empty `learnings` array; save new learnings back as you go
3. `recall_domain`, `recall_wiki`, `research_task` — targeted exploration

---

### Local MCP (live SQL data access)

Advanced, experimental use case: BrainBox can generate MCP tools tailored to your SQL queries. To use those generated tools, run the MCP server locally against your own database.

First, start the local development server:

```bash
./node_modules/.bin/brainbox dev start --no-brain
```

Then register it with Claude Code:

```bash
claude mcp add --transport http brainbox-local http://localhost:3100/mcp
```

#### Direct database access

If the local MCP tools do not cover a query, connect directly:

```bash
psql $DATABASE_URL
```

The `DATABASE_URL` credential is defined in your `.env` file.

