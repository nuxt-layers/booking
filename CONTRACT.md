# Booking public contract

| Item | Definition |
|---|---|
| Artefact | Booking — domain capability, service subtype, framework-independent TypeScript core with optional Nuxt adapter and presentation |
| Package | `@nuxt-layers/booking` |
| Contract | Booking **1.0.0-target**, compatibility identifier 1.0.0 |
| Status | Target contract and declarations only. No implementation, package release, runtime exports, tests or independent conformance verification exist. Not an accepted operational dependency. |

Booking owns time-specific finite-capacity reservations, from advisory availability through holds, confirmation, change and release. It provides one typed service and optional HTTP and graphical surfaces. It does not own underlying resources, payments, admission or attendance. The numbered design-clause labels retained below (1–7) identify the applicable conceptual design provisions reproduced as consumer-observable obligations; references to §2–§6 within those provisions refer to the correspondingly labelled clauses in this document.

### Responsibility boundary (design §1)

Booking is an independently consumable domain capability with a framework-independent core, protected service interfaces and separable Nuxt presentation. Apply BK-01–BK-05 and the governing standards and ADRs identified in RESOURCES.md.

- **BK-01:** Booking owns reservable offerings, booking rules, offered capacity pools and their booking-side supply, reservation intent, holds, allocation, confirmation, amendments, cancellation, release, recurrence, waitlist offers and reservation history. It arbitrates capacity only where designated its sole authority.
- **BK-02:** Native Booking is the default capacity authority; optional external authority is selected per pool through Integrations. A successful submission or stale external observation never confirms capacity.
- **BK-03:** Native free/manual bookings, availability, temporary holds, confirmation, changes, expiry, release and recovery are essential. Recurrence, waitlists, service-specific outcome evidence and external authority are configurable features. A reservation is not delivery, admission, attendance, payment or commercial acceptance.
- **BK-04:** Registered, accountless and delegated parties are supported; requester, beneficiary and responsible party are distinct roles. Guest access requires IAM-established scoped authority.
- **BK-05:** An authorised tenant can enable or disable provisioned functionality and configure resource categories, time windows, rules, channels, features and presentation within governing limits. Enablement grants no access.

Typical consumers include customers booking appointments, rooms, equipment or services; event and facility staff; course and enrolment systems; checkout, order and billing; tenant administrators and delegated support operators. A single offering can reserve one exclusive resource, seats or units of a shared capacity pool, a session, or a bounded bundle of resources. Hosts choose capabilities, binding, navigation and application policy; they do not implement booking arbitration or lifecycle.

| Responsibility outside the artefact | Owner |
|---|---|
| Asset identity, safety, suitability, maintenance, custody; facility and location facts | Asset, Facility, Location or originating resource owner |
| Event programme, teaching schedule, admission, actual stock and stock reservations | Events, Course, Enrolment, Inventory respectively |
| Participant invitations, RSVP, generic attendance and presence verification | Attendance; Time Attendance owns working-hours evidence |
| Identity, credentials, access decision, group membership and personal profile | IAM suite |
| Governed terms and procedures, entitlement and scheme benefit decisions, jurisdiction and privacy constraints | Policy, process/workflow, Subscription, Membership, Legal Compliance, Privacy respectively, as applicable |
| Prices, commercial acceptance, charges, invoices, payment/refund and ledger | Pricing, Order/Checkout, Billing, Invoice, Payment Gateway, Accounting |
| Provider authentication and transport; time interpretation; durable execution | Integrations; Clock; Scheduler/Workflow |
| Notification delivery, review redemption, cross-domain discovery/reporting, diagnostic and evidence custody | Notifications, Reviews, Search/Reporting, Logging/Audit |

A Booking-native resource may be an abstract reservable pool; where a resource already has an authoritative domain owner, Booking references that owner's identity rather than creating a competing resource master. No stock counter, educational admission counter, participant register, payment ledger or generic calendar/workflow engine is owned by Booking. Inventory, Course or Enrolment may be designated a separate non-overlapping authority for their own finite supply; never promise the same places twice.

## Install

Following acceptance, declare `"@nuxt-layers/booking": "github:nuxt-layers/booking#master"` and resolve the accepted compatible revision in the lockfile. Candidate verification uses an exact proposed commit. The target distribution is ESM compiled JavaScript and declarations, Node server core independent of Nuxt; optional Nuxt peer family Nuxt 4 and Vue 3, exact compatibility established by accepted implementation. No installation scripts or consumer compilation of raw core source. Do not import internal code or schemas.

| Public entry point | Exports |
|---|---|
| `@nuxt-layers/booking` | composeBooking, BookingRuntime, BookingBindings, BookingService, BookingOptions, BookingTask; re-exported contract declarations |
| `@nuxt-layers/booking/contracts` | Browser-safe types, bookingSchemas, BOOKING_PERMISSIONS, BOOKING_EVENT_TYPES, BOOKING_ERROR_CODES; no server credentials or business decision engine |
| `@nuxt-layers/booking/nuxt` | Optional Nuxt contribution with owned routes, adapter and client useBooking(); no implicit provider initialisation |
| `@nuxt-layers/booking/presentation` | Public Vue component contribution and prop/event/slot types, no duplicated lifecycle logic |

One composition entry, direct independent consumer (illustrative target only):

```ts
import { composeBooking, type BookingBindings } from '@nuxt-layers/booking'
async function start<E>(bindings: BookingBindings<E>) {
  const runtime = await composeBooking(bindings, { http: false, presentation: false })
  const ready = await runtime.initialise()
  if (!ready.ok) throw ready.error
  return runtime
}
```

The complete bindings are defined below. Host supplies already composed scoped resources, initialises once at startup, holds returned service and uses it for all requests. For optional Nuxt select `extends: ['@nuxt-layers/booking/nuxt']` with accepted UI and theme contributions when presentation enabled. Pass `{http:true,presentation:true}` when composing (presentation requires HTTP), and bind the returned runtime through the Nuxt layer's public server registration `provideBookingRuntime(runtime: BookingRuntime): void`; same instance registration is idempotent, replacement refused. Booking owns all routes, client adapters, store and lifecycle. No mandatory Nuxt inheritance for core. The full applicable host setup, including package/layer declarations, bindings, registration and lifecycle, must be no more than 50 nonblank artefact-specific lines under ADR-0012; example is not measured acceptance evidence. Host must not write a Booking store, policy implementation or relay.

## Settings

No Booking-specific environment variables or secrets. `http` and `presentation` default false; `routeBase` defaults /booking (local absolute path, no external URL); HTTP base is fixed /api/booking/v1. Setting activation cannot override Configuration or IAM. `presentation:true` with http:false is invalid. Scoped settings and applicable limits follow:

### Effective settings and limits (design §5)

Configuration owns setting values and revisions; Booking declares validation and applies effective semantics. Installation sets floors/ceilings; tenant values, then explicitly registered owning group, then registered offering/pool overrides only where permitted; no account setting changes shared capacity. Most-specific authorised value within upper constraints; more restrictive safety/legal rule prevails, unknown conflict refuses. No arbitrary scope creation. Configuration UI handles governed setting changes; Booking displays effective provenance and offering-specific controls through that contract. Secrets remain in Integrations/provider custody.

| Setting (booking. prefix) | Type / default | Scope / constraints | Authority and activation |
|---|---|---|---|
| enabled, presentationEnabled | boolean false, false | tenant/group; only provisioned features | Scoped admin; disable stops new commitments, preserves servicing existing obligations and workers |
| category, visibility, zone | registered category ref, restricted, IANA zone required | offering; explicit publication | Offering manager; new revision |
| minLeadMinutes, maxAdvanceDays, cutOffMinutes | integer 0, 365, 0 | offering; 0–43200, 1–730, 0–43200 | Rules manager; new requests |
| slotMinutes, minDurationMinutes, maxDurationMinutes | integer 15, 15, 1440 | 1–1440, min ≤ max ≤10080; session-specific fixed interval may bypass grid | Rules manager; valid zone alignment |
| bufferBeforeMinutes, bufferAfterMinutes | integer 0, 0 | 0–1440; pool occupancy | Rules manager; no retroactive change to commitments |
| minQuantity, maxQuantity, activeHoldLimit | integer 1, 10, 3 | 1–100000; limit 1–20 per responsible party/offering | Rules manager; tighter ceiling applies |
| quotaLimit, quotaWindowDays | optional integer (none), integer 30 | 1–100000 if set; 1–365; count quantity by start in rolling window | Rules manager; enforce on hold and change |
| holdSeconds, confirmationMode | integer 300, manual | 30–1800; manual/automatic after all prerequisites | Rules manager; no extension by retry |
| cancellationCutoffMinutes, amendmentCutoffMinutes | integer 0, 0 | 0–43200; lawful exception via governing facts | Rules manager; accepted revision retained |
| guestEnabled, recurringEnabled, waitlistEnabled, outcomeEnabled | boolean false each | offering; require relevant authority/ports | Scoped admin; existing obligations remain serviceable |
| recurrenceMaxOccurrences, recurrenceHorizonDays | integer 52, 365 | 1–100, 1–730; bounded by maxAdvanceDays | Rules manager; each occurrence checked |
| waitlistOfferSeconds, waitlistLimit | integer 300, 1000 | 30–1800, 1–10000 per offering | Rules manager; no extension/reorder by notification |
| noShowGraceMinutes, reminderLeadMinutes | integer 15, optional 1440 | 0–1440, 0–10080; notice optional; outcome requires evidence | Rules manager |
| requiredConditions | list of versioned fact/terms/procedure refs, empty | offering; explicit owner, fact type, validity, applicable operation and verified completion | Rules manager with governed approval where applicable |
| authorityMode, connectionRef | native, optional scoped ref | pool; external requires checked mapping | manage-authority; cutover only |
| retentionDays | structured §4 defaults | installation/tenant purpose, approved limits/holds | Privacy-authorised admin; no weakening mandatory obligations |
| queryLimit, workBatch, cacheSeconds | integer 100, 100, 30 | installation ceilings 100/100/30; positive except cache 0 | Operator; safe activation |
| requestRate, publicHoldRate, maxPendingActions | integer 60/min, 5/min, 1000 | per actor/tenant; public abuse limits by scoped session/network signal; lower authorised limits allowed | Operator; no client override |

Reject invalid intervals, integer overflow, contradictory prerequisites, unknown resource context and incompatible revisions. Existing confirmed reservations retain terms and occupied intervals. Disabling or removing feature/provider with outstanding obligations stops new requests and preserves required servicing and reconciliation until safe retirement. No user-facing system secrets.

### Resource and operational limits

Operational baseline: scoped PostgreSQL 18 transactional resource in current Desktop environment; separate owner migration/runtime/diagnostic roles, no bootstrap or cross-schema rights, RLS defence-in-depth; production binding must be catalogued and verified. Infrastructure supplies scoped connection, backups and time assurance; Booking owns schema, migrations, logical restore verification and DB-01; Clock/Infrastructure UTC-01; optional Workflow owns WF-01/WF-02 and SEC-01; host owns APP-01–04 as applicable, including APP-02 coordinated recovery and APP-03 monitoring/trusted time. No direct object storage, mail, Redis, search-extension or Temporal requirement for native Booking. Use compatible selected provider resources via public ports; no provisioning by Booking.

Startup validates configuration, schema compatibility, scoped store grants and mandatory ports; recover actions/outbox, freeze unsafe scope, establish time/access readiness before accepting writes. Expose feature-specific degraded status, not blanket success. Shutdown stops intake, fences/releases worker leases, commits/rolls back local work, retains durable pending actions and closes owned resources; host owns connection provisioning. Upgrade versioned contracts and event schemas additively where compatible, preserve existing revision semantics, stage incompatible migration with approved cutover/rollback and restore verification; reject unsupported contract revisions, no mixed-version double writers. Separate tenant workloads and bound concurrency; capacity arbitration may serialize hot pool only, unrelated tenants continue. Admission at limits returns explicit retry advice.

Representative native acceptance workload: 100 tenants, 10,000 offerings, 100,000 future and 1 million historical reservations, 50 concurrent users, 20 availability queries/s and 10 commands/s for 15 minutes against provisioned PostgreSQL; p95 availability/list ≤500 ms, native hold/confirm/cancel ≤750 ms, p99 ≤2 s excluding clearly identified remote owner latency; 100 simultaneous requests for last unit yield exactly one active claim, zero overcommitment. Maximum search window 31 days, 8 pool groups and 8 alternatives/group, 100 supply records per change, 100 occurrences, 100 work items per batch; cap candidate evaluation at 10,000 combinations and return narrower-query/limit error rather than silently incomplete commitment decisions. External call deadline 10 seconds, request acceptance ≤2 seconds with durable action where remote work needed. Backlog and uncertainty visible; maintenance sweep target ≤120 seconds for native expired hold cleanup when ready, expiry correctness independent of sweep. Report jobs progress/cancel, bound memory by streaming. Meet host-approved recovery objectives; restore never reopens writes before reconciled capacity, with explicit unknown scope on divergence.

## Host passes

### Dependencies and composition (design §5)

Use public contracts only, supplied through one documented composition operation with applicable ADR-0012 host budget. Distinguish actual required interfaces from information exchange; no reciprocal private access or provider SDK types. Core must work independently of optional GUI and remote commerce/provider. All installed feature requirements checked before activation. Design identifies required interface semantics, not unverified exports.

| Dependency or contribution | Public contract / resource | Required or optional / applicability | Inputs, outputs and behaviour when unavailable or failing |
|---|---|---|---|
| Clock | Trusted time, zone/calendar interpretation and assurance | Required | Instant, rule provenance and validity; refuse time-dependent writes if untrusted |
| IAM integration | Trusted caller, identity/ownership and Authorisation decision | Required | Scope, delegation, assurance and decision; fail closed; no local role engine |
| Configuration | Declared settings, scoped effective revision and change receipt | Required | Schema/defaults below, permitted scope/provenance; no write on invalid/missing critical setting |
| UUID generator | Opaque stable identifiers | Required | Generate validated IDs; refuse creation on failure |
| Error normalisation | Source catalogue and safe projection | Required | Trusted extracted code, category, outcome; generic safe fallback |
| Audit | Accountable evidence custody | Required for operational writes | Durable scoped evidence and receipt; §4 evidence gate |
| Logging | Structured diagnostics | Required operational binding | Safe event/context; degraded non-recursive fallback |
| Message Queue | Outbox handoff and delivery receipts | Required for operational event exchange | Durable event, scoped acknowledgement; retain backlog, refuse affected dependent flow if required evidence unavailable |
| Integrations | Provider capability discovery, scoped operation and read-back | Optional, required for external authority | Verified response or uncertainty; no external confirmation without binding |
| Workflow / Scheduler | Versioned procedure decision / due triggers and durable execution | Optional, required when governed procedure or durable cross-owner execution selected | Booking owns obligation/expiry; no configured flow activation without required provider; native synchronous free mode remains |
| Policy / Legal Compliance / Privacy | Applicable versioned terms, governance/rights facts | Required when such obligation applies | Missing mandatory evidence denies affected action; no invented policy authority |
| Resource, commercial, participation and eligibility owners | Source checks/receipts and events listed §1–3 | Conditional per configured offering | Required facts/commitments verified before confirmation; otherwise no claim; no universally required commerce/attendance |
| Caching | Scoped advisory cache | Optional | Bypass on outage |
| Notifications | Notice intent/result | Optional; required if notice obligation demands it | Preserve pending notice, do not infer delivery |
| Reporting / Search / Reviews / Attendance | Scoped source contribution/exchange | Optional | Native reports/discovery remain; no duplicate attendee/review ownership |
| Help and i18n contributions | Versioned resources | Required contributions; Help/localisation discovery optional runtime | Essential instructions/messages remain available; no restricted bundle |
| Theme Manager and shared UI | Effective theme and presentation primitives | Required when presentation enabled | Disable screens, preserve headless operation if absent |
| PostgreSQL-compatible transactional resource | Owner-scoped store, migration/runtime/diagnostic roles | Required | Durable atomic arbitration/outbox, isolation and recovery; no in-memory fallback |

### Cross-artefact interface contracts

The following exchanges define required conceptual interfaces, independently of package exports, transport, implementation status or deployment. Each input includes the authoritative source, resource and tenant scope, applicable revision, effective time or validity interval and a verified outcome where relevant. Commands also carry a stable operation identity and correlation. Booking checks authority, scope, currency and certainty before using a fact or acting on a receipt. A provider responds with a verified result, refusal, pending or unknown; silence is never consent or confirmation. A required exchange is mandatory for the configured mode, not for unrelated native bookings. Optional outgoing contributions do not create reciprocal runtime dependencies.

| Owner / interface | Booking consumes | Booking provides or requests |
|---|---|---|
| Asset, Facility, Location | Resource identifier, eligibility, serviceability, closure, location and effective restrictions; verified custody/assignment result if required | Scoped resource and interval, requested quantity, commitment/release reference and impact of source restrictions |
| Events, Course, Enrolment | Session identity, time, access and capacity ceilings; nominated capacity-authority scope | Availability, hold, confirm, release, amendment and entitlement results, linked session/admission reference; admission remains with its owner |
| Inventory | Verified stock reservation, expiry, commitment and release receipts | Stock requirement, quantity, booking/operation reference, expiry and compensation request; never a stock balance inferred by Booking |
| IAM suite | Trusted caller, active context, resource-aware permission and assurance decision; valid identity/profile references | Requested resource/action, purpose and delegation context; scoped ownership and beneficiary references, rights-related lookup |
| Configuration, Clock, UUID Generator | Effective validated setting/revision, trusted instant and calendar interpretation, stable opaque identifiers | Booking setting declarations, scope and validation; time and identifier requests |
| Policy, Process, Workflow | Versioned applicable terms, governed rule and procedure definition, accepted terms evidence, verified procedural completion with validity and conditions | Booking-owned rule semantics, required facts and scoped decision/approval request, proposed action and verified execution result; Policy evaluates governed rules, Booking enforces them |
| Legal Compliance, Privacy | Applicable lawful constraints, authorised rights/disposition/hold decision and approved retention | Processing purpose, scope, required facts, subject export and disposition receipt; no independent legal determination |
| Membership, Subscription | Current scoped eligibility, entitlements, quota reservation/consumption/release decisions | Offering, beneficiary, quantity and interval; correlated request and reservation outcome |
| Pricing, Checkout, Order, Billing, Payment Gateway | Versioned price/terms reference where applicable, accepted commercial obligation, charge/deposit requirement and verified funds-operation receipt | Availability/hold/expiry, confirmed or cancelled commitment, amendment and source-backed outcome evidence; compensation request to responsible owner, not a fee or refund calculation |
| Attendance, Time Attendance, Reviews | Verified participation/service evidence or correction where applicable; review eligibility request | Scoped beneficiary/entitlement, lifecycle and attested experience evidence; no participant register, working-hours ledger or review redemption |
| Integrations | Verified provider capability, scoped availability, operation result, read-back and change evidence | Authority mapping, operation identity, hold/confirm/change/release/reconciliation request and checkpoint; no connector credentials |
| Scheduler, Workflow | Due trigger and execution status; verified procedure outcome where required | Due time, occurrence/operation key, bounded idempotent handler and progress/cancellation status; no external executor ownership |
| Message Queue, Audit, Logging, Observability | Transport custody, evidence custody and diagnostic acceptance/availability | Versioned outbox event, accountable evidence, structured diagnostic definitions and safe metrics; distinct receipts |
| Notifications | Notice acceptance and delivery/uncertainty | Scoped notification intent, recipient reference, template key and safe parameters, deduplication key |
| Reporting, Search, Caching | Optional report/discovery query or cache interface and freshness/status | Authorised report measures, minimised source projection and revision/withdrawal, advisory cache keys and invalidations |
| Help, Localisation, Theme Manager, UI | Applicable resource discovery, approved translations, theme and shared presentation contracts | Namespaced native help/messages, locale-safe content and separable presentation entry points |
| Other consumers, including Logistics, Workforce Scheduling and Shopping Basket | Scoped capacity enquiry or reservation request | Advisory availability and verified time/resource commitment status; planning or basket selection alone does not reserve capacity |

These exchanges are public semantic requirements for implementation, including where a neighbouring artefact has yet to publish its implementation contract. Their boundaries and failure behaviour are settled here; compatible concrete contracts and bindings are established and verified during G2–G4. Policy is the governing owner under ADR-0018; its catalogue/implementation delivery is a separate platform activity and does not change Booking's defined responsibility.

