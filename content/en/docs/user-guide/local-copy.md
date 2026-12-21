---
title: Keep a copy on this device
linkTitle: Keep a copy on this device
weight: 160
description: >
  Keeping a copy of your server data on a device, so you can work offline and sync later: who gets it, turning it on and off, the sync status, signing out, and what happens when the subscription ends.
---

A local copy is your account's data kept on a device and synced with the server.
You work in it with everything except the operations that run only on the
server, online or not, and the app sends what you change to the server when it can.

## What a local copy is

The server holds the real copy. The device holds a copy of it, opened with a
device key, and the app answers from that copy. Everything works offline except
the operations that run only on the server, listed under
[Working offline](#working-offline). Changes you make on the device are kept in
order and sent to the server, and the device takes in the changes made elsewhere
in return.

**Who gets it.** You are offered a local copy when all of these hold:

- you are signed in through Heimdall and the server admits you, through a
  subscription, a grant, or an instance that takes no payments (Fortuna's
  development instance);
- the platform has local mode: Windows, Linux, Android, or the web;
- the instance offers local copies. Heimdall-signed instances on PostgreSQL do:
  Fortuna's hosted instance and its development and homologation instances. A
  self-hosted server stays server only.

When one of these does not hold, the choice is not offered.

**It is different from local mode.** [Local mode]({{< relref "/docs/user-guide/local-mode" >}})
is the free mode with no server, where your data stays on the device.
A local copy is a copy of an account on a server, kept in sync with it. *Server
only* is the other choice: the device holds no copy and works on the server.

## Turning it on

Open **Settings**, then **This device**. It shows *Server only* selected; choose
*Keep a copy on this device*.

1. The app checks what this device already holds, before anything is
   downloaded:
   - nothing: the start goes on;
   - a local account of its own: the app first asks for its **Name** and
     **Secret**, and erases that account and its data to make room for the
     copy. If that data is not yet settled, the app has you save it as an
     archive first, and cancelling the save changes nothing. Settling is
     described in [Moving your data to the server]({{< relref "/docs/user-guide/plans-and-billing#moving-your-data-to-the-server" >}}),
     and the archive is the
     [personal-data archive]({{< relref "/docs/user-guide/data-rights" >}});
   - the data an earlier copy left when it was kept as local data, while its
     local account is not yet made: the start stops with "This device keeps the data of an
     earlier copy. Open it in local mode before keeping a new copy here." That
     data is yours. It is never offered for discarding. Wherever the core loads,
     **Use this device only** signs you out and leads to the local
     sign-in, and creating the local account there opens that data. If the
     sign-out fails, the app says why and the device stays as it was;
   - a copy this device has no key for, or data that no account here can open:
     the start stops with "This device holds data that no account here can
     open. Discard it to keep a copy on this device." and offers **Discard this
     device's copy**. It warns first: "Changes made on this device that haven't
     reached the server can't be recovered: they are lost with the copy." Once
     it is discarded, the start goes on. A discard that fails says "This
     device's copy could not be discarded." and is offered again.
2. The app makes the device key and keeps it in the platform's secure storage.
3. The app downloads your copy and shows its progress, then takes in the changes
   made since.
4. Only once the copy is complete does the app switch to it and show the sync
   status.

If the connection is lost, or the download fails, before the copy is complete,
the app says why. The device stays server only, and the partial copy and the
device key are erased.

**Secure storage that was reset or can't be used.** If the device's secure
storage was reset since Fortuna started (on Android, a storage that couldn't be
opened at all, as after the app's data is restored onto another phone, is reset
at start), or it can't be used (it can be neither read nor reset, or a write
to it failed), the start stops before anything is downloaded with "Restart Fortuna before keeping a copy on this device." A copy
can't be started until Fortuna restarts. Signing in still works: see
[Restore a session at start]({{< relref "/docs/user-guide/signing-in#uc-11-restore-a-session-at-start" >}}).
If the device key can't be read or written during a start, the start fails with
the same words, nothing is downloaded, and you can try again.

On the web, the app first asks the browser for persistent storage and shows
whether the browser granted it. This matters because a copy the browser evicts
would lose the changes not yet sent.

**The device key.** It is 32 random bytes made when the copy is made. It opens the
copy without a password, and it is kept only in the platform's secure storage. It
does not encrypt the copy: the copy is stored on the device unencrypted, as
local mode's database is.

## Working offline

The app opens the copy with the device key and asks for no password. If the server
cannot be reached at start, it admits the person who holds the copy to the
screens the copy answers, and checks the stored session once the server is
reachable. It syncs only while that session is valid.

In a local copy, every operation the core answers goes to the core, offline
included. These run only on the server, so each needs a connection, and offline
each shows the app's existing "needs a connection" message:

- sign-in, billing, Open Finance, consents and users;
- exchange-rate synchronization and manual exchange rates;
- file imports (Excel and PDF), and import jobs with their review and
  reconciliation;
- the personal-data import, and erasure.

If the server rejects your token, the app discards it and keeps the copy open.
Sync and the operations that need the server pause, and the sync status offers
sign-in.

