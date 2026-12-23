# Standway API Reference

This document describes the public Standway API established in Theia OS 0.19 — Pequita and preserved in the current development line, Theia OS 0.20 — Gina.

It covers the public header, types, constants, structures, and the 89 public functions across 11 modules.

## Public header

Include the umbrella header:

```c
#include <standway.h>
```

`<standway.h>` exposes the 11 public module headers:

```c
#include "Standway/core.h"
#include "Standway/memory.h"
#include "Standway/console.h"
#include "Standway/input.h"
#include "Standway/process.h"
#include "Standway/handle.h"
#include "Standway/synchronization.h"
#include "Standway/ipc.h"
#include "Standway/time.h"
#include "Standway/diagnostics.h"
#include "Standway/system_information.h"
```

Applications should include only `<standway.h>`.

## Common public types

Declared in `Standway/core.h`.

| Type | Underlying type | Meaning |
| --- | --- | --- |
| `SW_BOOL` | `unsigned char` | Boolean value (`SW_FALSE`/`SW_TRUE`) |
| `SW_STATUS` | `unsigned int` | Operation result code |
| `SW_SIZE` | `unsigned int` | Size/count value |
| `SW_HANDLE` | `unsigned int` | Opaque handle |
| `SW_PROCESS_ID` | `unsigned int` | Process/application identifier |
| `SW_TIMEOUT` | `unsigned long long` (8-byte aligned) | Timeout/duration in nanoseconds |
| `SW_TIMESTAMP` | `unsigned long long` (8-byte aligned) | Monotonic timestamp |
| `SW_TIME_VALUE` | `unsigned long long` (8-byte aligned) | Time value in nanoseconds |
| `SW_CHAR` | `unsigned int` | UTF-32 code unit |
| `SW_INT64` | `long long` (8-byte aligned) | Signed 64-bit integer |
| `SW_UINT64` | `unsigned long long` (8-byte aligned) | Unsigned 64-bit integer |

## Boolean constants

```c
#define SW_FALSE 0
#define SW_TRUE  1
```

## Timeout constant

```c
#define SW_TIMEOUT_INFINITE 0xFFFFFFFFFFFFFFFFULL
```

`SW_TIMEOUT_INFINITE` is the infinite wait marker. `SwTimeSleep()` rejects this value.

## Status codes

`SW_STATUS` has 15 permanent values:

| Constant | Value |
| --- | ---: |
| `SW_STATUS_SUCCESS` | `0x00000000U` |
| `SW_STATUS_INVALID_PARAMETER` | `0x00000001U` |
| `SW_STATUS_INVALID_HANDLE` | `0x00000002U` |
| `SW_STATUS_ACCESS_DENIED` | `0x00000003U` |
| `SW_STATUS_NOT_FOUND` | `0x00000004U` |
| `SW_STATUS_ALREADY_EXISTS` | `0x00000005U` |
| `SW_STATUS_INSUFFICIENT_RESOURCES` | `0x00000006U` |
| `SW_STATUS_NOT_SUPPORTED` | `0x00000007U` |
| `SW_STATUS_NOT_AVAILABLE` | `0x00000008U` |
| `SW_STATUS_TIMEOUT` | `0x00000009U` |
| `SW_STATUS_BUFFER_TOO_SMALL` | `0x0000000AU` |
| `SW_STATUS_INVALID_STATE` | `0x0000000BU` |
| `SW_STATUS_BUSY` | `0x0000000CU` |
| `SW_STATUS_END_OF_DATA` | `0x0000000DU` |
| `SW_STATUS_INTERNAL_ERROR` | `0x0000000EU` |

## Capability bits

Used by `SW_CAPABILITIES.capability_mask`:

| Constant | Bit |
| --- | ---: |
| `SW_CAPABILITY_MEMORY_MANAGEMENT` | `0x00000001U` |
| `SW_CAPABILITY_CONSOLE` | `0x00000002U` |
| `SW_CAPABILITY_INPUT` | `0x00000004U` |
| `SW_CAPABILITY_PROCESS_INFORMATION` | `0x00000008U` |
| `SW_CAPABILITY_HANDLES` | `0x00000010U` |
| `SW_CAPABILITY_SYNCHRONIZATION` | `0x00000020U` |
| `SW_CAPABILITY_IPC` | `0x00000040U` |
| `SW_CAPABILITY_TIME` | `0x00000080U` |
| `SW_CAPABILITY_DIAGNOSTICS` | `0x00000100U` |
| `SW_CAPABILITY_SYSTEM_INFORMATION` | `0x00000200U` |