The following shapes are **Booking-owned binding requirements**, not declarations of a missing provider's exports. Booking supplies the reusable mapping from documented provider interfaces; hosts choose and supply already composed compatible services, scope and resources. No host implements Booking stores, supplier decision rules or relay logic. Pending mappings are a feature activation gate, not authority to implement the missing provider inside Booking. For direct software libraries the implementation imports their accepted public exports rather than requiring a host-created wrapper.

```ts
export type MaybePromise<T> = T | Promise<T>
export type PgPool = { connect(): Promise<PgConnection> }
export type PgConnection = { query(sql: string, values?: unknown[]): Promise<{rows: unknown[]; rowCount: number|null}>; release(): void }
export type AccessDecision = { allowed: boolean; reason?: string; decisionRef?: Ref; validUntil?: Instant }
export type ProviderRequest = { caller: Caller; resource: Resource; operationKey: string;
  purpose: string; correlationId?: string; deadline: Instant }
export type ProviderReply<T> = { outcome: 'verified'; value: T; receipt: Ref }
  | { outcome: 'refused'|'pending'|'unknown'; reference?: Ref; reason?: string }
export type ProviderCall<I,O> = (context: ProviderRequest, input: I) => Promise<ProviderReply<O>>
export type ScopeFactRequest = { resource: Ref; interval: Interval; quantity: number; condition?: Condition;
  beneficiary?: Ref; reservationId?: ID; expectedSourceRevision?: string; obligationRef?: Ref }
export type QualifiedFact = { reference: Ref; resource: Ref; operationKey: string; validDuring: Interval; observedAt: Instant; validUntil: Instant;
  permitted: boolean; capacityCeiling?: number; closure?: Interval; sourceRevision: string;
  factType: string; obligationRef?: Ref; amount?: { decimal: string; currency: string } }
export type ObligationRequest = ScopeFactRequest & { reservationId: ID; actionId: ID;
  operation: 'check'|'hold'|'confirm'|'change'|'release'|'read-back'|'compensate'; expiry?: Instant; priorReceipt?: Ref }
export type ObligationReply = { fact: QualifiedFact; commitmentRef?: Ref; expiry?: Instant; quantity: number;
  state: 'eligible'|'held'|'confirmed'|'released'|'compensated'|'refused'; interval: Interval; operationKey: string }
export type AuthorityPort = {
  capabilities: ProviderCall<{ connection: Ref; externalResourceId: string }, readonly ('availability'|'hold'|'confirm'|'change'|'release'|'read-back')[]>
  availability: ProviderCall<ScopeFactRequest, QualifiedFact>
  execute: ProviderCall<ObligationRequest, ObligationReply>
}
export type BookingEvent = {
  schemaVersion: 1; source: 'booking'; eventId: ID; type: BookingEventType; aggregate: { type: string; id: ID; revision: Revision };
  scope: Scope; occurredAt: Instant; effectiveAt?: Instant; correlationId?: string;
  causationId?: ID; actor?: Ref; ruleRef?: Ref; sourceRefs: readonly Ref[];
  actionId?: ID; priorState?: string; state?: string; priorInterval?: Interval; interval?: Interval;
  quantity?: number; expiresAt?: Instant; relatedRefs?: readonly Ref[]
}
export type Evidence = { definition: string; version: 1; sourceEventId: ID; operation: string; actionId?: ID; actor?: Ref; source: 'booking';
  resource: Resource; resourceRevision?: Revision; observedAt: Instant; occurredAt: Instant; purpose: string; outcome: Certainty;
  facts: readonly Ref[]; phase: 'intent'|'result'; correlationId?: string; attributes?: Readonly<Record<string,string|number|boolean>> }
export type ClockBinding = { now(): string; readAssurance(): MaybePromise<{ status: 'qualified'|'degraded'|'unknown'; installationId: ID; observedAt: Instant; validUntil: Instant; reference?: Ref }>;
  // Calendar conversion/arithmetic is supplied by Clock's documented core API.
  interpret(interval: RequestedInterval): MaybePromise<Result<ZonedInterval>>;
  expand(pattern: Pattern, limit: number): MaybePromise<Result<readonly RequestedInterval[]>> }
export type ConfigurationBinding = {
  declare: (settings: readonly SettingDeclaration[]) => MaybePromise<void>
  effective: ProviderCall<{ scope: Scope; offeringId?: ID; poolId?: ID; at: Instant }, EffectiveConfiguration>
  change: ProviderCall<{ offeringId: ID; expectedRevision: Revision; settings: Partial<Rules>; effectiveFrom: Instant; termsRef?: Ref }, RuleView>
}
export type EffectiveConfiguration = { scope: Scope; revision: string; observedAt: Instant;
  enabled: boolean; presentationEnabled: boolean; rule?: RuleView; provenance: readonly Ref[] }
export type CacheKey = { scope: Scope; audienceKey: string; key: string; ruleRevision: Revision; sourceRevision?: string }
export type CacheBinding = {
  readThrough(key: CacheKey, load: () => Promise<readonly Availability[]>, ttlSeconds: number): Promise<{
    outcome: 'hit'|'loaded'|'miss'; value?: readonly Availability[]; observedAt?: Instant; expiresAt?: Instant }>
  invalidate(scope: Scope): Promise<void>
}
export type BookingDiagnostic = { eventId: ID; definitionVersion: 1; code: string; severity: 'debug'|'info'|'warning'|'error'|'fatal'; operation: string; observedAt: Instant; correlationId?: string; proof?: Ref; attributes: Readonly<Record<string,string|number|boolean>> }
export type DiagnosticReceipt = { status: 'pending'|'filtered'|'accepted'|'rejected'|'throttled'|'unavailable'|'uncertain'; durability: 'unconfirmed'|'committed'; eventId: ID; recordRef?: Ref }
export type BookingOutboxClaim = { event: BookingEvent; checkpoint: string; commitmentEvidence: Ref; committedAt: Instant; classification: string; purpose: string }
export type BillingEvidenceInput = { source: Ref; arrangementId: ID; itemKey: string; observed: Interval; effective: Interval; quantity: { amount: string; unit: string; precision: number }; quality: 'verified'|'estimated'|'incomplete'|'contradictory'; attestation: Ref; disclosure: readonly Ref[]; correctionOf?: Ref }
export type SettingDeclaration = { key: string; type: string; defaultValue?: unknown; constraints: string; scopes: readonly string[] }
export type BookingBindings<E = unknown> = {
  installationId: ID
  pool: PgPool
  resolveCaller(event: E): MaybePromise<Caller|null>
  decide(caller: Caller, action: BookingPermission, resource: BookingAccessResource): MaybePromise<AccessDecision>
  clock: ClockBinding
  configuration: ConfigurationBinding
  generateUuid(): MaybePromise<ID>
  audit: { submit: ProviderCall<Evidence, { evidenceRef: Ref }> }
  logging: { emit: ProviderCall<BookingDiagnostic, DiagnosticReceipt> }
  messageQueue: { handoff: ProviderCall<BookingOutboxClaim, { custodyRef: Ref; eventId: ID; checkpoint: 'pending'|'confirmed'|'unknown' }> }
  integrations?: AuthorityPort
  scheduler?: { register(tasks: readonly BookingTask[]): MaybePromise<void> }
  workflow?: { qualify: ProviderCall<ObligationRequest, ObligationReply> }
  policy?: { qualify: ProviderCall<ScopeFactRequest, QualifiedFact>; versioned?: BookingVersionedPolicy }
  legalCompliance?: { qualify: ProviderCall<ScopeFactRequest, QualifiedFact> }
  privacy?: { qualify: ProviderCall<ScopeFactRequest, QualifiedFact> }
  asset?: { qualify: ProviderCall<ScopeFactRequest, QualifiedFact>; commitment?: ProviderCall<ObligationRequest, ObligationReply> }
  facility?: { qualify: ProviderCall<ScopeFactRequest, QualifiedFact> }
  location?: { qualify: ProviderCall<ScopeFactRequest, QualifiedFact> }
  events?: { qualify: ProviderCall<ScopeFactRequest, QualifiedFact> }
  course?: { qualify: ProviderCall<ScopeFactRequest, QualifiedFact> }
  inventory?: { commitment: ProviderCall<ObligationRequest, ObligationReply> }
  membership?: { commitment: ProviderCall<ObligationRequest, ObligationReply> }
  subscription?: { commitment: ProviderCall<ObligationRequest, ObligationReply> }
  order?: { qualify: ProviderCall<ScopeFactRequest, QualifiedFact> }
  billing?: { qualify: ProviderCall<ScopeFactRequest, QualifiedFact>; submitEvidence?: ProviderCall<BillingEvidenceInput, { evidenceRef: Ref; status: 'received'|'accepted'|'held'|'rejected'|'superseded' }> }
  paymentGateway?: { verify: ProviderCall<ScopeFactRequest, QualifiedFact> }
  attendance?: { qualify: ProviderCall<ScopeFactRequest, QualifiedFact> }
  notifications?: { notice: ProviderCall<{ recipient: Ref; templateKey: string; definitionVersion: 1; sourceRevision: Revision; expiresAt?: Instant; values: Record<string,string|number>; deduplicationKey: string }, { noticeRef: Ref }> }
  caching?: CacheBinding
  sourceChanges?: { verify: ProviderCall<SourceChange, QualifiedFact> }
}
export type BookingTask = { name: string; every: number; run(caller: Caller): Promise<Result<WorkResult>> }
export type BookingOptions = { http?: boolean; presentation?: boolean; routeBase?: string }
export type BookingRuntime<E = unknown> = {
  service: BookingService; resolveCaller(event: E): Promise<Caller|null>;
  initialise(): Promise<Result<Health>>; shutdown(): Promise<Result<void>>;
  tasks: readonly BookingTask[]; relay(caller: Caller): Promise<Result<WorkResult>>;
  contributions: { permissions: readonly BookingPermissionDeclaration[]; settings: readonly SettingDeclaration[];
    eventTypes: readonly BookingEventType[]; auditDefinitions: readonly AuditDefinitionContribution[];
    diagnosticDefinitions: readonly DiagnosticDefinition[]; help: readonly ResourceContribution[]; messages: readonly ResourceContribution[] }
}
export type AuditDefinitionContribution = { source: 'booking'; definition: string; version: 1; purpose: string; phase: 'intent'|'result' }
export type DiagnosticDefinition = { source: 'booking'; code: string; version: 1; severity: 'info'|'warning'|'error'; attributes: readonly string[] }
export type ResourceContribution = { source: 'booking'; key: string; locale: string; revision: string; visibility: 'public'|'restricted'; permission?: string; release: string }
export declare function composeBooking<E>(bindings: BookingBindings<E>, options?: BookingOptions): Promise<BookingRuntime<E>>
```

Clock assurance is separate from the instant and unverified readings are not usable for commitment. The Binding fields for trusted time, calendar interpretation and bounded expansion express the required semantics; they are implemented by Booking via the approved Clock contract rather than new Clock exports. `every` is elapsed seconds, default 60, `run` requires explicitly authorised worker context; the fallback host invokes the returned task and never implements expiry itself. Initialisation verifies migrations/readiness; migrations are owner-supplied and applied separately using the migration role before runtime initialisation (never the runtime pool). The pool is runtime scoped and remains host-owned. Shutdown drains/fences service work without closing a shared host pool. Binding methods may return refusal or uncertainty or fail; convert failures to safe result conditions, never manufacture verified facts. A supplied positive receipt is validated for source, purpose, scope, currency, operation and provenance; adapters are not authority to invent facts. Optional GUI uses the host's accepted UI and Theme Manager public contributions, not core service bindings.

### Provider reconciliation and compatibility register

Declare the available public contract version even if the provider is a published *target*; a version is not proof of release, acceptance or actual implementation compatibility. A null version means the required compatible contract is not published at an accepted repository revision; a legacy or unversioned root or unmerged proposal is not erased or deemed compatible by this declaration. The table and mappings are sufficient to implement Booking against independent contract-conformant substitutes. Do not import any guessed provider exports, treat an open PR as the accepted baseline, change another owner's contract, or enable a production mode without accepted compatible providers.

| Owner / capability | Required version | Mode | Conceptual interface identifiers | Evidence and reconciliation |
|---|---|---|---|---|
| Clock | ^1 | Required | current-time, time-zone-interpretation, temporal-arithmetic, rule-provenance | Published version 1; required clock and separate Infrastructure assurance mapped below. |
| IAMIntegration | Unpublished compatible version | Required | caller-resolution, access-decision-port | Legacy public root; approved shared caller/decision composition missing; owner reconciliation PR #29 (proposed; see Resources). |
| Configuration | ^1 | Required | setting-declaration, effective-settings, setting-change, configuration-resource-context | Published version 1; resource overrides unavailable in this version; owner reconciliation PR #34 (proposed; see Resources). |
| UUIDGenerator | 1 (published target) | Required | generate-uuid | Root `generateUuid`; accepted operational provider revision still required. |
| ErrorNormalisation | ^0.1.0 | Required | normalise-error, format-standard-error | Published 0.1.0; safe source error mapping below. |
| Audit | ^1 | Required | evidence-definition, evidence-intake | Published target version 1; exact assertion/receipt mapping below. |
| Logging | Unpublished compatible version | Required | diagnostic-definitions, diagnostic-intake | Owner target facet proposed in PR #1; see Resources; no accepted compatible provider version. |
| MessageQueue | Unpublished compatible version | Required | message-handoff, consumer-acknowledgement | Unversioned development document; custody semantics available, typed claim/handoff missing; owner reconciliation PR #5 (proposed; see Resources). |
| Integrations | Unpublished compatible version | Conditional/optional | provider-operation, callback-intake, connection-management | Owner target facet proposed in PR #1; see Resources; no accepted compatible provider version. |
| Scheduler | Unpublished compatible version | Conditional/optional | schedule-registration, occurrence-dispatch | Owner target facet proposed in PR #2; see Resources; no accepted compatible provider version. |
| Workflow | Unpublished compatible version | Conditional/optional | approval-outcome, procedure-requirement-evidence | Owner target facet proposed in PR #1; see Resources; no accepted compatible provider version. |
| Caching | Unpublished compatible version | Conditional/optional | cache-read, cache-write, cache-invalidation | Open PR #2 target 1, updated source example; optional cache bypass until acceptance (see Resources). |
| Notifications | Unpublished compatible version | Conditional/optional | notice-intake, delivery-status | Open PR #1 development candidate; unversioned, conditional notices unavailable; owner reconciliation PR #1 (proposed; see Resources). |
| SemanticPresentationTheme | ^1 | Conditional/optional | effective-theme | Published theme compatibility 1; composition limitation remains; owner reconciliation PR #50 (proposed; see Resources). |
| UI | Unpublished compatible version | Conditional/optional | component-library, interaction-primitives | Published component contract without verified compatibility version; owner reconciliation PR #14 (proposed; see Resources). |
| LegalCompliance | Unpublished compatible version | Conditional/optional | qualified-constraint | Owner target facet proposed in PR #1; see Resources; no accepted compatible provider version. |
| Privacy | Unpublished compatible version | Conditional/optional | rights-request, retention-coordination, disclosure-constraint | Owner target facet proposed in PR #1; see Resources; no accepted compatible provider version. |
| Asset | ^1.0.0 | Conditional/optional | asset-registry, asset-operations, asset-lifecycle | Published target 1.0.0; allocation, read-back and authority boundary below; owner reconciliation PR #3 (proposed; see Resources). |
| Facility | Unpublished compatible version | Conditional/optional | facility-interrogation, zone-governance | Owner target facet proposed in PR #1; see Resources; no accepted compatible provider version. |
| Events | Unpublished compatible version | Conditional/optional | event-query, event-restrictions, event-programme | Owner target facet proposed in PR #1; see Resources; no accepted compatible provider version. |
| Course | Unpublished compatible version | Conditional/optional | offering-query, course-publication | Owner target facet proposed in PR #1; see Resources; no accepted compatible provider version. |
| Inventory | Unpublished compatible version | Conditional/optional | stock-reservation | Owner target facet proposed in PR #1; see Resources; no accepted compatible provider version. |
| Membership | Unpublished compatible version | Conditional/optional | membership-standing, membership-benefits | Authoritative design retrieved; repository unavailable (404), no owner PR possible. Booking port remains the boundary. |
| Subscription | Unpublished compatible version | Conditional/optional | entitlement-decision, licensed-allocation | Owner target facet proposed in PR #1; see Resources; no accepted compatible provider version. |
| Order | Unpublished compatible version | Conditional/optional | order-acceptance, commercial-obligation | Owner target facet proposed in PR #1; see Resources; no accepted compatible provider version. |
| Billing | ^1 | Conditional/optional | charge-assessment, commercial-evidence | Published target 1; PR #1 merged during reconciliation. Implementation acceptance still required. |
| PaymentGateway | Unpublished compatible version | Conditional/optional | payment-queries, payment-reconciliation | Owner target facet proposed in PR #1; see Resources; no accepted compatible provider version. |
| AttendanceService | ^1 | Conditional/optional | presence-observations, attendance-findings, participation-eligibility, attendance-views, participation-history, attendance-change | Published target 1; activity/standing and findings mapping below. |
| Location | ^1.0.0 | Conditional/optional | place-registry, place-verification | Published target 1.0.0; place evidence only. |
| Policy | Coordinated target 1 (publication pending) | Conditional/optional | policy-evaluation, policy-definition-intake | Owner's full target contract in Policy PR #2; use the versioned binding below, not an inferred legacy mapping. |

#### Binding rules and readiness

**Separation of readiness.** Implement the complete Booking core with the Booking-owned ports, using isolated deterministic substitutes for provider boundaries during development and verification. Missing external implementations do not postpone Booking's service design. No production mode can operate on a substitute. At startup validate all required binding shapes, selected modes, version compatibility, tenant/installation scope, authority registration and actual provider readiness. No implicit loading of another capability, assumption of permission, host-supplied business adapter or consumer-authored relay. Optional provider absence disables only affected configured operations; mandatory binding absence refuses core operational readiness. A valid configured provider that subsequently becomes unavailable is a runtime failure, not evidence of incompatibility. Health reports that distinction with the safe dependency class, scope and recovery state.

**Direction.** The composition owner supplies already composed providers via the Booking binding shapes; Booking supplies source projections and a durable outbox. Source fact queries are read-only against committed state and cannot call into the initiating operation or wait on its transaction. First commit the local action and provisional claims; only then dispatch another owner, with a stable child operation key for each owner/resource/action/revision. Read-only provider prechecks may precede admission, but revalidate at authoritative commit. Record each independent accepted result before attempting the next step; failure, expiry or revocation never turns an unknown outcome into a refusal. Re-read by provider operation/receipt identity, replay identical commands only under its idempotency contract, compensate independently and retain affected claims while uncertain. Use versioned committed events for reverse notification, not synchronous callbacks that create reciprocal bootstrap or transaction dependencies.

**Graph.** No Booking runtime imports from Asset, Attendance, Billing, Policy, IAM members or other optional services; the shared composition owner binds their narrow public ports to the independently created instances. Direct libraries are imported only through their accepted public entry points. In particular Asset's current architecture descriptor also declares an optional Booking reservation-confirmation dependency. The two conceptual interfaces are legitimate bidirectional *business* exchanges, but must not form a joint active dependency cycle. For Booking-managed allocation Asset reads committed Booking evidence, never calls Booking to initiate a reservation; Booking may consume Asset eligibility, safety and custody facts. Asset-managed allocation is independently managed; Booking cannot arbitrate that same capacity. The reverse evidence binding is a source contribution/read-back, not a mandatory composition edge. Any composition plan that declares reciprocal software dependencies, including optional active import/extension edges, is rejected. The Asset catalogue's reciprocal requires entry must be reconciled by the architecture/Asset owner as a relationship or separate compatible mode before combined integration acceptance; do not delete Booking's approved conditional Asset requirement or silently redefine Asset's contract.

#### Published provider mappings

The provider owns its native type definitions. Apply the following Booking-owned projections without copying provider implementation types into the core. The provider-native adapter lives in Booking when mapping is required; no consumer-specific host code beyond selecting the documented binding.

