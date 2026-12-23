# Standway Examples

These examples use the real public Standway API established in Theia OS 0.19 — Pequita and preserved in the current development line, Theia OS 0.20 — Gina.

They are written for clarity. In a full application, check every returned `SW_STATUS` and handle failures appropriately.

## 1. Minimal application

```c
#include <standway.h>

static SW_SIZE sw_strlen(const SW_CHAR *text)
{
    SW_SIZE length = 0;

    while (text[length] != 0) {
        length++;
    }

    return length;
}

static void write_text(const SW_CHAR *text)
{
    (void)SwConsoleWriteLine(text, sw_strlen(text));
}

void SwMain(void)
{
    static const SW_CHAR hello[] = {
        (SW_CHAR)'H', (SW_CHAR)'e', (SW_CHAR)'l', (SW_CHAR)'l', (SW_CHAR)'o',
        (SW_CHAR)' ', (SW_CHAR)'f', (SW_CHAR)'r', (SW_CHAR)'o', (SW_CHAR)'m',
        (SW_CHAR)' ', (SW_CHAR)'S', (SW_CHAR)'t', (SW_CHAR)'a', (SW_CHAR)'n',
        (SW_CHAR)'d', (SW_CHAR)'w', (SW_CHAR)'a', (SW_CHAR)'y', (SW_CHAR)'!',
        0
    };

    if (SwCoreInitialize() != SW_STATUS_SUCCESS) {
        (void)SwProcessExit();
        return;
    }

    write_text(hello);

    (void)SwCoreShutdown();
    (void)SwProcessExit();
}
```

## 2. Runtime and application information

```c
#include <standway.h>

void ShowRuntimeInfo(void)
{
    SW_STATUS status;
    SW_VERSION version;
    SW_PROCESS_ID app_id = 0;
    SW_RUNTIME_STATE state = SW_RUNTIME_UNINITIALIZED;
    SW_CAPABILITIES caps;

    status = SwCoreGetVersion(&version);
    if (status != SW_STATUS_SUCCESS) {
        return;
    }

    status = SwCoreGetApplicationId(&app_id);
    if (status != SW_STATUS_SUCCESS) {
        return;
    }

    status = SwCoreGetState(&state);
    if (status != SW_STATUS_SUCCESS) {
        return;
    }

    caps.structure_size = sizeof(SW_CAPABILITIES);
    caps.structure_version = 1;
    caps.capability_mask = 0;
    caps.reserved = 0;

    status = SwCoreGetCapabilities(&caps);
    if (status != SW_STATUS_SUCCESS) {
        return;
    }

    /* Use version, app_id, state, and caps.capability_mask as needed. */
    (void)version;
    (void)app_id;
    (void)state;
    (void)caps;
}
```

## 3. Memory allocation

```c
#include <standway.h>

SW_STATUS AllocateBuffer(void)
{
    SW_STATUS status;
    void *buffer = 0;
    SW_SIZE size = 0;

    status = SwMemoryAllocate(256, 0, &buffer);
    if (status != SW_STATUS_SUCCESS) {
        return status;
    }

    status = SwMemoryGetAllocationSize(buffer, &size);
    if (status != SW_STATUS_SUCCESS) {
        (void)SwMemoryFree(buffer);
        return status;
    }

    /* Use buffer... */
    (void)size;

    return SwMemoryFree(buffer);
}
```

## 4. Console output and color

```c
#include <standway.h>

SW_STATUS PrintColoredLine(void)
{
    static const SW_CHAR text[] = {
        (SW_CHAR)'S', (SW_CHAR)'t', (SW_CHAR)'a', (SW_CHAR)'n', (SW_CHAR)'d',
        (SW_CHAR)'w', (SW_CHAR)'a', (SW_CHAR)'y', 0
    };
    SW_STATUS status;

    status = SwConsoleSetTextColor(SW_CONSOLE_COLOR_LIGHT_GREEN);
    if (status != SW_STATUS_SUCCESS) {
        return status;
    }

    status = SwConsoleWriteLine(text, 8);
    if (status != SW_STATUS_SUCCESS) {
        return status;
    }

    return SwConsoleSetTextColor(SW_CONSOLE_COLOR_LIGHT_GRAY);
}
```

## 5. Polling input

```c
#include <standway.h>

SW_STATUS WaitForEnter(void)
{
    SW_INPUT_EVENT event;
    SW_BOOL available = SW_FALSE;
    SW_STATUS status;

    event.structure_size = sizeof(SW_INPUT_EVENT);
    event.structure_version = 1;
    event.key = SW_KEY_CODE_UNKNOWN;
    event.state = SW_KEY_STATE_RELEASED;
    event.timestamp = 0;
    event.sequence = 0;

    for (;;) {
        status = SwInputPollEvent(&event, &available);
        if (status != SW_STATUS_SUCCESS) {
            return status;
        }

        if (available == SW_TRUE &&
            event.key == SW_KEY_CODE_ENTER &&
            event.state == SW_KEY_STATE_PRESSED) {
            return SW_STATUS_SUCCESS;
        }
    }
}
```

## 6. Synchronization with an event

```c
#include <standway.h>

SW_STATUS EventExample(void)
{
    SW_HANDLE event = 0;
    SW_STATUS status;

    status = SwSynchronizationCreateEvent(SW_FALSE, SW_FALSE, &event);
    if (status != SW_STATUS_SUCCESS) {
        return status;
    }

    status = SwSynchronizationSetEvent(event);
    if (status != SW_STATUS_SUCCESS) {
        (void)SwHandleClose(event);
        return status;
    }

    status = SwSynchronizationWaitEvent(event, 10000000ULL); /* 10 ms */
    (void)SwHandleClose(event);
    return status;
}
```