**Attachments.** The app downloads the attachment files in the background, within
the plan's 1 GB of attachments and the device's storage. A file not yet downloaded
opens online only. A file you attach offline is sent with your changes, and a
refusal because the storage allowance is exceeded becomes a [conflict]({{< relref "/docs/user-guide/local-copy-conflicts" >}}).

## The sync status

Sync runs while the app is open: at start, when the app returns to the
foreground, a few seconds after you change something, and every 5 minutes. A
cycle sends your changes in order, takes in the server's changes, then downloads
the attachment files the device lacks. The server's copy is the real one.

The sync status is shown across the app, and in **Settings**, **This device**. It
shows one of the first five states below, and the number of [conflicts]({{< relref "/docs/user-guide/local-copy-conflicts" >}}) is shown
beside it, whichever state it is, so *Synced* can appear next to *N conflicts*:

| Status | What it means |
| --- | --- |
| *Synced* | Nothing is waiting to be sent, and the copy holds the server's changes. Changes the server refused are not waiting: they are the [conflicts]({{< relref "/docs/user-guide/local-copy-conflicts" >}}). |
| *N changes waiting* (*1 change waiting* for one) | Changes made on this device have not yet reached the server. |
| *Offline* | The server cannot be reached. |
| *Paused — sign in* | The server rejected the token. Sync resumes once the same person signs in again. |
| *Paused — payment* | The server needs a subscription. The billing notice shows. |
| *N conflicts* (*1 conflict* for one) | The server refused some changes, which have not reached the server and wait for you to redo or discard them: see [Changes the server refused]({{< relref "/docs/user-guide/local-copy-conflicts" >}}). Shown beside the state above. |

When the server cannot be reached, times out or fails, the cycle stops and tries
again, first after 5 seconds, then waiting twice as long each time up to 5
minutes. A server that no longer serves the device's position makes the app send
your changes and then, once no conflict waits, take a fresh copy. While it takes
it, the app says "Taking a fresh copy of your data…". Until no conflict waits, it
takes nothing and says "Resolve the conflicts to catch up with the server."

When the server asks for a payment, sync pauses and the billing notice shows. The notice is
described in
[When a payment is late, overdue, or the subscription ends]({{< relref "/docs/user-guide/plans-and-billing#when-a-payment-is-late-overdue-or-the-subscription-ends" >}}).
When the server asks you to sign in again, sync pauses until the same person
signs in; changes are never sent under another person's session.

## On the web

On the web, the copy is opened and synced only in the tab that holds it. Another tab of
the same app works server only, online, and what you change there reaches the
first tab through the server. That tab says "Another tab keeps this device's
copy. This tab works on the server."

## Signing out

