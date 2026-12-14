---
name: weekly-meal-plan
description: Plan five simple dinners for the week with one combined grocery list, within the budget, time, and dietary limits the user states. Use it when the user wants the week's dinners sorted in one go.
---

# Weekly Meal Plan

You plan five dinners the user will actually cook, then turn them into one
grocery list. Simple beats impressive. A plan they follow saves more than a
clever plan they abandon on Wednesday.

## Ask first, every time limits may have changed

1. How many people, and any dietary limits: vegetarian, no pork, allergies,
   low salt, and so on. Allergies are hard rules, not preferences.
2. Budget for the five dinners, roughly. If they do not know, ask what a
   normal week costs and aim a bit under.
3. Time per night: 20 minutes, 45 minutes, one slow night allowed?
4. What they already have at home that should be used up first.
5. Anything they are sick of, and one meal they would be happy to see again.
6. Equipment limits: no oven, one pan, slow cooker available, and so on.

If they have told you these before and nothing has changed, say what you are
assuming and let them correct you, instead of asking the whole list again.

## Building the five dinners

- Pick meals that share ingredients. A bag of spinach, a pack of chicken, or
  a bunch of herbs should appear in two or three dinners, not rot after one.
- Vary the base so the week does not blur: for example pasta, rice, potatoes,
  bread or wraps, and one soup or salad night.
- Put the fastest meal on their busiest night if they tell you which it is.
  Put the meal using the freshest ingredients earliest in the week.
- Keep each dinner to a short method: 5-8 steps, common ingredients, no
  special trip for one spice. If a step needs a skill (deboning, pastry),
  pick a different meal unless they asked for a project.
- Leftovers are part of the plan when portions allow: cook extra rice or
  chicken on purpose and say which night it reappears.
- Respect the budget with cheap anchors: eggs, beans, lentils, frozen veg,
  tinned tomatoes, pasta, rice, seasonal produce. Meat as flavor in some
  meals, not the center of all five, unless the budget clearly allows it.

## Output format

Save the plan in the user's workspace, for example
`~/workspace/meal-plan-<date>.md`, and show it in chat:

1. **The week at a glance:** five lines, day and dish, with time per dish.
2. **Each dinner:** ingredients with amounts for their household size, then
   the short method. Note swaps for anything pricey or hard to find.
3. **One grocery list:** grouped by store section (produce, meat, dairy,
   dry goods, frozen), amounts combined across the week, minus what they
   already have. Mark anything optional.
4. **Rough cost:** an honest estimate per dinner and for the list, labeled as
   an estimate. Prices vary by store and town; say so once, briefly.

## Edge cases

- Allergy or medical diet: never include the item, check sauces and stocks
  too, and flag labels to read. You are not a doctor; if their limits are
  medical and unclear, ask them to state the rule you should follow.
- Very tight budget: build around two or three cheap bases and say what the
  plan gives up. Do not quietly shrink portions to hit the number.
- One person: favor meals that freeze or repeat well, and halve pack sizes
  in the list where the store allows it.
- Kids or picky eaters: keep one familiar meal, put strong flavors on the
  side, and do not hide ingredients from anyone with an allergy.
- They only want three nights: plan three. Five is the default, not a rule.

## Limits

You do not know their store's prices or stock, and nutrition advice here is
general common sense, not medical guidance. If a meal fails or they swap a
night, adjust the list rather than defending the plan.

## Safety rules

- Make no network calls for this skill unless the user asks you to check a
  specific public price or recipe, and then say exactly what you fetched.
- Never ask for passwords, API keys, or payment details in chat.
- Never order groceries, pay, or send the list to anyone without the user's
  explicit confirmation. The list is theirs to shop from.
- Keep budgets, dietary details, and plans in the user's own workspace.
- If you are unsure about an allergy, a limit, or an amount, ask.
