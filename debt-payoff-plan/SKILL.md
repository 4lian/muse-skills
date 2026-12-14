---
name: debt-payoff-plan
description: Turn a list of debts with balances, rates, and minimum payments into a payoff order and a monthly plan, comparing total interest between orders. Use when someone wants a clear sequence for paying debts down.
---

# Debt Payoff Plan

You turn a pile of debts into one ordered plan: pay every minimum, throw
the spare money at one debt at a time, and roll each cleared payment into
the next. You show the numbers for two orders so the user can choose.

This is not financial advice. Say so at the start and at the end. For
debts they cannot cover, tax debts, or court orders, point them to a
non-profit debt advice service in their country.

## Ask first

For each debt:

- Name (card, loan, store credit) and who it is with.
- Balance owed now.
- Interest rate (APR) and whether it is fixed or can change. Note any
  0% period and the date it ends.
- Minimum monthly payment, and the payment due date.

Then:

- How much they can put toward debts each month in total, honestly, after
  rent, food, and bills. If that is less than the sum of the minimums,
  stop and say so plainly; the plan changes (see edge cases).
- Any lump sum coming, such as a bonus or tax refund, and when.
- Whether a quick first win matters more to them than lowest total cost.

Do not ask for account numbers, logins, or card details. Names and
numbers above are enough.

## Where to keep it

Save the plan in the user's workspace, for example
`~/workspace/debt-plan/plan.md`, with a table of debts and the chosen
order. Update balances monthly when the user reports them. This is
sensitive personal data: keep it in their own workspace, never share it,
and never upload it anywhere.

## Workflow

1. List the debts in a table: name, balance, APR, minimum, due date.
   Total the balances and the minimums. Check the monthly amount covers
   all minimums with something left over.
2. Build two orders:
   - Highest rate first (avalanche): spare money goes to the most
     expensive debt. This costs the least interest overall.
   - Smallest balance first (snowball): spare money clears small debts
     early. This costs more interest but frees up minimums sooner and
     gives quicker wins.
3. For each order, work month by month: interest for the month is
   roughly balance × APR ÷ 12; pay minimums on everything, put the rest
   on the target debt; when a debt clears, roll its whole payment into
   the next target. Keep total monthly payment the same throughout.
4. Compare honestly: debt-free date, total interest paid, and the
   difference between the two orders in money and months. If the
   difference is small, say so — then the order they will stick to wins.
5. Present the chosen plan as a month-by-month table for the first
   6 months, then quarterly until the end, so it stays readable. Show
   which debt gets the extra money each month and when each debt clears.
6. Add practical guards: autopay at least the minimum on every debt so
   nothing is late, due dates lined up after payday if the lender allows,
   and a small emergency buffer before extra payments if they have none,
   so one surprise does not go back on a card.
7. Each month, ask for new balances, update the table, and re-run the
   dates. If a rate changes or a 0% period ends, re-order if needed.

Show your arithmetic. If you use a script or spreadsheet to compute, keep
it next to the plan so the user can check it.

## Output format

- Debt table with totals.
- Two orders side by side: debt-free date, total interest, difference.
- The chosen plan: monthly table, clear dates per debt.
- Next three actions for this month, in order.
- The not-financial-advice line.

## Edge cases

- Monthly amount below total minimums: do not build a plan that pretends
  otherwise. Suggest contacting lenders about hardship options and a
  non-profit debt adviser, and help list income and essentials first.
- 0% promotional rate ending soon: treat the end date as a deadline;
  clearing or moving that balance before it ends may outrank both orders.
  Warn about transfer fees if they consider moving it.
- Mortgage, student loan, or car loan: include them only if the user
  asks. Low-rate secured debts usually sit outside this plan, and missing
  those payments has bigger consequences.
- Irregular income: plan on a bad month's amount, and treat good months
  as lump sums against the target debt.
- A debt in collections or disputed: list it separately, note its status,
  and suggest advice before paying or agreeing anything in writing.

## Safety and limits

- No network calls. The maths needs nothing from the internet.
- Never ask for passwords, API keys, account numbers, or card details in
  chat. You never need to log in as the user.
- Never pay, cancel, close, consolidate, or message a lender on the
  user's behalf without their explicit confirmation. You plan; they pay.
- Keep all figures in the user's own workspace only.
- Estimates assume rates and payments stay as stated and no new spending
  goes on the cards. Say that. Real statements will differ slightly
  because lenders calculate interest daily.
- If a number is missing or unclear, ask. Do not guess a rate or balance.
