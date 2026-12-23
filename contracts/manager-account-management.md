# Manager Account Management Contract

| Contract posture | Value |
| --- | --- |
| Product semantic | Manager account mutation authority |
| Owner | Carelog Product Main |
| Scope | Carelog-local update and delete of a Manager account through the generic user API |
| Related contracts | [Customer ownership](customer-ownership.md), [Authenticated Carelog context](authenticated-carelog-context.md) |
| Jira | RPL-465 (parent RPL-64), RPL-606 |
| Wire/schema status | Not defined by this contract; the HTTP statuses and the Manager contact fields below are the only wire commitments |

## Product semantic

A Manager may update or delete only the Manager's own account. The authenticated principal's `publicId` must equal the target account's `publicId`. Membership in the same organization does not grant authority over another Manager's account.

## Invariants

| Caller and target | Result |
| --- | --- |
| Manager acts on own account | Allowed |
| Manager acts on another Manager in the same organization | Rejected as `404 Not Found`; target unchanged |
| Manager acts on a Manager in another organization | Rejected as `404 Not Found`; target unchanged |
| Target is a Customer record | Rejected as before (`403 Forbidden`); Customer changes go through the Customer API |
| Target is a Customer record held only in the DynamoDB store | Rejected as `404 Not Found`, the same as a nonexistent account, so the response discloses less than the `403` above; Customer changes still go through the Customer API |
| Unauthenticated caller | Rejected by authentication, unchanged |

### Existence is not disclosed

Another Manager's account is answered with the same `404` as a nonexistent account, so a caller cannot learn whether a `publicId` exists.

### Enforced in the service layer

The self-only check belongs to the application service, not only the web layer, so every caller of the update and delete operations is subject to it. The requester is the authenticated principal supplied by the trusted context; a client-supplied identifier is never the source of authority.

## Manager contact fields are not collected

Decided by the Owner on 2026-12-23 (RPL-606). The product does not use a Manager's phone number or address, so Carelog no longer accepts, returns, or stores them.

| Surface | Contract |
| --- | --- |
| `PATCH /users/{publicId}` request | `phoneEncrypted` and `addressEncrypted` are removed. `password` is the only field |
| `GET /users/user-id/{userId}`, `GET /users/email/{email}`, and `PATCH /users/{publicId}` responses | `phoneEncrypted` and `addressEncrypted` are removed. The other fields are unchanged |
| A client that still sends the removed fields | The fields are ignored. They cause no error and change nothing |
| Values already stored | Not deleted, not changed, and not returned. Physical deletion and dropping the columns need a separate approval |

Customer contact data is outside this change.

## Password changes

| Manager account | `PATCH /users/{publicId}` with `password` |
| --- | --- |
| Registered through platform Core | Rejected as `403 Forbidden`. The password belongs to the shared Identity, not to Carelog |
| Legacy account whose password Carelog holds | Unchanged: allowed for the Manager's own account |

The result does not depend on which storage Carelog uses.

## Missing and Deferred

- Apart from the removed contact fields, read behavior of `GET /users/**` is not changed by this contract.
- Where a Manager registered through platform Core changes the password is decided by the shared Identity, not here.
- Manager registration uses only the official path `POST /api/v1/auth/carelog/registration` (platform Core). The legacy public `POST /users/managers` registration path is blocked (RPL-480, 2026-12-09): it created accounts that could not log in, without any authentication. carelog-be removes the endpoint and its public-URL entry.
- Administrator or organization-owner roles that may manage other Managers are not defined.
- Error body schema, audit logging, and rate limiting are not defined.
- Persistence or migration changes are not part of this contract.

## Evidence

- Reproduction: `UserRouteOrganizationIsolationIntegrationTest` in `carelog-be` showed a same-organization Manager receiving `200` on PATCH and `204` on DELETE for another Manager before the RPL-465 fix.
