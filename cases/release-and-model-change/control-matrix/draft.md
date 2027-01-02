# Control Matrix: What the Order Assistant Can Prove

*Twenty-five controls after a letter to an authority that described the wrong system*

2028-09-29
<a id="sec-scope_and_context"></a>

# Scope and Context

On 3 July 2028, a consumer authority asked us four questions about the order assistant. How does it work? How are its statements checked? Which version answered on 14 May, and who had released it? We had 15 working days and sent our evidence file on the ninth: 84 pages, praised by an external consultant [1].

Three weeks later, the authority asked why a system with two tools and no right to refunds had confirmed a refund. We then compared the file with the system for the first time. **Of 46 statements that could be checked, 17 were no longer true.** The file described version 3 as it was first released, with two tools. That version had been switched off fourteen months before [1].

The question about 14 May took two people 31 days of work, because the number of the bundle has existed only since the end of May. The correction went out on 15 September with a table of the 17 deviations. There was no fine. The authority has our commitment and will look again in a year [1].

This matrix is the commitment. It shows which controls make a statement about the assistant true, and which of them work today.

This document follows [ISO/IEC 27001:2022 (clause 6.1.3 and Annex A)](https://www.iso.org/standard/27001) and [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework). It is aligned with their structure and vocabulary; it is not a certification of conformance.

The assistant is not a high-risk system under the AI Act. The controls are our own and go beyond what the law asks of it. The 17 controls that our governance demands of every elevated use, and those of its additional modules [2], stay in the register. This matrix does not repeat them.

<a id="sec-method"></a>

# Method

For each of the 46 statements we asked: what would have had to happen for it to be wrong without anybody noticing? The answers gave 25 controls in six groups. The owner proposed a status, and the AI risk specialist opened the evidence and changed five of them downwards [3].

<a id="tbl-status"></a>**Table 1.** What each status means

| Status | Meaning |
| :--- | :--- |
| Implemented | It works today, and a second person has seen the evidence |
| Partial | It works for some of the parts, or only since a certain day |
| Planned | It has an owner and a date |

**One more question for each control:** could it be fulfilled perfectly and miss its purpose? The board asks this since the terrace that was too small [2]. For four controls the answer was yes, and they are tested by their effect: R-04, R-05, E-06 and A-02. We plant a fault, go back in earnest, look for a false statement, and compare a letter with the system.

<a id="sec-statement_of_applicability"></a>

# Statement of Applicability

<a id="tbl-groups"></a>**Table 2.** Controls by group on 29 September 2028

| Group | Controls | Implemented | Partial | Planned |
| :--- | ---: | ---: | ---: | ---: |
| R: releases | 7 | 6 | 1 | 0 |
| E: evidence | 8 | 1 | 4 | 3 |
| O: observation | 4 | 4 | 0 | 0 |
| A: answers to outside questions | 3 | 1 | 1 | 1 |
| C: change of the model | 2 | 1 | 1 | 0 |
| T: transparency | 1 | 1 | 0 | 0 |
| **Total** | **25** | **14** | **7** | **4** |

The pattern has a simple reason. The controls for releases were built after the incident of May, by the team that had suffered from it. Evidence had never hurt anybody until July.

<a id="tbl-control-matrix"></a>**Table 3.** Statement of Applicability

| ID | Control | Applicable | Implementation | Owner | NIST CSF 2.0 | Evidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| R-01 | One number for model, instruction, index, tools and settings | Yes | Implemented | AI platform team | — | Number of a bundle in every trace since 29 May 2028; bundle 5.2 for all customers since 20 June |
| R-02 | No part addressed by a name that can move | Yes | Implemented | AI platform team | — | Pipeline refuses such names; scan of 14 September without a find |
| R-03 | Customers and not requests are assigned to a version | Yes | Implemented | AI platform team | — | Introduction of June: no customer with two versions |
| R-04 | Stop if the old version deviates from its week before by more than three points, and by more than chance explains | Yes | Partially implemented | Release lead of the order assistant | — | Planted fault of 31 May, 40 points in the test environment, stopped after 40 minutes; a small fault was not tried |
| R-05 | Return to the previous bundle in under five minutes | Yes | Implemented | AI platform team | — | Exercise of 12 September: 3 minutes 40 seconds |
| R-06 | The old version is tested in the new surroundings | Yes | Implemented | Evaluation lead | — | Test report of bundle 5.2 |
| R-07 | Results are reported by country and topic | Yes | Implemented | Evaluation lead | — | Table by country in each evaluation report |
| E-01 | Facts about a version are generated for each bundle | Yes | Partially implemented | AI platform team | — | 21 of 33 facts generated for bundle 5.2 |
| E-02 | Written statements have an author, a date, an expiry and the parts they depend on | Yes | Partially implemented | Solution architect of customer service | — | 9 of 13 statements |
| E-03 | A release waits until affected statements are confirmed | Yes | Planned | AI platform team | — | Due 31 October 2028 |
| E-04 | The file of any day can be called up | Yes | Partially implemented | AI platform team | — | Available for each day since 29 May 2028 |
| E-05 | The system card says what the assistant does not do well | Yes | Planned | Head of customer operations | — | Due 20 October 2028 |
| E-06 | A second person compares ten statements with the running system each quarter | Yes | Implemented | AI risk specialist | — | Comparison of 26 September: nine true and one corrected |
| E-07 | Unalterable records for each case beside the traces | Yes | Partially implemented | Order services team | — | Records of actions for 13 months; records of answers without the approval of the version |
| E-08 | Plan of permitted changes | Yes | Planned | Legal department | — | Due 20 October 2028 |
| O-01 | Daily sample assessed with the criteria of the release | Yes | Implemented | Evaluation lead | — | 75 conversations a day |
| O-02 | Each alarm names a person, a first action and the cases behind it | Yes | Implemented | AI platform team | — | List of alarms of 1 September |
| O-03 | Expected things are counted: sources, passages, labels | Yes | Implemented | AI platform team | — | Counts before each new index and each hour for labels |
| O-04 | Everyone affected can be found by a query | Yes | Implemented | Solution architect of customer service | — | Lists of 460 and 104 conversations in three days |
| A-01 | One point of entry with a clock | Yes | Implemented | Legal department | — | Register of outside questions since 1 August |
| A-02 | An answer is compared with the running system before it is sent | Yes | Partially implemented | AI risk specialist | — | Correction of 15 September checked sentence by sentence, but not for each country; supplement of 28 September |
| A-03 | Exercise with a real question and a stopwatch each quarter | Yes | Planned | Legal department | — | First exercise 24 October 2028 |
| C-01 | List of all models in use with end date and owner | Yes | Implemented | AI platform team | — | Register of models: 3 December 2028 for the main model |
| C-02 | The old model stays available until the new one has proved itself | Yes | Partially implemented | AI platform team | — | No rule for the length of time |
| T-01 | Customers are told that they are talking to an AI system | Yes | Implemented | Head of customer operations | — | First sentence of each conversation in nine languages |
| X-01 | Conformity assessment and registration for high-risk systems | No | — | — | — | — |
| X-02 | Marking of generated images | No | — | — | — | — |

<a id="sec-exclusions"></a>

# Exclusions

<a id="tbl-control-exclusions"></a>**Table 4.** Excluded controls

| ID | Control | Justification for exclusion |
| :--- | :--- | :--- |
| X-01 | Conformity assessment and registration for high-risk systems | The assistant is not a high-risk system; the class is confirmed with each change of purpose |
| X-02 | Marking of generated images | The assistant does not generate images |

<a id="sec-implementation_status"></a>

# Implementation Status

**Where the 46 statements will come from.** Of these, 33 are facts about a version: parts, tools with rights, sources, results by country and topic, approvals. In future, the pipeline creates them for each bundle. The other 13 need a person: purpose, limits, supervision [1].

<a id="fig-evidence"></a>

![Three columns. Generated by the pipeline: parts and versions, tools and rights, approvals are fully in place; results by country and topic are partial; sources and data flows are not yet in place. Written by people: purpose is in place, supervision and reasons for accepted risks are partial, known limits are not yet in place. Kept for later: records of actions are in place, records of answers and the file of a day are partial, the plan of permitted changes is not yet in place.](draft_files/diagram-1.svg)

Figure 1. Coverage matrix diagram: Evidence for the 46 statements, 29 September 2028

**Why the old file failed.** It bore a date on page 2, and for each release a task "update file" had been created. Four of these tasks were open. The legal department had checked whether each sentence was permissible, and not whether it was true [1]. Each person had done what they had been asked to do. A document that somebody has to remember is always late. The new page is a station of the pipeline: without it, there is no release [4].

**What a written statement carries.** An author, a date, an expiry after one year at the latest, and the parts on which it depends. If a tool is added, three statements are presented for confirmation: purpose, limits and supervision. Until then the release waits [1]. This is E-03, and it is the control that would have saved us in July.

**What we cannot repair.** For answers before 29 May 2028, no file of the day exists. We will say so if anybody asks, and we will not reconstruct it a second time at 31 days.

**The first comparison by a second person** took place on 26 September. Ten statements were chosen by lot. Nine were true. The tenth said that an answer is kept for 90 days, and it is 30 for one of the nine countries [3]. Our correction of 15 September had missed it, because we had checked that sentence for the home market only. On 28 September we sent the authority a supplement with this eighteenth deviation, and we lowered A-02 to partial. We regard the find as good news, and not as a rate: one error in ten is compatible with anything between 2% and 40%. The other 36 statements are therefore compared by 20 October.

<a id="sec-gaps_and_treatment"></a>

# Gaps and Treatment

<a id="tbl-gaps"></a>**Table 5.** Gaps on 29 September 2028 [3]

| Control | What is missing | Treatment | Due |
| :--- | :--- | :--- | :--- |
| R-04 | With the daily sample of 75, a fall of three points is found after more than three weeks | During an introduction, the judge assesses every conversation; a fault of five points is planted | 2028-10-02 |
| E-01 | 12 of the 33 facts are still written by hand | Sources from the register of the index, data flows from the configuration; results by country from the evaluation report, where they are ready but copied by hand | 2028-10-31 |
| E-02 | Four of the 13 written statements have no author who knows them | Interviews with the owners of supervision and risk, before the change of the model begins | 2028-10-02 |
| E-03 | The release does not wait for statements yet | Link between tools and statements in the pipeline | 2028-10-31 |
| E-04 | The file of a day exists only since 29 May 2028 | None for the time before | Accepted |
| E-05 | The card for customers and employees does not name weaknesses | Two pages; three greatest weaknesses first | 2028-10-20 |
| E-07 | Records of answers lack the approval of the version | Add the field; check with ten cases | 2028-10-31 |
| E-08 | No plan of permitted changes | One page: which parts may change within which limits | 2028-10-20 |
| A-02 | Sentences were checked for one country only | All 46 statements compared for each of the nine countries | 2028-10-20 |
| A-03 | Nobody has practised an answer | One question with a stopwatch, each quarter | 2028-10-24 |
| C-02 | No rule for how long the old model stays after a change | A rule by the next review; until then the release lead decides | 2028-12-15 |

**Order of work.** E-03 is the most important and is finished last, because the pipeline has to learn it. E-05 comes second. An honest card is quick to write, and it is what the authority and our own employees read. Everything with a date in October must be finished before the freeze in the middle of November.

**The model of the assistant ends on 3 December.** The provider announced it on 4 September. The change runs from 3 to 20 October, with the controls R-01 to R-07. Six others that concern this change will not be ready. E-01, E-05 and E-07 make statements complete and do not decide about a release, so they can follow. In place of E-03, the authors confirm the 13 statements by hand on 2 October. For this reason, the four without an author come first. The statement on known limits is one of them: a provisional list of the three greatest weaknesses is written by then. In place of the plan of permitted changes, E-08, the legal department examines this one change: same purpose, same tools, same limits, so it remains the same system. For C-02 there is no replacement: the release lead decides how long the old model stays. The board knows this and has accepted the risk until the review in December. We considered waiting with the matrix until it is over and decided against it: a date for a matrix is easily moved, and the authority has ours [3].

**What it costs.** We expect 38 days of work until the end of October, and then about two days for each release. The old file had cost 27 days once [1], and the question about 14 May 31.

<a id="sec-approval"></a>

# Approval

Approved by the AI governance board on 29 September 2028. The next review is on 15 December 2028. A control falls back from implemented to partial if its evidence is older than six months, or than a quarter for the quarterly ones. Each answer to an outside question names the bundle and the day for which it holds.

# References

1. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 22.6: Worked Example — The Evidence File of the Assistant*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch22-system-governance-and-evidence.qmd
2. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *Enterprise AI Governance Handbook, Section 14.6: Worked Example — A Control Set by Risk Tier*. https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/main/manuscript/chapters/ch14-responsible-ai-policies-and-controls.qmd
3. DocForge AI systems architecture examples (2026). *Better on average: illustrative assumptions (cases/release-and-model-change/assumptions.yaml)*.
4. Franz César Castro Cuba (CC BY-SA 4.0) (2026). *AI Systems Architecture Handbook, Section 22.1: Technical Documentation*. https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/main/manuscript/chapters/ch22-system-governance-and-evidence.qmd
