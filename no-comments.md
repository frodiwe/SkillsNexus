---
name: no-comments
description: Use when the user asks to strip, purge or audit comments in a diff, branch or PR ("no comments", "remove comments", "kill the comments", /no-comments). A fresh-eyed subagent hunts comments and flags workaround code; you verify its report, apply the deletions and fix what the comments were apologising for.
disable-model-invocation: true
---

# No comments

Comments rot. Code that needs prose to be understood should be reshaped until it doesn't. This skill
deletes comments in a scope, and turns the ones that were excusing our own code into refactor targets.

## Scope

The files, diff, branch or PR the user names. Otherwise the current branch's diff against its base
(`main` by default), working tree included. Only comment lines **added or changed in the scope** are
fair game, never untouched lines elsewhere in a file. Generated and vendored files are out.

## 1. Hunt (subagent)

Spawn one `general-purpose` agent so the hunt isn't anchored on your view of the code. Give it the scope
(repo path, base, file list) and the brief below verbatim. It edits comments only and reports; it must
not touch code.

> You delete comments. Take the scope you are given; read `git diff <base>...HEAD` plus the working tree
> to find comment lines it adds or changes, in any language (`//`, `/* */`, `#`, `--`, docstrings).
> Delete every one of them except:
> - legal or license headers;
> - non-obvious behaviour forced by something we cannot change: an external dependency, platform,
>   vendor API, protocol, database engine. A surprise in *our own* code does not qualify;
> - formatter directives (`prettier-ignore`, `fmt: off`) and lint suppressions whose rule is style-only
>   or pedantic;
> - doc comments (JSDoc, docstrings, godoc) that define a public or exported API contract;
> - issue/RFC/ticket links explaining a constraint code cannot express.
>
> If you are unsure an exception applies, delete. `IMPORTANT`, `do not remove`, `fine for now`, `hack`
> and long justifications are a smell, not a pass: read the nearby code and trace the named symbol
> (`grep`, `git log -S`, `git blame`) before keeping one. Keep it only if it describes something foreign
> that is true today on a live path.
>
> Suppressions (`eslint-disable`, `@ts-ignore`, `@ts-expect-error`, `# type: ignore`, `# noqa`,
> `//nolint`): look the rule up. If it guards correctness or safety, delete the suppression and flag the
> code.
>
> When a deleted comment was explaining a surprise in our code (a workaround, a magic number, an
> ordering trap, a misleading name), flag the exact symbol `MUST KILL` with one line: what reshape
> (rename, extract, type, constant, test) would make the comment unnecessary. Never rewrite a comment
> into a shorter one. Never edit code. Never flag anything outside the scope.
>
> Report: files touched, deletion count, each `MUST KILL` (file:line, symbol, one line), each keep with
> the exception it falls under and your evidence.

## 2. Verify the report

Read the agent's diff, not just its summary. Revert and reject:
- any non-comment edit, or any edit outside the scope;
- deletions of comments that do fall under an exception (restore only with the exact exception named);
- `MUST KILL` flags whose reason is false, or that call intentional, correct code guilty.

Check the keeps: a keep survives only with proof it describes something we cannot change. A refuted or
still-ambiguous keep gets deleted. Look for suppressions the agent missed.

If the report is unusable, rerun the agent once, naming the failure. A second bad report: stop and tell
the user.

## 3. Fix the flags

- Trivial flags: fix directly: delete the dead path, drop the unused parameter, name the constant,
  rename the symbol, call the real API.
- A flag that needs a new shape: sketch the smallest root-cause fix inside the scope and do it. If the
  root cause lives outside the scope, land the smallest in-scope fix and report the rest as open. No
  symptom guards.
- Run the project's tests/typecheck/lint for the touched files.

## 4. Constraint comments

`do not remove`, `do not change wording`, `talk to X first` that survived verification: offer the
cheapest in-scope encoding instead (a type, a runtime assert, a test, a lint rule) and wait for the
user's yes. If approved, encode then delete. Otherwise delete and list the constraint as unenforced.

## 5. Report

Deletions (count, per file), keeps with their exception, restored comments, reruns, `MUST KILL` flags
and how each was fixed or why it is open, encodings offered/applied, test results. Don't commit or push
unless the user asked.
