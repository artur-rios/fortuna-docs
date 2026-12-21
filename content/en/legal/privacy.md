---
type: docs
title: Privacy notice
linkTitle: Privacy notice
weight: 30
description: >
  Who controls your data on Fortuna's hosted instance, what is kept and who processes it.
---

This page says only what Fortuna's requirements already fix. The owner's full text replaces it before the hosted service takes payments.

This notice is about the hosted instance. Your rights on any instance are described in
[Privacy and data rights]({{< relref "/docs/user-guide/data-rights" >}}).

## Who controls the data

On the hosted instance, Artur Rios, the owner of Fortuna (the Owner), controls your
data. The Owner sells the plans.

## What is kept

- Your account, through Heimdall.
- The email address of your Heimdall identity, read from Heimdall when payments are
  enabled. It is used only for the checkout's customer address and for the emails about
  a subscription that has ended.
- Your subscription record: its plan, period, state, the end of the period and the date
  the server data is deleted, with Moneta's customer and subscription identifiers.
- Your financial data and your attachments.
- Your Open Finance data, through Pluggy, if you connect a bank.
- Your IP address, in the hosted API's request logs. It is kept as long as the log
  files are, and never in the database, an audit entry or an export.

Fortuna never receives or keeps your card details.

## Who processes it

- Heimdall, the Owner's identity system.
- Moneta, the Owner's own billing system, and Stripe, which processes card payments.
- Pluggy, for bank connections.
- Hermes, the Owner's email service, which sends email through Mailgun.

## How long it is kept

Your data is kept while your account exists. When a subscription ends, the server keeps
your data for 30 days and then deletes it, unless you subscribe again first. You get an
email when the subscription ends and another 7 days before the deletion. Your profile
and subscription record stay, so you can sign in and subscribe again. You can save
your personal-data archive at any time.

For local copies, the server also keeps what lets devices sync: the change journal, one
entry per record noting that it changed, kept while the record exists; the records of
deletions, which tell a device that a record is gone, kept for 180 days; and replay
receipts, with the response bodies of the changes they answer, and superseded-id
mappings, kept for 90 days. The Owner can change these figures, which are defaults, and
the clean-up that removes what is older runs while sync is on. All of it is deleted when
you erase your account. At the 30-day deletion, the receipts and the mappings are
deleted and the records of deletions stay, so your devices learn that the data was
deleted.

Log lines follow the rotation of the log files and outlive an erasure of your account.

## Your rights

You can export your data as a personal-data archive, erase your account, and give or
withdraw consent, all on the Privacy screen of the app.

## Local copies

On a device where you keep a copy, your data is stored on that device as well as on the
server. The copy is stored unencrypted on the device, as in local mode. A device key kept
in the platform's secure storage opens it; the device key does not encrypt it.

Signing out erases the copy and its key from the device. If you first save the copy as a
personal-data archive, the archive stays where you save it. Choosing *Server only* also
erases the copy and its key. Erasing your account erases the copy on the device you erase
it from.

When the server no longer admits you, the app offers to keep the copy as the device's local
data. Kept, it is no longer synced and stays on the device; the server's copy is kept as
[How long it is kept](#how-long-it-is-kept) says. See
[Keep a copy on this device]({{< relref "/docs/user-guide/local-copy" >}}), which also says what other devices do after you erase your account: their unsent changes are refused and never reach a new account.

## Local mode and self-hosted instances

In local mode your data stays on your device. On a build with a default instance (the
web app is one), the app still reads the plans, and whether payments are on, from
Fortuna's hosted instance, and the hosted API logs each
request with its IP address. A self-hosted instance sends nothing to the Owner.

Last updated: 2026-12-21
