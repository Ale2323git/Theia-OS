# Filesystem

## Documented Status

The documented Theia OS 0.18 release line has **no persistent filesystem** and no file-backed memory.

The bootable image is a complete system image used to provide the operating system environment. It is not a general-purpose filesystem volume and does not represent an implemented storage architecture.

The published 0.18 system does not provide a general filesystem interface through which applications can create, read, write, organize, or manage persistent files.

No filesystem capabilities should be inferred from the existence of the bootable image, memory management facilities, or other published system components.

This document distinguishes the verified capabilities of the 0.18 release from the planned filesystem architecture and future development milestones.

## Planned Architecture

Theia OS 0.20 — Gina is the current development version. Gina defines two public stages for filesystem architecture: **VFS Foundation** and **Archive Foundation**.

The planned architecture introduces three fundamental components:

- **Virtual Filesystem (VFS):** The filesystem abstraction layer responsible for providing a common interface between the operating system and its filesystem implementations.
- **Theia NTFS:** The intended primary persistent filesystem for Theia OS.
- **Theia NTRD:** The intended temporary filesystem for transient files and temporary storage.

These components have different responsibilities and are designed to coexist.

### Architecture Components

| Component | Role | Status |
| --- | --- | --- |
| Virtual Filesystem (VFS) | Common filesystem abstraction layer | In development (Gina, VFS Foundation) |
| Theia NTFS | Primary persistent filesystem | Planned (Gina, Archive Foundation) |
| Theia NTRD | Temporary filesystem for transient files | Planned (Gina, Archive Foundation) |
| VFS Foundation | Establishes the common VFS infrastructure | In development |
| Archive Foundation | Implements Theia NTFS and Theia NTRD on VFS Foundation | Planned |
| Filesystem Read | Introduces filesystem read capabilities | Planned (0.21) |
| Filesystem Write | Introduces filesystem write capabilities | Planned (0.22) |
| Filesystem Complete | Completes the planned filesystem functionality | Planned (0.23) |

### Virtual Filesystem (VFS)

The Virtual Filesystem (VFS) is planned as the central abstraction layer of the Theia OS filesystem architecture.

Its purpose is to separate filesystem-facing operating system services from the specific implementation details of individual filesystems.

The VFS will establish a common filesystem interface, allowing Theia OS to interact with different filesystem implementations through a consistent abstraction.

This separation is intended to provide:

- A common interface for filesystem operations.
- Separation between filesystem services and individual filesystem implementations.
- Support for multiple filesystem implementations within the same operating system.
- A foundation for integrating persistent and temporary storage.
- A consistent filesystem architecture for future system components and applications.

The VFS is not itself a persistent filesystem. It is the abstraction layer through which filesystem implementations are intended to be integrated into Theia OS.

The VFS Foundation stage is part of Theia OS 0.20 — Gina, the current development version. Current development is focused on VFS Foundation.

### Theia NTFS

Theia NTFS is the intended primary persistent filesystem of Theia OS.

Its purpose is to provide the persistent storage foundation required for long-term file storage.

The planned role of Theia NTFS includes:

- Persistent file storage.
- Long-term data retention.
- Integration with the VFS architecture.
- Providing the filesystem foundation for future applications and system components.

Theia NTFS is intended to become the primary filesystem for persistent user and system data.

Its implementation will be developed progressively through the filesystem milestones.

### Theia NTRD

Theia NTRD is the intended temporary filesystem of Theia OS.

Its purpose is to provide temporary storage for transient files and data that do not require persistent storage.

Theia NTRD is planned as a RAMDisk-based filesystem.

Its intended role includes:

- Temporary file storage.
- Transient system data.
- Temporary storage for runtime operations.
- Integration with the VFS architecture.

Theia NTRD is not intended to replace Theia NTFS.

Both filesystems are planned to coexist, serving different storage requirements:

- **Theia NTFS:** Persistent storage.
- **Theia NTRD:** Temporary, memory-based storage.

Their coexistence will allow Theia OS to distinguish persistent data from temporary data within a unified filesystem architecture.

## Filesystem Development Roadmap

Filesystem development is planned across versions 0.20 through 0.23.

Each milestone introduces a progressively more complete part of the filesystem architecture.