`reserved` in `SW_CAPABILITIES` is always zero.

## Module identifiers

```c
typedef enum SW_MODULE_ID {
    SW_MODULE_ID_INVALID = 0,
    SW_MODULE_ID_CORE = 1,
    SW_MODULE_ID_MEMORY = 2,
    SW_MODULE_ID_CONSOLE = 3,
    SW_MODULE_ID_INPUT = 4,
    SW_MODULE_ID_PROCESS = 5,
    SW_MODULE_ID_HANDLE = 6,
    SW_MODULE_ID_SYNCHRONIZATION = 7,
    SW_MODULE_ID_IPC = 8,
    SW_MODULE_ID_TIME = 9,
    SW_MODULE_ID_DIAGNOSTICS = 10,
    SW_MODULE_ID_SYSTEM_INFORMATION = 11
} SW_MODULE_ID;
```

## Runtime states

```c
typedef enum SW_RUNTIME_STATE {
    SW_RUNTIME_UNINITIALIZED = 0,
    SW_RUNTIME_INITIALIZING = 1,
    SW_RUNTIME_READY = 2,
    SW_RUNTIME_SHUTTING_DOWN = 3,
    SW_RUNTIME_STOPPED = 4
} SW_RUNTIME_STATE;
```

## Common structures

### `SW_VERSION`

```c
typedef struct SW_VERSION {
    SW_SIZE major;
    SW_SIZE minor;
    SW_SIZE patch;
    SW_SIZE build;
} SW_VERSION;
```

All fields are mandatory. The caller owns the structure.

### `SW_CAPABILITIES`

```c
typedef struct SW_CAPABILITIES {
    SW_SIZE structure_size;
    SW_SIZE structure_version;
    SW_SIZE capability_mask;
    SW_SIZE reserved;
} SW_CAPABILITIES;
```

- `structure_version` is 1.
- `capability_mask` uses `SW_CAPABILITY_*` bits.
- `reserved` is always zero.
- The caller owns the structure.

### `SW_RUNTIME_INFO`

```c
typedef struct SW_RUNTIME_INFO {
    SW_SIZE structure_size;
    SW_SIZE structure_version;
    SW_RUNTIME_STATE state;
    SW_SIZE module_count;
    SW_SIZE application_count;
    SW_STATUS last_error;
    SW_TIMESTAMP started_timestamp;
} SW_RUNTIME_INFO;
```

- `structure_version` is 1.
- `last_error` is the shared Core/Diagnostics last-error value.
- The caller owns the structure.

## Core module (`Standway/core.h`)

Runtime lifecycle, version, identity, capabilities, and module availability.

| Function | Signature |
| --- | --- |
| `SwCoreInitialize` | `SW_STATUS SwCoreInitialize(void);` |
| `SwCoreShutdown` | `SW_STATUS SwCoreShutdown(void);` |
| `SwCoreGetState` | `SW_STATUS SwCoreGetState(SW_RUNTIME_STATE *state);` |
| `SwCoreGetVersion` | `SW_STATUS SwCoreGetVersion(SW_VERSION *version);` |
| `SwCoreGetApplicationId` | `SW_STATUS SwCoreGetApplicationId(SW_PROCESS_ID *application_id);` |
| `SwCoreGetApplicationName` | `SW_STATUS SwCoreGetApplicationName(SW_CHAR *buffer, SW_SIZE capacity, SW_SIZE *required);` |
| `SwCoreGetLastError` | `SW_STATUS SwCoreGetLastError(SW_STATUS *error);` |
| `SwCoreClearLastError` | `SW_STATUS SwCoreClearLastError(void);` |
| `SwCoreGetCapabilities` | `SW_STATUS SwCoreGetCapabilities(SW_CAPABILITIES *capabilities);` |
| `SwCoreIsModuleAvailable` | `SW_STATUS SwCoreIsModuleAvailable(SW_MODULE_ID module, SW_BOOL *available);` |

Notes:

- `SwCoreGetApplicationName` uses the standard buffer pattern: if `buffer` is `0` and `capacity` is `0`, it can report the required size through `required`; if the buffer is too small, it returns `SW_STATUS_BUFFER_TOO_SMALL`.
- `SwCoreGetCapabilities` requires a valid structure header.
- `SwCoreIsModuleAvailable` reports module availability for a valid `SW_MODULE_ID`.

## Memory module (`Standway/memory.h`)

### `SW_MEMORY_INFO`

