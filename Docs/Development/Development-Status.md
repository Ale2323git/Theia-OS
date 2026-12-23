# Development Status

Theia OS **0.20 — Gina** is the current development version. Theia OS **0.19 — Pequita** is the latest stable release. Theia OS **0.18.1** is the previous stable release.

This page describes the recorded maturity and evidence of the latest stable release, the public status of the current Gina development line, and the limits of both.

## Current development — 0.20 Gina

| Item | Status |
| --- | --- |
| Version line | 0.20 |
| Codename | Gina |
| Public stages | Stage 1 — VFS Foundation; Stage 2 — Archive Foundation |
| Current focus | Stage 1 — VFS Foundation |
| Stage 2 scope | Theia NTFS (persistent storage) and Theia NTRD (temporary RAM storage) |
| Availability rule | A stage is announced as available only after its implementation, audit, and validation work is completed |
| Public release date | Not confirmed |
| Distribution | No public 0.20 release image |

Theia OS 0.20 — Gina is in active development. Gina has exactly two public development stages: **VFS Foundation** and **Archive Foundation**.

Current development is focused on **VFS Foundation**, the common infrastructure for the Theia OS Virtual File System. Its objective is to establish the common architecture that will allow Theia OS to manage paths, mounts, objects, and filesystem providers.

**Archive Foundation** is the second stage. It will implement Theia OS's own filesystem systems: **Theia NTFS** for persistent storage and **Theia NTRD** for temporary storage in RAM. Archive Foundation will build these systems on the infrastructure provided by VFS Foundation.

Theia NTFS and Theia NTRD are planned to coexist as complementary storage systems. Theia NTRD is not a replacement for Theia NTFS.

No public 0.20 release image is available. No stage of Gina is declared available until its implementation, audit, and validation work has been completed.

## Latest stable release — 0.19 Pequita

| Item | Status |
| --- | --- |
| Version line | 0.19 |
| Codename | Pequita |
| Theme | Standway Foundation |
| Kernel | Theia NT Kernel, hybrid |
| Privilege model | Ring 0 kernel, Ring 3 userland |
| Boot | Native BIOS path with coordinator role documented as `initland` |
| Userland | Ring 3 Mufasa and Ring 3 Mashel |
| System API | Eight service areas |
| Standway | Official application-facing API, 89 public functions, 11 modules |
| Distribution | Complete `.img` images through GitHub Releases |
| Source | Private |
| Maturity | Foundational; not production-ready |

Version 0.19 — Pequita is the latest stable release. Its main objective, **Standway Foundation**, is implemented and integrated with Mufasa and Mashel.

## Previous stable release - 0.18.1

Version 0.18.1 is the previous stable release. It is a maintenance release on the 0.18 line that corrected a VirtualBox triple-fault issue and improved compatibility with VirtualBox 7.2.20 while preserving QEMU compatibility. It introduced no new system features.

Standway is the application-facing API above the System API. Applications consume it through `<standway.h>` rather than depending directly on internal kernel interfaces or raw system-call details.

The current public interface contains:

- 89 public functions.
- 11 modules.
- 445 function-specific test cases.
- 20 transversal test cases.
- 465 total catalogued test cases.

### Standway module status

| Module | Status |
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
| Diagnostics | Implemented and validated |
| System Information | Implemented and QEMU validated |

### IPC Cross-Task milestone

A validated IPC cross-task milestone exercised two independent OS tasks and two communication channels, covering publication, discovery, authorized access, bidirectional communication, ownership, and cleanup.

### Mufasa and Mashel integration

Mufasa and Mashel have been migrated to consume Standway directly as their application-facing interface.

Their production sources do not directly depend on the System API, kernel internals, system-call interfaces, physical-memory management, or hardware interfaces.

Normal Ring 3 application termination is supported through `SwProcessExit()`.

### Final validation

The final audited validation matrix completed successfully:

