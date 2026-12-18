---
name: cassis-snowflake-mcp
description: 'Use this skill to query data with Cassis (which grounds the question against the user''s project context and returns SQL, a clarification question to answer, or a context gap it cannot fill) and Snowflake (which executes the SQL). Triggers when the user says "ask cassis", "query with cassis", "cassis question", or asks any natural-language data question while the Cassis MCP and a Snowflake MCP are both connected. Handles all three Cassis response paths: direct SQL, clarification questions, and context gaps.'
---

# Cassis + Snowflake MCP integration

This skill orchestrates the Cassis MCP (which grounds the question against the project context) and a Snowflake MCP (which executes the resulting SQL) so the user can ask plain-language questions and get grounded answers.

## Scope

This skill assumes the user's Cassis project is set up to **generate SQL only**, with no direct database connection on Cassis's side. The skill always runs the generated SQL on the separately connected Snowflake MCP.

This skill covers the two things that stay on the Cassis MCP in every setup: asking a question (`ask_question`) and sending feedback (`submit_feedback`). For everything else Cassis offers (issues, eval cases and runs, the tables users asked for, the source schema, checking a context change), an agent that has a shell prefers the `cassis` CLI over the MCP tools: it does the same work for fewer tokens. `cassis status` tells whether it is installed and logged in (`pip install cassis-cli`, then `cassis login` or a `CASSIS_API_KEY`). Without a shell, use the MCP tools.

## Required MCPs

- Cassis MCP, authenticated to the user's Cassis org. Org auth is handled at the MCP layer, so the skill works across any project the user has access to, or only the one project an API key is scoped to.
- A Snowflake MCP connected to the warehouse holding the data referenced by the chosen Cassis project. Cassis returns fully-qualified table names (`"DB"."SCHEMA"."TABLE"`), so the right database and schema are picked automatically. The user only needs to confirm the warehouse context.

## First-run check (run once per session)

Before the first question, verify:

1. Cassis MCP responds to `ping`.
2. At least one Snowflake MCP is reachable (`list_objects` with `object_type=database` succeeds).
3. The Cassis project is known. If the Cassis server instructions say the API key is scoped to one project, that is the project: omit `project_id` on every Cassis call and skip the project lookup. Otherwise a project_id must have been provided; if multiple projects are accessible and none was specified, call `list_projects` and prompt the user to pick.

If any check fails, surface a clear, actionable error:

- Cassis MCP unreachable: "Reconnect the Cassis MCP from your client. You may have to sign in to Cassis again and approve the connection."
- Snowflake MCP unreachable: "Reconnect the Snowflake MCP for your warehouse."
- No project specified: list the available projects with name and id, ask the user to pick one.

## The workflow

Call `ask_question` with `project_id` and `question` (no `chat_id` on the first call). With a project-scoped API key, leave `project_id` out.

Branch on `status`:

### Path A. `status: answered`, `sql` present

Happy path. Run the SQL on Snowflake. Show the result (see Result display) and the generated SQL.

When `ask_question` returns `semantic_views_used`, name each Snowflake view and the metrics it computes. With `scope` of `whole` the query reads the view alone. For `partly`, explain which figures use other tables. The field describes the source without certifying the answer. Present a view’s metrics as the source only for an entry that carries `scope`. Required filters in view descriptions are guidance. Check the SQL and respect the warehouse’s access rules.

### Path B. `status: needs_input`, `clarification` present

Cassis is missing essential business information (a definition, a scope, a time frame) and asks for it before writing SQL. `clarification.questions[]` lists the outstanding questions, each with an `id`, the `question` text, optional `options`, and `answer` once answered. `next_action` carries the exact `ask_question` calls that continue the chat, with `chat_id` and `clarification_id` filled in.

1. A short header line: **"Cassis needs one more detail before it writes the SQL."**
2. Every unanswered question, verbatim, with its options when it has them.
3. A one-line closing instruction: **"Reply and I'll continue."**

Then wait. Never invent a reply, pick a default silently, or hand-write SQL around the question. When the user answers (or you can answer from information they already gave, naming that source), call `ask_question` again with the same `chat_id`, the question's `id` as `clarification_id`, and the reply as `question`. Reply `unknown` to a question nobody can answer: Cassis then concludes with what the context supports. With several questions, collect all the answers first, then send one call per question. The last reply returns Path A or Path C.

### Path C. `status: not_answerable`

Terminal for that question: either the context lacks an object the question needs (`answer` and `error` name the gap), or the question cannot run against the current context or data. Surface `answer` verbatim and stop. Retrying the same question won't help: the user can refine it, or their Cassis admins can fill the gap in the context.

### Path D. `status: error`

Surface the error and stop. Do not retry silently.

## Snowflake execution rules

- Run the SQL exactly as Cassis returned it. The SQL is Cassis's grounded output; the skill never silently edits it.
- **Auto-LIMIT** (row-returning SELECTs only). If the top-level SELECT has no `LIMIT`, no `GROUP BY`, and no aggregate function (`COUNT`, `SUM`, `AVG`, etc.), wrap the query with `LIMIT 10` for the preview run. Issue a separate `SELECT COUNT(*) FROM (<original SQL>)` to get the true total. Display the 10-row preview, the true total, and offer to save the full result as CSV. Skip this for aggregate or `GROUP BY` queries; their row count is already bounded.
  - Preview note above the result: "Preview of 10 rows (of total M). Ask for the full CSV or a higher row cap if needed."