**Clock (compatibility 1, revision 1.3).** Use the explicit required Clock instance `createRequiredClock(provider, settings?)` from `@nuxt-layers/clock/core`; supply its documented `now(): string` from the host's qualified source. Never select the system-clock defaults. Use `resolveLocal(local, zone, disambiguation)`, `toInstant(zoned)`, `toZone(instant, zone)`, `add` and `compare` as defined by Clock (use its documented instant-to-zone conversion, not raw host Date arithmetic); for Node rule provenance use `resolveServerLocalWithProvenance` and `serverTimeRuleProvenance` from the server entry. Store stable UTC instants and original zone, local intent, fold and rule provenance. For an explicit fold, first try strict resolution; if ambiguous choose the authorised earlier/later candidate, but if nonexistent reject rather than shift a gap. Compare supplied explicit offset to the resolved candidate; inconsistent offset rejects. Expand only Booking's finite documented recurrence pattern using Clock's calendar arithmetic, then resolve each occurrence strictly. All comparisons, including expiry equality, use instants and qualified fresh time. Calendar arithmetic is not a provider recurrence service.

Infrastructure supplies the separate qualified UTC evidence; it is not Clock's runtime-reported tzdb metadata. Host verifies installation identity, requested/applied policy revision, source trust, authenticated witness where required, observation and expiration, offset/uncertainty and freshness against the approved domain policy from the Infrastructure public contract. No invented NTP query or hard-coded trust. Booking rechecks `status === 'qualified'`, matching installation, nonempty reference, observation not in future and `observedAt <= now < validUntil` at admission, before external dispatch, immediately before the authoritative transaction commit and during due work. A malformed reading, holdover, missing revision or expired/contradictory evidence is `booking.time-untrusted`; no claim is released merely because time is unavailable. Read-back preserves last verified outcome and qualified freshness.

**Configuration (compatibility 1).** The root contract exposes `defineConfigurationSetting`, privileged `getConfiguration({tenantId,groupId,keys,visibility:'server'})` and authorised `readConfigurationForViewer`, with provenance per key, and versioned governed changes through its public administrative surface. Register Booking declarations through the published catalogue, use group/tenant reads only after authority verification; no account override of shared capacity, no synthetic group or key per offering/pool to simulate resource scope. The approved Configuration design includes configuration-resource-context and the required scoped effective revision. The current root does not offer that resource context or atomic resource change/read receipt; it is not sufficient for resource-scoped rule management. For implementation, `ConfigurationBinding.effective` returns one complete validated effective revision including source-provenance, and `change` returns the explicit applied/pending/refused/unknown receipt. A receipt for a staged request is not an effective revision. Native and optional scopes requiring absent resource settings refuse activation/change, not use local override storage. Configuration owner must publish the resource context and reconcile the interface against the design; the Booking port fully defines what it needs, without inventing an export.

**IAM Integration.** Legacy root documents @nuxt4-layers adapters and explicitly states the approved shared composition is not yet offered. Follow ADR-0012 shared resolveCaller/decide; retain the verified original principal, guest/service distinction, installation, active tenant and owning/acting group, delegation and assurance (including phishing-resistant authentication time). The server-originated caller selection is not an authority grant. Recheck standing and resource/action with the IAM decision port before every read/disclosure/commit, including workers, using original context and the current target resource, and bind each delegate to the specific purpose. Missing or ambiguous authority is denied; same-tenant membership alone is not permission. A null caller is unauthenticated; a public visitor is a scoped verified anonymous context permitted only discovery. Guest is not an anonymous visitor or a user-created identity. Under accepted ADR-0023 Authentication resolves the stored grant and never calls its issuing source; IAM checks the current grant and authorisation. Booking must independently check its own current eligibility on every guest operation, never infer entitlement from a session. Booking does not mint an Authentication session or issue a general eligibility token. Activate guest mode only if Booking is an authorised issuing source able to establish the exact resource, permitted action, purpose and expiry; supply sequenced eligibility with challenge issuance and record and retry withdrawal in the same source change. An Attendance claim cannot grant Booking access. Without that approved source authority and accepted IAM compatibility, guest mode refuses. Identity/Authentication/Authorisation/Profile are mediated through IAM Integration, not separately imported or reimplemented. No legacy substitute is accepted for the current target security boundary.

**Error Normalisation (0.1.0).** Invoke root `normaliseError(raw, inputCode, catalogue, context?, disclosure?)` with trusted extracted Booking codes and schema 1 source catalogue; never extract from raw provider text. Map categories validation → invalid, authentication → unauthenticated, access → forbidden or not_found where concealed, state/revision → conflict, limits → throttled, dependency → unavailable, unexpected → internal. Map Booking `committed` to committed, `rejected` to rejected, `pending` and `unknown` to unknown for normalisation (pending is not a supported normalisation outcome); retain the precise Booking certainty separately in the typed result. Retry remains advisory; `conditional` for source read-back or corrected input and `no` for denied/invalid as appropriate. Set explicit disclosure flags only after source authorisation, use the public projection, never the diagnostic/resolution object. Build RFC 9457 responses in Booking; generic source-safe fallback preserves action ID and certainty, does not expose an exception.

**Audit (published target 1).** Use `createAudit` root composition as an independent provider; `submit(event, assertion: AuditAssertion): Promise<AuditReceipt>`, and `createAuditRelay({audit,source})` from `@nuxt-layers/audit/relay` for source-owned evidence claims. Register versioned Booking definitions by trusted provider composition, including owner, families, purpose, classification, retention policy, permitted actor/outcome and declared fields; no policy content invented. Every intent/result has a distinct immutable sourceEventId, stable across retries, with actionId/correlation linking both; do not reuse the same identity for intent and outcome. Map definition to type, version 1, operation to action, resource to `target {owner:'booking',type,id,revision}`, observedAt to observationTime and occurrenceTime from qualified source time, facts to at most 32 declared safe scalar fields, refs to at most 16 owner/type/id/revision references. Actor, scope and producer identity are derived independently by the trusted Audit event/producer resolver; never put claims into an HTTP body. Map intent to attempted or authorised, committed result to committed, refused to denied/failed as evidenced, pending to pending, unknown to unconfirmed; preserve receipt certainty. Set assertedTimeEvidence only from qualified evidence, not a Clock runtime reading. Assertion max 16 KiB; never include raw provider data, credentials, contact or payment data. An accepted Audit receipt with matching sourceEventId, evidenceId and trusted scope becomes the Booking evidenceRef. Pending stays pending; unavailable/uncertain remains unknown; rejected remains refused. Only accepted native custody checkpoints an evidence claim. Verified prior intent receipt gates high-risk actions; result evidence is persisted atomically and handed off durably, and failure halts affected high-risk flows. Audit custody proves custody, never approval, booking success or procedure satisfaction. Existing narrower candidate implementation is not this target.

**Message Queue.** Use documented `composeMessageQueue(options)` from `@nuxt-layers/message-queue/server`, its handoff and source-owned claim/checkpoint contribution from `/outbox`. Preserve source eventId, producer booking, tenant/group, event version, aggregate/ref/revision, times, correlation and permitted payload. Persist the immutable source event with its claim identity before provider dispatch; no remote call inside the source transaction. A claim is eligible only after local commit, and the provider independently validates origin/scope/classification/schema. A durable accepted custody identity maps to custodyRef; checkpoint only matching claim and event identity. Unknown custody leaves the source pending; retry identical claim (never a regenerated event ID), independent of delivery acknowledgements. The current provider expressly promises no delivery ordering. Booking orders only its source commits per aggregate; consumers compare monotonic aggregate revisions and obtain authorised read-back on a gap/out-of-order or contradictory replay. The provider's root does not specify full versioned claim/handoff callable types; owner must publish those before binding, not require Booking to inspect implementation.

**Asset (published target 1.0.0).** Use `checkAvailability(AvailabilityQuery)`, `holdAllocation`, `confirmAllocation`, `releaseAllocation`, `listAllocations`, `getOperation` from its public service. Map Booking resourceRef to the authorised Asset ID, occupied interval, quantity and purpose, including qualified intended beneficiary/target and bookingRef (owner booking, reservation id, scoped source revision/observedAt, verified only by source read-back). Read `AvailabilityAnswer` coverage, asOf, assetRevision and validUntil; available/limited only if explicitly sufficient, unknown/expired/partial without proof refuses new commitment, unrestricted quantity never becomes a Booking capacity number. Asset holds are distinct custody/rights obligations; external asset capacity remains under its designated arbiter. Booking must not create overlapping capacity pools or independently reserve the same asset allocation as a second authority. Before any outbound hold, commit Booking provisional intent/claims; Asset verifies those with source read-back outside the initiating transaction. Native Booking pools may constrain separate time-slot capacity; where Asset is the single capacity arbiter, use the configured approved external-authority binding and no local duplicate capacity arbitration. A successful `holdAllocation` receipt must contain held allocation with correct interval, quantity, revision and hold expiry; store allocation ref including revision. Confirmation uses allocation id, expected revision, verified bookingRef/confirmation/evidenceIds; release uses allocation id, correct state-specific release/cancel/return and evidence. Do not invoke `assignAsset` for a Booking-managed allocation. Map only committed receipts with matching state/interval/scope to verified obligation; pending/uncertain requires read-back via getOperation/listAllocations and same-key retry, not a new hold. Compound change requires a proved equivalent change or safe replacement/release; since the Asset contract does not expose atomic amendment, never simulate one or release the original before verified replacement. If that mode cannot establish safe replacement, return change-restricted. Asset retains ownership of condition, maintenance, custody, restrictions and rights.

**Attendance (published target AttendanceService 1).** The source owns participant/register IDs and findings; Booking uses its public `getAttendance({registerId,participantId,segmentId?,asOf?})`, `getParticipationHistory` or authorised summary only if appropriate, with scoped mapping from the reservation beneficiary, not names or group membership inference. An AttendanceView with no finding, stale data, open dispute, suppressed/unqualified finding or incompatible scope must remain unknown; only a currently verified finding with matching participant, window and source policy supports configured Booking outcome evidence. AttendanceCorrected and ParticipationReferenceInvalidated invalidate derived Booking evidence; verify corrected authoritative read before recording a superseding outcome. Do not equate attendance with completion, fulfilment, charge or entitlement. Attendance's activitySource and sourceStanding are source callbacks, not mandatory inverse imports; supply the Booking projections below. Attendance's own guest/IAM integration issues do not grant Booking guest authority.

**Location (published target 1.0.0).** `composeLocation` returns public service; call `getPlace(c,{id})` with trusted scope, correlation and purpose, respect field disclosure and lifecycle. Only take explicitly verified current place revision/provenance received from the owner. Place geometry, redirects or address do not establish occupancy, suitability, asset safety or facility opening; qualify place identity versus resource availability separately. Missing or withdrawn location evidence disables only the affected scope. Never invoke Location.verifyPlace as a consumer read; no source-owned verification by Booking.

**Presentation.** Use UI's registered public Nuxt `#components` and `@nuxt-layers/ui/tailwind.css` source discovery; no private SFC imports. Theme Manager's SemanticPresentationTheme 1 alone owns the effective token set; consume only its published theme interface, no Booking palette or duplicate theme provider. Theme Manager owner PR #50 distinguishes public bundled-default presentation from stored-theme management; the latter remains blocked without compliant composition. UI PR #14 proposes compatibility 1 for the documented primitives. Headless remains independent; presentation activation requires compatible accepted providers.

#### Candidate contracts reviewed — not accepted dependencies

- **Caching PR #2 (target 1):** the proposed `cacheFor('booking.advisory')` namespace-bound CacheHandle has lookup/store/readThrough/invalidate. Booking supplies the declaration with 30-second maximum TTL, no stale-on-error or stale disclosure, no negative/permission/hold/receipt/session cache, partition by verified scope and audience plus complete query, source revision and rules/locale. Use readThrough with source-authorised loader and fill ticket; recheck source authorisation on return. A hit is advisory only; on any failure/miss/invalidated generation or version mismatch query native source; all mutations bypass. Invalidate scope/tags after committed offering/rules/supply/restriction/hold/expiry changes, preserving uncertainty on invalidation failure. Do not activate an unaccepted cache provider.
- **Billing (published target 1):** `receiveEvidence(context, Command<EvidenceInput>)`, `getEvidence`, `getAssessment` and `getCharge`. Booking submits source reservation/performance facts, not charges: arrangementId/itemKey selected and verified by Billing's arrangement, source Ref and revision, observed/effective interval, typed quantity/unit, qualification, attestation and disclosure policy refs; optional correctionOf links superseded facts. Stable command identity and read-back distinguish held/rejected/accepted evidence from finalised assessment/charge. Read only scoped owner-issued assessment/charge evidence where configured; Billing owns assessment, approval, finalisation, corrections and charge calculation; no Booking call to finalise or compute amount. A finalised charge is not proof of payment or accepted Order: Payment Gateway and Order respectively qualify those separately. Candidate does not establish the exact payment/deposit evidence interface, so charge-dependent modes remain disabled until reconciled and accepted.
- **Notifications PR #1 (unversioned candidate):** proposed `registerDefinition(event, Definition)`, `submit(event, Intent)`, `status(event,id)`. Map immutable Booking notice intent to registered source/event/resource/revision, opaque authorised audience, definition version, deduplication key/correlation, expiry and bounded approved parameters. No raw email address or personal data in the outbox. Candidate recipient resolution must support the opaque authorised subject or channel reference; refuse a mandatory notice flow if unsupported. Accepted means durable notice custody, not delivered; preserve pending/unknown and check status before replay. No extension of hold or grant of access from delivery. If notices are optional, failure does not roll back a booking.
- **Audit PR #4:** merged; additional target types and measurements are now published. The Audit version 1 target supplies the assertion, receipt and relay boundary used above; no implementation acceptance is implied.

#### Other provider boundaries

The following owners have no accepted versioned root contract for these exchanges. The port types and detailed behaviour are Booking-owned requirements for independent implementation and mocks, not invented provider exports. The approved conceptual identifiers in the register define what provider owners must supply; affected modes remain inactive until their public contracts and bindings are accepted.

