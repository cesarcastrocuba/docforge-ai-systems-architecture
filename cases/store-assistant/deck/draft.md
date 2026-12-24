---
title: "We corrected the store assistant three times, and never the model"
subtitle: "Lessons for the teams of the other AI uses"
author: "Architect of the store assistant"
doc_type: "presentation"
language: "en"
template: "modern"
date: "2026-09-11"
topic: "AI systems architecture"
variants: [full, condensed]
---

<!-- layout: title -->
Kicker: Teams of the twelve funded AI uses · 11 September 2026
# We corrected the store assistant three times, and never the model
Lessons for the teams of the other AI uses

Note:
Forty stores use the assistant since 31 August. You will meet the same questions in your own projects, so I will spend most of the time on what went wrong. At the end I ask each team for one thing.

---

<!-- layout: section -->
# What we built
Small on purpose

---

<!-- layout: cards -->
Kicker: The design in one sentence
# Models handle language, sources hold facts, code enforces rules

## Models
- Recognize topic and language
- Sort passages
- Write the answer

## Sources
- 640 pages of rules, with owners
- Product database for allergens

## Code
- Chooses route and passages
- Checks every citation
- Blocks a topic within ten minutes

Source: [@ask-handbook-1-6]

Note:
There is no agent in this system. The steps are always the same, so code knows them. The allergen rule is the best example: we do not ask the model to be careful, we do not ask the model at all. A template shows what the product database says.

---

<!-- layout: comparison -->
Kicker: From the prototype to the system
# Less context and a smaller model gave better answers for less money

| Measure | Prototype or first version | September 2026 |
| :--- | :--- | :--- |
| Cost per question | 40 cents | 0.9 cents {.highlight} |
| Tokens per question | 19,000 | At most 6,000 |
| First words | 2.2 seconds | 0.9 seconds |
| Correct answers | 71%, first version | 92%, all languages |

Source: [@ask-assumptions]

Note:
The 40 cents are the prototype. The 19,000 tokens, the 2.2 seconds and the 71% belong to our own first versions. We removed passages, tools and half of the instruction, one at a time, with a test run after each. Nothing got worse, and the result was two points better.

---

<!-- layout: section -->
# Three corrections
Each time, a number had looked good

---

<!-- layout: comparison -->
Kicker: First correction, 20 May
# 91% on average, and we would have told a store to refreeze fish

| Topic | Correct | Threshold today |
| :--- | :--- | :--- |
| Returns | 94% | 90% |
| Promotions | 94% | 88% |
| Cash handling | 93% | 90% |
| Food safety | 65% {.highlight} | 97%, none dangerous |

Source: [@ask-assumptions]

Note:
The target was 90% on average, and we had reached it two weeks early. The food safety specialist read the 22 wrong answers that evening, out of curiosity. Nine were theirs. We moved the pilot by three weeks and started without the topic. The cause was no model either: tables had lost their headings when we split the text.

---

<!-- layout: comparison -->
Kicker: Second correction, August
# 93% in the sample, and three stores had stopped asking

| Group | Correct |
| :--- | :--- |
| Reported in the weekly sample | 93% |
| Questions in 23 other languages, 36% of all | 74% {.highlight} |
| Five rarest languages | 58% |
| Weakest group after the correction | 90% |

Source: [@ask-handbook-4-6]

Note:
The assessors had marked answers they could not read as "not assessable". It was in the table, in a column we skipped. We found it because an architect spent a day in a store. Now those questions go to a larger model, and for the eleven rarest languages we show the official rule with a simple translation. Our reports begin with the number of answers nobody assessed.

---

<!-- layout: content -->
Kicker: Third correction, 26 August
# We had put 31 facts into the instruction, and one of them expired

```diagram
type: steps
id: fig-deck-facts
title: "How help became an error"
alt: "Four steps. A store reports a wrong period and a developer adds the right one to the instruction. By late August there are 31 such sentences. The legal department corrects the manual. The assistant keeps the old period, and about 40 customers are told the wrong one."
items:
  - {label: "Help", text: "A fact goes into the instruction"}
  - {label: "Habit", text: "31 facts by late August"}
  - {label: "Change", text: "The manual is corrected"}
  - {label: "Harm", text: "40 customers, wrong period"}
```

Source: [@ask-handbook-1-6]

Note:
The first of these sentences was correct and helped a store within an hour. That is what makes it hard to forbid. The instruction beat the source, and the answer cited the new page beside the old number. Nineteen sentences became corrections in the manuals, seven were superfluous and five were real rules of behaviour. The pipeline now rejects numbers, periods and product names in an instruction.

---

<!-- layout: section -->
# What you can take
Parts, habits and one question

---

<!-- layout: cards -->
Kicker: Ready to reuse
# Three parts and three habits, tested in stores

## Parts
- Answer check for citations
- Topic switch
- Check of instructions for facts

## Habits
- A threshold for each group
- Weakest group first
- One day a month with users

## Costs
- Scoping: nine days
- Requirements: 31 days, 14 of them from the business
- Model comparison: nine days, 640 euros

Source: [@ask-assumptions]

Note:
The three parts are on the platform with a short description. The costs are here because every team asks. The 14 days from the business were the hardest to get and the most useful. If you can plan only one thing, plan those.

---

<!-- layout: cards -->
Kicker: What we ask of each team
# Bring your weakest group to the October meeting

## By 9 October
- List who uses your system
- Mark who does not appear in your cases
- Measure that group

## Bring
- One table, weakest group first
- The share that nobody assessed

## We offer
- Half a day with your cases
- Our mistakes, as test cases

Source: [@ask-assumptions]

Note:
I do not ask for good numbers. I ask for the number you have not looked at. Food safety opened on 31 August, eight weeks after the other topics, and its first weekly sample is on the board in our room. If it falls below 97%, the topic closes, and you will hear it from us.

---

<!-- layout: closing -->
# Ask whose cases they are before you ask which model is best
Next meeting: 9 October 2026
