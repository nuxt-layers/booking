# Booking

Booking is an independently consumable Nuxt Layers domain capability for time-specific reservations against finite resources, such as appointments, rooms, services, equipment and event sessions. It owns availability, holds, confirmation, amendments, cancellation, recurrence, waiting lists and reservation history, preventing overbooking and protecting existing commitments.

The framework-independent service exposes typed queries and commands, events, reporting and export. Optional Nuxt HTTP and graphical presentation supports customer discovery and self-service, resource and rule management, and operational reconciliation. Host applications compose Booking through its public contract; they do not implement reservation rules.

This repository contains the target contract and declarations only, without implementation or release.

## Integration

Consult [CONTRACT.md](CONTRACT.md) for the target package entry points, composition operation, types, API catalogue, permissions and mode-specific dependencies. Native operation requires scoped PostgreSQL, qualified Clock, IAM Integration, Configuration, UUID Generator, Error Normalisation, Audit, Logging and Message Queue. Optional features require their designated source owners; presentation requires the shared UI and theme.

## Repository documents

- [Contract](CONTRACT.md) — authoritative public integration surface and acceptance requirements.
- [Capability declaration](capability.json) and [infrastructure requirements](infrastructure-requirements.json) — composition metadata.
- [Toolchain](toolchain.json) — development baseline.
- [Resources](RESOURCES.md) — governing architecture, design and shared resources.
- [Contributing](CONTRIBUTING.md) and [agent instructions](AGENTS.md) — working requirements.
- [Changelog](CHANGELOG.md) — recorded changes.
