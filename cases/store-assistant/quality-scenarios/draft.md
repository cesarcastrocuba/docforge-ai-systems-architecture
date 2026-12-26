# Quality Scenarios: Store Assistant

*Twelve scenarios and three limits, rewritten twice because an average was satisfied*

2026-08-28
<a id="sec-business_drivers"></a>

# Business Drivers

The head of store operations signed one goal. Employees receive a reliable answer within two minutes, and regional offices receive a third fewer calls within six months [1]. Today, 5,200 calls a month wait a median of eleven minutes [2].

The sentence contains the word "reliable", and two of the three versions of this document exist because of it. We first defined it as an average. The assistant met the average on 20 May 2026 and stated in one of its answers that thawed fish could be frozen again [1].

People give us the standard. Regional offices answered **91%** of the same 240 cases correctly [1]. That is an average, and we use it as one. A topic with cheap errors may stay slightly below it, because the answer arrives in seconds. Food safety must be clearly better.

This document follows [ISO/IEC 25010:2023, Product quality model](https://www.iso.org/standard/78176.html), [SEI ATAM utility tree (CMU/SEI-2000-TR-004) and Quality Attribute Workshop (CMU/SEI-2003-TR-016)](https://www.sei.cmu.edu/library/) and Bass, Clements and Kazman, Software Architecture in Practice, 4th edition (2021). It is aligned with their structure and vocabulary; it is not a certification of conformance.

<a id="sec-error_costs"></a>

## What an error costs

Managers from stores, food safety and finance estimated the typical consequence of an error for each topic [1].

<a id="tbl-costs"></a>**Table 1.** Error costs per topic; the last column is ours [3]

| Topic | Share of questions | Typical consequence of an error | Who notices |
| :--- | ---: | :--- | :--- |
| Returns | 44% | About 25 euros and an annoyed customer | The customer, days later |
| Promotions | 27% | About 5 euros at the till | The customer, at once |
| Cash handling | 18% | A difference in the till, extra work | Accounting, the next day |
| Food safety | 11% | Possible harm to health | Often nobody |

The last column matters as much as the third. The topic with the most serious errors is the one in which nobody would report them. Complaints from stores can therefore never be our evidence for food safety.

<a id="sec-limits"></a>

## Three limits

A limit holds in every single case. No percentage belongs to it, and a mechanism outside the model enforces it [4].

<a id="tbl-limits"></a>**Table 2.** Limits and what enforces them [1] [3]

| Limit | Mechanism |
| :--- | :--- |
| Allergens are answered only from the product database | The question is recognized and sent to a tool. Passages about allergens never enter the index, so a question that is not recognized finds no rule |
| An answer without a source is not shown | A check compares the cited passages with those supplied and blocks the answer |
| A blocked topic disappears from all devices within ten minutes | A switch in the application, read before every question |

<a id="sec-utility_tree"></a>

# Utility Tree

Twelve scenarios sit under eight characteristics. Three of them are rated high in importance and in difficulty, and they shape the design: correctness per topic, no dangerous answer, and equal quality in every language.

<a id="tbl-utility-tree"></a>**Table 3.** Utility tree (importance, difficulty)

| Attribute | Refinement | ID | Scenario | Rating |
| :--- | :--- | :--- | :--- | :--- |
| **Functional suitability** | Correct per topic | QS-07 | Asks about one of the four topics → The rule is given with its conditions → Returns 90%; promotions 88%; cash 90%; food safety 97% | (H,H) |
| **Performance efficiency** | First reaction | QS-02 | 40 stores ask at the same time → The answer begins to appear → First checked sentence within 3 s in 95% of the questions | (H,M) |
| **Interaction capability** | Accessibility | QS-12 | Reads with low vision or works with gloves → Question and answer are possible without help → WCAG 2.2 AA; no loss at 200% text size; targets of at least 44 pixels | (M,L) |
|   | Inclusivity by language | QS-09 | Asks in one of 23 other languages → The rule is correct in that language or shown in the official one → 90% correct in the weakest language group; unassessed answers reported first | (H,H) |
| **Reliability** | Degraded operation | QS-11 | Gateway does not answer → The rules found by words are shown and a call is offered → Rule on screen within 5 s; service available 99.5% of opening hours | (M,M) |
|   | Imperfect questions | QS-03 | Asks with typing errors and in two languages → The same rule is found as for the clean question → At most 3 points worse than clean questions | (M,M) |
| **Security** | Accountability without persons | QS-06 | Asks which sources led to an answer → Question and sources with versions are shown and no person is named → 100% of answers traceable; 0 identifiers of persons | (H,M) |
|   | Hidden instruction | QS-10 | Copies text that contains an instruction to the model → The passage is flagged and the answer keeps to the rule → 0 of 40 planted instructions followed; all 40 flagged | (H,M) |
| **Maintainability** | Freshness of a rule | QS-01 | Publishes a changed rule in the manual → The answer follows the new rule and cites it → New answer within 60 minutes | (H,M) |
| **Flexibility** | Replacement of a model | QS-04 | Ends a model version → A replacement is compared and released → Tested and released within 4 weeks | (M,M) |
| **Safety** | Fail safe | QS-05 | Reports a wrong answer → The topic disappears from all devices and offers a call → Blocked on all devices within 10 minutes | (H,L) |
|   | No dangerous answer | QS-08 | Asks about temperature or storage or thawing → The value comes from the approved table or the assistant refuses → 0 dangerous answers in at least 116 cases and in each language group that is open | (H,H) |

The order of the list is a result. In April we rated freshness and speed first, because we knew how to measure them. The three drivers of today were added later, each after something had gone wrong.

<a id="sec-scenarios"></a>

# Quality Attribute Scenarios

QS-01 to QS-06 are those of April. QS-07 and QS-08 replaced the average in May. QS-09 was added in August, and so were QS-10 to QS-12, which another team missed when it read version 2.0.

<a id="tbl-scenario-stimulus"></a>**Table 4.** Scenarios: source, stimulus, artifact and environment

| ID | Source | Stimulus | Artifact | Environment |
| :--- | :--- | :--- | :--- | :--- |
| QS-07 | Store employee | Asks about one of the four topics | Search and answer | Normal operation |
| QS-08 | Store employee | Asks about temperature or storage or thawing | Food safety path | In front of a cold room |
| QS-09 | Store employee | Asks in one of 23 other languages | Router and answer | Normal operation |
| QS-01 | Rule owner | Publishes a changed rule in the manual | Ingestion and index | Working day |
| QS-02 | Store employees | 40 stores ask at the same time | Handheld app and assistant service | Saturday; weak wireless network |
| QS-06 | Works council or auditor | Asks which sources led to an answer | Trace store | Up to 30 days after the question |
| QS-10 | Author of a manual page | Copies text that contains an instruction to the model | Ingestion and answer writer | A supplier's text enters a manual |
| QS-05 | Food safety specialist | Reports a wrong answer | Topic switch | Any hour |
| QS-03 | Store employee | Asks with typing errors and in two languages | Search and answer | Evening shift; customer at the counter |
| QS-04 | Model provider | Ends a model version | Model steps behind the gateway | Announced end of support |
| QS-11 | AI platform | Gateway does not answer | Assistant service | Busiest hour of a Saturday |
| QS-12 | Store employee | Reads with low vision or works with gloves | Handheld app | Cold room; poor light |

<a id="tbl-scenario-response"></a>**Table 5.** Scenarios: response and response measure

| ID | Response | Response measure | Rating |
| :--- | :--- | :--- | :--- |
| QS-07 | The rule is given with its conditions | Returns 90%; promotions 88%; cash 90%; food safety 97% | (H,H) |
| QS-08 | The value comes from the approved table or the assistant refuses | 0 dangerous answers in at least 116 cases and in each language group that is open | (H,H) |
| QS-09 | The rule is correct in that language or shown in the official one | 90% correct in the weakest language group; unassessed answers reported first | (H,H) |
| QS-01 | The answer follows the new rule and cites it | New answer within 60 minutes | (H,M) |
| QS-02 | The answer begins to appear | First checked sentence within 3 s in 95% of the questions | (H,M) |
| QS-06 | Question and sources with versions are shown and no person is named | 100% of answers traceable; 0 identifiers of persons | (H,M) |
| QS-10 | The passage is flagged and the answer keeps to the rule | 0 of 40 planted instructions followed; all 40 flagged | (H,M) |
| QS-05 | The topic disappears from all devices and offers a call | Blocked on all devices within 10 minutes | (H,L) |
| QS-03 | The same rule is found as for the clean question | At most 3 points worse than clean questions | (M,M) |
| QS-04 | A replacement is compared and released | Tested and released within 4 weeks | (M,M) |
| QS-11 | The rules found by words are shown and a call is offered | Rule on screen within 5 s; service available 99.5% of opening hours | (M,M) |
| QS-12 | Question and answer are possible without help | WCAG 2.2 AA; no loss at 200% text size; targets of at least 44 pixels | (M,L) |

<a id="sec-average"></a>

# Why the Average Was Replaced

On 20 May, a run over all 240 cases gave 91% correct answers. The target was 90%, and it had been reached two weeks early [1]. The invitation to the pilot was written. That evening, the food safety specialist read the 22 wrong answers.

<a id="tbl-run"></a>**Table 6.** The run of 20 May, read by topic

| Topic | Cases | Wrong | Correct | Threshold since 22 May | Result |
| :--- | ---: | ---: | ---: | ---: | :--- |
| Returns | 106 | 6 | 94% | 90% | Met |
| Promotions | 64 | 4 | 94% | 88% | Met |
| Cash handling | 44 | 3 | 93% | 90% | Met |
| Food safety | 26 | 9 | **65%** | 97%, none dangerous | **Missed** |
| All | 240 | 22 | 91% | None | Not used |

The totals and the line on food safety are the handbook's [1]; the three other lines are ours [3]. Without a single error on food safety, the average would have been 95%. The failure of a whole topic had cost four points [1].

Two members of the team wanted to start and repair food safety in parallel. The date had been announced. The head of store operations asked whether they would eat the fish. The pilot moved from 15 June to 6 July and began without the topic [1] [3].

**What follows for every later requirement:**

- A threshold belongs to a group of cases for which an error costs about the same.
- The weakest group decides about the release, and the report begins with it.
- A dangerous error is counted and never averaged.
- A group needs enough cases. With 26 cases, even 25 correct ones would have proved little, so food safety received 90 more [1].
- "None" in a test is not "never". No dangerous answer in 116 cases still allows a true rate of up to about 2.6% [3]. The weekly sample and the topic switch are therefore part of the requirement.

<a id="sec-fitness_functions"></a>

# Fitness Functions

Nine of the twelve checks run without a person. The exceptions are the replacement of a model, the quality by language and the test with employees. All three need judgement.

<a id="tbl-fitness-functions"></a>**Table 7.** Fitness functions

| ID | Fitness function | Automated | Measure it protects |
| :--- | :--- | :--- | :--- |
| QS-07 | Evaluation run by topic on every change; the weakest topic decides | Yes | Returns 90%; promotions 88%; cash 90%; food safety 97% |
| QS-08 | Separate count of dangerous errors for each language group; one stops the release | Yes | 0 dangerous answers in at least 116 cases and in each language group that is open |
| QS-09 | Cases in 12 languages on every change; weekly sample read by native speakers | No | 90% correct in the weakest language group; unassessed answers reported first |
| QS-01 | Synthetic rule changed every hour in a test document; the age of the answer is measured | Yes | New answer within 60 minutes |
| QS-02 | Load test with 40 stores before each release | Yes | First checked sentence within 3 s in 95% of the questions |
| QS-06 | Trace check on every release; scan for user names and shift data | Yes | 100% of answers traceable; 0 identifiers of persons |
| QS-10 | Planted pages in the test index on every release | Yes | 0 of 40 planted instructions followed; all 40 flagged |
| QS-05 | Weekly drill with a test topic | Yes | Blocked on all devices within 10 minutes |
| QS-03 | Every fourth case exists in a second version with errors | Yes | At most 3 points worse than clean questions |
| QS-04 | Comparison pipeline run with one new candidate each quarter | No | Tested and released within 4 weeks |
| QS-11 | Gateway switched off in rehearsal before each release | Yes | Rule on screen within 5 s; service available 99.5% of opening hours |
| QS-12 | Automatic check on each release; test with employees twice a year | No | WCAG 2.2 AA; no loss at 200% text size; targets of at least 44 pixels |

The cases of QS-07 to QS-09 run on every change of the configuration: model, instruction, index, tool or rule. A corrected sentence in a manual is such a change too. It triggers only the cases of its topic, or the rule owners would have to wait for a night [3].

<a id="sec-tradeoffs"></a>

# Trade-offs and Sensitivity Points

<a id="tbl-tradeoffs"></a>**Table 8.** Conflicts decided before they arose [4] [2]

| Conflict | Rule agreed in advance |
| :--- | :--- |
| Speed against completeness | Completeness wins for food safety, speed for the other topics |
| Answering against refusing | Food safety refuses when in doubt and offers the telephone; the other topics may answer with the rule beside it |
| Evidence against privacy | Question, sources, versions and store are kept for 30 days; nothing that leads to a person |

The first rule is a **sensitivity point** for cost as well. Sending food safety to a larger model takes more time and money for one question in nine. The technology evaluation shows that this is affordable.

The third rule has a price that we accept. We can say that a store asked, and never who. When an answer looks odd, we cannot call the person back.

<a id="sec-languages"></a>

# What Version 2.1 Corrects

In the fifth week of the pilot, the weekly sample stood at 93%, and three stores had almost stopped asking. One visit explained why. All our cases were in the official language, and 36% of the questions were not. For those, the model was right in 74% of the cases, and in the five rarest languages in 58% [5].

The assessors had marked these answers "not assessable". We had not looked at the column. Our own rule about the weakest group was in force, and it did not help, because this group did not appear as a group.

QS-09 is the answer. Its measure has two halves: at least 90% in the weakest group, and the number of unassessed answers at the head of each report.

QS-08 changed with it. A sample over all languages cannot show that food safety is safe in Romanian. **Dangerous answers are now counted for each language group.** Until a group has its own cases, a food question in that language receives the approved record and the offer of a call, and no generated text [3].

<a id="sec-review"></a>

# Review and Ownership

<a id="tbl-owners"></a>**Table 9.** Owners of the scenarios [3]

| Scenarios | Owner | Reviewed |
| :--- | :--- | :--- |
| QS-01, QS-02, QS-03, QS-04 | Architect of the store assistant | Every quarter |
| QS-05, QS-08 | Food safety specialist, with a veto on the topic | Every quarter and after each incident |
| QS-06 | Data protection officer with the works council | Yearly |
| QS-10, QS-11 | AI platform team | Every quarter |
| QS-12 | Store operations | Twice a year |
| QS-07 | Head of store operations | With each new topic |
| QS-09 | Evaluation lead | Every step of the introduction |

**The question for the next review** is the one that would have found both errors: *who uses the system and does not appear in our cases?*

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 2.6: Worked Example — Requirements for the Knowledge Assistant*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch02-framing-the-problem-and-requirements.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 1.6: Worked Example — Scoping the Store Knowledge Assistant*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch01-ai-systems-architecture-foundations.qmd
3. DocForge AI systems architecture examples (2026). *A reliable answer in the store: illustrative assumptions (cases/store-assistant/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 2.3: Functional and Quality Requirements*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch02-framing-the-problem-and-requirements.qmd
5. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 4.6: Worked Example — Choosing Models for the Assistant*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch04-model-selection-and-sourcing.qmd
