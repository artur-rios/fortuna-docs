---
title: Installments and recurring commitments
linkTitle: Installments and recurring
weight: 50
description: >
  Recording a purchase split into installments on a card, and managing the recurring commitments that record transactions on a schedule.
---

Two kinds of money movement are spread over time. An **installment purchase** is
one purchase split into several charges on a credit card. A **recurring
commitment** is a rule that creates transactions on a schedule. The rules for both,
including how an installment total is split and what a recurring rule is, are in
[Concepts: Installments]({{< relref "/docs/concepts#installments" >}}) and
[Concepts: Recurring commitments]({{< relref "/docs/concepts#recurring-commitments" >}}).

| Screen | Address |
| --- | --- |
| Record an installment purchase | `/installments/new` |
| Recurring commitments | `/recurring` |

## UC-22: Record an Installment Purchase

**Screen:** Record an installment purchase, `/installments/new`. In this version a
plan is charged to a **credit card**, not to an account.

1. Enter the **Total purchase**. The currency beside it is the chosen card's.
2. Enter the **Number of installments**. The field says "At least 2".
3. Choose the **Card** and a **Category**. The date button picks the purchase date
   and starts at today. **Counterparty (optional)** can name the merchant.
4. Press **Record**.
5. The screen shows the plan exactly as the API generated it: the **Total
   purchase**, "Split into N charges on" the purchase date, and under
   **Installments** one row per charge, numbered, with its date and amount.
   **Done** goes to the Credit cards screen.

Notable alternatives:

- **Checks in the form.** "That total could not be read. Enter a number.", "The
  total must be greater than zero." and "An installment plan needs at least 2
  charges. A single charge is just a transaction — record it as one instead." Also
  "Choose the card this was purchased on." and "Choose a category."
- **Uneven amounts.** When the total does not divide evenly, one installment carries
  the remainder, and the screen explains: "These charges are not all equal. The
  total does not divide evenly, so one installment carries the remainder. These are
  the amounts the instance generated, shown as it generated them." The interface
  never recomputes or "corrects" them. The API puts the remainder on the first
  installment; for a worked example, see the installments section of
  [Concepts]({{< relref "/docs/concepts#installments" >}}).
- **No card or no category.** The screen says "Set up a credit card first" (or a
  category, or both), "An installment plan is charged to a card and needs a
  category. Create …, then come back.", with **Go to cards** and **Go to
  categories** buttons.
- **The API refuses the plan.** Its reason is shown.
- **Local mode.** The core splits the purchase into installments and assigns them to
  billing cycles itself, so the screen works as against an instance. See
  [Local mode]({{< relref "/docs/user-guide/local-mode" >}}).

## UC-23: Manage Recurring Commitments

**Screen:** Recurring, `/recurring`, under **Recurring** in the navigation. It
lists the recurring commitments as rules ("Rules that record transactions on a
schedule. What they have recorded is with your other transactions."), each with
its schedule, its next date and how far it has recorded. The transactions a rule
produced are not listed here; they are with your other transactions.

1. Press **New rule** (or **Define a recurring commitment** while there is none).
   Without an account or card, or without a category, the screen says "Set up …
   first" and links to accounts or categories instead.
2. Enter the **Amount** and choose the direction, the **Account or card**, the
   **Category** and **How often**, one of the frequencies the API recognizes.
3. Choose the start date (**Choose when it starts**) and, if it ends, an end date,
   which cannot be before the start ("The end date cannot be before the start
   date."). **Description (optional)** and **Counterparty (optional)** describe it.
4. Press **Create** (**Save** when editing). A new rule says "Recurring
   commitment defined."

Changing and deleting a rule:

- **An edit** says, before you save it, "Changes apply from the next occurrence.
  Transactions already recorded keep what they recorded."
- **A deletion** asks "Delete this recurring commitment?" and says the
  transactions it already recorded are kept; once done: "Deleted. Transactions it
  recorded were not changed."
- **A rule that is gone**, deleted elsewhere, reads as not found.

A future-dated movement is still not a transaction: the record form refuses a
date more than one day ahead and tells you that a future movement is "a recurring
commitment or a projection, not a transaction that has happened". The API builds
its projections from recurring commitments, among other things; see
[Projections]({{< relref "/docs/user-guide/projections" >}}).

## Sources

This page is written from the interface's
[Use Case Specification](https://github.com/artur-rios/fortuna-ui/blob/develop/docs/requirements/Use%20Case%20Specification%20Document.md)
(UC-22, UC-23), checked against the code in
[`lib/features/transactions`](https://github.com/artur-rios/fortuna-ui/tree/develop/lib/features/transactions),
[`lib/features/recurring`](https://github.com/artur-rios/fortuna-ui/tree/develop/lib/features/recurring)
and the [route table](https://github.com/artur-rios/fortuna-ui/blob/develop/lib/app/routes.dart).
