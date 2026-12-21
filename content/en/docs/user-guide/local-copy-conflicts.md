---
title: Changes the server refused
linkTitle: Changes the server refused
weight: 170
description: >
  What happens to a change made on a device with a local copy when the server refuses it: why it is refused, the list of conflicts, and how to redo or discard each one.
---

In a [local copy]({{< relref "/docs/user-guide/local-copy" >}}), the app sends
the changes you make on the device to the server in order. The server can
refuse one. A refused change is not lost: it moves to a list of conflicts, with
the server's reason, and waits for you to redo it or discard it.

## Why a change is refused

The server's copy is the real one. When the server refuses a change, it does
not apply it, and the device takes the server's current state of the records
the change touched. What you saw on the device for those records goes back to
what the server holds.

The change moves to the conflict list with the server's message. Nothing is
dropped silently, and nothing is sent twice. Sync goes on with the next change.

### Changes that depend on a refused one

A later change that you have not sent yet can name a record the refused change
touched or created. The server cannot accept it either, so it is listed too,
unsent, with the reason "depends on a refused change". The same holds for a
change that names a record one of those touched, and so on.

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
When nothing is refused, the list says "No conflicts."

## Redo

*Redo* sends the change to the server again. It works online only: without a
connection, *Redo* is not available, and the app says "Redo needs a
connection."

*Redo* does not go through the device's copy, which already went back to the
server's state. The app sends the change straight to the server, against its
current data.

- If the server accepts it, the conflict leaves the list. The records it
  touched reach the device with the next sync, which waits until nothing is
  waiting to be sent.
- If the server refuses it again, the conflict stays in the list with the new
  reason.

When one conflict depends on another, redo the earlier one first. That is why
the list starts with the oldest.

## Discard

*Discard* removes a conflict from the list. The app asks first, in "Discard
this change?": the change will not reach the server, and the device already
shows the server's data for what it changed. Choose **Discard** to confirm, or
**Cancel**.

A conflict leaves the list in no other way: only *Redo*, once the server
accepts it, or *Discard*. The app does not remove one for you.

## Files over the storage allowance

A file you attach offline is sent with your changes. If the server refuses it
because it goes over the plan's 1 GB of attachments, it becomes a conflict like
any other. See [Attachments]({{< relref "/docs/user-guide/local-copy#working-offline" >}}).

## While conflicts wait

Conflicts count in the sync status, whichever state it shows. They also count
when you sign out or turn the copy off: see
[The sync status]({{< relref "/docs/user-guide/local-copy#the-sync-status" >}}) and
[Signing out]({{< relref "/docs/user-guide/local-copy#signing-out" >}}).

## For reference

The server refuses a change by answering 400, 403, 404, 409, 412, 413 or 422.

## Sources

This page is written from the interface's
[Use Case Specification](https://github.com/artur-rios/fortuna-ui/blob/develop/docs/requirements/Use%20Case%20Specification%20Document.md)
(UC-59) and
[System Requirements](https://github.com/artur-rios/fortuna-ui/blob/develop/docs/requirements/System%20Requirements%20Document.md)
(FR-SY-10, FR-SY-12, FR-SY-13), checked against the interface's code and the
API's design for local copies.
