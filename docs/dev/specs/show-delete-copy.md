# Spec: show, delete, copy and project lookup commands

Status: proposed · Scope: `epic`, `story`, `task`, `issue`, `project`

## Summary

`taiga-cli` can list, create and update items, but an agent managing a backlog still has to call
the Taiga API directly for four everyday jobs:

- **reading one item in full**: its description, comments, history and attachments;
- **deleting** an item;
- **copying (moving)** an item to another project;
- **looking up a project's settings and members** (statuses, types, priorities, users).

These gaps showed up in a real session that created an epic with 9 stories, amended their
descriptions, filed a Question issue and moved a wrongly filed issue to another project. Every
fallback to the raw API reused the CLI's own client and keyring login. This spec adds the missing
commands, following the existing output contract (`AGENTS.md` › *Output contract*). Under that
contract:

- output is compact by default;
- `--json` returns selected fields and `--raw` returns the API payload;
- items are given as names and refs, never ids;
- every input is validated before the first write.

## Problem

| Job | Today | Cost |
|---|---|---|
| Read a story's description before rewriting it, to check that nobody edited it | `list --raw` leaves out `description`; history and comments can't be read at all | Raw API calls to `/userstories/by_ref` and `/history/userstory/<id>` |
| Overwrite a description only if it hasn't changed since it was read | `update` re-reads `version` internally, so a concurrent edit is silently overwritten | Manual compare-and-set via the API |
| Delete an issue filed by mistake | No command | Raw `DELETE /issues/<id>` |
| Move an issue to the right project | Taiga has no move, and `create -P` copies nothing | Read the source, map type/priority/severity/status by name, create, then close or delete the source by hand |
| Check another project's settings or a user's name | Names are resolved internally but can't be listed | Raw calls to `/projects/by_slug` and `/users/<id>` |

## Requirements

### 1. `<kind> show REF` (epic, story, task, issue)

Prints one item in full. It replaces the need for `--raw` on lists.

```
$ taiga-cli story show 121
#121	Ready for test	Councils and site attribution	Giovanni Bronzini
epic: #118  sprint: -  tags: enhancement request  version: 7  updated: 2026-11-28 08:11
---
<description, verbatim>
```

- **First line:** the same columns as `list` (tab-separated).
- **Second line:** compact `key: value` pairs for the fields that apply to the kind:
  - epic(s), sprint, tags, version, last update;
  - for issues also type, priority and severity;
  - for tasks the parent story.
- **Description:** printed verbatim after `---`. An empty description prints nothing after the separator.
- **Names, not ids:** users (owner, assignee, comment authors) appear as full names.
- **`--comments [N]`:** adds the last N comments (default 10), each as `YYYY-MM-DD HH:MM Name: text`.
  A comment's continuation lines are indented by two spaces.
- **`--history [N]`:** adds the last N changes, as `YYYY-MM-DD HH:MM Name: field old → new`.
  Long values (e.g. descriptions) appear as `(changed)`, not in full.
- **`--attachments`:** lists the attachments as `name<TAB>size<TAB>url`.
- **`--json`:** one object with the same information. Keys: `ref`, `subject`, `status`, `assignee`,
  `description`, `version`, …, plus `comments`, `history` and `attachments` when requested.
- **`--raw`:** the item's API payload, unchanged.
- **Errors:** an unknown ref exits 4 (not found).

### 2. `update --expect-version N` (all kinds)

Overwrite only if the item hasn't changed since it was read.

- The version comes from `show` (second line, or `version` in `--json`).
- If the server's version differs, nothing is written and the command exits **5 (conflict)**,
  printing `error: SLUG#REF changed since version N (now M)`.
- Without the option, behaviour is unchanged: `update` keeps handling `version` internally.
- This adds `ExitCode.CONFLICT = 5`, used by `VersionConflictError`. Document it in `docs/user/output.md`.

### 3. `<kind> delete REF` (all kinds)

```
$ taiga-cli issue delete 116 --yes
deleted: k-waste#116
```

- **Confirmation:** non-interactive use requires `--yes`; without it the command exits 2 and
  writes nothing. Interactive use asks for confirmation and shows the subject.
- **`--expect-subject TEXT`:** a guard against deleting the wrong ref. On a mismatch it exits 5
  and writes nothing.
- **Stories with tasks:** deleting a story that has tasks is refused (exit 2) unless
  `--with-tasks` is given, because Taiga deletes the tasks with it.
- **Epics:** deleting an epic only unlinks its stories. This is stated in the help text.

### 4. `<kind> copy REF --to-project SLUG` (story, issue; task and epic later)

Taiga can't move items between projects. This command copies one and can then close or
delete the source.

```
$ taiga-cli issue copy 116 --to-project krm3 --note "Wrongly created in k-waste." --close-source Rejected
created: krm3#746
ok: k-waste#116
```

- **Fields copied:**
  - subject and description;
  - tags;
  - type, priority, severity and status, mapped **by name** in the target project;
  - for stories, points per role, also mapped by name.
- **Unmapped names:** a name missing in the target falls back to the target's default. This
  is reported on stderr as `warning: severity "Important" not in krm3, using "Normal"`.
  `--strict` turns these warnings into errors, checked before any write.
