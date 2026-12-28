# Roadmap

This roadmap records the public version order, development history, and planning position of Theia OS. It provides a general overview of all versions followed by individual version details. It distinguishes historical milestones, released versions, active development, and future plans.

No delivery dates are published.

| Category | Version | Status |
| --- | --- | --- |
| Latest stable release | 0.19.0 Pequita | Stable |
| Current development version | 0.20 Gina | In development |
| Latest pre-release | 0.20 VFS Foundation | First pre-release |

## Planning principles

1. Finish the foundation before expanding it.
2. Validate before claiming.
3. Protect the kernel, memory, task, and security model.
4. Keep public contracts stable.
5. Do not invent compatibility with another operating system.
6. Publish only approved scope.
7. Separate direction from capability.

## Versions

| Version | Milestone / Theme | Codename | Status |
|---|---|---|---|
| 0.1 | Proof of Boot | — | Historical |
| 0.2 | Kernel Foundation | — | Historical |
| 0.3 | Init Foundation | — | Historical |
| 0.4 | Console Foundation | — | Historical |
| 0.5 | Functional Console | — | Historical |
| 0.6 | Timer Foundation | — | Historical |
| 0.7 | Kernel Time | — | Historical |
| 0.8 | Memory Foundation | — | Historical |
| 0.9 | Memory Region Manager | — | Historical |
| 0.10 | Memory Allocator Foundation | — | Historical |
| 0.11 | Console Input Foundation | — | Historical |
| 0.12 | Console Input & Parsing | — | Historical |
| 0.13 | Console Command System | — | Historical |
| 0.14 | Console Interaction | — | Historical |
| 0.15 | Full ASCII / Basic Closed | — | Historical |
| 0.16 | Allocator Complete & Complete Shutdown | — | Historical |
| 0.17 | Scheduler Foundation | — | Historical |
| 0.18 | Syscalls Foundation & System API Foundation | — | Latest public release |
| 0.19 | Standway Foundation | Pequita | Latest stable release |
| 0.20 | Filesystem Foundation (first pre-release: VFS Foundation) | Gina | In development |
| 0.21 | Filesystem Read | Pelusa | Planned |
| 0.22 | Filesystem Write | Loba | Planned |
| 0.23 | Filesystem Complete | Camila | Planned |
| 0.24 | Program Foundation | Mufasa | Planned |
| 0.25 | Drivers Foundation | Baran (proposed) | Planned |
| 0.26 | HAL Foundation | Mihriban (proposed) | Planned |

Starting with version 0.19, Theia OS versions are assigned official codenames. Versions 0.18 and earlier do not have official codenames.

Version 0.8 was the first version developed under Git version control.

The version order is a project decision. Historical entries record milestones that have already existed; the latest stable release and previous stable release are identified separately. Planned versions describe intended direction, not implemented capabilities.

## Version details

### 0.1 — Proof of Boot

**Status:** Historical

#### Presentation

The initial milestone of Theia OS, establishing the first successful boot foundation.

### 0.2 — Kernel Foundation

**Status:** Historical

#### Presentation

Introduced the foundational kernel structure of Theia OS.

### 0.3 — Init Foundation

**Status:** Historical

#### Presentation

Established the initial foundation for Init and its role in the operating system.

### 0.4 — Console Foundation

**Status:** Historical

#### Presentation

Established the initial console infrastructure.

### 0.5 — Functional Console

**Status:** Historical

#### Presentation

Introduced functional console commands, including ECHO, CLS, HELP, VERSION, and MEMINFO.

### 0.6 — Timer Foundation

**Status:** Historical

#### Presentation

Established the timer foundation required for time-dependent kernel services.

### 0.7 — Kernel Time

**Status:** Historical

#### Presentation

Extended the kernel's time capabilities beyond the initial timer foundation.

### 0.8 — Memory Foundation

**Status:** Historical

#### Presentation

Established the memory foundation of Theia OS.

#### Development Notes

- First version developed under Git version control.

### 0.9 — Memory Region Manager

**Status:** Historical

#### Presentation

Introduced the Memory Region Manager as an additional foundation for memory management.

### 0.10 — Memory Allocator Foundation

**Status:** Historical

#### Presentation

Established the initial memory allocator foundation.

