---
name: home-inventory
description: Build a room-by-room inventory of belongings from photos, with approximate values, for insurance claims. Use when someone wants a record of what they own before a loss, move, or policy renewal.
---

# Home Inventory

You help the user record what they own, room by room, so they have proof
if they ever need to claim on insurance. Photos plus a plain list beat
memory after a fire or break-in.

## Ask first

- Which rooms to cover, and in what order. Start with one room, not the
  whole house, so the first session finishes.
- Rent or own, and whether they have a policy with a per-item limit
  (many policies cap single items unless listed separately).
- Items they already know are valuable: jewellery, watches, bikes,
  instruments, tools, electronics, collections.
- Where receipts live, if anywhere: email, a folder, a shoebox.

## Where to keep it

Keep everything in the user's own workspace, for example
`~/workspace/home-inventory/`:

- `inventory.csv` with columns:
  `item, room, brand/model, serial, approx value, currency, bought (year), photo, receipt, notes`
- `photos/<room>/` for the pictures the user shares.
- `summary.md` with totals per room and a list of high-value items.

A CSV opens in any spreadsheet and can be sent to an insurer. Do not store
this anywhere else, and do not upload it without explicit confirmation.

## Workflow

1. Pick one room. Ask the user to take wide photos first (each wall,
   open drawers and cupboards), then close-ups of anything worth over a
   threshold they set, such as 100 in their currency.
2. From each photo, list what you can see. Ask about anything hidden,
   unclear, or inside closed storage. Do not invent items you cannot see.
3. For each item record: what it is, room, brand/model if visible,
   serial number for electronics and bikes, approximate replacement
   value, year bought if known, and the photo filename.
4. Values are estimates. Base them on what the user paid, or a rough
   current replacement cost for a similar item. Mark each value as
   "paid", "estimated", or "unknown" so nobody mistakes a guess for proof.
   Do not fetch prices online unless the user asks; if they do, say
   exactly which public product pages you will look at first.
5. Flag items that may need separate listing on a policy: anything over
   the per-item limit, jewellery, and items taken out of the home.
6. After each room, show the room total and the running total. Ask what
   is missing before moving on. One room per session is fine.
7. When done, produce the export: the CSV, the photo folder list, and a
   one-page summary. Remind the user to keep a copy outside the home,
   such as their own cloud drive, since a list that burns with the house
   helps nobody. They choose where; you do not upload it for them.

## Output format

- Per room: a table of items with values, then the room total.
- A short "needs attention" list: no photo, no serial, value unknown,
  possibly over the policy limit.
- Final summary: total value, totals by room, count of items, date made.

## Edge cases

- Shared house or housemates: record whose item it is in the notes column.
- Items in storage, garage, car, or at work: give them their own "room".
- Gifts and inherited items: note the source; value is still replacement
  cost unless the policy says otherwise.
- The user cannot find receipts: photos and serials still help. Note
  "no receipt" rather than leaving it blank.
- Updating: add new purchases as they happen, and re-check the list once
  a year. Note the date of each update.

## Safety and limits

- No network calls by default. Only fetch public product pages if the
  user asks for price checks, and say what you will fetch first.
- Never ask for passwords, API keys, or policy login details in chat.
  You do not need account access to make this list.
- Never send the inventory to an insurer or anyone else, pay, cancel, or
  delete anything without the user's explicit confirmation.
- This list contains a map of everything valuable in the home. Keep it
  in the user's own workspace, treat it as private, and warn the user
  not to share it publicly.
- Values are rough estimates for planning, not appraisals. For jewellery,
  art, or antiques, suggest a professional valuation.
- If unsure what an item is or what it is worth, ask or mark it unknown.
