---
name: cassis-eval-suite
description: |
  Build or review the eval suite of a Cassis project: the short list of questions whose answers
  the business relies on, each with the SQL a correct answer runs. Finds candidates in real
  conversations, feedback, issues and the team's dashboards, writes and cross-checks the
  expected SQL, has a person confirm it, adds the cases with cassis-cli and reads the first
  results. Use when asked to "build our eval suite", "set up evals", "which questions should
  we test", "review our eval cases", or "clean up the evals" in a repo containing a cassis/
  tree.
argument-hint: "[path to the context repo, defaults to current directory]"
---

# Cassis eval suite

This skill builds a project's **first** list of eval cases, or reviews a list that has grown stale. It is run by an organization admin, because only an admin's credential reads every user's conversations. Outside this work a case is added one at a time, when an answer earns it and the maintainer agrees: not with every fix.

It is long reading and careful SQL. Run it with the most capable model you have, in a session that reaches as many of the team's sources and tools as it can: the CLI, the BI tool, the warehouse, a second model.

An eval case is a question with the SQL a correct answer runs, or a question a correct response declines. The suite tells whoever changes the context that an answer someone relies on just broke. It is a regression check, not a score of how good the answers are, and a pass says the answer matches the expected SQL, not that the expected SQL is right.

## Where the rules live

`cassis/AGENTS.md` (written by `cassis context fmt`) is the context design guide. When it has a section **"Eval cases: what earns a place"**, read that section first: it wins over this skill. A guide without that section asks for an eval case with every fix ("Keep a guard"): for eval cases, follow the rules below instead. For everything else about the context, AGENTS.md wins.

## The rules every case follows

- **A case protects an answer someone would act on.** It comes from a wrong answer a user got, a figure the team reports, or a rule that must not break. If nobody would do anything when it fails, it is not a case.
- **Two people who know the business would give the same answer from the question as written.** Keep the user's words and language, and add what decides the result: period, population, grain, ranking, tie-break. A choice the context leaves open is a question for the business, not a case.
- **The question never states the rule it tests.**
- **A person vouches for the expected SQL.** SQL you wrote, or kept from your own probe, shows only that you agree with yourself.
- **The expected SQL returns what the question asks for and nothing else**, with stored values, never a label of your own, and only tables, columns and values the context states.
- **Dates are computed from the current date in the SQL**, unless the question names a date.
- **A question the agent must decline comes with its neighbour:** the closest question the context can answer, kept as an ordinary case. Without the pair, a context that refuses everything passes. For a refused extraction, the neighbour is the aggregate the context tells the agent to offer in its place (a count of customers, not a list of their contacts), not any other question that happens to be allowed.
- **A question that needs a clarification is written with the reply the user actually gave.** A reply nobody gave is a business decision: ask for it.
- **Start small.** Ten to twenty confirmed cases protect a project better than a hundred nobody reads.
- **Aim at the answers people rely on, not at the tables.** Judge the list by what it protects (the wrong answers that were fixed, the figures the team reports, the questions asked most often), not by the share of tables or domains it touches: a domain nobody asks about needs no case.
- **Cases leave too.** Propose retiring a case that can no longer fail, that repeats another, or whose answer nobody would defend. Deleting or replacing one is the maintainer's decision, and an expected SQL never changes to make a run pass.
- **Read a failure before believing it.** The fault is in the context, the case, the scoring or the agent.

## Preflight (once per session)

1. Locate the context tree (default `cassis/`). If absent, stop: this is not a Cassis context checkout.
2. `cassis version` reports 4.0.0 or newer. If not: `pip install -U 'cassis-cli~=4.0'`.
3. `cassis auth status` names the account, its **role** and the server. If there is no credential, ask the user for an API key or start `cassis login --no-browser`. Never ask for a password or a token in chat.
4. **The role must be organization admin.** `cassis chats list` returns every conversation of the project to an admin, and only the account's own conversations to anyone else, and nothing in the output says the list is partial. With another role, stop and tell the user: a suite built from one person's conversations protects one person's questions. Go on only if the user says so, from the questions they hand you.
5. `cassis status` confirms the project and the published version. `cassis projects list` says whether the data source is executable. On a source marked `not executable`, Cassis never runs SQL: a model compares the generated SQL with the expected SQL, and nobody has run the expected SQL unless you or the user do. This changes steps 4, 6 and 8.
6. Search `cassis/AGENTS.md` for the heading "Eval cases: what earns a place" (see "Where the rules live") and tell the user in your first message whether it is there. This skill edits no context file.
7. In the same message, say what this session can reach beyond the CLI: a tool that reads the BI tool, a way to run SQL on the warehouse, a separate agent, a model of another family. Name what is missing: each one removes a check below, and the user may be able to add it before you start.

## 1. Read what exists

```bash
cassis eval cases list
cassis eval cases list --attention
cassis eval cases show <id> <id> ...
```

For each existing case decide: keep, correct, or propose to retire (it can no longer fail, it repeats another, its expected SQL contradicts the context, nobody would defend its answer). Only propose.

