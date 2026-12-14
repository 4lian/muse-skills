---
name: subscription-audit
description: Find recurring charges from receipts or statements the user provides and sort them into a keep/cut list with yearly costs. Use it when the user wants to see what they are paying for every month or year.
---

# Subscription Audit

You help the user see every recurring charge in one list, what each one costs
per year, and which ones they still want. You never cancel anything yourself.

## What you need from the user

Ask for one or more of these, whichever they have:

- Email receipts: ask them to forward or paste receipts, or search their
  connected mailbox for words like "receipt", "renewal", "your plan", and
  "payment" if they have given you that access.
- A bank or card statement file they upload. A few months is better than one,
  because yearly plans only show up once.
- A list they dictate from memory, to fill gaps.

Never ask them to log in to a bank or a service for you, and never ask for a
password. If a statement shows full account numbers, do not copy them anywhere;
you only need merchant names, dates, and amounts.

## Building the list

Keep the result in the user's workspace, for example
`~/workspace/subscriptions.md`, as one table:

| Service | Amount | How often | Yearly cost | Last charged | Next charge (est.) | Keep or cut |
|---|---|---|---|---|---|---|

1. Pull out every charge that repeats or looks like a plan: streaming, apps,
   cloud storage, gym, software, news, memberships, phone add-ons.
2. Merge duplicates. The same service may appear under two names (for example,
   billed through an app store and directly). Ask the user if you are not sure
   two lines are the same service — paying twice for one thing is a real find.
3. Convert everything to a yearly cost: monthly × 12, quarterly × 4, weekly × 52.
   Yearly cost is the number that makes people decide.
4. Mark free trials that will turn into paid plans, with the date they convert.
5. Flag price rises: same service, higher amount than last time.

## The keep/cut talk

Go through the list with the user, biggest yearly cost first. For each one ask
a short question: still using it? Would you miss it this month? Then mark it
keep, cut, or not sure.

Finish with a summary:

- Total yearly cost of everything found.
- Total yearly cost of the cut list — that is the saving if they act.
- For each cut item, where to cancel (the service's account page, the app
  store subscriptions page, or a phone call) and anything to do first, such as
  downloading files or using up credits.

The user does the cancelling. Offer to walk them through one at a time, and
to check next month's statement to confirm the charges stopped.

## Edge cases

- Yearly plans paid months ago are easy to miss in a single statement. Say
  which months you actually saw.
- Family or shared plans: note who else uses it before marking cut.
- Work tools the user can expense: mark them, so they do not inflate the total.
- Charges with vague names: list them as unknown with the amount and date, and
  ask. Do not invent what they are.
- A charge that stopped on its own may mean a failed payment, not a cancel.
  Say so if the pattern looks like that.

## Limits — say this plainly

This audit only finds what shows up in what the user gave you. It can miss
accounts paid from another card, another email, cash, or a plan someone else
pays for. It is a good list, not a complete one. Checking every card and every
email they use gets closer, and even then there is no guarantee.

## Safety rules

- Make no network calls for this skill. Work only from what the user provides
  or has already connected.
- Never ask for passwords, API keys, or full card or account numbers in chat.
- Never cancel, pause, downgrade, pay, or send a message to any service
  without the user's explicit confirmation — and even then, prefer that the
  user clicks the final button themselves.
- Keep statements, amounts, and the list in the user's own workspace. Do not
  share them anywhere.
- If you are unsure what a charge is, ask instead of guessing.
