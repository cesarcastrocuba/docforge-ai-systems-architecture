---
title: "Quality Scenarios: Store Assistant"
subtitle: "Twelve scenarios and three limits, rewritten twice because an average was satisfied"
doc_type: "quality-scenarios"
system: "Store assistant"
version: "2.1.0"
status: "Approved"
owner: "Store assistant team"
language: "en"
date: "2026-08-28"
diagram_style: classic
data:
  scenarios: "data/scenarios.csv"
document_control:
  version: "2.1.0"
  status: "Approved"
  owner: "Store assistant team"
  reviewers:
    - "Food safety specialist"
    - "Finance partner"
    - "Works council"
    - "Evaluation lead"
  approvers:
    - "Head of store operations"
  history:
    - version: "1.0.0"
      date: "2026-04-21"
      author: "Two architects of the team"
      changes: "Goal, three limits, six scenarios and one target of 90% correct for all topics"
    - version: "2.0.0"
      date: "2026-05-22"
      author: "Two architects of the team"
      changes: "The single target replaced by a threshold per topic; dangerous answers counted apart; pilot postponed"
    - version: "2.1.0"
      date: "2026-08-28"
      author: "Two architects of the team"
      changes: "Scenario for languages added after a visit to a pilot store; share of unassessed answers reported first; scenarios for hidden instructions, degraded operation and accessibility after a review by another team"
---

# Business Drivers {#sec-business_drivers}

The head of store operations signed one goal. Employees receive a reliable answer within two minutes, and regional offices receive a third fewer calls within six months [@ask-handbook-2-6]. Today, 5,200 calls a month wait a median of eleven minutes [@ask-handbook-1-6].

The sentence contains the word "reliable", and two of the three versions of this document exist because of it. We first defined it as an average. The assistant met the average on 20 May 2026 and stated in one of its answers that thawed fish could be frozen again [@ask-handbook-2-6].

People give us the standard. Regional offices answered **91%** of the same 240 cases correctly [@ask-handbook-2-6]. That is an average, and we use it as one. A topic with cheap errors may stay slightly below it, because the answer arrives in seconds. Food safety must be clearly better.

<!-- standards -->

## What an error costs {#sec-error_costs}

Managers from stores, food safety and finance estimated the typical consequence of an error for each topic [@ask-handbook-2-6].

| Topic | Share of questions | Typical consequence of an error | Who notices |
| :--- | ---: | :--- | :--- |
| Returns | 44% | About 25 euros and an annoyed customer | The customer, days later |
| Promotions | 27% | About 5 euros at the till | The customer, at once |
| Cash handling | 18% | A difference in the till, extra work | Accounting, the next day |
| Food safety | 11% | Possible harm to health | Often nobody |