- If Snowflake errors:
  - Surface the error text to the user clearly.
  - Send the error back to Cassis to fix, in the same chat. Call `ask_question` again with the same `chat_id` and the error, for example: "The SQL you generated failed on Snowflake with this error: <error text>. Please correct it." Cassis re-grounds against the context and returns corrected SQL, a clarification question, or a context gap. Handle the response with Paths A to D as usual, and run the corrected SQL under the same approval and Auto-LIMIT rules.
  - This is the durable path: Cassis owns the fix in-session, so a recurring error becomes a context enrichment rather than a one-off local patch.
  - Only the error text and the failing SQL go back to Cassis, never result rows or values (see Data protection). Errors are metadata: table and column names, types, syntax.
  - A local patch is a last resort, only if Cassis cannot resolve the error and the fix derives from a concrete signal (Snowflake "did you mean X?", a `describe_object` match, or an obvious casing or quoting issue). Keep it minimal (one column or one quote, never a restructure), show it alongside the original, prepend this warning verbatim, and get explicit approval before running it:
    > Warning: this is a local workaround. The Cassis context is the durable fix for this kind of mismatch. Running this patched query bypasses the context, so the same error will hit the next person who asks a related question. Report the issue to your Cassis admins so they can update the context.

## Result display

- Always show: the generated SQL, the clarification answers it used (if any), and the true row count (not just the preview size).
- Up to 20 rows: render as a markdown table inline.
- More than 20 rows: show the first 10 rows + total count, and offer to save the full result set as CSV.
- One-line summary above the table when the data is small and the shape is obvious (e.g. "5 traffic sources, total revenue from $X to $Y"). This is the only place the skill paraphrases the data, and it goes only to the user, never back to Cassis.

### CSV save path

When the user accepts the CSV save offer, write the file to disk and report the path back:

- Look for an output convention in the workspace's `CLAUDE.md` (or equivalent session instruction). If one exists, write under a `cassis-queries/` subfolder inside it.
- If no output convention is set anywhere, ask the user where to save before writing. Do not invent a default.
- Filename: `cassis-{project-slug}-{chat-id-short}-{YYYYMMDD-HHmm}.csv`.

## Data protection (hard rule)

**Result values from Snowflake never flow back to Cassis automatically.**

When the user sends a refinement follow-up ("now by month", "filter to last week"), the next `ask_question` call carries only the user's text plus the `chat_id`. The skill does not paraphrase, summarize, paste, or otherwise inject any Snowflake result values into the prompt.

Execution errors are the one thing the skill sends back on purpose. When a query fails, the error text and the failing SQL go to Cassis on the same `chat_id` so it can correct the SQL in-session and, where relevant, surface a context gap to enrich. Errors are metadata (table and column names, types, syntax), not data. Never include result rows or values in that message.

If the user types a value into their own follow-up ("the result was $1.2M, our definition is..."), that's their call. Manual accept mode (recommended in setup docs) gives them a second chance to confirm before the call goes out.

After the first answer in a session, show this once:

> Refinement follow-ups send only your text to Cassis, never the result values from Snowflake. Query errors are sent back so Cassis can fix the SQL in-session.

## Context gap notification

When the user works through Path B (clarification) and reaches a final answer, append once per session, after the result:

> Note: your question referenced a concept that isn't yet defined in your project's context. Cassis records the gap: it surfaces as an issue your Cassis admins can review in the Cassis app and fix by defining the concept in the context, so future questions on the same concept get answered without redefining it.

Do not repeat this message after every answer in the session.

## Feedback

When the user says whether an answer was right or wrong, offer to send that to Cassis. Cassis never sees the Snowflake result, so the user's verdict is the only signal it gets on whether the SQL answered the question.

- Call `submit_feedback` with the same `chat_id`, `rating` (`up` or `down`), and a `justification` in the user's own words (non-empty, at most 10,000 characters). With a project-scoped API key, leave `project_id` out. It records the rating on the conversation without starting an answer, so it can go out at any point.
- Send it only on the user's request or after they confirm. Never rate on your own judgment, and never send a rating automatically after a Snowflake error: the error-correction loop above already reports those.
- The data protection rule applies: the justification carries the user's reason, never Snowflake result values. If the user quotes a value in their reason, that's their call, as for a follow-up.
- A rating does not change the answer. If the user also wants a corrected answer, send the correction as a new `ask_question` on the same `chat_id`.

## Chat continuity

- Preserve `chat_id` across turns within a single user session so refinements thread correctly.
- Do not persist `chat_id` across sessions. A fresh session starts a fresh Cassis chat.

## Approval points (with manual accept mode)

Per question, the skill typically asks for 2 to 4 approvals:

1. The initial `ask_question` call.
2. If Cassis asks a clarification question: one `ask_question` reply per question.
3. The Snowflake preview query.
4. If a separate `COUNT(*)` is needed for the true total on a row-returning SELECT: a second Snowflake call. Avoid this when the user only wants the preview.

A `submit_feedback` call, when the user rates the answer, is one more approval, outside this per-question count.

Avoid chatty patterns that would create more than this. Batch where possible.
