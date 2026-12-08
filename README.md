![ext4wonder — Recover what was lost](docs/assets/logo.svg)

# ext4wonder

**Recover what was lost.**

A proposed modern, open-source EXT4 recovery utility, continuing the ideas behind [ext4magic](https://sourceforge.net/projects/ext4magic/) by Roberto Maar (robi).

> **Pre-alpha / design only.** This fork contains historical ext4magic code, not a validated ext4wonder engine. The original developer explicitly advises against using the abandoned implementation on modern filesystems. Do not rely on it for irreplaceable data.

## Vision

Recover deleted files and directories with their original names and structure wherever surviving journal metadata and data blocks permit. Provide both a guided terminal interface using C# and Spectre.Console and a predictable, scriptable Linux CLI.

The motivation is a real-world accidental source-directory deletion: journal-based recovery on a modern encrypted EXT4 volume recovered tracked and some local-only files, but other contents required validation. A successful command is not proof of complete recovery.

## Planned experience

![Interactive recovery wizard](docs/assets/console-wizard.svg)

![Recovery progress](docs/assets/console-recovery.svg)

![Recovery results](docs/assets/console-results.svg)

*Visual concepts only; not screenshots of implemented functionality.*

```text
 ext4wonder · Recover what was lost.
 ? Select source
   > EXT4 volume /dev/mapper/example
     Offline disk image
 ? Recovery action
   > Recover deleted directory
     Browse historical entries
     Preserve journal
     Inspect filesystem
 Source: read-only access
 Destination: separate filesystem
```

Proposed commands, not implemented:

```sh
ext4wonder inspect /path/to/image
ext4wonder scan /path/to/image --deleted --json
ext4wonder recover /path/to/image --path projects/example --output /mnt/recovery
ext4wonder wizard
```

## Principles

- Never intentionally write to the source; prefer an offline image.
- Restore to a separate filesystem; never overwrite existing files by default.
- Distinguish extracted, verified, uncertain, partial and failed results.
- Detect unsupported filesystem features and fail safely.
- Keep conventional non-interactive CLI behavior, machine-readable output and meaningful exit codes.
- Keep recovered contents and raw journal data local.

## Designs

- [Architecture and native engine](docs/design/architecture.md)
- [Terminal UX and CLI contract](docs/design/cli.md)
- [Safety, testing and roadmap](docs/design/roadmap.md)

## Heritage and licensing

The original documentation remains in [README](README). See [AUTHORS](AUTHORS) and [COPYING](COPYING) for original attribution and GPL version 2 license text. New contributions must comply with applicable upstream licensing; source-file license headers and dependency compatibility will be audited before distribution. Preserve original copyright and license notices and mark modified files with change dates. Distribute corresponding source under applicable GPL terms when distributing binaries.

This is an independent revival effort, not an official upstream release or endorsement.

## Contributing

First establish a reproducible recovery baseline against disposable EXT4 images. Never test experimental builds on your only copy of important data. Never submit real disk images, credentials or recovered private files in public issues.