## 7. IPC channel creation

```c
#include <standway.h>

SW_STATUS CreateDemoChannel(SW_HANDLE *channel_out)
{
    static const SW_CHAR name[] = {
        (SW_CHAR)'d', (SW_CHAR)'e', (SW_CHAR)'m', (SW_CHAR)'o', 0
    };

    if (channel_out == 0) {
        return SW_STATUS_INVALID_PARAMETER;
    }

    *channel_out = 0;
    return SwIPCCreateChannel(name, 4, channel_out);
}
```

## 8. System information

```c
#include <standway.h>

SW_STATUS ReadSystemInfo(void)
{
    SW_SYSTEM_CAPABILITIES caps;
    SW_SYSTEM_MEMORY_INFO mem;
    SW_STATUS status;

    caps.structure_size = sizeof(SW_SYSTEM_CAPABILITIES);
    caps.structure_version = 1;

    status = SwSystemInformationGetCapabilities(&caps);
    if (status != SW_STATUS_SUCCESS) {
        return status;
    }

    mem.structure_size = sizeof(SW_SYSTEM_MEMORY_INFO);
    mem.structure_version = 1;

    status = SwSystemInformationGetMemoryInformation(&mem);
    if (status != SW_STATUS_SUCCESS) {
        return status;
    }

    /* Use caps and mem as needed. */
    (void)caps;
    (void)mem;
    return SW_STATUS_SUCCESS;
}
```

## 9. Diagnostics

```c
#include <standway.h>

SW_STATUS LogStartup(void)
{
    static const SW_CHAR msg[] = {
        (SW_CHAR)'A', (SW_CHAR)'p', (SW_CHAR)'p', (SW_CHAR)' ',
        (SW_CHAR)'s', (SW_CHAR)'t', (SW_CHAR)'a', (SW_CHAR)'r', (SW_CHAR)'t',
        0
    };

    return SwDiagnosticsLogWrite(
        SW_DIAGNOSTICS_SEVERITY_INFO,
        8,
        msg,
        9
    );
}
```

## 10. Complete example

This example initializes Standway, checks a capability, writes to the console, logs a message, reads system uptime, shuts down, and exits.

```c
#include <standway.h>

static SW_SIZE cstr_len(const SW_CHAR *text)
{
    SW_SIZE len = 0;
    while (text[len] != 0) {
        len++;
    }
    return len;
}

static void print_line(const SW_CHAR *text)
{
    (void)SwConsoleWriteLine(text, cstr_len(text));
}

void SwMain(void)
{
    static const SW_CHAR title[] = {
        (SW_CHAR)'T', (SW_CHAR)'h', (SW_CHAR)'e', (SW_CHAR)'i', (SW_CHAR)'a',
        (SW_CHAR)' ', (SW_CHAR)'S', (SW_CHAR)'t', (SW_CHAR)'a', (SW_CHAR)'n',
        (SW_CHAR)'d', (SW_CHAR)'w', (SW_CHAR)'a', (SW_CHAR)'y', (SW_CHAR)' ',
        (SW_CHAR)'a', (SW_CHAR)'p', (SW_CHAR)'p', 0
    };
    static const SW_CHAR ok[] = {
        (SW_CHAR)'C', (SW_CHAR)'o', (SW_CHAR)'n', (SW_CHAR)'s', (SW_CHAR)'o',
        (SW_CHAR)'l', (SW_CHAR)'e', (SW_CHAR)' ', (SW_CHAR)'a', (SW_CHAR)'v',
        (SW_CHAR)'a', (SW_CHAR)'i', (SW_CHAR)'l', (SW_CHAR)'a', (SW_CHAR)'b',
        (SW_CHAR)'l', (SW_CHAR)'e', 0
    };
    static const SW_CHAR bye[] = {
        (SW_CHAR)'E', (SW_CHAR)'x', (SW_CHAR)'i', (SW_CHAR)'t', (SW_CHAR)'i',
        (SW_CHAR)'n', (SW_CHAR)'g', 0
    };

    SW_STATUS status;
    SW_CAPABILITIES caps;
    SW_TIME_VALUE uptime = 0;

    status = SwCoreInitialize();
    if (status != SW_STATUS_SUCCESS) {
        (void)SwProcessExit();
        return;
    }

    caps.structure_size = sizeof(SW_CAPABILITIES);
    caps.structure_version = 1;
    caps.capability_mask = 0;
    caps.reserved = 0;

    status = SwCoreGetCapabilities(&caps);
    if (status == SW_STATUS_SUCCESS) {
        print_line(title);

        if ((caps.capability_mask & SW_CAPABILITY_CONSOLE) != 0) {
            print_line(ok);
        }

        (void)SwTimeGetSystemUptime(&uptime);
        (void)uptime;

        (void)SwDiagnosticsLogWrite(
            SW_DIAGNOSTICS_SEVERITY_INFO,
            8,
            title,
            cstr_len(title)
        );
    }

    print_line(bye);

    (void)SwCoreShutdown();
    (void)SwProcessExit();
}
```

## Notes

- These examples use public Standway APIs only.
- They do not call System API or syscalls directly.
- Real applications should handle every status code and avoid ignoring failures.
- `SwConsoleWriteAt`, `SwIPCClaimChannel`, and `SwIPCCallChannel` are also public and can be used when appropriate for the application's role and context.