```c
typedef struct SW_MEMORY_INFO {
    SW_SIZE structure_size;
    SW_SIZE structure_version;
    SW_SIZE total_for_application;
    SW_SIZE available_for_application;
    SW_SIZE largest_free_block;
    SW_SIZE allocation_count;
    SW_SIZE maximum_alignment;
} SW_MEMORY_INFO;
```

- `structure_version` is 1.
- Values are byte counts/counts/alignments valid for the caller's context.
- The caller owns the structure.

### Functions

| Function | Signature |
| --- | --- |
| `SwMemoryAllocate` | `SW_STATUS SwMemoryAllocate(SW_SIZE size, SW_SIZE alignment, void **address);` |
| `SwMemoryFree` | `SW_STATUS SwMemoryFree(void *address);` |
| `SwMemoryGetInformation` | `SW_STATUS SwMemoryGetInformation(SW_MEMORY_INFO *information);` |
| `SwMemoryGetAvailable` | `SW_STATUS SwMemoryGetAvailable(SW_SIZE *available);` |
| `SwMemoryGetAllocationSize` | `SW_STATUS SwMemoryGetAllocationSize(const void *address, SW_SIZE *size);` |
| `SwMemoryReallocate` | `SW_STATUS SwMemoryReallocate(void *address, SW_SIZE new_size, void **new_address);` |

Notes:

- `alignment` is a byte alignment. Use `0` for default alignment.
- `address`/`new_address` receive the allocated address on success.
- `SwMemoryFree` frees memory previously allocated through the Standway memory contract.

## Console module (`Standway/console.h`)

### `SW_CONSOLE_COLOR`

```c
typedef enum SW_CONSOLE_COLOR {
    SW_CONSOLE_COLOR_BLACK = 0,
    SW_CONSOLE_COLOR_BLUE = 1,
    SW_CONSOLE_COLOR_GREEN = 2,
    SW_CONSOLE_COLOR_CYAN = 3,
    SW_CONSOLE_COLOR_RED = 4,
    SW_CONSOLE_COLOR_MAGENTA = 5,
    SW_CONSOLE_COLOR_BROWN = 6,
    SW_CONSOLE_COLOR_LIGHT_GRAY = 7,
    SW_CONSOLE_COLOR_DARK_GRAY = 8,
    SW_CONSOLE_COLOR_LIGHT_BLUE = 9,
    SW_CONSOLE_COLOR_LIGHT_GREEN = 10,
    SW_CONSOLE_COLOR_LIGHT_CYAN = 11,
    SW_CONSOLE_COLOR_LIGHT_RED = 12,
    SW_CONSOLE_COLOR_LIGHT_MAGENTA = 13,
    SW_CONSOLE_COLOR_YELLOW = 14,
    SW_CONSOLE_COLOR_WHITE = 15
} SW_CONSOLE_COLOR;
```

### `SW_CONSOLE_INFO`

```c
typedef struct SW_CONSOLE_INFO {
    SW_SIZE structure_size;
    SW_SIZE structure_version;
    SW_SIZE columns;
    SW_SIZE rows;
    SW_SIZE cursor_column;
    SW_SIZE cursor_row;
    SW_BOOL color_supported;
    SW_BOOL input_supported;
} SW_CONSOLE_INFO;
```

- `structure_version` is 1.
- Coordinates and dimensions are public; hardware addresses are not exposed.

### Functions

| Function | Signature |
| --- | --- |
| `SwConsoleWrite` | `SW_STATUS SwConsoleWrite(const SW_CHAR *text, SW_SIZE length);` |
| `SwConsoleWriteLine` | `SW_STATUS SwConsoleWriteLine(const SW_CHAR *text, SW_SIZE length);` |
| `SwConsoleRead` | `SW_STATUS SwConsoleRead(SW_CHAR *buffer, SW_SIZE capacity, SW_SIZE *read);` |
| `SwConsoleReadLine` | `SW_STATUS SwConsoleReadLine(SW_CHAR *buffer, SW_SIZE capacity, SW_SIZE *read);` |
| `SwConsoleClear` | `SW_STATUS SwConsoleClear(void);` |
| `SwConsoleSetTextColor` | `SW_STATUS SwConsoleSetTextColor(SW_CONSOLE_COLOR color);` |
| `SwConsoleSetBackgroundColor` | `SW_STATUS SwConsoleSetBackgroundColor(SW_CONSOLE_COLOR color);` |
| `SwConsoleGetInformation` | `SW_STATUS SwConsoleGetInformation(SW_CONSOLE_INFO *information);` |
| `SwConsoleWriteAt` | `SW_STATUS SwConsoleWriteAt(SW_SIZE row, SW_SIZE column, const SW_CHAR *text, SW_SIZE length);` |

