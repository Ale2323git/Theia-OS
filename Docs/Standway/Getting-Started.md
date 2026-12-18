# Getting Started with Standway

This guide explains how to write a Theia OS application using the public Standway API.

## 1. Include the public header

Standway applications use the umbrella header:

```c
#include <standway.h>
```

Do not include internal Standway headers, System API headers, kernel headers, or syscall headers.

## 2. Initialize Standway

Every Standway application should initialize the Core runtime before using other modules.

```c
#include <standway.h>

SW_STATUS SwMain(void)
{
    SW_STATUS status;

    status = SwCoreInitialize();
    if (status != SW_STATUS_SUCCESS) {
        return status;
    }

    /* Application logic goes here. */

    SwCoreShutdown();
    return SwProcessExit();
}
```

Notes:

- `SwCoreInitialize()` returns `SW_STATUS`.
- `SW_STATUS_SUCCESS` means initialization succeeded.
- `SW_STATUS_ALREADY_EXISTS` means the current application is already initialized in the active runtime.
- Other error values must be handled by the application.

## 3. Check status values

Standway functions return `SW_STATUS` unless documented otherwise by their signature.

```c
SW_STATUS status;
SW_PROCESS_ID process_id = 0;

status = SwCoreGetApplicationId(&process_id);
if (status != SW_STATUS_SUCCESS) {
    /* handle error */
}
```

For output structures, initialize the structure header fields required by the contract:

```c
SW_VERSION version;

version.major = 0;
version.minor = 0;
version.patch = 0;
version.build = 0;

status = SwCoreGetVersion(&version);
```

For extensible structures with `structure_size` and `structure_version`, fill those fields before calling:

```c
SW_CAPABILITIES caps;

caps.structure_size = sizeof(SW_CAPABILITIES);
caps.structure_version = 1;
caps.capability_mask = 0;
caps.reserved = 0;

status = SwCoreGetCapabilities(&caps);
```

## 4. Use modules

### Core

Core provides runtime and application identity services.

```c
SW_RUNTIME_STATE state = SW_RUNTIME_UNINITIALIZED;
SW_STATUS status = SwCoreGetState(&state);
```

### Memory

Memory allocates and frees application-owned memory.

```c
void *buffer = 0;
SW_STATUS status;

status = SwMemoryAllocate(128, 0, &buffer);
if (status == SW_STATUS_SUCCESS) {
    /* use buffer */
    SwMemoryFree(buffer);
}
```

`alignment` is a byte alignment. Use `0` when no specific alignment is requested.

### Console

Console functions use `SW_CHAR` (UTF-32 code units) and explicit lengths.

```c
static const SW_CHAR message[] = {
    (SW_CHAR)'H', (SW_CHAR)'e', (SW_CHAR)'l', (SW_CHAR)'l', (SW_CHAR)'o'
};

SW_STATUS status = SwConsoleWriteLine(message, 5);
```

For fixed-position output:

```c
static const SW_CHAR text[] = { (SW_CHAR)'O', (SW_CHAR)'K' };
SwConsoleWriteAt(0, 0, text, 2);
```

### Input

Input reads keyboard events as `SW_INPUT_EVENT`.

```c
SW_INPUT_EVENT event;
SW_BOOL available = SW_FALSE;
SW_STATUS status;

event.structure_size = sizeof(SW_INPUT_EVENT);
event.structure_version = 1;

status = SwInputPollEvent(&event, &available);
if (status == SW_STATUS_SUCCESS && available == SW_TRUE) {
    if (event.key == SW_KEY_CODE_ENTER && event.state == SW_KEY_STATE_PRESSED) {
        /* handle Enter */
    }
}
```

### Process

Process APIs expose information about the current process or a target process.

```c
SW_PROCESS_INFO info;
SW_STATUS status;

info.structure_size = sizeof(SW_PROCESS_INFO);
info.structure_version = 1;

status = SwProcessGetCurrentInformation(&info);
```

Normal termination:

```c
SwCoreShutdown();
SwProcessExit();
```

`SwProcessExit()` terminates the calling process only.