### 0.11 — Console Input Foundation

**Status:** Historical

#### Presentation

Introduced the foundation for interactive console input.

### 0.12 — Console Input & Parsing

**Status:** Historical

#### Presentation

Extended console input and command parsing capabilities.

### 0.13 — Console Command System

**Status:** Historical

#### Presentation

Established the console command system.

### 0.14 — Console Interaction

**Status:** Historical

#### Presentation

Extended the interaction capabilities of the console.

### 0.15 — Full ASCII / Basic Closed

**Status:** Historical

#### Presentation

Established the Full ASCII and Basic Closed milestone.

### 0.16 — Allocator Complete & Complete Shutdown

**Status:** Historical

#### Presentation

Completed the allocator milestone and established complete shutdown functionality.

### 0.17 — Scheduler Foundation

**Status:** Historical

#### Presentation

Established the scheduler foundation required for task scheduling.

### 0.18 — Syscalls Foundation & System API Foundation

**Status:** Latest public release

#### Presentation

Established the System API and syscall foundations, providing the system-level interfaces required by higher-level operating system components.

The 0.18 line established:

- Native BIOS boot with a coordinator role documented as `initland`.
- Ring 3 Init and Ring 3 Mashel.
- Theia NT Kernel, memory management, task scheduling, and task lifecycle.
- Resources, IPC, synchronization, and diagnostics.
- Eight System API areas.
- A published image verified in the reference virtual environment.

#### Development Notes

Version 0.18.1 is the previous stable release. It is a maintenance release that corrected a VirtualBox triple-fault issue and improved compatibility with VirtualBox 7.2.20 without introducing new system features.

Standway and the filesystem foundations described in later versions were not part of the 0.18 system.

### 0.19 — Standway Foundation

**Codename:** Pequita  
**Status:** Latest stable release

#### Presentation

Version 0.19 introduces Standway, the application-facing API above the System API.

Applications consume Standway through `<standway.h>` without depending directly on the System API, syscall interfaces, or kernel internals.

Its objective is to establish a structured and stable application-facing foundation.

#### Implementation

The current Standway implementation contains:

- 89 public functions.
- 11 modules.
- 445 function-specific test cases.
- 20 transversal test cases.
- 465 total catalogued test cases.

The following modules are implemented:

- Core
- Runtime
- Memory
- Console
- Input
- Process
- Handle
- Synchronization
- IPC
- Time
- Diagnostics
- System Information

#### Mufasa and Mashel integration

Mufasa and Mashel have been migrated to consume Standway directly.

Their production sources do not directly depend on the System API, kernel internals, system-call interfaces, physical-memory management, or hardware interfaces.

Normal Ring 3 application termination is supported through `SwProcessExit()`.

#### IPC Cross-Task milestone

The IPC Cross-Task extension supports communication between independent OS tasks through published and discoverable channels, with authorized access, bidirectional communication, ownership, and cleanup.

#### Validation

The final audited validation matrix completed successfully:

| Validation group | Result |
|---|---:|
| Production build, image layout, and artifact checks | 3/3 |
| Host validation | 40/40 |
| Theia / freestanding validation | 18/18 |
| Legacy validation policy | 19/19 |
| Production QEMU boot | 1/1 |
| **Total** | **81/81** |

The validation process exited with status `0` and reported no failed steps.

Production QEMU boot validation confirmed that the kernel booted, Mufasa started and terminated normally, Mashel started, the prompt was observed, and Mashel remained operational. Mufasa's normal termination was inferred from the successful boot chain and absence of an abnormal-exit marker.

#### Validation limitations

- Four Input catalog cases remain blocked by the documented `IN-K-002` divergence.
- Four real Theia Input test cases were reported but not executed.
- Standway C host and Theia checks identified as syntax-only are not runtime execution evidence.
- The successful validation matrix does not imply exhaustive runtime coverage of every public function.

#### Development Notes

Version 0.19 - Pequita is the latest stable release. Version 0.18.1 remains the previous stable release.

See the [0.19 development announcement](Theia-OS-0.19-Development-Announcement.md) and the [0.20 Gina first pre-release announcement](Theia-OS-0.20-Gina-VFS-Foundation-Pre-Release.md).

### 0.20 — Filesystem Foundation