Notes:

- Text is UTF-32 (`SW_CHAR`) with explicit length.
- `SwConsoleWriteAt` writes at a zero-based row/column and clips to the visible console area.

## Input module (`Standway/input.h`)

### `SW_KEY_CODE`

Key codes include `SW_KEY_CODE_UNKNOWN`, `A`-`Z`, `DIGIT_0`-`DIGIT_9`, `ENTER`, `ESCAPE`, `SPACE`, arrow keys, and `F1`-`F12`.

### `SW_KEY_STATE`

```c
typedef enum SW_KEY_STATE {
    SW_KEY_STATE_RELEASED = 0,
    SW_KEY_STATE_PRESSED = 1
} SW_KEY_STATE;
```

### `SW_INPUT_EVENT`

```c
typedef struct SW_INPUT_EVENT {
    SW_SIZE structure_size;
    SW_SIZE structure_version;
    SW_KEY_CODE key;
    SW_KEY_STATE state;
    SW_TIMESTAMP timestamp;
    SW_SIZE sequence;
} SW_INPUT_EVENT;
```

- `structure_version` is 1.
- `timestamp` is monotonic.
- `sequence` is context-local and increasing.

### `SW_INPUT_INFO`

```c
typedef struct SW_INPUT_INFO {
    SW_SIZE structure_size;
    SW_SIZE structure_version;
    SW_SIZE queue_capacity;
    SW_SIZE queued_events;
    SW_SIZE supported_key_count;
    SW_BOOL keyboard_available;
    SW_BOOL pointer_available;
} SW_INPUT_INFO;
```

### Functions

| Function | Signature |
| --- | --- |
| `SwInputGetEvent` | `SW_STATUS SwInputGetEvent(SW_INPUT_EVENT *event);` |
| `SwInputPollEvent` | `SW_STATUS SwInputPollEvent(SW_INPUT_EVENT *event, SW_BOOL *available);` |
| `SwInputWaitEvent` | `SW_STATUS SwInputWaitEvent(SW_INPUT_EVENT *event, SW_TIMEOUT timeout);` |
| `SwInputGetKeyState` | `SW_STATUS SwInputGetKeyState(SW_KEY_CODE key, SW_KEY_STATE *state);` |
| `SwInputIsKeyPressed` | `SW_STATUS SwInputIsKeyPressed(SW_KEY_CODE key, SW_BOOL *pressed);` |
| `SwInputGetInformation` | `SW_STATUS SwInputGetInformation(SW_INPUT_INFO *information);` |

## Process module (`Standway/process.h`)

### `SW_PROCESS_STATE`

```c
typedef enum SW_PROCESS_STATE {
    SW_PROCESS_STATE_UNKNOWN = 0,
    SW_PROCESS_STATE_CREATED = 1,
    SW_PROCESS_STATE_RUNNING = 2,
    SW_PROCESS_STATE_SUSPENDED = 3,
    SW_PROCESS_STATE_TERMINATED = 4
} SW_PROCESS_STATE;
```

### `SW_PROCESS_INFO`

```c
typedef struct SW_PROCESS_INFO {
    SW_SIZE structure_size;
    SW_SIZE structure_version;
    SW_PROCESS_ID process_id;
    SW_PROCESS_STATE state;
    SW_SIZE priority;
    SW_SIZE memory_used;
    SW_TIMESTAMP start_timestamp;
} SW_PROCESS_INFO;
```

### `SW_PROCESS_EXIT_STATUS`

```c
typedef struct SW_PROCESS_EXIT_STATUS {
    SW_SIZE structure_size;
    SW_SIZE structure_version;
    SW_PROCESS_ID process_id;
    SW_SIZE exit_code;
    SW_BOOL terminated;
} SW_PROCESS_EXIT_STATUS;
```

### Functions

| Function | Signature |
| --- | --- |
| `SwProcessGetCurrentId` | `SW_STATUS SwProcessGetCurrentId(SW_PROCESS_ID *process_id);` |
| `SwProcessGetInformation` | `SW_STATUS SwProcessGetInformation(SW_PROCESS_ID process_id, SW_PROCESS_INFO *information);` |
| `SwProcessGetState` | `SW_STATUS SwProcessGetState(SW_PROCESS_ID process_id, SW_PROCESS_STATE *state);` |
| `SwProcessGetCurrentInformation` | `SW_STATUS SwProcessGetCurrentInformation(SW_PROCESS_INFO *information);` |
| `SwProcessIsRunning` | `SW_STATUS SwProcessIsRunning(SW_PROCESS_ID process_id, SW_BOOL *running);` |
| `SwProcessGetExitStatus` | `SW_STATUS SwProcessGetExitStatus(SW_PROCESS_ID process_id, SW_PROCESS_EXIT_STATUS *exit_status);` |
| `SwProcessCreate` | `SW_STATUS SwProcessCreate(SW_SIZE entry_point, SW_SIZE argument, SW_SIZE stack_size, SW_PROCESS_ID *process_id);` |
| `SwProcessExit` | `SW_STATUS SwProcessExit(void);` |

