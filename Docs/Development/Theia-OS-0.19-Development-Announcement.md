# Theia OS 0.19 — Pequita
## Officially Under Development

**Release status:** Theia OS **0.18 — System API Foundation** is the latest
completed and publicly released version. Theia OS **0.19 — Pequita** is now
officially under active development. It is not yet released, and no release date
is announced or promised.

This page records the current public development status of version 0.19. It
describes verified engineering progress without disclosing private
implementation details.

## What this status establishes

- Version 0.18 remains the latest completed and publicly released version.
- Version 0.19 is no longer merely a planned roadmap entry.
- Active engineering and implementation work on version 0.19 has begun.
- The main objective of version 0.19 is **Standway Foundation**.
- Version 0.19 is not released, and no release date is promised.

## Standway Foundation

Standway is Theia OS's **application-facing API**. Its purpose is to give
applications a stable, organized public interface for interacting with operating
system services, so that applications do not need to depend directly on internal
kernel interfaces or raw system-call details.

Architecturally, Standway is organized into a small number of clear concepts:

- **Public Interface.** The documented, stable surface that applications are
  intended to use. It is the contract between applications and the platform.
- **Standway Runtime.** The runtime environment that manages Standway state for
  an application and connects the public interface to the underlying services.
- **System API Backend.** The layer through which Standway reaches the
  authorized System API of the operating system.
- **Specialized modules.** Focused components that implement distinct areas of
  the public interface, such as core state, process services, handles,
  synchronization, and inter-task communication.

Applications are expected to consume Standway through a single public header:

```c
#include <standway.h>
```

The design goal is a coherent application boundary: applications interact with
Standway services rather than with privileged internals or numeric system-call
details.

## Verified development progress

The development baseline below reflects completed and validated Standway work.

### Completed Standway components

| Component | Status |
| --- | --- |
| Core Foundation | Complete |
| Runtime Foundation | Complete |
| Process Foundation | Complete |
| Handle Module | Complete |
| Synchronization Module | Complete |
| IPC Module | Complete |
| IPC Cross-Task Extension | Complete |
| Time Module | Complete |
| Diagnostics Module | Complete |

### IPC cross-task milestone

A particularly important milestone is the validation of communication between two independent OS tasks. The implementation supports:

- channel publication;
- channel discovery;
- authorized channel access;
- bidirectional communication;
- ownership and cleanup behavior.

The real Ring 3 validation completed with:

```text
total=8 passed=8 failed=0 finished=1
```

That validation exercised two independent OS tasks and two communication channels. It is presented here as a verified engineering milestone for the IPC work. It is not a claim that every Standway function or every IPC scenario is complete.

### Remaining Standway modules

The following modules remain under development for Standway Foundation:

- System Information Module — pending.

They are not described as completed or publicly available.

## Scope of this announcement

This announcement communicates active development, not release readiness.

Version 0.19 is not available for users. The completed components describe validated engineering progress within the version 0.19 development line. Diagnostics and System Information remain outstanding, and validation of the complete 0.19 scope is still pending.

## Availability

Version 0.18 remains the current public release. Complete bootable images for
released versions are distributed through
[GitHub Releases](https://github.com/Ale2323git/Theia-OS/releases). The
repository contains public documentation and release information; it does not
distribute source code. No delivery date for version 0.19 is published.

## Related documentation

- [Development Status](Development-Status.md)
- [Roadmap](Roadmap.md)
- [Version History](Version-History.md)
- [System API](../System-API/System-API.md)
- [Features](../Introduction/Features.md)

---

Theia OS is proprietary software. This announcement describes public
development status only and does not disclose private implementation details.
