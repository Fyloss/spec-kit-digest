---
description: "Generate a digest summary for the constitution step"
---

# /speckit.digest.constitution — Constitution Digest

Generates a structured summary of the **constitution** artifact (project-wide principles
and conventions). This digest applies to the **entire project**, not just the current feature;
the header must clearly state this scope.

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

## Step 2 — Locate Source Artifact

The source artifact is `.specify/memory/constitution.md` (project root level, not inside a
feature folder).

If not found, report:

```
⚠️ Cannot generate digest: .specify/memory/constitution.md not found. Run the corresponding SpecKit step first.
```

---

## Step 3 — Determine Output Path

The constitution digest is **project-wide**. Output path:

```
.specify/memory/digest/<lang>/digest-constitution.md
```

(Note: the output is under `.specify/memory/digest/`, not inside a feature folder.)

---

## Step 4 — For Each Configured Language

Repeat steps 4a–4e for every language in the `languages` config list.

### 4a — Changelog: Archive Existing Digest

If `changelog.enabled: true` AND `.specify/memory/digest/<lang>/digest-constitution.md` exists:

1. Copy current digest to `.specify/memory/digest/<lang>/history/constitution/digest-constitution-<YYYY-MM-DD_HH-MM-SS>.md`
2. Count files in that history folder. If count > `max_history`, delete the oldest archives until count equals `max_history`.
3. **Never delete the current digest file**, only archived copies.

If `changelog.enabled: false`, simply overwrite without archiving.

### 4b — Read and Analyse the Constitution

Read `.specify/memory/constitution.md` fully. Estimate:

- Word count of the source document
- Estimated reading time (~180 wpm)
- Number of distinct decisions or guidelines
- Number of identified risks or vigilance points
- Number of tech stack items

### 4c — Write the Digest

Generate the digest in the target language (`en` → English, `fr` → French).
All section headings, labels and narrative prose must be written in the target language.

---

**Digest template:**

```markdown
# Digest — Constitution

> 🌐 This digest applies to the **entire project**, not to a specific feature.

---

**Source document:** [.specify/memory/constitution.md](.specify/memory/constitution.md)
**Estimated reading time (source):** ~X min
**Estimated reading time (this digest):** ~Y min
**Generated:** YYYY-MM-DD HH:MM
**Language:** English

---

Summarize the constitution in a clear, readable way. Use whatever structure best fits the content — paragraphs, lists, tables — to help a human quickly understand the project principles, tech stack, development guidelines, and key risks. Keep it concise.

<!-- Include only if changelog.enabled: true -->

## History

| Version      | Date             |
| ------------ | ---------------- |
| v1 (current) | YYYY-MM-DD HH:MM |
```

---

### 4d — Save the Digest

Write the generated content (in the target language) to:
`specify/memory/digest/<lang>/digest-constitution.md`

Create the directory if it does not exist.

---

## Step 5 — Confirm

Report the files written:

```
✅ Constitution digest generated:
  - .specify/memory/digest/fr/digest-constitution.md
  - .specify/memory/digest/en/digest-constitution.md
```
