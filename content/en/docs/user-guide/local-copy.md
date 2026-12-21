---
title: Keep a copy on this device
linkTitle: Keep a copy on this device
weight: 160
description: >
  Keeping a copy of your server data on a device, so you can work offline and sync later: who gets it, turning it on and off, the sync status, signing out, and what happens when the subscription ends.
---

A local copy is your account's data kept on a device and synced with the server.
You work in it with the whole app, online or not, and the app sends what you
change to the server when it can.

## What a local copy is

The server holds the real copy. The device holds a copy of it, opened with a
device key, and the app answers from that copy. Everything works offline except
the operations that run only on the server, listed under
[Working offline](#working-offline). Changes you make on the device are kept in
order and sent to the server, which takes in the changes made elsewhere in return.

**Who gets it.** You are offered a local copy when all of these hold:

- you are signed in through Heimdall and the server admits you, through a
  subscription, a grant, or an instance that takes no payments;
- the platform has local mode: Windows, Linux, Android, or the web;
- the instance offers local copies. Heimdall-signed instances on PostgreSQL do:
  Fortuna's hosted instance and its development and homologation instances. A
  self-hosted server stays server only.

When one of these does not hold, the choice is not offered.

**It is different from local mode.** [Local mode]({{< relref "/docs/user-guide/local-mode" >}})
is the free mode with no server, where the device is the only copy of your data.
A local copy is a copy of an account on a server, kept in sync with it. *Server
only* is the other choice: the device holds no copy and works on the server.

## Turning it on

Open **Settings**, then **This device**. It shows *Server only* selected; choose
*Keep a copy on this device*.

1. The app checks that this device's core holds no data, or data already settled.
   If it holds data of its own not yet settled, the app has you save it as an
   archive first, and cancelling the save changes nothing. Settling is described
   in [Moving your data to the server]({{< relref "/docs/user-guide/plans-and-billing#moving-your-data-to-the-server" >}}),
   and the archive is the
   [personal-data archive]({{< relref "/docs/user-guide/data-rights" >}}).
2. The app makes the device key and keeps it in the platform's secure storage.
3. The app downloads your copy and shows its progress, then takes in the changes
   made since.
4. Only once the copy is complete does the app switch to it and show the sync
   status.

If the connection is lost, or the download fails, before the copy is complete,
the app says why. The device stays server only, and the partial copy and the
device key are erased.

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
refusal because the storage allowance is exceeded becomes a conflict.

## The sync status

Sync runs while the app is open: at start, when the app returns to the
foreground, a few seconds after you change something, and every 5 minutes. A
cycle sends your changes in order, takes in the server's changes, then downloads
the attachment files the device lacks. The server's copy is the real one.

The sync status is shown across the app, and in **Settings**, **This device**. It
says one of:

| Status | What it means |
| --- | --- |
| *Synced* | Everything you changed has reached the server, and the copy holds the server's changes. |
| *N changes waiting* | Changes made on this device have not yet reached the server. |
| *Offline* | The server cannot be reached. |
| *Paused — sign in* | The server rejected the token. Sync resumes once the same person signs in again. |
| *Paused — payment* | The server needs a subscription. The billing notice shows. |
| *N conflicts* | The server refused some changes, which wait for you to redo or discard them. |

When the server cannot be reached, times out or fails, the cycle stops and tries
again, first after 5 seconds, then waiting twice as long each time up to 5
minutes. A server that no longer serves the device's position makes the app send
your changes and then take a fresh copy.

A refusal that needs a subscription pauses sync and shows the billing notice
described in
[When a payment is late, overdue, or the subscription ends]({{< relref "/docs/user-guide/plans-and-billing#when-a-payment-is-late-overdue-or-the-subscription-ends" >}}).
A refusal that needs you to sign in pauses it until the same person signs in
again; changes are never sent under another person's session.

## On the web

On the web, the copy is opened and synced only in the tab that holds it. Another tab of
the same app works server only, online, and what you change there reaches the
first tab through the server.

## Signing out

If nothing is waiting and no conflict remains, signing out erases the copy and its
device key and ends the session. The device keeps its choice, so the next sign-in
on it downloads the copy again.

Otherwise the app says how many changes have not reached the server, conflicts
included, and offers:

- **Send them**, online only: the app sends the changes, and once nothing is
  waiting, signing out continues. If conflicts are left, the app asks again;
- **Save a copy and sign out**: the app saves the whole copy as a
  [personal-data archive]({{< relref "/docs/user-guide/data-rights" >}}) where you
  choose, then erases the copy and signs you out;
- **Cancel**: nothing changes.

Signing out erases the copy, so choose before you do it. When another person signs
in on the device, the first person is signed out the same way, without **Send
them**.

## When the subscription ends

When the server no longer admits you, sync stops and the billing notice offers to
keep this device's copy. Keeping it makes the copy the device's free local data.

1. The app says how many changes will not reach the server, conflicts included.
   Those changes will not reach the server; they stay applied on the device.
2. You set a local-account password, and the app shows the recovery codes once.
3. The app drops the outbox and the conflict list, keeps the copy with every
   change applied on it, and the device goes on in
   [local mode]({{< relref "/docs/user-guide/local-mode" >}}).

If you subscribe again instead, sync resumes and the copy stays. Signing out
instead works as described under [Signing out](#signing-out).

## Turning it off

In **Settings**, **This device**, choose *Server only*. The app first sends every
change, which needs a connection; offline, it says so and the copy stays. If
conflicts remain after sending, you redo or discard each one, or keep the copy.
Only then does the app erase the copy and the device key and go back to working on
the server.

## Sources

This page is written from the interface's
[Use Case Specification](https://github.com/artur-rios/fortuna-ui/blob/develop/docs/requirements/Use%20Case%20Specification%20Document.md)
(UC-55 to UC-61) and
[System Requirements](https://github.com/artur-rios/fortuna-ui/blob/develop/docs/requirements/System%20Requirements%20Document.md)
(FR-SY-01 to FR-SY-17), checked against the interface's code and the API's
design for local copies.