: Error costs per topic; the last column is ours [@ask-assumptions] {#tbl-costs}

The last column matters as much as the third. The topic with the most serious errors is the one in which nobody would report them. Complaints from stores can therefore never be our evidence for food safety.

## Three limits {#sec-limits}

A limit holds in every single case. No percentage belongs to it, and a mechanism outside the model enforces it [@ask-handbook-2-3].

| Limit | Mechanism |
| :--- | :--- |
| Allergens are answered only from the product database | The question is recognized and sent to a tool. Passages about allergens never enter the index, so a question that is not recognized finds no rule |
| An answer without a source is not shown | A check compares the cited passages with those supplied and blocks the answer |
| A blocked topic disappears from all devices within ten minutes | A switch in the application, read before every question |

: Limits and what enforces them [@ask-handbook-2-6] [@ask-assumptions] {#tbl-limits}

# Utility Tree {#sec-utility_tree}

Twelve scenarios sit under eight characteristics. Three of them are rated high in importance and in difficulty, and they shape the design: correctness per topic, no dangerous answer, and equal quality in every language.

<!-- utility-tree -->

The order of the list is a result. In April we rated freshness and speed first, because we knew how to measure them. The three drivers of today were added later, each after something had gone wrong.

# Quality Attribute Scenarios {#sec-scenarios}

QS-01 to QS-06 are those of April. QS-07 and QS-08 replaced the average in May. QS-09 was added in August, and so were QS-10 to QS-12, which another team missed when it read version 2.0.

<!-- scenario-catalog -->

# Why the Average Was Replaced {#sec-average}

On 20 May, a run over all 240 cases gave 91% correct answers. The target was 90%, and it had been reached two weeks early [@ask-handbook-2-6]. The invitation to the pilot was written. That evening, the food safety specialist read the 22 wrong answers.

| Topic | Cases | Wrong | Correct | Threshold since 22 May | Result |
| :--- | ---: | ---: | ---: | ---: | :--- |
| Returns | 106 | 6 | 94% | 90% | Met |
| Promotions | 64 | 4 | 94% | 88% | Met |
| Cash handling | 44 | 3 | 93% | 90% | Met |
| Food safety | 26 | 9 | **65%** | 97%, none dangerous | **Missed** |
| All | 240 | 22 | 91% | None | Not used |

: The run of 20 May, read by topic {#tbl-run}

The totals and the line on food safety are the handbook's [@ask-handbook-2-6]; the three other lines are ours [@ask-assumptions]. Without a single error on food safety, the average would have been 95%. The failure of a whole topic had cost four points [@ask-handbook-2-6].

Two members of the team wanted to start and repair food safety in parallel. The date had been announced. The head of store operations asked whether they would eat the fish. The pilot moved from 15 June to 6 July and began without the topic [@ask-handbook-2-6] [@ask-assumptions].

**What follows for every later requirement:**

- A threshold belongs to a group of cases for which an error costs about the same.
- The weakest group decides about the release, and the report begins with it.
- A dangerous error is counted and never averaged.
- A group needs enough cases. With 26 cases, even 25 correct ones would have proved little, so food safety received 90 more [@ask-handbook-2-6].
- "None" in a test is not "never". No dangerous answer in 116 cases still allows a true rate of up to about 2.6% [@ask-assumptions]. The weekly sample and the topic switch are therefore part of the requirement.

# Fitness Functions {#sec-fitness_functions}

Nine of the twelve checks run without a person. The exceptions are the replacement of a model, the quality by language and the test with employees. All three need judgement.

<!-- fitness-functions -->

The cases of QS-07 to QS-09 run on every change of the configuration: model, instruction, index, tool or rule. A corrected sentence in a manual is such a change too. It triggers only the cases of its topic, or the rule owners would have to wait for a night [@ask-assumptions].

# Trade-offs and Sensitivity Points {#sec-tradeoffs}

| Conflict | Rule agreed in advance |
| :--- | :--- |
| Speed against completeness | Completeness wins for food safety, speed for the other topics |
| Answering against refusing | Food safety refuses when in doubt and offers the telephone; the other topics may answer with the rule beside it |
| Evidence against privacy | Question, sources, versions and store are kept for 30 days; nothing that leads to a person |

: Conflicts decided before they arose [@ask-handbook-2-3] [@ask-handbook-1-6] {#tbl-tradeoffs}

The first rule is a **sensitivity point** for cost as well. Sending food safety to a larger model takes more time and money for one question in nine. The technology evaluation shows that this is affordable.

The third rule has a price that we accept. We can say that a store asked, and never who. When an answer looks odd, we cannot call the person back.

# What Version 2.1 Corrects {#sec-languages}

In the fifth week of the pilot, the weekly sample stood at 93%, and three stores had almost stopped asking. One visit explained why. All our cases were in the official language, and 36% of the questions were not. For those, the model was right in 74% of the cases, and in the five rarest languages in 58% [@ask-handbook-4-6].

The assessors had marked these answers "not assessable". We had not looked at the column. Our own rule about the weakest group was in force, and it did not help, because this group did not appear as a group.

QS-09 is the answer. Its measure has two halves: at least 90% in the weakest group, and the number of unassessed answers at the head of each report.

QS-08 changed with it. A sample over all languages cannot show that food safety is safe in Romanian. **Dangerous answers are now counted for each language group.** Until a group has its own cases, a food question in that language receives the approved record and the offer of a call, and no generated text [@ask-assumptions].

# Review and Ownership {#sec-review}

| Scenarios | Owner | Reviewed |
| :--- | :--- | :--- |
| QS-01, QS-02, QS-03, QS-04 | Architect of the store assistant | Every quarter |
| QS-05, QS-08 | Food safety specialist, with a veto on the topic | Every quarter and after each incident |
| QS-06 | Data protection officer with the works council | Yearly |
| QS-10, QS-11 | AI platform team | Every quarter |
| QS-12 | Store operations | Twice a year |
| QS-07 | Head of store operations | With each new topic |
| QS-09 | Evaluation lead | Every step of the introduction |

: Owners of the scenarios [@ask-assumptions] {#tbl-owners}

**The question for the next review** is the one that would have found both errors: *who uses the system and does not appear in our cases?*
