# Theia OS 0.19 — Pequita

## Pre-release Prepared — Not Yet Published

**Release status:** Theia OS **0.18.1** remains the latest publicly released stable version. Theia OS **0.19 — Pequita** has completed its current development validation milestone, and its **0.19.0-pre.1** pre-release materials have been prepared locally.

The pre-release has not been published. No public availability date has been announced or promised.

This page records the current public development status of version 0.19. It describes verified engineering progress without disclosing private implementation details.

## What this status establishes

- Version 0.18.1 remains the latest publicly released stable version.
- Version 0.19 — Pequita has progressed beyond initial implementation and integration.
- Standway Foundation has been implemented and integrated with the primary Ring 3 applications.
- The current approved Standway public interface contains 89 functions across 11 modules.
- The final audited validation matrix completed successfully: 81 of 81 steps passed.
- A production BIOS/QEMU boot validation confirmed the kernel, Mufasa, and Mashel startup sequence.
- Version 0.19.0-pre.1 has been prepared locally but has not been published.
- No release date is promised.

## Standway Foundation

Standway is Theia OS's **application-facing API**. Its purpose is to provide applications with a stable, organized public interface for interacting with operating system services, without requiring direct dependencies on internal kernel interfaces or raw system-call details.

Architecturally, Standway is organized around several concepts:

- **Public Interface.** The documented interface applications use to access Standway functionality. It defines the application-facing contract.
- **Standway Runtime.** The runtime environment responsible for managing application state and coordinating access to Standway services.
- **System API Backend.** The internal connection between Standway and the authorized System API of the operating system.
- **Specialized Modules.** Focused components implementing distinct areas of the public interface, including core functionality, memory, console, input, process management, handles, synchronization, inter-process communication, time, diagnostics, and system information.

Applications consume Standway through its public header:

```c
#include <standway.h>
```

The design establishes a coherent application boundary: applications use Standway services rather than depending directly on privileged internals, kernel implementation details, or numeric system-call identifiers.

## Verified Development Progress

The following status reflects the implementation and validation evidence available for the 0.19 development line.

### Standway Foundation

| Component | Development status |
| --- | --- |
| Core Module | Implemented and validated |
| Runtime | Implemented and host validated |
| Memory Module | Implemented and validated |
| Console Module | Implemented and validated |
| Input Module | Implemented; validation limitations documented |
| Process Module | Implemented and host validated |
| Handle Module | Implemented |
| Synchronization Module | Implemented |
| IPC Module | Implemented and host validated |
| Time Module | Implemented |
| Diagnostics Module | Implemented |
| System Information Module | Implemented and QEMU validated |

The approved public interface contains:

- 89 public functions.
- 11 specialized modules.
- 445 function-specific test cases.
- 20 transversal test cases.
- 465 total catalogued test cases.

These figures describe the approved public interface and its test catalog. They do not imply that every possible operating-system scenario or hardware configuration has been tested.

### Mufasa and Mashel Integration

Mufasa and Mashel have been migrated to consume Standway as their application-facing interface.

The production application sources do not directly depend on the System API, kernel internals, system-call interfaces, physical-memory management, or hardware interfaces.

This establishes the intended application boundary between Ring 3 applications and the underlying operating-system services.

Normal application termination is supported through the public Standway process interface.

### IPC Cross-Task Milestone

An important Standway milestone is communication between independent operating-system tasks.

The IPC implementation supports:

- Channel publication.
- Channel discovery.
- Authorized channel access.
- Bidirectional communication.
- Ownership and cleanup behavior.

The cross-task validation exercised independent tasks and communication channels in a real Ring 3 environment.

This milestone establishes verified IPC functionality within the tested scenarios. It does not claim that every possible IPC configuration has been validated.

## Final Validation Results

The final audited validation matrix completed successfully.

```text
Total steps:  81
Passed:       81
Failed:        0
Exit status:   0
```

The validation covered:

| Validation group | Result |
| --- | ---: |
| Production build, image layout, and artifact checks | 3/3 passed |
| Host validation | 40/40 passed |
| Theia / freestanding validation | 18/18 passed |
| Legacy validation policy | 19/19 passed |
| Production QEMU boot | 1/1 passed |
| **Total** | **81/81 passed** |

### Production Boot Validation

A production BIOS/QEMU boot test verified the following sequence:

- Kernel booted.
- Mufasa started.
- Mufasa terminated normally.
- Mashel started.
- The Mashel command prompt was observed.
- Mashel remained operational during the test.

The production boot image was validated with the following SHA-256 digest:

```text
70167a4b4087e96dcb4bb5b8f89c66b94f4ba004f3700227338a13ec50fa4d10
```

This result is evidence of a successful BIOS/QEMU boot configuration. It is not a claim of validation on every physical hardware platform.

### Validation Limitations

Some validation coverage remains explicitly limited:

- Four Input catalog cases remain blocked by the documented `IN-K-002` divergence.
- Four real Theia Input test cases were reported but not executed.
- The Standway C host and Theia checks identified as syntax-only are not treated as runtime execution evidence.
- Normal Mufasa termination is inferred from the successful boot sequence and the absence of an abnormal-exit marker, rather than from a dedicated VGA termination message.

These limitations are documented and are not counted as successful executions.

## Scope of This Announcement

This announcement communicates the verified development and validation status of version 0.19.

The current development milestone has passed its defined validation matrix, and the `0.19.0-pre.1` pre-release materials have been prepared locally.

However, version 0.19 is not yet publicly available. The pre-release has not been published, and no public release date has been announced.

## Availability

Version **0.18.1** remains the latest publicly released stable version.

Complete bootable images for released versions are distributed through [GitHub Releases](https://github.com/Ale2323git/Theia-OS/releases).

The public repository contains documentation and release information. It does not distribute the proprietary operating-system source code.

## Related Documentation

- [Development Status](Development-Status.md)
- [Roadmap](Roadmap.md)
- [Version History](Version-History.md)
- [System API](../System-API/System-API.md)
- [Features](../Introduction/Features.md)

---

Theia OS is proprietary software. This announcement describes public development status and verified engineering progress without disclosing private implementation details.