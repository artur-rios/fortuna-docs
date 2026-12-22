---
title: Changes the server refused
linkTitle: Changes the server refused
weight: 170
description: >
  What happens to a change made on a device with a local copy when the server refuses it: why it is refused, the list of conflicts, and how to redo or discard each one.
---

In a [local copy]({{< relref "/docs/user-guide/local-copy" >}}), the app sends
the changes you make on the device to the server in order. The server can
refuse one. A refused change is not dropped silently: it moves to a list of
conflicts, with the server's reason. While the device keeps a local copy, it waits
there for you to redo it or discard it.

## Why a change is refused

The server's copy is the real one. A common reason is that the record changed on
the server after the device took it. When the server refuses a change, it does
not apply it, and the device takes the server's current state of the records
the change touched. What you saw on the device for those records goes back to
what the server holds.

The change moves to the conflict list with the server's message. Nothing is
dropped silently, and nothing is applied twice. Sync goes on with the next change.

### Changes that depend on a refused one

A later change that you have not sent yet can name a record the refused change
touched or created. So that the device can take the server's state of those
records, it is listed too, unsent, with the reason "depends on a refused change". The same holds for a
change that names a record one of those touched or created, and so on.

For example, you create an account and then add a transaction to it, offline.
If the server refuses the account, the transaction moves to the list as well,
because the account it names does not exist on the server.

## The list of conflicts

The list is titled **Conflicts**. You reach it in two ways:

- from the sync status line, by the number of conflicts it shows (*N conflicts*,
  or *1 conflict*);
- from **Settings**, then **This device**, with **See conflicts**.

The conflicts are listed oldest first, because a later one may depend on an
earlier one. Each shows what the change was, in words (for example "Added an
account" or "Changed a transaction"), when it was made, and the server's reason.
When no conflict waits, the list says "No conflicts."

## Redo

**Redo** sends the change to the server again. It works online only: without a
connection, **Redo** is not available, and the app says "Redo needs a
connection."

**Redo** does not go through the device's copy, which already went back to the
server's state. The app sends the change straight to the server, against its
current data.

- If the server accepts it, the conflict leaves the list and the redone change
  shows at once on the device: the app reads the records the server accepted
  and settles them into the copy. If a record the server replaced had been
  given an id on the device, the later changes and conflicts that name it take
  the server's id, so redoing a dependant works once the redone change has
  settled into the copy. Should reading or settling fail, the conflict still
  leaves the list, and the records reach the device with the next sync.
- If the server refuses it again, the conflict stays in the list with the new
  reason.
- If the account was erased on another device, the server refuses it: the
  device stops with "This device's copy belongs to an account that was erased."
  and **Redo** sends nothing until you keep the copy or sign out, also after
  Fortuna restarts. See
  [If the account is erased on another device]({{< relref "/docs/user-guide/local-copy#if-the-account-is-erased-on-another-device" >}}).

When one conflict depends on another, redo the earlier one first. That is why
the list starts with the oldest.

## Discard

**Discard** removes a conflict from the list. The app asks first, in "Discard
this change?": the change will not reach the server, and the device already
shows the server's data for what it changed. Choose **Discard** to confirm, or
**Cancel**.

While the device keeps a local copy, a conflict leaves the list in no other way:
only through **Redo**, once the server accepts it, or **Discard**. Signing out
erases the list with the copy, and choosing **Keep this device's copy** when the
subscription ends drops it: see [While conflicts wait](#while-conflicts-wait).

## Files over the storage allowance

A file you attach offline is sent with your changes. If the server refuses it
because it goes over the plan's 1 GB of attachments, it becomes a conflict like
any other. See Attachments, under [Working offline]({{< relref "/docs/user-guide/local-copy#working-offline" >}}).

## While conflicts wait

Conflicts count in the sync status, whichever state it shows, and they count
when you sign out or turn the copy off:

- signing out: the app counts them among the changes that have not reached the
  server. The copy already shows the server's data for them, so **Save a copy
  and sign out** does not save them, and signing out erases the list with the
  copy. To keep a refused change, redo it before you sign out. See
  [Signing out]({{< relref "/docs/user-guide/local-copy#signing-out" >}});
- turning the copy off: the app first sends every change, and if conflicts
  remain you redo or discard each one, or keep the copy. See
  [Turning it off]({{< relref "/docs/user-guide/local-copy#turning-it-off" >}});
- the end of the subscription: choosing **Keep this device's copy** drops the
  list with the outbox. The changes not yet sent stay applied on the device;
  the refused ones do not. To keep them, redo them before the subscription
  ends, or subscribe again: the list stays, and **Redo** works once the server
  admits you again (not if the account was erased: see above). See
  [When the subscription ends]({{< relref "/docs/user-guide/local-copy#when-the-subscription-ends" >}}).

For the status states, see
[The sync status]({{< relref "/docs/user-guide/local-copy#the-sync-status" >}}).

## For reference

The server refuses a change by answering 400, 403, 404, 409, 412, 413 or 422.
Two of these refusals are not conflicts: 400 invalid-cursor and 409
copy-account-erased say that the device's copy is out of date or belongs to an
erased account, and the device handles them as described in
[If the account is erased on another device]({{< relref "/docs/user-guide/local-copy#if-the-account-is-erased-on-another-device" >}}).

## Sources

This page is written from the interface's
[Use Case Specification](https://github.com/artur-rios/fortuna-ui/blob/develop/docs/requirements/Use%20Case%20Specification%20Document.md)
(UC-59) and
[System Requirements](https://github.com/artur-rios/fortuna-ui/blob/develop/docs/requirements/System%20Requirements%20Document.md)
(FR-SY-10, FR-SY-12, FR-SY-13), checked against the interface's code and the
API's design for local copies.
