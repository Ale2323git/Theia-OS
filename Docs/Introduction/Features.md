# Features

This page describes Theia OS as of the latest stable release, **0.19 - Pequita**. Theia OS 0.18.1 is the previous stable release. Theia OS **0.20 - Gina** is in development, with **VFS Foundation** available as its first pre-release.

It separates publicly released capabilities from capabilities implemented and validated in the 0.19 development line, limited validation, planned work, deferred decisions, and absent features.

Status vocabulary is defined in [Development Status](../Development/Development-Status.md).

## Status vocabulary

| Status | Meaning |
|---|---|
| **Implemented** | Present in the documented system. |
| **Verified** | Exercised in the documented validation. |
| **Limited validation** | Present, but validation is incomplete at the relevant level. |
| **Completed** | The development milestone has been completed. |
| **Previous stable release** | An earlier stable release that has been superseded. |
| **Planned** | Approved direction; not implemented and not dated. |
| **Deferred** | Intentionally outside the current scope. |
| **Not implemented** | Absent from the documented release line. |
| **Historical** | Kept for context; not the current name or capability. |

## Implemented kernel foundation

- **Theia NT Kernel.** A from-scratch hybrid kernel with Ring 0 services and
  explicit resource and communication boundaries.
- **Native boot.** A BIOS boot path that loads the system without GRUB or UEFI.
- **Boot coordination.** A mandatory coordinator role documented as `initland`
  governs the kernel-to-userland handoff. The kernel does not start Mashel
  directly.
- **Protected execution.** Privilege separation, memory isolation, and fault
  handling.
- **Memory management.** Physical memory, virtual memory, user regions,
  permissions, controlled sharing, and validated access to user-provided data.
- **Task model.** The system schedules Tasks, not executables. Tasks have
  states, ownership, waiting, and orderly cleanup.
- **Resource references.** User-visible resources are referenced through opaque
  handles rather than private pointers.
- **IPC and synchronization.** Bounded message ports, events, mutexes, and
  semaphores.
- **Critical failure handling.** Defined Kernel Panic and Theia OS BSOD
  presentations; fatal paths always end in a safe halt.
- **Diagnostics.** Bounded logging, system information, time, uptime, and
  controlled reporting for the user environment.

## Implemented userland

- **Mufasa in Ring 3.** The official initialization component, responsible for starting the user environment.
- **Mashel.** The official Ring 3 console component, with the `theia>` prompt. It consumes Standway and does not access hardware directly.
- **Standway integration.** Mufasa and Mashel consume the application-facing API rather than depending directly on the System API.
- **Text Output.** The public service used by Mashel to display information.
- **Normal application termination.** Standway provides `SwProcessExit()` for normal Ring 3 application termination.

> Historical note: Init was the earlier name of the initialization component. The current official name is Mufasa. "Theia Console" was an earlier name for the interactive component. The current official name is Mashel.

## System API

The API has eight implemented areas:

| Area | Purpose |
| --- | --- |
| System | System identity, state, and core queries |
| Diagnostics | Logging and diagnostic reporting |
| Text Output | Controlled text output to the display |
| Memory | Allocation, mapping, protection, query, and sharing concepts |
| Handle | Handle lifecycle operations |
| Task | Task creation, query, wait, yield, sleep, and termination |
| Synchronization | Events, mutexes, and semaphores |
| IPC | Ports, messages, calls, and replies |

The public boundary is the System API. Internal and privileged interfaces are
not userland APIs. Low-level binary details are private.

Standway is the application-facing API above the System API. It was established as the principal development objective of version 0.19 - Pequita. Applications consume it through `<standway.h>`, without directly depending on the underlying System API, syscalls, kernel, or Runtime implementation details. - see the [0.19 development announcement](../Development/Theia-OS-0.19-Development-Announcement.md).

## Verification position

The documented 0.18 validation includes:

- production of a complete bootable image;
- validation of the published image in the reference virtual environment;
- confirmation that the image reaches the Theia OS Mashel banner and `theia>` prompt;
- confirmation that the user-visible system information and text output services are available in that environment.

