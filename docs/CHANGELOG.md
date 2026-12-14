# Cirreum.Authentication.SessionTicket Changelog

All notable changes to **Cirreum.Authentication.SessionTicket** are documented in this file.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) — [SemVer](https://semver.org/spec/v2.0.0.html).

---

## [Unreleased]

## [1.1.9] - 2026-12-14

### Updated

- Updated NuGet packages (.NET 10.0.16 security servicing wave).

## [1.1.8] - 2026-11-29

### Updated

- Updated NuGet packages (.NET 10.0.15 servicing wave).

## [1.1.7] - 2026-10-26

### Updated

- **`Cirreum.Domain`** — `5.1.0` → `5.1.1` (re-pinned against `Cirreum.Contracts` 6.2.0, host invocations). Where referenced, **`Cirreum.Messaging.Distributed`** — `2.0.6` → `2.1.0` (envelope `Subject`).

## [1.1.6] - 2026-10-25

### Updated

- Updated NuGet packages.

## [1.1.5] - 2026-08-29

### Updated

- Updated NuGet packages.

## [1.1.4] - 2026-08-25

### Updated

- Updated NuGet packages.

## [1.1.3] - 2026-08-24

### Updated

- Updated NuGet packages.

## [1.1.2] - 2026-08-20

### Updated

- Updated NuGet packages.

## [1.1.1] - 2026-08-19

### Updated

- Updated NuGet packages.

## [1.1.0] - 2026-08-17

### Added

- **Declares `SubjectKind.Unknown` — a continuation scheme.** A session ticket does not establish a
  subject; it re-presents one another scheme established. Whoever called the negotiate endpoint is
  who the ticket carries, and that is usually a person but need not be — an API-key-authenticated
  service opening a long-lived connection receives a ticket on the same path. This scheme therefore
  cannot know its subject kind, and `Unknown` is the truthful answer rather than a placeholder;
  claim authority belongs to the origin for the same reason. `AddSessionTicket(...)` registers and
  declares the scheme through `IAuthenticationBuilder.AddScheme` (the registration funnel,
  `Cirreum.AuthenticationProvider` 3.0.1) — this scheme composes through its verb and has no
  configured instances to register from.
- **Tickets carry and stamp their origin scheme.** `OpaqueSessionTicketIssuer` copies
  `SessionTicketIssueRequest.Scheme` onto the minted ticket, and the handler stamps a validated
  ticket's origin into `AuthenticationContextKeys.OriginScheme` (Kernel 2.1.1) so the subject's
  declaration re-resolves from the scheme that authenticated them. A ticket without an origin
  resolves `SubjectKind.Unknown` — degraded, never wrong.

### Changed

- **`DefaultSessionTicketPrincipalBinder` asserts only what the ticket knows.** The bound
  principal carries `sub` (modern OIDC, replacing the legacy `ClaimTypes.NameIdentifier` /
  `ClaimTypes.Name` pair) and no fabricated `name` — a session ticket is a continuation and
  does not know its subject's kind, let alone their display name. Issuers that know one pass
  `name` in the ticket's claims; the identity's name / role claim types are `name` / `roles`,
  so an issuer-supplied name drives `Identity.Name` and pass-through `roles` claims now
  actually drive `IsInRole` / `[Authorize(Roles = …)]`, which the trust-boundary docs already
  promised. The reserved (non-shadowable) set guards the identifier — `sub` and the legacy
  `NameIdentifier` — and `client_type`.
- Sample docs seed `Subject` from `ClaimsHelper.ResolveId(ctx.User)` rather than
  `Identity.Name` — a display name is not a stable identifier — show carrying the origin
  scheme from the stamped `AuthenticatedScheme`, and enforce authorization on the negotiate
  endpoint: the issuer does not re-authenticate, so the minting endpoint's authorization is
  the subject proof.
- The README's Two-Phase Auth section describes the two parallel paths onto a long-lived
  connection — authenticated at establishment (the ticket's canonical flow) versus anonymous
  then promoted — and their composition (a ticket as the in-band promotion evidence), rather
  than conflating SessionTicket with the pending-auth scenario. The stale
  `TwoPhaseAuth.Promote` static reference is gone. A worked in-band redemption sample shows
  the mid-connection upgrade, and the when-to-use guidance keys on connection/handoff shape
  rather than "REST-only" — every API call carries its own credential regardless of how
  API-first the app is.

### Changed

- Package description, README, and XML docs no longer advertise dropped roadmap items
  (JWT-variant tickets, cookie / query-string transports, a framework distributed-store
  package). The subprotocol transport remains the one possible future; distributed
  deployments register their own `ISessionStore`, which was already the design.
- The reserved constants `SessionTicketAuthenticationDefaults.DefaultCookieName` and
  `DefaultQueryParameterName` are removed outright with the transports they were reserved
  for. Removing a public constant is breaking on paper; deliberately treated as
  non-breaking cleanup because no shipped transport, framework code, or consumer reads
  them (verified 2026-08-16). `DefaultSubprotocolPrefix` stays with the one remaining
  possible future.

### Updated

- Updated NuGet packages.

## [1.0.11] - 2026-08-04

### Updated

- Updated NuGet packages (Cirreum spine 4.2.0 wave: `Cirreum.Contracts` 4.2.0 / `Cirreum.Domain` 4.2.0 and current patch releases).

## [1.0.10] - 2026-07-31

### Updated

- Updated NuGet packages (Cirreum spine 4.0.1 wave: `Cirreum.Contracts` 4.0.1 / `Cirreum.Domain` 4.0.1 / `Cirreum.Kernel` 2.0.1 / `Cirreum.AuthenticationProvider` 2.0.3).

## [1.0.9] - 2026-07-29

### Updated

- Updated NuGet packages.

## [1.0.8] - 2026-07-27

### Updated

- Updated NuGet packages.

## [1.0.7] - 2026-07-24

### Updated

- Updated NuGet packages.

## [1.0.6] - 2026-07-20

### Updated

- Updated NuGet packages.

## [1.0.5] - 2026-07-19

### Updated

- Updated NuGet packages.

## [1.0.1] - 2026-07-04

### Updated

- Updated NuGet packages.

## [1.0.0] - 2026-07-03

### Added

- **Initial release** as part of the **Cirreum 1.0 Foundation Reset** wave. NEW package — session-establishment credentials minted by app code (negotiate endpoints, webhook handlers) and validated at WebSocket / SignalR / gRPC handshake. No predecessor package — the concept lands here in its proper home under the Authentication pillar.
- Concrete implementations of the abstractions (defined in `Cirreum.AuthenticationProvider`):
  - `OpaqueSessionTicketIssuer` — generates cryptographically random 32-byte hex ticket values (optionally prefixed), persists via `ISessionStore`
  - `OpaqueSessionTicketValidator` — single-use: atomically consumes the ticket via `ISessionStore.ConsumeAsync` on first successful validation, then re-checks `ExpiresAt` as defense in depth
  - `InMemorySessionStore` — default `ISessionStore` suitable for dev / single-head deployments; atomic `ConsumeAsync`, lazy expiry eviction on read, and a background expiry sweep so minted-but-never-redeemed tickets cannot accumulate unbounded (`IDisposable`)
  - `DefaultSessionTicketPrincipalBinder` — sub + name + claims pass-through `ClaimsPrincipal` builder; drops pass-through claims that collide with the framework-owned identity types (`NameIdentifier`, `Name`, `client_type`) so a ticket cannot spoof the bound subject
- ASP.NET Core scheme infrastructure:
  - `SessionTicketAuthenticationHandler` — reads `Authorization: Bearer {ticket}`, validates the opaque value verbatim via `ISessionTicketValidator`, builds the principal, and advertises `WWW-Authenticate: Bearer` on challenge
  - `SessionTicketAuthenticationOptions` — no configurable members; the Bearer prefix is part of the opaque value (consumed by the selector for dispatch), not a handler option
  - `SessionTicketAuthenticationSchemeSelector` — `IBearerSchemeSelector` at `SchemeSelectorPriority.Session`; claims by prefix match, or (prefix-less) when the Bearer value is non-JWT-shaped
  - `SessionTicketAuthenticationDefaults` — scheme name + reserved cookie / subprotocol / query constants for 1.x
- Fluent registration via `AuthenticationBuilder.AddSessionTicket(string? bearerPrefix = null)`. The optional prefix is the leading segment of the opaque ticket value (Stripe-style `st_prod_…`); it drives the issuer (minting) and the scheme selector (dispatch). A prefix is required when more than one Bearer-probing provider is registered (enforced at boot by `BearerSchemeValidator`); the prefix-less mode falls back to JWT-shape disambiguation and is valid only when SessionTicket is the sole Bearer provider.
- v1.0 supports the `Authorization: Bearer` transport only — covers browser SPA (in-memory `access_token` sent as `Authorization: Bearer`) and webhook-handoff (partner returns response-body ticket, resends as Bearer on follow-up calls).

### Bearer-shape disambiguation

In prefix-less mode the selector treats JWT-shaped Bearer values (three base64url segments separated by dots) as not-a-SessionTicket and returns `(false, null)` so JWT-Bearer audience selectors can claim them downstream. SessionTicket only accepts opaque (non-JWT) bearer values. When a prefix is configured, the prefix alone commits dispatch and shape is irrelevant.

### Not yet shipped (planned for 1.x)

- JWT-variant tickets (RFC 7519 / RFC 8725 / RFC 9068 self-contained validation) — currently only opaque-variant ships
- WebSocket subprotocol transport (`Sec-WebSocket-Protocol: cirreum-st.{ticketValue}`) — for two-phase WS auth
- Cookie transport — for server-rendered apps that want HttpOnly cookie sessions
- Query-string transport (signed-download-style)
- Distributed `ISessionStore` (Redis / Cosmos DB) — currently only in-memory

These ship additively in future 1.x minor / patch releases without breaking the 1.0 surface.
