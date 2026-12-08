# Architecture proposal

Status: proposed, not implemented.

![Proposed architecture](../assets/architecture.svg)

```mermaid
flowchart TD
    CLI["C# CLI / Spectre.Console"] --> Core["Recovery orchestration"]
    Core --> Worker["Isolated native worker"]
    Worker --> Engine["Modernised ext4magic C engine"]
    Engine --> FS["libext2fs / JBD2 parser"]
    FS --> Source["Read-only image or device"]
    Worker --> Writer["Confined recovery writer"]
    Writer --> Dest["Separate destination filesystem"]
    Core --> Report["Manifest and integrity report"]
```

Retain C algorithms initially; do not rewrite before establishing a regression baseline. Use C# and Spectre.Console for interaction and orchestration, targeting .NET 10 LTS provisionally. Native AOT is a packaging goal subject to dependency and trimming tests. Prefer a subprocess boundary initially to isolate crashes and privileges; consider a narrow versioned C ABI and P/Invoke only after engine stability. Audit GPL compatibility of all dependencies.

## Pipeline

1. Inspect source identity, mount state, superblock, feature flags, block size, journal layout and destination identity.
2. Reject unsupported features and unsafe destinations. Establish bounded, read-only access.
3. Preserve a journal copy when appropriate; record acquisition time and consistency limitations.
4. Parse validated JBD2 transactions, reconstruct historical inode versions, directory entries and extent mappings. Respect sequence wraparound, checksums and revoke semantics.
5. Produce candidate paths, timestamps, allocation conflicts and evidence. Do not equate an inode number alone with identity after reuse.
6. Extract selected candidates to a separate destination, without following untrusted symlinks or overwriting files.
7. Validate known hashes or file formats, write a manifest and report incomplete results.

## Recovery evidence

- Verified: matches independently known original hash.
- Extracted: bytes read without detected conflicts, authenticity unknown.
- Uncertain: allocation conflicts, inconsistent metadata or live-source changes.
- Partial: missing ranges, truncated reads or unresolved extents.
- Failed: no usable reconstruction or validation failed.

Format validity is separate from original-content verification. A checksum computed only after extraction identifies recovered bytes, not authenticity.

## Proposed layout

```text
src/ext4wonder.Cli/
src/ext4wonder.Core/
src/ext4wonder.Native/
tests/unit/
tests/integration/
tests/filesystem-images/
docs/design/
packaging/rpm/
packaging/deb/
```

Keep historical paths intact until migration is tested. Audit current libext2fs API use, extent handling, 64-bit arithmetic, metadata and journal checksums, fast commits, inline data, bigalloc, encryption and casefold. Unsupported features are explicit.

## Security model

Treat disk metadata, filenames and contents as hostile input. Bounds-check all reads and arithmetic; impose resource limits; use sanitizers and fuzzing. Open source descriptors read-only, avoid mounting or replaying journals, never invoke repair automatically. Resolve destination backing-device identities including bind mounts, device mapper and loop devices; reject ambiguous mappings. Use directory-relative no-follow writes and prevent path traversal, hardlink escapes and privilege-bearing permissions. Separate privileged acquisition from unprivileged presentation where feasible. Never execute recovered content. No telemetry or automatic upload.
