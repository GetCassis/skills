# Adding new domains and business knowledge to your Cassis context

This guide is for teams with a live Cassis project who want to extend coverage themselves: new schemas, new domains, richer business context. It shows how to turn the context you already have (schema dumps, dbt YAML, query history, internal docs, agent skills) into context files, with a coding agent like Claude Code doing the bulk of the writing and you reviewing.

You will use three tools together:

- **Your git repository**, where the context lives as Markdown domain docs plus YAML data files (see [Context in Git](https://docs.getcassis.com/build/git-workflow/))
- **cassis-cli**, to validate, test, and publish (see [CLI reference](https://docs.getcassis.com/reference/cli/))
- **A coding agent**, guided by `cassis/AGENTS.md` and the prompts below

**CLI first.** An agent that has a shell prefers the `cassis` CLI over the Cassis MCP tools for everything except asking a question (`ask_question`) and sending feedback (`submit_feedback`). The CLI does the same work for fewer tokens: a command takes several ids at once and writes a large result to a file instead of the agent's context. The MCP tools are for an agent that has no shell.

If your agent is Claude Code, skip the copy-paste prompts: install the [`cassis-ontology-authoring` skill](https://github.com/GetCassis/skills) (`/plugin marketplace add GetCassis/skills`, then `/plugin install cassis-ontology-authoring@cassis`) and it runs this whole workflow, preflight checks and validation included. The prompts below are for agents that can't install skills (Dust, Cursor, claude.ai).

## How the pieces fit

```mermaid
flowchart LR
    agent["Coding agent<br/>Claude Code, Dust, Cursor"]
    repo["Your git repo<br/>cassis/ Markdown + YAML + AGENTS.md"]
    cli["cassis-cli<br/>check · fmt · test · eval"]
    cassis["Cassis project<br/>published context, issues, evals"]
    wh[("Warehouse<br/>or schema dumps")]
    users["Data consumers' agents<br/>MCP, Slack, app"]

    agent -->|"writes Markdown + YAML, guided by AGENTS.md"| repo
    cli -->|"validates and tests locally"| repo
    repo -->|"merge to default branch = publish"| cassis
    cli <-->|"pull / upload"| cassis
    wh -->|"source schema"| cassis
    cassis -->|"grounded answers"| users
    users -->|"use and corrections feed issues"| cassis
```

Everything on the left is yours: the files in your repo are the source of truth, your agent writes them, the CLI checks them without touching production. Nothing reaches your data consumers until a merge to the default branch publishes a new version. Real use then flows back as issues, which is where the maintenance loop (end of this guide) picks up.

## What the context is made of

| File | What it holds |
|---|---|
| `cassis/project.yml` | Project id and format version |
| `cassis/domains/README.md` | The root domain: high-level knowledge for the whole context |
| `cassis/domains/<path>/README.md` | A business domain, as a Markdown doc: frontmatter for the structured fields, a body that explains the domain, routes between tables, and links topic docs |
| `cassis/tables/<schema>/<table>.yml` | One table: grain, description, columns with descriptions, synonyms and the values they store (`enum_values`) |
| `cassis/metrics/<name>.yml` | One metric: definition, SQL, grain |
| `cassis/joins.yml` | All join paths, centralized |

Domains are Markdown documents in a Cassis profile inspired by [OKF (Open Knowledge Format)](https://github.com/GoogleCloudPlatform/knowledge-catalog/tree/main/okf), so they render natively when you browse the repo. Tables, joins, and metrics stay YAML: they're data, not documents. Full field-by-field reference: [context schema](https://docs.getcassis.com/reference/schema/). For a complete example of what "done" looks like, read the [Stallora context](https://github.com/GetCassis/cassis-ontology-examples/tree/main/examples/stallora/cassis): note how the domain READMEs route the agent between tables, and how deep rules live in topic subdomains like `marketplace/measuring-sales`.

## Before you start

1. **Set up the repo.** Connect Git ([how](https://docs.getcassis.com/build/git-connect/)), or work CLI-only while iterating and wire up sync later.
2. **Install the CLI.** Python 3.10+, then `pip install -U cassis-cli` (4.0.0 or newer: the Cassis server refuses an older CLI, and this guide uses the 4.0 command names). Sign in with `cassis login`, or create an API key under Organization settings and export it as `CASSIS_API_KEY` (what CI uses); `cassis auth status` shows the account and server in use. The project id is read from `cassis/project.yml`; set `CASSIS_PROJECT_ID` only to override it.
3. **Pull and format.**

```bash
cassis context pull   # fresh copy of the project's context
cassis context fmt    # canonical formatting; writes cassis/AGENTS.md
```

`cassis/AGENTS.md` is the context design guide: where rules belong, how to write descriptions, metric conventions, and the extension-pass process itself (structure before content). **Have your agent read it before any edit.** It updates with the CLI, so `pip install -U cassis-cli` now and then.

**Migrating an older repo:** if your tree still has the legacy YAML domain files (`_project.yml`, `_domain.yml`), the first `fmt` or `pull` rewrites it to the Markdown layout automatically and refreshes AGENTS.md. Expect that one-time diff, and merge it as its own PR before any content work.

4. **Check the source schema.** The context can only map tables Cassis can see. Verify with `cassis schema pull`: it writes the schema Cassis last observed to `cassis/.schema.json` (gitignored), a file to read or grep. An agent with no shell uses the `get_source_schema` MCP tool, where `search` finds tables by name. If a table is missing there: connected warehouses sync automatically; on a metadata-only project, upload the DDL first (`cassis schema push <ddl>`, or "Update from DDL" on the Schema page) before adding its tables.

## Pick your path by the context you have

| What you have | What it becomes | How |
|---|---|---|
| Schema dump or DDLs | New table files plus a domain skeleton | Prompt 1 below |
| dbt YAML and docs | Descriptions where warehouse comments fall short, synonyms | Prompt 2 |
| Query history, dashboard SQL | Metrics, join paths, stored values, gotchas | Prompt 3 |
| Internal docs, runbooks, agent skills, personal notes | Domain and topic READMEs | Prompt 2 |
| An expert's head | Eval cases plus domain rules | Verification loop below |

## The working loop

Whatever the source, an extension pass has three phases: **scope** what you're adding, **evaluate the domain hierarchy** and whether it needs to change, then **fill bottom-up**. You read top-down, but you write bottom-up. The full rules are doctrine in your repo's `cassis/AGENTS.md` ("Extension passes: structure before content"); in practice:

1. Create a branch.
2. Point your agent at the repo and have it read `cassis/AGENTS.md` first.
3. Think structure before content: review the existing domain tree and decide whether the new material extends a domain, reworks its shape, or deserves a new one. Have the proposed tree reviewed first; structure is cheap to review and expensive to redo. Once approved, create the domain files with frontmatter only, since every table and metric names a domain path that must resolve.
4. Feed it **one source, one domain at a time**, and fill bottom-up: table and column facts first, then metrics and joins; each domain README body comes last, written from what's left (AGENTS.md explains how that order enforces its one-home rule). If filling reveals the tree was wrong, go back and re-propose the structure before continuing. A mega-prompt covering ten schemas produces mush.
5. After each batch:

```bash
cassis context fmt && cassis context check
```

In a checkout bound to a project, `check` also warns about eval cases whose gold SQL reads tables your change removes.

6. Probe the change with a real question:

```bash
cassis context test -q "a question this new context should now answer"
```

7. When an expert confirms an answer the business relies on, protect it with an eval case:

```bash
cassis eval cases add -q "the confirmed question" --gold-sql "the correct SQL"
cassis eval run        # protect against regressions from now on
```

`cases add` warns when the gold SQL reads a table the context lacks or a name it can't resolve; when the case guards a change still in a pull request, add `--pending-change` so its check waits for the publication. Cassis then runs the new case three times in the background, and `cassis eval cases list` flags it if the attempts disagree or none passed. If a case later looks noisy, `cassis eval cases show <case-id>` shows its pass rate and whether repeated runs disagree, and `cassis eval run --case <case-id> --repeat 3` says whether the agent or the judge is the one wavering.

8. Review the flagged unknowns with your agent before shipping. Anything you can answer on the spot gets folded into the context as one more batch; the rest travels in the PR body for later.
9. Open a PR. On a GitHub-synced project, Cassis posts the `cassis / ontology validation` check on it automatically; on GitLab or Bitbucket, a `cassis context check` job in your own pipeline is the equivalent gate. A human reviews, and merging to the default branch publishes the new version.

### Prompt 1: add a schema

> Read cassis/AGENTS.md. Attached is an information_schema dump for schema X. Create `tables/X/*.yml` for these tables following the repo's conventions, and a `domains/<path>/README.md` grouping them, with a body that maps the tables and how they relate. Only state what the schema proves (grain, types, keys). Where business meaning is uncertain, leave the description factual and add the open question to a TODO list for my review. Do not invent semantics.

### Prompt 2: fold in prose context

> Read cassis/AGENTS.md. Attached is an internal doc about TOPIC. Fold it into the context: durable business rules and routing into the right domain's `README.md`, column-level facts into column descriptions, a column's complete set of stored values into its `enum_values` (each value's meaning in its own description; a hedged or partial list stays out), metric definitions into `metrics/*.yml`. Don't copy a description the warehouse already carries as a comment (including dbt descriptions written with `persist_docs`): the agent reads those comments already, so write a description only where the comment is missing, wrong or incomplete. If anything contradicts the existing context, flag it to me instead of overwriting.

### Prompt 3: mine query history

> Read cassis/AGENTS.md. Attached are frequently run queries against schema X. Extract recurring metrics (name, grain, SQL), join paths missing from `joins.yml`, and gotchas (filters everyone applies, magic values, date guards). Values the queries filter on go in the column's `enum_values` only once the full set is verified (a `SELECT DISTINCT`, a `CHECK` constraint); a filter's `IN (...)` is not proof of completeness. Propose them as context files. Where two queries disagree on a definition, include both with the difference spelled out.

## Keeping a big domain from exploding

Some domains carry hundreds of tables and messy, overlapping concepts. What works:

- **One domain at a time, split into subdomains.** Deep rules go in a subdomain's `README.md`, table files stay factual.
- **Coverage first, polish later.** A table with a correct grain and honest column descriptions beats an absent one. The goal of a first pass is that the agent never says "I don't know this table."
- **Order by demand.** Covering a whole warehouse? Sequence domains by query-history volume and by who is asking, and inside each domain start with the trap-prone core tables.
- **Flag, don't guess.** An explicitly flagged unknown is recoverable; an invented definition poisons answers silently.
- **Evals are the ratchet.** An answer an expert has confirmed and the business relies on becomes an eval case, so it cannot break unnoticed. Keep the list short: a case nobody would act on is not worth its run.

## Once it's live: maintenance

Real use starts feeding back. Cassis detects recurring problems from conversations and failing evals; your agent reads the queue with the CLI (`cassis issues list`, `cassis issues show`, `cassis issues evidence`), fixes the files on a branch, and opens a PR whose description says `Resolves <issue-id>`: on a project synced with its git repository, Cassis resolves the issue when the PR is merged and the context published (a project published by `cassis context upload` resolves it with `cassis issues resolve --published`). Your review stays the gate. Issues come ordered by priority, then impact, then reach (how many chat answers used their tables in the last 30 days). The warehouse tables users asked for that the context does not describe are a list of their own: `cassis tables list` prints them, the most asked first, and `cassis tables dismiss` records the ones the team will not add. If your dbt project runs `cassis dbt push` in its CI, a merged dbt change that puts the context in doubt lands in the same queue, and `cassis dbt check` lists those findings on the dbt pull request before it merges. Full loop: [curate with an agent](https://docs.getcassis.com/curate/agent/). Connected warehouses also get schema drift flagged for review before it reaches an answer.

An agent with no shell reads the same queue over MCP: `list_issues`, `get_issue`, `get_issue_evidence`, `list_requested_tables` and `dismiss_requested_table`. Those lists are pages: pass `offset` and `limit`; the result gives the `total` and, on most lists, the `next_offset` to pass while rows remain.

## Getting help

Ask in your shared channel or ping your Cassis contact. If you'd rather hand a whole domain to us and review the result, that works too.