| Validation group | Result |
| --- | ---: |
| Production build, image layout, and artifact checks | 3/3 |
| Host validation | 40/40 |
| Theia / freestanding validation | 18/18 |
| Legacy validation policy | 19/19 |
| Production QEMU boot | 1/1 |
| **Total** | **81/81** |

The validation command exited with status `0`, with no failed steps.

Production QEMU boot validation confirmed:

- Kernel booted.
- Mufasa started.
- Mufasa normal termination was inferred from the successful boot chain and absence of an abnormal-exit marker.
- Mashel started.
- Mashel prompt was observed.
- Mashel remained operational.

### Validation limitations

- Four Input catalog cases remain blocked by the documented `IN-K-002` divergence.
- Four real Theia Input test cases were reported but not executed.
- Standway C host and Theia checks identified as syntax-only are not runtime execution evidence.
- The successful 81/81 matrix does not imply exhaustive runtime coverage of every public function or subsystem.

See the [0.20 development announcement](Theia-OS-0.20-Gina-Development-Announcement.md) for the current Gina development status.

## Status vocabulary

| Term | Meaning |
| --- | --- |
| **Implemented** | The behavior exists in the documented system. |
| **Verified** | The behavior was exercised in validation of the published image. |
| **Limited validation** | The behavior exists but relevant validation is incomplete. |
| **Planned** | Approved direction; not implemented and not dated. |
| **Deferred** | Intentionally outside the current scope. |
| **Not implemented** | Absent from 0.18. |
| **Historical** | Prior name or design; not current. |

## Evidence levels

The documented 0.18 validation includes:

- Production of a complete bootable image.
- Validation of the published image in the reference virtual environment.
- Confirmation that the image reaches the Theia OS Mashel banner and `theia>` prompt.
- Confirmation that user-visible system services are available in that environment.

The 0.19 release validation additionally includes:

- An audited 81/81 validation matrix with zero failed steps.
- Host and freestanding validation groups.
- Production image layout and artifact checks.
- A production QEMU boot check.
- A real QEMU Ring 3 guest validation for System Information.
- A production-boundary check for Mufasa and Mashel.

A virtual-machine boot is not the same as physical-hardware validation. Module-level development tests are also distinct from validation of a published release image. Syntax-only checks are not runtime execution evidence.

## Subsystem status

| Subsystem | Status | Notes |
| --- | --- | --- |
| Boot path | Implemented; verified in reference environment | Native BIOS path, no GRUB/UEFI |
| Boot coordination | Implemented | Mandatory coordinator role documented as `initland` |
| Kernel core | Implemented | Ring 0 services, interrupts, timing, faults |
| Memory | Implemented; limited validation | Isolation, permissions, validated access |
| Scheduler | Implemented; limited validation | Schedules Tasks |
| Task lifecycle | Implemented | States, ownership, waiting, cleanup |
| Resources and handles | Implemented | Opaque references and ownership |
| IPC | Implemented; limited validation | Bounded message channels |
| Synchronization | Implemented; limited validation | Events, mutexes, semaphores |
| System API | Implemented foundation | Eight areas; not a complete final API |
| System interface | Implemented | Public concepts documented; low-level details private |
| Diagnostics | Implemented | Kernel bounded logging and system diagnostics |
| Init | Historical name | Replaced by Mufasa in the 0.19 release line |
| Mufasa | Implemented; QEMU boot validated | Ring 3 initialization component; migrated to Standway |
| Mashel | Implemented; QEMU boot validated | Official Ring 3 console; prompt and operational state verified |
| Text Output | Implemented; verified in reference environment | Text output through public service |
| Physical hardware | Limited validation | Not broadly claimed |
| Standway | Implemented; validation completed for current 0.19 milestone | 89 public functions across 11 modules |
| Standway Core | Implemented and validated | Core module |
| Standway Runtime | Implemented and host validated | Runtime module |
| Standway Memory | Implemented and validated | Memory module |
| Standway Console | Implemented and validated | Console module |
| Standway Input | Implemented; limited validation | Four catalog cases blocked and four real Theia tests not executed |
| Standway Process | Implemented and host validated | Process module |
| Standway Handle | Implemented | Handle module |
| Standway Synchronization | Implemented | Synchronization module |
| Standway IPC | Implemented and host validated | Includes cross-task extension |
| Standway Time | Implemented | Host and QEMU validation recorded |
| Standway Diagnostics | Implemented and validated | Diagnostics module |
| Standway System Information | Implemented and QEMU validated | Real IA-32 QEMU Ring 3 guest validation |
| Filesystem | Planned | Theia NTFS and Theia NTRD not implemented |
| Ring 1/Ring 2 availability | Deferred | Until HAL Foundation |
| Mihriban | Deferred | No application support yet |
| Program Foundation | Planned | Loader and Executor in 0.24 |

