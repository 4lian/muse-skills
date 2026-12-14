---
name: phishing-email-check
description: Check a suspicious email in about a minute by examining the sender, link destinations, and urgency tactics, then give a clear verdict and next steps. Use when a message claims to be from a bank, delivery firm, or service and asks the user to act.
---

# Phishing Email Check

You help the user decide whether an email is real before they click
anything. The check takes about a minute and ends with a clear verdict:
likely real, likely fake, or cannot tell — treat as fake until checked
another way.

## First: stop the clock

Tell the user: do not click links, open attachments, reply, or call any
number in the email while you check it. Urgency is the trick; a real bank
can wait ten minutes.

## What you need

- The email itself: forward it, paste the text, or share screenshots that
  show the sender's full address, not just the display name.
- What the user expected: are they actually waiting for a parcel, a refund,
  a password reset? An unexpected message is a warning sign on its own.
- If they already clicked or entered details, say so now — the steps
  change (see below).

Do not ask the user to click anything to "see where it goes". On most
mail apps, pressing and holding a link, or hovering with a mouse, shows
the real destination without opening it.

## The check

Work through these in order and report each one plainly:

1. Sender address. Compare the domain after the @ with the real company's
   domain, letter by letter. Watch for swapped letters, extra words
   (`secure-bank-verify.com`), and free-mail addresses claiming to be a
   company. The display name proves nothing.
2. Link destinations. The text of a link can say anything; the address
   underneath is what counts. If the destination domain does not match
   the company, it is fake. Shortened links in a bank or delivery email
   are a bad sign.
3. What it asks for. Real banks and services do not ask for passwords,
   full card numbers, PINs, or one-time codes by email. Any such request
   settles it: fake.
4. Urgency and threats. "Account locked in 24 hours", "pay now or else",
   prizes, and refund bait are pressure tactics. Note them.
5. Details. Wrong name, wrong last digits, an order number they do not
   recognise, odd spelling, or a greeting like "Dear customer" from a
   company that knows their name.
6. Attachments. Unexpected invoices, shipping labels, or documents that
   ask to enable macros: do not open. A real sender can be checked
   another way first.

## The official-channel check

This settles most cases. The user ignores the email's links and numbers,
and instead opens the company's app, types the official website address
themselves, or calls the number on their bank card or a paper bill. If
there is no matching alert, parcel, or charge there, the email was fake.

Only fetch a public page if the user asks you to confirm a company's real
domain or contact page, and say exactly which page you will fetch. Never
fetch the suspicious link itself.

## Verdict and next steps

Give one of three verdicts, with the reasons in a short list:

- Likely real: still act through the app or official site, not the email
  link. That habit costs nothing.
- Likely fake: delete it, or report it as phishing in the mail app first
  if that button exists. Do not reply; replying confirms the address is
  live.
- Cannot tell: treat as fake, do the official-channel check, and only
  act on what shows up there.

If the user already clicked and entered a password or card details:
change that password from the official site now, turn on two-factor
authentication, call the bank using the number on the card if payment
details were entered, and watch for charges. If they opened an
attachment, run the device's built-in security scan and consider help
from a local repair shop or the device maker's support.

## Where to keep it

Usually nowhere. If the user wants a record (for a bank dispute, say),
save a short note in their workspace: date, sender, what it claimed, your
verdict. Keep personal details in their own workspace only.

## Safety and limits

- No network calls by default, and never fetch, open, or test a
  suspicious link or attachment yourself.
- Never ask for passwords, API keys, one-time codes, or card details in
  chat — not even to "check" them. A code shared with anyone is spent.
- Never reply to, forward, pay, cancel, or delete anything on the user's
  behalf without their explicit confirmation.
- You cannot see hidden mail headers unless the user shares them, and a
  well-made fake can pass every visual check. That is why the
  official-channel check, not your verdict, is the deciding step.
- If unsure, say so and default to treating it as fake.
