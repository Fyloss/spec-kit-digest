---
description: "Generate a digest summary for the tasks step"
---

# /speckit.digest.tasks — Tasks Digest

Generates a structured summary of the **tasks** artifact (implementation task list).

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

> **ℹ️ Hook status:** The `after_tasks` hook may not be active in all SpecKit versions.
> This command is the recommended fallback. Run it manually after `/speckit.tasks`.

---

## Step 2 — Identify Current Feature & Source Artifact

The source artifact is `specs/<feature>/tasks.md`.

If not found, report:

```
⚠️ Cannot generate digest: specs/<feature>/tasks.md not found. Run the corresponding SpecKit step first.
```

---

## Step 3 — Determine Output Path

```
<feature-folder>/digest/<lang>/digest-tasks.md
```

---

## Step 4 — For Each Configured Language

### 4a — Changelog: Archive Existing Digest

If `changelog.enabled: true` AND the digest file already exists:

1. Copy to `digest/<lang>/history/tasks/digest-tasks-<YYYY-MM-DD_HH-MM-SS>.md`
2. Trim history to `max_history`.
3. Never delete the current digest.

If `changelog.enabled: false`, simply overwrite.

### 4b — Read and Analyse the Source Artifact

Read `specs/<feature>/tasks.md` fully. Count and classify:

- Total number of tasks (across all phases)
- Number of phases or groups
- Tasks with blocking/critical markers
- Dependencies between tasks
- Estimated effort if provided
- Word count and reading time (~180 wpm)

### 4c — Write the Digest

Generate in the target language. All headings and labels must be in the target language.

---

**Digest template:**

```markdown
# Digest — Tasks

> Feature: <feature-name>

---

**Source document:** [specs/<feature>/tasks.md](specs/<feature>/tasks.md)
**Estimated reading time (source):** ~X min
**Estimated reading time (this digest):** ~Y min
**Generated:** YYYY-MM-DD HH:MM
**Language:** English

---

Summarize the task breakdown in a clear, readable way. Use whatever structure best fits the content — paragraphs, lists, tables — to help a human quickly understand the phases, task count, critical dependencies, recommended execution order, and risks. Keep it concise.

<!-- Include only if changelog.enabled: true -->

## History

| Version      | Date             |
| ------------ | ---------------- |
| v1 (current) | YYYY-MM-DD HH:MM |
```

---

### 4d — Save the Digest

Write the content to `<feature-folder>/digest/<lang>/digest-tasks.md`.

---

## Step 5 — Confirm

```
✅ Tasks digest generated:
  - <feature-folder>/digest/fr/digest-tasks.md
  - <feature-folder>/digest/en/digest-tasks.md
```
