# Theia OS 0.20 — Gina

## Development Announcement

**Development status:** Theia OS **0.20 — Gina** is the current development version. Theia OS **0.19 — Pequita** is the latest stable release. Theia OS **0.18.1** is the previous stable release.

This page records the public development status of Theia OS 0.20 — Gina. It describes the approved public scope of the Gina development line without disclosing private implementation details.

## What this announcement establishes

- Theia OS 0.20, codename Gina, is in active development.
- Gina is organized into two public development stages: **VFS Foundation** and **Archive Foundation**.
- The current development work is focused on **VFS Foundation**.
- **Archive Foundation** is the second stage of Gina.
- **Theia NTFS** and **Theia NTRD** are part of Archive Foundation.
- A stage is announced as available only after its implementation, audit, and validation work has been completed.
- No public release date is confirmed for Theia OS 0.20.

## Gina development stages

The public development plan for Gina has exactly two stages.

### Stage 1 — VFS Foundation

VFS Foundation is the fundamental infrastructure for the Theia OS Virtual File System.

Its objective is to establish the common architecture that will allow Theia OS to manage paths, mounts, objects, and filesystem providers. This stage defines the foundation on which later filesystem implementations will be integrated.

VFS Foundation is presented as a complete development stage of Gina.

### Stage 2 — Archive Foundation

Archive Foundation is the stage that will implement Theia OS's own filesystem systems:

- **Theia NTFS:** the filesystem intended for persistent storage.
- **Theia NTRD:** the filesystem intended for temporary storage in RAM.

Archive Foundation will build these filesystem systems on the infrastructure provided by VFS Foundation.

Theia NTFS and Theia NTRD are planned to coexist as complementary storage systems. Theia NTRD is not a replacement for Theia NTFS.

## Current development focus

Current development is working on **VFS Foundation**.

This means Gina is establishing the common VFS infrastructure required before Archive Foundation can deliver Theia OS filesystem implementations. It does not mean that persistent storage, temporary RAM storage, or a general-purpose filesystem is already available.

## Availability and communication

The stages of Gina will be announced as available after their respective implementation, audit, and validation processes are completed.

This announcement does not declare VFS Foundation or Archive Foundation complete. It does not announce a public release of Theia OS 0.20.

Theia OS 0.19 — Pequita remains the latest stable release. Complete bootable images for released versions are distributed through [GitHub Releases](https://github.com/Ale2323git/Theia-OS/releases).

## Related Documentation

- [Development Status](Development-Status.md)
- [Roadmap](Roadmap.md)
- [Version History](Version-History.md)
- [Filesystem](../Components/Filesystem.md)
- [Features](../Introduction/Features.md)

---

Theia OS is proprietary software. This announcement describes public development status without disclosing private implementation details.
