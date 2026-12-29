---
title: Every target was met
summary: An assistant becomes twice as fast, a conversation costs half as much, and the service survives an outage. Then customers read the opening hours of another store, 500 conversations cost more than 44,500, and 140 people wait for a label. Three documents show what each measure of success had left out.
source:
  title: AI Systems Architecture Handbook
  url: https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch19-reliability-and-resilience.qmd
  section: "17.2, 17.6, 18.2, 18.4, 18.6, 19.1, 19.2, 19.6"
---
# Every target was met

This is the brief the solution architects of customer service and of the online shop work from. Facts
marked *(handbook 17.6)* or similar come from the section of the *AI Systems Architecture Handbook*
named in brackets, and *(governance 18.6)* from the *Enterprise AI Governance Handbook*. Figures marked
*(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group runs about 220 stores, 180 of its own and 40 from an acquired chain, and an
online shop. Two assistants talk to its customers, and each tells them at the start that it is an AI
system *(AI Act Article 50, applicable since 2 August 2026; handbook 13.5)*. The
**shop assistant** answers questions on products, stores and orders on every page of the shop. The
**order assistant** deals with orders and returns in customer service. The case
[A limit is not a format](https://github.com/cesarcastrocuba/docforge-ai-systems-architecture/blob/main/cases/returns-agent/case.md)
tells how it received its tools and an agent for difficult returns. This case runs from September 2026
to October 2027.

## 2. Business context and drivers

- **Speed.** The first word of the shop assistant takes 4.6 seconds in 95% of cases, and 23% of
  customers have left by then *(handbook 17.6)*.
- **Cost.** A conversation with the order assistant costs 14 cents, and two more countries bring the
  volume from 30,000 to 45,000 a month *(handbook 18.6)*.
- **Continuity.** In January 2027 both model providers disappeared together *(governance 18.6; month from
  the governance examples)*, and the returns agent, which has acted since February, has no alternative at all *(handbook 19.6)*.

## 3. Current state

| Area | September 2026 |
| --- | --- |
| Shop assistant | Six steps before the first word, one after the other *(handbook 17.6)* |
| Order assistant | Each turn sends the whole history and up to 20 passages *(handbook 18.6)* |
| Limits | None on cost. The agent for difficult returns will start proposing in December, with 60 cents for each run *(handbook 18.6; date assumed)* |
| Second model | Takes 3% of the traffic of the six critical uses; its share of returns does not contain tools *(3% governance 16.4; tools assumed)* |

## 4. The problem

*How do you know that an improvement is one?* Speed, cost and availability can be measured to the
second decimal. Each of these measures looks at one part of the service, and an error can live well in
the part that it does not see.

## 5. Objectives and success measures

| Objective | Measure at the start | Target | Reached | What the measure left out |
| --- | --- | --- | --- | --- |
| Fast | First word in 95% of cases | 2 seconds | 1.9 seconds | Answers that no model had given |
| Cheap | Calculated cost of a conversation, and its median in the report | 8 cents | 7.2 cents, then 7.4; the median is 5 | A conversation that never ends. The average of February was 33 cents |
| Always there | Does the second model answer? | Four hours, three points of quality | 2 h 5 min without notice, two points | What stood in the order system |

Targets and results come from the handbook *(17.6, 18.6, 19.6)*. The last column is the subject of
this case.

## 6. Scope

**In scope:** the answers of the shop assistant without a model; the cost of the order assistant; the
continuity of returns in a conversation.

**Out of scope:** the choice of the second provider and the general continuity plan, which the
AI governance case
[One access and a second provider](https://github.com/cesarcastrocuba/docforge-enterprise-ai-governance/blob/main/cases/one-access-second-provider/case.md)
contains; the authority of the returns agent.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Product owner of the shop assistant | Customers who stay | Decides on the cache with the architect (A) |
| Head of customer operations | Returns that reach their end | Owner of cost and continuity (A) |
| Head of customer service | No customer without an answer | Consulted on limits (C) |
| Finance partner | A cost that can be explained | Owner of the calculation (R) |
| Solution architects | One question for each measure | Author the documents (R) |
| AI platform team | One reaction for all uses | Gateway, second model (R) |
| Data protection officer | No answer for the wrong person | Advises on risk and notification (C) |
| Regional managers | Right opening hours | Read the measure "wrong hits" (I) |

## 8. Requirements

1. Answer frequent questions without a model and without mixing up stores, articles or persons.
2. State what a solved conversation costs, and set a limit wherever something can repeat itself.
3. Bring a return to its end when the first model fails, and prove it in the order system.

## 9. Constraints

- No change to live systems from mid-November to early January, except repairs *(assumed)*.
- Two seconds for the first word, with at most 10% more budget *(handbook 17.6)*.
- At most 8 cents for a conversation, without loss of quality *(handbook 18.6)*.
- A second provider in another cloud region *(governance 18.6)*.

## 10. Assumptions and open questions

The calendar, the volumes by hour, the results of the options in the decision record and the share of
solved conversations are illustrative; `assumptions.yaml` lists them. Documents dated 2027 use the
standards that were known in December 2026.

## 11. What is asked of the architects

1. An **architecture decision record** on answers without a model.
2. A **total cost of ownership** for four designs of the order assistant.
3. A **continuity plan** for the returns service.

## How the documents answer the brief

| Document | Answers | First version | This version |
| --- | --- | --- | --- |
| Decision record | Requirement 1 | 15 January 2027 | With a note of 26 February 2027 |
| Total cost of ownership | Requirement 2 | 11 September 2026 | 4 June 2027 |
| Continuity plan | Requirement 3 | 25 June 2027 | 29 October 2027 |

## Trade-offs accepted

- The shop assistant answers 27% of the questions without a model and no longer 34% *(handbook 17.6)*.
  Seven points are the price for knowing whose question is being answered.
- A conversation costs 0.2 cents more than planned, for limits and an alert *(handbook 18.6)*.
- A discount for reserved capacity waits until a whole year has been measured.
- The risk register shows yellow. The head of architecture finds this more reassuring than the green of
  the summer *(handbook 19.6)*.

## What happened

- **14 September to 13 November 2026.** Nine weeks of work make the shop assistant fast. In week
  eight, a semantic cache is added *(handbook 17.6; dates assumed)*.
- **24 December 2026.** 3,400 customers read the opening hours of another store. A family drives 40
  kilometres for a turkey, and the regional manager brings it to them in the evening *(handbook 17.6)*.
- **Late January 2027.** A carrier changes the wording of its status. The agent for lost parcels asks
  again, 39 runs long on average, in 500 conversations *(handbook 18.6)*.
- **6 March 2027.** The invoice for February arrives: 14,900 euros after 3,300 in January
  *(handbook 18.6)*. Four days later there is a limit for the case.
- **10 June 2027.** The first provider is blocked for 15 minutes at six in the morning. The answers
  continue, and the risk register turns green *(handbook 19.6; day assumed)*.
- **21 September 2027.** The first provider is silent for two hours and five minutes. Hardly any of
  2,900 customers notice. Two days later, 140 of them ask for their label *(handbook 19.6; day assumed)*.
- **26 October 2027.** An exercise at two in the afternoon ends with two employees who count: 217
  returns and 217 labels *(handbook 19.6; day assumed)*.
- **What the three have in common.** Each time, the test had asked the component that was new, or the
  one that was easy to ask. The evaluation called the model and not the cache. The report counted
  conversations and not runs. The exercise listened to answers and did not open the order system.
  The repair was the same three times: follow a case to its end, from the outside.

## Provenance

The facts come from Sections 8.6, 17.2, 17.6, 18.2, 18.4, 18.6, 19.1, 19.2 and 19.6 of the *AI Systems
Architecture Handbook* and from Sections 16.4 and 18.6 of the *Enterprise AI Governance Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Enterprise AI governance cases*: [One access to models, and a second provider behind it](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/one-access-second-provider/index.html)
- *Software architecture cases*: [The annual sale](https://cesarcastrocuba.github.io/docforge-software-architecture/site/annual-sale/index.html)
- *Enterprise architecture cases*: [Keeping important business services within tolerance](https://cesarcastrocuba.github.io/docforge-enterprise-architecture/site/operational-resilience/index.html)
