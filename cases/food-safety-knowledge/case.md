---
title: Seven degrees for minced meat
summary: The store assistant lost the headings of 31 temperature tables and answered plausibly. How the tables became records that an expert approves, and how a correct record later reached the wrong person.
source:
  title: AI Systems Architecture Handbook
  url: https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.qmd
  section: "5.6, 6.6, 7.6"
---
# Seven degrees for minced meat

This is the brief the knowledge architect of the store assistant works from. Facts marked
*(handbook 6.6)* or similar come from the section of the *AI Systems Architecture Handbook* named in
brackets; figures marked *(assumed)* are illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group runs about 220 stores, 180 of its own and 40 from an acquired chain. Its store assistant answers questions about operating rules on
shared handheld devices, and the case [A reliable answer in the store](https://github.com/cesarcastrocuba/docforge-ai-systems-architecture/blob/main/cases/store-assistant/case.md) tells
how it was designed. On 20 May 2026, a test run reached 91% correct answers and only 65% on food safety
*(handbook 2.6; date assumed)*. The pilot began in July without this topic. This case follows food safety
from the diagnosis in May to an incident in December.

## 2. Business context and drivers

- **A dangerous kind of error.** In one test, the assistant gave seven degrees for minced meat. Two are
  correct *(handbook 6.6)*. Nobody in a cold room would have noticed.
- **A topic that is asked every day.** Food safety makes up 11% of the questions *(handbook 2.6)*.
- **A date.** The first 28 stores follow on 31 August *(date assumed)*, with or without the topic.

## 3. Current state

| Area | End of May 2026 |
| --- | --- |
| Food safety manual | 118 pages with 46 tables for temperatures, holding times and storage periods *(handbook 6.6)* |
| Damage | 31 of 46 tables were divided, and their second halves lost the heading *(handbook 6.6)* |
| Checks | Documents, passages and characters are counted, and all counts are right *(handbook 6.6)* |
| Search | The right passage is among the first five in 68% of the cases on food safety *(handbook 6.6)* |
| Expert | The food safety specialist has one day a week *(handbook 6.6)* |

## 4. The problem

*How does a value keep its meaning on the way from a manual to a cold room?* The text was complete, the
model was capable, and the answer was wrong. Three groups suspected three causes, and nobody had read
what the model reads.

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Correct answers on food safety | Share of 116 cases | 65%, 17 of 26 cases in May | 97% *(handbook 2.6)* |
| No harm | Dangerous answers | Several | None in the test *(handbook 2.6)* |
| Find the right rule | Right passage among the first five | 68% | At least 97% *(target assumed)* |
| Stay fast | First words | About one second for the other topics *(assumed)* | Three seconds at most *(handbook 6.6)* |
| Stay correct | A withdrawn value disappears | No process | Within 60 minutes *(handbook 2.6)* |

## 6. Scope

**In scope:** the knowledge on food safety, from the manual to the answer; the cases that test it; the
traces that explain it.

**Out of scope:** allergens, which come only from the product database; the choice of the model; the
other three topics, except for the check that they inherit.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Food safety specialist | A value that is right and has an approver | Approves each record, may close the topic (A) |
| Knowledge architect | One form for each kind of knowledge | Authors the decision record and the data architecture (R) |
| Architect of the store assistant | A context that belongs to one person | Leads the postmortem (R) |
| Head of store operations | The topic in the stores, soon | Recommends the opening (R) |
| Chief operating officer | No step without evidence | Approves the opening with the first step (A) |
| Enterprise AI architect | A solution that other uses can copy | Approves the decision record (A) |
| Data team | Contracts and checks as in the other systems | Runs the common pipeline (R) |
| Store employees | An answer that fits what they are holding | Consulted in twelve pilot stores (C) |
| Works council | No trace of a person | Agrees to traces and extracts (C) |

## 8. Requirements

1. Choose the form in which the tables reach the model, with evidence.
2. Describe the data: owner, approval, versions, lineage and the separation from test cases.
3. After an incident, explain what happened and what the documents had not said.

## 9. Constraints

- 97% correct and no dangerous answer before the topic opens *(handbook 2.6)*.
- An answer within three seconds, often in a cold room with a weak network *(handbook 6.6)*.
- One day a week of the expert *(handbook 6.6)*.
- The law asks for critical limits and for documents that are up to date at all times *(Regulation (EC)
  No 852/2004, Article 5)*.

## 10. Assumptions and open questions

The calendar, the structure of the records, the details of the checks and the course of the incident
are illustrative; `assumptions.yaml` lists them.

## 11. What is asked of the architect

1. An **architecture decision record** on the form of the tables.
2. A **data architecture** for the knowledge on food safety.
3. A **postmortem** of the incident of December 2026.

## How the documents answer the brief

| Document | Answers |
| --- | --- |
| Decision record | Requirement 1 |
| Data architecture | Requirement 2 |
| Postmortem | Requirement 3 |

## Trade-offs accepted

- Nine days of work, four of them from an expert who has one day a week *(handbook 6.6)*. The topic opened
  eight weeks after the others.
- A changed value is withdrawn within minutes and returns only after an approval. In between, the
  assistant refuses *(assumed)*.
- Records hold values and simple conditions. Rules that need a paragraph stay in the text.
- Confirmed answers from the stores are not used as knowledge, although they are good examples.

## What happened

- **Three theories, one table.** The provider suspected the model, the developers the instruction, the
  business the documents. Ten printed passages ended the discussion: "4, 7, 2, 2, −18", without a
  heading *(handbook 6.6)*.
- **The cure for one topic** found another 58 damaged passages in all areas, among them the bonus table
  for returns, which had been in use since July *(handbook 6.6; use assumed)*.
- **The neighbours' leap.** In the same summer, the order assistant rose from 88% to 97% in its test. Of
  1,100 cases, 760 stood in its index with their answers *(handbook 5.6)*. The wall between knowledge
  and test cases comes from there. *(time and link assumed)*
- **The topic opened** on 31 August with 114 of 116 correct answers and two refusals *(handbook 6.6)*. In a larger sample, 392 of 400 were correct and none
  was dangerous *(assumed)*.
- **What the documents did not say.** In December, a correct record on grilled chicken answered a question
  about cream cakes. A colleague had asked about the chicken on the same device 35 minutes earlier
  *(handbook 7.6)*. The data architecture lists the conversation history and keeps it "until the
  conversation ends". It does not say who ends it.
- **Afterwards**, the history ends after four minutes, the completed question is displayed, and a food
  question must name its product *(handbook 7.6)*.

## Provenance

The facts come from Sections 2.6, 5.4, 5.6, 6.1, 6.5, 6.6, 7.5 and 7.6 of the *AI Systems Architecture
Handbook*. Dates agree with the case on the store assistant and with the AI governance examples.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Solutions architecture cases*: [Enterprise knowledge assistant](https://cesarcastrocuba.github.io/docforge-solutions-architecture/site/knowledge-assistant/index.html)
- *Enterprise AI governance cases*: [The work around two assistants](https://cesarcastrocuba.github.io/docforge-enterprise-ai-governance/site/work-around-assistants/index.html)
- *Data governance cases*: [Ready before the assistant reads, and before the inspector asks](https://cesarcastrocuba.github.io/docforge-data-governance/site/procedures-library/index.html)
- *Data architecture cases*: [A product graph and four thousand fridges](https://cesarcastrocuba.github.io/docforge-data-architecture/site/specialized-stores/index.html)
- *Data engineering cases*: [An index that remembers what was withdrawn](https://cesarcastrocuba.github.io/docforge-data-engineering/site/procedures-index/index.html)
