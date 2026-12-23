# Standway

Standway is the official application programming interface (API) of Theia OS.

It is the public, application-facing layer above the Theia OS System API. Applications use Standway to access operating-system services through a stable C interface without depending on kernel internals, raw system-call interfaces, or private runtime structures.

## Status

- **Standway introduced in:** Theia OS 0.19 — Pequita (Standway Foundation)
- **Current Theia OS development context:** Theia OS 0.20 — Gina (Filesystem Foundation, in development)
- **Standway status:** Officially integrated
- **Standway maturity:** No longer experimental
- **Public functions:** 89
- **Modules:** 11
- **`SW_STATUS` values:** 15
- **Public API contract:** Frozen (existing public contract)
- **Validation:** Validated through the project's full validation matrix (recorded for the 0.19 Standway Foundation line)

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

## Relationship with Theia OS development

Standway is an independent application-facing API layer above the System API and system calls of Theia OS. Theia OS 0.18 established System API Foundation, 0.19 — Pequita established Standway Foundation, and 0.20 — Gina (Filesystem Foundation) is currently in development.

Gina's filesystem work does not change Standway's existing public contracts. Standway does not provide filesystem operations or Theia NTFS/Theia NTRD capabilities; any future expansion of available capabilities would require explicit public contract changes.

## Related Theia OS documentation

- [System API](../System-API/System-API.md)
- [System Interface overview](../ABI/Syscall-ABI.md)
- [Architecture Overview](../Architecture/Overview.md)
- [Features](../Introduction/Features.md)
- [Development Status](../Development/Development-Status.md)

---

Theia OS is proprietary software. This documentation describes the public Standway interface only and does not disclose private implementation details.
