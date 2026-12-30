# Changelog

All notable changes to the Fortuna documentation site are recorded in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Added

- The user guide *Keep a copy on this device*: who gets a local copy, turning it on and off, the sync status, signing
  out, and what happens when the subscription ends.
- The user guide page *Changes the server refused*: what a conflict is, and how to redo or discard each change the
  server did not accept.

### Changed

- The local-copy pages answer what they left open: what another device's copy
  does after the account is erased (its unsent changes are refused and it
  offers *Keep this device's copy* or *Sign out*), what happens to a copy left
  after the server deletes the data, uninstalling, the lost-key screen
  *Discard this device's copy*, and that a redone change shows at once. The
  privacy notice says how long the server keeps the sync data.
- *Keep a copy on this device* says what a start finds on the device first:
  data no account here can open is offered for discarding, with its warning,
  and the start then goes on; the data an earlier copy kept is never offered
  for discarding, and *Use this device only* opens it in local mode. A copy
  can't be started after the secure storage was reset or can't be used, until
  Fortuna restarts. The stop of a copy whose account was erased now holds
  after a restart until the copy ends, and *Server only* erases such a copy
  with nothing waiting without a connection. A lost key's discard that fails,
  or that another tab prevents, says so.
- *Signing in* says that a device whose secure storage can't be used still
  signs in, but asks to sign in each time Fortuna starts, and that on Android
  a storage that can't be opened is reset.
- The privacy notice says how a local copy stores data on the device, and what signing out, *Server only*, erasing the
  account and the end of a subscription do to the copy.
- The billing guide and the plans page link to *Keep a copy on this device*, and the billing guide says that on a
  device keeping a copy, the subscription notice offers *Keep this device's copy* in place of *Take my data*.

### Fixed

- The installation and architecture pages name the versions and images the released applications pin: Rust 1.89 as
  the core's minimum, the .NET SDK and runtime images, PostgreSQL 18 in the tests, Flutter 3.50.1 and nginx 1.31.7
  in the web image.
- The pages name the released versions, API v4.7.0 and UI v2.2.0, where they gave v2.1.0 and v1.0.0 as the latest.
  *Getting a release* says what a UI release carries (the web zip, the Android APK, the Linux archive and the
  Windows zip, each with the Fortuna core), where it said that no release had files.
- The Operations, Installation and Development pages describe the checks Jenkins runs from each repository's
  `yggdrasil.yml`, and the two GitHub workflows that remain (`native-core.yml` and `release-windows.yml`), in place
  of the GitHub workflows that were removed. The Repositories and Development pages say that the repositories live
  on the project's git server and that the GitHub ones are read-only mirrors.
- The API reference follows the OpenAPI document of v4.7.0: 162 operations in 35 groups, the eighteen anonymous
  routes, who may call what, the `402` answer and the billing webhook's own rate limit. Operations names
  `FORTUNA_CLOUDFLARE_PROXIED` among the client address rules.
- The user guide no longer gives sign-up, the two-factor challenge, the Recurring screen and attachments as
  unreleased. *Import a file* lists what the screen asks for, where it said the screen sent the file alone, and
  *Signing in* mentions the invitation code.
- The Overview no longer says that the interface has no client-side database: the application keeps no store of its
  own, and the Fortuna core holds the data on the device in local mode and, since UI 2.2.0, in a local copy of a
  server account, which works offline. Concepts and the fact sheet say the same.
- Architecture follows API v4.7.0 and UI v2.2.0: 35 controllers, the layers' contents, Moneta and Hermes where
  payments are on, the core for Android and the browser, 118 generated route functions and the seventeen for local
  copies, repositories written once over one client whose adapter is swapped, the mode chosen at start-up and not at
  build time, Heimdall's tokens checked against its published keys, and a Heimdall address that may be plain HTTP on
  a private network. It gains *A local copy of a server account*, and *What local mode does not offer* lists the 44
  operations the core leaves out.
- Concepts no longer gives recurring commitments, budgets, goals, reconciliation and file imports as unavailable in
  local mode, states the interface's rules as the released Business Rules do (UI-BR-17, UI-BR-18, UI-BR-26,
  UI-BR-32), and gains *Local copies*.
- The API reference says which answers carry the envelope and which do not, adds `410`, `412`, `413`, `415` and
  `500` to the error table with what each means in v4.7.0, corrects `409`, `422` and `503`, and describes paging as
  the released API does it: the lists that take `IncludeDeleted` and `DeletedOnly`, the twelve paginated lists,
  `nextPageToken` and `hasNextPage`, and the cursor of `GET /api/sync/changes`.
- The Overview, Repositories and Development pages point to the issues and milestones on the project's git server,
  with their state on 2026-12-30, where they linked GitHub project boards as the live view.
- The `FORTUNA_TRANSPORT_FFI` row of *Installation* says that only developer builds set it, to force local mode;
  the row said it chose the transport of every build. *Connecting to Heimdall* says the address may be plain HTTP
  on a private network, as the local example is.
- The fact sheet's architecture, error model, paging, releases and backlog sections are re-read against the
  releases and the git server, and every section that was not re-read says so under its heading.

## 2026-12-21

### Changed

- The Installation notes say that the web core may be served as `application/octet-stream`, a little more slowly,
  where the server's types do not know `.wasm`.

## 2026-12-20

### Added

- Public pages for the hosted service: *Features*, *Plans*, the *Terms*, the *Refund policy* and the *Privacy
  notice*, with a *Terms and policies* index page. *Features* and *Plans* are in the top menu, and *Terms and
  policies* is in the footer links. The plans page lists the plans and their prices, and says that a self-hosted
  instance has no plans, no payments, and that every feature is free.
- The user guide *Plans and billing*: subscribing through Moneta's checkout, changing plan, cancelling, reading
  payments and receipts, moving data between this device and the server, and what happens to the data when a
  subscription ends.
- The *Payments* section of Operations covers the settings and the set-up order for the owner of the hosted instance.

### Changed

- The home page has a *Plans* button.
- *Local mode* says that a personal-data archive is put into local mode only when your data moves down from the
  server, and has a new section on moving to Fortuna's server.
- *Exports* has a new section on the personal-data archive on a device and on a server, with the API's data-import
  endpoints and limits.
- *Your data rights* links to the privacy notice of the hosted instance.
- The Installation notes say that a self-hosted instance has no plans and leaves payments off, and list the
  archive-import settings.
- Operations has a section on the archive-import settings.