### Handle

Handles are opaque `SW_HANDLE` values.

```c
SW_BOOL valid = SW_FALSE;
SW_STATUS status = SwHandleIsValid(handle, &valid);
```

Close a handle when it is no longer needed:

```c
SwHandleClose(handle);
```

### Synchronization

Synchronization provides events, mutexes, and semaphores.

```c
SW_HANDLE event = 0;
SW_STATUS status;

status = SwSynchronizationCreateEvent(SW_FALSE, SW_FALSE, &event);
if (status == SW_STATUS_SUCCESS) {
    SwSynchronizationSetEvent(event);
    SwSynchronizationWaitEvent(event, 1000000ULL);
    SwHandleClose(event);
}
```

Timeouts are `SW_TIMEOUT` values in nanoseconds. `SW_TIMEOUT_INFINITE` is accepted by wait APIs that document it; `SwTimeSleep()` rejects `SW_TIMEOUT_INFINITE`.

### IPC

IPC provides channel-based communication.

```c
static const SW_CHAR name[] = { (SW_CHAR)'d', (SW_CHAR)'e', (SW_CHAR)'m', (SW_CHAR)'o' };
SW_HANDLE channel = 0;
SW_STATUS status;

status = SwIPCCreateChannel(name, 4, &channel);
if (status == SW_STATUS_SUCCESS) {
    /* use channel */
    SwHandleClose(channel);
}
```

Messages are received with `SwIPCReceiveMessage()`. If the receive buffer is too small, the function reports the required size and does not consume the message.

### Time

Time provides wall-clock time, uptime, monotonic timestamp, frequency, sleep, and timers.

```c
SW_TIME_VALUE uptime = 0;
SW_STATUS status = SwTimeGetSystemUptime(&uptime);
```

Sleep for 10 milliseconds:

```c
SwTimeSleep(10ULL * 1000ULL * 1000ULL);
```

### Diagnostics

Diagnostics exposes last error and runtime/module/application diagnostic information.

```c
SW_RUNTIME_INFO runtime;
SW_STATUS status;

runtime.structure_size = sizeof(SW_RUNTIME_INFO);
runtime.structure_version = 1;

status = SwDiagnosticsGetRuntimeInformation(&runtime);
```

To write a diagnostics log message:

```c
static const SW_CHAR msg[] = { (SW_CHAR)'s', (SW_CHAR)'t', (SW_CHAR)'a', (SW_CHAR)'r', (SW_CHAR)'t' };
SwDiagnosticsLogWrite(SW_DIAGNOSTICS_SEVERITY_INFO, 8, msg, 5);
```

The `category` value is passed to the backend; applications should use the application diagnostics category expected by the Standway diagnostics contract (`8`, application category).

### System Information

System Information provides system identity and capability data.

```c
SW_SYSTEM_CAPABILITIES caps;
SW_STATUS status;

caps.structure_size = sizeof(SW_SYSTEM_CAPABILITIES);
caps.structure_version = 1;

status = SwSystemInformationGetCapabilities(&caps);
```

## 5. Shutdown and exit

A normal application should release its Standway runtime participation before exiting:

```c
SwCoreShutdown();
SwProcessExit();
```

If `SwProcessExit()` fails, the application should handle the failure according to its context. If it succeeds, control does not return.

## 6. Integration requirements

Public integration requirements that are confirmed by the public contract:

- Use a C compiler/toolchain capable of building Theia OS Ring 3 applications.
- Compile against the public Standway headers.
- Include `<standway.h>`.
- Link the application as a Theia OS application according to the project's application build flow.

Theia OS source, private build scripts, and internal integration mechanics are not part of this public repository. For application builds, use the official Theia OS build/project workflow for the target Theia OS version.

## Common rules

- Always check `SW_STATUS`.
- Pass valid pointers and sizes.
- Initialize versioned structures with `structure_size` and `structure_version`.
- Treat handles as opaque.
- Do not free memory you do not own.
- Do not assume a module is available without checking capabilities/availability when appropriate.
- Do not use undocumented fields or internal headers.