- **Not copied by default:** assignee, sprint and epic links. `--assignee` and `--sprint` can set them in the target.
- **`--note TEXT|-`:** appended to the target's description after a `---` line. The CLI always
  appends a provenance line: `Copied from SRC#REF (reported by Name on YYYY-MM-DD).` This
  matters because Taiga makes the caller the reporter of the copy.
- **`--with-comments`:** appends the source comments to the description, quoted with author and date.
  Taiga can't recreate comments under their original authors.
- **`--with-attachments`:** downloads the attachments and uploads them to the copy.
- **Source handling** (mutually exclusive):
  - `--close-source STATUS` sets the source's status and adds a comment `Moved to DST#REF`;
  - `--delete-source --yes` deletes the source.
  
  Neither option leaves the source untouched.
- **Validation and partial failures:** everything (target project, name mappings, statuses) is
  validated before the first write. If the copy succeeds and a later step fails (attachments,
  closing the source), stdout still prints `created: DST#REF` and the command exits 1 with the
  failed step on stderr, as `create` already does.
- **`--if-absent`:** skips the copy if an open item with the same subject exists in the target,
  printing `exists: DST#REF`.

### 5. `project show [SLUG]`

The settings and people that names resolve to, for any project (not only the configured one):

```
$ taiga-cli project show krm3
krm3	KRM3	id 14
story statuses: New, Ready, In progress, Ready for test, Done*
task statuses: New, In progress, Ready for test, Closed*
issue statuses: New, In progress, Ready for test, Closed*, Needs Info, Rejected*, Postponed
issue types: Bug, Question, Enhancement Request, Requirement, CVE
priorities: Low, Normal, High
severities: Wishlist, Minor, Normal, Important, Critical
points: ?, 0, 1, 2, 3, 5, 8
custom fields (story): Priority [1|2|3]
members: ktadmin (Giovanni Bronzini), smartinotti (Simone Martinotti), …
sprints (open): Sprint 12, Sprint 13
```

- **Statuses:** a closed status is marked with `*`.
- **Defaults:** each section's default value comes first (e.g. the project's default issue status).
- **`--section NAME`** (repeatable) limits the output, e.g. `--section members`.
- **`--json`:** the same data, structured.
- **Default project:** with no `SLUG`, it uses the project config file. With no config file and no slug, it exits 2.

### 6. `-P/--project` works everywhere

Every command that takes `-P` must also work for a project other than the one in
`.taiga-cli-config.json`. It already does for `create`; `show`, `update`, `delete`, `copy` and
the lists must also resolve names through the API for that project instead of the
cached file. Refs like `krm3#746` imply the project and work too.

## Out of scope

- A `user` command. `show` and `project show` print names, and in this session user ids only
  showed up in raw payloads.
- Bulk operations (copying or deleting many refs). The commands take one ref, and agents loop.
- Moving tasks between stories, and moving wiki pages or sprints.

## Acceptance criteria

1. Given story `#121` with a description and 3 comments, `story show 121 --comments` prints the
   list line, the details line, the description verbatim and 3 comment lines with author names.
   No ids appear in the output.
2. Given an item at version 7 edited by someone else (now 8), `update 121 --expect-version 7 --description -`
   exits 5, prints the conflict line, and the description is unchanged. Without
   `--expect-version`, the update succeeds.
3. `issue delete 116` without `--yes` in a non-interactive shell exits 2 and deletes nothing.
   With `--yes` it prints `deleted: SLUG#116`, and a following `issue show 116` exits 4.
4. `issue delete 116 --yes --expect-subject "Other title"` exits 5 and deletes nothing.
5. `issue copy 116 --to-project krm3 --close-source Rejected`:
   - creates the copy with type, priority and status mapped by name;
   - appends the provenance line to the description;
   - prints `created: krm3#N` then `ok: k-waste#116`;
   - leaves the source Rejected, with a `Moved to krm3#N` comment.
6. A copy where a severity name is missing in the target project prints a warning and uses
   the target's default. The same copy with `--strict` exits 2 before creating anything.
7. If closing the source fails after the copy was created, stdout still contains
   `created: krm3#N`, the exit code is 1, and stderr names the failed step.
8. `project show krm3` works from a repository configured for another project and lists
   statuses (closed ones marked `*`), issue types, priorities, severities and members by name.
9. The bundled skill (`src/taiga_cli/skills/taiga-cli/SKILL.md`) documents the new commands,
   and the test that checks documented commands exist covers them.
10. All HTTP interaction is tested with `httpx.MockTransport`, and `uv run tox` passes.

## Notes for implementation

- **Endpoints:**
  - `show` uses `GET /<kind>s/by_ref`, `GET /history/<kind>/<id>` (comments are history
    entries with a non-empty `comment`) and `GET /<kind>s/attachments`.
  - `delete` uses `DELETE /<kind>s/<id>`.
  - `copy` uploads attachments with `POST /<kind>s/attachments` (multipart).
- **Name mapping for `copy`:** reuse `ProjectContext` for both projects; the mapping is "same
  name, case-insensitive".
- **Downstream skill copies:** repositories that installed the skill (e.g. k-waste's
  `.claude/skills/taiga-cli/SKILL.md`) keep an old copy until `taiga-cli skill install` is run
  again. k-waste's copy still says there is no `create`, which is why an agent there bypassed
  the CLI. Consider printing a hint from `skill install` when the installed copy is older than
  the bundled one.
