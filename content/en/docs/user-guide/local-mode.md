---
title: Local mode
linkTitle: Local mode
weight: 140
aliases:
  - /docs/user-guide/offline-mode/
description: >
  Keeping your data on the device, with no network: what works, what it can do and what it cannot, attachments, and the local account.
---

Local mode runs the Fortuna core inside the application, on your own device, with
no network and no server. Your data stays on that device. It works on Windows,
Linux and Android, in builds that carry the core (release builds do), and it is
the default for a new installation. The application remembers the mode you chose
for the installation and starts in it. The web has no local mode yet: it connects
to an instance. How it is built is on the
[Architecture]({{< relref "/docs/architecture#local-mode" >}})
page, and how to build and start it is in
[Installation]({{< relref "/docs/installation#local-mode-windows-linux-and-android" >}}). A
new installation starts in it where the core loads. From a server you get back to
it with **Use this device only**, on the server sign-in or on the setup screen,
"Where to keep your data", which offers it first and **Connect to an instance**
second (see
[Signing in]({{< relref "/docs/user-guide/signing-in#uc-01-configure-the-instance-and-mode" >}})).

On Android, local mode runs on arm64-v8a and x86_64 devices. 32-bit devices are
not supported, and the APK is a direct download, not a Google Play listing.

**Android backup.** The database, `fortuna.db` in the app's own storage, is left
out of Google's cloud backup, so your data never leaves the device that way. A
device-to-device transfer to a new phone (Android 12 and later) still carries it.
Before Android 12, where Android does not tell the two apart, the database is
left out of both, so a new phone set up from an older one starts without it.

The core implements every route that makes sense without a network, so the screens
work as they do against a server. What it leaves out is what needs the network or a
host: see [What local mode does not offer]({{< relref "/docs/architecture#what-local-mode-does-not-offer" >}})
on the Architecture page, and "Not offered at all" below.

| Address | Screen |
| --- | --- |
| `/setup` | Where to keep your data: offers "Use this device only" first and "Connect to an instance" second. A signed-out user can open it at any time |
| Local-account screens | Create a local account, sign in and recover (see UC-06 to UC-08 below). The local sign-in and create-account screens have a **Use a server instead** link that opens setup |

## What works

Once you are signed in to a local account (see UC-06 to UC-08 below), the screens
work as they do on a server, with no change. The core implements every route that
does not need the network, so in local mode you can use:

- financial accounts, credit cards with their statements, investments with their
  movements and valuations;
- recording, editing and deleting transactions, transfers, installment purchases,
  and the [Spreadsheet]({{< relref "/docs/user-guide/spreadsheet" >}});
- categories, tags and counterparties, budgets and goals with their spent and
  progress figures, and reconciliation;
- file imports (Excel workbooks and PDF invoices) and retrying a failed import, with
  one file per upload;
- charts, net position and projections, and the data-set export;
- attachments on transactions, with the same rules as on a server: PDF, JPEG or
  PNG only, at most 10 MB, a file whose content matches its type, and a file name
  of at most 300 characters;
- deleted records, the audit trail and settings;
- the complete personal-data archive, which the core builds itself, and erasing the
  account (see [Privacy and data rights]({{< relref "/docs/user-guide/data-rights" >}})).

## What can still show "Not available offline"

Nothing in the current core is unimplemented, so these labels do not appear with it.
The application still reads the core's list of unimplemented operations **once**, when
local mode starts, and shows an entry point that depends on one as **Not available
offline** with the core's own reason, instead of letting you fill in a form that would
be refused. That keeps an installation with an older core readable. There is no retry:
the answer would be the same each time. Over HTTP none of this applies.

## Not offered at all

