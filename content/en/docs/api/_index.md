---
title: API reference
linkTitle: API reference
weight: 60
description: >
  What the Fortuna API accepts and returns: how callers authenticate, who may call what, the response envelope and error statuses, paging, filtering and sorting, rate limiting, and the 35 endpoint groups.
---

This page is the map to the Fortuna API. It explains the rules every endpoint
shares, then lists the endpoint groups. The endpoints themselves, with their
parameters and schemas, are in the [API explorer]({{< relref "/docs/api/explorer" >}}),
which renders the API's OpenAPI document.

The list of endpoints follows that OpenAPI document, which is generated from the
code. The [System Requirements Document](https://github.com/artur-rios/fortuna-api/blob/develop/docs/requirements/System%20Requirements%20Document.md)
describes the intended surface and differs from the real one in places (it lists
`PUT /api/me`, which does not exist), so when the two disagree this page follows
the OpenAPI document and the code. The counts below were taken from the document on
fortuna-api's `main` branch on 2026-12-30, the release v4.7.0 of the API.

## Authentication

Every endpoint needs a valid bearer token, except the
[anonymous routes](#anonymous-routes) listed below. Send the token in the
`Authorization` header as `Bearer <token>`. A missing, malformed, expired or
wrongly signed token is answered with `401 Unauthorized`.

In connected mode the token is a **JWT issued by Heimdall**, the identity
provider Fortuna is registered with. The API validates it **locally**, without
calling Heimdall on the request path: it checks the ES256 signature against the
public keys Heimdall publishes (`FORTUNA_HEIMDALL_JWKS_URL`), the issuer, the
audience and the expiry, with no allowance for clock skew. The issuer and
audience are the `FORTUNA_AUTH_TOKEN_ISSUER` and `FORTUNA_AUTH_TOKEN_AUDIENCE`
settings, which must be Heimdall's own (`heimdall` and `heimdall` by default).
Heimdall gives every scope's tokens that audience, so the API also checks that
the token is for Fortuna's scope (`FORTUNA_HEIMDALL_SCOPE_ID`): a user's scope
must be Fortuna's, a scope administrator must own it, and a system administrator
is admitted whatever the scope. Any other token is answered `401`; see
[Connecting to Heimdall]({{< relref "/docs/installation#connecting-to-heimdall" >}}).
The token carries the user's identifier and a numeric role, using Heimdall's
values: 1 for a system administrator, 2 for a scope administrator, 3 for a user.

Callers do not talk to Heimdall to sign in. They call Fortuna's own
`/api/auth/*` routes, and Fortuna forwards each exchange to Heimdall with its
scope attached. The full sequence, including two-factor sign-in, is in
[Signing in through Heimdall]({{< relref "/docs/architecture#signing-in-through-heimdall" >}}).
Because a token is never checked against Heimdall after it is issued, a token
revoked there stays valid in Fortuna until it expires.

### Local mode: the local account

A local-mode installation has no Heimdall to reach. It has its own
**local account**, created through `POST /api/local-accounts` (or its native
equivalent) and signed in through `POST /api/local-accounts/authenticate`. The
token it returns is local to the installation, and the account holds the
user role. The native core offers the same routes in process through a C
interface instead of HTTP, derived from the same OpenAPI document; not every route is
exported: the ones that need the network or a host are left out. How that works and what is missing is in
[the local account]({{< relref "/docs/architecture#local-mode-the-local-account" >}})
and [what local mode does not offer]({{< relref "/docs/architecture#what-local-mode-does-not-offer" >}}).

### Anonymous routes

The API denies by default: an authenticated caller is required unless a route is
explicitly marked anonymous in the code. Eighteen routes are. **The OpenAPI
document does not mark them**, so this table, checked against the controllers,
is the place to find them.

| Route | Purpose | Rate limited |
| --- | --- | :---: |
| `GET /healthcheck` | Liveness: the service name and the contract version, no dependency checks. | No |
| `GET /api/server` | Whether the instance takes payments and, if so, the plans and their prices. | No |
| `POST /api/auth/login` | Exchange an email and password for a token or a two-factor challenge. | Yes |
| `POST /api/auth/google` | Exchange a Google ID token for a token. | Yes |
| `POST /api/auth/2fa/verify` | Complete a two-factor challenge. | Yes |
| `POST /api/auth/2fa/challenge/resend` | Send a new code for an outstanding challenge. | Yes |
| `POST /api/auth/password-recovery` | Ask for password-recovery instructions. | Yes |
| `POST /api/auth/password-reset` | Set a new password with a reset token. | Yes |
| `POST /api/auth/register` | Register a connected identity. | Yes |
| `GET /api/auth/registration-mode` | The registration mode of Fortuna's Heimdall scope, so a sign-up page knows whether to ask for an invitation code. | Yes |
| `POST /api/auth/invitations/check` | Check whether an invitation code would be accepted now. | Yes |
| `POST /api/auth/verify-email` | Verify an address, or confirm a sign-up. | Yes |
| `POST /api/billing/{provider}/webhook` | Receive a signed event from the payment provider (`moneta`). | Yes, at its own limit |
| `GET /api/local-accounts/status` | Whether this installation has a local account, so a client offers sign-in or creation. | Yes |
| `POST /api/local-accounts` | Create the local account. | No |
| `POST /api/local-accounts/authenticate` | Sign in to the local account. | Yes |
| `POST /api/local-accounts/recover` | Spend a recovery code to regain access. | Yes |
| `POST /api/local-accounts/password-reset` | Always refuses with `404`: a local account has no password reset. With local authentication on, the message is `PasswordResetUnavailable`. | No |

The local-account routes answer `404` when local authentication is turned off.
`POST /api/local-accounts/password-reset` answers `404` whether it is on or off
(`PasswordResetUnavailable` when on). Regenerating recovery codes with
`POST /api/local-accounts/recovery-codes/regenerate` for an account that is not
a local account also answers `404`
(`LocalRecoveryCodeRegenerationMessages.LocalAccountOnly`).
The credential routes give one
`401` for any rejected credential, so a response never reveals whether an
account exists.

## Authorization

Authentication says who the caller is; the role says what they may do. The
routes fall into five groups. The count of each, taken from the code, adds up to
the 162 operations in the document.

| Who may call | Operations | Routes |
| --- | ---: | --- |
| Anyone | 18 | The [anonymous routes](#anonymous-routes). |
| Any signed-in caller | 10 | `GET /api/currencies`, `GET /api/currencies/{code}`, the `/api/auth` routes that act on the caller's own session (Google sign-out, resend verification, the two-factor status, enable, confirm and disable, and two-factor recovery-code regeneration), and `POST /api/local-accounts/recovery-codes/regenerate`. |
| The user role | 127 | Everything that touches financial data: accounts, cards, investments, transactions, transfers, categories, reports, imports, exports, attachments, the audit trail and the caller's own profile and consents, and with them the subscription routes and the two `/api/sync` routes a local copy reads. Four of these, `POST /api/me/data-export`, `GET /api/me/data-export/{jobId}`, `POST /api/me/data-import` and `GET /api/me/data-import/{jobId}`, also accept a system administrator. |
| Installation administrator | 2 | `POST /api/exchange-rates` (record a manual rate) and `POST /api/exchange-rates/sync`. A Heimdall system administrator, or the owner of a local-mode installation signed in with its local account. |
| System administrator | 5 | `GET /healthcheck/detailed`, `DELETE /api/users/{id}` (erase a user), `GET /api/users` (the users with their plan, nothing financial), and `PUT` and `DELETE /api/users/{id}/grant` (grant a plan to a user, or take the grant back). |

A caller with the wrong role gets `403 Forbidden`. Three rules sit on top of
the roles, from the authorization matrix in the System Requirements Document:

- **Nobody reads another user's records.** An administrator who targets a
  financial record is refused with `403`, because administering an instance gives
  no access to what is in it. A user who names a record that belongs to someone
  else gets `404`, the same answer as for a record that does not exist, so that
  no response reveals what another user holds.
- **Managing who may sign in is Heimdall's job**, not Fortuna's. The
  administrator routes for users in Fortuna are erasure, `DELETE /api/users/{id}`,
  and, on an instance that takes payments, the list of users and the grant of a
  plan.
- **A local account can do everything an account owner can**, except use a
  network source (it has no network offline), so its imports are files only.

## The response envelope

Responses from the API use one envelope. The native core uses the same one.

| Field | Type | Meaning |
| --- | --- | --- |
| `data` | any | The result of the request. On a failure it is `null`, except for a billing or sync refusal, where it is an object whose `code` names the refusal (`subscription-required`, `attachment-quota`, `changed-since` and the like; an `attachment-quota` refusal also gives `storedBytes` and `allowedBytes`). |
| `errors` | list of strings | Why the request failed. |
| `messages` | list of strings | Notes about the outcome that are not errors, such as a confirmation on success. |
| `success` | boolean | Whether the request succeeded. Read only. |
| `timestamp` | date and time | When the response was made. |

For example, a refused request:

```json
{
  "data": null,
  "errors": ["PageSize must be at least 1."],
  "messages": [],
  "success": false,
  "timestamp": "2026-10-13T12:00:00Z"
}
```

`success` is not stored: it is true when `errors` is empty. A role refusal
(`403`) uses the same envelope without the `data` field.

A few responses are not wrapped in it: the two health routes return their own
report, and the responses that are files (a data export, an attachment, a
finished personal-data archive) return the file. A file comes back unwrapped
only when the request succeeds and a file is there to return. When it does not,
as when the export or personal-data archive is not ready yet or the request is
refused, the response is the ordinary envelope: this is true of the export
retrieval route (`GET /api/exports/{id}`), `GET /api/me/data-export/{jobId}`
and the attachment download alike.

Some errors carry no envelope either, because they are answered before or
outside the controllers:

- a `401` for a missing or invalid token has no body, only
  `WWW-Authenticate: Bearer`;
- the rate limiter's `429` has no body;
- a `415` for a JSON body sent as another media type, and the `403` of the two
  installation-administrator routes, are problem details
  (`application/problem+json`);
- what the web server refuses before the API sees the request (`400`, `408`,
  `414`, `431`, `505`) has no body, and so do the `404` for a path that matches
  no operation and the `405` for a known path asked with another method;
- the proxy in front of a deployed API answers `502` and `504` as plain text.

## Errors

Handlers do not throw for expected failures. They return an error message, and
the controller turns the message into a status through a map of its own, merged
over a shared one; a failure whose message no map holds is answered `400`. A few
statuses come from the filters and middleware around the controllers instead:
authentication, roles, the rate limiter, the billing gate and the local copy
protocol. The table is the summary.

| Status | When |
| --- | --- |
| `400 Bad Request` | A value is invalid. The message names the failing field. Also an attachment, workbook or PDF over its size limit, and, on the thirteen operations that check it, a query parameter the operation does not read. |
| `401 Unauthorized` | The token is missing, invalid or expired, or names no Fortuna identity, or credentials were rejected. |
| `402 Payment Required` | On an instance that takes payments: the caller has no subscription that admits the server (`subscription-required`), the plan does not include Open Finance (`open-finance-required`), or a payment is overdue (`payment-overdue`). The code is in `data.code`. The local account and administrators are never refused, and an instance without payments never answers it. |
| `403 Forbidden` | The role is not allowed, a financial record was targeted by an administrator, or consent for external data processing is required. |
| `404 Not Found` | The record does not exist, **or belongs to someone else**; also a local-account route when local authentication is off, and the two `/api/sync` routes when the instance offers no local copies. |
| `409 Conflict` | A conflict with existing data, such as hard-deleting a record that has not been soft-deleted first, or an exchange rate that is not available for a conversion. On an instance that takes payments, also a bank connection past the plan's count (`connection-limit` in `data.code`). In a local copy's write, an id the device assigned that is already taken (`id-taken`), or a copy whose account was erased (`copy-account-erased`). |
| `410 Gone` | Only on `GET /api/sync/changes`: the cursor is older than the changes the server still keeps (`cursor-expired` in `data.code`), so the local copy that sent it takes a fresh copy. |
| `412 Precondition Failed` | On an instance that offers local copies, a write to a record's own route sent with `If-Match`: the record's version is now greater than the one the header names (`changed-since` in `data.code`), and the write is not applied. Where local copies are off the header is ignored. |
| `413 Payload Too Large` | The request body is larger than the server accepts (30,000,000 bytes by default; 65,536 for the billing webhook). Also, on `POST /api/me/data-import`, an archive over its size limit, or one whose attachments would pass the plan's storage; and, on an instance that takes payments, an attachment upload that would pass the plan's storage (`attachment-quota` in `data.code`, with the bytes stored and allowed). |
| `415 Unsupported Media Type` | The body was sent in a media type the operation does not read. |
| `422 Unprocessable Entity` | Only on `verify-email`: confirming a sign-up needs the password chosen at sign-up, and none was sent. |
| `429 Too Many Requests` | The rate limit was reached, or Heimdall's was (see [Rate limiting](#rate-limiting)). |
| `500 Internal Server Error` | An unexpected failure. `errors` holds a generic message and nothing of the exception. |
| `503 Service Unavailable` | A dependency is down: file storage, Heimdall, Pluggy, the exchange-rate source when it is not configured, or the payment provider. The message gives no upstream detail. Also a local copy's write whose `Fortuna-Replay-Id` is still being applied; it carries `Retry-After`. |

A few more statuses come from the web server and the proxy, not from the API's
own code, and every operation lists them: `408`, `414`, `431` and `505` from the
web server, and `502` and `504` from the proxy in front of a deployed API.

A request that is accepted for later work, such as a registration, a data export
or an export job, is answered with `202 Accepted`. The OpenAPI document now
lists, on each operation, every response a client can receive, from every layer
down to the proxy in front of the API, so the explorer has the per-route list
and the table above is the summary. The calendar dates the API accepts are
`yyyy-MM-dd`, and amounts are
sent and returned as decimal strings, never as floating-point numbers.

## Pagination, filtering and sorting

List endpoints take their paging, sorting and filters as query parameters.

| Parameter | Meaning |
| --- | --- |
| `PageNumber` | Which page, starting at 1. |
| `PageSize` | Items per page, at least 1. A larger value is capped at the instance's maximum, 100 unless `FORTUNA_PAGE_SIZE_MAX` says otherwise. |
| `SortBy` | The field to order by. Each endpoint accepts its own names and has its own default (accounts sort by `Name`, transaction search by `OccurredOn`). An unsupported name is a `400` that lists the valid ones. |
| `Descending` | `true` to reverse the order. The transaction search defaults to newest first. |
| `IncludeDeleted` | Include soft-deleted records, on the endpoints that offer it: the lists of accounts, budgets, categories, counterparties, cards, goals, investments, recurring transactions, tags, transactions and a transaction's attachments, and the reads of one account, budget, category, goal, installment plan, transaction or transfer. |
| `DeletedOnly` | Only the soft-deleted records, on the accounts list and the transaction search. |

Beyond these, each list has filters of its own, listed in the explorer. For
example, accounts filter by `Name`, `Institution`, `AccountType` and
`CurrencyCode`. The transaction search filters by `From` and `To`, account, card,
category, tag, counterparty, `Direction`, a minimum and maximum amount, free
`Text` and more, and can show figures in a `DisplayCurrencyCode` at a
`FigureDate`.

A page comes back in the envelope, with the paging fields next to the usual
ones:

| Field | Meaning |
| --- | --- |
| `data` | The items of this page. |
| `pageNumber`, `pageSize` | The page that was returned. |
| `totalItems`, `totalPages` | The size of the whole result. |
| `nextPageToken`, `hasNextPage` | Part of the envelope's shape, but the API pages by number and never sets a token: `nextPageToken` is `null` and `hasNextPage` is `false` on every page. Compare `pageNumber` with `totalPages` to know whether more remain. |

Twelve lists answer this way: accounts, the audit trail, connections, cards, a
card's statements, import jobs, an import job's records, investments, an
investment's valuations, recurring transactions, a transaction's attachments and
the administrator's list of users.

The transaction search differs: its `data` is an object holding `items`,
`pageNumber`, `pageSize`, `totalItems`, `totalPages` and `totals`, the sums over
the whole matching set.

The local copy's change feed does not page by number: `GET /api/sync/changes`
takes `after`, an opaque cursor, and `limit` (1 to 1,000, 500 by default), and
answers the cursor to read the next page after and whether more remain.

The reports have their own parameters as well: an aggregate takes a
`Dimension` (period, category, account, card, counterparty or tag), a
`Granularity` and a date range, and a drill-down takes the `Key` of the group to
open; the explorer lists the rest. The explorer also lists `PageNumber` and
`PageSize` on `/api/reports/aggregate`, `/api/reports/drill-down`,
`/api/reports/net-position` and `/api/projections/cash-flow` and
`/api/projections/commitments`, but the aggregate, net-position and projection
outputs are not paged. Only the drill-down pages its `transactions`
(`TransactionDrillDownOutput` carries `pageNumber`, `pageSize`, `totalItems` and
`totalPages`).

## Rate limiting

Thirteen anonymous routes share one rate limit: the ten anonymous `/api/auth`
routes and the local-account `authenticate`, `recover` and `status` routes. The
limit is **10 requests per minute per client address**, counted in a fixed
one-minute window, with no queue. The eleventh request in a window is answered
with `429 Too Many Requests`. The billing webhook has a limit of its own, 300
requests per minute per client address.

- **The client address is the key.** IPv6 addresses are grouped by their /64
  prefix, so rotating addresses within one prefix does not escape the limit, and
  an IPv4 address mapped into IPv6 counts as the IPv4 address. Behind a reverse
  proxy, the address is the real client's only if the proxy is configured as a
  trusted one.
- **Heimdall has its own limit**, on the requests Fortuna forwards. Unless
  `FORTUNA_HEIMDALL_CALLER_KEY` is set, every user of one Fortuna instance shares
  Heimdall's budget, so a busy instance can see `429` before an individual
  caller reaches ten. That `429` carries the message "Too many attempts. Wait a
  minute and try again."
- **Authenticated routes have no limit** in the API. Outbound calls to other
  services back off and respect those services' own limits.

The proxy and caller-key settings are under
[Reverse proxy and client addresses]({{< relref "/docs/operations#reverse-proxy-and-client-addresses" >}})
on the [Operations]({{< relref "/docs/operations" >}}) page.

## Endpoint groups

The document groups its 162 operations over 125 paths into 35 tags. Where a
group has both `DELETE {id}` and `DELETE {id}/hard`, the first is a soft delete
and the second removes a record that is already soft-deleted.

| Tag | Operations | What it covers |
| --- | ---: | --- |
| Accounts | 8 | Financial accounts: list, create, read, update, soft and hard delete, restore, and the computed balance. |
| Attachments | 3 | Read (download), delete and hard delete one attachment. |
| AuditEntries | 1 | The caller's own audit trail, filterable by entity, operation, outcome and date. |
| Auth | 17 | Connected sign-in through Heimdall: login, Google, registration, the registration mode and invitation check, email verification, password recovery and reset, and two-factor setup and verification. |
| BillingWebhook | 1 | Receive the payment provider's signed events. |
| Budgets | 6 | Budgets: list, create, read, update, delete, and consumption against the budget. |
| Categories | 8 | Categories: the usual lifecycle plus reassigning the records of one category to another. |
| Connections | 5 | Open-banking connections: list, create, read, reauthenticate, revoke. |
| ConnectionSynchronization | 1 | Start a synchronization of one connection. |
| Counterparties | 6 | Counterparties: list, create, update, delete, merge two, and a suggested category. |
| CreditCards | 8 | Credit cards: the usual lifecycle plus a card's statements. |
| Currencies | 2 | The supported currencies, and one by code. |
| DataSources | 1 | List the data sources the API offers. |
| DetailedHealthCheck | 1 | Administrator-only health of the service and each dependency. |
| ExchangeRates | 3 | Convert amounts between currencies; record a manual rate; synchronize rates. |
| Exports | 2 | Request a data-set export and retrieve its result. |
| Goals | 6 | Goals: list, create, read, update, delete, and progress. |
| HealthCheck | 1 | Anonymous liveness. |
| ImportJobs | 4 | Import jobs: list, read, read the imported records, and retry. |
| Imports | 2 | Import an Excel workbook or a PDF statement (multipart upload). |
| InstallmentPlans | 4 | Create, read, delete and restore an installment plan. |
| Investments | 10 | Investments: the usual lifecycle, movements, and valuations (list and record). |
| LocalAccounts | 6 | The local account: whether one exists, create, authenticate, recover, regenerate recovery codes, and a password reset that always refuses. |
| Me | 9 | The caller's profile, processing consents, personal-data export, restoring a personal-data archive, and self-erasure. |
| Projections | 2 | Cash-flow and committed-obligation projections. |
| RecurringTransactions | 6 | Recurring transactions: the usual lifecycle plus materializing due occurrences. |
| Reports | 4 | Aggregate, drill-down, net position, and a generic table query. |
| Server | 1 | Whether the instance takes payments, and the plans with their prices. |
| Statements | 3 | Read, close and settle a credit-card statement. |
| Subscription | 5 | The caller's subscription: read it, start a checkout, change plan or period, cancel, and open the provider's customer area. |
| Sync | 2 | What a local copy reads from the server: the account's change feed and the current state of chosen records. |
| Tags | 4 | Tags: list, create, update, delete. |
| Transactions | 12 | Transactions: search and the usual lifecycle, attachments, tags, reconciliation, and restore. |
| Transfers | 4 | Create, read, delete and restore a transfer between accounts. |
| Users | 4 | Administrator routes: list the users with their plan, grant a plan or take the grant back, and erase a user. |

A few things to know when reading the explorer:

- The document describes **a contract version of `v1`** (`info.version`), which
  is independent of the API's release numbers. `GET /healthcheck` reports it.
- It declares **no servers**; use the address of the instance you run.
- Its single security scheme is a bearer JWT, "the Heimdall JWT bearer token",
  but no operation says whether it applies. See [Authorization](#authorization)
  and the [anonymous routes](#anonymous-routes) above.
