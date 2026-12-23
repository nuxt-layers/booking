# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

Booking owns reservation intent, holds, native capacity arbitration, confirmation, amendment, cancellation, release, recurrence, waitlist and reservation evidence. It does not own resource identity/safety, attendance, admission, stock, commercial acceptance, payments, IAM or external provider credentials. Follow the Booking conceptual design and public contract and preserve BK-01–05, one authority per pool, atomic native allocation, scoped authorisation, expiry fencing and uncertain outcome reconciliation.

Implement the framework-independent core and optional Nuxt adapter separately. Register the owned settings, permissions, error/event definitions and native help and en-GB messages; supply one composition operation and a minimal independent consumer within the complete 50-line ceiling. The core requires scoped durable PostgreSQL and trusted Clock/IAM. Never use an in-memory operational substitute, direct cross-owner queries or private dependency exports. Respect the outstanding provider reconciliation register; no fabricated provider APIs or authority.

Before implementation, derive the assertion matrix, verification specification and real-provider acceptance evidence from CONTRACT.md and the development protocol. Preserve the documented error semantics, source-owned lifecycle, accessibility, privacy and recovery constraints. Keep implementation and contract changes consistent; do not claim G2–G4 evidence based on documentation. Update the storage register when storage is created. Apply the current toolchain catalogue and shared resource provisioning rules before introducing package configuration.
