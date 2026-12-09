# Manager Account Management Contract

| Contract posture | Value |
| --- | --- |
| Product semantic | Manager account mutation authority |
| Owner | Carelog Product Main |
| Scope | Carelog-local update and delete of a Manager account through the generic user API |
| Related contracts | [Customer ownership](customer-ownership.md), [Authenticated Carelog context](authenticated-carelog-context.md) |
| Jira | RPL-465 (parent RPL-64) |
| Wire/schema status | Not defined by this contract; the HTTP status below is the only wire commitment |

## Product semantic

A Manager may update or delete only the Manager's own account. The authenticated principal's `publicId` must equal the target account's `publicId`. Membership in the same organization does not grant authority over another Manager's account.

## Invariants

| Caller and target | Result |
| --- | --- |
| Manager acts on own account | Allowed |
| Manager acts on another Manager in the same organization | Rejected as `404 Not Found`; target unchanged |
| Manager acts on a Manager in another organization | Rejected as `404 Not Found`; target unchanged |
| Target is a Customer record | Rejected as before (`403 Forbidden`); Customer changes go through the Customer API |
| Unauthenticated caller | Rejected by authentication, unchanged |

### Existence is not disclosed

Another Manager's account is answered with the same `404` as a nonexistent account, so a caller cannot learn whether a `publicId` exists.

### Enforced in the service layer

The self-only check belongs to the application service, not only the web layer, so every caller of the update and delete operations is subject to it. The requester is the authenticated principal supplied by the trusted context; a client-supplied identifier is never the source of authority.

## Missing and Deferred

- Read behavior of `GET /users/**` is not changed by this contract.
- Manager registration uses only the official path `POST /api/v1/auth/carelog/registration` (platform Core). The legacy public `POST /users/managers` registration path is blocked (RPL-480, 2026-12-09): it created accounts that could not log in, without any authentication. carelog-be removes the endpoint and its public-URL entry.
- Administrator or organization-owner roles that may manage other Managers are not defined.
- Error body schema, audit logging, and rate limiting are not defined.
- Persistence or migration changes are not part of this contract.

## Evidence

- Reproduction: `UserRouteOrganizationIsolationIntegrationTest` in `carelog-be` showed a same-organization Manager receiving `200` on PATCH and `204` on DELETE for another Manager before the RPL-465 fix.
