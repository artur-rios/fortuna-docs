---
title: Overview
linkTitle: Overview
weight: 10
description: >
  What Fortuna does and does not do, who it is for, and where the project stands.
---

## What Fortuna is

Fortuna is a personal finance system. It tracks a person's whole financial life
(bank accounts, credit cards, investments, expenses and earnings) in one place,
and turns that history into tabular views, drillable charts and forward
projections.

The problem it addresses is scattered data: one bank's app, another bank's
statement PDF, a broker's portal, a credit card invoice, and a hand-made
spreadsheet to make sense of the rest. Fortuna is built to answer two questions
without an afternoon of manual work: where did the money go, and where will I be
in six months? It is self-hostable, so the data stays on a machine or server you
control.

It is made of two repositories.

- **Fortuna API** is the back end: an HTTP API, built with ASP.NET Core on
  .NET 10, that owns the domain, the data and the integrations. It also contains
  a native core written in Rust, which exposes the same operations through a C
  interface so that a desktop app can work with no server at all.
- **Fortuna UI** is the front end: a single Flutter application for the web,
  Windows, Linux and Android that reads and writes everything through the API.
  The API owns the domain, the money and the integrations; the UI owns the
  experience.

## What it does

The list below is what the two READMEs describe. Where the interface does not
cover a feature yet, the [Status](#status) section says so.

- **Tracks holdings.** Bank accounts, credit cards (with billing cycles and
  statements) and investments, each with its own currency and history.
- **Records money movement.** Expenses, earnings and transfers, plus
  installment purchases and recurring commitments.
- **Brings data in from several sources.** Manual entry, the Pluggy open-banking
  service, Excel workbooks and supported PDF statement layouts, all behind one
  pluggable source contract. Today the supported PDF layout is the Nubank credit
  card invoice.
- **Handles multiple currencies.** Exact decimal arithmetic, and dated,
  attributable exchange rates from the Banco Central do Brasil's PTAX service.
- **Presents data as a table and as charts.** A spreadsheet-shaped table, and
  chart aggregations that drill down to the individual transactions behind a
  figure.
- **Projects the future.** From recurring commitments, unbilled installments and
  statements due.
- **Exports and attaches.** CSV, Excel and PDF exports, and attachments filed
  against transactions.
- **Honors data rights.** Consent before any third-party processing, a complete
  export of your personal data, and erasure of your account.
- **Runs in more than one shape.** Multi-user on a shared instance, or local
  mode on Windows, Linux, Android and the web through the native core. On an
  instance that offers it, a device can also keep a local copy of the account's
  server data, which works offline and syncs when it can.

## What it does not do

These are deliberate exclusions, not features that are still to come.

- **It does not move money.** No payments, no transfers executed at a bank, no
  trading. Fortuna reads and records; it never writes to a financial
  institution.
- **It does not give financial advice.** A projection is arithmetic over your own
  data.
- **It does not do tax filing or accounting compliance.**
- **It does not store bank credentials.** Open-banking access lives with Pluggy
  and is referenced by token.
- **It does not manage users.** Identity belongs to
  [Heimdall](https://docs.artur-rios.tech/heimdall-docs/). The one exception is
  the local account, which Fortuna owns because there is no network to
  reach Heimdall over.
- **The API does not render a user interface.** It serves the numbers and the
  Flutter client draws them.

The UI adds exclusions of its own.

- **It does not compute money.** Every balance, total, aggregation and
  projection is asked of the API. The client formats figures; it never derives
  them.
- **It does not own data.** The application keeps no store of its own for
  financial data; in memory it caches reference data only, for one session
  ([UI-BR-32](https://github.com/artur-rios/fortuna-ui/blob/develop/docs/initial/Business%20Rules.md)).
  Data is kept on a device in two cases, and in both the Fortuna core holds it
  in its SQLite database, not the application: local mode, where the core is the
  data's only home, and, since UI 2.2.0, a
  [local copy]({{< relref "/docs/user-guide/local-copy" >}}) of an account on a
  server. In a local copy the server's copy stays the real one: a change made on
  the device is sent to the server, and one the server refuses goes to a
  conflict list to be redone or discarded.
- **It does not parse or render files.** An import is uploaded whole, and an
  export is produced by the API and only saved by the client.
- **It does not talk to external services.** Everything is reached through the
  API. The one exception is Google, which issues a sign-in token that the API
  exchanges.
- **It does not run on iOS or macOS.**
- **It does not work offline outside local mode and a local copy.** Without
  either, a lost connection is reported, never disguised by a cache. A local
  copy works offline, says that it is offline, and sends its changes when the
  server is reached again.

## Who it is for

Fortuna is for individuals and households who want a single, trustworthy ledger
of their own money and are not willing to hand that data to a service they do
not control. The Project Overview documents of both repositories name these
roles.

| Role | What they do |
| --- | --- |
| **Account owner** | The everyday user. Records and reviews their own financial data, imports statements, connects banks, reads charts and projections. Sees only their own data. |
| **Instance administrator** | Runs a shared instance: manages the instance and watches its operational health. Has no access to anybody's financial records, and the UI shows an administrator no financial data anywhere. |
| **Local-mode user** | An account owner on a Windows, Linux or Android installation who keeps their data on the device, with no network and no identity provider. Signs in with a local account, created on the sign-in screen, and works against a local database. |

The business rules behind the first two rows are
[API-BR-01 and API-BR-02]({{< relref "/docs/concepts#ownership-and-isolation" >}})
for the API and
[UI-BR-21]({{< relref "/docs/concepts#ownership-and-isolation" >}}) for the
interface.

### Three ways to run it

The UI runs in three shapes, and the interface is meant to be the same in all
three.

- **Connected.** Signed in through the Fortuna API against the shared identity
  provider, talking to a remote instance. This is the normal path, and how the
  hosted web app opens.
- **Self-hosted.** The same experience, pointed at an instance you run yourself.
- **Local mode.** Windows, Linux and Android, where the installation
  carries the Fortuna core library (release builds do). The app calls the core
  in process, with no network and no server. It is the default for a new
  installation on those platforms, and the app remembers the mode you chose.
  On the web, in a browser that can run the core, **Use this device only** keeps
  the data in that browser
  ([Local mode on the web]({{< relref "/docs/user-guide/local-mode#local-mode-on-the-web" >}})).

A connected device can add a fourth arrangement since UI 2.2.0: on an instance
that offers local copies, **Keep a copy on this device** keeps the account's
data in the device's core, opened with a key held in the platform's secure
storage, and syncs it with the server while the app is open
([Keep a copy on this device]({{< relref "/docs/user-guide/local-copy" >}})).

The API supports two deployment shapes: a single self-hosted owner, or a shared
instance with several registered users, each strictly isolated from the others.

## Status

This page was checked on 2026-10-13, and this section again on 2026-12-30. The
released versions below come from each repository's tags and `CHANGELOG.md`; the
READMEs' own status lines and backlog counts are not repeated here because they
go stale.

| Part | Latest release | Earlier |
| --- | --- | --- |
| Fortuna API | [v4.7.0](https://github.com/artur-rios/fortuna-api/releases/tag/v4.7.0), 2026-12-23 | [v4.6.1](https://github.com/artur-rios/fortuna-api/releases/tag/v4.6.1), 2026-12-22 |
| Fortuna UI | [v2.2.0](https://github.com/artur-rios/fortuna-ui/releases/tag/v2.2.0), 2026-12-22 | [v2.1.0](https://github.com/artur-rios/fortuna-ui/releases/tag/v2.1.0), 2026-12-19 |

A UI release carries its builds as files: the web build, the Android APK, a
Linux archive and a Windows zip, each with the Fortuna core. An API release is a
tag with no files. See
[Getting a release]({{< relref "/docs/installation#getting-a-release" >}}). The
work is tracked in the issues and milestones of each repository on the project's
git server ([fortuna-api](https://git.techcraftsmen.net/artur-rios/fortuna-api/issues),
[fortuna-ui](https://git.techcraftsmen.net/artur-rios/fortuna-ui/issues)). On
2026-12-30 the seven milestones of each repository had no open issue, and the
one open issue in each was the dependency dashboard; see
[Issues and milestones]({{< relref "/docs/repositories#issues-and-milestones" >}}).

This site follows the tags and the changelogs, not the status lines of the
READMEs.

### What the interface does not cover yet

The UI README describes its own state as specification complete, with all 47
backlog issues closed. The use cases it once named as remaining are released:
UC-04 (completing a two-factor challenge at sign-in), UC-23 (the Recurring
screen) and UC-35 (attachments) in v2.1.0. Every signed-in screen is
reachable from the navigation, a drawer in a wide window and a bottom bar with
**More** on a phone; see
[Finding your way around]({{< relref "/docs/user-guide#finding-your-way-around" >}})
in the [User guide]({{< relref "/docs/user-guide" >}}). The two gaps this page
used to list are closed too:

- **The file-import screen asks for what the API requires** since v2.1.0: the
  account or card and, for a workbook, the columns. See
  [Imports and connections]({{< relref "/docs/user-guide/imports#uc-32-import-a-file" >}})
  (UC-32) in the [User guide]({{< relref "/docs/user-guide" >}}).
- **Sign-up (UC-47) is released**, since v1.1.0 of the UI.

### What local mode leaves out

The native core implements every route that makes sense without a network, so
imports, reports, transfers, installment purchases, card statements, budgets, goals
and reconciliation work in local mode. What it leaves out needs the network or a
host: Pluggy and institution connections, remote exchange-rate synchronization,
hosted consent, connected identity and administrator erasure. The reasons are in the
[native core README](https://github.com/artur-rios/fortuna-api/blob/develop/native/README.md),
and in [What local mode does not offer]({{< relref "/docs/architecture#what-local-mode-does-not-offer" >}}).

## Sources

This page is written from the READMEs, the Project Overview documents and the
Vision Documents of
[fortuna-api](https://github.com/artur-rios/fortuna-api/blob/develop/docs/initial/Project%20Overview.md)
and
[fortuna-ui](https://github.com/artur-rios/fortuna-ui/blob/develop/docs/initial/Project%20Overview.md),
checked against the code and against the releases and issues on the project's
git server where they differ.
