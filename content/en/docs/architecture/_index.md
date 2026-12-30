---
title: Architecture
linkTitle: Architecture
weight: 30
description: >
  How Fortuna is put together: the API, the native core and the UI, the two ways to deploy it, and how an import, a sign-in and a chart drill-down travel through them.
---

This page shows how the parts of Fortuna fit together. It has five views: the
components, the two deployment modes, the import pipeline, signing in through
Heimdall, and the drill-down from a chart to the transactions behind it. A list
of what local mode does not offer closes the page.

The terms used here (holdings, statements, projections, source contract,
PTAX) are explained on the [Concepts]({{< relref "/docs/concepts" >}}) page, and
what Fortuna is and who it is for is on the [Overview]({{< relref "/docs/overview" >}}).
The counts and names below were checked on 2026-12-30 against the released
code: API v4.7.0 and UI v2.2.0.

## Components

Fortuna has three runnable parts.

- **The managed core** is the Fortuna API: an ASP.NET Core web API on .NET 10
  that owns the domain, the data and the integrations. Shared deployments store
  data in PostgreSQL.
- **The native core** is a Rust library inside the API repository. It offers the
  same operations through a C interface, so that a desktop app can call it in
  process with no server. It is described under [The native core](#the-native-core).
- **The UI** is one Flutter application for the web, Windows, Linux and Android.
  It computes no money and has no store of its own for financial data: it asks
  the API (or the native core) for everything it shows. Where data is kept on a
  device, in local mode or in a [local copy](#a-local-copy-of-a-server-account),
  the core holds it.

```mermaid
flowchart TB
    subgraph uiside["Fortuna UI (Flutter)"]
        features["App shell and features"]
        repos["Repositories<br/>(one shared dio client)"]
        http["Network adapter<br/>(HTTP)"]
        ffi["Core adapter<br/>(FFI, or a Web Worker)"]
        features --> repos
        repos --> http
        repos --> ffi
    end

    subgraph managed["Fortuna API (managed core, .NET 10)"]
        webapi["WebApi host"]
        jobs["Job runner"]
        pg[("PostgreSQL")]
        store["Attachments:<br/>filesystem or S3-compatible store"]
        webapi --> jobs
        webapi --> pg
        webapi --> store
        jobs --> pg
    end

    subgraph native["Fortuna native core (Rust, in process)"]
        core["fortuna_core library"]
        sqlite[("SQLite, native_ tables")]
        core --> sqlite
    end

    heimdall["Heimdall API"]
    pluggy["Pluggy"]
    ptax["BCB PTAX"]
    billing["Moneta and Hermes<br/>(only where payments are on)"]
    google["Google Sign-In"]

    http -->|"HTTPS, routes under /api/"| webapi
    ffi -->|"C ABI, no socket"| core
    features -->|"obtains an ID token"| google
    webapi -.->|"sign-in exchanges"| heimdall
    webapi -.-> billing
    jobs --> pluggy
    jobs --> ptax
```

Read the diagram from the top.

- A feature never knows how its data arrives. It talks to a repository, and
  every repository sends its requests through one shared `dio` client. What that
  client sends them through is what changes: the network, or an adapter that
  hands each request to the native core in process. The choice follows the mode
  the installation runs in, which the app resolves when it starts
  ([How the UI reaches the core](#how-the-ui-reaches-the-core)); it is not fixed
  at build time.
- The API reaches Heimdall (the identity provider), Pluggy (open banking) and the
  Banco Central do Brasil's PTAX rates. Heimdall takes part in sign-in only; see
  [Signing in through Heimdall](#signing-in-through-heimdall). Pluggy and PTAX
  are called by background jobs. On an instance that takes payments
  (`FORTUNA_PAYMENTS_ENABLED`), the API also calls Moneta, the payment service,
  and sends its billing emails through Hermes; with payments off it reads none
  of their settings.
- The UI talks to Google only to obtain a sign-in token, which it hands to the
  API ([UI-BR-20]({{< relref "/docs/concepts#identity-connected-and-local-accounts" >}})).
- The native core has no network connection to anything. It does not call
  Heimdall, Pluggy or PTAX. A local copy is synced by the app, which talks to
  the server and hands the core what it received.

### Inside the API

The API is a layered, domain-driven design, built to the same shape as the
[Heimdall API](https://github.com/artur-rios/heimdall-api) with one addition: an
`Integration` project for everything that talks to the outside. Handlers are
split into write (`Command`) and read (`Query`), dispatched through a mediator,
and return a `DataOutput` envelope that the controllers map to an HTTP status.

| Layer | Project | Holds |
| --- | --- | --- |
| Domain | `ArturRios.Fortuna.Domain` | Entities, money, billing cycles, invariants. |
| Application | `ArturRios.Fortuna.Command` | Write handlers and validators. |
| Application | `ArturRios.Fortuna.Query` | Read handlers and read models. |
| Application | `ArturRios.Fortuna.Shared` | The interfaces the handlers use to reach persistence (the stores, such as `IFinancialAccountStore`), the job queue, the messages, currency conversion and ownership checks, and the billing and sync contracts. |
| Infrastructure | `ArturRios.Fortuna.Data` | The EF Core `AppDbContext`, entity maps, PostgreSQL migrations and seeding. It implements the store interfaces. |
| Infrastructure | `ArturRios.Fortuna.Data.Sqlite.Migrations` | The EF Core migration set for SQLite. |
| Infrastructure | `ArturRios.Fortuna.Integration` | Excel and Nubank PDF parsers, Pluggy gateways, the source registry, the PTAX rate client, the export renderer, attachment storage, the Heimdall gateways, the Hermes client for billing emails and the cache of plan prices. |
| Presentation | `ArturRios.Fortuna.WebApi` | The ASP.NET Core host: the 35 controllers (one per OpenAPI tag), security, the billing gate, the local copy protocol's filters and middleware, OpenAPI, observability and the background job runner. |

```mermaid
flowchart TD
    subgraph Presentation
        webapi["WebApi<br/>composition root: host, controllers, security,<br/>background job runner"]
    end
    subgraph Application
        command["Command<br/>write handlers, validators"]
        query["Query<br/>read handlers, read models"]
        shared["Shared<br/>store interfaces, job queue, messages,<br/>conversion, ownership checks"]
    end
    subgraph Domain
        domain["Domain<br/>entities, money, billing cycles"]
    end
    subgraph Infrastructure
        data["Data<br/>DbContext, maps, migrations,<br/>implements the stores"]
        sqlite["Data.Sqlite.Migrations<br/>SQLite migration set"]
        integration["Integration<br/>Pluggy, PTAX, parsers, exporters, storage"]
    end
    db[("PostgreSQL")]
    store["Filesystem or S3-compatible store"]

    webapi --> command
    webapi --> query
    webapi --> shared
    webapi --> data
    webapi --> sqlite
    webapi --> integration
    command --> shared
    command --> domain
    query --> shared
    query --> domain
    data --> shared
    data --> domain
    integration --> shared
    integration --> domain
    sqlite --> data
    shared --> domain
    data --> db
    integration --> store
```

The diagram follows the projects' references in the solution. The Operations &
Infrastructure Document draws this differently (handlers pointing straight at
`Data`, and the job runner under Infrastructure); the code is what is shown here.

- **`WebApi` is the composition root.** It is the only project that references
  `Data` and `Integration`, and it registers their implementations of the `Shared` interfaces at
  start-up.
- **Handlers reach persistence through interfaces.** `Command` and `Query` know
  only `Domain` and `Shared`. They call the store interfaces in `Shared`, and
  `Data` implements them.
- **`Integration` does not reference `Data`**, on purpose. A parser or an
  aggregator client returns domain-shaped results and hands them to a command
  handler, which is the code that saves them. Keeping that arrow out is what stops
  a statement parser from gaining the ability to write a row.

Background work runs as a hosted service in `WebApi` that reads a bounded
in-memory queue (the queue itself is in `Shared`), with a durable job table behind
it. Jobs left pending or running when the process stops are queued again at
start-up. Imports, synchronizations and exports all use it.

### The native core

The native core is a Rust crate, `fortuna-native-core` 0.1.0 (edition 2024, Rust
1.89 or later), built as a dynamic library. It produces `fortuna_core.dll` on
Windows and `libfortuna_core.so` on Linux and on Android (arm64-v8a and
x86_64), together with a C header generated by `cbindgen`. For the browser the
same crate is built to WebAssembly and runs in a Web Worker.

It exists because compiling the .NET code ahead of time with NativeAOT was tried
first, and the feasibility probe showed that EF Core 10 could not produce the
library reliably. The native core was written in Rust instead. It does not link the .NET assemblies and does not use EF
migrations: it is a second implementation of the same contract.

- **It has its own storage.** Its SQLite tables are all prefixed `native_`, and it
  applies its own migrations when it starts. The managed API can also run on
  SQLite, but the two SQLite schemas are separate and are not interchangeable
  files.
- **The OpenAPI document is a build input.** The build generates the table of
  operations and the C header from the API's `docs/openapi/fortuna.json`, so the
  C interface follows the HTTP contract.
- **The C interface has 118 generated route functions.** Each is named after its
  HTTP route. For example, `fortuna_api_transactions_by_id_put` mirrors
  `PUT /api/transactions/{id}`. Six more functions cover the library's lifecycle and its memory:
  `fortuna_initialize`, `fortuna_shutdown`, `fortuna_version`, `fortuna_health`,
  `fortuna_capabilities` and `fortuna_string_free`. The header also holds two
  route-style functions that the native README lists separately,
  `fortuna_api_local_accounts_authenticate` and `fortuna_api_accounts_get_by_id`,
  and seventeen `fortuna_replica_*` functions that keep a
  [local copy](#a-local-copy-of-a-server-account). Those seventeen are written by
  hand, mirror no HTTP route and are not listed by `fortuna_capabilities`.
- **Calls use the HTTP envelope.** Every function except `fortuna_string_free`
  returns an HTTP-compatible status code and writes JSON to an output pointer, in
  the same `data`, `messages`, `errors`, `timestamp`, `success` envelope the API
  uses. The caller must pass each response to `fortuna_string_free` exactly once.
  No Rust panic crosses the boundary, and calls are safe from background threads.
- **Every eligible route is implemented.** The core implements all the routes it
  exports, so none answers `501` today, and the routes that need the network or a
  host are not exported at all.
  [What local mode does not offer](#what-local-mode-does-not-offer)
  lists them. The function `fortuna_capabilities` reports the split (its
  `notImplemented` list is empty), so a client can ask before it calls.

### How the UI reaches the core

The UI's features depend on repositories, and each repository is written once.
All of them use one shared `dio` client with the client generated from the
API's OpenAPI document, and the transport is swapped under that client.

- **Over HTTP**, `dio` sends each request to the instance's address.
- **In local mode**, `dio` carries an adapter that turns each request into a call
  to the core's function for that route. On Windows, Linux and Android the call
  goes through `dart:ffi` bindings generated by `ffigen` from the C header, which
  the UI vendors verbatim from the API repository. The `header-drift` check
  compares the two copies, so a difference fails the check instead of surfacing
  when the app runs. On the web the same request goes to the core's Web Worker.
- **In a local copy**, an adapter decides request by request: the core answers
  what it can, and the routes it lacks or keeps for the server go to the server
  ([A local copy of a server account](#a-local-copy-of-a-server-account)).

Both transports carry the same JSON bodies and envelope, so the same generated
models serve both. FFI calls run on a worker isolate, so a slow database call
never blocks the interface. The library is looked up beside the executable first
and then under `native/windows` or `native/linux`; on Android it is loaded by
its bare name from the app's native libraries. Whether the library loads, not
whether the file exists, decides if local mode is offered at all. The UI also
checks the API's contract version, the `v1` in `info.version` of the OpenAPI
document, which `GET /healthcheck` reports, and treats a mismatch or a missing
version as an incompatible server.

The mode is resolved when the app starts, in this order: local mode chosen
earlier on this installation, when the core still loads (when it no longer
does, the setup screen, which says so); an address stored from the setup
screen; local mode, when the core loads and the build names no instance;
otherwise the instance the build names, or the setup screen when it names
none. The build-time define
`FORTUNA_TRANSPORT_FFI=true` is for developer builds: it forces local mode on
every start where the core loads. Release builds do not set it.

## Deployment modes

Fortuna runs in two shapes, and what differs is where the work happens.

### Shared instance

A shared instance is the API, the web UI and a PostgreSQL database, behind a
reverse proxy. It serves several users, each isolated from the others
([API-BR-01]({{< relref "/docs/concepts#ownership-and-isolation" >}})). The
shape below is the one the project's own server uses for its development,
homologation and production environments, deployed with
[yggdrasil](https://github.com/artur-rios/yggdrasil). Running it yourself, on a
machine you control, is the "self-hosted" mode.

```mermaid
flowchart TB
    subgraph clients["Clients"]
        browser["Browser"]
        apps["Windows, Linux and Android apps"]
    end

    subgraph vps["The server"]
        traefik["Traefik<br/>reverse proxy and TLS"]
        uic["fortuna-ui container<br/>nginx, port 8080"]
        apic["fortuna-api container<br/>port 8080, metrics on 9464 kept private"]
        pg[("PostgreSQL on the host")]
        files["Attachments volume<br/>or S3-compatible store"]
    end

    subgraph ext["Outside services"]
        heim["Heimdall API"]
        plg["Pluggy"]
        ptx["BCB PTAX"]
    end

    browser -->|"UI host"| traefik
    apps -->|"API host"| traefik
    traefik --> uic
    traefik -->|"API host, and UI host under /api/"| apic
    apic --> pg
    apic --> files
    apic -->|"sign-in exchanges"| heim
    apic --> plg
    apic --> ptx
```

- The browser reaches the API on its own origin, under `/api/` on the UI's host.
  This matters because the API has no CORS support. The desktop and Android apps
  use the API's own host.
- PostgreSQL is not part of the API's compose file. Each machine already runs one
  instance, shared by services, and each service owns its own database in it.
- The API's metrics are served on a separate private port (9464 by default), which
  the compose file never publishes.
- The API reaches Heimdall at `FORTUNA_HEIMDALL_BASE_URL`: an HTTPS address, or,
  since API 3.1.0, plain HTTP to a host on a private network, which is how a
  Heimdall on the same internal network is reached. Over plain HTTP each
  connection is opened only to a private address, so a name that resolves to a
  public one is refused before any credential is sent.

On a developer's machine the same compose file runs the API alone, without
Traefik, on `http://localhost:8083`. The [Installation]({{< relref "/docs/installation" >}}) and
[Operations]({{< relref "/docs/operations" >}}) sections cover the commands and the
settings.

### Local mode

Local mode puts everything on one device. The Flutter app loads the
native core as a library and calls it directly, and the core keeps its data in a
SQLite file. The data needs no server, no network, no Heimdall, no Pluggy and no
rate source. (On an instance that takes payments, the Plans screen of a
local-mode app still reads the plans from the app's own instance.)

```mermaid
flowchart LR
    subgraph machine["One Windows, Linux or Android device"]
        app["Fortuna UI<br/>app"]
        lib["fortuna_core.dll<br/>or libfortuna_core.so"]
        file[("SQLite file<br/>native_ tables")]
        app -->|"dart:ffi, from a worker isolate"| lib
        lib --> file
    end

    off["Not involved:<br/>Heimdall, Pluggy, PTAX, a server, a socket"]
    machine ~~~ off
```

- Local mode is offered on Windows, Linux and Android, where the core library
  actually loads, and it is the default for a new installation. The app remembers
  the mode chosen for the installation. A build that names a default instance
  connects to it instead, which is how the hosted web app starts
  ([UI-BR-25]({{< relref "/docs/concepts#identity-connected-and-local-accounts" >}})).
- On the web the same core is built for WebAssembly and runs in a Web Worker,
  one tab at a time, with its SQLite database in the browser's origin-private
  file system. The app offers it where the browser has Web Workers, WebAssembly
  and that file system, and downloads the core only once local mode is in use
  ([Local mode on the web]({{< relref "/docs/installation#local-mode-on-the-web" >}})).
- On Android the core supports arm64-v8a and x86_64 devices, not 32-bit ones.
- Attachments work, with the same rules as on a server: PDF, JPEG or PNG only, at
  most 10 MB, content that matches the type, and a file name of at most 300
  characters.
- The database path can be set at build time with `FORTUNA_DB_PATH`. When it is
  empty, the app resolves it before starting the core, which needs a real path:
  `fortuna.db` beside the executable on Windows and Linux, so a portable copy of the
  folder keeps its data, and `fortuna.db` in the app's documents directory on
  Android, which survives an update of the app. See [Local mode]({{< relref "/docs/installation#local-mode-windows-linux-and-android" >}}).
- The user signs in with a local account that Fortuna owns, because there is no
  network to reach Heimdall over. See
  [Local mode: the local account](#local-mode-the-local-account), which describes the screens that
  open it.

The API can also run on SQLite on its own, as an alternative local deployment,
by setting `FORTUNA_DATA_DATABASETYPE` to `SQLite`. That is still the .NET API
behind HTTP, not the native core.

### A local copy of a server account

Since UI 2.2.0 a device signed in to a server can keep a copy of the account's
data and work in it offline. It is not a third deployment: the server is a
shared instance as above, with `FORTUNA_SYNC_ENABLED` on, and the copy lives in
the same core that local mode uses, in the same database file. The user's side
is in [Keep a copy on this device]({{< relref "/docs/user-guide/local-copy" >}}).

```mermaid
flowchart LR
    subgraph device["One device"]
        app["Fortuna UI"]
        core["Fortuna core<br/>the copy, its outbox and its conflicts"]
        key["Device key<br/>in secure storage"]
        app -->|"most requests"| core
        key -.->|"opens the copy"| core
    end

    server["Fortuna API<br/>local copies on"]

    app -->|"server-only routes"| server
    app -->|"sends the outbox, write by write"| server
    server -->|"GET /api/sync/changes,<br/>GET /api/sync/records"| app
```

- **The copy starts from an archive.** The app asks the server for the account's
  personal-data archive and gives it to the core (`fortuna_replica_start`), then
  takes in the changes made since. The core keeps a marker of the copy: the
  server's address, the account, a cursor in the server's change feed and the
  hash of the device key.
- **A device key opens it.** The app makes 32 random bytes and keeps them only in
  the platform's secure storage. The core stores the key's SHA-256 hash and gives
  a session for the right key (`fortuna_replica_open`); the session is held in
  memory only.
- **Requests are routed one by one.** While a copy is held, the core answers
  every request it can. The routes it does not export, and the ones it keeps for
  the server in a copy (file imports and import jobs, reconciliation, manual
  exchange rates, restoring an archive, erasure and the local-account routes,
  which the core refuses with `409 replica-server-only`), go to the server.
- **Writes wait in an outbox.** Every write the core executes in a copy is also
  recorded, in the same transaction, as an outbox entry. The app replays the
  entries to the server in order, each with `Fortuna-Replay-Id`, the ids the
  device assigned (`Fortuna-Assigned-Ids`) and, on a record's own route, the
  version it was based on (`If-Match`). The server answers with the versions it
  gave (`Fortuna-Versions`), and the core settles the entry.
- **The server's copy is the real one.** A write the server refuses, for example
  `412` because the record changed since, moves to the core's conflict list with
  every later entry that depends on it, and the device reads the server's state
  of those records again. The user redoes or discards each conflict
  ([Changes the server refused]({{< relref "/docs/user-guide/local-copy-conflicts" >}})).
- **Catching up is a feed.** The app pages `GET /api/sync/changes` from the
  stored cursor and hands each page to the core. A cursor older than the changes
  the server still keeps is answered `410`, and the copy is then taken fresh
  from the server's archive, once no change is left waiting to be sent.
- **On the web, one tab keeps the copy**, as with local mode: another tab of the
  same origin works on the server only.

## The import pipeline

An import brings records in from outside Fortuna. Three sources run as
background jobs today: a Pluggy connection, an Excel workbook and a Nubank credit
card invoice PDF. They all implement one source contract, so a new source can be
added without changing the others or anything that reads imported data. What the
sources are and the rules around duplicates are in
[Imports]({{< relref "/docs/concepts#imports" >}}).

```mermaid
flowchart TB
    subgraph sources["Sources (one contract)"]
        pluggy["Pluggy connection<br/>synchronize"]
        excel["Excel workbook<br/>upload with a column mapping"]
        pdf["Nubank invoice PDF<br/>upload"]
    end

    accept["Validate the request,<br/>save it as a job"]
    answer["Answer at once with the job id<br/>(status 202)"]
    queue["Job queue<br/>states: Pending, Running"]
    runner["Job runner<br/>reads through the source"]
    record["Store each row as an imported record,<br/>exactly as received"]
    dup{"Duplicate?<br/>same account, date, amount<br/>and source id where given"}
    rejected["Rejected<br/>with a reason"]
    skipped["Duplicate<br/>no transaction created"]
    tx["Imported<br/>transaction linked to its record"]
    stmt["For cards: assign to<br/>a billing-cycle statement"]
    done["Job Completed<br/>counts of imported, duplicate, rejected"]
    failed["Job Failed<br/>with a reason"]
    ui["UI polls the job<br/>and shows each row's outcome"]

    pluggy --> accept
    excel --> accept
    pdf --> accept
    accept --> answer
    accept --> queue
    queue --> runner
    runner --> record
    runner -.->|"layout not recognized,<br/>invoice does not reconcile"| failed
    runner -->|"row cannot be read or mapped"| rejected
    record --> dup
    dup -->|"no"| tx
    dup -->|"yes"| skipped
    tx --> stmt
    stmt --> done
    skipped --> done
    rejected --> done
    done --> ui
    failed --> ui
```

What the diagram shows:

1. **The request is accepted, not performed.** The API validates the file, the
   mapping and the target, saves the request as a job and answers with the job's
   identifier, without doing the work on the request thread. The route that
   accepts a file import answers `202`.
2. **A job runner does the work**, so a long import never blocks the API. A job
   moves from Pending to Running and then to Completed or Failed.
3. **Every row is stored as read.** The raw record is kept and is never edited
   ([API-BR-24]({{< relref "/docs/concepts#imports" >}})). A transaction made from
   it links back to the record, which is what [reconciliation]({{< relref "/docs/concepts#reconciliation" >}})
   later relies on.
4. **Each row has its own outcome**: imported, duplicate, or rejected with a
   reason. One bad row does not stop the rows around it
   ([API-BR-27]({{< relref "/docs/concepts#imports" >}})).
5. **Some failures stop the whole job.** A PDF whose layout is not recognized, or
   an invoice whose lines do not add up to its stated amount due, fails the job
   and imports nothing. A failed Excel or Pluggy import commits none of its rows.
6. **The UI only watches.** It uploads the file whole, then reads the job and
   its per-row records from the API and shows each outcome as reported
   ([UI-BR-28 and UI-BR-31]({{< relref "/docs/concepts#imports" >}})). Since UI
   2.1.0 its file-import screen sends what the API requires with the file: the
   account or card and, for a workbook, the columns; see
   [Imports and connections]({{< relref "/docs/user-guide/imports#uc-32-import-a-file" >}}).

A job that failed can be retried. The retry treats whatever the earlier attempt
already imported as a duplicate, so nothing is imported twice. File imports and
retries work in local mode too, where the native core reads the workbook or the
PDF itself; a local copy leaves them to the server. Pluggy connections need a
server.

## Signing in through Heimdall

In connected mode, Heimdall owns identity: accounts, passwords, two-factor
authentication, email verification and recovery. Fortuna is registered with
Heimdall as a **scope**. The UI never talks to Heimdall. It signs in through
Fortuna's own `/api/auth/*` routes, and Fortuna forwards each exchange to
Heimdall with its configured scope identifier attached. The caller cannot choose
a different scope.

What Fortuna keeps for itself is the token check. After sign-in, every request
carries the token Heimdall issued, and Fortuna validates it locally, against the
public keys Heimdall publishes (`FORTUNA_HEIMDALL_JWKS_URL`), without calling
Heimdall on the request path.

```mermaid
sequenceDiagram
    autonumber
    participant UI as Fortuna UI
    participant F as Fortuna API
    participant H as Heimdall API

    UI->>F: POST /api/auth/login (email, password)
    F->>H: api/auth/login, with Fortuna's scope id
    alt two-factor is not active
        H-->>F: token
        F-->>UI: token
    else two-factor is active
        H-->>F: two-factor challenge
        F-->>UI: challenge, and no token
        UI->>F: POST /api/auth/2fa/verify (code)
        F->>H: api/auth/2fa/verify
        H-->>F: token
        F-->>UI: token
    end
    Note over UI: keeps the token in the platform's secure storage
    UI->>F: any later request, Authorization Bearer token
    Note over F: checks signature, issuer, audience, expiry and scope locally.<br/>It does not call Heimdall.
    F-->>UI: the response, after creating a profile on first access
```

- **Fortuna stores no password.** A password exists in Fortuna only in transit,
  on its way to Heimdall ([API-BR-35]({{< relref "/docs/concepts#identity-connected-and-local-accounts" >}})).
- **Google sign-in** follows the same path. The UI obtains a Google ID token,
  posts it to `/api/auth/google`, and Fortuna exchanges it through Heimdall.
- **A profile is created on first access.** The first authenticated request from
  a new subject makes Fortuna create the local profile that the user's records
  hang from, with no administrator involved.
- **Two-factor sign-in is complete.** Fortuna forwards the challenge and its
  verification, as drawn, and since UI 2.1.0 the two-factor challenge screen
  (UC-04) completes the sign-in in the interface.
- **Rate limits and failures.** The anonymous sign-in routes allow ten attempts
  per minute per source address. If Heimdall is down, Fortuna answers a sanitized
  `503` and gives no upstream detail. A credential failure is one `401` with one
  message, so it does not reveal whether an account exists.
- **Revocation is not instant.** Because tokens are validated without asking
  Heimdall, a token revoked at Heimdall stays acceptable to Fortuna until it
  expires. The requirements therefore call for a configurable token lifetime that
  is short by default.

To set up the identity side, see Heimdall's own documentation:
[Integrating with Heimdall](https://docs.artur-rios.tech/heimdall-docs/docs/integrating/)
for what a client system needs, and
[Heimdall architecture](https://docs.artur-rios.tech/heimdall-docs/docs/architecture/)
for how Heimdall is built.

### Local mode: the local account

In local mode there is no Heimdall to reach, so an installation has its own
identity. This is the one case in which Fortuna manages a user itself. The local
account lives in the native core and never leaves the machine
([API-BR-36 and API-BR-37]({{< relref "/docs/concepts#identity-connected-and-local-accounts" >}})).

```mermaid
sequenceDiagram
    autonumber
    participant UI as Fortuna UI
    participant C as Native core (in process)

    UI->>C: fortuna_initialize (database path, local auth enabled)
    C-->>UI: ready
    UI->>C: create a local account
    C-->>UI: recovery codes, shown once
    alt the user knows the secret
        UI->>C: authenticate (name, secret)
        C-->>UI: opaque local token
    else the secret is lost
        UI->>C: recover (name, one recovery code)
        C-->>UI: code spent, token
        UI->>C: set a new secret
        C-->>UI: offer to regenerate the codes
    end
    Note over UI: keeps the token in secure storage
    UI->>C: any later call, with the token in the request
    Note over C: checks the token against its hashed session registry.<br/>No network, no Heimdall.
    C-->>UI: the response
```

- The token is opaque. The core stores only its SHA-256 hash, the token expires
  after the configured lifetime, and every token is invalidated when the core
  shuts down. A stored session that the core cannot verify is discarded.
- A local account has no password reset and no email recovery. A recovery code is
  the only way back into the account if the secret is lost
  ([UC-08, API-BR-36]({{< relref "/docs/concepts#identity-connected-and-local-accounts" >}})).
  The codes are issued once, when the account is created, and each can be used
  once. Using one spends it, the UI says how many remain, and after the user sets a
  new secret it offers to regenerate the set. If every code is spent, the account
  cannot be recovered.
- The connected sign-up flow does not apply in local mode. A local account is made
  through its own creation path, shown above.


## Chart drill-down

A chart in Fortuna is not a picture of numbers. Every element carries a key that
stands for the records behind it, and selecting an element asks the API for the
next, finer level. The last level is the individual transactions, so any figure on
a chart can be explained down to its source
([API-BR-34 and UI-BR-13]({{< relref "/docs/concepts#how-the-interface-treats-figures" >}})).

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant UI as Fortuna UI
    participant API as Fortuna API

    User->>UI: choose a grouping and a period
    UI->>API: GET /api/reports/aggregate<br/>(Dimension, Granularity, From, To, filters)
    API-->>UI: buckets, each with label, total, share and a drill-down key
    UI-->>User: draws the chart
    User->>UI: selects an element
    Note over UI: reads the value from the data behind the element,<br/>never from where it was drawn
    UI->>API: GET /api/reports/drill-down<br/>(Key, Dimension)
    API-->>UI: the next finer buckets, each with its own key
    UI-->>User: draws the deeper level and shows the drill path
    Note over UI,API: Repeats until no finer dimension remains
    UI->>API: GET /api/reports/drill-down (Key)
    API-->>UI: the individual transactions, paginated
    User->>UI: steps back up the path
    UI-->>User: shows the shallower level again
```

- **The API does the arithmetic.** The aggregation excludes soft-deleted records
  and transfers, totals each bucket as an exact decimal and, when several
  currencies are involved, converts to the display currency and reports the rates
  it used. The UI only draws the result
  ([UI-BR-02]({{< relref "/docs/concepts#how-the-interface-treats-figures" >}})).
- **Each level is a new request.** The UI never subdivides a bucket it already
  holds ([UI-BR-14]({{< relref "/docs/concepts#how-the-interface-treats-figures" >}})).
  It keeps a drill path, which is what lets the user step back and see what the
  figures on screen are bounded by. Stepping back from the first level returns the
  chart to its unfiltered state.
- **A key is short-lived and tied to the user.** An expired or malformed key is
  refused with `400`, and the aggregation is requested again. A key that resolves
  to another user's records answers `404`, as if it did not exist. The key's
  lifetime and the longest date range are operator settings,
  `FORTUNA_REPORT_KEY_TTL_MINUTES` and `FORTUNA_REPORT_MAX_RANGE_DAYS`.
- **If records change in between**, the drill-down reflects the current data and
  the response says that its totals may differ from the chart's.
- **A remainder group is drillable too.** When a chart has too many elements to
  read, the smallest are rolled into a remainder. The API does that, at the UI's
  request (`RollupCategories`), and gives the remainder a drill-down key of its
  own, so selecting it expands it like any other element.

Charts work in local mode, where the native core computes the reports.

## What local mode does not offer

The native core implements every route it exports (API issue
[#200](https://github.com/artur-rios/fortuna-api/issues/200)), so file imports and
retries, data-set exports, charts, net position and projections, transfers,
installment purchases, card statements, budget consumption, goal progress and
reconciliation all work in local mode. What it leaves out depends on the network or
on a host, so it is not exported at all, and the UI cannot call it.

| Not offered | Why |
| --- | --- |
| Pluggy connections and the data sources list | They require the remote provider. Open Finance and institution connections stay with a server. |
| Remote exchange-rate synchronization | It requires a network source. Manual rates still work. |
| Hosted consent | It applies to hosted integrations; local entry and file imports stay ungated. |
| Connected identity and credential management | They require Heimdall. |
| Password recovery | A local account is recovered with its one-time recovery codes. |
| Administrator erasure of a user | A single-user installation has no instance administrator; its owner erases the account through `POST /api/me/erasure`. |
| The sync routes, `/api/sync` | Local copies sync with the server; a copy never serves the sync feed itself. |
| HTTP health routes | The core's own `fortuna_health` stands in. |
| Plans, subscriptions and the billing webhook (`/api/server`, `/api/subscription`, `/api/billing`), the list of users and plan grants | The header exports no function for them. They belong to an instance that takes payments; the core's list gives no reason of its own for these. |

The reasons in every row but the last are the core's own, from its
`fortuna_capabilities` list and the
[native core README](https://github.com/artur-rios/fortuna-api/blob/develop/native/README.md).
Of the 162 operations in the OpenAPI document of v4.7.0, the header exports 118
and leaves out 44.

If a core ever exports a route it does not implement, it answers `501` with a reason,
the UI shows that entry point as **Not available offline** with the reason, and offers
no retry, because it would fail the same way again. The UI reads the core's list of
such operations once, when local mode starts. The
[Overview]({{< relref "/docs/overview#what-local-mode-leaves-out" >}}) page has a short
version of this.

The machine-readable list is the `fortuna_capabilities` function: it reports the
implemented operations under `operations`, the exported-but-unimplemented ones
with their reason under `notImplemented`, and the ones that are not exported under
`unavailable`.

## Sources

This page is written from the API's
[Technology Stack](https://github.com/artur-rios/fortuna-api/blob/develop/docs/requirements/Technology%20Stack%20Document.md),
[Operations & Infrastructure](https://github.com/artur-rios/fortuna-api/blob/develop/docs/requirements/Operations%20%26%20Infrastructure%20Document.md),
[System Requirements](https://github.com/artur-rios/fortuna-api/blob/develop/docs/requirements/System%20Requirements%20Document.md)
and [Use Case Specification](https://github.com/artur-rios/fortuna-api/blob/develop/docs/requirements/Use%20Case%20Specification%20Document.md)
documents, the [native core README](https://github.com/artur-rios/fortuna-api/blob/develop/native/README.md)
and its [C header](https://github.com/artur-rios/fortuna-api/blob/develop/native/fortuna-core/include/fortuna_core.h),
and the UI's
[README](https://github.com/artur-rios/fortuna-ui/blob/develop/README.md),
[native README](https://github.com/artur-rios/fortuna-ui/blob/develop/native/README.md)
and
[Operations & Infrastructure](https://github.com/artur-rios/fortuna-ui/blob/develop/docs/requirements/Operations%20%26%20Infrastructure%20Document.md)
and
[Technology Stack](https://github.com/artur-rios/fortuna-ui/blob/develop/docs/requirements/Technology%20Stack%20Document.md)
documents, checked against the code where they differ. One difference worth
knowing: the Vision Document draws the client signing in with Heimdall directly,
while the use cases and the code route every sign-in exchange through Fortuna's
`/api/auth/*`. This page follows the code.
