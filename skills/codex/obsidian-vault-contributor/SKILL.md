---
name: obsidian-vault-contributor
description: Contribute to the Obsidian vault at `/home/dfavela/src/Obsidian`. Use when Codex needs to create, update, reorganize, archive, or review markdown notes in that vault; choose the right folder or template; consolidate duplicate notes; process `INBOX.md`; record durable project, decision, procedure, person, or knowledge context; or write a session handoff and vault changelog entry after substantial work.
---

# Obsidian Vault Contributor

Contribute to `/home/dfavela/src/Obsidian` as a persistent shared memory system for humans and agents. Prefer updating durable canonical notes over leaving important context in ad hoc files or chat history.

## Start Here

1. Read `/home/dfavela/src/Obsidian/README.md`.
2. Read the README for the target folder before editing notes there.
3. Read the matching template in `/home/dfavela/src/Obsidian/Templates/` before creating a new note.
4. Read [references/vault-map.md](references/vault-map.md) when you need the current folder map, note-type routing, or template inventory.

If the vault contents conflict with this skill, treat the vault files as the source of truth.

## Contribution Workflow

1. Search the vault before creating anything.
2. Prefer one authoritative note per subject. Update that note when it already exists.
3. If material is uncertain, unverified, or not yet classifiable, place it in `/home/dfavela/src/Obsidian/INBOX.md` with enough context to process it later.
4. Choose the destination note by content type, not by where the information was encountered.
5. Create new durable notes from the closest template and remove placeholder text that does not apply.
6. Use Obsidian `[[wikilinks]]` for internal links and descriptive human-readable filenames.
7. Distinguish evidence from interpretation. Do not promote an unsupported inference to fact.
8. Preserve history. If replacing prior guidance or decisions, mark the old note `superseded` and link both directions instead of silently overwriting history.
9. After substantial work, update durable canonical notes first, then add a session note in `60 Sessions`, and update `00 Meta/Vault Changelog.md` only for meaningful structural, convention, or canonical-content changes.

## Route Notes Correctly

- `10 Knowledge`: Durable facts, concepts, research, and reference context. Not project status logs.
- `20 Projects`: One canonical note per project with current state, constraints, artifacts, and next action or blocker.
- `30 Decisions`: Consequential choices with context, options, rationale, and consequences.
- `40 People`: Professional collaboration context only. Avoid unnecessary or sensitive personal data.
- `50 Procedures`: Repeatable workflows with prerequisites, steps, verification, recovery, and safety constraints.
- `60 Sessions`: Concise summaries of substantial work and handoffs. Not the final home for durable knowledge.
- `90 Archive`: Inactive, obsolete, or superseded notes that still matter historically.
- `00 Meta`: Vault-level conventions, maintenance, and changelog.

## Writing Standard

- Write for an agent with no conversation history.
- State what is known, why it matters, where it came from, and what remains unresolved.
- Use ISO dates in `YYYY-MM-DD` format.
- Update `updated` whenever a note materially changes.
- Keep metadata lean; include only properties that improve retrieval or maintenance.
- Include sources when facts came from files, websites, people, or tools.
- Keep session notes brief and move durable findings into canonical notes.
- Do not store passwords, API keys, access tokens, private keys, or unnecessary sensitive personal data.

## Review And Maintenance

When asked to clean up or review the vault:

1. Resolve duplicates by choosing a canonical note, merging useful content, and archiving the remainder.
2. Repair ambiguous or broken links.
3. Ensure active project notes state one concrete next action or an explicit blocker.
4. Move inactive material to `90 Archive` without erasing useful history.
5. Process `INBOX.md` by moving durable material into canonical notes, linking the result, and removing the processed capture.

## Deliverables

When you finish a substantive vault contribution, leave the vault in a maintainable state:

- The canonical note is updated or created in the correct folder.
- Related notes are linked.
- Replaced content is marked `superseded` or `archived` when appropriate.
- A session handoff exists for substantial work.
- The vault changelog is updated only if the change is meaningful enough to warrant it.