Notes:

- `SwProcessCreate` creates a process with an entry point, opaque argument, and stack size. On success it returns the new process ID.
- `SwProcessExit()` requests normal termination of the calling process. It is safe after `SwCoreShutdown()`. On success it does not return.

## Handle module (`Standway/handle.h`)

### `SW_HANDLE_TYPE`

```c
typedef enum SW_HANDLE_TYPE {
    SW_HANDLE_TYPE_INVALID = 0,
    SW_HANDLE_TYPE_MEMORY = 1,
    SW_HANDLE_TYPE_CHANNEL = 2,
    SW_HANDLE_TYPE_MESSAGE = 3,
    SW_HANDLE_TYPE_EVENT = 4,
    SW_HANDLE_TYPE_MUTEX = 5,
    SW_HANDLE_TYPE_SEMAPHORE = 6,
    SW_HANDLE_TYPE_TIMER = 7,
    SW_HANDLE_TYPE_PROCESS = 8,
    SW_HANDLE_TYPE_UNKNOWN = 9
} SW_HANDLE_TYPE;
```

### `SW_HANDLE_INFO`

```c
typedef struct SW_HANDLE_INFO {
    SW_SIZE structure_size;
    SW_SIZE structure_version;
    SW_HANDLE handle;
    SW_HANDLE_TYPE type;
    SW_PROCESS_ID owner;
    SW_SIZE access_flags;
    SW_BOOL valid;
} SW_HANDLE_INFO;
```

### Functions

| Function | Signature |
| --- | --- |
| `SwHandleClose` | `SW_STATUS SwHandleClose(SW_HANDLE handle);` |
| `SwHandleDuplicate` | `SW_STATUS SwHandleDuplicate(SW_HANDLE source, SW_HANDLE *duplicate);` |
| `SwHandleIsValid` | `SW_STATUS SwHandleIsValid(SW_HANDLE handle, SW_BOOL *valid);` |
| `SwHandleGetInformation` | `SW_STATUS SwHandleGetInformation(SW_HANDLE handle, SW_HANDLE_INFO *information);` |
| `SwHandleGetType` | `SW_STATUS SwHandleGetType(SW_HANDLE handle, SW_HANDLE_TYPE *type);` |

## Synchronization module (`Standway/synchronization.h`)

| Function | Signature |
| --- | --- |
| `SwSynchronizationCreateEvent` | `SW_STATUS SwSynchronizationCreateEvent(SW_BOOL manual_reset, SW_BOOL initial_state, SW_HANDLE *event);` |
| `SwSynchronizationSetEvent` | `SW_STATUS SwSynchronizationSetEvent(SW_HANDLE event);` |
| `SwSynchronizationResetEvent` | `SW_STATUS SwSynchronizationResetEvent(SW_HANDLE event);` |
| `SwSynchronizationWaitEvent` | `SW_STATUS SwSynchronizationWaitEvent(SW_HANDLE event, SW_TIMEOUT timeout);` |
| `SwSynchronizationCreateMutex` | `SW_STATUS SwSynchronizationCreateMutex(SW_BOOL initially_owned, SW_HANDLE *mutex);` |
| `SwSynchronizationAcquireMutex` | `SW_STATUS SwSynchronizationAcquireMutex(SW_HANDLE mutex, SW_TIMEOUT timeout);` |
| `SwSynchronizationReleaseMutex` | `SW_STATUS SwSynchronizationReleaseMutex(SW_HANDLE mutex);` |
| `SwSynchronizationCreateSemaphore` | `SW_STATUS SwSynchronizationCreateSemaphore(SW_SIZE initial_count, SW_SIZE maximum_count, SW_HANDLE *semaphore);` |
| `SwSynchronizationReleaseSemaphore` | `SW_STATUS SwSynchronizationReleaseSemaphore(SW_HANDLE semaphore, SW_SIZE release_count);` |
| `SwSynchronizationWaitSemaphore` | `SW_STATUS SwSynchronizationWaitSemaphore(SW_HANDLE semaphore, SW_TIMEOUT timeout);` |