| Owner | Required qualification/commitment mapping and failure |
|---|---|
| UUID Generator | Stable opaque UUID as issued by the approved generator; validate returned UUID and uniqueness, reject creation on failure rather than reuse ID. A test generator is isolated only. |
| Logging | Register versioned source diagnostic codes and emit scoped redacted signal with severity, correlation, safe attributes. Bounded fallback health for outage; no recursive logs and no rollback of committed Booking for ordinary diagnostic loss. |
| Integrations | Resolve active scoped connection and capabilities; query external resource at interval/quantity; dispatch stable keyed hold/confirm/change/release/read-back with expected authority revision and prior receipt. Authenticated callbacks independently verify connection, resource, operation, revision and state. No opaque success without a verified resource commitment; keep uncertain action and reconcile. |
| Scheduler | Register Booking's bounded worker handler, trigger elapsed due interval and canonical occurrence identity; verify authorised worker scope, lease and deadline. Scheduler owns timing only. Without it host invokes documented task; expiry admission checks always apply. |
| Workflow | Qualify procedure under exact action, scope, rule revision and fact/prerequisite set, including verified completion/expiry and correlation. A pending/unknown case cannot confirm; no duplicate local workflow engine. |
| Policy | Approved conceptual policy-evaluation and policy-definition-intake evaluate versioned terms and required procedure conditions. Booking supplies declared domain facts, action, current scope and rule/operation revision; use returned qualification and required procedure reference, never grant IAM permissions from a policy result. Missing required qualification refuses the affected operation. |
| Legal Compliance / Privacy | Qualify applicable obligation, exception, permitted action, retention/disclosure and hold instruction by subject, scope, purpose, effective revision and expiry. Verified non-applicability is a positive qualified answer, not provider absence. Apply disposition only with approved instruction; no legal inference or retention fallback that weakens qualified constraints. |
| Facility / Events / Course | Verify owner resource/session and eligibility, permitted period, closures/restrictions/ceiling revision and freshness. Booking owns only the offered capacity within those verified limits; missing fact refuses affected claims. |
| Inventory | Independent stock hold/confirm/change/release/read-back, item/unit/quantity/expiry and idempotent scoped receipt. Never treat a stock position as committed stock; compensate only through Inventory. |
| Membership / Subscription | Qualify scheme entitlement or benefit/quota allocation, with scope, party, quantity, period and revision. Reserve/consume/release only through owner when required; absence is unknown, not membership rejection or implied entitlement. |
| Order | Verify accepted commercial obligation, its exact revision and scope; no ordering, fee or refund calculation in Booking. An order acceptance alone never proves funds. |
| Payment Gateway | Verify owner-issued funds-operation receipt for the exact required obligation, currency/amount (owner's exact decimal representation), operation, scope and freshness; unknown or unmatched evidence cannot confirm. Booking does not collect funds, calculate charges or issue refunds. |

Checkout, Enrolment, Pricing, Process, Help, Localisation, Export, Reporting, Search, Reviews, Time Attendance, Observability, Logistics, Workforce Scheduling and Shopping Basket remain source contributions or consumers, not unconditional import or bootstrap dependencies. Publish minimise-and-authorise projections, use versioned receipts for any configured independently owned obligation, and deny affected modes if their required authority is absent. Preserve native Booking queries, export, help/messages and operational diagnostics independently. No speculative package or peer dependency.

#### Source projections and reciprocal evidence

The following adapter mapping uses existing Booking service operations and committed history only. No new HTTP route, business operation or independent business store. A source query reauthorises the registered consumer service, resource/purpose, installation and tenant, validates current state and returns only permitted fields; no transfer of raw party or payment data. Provider wrappers are pure projections/read-back with bounded deadlines and no callback to the initiating request.

- **Asset ownerEvidence:** map Asset's documented `verify(evidence: OwnerConfirmation,c:CallContext)` using a trusted Booking service context. Resolve evidence.subject booking reservation ID and operation correlation. Read `getReservation`, `getAction` and authorised `getHistory`; confirm that the exact provisional/committed step was durably recorded before outbound dispatch, matches resource, interval, quantity, operation key, owning group, expected source revision and requested action. For reserve, a durable held/pending provisional action can prove intent, not finality. For accept/complete/release/cancel/compensate, attest only the exact durably committed Booking-side intent or completed step actually requested, with its truthful state. Never attest overall reservation confirmation before the Asset receipt; if Asset requires finality rather than the committed provisional step, refuse and leave the action pending for reconciliation. Return verified=true with actual sourceRevision only on exact match; otherwise refuse/unknown using Asset's result conventions. Never let read-back await Asset or create a reservation itself.
- **Attendance activitySource:** owner Booking, type reservation, sourceId reservation ID; sourceRevision decimal encoding of positive Booking revision, sourceSequence that same revision (order within reservation), optional occurrenceId only when an actual series occurrence has that stable ID. The trusted caller maps tenant and owningGroupId via Booking scope. From getReservation emit a current activity only for a verified confirmed or completed reservation with current source facts; cancelled/expired/rejected maps cancelled; held/pending, missing, inaccessible, untrusted or conflicting maps unknown. Set window from verified interval, zone, validUntil from shortest relevant fact/access evidence; omit optional private content. For sourceStanding, map independently authorised getEntitlement result for the exact participant subject, purpose and requested time; only explicit eligible for the requested beneficiary plus current validity covering the requested decision instant permits; a historic/future instant outside the qualified fact window is unknown; cancelled/revoked → ineligible, everything unverified → unknown. Publish source/standing revision changes (including cancellation/amendment) asynchronously to Attendance's applyActivityRevision/applySourceStanding only through the registered trusted source contribution, with effectiveAt and monotonic revision/sequence. Repeated same revision is idempotent; stale/out-of-order triggers source read-back. No participant creation inferred from reservation quantity or unnamed party.
- **Booking entitlement:** getEntitlement provides scoped eligibility for named beneficiaries only; it reports held/pending as not yet eligible (or unknown if unsettled), never confers admission or Auth identity. Include source revision, observation and validity, interval, exact opaque beneficiary ref and quantity; no names or contact. Missing current evidence or disclosure permission returns safe refusal/unknown. Verified confirmation alone does not prove attendance.
- **IAM guest:** provisioned guest-mode contexts are resolved by IAM from independently verified purpose-limited authority. Booking does not issue a general guest-source eligibility token for an unnamed party or hold. Authentication's version-2 target follows ADR-0023 source-supplied eligibility and withdrawal, not a reverse guest-source port. The issuing source checks its current eligibility on every guest operation. Booking must refuse guest operations unless it owns the approved precise scope and current eligibility, and must persist and retry sequenced withdrawals with the source change. A still-existing grant pending acknowledgement cannot allow access after withdrawal.
- **Billing / Reviews / Reporting / Search:** consume authorised existing reservation, outcome, history, measure or offering projections and committed events; Billing receives qualified facts linked to arrangement, Reviews receives eligible experience proof only when explicitly attested, Search receives published minimal offering data. Consumers never reconstruct capacity, eligibility, commercial outcome or identity from raw events. Read-back through source is required for current authoritative use.

The following invariants are normative for the typed bindings above. A verified caller has the composed installation ID; subjectId is null only for anonymous context; guestAuthority is mandatory for guest operations, service reference mandatory for service context. Reject conflicting context; check source and resource scope, operation key, effective interval, source revision and validity before using every fact. `permitted: false` is a verified negative, not uncertainty. A verified commitment must match quantity and interval and include the owner receipt and expiry when held. Payment evidence binds the obligation reference, exact owner amount and currency without arithmetic in Booking. Configuration returns a complete effective rule for offering-scoped reads; absence of a required rule is unavailable, not a local default. `sourceChanges.verify` is required for configured inbound source notifications; a positive delivery is not proof of state: independently verify current authority and revision before mutation, quarantine contradictions, deduplicate event IDs and never sort opaque revisions. `sourceSequence`, where supplied, is monotonic only within the source resource. Caching is advisory: generation-aware invalidation must fence concurrent loads, misses and unverified cache values always recompute; no hit authorises a commitment. `Entitlement` permits eligibility only when beneficiary matches and current validity is known (`observedAt <= now < validUntil`); otherwise return ineligible or unknown as appropriate. Audit/diagnostic definition contributions are Booking-owned declarations mapped to accepted provider catalogues; no runtime self-grant of admission or classification.

#### Owner-source reconciliation and acceptance gates

Architecture PR #191 proposes the Policy catalogue edge and Asset source-evidence dependency correction. The owning provider pull requests explicitly propose target facets for IAM Integration, Configuration, UUID Generator, Logging, Message Queue, Policy, Integrations, Scheduler, Workflow, Legal Compliance, Privacy, Facility, Events, Course, Inventory, Subscription, Order and Payment Gateway, with Asset, Infrastructure, UI and Theme Manager clarifications. Caching PR #2 now matches Booking's 30-second advisory maximum and complete scope/query/revision key. Billing and Audit target contracts are now published; Notifications remains an open candidate. See the Resources entries for immutable reviewed proposals. Target proposals are not accepted providers and must be reviewed and reconciled with their complete owner contracts; keep capability version fields null only where a target public contract remains unpublished; operational acceptance is separate. Membership repository access returned 404, so its owner-side publication cannot be submitted; its approved design remains the authority, and dependent benefit mode cannot activate. No requirement is waived. Infrastructure live UTC-01/APP-03, compatible providers and integrated verification remain distinct acceptance gates; managed Theme Manager composition is not certified. Independent Booking implementation proceeds against these typed boundaries; no positive local substitute or merged target documentation constitutes G3/G4 or a production release.

Booking owns diagnostic source event IDs, operation and occurrence facts; map warning to Logging warn, submit only approved attributes and independently qualified policies. A filtered or pending result is not a committed diagnostic; never undo a Booking commit for ordinary diagnostic loss. Outbox claims carry the actual committed checkpoint, evidence, classification and purpose, with occurredAt no later than committedAt; verify returned eventId and custody before marking the source checkpoint. A provider checkpoint disposition cannot replace Booking's own durable checkpoint. If custody is unknown, retry the exact claim. Billing evidence must bind owner-issued arrangementId/itemKey, exact quantity and unit, attestation and current disclosure references; a received or held record is not a finalised charge, and accepted evidence alone is not payment. No synthetic amounts or source facts; if the selected flow cannot map its source evidence to an authorised arrangement, refuse the affected flow.

## Client and server functions

### Common input and result rules (design §3.1)

Trusted caller context is server-established principal/service, tenant, owning/acting group, delegation, assurance/recency, purpose and correlation; never accepted from an untrusted body. Command metadata: idempotency key (opaque 1–128 ASCII token), expected revision for updates, optional correlation; client never sets final state or authority. Query filter: offering/pool/booking/series ID, interval overlap, allowed state/category, authorised party (restricted), scope and search term ≤120; stable sort by start/createdAt then ID, opaque scope/filter-bound cursor, page default 25 max 100. Search availability by offering, range, quantity and optional category/location refs; results list eligible intervals/bundles, disclosed capacity, time/zone, source/rule revision, observedAt and completeness; partial/unknown explicitly distinguished from empty. Query views expose only allowed fields; no public guest data. Every mutation returns verified aggregate revision, action ID, outcome (committed/rejected/pending/unknown), state, safe reasons, expiry if applicable and outstanding owner steps; pending includes poll reference. Replay reauthorises current disclosure.

Inputs reference §2 models; create inputs omit generated fields, update inputs allow only explicitly mutable domain fields. A hold request supplies offeringId, zoned interval, positive quantity, party refs and any required terms acceptance reference. A confirm request supplies reservationId and verified prerequisite refs or asks Booking to obtain them. Change supplies new interval/quantity/beneficiary or bundle preference, terms acceptance and reason where applicable. Cancellation supplies reason code and optional bounded note, never arbitrary charge. Series request includes hold request plus pattern/mode; waitlist request includes acceptable range/alternatives. Supply input contains poolId, windows, units, source/version; provider change includes connectionRef, resource scope and expected authority revision. Evidence input includes source-backed §2.4 (Owned information) fields; reconcile input action ID and authorised reason, cannot force success. Bulk operations limited to series and import; all per-item results explicit.

### Booking-owned public TypeScript definitions

The following are target exported declarations from `@nuxt-layers/booking/contracts` (also re-exported from the core). They describe JSON-compatible values; binary export/import uses streams as specified. Readonly output values are snapshots, not live mutable stores. All IDs are opaque strings; owned IDs are UUIDs. External IDs are opaque owner-issued identifiers, not necessarily UUIDs. No type confers access. Runtime validation rejects unknown input fields, invalid enum members and out-of-range values; optional fields are omitted rather than set to null unless explicitly nullable. String instants are UTC ISO 8601, millisecond precision or better; ranges are half-open. All count/quantity/revision fields are safe integers. In interfaces below, `Ref` and `Scope` represent Booking's boundary projections, not a replacement for another owner's public types.

```ts
export type ID = string
export type Instant = string
export type Revision = number
export type Scope = { tenantId: ID; ownerGroupId: ID }
export type Ref = { source: string; type: string; id: ID; scope: Scope; revision?: string }
export type Interval = { start: Instant; end: Instant }
export type ZonedInterval = Interval & {
  zone: string; localStart: string; localEnd: string
  startOffset: string; endOffset: string; ruleProvenance: string
}
export type RequestedInterval = {
  zone: string; localStart: string; localEnd: string
  startOffset?: string; endOffset?: string
  startFold?: 'earlier'|'later'; endFold?: 'earlier'|'later'
}
export type Caller = {
  installationId: ID; tenantId: ID; subjectId: ID|null; kind: 'anonymous'|'person'|'guest'|'service'; assurance: {
    level: string; phishingResistant: boolean; authenticatedAt?: Instant; phishingResistantAt?: Instant
  }; actingGroupId?: ID; delegation?: Ref; service?: Ref; purpose: string;
  guestAuthority?: { reference: Ref; operations: readonly string[]; resource: Ref; validUntil: Instant }
  correlationId?: string
}
export type Resource = Scope & { type: string; id: ID; purpose: string }
export type BookingAccessResource = Resource & { owner: 'booking'; type: 'booking'; objectKind: 'offering'|'pool'|'reservation'|'series'|'waitlist-entry'|'action'|'scope-projection'; sourceRevision?: Revision }
export type BookingPermissionDeclaration = { name: BookingPermission; resourceType: 'booking'; description: string; risk: 'low'|'medium'|'high'|'critical'; effect: 'view'|'change'; scopes: readonly string[]; publicEligible: boolean; guestEligible: boolean; delegationEligible: boolean }
export type Revisioned = Scope & {
  id: ID; revision: Revision; createdAt: Instant; updatedAt: Instant
}
export type Command = { idempotencyKey: string; correlationId?: string }
export type Change = Command & { expectedRevision: Revision }
export type Filter = {
  offeringId?: ID; poolId?: ID; reservationId?: ID; seriesId?: ID
  overlap?: Interval; state?: ReservationState; category?: ID; party?: Ref
  scope?: Scope; search?: string; cursor?: string; limit?: number
}
export type Page<T> = { items: readonly T[]; nextCursor?: string; observedAt: Instant;
  coverage: 'complete'|'partial'|'unknown'; snapshotRevision?: string }
export type ReservationState = 'held'|'pending'|'confirmed'|'cancelled'|'expired'|'rejected'|'completed'
export type OfferingState = 'draft'|'published'|'suspended'|'retired'
export type PoolState = 'active'|'frozen'|'retired'
export type WaitlistState = 'queued'|'offered'|'accepted'|'declined'|'expired'|'withdrawn'
export type ActionState = 'accepted'|'running'|'waiting'|'succeeded'|'rejected'|'uncertain'|'compensating'
export type Step = { owner: string; obligation: string; state: 'requested'|'verified'|'refused'|'unknown'|'releasing'|'released'; receipt?: Ref }
export type Certainty = 'committed'|'rejected'|'pending'|'unknown'
export type BookingError = { code: BookingErrorCode; messageKey: string; outcome: Certainty;
  correlationId?: string; actionId?: ID; retryAfterSeconds?: number;
  field?: string; currentRevision?: Revision; expiresAt?: Instant }
export type Result<T> = { ok: true; value: T } | { ok: false; error: BookingError }
export type Receipt<T> =
  | { outcome: 'committed'; actionId: ID; value: T; revision: Revision; steps: readonly Step[] }
  | { outcome: 'rejected'; actionId?: ID; error: BookingError; lastVerified?: T }
  | { outcome: 'pending'|'unknown'; actionId: ID; poll: string; lastVerified?: T; holdUntil?: Instant; steps: readonly Step[] }
export type Condition = { owner: string; factType: string; reference: Ref;
  validDuring?: Interval; operations: readonly string[] }
export type VerifiedFact = { reference: Ref; observedAt: Instant; validDuring?: Interval;
  outcome: 'verified'|'refused'|'pending'|'unknown'; operationKey?: string }
export type PoolAlternative = { poolId: ID; quantityFactor: number }
export type OfferingFields = { name: string; description: string; category: ID;
  visibility: 'public'|'restricted'; zone: string;
  requirements: readonly (readonly PoolAlternative[])[]; policyRef: Ref }
export type Offering = Revisioned & OfferingFields & { status: OfferingState; ruleRevision: Revision }
export type OfferingView = { id: ID; name: string; description: string; category: ID;
  zone: string; revision: Revision; visibility: 'public'|'restricted';
  status?: OfferingState; scope?: Scope; requirements?: OfferingFields['requirements']; ruleSummary?: Partial<Rules> }
export type Pool = Revisioned & { label: string; resourceRef?: Ref; unit: string;
  authority: 'native'|'external'; status: PoolState; authorityRevision: Revision }
export type Pattern = { frequency: 'daily'|'weekly'|'monthly'; interval: number;
  weekdays?: readonly (1|2|3|4|5|6|7)[]; monthDay?: number;
  localStart: string; zone: string; fold?: 'earlier'|'later';
  end: { count: number } | { date: string }; exceptions?: readonly string[] }
export type SupplyInput = { window: Interval | { pattern: Pattern; durationMinutes: number };
  capacity: number; kind: 'opening'|'ceiling'|'blackout'; sourceRef?: Ref }
export type Supply = Revisioned & SupplyInput & { poolId: ID }
export type Rules = {
  minLeadMinutes: number; maxAdvanceDays: number; cutOffMinutes: number;
  slotMinutes: number; minDurationMinutes: number; maxDurationMinutes: number;
  bufferBeforeMinutes: number; bufferAfterMinutes: number;
  minQuantity: number; maxQuantity: number; activeHoldLimit: number;
  quotaLimit?: number; quotaWindowDays: number; holdSeconds: number;
  confirmationMode: 'manual'|'automatic'; cancellationCutoffMinutes: number;
  amendmentCutoffMinutes: number; guestEnabled: boolean; recurringEnabled: boolean;
  waitlistEnabled: boolean; outcomeEnabled: boolean; recurrenceMaxOccurrences: number;
  recurrenceHorizonDays: number; waitlistOfferSeconds: number; waitlistLimit: number;
  noShowGraceMinutes: number; reminderLeadMinutes?: number;
  requiredConditions: readonly Condition[]
}
export type RuleView = { offeringId: ID; revision: Revision; effectiveFrom: Instant;
  effectiveTo?: Instant; settings: Rules; termsRef?: Ref; provenance: readonly Ref[] }
export type Parties = { beneficiary?: Ref; responsible: Ref; guestContactRef?: Ref }
export type HoldInput = { offeringId: ID; interval: RequestedInterval; quantity: number;
  parties: Parties; termsAcceptance?: Ref; bundlePreference?: readonly ID[] }
export type AvailabilityFilter = { offeringId?: ID; range: Interval; quantity: number;
  category?: ID; location?: Ref; cursor?: string; limit?: number }
export type Availability = { offeringId: ID; interval: ZonedInterval; available: 'available'|'unavailable'|'unknown';
  remaining?: number; bundle?: readonly PoolAlternative[]; observedAt: Instant;
  freshness: 'current'|'stale'|'unknown'; ruleRevision: Revision; sourceRevision?: string }
export type AllocationView = { poolId: ID; occupiedInterval: Interval; quantity: number;
  state: 'held'|'pending'|'confirmed'|'released'|'expired'; authorityRevision: Revision; externalReceipt?: Ref }
export type Reservation = Revisioned & {
  offeringId: ID; interval: ZonedInterval; quantity: number; state: ReservationState;
  requester?: Ref; beneficiary?: Ref; responsible?: Ref; ruleRef: Ref;
  sourceFacts?: readonly VerifiedFact[]; holdUntil?: Instant; seriesId?: ID; occurrenceKey?: string;
  pendingActionId?: ID; attention: 'normal'|'attention-required';
  cancellationReason?: string; outcomeRefs?: readonly Ref[];
  allocations?: readonly AllocationView[]; permittedActions: readonly string[]
}
export type History = { revision: Revision; priorRevision?: Revision; actionId: ID; occurredAt: Instant;
  state: ReservationState; previousState?: ReservationState; actor?: Ref; ruleRef: Ref;
  outcome: Certainty; interval?: ZonedInterval; quantity?: number }
export type Prerequisites = { prerequisiteRefs?: readonly Ref[]; termsAcceptance?: Ref }
export type Amendment = { interval?: RequestedInterval; quantity?: number; beneficiary?: Ref;
  bundlePreference?: readonly ID[]; termsAcceptance?: Ref; reason?: string }
export type OutcomeInput = { type: 'check-in'|'service-completed'|'no-show'|'not-delivered'|'unknown';
  observedAt: Instant; sourceRef: Ref; certainty: 'attested'|'unknown'; supersedes?: Ref; reason?: string }
export type OutcomeEvidence = Revisioned & OutcomeInput & { reservationId: ID }
export type ItemResult = { key: string; id?: ID; outcome: Certainty; error?: BookingError; actionId?: ID; revision?: Revision }
export type Series = Revisioned & { offeringId: ID; pattern: Pattern; quantity: number;
  mode: 'all-or-none'|'partial'; state: 'active'|'closed'|'cancelled'; occurrences: readonly ItemResult[] }
export type SeriesSelection = { scope: 'one'|'this-and-future'; occurrenceKey: string } | { scope: 'all-future' }
export type WaitlistInput = { offeringId: ID; desiredWindow: Interval; quantity: number;
  parties: Parties; alternatives?: readonly ID[] }
export type WaitlistEntry = Revisioned & { offeringId: ID; desiredWindow: Interval; quantity: number;
  joinedAt: Instant; expiresAt: Instant; state: WaitlistState; offerReservationId?: ID; offerExpiresAt?: Instant }
export type Action = Revisioned & { operation: string; state: ActionState; certainty: Certainty;
  target?: Ref; deadline: Instant; lastVerifiedState?: ReservationState; steps: readonly Step[];
  items?: readonly ItemResult[]; resultRef?: Ref; nextAttemptAt?: Instant }
export type AuthorityChange = { mode: 'native'|'external'; connectionRef?: Ref; externalResourceId?: string;
  expectedAuthorityRevision: Revision; procedureRef: Ref }
export type MeasuresFilter = { period: Interval; zone: string; grain: 'day'|'week'|'month';
  dimensions: readonly ('offering'|'pool'|'category'|'channel'|'tenant'|'group')[];
  filter?: Filter }
export type Measure = { name: string; period: Interval; dimensions: Readonly<Record<string,string>>;
  value: number|null; unit: string; numerator?: number; denominator?: number; unknownCount: number }
export type Measures = { rows: readonly Measure[]; observedAt: Instant; coverage: Page<never>['coverage']; zone: string; filter: MeasuresFilter }
export type ExportRequest = { projection: 'offerings'|'reservations'|'history'|'capacity'|'report'|'own-calendar';
  fields: readonly string[]; filter: Filter; format: 'csv'|'json'|'ics'; measures?: MeasuresFilter }
export type ImportRecord = { originalId: ID; entity: 'offering'|'pool'|'supply'|'reservation'|'history'|'series'|'waitlist'|'outcome';
  value: Offering|Pool|Supply|Reservation|History|Series|WaitlistEntry|OutcomeEvidence }
export type ImportRequest = { schemaVersion: 1; source: Ref; cutoverRef?: Ref; records: readonly ImportRecord[] }
export type Job = Revisioned & { kind: 'import'|'export'; format: 'csv'|'json'|'ics';
  state: 'queued'|'running'|'complete'|'partial'|'failed'|'cancelled'; expiresAt: Instant;
  snapshotRevision?: string; itemResults: readonly ItemResult[] }
export type Download = { kind: 'status'; job: Job } | { kind: 'stream'; job: Job;
  contentType: string; filename: string; body: ReadableStream<Uint8Array> }
export type Entitlement = { reservationId: ID; scope: Scope; beneficiary?: Ref; quantity: number; interval: Interval;
  eligibility: 'eligible'|'ineligible'|'unknown'; state: ReservationState; revision: Revision; observedAt: Instant; validUntil?: Instant; purpose: string }
export type SourceChange = { schemaVersion: 1; eventId: ID; source: string; kind: string; resource: Ref; revision: string; sourceSequence?: number;
  occurredAt: Instant; effectiveAt: Instant; operationKey?: string; facts: readonly QualifiedFact[] }
export type Disposition = { decisionRef: Ref; subject: Ref; scope: Scope; action: 'erase'|'de-identify'|'correct'|'retain'; correctionRef?: Ref }
export type IntakeReceipt = { state: 'accepted'|'duplicate'|'quarantined'; reference: ID }
export type WorkResult = { items: readonly ItemResult[]; remaining: boolean; observedAt: Instant }
export type Health = { observedAt: Instant; features: readonly { feature: string;
  status: 'ready'|'degraded'|'unavailable'; dependencyClass?: string }[];
  backlog: number; expiryLagSeconds: number; oldestPendingSeconds: number; recovery: 'ready'|'frozen'|'reconciling' }
```

All externally visible protected methods take a trusted server caller as first argument. HTTP creates this context through the bound resolver, never from the JSON body. Only the authorised service's internal entry point accepts a caller object; do not expose it to clients. The following signatures use `Q<T> = Promise<Result<T>>` for queries and `M<T> = Promise<Receipt<T>>` for commands. A failed validation or denial before admission emits a rejected result with no action required; a post-dispatch uncertain outcome retains the action identity. Mandatory steps and fields are subject to the permissions and source certainty rules below.

```ts
export interface BookingService {
  listOfferings(c: Caller, i: Filter): Q<Page<OfferingView>>
  getOffering(c: Caller, i: { id: ID }): Q<OfferingView>
  createOffering(c: Caller, i: Command & OfferingFields): M<Offering>
  updateOffering(c: Caller, i: Change & { id: ID; patch: Partial<OfferingFields> }): M<Offering>
  changeOfferingStatus(c: Caller, i: Change & { id: ID; status: OfferingState; reason: string }): M<Offering>
  listPools(c: Caller, i: Filter): Q<Page<Pool>>
  createPool(c: Caller, i: Command & { label: string; unit: string; resourceRef?: Ref }): M<Pool>
  updatePool(c: Caller, i: Change & { id: ID; label?: string; status?: PoolState }): M<Pool>
  listSupply(c: Caller, i: Filter & { poolId: ID }): Q<Page<Supply>>
  replaceSupply(c: Caller, i: Change & { poolId: ID; effectiveWindow: Interval; records: readonly SupplyInput[] }): M<{ poolId: ID; revision: Revision; impactActionId?: ID }>
  getRules(c: Caller, i: { offeringId: ID; effectiveAt?: Instant }): Q<RuleView>
  changeRules(c: Caller, i: Change & { offeringId: ID; effectiveFrom: Instant; settings: Partial<Rules>; termsRef?: Ref }): M<RuleView>
  searchAvailability(c: Caller, i: AvailabilityFilter): Q<Page<Availability>>
  requestHold(c: Caller, i: Command & HoldInput): M<Reservation>
  createBooking(c: Caller, i: Command & HoldInput & Prerequisites): M<Reservation>
  confirmReservation(c: Caller, i: Change & { reservationId: ID } & Prerequisites): M<Reservation>
  getReservation(c: Caller, i: { id: ID }): Q<Reservation>
  listReservations(c: Caller, i: Filter): Q<Page<Reservation>>
  getHistory(c: Caller, i: { id: ID; cursor?: string; limit?: number }): Q<Page<History>>
  amendReservation(c: Caller, i: Change & { reservationId: ID; amendment: Amendment }): M<Reservation>
  cancelReservation(c: Caller, i: Change & { reservationId: ID; reason: string; note?: string }): M<Reservation>
  completeReservation(c: Caller, i: Change & { reservationId: ID; evidenceRefs?: readonly Ref[] }): M<Reservation>
  recordOutcome(c: Caller, i: Change & { reservationId: ID; evidence: OutcomeInput }): M<OutcomeEvidence>
  createSeries(c: Caller, i: Command & HoldInput & { pattern: Pattern; mode: Series['mode']; acceptPartial?: boolean }): M<Series>
  listSeries(c: Caller, i: Filter): Q<Page<Series>>
  getSeries(c: Caller, i: { id: ID }): Q<Series>
  changeSeries(c: Caller, i: Change & { seriesId: ID; selection: SeriesSelection; pattern?: Pattern; amendment?: Amendment; acceptPartial?: boolean }): M<Series>
  cancelSeries(c: Caller, i: Change & { seriesId: ID; selection: SeriesSelection; reason: string }): M<Series>
  joinWaitlist(c: Caller, i: Command & WaitlistInput): M<WaitlistEntry>
  listWaitlist(c: Caller, i: Filter): Q<Page<WaitlistEntry>>
  withdrawWaitlist(c: Caller, i: Change & { entryId: ID; reason?: string }): M<WaitlistEntry>
  respondToOffer(c: Caller, i: Change & { entryId: ID; response: 'accept'|'decline' } & Prerequisites): M<WaitlistEntry>
  changeAuthority(c: Caller, i: Change & { poolId: ID } & AuthorityChange): M<Pool>
  getAction(c: Caller, i: { id: ID }): Q<Action>
  listExceptions(c: Caller, i: Filter): Q<Page<Action>>
  reconcileAction(c: Caller, i: Change & { actionId: ID; reason: string }): M<Action>
  cancelAction(c: Caller, i: Change & { actionId: ID }): M<Action>
  queryMeasures(c: Caller, i: MeasuresFilter): Q<Measures>
  startExport(c: Caller, i: Command & ExportRequest): M<Job>
  downloadExport(c: Caller, i: { id: ID }): Q<Download>
  stageImport(c: Caller, i: Command & ImportRequest): M<Job>
  commitImport(c: Caller, i: Change & { jobId: ID; cutoverRef: Ref }): M<Job>
  getEntitlement(c: Caller, i: { reservationId: ID; purpose: string; beneficiary?: Ref }): Q<Entitlement>
  exportSubject(c: Caller, i: { subject: Ref; scope: Scope; decisionRef: Ref }): Q<Page<Reservation|WaitlistEntry|OutcomeEvidence|History>>
  applyDisposition(c: Caller, i: Command & Disposition): M<{ affected: number; receipt: Ref }>
  acceptSourceChange(c: Caller, i: SourceChange): Q<IntakeReceipt>
  processDue(c: Caller, i: { limit?: number }): Q<WorkResult>
  relayEvents(c: Caller, i: { limit?: number }): Q<WorkResult>
  health(c: Caller): Q<Health>
}
type Q<T> = Promise<Result<T>>
type M<T> = Promise<Receipt<T>>
```

For HTTP, path IDs bind the corresponding typed field and are not repeated in the body; getRules and listSupply use path ID plus query. Idempotency-Key header supplies idempotencyKey for command routes; expectedRevision is in JSON body. Queries use URL-encoded typed filters (structured filters serialised as JSON values); reject ambiguous duplicate parameters. Successful reads return the Result value; committed commands return the Receipt; accepted pending/unknown commands return Receipt and Location polling URL. HTTP problems use the safe BookingError extensions (code, messageKey, outcome and actionId if disclosable). Internal service errors are Result/Receipt failures, not raw provider exceptions. A lost response requires same-key replay or authorised read-back; do not issue a new command key for the same intent. No public HTTP for internal methods.

Fields not authorised for disclosure must be absent; public offering projection is explicitly limited to id, name, description, category, zone, visibility, revision and safe rule summary; public capacity omits pool/bundle details and count when restricted. Reservation records never expose raw contact. The guest contact reference is received from verified IAM/approved contact channel, never a raw secret; route input cannot establish ownership. New offering/pool scope follows the verified acting group and tenant; bookings follow the offering's controlling group and verified access to that owner scope, not a body-provided tenant. Reason and note are plain text bounded to 120 and 2,000 characters respectively; reject unsupported fields and inconsistent recurrence selection. A partial series requires explicit acceptPartial=true before commitments. Import validation additionally checks the authoritative field and type catalogue and staging rules; no arbitrary state mutation through a patch. These concrete Booking-specific names, encodings and bounds are target interface decisions for owner review, not assertions about implementation or other providers.


```ts
export type BookingErrorCode = 'booking.invalid-input' | 'booking.invalid-time' | 'booking.invalid-rule' | 'booking.invalid-import' | 'booking.unauthenticated' | 'booking.forbidden' | 'booking.insufficient-assurance' | 'booking.disabled' | 'booking.unsupported' | 'booking.not-available' | 'booking.quota-exceeded' | 'booking.ineligible' | 'booking.stale-revision' | 'booking.idempotency-conflict' | 'booking.invalid-state' | 'booking.hold-expired' | 'booking.deadline-passed' | 'booking.change-restricted' | 'booking.prerequisite-pending' | 'booking.authority-unknown' | 'booking.reconciliation-required' | 'booking.source-unavailable' | 'booking.time-untrusted' | 'booking.configuration-unavailable' | 'booking.audit-unavailable' | 'booking.storage-unavailable' | 'booking.rate-limited' | 'booking.limit-exceeded' | 'booking.invalid-provider-evidence' | 'booking.import-conflict' | 'booking.unexpected'
export type BookingEventType = 'booking.offering-changed' | 'booking.supply-changed' | 'booking.rules-changed' | 'booking.authority-changed' | 'booking.held' | 'booking.confirmed' | 'booking.amended' | 'booking.cancelled' | 'booking.expired' | 'booking.completed' | 'booking.outcome-recorded' | 'booking.outcome-corrected' | 'booking.series-changed' | 'booking.waitlist-changed' | 'booking.offer-issued' | 'booking.reconciliation-required' | 'booking.reconciled' | 'booking.disposition-applied'
export type BookingPermission = 'booking:discover' | 'booking:reserve' | 'booking:confirm' | 'booking:read' | 'booking:change' | 'booking:cancel' | 'booking:history' | 'booking:recur' | 'booking:waitlist' | 'booking:waitlist_read' | 'booking:manage_offerings' | 'booking:manage_supply' | 'booking:manage_rules' | 'booking:outcome' | 'booking:entitlement_read' | 'booking:manage_authority' | 'booking:reconcile' | 'booking:action_control' | 'booking:action_read' | 'booking:report' | 'booking:export' | 'booking:import' | 'booking:privacy' | 'booking:source_intake' | 'booking:worker' | 'booking:operate'
export declare const BOOKING_PERMISSIONS: readonly BookingPermission[]
export declare const BOOKING_EVENT_TYPES: readonly BookingEventType[]
export declare const BOOKING_ERROR_CODES: readonly BookingErrorCode[]
export interface BookingSchema<T> { parse(input: unknown): T; safeParse(input: unknown): { success: true; data: T } | { success: false; error: BookingError } }
export declare const bookingSchemas: { readonly [K in keyof BookingService]: BookingSchema<Parameters<BookingService[K]> extends [Caller, infer I] ? I : undefined> } & { event: BookingSchema<BookingEvent>; settings: BookingSchema<Rules> }
```
Schema parsing validates the serialisable input shape (health accepts undefined); it does not perform IAM, provider or capacity checks. Each operation separately enforces all authoritative checks. The compiled public schemas and declarations must agree with these target definitions; no requirement to import a private validation library.

### HTTP operations (design §3.2)

Protected routes under /api/booking/v1; GET is read-only. Permission suffixes below use booking. prefix. Public access means anonymous only to explicitly published fields via scoped public-access decision; all other calls require trusted IAM. Internal worker calls have no public HTTP endpoint. HTTP input: path IDs, bounded JSON body for commands, encoded query filters/cursors; response 200 for reads and committed changes, 201 for durable new entity, 202 for pending/unknown accepted action with poll location, 400 validation, 401 unauthenticated, 403/404 indistinguishable inaccessible resource as appropriate, 409 conflict/stale, 429 limit, 503 unavailable. Unknown commit is returned with action reference when known; clients read back/replay same key, never infer rejection from HTTP. RFC 9457 safe error projection where HTTP errors used. Reject unsupported versions/content types and extra fields, max body 256 KiB except bounded staged import; enforce direct API procedural prerequisites through API Gateway and Booking itself.

| Typed operation | HTTP method and path | Permission | Input → Output |
|---|---|---|---|
| listOfferings | GET /offerings | discover | Filter → page of scoped offering views |
| getOffering | GET /offerings/:id | discover | ID → scoped offering and allowed rule summary |
| createOffering | POST /offerings | manage-offerings | Offering fields → draft offering |
| updateOffering | PATCH /offerings/:id | manage-offerings | Mutable fields + revision → revised offering |
| changeOfferingStatus | POST /offerings/:id/status | manage-offerings | Target lifecycle state + revision/reason → result |
| listPools | GET /pools | manage-supply | Filter → scoped pool views |
| createPool | POST /pools | manage-supply | Pool fields → native active pool |
| updatePool | PATCH /pools/:id | manage-supply | Label/status, expected revision → revised pool |
| listSupply | GET /pools/:id/supply | manage-supply | Interval/filter → supply and capacity impact |
| replaceSupply | PUT /pools/:id/supply | manage-supply | Bounded complete effective-window revision + supply records → revised supply, impact action |
| getRules | GET /offerings/:id/rules | manage-rules | ID/effectiveAt → effective rules and provenance |
| changeRules | POST /offerings/:id/rules | manage-rules | Validated settings change through Configuration, effective time, expected revision → applied/pending receipt |
| searchAvailability | GET /availability | discover | Availability filter → advisory page |
| requestHold | POST /reservations/holds | reserve | Hold request → held/conflict/pending |
| createBooking | POST /reservations | reserve + confirm | Hold + confirmation prerequisites → confirmed/held/pending/rejected |
| confirmReservation | POST /reservations/:id/confirm | confirm | Hold ID, revision, prerequisite refs → result |
| getReservation | GET /reservations/:id | read | ID → scoped current view and permitted actions |
| listReservations | GET /reservations | read | Filter → page of scoped reservations |
| getHistory | GET /reservations/:id/history | history | ID, cursor → authorised revisions and outcomes |
| amendReservation | POST /reservations/:id/amend | change | Change request → committed change or retained original and pending/conflict |
| cancelReservation | POST /reservations/:id/cancel | cancel | Cancellation request → cancellation or pending |
| completeReservation | POST /reservations/:id/complete | outcome | ID, evidence refs, revision → lifecycle completion |
| recordOutcome | POST /reservations/:id/outcomes | outcome | Attestation/correction → versioned evidence |
| createSeries | POST /series | recur + reserve | Series request → series and each occurrence result |
| listSeries | GET /series | read | Filter → scoped series page |
| getSeries | GET /series/:id | read | ID → series/occurrence views |
| changeSeries | POST /series/:id/amend | recur + change | Scope of change, pattern/occurrence and revision → item results |
| cancelSeries | POST /series/:id/cancel | recur + cancel | Scope of cancellation and revision → item results |
| joinWaitlist | POST /waitlist | waitlist | Entry request → queued entry |
| listWaitlist | GET /waitlist | waitlist-read | Filter → authorised entry page |
| withdrawWaitlist | POST /waitlist/:id/withdraw | waitlist | Entry ID/revision → withdrawn/release result |
| respondToOffer | POST /waitlist/:id/respond | waitlist + confirm (accept) | Accept/decline, revision, prerequisite refs → normal hold confirmation or closed entry |
| changeAuthority | POST /pools/:id/authority | manage-authority | Mode, mapping, revision, procedure ref → cutover action |
| getAction | GET /actions/:id | action-read | ID → scoped certainty/progress/item results |
| listExceptions | GET /exceptions | reconcile | Scope/status/filter → pending actions, discrepancy and affected resources |
| reconcileAction | POST /actions/:id/reconcile | reconcile | ID, revision/reason → read-back/compensation result |
| cancelAction | POST /actions/:id/cancel | action-control | ID/revision → stopped/compensating/too-late |
| queryMeasures | GET /reports | report | Period, grain/dimensions/filter → scoped aggregates and freshness |
| startExport | POST /exports | export | Projection, filters, CSV/JSON or authorised own-calendar ICS → job |
| downloadExport | GET /exports/:id | export | Job ID → authorised stream or job state |
| stageImport | POST /imports | import | Versioned JSON, source/cutover context → validation job |
| commitImport | POST /imports/:id/commit | import | Validated job revision, approved cutover reference → per-item receipts |
| getEntitlement | GET /reservations/:id/entitlement | entitlement-read | ID, permitted purpose, optional exact beneficiary reference → current scoped beneficiary, quantity, eligibility, state/version; no payment details |
| exportSubject / applyDisposition | Not public HTTP; Privacy service | privacy | Verified subject/scope or approved disposition → scoped data/receipt |
| acceptSourceChange | Not public HTTP; authenticated source intake | source-intake | Versioned source event → accepted/duplicate/quarantined receipt |
| processDue / relayEvents | Not public HTTP; worker | worker | Bounded due batch / claim and delivery checkpoint → item status |
| health | GET /health | operate | Scoped dependency/readiness and backlog status, no private data |

Import stages versioned Booking JSON only, up to 1,000 records/10 MiB per job, validates scope, source provenance, references, chronology, unique original IDs, overlap and all supported fields; no authority transfer by import. Commit historical records without active claims or, during frozen controlled cutover, reconcile all live claims before activation; reject conflicting/unverified items, return item result and stable ID mapping. CSV/JSON export of offerings, reservations, history, capacity and report projections uses explicit fields, filter, as-of, schema version, source provenance and safe spreadsheet escaping; no secrets or hidden parties. Stream authorised snapshot or job up to 100,000 rows, expire result after 24 hours and reauthorise download; cancel/erase staged data. No arbitrary filesystem path or remote URL input.

### Stable errors (design §3.3 (Stable errors))

Booking owns the following stable source codes, prefixed booking.; message reference booking.error.<suffix> for each. Use error-normalisation schema 1, explicit trusted code extraction, safe public projection and separate diagnostic projection. Never expose raw dependency text, stack, private resource ID or policy details. Map categories through the compatible normalisation contract; caller supplies known rejected/committed or unknown outcome rather than guessing.

| Code suffix | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| invalid-input, invalid-time, invalid-rule, invalid-import | Invalid fields, time fold/gap, policy or import; validation | Rejected; correct input | Approved field key only |
| unauthenticated, forbidden, insufficient-assurance | Missing principal, scope or assurance; authentication/authorisation | Rejected; authenticate/step up, otherwise no retry | Generic inaccessible resource |
| disabled, unsupported | Feature off or operation unsupported; conflict | Rejected; change enabled mode/operation | Feature label only |
| not-available, quota-exceeded, ineligible | Capacity/quantity or authoritative eligibility refused; conflict | Rejected; search alternatives or correct prerequisites | Do not reveal other bookings or protected reasons |
| stale-revision, idempotency-conflict, invalid-state | Concurrent change, mismatched retry, illegal transition; conflict | Rejected; refresh or use correct key | Safe current revision only when authorised |
| hold-expired, deadline-passed, change-restricted | Deadline or accepted rule prohibits action; conflict | Rejected; new request or authorised review | Expiry/deadline if visible |
| prerequisite-pending, authority-unknown, reconciliation-required | Required external evidence absent or uncertain; unavailable/conflict as applicable | Pending/unknown; poll action, never blind retry | Safe action reference/status |
| source-unavailable, time-untrusted, configuration-unavailable, audit-unavailable, storage-unavailable | Required fact, time, policy, evidence or storage unavailable; unavailable | Rejected before dispatch or unknown if possibly committed; retry same key/read back | Generic dependency class only |
| rate-limited, limit-exceeded | Request or workload exceeds bound; rate limit/validation | Rejected; retry after advertised delay or narrow request | Safe limit |
| invalid-provider-evidence, import-conflict | Untrusted/contradictory result or import overlap; conflict | Quarantined/no new confirmation; reconcile | No provider payload |
| unexpected | Unclassified/internal error | Unknown if dispatch/commit possible; safe read-back | Generic message, opaque correlation |

### Events, reports and discovery (design §3.4 (Events, reports and discovery))

Events use versioned source-owned identifiers booking.<event> (version 1), immutable event ID, aggregate ID/type/revision, tenant/owner, occurredAt, effectiveAt where different, correlation/causation, actor/service refs as appropriate, policy/source revision and minimal state/quantity/interval changes. No guest contact, tokens, payment data or arbitrary provider text. Publish after source transaction via durable outbox to Message Queue; acknowledge only custody, not downstream effect. At-least-once delivery, dedup by event ID and source revision, source commit order per aggregate (transport delivery is unordered); on gap fetch authorised current source state/history, do not regress. Preserve replay checkpoints and honour withdrawal/retention; reprocessing never issues duplicate commercial effect.

| Event suffix | Committed trigger / additional facts |
|---|---|
| offering-changed, supply-changed, rules-changed, authority-changed | Effective revision, scoped resource and affected interval; authority change includes checkpoint |
| held, confirmed, amended, cancelled, expired, completed | Reservation transition; allocation quantity, old/new interval or release, accepted rule, expiry where applicable |
| outcome-recorded, outcome-corrected | Evidence reference, type, certainty and superseded revision |
| series-changed, waitlist-changed, offer-issued | Series/entry reference, occurrence/offer IDs and status; no private party list |
| reconciliation-required, reconciled | Action reference, last verified state, unresolved/verified step status |
| disposition-applied | Scoped disposition reference and affected record counts, no erased personal fields |

Consume authenticated versioned source changes for resource restrictions, event/session cancellation, entitlements/procedures, commercial commitments, attendance corrections and provider state. Accept only configured owner and scope; duplicate no effect, older revision ignored, gap/contradiction quarantined until read-back. Notifications receives minimised notice intent for hold/confirmation, approval, reminder, cancellation, waitlist offer and service change; delivery status separate, never revives hold. Reminders use configured lead time and one occurrence/notice key; suppress after cancellation/expiry and recheck before dispatch.

Native reports: count confirmed/cancelled/expired/completed/no-show reservations, held and committed units, offered unit-time and occupied unit-time, utilisation (occupied confirmed unit-time / offered unit-time, null when denominator zero), lead time (confirmation to start), cancellation lead time, waitlist conversion (accepted offers / issued offers), pending age and conflicts. Report historical state as of selected period, interval intersection for unit-time, count each occurrence once, exclude series templates and unknown external/attendance facts or label incomplete. Group by authorised offering/pool/category/channel, tenant/group and local day/week/month; include numerator/denominator, zone, filters, observation time, coverage and unknown counts. Distinguish operational from financial reports. Native CSV/JSON export; Reporting may consume versioned scoped queries. Search receives only approved minimised offering projection (source ID/version, display label, category, visibility, permitted location/locale and withdrawal); never private party lists, capacity commitments or exact private counts. Reauthorise query and detail at source; search failure leaves native discovery. Optional caching of published catalogue and advisory availability only, max 30 seconds, scoped by tenant/group, authorisation decision, filter, source/rule revision and locale; invalidate on state/supply/policy/access change. No cache of authority decisions, holds, current capacity writes or sensitive detail; cache outage falls back to authorised source, stale results never confirm.

### Lifecycle and capacity (design §2)

#### 2.1 Availability, policy and capacity

An offering describes what may be reserved, by whom, for which intervals and quantities. It has a published or restricted visibility, a controlling group, tenant, resource category, rule revision, one or more required pools and optional alternative pool combinations. Each pool has a single effective authority and a non-negative integral capacity in its named unit; an exclusive resource has capacity one. A resource shared by multiple offerings uses the same pool identifier, including overlapping buffers and aliases. Never create parallel independent pools for the same finite physical supply. Shared organisational resources belong to one tenant and controlling group; approved users from other groups receive scoped grants, not separate ledgers. Cross-tenant offerings may expose public availability but cannot expose private reservations or permit direct cross-tenant writes; see §4.

Use half-open instant intervals [start, end), with end strictly after start. Preparation and turnaround buffers extend the occupied interval; boundaries that merely touch do not overlap. Supply may be regular opening windows, discrete sessions or explicit dated intervals, with dated exceptions and blackouts. Recurring supply uses the same bounded local-time rules as series. Restrictive overlapping ceilings combine by minimum, not sum; unavailable periods override opening windows. For a requested interval every occupied segment must have sufficient available supply. Remaining capacity is the effective supply less all active held, pending-commitment and confirmed quantities occupying that segment; clamp public results at zero and expose a conflict to authorised staff if restrictions reduce supply below existing commitments. For alternative bundles choose an eligible combination in stable configured priority order; for mandatory bundles reserve every native component or none. Quantities are positive integers; no fractional seats, negative quantities or override of capacity, even by an administrator. Supply changes cannot invalidate a commitment silently.

Validate trusted time, resource existence/eligibility, scope, current supply and source revisions, lead and cut-off times, interval alignment, duration, quantity, quotas (per responsible party and configured window), required eligibility and procedure/entitlement evidence before admission; revalidate applicable safety, revocation, live capacity and current legal constraints at confirmation and amendment. A quota includes live holds and commitments; a failed or expired hold releases quota. Revisions of ordinary commercial or cancellation terms accepted with a reservation remain applicable to it; new requests and materially changed portions use the effective new revision with explicit acceptance. Mandatory safety, lawful restrictions and access revocation override ordinary policy. Changes requiring consent are not imposed on a customer by editing a configuration setting. If required facts are missing, contradictory, expired or unknown, deny new commitments or report unavailable. Availability search is advisory, read-only and never locks supply; results include observation time, source revision, coverage and freshness, never a guaranteed booking or quote. Where exact counts are restricted disclose only available/unavailable/unknown.

Use Clock for trusted instants, time-zone conversions, calendar arithmetic and assurance. Store UTC instants with at least millisecond precision, advertised local start/end, IANA zone, offset and rule provenance. Reject nonexistent local time; require explicit offset or fold for ambiguous local time. Duration, lead and expiry use elapsed time, not wall-clock arithmetic; calendar recurrence uses local time. If trusted time fails, refuse decisions that require it, keep existing commitments protected and return an explicitly stale or unavailable read. Never extend a hold because a job did not run.

#### 2.2 Reservation and commitment lifecycle

Every accepted command has an attributable operation identity and immutable revision history. Status is one of held, pending, confirmed, cancelled, expired, rejected or completed; a separate outcome assessment can be unknown, attention-required or reconciled. Waitlist and series have their own states. Pending actions identify the attempted change and the last verified reservation state; never erase a confirmed allocation merely because an amendment or cancellation is pending.

| Function / state transition | Trigger and preconditions | Behaviour and invariants | Result and certainty |
|---|---|---|---|
| Register, publish, suspend or retire offering/pool | Resource owner reference and authorised management; valid policy, capacity and authority | Draft until valid; publishing opens eligible supply; suspension stops new claims; retirement only after all live obligations resolved; keep history | Revised offering/pool and effective scope |
| Create hold | Authorised request, valid offering and rules, capacity and quota available | Atomically allocate all native claims with expiry; record accepted rule/source revisions; no automatic payment | Held with expiry and revision; conflict has no new commitment |
| Confirm | Live hold, matching revision, valid authority, all required approvals/entitlements/commitments and terms | Atomically convert held to confirmed, preserving allocation; no release gap. Free booking may hold and confirm in one operation with the same checks | Confirmed only when all required authoritative receipts verified; pending otherwise |
| Approval or commercial prerequisites | Hold exists, configured conditions unmet | Request procedure or owner decision with scoped obligation and operation key; no renewal by retry. A refusal releases safely; expiry prevents a late approval from confirming | Pending, rejected, expired or confirmed after checks |
| Amend / reschedule | Confirmed or held, permitted change, expected version, valid cancellation/change terms | Compare proposed claims with own existing claims; native replacement is atomic, preserving original on conflict; terms requiring customer consent accepted before change. Pending multi-owner change preserves old allocation until replacement verified | Revised reservation with linked old/new allocations or unchanged original and explicit pending/conflict |
| Cancel / release | Authorised party or source-directed safety intervention; eligible state and policy | Release native claims atomically when cancellation effective; externally owned release verified separately. Cancellation is distinct from refund and source revocation. Repeated cancellation returns existing outcome | Cancelled or pending cancellation; no fabricated release or refund |
| Expire hold | Trusted time reaches expiry and state still unconfirmed | Native hold ceases to count at deadline; atomically fence outstanding confirmation and release; externally uncertain claim retained as uncertain until reconciled; never expire confirmed booking | Expired or pending reconciliation |
| Complete | Confirmed, interval ended or verified early service conclusion; authorised service evidence where required | Preserve occupied history; record completion of reservation lifecycle, not attendance/fulfilment unless source proves it | Completed; evidence source and certainty separate |
| Record outcome / correction | Authorised, source-backed outcome for confirmed/completed booking | Store versioned service-specific check-in, delivered/not delivered, no-show or unknown only where delegated authority exists, otherwise reference Attendance or service owner evidence. No-show after configured grace with verified evidence, not absence of RSVP. Correct by superseding evidence, never delete history | Evidence revision; no automatic billing or release |
| Source restriction change | Verified revision, including closure or safety revocation | Block affected new capacity; identify affected existing bookings and notify authorised parties; retain commitment, mark attention-required, arrange lawful amendment/cancellation and compensation through owners. Do not silently relocate/cancel | Impact list, per-booking outcome and unresolved actions |
| Reconcile | Pending/uncertain action, provider or source conflict, restore or authorised intervention | Query authority by original operation key and external ID; compare quantities, versions and state; adopt verified facts, resolve or compensate through owner; never retry blindly | Verified state, unresolved discrepancy or confirmed no-effect |

All state changes use expected revision and stable idempotency key; same actor, scope, operation and canonical input replay the recorded result after current access checks. A reused key with different input conflicts. A timeout after dispatch or commit is not proof of rejection. Expiry and confirmation arbitrate at the same authoritative boundary using fresh trusted time, including equality at the deadline. Concurrent cancellation, amendment, source withdrawal and confirmation cannot produce double claims or contradictory final transitions.

#### 2.3 Optional modes

**External and compound reservations.** A pool may be external only through an approved, scoped Integrations connection that supports availability, idempotent reservation or identifiable read-back, hold/confirm (or equivalent conditional commitment), change/cancel/release and authoritative reconciliation to the extent needed for enabled workflows. Refuse enabling unsupported operations, particularly atomic change where a safe replacement/release cannot be achieved. Bind provider resource identity, capability guarantees, version/freshness and effective scope; one live writer/arbiter per finite pool. Native and external components of a compound reservation are coordinated by Booking as initiating obligation owner: persist the action and per-owner operation keys before dispatch, acquire bounded claims in stable order, retain local capacity while external commitment is uncertain, verify all receipts, then confirm. On failure release confirmed components through their authorities, record compensation and retry/read-back until resolved; expose partial/unknown, never promise atomicity across independent owners. If a provider confirms after expiry, quarantine and request cancellation or authorised reconciliation; never revive the old hold implicitly. Cutover freezes new writes, inventories live holds/confirmed obligations and unresolved operations, reconciles provider and local state against a checkpoint, verifies exclusive control and activates a new effective revision; on failed cutover stay frozen or restore previous authority only after verifying no divergent claims. Audit all changes. External source supplies its own limits; stale mirror is never the authority.

**Recurrence.** Enabled offerings support finite daily, weekly and monthly patterns (interval 1–12, weekly weekday set, monthly day 1–31, missing day skipped), count or end date, exceptions and local time/zone. Bound horizon and occurrence count (§5). Expand once using Clock; nonexistent local occurrences are explicit conflicts, ambiguous ones require selected earlier/later fold. Duration remains elapsed time. Each occurrence has its own ID, hold, revision, outcome and allocation; no template consumes capacity or guarantees future dates. Native all-or-none mode checks all occurrences in one atomic bounded transaction; partial mode returns every conflict and commits only accepted occurrences after explicit choice. External/compound series support partial mode only, with per-occurrence verified outcomes and compensation. Offer alternatives as advisory availability, not implicit substitutions. Amend/cancel one, this and future, or all future occurrences; retain past ones and lineage, explicitly enumerate unchanged, changed, failed or pending results. Recurring authority requires its own permission. No unbounded auto-extension.

**Waitlist.** Optional, scoped to offering/time window, quantity, party and acceptable alternatives; joining is not a hold. Order eligible requests by join instant then stable ID, excluding ineligible or withdrawn entries; skip requests that do not fit rather than block smaller parties, retain their original priority. On availability release or explicit retry, atomically select eligible candidate and create one time-limited offer hold per entry; send notification intent if enabled. Accept uses normal confirmation; decline/expiry releases hold and closes the entry, no automatic rejoining; withdrawal before offer closes it. Entry expires at latest requested start or configured deadline. A repeated trigger cannot generate multiple holds; missing notification delivery does not extend expiry. No prioritisation by protected traits; any eligibility criterion comes from authoritative rules. Staff may view queue and withdraw invalid entries with reason, not secretly reorder it.

**Guest/delegated access.** A guest session or representative acts only with verified, purpose-limited IAM authority for the offering/booking. A party of four may remain four unnamed units. Only obtain a guest contact channel if essential to delivery/confirmation; contact verification is not identity or ownership. No generic attendee register. Attendance may receive a scoped, current beneficiary/entitlement reference; cancellation triggers reassessment of entitlement, not erasure of attendance history. Reviews may receive source-attested eligibility/experience and a scoped, opaque invitation reference when authorised; Reviews owns redemption and verification. No code alone proves fulfilment.

#### 2.4 Owned information

Logical information obligations are described below. The schema namespace is booking; no table or persistence adapter is a public interface. Use durable transactional storage, scoped by installation (implicit isolated environment), tenant and owning group; IDs are stable opaque UUIDs from the designated generator, not provider keys. Resource ownership and creator provenance are distinct. All persistent entities carry id, tenantId, ownerGroupId (required), revision (positive increasing integer), createdAt/updatedAt (trusted instants), creator and last actor/service references; scope and revision are immutable per historical version. References to other owners carry source, scoped opaque id and applicable source revision; validate via public contract, never cross-owner foreign keys. IDs and timestamps are server-issued; text is bounded plain text unless explicitly safe rendered content. Personal references/contact fields are restricted; other data is tenant-confidential unless explicitly published. Required fields below are non-null unless marked optional; collections may be empty unless stated.

| Model / role | Field | Type / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| Offering (authoritative) | name, description, category, visibility, status | text 1–120, text ≤2000, category ref, public/restricted, draft/published/suspended/retired | Booking display/rule identity; public projection explicit |
| Offering | zone, requirements, policyRef | IANA zone; 1–8 groups of pool alternatives each with positive quantity factor; versioned reference | All groups required; choose one eligible alternative per group, common pools aggregate; policy effective on action |
| Pool (authoritative) | label, resourceRef, unit, authority, status, authorityRevision | text ≤120; optional source ref; text ≤40; native/external; active/frozen/retired; revision | Single authority for non-overlapping effective scope; native abstract pool has no resourceRef |
| Supply (authoritative booking allocation ceiling) | poolId, window, capacity, kind, sourceRef | ref; finite instant interval or bounded local recurrence; integer 0–100000; opening/ceiling/blackout; optional source ref | Opening windows supply, ceilings restrict; blackout zero; source validity required for externally sourced restrictions |
| Rule revision (authoritative semantics, values from Configuration) | offeringId, effectiveFrom/To, settings, requiredFacts, termsRef | ref, instants (end optional), validated §5 settings, set of typed source conditions, optional governed terms/version | Non-overlapping effective revisions, no destructive rewrite |
| Reservation (authoritative) | offeringId, requesterRef, beneficiaryRef, responsibleRef, guestContactRef | ref; trusted principal ref; optional person/group/guest refs; required responsible principal; optional encrypted restricted contact ref | Parties may differ; purpose-scoped authority required; no unnamed identities invented |
| Reservation | interval, quantity, status, ruleRef, sourceFacts, holdUntil, seriesId, occurrenceKey | zoned interval, integer 1–100000, §2.2 enum, ref, list of verified receipts, optional instant/ref/key | Hold deadline required while held or confirmation pending; series fields both present or absent |
| Reservation | pendingActionId, attention, cancellationReason, outcomeRefs | optional ref, normal/attention-required, optional reason code, zero or more evidence refs | Prior verified state retained; reasons limited and history attributable |
| Allocation (authoritative only for native scope) | reservationId, poolId, occupiedInterval, quantity, state, authorityRevision, externalReceiptRef | refs, interval, positive integer, held/pending/confirmed/released/expired, revision, optional ref | Several per booking, aggregate same pool; immutable released history; external allocation records evidence not second ledger |
| Action (durable operation / deduplication) | operation, targetRef, idempotencyKeyHash, requestDigest, expectedRevision, state, receipt, deadline | enum §3, scoped ref, hashes, optional revision, accepted/running/waiting/succeeded/rejected/uncertain/compensating, typed result, instant | Stable per actor and operation; no raw key in logs; persist before remote work |
| Commitment step (durable) | actionId, owner, scopeRef, operationKey, attempt, state, receiptRef, nextAttemptAt | refs, stable key, non-negative integer, requested/verified/refused/unknown/releasing/released, optional ref/instant | One logical step per owner obligation; never duplicate effect |
| Series | offeringId, partyRefs, quantity, recurrence, mode, state, occurrenceRefs | refs, integer, §2.3 pattern and finite bounds, all-or-none/partial, active/closed/cancelled, list of refs and conflict entries | One stable occurrence key per requested local date/time; no allocation for template |
| Waitlist entry | partyRefs, offeringId, desiredWindow, quantity, alternatives, joinedAt, expiresAt, state, offerReservationId | refs, interval, integer, bounded list, instants, queued/offered/accepted/declined/expired/withdrawn, optional ref | At most one live offer; owner sees only own entry |
| Provider mapping | poolId, connectionRef, externalResourceId, scope, capabilities, checkpoint, effectiveInterval | refs, opaque ID, scoped descriptor, supported operation set, optional cursor, interval | Integrations owns secret/transport; mapping unique within authority scope |
| Outcome evidence | reservationId, type, observedAt, sourceRef, certainty, supersedes | ref, check-in/service-completed/no-show/not-delivered/unknown, instant, verified source ref, attested/unknown, optional ref | No generic attendance authority; correction lineage |
| History / outbox | aggregateRef, prior/new revision, actionId, event, occurredAt, policy/source refs, outcome, deliveryState | refs, revisions, event envelope §3, instant, references, known/unknown, pending/acknowledged | Immutable business transitions; outbox committed with source change; transport acknowledgement not business effect |
| Import/export job | kind, format, scope, snapshotRevision, state, itemResults, expiry | import/export, JSON/CSV as applicable, authorised query, revision, queued/running/complete/partial/failed/cancelled, item receipts, instant | Encrypted staged data, bounded, no invisible merge |
| Guest contact | reservation/entry ref, verified channel, purpose, expiry | scoped ref, encrypted minimum contact, enumerated purpose, instant | Optional, no profile duplication; erase as soon as no longer necessary |

| Relationship | Target model / owner | Cardinality | Integrity and lifecycle rule |
|---|---|---|---|
| Offering requirements | Pool | 1–many | Same tenant; active compatible unit/authority; cannot retire referenced live pool |
| Allocation | Reservation, Pool | many–1 each | Same tenant and effective authority; atomic native overlap checks |
| Series and waitlist offer | Reservation | 1–many / 0–1 | Stable occurrence/offer identity; preserve history on cancellation |
| Action/step/history/evidence | Reservation or other owned aggregate | many–1 | Scope, version and immutable lineage; corrections are new records |
| Resource, parties, policy, commercial/attendance receipts | Source owner | 0–many | Scoped checked references; withdrawal triggers reassessment, never infer authority |
| Provider mapping | Pool, Integrations | 0–many historical, one active per external pool | Non-overlapping effective intervals, controlled cutover |

Availability, search indexes, utilisation totals and dashboards are derived; never authoritative for commitment. Current state and history are transactional; changes requiring notification commit an outbox record in the same transaction. A database failure before commit rolls back local effects; uncertain commit is read back by operation key. Referential integrity, non-negative capacity and scope hold across migration/restore. No shared tables or private cross-owner queries. Use versioned public query projections for reporting rather than a published SQL interface; direct SQL export is not necessary for bounded native reports. Backups must include allocation, action, outbox, history and mappings at a consistent recovery point. On restore freeze writes, reconcile live source commitments and replay outbox/deduplication before readiness; never reuse released identity or issue duplicate effect. Retention and erasure follow §4.

#### 2.5 Bounded asynchronous work and reliability

Clock governs due eligibility. Booking supplies a privileged idempotent maintenance operation to expire holds/entries, promote waitlist, reconcile pending work, apply retention and dispatch outbox; default sweep every 60 seconds when Scheduler supplied, otherwise host invokes bounded maintenance via documented worker lifecycle. Inline admission excludes expired native holds irrespective of sweep. No direct Temporal dependency; selected Workflow/Scheduler executes durable coordination via public contracts. Persist checkpoints, progress, next due and fencing token; one active attempt per action, 30-second lease with bounded renewal, stale worker cannot commit. Missing or overlapping triggers converge by due time and operation key. Retry transient failures with capped exponential delay 5 seconds to 15 minutes, maximum 10 automatic attempts before visible attention-required; retain uncertain commitments until authoritative reconciliation. Immediate local commands are synchronous to durable commit; external/large jobs return accepted action and pollable status. Cancellation stops undispatched work, not irreversible effects; compensation is explicit. No lost accepted work on restart; database and required authority failure stop affected writes, never substitute temporary state.

## Permissions

### Roles, permission requirements and data protection (design §4)

IAM establishes principal, active tenant, group, membership, standing, delegation and assurance. Booking contributes resource/action descriptors; Authorisation decides each read, mutation, field disclosure, export, callback and worker action. Scope is explicit tenant and owner group, with separately verified self/beneficiary/representative relationship. No access inherits from group hierarchy, tenant membership, payer identity, public booking ID, installation operator or parent tenant. The owning group may grant resource-specific rights through IAM; public listing is a narrow disclosure, not unrestricted access. For a public offering owned by another tenant, the owning tenant receives a scoped public/guest or customer principal and owns the reservation; no cross-tenant enumeration, shared private storage or implicit delegation. Explicit cross-organisational grants remain bounded to named resources and purpose. Independent installations never share private Booking data; any external exchange follows Integrations.

The canonical IAM permission is `booking:<action>` with hyphens in the logical table label converted to underscores (e.g. `booking:manage_offerings`, `booking:source_intake`). The HTTP operation table and GUI actions refer to these logical labels; no dotted permission alias is registered. Register versioned declarations through the published Authorisation catalogue, retaining all source constraints. Each decision supplies a trusted BookingAccessResource with owner booking, resource type booking, actual object kind, scoped opaque ID, purpose and applicable current revision. A creation/discovery binds its offered resource or authorised projection, not a fabricated reservation; verify scope selectors independently and filter every returned object. The owning domain verifies object identity and kind before requesting access. No generic resource grant permits a different action or object. Declare discovery low/view; read/history/waitlist-read/entitlement-read/action-read medium/view; report and operate high/view; reserve/confirm/change/cancel/recur/waitlist medium/change; manage-offerings/manage-supply/manage-rules/outcome/reconcile/action-control/source-intake/worker high/change; manage-authority/import/privacy critical/change; export high/view with the separately required stronger assurance for bulk personal exports. Apply any stronger applicable governing risk/assurance floor; no risk-based default approval. Only discovery is public-eligible; guest eligibility only for explicitly qualified low-risk self-service discovery/reservation/waitlist/read/change/cancel (including confirmation only where qualified), not privileged or source operations. Delegation only when the exact source-authorised relationship and table permit it. Permission metadata alone grants nothing.

| Permission (logical label; canonical booking:<action>) | Purpose / action | Resource and scope | Authority / constraints |
|---|---|---|---|
| discover | Read published or permitted offerings/availability | Offering/pool projection | Anonymous only published fields |
| reserve, confirm, read, change, cancel, history | Own or delegated reservation operations | Booking, beneficiary and capacity scope | A grant per action; history additionally field-filtered |
| recur | Bulk recurrence | Offering/series | Separate grant plus per-occurrence action |
| waitlist, waitlist-read | Join/respond/withdraw or view queue | Own entry or managed offering | Staff queue visibility requires delegated scope |
| manage-offerings, manage-supply, manage-rules | Configure offering, capacity, policy | Owned resource/group | Scoped administrator, current assurance; source safety not overridable |
| outcome, entitlement-read | Attest service outcome or read entitlement | Booking/service purpose | Explicit outcome authority or trusted source; entitlement limited fields |
| manage-authority, reconcile, action-control | Cutover, read-back, compensation, cancel work | Named pool/action | Privileged, audited, no manual fabricated success |
| action-read | Read own or delegated operation progress | Action | Reauthorise underlying resource |
| report, export, import | Aggregation, extraction, migration | Authorised scope/projection | Export/import separate grants, protect small cohorts |
| privacy | Rights/disposition request | Verified subject and lawful scope | Trusted Privacy service and approved decision |
| source-intake, worker | Source changes or due work | Declared service, tenant/resource | Non-human least privilege; no public route |
| operate | Scoped readiness, metrics, incident investigation | Operational scope | Domain 2 does not grant business records |

Role bundles: visitor discover; customer scoped reserve/confirm/read/change/cancel and waitlist; delegated operator scoped lifecycle; resource manager supply/offering; administrator rules/authority; approver only procedure scope; reporting/operations/privacy separately granted. No hard-coded organisational role or automatic privilege inheritance. Require authenticated AAL2 for privileged operation; authority cutover, imports, bulk personal export, sensitive override/disposition and privilege-affecting actions require phishing-resistant assurance established within 5 minutes, subject to stronger IAM policy. Guest access uses IAM-approved bounded assurance for low-risk self-service only; escalation where risk requires. Recheck standing and authority on execution, each asynchronous step, export/download and resource change. Service credentials separate from human credentials.

Apply ADR-0018: Policy governs scoped terms and procedures, Booking interprets its own capacity rules; procedure owner supplies approved versioned completion with scope, participants, facts, validity and outcome. Legal Compliance/Privacy supplies applicable mandatory constraints. Required procedures cannot be bypassed by direct API, worker, import, operator or provider callback. Deny unknown or expired prerequisite; no risk classification alone mandates approval. Booking supplies evidence to Pricing/Order/Billing/Payment Gateway but never computes fee/refund, handles card data or grants commercial acceptance; a required deposit/prepayment receipt must be verified before confirmation and late payment after expiry is referred to owner for compensation.

Classify contact, party refs, booking purpose/time and outcome as potentially personal; minimise collection, no unnecessary health/accessibility details, free text or sensitive reason in public views. Contact encrypted in transit/at rest, restricted access, no secrets in URLs/telemetry, no raw guest tokens or provider credentials; use approved cryptography and opaque identifiers. CSRF protection for browser mutations, schema/size validation, rate/hold quotas, anti-enumeration, abuse controls against seat hoarding, forged callbacks, replay and export leakage. Public search cannot reveal who booked, small-group identity or restricted demand; reports suppress cells below five where disclosure could identify individuals, including differencing risk. Source-authenticated callbacks checked for freshness, scope, operation binding and replay through Integrations. Fail closed if IAM, time, mandatory evidence or constraint unavailable.

Privacy rights: locate by scoped subject references including guest contact, export/correct attributable personal data, erase or de-identify when authorised without falsifying allocation history; account closure does not transfer ownership, cancel lawful bookings automatically or erase legal evidence. Apply retention from approved Privacy/Legal Compliance policy and legal holds. Defaults for ordinary low-risk operation: guest contact erase within 30 days after final service/cancellation unless active obligation; abandoned holds/waitlist personal data 30 days, closed booking personal linkage 365 days, operation dedup 30 days after final outcome (never expire while pending or replay could create a new commitment; retain non-personal action tombstones through booking history), staged exports/imports 24 hours. Retain minimum non-identifying history for configured reporting purpose; protect required legal records for their approved period, review holds and dispose on release. If jurisdiction/purpose requires different retention, validated policy overrides defaults; no indefinite retention by omission. Propagate correction/withdrawal to derived stores, exports and external recipients where applicable; backups age out under approved policy, restore reapplies disposition before access. Maintain storage register and public host obligations. No universal retention or legal exemption implied.

Apply UK GDPR as amended, applicable Data Protection Act 2018 and local equivalents, ICO data minimisation/storage limitation and protection by design, and applicable consumer cancellation rules. For UK distance/off-premises contracts, Consumer Contracts Regulations 2013 regulation 28(1)(h) may exclude specified-date accommodation, vehicle rental, catering and leisure services from cancellation rights; do not generalise to all bookings or infer a waiver. Legal/Policy owner provides applicable terms/rights; display version and enforce lawful cancellation even against ordinary terms. Commercial owners handle charges/refunds. Apply ASVS 5.0 baseline and relevant L3 controls, WCAG 2.2 AA for presentation, ISO 15489-1 principles for attributable records and RFC 5545 subset for optional calendar interchange. No sector compliance certification inferred.

### Accountable evidence and diagnostics

Audit source definitions booking.<event> version 1: every committed domain event in §3.4 (Events, reports and discovery) plus booking.access-denied (significant denial/abuse), booking.protected-read (sensitive history, guest details, exports), booking.imported, booking.exported, booking.procedure-decision, booking.manual-intervention, booking.authority-cutover, booking.privacy-disposition, booking.security-control-failed. Include action, actor and executing service, resource and tenant/group, purpose, result/certainty, trusted time, correlation, applicable access/procedure/policy revision and minimal changed fields or evidence reference; no contact/payment/token. Audit owns custody, integrity and retention. Source durable intent/result evidence and outbox atomic with mutation; critical evidence gates for cutover, sensitive export/import, privileged intervention/disposition require verified Audit acceptance of intent before execution and durable result capture; refuse if required capture cannot be established, never fabricate receipt. If result handoff fails after commit retain durable pending evidence and halt affected high-risk operations until repaired. Denials/failures record safe evidence where possible without recursion.

Logging definitions booking.validation-rejected (debug/aggregate), booking.capacity-conflict (info), booking.action-pending (info), booking.source-stale (warn), booking.dependency-unavailable (warn/error if blocked), booking.reconciliation-failed (error), booking.outbox-backlog (warn), booking.persistence-failed (error), booking.time-untrusted (error), booking.integrity-violation (critical), booking.lifecycle (info), booking.limit-reached (warn). Emit at condition/change, bounded and rate limited; include source/version, severity, correlation/action ref, dependency class, elapsed time, retry count and safe outcome, never raw payload/credentials/contact. Logging owns diagnostics, not domain evidence. Failure to log ordinary diagnostics does not roll back a committed booking; expose degraded health and bounded safe fallback, no recursive logging. Observability uses counts/latency, capacity contention, hold expiry lag, pending age, reconciliation/compensation backlog, source freshness, outbox age and readiness; no per-person metric labels. Authorised operators see scope-appropriate status, not private business data.

## Screens

### Presentation and resource behaviour (design §6)

Native headless interfaces required. Separable, permission-aware Booking presentation is supplied for applications that enable it; host chooses mounting/navigation and branding, not lifecycle logic. Default routes relative to host Booking workspace, share Theme Manager and designated UI primitives. Public and customer areas expose only authorised scoped views. No duplicated provider connection, report designer, Audit evidence review, IAM, policy or generic workflow admin. Embed via documented components using the same operations. All screens handle loading, empty, stale/unknown, unavailable, validation, conflict, pending, confirmed/rejected states; keep input on recoverable failure, refresh revision, show action status, confirm destructive/bulk operations with impact and terms, never show success until authoritative outcome. Recheck access on route, context switch and action; clear previous scoped results, abort stale requests, restore focus.

| Screen / default route | Purpose, presentation and interaction | Public operations / permissions | Help context / message family |
|---|---|---|---|
| Discover /booking | Search category, date/time, zone, location, quantity; availability calendar and equivalent keyboard list; exact count only if allowed; show observation/freshness, select interval | listOfferings, searchAvailability; discover | booking.discover / booking.ui.discover.* |
| Book /booking/new | Offering, interval, duration, quantity, party/delegation, guest channel if enabled, terms/prerequisites; hold countdown from Clock, review/confirm, alternate slot, pending receipt | requestHold/createBooking/confirm; reserve/confirm | booking.reserve / booking.ui.reserve.* |
| My bookings /booking/mine and /booking/reservations/:id | Scoped list, filters, status, quantity, interval, terms, history, allowed actions; change/cancel review, old/new comparison, pending/refund owner link; no payer details for beneficiary | list/get/history, amend/cancel, getAction; corresponding grants | booking.manage / booking.ui.reservation.* |
| Series /booking/series | Pattern, zone/fold, finite bounds, per-date conflict/partial mode, preview, one/future/all future change and cancellation | create/list/get/change/cancelSeries; recur and underlying permissions | booking.series / booking.ui.series.* |
| Waitlist /booking/waitlist | Join acceptable range/quantity, queue state and offer expiry, accept/decline/withdraw; staff sees scoped queue without private contact by default | join/list/withdraw/respond; waitlist/read/confirm | booking.waitlist / booking.ui.waitlist.* |
| Operations /booking/admin | Dashboard of pending/confirmed, occupancy and exceptions; filter by offering/resource/date/status, detail, service outcome attestation/correction, completion | list/get/history, complete/recordOutcome, queryMeasures; read/outcome/report | booking.operations / booking.ui.operations.* |
| Offerings /booking/admin/offerings | Draft/edit/publish/suspend/retire, required pool combinations, category, zone, rule/effective revision, feature controls, impact warning | create/update/status/getRules/changeRules; manage-offerings/rules | booking.offerings / booking.ui.offering.* |
| Capacity /booking/admin/pools | Pool/resource reference, capacity units, opening/blackout/ceiling calendar/list, buffers, revision, impact, frozen state; approved authority cutover and capability checks | list/create/updatePool, list/replaceSupply, changeAuthority; manage-supply/authority | booking.capacity / booking.ui.capacity.* |
| Exceptions /booking/admin/exceptions | Last verified state, outstanding steps, age, scope, provenance, retry/read-back/compensation, cancel where safe, links to owner systems | listExceptions/getAction/reconcile/cancelAction; reconcile/action-control | booking.reconcile / booking.ui.exception.* |
| Reports and portability /booking/admin/reports | Measures, filters, grain, unknown coverage, snapshot/export jobs; authorised staged import preview, per-row errors, explicit commit | queryMeasures/start/downloadExport/stage/commitImport/getAction; report/export/import | booking.reports / booking.ui.report.* |
| Health /booking/admin/health | Readiness by feature, dependency class, lag, backlog, recovery status; no provider credentials or private records | health; operate | booking.operate / booking.ui.health.* |

### Visual composition and navigation

Booking uses the platform's shared visual language (Presentation Standard UX-01–12 and §2.2). The interface is calm, uncluttered and task-led: clear headings, readable content, consistent rounded workspace surfaces, restrained semantic status treatments, generous but proportionate spacing and predictable action placement. Use Theme Manager's published colour, typography, spacing, radius and density tokens; never introduce a Booking-specific palette, raw styling values or competing theme. Distinguish navigation, passive status, links, controls and alerts by shape, wording, interaction and hierarchy, not colour alone. Use meaningful icons alongside text; reserve icon-only controls for familiar secondary actions with accessible names.

The host retains global navigation, context selector, branding and the single global top-right Help entry. Within Booking, the workspace heading identifies the current task and active organisational context where applicable. Local navigation uses icon-led links with a neutral selected surface and bottom indicator, visible current location and a consistent order: Discover, My bookings, Series and Waitlist (when enabled); Operations, Offerings, Capacity, Exceptions, Reports and Health for authorised staff. Group customer and management destinations separately; hide inaccessible destinations without leaving empty groups. Do not present an administration link merely because a user can make bookings. Preserve deep-link destinations within permitted scope, and return to the originating list and filter context after a detail task. On context change clear all protected selections, drafts and results before loading the new context.

On wide containers, use a task-oriented toolbar, primary workspace and optional contextual summary/detail panel; the primary content receives the greatest available space. On tablets collapse the detail panel into an on-demand panel or dedicated view; on narrow containers arrange heading, essential controls, results and actions in reading order, with nonessential filters behind a labelled filter disclosure and an applied-filter count. Use a single logical interaction surface, not separate duplicated desktop/mobile workflows. A primary action appears consistently at the end of the current task or in its header when initiating a new record; a persistent action region on narrow screens may be used only if it does not obscure content, error messages or focus. Secondary actions remain visually subordinate; destructive actions are separated from ordinary editing. Avoid nested dialogs, excessive badges, dashboard decoration, redundant cards and unnecessary confirmation steps.

### Customer journey and availability interaction

1. **Discover.** Start with a clear task heading, date or date-range, category/resource search, party size and applicable location filters. Default to the current local date and the offering's advertised zone; identify the zone beside times, retaining the user's selected range and filters while navigating. Initially present eligible offerings as a readable list with title, short description, location where supplied, duration/quantity constraints and next known available time. Show commercial information only from the responsible source with its certainty; never display a fabricated price or imply that price confirms availability. Provide a clear selection action, reset filters, previous/next period and Today. Distinguish no matching offerings, no capacity for the selected criteria, temporarily unavailable information and an unpublished/restricted offering without disclosing its existence.
2. **Choose a time.** For a selected offering, show its relevant time windows, a day/week calendar and a chronological list; allow switching without losing the date, quantity or selection. The list is the default on narrow containers and equivalent for every available slot and action. A month view, if offered, indicates days with known availability rather than claiming precise slot capacity. Group times by local date; show start, end, duration, remaining quantity only when permitted, and zone. In a resource-calendar view, align resource names and time headings, distinguish unavailable windows, occupied capacity, own holds and selected intervals, and show a labelled legend. Public views display availability rather than other customers' events. Keyboard users navigate slots and dates predictably with labelled controls; touch users can select without drag or precision gestures. Provide explicit start/end controls as an alternative to selecting a range on the calendar. Do not rely on hover for details. The selection is provisional until an authoritative hold exists; clearly differentiate selected, held, confirmed, unavailable, stale and unknown states with words and semantic indicators. Never represent unknown capacity as free.
3. **Reserve.** Carry the chosen offering, interval and quantity into a single guided booking flow: Details → Review → Confirmation. Keep a visible summary of offering, date, time, zone, duration and quantity on wide layouts and a compact summary above the actions on narrow layouts. Ask only for information necessary to that booking: beneficiary or representative relationship, guest verification/contact where enabled, and relevant conditions. Do not request payment details within Booking. Show the applicable cancellation/change terms, prerequisites, any source-supplied commercial amount and its authority before commitment. Use descriptive labels, examples and sensible prefilled values from authorised context, never placeholders as labels. Validate fields at appropriate interaction boundaries; place corrective messages beside fields and provide a linked summary on submission. Preserve safe input during recoverable failure.
4. **Review and confirm.** Obtain a bounded hold at the appropriate point in the flow, show the actual expiry time and remaining time with a clearly worded warning before expiry. A selection is not called a hold until the operation returns that state. Do not start the hold merely by browsing, extend it silently, or block reading terms with an unnecessary modal. Provide Back and release/cancel affordances; distinguish the customer leaving a page from a verified release. Display the complete proposed reservation and required terms or prerequisites in review, with links to edit relevant details. Confirm once; prevent duplicate activation while a request is in flight, preserving the same operation identity for safe retry. When payment or approval is required, show the responsible owner, outstanding step, hold deadline and return to Booking status. Do not treat completion of a payment page or approval as confirmation. On conflict or expiry explain what changed, retain permitted details, offer a fresh availability selection or waitlist where enabled; never replace the chosen time automatically.
5. **Receive outcome.** Show a dedicated confirmation summary only after verified confirmation, with reservation reference, date/time/zone, quantity, beneficiary context where authorised, accepted terms and practical next actions (view booking, return to bookings, calendar export where enabled). For pending or uncertain results show the last verified state, next action, outstanding prerequisites and refresh/poll status; do not invite a second booking while the original outcome is uncertain. Give clear feedback when notification delivery is pending without implying that the booking failed. Provide a usable route back to the reservation/action without exposing private data in titles, URLs or untrusted return parameters.
6. **Manage.** My bookings defaults to upcoming active reservations, ordered by start, with separate past and cancelled filters, clear lifecycle labels and authorised search/pagination. Each row identifies offering, interval, status, quantity and permitted next action. The detail presents booking summary and actions first; terms, evidence and history follow in labelled sections. Show the original commitment alongside proposed changes, effects on quantity/time, applicable restrictions and commercial-owner consequences before amendment or cancellation. A failed change retains the original booking visibly; a pending cancellation does not appear cancelled. Cancelled and completed reservations remain readable according to retention/access policy, with no active-reservation controls. Rebooking begins a fresh request with eligible prefilled details, not a replay of the original hold or terms.

### Recurrence, waitlist and operational workspaces

| Workspace | Visual arrangement and interaction requirements |
|---|---|
| Series | Present pattern, frequency, weekday/day, local time, duration, end condition and zone together, with clear examples and a chronological occurrence preview. Show requested/eligible/conflicting/unknown counts and the per-date reasons; no guaranteed count before commitment. Explain all-or-none versus partial mode before submission. Show a series header with next occurrence and actual occurrence list, status and exception history. Select an individual occurrence, this and future, or all future through an explicit scope control; show affected count and retain completed history. |
| Waitlist | Show offering, acceptable time window, quantity, alternatives and entry state. Explain that a queued entry is not a reservation and an offer expires. Do not publish queue position where it could mislead or expose other entries. An active offer has one clear accept action, a decline action, expiry time and accessible status. Staff see an ordered scoped queue with age, fit and current eligibility outcome, and only permitted intervention. No drag-to-reorder. |
| Operations | Lead with current scope and date, compact measures for today's commitments, pending decisions, utilisation and exceptions, each with units, period and freshness. Follow with a resource timeline and equivalent chronological reservation table. Provide resource/date/status filters and direct authorised booking detail. Show outstanding actions in a labelled queue; only count actionable work, not all historical records. Staff can initiate a reservation on behalf of a permitted party using the same booking journey. Outcome recording requires explicit evidence type/source, correction reason and clear result; it never appears as generic attendance confirmation. |
| Offerings | Start with searchable, sortable and paginated offering list showing category, publication state, effective rule revision and relevant capacity configuration. Create/edit uses sections for identity and description, resource requirements, availability and quantity rules, eligibility/terms and enabled features; show the currently effective values and scope/provenance beside overrides. Preview the published customer-facing offering and validate mandatory fields before publication. Clearly separate save draft, publish, suspend and retire; show affected commitments before a restrictive change. |
| Capacity | List pools by resource/category, unit, effective authority, status and availability summary. Detail shows a resource schedule with opening windows, ceilings, blackouts and commitments using an interval list as the fully equivalent editing interface. Label source-owned restrictions separately from editable Booking rules. Editing uses explicit date/time/zone, quantities, effective interval and revision; preview affected reservations and prevent unsupported overlapping changes. Authority cutover is a dedicated privileged flow showing current/proposed authority, capability support, freeze, live commitment reconciliation, procedure state and verified result; no one-click switch. |
| Exceptions | Use a prioritised list based on unresolved impact and age, with scope, last verified state, outstanding step and permitted action. Detail shows action timeline, evidence references, owner, attempt status, uncertainty and compensation progress; distinguish verified refusal from unknown. Provide read-back/reconcile as the primary recovery action and show cancellation/compensation only where supported. Do not provide a generic force-success action. |
| Reports and portability | Begin with period, zone, grain and scope controls; show measure definitions, units, numerator/denominator, coverage and unknown counts. Use a time-series or comparison visual only when helpful, with accessible equivalent data table, no decorative charts. Export displays selected fields, filter, format, snapshot and job state; authorisation rechecked at download. Import has a staged validation preview, per-item errors, impact and explicit controlled commit; show partial outcomes and never imply every row succeeded. |
| Health | Show separate readiness, degradation and unavailable conditions per feature; concise backlog, expiry lag, reconciliation age, dependency class and last successful observation. Link to the authorised exception/owner workspace for action. Distinguish diagnostic health from business capacity and do not expose credentials, provider internals or protected customer details. |

For management lists, place the main create action and search/filter controls above records, show active filters and a clear reset, support stable sorting and pagination, and preserve selected filters when returning from a record. Responsive record cards may replace wide tables, retaining labels, status, actions and accessible sorting; specialist timelines/tables may scroll only inside a labelled region. Show skeleton or progress states with stable layout, confirmed empty states with a relevant next action, and contextual failure/retry controls without clearing unrelated work. Pending, stale, partial, denied and uncertain states use distinct wording and safe indicators. Expose destructive or bulk impact with a concise confirmation describing the actual affected scope and consequence; avoid repetitive generic confirmations. Announce successful committed changes and failures in the local task context, not solely through transient notifications.

### Ergonomics and presentation acceptance

The presentation must let a first-time user identify the current task, select a suitable slot, understand the distinction between selection/hold/confirmation, complete a straightforward native reservation and retrieve it without consulting documentation or requiring an administrator. Use progressive disclosure for advanced eligibility, recurrence, source and audit details; do not hide necessary terms, actions or uncertainty. Use plain localised language, consistent action verbs and predictable return paths; avoid internal terms such as outbox, fencing or provider receipt in customer-facing workflows. Explain unavoidable waiting, what remains outstanding and what the user can do next. Help is supplementary rather than a prerequisite for task completion.

Validate every screen in 320, 390, 768, 1024, 1440 and 1920 CSS-pixel layouts, narrow embedded containers, tablet orientations, text enlargement, keyboard, touch, screen reader, light/dark and applicable forced-colour modes. Target 44 × 44 CSS-pixel touch controls, visible and unobscured focus, meaningful headings, readable line lengths, proper labels, predictable focus return and no unintended page-level horizontal scrolling. Conduct manual first-use evaluation of discover → select → hold → confirm → manage, conflict and expired-hold recovery, delegated booking, series change, waitlist offer, resource setup and exception reconciliation. Require successful unaided completion of each applicable scripted task by representative users with the intended authority, correct interpretation of pending/confirmed and cancellation outcomes, no critical navigation or comprehension failure, and owner visual acceptance of layout, hierarchy, density, consistency and clarity against the approved presentation references. Resolve identified usability defects before G3/G4 acceptance. Automated accessibility results alone do not establish visual quality or ease of use.

Apply Presentation Standard §8, semantic HTML, labelled controls, keyboard and touch equivalents for calendar/drag gestures, visible focus, accessible dialogs, announcements of hold expiry/status without repetitive countdown, no colour-only meaning, responsive list at narrow widths, contrast/light/dark/high-contrast, text reflow and reduced motion. Avoid forcing user to re-enter information after recoverable errors. Help button integrates host Help with source context; essential labels and error correction independent of Help.

Booking owns release-compatible native help in root help/ (ADR-0011/0022), topics in table with audience restricted by matching permission and public discover/reserve guidance safe for visitors; additionally booking.developer (public integration contract, types, scope, binding, retries/uncertainty, storage, events and upgrade), booking.privacy (own data/rights, guest and delegated access), booking.policy (accepted terms, change/cancellation, approvals, entitlements), booking.recovery (operator reconciliation and restore, never secret material). Cover every workflow, state, validation, limits, consequence, failure/recovery and role; contextual links by route, action and error code. Resource declarations identify source, topic/context, locale, visibility, revision and release. Restricted help never in public bundle; missing optional Help does not remove essential instructions.

Booking owns root i18n/ catalogue with complete initial en-GB messages for every screen family above (labels, controls, states, validation, permission-safe errors, confirmations, empty/loading/unknown, accessibility names and status announcements), booking.error.<each suffix> in §3, booking.state.<each lifecycle/operation/waitlist/series state>, booking.notice.<each notice type>, booking.help.<topic>. Typed parameters restricted to approved dates/instants, zone, duration, quantity, safe field/feature label, opaque action reference and limits; no arbitrary provider text or personal data. BCP 47 locale, CLDR/ECMA-402 and Clock for date/time/duration; display zone and offset for ambiguity, locale numbers/plurals, currency only from commercial owner, RTL and language metadata. Resolve authorised user preference then host locale then en-GB; validate overrides, namespace, parameters and fallbacks under ADR-0011. Offering descriptions are owner-authored content, translated via Localisation where selected, original/approved locale variants with provenance; never machine-translate legal terms without approved source variant. Missing translation falls back visibly without changing business rules.

Optional calendar export of own confirmed reservations through startExport (format ics; same authorised downloadExport operation): RFC 5545 VEVENT with stable UID, DTSTART/DTEND, DTSTAMP, SEQUENCE, STATUS, safe summary and zone/UTC; one event per actual occurrence, cancelled events marked cancelled. No guest contact or other parties' events, no public calendar token by default; import iCalendar is not supported because it cannot establish capacity authority or provenance (CDC-11: external calendar import not applicable).

### Embedding and typed client

The Nuxt client `useBooking(): BookingClient` is available only when HTTP enabled. It invokes the same typed route contracts, establishes IAM context server-side and returns the same safe result/receipt conventions. It cannot supply caller authority, invoke worker/source/privacy methods, or perform capacity calculations. It supports request cancellation for reads; cancellation of a command request is not cancellation of the accepted action.

```ts
export type BookingClient = {
  [K in Exclude<keyof BookingService,'exportSubject'|'applyDisposition'|'acceptSourceChange'|'processDue'|'relayEvents'>]:
    BookingService[K] extends (caller: Caller, ...args: infer A) => infer R ? (...args: A) => R : never
}
export type WorkspaceView = 'discover'|'new'|'mine'|'reservation'|'series'|'waitlist'|'operations'|'offerings'|'capacity'|'exceptions'|'reports'|'health'
export type BookingWorkspaceProps = { view: WorkspaceView; reservationId?: ID; offeringId?: ID; routeBase?: string }
export type BookingAvailabilityProps = { filter: AvailabilityFilter; selected?: RequestedInterval }
export type BookingReservationProps = { reservationId: ID }
```

| Component (Nuxt #components or presentation contribution) | Props | Emits | Slots |
|---|---|---|---|
| BookingWorkspace | BookingWorkspaceProps | navigate({view,id?}), outcome(Receipt&lt;Reservation&gt;) | heading-actions (host-owned supplementary navigation only) |
| BookingAvailability | BookingAvailabilityProps | select({offeringId,interval,quantity}), update:filter(AvailabilityFilter) | empty (safe advisory empty state, no authority override) |
| BookingReservation | BookingReservationProps | outcome(Receipt&lt;Reservation&gt;), navigate({view,id?}) | heading-actions (host-owned navigation only) |

All use the configured service facade and reauthorise on entry/action. Props select data, never grant authority. No slot may circumvent required terms, access, certainty or destructive-action checks. Consumers may use the headless service instead of these components. Host mounts routes through the optional presentation contribution and may choose placement, wording overrides and theme within the approved presentation constraints; no host-owned Booking lifecycle.

## Headless surface

Every operation, permission, rule, validation, source-constraint, safe error, outbox event, accountable evidence, native query/export and maintenance obligation applies with no Nuxt, SSR, UI or browser. Server callers must establish trusted context, invoke the same operations and respect returned certainty and scope. Custom presentation must show advisory versus held versus confirmed, deadline, permitted actions, terms, required procedure, original commitment during pending change, conflict/uncertainty and safe read-back. Headless applications provide equivalent accessible instructions and messages from the native catalogues.

## You will hit this

- Availability is advisory. A hold is a time-limited claim, not a commercial receipt. Confirm only at the authoritative capacity boundary after all applicable verified prerequisites.
- Every update uses expectedRevision; every mutation uses the stable operation identity, never blindly retry an unknown dispatch. Equality at hold expiry rejects confirmation; no scheduler or notification outage extends the time.
- Required providers and effective settings are readiness gates, not automatically supplied by selecting a layer. Public discovery still requires an explicit public-access decision. Scope and source identity are not inferred from an ID.
- No direct SQL, shared schemas, private imports, generic provider credentials, remote URL imports or arbitrary status setters. Export permission is separate from view.
- Supported contract major versions and event/schema versions are explicit; additive compatible changes preserve semantics and require consumer review. Breaking changes require a new compatible selection, migration and consumer acceptance; reject unsupported revisions rather than silently reinterpret them. No deprecation or legacy aliases are established by this initial contract.

### Independent verification (design §7)

Contract-conformant substitutes implement the same public operations and data shapes, scoped authorisation and failure conditions, exact deadline semantics using deterministic trusted time, concurrent capacity arbitration, revision/idempotency, event outcomes and uncertainty. Fixtures may model provider failures without performing external effects; select explicitly in test configuration, never silently substitute in runtime or fabricate production authority. The implementation supplies its own isolated fixtures, stores and conformance evidence. Mocks are not alternative contracts or operational readiness evidence.

The following observable conditions apply to implementation and independent consumption. G1 owner acceptance uses the governing 38 criteria; G2–G4 are distinct.

| Gate | Outcome / requirement reference | Acceptance condition |
|---|---|---|
| G2 | BK-01/03 native lifecycle | Register/publish exclusive and pooled offerings, search without mutation, hold/confirm/free manual booking, amend, cancel, expiry, complete and retrieve attributable history. Multi-pool alternatives and buffers correct; no independent stock/attendance/payment ledger. Every §3 operation validates schema, revision, permission, result certainty and documented error; direct HTTP equals typed path. |
| G2 | Capacity, concurrency and time §2 | At interval boundaries, quantity and quota limits, simultaneous last-unit, overlapping offerings, compound native claims, concurrent expiry/confirm/amend/cancel and repeated keys, no oversell or duplicate effect. DST gap rejected, ambiguous fold explicit, zone/duration correct; expiry without Scheduler; clock failure refuses unsafe write. |
| G2 | Recurrence and waitlist | Weekly/monthly series crosses DST, conflict on third date in both modes, bounded horizon, cancel single/future, no double counts or template allocations; fair eligible waitlist ordering, concurrent promotion, decline/expiry, notification failure and no automatic rejoin. Disabled modes return supported errors. |
| G2 | External/compound authority BK-02 | One authority per pool; unsupported operation refused; timed-out confirmation, duplicate/late callback, partial commitment, failed amendment/cancellation, provider change/cutover freeze/rollback and source blackout reconciled with receipts and no false finality. Native mode runs without provider, payment, Attendance or Scheduler. |
| G2 | Policy/commercial/outcome §4 | Approval/entitlement/deposit required only when configured or legally applicable; late approval/payment does not revive expired hold; direct API/worker cannot bypass procedure; cancellation terms and changed revisions preserved; Attendance and service outcome provenance distinct; no payment/refund assertions. |
| G2 | Isolation BK-04/05 | Anonymous, guest, delegated, customer, staff, service, tenant/admin and installation contexts; cross-tenant/group ID guessing, forged scopes/callback, revoked delegation, expired assurance, bulk/export/report access, hidden resource inference and direct path denied; public fields only; no privilege from enablement or identity of payer. |
| G2 | Integrity, privacy and evidence | Real transactional outbox and atomic allocation/history; source revisions and event duplicate/gap handling; scoped export/import stage and conflict, CSV safety, rights correction/erasure, legal holds and restore disposition; required audit failure gates, logging degradation and safe error catalogue; no secret/PII leak. |
| G2 | Reports, caching and discovery | Known dataset reconciles utilisation, counts, lead times, waitlist, unknown coverage and CSV/JSON; cache invalidation and permission change, Search withdrawal and outage, no stale confirmation; calendar export only authorised actual occurrences. |
| G2 | Configuration, operations and performance | Scoped precedence, invalid/absent setting, disabled feature servicing, startup/upgrade/shutdown, worker interruption/lease/retry and backlog visible; satisfy §5 measurable workload and limits; source outage isolated; no unbounded work. |
| G3 | Independent consumption and provider | From root CONTRACT.md alone, compose headless native Booking with real scoped database, IAM, Clock, Configuration and evidence/transport contracts, one documented composition and applicable 50-line ceiling, no private source. Verify DB-01 and applicable UTC-01, actual restart/restore, scope grants/RLS, source event delivery and recovery; selected optional providers demonstrate actual contract behaviour and failure. |
| G3 | Presentation and resources | Compose enabled workspace with theme; verify §6 visual composition, adaptive layouts, calendar/list parity, complete customer and administrative journeys, representative unaided task completion and correct outcome interpretation. Exercise specified widths, keyboard, touch, screen reader, light/dark/high contrast, message keys/help visibility and locale/zone fallback; no serious or critical axe findings or critical usability failures. Record manual visual and usability review and owner visual approval separately from automated accessibility and functional evidence. Absent presentation preserves headless. |
| G4 | Integrated host | Compose native and selected external/commerce/attendance/course flows through public contracts, verify actual authority and end-to-end outcomes, no host-owned reusable booking rules; protected workspace and direct API enforcement, source outage/recovery, independent installation isolation and applicable APP-01–04 and selected provider gates. |

Acceptance requires reconciliation of the provider entries in Host passes. The source design settles ownership and intended semantics; exact provider binding compatibility and production readiness remain to be evidenced.


## Policy versioned definition and evaluation binding (compatibility 1)

The existing generic `policy.qualify` projection is retained for compatible narrow constraints; it cannot stand in for a versioned definition or required procedure. Booking owns the declared booking facts, operators/outcomes meaning, scope eligibility, immutable proposal and execution. The Policy owner owns rule applicability, precedence, versions and procedure requirements, not Booking's decision. Use the full PolicyService contract through a separately composed scoped provider. The following additive `versioned` member is a structural compile-time projection of the published target and not a runtime import of Policy.

~~~ts
import type { PolicyService, Definition, EvaluationInput, Evaluation, OperationBinding, Result, Qualification, Ref as PolicyRef } from '@nuxt-layers/policy'
export type BookingVersionedPolicy<C = ProviderRequest> = Pick<PolicyService<C>,
  'registerDefinitions'|'resolvePolicy'|'evaluatePolicy'|'qualifyEvaluation'>
~~~

At trusted composition, submit complete source-owned Definition contributions through registerDefinitions: exact semantic version, scope combinations, field types/bounds, source operation IDs, outcome semantics, exhaustive precedence/combination, declared procedure routes/parameter types, absence treatment and retention class. These are Booking-owned declarative inputs, not guesses derived from a legacy numeric version or a user request. Require successful registration against the exact immutable definition before the selected governed mode becomes ready. A numeric legacy version maps only to a unique explicitly registered semantic-version alias from the Booking definition registry, with complete semantic identity; no conversion by convention. Source context is the verified workload and actual tenant/group, not the end-user assertion. The provider adapter receives ProviderRequest after authority resolution, maps Booking Ref.source to Policy Ref.owner, actual installationId plus tenantId/groupId to Policy scope.kind='group' with id/owningGroupId equal to that group; ownerAccountId and any organisationId derive only from verified ownership (not creator or caller). Use exact source operation/ref and source revision and Cryptographic proposal digest in OperationBinding; request deadline bounds the call, does not prove cancellation.

Construct Facts only from Booking-owned validated domain facts and the registered field declarations. Boolean values remain boolean, decimals/integers convert from exact canonical source text, typed identifiers are scoped and verified through source ownership (never stringify an arbitrary Ref). Enumerated set, timestamp, required and missing values follow Policy's declared schema. Refuse unsupported or lossy conversion. Result.ok is not permission: inspect Evaluation.status, exact definition/revision/digest, scope, operation and expiry; none of unknown/unavailable/invalid/expired/indeterminate/superseded/not_yet_effective permits. For positively confirmed no_applicable_policy use the Booking definition's declared absence treatment; never infer absence from an unavailable or incomplete response. For resolved map the owner-declared outcome only through Booking's own enforcement table, independently check IAM and booking domain constraints, preserve the exact full requiredProcedures array and qualification. If any procedure is required, independently obtain current Workflow proofs and recheck Policy.qualifyEvaluation before admission; bind prior evaluation, exact operation and previous governing revision. Never flatten a required procedure to a favourable generic boolean. Generic qualify remains supported only when the result is losslessly representable by QualifiedFact and contains no unrepresented obligations; otherwise return refused/unknown and use the versioned facet. No positive rule from cache alone; receipt and source validity are upper limits, and recheck currentness at the consequential operation. No Policy callback into Booking mutation.

The prior provider matrix reference to unpublished Policy remains a master-branch publication status until Policy PR #2 and the Binding reconciliation are accepted. This is a coordinated target contract, not a released provider. Independent substitutes exercise registration, exact decimal/fact validation, confirmed absence versus unknown, disallowed outcomes, changed revisions, required procedure route/parameters, missing completion and expiry.

## Scheduler task contribution binding (target version 1)

The existing BookingTask and optional scheduler.register signatures are retained. The owner composition supplies a trusted Scheduler Contribution<Caller,Result<WorkResult>> with owner booking, verified exact installation/tenant scope, stable snapshot revision, registered owner handler declarations, and the unchanged task array. Numeric every means elapsed seconds (60 → everyMs 60000), never milliseconds; use Scheduler's general registerContribution for a trusted startup snapshot. Booking supplies resolveTaskCaller from verified workload/grant and exact source context, never invent caller from occurrence ID. Source check must re-evaluate current eligibility and deadline. Booking owns classifyTaskResult: known completed maintenance pass is completed only when each claimed item's technical outcome is definitive; remaining work is next bounded pass, not inferred business success. Refused stale/expired eligibility is not-eligible; confirmed transient no-effect is retryable-failure; definite permanent failure permanent-failure; any ambiguous or unqualified item is unknown and reconciled against Booking's original work identity. No implicit success from void, transport or a successful timer. The existing scheduler.register wrapper resolves only after qualified registration of all contributions; rejection/uncertainty throws safe error and reconciles the same snapshot/key, never blind registration. Booking's original single-schedule facet is unchanged. Host supplies no Booking worker logic; independent mocks preserve scope, deadline, fencing, source outcome and unknown recovery.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned identifiers. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.


## Pricing compatibility v1 — additive target binding

The authoritative source is Pricing's root CONTRACT.md (target v1); use only its public types and typed service. This section coordinates the approved owner boundary; it is not a release, implementation or change to legacy public shapes. Reference resolution, scope, purpose, actor, deadline and permission are independently qualified before every call; no browser-supplied authority. No consumer price calculation, storage access, synchronous reverse dependency or speculative fallback. Unknown effect reconciles by the original operation identity and stable key; new keys must not be used to hide uncertainty.


For the selected priced offering, supply qualified seller, offer reference, subject, quantity, unit, service time, currency and evidence to Pricing's CommercialPricingFacetV1.Service. Pricing issues or verifies quote and decision; Booking preserves exact immutable reference, revision/digest, components, coverage and expiry. Free mode uses the approved independent basis, not a fabricated zero price; if paid price is missing or stale hold the monetary action. Booking remains capacity authority; a quote cannot reserve a slot or establish acceptance. Order/Checkout coordinate commercial confirmation and any Pricing promotion commitment; Booking sends qualified outcome only if the approved commercial binding designates it as the commitment source. Never recalculate tax or discounts, infer a charge/refund or bypass Billing/Order. No new runtime dependency of Pricing on Booking; the conditional interaction is supplied through source evidence and caller context. Existing Booking public signatures and provider declarations unchanged.