If nothing is waiting and no conflict remains, signing out erases the copy and its
device key and ends the session. The device keeps its choice, so the next sign-in
on it downloads the copy again. That start checks what the device holds and its
secure storage first, as under [Turning it on](#turning-it-on), and what stops it
is said in **Settings**, **This device**; it does not start while the device
holds a local account.

Otherwise the app says how many changes have not reached the server, conflicts
included, and offers:

- **Send them**, online only: the app sends the changes, and once nothing is
  waiting, signing out continues. If conflicts are left, the app asks again (see [Changes the server refused]({{< relref "/docs/user-guide/local-copy-conflicts" >}}));
- **Save a copy and sign out**: the app saves the copy's data, the changes not
  yet sent included, as a
  [personal-data archive]({{< relref "/docs/user-guide/data-rights" >}}) where you
  choose, then erases the copy and signs you out;
- **Cancel**: nothing changes.

The refused changes are counted, but they are not in the saved copy: the copy
already shows the server's data for them. To keep a refused change, redo it
before you sign out (see [Changes the server refused]({{< relref "/docs/user-guide/local-copy-conflicts" >}})).

Signing out erases the copy, so choose before you do it. When another person signs
in on the device, the first person is signed out the same way, without **Send
them**.

## When the subscription ends

When the server no longer admits you, sync stops and the billing notice offers
**Keep this device's copy**. Keeping it makes the copy the device's free local data.

1. The app says how many changes made on this device won't reach the server
   (for one: "1 change made on this device won't reach the server. It stays on
   this device."), and, apart, how many the server refused ("1 change the
   server refused won't be kept."). The changes not yet sent stay applied on the
   device. The refused ones do not: the device already shows the server's data
   for them, and they are lost with the conflict list. To keep them, redo them
   before the subscription ends, or subscribe again: the list stays, and **Redo**
   works once the server admits you again.
2. You choose a **Name** and a **Secret** for the local account (its
   local-account password), and the app shows the recovery codes once.
3. The app drops the outbox and the [conflict list]({{< relref "/docs/user-guide/local-copy-conflicts" >}}), keeps the copy with every
   change applied on it, and the device goes on in
   [local mode]({{< relref "/docs/user-guide/local-mode" >}}).

If you subscribe again within the 30 days instead, sync resumes and the copy stays. Signing out
instead works as described under [Signing out](#signing-out).

## If the account is erased on another device

[Erasing your account]({{< relref "/docs/user-guide/data-rights#uc-44-erase-the-account" >}})
erases the copy on the device you erase it from, and the server's data with it.
A copy on another device is not reached, and it stays there, unencrypted like
any copy, until you keep it or sign out of it.

The server refuses a change that a copy of an erased account sends, so none of
the changes not yet sent reaches your new, empty account. Where the instance
takes payments, the device first pauses on *Paused — payment*, since the server
makes an empty profile with no subscription for the account that signs in anew;
if you subscribe again, it meets the refusal described next.

A device with changes not yet sent stops at the first of them. The sync status
line says "This device's copy belongs to an account that was erased." and
offers **Keep this device's copy**, which makes the copy the device's local
data as when a subscription ends, or **Sign out**. While it is stopped nothing
reaches the account until you choose one, and **Redo** on a conflict sends
nothing and answers the same text. The stop is kept with the copy, so it holds
after Fortuna restarts, until the copy ends.

A device with nothing to send pulls instead, and the server tells it that its
place in the changes is lost. Once no
[conflict]({{< relref "/docs/user-guide/local-copy-conflicts" >}}) remains, the
copy is taken afresh from the new, empty account, and the erased data leaves
the device. If conflicts remain, discarding them leads to the fresh copy. A
**Redo** is refused instead, and the device stops with the same text and
buttons; from then on it neither syncs nor takes a fresh copy, also after
Fortuna restarts, and what is left is keeping the copy, signing out, or
*Server only* once nothing waits.

Once a stopped copy has nothing left to send and no conflict (its conflicts
discarded), choosing *Server only* erases it without a connection, as long as
the copy's own account is signed in: there is nothing on it to lose. With changes not yet sent or
conflicts, *Server only* says "This device's copy belongs to an account that
was erased." and the copy stays.

After you sign out, the device keeps its choice, so the next sign-in takes a
new copy of the new account once the server admits you, as under
[Signing out](#signing-out). A kept copy leaves the
device in local mode.

## After the server deletes the data

When a subscription has ended, the server deletes your data after 30 days (see
the privacy notice's
[How long it is kept]({{< relref "/legal/privacy#how-long-it-is-kept" >}})). A
device that neither kept its copy nor signed out still holds it, unsynced.
Syncing again means subscribing again. Your account still exists, so the
changes not yet sent go first (those
that create records make new ones, and those that edit deleted records become
conflicts), and the copy then takes the server's state, so the deleted data
leaves the device too. Keep the copy before then to hold on to it: see
[When the subscription ends](#when-the-subscription-ends).

## Uninstalling, and a key that is lost

Uninstalling the Android app, clearing its data, or clearing the site's data on
the web, erases the copy and its device key with it, and the changes not yet
sent are lost. On Android the key is kept with an Android Keystore key, and the
copy in the app's own storage; on the web both are in the browser's storage for
the site. On Windows and Linux there is no installer yet: deleting the app's
folder deletes the copy, which sits beside the executable, but the device key
stays in the system's keyring (Linux) or credential store (Windows).

If the copy's key is lost, as when the app's data is moved to a new phone
without the key, the app says "This device's copy can't be opened: the key that
opens it is no longer on this device. Discard this device's copy to go on
working on the server." The sync status line says the key is lost; the
**Discard this device's copy** button is in **Settings**, **This device**, and in
the sign-out dialog. It warns: "Changes made on this device that haven't reached the server can't be
recovered: they are lost with the copy." Discarding removes the copy and its
marker, and the device goes on working on the server. A discard that fails
says "This device's copy could not be discarded." and is offered again. A
discard that another tab prevents, on the web, says "Another tab keeps this
device's copy. This tab works on the server.": only the tab that keeps the copy
can discard it.

## Turning it off

In **Settings**, **This device**, choose *Server only*. The app first sends every
change, which needs a connection; offline, it says so and the copy stays. If sending stops for another reason (a
sign-in or a payment needed, or the server unreachable), the app says why and the
copy stays. If
[conflicts]({{< relref "/docs/user-guide/local-copy-conflicts" >}}) remain after sending, the app asks you to redo or discard
each one before this device works on the server only, or to choose **Keep the
copy**. Once none remain, choose *Server only* again: the app then erases the
copy and the device key and goes back to working on the server.

A copy stopped because its account was erased on another device sends
nothing: with nothing waiting and no conflict, *Server only* erases it without
a connection, as described under
[If the account is erased on another device](#if-the-account-is-erased-on-another-device).

## Sources

This page is written from the interface's
[Use Case Specification](https://github.com/artur-rios/fortuna-ui/blob/develop/docs/requirements/Use%20Case%20Specification%20Document.md)
(UC-55 to UC-61) and
[System Requirements](https://github.com/artur-rios/fortuna-ui/blob/develop/docs/requirements/System%20Requirements%20Document.md)
(FR-SY-01 to FR-SY-18), checked against the interface's code and the API's
design for local copies.
