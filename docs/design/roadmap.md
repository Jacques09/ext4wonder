# Roadmap and validation strategy

Proposed milestones, not release promises.

| Milestone | Exit criteria |
| --- | --- |
| 0.0.1 Heritage | Compare fork against authentic 0.3.2 release, audit license headers, document upstream warning and distribution patches |
| 0.0.2 Baseline | Reproducible builds with pinned dependencies; compile against current libext2fs; record existing failures |
| 0.0.3 Recovery tests | Disposable images with known original hashes and repeatable deletion workloads |
| 0.0.4 Compatibility and safety | Feature detection, read-only source enforcement, destination validation, malformed input tests |
| 0.1.0 CLI alpha | Scriptable commands, Spectre.Console wizard, evidence manifest and explicit partial outcomes |
| 0.2.0 Packaging | Native AOT feasibility, RPM/DEB packages, release checks and published compatibility matrix |

## First regression

Generate a synthetic nested Git project with committed files, staged and unstaged changes, untracked files, ignored synthetic configuration and shelved patches. Record filenames, permissions, sizes and SHA-256 independently. Delete the directory on a disposable EXT4 image and compare legacy and modern recovery outcomes against the manifest. No real employer files, secrets or production devices.

Vary kernel and e2fsprogs versions, journal size, feature flags, block sizes, fragmentation, inode reuse, overwritten blocks, sparse files, symlinks, hardlinks, deletion time and journal wraparound. Include checksum corruption and malicious paths. Test live acquisition only in isolated disposable environments.

## Acceptance

Measure byte-exact recovery, path recovery, false positives, partial results and time/memory usage. A successful process exit does not imply byte-exact recovery. Compare source image hashes before and after each offline test. Fail CI on unexpected source writes or destination escape. Publish known limitations rather than claiming universal compatibility.

Run native sanitizer and fuzz tests plus managed unit tests and integration tests. CI should test unprivileged image parsing and isolate any privileged fixtures. No production recovery recommendation until safety and compatibility gates pass.