| Version | Codename | Milestone | Main Objective |
| --- | --- | --- | --- |
| 0.20 | Gina | Filesystem Foundation | Establish the VFS foundation and the initial foundations of Theia NTFS and Theia NTRD. |
| 0.21 | Pelusa | Filesystem Read | Introduce filesystem read capabilities. |
| 0.22 | Loba | Filesystem Write | Introduce filesystem write capabilities. |
| 0.23 | Camila | Filesystem Complete | Complete the planned filesystem functionality. |

### Version 0.20 — Gina

**Milestone:** Filesystem Foundation

Version 0.20 will establish the architectural foundations of the Theia OS filesystem.

Its primary objective is to introduce the VFS and establish the initial foundations of both filesystem implementations.

Planned areas include:

- Initial VFS architecture.
- Filesystem abstraction contracts.
- Initial integration structure for filesystem implementations.
- Initial Theia NTFS foundations.
- Initial Theia NTRD foundations.
- Architectural separation between persistent and temporary storage.

Theia NTFS and Theia NTRD will be developed as separate filesystem implementations integrated through the VFS architecture.

This milestone establishes the foundation for subsequent filesystem functionality. It does not imply that the complete filesystem will be available in version 0.20.

### Version 0.21 — Pelusa

**Milestone:** Filesystem Read

Version 0.21 will focus on introducing filesystem read capabilities.

This milestone is planned to extend the foundations established in version 0.20 by introducing the ability to retrieve and access stored file data through the filesystem architecture.

Its primary focus is filesystem reading.

The exact scope of supported operations and implementation details will be established during development.

### Version 0.22 — Loba

**Milestone:** Filesystem Write

Version 0.22 will focus on introducing filesystem write capabilities.

This milestone is planned to extend the existing filesystem foundations with the ability to create and modify stored file data.

Its primary focus is filesystem writing.

The exact scope of supported operations and implementation details will be established during development.

### Version 0.23 — Camila

**Milestone:** Filesystem Complete

Version 0.23 will focus on completing the planned filesystem functionality.

It will build upon the VFS foundation and the read and write capabilities introduced in the preceding milestones.

The objective is to reach the planned filesystem completion milestone, establishing the filesystem foundation required by subsequent operating system development.

The exact completion criteria and remaining functionality will be determined during development.

## What This Means in Version 0.18

The documented 0.18 release does not provide a persistent filesystem.

Consequently, the following capabilities are not available as published filesystem functionality:

- No persistent user files.
- No general-purpose file creation or management.
- No file-backed virtual memory.
- No demand paging.
- No swap or filesystem-backed paging.
- No installer.
- No package manager.
- No filesystem-backed application data model.
- No published filesystem services.
- No documented VFS interface.
- No implemented Theia NTFS or Theia NTRD functionality in the documented 0.18 release.

The memory management facilities available in 0.18 should not be interpreted as filesystem-backed memory functionality.

Likewise, the existence of a bootable system image does not imply the existence of a general-purpose filesystem.

## Architectural Direction

The planned filesystem architecture establishes a separation between filesystem abstraction and filesystem implementation.

The VFS will provide the common abstraction layer, while Theia NTFS and Theia NTRD will provide different storage capabilities.

This architecture is intended to support multiple filesystem implementations without requiring the operating system and its applications to depend directly on the internal details of a particular filesystem.

The distinction between persistent and temporary storage is a fundamental part of the planned design.

Theia NTFS and Theia NTRD are complementary components, not competing alternatives.

The filesystem architecture will be introduced progressively, beginning with the VFS and filesystem foundations in version 0.20 and continuing through the read, write, and completion milestones in versions 0.21–0.23.

## Verification Status

The absence of a persistent filesystem is consistent with the published Theia OS 0.18 image and its documented validation.

The published 0.18 release does not establish the existence of the planned VFS, Theia NTFS, or Theia NTRD.

All filesystem components and milestones described in this document are planned architecture and future development direction.

Their inclusion in this document must not be interpreted as evidence of implementation, completion, or availability.

No delivery dates are established for the planned filesystem work.

## Related Documentation

- [Roadmap](../Development/Roadmap.md)
- [Features](../Introduction/Features.md)
- [Architecture Overview](../Architecture/Overview.md)
- [Memory Management](Memory-Management.md)

---

Theia OS is proprietary software. This document describes the publicly documented filesystem status and planned architectural direction. It does not disclose private implementation details.