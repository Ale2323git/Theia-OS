```text
 _____ _   _ _____ _____    ___  _____
|_   _| | | | ____|_   _|  / _ \/  ___|
  | | | |_| |  _|   | |   | | | \ `--.
  | | |  _  | |___  | |   | |_| |`--. \
  |_| |_| |_|_____| |_|    \___/\__/\__/
```

**An independent operating system built from the ground up.**

**Version 0.18.1 - Previous stable release · Proprietary software**

**Version 0.19 - Pequita - Standway Foundation - Latest stable release**

**Version 0.20 Gina - First pre-release: VFS Foundation - In development (not a stable release)**

Theia OS is an independent operating system with its own kernel, native boot
path, system architecture, System API, and user environment. It is not a Linux
distribution and is not based on Unix, POSIX, Windows, or another operating
system. It does not use GRUB or another operating system's loader.

Its long-term ambition is a complete, general-purpose operating system. The
documented 0.18 line is recorded as a foundation, not a finished platform.

Theia OS has its own internal build and validation process. Its commands,
scripts, parameters, and procedures are not published. This repository is the
public documentation and release home; it does not contain the operating system
source tree. Bootable images are distributed through
[GitHub Releases](https://github.com/Ale2323git/Theia-OS/releases).

---

## At a glance

| Aspect | Position |
| --- | --- |
| Kernel | Theia NT Kernel, hybrid design |
| Boot | Native BIOS path with a mandatory boot coordinator |
| Privilege model | Ring 0 kernel, Ring 3 userland |
| User environment | Mufasa, the Ring 3 initialization component; Mashel, the official Ring 3 console |
| System API | Eight service areas for authorized userland requests |
| Application API | Standway (89 public functions, 11 modules) |
| Memory | Physical, virtual, and user memory with isolation and access validation |
| Tasks | The system schedules Tasks, not executables |
| Communication | Bounded message ports and synchronization objects |
| Storage | Theia NTFS planned as the primary persistent filesystem |
| Latest stable release | 0.19 - Pequita |
| Previous stable release | 0.18.1 |
| Current development version | 0.20 - Gina (in development) |
| Latest pre-release | 0.20 - VFS Foundation (first pre-release) |
| Application API | Standway (89 public functions, 11 modules) |
| Maturity | Foundational; not production-ready |
| Source | Private; no source distribution |

## Identity and philosophy

Theia OS is designed from first principles as a coherent platform rather than a
kernel demonstration or a compatibility layer.

- **Independence.** The system has its own architecture, interfaces, task model,
  memory model, and terminology.
- **Hybrid kernel design.** Core services run in Ring 0 while user-visible
  resources are represented through opaque references and explicit boundaries.
- **Explicit privilege levels.** Ring 0 and Ring 3 are the active levels. Ring 1
  and Ring 2 are deferred for general availability until HAL Foundation.
- **Stable public contracts.** The System API has defined behavior; internal
  interfaces are not public userland APIs.
- **Evidence-based documentation.** Implemented, verified, planned, deferred,
  historical, and unverified items are described separately.

Windows is one source of inspiration for the long-term platform ambition, but
Theia OS is not a Windows clone, reimplementation, or compatible system.

Read more in [What Is Theia OS?](Docs/Introduction/What-Is-Theia-OS.md) and
[Vision](Docs/Introduction/Vision.md).

## What 0.19 delivers

- Standway as the official, integrated application programming interface for Theia OS.
- A frozen public Standway contract: 89 public functions, 11 modules, and 15 permanent `SW_STATUS` values.
- Public Standway modules: Core, Memory, Console, Input, Process, Handle, Synchronization, IPC, Time, Diagnostics, and System Information.
- Mufasa and Mashel integrated as Standway applications.
- Normal Ring 3 process termination through `SwProcessExit()`.
- Final audited validation matrix: 81/81 passing steps, 0 failures.
- Production BIOS/QEMU boot validation confirming kernel boot, Mufasa startup, Mufasa normal exit, Mashel startup, prompt, and operational state.

See [Standway documentation](Docs/Standway/README.md) and the [0.19 development announcement](Docs/Development/Theia-OS-0.19-Development-Announcement.md).

## What 0.18 implemented

- a native BIOS boot path with a mandatory coordinator role documented as
  `initland`;
- Init in Ring 3, started by the kernel and responsible for starting Mashel;
- Mashel as the Ring 3 user environment, using public system services and not
  accessing hardware directly;
- Theia NT Kernel services for processor state, interrupts, timing, memory,
  tasks, communication, synchronization, and diagnostics;
- memory isolation, permissions, and validated access to user-provided data;
- Task scheduling, waiting, and orderly cleanup;
- bounded message ports and synchronization objects;
- System API coverage in eight areas;
- a published bootable image verified in the reference virtual environment,
  showing the Mashel prompt.

The 0.18 line does **not** include a persistent filesystem, Standway, native
application loading, a graphical desktop, networking, USB, audio, SMP, UEFI,
POSIX, Unix, Linux, or Windows compatibility.

See [Features](Docs/Introduction/Features.md) and
[Development Status](Docs/Development/Development-Status.md) for status details.

## Standway in Theia OS 0.19

Theia OS 0.19 - Pequita is the latest stable release. Standway, its main objective, is implemented, integrated, and no longer experimental.

The approved Standway public interface contains:

- 89 public functions.
- 11 specialized modules.
- 15 permanent `SW_STATUS` values.
- A frozen public API contract.

### Standway modules

| Component | Status |
| --- | --- |
| Core | Implemented and validated |
| Runtime | Implemented and host validated |
| Memory | Implemented and validated |
| Console | Implemented and validated |
| Input | Implemented; validation limitations documented |
| Process | Implemented and host validated |
| Handle | Implemented |
| Synchronization | Implemented |
| IPC | Implemented and host validated |
| Time | Implemented |
| Diagnostics | Implemented |
| System Information | Implemented and QEMU validated |

Standway is Theia OS's application-facing API. It allows applications to use operating-system services without depending directly on internal kernel interfaces or raw system-call details.

Applications consume Standway through its public header:

```c
#include <standway.h>
```

### Mufasa and Mashel integration

Mufasa and Mashel have been migrated to consume Standway as their application-facing interface.

Their production sources do not directly depend on the System API, kernel internals, system-call interfaces, physical-memory management, or hardware interfaces.

Normal Ring 3 application termination is supported through the public `SwProcessExit()` function.

### Final validation

The final audited validation matrix completed successfully:

```text
Total steps: 81
Passed:      81
Failed:       0
Exit status:  0
```

| Validation group | Result |
| --- | ---: |
| Production build, image layout, and artifact checks | 3/3 |
| Host validation | 40/40 |
| Theia / freestanding validation | 18/18 |
| Legacy validation policy | 19/19 |
| Production QEMU boot | 1/1 |
| **Total** | **81/81** |

The production QEMU boot validation confirmed:

- Kernel booted.
- Mufasa started.
- Mufasa terminated normally.
- Mashel started.
- Mashel prompt was observed.
- Mashel remained operational.

### Validation limitations

The validation record retains the following limitations:

- Four Input catalog cases remain blocked by the documented `IN-K-002` divergence.
- Four real Theia Input test cases were reported but not executed.
- Standway C host and Theia checks identified as syntax-only are not treated as runtime execution evidence.
- Normal Mufasa termination is inferred from the successful boot sequence and the absence of an abnormal-exit marker.

### Release status

Theia OS 0.19 - Pequita is the latest stable release.

Theia OS 0.18.1 is the previous stable release.

See the [0.19 development announcement](Docs/Development/Theia-OS-0.19-Development-Announcement.md) and [Development Status](Docs/Development/Development-Status.md).

## Current development: Theia OS 0.20 Gina — First pre-release: VFS Foundation

The first pre-release of Theia OS 0.20 — Gina is available. Its milestone is **VFS Foundation**, the common infrastructure for the Theia OS Virtual File System (VFS).

| Category | Version | Status |
| --- | --- | --- |
| Latest stable release | 0.19.0 Pequita | Stable |
| Current development version | 0.20 Gina | In development |
| Latest pre-release | 0.20 VFS Foundation | First pre-release |

Theia OS 0.20 — Gina remains under active development. The VFS Foundation pre-release is **not a stable release**; implementation, integration, testing, and validation of VFS Foundation and the 0.20 line are ongoing. It does not declare the VFS implementation or the 0.20 development cycle complete.

Under the broader Gina Filesystem Foundation objective, **Archive Foundation** (Theia NTFS for persistent storage and Theia NTRD for temporary storage in RAM) remains planned and is not part of this pre-release. Gina's filesystem work does not change the existing Standway public contract. No stable 0.20 release image is announced and no public release date is confirmed.

See the [0.20 Gina first pre-release announcement](Docs/Development/Theia-OS-0.20-Gina-VFS-Foundation-Pre-Release.md) and [Development Status](Docs/Development/Development-Status.md).

## Architecture overview

1. **Firmware and native boot.** The firmware starts the Theia boot path, which
   prepares the system and loads the kernel and system components.
2. **Kernel initialization.** The kernel establishes Ring 0 services.
3. **Coordinated userland start.** The mandatory boot coordinator governs the
   transition to userland. The kernel does not skip Init to start Mashel.
4. **Ring 3 userland.** Mufasa starts and initializes the application environment.
   Mashel runs as the official Ring 3 console and presents the `theia>` prompt.
5. **System API boundary.** Userland consumes kernel services through the eight
   documented areas. Internal and privileged implementation details remain
   private.
6. **Diagnostics and failure handling.** Fatal kernel failures use a defined
   presentation and always end in a safe halt.

Continue with the [Architecture Overview](Docs/Architecture/Overview.md),
[Boot Architecture](Docs/Architecture/Boot-Architecture.md), and
[System Architecture](Docs/Architecture/System-Architecture.md).

## System API

The System API is the authorized way for Ring 3 components to request kernel
services. Its eight public areas are System, Diagnostics, Text Output, Memory,
Handle, Task, Synchronization, and IPC. Standway is the application-facing API
above it. Its Foundation is implemented and validated in the 0.19 development
line.

Low-level binary details and internal interfaces are not published. See
[System API](Docs/System-API/System-API.md) and the
[System Interface overview](Docs/ABI/Syscall-ABI.md).

## Build and validation

Theia OS has a proprietary internal process for producing and validating its
published images. Public documentation describes the result of that process,
not its commands, scripts, parameters, or procedures.

See [Build and Validation](Docs/Development/Build-and-Validation.md).

## Roadmap

| Version | Milestone / Objective | Codename | Status |
|---|---|---|---|
| 0.1 | Proof of Boot | - | Historical |
| 0.2 | Kernel Foundation | - | Historical |
| 0.3 | Init Foundation | - | Historical |
| 0.4 | Console Foundation | - | Historical |
| 0.5 | Functional Console | - | Historical |
| 0.6 | Timer Foundation | - | Historical |
| 0.7 | Kernel Time | - | Historical |
| 0.8 | Memory Foundation | - | Historical |
| 0.9 | Memory Region Manager | - | Historical |
| 0.10 | Memory Allocator Foundation | - | Historical |
| 0.11 | Console Input Foundation | - | Historical |
| 0.12 | Console Input & Parsing | - | Historical |
| 0.13 | Console Command System | - | Historical |
| 0.14 | Console Interaction | - | Historical |
| 0.15 | Full ASCII / Basic Closed | - | Historical |
| 0.16 | Allocator Complete & Complete Shutdown | - | Historical |
| 0.17 | Scheduler Foundation | - | Historical |
| 0.18 | System API Foundation & Syscalls Foundation Complete | - | Released |
| 0.19 | Standway Foundation | Pequita | Latest stable release |
| 0.20 | Filesystem Foundation (first pre-release: VFS Foundation) | Gina | In development |
| 0.21 | Filesystem Read | Pelusa | Planned |
| 0.22 | Filesystem Write | Loba | Planned |
| 0.23 | Filesystem Complete | Camila | Planned |
| 0.24 | Program Foundation | Mufasa | Planned |
| 0.25 | Drivers Foundation | Baran (proposed) | Planned |
| 0.26 | HAL Foundation | Mihriban (proposed) | Planned |

## Downloads and releases

Complete bootable `.img` images are distributed through
[GitHub Releases](https://github.com/Ale2323git/Theia-OS/releases). A release
provides a complete system image, not a source archive. Check release notes for
platform requirements, validation level, and known limitations.

For a practical overview, see
[Running Theia OS](Docs/Installation/Running-Theia-OS.md).

## Documentation index

| Section | Document | What it covers |
| --- | --- | --- |
| Introduction | [What Is Theia OS?](Docs/Introduction/What-Is-Theia-OS.md) | Identity, scope, and the system at a glance |
| Introduction | [Vision](Docs/Introduction/Vision.md) | Long-term direction and design philosophy |
| Introduction | [Features](Docs/Introduction/Features.md) | Implemented, limited, planned, and absent capabilities |
| Architecture | [Overview](Docs/Architecture/Overview.md) | System layers and component relationships |
| Architecture | [Kernel Architecture](Docs/Architecture/Kernel-Architecture.md) | Theia NT Kernel and privilege model |
| Architecture | [System Architecture](Docs/Architecture/System-Architecture.md) | System composition, boundaries, and failure model |
| Architecture | [Boot Architecture](Docs/Architecture/Boot-Architecture.md) | Firmware-to-Mashel boot path |
| Components | [Memory Management](Docs/Components/Memory-Management.md) | Memory isolation, permissions, and validation |
| Components | [Process Management](Docs/Components/Process-Management.md) | Tasks, scheduling, waiting, and termination |
| Components | [IPC and Synchronization](Docs/Components/IPC-and-Synchronization.md) | Message ports and synchronization objects |
| Components | [Mashel](Docs/Components/Mashel.md) | Official console component and public services |
| Components | [Filesystem](Docs/Components/Filesystem.md) | Theia NTFS, Theia NTRD, and documented status |
| Components | [HAL and Drivers](Docs/Components/HAL-and-Drivers.md) | HAL Foundation decision and platform scope |
| System API | [System API](Docs/System-API/System-API.md) | Eight service areas and public boundary |
| System interface | [System Interface](Docs/ABI/Syscall-ABI.md) | Public overview; low-level details are private |
| Installation | [Running Theia OS](Docs/Installation/Running-Theia-OS.md) | Booting a published image |
| Development | [Development Status](Docs/Development/Development-Status.md) | Maturity, evidence, and limits |
| Development | [0.19 Development Announcement](Docs/Development/Theia-OS-0.19-Development-Announcement.md) | 0.19 stable release status and verified Standway progress |
| Development | [0.20 Gina First Pre-release](Docs/Development/Theia-OS-0.20-Gina-VFS-Foundation-Pre-Release.md) | VFS Foundation pre-release status and ongoing development |
| Development | [Build and Validation](Docs/Development/Build-and-Validation.md) | General statement about the internal build process |
| Development | [Roadmap](Docs/Development/Roadmap.md) | Version order and planning principles |
| Development | [Version History](Docs/Development/Version-History.md) | Recorded milestones |
| Resources | [Glossary](Docs/Resources/Glossary.md) | Technical terminology |
| Resources | [FAQ](Docs/Resources/FAQ.md) | Common questions |

Start with [What Is Theia OS?](Docs/Introduction/What-Is-Theia-OS.md) if you
are new to the project. Use the [Glossary](Docs/Resources/Glossary.md) for
unfamiliar terms.

## Screenshots

- [Theia-OS-Complete-Window.png](Asserts/Screenshots/Theia-OS-Complete-Window.png)
- [Theia-OS-sysinfo.png](Asserts/Screenshots/Theia-OS-sysinfo.png)
- [Theia-OS.png](Asserts/Screenshots/Theia-OS.png)

The existing `Asserts/` directory name is preserved as part of the repository
structure.

## Repository structure

| Path | Purpose |
| --- | --- |
| `Docs/Introduction/` | Identity, vision, and features |
| `Docs/Architecture/` | Kernel, system, and boot architecture |
| `Docs/Components/` | Public component documentation |
| `Docs/System-API/` | System API areas and public boundary |
| `Docs/Standway/` | Public Standway application API documentation |
| `Docs/ABI/` | Public system-interface overview |
| `Docs/Installation/` | Running published images |
| `Docs/Development/` | Status, roadmap, version history, and build overview |
| `Docs/Resources/` | Glossary and FAQ |
| `Asserts/Screenshots/` | Existing screenshots |
| `README.md` | Entry point and documentation navigation |
| `LICENSE` | Existing license file, preserved without modification |

The repository does not contain kernel sources, drivers, build scripts, private
headers, or internal design documents.

## Issue reporting

Use the [GitHub issue tracker](https://github.com/Ale2323git/Theia-OS/issues)
for documentation corrections, broken links, and reproducible problems with
published disk images. Include the release, execution environment, steps, and
observed behavior. Do not include confidential implementation details.

## Intellectual property

Theia OS is **proprietary software**. Copyright © 2026 Ale López. All rights
reserved.

The source code, internal implementation, build system, and private design
materials are not published. No open-source license is granted. Public
documentation and disk images do not grant rights to the private implementation
or to Theia OS trademarks. Theia OS is provided "as is", without warranty.

The repository includes a `LICENSE` file, preserved as provided. It is not an
open-source license.

---

**Theia OS** - an independent operating system, built from the ground up.






