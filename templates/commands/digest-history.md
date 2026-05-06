---
description: "Display the version history for a given digest step"
---

# /speckit.digest.history — Digest Version History

Displays the archived versions for a given step and allows the user to view the content
of a specific archived version.

## User Input

$ARGUMENTS

The argument is the step name. Valid steps: constitution, specify, clarify, plan,
`tasks`, `implement`, `analyze`.

---

## Step 1 — Parse Arguments

Extract the step name from `$ARGUMENTS`. If the argument is missing or invalid:

```
Usage: /speckit.digest.history <step>
Valid steps: constitution, specify, clarify, plan, tasks, implement, analyze

Example: /speckit.digest.history specify
```

---

## Step 2 — Load Configuration

Read `.specify/extensions/digest/digest-config.yml`.
If absent or a field is missing, use the default values defined in `extension.yml`
(under the `defaults:` section).

If `changelog.enabled: false`, report:

```
ℹ️ Digest changelog is disabled in digest-config.yml.
No version history is available. Enable changelog to start archiving versions.
```

---

## Step 3 — Determine History Paths

For `constitution`:

- History path: `.specify/memory/digest/<lang>/history/constitution/`

For all other steps:

- Identify the current feature folder
- History path: `<feature-folder>/digest/<lang>/history/<step>/`

---

## Step 4 — For Each Configured Language

List all archived files in the history folder for the requested step, sorted by date
(newest first).

Display the history as a formatted table:

```
📋 Version history for step: specify
   Feature: <feature-name>
   Language: fr

┌─────────────────────────────────────────────────────────────────────────────┐
│  Version  │  Date & Time          │  Archive file                           │
├─────────────────────────────────────────────────────────────────────────────┤
│  v3       │  2026-04-23 14:32     │  digest-specify-2026-04-23_14-32-00.md  │
│  v2       │  2026-04-22 09:10     │  digest-specify-2026-04-22_09-10-00.md  │
│  v1       │  2026-04-21 17:45     │  digest-specify-2026-04-21_17-45-00.md  │
└─────────────────────────────────────────────────────────────────────────────┘
  Current version: digest-specify.md (not archived)
```

If the history folder does not exist or is empty:

```
ℹ️ No archived versions found for step 'specify' (language: fr).
The history folder is created after the first re-generation with changelog enabled.
```

---

## Step 5 — Offer to Display an Archived Version

After listing the history, ask the user:

```
Would you like to view the content of one of these archived versions?
Enter the archive filename (e.g., digest-specify-2026-04-22_09-10-00.md) or type 'cancel'.
```

If the user provides a filename, read and display the content of that archived file
in full, clearly labelled as an archived (read-only) version:

```
📂 Archived version: digest-specify-2026-04-22_09-10-00.md
─────────────────────────────────────────────────────────

<content of the archived file>

─────────────────────────────────────────────────────────
ℹ️ This is a read-only archived version. The current digest is at:
   <feature-folder>/digest/fr/digest-specify.md
```

Note: do not allow the user to overwrite or restore from an archived version through this
command. This command is read-only.