## IPC module (`Standway/ipc.h`)

### `SW_MESSAGE_INFO`

```c
typedef struct SW_MESSAGE_INFO {
    SW_SIZE structure_size;
    SW_SIZE structure_version;
    SW_PROCESS_ID sender_process_id;
    SW_SIZE payload_size;
    SW_TIMESTAMP received_timestamp;
    SW_SIZE transferred_count;
    SW_SIZE handle_capacity;
    SW_SIZE handles_required;
    SW_HANDLE handles[16];
} SW_MESSAGE_INFO;
```

- `structure_version` is 1.
- `handle_capacity` is 16.
- `transferred_count` and `handles_required` are at most 16.

### `SW_CHANNEL_INFO`

```c
typedef struct SW_CHANNEL_INFO {
    SW_SIZE structure_size;
    SW_SIZE structure_version;
    SW_HANDLE channel;
    SW_SIZE queued_messages;
    SW_SIZE maximum_message_size;
    SW_SIZE pending_handle_count;
    SW_BOOL connected;
} SW_CHANNEL_INFO;
```

### Functions

| Function | Signature |
| --- | --- |
| `SwIPCCreateChannel` | `SW_STATUS SwIPCCreateChannel(const SW_CHAR *name, SW_SIZE name_length, SW_HANDLE *channel);` |
| `SwIPCConnectChannel` | `SW_STATUS SwIPCConnectChannel(const SW_CHAR *name, SW_SIZE name_length, SW_HANDLE *channel);` |
| `SwIPCDisconnectChannel` | `SW_STATUS SwIPCDisconnectChannel(SW_HANDLE channel);` |
| `SwIPCSendMessage` | `SW_STATUS SwIPCSendMessage(SW_HANDLE channel, const void *buffer, SW_SIZE size);` |
| `SwIPCReceiveMessage` | `SW_STATUS SwIPCReceiveMessage(SW_HANDLE channel, void *buffer, SW_SIZE capacity, SW_SIZE *received, SW_TIMEOUT timeout, SW_HANDLE *message);` |
| `SwIPCGetMessageInformation` | `SW_STATUS SwIPCGetMessageInformation(SW_HANDLE message, SW_MESSAGE_INFO *information);` |
| `SwIPCTransferHandle` | `SW_STATUS SwIPCTransferHandle(SW_HANDLE channel, SW_HANDLE source);` |
| `SwIPCGetChannelInformation` | `SW_STATUS SwIPCGetChannelInformation(SW_HANDLE channel, SW_CHANNEL_INFO *information);` |
| `SwIPCClaimChannel` | `SW_STATUS SwIPCClaimChannel(SW_PROCESS_ID target_process_id, SW_TIMEOUT timeout, SW_HANDLE *channel);` |
| `SwIPCCallChannel` | `SW_STATUS SwIPCCallChannel(SW_HANDLE channel, const void *send_buffer, SW_SIZE send_size, void *reply_buffer, SW_SIZE reply_capacity, SW_TIMEOUT timeout, SW_PROCESS_ID *sender, SW_TIMESTAMP *received_timestamp, SW_SIZE *reply_received);` |

Notes:

- `SwIPCReceiveMessage` consumes the message only after the payload fits. On success it returns a receiver-owned message handle.
- `SwIPCTransferHandle` duplicates capability without destroying the sender's reference.
- `SwIPCClaimChannel` claims a directed port reservation for the current target process.
- `SwIPCCallChannel` performs a synchronous request/reply call.

## Time module (`Standway/time.h`)

### `SW_SYSTEM_TIME`

```c
typedef struct SW_SYSTEM_TIME {
    SW_INT64 seconds_since_epoch;
    SW_SIZE nanosecond;
} SW_SYSTEM_TIME;
```

`nanosecond` is in the 0..999999999 range.

### `SW_TIMER_INFO`

```c
typedef struct SW_TIMER_INFO {
    SW_SIZE structure_size;
    SW_SIZE structure_version;
    SW_HANDLE timer;
    SW_TIMEOUT duration;
    SW_TIMESTAMP start_timestamp;
    SW_BOOL periodic;
    SW_BOOL active;
    SW_SIZE trigger_count;
} SW_TIMER_INFO;
```

### Functions

