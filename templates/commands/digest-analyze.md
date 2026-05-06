---
description: "Generate a digest summary for the analyze step — quality digest with highlighted incoherences"
---

# /speckit.digest.analyze — Analyze Digest

Generates a structured **quality digest** of the **analyze** artifact (cross-artifact coherence
analysis). Incoherences and recommendations are highlighted visibly using Markdown alert blocks.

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

> **ℹ️ Hook status:** The `after_analyze` hook may not be active in all SpecKit versions.
> This command is the recommended fallback. Run it manually after `/speckit.analyze`.

---

## Step 2 — Identify Current Feature & Source Artifacts

The primary source is `specs/<feature>/analyze.md`. Also read `specs/<feature>/spec.md`,
`specs/<feature>/plan.md`, and `specs/<feature>/tasks.md` for contextual cross-referencing.

If `specs/<feature>/analyze.md` does not exist, report:

```
⚠️ Cannot generate digest: specs/<feature>/analyze.md not found. Run the corresponding SpecKit step first.
```

---

## Step 3 — Determine Output Path

```
<feature-folder>/digest/<lang>/digest-analyze.md
```

---

## Step 4 — For Each Configured Language

### 4a — Changelog: Archive Existing Digest

If `changelog.enabled: true` AND the digest file already exists:

1. Copy to `digest/<lang>/history/analyze/digest-analyze-<YYYY-MM-DD_HH-MM-SS>.md`
2. Trim history to `max_history`.
3. Never delete the current digest.

If `changelog.enabled: false`, simply overwrite.

### 4b — Read and Analyse the Source Artifacts

Read `specs/<feature>/analyze.md` and all supporting artifacts. Identify:

- Overall analysis verdict (pass / warning / fail if present)
- Number and severity of incoherences or conflicts detected
- Nature of each incoherence (spec vs plan, plan vs tasks, etc.)
- Recommendations from the analysis
- Quality score or confidence level if mentioned in the artifact
- Word count and reading time (~180 wpm)

### 4c — Write the Digest

This is a **quality digest** — incoherences and recommendations MUST be visually prominent.
Use GitHub Flavored Markdown alert blocks (supported by most agents):

- `> [!WARNING]` for medium-severity incoherences
- `> [!CAUTION]` for high-severity incoherences
- `> [!NOTE]` for recommendations
- `> [!TIP]` for low-severity suggestions

Generate in the target language. All headings and labels must be in the target language.

---

**Digest template:**

```markdown
# Digest — Analyze

> Feature: <feature-name>

---

**Source documents:** [specs/<feature>/analyze.md](specs/<feature>/analyze.md), [specs/<feature>/spec.md](specs/<feature>/spec.md), [specs/<feature>/plan.md](specs/<feature>/plan.md)
**Estimated reading time (source):** ~X min
**Estimated reading time (this digest):** ~Y min
**Generated:** YYYY-MM-DD HH:MM
**Language:** English

---

Summarize the analysis in a clear, readable way. Use whatever structure best fits the content — paragraphs, lists, tables, alert blocks — to help a human quickly understand the coherence state, incoherences found, and recommended actions. Use `> [!CAUTION]`, `> [!WARNING]`, `> [!NOTE]`, `> [!TIP]` alert blocks to highlight issues by severity. Keep it concise.

<!-- Include only if changelog.enabled: true -->

## History

| Version      | Date             |
| ------------ | ---------------- |
| v1 (current) | YYYY-MM-DD HH:MM |
```

---

### 4d — Save the Digest

Write the content to `<feature-folder>/digest/<lang>/digest-analyze.md`.

---

## Step 5 — Confirm

```
✅ Analyze digest generated:
  - <feature-folder>/digest/fr/digest-analyze.md
  - <feature-folder>/digest/en/digest-analyze.md
```
