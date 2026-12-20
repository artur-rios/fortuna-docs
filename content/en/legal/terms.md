---
type: docs
title: Terms
linkTitle: Terms
weight: 10
description: >
  The terms of Fortuna's hosted service and its two paid plans.
---

This page says only what Fortuna's requirements already fix. The owner's full text replaces it before the hosted service takes payments.

## The service

Fortuna is free on your device and on a self-hosted server. Two plans add what needs
Fortuna's own server: keeping your data there, synced between your devices, and Open
Finance. The plans, their prices and what each includes are on the
[Plans]({{< relref "/plans" >}}) page. There is no free trial.

## Who sells it

Artur Rios, the owner of Fortuna (the Owner), sells the plans.

## Payments

You pay by card only, on the checkout and customer area of Moneta, the Owner's own
billing system. Stripe processes the card payment. Your card details never reach
Fortuna. Moneta decides everything about a payment: renewals, retries, suspension,
cancellation for non-payment, refunds and disputes. Fortuna changes a paid subscription
only when Moneta reports it, and ends it only when Moneta reports that it ended.

Subscribing needs an account on Fortuna's server. While sign-up to Fortuna is
invite-only, that takes an invitation.

## Changing the plan

Moneta times a change. A bigger plan on the same period, or a longer period, applies at
once, and Moneta charges the prorated difference or credits the unused time. A smaller
plan, or a shorter period, applies at the end of the period you have already paid. When
a plan without Open Finance applies, your bank connections are removed at Pluggy and
everything they imported stays.

## Late payments

While Moneta is still retrying a renewal, nothing changes. If Moneta suspends the
subscription for an overdue payment, your data stays on the server and bank
synchronizations pause until the bill is paid. A suspension never stops your access to
your data. A suspension alone never removes your bank connections.

## Cancelling

You can cancel a paid subscription. It keeps its plan until the end of the period you
have already paid. Refunds are in the
[refund policy]({{< relref "/legal/refund-policy" >}}).

## When a subscription ends

When a subscription ends, the server stops serving your data and your bank connections
are removed at Pluggy at once. The server keeps your data for 30 days, during which you
can take it into the app or subscribe again. Then the server deletes it. You get an
email when the subscription ends and another 7 days before the deletion. You can take
your data down to your device at any time before then.

## Grants

Only the administrator of the instance can grant a user a plan without payment, until a
date or with no end, and remove a grant. A grant is refused while the user has a live
paid subscription. At the release of billing, every user already on the hosted
instance is granted Sync + Open Finance. A grant that ends or is removed is treated
like a subscription that ends.

## Availability

When Moneta cannot be reached for a checkout, a plan change, a cancellation or a link to
the customer area, Fortuna says the billing service is unavailable and changes nothing.

## Your data

You can always take a complete copy of your data and erase your account, with or without
a subscription. Erasing your account cancels a live paid subscription at once. How the hosted instance handles your data is in the
[privacy notice]({{< relref "/legal/privacy" >}}).

## Self-hosted instances

A self-hosted instance has no payments, no plans and no limits. These terms do not
apply to it.

Last updated: 2026-12-20
