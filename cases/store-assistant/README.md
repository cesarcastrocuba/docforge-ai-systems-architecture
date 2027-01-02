# A reliable answer in the store

This is the brief the architect of the store assistant works from. Facts marked *(handbook 1.6)* or
similar come from the section of the *AI Systems Architecture Handbook* named in brackets; figures
marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group runs about 220 stores, 180 of its own and 40 from an acquired chain, and has
about 7,200 employees. Its operating rules fill 1,900
pages in four systems *(handbook 1.6)*. In November 2025, the group funded twelve AI uses, among them
an assistant for store employees. That decision, and the introduction in the stores, are told in the
[AI governance examples](https://github.com/cesarcastrocuba/docforge-enterprise-ai-governance). This
case follows the design of the system, from March to September 2026.

## 2. Business context and drivers

- **Waiting.** Regional offices receive 5,200 calls a month with questions about rules, and the median
  wait is eleven minutes *(handbook 1.6)*.
- **A prototype that impressed everybody.** A developer sent all manuals to a large model. It answered
  remarkably well and cost 0.40 euros a question *(handbook 1.6)*. Nobody had measured it.
- **A promise with a date.** The pilot in twelve stores was announced for 15 June 2026 *(date assumed)*.

## 3. Current state

| Area | March 2026 |
| --- | --- |
| Correct answers by telephone | 91% of 240 cases, measured for this project *(handbook 2.6)* |
| Availability of an answer | Office hours of the regional offices *(assumed)* |
| Devices | Six shared handheld devices per store, no personal account *(handbook 1.6)* |
| Allergens | In the product database, and also in several manuals *(second part assumed)* |
| AI platform | Gateway, evaluation service and identity are available *(handbook 1.6)* |

## 4. The problem

*How can a system that is sometimes wrong give answers on which people act within seconds?* The
question is not how to avoid every error. It is which errors are acceptable, who would notice them,
and which part of the system must never leave the decision to a model.

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Answer quickly | Time to a reliable answer | 11 minutes | Two minutes *(handbook 2.6)* |
| Relieve the regional offices | Calls a month | 5,200 | A third fewer within six months *(handbook 2.6)* |
| Be right in every topic | Correct answers per topic | 91% by telephone, all topics | 88% to 97%, by the cost of an error *(handbook 2.6)* |
| Harm nobody | Dangerous answers on food safety | Not known | None in the test, and a weekly sample afterwards *(handbook 2.6; sample assumed)* |
| Stay affordable | Cost of operation | 0.40 euros a question | 60,000 euros a year at 9,000 questions a day *(handbook 4.6)* |

## 6. Scope

**In scope:** returns, promotions, cash handling and food safety; requirements, choice of models and
architecture of the assistant.

**Out of scope:** the preparation of the food safety tables, which the next case tells; training and
introduction in the stores, told in the governance examples; the franchise stores.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Head of store operations | An assistant that stores trust | Signs goal and thresholds (A) |
| Enterprise AI architect | One pattern that others can reuse | Approves models and architecture (A) |
| Architect of the store assistant | A small design that can be explained | Authors the documents (R) |
| Food safety specialist | No dangerous answer | May refuse and block the topic (C, veto) |
| Works council | No record of who asked | Agrees to the traces (C) |
| Rule owners | Time for corrections | Own the content of the manuals (R) |
| Finance partner | A cost that stays within its budget | Checks the calculation (C) |

## 8. Requirements

1. State what "reliable" means so that a test can decide it.
2. Choose the smallest models that are sufficient, with evidence from our own cases.
3. Describe a design in which a wrong answer can be found, traced and stopped.
4. Tell the other teams what they can reuse and what went wrong.

## 9. Constraints

- No personal log of employees *(handbook 1.6)*.
- Models only from the platform's catalogue, processed in the European Union *(handbook 4.6)*.
- First words within three seconds *(handbook 1.6)*.
- Five people and twelve weeks until the pilot *(handbook 1.6)*.

## 10. Assumptions and open questions

The calendar, the results per topic, the details of the design and the drill are illustrative;
`assumptions.yaml` lists them.

## 11. What is asked of the architect

1. A set of **quality scenarios**.
2. A **technology evaluation** of the models.
3. A **software architecture document**.
4. A **presentation** for the teams of the other AI uses.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Quality scenarios | Requirement 1 |
| Technology evaluation | Requirement 2 |
| Architecture document | Requirement 3 |
| Presentation | Requirement 4 |

## Trade-offs accepted

- The pilot began three weeks late and with three topics in place of four *(handbook 2.6)*.
- Two paths to two models cost more care than one. They left room in the budget, and the languages
  needed it five weeks later *(handbook 4.6; care assumed)*.
- Without a personal log, nobody can call back an employee who received a strange answer
  *(handbook 1.6; consequence assumed)*.
- The assistant sometimes refuses when it could have answered. For food safety, that is intended.

## What happened

- **The first average** hid food safety. 91% was reached, and one topic stood at 65%
  *(handbook 2.6)*. The date moved, and the requirement was rewritten.
- **The second average** hid the languages. 93% was reported, and answers in languages that the assessors could not read had not been assessed *(handbook 4.6)*.
- **The third error** was a kindness. A developer corrected facts in the instruction, 31 times, until a
  correct manual and a wrong answer stood side by side *(handbook 1.6)*.
- **What the documents did not see.** Six weeks after the extension, a store reported an odd answer about
  cream cakes. A colleague had asked about grilled chicken on the same device, 35 minutes earlier, and
  the assistant had completed the word "it" with the chicken. About 190 answers had been built on
  somebody else's question. The history now ends after four minutes *(handbook 7.6)*. The context view
  of the architecture document shows *a* store employee. In reality, up to fourteen share a device.
- **Later**, the assistant had grown to twelve topics, and a rebuild of the index then skipped
  1,820 passages and reported success. The architecture document had named a count of source and index as the answer to R-4. Both were counted, and no step compared the two. Now one does *(handbook 21.6)*.

## Provenance

The facts come from Sections 1.6, 2.2 to 2.6, 4.2 to 4.6, 5.3, 6.1, 6.6, 7.1, 7.6 and 21.6 of the *AI
Systems Architecture Handbook*. The results of the pilot agree with the readiness review in the AI
governance examples.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Solutions architecture cases*: [Enterprise knowledge assistant](https://cesarcastrocuba.github.io/docforge-solutions-architecture/site/knowledge-assistant/index.html)
- *Enterprise AI governance cases*: [From 31 proposals to 12 funded uses](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/portfolio-funding/index.html)
- *Enterprise AI governance cases*: [The work around two assistants](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/work-around-assistants/index.html)
- *Data governance cases*: [Ready before the assistant reads, and before the inspector asks](https://cesarcastrocuba.github.io/docforge-data-governance/site/procedures-library/index.html)
- *Data architecture cases*: [Thirty-eight thousand procedures for the store assistant](https://cesarcastrocuba.github.io/docforge-data-architecture/site/procedures-index/index.html)
- *Data engineering cases*: [An index that remembers what was withdrawn](https://cesarcastrocuba.github.io/docforge-data-engineering/site/procedures-index/index.html)

## Documents

- [We corrected the store assistant three times, and a better model was never the whole answer](deck/draft.md)
- [Quality Scenarios: Store Assistant](quality-scenarios/draft.md)
- [Store Assistant Architecture Document](sad/draft.md)
- [Technology Evaluation: Models for the Store Assistant](tech-eval/draft.md)

Source: [AI Systems Architecture Handbook](https://cesarcastrocuba.github.io/handbook-ai-systems-architecture/manuscript/chapters/ch02-framing-the-problem-and-requirements.html), section 1.6, 2.6, 4.6.
