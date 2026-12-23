# Standway Overview

## Introduction

Standway is Theia OS's public application programming interface. It gives Ring 3 applications a stable, organized C interface for using operating-system services provided by Theia OS.

With Theia OS 0.19 — Pequita (Standway Foundation), Standway is officially integrated into the operating system. It is no longer experimental. Its public contract is frozen: 89 public functions across 11 modules, with 15 permanent `SW_STATUS` values. Theia OS 0.20 — Gina is the version currently in development (Filesystem Foundation); Standway remains the independent application-facing API layer and its public contract is not changed by Gina's filesystem work.

## Role in Theia OS

Standway sits between applications and the Theia OS System API.

```text
Application / Mufasa / Mashel
            |
        <standway.h>
            |
      Standway public modules
            |
       Standway Runtime
            |
    System API Backend
            |
        System API
            |
       System Calls
            |
          Kernel
```

This separation has a clear purpose:

- applications use a stable application-facing API;
- the Standway Runtime manages application-facing runtime state;
- the System API remains the authorized kernel-service boundary;
- the kernel remains the privileged implementation.

Applications consume Standway. They do not consume kernel internals.

## What Standway is

Standway is:

- a public C API;
- an application-facing runtime interface;
- the supported way for applications to use Theia OS services;
- a frozen public contract established in the 0.19 line.

Standway is not:

- a kernel API;
- a system-call interface;
- a POSIX, Linux, Unix, or Windows compatibility layer;
- a direct wrapper that exposes kernel structures;
- a public description of Theia OS internal implementation.

## Public API surface

Applications include one header:

```c
#include <standway.h>
```

The umbrella header exposes the 11 approved public module headers:

- `Standway/core.h`
- `Standway/memory.h`
- `Standway/console.h`
- `Standway/input.h`
- `Standway/process.h`
- `Standway/handle.h`
- `Standway/synchronization.h`
- `Standway/ipc.h`
- `Standway/time.h`
- `Standway/diagnostics.h`
- `Standway/system_information.h`

No Standway internal header is part of the public contract.

## Architectural boundaries

### Public API

The public API is the set of `Sw*` functions, `SW_*` types/constants/structures, and `SW_STATUS` values declared by the public headers. This is the contract applications may depend on.

### Standway Runtime

The Standway Runtime is the runtime layer behind the public API. It owns runtime state, application context, module availability, and service coordination for Standway operations.

The runtime is an implementation layer, not a public application dependency. Applications must not include runtime headers or rely on internal runtime symbols.

### System API Backend

The System API Backend is the internal bridge between Standway and the System API. It translates Standway operations into authorized System API operations.

This backend is internal. Applications must not call it directly.

### System API

The System API is Theia OS's authorized Ring 3 boundary for requesting kernel services. Standway uses it internally. Applications should prefer Standway when the needed capability is available in the public Standway contract.

### System calls

System calls are the low-level kernel-entry mechanism used below the System API. They are private low-level details. Standway applications do not invoke system calls directly.

### Kernel

The Theia NT Kernel is the privileged Ring 0 core of Theia OS. It owns privileged execution, memory management, scheduling, IPC, synchronization, and system services. Applications do not access kernel internals directly.

## Application development model

A Standway application is a Ring 3 program that uses the Standway public API.

The normal model is:

1. Include `<standway.h>`.
2. Initialize Standway with `SwCoreInitialize()`.
3. Check returned `SW_STATUS` values.
4. Use module functions as needed.
5. Release runtime resources with `SwCoreShutdown()` when appropriate.
6. Terminate normally with `SwProcessExit()`.

`SwProcessExit()` is the normal process termination path for a Ring 3 Standway application. It requests termination of the calling process. It does not terminate another process.

## Runtime lifecycle

The Core module owns the public runtime lifecycle.

### Initialization

```c
SW_STATUS status = SwCoreInitialize();
```

`SwCoreInitialize()` makes Standway ready for the current application context. If the runtime is not already active, it is initialized. If the current application context is not already registered, it is created.

Possible outcomes include:

- `SW_STATUS_SUCCESS` — initialized or already-ready context was accepted as appropriate by the call contract.
- `SW_STATUS_ALREADY_EXISTS` — the current application is already initialized in the active runtime.
- `SW_STATUS_INVALID_STATE` — runtime state is invalid for initialization.
- `SW_STATUS_NOT_AVAILABLE` — Core/module availability could not be established.
- `SW_STATUS_INSUFFICIENT_RESOURCES` — runtime/context resources are insufficient.

Applications must check the returned status.

### Shutdown

```c
SW_STATUS status = SwCoreShutdown();
```

`SwCoreShutdown()` releases the current application's Standway runtime participation. It destroys the current application context and releases owned runtime resources.

It returns `SW_STATUS_INVALID_STATE` when there is no active runtime or no valid current application context to shut down.

### Termination

```c
SW_STATUS status = SwProcessExit();
```

`SwProcessExit()` requests normal termination of the calling process.

It is intentionally safe after `SwCoreShutdown()`: it does not require an active application context. If it succeeds, the calling process does not resume. If it fails, it returns a failure status.

## Application contexts

Standway tracks the current application through an application context.

The context provides:

- application identity (`SW_PROCESS_ID`);
- application name;
- last-error storage;
- ownership of Standway resources associated with the application.

