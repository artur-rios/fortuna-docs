---
title: Installation
linkTitle: Installation
weight: 40
description: >
  What a release gives you to download, and how to run the Fortuna API, build the native core, run the UI on each target, local mode included on the web, and connect Fortuna to Heimdall.
---

Fortuna has three runnable parts: the **API** (ASP.NET Core on .NET 10), the
**native core** (a Rust library) and the **UI** (one Flutter application). What
each one is, and the two ways to deploy them, is on the
[Architecture]({{< relref "/docs/architecture" >}}) page. This page is about
getting them running.

The commands are copied from the repositories' own documentation
([fortuna-api](https://github.com/artur-rios/fortuna-api) and
[fortuna-ui](https://github.com/artur-rios/fortuna-ui)) and were checked on
2026-10-13 against their `develop` branches;
[Getting a release](#getting-a-release) was checked again on 2026-12-30, against
their `main` branches. Where a list changes often, such as every API setting,
this page names the settings and links to the source for the values.

{{% alert title="What runs end to end today" color="info" %}}
On Windows, Linux and Android, a new installation starts in local mode, which
keeps your data on the device and needs no server: see
[Local mode](#local-mode-windows-linux-and-android). The web offers local mode
too, with the data kept in the browser ([Local mode on the web](#local-mode-on-the-web)).
Connected (or self-hosted) mode signs in against a Fortuna API that is connected
to a Heimdall ([Connecting to Heimdall](#connecting-to-heimdall)).
{{% /alert %}}

## Getting a release

The latest releases are API
[v4.7.0](https://github.com/artur-rios/fortuna-api/releases/tag/v4.7.0), of
2026-12-23, and UI
[v2.2.0](https://github.com/artur-rios/fortuna-ui/releases/tag/v2.2.0), of
2026-12-22. **Only a UI release has files to download.** An API release has
none: the API is run from a clone. No installer, no package and no container
image on a registry exists for any part of Fortuna.

Jenkins builds the files of a UI release from the release's tag and publishes
them with the release:

| File | What it is |
| --- | --- |
| `fortuna-ui-web-<version>.zip` | The web build, with the core for the web under `core/` (`worker.js`, `fortuna_core.js` and `fortuna_core_bg.wasm`). |
| `fortuna-ui-android-<version>.apk` | The Android app for arm64-v8a and x86_64 devices, with `libfortuna_core.so` under `lib/<abi>/`, signed with Fortuna's release key. |
| `fortuna-ui-linux-x64-<version>.tar.gz` | The Linux build folder, with `libfortuna_core.so` beside the `fortuna_ui` executable. |
| `fortuna-ui-windows-x64-<version>.zip` | The Windows build folder, with `fortuna_core.dll` beside the executable. The `Release Windows` workflow builds it on the GitHub copy of the repository, and Jenkins adds it to the release. |

The core in each file is built from the fortuna-api version that the UI's
`native/CORE_VERSION` names. The release build fails if the web zip, the APK or
the Linux archive comes out without it, and refuses to publish an APK that is
not signed with the release key.

Things to know before you use one:

- **There is no installer.** The UI's Operations & Infrastructure Document
  describes a Windows installer and portable archive, and a Linux installer,
  that would carry the core library and the SQLite file. Those installers are
  not built yet. The Windows and Linux files are archives to extract, and
  [Updating a desktop installation](#updating-a-desktop-installation) says where
  the data then lives.
- **They name no API.** The release build passes no `--dart-define`, so a new
  installation starts in [local mode](#local-mode-windows-linux-and-android),
  and the web zip starts in [local mode on the web](#local-mode-on-the-web). To
  use an instance, type its address at the setup screen. A browser build can
  only call an API on its own origin, as explained under [Web](#web).
- **The Android APK is a direct download**, not a Google Play listing. Android
  installs an update only when it is signed with the same key, so a copy
  installed from an earlier, debug-signed APK must be uninstalled once before a
  signed one is installed.

Everything else is built from source:

| What | Where it comes from |
| --- | --- |
| API | Clone [fortuna-api](https://github.com/artur-rios/fortuna-api) and follow [Running the API](#running-the-api). |
| API container image | Built from the repository's `Dockerfile`, which `docker compose` does for you. Jenkins' `docker` check builds it only to check that it builds, and on the project's own servers Jenkins builds it per environment. It is not pushed to any public registry. |
| Native core library | Built with Cargo ([Building the native core](#building-the-native-core)). The Windows library is also kept by the `Native Core` workflow, below. |
| UI | Clone [fortuna-ui](https://github.com/artur-rios/fortuna-ui) and follow [Running the UI](#running-the-ui). |
| UI web container image | Built from the repository's `Dockerfile` ([Web container image](#web-container-image)). Not pushed to a registry either. |

### What CI keeps

Besides the release files, CI keeps a few build outputs with the run that made
them. They are not release files, and they are not permanent downloads.

| Check or workflow | Runs on | What it keeps |
| --- | --- | --- |
| [Native Core](https://github.com/artur-rios/fortuna-api/actions/workflows/native-core.yml) (`native-core.yml`, on the GitHub copy of fortuna-api) | A pull request, or a push to `develop`, `main` or a `release/*` branch, that changes `native/**`, `docs/openapi/fortuna.json` or the workflow file | The workflow artifact `fortuna-native-windows-x64`: `fortuna_core.dll` and the C header `fortuna_core.h` |
| `native-android` (Jenkins, fortuna-api) | A change to what the native core is built from | The Android libraries, `libfortuna_core.so` for arm64-v8a and x86_64, in a `jniLibs` layout |
| `test` (Jenkins, fortuna-api) | Every pull request | The coverage report and the test results |
| `analyze-and-test` (Jenkins, fortuna-ui) | A change to the code, the tests or what they read | `coverage/lcov.info` |

GitHub keeps a workflow artifact only for its own retention period, and
downloading one needs a GitHub sign-in. The Linux library that the
`native-build` check builds is not kept: build it with Cargo.

## Running the API

### Prerequisites

| Requirement | Used for |
| --- | --- |
| .NET 10 SDK | Building and running the API from source. The `Dockerfile` builds on `mcr.microsoft.com/dotnet/sdk:10.0.405` and runs on `mcr.microsoft.com/dotnet/aspnet:10.0.16`. |
| PostgreSQL | The database of a shared instance. The repository states no minimum version; its functional tests start `postgres:18-alpine` containers. |
| Docker | The container workflow below, and the functional tests (Testcontainers). |
| Python 3 | The helper scripts under `scripts/`, such as the migrations menu. |
| Rust, stable channel | Only for the native core. |

For a **local-mode** installation the API is not involved at all: the UI
calls the native core in process, and no PostgreSQL is needed. Go to
[Building the native core](#building-the-native-core). The API can also run on
SQLite instead of PostgreSQL ([below](#option-b-from-source-on-sqlite)), which is
a different thing: that is still the HTTP API.

```bash
git clone https://github.com/artur-rios/fortuna-api.git
cd fortuna-api
```

### Configuration

The API reads its settings from **environment variables**, mostly prefixed
`FORTUNA_` (plus the standard `ASPNETCORE_*` ones). It does not read an `.env` file on its own: with
Docker Compose the variables come from the env file you pass to Compose, and
from source they must be in the environment of the process. No secret is ever
committed; the example files under `docker/` carry placeholders.

If a required value is missing or malformed, the API logs every problem it found
(`Invalid configuration: …`) and stops, rather than failing later.

These have no default and must be set:

| Variable | What it is |
| --- | --- |
| `FORTUNA_DATA_CONNECTIONSTRING` | The database. A PostgreSQL connection string, or for SQLite a file path or a `Data Source=…` string. |
| `FORTUNA_DATA_DATABASETYPE` | `PostgreSql` or `SQLite`. |
| `FORTUNA_STORAGE_PROVIDER` | Where attachments go: `Filesystem` or `S3`. With `Filesystem`, `FORTUNA_STORAGE_PATH` is also required. With `S3`, `FORTUNA_STORAGE_S3_ENDPOINT`, `FORTUNA_STORAGE_S3_BUCKET`, `FORTUNA_STORAGE_S3_ACCESS_KEY` and `FORTUNA_STORAGE_S3_SECRET_KEY` are. |
| `FORTUNA_LOG_DIRECTORY` | Where the daily JSON log files are written. |
| `FORTUNA_HEIMDALL_JWKS_URL` | Where Heimdall publishes the public keys the API verifies its tokens with, `<Heimdall>/.well-known/jwks.json`. HTTP or HTTPS ([Connecting to Heimdall](#connecting-to-heimdall)). |
| `FORTUNA_LOCAL_TOKEN_SECRET` | Fortuna's own key for local-account tokens. At least 32 characters, and never Heimdall's. A secret. |
| `FORTUNA_AUTH_TOKEN_ISSUER`, `FORTUNA_AUTH_TOKEN_AUDIENCE` | The issuer and audience Heimdall's tokens carry: Heimdall's `HEIMDALL_AUTH_TOKEN_ISSUER` and `HEIMDALL_AUTH_TOKEN_AUDIENCE`, `heimdall` and `heimdall` by default. |
| `FORTUNA_HEIMDALL_BASE_URL` | Heimdall's address: an `https` URL, or, since API 3.1.0, an `http` URL whose host is on a private network ([Connecting to Heimdall](#connecting-to-heimdall)). |
| `FORTUNA_HEIMDALL_SCOPE_ID` | The public identifier (a GUID) of Fortuna's scope in Heimdall. |
| `FORTUNA_LOCALE` | A specific locale, for example `pt-BR`. |

The Heimdall settings are required even when you sign in with the local account
instead, so you must give them well-formed values. The local example file uses
placeholders.

Everything else is optional and has a default. By name, the optional settings
cover:

- **Migrations**: `FORTUNA_RUN_MIGRATIONS`. The API's own default is `false`; the
  Compose file and the example files set it to `true`.
- **Tokens**: `FORTUNA_AUTH_TOKEN_EXPIRATION_IN_SECONDS` (default 3600) and
  `FORTUNA_LOCAL_TOKEN_ISSUER` (default `fortuna-local`).
- **Heimdall**: `FORTUNA_HEIMDALL_CALLER_KEY`.
- **Profiles and sign-in**: `FORTUNA_DEFAULT_DISPLAY_CURRENCY`,
  `FORTUNA_LOCAL_AUTH_ENABLED` and `FORTUNA_LOCAL_AUTH_RECOVERY_CODE_COUNT`
  (default 10), `FORTUNA_CONSENT_EXTERNAL_PROCESSING_VERSION`.
- **Integrations**: `FORTUNA_PLUGGY_CLIENT_ID`, `FORTUNA_PLUGGY_CLIENT_SECRET`,
  `FORTUNA_PLUGGY_BASE_URL`, and `FORTUNA_RATES_SOURCE_BASE_URL`,
  `FORTUNA_RATES_SYNC_CRON`, `FORTUNA_RATES_CURRENCIES` (when the rates source
  is set, the cron expression and at least two currencies are required too).
- **Limits and bounds**: `FORTUNA_UPLOAD_MAX_BYTES`,
  `FORTUNA_UPLOAD_ALLOWED_CONTENT_TYPES`, `FORTUNA_EXCEL_IMPORT_MAX_BYTES`,
  `FORTUNA_PDF_IMPORT_MAX_BYTES`, `FORTUNA_PAGE_SIZE_MAX`,
  `FORTUNA_REPORT_MAX_RANGE_DAYS`, `FORTUNA_REPORT_KEY_TTL_MINUTES`,
  `FORTUNA_PROJECTION_MAX_HORIZON_DAYS`, `FORTUNA_TRANSACTION_MAX_TAGS`,
  `FORTUNA_RECONCILIATION_AMOUNT_TOLERANCE`,
  `FORTUNA_RECONCILIATION_DATE_TOLERANCE_DAYS`.
- **Jobs, exports and health**: `FORTUNA_JOB_QUEUE_CAPACITY`,
  `FORTUNA_EXPORT_SYNC_THRESHOLD_ROWS`, `FORTUNA_EXPORT_RETENTION_HOURS`,
  `FORTUNA_HEALTH_JOB_MAX_PENDING_SECONDS`.
- **Metrics and reverse proxy**: `FORTUNA_METRICS_PORT` (default 9464, `0`
  disables), `FORTUNA_FORWARDED_KNOWN_NETWORKS`, `FORTUNA_FORWARDED_KNOWN_PROXIES`.
- **Payments**: `FORTUNA_PAYMENTS_ENABLED` (leave it `false`: see
  [Self-hosted instances have no plans](#self-hosted-instances-have-no-plans)).
- **Archive import**: `FORTUNA_ARCHIVE_IMPORT_MAX_BYTES` (default 2 GiB),
  `FORTUNA_ARCHIVE_IMPORT_MAX_DATA_BYTES` (default 128 MiB) and
  `FORTUNA_ARCHIVE_IMPORT_MAX_RECORDS` (default 500 000).
- **Compose only**: `API_IMAGE`, `API_IMAGE_TAG`, `API_PORT`, and the pieces of
  the connection string, `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`,
  `DB_PASSWORD`, `DB_SEARCH_PATH`, `DB_CONNECTION_EXTRA`.

The meaning of each is in the
[Operations & Infrastructure Document](https://github.com/artur-rios/fortuna-api/blob/develop/docs/requirements/Operations%20%26%20Infrastructure%20Document.md)
(section 3), and the defaults are the values in
[`docker/local.env.example`](https://github.com/artur-rios/fortuna-api/blob/develop/docker/local.env.example).

{{% alert title="There is no CORS setting" color="warning" %}}
That document also lists `FORTUNA_CORS_ALLOWED_ORIGINS` and
`FORTUNA_LOG_LEVEL`. The API does not read either one, and the Compose file does
not forward them, so setting them changes nothing. **The API has no CORS
support**, per both READMEs and the code, so a browser can only call it from the
page's own origin. See [Web](#web) for what that means for the UI.
{{% /alert %}}

### Option A: Docker Compose

This is the repository's documented way to run the API. One Compose file serves
every environment; only the env file differs. PostgreSQL is **not** a service in
it: the API container reaches a PostgreSQL already running on your machine at
`host.docker.internal`, which Docker Desktop defines and which the Compose file
maps for the Docker engine on Linux.

1. Have a PostgreSQL database and a login for it. Neither the Compose file nor
   the repository creates them. The first migration creates the `fortuna`
   schema inside the database.
2. Copy the local example and edit it.

   ```bash
   cp docker/local.env.example docker/local.env
   ```

   `docker/local.env` is git-ignored. The values to change are:

   | Setting | Why |
   | --- | --- |
   | `DB_NAME`, `DB_USER`, `DB_PASSWORD` (or one complete `FORTUNA_DATA_CONNECTIONSTRING`) | Your database. The example uses `fortuna_local` for both name and user, and `replace-me` for the password. If `FORTUNA_DATA_CONNECTIONSTRING` is set, the `DB_*` settings are ignored. |
   | `FORTUNA_LOCAL_TOKEN_SECRET` | At least 32 characters. Set your own. |
   | `FORTUNA_HEIMDALL_BASE_URL`, `FORTUNA_HEIMDALL_SCOPE_ID`, `FORTUNA_HEIMDALL_CALLER_KEY` | Only to sign in through Heimdall. See [Connecting to Heimdall](#connecting-to-heimdall). |
   | `FORTUNA_LOCAL_AUTH_ENABLED` | The example sets `true`: the local environment uses Fortuna's own local account, because a local Heimdall is plain HTTP. |
   | `API_PORT` | The example sets `8083`, because the local Heimdall API keeps `8080`. The Compose file's own default is `8080`. |

3. Build and start it.

   ```bash
   docker compose --env-file docker/local.env up -d --build
   ```

   The image is built from the `Dockerfile`, which also builds an EF Core
   migrations bundle. On start, the entrypoint runs the bundle when
   `FORTUNA_RUN_MIGRATIONS` is `true`, against `FORTUNA_DATA_CONNECTIONSTRING`,
   then starts the API.

4. Check it. The API is at `http://localhost:8083`, and the public liveness
   check answers without a token:

   ```bash
   curl http://localhost:8083/healthcheck
   ```

   ```json
   {"contractVersion":"v1","service":"Fortuna API"}
   ```

{{% alert title="This local setup is not a way to sign in to the UI" color="warning" %}}
The local account serves the API's own local-account endpoints. The web,
Android and desktop UI, when connected to an API, sign in through Fortuna's
`/api/auth/*`, which signs in with Heimdall; the UI has no local sign-in for a
connected instance. With the placeholder Heimdall settings of the local example, the API
runs and answers, but a connected UI cannot sign in to it. To sign in, follow
[Connecting to Heimdall](#connecting-to-heimdall). [Local mode](#local-mode-windows-linux-and-android)
needs no API, and signs in with a local account (see
[Create a Local Account]({{< relref "/docs/user-guide/local-mode#uc-06-create-a-local-account" >}})).
{{% /alert %}}

The container serves on port `8080` inside (`API_PORT` is the host side) and
exposes the private metrics port `9464`, which Compose does not publish. The
example file publishes `API_PORT` on every network interface, so that a phone on
the same network can reach it; write `127.0.0.1:8083` to keep it on this
machine. The Compose healthcheck calls `/healthcheck` every 15 seconds.

The `development`, `homologation` and `production` env examples
(`docker/<environment>.env.example`) are for the project's own servers, which
run this same Compose file under yggdrasil with a Traefik overlay. That setup is
described under [Environments]({{< relref "/docs/operations#environments" >}}) on
the [Operations]({{< relref "/docs/operations" >}}) page.

### Option B: from source, on SQLite

Running the API outside Docker needs the same settings, set as environment
variables in your shell, and a built solution. SQLite avoids needing PostgreSQL,
and the managed host applies its own EF migration set to it. Compose cannot do
this: it fixes `FORTUNA_DATA_DATABASETYPE` to `PostgreSql`.

```bash
dotnet tool restore
dotnet restore src/ArturRios.Fortuna.sln
dotnet build src/ArturRios.Fortuna.sln -m:1
```

Then set the variables and run the Web API project. This is a complete set for a
throwaway instance that signs in with the local account (bash syntax; in
PowerShell use `$env:NAME = "value"`):

```bash
export ASPNETCORE_ENVIRONMENT=Development
export ASPNETCORE_HTTP_PORTS=8083
export FORTUNA_DATA_DATABASETYPE=SQLite
export FORTUNA_DATA_CONNECTIONSTRING=/absolute/path/to/fortuna.db
export FORTUNA_RUN_MIGRATIONS=true
export FORTUNA_STORAGE_PROVIDER=Filesystem
export FORTUNA_STORAGE_PATH=/absolute/path/to/attachments
export FORTUNA_LOG_DIRECTORY=/absolute/path/to/logs
export FORTUNA_LOCAL_TOKEN_SECRET=replace-me-with-a-secret-of-32-chars-or-more
export FORTUNA_AUTH_TOKEN_ISSUER=heimdall
export FORTUNA_AUTH_TOKEN_AUDIENCE=heimdall
export FORTUNA_HEIMDALL_JWKS_URL=https://heimdall.example.test/.well-known/jwks.json
export FORTUNA_HEIMDALL_BASE_URL=https://heimdall.example.test/
export FORTUNA_HEIMDALL_SCOPE_ID=00000000-0000-0000-0000-000000000001
export FORTUNA_LOCALE=pt-BR
export FORTUNA_LOCAL_AUTH_ENABLED=true
export FORTUNA_METRICS_PORT=0
dotnet run --project src/Presentation/ArturRios.Fortuna.WebApi --no-launch-profile
```

This instance signs in with the local account, which serves the API's own
local-account endpoints. The UI, connected to an API, signs in through Fortuna's
`/api/auth/*`, which signs in with Heimdall, instead (see the note under [Option A](#option-a-docker-compose)), so this
instance is good for the API and Swagger UI. [Local mode](#local-mode-windows-linux-and-android)
needs no API either, and signs in with a local account (see
[Create a Local Account]({{< relref "/docs/user-guide/local-mode#uc-06-create-a-local-account" >}})). To sign in through Heimdall, see
[Connecting to Heimdall](#connecting-to-heimdall).

- `ASPNETCORE_HTTP_PORTS` sets the port, and `--no-launch-profile` keeps the
  project's launch profiles out of the way (they use `http://localhost:0`).
- `FORTUNA_METRICS_PORT=0` turns the metrics exporter off, which is simplest
  outside a container. The container's entrypoint is what opens the metrics port
  there.
- `/absolute/path/to/fortuna.db` is created if it does not exist. The managed
  SQLite database and the native core's SQLite file are separate schemas and are
  not interchangeable.
- A first start can log a `no such table: data_protection_keys` error before the
  migrations have run. If the log then reports `Now listening on`, the API is
  up. Check it with `curl http://localhost:8083/healthcheck`.
- In any ASP.NET environment except `Production`, the API also serves Swagger UI,
  at `/swagger`. `Production` does not.

For PostgreSQL from source, set `FORTUNA_DATA_DATABASETYPE=PostgreSql` and a
connection string such as
`Host=localhost;Port=5432;Database=fortuna;Username=…;Password=…;Search Path=fortuna`,
as in the template at
`src/Presentation/ArturRios.Fortuna.WebApi/Environments/.env`. That file is a
template only: `scripts/migrations.py` reads copies of it, and the API does not.

### Migrations

With `FORTUNA_RUN_MIGRATIONS=true`, pending migrations are applied at start
(by the container entrypoint in Docker, and by the API itself when run from
source). To list, create or apply them by hand there is an interactive menu. It
needs the pinned EF tool, so run `dotnet tool restore` once first:

```bash
python3 scripts/migrations.py
```

## Building the native core

The native core is a Rust library inside the API repository, in
`native/fortuna-core`. You need it for local mode and nowhere else. It
needs the stable Rust toolchain; the declared minimum is Rust `1.89`.

```bash
cargo test  --manifest-path native/fortuna-core/Cargo.toml
cargo build --manifest-path native/fortuna-core/Cargo.toml --release
```

The build produces `libfortuna_core.so` on Linux and `fortuna_core.dll` on
Windows, in `native/fortuna-core/target/release/`. It also regenerates the C
header with `cbindgen`. The header is committed, and CI fails if the committed
copy differs from the generated one. You can run the same check:

```bash
git diff --exit-code -- native/fortuna-core/include/fortuna_core.h
```

The library and the header are what a client needs. How the library is laid
out, how it hands strings back and which operations it does not implement yet
are in the
[native core README](https://github.com/artur-rios/fortuna-api/blob/develop/native/README.md),
and the architecture is in [The native core]({{< relref "/docs/architecture#the-native-core" >}}).

## Running the UI

The UI is one Flutter application. It takes its settings **when it is built**,
not when it starts.

### Prerequisites

| Requirement | Used for |
| --- | --- |
| Flutter SDK, stable channel, latest release | Everything. The repository pins no number. `pubspec.yaml` needs Dart `^3.13.2`, which first ships in Flutter 3.47.2, and the web `Dockerfile` pins Flutter 3.50.1. |
| The desktop toolchain of the platform you build for | Windows or Linux desktop builds. |
| On Linux: `clang cmake ninja-build pkg-config libgtk-3-dev liblzma-dev libstdc++-12-dev libsecret-1-dev` | What the release build (`ci/release-build.sh`) needs installed before `flutter build linux`. |
| For Android: a Java 17 JDK | The Android project compiles for Java 17 (`android/app/build.gradle.kts`). |
| Docker | The web container image only. |

```bash
git clone https://github.com/artur-rios/fortuna-ui.git
cd fortuna-ui
flutter pub get
```

A clone is on `develop`, which can be ahead of the latest release. Check out the
`v2.2.0` tag if you want the released UI.

### Build-time settings

Everything the UI is configured with arrives as a `--dart-define`. These are
compiled into the build, so they are **public**: never put a secret in one.

| Define | Meaning |
| --- | --- |
| `FORTUNA_API_BASE_URL` | The default API. Empty or absent, the app starts in local mode where the core loads (on the web, where the browser can run the core and the build serves it), and at its setup screen otherwise. The address a user types on the setup screen is stored on the device and overrides this one. |
| `FORTUNA_GOOGLE_CLIENT_ID` | The Google OAuth client id. Empty, Google sign-in is hidden. |
| `FORTUNA_TRANSPORT_FFI` | For developer builds. `true` forces local mode (the core in process) on every start where the core loads, whatever mode or address the installation stored; if the core does not load, the app goes to its setup screen. Absent or `false`, the mode is resolved when the app starts: local mode chosen earlier, then a stored address, then local mode where the core loads and the build names no instance, otherwise the build's instance. Release builds do not set it, and the web image sets it to `false`. |
| `FORTUNA_DB_PATH` | Local mode only: where the SQLite database file lives. Optional: empty means `fortuna.db` beside the executable on Windows and Linux, and in the app's documents directory on Android. |

A connected UI signs in through Fortuna's `/api/auth/*`, which signs in with
Heimdall, so a connected run needs an API that
is connected to a Heimdall ([Connecting to
Heimdall](#connecting-to-heimdall)). An API run with the local example's
placeholder Heimdall settings and the local account will start and answer, but
the UI cannot sign in to it. [Local mode](#local-mode-windows-linux-and-android)
runs without an API and signs in with a local account (see
[Create a Local Account]({{< relref "/docs/user-guide/local-mode#uc-06-create-a-local-account" >}})).

For a connected run, copy the example config and pass it to every run. The
example points at the API of [Option A](#option-a-docker-compose), on
`http://localhost:8083`:

```bash
cp config/local.json.example config/local.json
```

```json
{
  "FORTUNA_API_BASE_URL": "http://localhost:8083",
  "FORTUNA_GOOGLE_CLIENT_ID": ""
}
```

`config/local.json` is git-ignored. **If your API is on another port or on
another machine, edit
`FORTUNA_API_BASE_URL` here**, or leave it empty and type the address at the
setup screen.

### Windows and Linux desktop

```bash
flutter run -d windows --dart-define-from-file=config/local.json
```

Replace `windows` with `linux`. A desktop app calls the API directly, so it
needs nothing else.

### Web

```bash
flutter run -d chrome --dart-define-from-file=config/local.json --web-browser-flag=--disable-web-security
```

The flag is needed because **the API has no CORS support**: a browser reaches it
only on the page's own origin, and a local `flutter run` is served from another
port. The flag runs Chrome, in a temporary profile, with the browser's
same-origin checks off. Use it for development only, or work on a desktop target
instead.

A deployed web UI works differently, and you have to arrange it. The UI's
Operations & Infrastructure Document (section 6.3) describes how the project
does it. A deployed web build names **its own origin** as the API address
(`https://<ui host>`), and the reverse proxy in front, Traefik on the project's
servers, routes `https://<ui host>/api/…` to the API, whose routes all begin with
`/api/`. The browser therefore makes only same-origin calls. The API keeps its
own host for the desktop and Android builds. If you host the web UI yourself,
your proxy has to do the same. The UI container's `nginx.conf` serves static
files and `/healthz` only, and has no rule for `/api/`.

### Android

```bash
flutter run -d <your-device> --dart-define-from-file=config/local.json
```

An Android emulator reaches the machine running the API at `http://10.0.2.2:8083`,
so for an emulator set `FORTUNA_API_BASE_URL` to that. A physical device needs
your machine's address on the network, and an API published on that interface.
Android also runs local mode, which needs no API (see
[Local mode](#local-mode-windows-linux-and-android)); connected mode needs a Heimdall-connected API.

### Local mode (Windows, Linux and Android)

Local mode needs no API, no PostgreSQL and no Heimdall. It needs the native
core library next to the UI, which release builds already carry.

1. Build the core: [Building the native core](#building-the-native-core).
2. Put the library where the app looks for it. It looks first **beside the
   executable**, then at a relative path in the UI repository:
   `native/windows/fortuna_core.dll` on Windows, or
   `native/linux/libfortuna_core.so` on Linux. Those folders do not exist in a
   clone, so create the one you need and copy the library into it. The UI keeps
   its own copy of the header at `native/include/fortuna_core.h`, which CI
   compares with the API's; use a core built from a matching API checkout.
3. Run with the transport switched and a database path:

   ```bash
   flutter run -d windows --dart-define=FORTUNA_TRANSPORT_FFI=true --dart-define=FORTUNA_DB_PATH=/absolute/path/to/fortuna.db
   ```

   Replace `windows` with `linux`. `FORTUNA_DB_PATH` is optional. When it is
   empty, the app resolves a default before it starts the core: `fortuna.db`
   beside the executable on Windows and Linux, so a portable copy of the folder
   keeps its data, and `fortuna.db` in the app's documents directory on Android,
   which an update of the app keeps (the executable's directory there is the
   read-only installation).
4. The core creates the database file and its folder when it first starts.

Local mode is the default for a new installation on Windows, Linux and Android, in
builds that carry the core (release builds do). The app remembers the mode
chosen for the installation and starts in it. It is offered only where the
library loads. If the remembered mode is local but the core can no longer be
loaded, the app shows the setup screen with a notice and offers to connect to an
instance instead. With a `FORTUNA_API_BASE_URL` built in, as the web build has,
the app starts connected at that address instead, and **Use this device only**
on its sign-in switches to local mode; the web works the same way
([Local mode on the web](#local-mode-on-the-web)). In local mode the UI signs in with a local account that Fortuna owns instead
of Heimdall: see
[Local mode: the local account]({{< relref "/docs/architecture#local-mode-the-local-account" >}}),
and [Create a Local Account]({{< relref "/docs/user-guide/local-mode#uc-06-create-a-local-account" >}})
for the screens.

On Android, local mode runs on arm64-v8a and x86_64 devices. 32-bit devices are not
supported. The APK is a direct download, not a Google Play listing.

On Android the database (`fortuna.db` and SQLite's journal files beside it) is left
out of Google's cloud backup, so the data does not leave the device that way, while
a device-to-device transfer to a new phone (Android 12 and later) still carries it.
Before Android 12, where Android applies one rule to both, it is left out of both.

#### Updating a desktop installation

On Windows and Linux the database sits beside the executable, in the folder you
extracted, unless the build named another path with `FORTUNA_DB_PATH`.

- **Update in place.** Close the app and extract the new release over the old
  folder. The archive carries no `fortuna.db`, so yours stays where it is and the
  new version opens it.
- **Extract to a new folder** instead, and you must move the data yourself: with
  the app closed, move `fortuna.db` from the old folder into the new one, with any
  `fortuna.db-wal`, `fortuna.db-shm` or `fortuna.db-journal` file beside it.
  Otherwise the new folder starts with an empty database.
- **A read-only folder**, such as `C:\Program Files` or `/opt`, cannot hold the
  database. Extract the release somewhere you can write to, or use a build made
  with `FORTUNA_DB_PATH` naming a writable file: it is a build-time setting, so a
  release archive cannot be pointed elsewhere after the fact.

Attachments work in local mode, with the same rules as on a server: PDF, JPEG or
PNG only, at most 10 MB, a file whose content matches its type, and a file name
of at most 300 characters.

What local mode leaves out, because it needs the network, is under
[What local mode does not offer]({{< relref "/docs/architecture#what-local-mode-does-not-offer" >}}).

### Local mode on the web

On the web, the core is built for WebAssembly and served beside the app under
`core/`: `worker.js`, `fortuna_core.js` and `fortuna_core_bg.wasm`. The app runs
it in a Web Worker and keeps the database, `fortuna.db`, in the browser's
origin-private file system. It offers local mode only where the browser has Web
Workers, WebAssembly and that file system, and only where the deployment serves
`core/`; the browser downloads the core only once local mode is in use. The
[web container image](#web-container-image) and the web zip of a release carry
the core. To build it into a web build of your own, from the UI repository:

```bash
ci/fetch-core.sh web web/core
flutter build web --release --no-web-resources-cdn
```

`ci/fetch-core.sh web` builds the core from the fortuna-api version that
`native/CORE_VERSION` names, with fortuna-api's `ci/native-web.sh`. That script
installs its own Rust, wasm-bindgen and wasm-opt, and installs clang, lld and
llvm with apt when they are missing, which needs root. Without root, build the
image instead: its `core` stage does the same. A plain `flutter build web`
without `web/core/` works, and simply offers no local mode.

Serve it over HTTPS, or from `http://localhost`: a browser gives the
origin-private file system only to a secure context, so a page served over plain
HTTP from another host does not offer local mode. Serve `fortuna_core_bg.wasm`
as `application/wasm`, as nginx's stock MIME types do, so the browser compiles it
as it downloads. A server whose types do not know `.wasm` and sends it as
`application/octet-stream` (or `binary/octet-stream`) works too, a little more
slowly: the core is then compiled once the file is downloaded. Any other type,
such as the `text/html` of a server that answers a missing file with the app's
page, offers no local mode instead of a broken one. Such a server should not
answer that way under `core/`: the image's nginx answers 404 there.

A build with an address, as a deployed web build has, opens connected, and
**Use this device only** on its sign-in or setup screen switches to local mode. A
build without one starts in local mode, on the local sign-in. What the user sees
there, from the risk statement to the one-tab rule, the reminder to save an
archive and installing the app, is on the user guide's
[Local mode]({{< relref "/docs/user-guide/local-mode#local-mode-on-the-web" >}}) page.

### Web container image

The repository's `Dockerfile` builds the web target into an image: a pinned
Flutter SDK (3.50.1) compiles `build/web`, and `nginxinc/nginx-unprivileged:1.31.7-alpine3.24`
serves it as a non-root user on port `8080`, with a fallback to `index.html` for
deep links. It expects TLS to be terminated in front of it.

| Build argument | Required | Meaning |
| --- | --- | --- |
| `FORTUNA_API_BASE_URL` | No | The default API. Empty starts the app at the setup screen. |
| `FORTUNA_GOOGLE_CLIENT_ID` | No | Empty hides Google sign-in. |
| `FLUTTER_VERSION`, `FLUTTER_SHA256` | No | Override the SDK. Pass both together. |

```bash
docker build -t fortuna-ui:web \
  --build-arg FORTUNA_API_BASE_URL=https://fortuna.example.com \
  --build-arg FORTUNA_GOOGLE_CLIENT_ID=1234567890-abc.apps.googleusercontent.com \
  .
docker run --rm -p 8080:8080 fortuna-ui:web
```

Use your own address for `FORTUNA_API_BASE_URL`: with a proxy that routes
`/api/` as described under [Web](#web), it is the web UI's own origin. The image
answers `/healthz` with `ok`. Its `core` stage builds the Fortuna core for the
web from the fortuna-api version `native/CORE_VERSION` names, and the image
serves it under `core/`, answering a core file it does not hold with a 404, so
the browser can run [local mode](#local-mode-on-the-web).
`FORTUNA_TRANSPORT_FFI` and `FORTUNA_DB_PATH` are not build arguments, since
`dart:ffi` does not exist in a browser: the web chooses local mode at run time.

{{% alert title="Build arguments are public" color="warning" %}}
They become `--dart-define` values compiled into the JavaScript bundle, which
anyone who loads the page can read. Never pass a secret as a build argument.
Because the values are baked in, each environment needs its own image build.
{{% /alert %}}

If you already run Heimdall on `8080`, map the container to another host port,
for example `-p 8082:8080`. The project's own local setup serves the web UI
container at `http://127.0.0.1:8082`.

## Connecting to Heimdall

In connected mode Heimdall owns identity, and Fortuna is one **scope** in it. Only
the API talks to Heimdall: the UI signs in through Fortuna's `/api/auth/*`
routes and holds no Heimdall setting of its own, only the API's address. How that
works is in
[Signing in through Heimdall]({{< relref "/docs/architecture#signing-in-through-heimdall" >}}).
What a client system needs from Heimdall, and what Heimdall expects of it, is on
Heimdall's own pages:
[Integrating with Heimdall](https://docs.artur-rios.tech/heimdall-docs/docs/integrating/)
and
[Heimdall installation](https://docs.artur-rios.tech/heimdall-docs/docs/installation/).

To connect a Fortuna API to a Heimdall, carry these through in order.

1. **Give the API an address for Heimdall.** `FORTUNA_HEIMDALL_BASE_URL` is an
   `https` URL, or, since API 3.1.0, a plain `http` URL whose host is on a
   private network (10/8, 172.16/12, 192.168/16, loopback or `fc00::/7`), which
   is how a Heimdall on the same internal network is reached. Over plain HTTP
   each connection is opened only to a private address, checked when the
   connection is made. A plain `http` URL that names a public IP address, or any
   URL that carries a user name or password, stops the API at start-up.
2. **Create Fortuna's scope in Heimdall** and note its public identifier. Heimdall's
   Integrating page describes scopes.
3. **Set the API's Heimdall settings** in the env file (Compose) or the
   environment (source):

   | Fortuna setting | Value |
   | --- | --- |
   | `FORTUNA_HEIMDALL_BASE_URL` | Heimdall's address: HTTPS, or plain HTTP on a private network. |
   | `FORTUNA_HEIMDALL_SCOPE_ID` | Fortuna's scope identifier, from step 2. Not a secret. |
   | `FORTUNA_HEIMDALL_JWKS_URL` | Heimdall's published key set, `<Heimdall>/.well-known/jwks.json`. Not a secret. Heimdall rotates its key without any change here. |
   | `FORTUNA_AUTH_TOKEN_ISSUER` | Heimdall's `HEIMDALL_AUTH_TOKEN_ISSUER`. The local example uses `heimdall`. |
   | `FORTUNA_AUTH_TOKEN_AUDIENCE` | Heimdall's `HEIMDALL_AUTH_TOKEN_AUDIENCE`. The local example uses `heimdall`. Heimdall gives every scope's tokens this audience; the API admits only those for `FORTUNA_HEIMDALL_SCOPE_ID`. |
   | `FORTUNA_HEIMDALL_CALLER_KEY` | Optional. One of the keys in Heimdall's `HEIMDALL_TRUSTED_CALLER_KEYS` (at least 32 visible ASCII characters, no spaces, or start-up fails). Set, every request to Heimdall names the end user's address, so Heimdall rate-limits per user and not once per instance. If you set it behind a reverse proxy, also list that proxy in `FORTUNA_FORWARDED_KNOWN_PROXIES` or `FORTUNA_FORWARDED_KNOWN_NETWORKS`. A secret. |

   The Heimdall API setting names are the ones on Heimdall's Integrating page;
   check them against your Heimdall.
4. **Check Heimdall's version.** The caller key and
   self-registration came to Heimdall in API 1.4.0, according to Heimdall's
   Integrating page. Self-registration (API UC-81, new in Fortuna API 2.1.0) also
   needs the scope to have opened self-registration in Heimdall; otherwise
   Fortuna answers `403`.
5. **Point the UI at the API.** In the UI, set `FORTUNA_API_BASE_URL` (or type the
   address at the setup screen), as under [Build-time settings](#build-time-settings).
   For Google sign-in, also pass `FORTUNA_GOOGLE_CLIENT_ID` when you build, and
   turn Google on in Heimdall for the scope, which Heimdall's pages describe.
6. **Restart the API.** The settings are read once, at start.

A local setup that signs in through Heimdall therefore needs a Heimdall it can
reach over HTTPS or on a private network. In the local example,
`FORTUNA_HEIMDALL_BASE_URL` is `http://host.docker.internal:8080/`, a
heimdall-api running on the same machine. It is unused while the example signs
in with the local account, and `FORTUNA_HEIMDALL_JWKS_URL` must name the same
Heimdall if you sign in through it.

## Self-hosted instances have no plans

A self-hosted instance has no payments, no plans and no limits, and every feature is
free on it. `FORTUNA_PAYMENTS_ENABLED` is `false` by default, and you leave it
`false`: with it `false`, the API reads no Moneta setting, and the app shows no plan, price
or **Billing** section. `true` is only for Fortuna's own hosted instance, which is
what [Plans and billing]({{< relref "/docs/user-guide/plans-and-billing" >}}) is
about. Open Finance on a self-hosted instance uses your own Pluggy credentials,
`FORTUNA_PLUGGY_CLIENT_ID` and `FORTUNA_PLUGGY_CLIENT_SECRET`
([Configuration](#configuration)), with no plan limit on bank connections.

## Where to go next

- The [Architecture]({{< relref "/docs/architecture" >}}) page shows how the parts
  fit together, including both deployment modes.
- The [User guide]({{< relref "/docs/user-guide" >}}) describes the interface,
  use case by use case, and the [API reference]({{< relref "/docs/api" >}}) maps
  the endpoints.
- [Operations]({{< relref "/docs/operations" >}}) covers the environments,
  health checks, logging and metrics of a running instance, and
  [Development]({{< relref "/docs/development" >}}) how the project is built and
  tested.
- The repositories hold the source documents: the
  [fortuna-api README](https://github.com/artur-rios/fortuna-api#readme),
  the [fortuna-ui README](https://github.com/artur-rios/fortuna-ui#readme) and
  the Operations & Infrastructure Documents
  ([API](https://github.com/artur-rios/fortuna-api/blob/develop/docs/requirements/Operations%20%26%20Infrastructure%20Document.md),
  [UI](https://github.com/artur-rios/fortuna-ui/blob/develop/docs/requirements/Operations%20%26%20Infrastructure%20Document.md)).
  The [Repositories]({{< relref "/docs/repositories" >}}) page lists
  every one.
