---
description: "Generate a digest summary for the plan step"
---

# /speckit.digest.plan — Plan Digest

Generates a structured summary of the **plan** artifact (technical implementation plan).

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

## Step 2 — Identify Current Feature & Source Artifacts

The primary source is `specs/<feature>/plan.md`. Also read `specs/<feature>/spec.md` if
present (for cross-referencing architecture against requirements).

If `specs/<feature>/plan.md` does not exist, report:

```
⚠️ Cannot generate digest: specs/<feature>/plan.md not found. Run the corresponding SpecKit step first.
```

---

## Step 3 — Determine Output Path

```
<feature-folder>/digest/<lang>/digest-plan.md
```

---

## Step 4 — For Each Configured Language

### 4a — Changelog: Archive Existing Digest

If `changelog.enabled: true` AND the digest file already exists:

1. Copy to `digest/<lang>/history/plan/digest-plan-<YYYY-MM-DD_HH-MM-SS>.md`
2. Trim history to `max_history`.
3. Never delete the current digest.

If `changelog.enabled: false`, simply overwrite.

### 4b — Read and Analyse the Source Artifacts

Read `specs/<feature>/plan.md` (and `specs/<feature>/spec.md` if present). Estimate:

- Word count of each document
- Combined reading time (~180 wpm)
- Number of components / modules impacted
- Number of API endpoints or data model entities
- Number of explicit technical choices with justification
- Number of identified technical risks

### 4c — Write the Digest

Generate in the target language. All headings and labels must be in the target language.

---

**Digest template:**

```markdown
# Digest — Plan

> Feature: <feature-name>

---

**Source documents:** [specs/<feature>/plan.md](specs/<feature>/plan.md), [specs/<feature>/spec.md](specs/<feature>/spec.md)
**Estimated reading time (source):** ~X min
**Estimated reading time (this digest):** ~Y min
**Generated:** YYYY-MM-DD HH:MM
**Language:** English

---

Summarize the plan in a clear, readable way. Use whatever structure best fits the content — paragraphs, lists, tables — to help a human quickly understand the technical architecture, impacted components, key technical choices, and risks. Keep it concise.

<!-- Include only if changelog.enabled: true -->

## History

| Version      | Date             |
| ------------ | ---------------- |
| v1 (current) | YYYY-MM-DD HH:MM |
```

---

### 4d — Save the Digest

Write the content to `<feature-folder>/digest/<lang>/digest-plan.md`.

---

## Step 5 — Confirm

```
✅ Plan digest generated:
  - <feature-folder>/digest/fr/digest-plan.md
  - <feature-folder>/digest/en/digest-plan.md
```
