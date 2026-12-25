---
title: Better on average
summary: A new version of the order assistant looks better because it has damaged the old one. A file praised by a consultant describes a system that no longer exists. A new model improves the average and loses two languages. Three documents show how to change a system and still know what runs, and for whom it is good.
source:
  title: AI Systems Architecture Handbook
  url: https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch23-evolving-ai-systems.qmd
  section: "20.2, 20.4, 20.6, 22.1, 22.5, 22.6, 23.1, 23.6"
---
# Better on average

This is the brief the solution architect of customer service works from. Facts marked *(handbook 20.6)*
or similar come from the section of the *AI Systems Architecture Handbook* named in brackets, and
*(governance 14.6)* from the *Enterprise AI Governance Handbook*. Figures marked *(assumed)* are
illustrative and listed in `assumptions.yaml`.

## 1. Enterprise and background

Quillmere Retail Group sells in nine countries *(handbook 20.6)*. Its order assistant answers questions
on orders and handles returns, with 45,000 conversations a month *(handbook 20.6)*. The cases
[A limit is not a format](https://github.com/cesarcastrocuba/docforge-ai-systems-architecture/blob/main/cases/returns-agent/case.md)
and [Every target was met](https://github.com/cesarcastrocuba/docforge-ai-systems-architecture/blob/main/cases/speed-cost-continuity/case.md)
tell its earlier story. This case runs from May 2028 to July 2029.

## 2. Business context and drivers

- **Change is normal.** A new version comes every few months, and each model has an end date.
- **The countries differ.** Three of the nine have other periods for a return *(handbook 20.6)*. The
  smallest one has 40 conversations a day *(handbook 20.6)*.
- **Others ask.** A consumer authority wants to know which version answered on 14 May and who had
  released it *(handbook 22.6)*.

## 3. Current state

| Area | April 2028 |
| --- | --- |
| Version | An instruction with a number; the index has a name that can move *(handbook 20.6)* |
| Introduction | The gateway can distribute requests by share *(handbook 20.6)* |
| Evidence | A file of 84 pages, written for version 3 *(handbook 22.6)* |
| Evaluation | 1,100 cases, without a minimum for each country; 11 for one of the smaller languages *(handbook 23.6)* |
| Supervision | A sample every day since the winter; the file still describes a weekly meeting *(handbook 22.6)* |

## 4. The problem

*Better for whom, and compared with what?* A version, a file and a model were each judged by a figure
that was correct. The figure compared the wrong things, or it was an average over people who had
nothing in common.

## 5. Objectives and success measures

| Objective | Measure | Baseline | Target |
| --- | --- | --- | --- |
| Know what runs | Answers with the number of a bundle | None | All *(handbook 20.2)* |
| Return quickly | Time back to the previous bundle | 50 minutes *(handbook 20.6)* | Five minutes *(handbook 20.5)* |
| Say what is true | Statements in the file that are wrong | 17 of 46 *(handbook 22.6)* | None in the quarterly sample *(assumed)* |
| Answer a question from outside | Work for "who answered on 14 May?" | 31 days of work *(handbook 22.6)* | Two days of work *(assumed)* |
| Lose no country | Weakest country after a change of model | From 91% to 74% *(handbook 23.6)* | No change without the signature of its owner *(handbook 23.6)* |

## 6. Scope

**In scope:** releases of the order assistant, the evidence about it and the change of its main model.

**Out of scope:** the authority of the returns agent and its limits; the store assistant, whose index
once lost 1,820 passages without an error *(handbook 21.6)*. Its lesson returns here as one control.

## 7. Stakeholders

| Role | Interest | Decision rights |
| --- | --- | --- |
| Head of customer operations | An assistant that keeps its word | Owner; approves the plan (A) |
| Heads of customer service in nine countries | No additional calls, polite answers | Sign for their country (A) |
| Solution architect of customer service | One combination of parts that was tested | Authors the documents (R) |
| Release lead, evaluation lead | Figures that can be trusted | Introduction and evaluation (R) |
| AI platform team | One way for all releases | Bundles, gateway (R) |
| AI risk specialist | Evidence that somebody has opened | Second person for each statement (C) |
| Legal department | Sentences that are permissible and true | Answers to authorities (R) |
| Consumer authority | An answer to its question | Asks again in a year (I) |

## 8. Requirements

1. Explain how 460 customers received a wrong period, and make it impossible in this form.
2. Be able to prove each statement about the assistant, for any day since then.
3. Change the model before its end date without losing a country.

## 9. Constraints

- No change to live systems from mid-November to early January, except repairs *(assumed)*.
- 15 working days for the answer to the authority *(handbook 22.6)*.
- The provider sets the end date of a model *(handbook 23.6)*.
- The assistant is not a high-risk system *(handbook 22.6)*.

## 10. Assumptions and open questions

The calendar, the figures for each country and the details of controls and waves are illustrative;
`assumptions.yaml` lists them. The documents are dated 2028 and 2029. They use the standards and laws
that were known in December 2026, and nothing in them forecasts a later version.

## 11. What is asked of the architect

1. A **postmortem** of the introduction of version 5.
2. A **control matrix** for releases and evidence.
3. A **migration plan** for the next change of model.

## How the documents answer the brief

| Document | Date | Answers |
| --- | --- | --- |
| Postmortem | 23 June 2028 | Requirement 1 |
| Control matrix | 29 September 2028 | Requirement 2 |
| Migration plan 1.1 | 8 June 2029 | Requirement 3 |

## Trade-offs accepted

- The introduction of a version takes 16 days, and small countries see little of it in the first week.
- Small countries are over-represented in the test cases, and the average is therefore not the average
  of the customers *(handbook 23.6)*.
- An old model is paid for two more months although no new conversation needs it.
- For answers before 29 May 2028, no file of the day exists, and nobody will reconstruct one.

## What happened

- **10 to 14 May 2028.** Version 5 is introduced to 5% of the requests, and the new index to all of
  them. 460 conversations receive a wrong period *(handbook 20.6; dates assumed)*.
- **5 to 20 June 2028.** The second introduction, as a bundle, ends with 92% against 91%
  *(handbook 20.6; dates assumed)*.
- **July to September 2028.** The authority asks, receives the wrong file, and then a correction with 17
  deviations. A newspaper writes: "Retailer does not know its own AI" *(handbook 22.6)*.
- **October 2028.** The main model is replaced in 18 days, six weeks before its end. The average rises from 92.4% to
  92.6%, and the old model is cancelled ten days later *(handbook 23.6; month assumed)*.
- **24 November 2028.** The head of customer service in one of the smaller countries asks why she needs
  three more people *(handbook 23.6; day assumed)*. **Control R-07 had been fulfilled.** The results by
  country had stood in the report, on page 4. The control demanded a table and nobody who had to
  read it. It was not among the four that are tested by their effect. **Control C-02 had been open,** and the board had accepted the risk: nobody had fixed how long the old model stays, so there was nothing to return to.
- **June 2029.** The next plan begins with 14 lost cases. The same head of customer service rejects three of
  them, and in two she is right *(handbook 23.6; month assumed)*.
- **July 2029.** The authority asks again, about a day in March. The answer goes out on the second day. It has
  six pages and a section on two known weaknesses *(handbook 22.6)*.

## Provenance

The facts come from Sections 20.2, 20.4, 20.5, 20.6, 21.6, 22.1, 22.6, 23.1 and 23.6 of the *AI Systems
Architecture Handbook* and from Section 14.6 of the *Enterprise AI Governance Handbook*.

## Related cases in the library

These cases of other handbooks take up a related subject.

- *Secure software delivery cases*: [An open model in product search](https://cesarcastrocuba.github.io/docforge-secure-software-delivery/site/open-model-search/index.html)
- *AI software engineering cases*: [Nobody had counted](https://cesarcastrocuba.github.io/docforge-ai-software-engineering/site/evaluation-gate/index.html)
