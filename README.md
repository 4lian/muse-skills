# Muse skills, for everyday life

Ten small skills for Muse, Meta's personal AI agent. Each one teaches your
Muse a single everyday job: tracking warranties, auditing subscriptions,
planning dinners, checking a suspicious email. Nothing fancy, nothing that
needs a developer.

Every skill in this repo is plain text. We read every line before publishing
it, and each one was written to be checked by you too: open the `SKILL.md`,
read it in a minute or two, and you will know exactly what it tells your Muse
to do. There is no hidden code to run.

## How to install

Each skill has a page on [muse.4lou.com](https://muse.4lou.com) with a
copy-paste install prompt. Copy the prompt, paste it into a Muse chat, and
your Muse fetches the skill file from this repo, shows you what it found, and
asks before installing anything. You can also read the `SKILL.md` here first
and decide for yourself.

## The skills

- **warranty-tracker** — Know which warranty covers which device, until when,
  and where the receipt is, before you pay for a repair.
- **subscription-audit** — Turn a pile of email receipts into a keep/cut list
  with the real yearly cost.
- **bill-negotiation** — A calm script for lowering a recurring bill, with a
  target price and answers to the usual pushback.
- **weekly-meal-plan** — Five simple dinners for the week and one grocery
  list to match.
- **what-to-cook-tonight** — One dinner from what is already in your fridge.
- **school-lunch-planner** — A week of school lunches that rotate, respect
  the school's rules, and pack in one Sunday session.
- **home-inventory** — A room-by-room photo inventory of your belongings, so
  an insurance claim starts with evidence, not memory.
- **contract-reader** — A contract explained in plain words: dates, fees,
  renewal terms, and the parts worth a second look.
- **phishing-email-check** — Check a scary "action required" email in about a
  minute and get a clear verdict.
- **debt-payoff-plan** — Your debts turned into a payoff order and a monthly
  plan you can actually follow.

## The rules every skill follows

- **No secrets in chat.** A skill never asks for your password or API key. If
  something needs a login, it goes through Muse's secure sign-in, not a
  message.
- **Nothing happens without your yes.** Skills do not send messages, pay
  bills, cancel subscriptions, or delete files on their own. They prepare the
  work and wait for your explicit confirmation.
- **Your data stays yours.** Notes, lists, and records live in your own Muse
  workspace. A skill only reaches the network when the job truly needs public
  information, and it says exactly what it fetches.
- **Honest limits.** Each skill says what it cannot do. An audit can miss an
  account. A contract summary is not legal advice. A debt plan is not
  financial advice.

## About this repo

Maintained alongside [muse.4lou.com](https://muse.4lou.com), a follow-along
site about using Muse in practice. Questions, corrections, or a skill you
wish existed: robertacaton305@gmail.com.