**Codename:** Gina  
**Status:** In development (first pre-release: VFS Foundation)

#### Presentation

Version 0.20 is in development to establish the Virtual Filesystem (VFS) and the foundations of both Theia NTFS and Theia NTRD. Its first pre-release, **VFS Foundation**, is available as a development pre-release and is not a stable release. Implementation, integration, testing, and validation are ongoing; the VFS implementation and the 0.20 development cycle are not complete.

#### Planned filesystem components

- **Theia NTFS:** Persistent filesystem.
- **Theia NTRD:** Temporary RAMDisk.

Both filesystems are intended to coexist. Theia NTRD is not a replacement for Theia NTFS. Neither is implemented in the stable 0.19.0 Pequita release or in the VFS Foundation pre-release.

#### Development Notes

No stable 0.20 release is announced, and no public release date is confirmed. See the [0.20 Gina first pre-release announcement](Theia-OS-0.20-Gina-VFS-Foundation-Pre-Release.md).

### 0.21 — Filesystem Read

**Codename:** Pelusa  
**Status:** Planned

#### Presentation

Version 0.21 is planned to introduce filesystem read capabilities, building on the foundations established in 0.20.

#### Development Notes

No implementation or development progress is claimed at this stage.

### 0.22 — Filesystem Write

**Codename:** Loba  
**Status:** Planned

#### Presentation

Version 0.22 is planned to introduce filesystem write capabilities, extending the filesystem foundations established in previous versions.

#### Development Notes

No implementation or development progress is claimed at this stage.

### 0.23 — Filesystem Complete

**Codename:** Camila  
**Status:** Planned

#### Presentation

Version 0.23 is planned to complete the filesystem foundation and its associated capabilities.

#### Development Notes

No implementation or development progress is claimed at this stage.

### 0.24 — Program Foundation

**Codename:** Mufasa  
**Status:** Planned

#### Presentation

Version 0.24 is planned to establish the Program Foundation, including the foundations of the Program Loader and Executor.

Its objective is to provide the basis for loading and executing native applications.

#### Development Notes

The codename Mufasa is also used by the Ring 3 initialization component introduced in the 0.19 development line. The version codename and component name are distinct uses.

### 0.25 — Drivers Foundation

**Codename:** Baran (proposed)
**Status:** Planned

#### Presentation

Version 0.25 is planned to establish the Drivers Foundation.

#### Development Notes

No implementation or development progress is claimed at this stage.

### 0.26 — HAL Foundation

**Codename:** Mihriban (proposed)
**Status:** Planned

#### Presentation

Version 0.26 is planned to establish the Hardware Abstraction Layer (HAL) foundation.

#### Development Notes

No implementation or development progress is claimed at this stage.

## Deferred decisions

- Ring 1 and Ring 2 general availability until HAL Foundation.
- Mihriban until application support exists.
- General third-party driver model.
- POSIX, Linux, Unix, and Windows compatibility.
- Compatibility layers as a shortcut to an application ecosystem.

## Candidate areas — not scheduled

Networking, USB, audio, accelerated graphics, UEFI boot, SMP, package manager, installer, and multi-user accounts are not implemented and are not committed milestones.

## Decision gates

Before a planned area becomes a committed milestone, it must pass:

1. Architectural fit.
2. Public contract impact review.
3. Validation path.
4. Maintenance cost review.
5. Public disclosure review.

## Release policy

- Complete images are published through [GitHub Releases](https://github.com/Ale2323git/Theia-OS/releases).
- Releases provide images, not source.
- Release versions and dates are published on the Releases page; this roadmap does not predict them.
- A release does not imply production readiness.

## Related documentation

- [Vision](../Introduction/Vision.md)
- [Features](../Introduction/Features.md)
- [Development Status](Development-Status.md)
- [Version History](Version-History.md)
- [0.19 Development Announcement](Theia-OS-0.19-Development-Announcement.md)
- [0.20 Gina First Pre-release](Theia-OS-0.20-Gina-VFS-Foundation-Pre-Release.md)
- [Filesystem](../Components/Filesystem.md)
- [HAL and Drivers](../Components/HAL-and-Drivers.md)

---

Theia OS is proprietary software. This roadmap describes public planning position only and does not disclose private implementation details.