| Function | Signature |
| --- | --- |
| `SwTimeGetCurrent` | `SW_STATUS SwTimeGetCurrent(SW_SYSTEM_TIME *time);` |
| `SwTimeGetSystemUptime` | `SW_STATUS SwTimeGetSystemUptime(SW_TIME_VALUE *uptime);` |
| `SwTimeGetTimestamp` | `SW_STATUS SwTimeGetTimestamp(SW_TIMESTAMP *timestamp);` |
| `SwTimeGetFrequency` | `SW_STATUS SwTimeGetFrequency(SW_SIZE *frequency);` |
| `SwTimeSleep` | `SW_STATUS SwTimeSleep(SW_TIMEOUT duration);` |
| `SwTimeCreateTimer` | `SW_STATUS SwTimeCreateTimer(SW_HANDLE *timer);` |
| `SwTimeStartTimer` | `SW_STATUS SwTimeStartTimer(SW_HANDLE timer, SW_TIMEOUT duration, SW_BOOL periodic);` |
| `SwTimeStopTimer` | `SW_STATUS SwTimeStopTimer(SW_HANDLE timer);` |
| `SwTimeGetTimerInformation` | `SW_STATUS SwTimeGetTimerInformation(SW_HANDLE timer, SW_TIMER_INFO *information);` |

Notes:

- `SW_TIMEOUT` and `SW_TIME_VALUE` are nanosecond durations.
- `SW_TIMESTAMP` is a monotonic tick counter, not a calendar date.
- `SW_SYSTEM_TIME` is wall-clock time and may be corrected.
- `SwTimeSleep()` rejects `SW_TIMEOUT_INFINITE`.

## Diagnostics module (`Standway/diagnostics.h`)

### `SW_DIAGNOSTICS_SEVERITY`

```c
typedef enum SW_DIAGNOSTICS_SEVERITY {
    SW_DIAGNOSTICS_SEVERITY_TRACE = 0,
    SW_DIAGNOSTICS_SEVERITY_DEBUG = 1,
    SW_DIAGNOSTICS_SEVERITY_INFO = 2,
    SW_DIAGNOSTICS_SEVERITY_WARNING = 3,
    SW_DIAGNOSTICS_SEVERITY_ERROR = 4,
    SW_DIAGNOSTICS_SEVERITY_CRITICAL = 5,
    SW_DIAGNOSTICS_SEVERITY_MAX = 5
} SW_DIAGNOSTICS_SEVERITY;
```

### `SW_ERROR_INFO`

```c
typedef struct SW_ERROR_INFO {
    SW_SIZE structure_size;
    SW_SIZE structure_version;
    SW_STATUS error;
    SW_MODULE_ID module;
    SW_SIZE code;
} SW_ERROR_INFO;
```

### `SW_MODULE_INFO`

```c
typedef struct SW_MODULE_INFO {
    SW_SIZE structure_size;
    SW_SIZE structure_version;
    SW_MODULE_ID module;
    SW_VERSION version;
    SW_BOOL available;
    SW_BOOL required;
} SW_MODULE_INFO;
```

### `SW_APPLICATION_DIAGNOSTICS`

```c
typedef struct SW_APPLICATION_DIAGNOSTICS {
    SW_SIZE structure_size;
    SW_SIZE structure_version;
    SW_PROCESS_ID application_id;
    SW_SIZE allocation_count;
    SW_SIZE open_handle_count;
    SW_STATUS last_error;
    SW_TIMESTAMP started_timestamp;
} SW_APPLICATION_DIAGNOSTICS;
```

### Functions

| Function | Signature |
| --- | --- |
| `SwDiagnosticsGetLastError` | `SW_STATUS SwDiagnosticsGetLastError(SW_STATUS *error);` |
| `SwDiagnosticsClearLastError` | `SW_STATUS SwDiagnosticsClearLastError(void);` |
| `SwDiagnosticsGetErrorInformation` | `SW_STATUS SwDiagnosticsGetErrorInformation(SW_STATUS error, SW_ERROR_INFO *information);` |
| `SwDiagnosticsGetRuntimeInformation` | `SW_STATUS SwDiagnosticsGetRuntimeInformation(SW_RUNTIME_INFO *information);` |
| `SwDiagnosticsGetModuleInformation` | `SW_STATUS SwDiagnosticsGetModuleInformation(SW_MODULE_ID module, SW_MODULE_INFO *information);` |
| `SwDiagnosticsGetApplicationInformation` | `SW_STATUS SwDiagnosticsGetApplicationInformation(SW_APPLICATION_DIAGNOSTICS *information);` |
| `SwDiagnosticsLogWrite` | `SW_STATUS SwDiagnosticsLogWrite(SW_DIAGNOSTICS_SEVERITY severity, SW_SIZE category, const SW_CHAR *message, SW_SIZE length);` |

## System Information module (`Standway/system_information.h`)

