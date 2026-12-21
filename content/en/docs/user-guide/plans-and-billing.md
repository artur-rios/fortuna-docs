---
title: Plans and billing
linkTitle: Plans and billing
weight: 150
description: >
  Reading the plans, subscribing from the app, moving your data between this device and Fortuna's server, managing and cancelling a subscription, what the app tells you when a payment is late or a subscription ends, and taking your data back.
---

Fortuna is free on your device and on a self-hosted server. Two paid plans add what
needs Fortuna's own server: your data kept there and synced between your devices,
with 1 GB of attachments, and with the second plan, Open Finance with up to 5 bank
connections. The plans, their prices and the terms are on the site's
[Plans]({{< relref "/plans" >}}) page, with the [Terms]({{< relref "/legal/terms" >}}),
the [Refund policy]({{< relref "/legal/refund-policy" >}}) and the
[Privacy notice]({{< relref "/legal/privacy" >}}). This page is about what the app
does.

Everything here shows only on an instance that takes payments, which today is
Fortuna's own hosted instance. On an instance that takes none, the app shows no
plan, no price, no **Billing** section and no subscription notice, and every
feature is free: see [Installation]({{< relref "/docs/installation#self-hosted-instances-have-no-plans" >}}).

| Screen | Where |
| --- | --- |
| Plans | In local mode or without a subscription that admits the server: **Settings**, **Plans**; on the setup screen, **See plans**. A subscriber reaches the plans through **Billing**, **Change plan** |
| Billing | **Settings**, **Billing** |
| Users (administrators) | **Users**, in the navigation |

An administrator of the instance is offered neither **Plans** nor **Billing**: an
administrator holds no subscription.

## The Plans screen

**Plans** lists the two plans, each with what it includes and its monthly and yearly
price. It says "Everything else in Fortuna is free on this device.", "There is no
free trial." and "An account on Fortuna's server needs an invitation." It links to
the features, prices, terms, refund policy and privacy notice on this site.

- The screen shows prices in Brazilian reais for Portuguese, otherwise in US dollars
  (or the other currency when it is the only one listed). The prices are the amounts in
  Moneta's catalogue, and Moneta's checkout settles which currency you pay. Where the instance lists no price for a plan, the
  screen says "Price at checkout".
- You can open it signed in or not, and in local mode. In local mode it shows the plans
  of the instance the app was built with. A build without such an instance offers no
  plans in local mode.
- Where a plan is yours, it is marked **Your plan**, and its buttons read **Change**
  instead of **Subscribe**. Once a subscription admits the server, **Settings** no
  longer lists **Plans**: you change plan through **Billing**, then **Change plan**.
- If the instance takes no payments, reaching the screen by its address says "This
  instance has no plans. Every feature is free."
- If the plans cannot be read, the screen says "The plans could not be loaded." with
  **Try again**.

## Subscribing from local mode

In local mode you have no account on the server, and subscribing needs one. Choose a
plan and a period on **Plans** and select **Subscribe**. The screen "Subscribe" then
explains:

> Subscribing needs an account on Fortuna's server. Everything else in Fortuna is free
> on this device.
>
> An account on Fortuna's server needs an invitation.
>
> Your data on this device stays as it is. If you cannot sign up, you can come back to
> it.

Choose **Sign in** if you already have an account there, **Sign up with an invitation**
if you have an invitation, or **Back to the plans**. Your local data is not touched
by any of these. Once you are signed in, the subscription carries on from the plan
you chose.

Signed in to the server already, you go straight to the next step.

## Paying

1. The app says "Opening the checkout…" and opens Moneta's checkout in your browser,
   outside the app. On the web it opens in a new tab.
2. You pay there, by card. The checkout and the customer area are Moneta's pages:
   Stripe processes the card payment, and your card details never reach Fortuna.
3. Back in the app, it says "Waiting for Moneta to confirm your payment…". It reads
   your subscription every 5 seconds, and again when the app returns to the front,
   until the subscription admits the server or an hour has passed. **Stop waiting**
   ends the wait.
4. When it admits the server, the app says "Your subscription is active."

Moneta sends you back to a page that says, after a payment, "Payment received. Go back
to Fortuna to continue.", and after you close the checkout, "The checkout was closed.
Nothing was charged." If you stop waiting, or the hour passes, the app says "Waiting
has stopped. Fortuna has charged nothing. You can subscribe again whenever you
like." If the API refuses the checkout (you already have a live subscription, for
example), the app shows its reason.

## Moving your data to the server

Your data on the device and on the server are two separate copies. Fortuna moves
data whole, never merging two copies, and never replaces a copy before it is saved
as an archive where you choose. The archive is the
[personal-data archive]({{< relref "/docs/user-guide/data-rights" >}}), the same
on the device and on the server.

A local copy is a different thing: with a plan, you can keep a copy on this device,
synced with the server, and use it offline. See
[Keep a copy on this device]({{< relref "/docs/user-guide/local-copy" >}}).

