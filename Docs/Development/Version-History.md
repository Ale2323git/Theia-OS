# Version History

This document records the development history of Theia OS, including its completed development milestones and the progression of its foundational operating system components.

It distinguishes between historical development milestones, publicly released versions, active development, and planned future work.

The version history is intended to provide a chronological account of the project's evolution without disclosing private implementation details.

- Development milestones record significant stages in the evolution of Theia OS.
- Public releases are distributed through [GitHub Releases](https://github.com/Ale2323git/Theia-OS/releases).
- A completed development milestone is not automatically a public release.
- A version under active development is not considered a completed milestone.
- Planned versions describe the intended development direction, not implemented capabilities.
- Historical development dates are not necessarily public release dates.
- No undocumented version numbers, subversions, or release dates are inferred.

## Versioning

Theia OS uses a `0.x` versioning sequence for its foundational development.

Each version represents a development milestone with a specific objective or group of related objectives. The milestones document the progressive establishment of the operating system's kernel, system components, and application-facing foundations.

The recorded history distinguishes three development states:

| State | Meaning |
|---|---|
| Completed | The development milestone has been completed. |
| In Development | Work is actively progressing toward the milestone. |
| Planned | The milestone belongs to the established roadmap but has not yet been completed. |

The latest completed development milestone is **0.19 — Pequita**.

The latest stable release is **0.19 - Pequita**. Theia OS 0.18.1 is the previous stable release.

Version 0.19 - Pequita is the latest stable release. Its Standway Foundation milestone is complete and validated.

The current development version is **0.20 - Gina**. Its first pre-release is **0.20 VFS Foundation**, which is in development and is not a stable release. Versions after 0.20 belong to the planned development roadmap.

| Category | Version | Status |
| --- | --- | --- |
| Latest stable release | 0.19.0 Pequita | Stable |
| Current development version | 0.20 Gina | In development |
| Latest pre-release | 0.20 VFS Foundation | First pre-release |

## Version Numbering and Subversions

The recorded milestones use their established major development version numbers.

A development milestone, an internal development checkpoint, a Git commit, or a component version does not automatically constitute a subversion of Theia OS.

For example, a component reaching its own `0.1` version does not imply that the operating system itself has a corresponding subversion.

Similarly, historical checkpoints such as `0.1-M0` are not treated as standalone operating system releases or subversions.

No formal Theia OS subversions are currently confirmed in the available development history.

Consequently, this document does not introduce separate `Subversions` sections or invent intermediate version numbers.

## Recorded Milestones

The following table records the historical development milestones of Theia OS.

The development dates are included only where they are documented. An unavailable date is represented as `Not recorded`.

| Version | Development Date | Milestone | Summary |
|---|---|---|---|
| 0.1 | Not recorded | Proof of Boot | Initial proof that the operating system could boot. |
| 0.2 | Not recorded | Kernel Foundation | Establishment of the initial kernel foundation. |
| 0.3 | Not recorded | Init Foundation | Establishment of the initial Init component foundation. |
| 0.4 | Not recorded | Console Foundation | Establishment of the initial console component foundation. |
| 0.5 | Not recorded | Functional Console | Introduction of the functional console environment. |
| 0.6 | Not recorded | Timer Foundation | Establishment of the timer foundation. |
| 0.7 | Not recorded | Kernel Time | Development of kernel time functionality. |
| 0.8 | 2026-10-04 | Memory Foundation | Establishment of the physical memory foundation. |
| 0.9 | 2026-10-07 | Memory Region Manager | Introduction of memory-region classification and management. |
| 0.10 | Not recorded | Memory Allocator Foundation | Establishment of the memory allocator foundation. |
| 0.11 | Not recorded | Console Input Foundation | Introduction of the console input foundation. |
| 0.12 | 2026-10-10 | Console Input & Parsing | Development of keyboard input handling and input parsing. |
| 0.13 | 2026-10-11 | Console Command System | Establishment of the console command system. |
| 0.14 | 2026-10-11 | Console Interaction | Development of the interactive console environment. |
| 0.15 | 2026-10-12 | Full ASCII / Basic Closed | Completion of the recorded Full ASCII / Basic Closed milestone. |
| 0.16 | 2026-10-21 | Allocator Complete & Complete Shutdown | Completion of allocator work and shutdown support. |
| 0.17 | 2026-11-01 | Scheduler Foundation | Establishment of the task scheduler foundation. |
| 0.18 | 2026-11-14 | System API Foundation & Syscalls Foundation Complete | Establishment of the System API and completion of the documented syscall foundation. |

The dates above are development dates, not necessarily public release dates.

Earlier development dates are not available in the recorded public history. Their absence does not mean that the corresponding milestones did not exist.

### Historical Component Naming

Some early milestones use terminology associated with the original component organization.

The historical word "Console" is preserved in milestone names where it forms part of the original development record.

The current official console component is **Mashel**. The historical name "Theia Console" should not be interpreted as the current official component name.

## Historical Development Details

### 0.1 — Proof of Boot

The 0.1 milestone established the initial proof of boot for Theia OS.

Its purpose was to demonstrate that the operating system could begin execution through its own boot path.

This milestone represents the earliest recorded stage of the project's development.

It established the starting point for subsequent kernel and operating system foundations.

### 0.2 — Kernel Foundation

Version 0.2 introduced the initial kernel foundation.

This milestone marked the transition from the initial boot proof toward the establishment of the operating system's kernel as a foundational system component.

The kernel foundation became the basis for subsequent work involving initialization, system components, memory management, and other operating system services.

### 0.3 — Init Foundation

Version 0.3 established the initial Init component foundation.

Init became an important part of the system's initialization architecture.

This milestone represents the beginning of the dedicated initialization component within the operating system.

### 0.4 — Console Foundation

Version 0.4 established the initial console component foundation.

It introduced the foundation for the operating system's text-based interaction environment.

This work provided the basis for subsequent console functionality and the later development of the current Mashel component.

### 0.5 — Functional Console

Version 0.5 marked the Functional Console milestone.

It represented the transition from the initial console foundation toward a functional interactive environment.

This milestone is recorded as Functional Console, not Keyboard Foundation.

### 0.6 — Timer Foundation

Version 0.6 established the timer foundation.

This milestone introduced the initial timing-related foundation required for later operating system functionality.

It provided a basis for subsequent work involving kernel time and scheduling-related functionality.

### 0.7 — Kernel Time

Version 0.7 focused on Kernel Time.

It advanced the timing foundation toward kernel-level time functionality.

This milestone preceded the subsequent memory-management development recorded from version 0.8 onward.

### 0.8 — Memory Foundation

**Development date:** 2026-10-04

Version 0.8 established the physical memory foundation of Theia OS.

This milestone marked the beginning of the recorded memory-management development sequence.

It provided the foundation for subsequent memory-region management and allocator development.

Version 0.8 is the earliest milestone with a recorded development date in the available public history.

### 0.9 — Memory Region Manager

**Development date:** 2026-10-07

Version 0.9 introduced the Memory Region Manager.

It extended the earlier physical memory foundation with memory-region classification and management.

This milestone represented a progression from the initial memory foundation toward a more organized memory-management architecture.

### 0.10 — Memory Allocator Foundation

Version 0.10 established the Memory Allocator Foundation.

It introduced the development milestone associated with the operating system's memory allocator.

This work provided the basis for the later allocator completion recorded in version 0.16.

### 0.11 — Console Input Foundation

Version 0.11 established the Console Input Foundation.

It marked the beginning of the dedicated console input development sequence.

This milestone preceded the subsequent work on input parsing, command handling, and interactive console behavior.

### 0.12 — Console Input & Parsing

**Development date:** 2026-10-10

Version 0.12 advanced console input functionality through the Console Input & Parsing milestone.

This stage covered keyboard input support and the development of input parsing functionality for the interactive environment.

It built upon the earlier console input foundation and prepared the environment for the subsequent command-system milestone.

### 0.13 — Console Command System

**Development date:** 2026-10-11

Version 0.13 introduced the Console Command System milestone.

It expanded the interactive environment with the development of its command-oriented functionality.

This milestone represented a distinct stage in the evolution of the console, following the input and parsing work of version 0.12.

### 0.14 — Console Interaction

**Development date:** 2026-10-11

Version 0.14 continued the development of the interactive environment through the Console Interaction milestone.

It followed the establishment of the command system and advanced the console interaction foundation.

The milestone name is preserved as part of the historical development record.

### 0.15 — Full ASCII / Basic Closed

**Development date:** 2026-10-12

Version 0.15 recorded the Full ASCII / Basic Closed milestone.

This milestone represents the completion stage identified by that historical development name.

The original milestone terminology is preserved rather than replaced with a newly inferred description.

### 0.16 — Allocator Complete & Complete Shutdown

**Development date:** 2026-10-21

Version 0.16 completed the allocator-related development stage and established Complete Shutdown support.

This milestone represented an important transition in the operating system's foundational development.

It prepared the system for subsequent scheduling and system-service work.

### 0.17 — Scheduler Foundation

**Development date:** 2026-11-01

Version 0.17 established the Scheduler Foundation.

The milestone introduced the foundation for preemptive task scheduling, task states, ownership, waiting, and cleanup.

The system schedules Tasks rather than treating executable files as its fundamental scheduling units.

This milestone provided the scheduling foundation required for subsequent system-service and application-facing development.

### 0.18 — System API Foundation & Syscalls Foundation Complete

**Development date:** 2026-11-14

Version 0.18 established the System API foundation and completed the documented syscall foundation.

It remains the latest completed milestone before the Standway Foundation introduced in version 0.19.

The 0.18 release line received a maintenance update in **0.18.1**, which is the previous stable release.

Version 0.18.1 focused on boot reliability and compatibility improvements. It corrected a triple-fault issue affecting VirtualBox and improved compatibility with VirtualBox 7.2.20 while preserving QEMU compatibility. It did not introduce new system functionality.

Its documented scope includes the following areas:

- System services.
- Diagnostics.
- Text Output.
- Memory.
- Handle.
- Task.
- Synchronization.
- Inter-Process Communication (IPC).

The documented system functionality also includes:

- System information services.
- Time and uptime information.
- Bounded logging.
- Defined critical-failure presentations.
- Safe halt behavior on fatal paths.
- Native BIOS boot.
- A documented boot coordinator role named `initland`.
- Ring 3 Init starting Ring 3 Mashel through public system interfaces.
- Mashel banner and `theia>` prompt.
- Text output through the documented system interfaces.

The published 0.18 image was validated as a usable complete system image.

The 0.18 line does not establish a persistent filesystem, native application loading, Standway, Program Foundation, a graphical desktop, POSIX compatibility, networking, USB, audio, SMP, or UEFI boot.

The published system image is not a general-purpose filesystem volume.

The internal build and validation process is private and is intentionally excluded from this public history.

## 0.19 — Pequita

**Milestone:** Standway Foundation  
**Development Status:** Completed  
**Release status:** Latest stable release

Version 0.19 establishes Standway as the application-facing API of Theia OS.

Standway provides applications with a public interface without requiring them to depend directly on the underlying System API, syscall interface, kernel, or Runtime implementation details.

Applications consume Standway through:

```c
#include <standway.h>
```

The documented architecture separates the application-facing interface from the internal system-service implementation.

### Standway Development Scope

The Standway architecture includes:

- Public Interface.
- Standway Runtime.
- Runtime Core.
- Module Manager.
- Runtime Services.
- Application Context.
- System API Backend.

The public API provides **89 functions across 11 modules**, with 15 permanent `SW_STATUS` values.

The validation catalog contains 445 function-specific cases and 20 transversal cases, for a total of **465 cataloged test cases**.

### Completed Development Areas

The 0.19 development line includes the following completed areas:

| Component | Status |
|---|---|
| Core Foundation | Complete |
| Runtime Foundation | Complete |
| Memory Module | Complete |
| Console Module | Complete |
| Input Module | Implemented; documented limitations remain |
| Process Module | Complete |
| Handle Module | Complete |
| Synchronization Module | Complete |
| IPC Module | Complete |
| IPC Cross-Task Extension | Complete |
| Time Module | Complete |
| Diagnostics Module | Complete |
| System Information Module | Complete |

The IPC Cross-Task Extension supports communication between independent operating system tasks through the application-facing Standway interface.

### Mufasa and Mashel Integration

Version 0.19 migrates Mufasa and Mashel to consume Standway directly.

Both components use the application-facing API rather than depending directly on the underlying System API.

Mufasa provides the Ring 3 initialization component, while Mashel remains the official Ring 3 console environment.

Their production boundaries preserve the separation between user applications and privileged system operations.

### Development Validation

The final audited validation matrix completed with:

- **81/81 validation groups passing**.
- Zero failures.
- Successful production image and layout checks.
- Successful host and freestanding validation suites.
- Successful production QEMU boot validation.
- Successful verification of the Mufasa and Mashel production boot path.

The validation results apply to the defined test matrix. They do not imply exhaustive testing of every possible operating condition.

### Known Validation Limitations

Some cataloged Input cases remain blocked by `IN-K-002`.

Four real Theia Input test cases were reported but not executed because of `B-OS-TEST-APP`.

The host and Theia Standway C checks are syntax-only checks, not runtime execution evidence.

These limitations are preserved in the development verification documentation.

### Pre-release State

Version 0.19 - Pequita is the latest stable release. No release date or checksum is recorded in this document.

See the [0.19 Development Announcement](Theia-OS-0.19-Development-Announcement.md) and the [Development Status](Development-Status.md) for the corresponding public status information.

## Future Development Direction

The following versions represent the established development roadmap after version 0.18.

Versions after 0.20 are planned milestones and must not be interpreted as completed development work. Version 0.20 is in development with its first pre-release available.

| Version | Codename | Milestone | Status |
|---|---|---|---|
| 0.20 | Gina | Filesystem Foundation (first pre-release: VFS Foundation) | In development |
| 0.21 | Pelusa | Filesystem Read | Planned |
| 0.22 | Loba | Filesystem Write | Planned |
| 0.23 | Camila | Filesystem Complete | Planned |
| 0.24 | Mufasa | Program Foundation | Planned |
| 0.25 | Baran (proposed) | Drivers Foundation | Planned |
| 0.26 | Mihriban (proposed) | HAL Foundation | Planned |

### 0.20 — Gina: Filesystem Foundation

**Status:** In development
**Latest pre-release:** 0.20 VFS Foundation (first pre-release)

The first pre-release of Theia OS 0.20 — Gina is available with the **VFS Foundation** milestone. It is a development pre-release, not a stable release, and it does not declare the VFS implementation or the 0.20 development cycle complete. Implementation, integration, testing, and validation are ongoing.

The broader Filesystem Foundation scope for version 0.20 includes:

- Initial Virtual Filesystem (VFS) foundation.
- Initial Theia NTFS foundation.
- Initial Theia NTRD foundation.
- Filesystem architecture and integration foundations.

The VFS will provide the filesystem abstraction layer.

Theia NTFS is intended to provide persistent storage, while Theia NTRD is intended to provide temporary RAMDisk-based storage.

Both filesystem implementations are planned to coexist. Theia NTFS and Theia NTRD remain planned and are not implemented in this pre-release.

### 0.21 — Pelusa: Filesystem Read

Version 0.21 will focus on filesystem read functionality.

It will extend the foundations established in version 0.20 by introducing the planned read capabilities.

### 0.22 — Loba: Filesystem Write

Version 0.22 will focus on filesystem write functionality.

It will extend the filesystem foundations with the planned ability to create and modify stored data.

### 0.23 — Camila: Filesystem Complete

Version 0.23 will focus on completing the planned filesystem functionality.

It will build upon the VFS, filesystem foundations, and read and write capabilities introduced in the preceding milestones.

### 0.24 — Mufasa: Program Foundation

Version 0.24 will establish the Program Foundation.

Its planned scope includes the foundations of:

- Program Loader.
- Program Executor.

This milestone is intended to establish the operating system foundations required for loading and executing native applications.

### 0.25 — Baran (proposed): Drivers Foundation

Version 0.25 will establish the Drivers Foundation.

It represents the planned development stage dedicated to establishing the operating system's driver foundation.

No codename is currently assigned to this version, and its development position is proposed rather than confirmed.

### 0.26 — Mihriban (proposed): HAL Foundation

Version 0.26 will establish the Hardware Abstraction Layer (HAL) Foundation.

This milestone is planned to establish the HAL foundation required for subsequent hardware abstraction and platform-related development.

HAL Foundation is also the decision gate for the general availability of Ring 1 and Ring 2.

Their broader availability remains deferred until the required HAL foundation has been established.

No codename is currently assigned to this version, and its development position is proposed rather than confirmed.

## Deferred Development Areas

Some areas remain outside the currently scheduled development milestones or are explicitly deferred until their prerequisites exist.

### Ring 1 and Ring 2

General availability of Ring 1 and Ring 2 is deferred until HAL Foundation.

The planned decision gate is version 0.26.

Their earlier conceptual design does not imply that they are currently available application execution environments.

### Mihriban

Mihriban remains deferred while the operating system does not yet provide the required application support.

Its development position must be evaluated in relation to the availability of the application foundation.

### Graphical Desktop

A graphical desktop is not part of the completed 0.18 milestone.

Visual interface development remains separate from the foundational milestones recorded above.

### Other Future Capabilities

Networking, USB, audio, SMP, UEFI boot, and other platform capabilities are not represented as completed features by this history.

Their future development must be evaluated through the project's roadmap and architectural decision process.

## Public Releases

Complete Theia OS `.img` images are distributed through [GitHub Releases](https://github.com/Ale2323git/Theia-OS/releases).

Public release versions, publication dates, and release notes are maintained through the release publication process.

A development milestone recorded in this document does not automatically indicate that a corresponding public release exists.

Version **0.18.1** is the previous stable release.

Version **0.19.0 — Pequita** is the latest stable release and has completed its defined development and validation milestones. Version **0.20 — Gina** is the current development version; its latest pre-release is **0.20 VFS Foundation** (first pre-release), which is not a stable release.

The public repository contains documentation and release artifacts. It does not distribute the private source code or buildable source trees.

## Documentation Scope

This document records publicly documented development milestones and the established direction of Theia OS.

It does not attempt to reproduce private development logs, internal implementation details, source-code organization, build procedures, debugging mechanisms, or private validation workflows.

The distinction between historical milestones, completed releases, active development, and planned versions is intentional.

Only documented and confirmed information is presented as established project history.

## Related Documentation

- [Development Status](Development-Status.md)
- [Roadmap](Roadmap.md)
- [0.19 Development Announcement](Theia-OS-0.19-Development-Announcement.md)
- [0.20 Gina First Pre-release](Theia-OS-0.20-Gina-VFS-Foundation-Pre-Release.md)
- [Features](../Introduction/Features.md)
- [Architecture Overview](../Architecture/Overview.md)

---

Theia OS is proprietary software. This version history describes publicly documented development milestones, release status, and planned direction without disclosing private implementation details.
