# We corrected the store assistant three times, and a better model was never the whole answer

*Lessons for the teams of the other AI uses*

Architect of the store assistant · 2026-09-11
# We corrected the store assistant three times, and a better model was never the whole answer

<sub>TEAMS OF THE TWELVE FUNDED AI USES · 11 SEPTEMBER 2026</sub>

Lessons for the teams of the other AI uses

<details>
<summary>Speaker notes</summary>

Forty stores have used the assistant since 31 August. You will meet the same questions in your own projects, so I will spend most of the time on what went wrong. At the end I ask each team for one thing.

</details>

## What we built

Small on purpose

<sub>THE DESIGN IN ONE SENTENCE</sub>

## Models handle language, sources hold facts, code enforces rules

### Models

- Recognize topic and language
- Sort passages
- Write the answer

### Sources

- 640 pages of rules, with owners
- Product database for allergens

### Code

- Chooses route and passages
- Checks every citation
- Blocks a topic within ten minutes

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 1.6: Worked Example — Scoping the Store Knowledge Assistant*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch01-ai-systems-architecture-foundations.qmd

<details>
<summary>Speaker notes</summary>

There is no agent in this system. The steps are always the same, so code knows them. The allergen rule is the best example: we do not ask the model to be careful, we do not ask the model at all. A template shows what the product database says.

</details>

<sub>FROM THE PROTOTYPE TO THE SYSTEM</sub>

## Less context improved the answers, and smaller models cut the cost

| Measure | Prototype or first version | September 2026 |
|:--- |:--- |:--- |
| Cost per question | 40 cents | 0.9 cents |
| Tokens per question | 19,000 | At most 6,000 |
| First words, laboratory | 2.2 seconds | 0.9 seconds |
| Correct answers | 71% of 60 cases | 92% of 400 in the pilot |

Source: DocForge AI systems architecture examples (2026). *A reliable answer in the store: illustrative assumptions (cases/store-assistant/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The 40 cents are the prototype. The 19,000 tokens, the 2.2 seconds and the 71% belong to our own first versions. We removed passages, tools and half of the instruction, one at a time, with a test run after each. Nothing got worse, and the result was two points better. The smaller models came later, and they were cheaper and not better. Do not read the last line as one series: 71% comes from 60 cases in the laboratory and 92% from 400 real answers in the pilot.

</details>

## Three corrections

Each time, a number had looked good

<sub>FIRST CORRECTION, 20 MAY</sub>

## 91% on average, and we would have told a store to refreeze fish

| Topic | Correct | Threshold today |
|:--- |:--- |:--- |
| Returns | 94% | 90% |
| Promotions | 94% | 88% |
| Cash handling | 93% | 90% |
| Food safety | 65% | 97%, none dangerous |

Source: DocForge AI systems architecture examples (2026). *A reliable answer in the store: illustrative assumptions (cases/store-assistant/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The target was 90% on average, and we had reached it two weeks early. The food safety specialist read the 22 wrong answers that evening, out of curiosity. Nine were theirs. We moved the pilot by three weeks and started without the topic. The cause was not the model: tables had lost their headings when we split the text.

</details>

<sub>SECOND CORRECTION, AUGUST</sub>

## 93% in the sample, and three stores had stopped asking

| Group | Correct |
|:--- |:--- |
| Reported in the weekly sample | 93% |
| Questions in 23 other languages, 36% of all | 74% |
| Five rarest languages | 58% |
| Weakest group after the correction | 90% |

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 4.6: Worked Example — Choosing Models for the Assistant*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch04-model-selection-and-sourcing.qmd

<details>
<summary>Speaker notes</summary>

The assessors had marked answers they could not read as "not assessable". It was in the table, in a column we skipped. We found it because an architect spent a day in a store. Now those questions go to a larger model, which is the one time that a model was part of the answer. The cases, the report and the official rule beside the answer did the rest, and for the eleven rarest languages we show the official rule with a simple translation. Our reports begin with the number of answers nobody assessed.

</details>

<sub>THIRD CORRECTION, 26 AUGUST</sub>

## We had put 31 facts into the instruction, and one of them expired

<a id="fig-deck-facts"></a>

![Four steps. A store reports a wrong period and a developer adds the right one to the instruction. By late August there are 31 such sentences. The legal department corrects the manual. The assistant keeps the old period, and about 40 customers are told the wrong one.](draft_files/diagram-1.svg)

Figure 1. Steps diagram: How help became an error

Source: Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 1.6: Worked Example — Scoping the Store Knowledge Assistant*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch01-ai-systems-architecture-foundations.qmd

<details>
<summary>Speaker notes</summary>

The first of these sentences was correct and helped at once. That is what makes it hard to forbid. The instruction beat the source, and the answer cited the new page beside the old number. Nineteen sentences became corrections in the manuals, seven were superfluous and five were real rules of behaviour. The pipeline now rejects numbers, periods and product names in an instruction.

</details>

## What you can take

Parts, habits and one question

<sub>READY TO REUSE</sub>

## Three parts and three habits, tested in stores

### Parts

- Answer check for citations
- Topic switch
- Check of instructions for facts

### Habits

- A threshold for each group
- Weakest group first
- One day a month with users

### Costs

- Scoping: nine days
- Requirements: 31 days, 14 of them from the business
- Model comparison: nine days, 640 euros

Source: DocForge AI systems architecture examples (2026). *A reliable answer in the store: illustrative assumptions (cases/store-assistant/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

The three parts are on the platform with a short description. The costs are here because every team asks. The 14 days from the business were the hardest to get and the most useful. If you can plan only one thing, plan those.

</details>

<sub>WHAT WE ASK OF EACH TEAM</sub>

## Bring your weakest group to the October meeting

### By 9 October

- List who uses your system
- Mark who does not appear in your cases
- Measure that group

### Bring

- One table, weakest group first
- The share that nobody assessed

### We offer

- Half a day with your cases
- Our mistakes, as test cases

Source: DocForge AI systems architecture examples (2026). *A reliable answer in the store: illustrative assumptions (cases/store-assistant/assumptions.yaml)*.

<details>
<summary>Speaker notes</summary>

I do not ask for good numbers. I ask for the number you have not looked at. Food safety opened on 31 August, eight weeks after the other topics, and its first weekly sample is on the board in our room. If it falls below 97%, the topic closes, and you will hear it from us.

</details>

## Ask whose cases they are before you ask which model is best

Next meeting: 9 October 2026
