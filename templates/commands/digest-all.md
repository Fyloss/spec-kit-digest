---
description: "Generate or re-generate all available digests for the current feature"
---

# /speckit.digest.all — Full Digest Regeneration

This command re-generates **all available step digests** for the current feature.
It is equivalent to running each individual step command in sequence.

---

## Step 1 — Load Configuration

Read `.specify/extensions/digest/digest-config.yml`. If absent or a field is missing,
use the default values defined in `extension.yml` (under the `defaults:` section).

Validate that each entry in `languages` is a valid BCP 47 language tag (e.g. `en`, `fr`,
`de`, `es`, `pt`, `ja`, `zh`, `ar`). Remove any invalid entries; if the resulting list is
empty, fall back to `en`. Note any invalid code in the digest header as:
`⚠️ Invalid BCP 47 language tag '<x>' — falling back to English`.

**Determine current timestamp:** Run `date '+%Y-%m-%d %H:%M'` in the terminal to obtain
the actual current date **and time**. Use this value wherever `YYYY-MM-DD HH:MM` appears
(Generated field, History table). For archive filenames, use `date '+%Y-%m-%d_%H-%M-%S'`.

---

## Step 2 — Identify the Current Feature

Determine the current feature folder. It is typically the most recently created or
modified feature directory under `.specify/features/`. Confirm the feature name before
proceeding.

If no feature folder is found under `.specify/features/`, report:

```
⚠️ Cannot generate digests: no feature folder found under .specify/features/.
Run /speckit.specify first to create a feature.
```

---

## Step 3 — Generate Each Available Step Digest

For each step listed below, check whether the source artifact exists at the path shown.
If it exists, generate the digest. If it does not exist, skip that step silently.

| Step      | Source artifact              | Output file                                        |
| --------- | ---------------------------- | -------------------------------------------------- |
| `specify` | `specs/<feature>/spec.md`    | `<feature-folder>/digest/<lang>/digest-specify.md` |
| `clarify` | `specs/<feature>/clarify.md` | `<feature-folder>/digest/<lang>/digest-clarify.md` |
| `plan`    | `specs/<feature>/plan.md`    | `<feature-folder>/digest/<lang>/digest-plan.md`    |
| `tasks`   | `specs/<feature>/tasks.md`   | `<feature-folder>/digest/<lang>/digest-tasks.md`   |
| `analyze` | `specs/<feature>/analyze.md` | `<feature-folder>/digest/<lang>/digest-analyze.md` |

For each available step and each configured language:

1. **Changelog check:** If `changelog.enabled: true` and a digest file already exists at the
   target path, archive it before proceeding:
   - Copy to `digest/<lang>/history/<step>/digest-<step>-<YYYY-MM-DD_HH-MM-SS>.md`
   - Count files in the history folder; delete the oldest ones if the count exceeds `max_history`
   - Never delete the current (non-archived) digest file

2. **Generate the digest** following the step-specific instructions from the corresponding
   command template (see individual command files for full instructions per step).

3. Write the digest to `<feature-folder>/digest/<lang>/digest-<step>.md`.

---

## Step 4 — Confirm Completion

Display a concise summary of what was generated:

```
✅ Digest generation complete for feature: <feature-name>

Steps processed:
  - specify       → digest/fr/digest-specify.md, digest/en/digest-specify.md
  - plan          → digest/fr/digest-plan.md, digest/en/digest-plan.md
  (skipped: clarify — source artifact not found)
```
