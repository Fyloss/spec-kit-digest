---
description: "Generate a digest summary for the implement step"
---

# /speckit.digest.implement — Implement Digest

Generates a structured summary of the **implement** step (what was built, files changed,
technical notes, remaining work).

---

## Step 1 — Load Configuration

Read `.specify/extensions/digest/digest-config.yml`. If absent or a field is missing,
use the default values defined in `extension.yml` (under the `defaults:` section).

Validate that each entry in `languages` is a valid BCP 47 language tag (e.g. `en`, `fr`,
`de`, `es`, `pt`, `ja`, `zh`, `ar`). Remove any invalid entries; if the list becomes empty,
fall back to `en`. Note any invalid code in the digest header as:
`⚠️ Invalid BCP 47 language tag '<x>' — falling back to English`.

**Determine current timestamp:** Run `date '+%Y-%m-%d %H:%M'` in the terminal to obtain
the actual current date **and time**. Use this value wherever `YYYY-MM-DD HH:MM` appears
(Generated field, History table). For archive filenames, use `date '+%Y-%m-%d_%H-%M-%S'`.

> **ℹ️ Hook status:** The `after_implement` hook may not be active in all SpecKit versions.
> This command is the recommended fallback. Run it manually after `/speckit.implement`.

---

## Step 2 — Identify Current Feature & Source Artifacts

The `implement` step does not produce a summary Markdown file — it produces code. The digest
is therefore built from two sources:

1. `specs/<feature>/tasks.md` — the planned task list.
   If not found, report:
   ```
   ⚠️ Cannot generate digest: specs/<feature>/tasks.md not found. Run the corresponding SpecKit step first.
   ```
2. The list of files created or modified since the implementation started, retrieved with
   `git diff --name-only` (if git is available), or by scanning project files modified after
   the creation date of `tasks.md` if git is not available.

---

## Step 3 — Determine Output Path

```
<feature-folder>/digest/<lang>/digest-implement.md
```

---

## Step 4 — For Each Configured Language

### 4a — Changelog: Archive Existing Digest

If `changelog.enabled: true` AND the digest file already exists:

1. Copy to `digest/<lang>/history/implement/digest-implement-<YYYY-MM-DD_HH-MM-SS>.md`
2. Trim history to `max_history`.
3. Never delete the current digest.

If `changelog.enabled: false`, simply overwrite.

### 4b — Read and Analyse the Source Artifacts

Using `specs/<feature>/tasks.md` and the list of changed files, assess:

- List of files created or modified (from git diff or filesystem scan)
- Cross-reference: which planned tasks from `tasks.md` are reflected in the changed files
- Notable technical patterns or decisions observed in the modified files
- What remains to be done or verified (tasks not yet reflected in changed files)
- Task completion rate: X / N tasks addressed
- Word count and reading time (~180 wpm for mixed code/task content)

### 4c — Write the Digest

Generate in the target language. All headings and labels must be in the target language.

---

**Digest template:**

```markdown
# Digest — Implement

> Feature: <feature-name>

---

**Source documents:** [specs/<feature>/tasks.md](specs/<feature>/tasks.md), changed files (via git diff)
**Estimated reading time (source):** ~X min
**Estimated reading time (this digest):** ~Y min
**Generated:** YYYY-MM-DD HH:MM
**Language:** English

---

Summarize the implementation in a clear, readable way. Use whatever structure best fits the content — paragraphs, lists, tables — to help a human quickly understand what was built, which files changed, task completion status, and what remains to be done. Keep it concise.

<!-- Include only if changelog.enabled: true -->

## History

| Version      | Date             |
| ------------ | ---------------- |
| v1 (current) | YYYY-MM-DD HH:MM |
```

---

### 4d — Save the Digest

Write the content to `<feature-folder>/digest/<lang>/digest-implement.md`.

---

## Step 5 — Confirm

```
✅ Implement digest generated:
  - <feature-folder>/digest/fr/digest-implement.md
  - <feature-folder>/digest/en/digest-implement.md
```