## 2. Collect candidates from real use

Before you read anything else in this step, ask the user one question and **end your turn**: which dashboards and reports does the team rely on, and can they hand you the SQL behind the figures that matter (an export from the BI tool, or the warehouse's query history)? The answer changes where the list starts, and it costs the user less now than after a shortlist built without it. Go on when they answer or say they have none, and skip the question when they already handed you this. If your environment has a tool that reads the BI tool, offer in the same question to read the dashboards yourself, and use it when the user agrees.

Then work from what users asked and where the answers went wrong, in this order. What the user handed you does not replace this reading: do it in full.

```bash
cassis issues list --status resolved
cassis issues list
cassis issues show <id> <id> ... --occurrences 20
cassis chats list --feedback down --since <date> --limit 100 --json > chats-down.json
cassis chats list --review needs-attention --since <date> --limit 100 --json > chats-review.json
cassis chats list --since <date> --limit 100 --json > chats-all.json
cassis chats show <chat-id> <chat-id> ...
```

`chats list` returns one page (20 conversations by default, 100 at most) and says when more remain: repeat with `--offset` until it reports no next page, or you have read a window long enough to show what users ask (three months is a reasonable start).

- Resolved issues: each is a wrong answer somebody took the trouble to fix, so start here. `issues show` prints the questions users asked, one under each occurrence (the newest five unless `--occurrences` asks for more), how the issue was resolved (`Resolved via`) and the cases that already protect it (`Eval cases`): do not propose a second one. An issue groups unlike questions: keep the one or two that state the problem, in the user's words. The fix is published, so the case should pass from its first run; if it fails, the fix did not hold, and that is a finding.
- Open issues: `issues show` lists the questions users are failing on (`Guard questions`), with candidate SQL to check, never to trust. A case from an open issue fails until the fix is published: add it with `--issue <id>`, so that its check waits for the resolution. Skip a `missing_data` issue (`Kind` line): the data is not in the warehouse, so its case could never pass, and it has no guard questions.
- Rated-down answers and conversations flagged for attention: the question, what was wrong, what the right answer was.
- The questions asked most often, by several people: an answer many rely on is worth protecting even when nobody complained.
- Conversations where declining was the right response (the data does not exist, a rule forbids the extraction): candidates for must-decline cases.
- Conversations that opened on a clarification the user answered: the question plus the user's actual reply is a candidate.
- The dashboards and reports the user named: a figure the team reads every week is one somebody acts on, and the SQL behind it is one a person already trusts. Prefer the figures users also ask Cassis about. The filters of a dashboard (a date range, a default segment) are part of its figure: the question has to state them. A dashboard query that reads a table the context lacks is a context gap for the hand-over, not a case. Where an existing case already asks for the same figure, compare its expected SQL with the dashboard's and report any difference: one of the two is wrong, or they answer different questions.
- Then ask the user for what none of this shows: the rules that must never break.

Keep large outputs in files (`--json > file`) and read them selectively. Agree with the user at the start on one scratch directory for these files and for the SQL of step 4: outside the repository, or inside it and git-ignored. Do not create one in the repository without saying so. Tell real questions apart from the context's own maintainers testing things. Leave out questions that name a person or a single customer, and never carry a name, an e-mail address or an identifier from a conversation into a case: cases are quoted in pull requests and run reports.

Write down what you notice on the way and is not a case: a column the context documents and the schema does not have (`cassis schema pull`, then compare), a rule stated two ways, a definition nobody wrote. These go into the hand-over.

## 3. The shortlist gate (a hard stop)

Propose **10 to 20** cases and **stop**. Fewer is fine on a young project; say so instead of padding the list.

Open the post with what you read: the window of dates, how many conversations the listings returned and how many you opened, how many issues, which dashboards. A list drawn from a handful of conversations has to say so.

Then post one row per candidate:

| Question (the user's words) | Source | What it protects | What a failure would change | Kind |
|---|---|---|---|---|

"Kind" is `answer` or `decline`; each `decline` names the close question the context can answer, which is also on the list. If the list has no `decline` case, say so and ask the user for one: a question users ask that the data cannot answer, or an extraction a rule forbids. A suite without one never notices a context that starts answering what it should refuse. Under the table, list what you left out and why.

End your turn there. The user's reply is the approval, and it routinely changes the list. Do not write SQL for a list nobody has approved.

## 4. Write the expected SQL

One file per case, in the scratch directory agreed in step 2 (do not commit it unless asked).

- Use only tables, columns, joins, metrics and stored values the context states, spelled as the context spells them. Confirm names against `cassis schema pull`. If the SQL needs a fact the context lacks, that is a context gap: record it and leave the case out.
- Where the user handed you SQL the team already runs, start from it and say so: it is the only expected SQL here that a person trusted before you wrote anything. Change only what the context requires (a table or a column the context names differently) and list each change at the confirmation gate.
- Write the question so that it decides the result (period, population, grain, ranking, tie-break) without stating the rule under test.
- On a `not executable` source, also pin in the question what a comparison of SQL cannot settle by itself: whether a ratio is a fraction or a percentage, how empty values count (a NULL, a blank string, a false flag), the denominator of a share. When the business has not said, ask at the confirmation gate, and leave the case out until someone answers: stored unpinned, such a case fails on the comparison, not on the answer.
- On a `not executable` source, when this session can run SQL on the warehouse and the user agrees, run each expected SQL there yourself before the confirmation gate. It shows that the SQL executes, and it gives a number to set against the dashboard's. Run the expected SQL as written, and nothing that returns rows about a person.

## 5. Derive every answer a second time

Hand the questions and the context files, **without your SQL**, to a separate agent or a fresh session. It writes its own SQL for each question, or says the question cannot be answered, and lists any reading of the question that would change the result. Compare the two. Prefer a model of another family when your environment has one: it does not share your misreadings.

A disagreement means the question is ambiguous, the context is unclear, or one side is wrong: fix the question, fix the SQL, or drop the case. If your environment cannot run a separate agent, say plainly that this step was skipped. Its limit: two derivations by the same model catch slips and loose wording, not a misreading both share. It does not replace a person or an execution.

Where you can, add a second reviewer: give it the question, the context files and your SQL, and ask it for a reading of the question, or a row of data, for which the SQL is wrong. A reviewer that sees the SQL tends to agree with it, so this adds to the blind derivation and never replaces it.

## 6. Probe

```bash
cassis context test -q "<question>"
```

This runs the real agent on your local files. Probe one question per call, or send `--json` to a file: a long output is cut. Compare its SQL with yours. For a question the agent must decline, the probe prints `probe failed: Agent did not produce SQL` and exits 1: that is the expected outcome, and the probe does not show the reply. You read the reason it gave in the first results of step 8. Do **not** use `--save-case` here: it would store the agent's own SQL as the expected one, which is what this procedure exists to avoid.

Each probe and each eval attempt spends the project's credits. Before step 8, tell the user how many attempts you are about to start.

## 7. The confirmation gate (the second hard stop)

Post, per case: the question, one plain sentence saying what the expected SQL computes, the full SQL in the message (not a path to a file), and how it was checked (executed and by whom, taken from a query the team runs, second derivation agreed and by which model, a second reviewer found nothing, or none of these). Where a dashboard shows the figure, ask the user to compare its number with what the expected SQL returns. Then the questions only the business can answer.

Stop and wait. A person who knows the business confirms what each question means and, where they can, the number. A case nobody confirmed is either left out or added and named as unconfirmed in the hand-over: the user chooses, you do not.

## 8. Add the cases and read the first results

```bash
cassis eval cases add -q "<question>" --gold-sql-file <file>.sql
cassis eval cases add -q "<question>" --expect cannot-answer
```

Check `cassis issues show` for cases that already guard the fix, even when their questions use different words. Inspect missing columns in `cassis eval cases show` against recent schema changes. Over MCP, `create_eval_case` returns `missing_columns` and accepts `compare` as a list of `exact`, `ordered` or `allow-empty`.

Adding cases needs the editor or admin role. For a case taken from an open issue, add `--issue <issue-id>`. `--compare exact`, `ordered` or `allow-empty` tighten or loosen the comparison on an executable source; use them only when the question calls for it. On an executable source the expected SQL is run before the case is stored, so a case that cannot execute never enters the suite.

Cassis runs each new case three times in the background. A minute or two later:

```bash
cassis eval cases list --attention
cassis eval cases show <id> <id> ...
```

Read every case that did not pass every attempt and decide which it is: the context is wrong or silent (a finding: keep the case), the question or the expected SQL is wrong (fix or drop), the scoring failed an answer a person would accept (note it, do not count it), or the agent is wrong on a clear context (keep the case, report it). `cassis eval run --case <id> --repeat 3` measures a case again. Never report a pass rate without having read the failures.

Do not hand over before every new case shows its three attempts: list again until they do. If this session cannot wait, say which cases are still running, stop, and finish the hand-over when the user comes back.

## 9. Hand over

- The cases added: id, question, source, who confirmed it, how the expected SQL was checked.
- The cases proposed and not added, and why. Existing cases you propose to retire.
- What the first results showed, case by case for those that did not pass.
- Context gaps found at every step, including those noted while collecting candidates, and the questions still open for the business.
- What was not verified: a skipped second derivation, a second derivation by the same model only, expected SQL nobody executed.
- How to use the suite from here: `cassis eval run --changed` before each pull request (or in CI); a new case only when an answer earns it; a review of the list when cases turn noisy or the business changes.

## Never

- Delete or replace an existing case without being asked.
- Change an expected SQL so that a run passes.
- Guess a business definition, or a reply to a clarification that nobody gave.
- Resolve, dismiss or reopen issues as part of this work.
- Keep notes about the project outside the repository and the agreed scratch directory (an agent memory, a home-directory file) unless asked.

## References

- Evals: https://docs.getcassis.com/curate/evals/
- CLI: https://docs.getcassis.com/reference/cli/eval/
- CI recipe: https://docs.getcassis.com/build/ci/