Applications obtain context information through Core APIs such as:

- `SwCoreGetApplicationId()`
- `SwCoreGetApplicationName()`
- `SwCoreGetLastError()`
- `SwCoreClearLastError()`

The application context is managed by the runtime. It is not a public structure that applications allocate or manipulate directly.

## Modules

Standway provides 11 public modules.

| Module | ID | Purpose |
| --- | ---: | --- |
| Core | `SW_MODULE_ID_CORE` | Runtime lifecycle, version, identity, capabilities, module availability, last error |
| Memory | `SW_MODULE_ID_MEMORY` | Application memory allocation and memory information |
| Console | `SW_MODULE_ID_CONSOLE` | Text console output/input and console information |
| Input | `SW_MODULE_ID_INPUT` | Keyboard/input event queries |
| Process | `SW_MODULE_ID_PROCESS` | Process identity, information, state, exit status, creation, normal exit |
| Handle | `SW_MODULE_ID_HANDLE` | Handle validation, type, information, duplication, close |
| Synchronization | `SW_MODULE_ID_SYNCHRONIZATION` | Events, mutexes, semaphores |
| IPC | `SW_MODULE_ID_IPC` | Channels, messages, handle transfer, channel calls |
| Time | `SW_MODULE_ID_TIME` | System time, uptime, timestamps, sleep, timers |
| Diagnostics | `SW_MODULE_ID_DIAGNOSTICS` | Last error details, runtime/module/application diagnostics, log write |
| System Information | `SW_MODULE_ID_SYSTEM_INFORMATION` | System identity, capabilities, memory, boot info, feature availability |

The `SW_CAPABILITIES` bitmask reports availability for Memory through System Information. Core is the runtime/module-management foundation and is not represented as a capability bit.

## Status model

Most Standway functions return `SW_STATUS`.

```c
typedef unsigned int SW_STATUS;
```

The 15 permanent values are:

| Name | Value | Meaning |
| --- | ---: | --- |
| `SW_STATUS_SUCCESS` | `0x00000000` | Operation completed successfully |
| `SW_STATUS_INVALID_PARAMETER` | `0x00000001` | A parameter is invalid |
| `SW_STATUS_INVALID_HANDLE` | `0x00000002` | A handle is invalid |
| `SW_STATUS_ACCESS_DENIED` | `0x00000003` | Access is not permitted |
| `SW_STATUS_NOT_FOUND` | `0x00000004` | Requested object/data was not found |
| `SW_STATUS_ALREADY_EXISTS` | `0x00000005` | Object/state already exists |
| `SW_STATUS_INSUFFICIENT_RESOURCES` | `0x00000006` | Resources are insufficient |
| `SW_STATUS_NOT_SUPPORTED` | `0x00000007` | Operation is not supported |
| `SW_STATUS_NOT_AVAILABLE` | `0x00000008` | Feature/module/service is not available |
| `SW_STATUS_TIMEOUT` | `0x00000009` | Operation timed out |
| `SW_STATUS_BUFFER_TOO_SMALL` | `0x0000000A` | Caller buffer is too small |
| `SW_STATUS_INVALID_STATE` | `0x0000000B` | Current state does not allow the operation |
| `SW_STATUS_BUSY` | `0x0000000C` | Resource is busy |
| `SW_STATUS_END_OF_DATA` | `0x0000000D` | No more data is available |
| `SW_STATUS_INTERNAL_ERROR` | `0x0000000E` | Internal error |

These identifiers are permanent for the established public contract.

## Error handling

Applications should handle errors explicitly:

```c
SW_STATUS status = SwCoreInitialize();
if (status != SW_STATUS_SUCCESS) {
    /* handle failure */
}
```

For operations that return data, check both the status and the output contract. For example, buffer-query functions may return `SW_STATUS_BUFFER_TOO_SMALL` while still reporting the required size.

The Core and Diagnostics modules expose the last error:

- `SwCoreGetLastError()` / `SwDiagnosticsGetLastError()`
- `SwCoreClearLastError()` / `SwDiagnosticsClearLastError()`
- `SwDiagnosticsGetErrorInformation()` provides a structured `SW_ERROR_INFO` view.

## Validation and limits

Standway passed the project's final audited validation matrix recorded for Theia OS 0.19 — Pequita with 81/81 passing steps and zero failures. This includes production build/image checks, host validation, Theia/freestanding validation, legacy validation policy checks, and a production QEMU boot check.

Documented validation limitations remain important:

- Four Input catalog cases remain blocked by the documented `IN-K-002` divergence.
- Four real Theia Input test cases were reported but not executed.
- Standway C host and Theia checks identified as syntax-only are not runtime execution evidence.
- The successful 81/81 matrix does not imply exhaustive runtime coverage of every public function or subsystem.

These limitations do not make Standway experimental; they are part of the documented validation record.

## Compatibility and source policy

The public Standway contract established in Theia OS 0.19 — Pequita is frozen. Theia OS 0.20 — Gina and later versions may expand the capabilities available to applications without automatically altering Standway's public contracts. Future changes must preserve compatibility according to project rules.

Theia OS is proprietary software. Public Standway documentation describes the public interface and observable contract only. It does not publish private kernel source, private Standway implementation source, internal build scripts, or internal debugging procedures.