### `SW_ARCHITECTURE`

```c
typedef enum SW_ARCHITECTURE {
    SW_ARCHITECTURE_UNKNOWN = 0,
    SW_ARCHITECTURE_X86_32 = 1,
    SW_ARCHITECTURE_X86_64 = 2,
    SW_ARCHITECTURE_ARM32 = 3,
    SW_ARCHITECTURE_ARM64 = 4,
    SW_ARCHITECTURE_RISC_V32 = 5,
    SW_ARCHITECTURE_RISC_V64 = 6
} SW_ARCHITECTURE;
```

### `SW_FEATURE_ID`

```c
typedef enum SW_FEATURE_ID {
    SW_FEATURE_ID_UNKNOWN = 0,
    SW_FEATURE_ID_MEMORY = 1,
    SW_FEATURE_ID_CONSOLE = 2,
    SW_FEATURE_ID_INPUT = 3,
    SW_FEATURE_ID_PROCESS = 4,
    SW_FEATURE_ID_HANDLES = 5,
    SW_FEATURE_ID_SYNCHRONIZATION = 6,
    SW_FEATURE_ID_IPC = 7,
    SW_FEATURE_ID_TIME = 8,
    SW_FEATURE_ID_DIAGNOSTICS = 9,
    SW_FEATURE_ID_SYSTEM_INFORMATION = 10
} SW_FEATURE_ID;
```

### Structures

`SW_SYSTEM_CAPABILITIES`, `SW_SYSTEM_MEMORY_INFO`, `SW_PROCESSOR_INFO`, and `SW_BOOT_INFO` are versioned structures owned by the caller. Initialize `structure_size` and `structure_version` before passing them.

`SW_SYSTEM_CAPABILITIES` fields include `memory`, `console`, `input`, `process`, `ipc`, `time`, `diagnostics`, `maximum_processes`, `maximum_handles`, and `architecture`.

`SW_SYSTEM_MEMORY_INFO` reports system memory values in bytes (`total_physical`, `available_physical`, `total_virtual`, `available_virtual`, `largest_free_block`, `page_size`).

`SW_PROCESSOR_INFO` reports architecture, logical processor count, word size, cache line size, and a public feature mask.

`SW_BOOT_INFO` reports `monotonic_origin`, `wall_clock_at_boot`, and `boot_flags`.

### Functions

| Function | Signature |
| --- | --- |
| `SwSystemInformationGetVersion` | `SW_STATUS SwSystemInformationGetVersion(SW_VERSION *version);` |
| `SwSystemInformationGetName` | `SW_STATUS SwSystemInformationGetName(SW_CHAR *buffer, SW_SIZE capacity, SW_SIZE *required);` |
| `SwSystemInformationGetArchitecture` | `SW_STATUS SwSystemInformationGetArchitecture(SW_ARCHITECTURE *architecture);` |
| `SwSystemInformationGetCapabilities` | `SW_STATUS SwSystemInformationGetCapabilities(SW_SYSTEM_CAPABILITIES *capabilities);` |
| `SwSystemInformationGetMemoryInformation` | `SW_STATUS SwSystemInformationGetMemoryInformation(SW_SYSTEM_MEMORY_INFO *information);` |
| `SwSystemInformationGetProcessorInformation` | `SW_STATUS SwSystemInformationGetProcessorInformation(SW_PROCESSOR_INFO *information);` |
| `SwSystemInformationGetBootInformation` | `SW_STATUS SwSystemInformationGetBootInformation(SW_BOOT_INFO *information);` |
| `SwSystemInformationGetFeatureAvailability` | `SW_STATUS SwSystemInformationGetFeatureAvailability(SW_FEATURE_ID feature, SW_BOOL *available);` |
| `SwSystemInformationGetMemoryRegionCount` | `SW_STATUS SwSystemInformationGetMemoryRegionCount(SW_SIZE *count);` |

Notes:

- `SwSystemInformationGetName` uses the standard buffer/required-size pattern.
- `SwSystemInformationGetProcessorInformation` may return `SW_STATUS_NOT_SUPPORTED` on platforms where the backend does not expose processor information.
- `SwSystemInformationGetMemoryRegionCount` reports the count of published memory regions; it does not expose raw firmware map entries.

## Usage rules

- Include only `<standway.h>`.
- Check every `SW_STATUS`.
- Initialize versioned structure headers before calls.
- Treat `SW_HANDLE` as opaque.
- Do not pass invalid pointers or undersized buffers.
- Use `SwProcessExit()` for normal termination of the calling process.
- Do not call System API, syscalls, or kernel internals directly.
