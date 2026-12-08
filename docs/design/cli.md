# CLI and terminal design

Status: mockups and proposed contract only.

![Recovery wizard](../assets/console-wizard.svg)

![Recovery progress](../assets/console-recovery.svg)

![Recovery results](../assets/console-results.svg)

```text
╭─ ext4wonder ───────────────────────────────────────╮
│ Recover what was lost.                             │
╰────────────────────────────────────────────────────╯
  SOURCE                         TYPE       STATE
  > example.img                  ext4       offline
    /dev/mapper/example          ext4       mounted rw

  ? What would you like to do?
    > Recover deleted directory
      Recover selected files
      Browse historical entries
      Preserve journal
      Inspect filesystem

  ↑ ↓ Navigate    Enter Select    Esc Back
```

Use Spectre.Console tables, selection prompts and progress displays. Green accents, neutral text and amber warnings; always provide textual status labels.

```text
 RECOVERY PLAN
 Source       example.img (read-only)
 Selection    projects/example
 Destination  /mnt/recovery/session-001
 Existing     Never overwrite
 Consistency  Offline image
 ? Begin extraction? [y/N]
```

```text
 Journal analysis         [████████████████████] complete
 Directory reconstruction [████████████████████] complete
 File extraction          [████████████░░░░░░░░] 60%
 Validation               [pending]

 Extracted: 120   Uncertain: 4   Failed: 2
```

Illustrative counts only. Show indeterminate progress when total work is unknown. Cancellation leaves recoverable output and a partial manifest.

## Commands

| Command | Purpose |
| --- | --- |
| inspect SOURCE | Feature and safety report |
| journal save SOURCE --output FILE | Preserve journal |
| scan SOURCE --deleted | Enumerate candidates |
| recover SOURCE --path PATH --output DIR | Extract selected directory |
| wizard | Guided workflow |

Common options: --help, --version, --no-color, --quiet, --verbose, --json, --non-interactive. Recovery options include --journal, --after, --before, --dry-run and explicit --allow-live for experimental mounted recovery. Use ISO 8601 timestamps with offsets.

JSON output uses a versioned schema on stdout; diagnostics go to stderr. No prompts or ANSI control codes in non-interactive JSON mode. Proposed exit codes: 0 completed with no reported failures (not proof of authenticity), 1 operational error, 2 invalid arguments, 3 unsafe or unsupported source, 4 partial recovery, 130 interrupted.

Per-file report: original path, inode/version evidence, expected and extracted size, observed block conflicts, recovered SHA-256, independent expected hash if supplied, validation results, outcome and warnings. Omit contents and credentials; filenames may themselves be sensitive.