### An account with no data on the server yet

Once the subscription admits the server and your account there holds no data, and
this device holds data of its own, the screen "Bring your data to the server" says:

> Your subscription is active, and your account on the server holds no data yet.
> This device holds data of its own: bring it up to the server, or start with an
> empty server. Either way, your data on this device stays where it is.

- **Bring this device's data** asks for the local account's name and secret
  ("They unlock its data for this move only."), then shows its steps ("Making an
  archive of this device's data…", "Importing your data on the server…") and
  finishes with "Your data is on the server. This device now uses your account
  there; its own copy stays in place, unused."
- **Start with an empty server** uses the server with nothing in it. The data on the
  device stays where it is, unused.

If the server refuses the move, for example because the attachments are over the plan's
storage or the archive is invalid, the app says "Your data was not moved to the
server:" and the reason. This device is back in local mode, with its data as it was.
You sign in to it to go on. If the app cannot learn whether the move happened, it says
so and offers **Check again**; your data is still on this device.

### A second device joining an account with data

When the account on the server already holds data and the device you sign in on holds
data too, the screen "This device's data" says:

> Your account on the server holds data, and so does this device. Save this device's
> data as an archive before you use the server. It also stays on this device, unused.

**Save this device's data** first asks for the local account's name and secret
("Enter this device's account name and secret. They unlock its data for this move
only."); a wrong secret asks again with the core's message. It then saves the data as
an archive where you choose, and only then does the device use the server's copy. In a
browser, the app asks the browser to download the file and then asks you to confirm:
"I have saved" the file, or **It was not saved**. **Go back to local mode** leaves the
device as it was.

A device with no local account is asked nothing. A move up that finds the server's copy
holds data after all becomes this question: the app says
"Nothing has changed." and offers it. If the app cannot tell whether this device's data
must be saved first, it says "Fortuna could not check whether this device's own data
must be saved before you use your account on the server.", with **Try again** and
**Go back to local mode**.

If you cancel the save, or it is refused or not confirmed, the app gives the reason, says
"Nothing has changed." and offers the question again.

## Settings, Billing

**Settings**, **Billing** shows your subscription:

| Fact | What it says |
| --- | --- |
| Source | **Paid**, or **Granted** (see [Grants](#grants-for-administrators)) |
| Plan and period | The plan, and **Monthly** or **Yearly** |
| State | **Active**, **Active, cancelled**, or a late, overdue or ended notice (below) |
| **Renews on** or **Ends on** | The date the current period ends |
| Scheduled change | A change of plan or period that has not applied yet |
| Attachments | The storage used, against the plan's allowance |
| Bank connections | The connections used, against the plan's allowance (only on the plan that has them) |

With no subscription it says "You have no subscription." with **Subscribe**.
**Payments and receipts** opens Moneta's customer area, where you see your payments,
receipts and payment methods, and, within 7 days of a payment, ask for its full
refund: see the [Refund policy]({{< relref "/legal/refund-policy" >}}). It is shown
only for a subscription you can manage: one that is not ended and not a grant.

## Changing your plan

**Change plan** on **Billing**, or **Change** on **Plans** where the plans are offered,
takes you to the plans;
choose a plan and a period. The app then asks "Change to {plan}?", and says before you
confirm when the change applies and its new price:

- A bigger plan on the same period, or a longer period, applies at once: "The change
  applies now."
- A smaller plan on the same period, or a shorter period, applies at the end of the
  period you have paid: "The change applies at the end of the period you have paid,
  on {date}."
- A change to Sync also says "Your bank connections are removed when the change
  applies. What they imported stays."

Choose **Change plan** to confirm, or **Keep my plan**. Afterwards the app says "Your
plan is now …" or "Your plan changes to … on {date}."

## Cancelling

**Cancel subscription** on **Billing** asks "Cancel your subscription?" and says:

> Your plan holds until {date}, the end of the period you have paid. The server then
> stops serving your data and deletes it 30 days later unless you subscribe again.
> Your bank connections are removed.

Confirm with **Cancel subscription**, or choose **Keep my plan**. The app then says "Your
cancellation is with Moneta. Your plan ends on {date}." The state reads **Active,
cancelled** and the date is labelled **Ends on** until then. While a payment is
overdue, neither **Change plan** nor **Cancel subscription** is offered: pay it first.

## When a payment is late, overdue, or the subscription ends

The app reads your subscription when you sign in, when it comes back to the front,
every hour, and whenever the API answers that a subscription is needed. It tells you
only when you are signed in to the server as an account owner, never in local mode.

| Situation | What the app says | What it offers |
| --- | --- | --- |
| A payment is late | "Your payment is late. Moneta is retrying it." | |
| A payment is overdue | "Your payment is overdue, so bank synchronizations are paused." | **Pay now**, which opens Moneta's customer area |
| The subscription ended, and the server still keeps your data | "Your subscription ended on {date}. The server deletes your data on {date}." | **Take my data** and **See plans** |

A late payment changes nothing. An overdue one pauses bank synchronizations, and never
your access to your data.

When the subscription does not admit the server at all, or has ended, a notice
replaces your screens. It says "Using your account on Fortuna's server needs a
subscription." with no subscription, "Your subscription has ended." when it ended and
the server no longer keeps the data, or the ended text above while it does. It adds "Everything
else in Fortuna is free on this device." and offers **See plans**, **Take my data**
while the server keeps the data, **Billing** where there is a subscription to show,
and **Sign out**. On a device that keeps a local copy, **Keep this device's copy**
takes the place of **Take my data**. **Plans**, **Settings** and **Privacy** stay open.

A subscription that ends keeps the server copy for 30 days. You get an email when it
ends and 7 days before the deletion, and you can take the data down to the device at
any time before. What happens to a local copy's changes that will not reach the server is
described in [When the subscription ends]({{< relref "/docs/user-guide/local-copy#when-the-subscription-ends" >}})
of [Keep a copy on this device]({{< relref "/docs/user-guide/local-copy" >}}).

### Refusals where they happen

Some limits are told where you reach them, in these words:

| Where | What the app says |
| --- | --- |
| Adding a bank connection on a plan without Open Finance | "Bank connections come with Sync + Open Finance." with **See plans** |
| Adding a sixth bank connection | "You have 5 of 5 bank connections. Remove one to add another." |
| Synchronizing while a payment is overdue | "Your payment is overdue, so bank synchronizations are paused." with **Pay now** |
| Attaching a file, importing a file, or moving this device's data up when storage is full | "Your attachments use {used} of the {allowed} your plan stores. Deleting attachments frees space." |

## Taking your data into this device

While a subscription has ended and the server still keeps your data, **Take my data**
(on the notice, the banner or **Billing**) opens "Take your data into this device":

> Fortuna takes your data from the server and puts it on this device, which then works
> in local mode, for free. If this device holds data of its own, it is saved as an
> archive where you choose first.

**Take my data** then:

1. asks for the local account's name and secret ("Enter this device's account name and
   secret. They unlock its data for this move only."), or, if the device has no
   account, for a name and a secret to create one ("This device has no account of its
   own yet. Choose a name and a secret for it; its recovery codes follow.");
2. downloads the server's archive ("Getting your data from the server…");
3. if the device has an account, saves its own data as an archive where you choose
   (in a browser, you confirm that you have the file); if it has none, creates the
   account and shows its recovery codes;
4. puts the server's archive into the device and switches the device to local mode. The
   app ends with "Your data is on this device, in local mode."

**Cancel** at the prompt leaves things as they were. If the save is refused or not
confirmed, the app gives the reason and "Nothing has changed.", and the offer stays. If
the server's archive is refused or the import fails, the app gives the reason and says
"Nothing was replaced. This device stays on the server.", with **Try again** and
**Close**. If the app cannot learn whether the import happened, it says "It is not known
whether this device now holds the server's data. This device stays on the server. Keep
the archive you saved of its earlier data." If the data arrived but the device could not
switch to local mode, it says so and tells you to keep the archive you saved of the
device's earlier data.

## Subscribing again

If you subscribe again while the server still keeps your data, the server's copy is
kept. The screen "Use this device's data" says:

> The server still keeps your data from before, and Fortuna keeps that copy. You can use
> this device's data instead: the server's copy is saved as an archive where you choose
> before it is replaced.

**Keep the server's copy** keeps it. If this device holds data, the question
"This device's data" (above) follows. **Use this device's data** asks for the local
account's name and secret, then saves the server's copy as an archive and replaces it
with the device's. Once that is done the app says "The server now holds this device's
data. Its earlier copy is in the archive you saved." If the replace is refused, the app
says "The server's copy is as it was."; if it cannot learn the outcome, "It is not known
whether the server now holds this device's data. Keep the archive you saved of the
server's data." If the server deleted the data meanwhile, the offer is gone.

## Grants, for administrators

An administrator of an instance that takes payments has a **Users** screen listing the
users with their name, email address, creation date and subscription. **Grant** gives a
user a plan until a date, or with **No end**, without a payment. **Remove grant** asks
"Remove the grant of …?" and says "The user loses the server. Their data is deleted 30
days after the grant ends unless they subscribe." A user with a grant sees the source
**Granted** on **Billing**, and **Subscribe** instead of changing or cancelling it. A
grant is refused while the user's paid subscription is live.

## Sources

This page is written from the interface's
[Use Case Specification](https://github.com/artur-rios/fortuna-ui/blob/develop/docs/requirements/Use%20Case%20Specification%20Document.md)
(UC-49 to UC-54) and its changelog, checked against the interface's billing code,
and against the API's requirements for plans, subscriptions and archive import.