The 0.19 development line has an additional final audited validation result:

- **81/81 validation groups passed**;
- zero failures;
- successful production image and layout checks;
- successful host and freestanding validation suites;
- successful production QEMU boot validation;
- successful verification of the Mufasa and Mashel production boot path.

The QEMU validation confirms the documented production boot behavior. It does not establish physical-hardware compatibility or exhaustive validation of every possible operating condition.

Some Input catalog cases remain blocked, and four real Theia Input test cases were reported but not executed. The Standway C host and Theia checks are syntax-only rather than runtime execution evidence.

Physical-hardware validation remains limited. A virtual-machine boot is not the same as hardware validation.

See [Development Status](../Development/Development-Status.md).

## Completed development - 0.19 Pequita

Version 0.19 completed its **Standway Foundation** development milestone.

Standway is the application-facing API above the System API. Applications consume it through `<standway.h>`.

The public API provides **89 functions across 11 modules**, with 15 permanent `SW_STATUS` values.

The validation catalog contains 445 function-specific cases and 20 transversal cases, for a total of **465 cataloged test cases**.

### Completed Standway components

- Core Foundation - complete.
- Runtime Foundation - complete.
- Memory Module - complete.
- Console Module - complete.
- Input Module - implemented, with documented validation limitations.
- Process Module - complete.
- Handle Module - complete.
- Synchronization Module - complete.
- IPC Module - complete.
- IPC Cross-Task Extension - complete.
- Time Module - complete.
- Diagnostics Module - complete.
- System Information Module - complete.

### IPC Cross-Task

The IPC Cross-Task Extension supports communication between independent operating system tasks through the application-facing Standway interface.

### Mufasa and Mashel integration

Mufasa and Mashel were migrated to consume Standway directly.

Their production boundaries preserve the separation between user applications and privileged system operations. Hardware-related operations remain behind privileged system services.

### Release status

Version 0.19 - Pequita is the latest stable release.

Version 0.19 — Pequita is the latest stable release. Theia OS 0.20 — Gina is currently in development; its first pre-release is **VFS Foundation**, which is not a stable release. Implementation, integration, testing, and validation are ongoing, and no public release date has been announced.

## Planned

- **0.20 - Gina: Filesystem Foundation.** First pre-release: VFS Foundation (in development, not a stable release and not a complete VFS). Theia NTFS and Theia NTRD foundations remain planned and not implemented.
- **0.21 - Pelusa: Filesystem Read.** Planned filesystem read functionality.
- **0.22 - Loba: Filesystem Write.** Planned filesystem write functionality.
- **0.23 - Camila: Filesystem Complete.** Planned completion of filesystem functionality.
- **0.24 - Mufasa: Program Foundation.** Planned Program Loader and Program Executor.
- **0.25 - Drivers Foundation.** Planned driver infrastructure.
- **0.26 - HAL Foundation.** Planned Hardware Abstraction Layer foundation.
- **Native application ecosystem.** Planned, dependent on the required application support.

## Deferred

- Ring 1 and Ring 2 availability until HAL Foundation.
- Mihriban until application support exists.
- General third-party driver interfaces.
- POSIX, Linux, Unix, and Windows compatibility.

## Not implemented in 0.18

- Persistent filesystem or file-backed memory.
- Networking, USB, audio, or accelerated graphics.
- Graphical desktop.
- Symmetric multiprocessing.
- UEFI boot.
- General application loader, package manager, installer, or SDK.
- Public source tree.

## Related documentation

- [What Is Theia OS?](What-Is-Theia-OS.md)
- [Development Status](../Development/Development-Status.md)
- [Roadmap](../Development/Roadmap.md)
- [System API](../System-API/System-API.md)
- [0.19 Development Announcement](../Development/Theia-OS-0.19-Development-Announcement.md)
- [0.20 Gina First Pre-release](../Development/Theia-OS-0.20-Gina-VFS-Foundation-Pre-Release.md)
- [Build and Validation](../Development/Build-and-Validation.md)

---

Theia OS is proprietary software. This feature list describes public
capabilities only and does not disclose private implementation details.

