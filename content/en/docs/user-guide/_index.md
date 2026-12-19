---
title: User guide
linkTitle: User guide
weight: 50
description: >
  How to use the Fortuna interface, one use case at a time: what each screen does, what it asks for, and which parts are not built yet.
---

This guide describes the Fortuna interface (Fortuna UI) screen by screen. It is
organized by the interface's use cases, the numbered `UC-xx` items in the
[Use Case Specification](https://github.com/artur-rios/fortuna-ui/blob/develop/docs/requirements/Use%20Case%20Specification%20Document.md).
Every use case appears exactly once, under the heading "UC-xx: name", on the
page for its area. Button names, dialog titles and messages are quoted from the
application's code, not from the specification, so they are what you will see.

Where the specification and the code disagree, this guide describes what the code
does. Where a screen is not built yet, the guide says so in plain words instead
of describing it as if it worked. For the rules behind the screens (what a
transfer is, how installments are split, what consent covers) see
[Concepts]({{< relref "/docs/concepts" >}}). For how the interface reaches the
API or the native core, see [Architecture]({{< relref "/docs/architecture" >}}).

## Finding your way around

Every signed-in screen sits inside the navigation for your role, on every
platform, so no screen needs its address typed.

- **A wide window** (840 pixels and wider) keeps the whole list open in a drawer
  beside the screen.
- **A narrow window or a phone** shows the first four destinations in a bar at
  the bottom, and the rest under **More**, which opens the whole list.
- **An account owner** (and the local-mode user) sees Overview, Transactions,
  Recurring, Accounts, Credit cards, Investments, Insight, Budgets, Goals,
  Categories, Labels, Imports, Connections, Data sources, Deleted records, Audit
  trail, Settings and Privacy.
- **An instance administrator** sees Instance health, Settings and Privacy.
- **The home screen**, Overview at the address `/`, is the
  [Projections]({{< relref "/docs/user-guide/projections" >}}) screen: net
  position, projected balance and committed obligations.

Screens also link to their neighbours: the transactions grid opens a transaction
and the record form, a credit card opens its statements, an import job opens its
records, and the "set up X first" notices link to accounts, cards or categories.

Each page in this guide also names the **address** of every screen it describes,
for example `/accounts`, which is what a web browser shows and a link can open.

## Who can reach what

One guard decides this for every address, however it was reached: a typed web
address, a link, or a session restored at start (UC-46 below). Hiding a control
is never the protection: the guard and the API both refuse.

| Address | Signed out | Account owner (and the local-mode user) | Instance administrator |
| --- | --- | --- | --- |
| `/setup`, `/sign-in`, `/sign-up`, `/sign-in/two-factor`, `/password-recovery`, `/password-reset`, `/verify-email` | Yes | Redirected away | Redirected away |
| `/settings`, `/privacy` | Sent to sign in | Yes | Yes |
| `/admin` | Sent to sign in | Redirected to `/` | Yes |
| Every other address in this guide | Sent to sign in | Yes | Redirected to `/admin` |

This table was checked against the application's
[route table](https://github.com/artur-rios/fortuna-ui/blob/develop/lib/app/routes.dart)
and
[route guard](https://github.com/artur-rios/fortuna-ui/blob/develop/lib/app/route_guard.dart).
The details:

- Until an instance address has been chosen, every address sends you to
  `/setup`, even the sign-in screen. A build made for local mode counts as
  chosen from the start and starts past setup, and so does a build with an instance
  address built in. A signed-out user can still open `/setup` by its address on any
  build.
- A signed-out request for a protected address goes to `/sign-in`, and the
  address you wanted is remembered. After you sign in you are taken there if
  your role may reach it.
- A pending two-factor challenge counts as signed out.
- A signed-in user who opens one of the signed-out screens is sent to the
  remembered destination if there is one. The destination is checked again for the
  role, so one the role may not reach is ignored. Otherwise the user goes home: `/`
  for an account owner, `/admin` for an administrator.
- An address that matches no screen shows "No screen at" followed by the address,
  with a "Go to the overview" button. This applies to account owners; a signed-in
  administrator is redirected to `/admin` instead, and a signed-out user to
  sign-in.
- `/settings` and `/privacy` are the two screens both roles share. An
  administrator has no way into any financial screen.

```mermaid
flowchart TD
    A["An address is opened"] --> B{"Instance chosen?"}
    B -- "No" --> S["/setup"]
    B -- "Yes" --> C{"Signed in?"}
    C -- "No" --> D{"Signed-out screen?"}
    D -- "Yes" --> OK["The screen opens"]
    D -- "No" --> L["/sign-in, destination remembered"]
    C -- "Yes" --> Q{"Signed-out screen?"}
    Q -- "Yes" --> M{"Remembered destination the role may reach?"}
    M -- "Yes" --> W["Sent to the remembered destination"]
    M -- "No or none" --> HM["Sent home: / or /admin"]
    Q -- "No" --> R{"Role"}
    R -- "Account owner" --> O{"Administrative address?"}
    O -- "Yes" --> H1["Sent to /"]
    O -- "No" --> OK
    R -- "Administrator" --> P{"/admin, /settings or /privacy?"}
    P -- "Yes" --> OK
    P -- "No" --> H2["Sent to /admin"]
```

## UC-46: Guard a Route by Session and Role

This is a mechanism, not a screen: it is the guard described above. Its main
flow is that a route is requested, the single central guard checks it against
the current session and role, and either the screen opens or the guard
redirects. Its alternatives, as built:

- An account owner who asks for `/admin` is sent to `/` and is not told the
  address exists.
- A request with no session goes to sign-in with the destination remembered.
- A pending two-factor challenge is treated as no session.
- The guard re-evaluates on every navigation, not only at sign-in, so a change of
  role takes effect on the next move.
- Manipulating the client to reveal a hidden control achieves nothing, because
  the guard and the API refuse the action independently.

## Pages in this guide

| Page | What it covers | Use cases |
| --- | --- | --- |
| [Signing in]({{< relref "/docs/user-guide/signing-in" >}}) | Choosing an instance, signing in and out, Google, sign-up, password recovery, restoring a session. | UC-01, 03, 04, 05, 09, 11, 12, 47 |
| [Settings, two-factor and instance health]({{< relref "/docs/user-guide/settings" >}}) | Theme, locale and display currency, two-factor management, the administrator's health screen. | UC-10, 13, 45 |
| [Accounts, cards and investments]({{< relref "/docs/user-guide/holdings" >}}) | Financial accounts, credit cards and their statements, investments and their movements and valuations. | UC-14 to 18 |
| [Transactions and transfers]({{< relref "/docs/user-guide/transactions" >}}) | Recording, correcting and deleting transactions, transfers, reconciliation, attachments. | UC-19, 20, 21, 24, 35 |
| [Installments and recurring commitments]({{< relref "/docs/user-guide/installments-and-recurring" >}}) | Installment purchases, and the recurring commitments screen. | UC-22, 23 |
| [Spreadsheet]({{< relref "/docs/user-guide/spreadsheet" >}}) | The filterable, sortable, paged transactions grid. | UC-25 |
| [Categories, tags, budgets and goals]({{< relref "/docs/user-guide/organizing" >}}) | The category tree, tags and counterparties, budgets, goals. | UC-26 to 29 |
| [Imports and connections]({{< relref "/docs/user-guide/imports" >}}) | Data sources, connecting an institution, importing a file, following a job, reviewing imported records. | UC-30 to 34 |
| [Charts]({{< relref "/docs/user-guide/charts" >}}) | Aggregations drawn as charts, and drilling down to transactions. | UC-36, 37 |
| [Projections]({{< relref "/docs/user-guide/projections" >}}) | Net position, projected balance, committed obligations. | UC-38 |
| [Exports]({{< relref "/docs/user-guide/exports" >}}) | Exporting the transactions view as CSV, Excel or PDF. | UC-39 |
| [Deleted records and the audit trail]({{< relref "/docs/user-guide/deleted-records-and-audit" >}}) | Restoring or permanently removing deleted records, reading the audit trail. | UC-40, 41 |
| [Privacy and data rights]({{< relref "/docs/user-guide/data-rights" >}}) | Consents, the complete personal-data export, erasing the account. | UC-42, 43, 44 |
| [Local mode]({{< relref "/docs/user-guide/local-mode" >}}) | What works without a network, what works in it and what does not, the local account, attachments, and how the interface reaches the core. | UC-02, 06, 07, 08 |

The 47 use cases are all placed: 46 on the pages above and UC-46 on this page.

## What is not built or not released

The UI README named UC-04, UC-23 and UC-35 as the use cases that remain. All
three are now built: UC-04 and UC-23 on the `develop` branch, UC-35
(attachments) in the unreleased local-mode work. Reading the code turned up more.
This table is the whole list, and each item is explained on the page named.

| Item | State | Page |
| --- | --- | --- |
| UC-47, signing up | On the `develop` branch, not in the v1.0.0 release. | [Signing in]({{< relref "/docs/user-guide/signing-in#uc-47-sign-up" >}}) |
| UC-32, importing a file | The screen asks for the file only. The API also requires a target and, for a workbook, a column mapping. | [Imports and connections]({{< relref "/docs/user-guide/imports#uc-32-import-a-file" >}}) |

## Sources

This guide is written from the interface's
[Use Case Specification](https://github.com/artur-rios/fortuna-ui/blob/develop/docs/requirements/Use%20Case%20Specification%20Document.md)
and its code on the `develop` branch (the
[route table](https://github.com/artur-rios/fortuna-ui/blob/develop/lib/app/routes.dart),
the [router](https://github.com/artur-rios/fortuna-ui/blob/develop/lib/app/router.dart)
and the feature folders under
[`lib/features`](https://github.com/artur-rios/fortuna-ui/tree/develop/lib/features)),
checked on 2026-10-13. The code wins where the two differ.
