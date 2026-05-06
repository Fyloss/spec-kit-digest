---
description: "Generate a digest summary for the specify step"
---

# /speckit.digest.specify — Specify Digest

Generates a structured summary of the **specify** artifact (feature specification).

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

---

## Step 2 — Identify Current Feature & Source Artifact

Determine the current feature name (`<feature>` = the feature folder name, e.g. `001-create-taskify`).
The source artifact is `specs/<feature>/spec.md`.

If not found, report:

```
⚠️ Cannot generate digest: specs/<feature>/spec.md not found. Run the corresponding SpecKit step first.
```

---

## Step 3 — Determine Output Path

```
<feature-folder>/digest/<lang>/digest-specify.md
```

---

## Step 4 — For Each Configured Language

### 4a — Changelog: Archive Existing Digest

If `changelog.enabled: true` AND the digest file already exists:

1. Copy current digest to `digest/<lang>/history/specify/digest-specify-<YYYY-MM-DD_HH-MM-SS>.md`
2. Count files in that history folder. If count > `max_history`, delete the oldest archives.
3. Never delete the current digest file, only archived copies.

If `changelog.enabled: false`, simply overwrite.

### 4b — Read and Analyse the Source Artifact

Read `specs/<feature>/spec.md` fully. Estimate:

- Word count
- Estimated reading time (~180 wpm)
- Number of acceptance criteria
- Number of assumptions
- Number of items in scope vs out of scope
- Number of identified risks

### 4c — Write the Digest

Generate in the target language. All headings and labels must be in the target language.

---

**Digest template:**

```markdown
# Digest — Specify

> Feature: <feature-name>

---

**Source document:** [specs/<feature>/spec.md](specs/<feature>/spec.md)
**Estimated reading time (source):** ~X min
**Estimated reading time (this digest):** ~Y min
**Generated:** YYYY-MM-DD HH:MM
**Language:** English

---

Summarize the spec in a clear, readable way. Use whatever structure best fits the content — paragraphs, lists, tables — to help a human quickly understand the feature, its purpose, its scope, and its key risks. Keep it concise.

<!-- Include only if changelog.enabled: true -->

## History

| Version      | Date             |
| ------------ | ---------------- |
| v1 (current) | YYYY-MM-DD HH:MM |
```

---

### 4d — Save the Digest

Write the content to `<feature-folder>/digest/<lang>/digest-specify.md`.
Create directories as needed.

---

## Step 5 — Confirm

```
✅ Specify digest generated:
  - <feature-folder>/digest/fr/digest-specify.md
  - <feature-folder>/digest/en/digest-specify.md
```
