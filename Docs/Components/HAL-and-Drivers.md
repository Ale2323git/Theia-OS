# HAL and Drivers

## Documented scope

The documented 0.18 scope covers the platform support required to boot and provide its user environment:

- keyboard input;
- clock access;
- firmware power-state information;
- text output support;
- interrupt and timing support;
- basic memory information from firmware.

There is no general third-party driver model in 0.18.

## Hardware access boundary

Ring 3 components, including Init and Mashel, do not access hardware directly. Text output, keyboard input, reboot, shutdown, and display operations are performed by privileged system code through defined interfaces.

This boundary is part of the public architecture. It is not an invitation to use private privileged interfaces from userland.

## Drivers Foundation: Baran (proposed) — 0.25

Drivers Foundation is planned for version 0.25.

This milestone will establish the architectural foundations for Theia OS device drivers, providing a structured basis for hardware-specific functionality and future device support.

The general third-party driver model is not implemented in 0.18. Its future design and capabilities remain subject to the development and validation of this milestone.

No implementation status or delivery date is claimed for Drivers Foundation.

## HAL Foundation: Mihriban (proposed) — 0.26

HAL Foundation is planned for version 0.26.

It will establish the Hardware Abstraction Layer foundations, providing an architectural boundary between hardware-specific implementation and the operating system's higher-level components.

Public documentation ties the general availability of Ring 1 and Ring 2 to HAL Foundation. The verified 0.18 user environment uses Ring 0 and Ring 3; Ring 1 and Ring 2 are not public userland facilities.

The completion of HAL Foundation will be an architectural milestone, not an automatic declaration that all hardware platforms or privilege levels are supported.

No implementation status or delivery date is claimed for HAL Foundation.

## Status

| Capability | Status |
| --- | --- |
| Basic keyboard, clock, power-state, and text output support | Implemented with limited hardware validation |
| USB, audio, networking, accelerated graphics | Not implemented |
| General third-party driver model | Not implemented in 0.18 |
| Drivers Foundation (0.25) | Planned |
| HAL Foundation (0.26) | Planned |
| General availability of Ring 1 and Ring 2 | Deferred until HAL Foundation |

## Related documentation

- [Kernel Architecture](../Architecture/Kernel-Architecture.md)
- [System Architecture](../Architecture/System-Architecture.md)
- [Boot Architecture](../Architecture/Boot-Architecture.md)
- [Roadmap](../Development/Roadmap.md)
- [Features](../Introduction/Features.md)

---

Theia OS is proprietary software. This document describes public HAL and driver status and does not disclose private implementation details.