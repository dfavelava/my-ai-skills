# Obsidian Vault Map

Use this file as a quick routing guide for `/home/dfavela/src/Obsidian`. If anything here diverges from the vault files, the vault files win.

## Source-Of-Truth Files

- `/home/dfavela/src/Obsidian/README.md`
- `/home/dfavela/src/Obsidian/INBOX.md`
- `/home/dfavela/src/Obsidian/00 Meta/README.md`
- `/home/dfavela/src/Obsidian/00 Meta/Vault Changelog.md`
- `/home/dfavela/src/Obsidian/10 Knowledge/README.md`
- `/home/dfavela/src/Obsidian/20 Projects/README.md`
- `/home/dfavela/src/Obsidian/30 Decisions/README.md`
- `/home/dfavela/src/Obsidian/40 People/README.md`
- `/home/dfavela/src/Obsidian/50 Procedures/README.md`
- `/home/dfavela/src/Obsidian/60 Sessions/README.md`
- `/home/dfavela/src/Obsidian/90 Archive/README.md`
- `/home/dfavela/src/Obsidian/Templates/README.md`

## Folder Routing

- `INBOX.md`: Temporary capture for material that is not yet classified or verified.
- `00 Meta`: Vault conventions, maintenance, and changelog.
- `10 Knowledge`: Durable facts, concepts, research, and reference material.
- `20 Projects`: Canonical project notes with state, artifacts, and next actions.
- `30 Decisions`: Decision records and superseding decisions.
- `40 People`: Professional context about people or teams.
- `50 Procedures`: Tested or draft repeatable workflows.
- `60 Sessions`: Work summaries and handoffs after substantial work.
- `90 Archive`: Historical but inactive or superseded material.

## Template Inventory

- `Templates/Knowledge Note.md`
- `Templates/Project.md`
- `Templates/Decision Record.md`
- `Templates/Person.md`
- `Templates/Procedure.md`
- `Templates/Session Handoff.md`

## Required Habits

- Search before creating a note.
- Prefer one authoritative note per subject.
- Use `[[wikilinks]]` for internal references.
- Keep filenames human-readable.
- Distinguish verified facts, user statements, assumptions, and proposals.
- Add sources for non-obvious claims.
- Use `YYYY-MM-DD` dates.
- Update the `updated` field after material edits.
- Preserve history by superseding or archiving instead of deleting useful context.
- Avoid secrets and unnecessary sensitive personal data.

## Note-Type Baselines

Most durable notes use:

```yaml
---
type: knowledge | project | decision | person | procedure | session
status: draft | active | blocked | completed | superseded | archived
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: []
---
```

Folder-specific templates may add fields such as `confidence`, `owner`, `deciders`, `organization`, `role`, `last_verified`, `agent`, or `project`.

## Session And Changelog Rules

- After substantial work, update durable canonical notes first.
- Then create a session note in `60 Sessions` using the session handoff template.
- Update `00 Meta/Vault Changelog.md` for structural, convention, or canonical-content changes.
- Do not add changelog entries for routine typo fixes.