## What is verified

### Public 0.18 release line

- A complete 0.18 image exists as a published artifact.
- The published image boots to Mashel in the reference virtual environment.
- The user-visible banner, prompt, and text output are present.
- Critical failures retain safe termination regardless of presentation.

### 0.19 stable release evidence

- The final audited validation matrix passed 81/81 steps with zero failures.
- Production image layout and artifact checks passed.
- Host validation passed 40/40 steps.
- Theia / freestanding validation passed 18/18 steps.
- Legacy validation policy passed 19/19 steps.
- Production QEMU boot passed 1/1 step.
- System Information passed its real IA-32 QEMU Ring 3 guest validation.
- Mufasa and Mashel passed the production-boundary check.
- The production image artifact was verified byte-identical to the generated BIOS image.

The 0.19 validation evidence is release-evidence context for the documented 0.19 stable release. It does not imply exhaustive runtime coverage of every public function or subsystem.

## What is not verified

- Broad physical-hardware compatibility.
- Every interrupt and exception path on real hardware.
- Exhaustive command-by-command Mashel interaction on physical hardware.
- Sustained long-duration behavior.
- Security hardening against a determined local attacker.
- Exhaustive runtime execution of every Standway public function.
- The four blocked Input catalog cases and four unexecuted real Theia Input tests.
- Later filesystems, HAL Foundation, Program Foundation, or Mihriban as implemented capabilities.
-
## Known limitations

- Single-processor design.
- BIOS boot only.
- Bounded kernel resources.
- No persistent filesystem.
- No demand paging, swap, or file-backed memory.
- No Standway in the released 0.18 system; Standway Foundation is part of the 0.19 stable release.
- No native application loader, package manager, installer, or SDK.
- No general third-party driver model.
- No POSIX, Linux, Unix, or Windows compatibility.
- No public source or buildable source tree.
- Not production-ready.

## Quality gates

1. Architectural fit.
2. Implementation.
3. Validation of a complete image.
4. Validation of a booted system where the claim depends on startup.
5. Public documentation without private implementation details.

## Documentation priorities

- Keep public documentation aligned with the latest published release, 0.18.1.
- Document 0.20 as the current development version and 0.19 as the latest stable release.
- Preserve the distinction between development validation and published-image verification.
- Extend hardware validation where possible.
- Preserve the public System API and Standway boundaries.
- Maintain clear distinction between implemented, planned, deferred, and historical items.
- Document Gina stages without presenting unavailable stages or storage capabilities as implemented.

## Related documentation

- [Features](../Introduction/Features.md)
- [Build and Validation](Build-and-Validation.md)
- [Roadmap](Roadmap.md)
- [Version History](Version-History.md)
- [0.20 Development Announcement](Theia-OS-0.20-Gina-Development-Announcement.md)
- [Architecture Overview](../Architecture/Overview.md)

---

Theia OS is proprietary software. This status page describes public maturity and does not disclose private implementation details.