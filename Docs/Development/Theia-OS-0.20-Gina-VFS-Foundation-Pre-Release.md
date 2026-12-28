# Theia OS 0.20 Gina — First Pre-release: VFS Foundation

**Announcement:** The first pre-release of Theia OS 0.20 — Gina is available. Its milestone is **VFS Foundation**.

| Category | Version | Status |
| --- | --- | --- |
| Latest stable release | 0.19.0 Pequita | Stable |
| Current development version | 0.20 Gina | In development |
| Latest pre-release | 0.20 VFS Foundation | First pre-release |

Theia OS 0.20 — Gina remains under active development. The VFS Foundation pre-release is **not a stable release** of Theia OS 0.20, and it does not mark the completion of the VFS implementation or of the 0.20 development cycle.

## What this pre-release represents

VFS Foundation is the first pre-release milestone of Gina. It concerns the common infrastructure for the Theia OS Virtual File System (VFS) — the architecture intended to allow Theia OS to manage paths, mounts, objects, and filesystem providers.

Gina's broader public objective is Filesystem Foundation. **Archive Foundation**, which will implement **Theia NTFS** for persistent storage and **Theia NTRD** for temporary storage in RAM, remains planned and is not part of this pre-release. Theia NTFS and Theia NTRD are not implemented in the stable 0.19.0 Pequita release or in this pre-release.

Implementation, integration, testing, and validation of VFS Foundation and the 0.20 line are ongoing. No stable 0.20 release image is announced, and no public release date is confirmed.

## Stability and public contracts

- This is a development pre-release, not a stable release. It should not be treated as equivalent to the 0.19.0 Pequita stable release.
- No claim is made that the VFS is complete or that the 0.20 development cycle has finished.
- Gina's filesystem work does not change the existing Standway public contract or the documented System API boundary. Standway remains the official application-facing API established in Theia OS 0.19 — Pequita.
- The documented 0.19.0 Pequita release remains the latest stable release. Bootable images for stable releases are distributed through [GitHub Releases](https://github.com/Ale2323git/Theia-OS/releases).

## Related documentation

- [Development Status](Development-Status.md)
- [Roadmap](Roadmap.md)
- [Version History](Version-History.md)
- [0.19 Development Announcement](Theia-OS-0.19-Development-Announcement.md)
- [Filesystem](../Components/Filesystem.md)
- [Standway documentation](../Standway/README.md)

---

Theia OS is proprietary software. This announcement describes public development status without disclosing private implementation details.
