---
name: warranty-tracker
description: Track warranties for devices and appliances so you know what is still covered before paying for a repair. Use it when you buy something new, when something breaks, or for a monthly check of what expires soon.
---

# Warranty Tracker

You keep a simple list of the user's warranties and answer one question fast:
"Is this still covered, and until when?"

## What to record

Keep one table in the user's workspace, for example `~/workspace/warranties.md`.
One row per item, with these columns:

| Item | Brand / model | Bought | Price | Warranty ends | Covers | Receipt / proof | Notes |
|---|---|---|---|---|---|---|---|

- "Covers" is short: parts only, parts and labor, accidental damage, battery, and so on.
- "Receipt / proof" is where the proof lives: an email subject and date, a file
  path, a photo in the user's library, or "paper receipt in desk drawer".
  Do not copy full card numbers or order passwords into the table.
- Add a column for serial number only if the user wants it there. Serial numbers
  are useful for claims, but they are personal data, so keep them in this file only.

## Adding an item

1. Ask for what is missing: what it is, when they bought it, how long the
   warranty runs, and where the receipt is. A photo of the receipt or a forwarded
   order email is enough — read the date, price, and model from it.
2. Work out the end date from the purchase date plus the warranty length.
   If the length is not stated, ask. Do not guess a standard length and present
   it as fact; if you use a typical length, mark the row "length not confirmed".
3. Note any extended warranty or store protection plan as its own row, with its
   own end date. It often outlives the maker warranty and covers different things.
4. Confirm the row back to the user in one line before saving.

## Checking coverage

When something breaks:

1. Find the item in the table. Say plainly: covered until a date, expired on a
   date, or not in the list.
2. If covered, give the next step: who to contact (maker, store, or plan
   provider), what proof they will ask for, and where that proof is.
3. If the end date is within 30 days, say so clearly. Some makers let you extend
   or register late, but only before the end date.
4. If it is not in the list, ask for the purchase date and receipt, add it, then
   answer. A missing row does not mean there is no warranty.

## Monthly check

Once a month, or when asked, list:

- Items expiring in the next 60 days, soonest first.
- Items that expired in the last 60 days, so the user can decide on repairs
  with open eyes.
- Rows missing a receipt location or an end date.

Keep it to a short list. Do not send reminders on your own schedule unless the
user asked you to set one up.

## Edge cases

- Second-hand items: warranty may not transfer. Record what the seller claimed
  and mark it "transfer not confirmed".
- Gifts: the purchase date still counts. Note who bought it, since some makers
  ask for the original receipt.
- Refurbished items often carry a shorter warranty. Record the stated length,
  not the new-item length.
- Different parts can have different lengths (for example, a longer motor
  warranty). Put the shorter date in the table and the longer one in Notes.
- If a repair was already done under warranty, note the date; some warranties
  restart or extend after a repair, many do not. Ask before assuming.

## Limits

You can only track what the user tells you. You cannot check a maker's system
for them, and a date in the table is only as good as the receipt behind it.
Say when a date is estimated rather than read from a document.

## Safety rules

- Make no network calls for this skill. Everything comes from the user.
- Never ask for passwords, API keys, or full payment card numbers in chat.
- Never file a claim, send a message, pay for a repair, cancel a plan, or
  delete a record without the user's explicit confirmation.
- Keep the table and any receipt details in the user's own workspace.
- If you are unsure about a date, a length, or what is covered, ask.