Some routes are not exported by the core, because they depend on the network or on a
host: connected identity, Pluggy connections and data sources, remote exchange-rate
synchronization, hosted consent, the HTTP health routes and administrator erasure of a
user. The interface cannot call them. For a route the core does not export, the
application's offline adapter answers with its own message,
"This is not available offline:" followed by the method and the path, and the
interface treats it like any other "not available offline" answer. That is why
connections (Open Finance and other institutions are reached by the server), the data
sources list, sign-up, the server's password reset by email and the consent list do
not work in this mode. A forgotten local password is recovered with the local
account's recovery codes instead (UC-08 below), which works offline. The full list is in the
[native core README](https://github.com/artur-rios/fortuna-api/blob/develop/native/README.md).

## UC-02: Reach the Fortuna Core Over the Configured Transport

This is a mechanism, not a screen. It is how every other screen gets its data without
knowing whether it is talking to the API or to the core.

1. A screen asks its repository for an operation.
2. The transport for the mode the application resolved at start-up carries it:
   over HTTP to the API in the connected and self-hosted modes, or across the
   foreign-function boundary into the core in local mode. The data is the same JSON
   either way.
3. A call into the core runs on a worker, so the screen never freezes.
4. Money stays an exact decimal, and is never read through a floating-point number.
5. The transport returns a result value, not an exception, so a failure is something
   the screen can show. It reports a write as successful only when the response
   confirmed it.

```mermaid
flowchart TD
    A["A screen asks for an operation"] --> B{"Does the core export it?"}
    B -- "No" --> C["Answer: This is not available offline"]
    B -- "Yes" --> D{"Listed under notImplemented?"}
    D -- "Yes" --> E["Shown as Not available offline, with the core's reason"]
    D -- "No" --> F["The core answers, as the API would"]
```

Notable alternatives:

- **The API refuses an operation,** or the core does. The reason is shown unaltered,
  and the interface's own expectation never overrides it.
- **The core exports an operation but does not implement it** (an older core; the current one implements them all). The core answers `501`
  (`FORTUNA_STATUS_NOT_IMPLEMENTED`). The screen shows the core's reason and offers no
  retry. The core lists every such operation under `notImplemented` in
  `fortuna_capabilities`, which is how the entry points above are marked before you
  reach them.
- **A response with a field the application does not know** is ignored, not a crash.
- **A core with an older contract** that does not publish `notImplemented` still
  works: its features are offered as before, and a `501` is handled where it arrives.
- **The vendored header or the generated client drifts** from the API's. That fails
  the build or CI, so it is never discovered at run time.

## UC-06: Create a Local Account

Local mode has its own sign-in, create-account and recover screens, and they work on
Windows, Linux and Android. The core owns the account, so nothing is sent anywhere.
The design is on the [Architecture]({{< relref "/docs/architecture" >}}) page under
[Local mode: the local account]({{< relref "/docs/architecture#local-mode-the-local-account" >}}).

The screen is titled "Create a local account" and says "This account exists only on
this computer. Nothing is sent anywhere."

1. Enter a **Name** and a **Secret** and press **Create account**.
2. The core creates the account.
3. The screen "Keep these recovery codes" shows the recovery codes **once**: "These are
   shown once and cannot be retrieved again. If you forget your secret and have lost
   every one of these codes, this account and everything in it is gone." A **Copy**
   button copies them.
4. Tick "I have saved these codes somewhere safe" and press **Continue to sign in**.

Trying to leave before ticking the box asks "Leave without keeping your codes?" and says
"Your recovery codes will not be shown again. Without them, a forgotten secret means
losing this account and everything in it.", with **Go back** and **Leave anyway**. If an
account already exists, creation is not offered and sign-in is shown instead. The
screen also has **Use a server instead**, which opens setup.

## UC-07: Sign In to a Local Account

The screen is titled "Sign in" and says "This installation works offline. Your data
never leaves this computer."

1. Enter the **Account name** and the **Secret** and press **Sign in**. No
   identity-provider path is offered.
2. The core authenticates you, and the session always carries the account owner role.
3. You go to the overview, which is the placeholder at `/`.

The screen also has **Use a server instead**, which opens setup.

Alternatives: an unknown name and a wrong secret get the same message from the core, so
the screen does not reveal which accounts exist. With no local account, the screen says
"This installation has no local account yet. Create one to begin." with **Create a
local account**. **Forgotten your secret?** opens "There is no password reset here",
which explains that resetting a password needs another channel to prove who you are, such
as an email, and an account that exists only on this computer has none, so "Your recovery
codes are that proof instead." Choose **Use a recovery code** or **Close**. The rule
behind this is [API-BR-36](https://github.com/artur-rios/fortuna-api/blob/develop/docs/initial/Business%20Rules.md).

## UC-08: Recover a Local Account

The screen is titled "Recover your account".

1. It says "Use one of the recovery codes you saved when this account was created. It
   will be used up." Enter the **Account name**, one **Recovery code** and a **New
   secret**, and press **Recover account**.
2. The core accepts the code and marks it spent. The screen "You are back in" says
   "That code is now used up. You have N codes left." If it was the last one, it says
   "That code is now used up, and it was your last one. If you forget this secret there
   is no way back into this account."
3. Choose **Issue a new set of codes**, which shows "Your new recovery codes" once, with a
   warning that "These replace every code you had before." Or choose **Keep the codes I
   have**.

Alternatives: a wrong or already-spent code gets one message from the core, the same as
an unknown account. If issuing new codes fails, the screen says "Nothing changed — your
existing N codes are still valid." and offers **Try again** or **Continue without new
codes**.

## Sources

This page is written from the interface's
[Use Case Specification](https://github.com/artur-rios/fortuna-ui/blob/develop/docs/requirements/Use%20Case%20Specification%20Document.md)
(UC-02, UC-06, UC-07, UC-08) and its
[changelog](https://github.com/artur-rios/fortuna-ui/blob/develop/CHANGELOG.md),
checked against the code in
[`offline_capabilities.dart`](https://github.com/artur-rios/fortuna-ui/blob/develop/lib/core/network/offline_capabilities.dart),
[`ffi_transport.dart`](https://github.com/artur-rios/fortuna-ui/blob/develop/lib/core/network/ffi_transport.dart),
[`lib/features/auth`](https://github.com/artur-rios/fortuna-ui/tree/develop/lib/features/auth)
and the [router](https://github.com/artur-rios/fortuna-ui/blob/develop/lib/app/router.dart),
and against the API's
[native core README](https://github.com/artur-rios/fortuna-api/blob/develop/native/README.md).
