# Standway

Standway is the official application programming interface (API) of Theia OS.

It is the public, application-facing layer above the Theia OS System API. Applications use Standway to access operating-system services through a stable C interface without depending on kernel internals, raw system-call interfaces, or private runtime structures.

## Status

- **Product:** Theia OS 0.19 — Pequita
- **Theia OS status:** Latest Stable Release
- **Standway status:** Officially integrated
- **Standway maturity:** No longer experimental
- **Public functions:** 89
- **Modules:** 11
- **`SW_STATUS` values:** 15
- **Public API contract:** Frozen
- **Validation:** Validated through the project's full validation matrix

## Documentation

| Document | Purpose |
| --- | --- |
| [Overview](Overview.md) | What Standway is, its role, and architectural boundaries |
| [Getting Started](Getting-Started.md) | How to include Standway, initialize it, and write an application |
| [API Reference](API-Reference.md) | Public types, constants, structures, and function signatures by module |
| [Examples](Examples.md) | Practical application examples using the real public API |

## Public boundary

Standway is the boundary applications should use.

Applications should:

- include `<standway.h>`;
- call `Sw*` functions;
- use `SW_*` types, constants, and structures;
- check `SW_STATUS` results;
- initialize and shut down the runtime through the Core module.

Applications should not:

- call system calls directly;
- include System API, kernel, or Standway internal headers;
- depend on kernel data structures, scheduler internals, or handle internals;
- assume private behavior not described by the public contract.

## Related Theia OS documentation

- [System API](../System-API/System-API.md)
- [System Interface overview](../ABI/Syscall-ABI.md)
- [Architecture Overview](../Architecture/Overview.md)
- [Features](../Introduction/Features.md)

---

Theia OS is proprietary software. This documentation describes the public Standway interface only and does not disclose private implementation details.
